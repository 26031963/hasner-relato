# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 17:56** · publicado em **20/12/2026 17:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 17:56 · sessao db24cab1dc2a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a proteção legada, a reconciliação escalar e a publicação financeira mista | onde: app/ponto/services/cartorio.py:1486, app/ponto/management/commands/reconciliar_grade.py:193, app/ponto/calculador/alimentacao.py:722

O placar fornecido registra 21.069 testes, zero vermelhos e Ruff zero para o hash solicitado. `x_5_volta.txt:1`. [nao verificado]

A cópia não contém metadados Git. Os anexos y_1, y_2 e y_3 estão ausentes do dado recebido, e x_9 termina truncado. A conferência independente dos hashes anteriores e do brief integral da f21e permanece [nao verificado].

## 1. Bloqueios da f21c

| Bloqueio | Veredito |
|---|---|
| D — duração fora da impressão | **CURADO.** A mudança de 295 para 60 altera o componente da duração, invalida o carimbo e chega ao julgamento escalar. `app/ponto/services/cartorio.py:596,1448,1726,1776`; `app/ponto/tests/test_intervalo_identidade_f21d.py:77` |
| M — identidade perdida na materialização | **CURADO.** O motivo recupera a entrada inteira e o materializador utiliza diretamente seu tipo. `app/chamados/juizes.py:618`; `app/chamados/services/materializacao.py:556-562` |
| H — HE noturna do crédito aberto | **FILA 1.** A causa permanece no motor, conforme o recorte autorizado. `app/ponto/motor_calculo_v2.py:1148-1153,3899-3908` |

Refazendo D, E07:00/S11:50 produz presença290. Com duração295, `_desconto_da_duracao` devolve zero. Com duração60, devolve60 e `_marcos_da_duracao` produz as duas identidades. O hash agora distingue essas entradas. `app/ponto/juiz_batida.py:262-273,848-854`; `app/ponto/services/cartorio.py:596-609`.

Refazendo M, a volta às 13:00 recupera `intervalo_volta/E/hora=None`. O retorno antecipado de `_tipo_pelo_marco` impede que S16:00 substitua esse E. O T2 exige as quatro batidas nas horas e tipos esperados, materialização e testemunhas na ata. `app/chamados/services/materializacao.py:560`; `app/ponto/tests/test_intervalo_identidade_f21d.py:256-285`.

Os consumidores subsidiários foram corrigidos quanto à representação, com uma regressão no reconciliador descrita no item 6. `app/ponto/supra_juiz.py:148`; `app/ponto/management/commands/gerar_celulas.py:259`; `app/ponto/management/commands/reconciliar_grade.py:468`.

## 2. Impressão e consultas

**O hash fora do recorte é preservado.** A composição adicional exige simultaneamente duração fornecida, `intervalo_livre is True` e regra ≥ 6. Fora disso, a função retorna pelo SHA-256 integral anterior. Os controles incluem versões None, 4, 5 e versão 6 sem intervalo livre. `app/ponto/services/cartorio.py:596-609`; `app/ponto/tests/test_intervalo_identidade_f21d.py:231-254`.

Com insumos estáveis, o carimbo converge. A ata ordinária sem faltas escalares volta a ser pulada quando a impressão coincide. A ata com faltas escalares continua sendo examinada, e a porta `carimbar` evita nova escrita quando todos os campos permanecem iguais. A emissão de perguntas pode alterar os insumos dentro do próprio ato e exigir a passada subsequente. `app/ponto/services/cartorio.py:1142,1177,1234,1747-1753`; `app/ponto/portas/celula.py:1817-1836`.

Portanto, existe estabilidade do hash para os mesmos insumos. A afirmação universal de exatamente uma lavra, inclusive quando nascem perguntas, seria incorreta. Oscilação comprovada [nao verificado].

**Custo adicional por colaborador**

- Fora do recorte, zero consultas adicionais introduzidas pelo leitor de intervalo. `app/ponto/services/cartorio.py:1448-1456`.
- Dentro do recorte, uma chamada ao carregador por data distinta examinada no ato. Com geradora, uma consulta SQL. Sem geradora, duas. `app/ponto/services/cartorio.py:1123-1125`; `app/escala/servico_jornada.py:44-64`.
- Uma parte dessas consultas substitui chamadas anteriormente feitas na emissão. O T1 exige uma única chamada ao leitor durante a correção. O controle de outubro exige nenhuma. `app/ponto/tests/test_intervalo_identidade_f21d.py:93-101,237-240`.

O custo líquido de todas as consultas para uma janela completa de produção permanece [nao verificado].

## 3. Proteção da ata entregue e travas

A proteção anterior das atas com `batida_sem_par`, faltas ou testemunhas escalares continua prevalecendo, inclusive diante de `forcar`. A proteção ordinária continua reproduzindo versões anteriores. `app/ponto/services/cartorio.py:1467-1494`.

O R1 comprova o caminho autorizado de reversão de 480 para 240 minutos com alteração das pontas. O R2 exige relavratura diante de batida nova. Os dois cenários têm insumos comuns diferentes no carimbo composto. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-171`.

A exceção residual é o carimbo legado, descrito no item 10.

A trava Empresa → Colaborador é obtida nas entradas ordinárias com `reler_lote=True`, antes da releitura. Em ordem inversa, a proteção ordinária utiliza `obrigatoria=False`. As identidades especiais continuam exigindo a trava obrigatória. `app/ponto/services/cartorio.py:1077-1117,1489,2624`; `app/ponto/management/commands/processar_cartorio.py:71`.

A consulta de entrega pede a trava antes de saber se a competência está aberta. Portanto, **sim**, pode pedi-la também em dia aberto. A chamada ordinária nova permite a ordem inversa, conforme a distinção acima. `app/ponto/services/cartorio.py:1460-1465,1489,1789`.

## 4. Cache do vínculo

O cache pertence à chamada de `julgar_colab` e é reutilizado pelas passadas de conciliação e emissão. O carregamento ocorre depois da releitura protegida. `app/ponto/services/cartorio.py:1103-1130,1177,1234`.

Os escritores examinados nesse percurso alteram ata, impressão e contexto de chamados. A emissão reutiliza o vínculo carregado. `app/ponto/services/cartorio.py:2210,2303-2357`.

Não encontrei escrita do vínculo pelas passadas examinadas. Uma alteração concorrente por outra porta de cadastro, durante o mesmo ato, permanece [nao verificado].

## 5. `duracao_descontada_do_dia` e `_periodos_da_ata`

O julgamento escalar compartilha agora a função `insumos_intervalo_duracao`. Ela entrega elegibilidade da família e duração cadastrada. O previsto usa essa resposta com `_desconto_da_duracao`, e a ata usa a mesma resposta para publicar as faltas. `app/ponto/juiz_batida.py:342-361,844-854`.

| Caso | Resposta atual |
|---|---|
| Bruto240, duração60 | Desconto0, sem pergunta escalar. |
| Bruto290, duração295 | Desconto0, sem pergunta escalar. |
| Bruto290, duração60 | Desconto60, duas faltas diante das testemunhas exigidas. |
| Família inelegível | Desconto0, sem publicação de falta escalar. |

`app/ponto/juiz_batida.py:262-273,325-361,844-860`.

O leitor histórico de `intervalo` da ata ainda conserva minutos, fonte, pausas e pontas. `app/ponto/juiz_batida.py:800-879`.

A equivalência exaustiva com os corpos da f21c permanece [nao verificado], pois o diff completo entre essas duas versões não consta do dado recebido.

## 6. Reconciliador

**BLOQUEIA 1 — a ata escalar antiga prevalece sobre fatos atuais que calam ou alteram a cobrança.**

Contraexemplo por leitura:

1. Um dia com E07:00/S16:00 gera legitimamente duas faltas escalares. `app/ponto/tests/test_intervalo_identidade_f21d.py:256`.
2. Posteriormente, a grade passa a considerar aquele dia completo ou dispensado, enquanto a ata anterior ainda contém as faltas.
3. O reconciliador substitui integralmente `furo[dt]` pelas identidades antigas e retira a data de `avaliado_limpo`. `app/ponto/management/commands/reconciliar_grade.py:193-201`.
4. A presença de qualquer escalar impede a consulta à lei que autorizaria a retratação. `app/ponto/management/commands/reconciliar_grade.py:310-312`.

Há uma segunda consequência da mesma origem. Caso a nova grade tenha uma falta nominal externa, a atribuição `furo[dt] = escalares` descarta essa falta. Uma cobrança órfã pode ser relavrada com a lista antiga, em vez da identidade atualmente devida. `app/ponto/management/commands/reconciliar_grade.py:200,240,468-502`.

| Guarda | Resultado |
|---|---|
| Ausência coberta com vínculo e tipo diferente de falta | A supressão continua atuando antes do tratamento escalar. `reconciliar_grade.py:227,413-423` |
| Falta integral | `_coberto` exclui explicitamente `falta`, enquanto o novo ramo pode impedir a consulta à lei. `reconciliar_grade.py:420-422,310` |
| Isento | A contagem de CREATE escalar antecede `isento_art62`. `reconciliar_grade.py:242-250` |
| Desligado | O universo do comando continua filtrado por situação ativa. `reconciliar_grade.py:98` |
| Dia já lavrado | A seleção escalar consulta o conteúdo antigo da ata sem conferir a validade atual dessa publicação. `reconciliar_grade.py:193-201` |

O ramo escalar de CREATE apenas conta e continua. Não cria chamado por essa passagem. Entretanto, pode produzir divergência falsa no tripwire, e a retratação pode conservar uma cobrança indevida. `app/ponto/management/commands/reconciliar_grade.py:242-247,356-364`.

A incidência dessas sequências na frota e o intervalo efetivo entre cada alteração e a relavratura estão [nao verificado].

A cura precisa conservar a identidade escalar subordinada às guardas vigentes da cobrança. A autoridade registrada para furo do dia continua sendo `classificar_falta`. `app/docs/JUIZES.md:137`.

## 7. Projeções e leitores

| Projeção | Verificação |
|---|---|
| `chamados_por_celula` | Mantém `id`, `tipo` e `hora`, acrescentando motivo e marco. `app/escala/utils.py:1170-1175` |
| Espelho | O leitor continua acessando os três campos existentes. Nenhuma incompatibilidade de tipo encontrada. `app/ponto/services/espelho.py:626,712`; `app/escala/utils.py:1194-1204` |
| `fila_de_orfas` | Passa a devolver dicionários escalares e horas nominais. Consumidor de produção específico que faça operação incompatível sobre essa lista [nao verificado]. `app/escala/services/regeneracao.py:198-199` |
| `marcos_na_emissao` | Conserva a identidade no contexto da órfã. `app/ponto/management/commands/gerar_celulas.py:259-265` |
| `marcos_antes` | Conserva a identidade no registro da relavratura. `app/ponto/management/commands/reconciliar_grade.py:496-509` |

O espelho ainda procura o chamado por tipo e hora nominal e, se não encontrar, utiliza o primeiro chamado da lista. Logo, uma falta externa pode receber o badge de uma cobrança escalar antiga. Isso integra o contraexemplo do item 6. A exibição efetiva desse caso em tela permanece [nao verificado]. `app/escala/utils.py:1194-1204`.

O T3 confere as estruturas retornadas, a remoção da marca de órfã, a recuperação das duas identidades e o texto da retratação. `app/ponto/tests/test_intervalo_identidade_f21d.py:305-354`.

## 8. D8 — publicação mista

**BLOQUEIA 2 — a publicação parcial introduzida pela obra viola D8.**

O teste atravessa os carregadores e a composição reais, com duas vigências sobrepostas e nenhuma célula geradora. Exige que os dois motores sejam utilizados e que haja períodos normais com e sem decisão. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-471`.

O consumidor ativa `he_publicada` quando existe decisão relevante em qualquer período e soma as rubricas de todos os períodos normais sobreviventes. O teste exige expressamente HE50 positiva proveniente dos períodos sem decisão. `app/ponto/calculador/alimentacao.py:612-619,722-731`; `app/ponto/tests/test_intervalo_identidade_f21d.py:473-482`.

Há duas origens distintas:

- **FILA 2 — duplicação histórica da fatia sem célula geradora.** A O69 já documentava o crédito duplicado em duas vigências sobrepostas, com zero casos observados e 303 sobreposições com célula na medida de 17/12. `app/docs/BACKLOG.md:1552`. O caminho permanece em `app/ponto/services/fechamento.py:297-334`.
- A publicação mista de HE nasce nesta obra. O diff integral fornecido introduz `he_publicada` e a decisão por `tem_decisao_do_dia`, enquanto o consumidor anterior calculava o excedente pela régua diária. `x_9_obra.patch`, `app/ponto/calculador/alimentacao.py:722-731`; `app/ponto/calculador/regras.py:905-919`.

O defeito histórico de sobreposição não justifica incorporar a contribuição sem decisão à nova afirmação financeira da f21. O caso misto está demonstrado pela porta de alimentação e viola a condição expressa da D8. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-482`.

O valor efetivamente gravado, a repercussão em TXT e a reprodução byte a byte na base 5140f952b permanecem [nao verificado].

O teste de caracterização documenta o defeito, mas manter sua expectativa como condição de aprovação perpetua a publicação mista. A eventual cura precisa inverter essa expectativa. `app/ponto/tests/test_intervalo_identidade_f21d.py:479-482`.

## 9. Classes de regressão e mutantes

| Classe | Conferência |
|---|---|
| Segundo juiz | A leitura de família e duração é compartilhada. O bypass da lei no reconciliador permanece um conflito com a autoridade registrada. `app/ponto/juiz_batida.py:342,848`; `app/docs/JUIZES.md:137` |
| Segundo escritor | A lavra continua pelas portas existentes. O reconciliador continua escrevendo contexto pelas portas anteriores. `app/ponto/services/cartorio.py:2309-2342`; `app/ponto/management/commands/reconciliar_grade.py:501-502` |
| Relógio fora da borda | Os testes passam instantes por nome. A carga usada pelo encerramento recebe `ate=agora`. `app/ponto/tests/test_intervalo_identidade_f21d.py:33-56`; `app/ponto/services/cartorio.py:1378-1380` |
| Derivação paralela | O previsto e a pergunta compartilham os insumos do juiz. `app/ponto/juiz_batida.py:342-361,848` |
| Selo sem mordida | T1, T2, T3 e T4 possuem asserções sobre resultados materiais. `app/ponto/tests/test_intervalo_identidade_f21d.py:95-101,277-285,325-337,370-400` |
| Campo com dois significados | O componente legado da impressão não comprova os campos adicionais da fotografia. Ver item 10. `app/ponto/services/cartorio.py:518,1486` |
| Órfão | A comparação por identidade elimina a ordenação de horas None. Resta o uso de identidades antigas descrito no item 6. `app/ponto/management/commands/reconciliar_grade.py:468-480` |

### Placar fornecido da f21e

| Mutante | Mordida observável |
|---|---|
| M1 | R1, R2, R4 e os dois testes de reversão exportada falham. São consequências relevantes para a proteção. `x_4_placar.txt:3`; `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:133,153` |
| M2 | Falha o controle de conservação da fotografia entregue. `x_4_placar.txt:4`; `app/ponto/tests/test_intervalo_identidade_f21d.py:111` |
| M3 | Falha o controle do carimbo legado. `x_4_placar.txt:5`; `app/ponto/tests/test_intervalo_identidade_f21d.py:182` |
| M4 | Três erros nos testes de impressão e memória. A exceção específica permanece [nao verificado]. `x_4_placar.txt:6` | [nao verificado]
| M5 | Falha a catraca da composição registrada. `x_4_placar.txt:7`; `app/core/tests/test_medida_turno_do_par.py:539` |
| M6 | Falham T1, T2, R5 e T4 de dois vínculos. `x_4_placar.txt:8` |

O T4 original falhava também no controle e, portanto, sua falha isolada não demonstra morte de mutante. `x_4_placar.txt:1-8`.

Os patches individuais e os rastros de falha dos mutantes da f21e estão ausentes. A confirmação de que cada um morreu exatamente pela alteração pretendida permanece [nao verificado]. Os mutantes M1–M6 propostos em x_2 são os da f21d, cuja execução também permanece [nao verificado].

## 10. F21e — proteção residual

**BLOQUEIA 3 — a compatibilidade legada aceita alteração de outros insumos como se fosse somente duração.**

O carimbo composto novo inclui a família elegível e o DNA inteiro no componente comum. Uma alteração nas pontas, nas batidas ou no DNA muda esse componente. `app/ponto/services/cartorio.py:518-523,596-608`.

Porém, a alternativa legada compara a impressão anterior com `imprimir(regra=regra, intervalo_duracao=None)`. Essa reconstrução exclui justamente a família e o DNA integral que a f21e acrescentou. `app/ponto/services/cartorio.py:1480-1486`.

Contraexemplo:

1. Uma ata ordinária entregue possui impressão da versão 6 anterior à f21d, com intervalo livre.
2. A regeneração autorizada restaura outro DNA com as mesmas pontas horárias, mas outro `vinculo_id`, `tipo_escala_id` ou `tipo_ciclo`. Essas dimensões existem no DNA. `app/ponto/management/commands/gerar_celulas.py:104-112`.
3. A porta de reversão efetivamente restaura DNA e geradora, inclusive sob autorização expressa para competência entregue. `app/ponto/portas/celula.py:1340-1373`.
4. Mantidas as outras parcelas antigas da impressão, a reprodução legada coincide, pois o hash histórico lia somente `dna_versao` e `marcos` do DNA. A proteção retorna antes da relavratura. `app/ponto/services/cartorio.py:518-523,1486-1494,1742-1746`.

A comparação pode, portanto, conservar a ata antiga diante de uma alteração cadastral autorizada cuja identidade foi efetivamente modificada. O delta financeiro desse contraexemplo permanece [nao verificado].

O R4 controla duração seguida de batida nova. O R1 controla DNA cujas pontas mudam, usando carimbo novo. Nenhum dos dois exige a rejeição da reprodução legada quando outros campos do DNA mudam com os mesmos marcos. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-151,182-194`.

Quanto às causas identificáveis nos arquivos entregues da f21e:

- Reversão autorizada com mudança das pontas — curada no R1.
- Batida nova sem reescrita do DNA — curada no R2.
- Compatibilidade com carimbo legado — cura parcial, conforme o contraexemplo acima.
- Extração AST das constantes e registro da composição — corrigidos nos próprios testes. `app/ponto/tests/test_e3_nb_impressao_memoria.py:65,182`; `app/core/tests/test_medida_turno_do_par.py:189`.

A correspondência literal com as quatro causas do brief y_1 permanece [nao verificado].

## 11. F21f — T4 do turno partido

**O teste conserva as três exigências.** [nao verificado]

- Exatamente dois períodos normais.
- Nenhum período com decisão de intervalo.
- `he_publicada is None`.

`app/ponto/tests/test_intervalo_identidade_f21d.py:370-400`.

O ramo sem célula é montado pelo próprio teste, com quatro batidas, motor partido e chamada de `apurar_por_fatia`. `app/ponto/tests/test_intervalo_identidade_f21d.py:423-435`; `app/ponto/tests/test_intervalo_regressoes_f17.py:70-78`.

Uma publicação parcial de HE, ainda que contenha somente zeros, viola a asserção `assertIsNone`. Uma decisão indevidamente publicada viola `assertFalse(decididos)`. `app/ponto/tests/test_intervalo_identidade_f21d.py:399-400`.

**FILA 3 — turno partido com geometria reduzida a um período.**

O caminho do partido exclui `_periodos_pelo_marco`, justamente porque a representação da ata interpreta as pontas como um envelope com intervalo. Contudo, o papel da ata continua alimentando o pareador antes dessa exclusão. `app/ponto/motor_calculo_v2.py:528-553,614-625`.

A mudança da fixture remove essa alimentação. O teste atual prova a publicação financeira sem célula. A geometria com ata concorde fica sem esse controle. `app/ponto/tests/test_intervalo_identidade_f21d.py:423-435`.

O BACKLOG já registra problema de intrajornada no partido de bloco único. `app/docs/BACKLOG.md:1764`. A prova específica de igualdade da geometria com ata concorde na base 5140f952b e a inexistência de agravamento pela obra permanecem [nao verificado]. O trecho disponível de x_9 conserva a exclusão histórica do partido.

## Saldo das filas

Além das três filas já numeradas:

- **FILA 4 — identidade do período bloqueado.** Duas entradas no mesmo minuto podem compartilhar a chave de bloqueio, se ambas tiverem pontas efetivas colapsadas. A produção dessa geometria permanece [nao verificado]. `app/ponto/calculador/alimentacao.py:45-56`.
- **FILA 5 — detalhe financeiro `extra_min`.** A soma das faixas publicadas passa a ocupar o campo que antes explicava o excedente diário. O diagnóstico continua exibindo essa grandeza juntamente com o limite. `app/ponto/calculador/regras.py:905-919`; `app/ponto/management/commands/diff_calculador.py:555-575`.

A fila do literal de versão foi curada pelo uso de `VERSAO_INTERVALO_ESCALAR` na impressão, proteção e publicação. `app/po

[truncado em 20000 de 20547 caracteres]

## 20/12 17:56 · sessao 32ba82f4680f · - · - · origem=Ronald (tmux)

Fatia 2 conferida, com proposta de código e referências encaminhadas ao consolidador.

- Juiz real do turno `dia_do_turno_da_batida`, empregado pela própria regularização. `app/ponto/services/regularizacao.py:60-66`, `app/ponto/turnos.py:3070-3096`.
- Trilhas de regularização, aprovação e materialização retroativa e carimbo de decisão humana permitem medir interseções observáveis. `app/ponto/services/regularizacao.py:143-151`, `app/ponto/services/justificativa.py:396-423,491-504,757-760`.
- Competências entregues pelo juiz real, respeitando o corte da empresa. `app/ponto/services/fechamento.py:1979`, `app/folha/export.py:668-706`.
- Esperas, deadlocks, atos abortados e dinheiro incorreto atribuível à corrida permanecem [nao verificado].

O código utiliza transação de leitura, rollback final e limite defensivo de execução de 240 segundos. Custo integral na frota [nao verificado].

## 20/12 17:56 · sessao 63e0e2995458 · - · - · origem=Ronald (tmux)

F4 entregue ao agente principal, com as duas seleções reais em dry-run, contagem de candidatos, exposição a competências entregues e coincidências registradas de reset e desligamento.

A trilha disponível permite medir coincidências de donos e datas registradas. Duração das execuções, deadlocks e dinheiro errado exportado permanecem [nao verificado]. `app/core/models.py:285-314`, `app/colaboradores/management/commands/normalizar_identificadores.py:106-112`, `app/core/credenciais.py:47-64`.

## 20/12 17:55 · sessao 294798aac6c1 · - · - · origem=Ronald (tmux)

Sonda f5 e fundamentação encaminhadas ao agente principal. A medição recupera coortes de arquivamento e de revalidação, colaboradores distintos, dias de ação, dias do fato, exposição a competências entregues e interseções com desligamentos.

A simultaneidade efetiva, ações abortadas e dinheiro incorreto causado pelas inversões permanecem [nao verificado]. As trilhas registram atos observáveis, conforme `app/chamados/services/arquivo.py:130-175`, `app/chamados/models.py:2538-2571` e `app/colaboradores/services/desligamento.py:260-266`.

## 20/12 17:54 · sessao 9ead71d84fe8 · - · - · origem=Ronald (tmux)

Fatia 3 conferida. O seletor da maior matrícula está dentro de `Colaborador.save`, junto à aquisição da trava. Não existe porta de leitura própria identificada para essa decisão. A sonda entregue ao agente principal mede a ausência factual de matrícula, os colaboradores e dias presentes nas trilhas, as coincidências de operações por proprietário e as competências entregues pelo juiz real. `app/colaboradores/models.py:427-439`, `app/folha/export.py:668-706`.

A edição integral de cadastro não registra trilha específica no trecho conferido. O histórico de vínculo registra as alterações de posto e transferência. Portanto, a interseção dessas trilhas constitui limite superior dos episódios observáveis, enquanto a ocorrência real de deadlock permanece [nao verificado]. `app/colaboradores/views.py:708-718,1457-1479,1514-1529`.

O TXT utiliza `codigo_dominio`. Atribuir dinheiro errado à ausência da matrícula Hasner exige evidência adicional [nao verificado]. `app/folha/export.py:838-850`.

## 20/12 17:52 · sessao 7fc4f8526930 · REABRIR-QUESTIONARIO-DESTRUTIVO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: fechar a compatibilidade de imports e comprovar o RED do relogio | onde: app/chamados/templatetags/chamados_tags.py:265

### 1. Bloqueios do laço anterior

- **B1 fechado na origem.** No cenário T2/T1, A tem texto residual, mas a composta está pendente. Com A morta e B respondida, somente B entra nas corrigíveis. Se estiver apenas A, a contagem residual produz a recusa correta. `app/chamados/juizes.py:1967-1971`, `app/chamados/views.py:1492-1499`.
- **B2 fechado no código.** O congelamento abrange a classe inteira. O teste exige prazo inicial e prazo renovado por igualdade. `app/chamados/tests/test_recobrar_questionario.py:39-43,96-105`.

### 2. Bloqueios restantes

**BLOQUEIA 1 — Regressão de deploy, classe incompatibilidade entre módulos.** Um worker antigo pode carregar `acoes_disputa` por POST nativo, devolver redirect e carregar posteriormente o módulo novo de tags. O import tardio de `pendentes_a_cobrar` encontra o módulo antigo sem esse símbolo e falha. A inversão do contrato da tag para retorno inteiro resolve a compatibilidade dos templates, mas o teste substitui somente a tag. Incidência efetiva em produção [nao verificado]. Lei do deploy e PRINCÍPIO. `bin/deploy.sh:2-14`, `app/chamados/views.py:1438-1440,1467`, `app/chamados/templatetags/chamados_tags.py:258,265`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-126`, `CLAUDE.md:162-167`.

**BLOQUEIA 2 — Entrega obrigatória de prova, classe RED sem mordida evidenciada.** O placar não apresenta a falha de `test_MORDE_a_recobranca_renova_o_prazo` ao retirar o congelamento. A inteira verde demonstra o controle positivo. O vermelho específico exigido pelo laço permanece [nao verificado]. LEI-AKITA 5. `CLAUDE.md:22-23`, `app/chamados/tests/test_recobrar_questionario.py:42,99-105`, `x_4_placar.txt:1-18`.

### 3. Leitores e legitimidade

| Estado | Resultado do seletor novo |
|---|---|
| Resposta retirada pelo ato, coluna respondida | Excluída. |
| Trilha vazia, coluna com par íntegro | Conservada pela síntese do passivo. |
| Resposta sem ato correspondente | Conservada se vigente na redução. |
| Ato vigente, texto presente, coluna sem instante | Passa pela composta. Produtor desse meio-par em produção [nao verificado]. |

`app/chamados/models.py:4980-4998,5038-5075,5150-5163`, `app/chamados/juizes.py:1967-1971`.

Modal, detalhe e POST da supervisão recebem o seletor corrigido. HTML e API do colaborador herdam a exclusão pela porta do domínio. A API devolve 400 quando falta resposta corrigível. `app/chamados/templatetags/chamados_tags.py:258-278`, `app/chamados/models.py:2781-2813`, `app/chamados/views.py:1375,1473-1479`, `app/api/views.py:2649-2661`.

A inversão da rq7 preserva a recusa do C1 e exige contador zero, foto idêntica e atos intactos. O controle existente produz resposta posterior à reabertura e uma segunda reabertura legítima. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:241-264`, `app/chamados/tests/test_saida_noturna_c56_ancora.py:169-187`.

### 4. Travas e escritores

- Supervisão relê eleição, dono, pendentes e corrigíveis sob C→D→Ch. Colaborador relê fechamento, contador, disponibilidade e interseção das corrigíveis. `app/chamados/services/acoes_disputa.py:136-148`, `app/chamados/models.py:2788-2819`.
- Resposta e atos são gravados pelo serviço de resposta. A retirada fotografa e limpa pelo escritor único. Materialização e via passam pelas portas do modelo. `app/chamados/services/disputa_emissao.py:1700-1740,1834-1892`, `app/chamados/models.py:3802,4067-4103`.
- Situação cadastral é gravada pelo desligamento e consultada novamente pelo escritor de reabertura. A tranca é publicada pelo fechamento, com memo do juiz condicionado à aquisição da trava. `app/colaboradores/services/desligamento.py:230-250`, `app/chamados/services/disputa_emissao.py:1850-1855`, `app/ponto/services/fechamento.py:1771-1823`, `app/chamados/juizes.py:1234-1290`.
- A recobrança de produção tem um chamador, dentro do `atomic`. O token é lido pelo envio e o prazo gravado pela sua porta. Censo exaustivo dos demais escritores cadastrais [nao verificado]. `app/chamados/views.py:1472-1499`, `app/chamados/fcm_utils.py:101-106`, `app/chamados/models.py:627-643`.

### 5. Mordida e produção

RED7, N1 e N2 apresentam falhas compatíveis com os contraexemplos de seleção e contagem residual. M1–M4 atingem precedência, vitalidade, cobrança e escritor zero. M5–M6 atingem carga e cache. M7–M9 atingem leitura composta e disputa preterida. M10–M12 atingem FCM e contrato de render. M13 atinge a preservação das corrigíveis. A causa exata de cada morte, especialmente os erros de M8, M11 e do RED integral, fica [nao verificado] sem as mutações literais e os tracebacks. `x_4_placar.txt:2-18`.

Inteira fornecida: 20.970 testes, zero vermelhos, Ruff zero. `x_5_volta.txt:1`. [nao verificado]

O controle da validada sem materialização reproduz o predicado das 45 perguntas em 18 colaboradores e prova a preservação seguida de reabertura legítima. A sonda encontrou zero divergências booleanas ato × coluna e 311 disputas mistas. Dano financeiro efetivo [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:387-411`, `mede.py:14-28` (anexo).

### 6. Fila preservada do laço

- **F1:** mensagem de disputa sem perguntas quando todas estão respondidas e protegidas. `app/chamados/views.py:1499`.
- **F2:** residual de desligado com pergunta pendente viva. Produtor normal [nao verificado]. `app/chamados/services/acoes_disputa.py:114-118`.
- **F3:** troca de uma corrigível por outra mantendo a quantidade anunciada. `app/chamados/views.py:1473-1478`.
- **F4:** push enviado antes de eventual falha na gravação do prazo. Ocorrência [nao verificado]. `app/chamados/services/disputa_emissao.py:2015-2028`.
- **F5:** reabertura integral anuncia notificação mesmo sem token. `app/chamados/views.py:1508-1521`, `app/chamados/fcm_utils.py:104-106`.

Verificação somente por leitura. Excedi o teto solicitado de comandos durante o censo. Execução independente dos testes [nao verificado]. [nao verificado]

## 20/12 17:37 · sessao 9959d32c3a57 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: fechar os terminais transitivos e conferir as fronteiras dos atomics herdados | onde: app/escala/services/cadastro_tipo.py:309,342-372; app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222

# MAPA-TRAVAS — Cobertura dos escritores

Hash informado: `72b4c4691afdf64a6b251ba2bb031d450b4493fe`. Identidade independente pelo Git [nao verificado].

**Resultado:** foram examinadas as 24 famílias pendentes da seção 1. Foram encontrados escritores adicionais que repetem inversões já registradas na síntese, especialmente na propagação de TipoEscala e na composição de pautas. `app/escala/services/cadastro_tipo.py:342-372`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222`.

A certificação até a última trava de todos os ramos permanece incompleta. [nao verificado]

Leitura realizada em 16 comandos, distribuídos entre quatro leitores. Nenhum arquivo criado, editado ou apagado.

## 1. Tabela única dos escritores

Convenções:

- **N** = `select_for_update(no_key=True)`.
- **F** = `select_for_update()` em modo `FOR UPDATE`.
- **U**, **I**, **X** = UPDATE, INSERT e DELETE, respectivamente.
- **FK** = referência ao pai na escrita. Modalidade e instante efetivo da aquisição no banco implantado [nao verificado].
- **EV** = EventoCelula. Seus identificadores de célula e colaborador são campos inteiros. `app/escala/models.py:2018-2020`.
- Para atendimento, uso a precedência C → D → Ch → Q escrita na síntese. D/Ch/Q → C caracteriza sua inversão. `app/chamados/models.py:3277-3339`.

A coluna de concorrência descreve caminhos estruturalmente possíveis. A simultaneidade efetiva em produção é [nao verificado] para todas as linhas.

| Escritor | Sequência encontrada | Inverte? Qual par? | Relê sob trava? | Concorre com quem? | Arquivo:linha e pendência |
|---|---|---|---|---|---|
| **1. `chamados/models.py`** | Q SAVE → EV I. Registro de decisão exige C previamente adquiridos → Q U → DecisaoPergunta I, FK Q → EV I. Fechamento de beco por `on_commit`. | Inversão adicional nas projeções examinadas [nao verificado]. | A exigência de C existe. Releitura integral do cadastro [nao verificado]. | Pessoa e consumidor cron. | `app/chamados/models.py:4338-4376,5291,5328-5354`, `app/chamados/signals.py:252-291`. D.save aciona materialização em `:160-181`. Deleções e última trava dessa materialização abertas. |
| **2. `chamados/services/declaracao_texto.py`** | Atomic → universo transitivo de C N → D F → Ch F → Q F → emissão ou costura → Q I/U → decisão I → EV I. | Segue a ordem de atendimento no ramo examinado. | Sim, reconfirma crescimento do universo, dono, contexto e juízo. | Pessoa × pessoa, consumidor de atendimento. | `app/chamados/services/declaracao_texto.py:353-403,685-709`, `app/chamados/services/disputa_emissao.py:1050-1129,1654-1740`. Ressuscitação, nota terminal e atomic externo da validação administrativa `:745-748` abertos. |
| **3. `chamados/services/regularizacao_ext.py`** | Regularização U → entrada do materializador. Dentro do atomic próprio: C N → D/Ch/Q F → Batida F e X/U, ou Batida I com FK C → itens U → regularização U → nota/transição. | C × RegularizaçãoExterna continua candidato. Retenção do primeiro UPDATE [nao verificado]. | Relê disputa, itens e universo. Cadastro e estado da regularização recebida [nao verificado]. | DP × DP, API × DP e alterações de batida. | `app/chamados/services/regularizacao_ext.py:104-125,139-209,367-368`, `app/ponto/registro_batida.py:222-225,348,380,435,442`. Entradas `app/chamados/views_regularizacao.py:201-221`, `app/api/views.py:2941-2963`, `app/api/views_core.py:1276-1298`. Atomic herdado aberto. |
| **4. `chamados/services/fio.py`** | Costura: C N → D/Ch/Q F no ramo colisão → Q U com FK Ch/CD → EV I. Rechaveamento: C → D → Q → Q U. Migração reúne todos C antes de D/Ch/Q. | Aquisição de C novo depois de Q na migração examinada [nao verificado]. | Sim, nas reconferências de dono, destino e crescimento do universo. | Pessoa × pessoa, processamento de atendimento. | `app/chamados/services/fio.py:1045-1051,1185-1222,1258-1268,1343-1378,2624-2638`. Reuso e terminais de todos os chamadores abertos. |
| **5. `chamados/services/materializacao.py`** | Resposta-escape cria A antes do atomic individual das irmãs. Depois C N → releitura → Q U. Plantio validado: C N → D/Ch/Q F → materialização. | A síntese já registra C → E no passivo que chega à REGEN. Última trava do plantio examinado [nao verificado]. | Relê pergunta, dono e grupo no plantio. Releitura antes da primeira criação de A [nao verificado]. | Pessoa × processamento de ausência e grade. | `app/chamados/services/materializacao.py:1126-1134,1163-1205,2353-2368,2478-2493`, `app/chamados/services/passivo_validado.py:431-449,542-551`. `_materializar_uma` e atomic externo abertos. |
| **6. `chamados/reconciliador.py`** | Financeiro: EV F → recálculo mensal → FM F quando alcançado → baixa EV U. Ramo guardado do recálculo pode adquirir E N → C N antes de FM. | EV × C continua candidato. Sentido contrário sobre o mesmo EV [nao verificado]. | Cadastro integral [nao verificado]. Há releitura de empresa no ramo guardado. | Cron consumidor × alteração de competência. | `app/chamados/reconciliador.py:1753-1765`, `app/ponto/services/fechamento.py:1106-1138,1192`, `app/ponto/portas/celula.py:1522`. Cron em `app/config/crons.py:429`. |
| **7. `chamados/services/vinculos.py`** | C N → Ch F → Ch U com referência FK CD. | Segue a precedência de atendimento nesse ramo. | A condição de apontamento é testada antes do atomic. Reconfirmação sob trava [nao verificado]. | Pessoa × consumidor de atendimento. | `app/chamados/services/vinculos.py:93-101`, `app/chamados/models.py:529-540`. Chamadores em `app/chamados/services/rejuncao.py:107`, `app/chamados/services/celula_carimbada.py:109`. Cascatas abertas. |
| **8. `reatar_beco_folga_ao_limbo`** | C N → Ch F → costura → Q U, FK Ch → possível EV I. | A aquisição nova de D depois de Ch depende do ramo com `data_evento`, ausente nessa chamada. | Relê a fila e o destino. | Comando × atendimento. | `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-118`, `app/chamados/services/limbo_folgas.py:218-239`, `app/chamados/services/fio.py:1045-1051,1190,1210-1222,1261`. Estados legados e reversão abertos. |
| **9. `relavrar_via_i6`** | Q SAVE → possível EV I condicionado aos campos alterados → fechamento de beco por `on_commit`. | Ordem anterior ao SAVE e retenção de C no lote [nao verificado]. | [nao verificado]. | Comando × julgamento de atendimento. | `app/chamados/management/commands/relavrar_via_i6.py:101-102`, `app/chamados/signals.py:252-291`. Campos efetivamente alterados e último escritor abertos. |
| **10. `colaboradores/admin.py`** | Empresa SAVE/U. Posto e Colaborador estão em admin somente leitura. Device SAVE, FK C → signal de onboarding → C U, podendo passar pela geração de matrícula. | C × C da matrícula é mecanismo conhecido. Inversão adicional no admin [nao verificado]. | Empresa e cadastro de Device sob trava [nao verificado]. | Pessoa × cadastro e onboarding. | `app/colaboradores/admin.py:8-19,33,48,75,92-97`, `app/core/admin.py:59-75`, `app/colaboradores/models.py:172-175,875-877,946-948`, `app/colaboradores/signals.py:105-119`. DELETE herdado de Empresa aberto. |
| **11. `colaboradores/services/vinculo.py`** | V U/I, FK C/P/TipoEscala → V U da cópia → V F → FolgaDia X/I, FK V/calendário → REGEN → E N/C N condicionais → CD U ou CD F futura. | **V → C**, além de V → E. Confirma caminhos já conhecidos. | Relê V na foto. C do aceite somente depois das escritas anteriores. | Pessoa × desligamento, foto cron e efeito de batida. | `app/colaboradores/services/vinculo.py:180-199,244-329,425,669`, `app/escala/folgas.py:173-176,209-213,231-234,308-314`, `app/ponto/portas/celula.py:278-279,356`, `app/ponto/services/cadastro_futuro.py:32`. `_nasce_pela_marca` e cascatas de `app/escala/signals.py:72-204` abertas. |
| **12. `colaboradores/services/pos_vinculo.py`** | Quando chamado no atomic do executor: V U/I herdado → julgamento que adquire C → CD → fechamento de adesão/transição. | **V → C**, no caminho que conserva V até a reconciliação. | CD relida. C recebido anteriormente. | Pessoa × cadastro, julgamento e cron. | `app/colaboradores/services/vinculo.py:198,313,373`, `app/colaboradores/services/pos_vinculo.py:48-51,80,96`, `app/ponto/services/cartorio.py:1093-1102`. Fronteiras da view e do signal de batida abertas. |
| **13. `colaboradores/services/colaborador.py`** | Escritas guardadas: C N → C U. Edição integral sem matrícula pode conservar C(A) → C(B) N da maior matrícula → C(A) SAVE. Sem atomic externo, a aquisição de B pode terminar antes do SAVE de A. | C × C já conhecido na síntese. | Relê situação e maior matrícula nos respectivos ramos. Releitura integral dos demais campos [nao verificado]. | Pessoa × pessoa, onboarding de batida e cron de desligamento. | `app/colaboradores/services/colaborador.py:72-91,126-181`, `app/colaboradores/models.py:423-439`, `app/colaboradores/signals.py:87-119`, `app/chamados/signals.py:302-313`. Inventário de todos os chamadores aberto. |
| **14. `escala/services/cadastro_tipo.py`** | Atomic do wizard → TipoEscala U/I, FK de cadastro → loop V₁ → E₁ N/C₁ N condicionais → CD₁ U → próximo V₂ → possível E₂ N/C₂ N → CD₂. Futuras também adquirem CD F. | **C₁ → E₂ e CD₁ → C₂**, condicionais à propagação de múltiplos donos. | Tipo e vínculos usados de objetos previamente carregados. Releitura integral do universo [nao verificado]. | Wizard/admin × alteração de cadastro e geração de grade. | `app/escala/services/cadastro_tipo.py:142-143,309,342-382`, `app/ponto/portas/celula.py:278-279,356`, `app/ponto/services/cadastro_futuro.py:32`. Última cascata e identidade de linhas concorrentes abertas. |
| **15. `escala/regua_defesa.py`** | V U no atomic de `gravar_regua` → retorno → rejulgamento posterior. Comando de desfazer chama nessa ordem. | V → C na mesma transação do comando [nao verificado]. O atomic próprio de V termina antes da chamada posterior observada. | Decisão usa vínculo carregado anteriormente. | Comando × pessoa, cron de régua × cadastro. | `app/escala/regua_defesa.py:655-691,713-745`, `app/colaboradores/services/vinculo.py:1106-1108`, `app/escala/management/commands/desfazer_corroboracao_regua.py:41-54`, `app/config/crons.py:469`. Atomics externos das outras entradas abertos. |
| **16. `ponto/portas/celula.py`** | REGEN com cobrança: E N → C N → CD I/U, FK C/V. Sem cobrança inicial: CD U → marcador posterior → C N. `salvar_e_emitir`: CD U → EV I → efeito mensal em `on_commit`. | **CD → C**, no ramo de cobrança surgida depois da seleção inicial. Já consta da síntese. | Relê CD em partes da REGEN. Utiliza V recebido. | Pessoa × cron de células × julgamento derivado da batida. | `app/ponto/portas/celula.py:267-285,341-373,1354-1397,1514-1577,1700-1732`, `app/ponto/management/commands/gerar_celulas.py:264`, `app/chamados/services/contexto.py:103`, `app/chamados/models.py:540`. Inventário completo de chamadores aberto. |
| **17. `ponto/services/cartorio.py`** | Cron com `reler_lote`: E N → C N → CD relida → CD U → EV I. Chamadores diretos podem escrever CD sem esse contexto e conservar CD até processamento posterior. | Indício de CD → E/C em lote direto. Alcançabilidade integral [nao verificado]. | Relê CD e V no ramo de lote. Conserva instância de C anteriormente recebida. | Cron × comando de relavra × batida. | `app/ponto/services/cartorio.py:1054-1102,1333-1338,1418-1422,1761,2220-2262`, `app/ponto/management/commands/processar_cartorio.py:61-71`, `app/ponto/management/commands/celula_veredito_velho.py:155-175`. Fechos de fábrica e cluster abertos. |
| **18. `ponto/services/cobertura.py`** | Com substituto: Ordem I com FK C/P/Ch → Pta U → CP U → C/D/Ch. Sem substituto: C/D/Ch → Pta I → CP U. | CP → C e Pta → Ch já conhecidos. Inversão adicional dos cinco pares pedidos [nao verificado]. | Temporalidade e duplicidade são conferidas. Cadastro dos dois colaboradores e posto sob trava [nao verificado]. | Pessoa × atendimento, consumidor e contador cron. | `app/ponto/services/cobertura.py:102-138,280-347`, `app/ponto/models.py:1096,1102,1108,1125,1143`, `app/pautas/services.py:203-211,295-299,390-395`. Identidade final de CP e conjunto completo dos donos abertos. |
| **19. `ponto/services/fechamento.py`** | Ramo guardado E N → C N → FM F → FM SAVE/U → DiaPago X/I, FK C → publicação de pauta da competência. Restauração: FM F → FM U → publicação. | FM × CP continua candidato. Sentido CP → FM [nao verificado]. | Relê empresa. Callback serializado relê C e repete a aquisição quando a empresa mudou. Insumos integrais [nao verificado]. | Pessoa × exportação e efeito mensal da batida. | `app/ponto/services/fechamento.py:613-625,1106-1138,1192,1385,1405,1500,1548,1741-1751,2324-2330`, `app/ponto/services/dia_pago.py:393-395`. Terminal da pauta aberto. |
| **20. `ponto/management/commands/`** | Gerador conserva atomic de REGEN/CD → possível C posterior. Flip atual: C N → Batida F → U. Apagar batida: C N → Batida F → X. Alertas: C N antes de criação de atendimento. | **CD → C** no caminho de regeneração conhecido. C × Batida sobre a mesma linha [nao verificado]. | Flip relê Batida. Gerador utiliza V/C selecionados anteriormente. | Cron de geração, flip e alertas × pessoa e batida. | `app/ponto/management/commands/gerar_celulas.py:264,345-354`, `app/ponto/management/commands/flip_automatico.py:66-83`, `app/ponto/registro_batida.py:347-380,434-442`, `app/ponto/management/commands/processar_alertas_avancados.py:100-130`. Lista integral de x_b5 ausente do dado. |
| **21. `ferias/services.py`** | Remarcação: AG F → PA F → retirada de espelho A → AG U → espelhamento A → PA U. Agendamento novo: PA F → AG I, FK PA → espelho. O espelho pode alcançar E/C e escritas de A. | AG/PA × C permanece candidato. PA × AG já consta da síntese. | Relê AG e PA, saldo e estado. Releitura integral de C e sua empresa [nao verificado]. | Pessoa DP/admin × cadastro e cron de férias. | `app/ferias/services.py:499,575-594,646-657,696-706,724-748`, `app/ferias/models.py:388-394,444-454`, `app/ponto/services/ausencia.py:135-142,1609-1626,1722`. Cascatas terminais de ausência abertas. |
| **22. `folha/porta_export.py`** | Advisory de sessão por schema/competência/empresa. Registro do pedido: MetricaSnapshot I ou F → U. Conclusão: pedido F → carimbo `update_or_create` → pedido U. | Nos escritores diretos examinados, inversão dos cinco pares [nao verificado]. | Relê estado, tentativa e identidade do pedido sob trava. Releitura integral do cadastro durante a medição [nao verificado]. | Clique DP × cron de medição × vigia. | `app/folha/porta_export.py:795-820,949-1002,1055-1068,1108-1121,1131-1133,1206-1234,1269-1281,1456-1462`. Leitores transitivos de `medir` e terminal da recusa abertos. |
| **23. `holerite/motor.py` e `servicos.py`** | Publicação em atomic: Lote SAVE/U → H U dos anexos → H I por ordem das páginas, FK C/E/User/Lote → Lote U. Envio: push → possível limpeza de token → H U, repetido na transação de `validar_e_enviar`. | H × C permanece candidato. Ordem efetiva das FKs e escrita terminal do push [nao verificado]. | Seleção, documentos e destinatários preparados anteriormente. Releitura travada de C [nao verificado]. | Pessoa DP × job de publicação/envio e atualização de aparelho. | `app/holerite/motor.py:409,433,469-485,491-511`, `app/holerite/models.py:104-125,173-175`, `app/holerite/servicos.py:109-131,144-156`, `app/config/crons.py:1490-1495`. Limpeza de token e caminhos dos jobs abertos. |
| **24. `pautas/management/commands/`** | Pago × devido: C N → FM F → Pta cabeça I → CP U → Pta filha I, FK cabeça → CP U. Folga exportada usa o mesmo atomic cabeça/filhas. Dia em aberto chama escritas individualmente. `lavrar_pautas`: CP U. | **CP → Pta**, na segunda escrita do atomic composto. Pta → CP também permanece no primeiro passo. | Pago × devido reconfirma hash de FM e existência de Pta. Folga exportada consulta duplicidade antes do atomic. COUNTs antecedem UPDATE CP. | Comando × DP e cron do contador. | `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222,283-294`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-142`, `app/pautas/management/commands/pauta_dia_em_aberto.py:107-143`, `app/pautas/management/commands/lavrar_pautas.py:42-52`, `app/pautas/services.py:203-211,390-395`. Terminais de suporte e trilha abertos. |

## 2. Inversões novas

### 2.1. Novos escritores de pares já conhecidos

Foram encontrados novos caminhos de aquisição invertida. Os pares correspondentes já estão na seção 2 da síntese.

**A. Propagação de TipoEscala pelo wizard**

Sequência 1, plano de folgas:

- E N → C N → V F. `app/escala/views_plano_folgas.py:121-124`.

Sequência 2, propagação de template:

- Atomic exterior do wizard. `app/escala/services/cadastro_tipo.py:142-143`.
- UPDATE de TipoEscala. `app/escala/services/cadastro_tipo.py:309`.
- Primeira regeneração adquire E₁/C₁ condicionalmente e escreve CD₁. `app/escala/services/cadastro_tipo.py:342-356`, `app/ponto/portas/celula.py:278-279,356`.
- A iteração seguinte pode adquirir E₂/C₂ conservando CD₁. `app/escala/services/cadastro_tipo.py:342-356`.

Isso amplia a cobertura dos pares **E × C e C × CD** para a propagação em lote. Interseção concreta de duas transações sobre as mesmas linhas [nao verificado].

**B. Pautas compostas com cabeça e filhas**

Sequência 1:

- Pta I/U → CP U. `app/pautas/services.py:203-211,238-241,390-395`.

Sequência 2:

- Atomic do comando → Pta cabeça I → CP U.
- Conservando CP, inserir Pta filha, com FK para a cabeça → CP U. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222`, `app/pautas/services.py:203-211,390-395`.
- A mesma composição ocorre em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:133-142`.

O par Pta × CP já está na síntese pelo E4B. A nova evidência mostra outro escritor que adquire CP antes das pautas seguintes. Deadlock sobre uma mesma Pta existente [nao verificado].

**C. Reconciliação pós-vínculo**

Sequência 1:

- Desligamento: C N → V U. `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:669`.

Sequência 2:

- Executor mantém atomic → V U/I → reconciliação → julgamento que adquire C. `app/colaboradores/services/vinculo.py:198,313-329,373`, `app/colaboradores/services/pos_vinculo.py:80`, `app/ponto/services/cartorio.py:1093-1102`.

Amplia a cobertura de **C × V** além do aceite tardio registrado na síntese. A última aquisição de atendimento dessa reconciliação [nao verificado].

### 2.2. Candidatos da seção 2.2 que puderam ser delimitados

**D × Ch no reatar beco**

- Ordem central: D F → Ch F. `app/chamados/models.py:3315-3331`.
- Reatar: C N → Ch F → `reapontar_resolvedora` sem `data_evento`. O ramo que adquire D por colisão depende desse parâmetro. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-118`, `app/chamados/services/limbo_folgas.py:237`, `app/chamados/services/fio.py:1190,1210-1222`.

**Resultado:** a aquisição invertida de D no ramo normal do reatar ficou descartada pela condição examinada. Outros chamadores e estados legados [nao verificado].

**C × RegularizaçãoExterna**

- Materializador: C N → regularização U. `app/chamados/services/regularizacao_ext.py:104-115,204`.
- Confirmação: regularização U → chamada do materializador. `app/chamados/services/regularizacao_ext.py:367-368`.

A primeira escrita fica antes do atomic próprio do materializador. Atomic externo conservando essa escrita nas três entradas [nao verificado].

**EventoCelula × C**

- Consumidor financeiro: EV F → recálculo. O recálculo pode chegar a E N → C N quando satisfeita a guarda da competência. `app/chamados/reconciliador.py:1753-1765`, `app/ponto/services/fechamento.py:1106-1138`.
- Escritores sob C podem inserir EV novo. `app/chamados/models.py:5328-5354`, `app/ponto/portas/celula.py:1514`.

O ramo de atendimento do co

[truncado em 20000 de 29626 caracteres]

## 20/12 17:36 · sessao 86abbf3c2065 · - · - · origem=Ronald (tmux)

Fatia 1 conferida e encaminhada ao agente principal, com sonda autônoma, funções reais de seleção e geração, contagens de exposição exportada e interseção observável de atos de cadastro e célula. `app/escala/alimentacao.py:213,240`, `app/ponto/portas/celula.py:341-357`, `app/chamados/services/vigia_fio.py:839-861`.

A ocorrência de deadlock, o dinheiro incorreto efetivamente exportado e o tempo de execução na frota permanecem [nao verificado]. Nenhuma sonda foi executada.

## 20/12 17:35 · sessao 39a645cba6e4 · - · - · origem=Ronald (tmux)

F4 e F5 entregues ao agente principal com código autônomo, assinaturas, trilhas e limites dos universos mensuráveis.

A normalização carece de trilha própria para medir concorrência histórica (`app/colaboradores/services/colaborador.py:164-172`, `app/colaboradores/services/estrutura.py:25-28`). Os lotes de atendimento guardam atos consumados, permitindo medir agrupamentos e interseções observáveis (`app/chamados/views_arquivar.py:146-159`, `app/chamados/models.py:2534-2568`). Esperas, deadlocks, transações abortadas e prejuízo financeiro efetivo permanecem [nao verificado].

## 20/12 17:35 · sessao c102e39504b0 · - · - · origem=Ronald (tmux)

F2 pode medir a geometria atual pelo mesmo juiz da regularização, com `CargaDaJanela.turnos()`, inclusive saídas distintas da gerada, justificativas pendentes com turno fechado e decisões DP coincidentes por justificativa e dia. A trilha `regul_retorno` identifica a passagem pela porta, mas não comprova que houve preenchimento naquele ato. A auditoria é best-effort. `app/ponto/turnos.py:3295-3361`, `app/ponto/services/regularizacao.py:59-66,87-104,141-153`, `app/core/auditoria.py:8-25`.

F3 admite censo dos colaboradores atualmente com matrícula nula ou zero e interseção dos carimbos de atualização com o histórico de adição ao posto. O seletor da matrícula está incorporado ao escritor `Colaborador.save`, cuja execução é proibida. A elegibilidade histórica e a sobreposição das tentativas abortadas permanecem [nao verificado]. `app/colaboradores/models.py:415-439`, `app/colaboradores/views.py:708-718`, `app/colaboradores/services/colaborador.py:126-161`.

A classificação da competência usa `competencia_do_dia_entregue(dia, empresa, memo=None)`. No caso de carimbos administrativos, são dias de eventos, sem prova de impacto na jornada ou no dinheiro. `app/chamados/services/vigia_fio.py:839-861`.

Ambos os blocos completos foram encaminhados ao agente principal. Nenhuma sonda foi executada, nenhum arquivo foi alterado.

## 20/12 17:34 · sessao 6bcc8acef824 · - · - · origem=Ronald (tmux)

**Cobertura parcial das cinco famílias de ponto.** Foram usados quatro comandos de leitura. As cadeias pendentes seguem identificadas abaixo.

| Escritor | Sequência demonstrada | Inversão | Releitura | Situação |
|---|---|---|---|---|
| `ponto/portas/celula.py` | REGEN com cobrança E → C → CD UPDATE/INSERT. Sem cobrança, CD → C pela marcação de órfã. `:267-285,346-373`, `ponto/management/commands/gerar_celulas.py:264`, `chamados/services/contexto.py:103`. Lavra CD UPDATE → EventoCelula INSERT `:1563-1566`, efeito mensal após commit `ponto/services/fechamento.py:2282-2284,2324-2330`. | C/CD já consta na síntese. | CD relida `:285`; V reutilizado `:341-357`. | Chamadores de carimbos e signals integrais [nao verificado]. Fatia 1. |
| `ponto/services/cartorio.py` | Cron E → C → CD UPDATE, relendo seleção `:1073-1102`, `processar_cartorio.py:61-71`. Comando de relavra conserva atomic externo `celula_veredito_velho.py:155-175`, podendo escrever CD e chegar depois às aquisições de E/C `cartorio.py:1418-1422,1761,2206-2262`. | Ramos candidatos CD → E/C, pares já constantes na síntese. Ocorrência da combinação [nao verificado]. | Relê CD no cron e V `:1333-1338`, conserva C recebido `:1054`. | Cadeias de fábrica e cluster `:1170-1180` abertas. Fatia nova de cartório. |
| `ponto/services/cobertura.py` | Ordem INSERT → Pta UPDATE → CP UPDATE → transição de Ch/C; sem substituto, transição → Pta INSERT → CP. `:298,312-347`, `pautas/services.py:203-211,295-299,390-395`. FKs da ordem `ponto/models.py:1096,1102,1108,1125,1143`. | CP/C e Pta/Ch já constantes na síntese. | Cadastro selecionado anteriormente `:280-301`. | Identidade do contador e universo completo [nao verificado]. Fatia 6. |
| `ponto/services/fechamento.py` | Ramo guardado E → C `:1104-1138`. Exportada FM FOR UPDATE `:1192` → FM SAVE `:1385` → DiaPago DELETE/INSERT `ponto/services/dia_pago.py:393-395` → publicação `:1548,613-625`. Restauração FM FOR UPDATE OF self → UPDATE → publicação `:1741-1751`. | FM/CP permanece candidato, terminal `_pauta_da_competencia` [nao verificado]. | Confere empresa `:1133-1138`; callback relê C e reconfirma empresa `:2324-2330`. | Fatia nova financeira. |
| `ponto/management/commands/` | Gerador conserva atomic `gerar_celulas.py:345-354`. Flip usa atomic por batida `flip_automatico.py:66-83`; porta atual C → Batida FOR UPDATE OF self → SAVE `registro_batida.py:347-380`. Alertas avançados C antes de chamado `processar_alertas_avancados.py:100-130`. | C/Batida no sentido contrário sobre mesma linha [nao verificado]. | Batida relida `registro_batida.py:348,358-364`. | Lista x_b5 ausente, cascatas de comandos abertas. Fatias 1 e 5 e nova de cartório. |

Concorrência estrutural com cron demonstrada em `app/config/crons.py:398,404,467,671,756`, e com efeitos de batida em `app/ponto/registro_batida.py:267-277`, `app/ponto/signals.py:97-114,168-171`. Simultaneidade em produção [nao verificado].

**Nenhum par novo confirmado neste bloco.** Cinco famílias parcialmente conferidas, cinco ainda abertas quanto à última trava. A FK efetiva e seu instante no banco implantado [nao verificado].

## 20/12 17:34 · sessao ec8f1b77a5db · - · - · origem=Ronald (tmux)

Bloco dos nove escritores de chamados examinado em quatro comandos de leitura. Todas as nove famílias conservam alguma pendência transitiva [nao verificado].

Principais conclusões:

- `reatar_beco_folga_ao_limbo` adquire C → Ch antes da costura. A chamada não fornece `data_evento`, deixando inalcançável nesse ramo a aquisição adicional de D por colisão. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-118`, `app/chamados/services/limbo_folgas.py:237`, `app/chamados/services/fio.py:1190,1210-1222`.
- A confirmação externa grava a regularização antes do atomic próprio do materializador. A conservação dessa primeira trava pelos três chamadores permanece [nao verificado]. `app/chamados/services/regularizacao_ext.py:104,110-115,204,367-368`.
- O consumidor financeiro segura EventoCelula em `FOR UPDATE` durante o recálculo mensal. A sequência contrária sobre a mesma linha permanece [nao verificado]. `app/chamados/reconciliador.py:1753-1765`.
- Declaração de horário adquire antecipadamente o universo transitivo dos donos, disputas, chamados e perguntas, reconfirmando crescimento. `app/chamados/services/declaracao_texto.py:353-374`, `app/chamados/services/disputa_emissao.py:1050-1129`.
- Os saves de Pergunta podem emitir outbox no mesmo atomic, enquanto o fechamento de beco é agendado após commit. `app/chamados/models.py:4343-4347,5322-5354`, `app/chamados/signals.py:252-291`.

Nenhum novo ciclo sobre as mesmas linhas ficou comprovado neste bloco. Simultaneidade em produção [nao verificado]. Os detalhes das nove famílias foram enviados ao agente principal.

## 20/12 17:33 · sessao 1be4b83fa937 · - · - · origem=Ronald (tmux)

Conferi os seis itens do bloco cadastro em quatro comandos. Permanecem seis famílias parcialmente abertas, incluindo deleções herdadas, FKs e cascatas finais [nao verificado].

- **Admin:** Posto e Colaborador são somente leitura. `app/colaboradores/admin.py:33,48`, `app/core/admin.py:59-75`. Empresa permite edição e salva após normalizar CNPJ. `app/colaboradores/admin.py:8-19`, `app/colaboradores/models.py:172-175`.
- **Vínculo:** confirmado o caminho V UPDATE → V FOR UPDATE → DELETE/INSERT FolgaDia → REGEN → E/C condicionais → CD. `app/colaboradores/services/vinculo.py:191,313-330`, `app/escala/folgas.py:174,209-213,231-234,308-314`, `app/ponto/portas/celula.py:278-279,356`. Inversões já relacionadas na síntese. Fatia 1.
- **Pós-vínculo:** julgamento e fechamento de adesão ocorrem sob a transação herdada quando chamados pelo executor de vínculo. `app/colaboradores/services/vinculo.py:198,373`, `app/colaboradores/services/pos_vinculo.py:48-51,80,96`. Fatia 1.
- **Colaborador:** aquisição da maior matrícula pode terminar antes do SAVE quando inexiste atomic exterior. `app/colaboradores/models.py:427-439`. Fatia 3.
- **TipoEscala:** atomic conserva a escrita do template durante propagação por múltiplos donos. `app/escala/services/cadastro_tipo.py:142,309,342-372`. Possíveis aquisições novas de E/C depois de C/CD de outro dono. Identidade das linhas e conflitos de FK [nao verificado]. Fatia 1.
- **Régua:** comando de desfazer chama o rejulgamento após retorno da função que efetua UPDATE de V em atomic próprio. `app/escala/management/commands/desfazer_corroboracao_regua.py:41-54`, `app/colaboradores/services/vinculo.py:1106-1108`, `app/escala/regua_defesa.py:717-723`. Retenção de V pelo comando até C [nao verificado]. Fatia 1.

Nenhum novo par conflitante integralmente comprovado neste bloco. Simultaneidade em produção [nao verificado].

## 20/12 17:30 · sessao 72015ee29732 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: fechar a cobertura dos escritores e conferir a minuta de ordem antes de autorizar as fatias | onde: app/colaboradores/services/vinculo.py:313,425; app/ponto/portas/celula.py:267-279; app/ponto/services/regularizacao.py:87-116

# MAPA-TRAVAS — Síntese e minuta de contrato

Hash informado: `72b4c4691afdf64a6b251ba2bb031d450b4493fe`. Identidade independente pelo Git [nao verificado].

**Parecer: há fundamento estrutural para a MAPA-TRAVAS.** A ordem de atendimento e a ordem de entrega da folha já existem. Há escritores de cadastro e ponto que adquirem linhas antes de entrar nessas ordens, permitindo esperas circulares e decisões baseadas em cadastro anterior. `app/chamados/models.py:3239-3340`, `app/folha/export.py:599-618`, `app/colaboradores/services/vinculo.py:313-425`.

A conclusão da ENTRADA-DE-OBRA por fatia depende da medida de colaboradores, dias e dinheiro efetivamente atingidos. O dado fornecido ainda não contém essas medidas. `CLAUDE.md:233-238`.

Entrega parcial dentro dos 14 comandos. Nenhum arquivo foi criado, editado ou apagado.

## 1. Cobertura

A lista fechada de todos os escritores ainda sem leitura até a última trava **não pôde ser certificada**. Os anexos omitem as tabelas integrais dos escritores e registram lacunas transitivas. [nao verificado]

A lista abaixo delimita as pendências identificadas que ainda precisam entrar no censo. Inclui escritores localizados nos anexos e cadeias cuja conferência nesta consolidação ficou incompleta.

| Escritor ou família | O que falta conferir |
|---|---|
| `app/chamados/models.py` | Escritores terminais de DisputaSupervisao e PerguntaDisputa, incluindo saves, deleções e projeções posteriores ao registro da decisão. `:4338-4376,5305-5358` |
| `app/chamados/services/declaracao_texto.py` | Chamadas até o escritor terminal e universo inicial de donos. [nao verificado] |
| `app/chamados/services/regularizacao_ext.py` | Atomic externo das três entradas de confirmação e relação entre UPDATE inicial e materialização. `:359-368` |
| `app/chamados/services/fio.py` | Aquisições de novos donos durante costura, reuso e migração. `:1093-1111,2626-2627` |
| `app/chamados/services/materializacao.py` | Escritores de ausência e batida anteriores ou posteriores à aquisição do universo de plantio. `:1123-1183,2347-2368` |
| `app/chamados/reconciliador.py` | Travas alcançadas pelo consumidor financeiro depois de travar EventoCelula. `:1753-1762` |
| `app/chamados/services/vinculos.py` | Releitura da condição de apontamento de célula na transação escritora. `:96-101` |
| `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py` | Aquisição posterior de Disputa depois do chamado pai. `:110-112` |
| `app/chamados/management/commands/relavrar_via_i6.py` | Signals disparados pelos saves de Pergunta durante o lote. `:101-102` |
| `app/colaboradores/admin.py` | Escritores herdados do admin de Empresa e Posto e seus signals. [nao verificado] |
| `app/colaboradores/services/vinculo.py` | Ordem interna de `_copiar_folga_padrao`, `_nasce_pela_marca` e demais cascatas disparadas por save de vínculo. `:314,330,1148-1154` |
| `app/colaboradores/services/pos_vinculo.py` | Fronteira transacional de todos os chamadores da reconciliação. `:80` |
| `app/colaboradores/services/colaborador.py` | Chamadores completos das escritas parciais, matrícula e signals de aparelho. `:126-181` |
| `app/escala/services/cadastro_tipo.py` | Atomic completo do wizard e universo Empresa/Colaborador/TipoEscala da propagação. `:309-372` |
| `app/escala/regua_defesa.py` | Escrita da régua seguida de rejulgamento sob travas herdadas. `:684-691,723` |
| `app/ponto/portas/celula.py` | Todos os chamadores de `salvar_e_emitir`, `lavrar_veredito`, carimbos e julgamento posterior às reescritas. `:465-470,1557-1577` |
| `app/ponto/services/cartorio.py` | Ramos diretos de `julgar_colab` sem o contexto da seleção unitária. `:1064-1102` |
| `app/ponto/services/cobertura.py` | Seletores das pautas a confirmar, identidade do contador e conjunto completo dos donos dos chamados. `:312-327` |
| `app/ponto/services/fechamento.py` | Publicação do movimento exportado e efeitos sobre Pauta, DiaPago e contador. `:613-625,1750-1751` |
| `app/ponto/management/commands/` | Escritores indiretos dos comandos de detecção, reconciliação, relavra e reparação enumerados em x_b5. [nao verificado] |
| `app/ferias/services.py` | Materialização do espelho depois das travas de período e agendamento, cruzada com os escritores de cadastro. `:724-748` |
| `app/folha/porta_export.py` | Aquisições transitivas da medição e da publicação da porta de exportação. `:970-1068` |
| `app/holerite/motor.py` e `app/holerite/servicos.py` | Ordem das FKs e dos colaboradores no envio e publicação em lote. `app/holerite/motor.py:424-511`, `app/holerite/servicos.py:110-156` |
| `app/pautas/management/commands/` | Escritores de pautas compostas que conservam o contador enquanto produzem outras pautas. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-220` |

Também falta certificar as escritas implícitas das FKs, inclusive o instante em que as constraints são verificadas no banco implantado. [nao verificado]

## 2. Inversões

Abreviações utilizadas:

- E = Empresa, C = Colaborador, V = EscalaColaborador, P = Posto, CD = CelulaDia.
- D = DisputaSupervisao, Ch = ChamadoColaborador, Q = PerguntaDisputa.
- J = Justificativa, A = Ausencia, FM = FechamentoMensal.
- Pta = Pauta, CP = ContadorPauta.
- PA = PeriodoAquisitivo, AG = AgendamentoFerias.

A trava central de C é `FOR NO KEY UPDATE`. As de D, Ch e Q são `FOR UPDATE`. A trava de E também é `FOR NO KEY UPDATE`. `app/chamados/models.py:3304,3315,3331,3338`, `app/folha/export.py:612`.

### 2.1. Tabela única de pares conferidos

Cada linha agrupa as portas com o mesmo par de entidades. A concorrência indicada é a possibilidade estrutural extraída do código. Execução simultânea efetiva em produção [nao verificado].

| Par | Sequência 1 | Sequência 2 | Mesmas linhas? | Concorrência possível | Resultado possível hoje |
|---|---|---|---|---|---|
| **E × C** | Plano de folgas: E → C, `app/escala/views_plano_folgas.py:121-123`; fechamento por evento: `app/ponto/services/fechamento.py:2324-2325` | Declaração de folga: C, `app/ponto/services/declarar_dia.py:190` → relavra, `app/escala/folgas.py:358,308-311` → E, `app/ponto/portas/celula.py:278`. Também normalização: UPDATE C → UPDATE E, `app/colaboradores/management/commands/normalizar_identificadores.py:106-112` | Sim, mesma empresa e colaborador | Pessoa × pessoa; pessoa × processamento derivado de batida; comando × pessoa | Espera circular e possível aborto de uma transação. A relavra de folga depende de cobrança viva. |
| **E × V** | Plano: E → V, `app/escala/views_plano_folgas.py:121-124` | Foto de folgas: V `FOR UPDATE`, `app/escala/folgas.py:174` → relavra, `:231-234,308-311` → E, `app/ponto/portas/celula.py:278`. Propagação da marca também segue V UPDATE → E, `app/colaboradores/services/vinculo.py:930,943` | Sim, mesmo vínculo e sua empresa | Pessoa × cron de foto, declarado em `app/config/crons.py:466`; pessoa × aplicação de marca | Deadlock possível no ramo com cobrança viva. |
| **C × V** | Desligamento: C, `app/colaboradores/services/desligamento.py:158` → fechamento do vínculo, `:232`, `app/colaboradores/services/vinculo.py:890-892,669` | Vínculo com aceite: V UPDATE, `app/colaboradores/services/vinculo.py:313` → C, `:411-425,57`. Marca e sync: V UPDATE `:930` → E → C, `:943`, `app/ponto/portas/celula.py:278-279`. Encerramento: V UPDATE `:873` → signal `app/escala/signals.py:72-75` → C | Sim | Pessoa × pessoa; pessoa × cron de desligamento, `app/config/crons.py:481`; comando × cron | Espera circular. A releitura tardia do aceite ainda pode recusar um desligado, mas ocorre depois da aquisição de V. |
| **C × CD** | Editar dia: C → CD `FOR UPDATE`, `app/ponto/portas/celula.py:728,737`. Desligamento: C → V → CD futura, `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:669,690`, `app/ponto/services/cadastro_futuro.py:31-33` | Vínculo futuro com aceite: CD `FOR UPDATE`, `app/colaboradores/services/vinculo.py:364-366`, `app/ponto/services/cadastro_futuro.py:54-57,32` → C, `app/colaboradores/services/vinculo.py:411-425,57`. Outro ramo: CD UPDATE, `app/ponto/portas/celula.py:356` → marcador de cobrança `:373` → `app/ponto/management/commands/gerar_celulas.py:264` → C, `app/chamados/services/contexto.py:103`, `app/chamados/models.py:540` | Sim. Segundo ramo exige que uma cobrança elegível apareça depois da consulta inicial | Pessoa × pessoa; pessoa × regeneração automática | Deadlock possível. Separadamente, regeneração desprotegida pode usar cadastro antigo e gravar DNA incorreto, `app/ponto/portas/celula.py:268-285,341-357`. |
| **E × CD** | Regeneração com cobrança: E → CD UPDATE, `app/ponto/portas/celula.py:278,356` | REGEN sem cobrança inicial: CD UPDATE `:356` → recálculo no atomic externo, `app/ponto/portas/regen_exportada.py:271-286` → tentativa de E, `app/ponto/services/fechamento.py:1106-1127` | Condicional. A guarda da competência pode eliminar o segundo pedido de trava | Pessoa × regeneração | Espera circular se o recálculo alcançar efetivamente E. Alcançabilidade na mesma competência guardada [nao verificado]. |
| **C × J** | Envio de justificativa: C → D → Ch → J `FOR UPDATE`, `app/ponto/services/justificativa.py:71-73,132-134`; aprovação DP: `:319,332-335` | Regularização de órfão: J UPDATE, `app/ponto/services/regularizacao.py:87-104` → criação de ausência, `:116`, `app/ponto/services/ausencia.py:788,503,125` → C. O signal de J também alcança o cartório, `app/ponto/signals.py:197-204,114`, `app/ponto/services/cartorio.py:1093-1100` | Sim, mesma justificativa pendente do mesmo colaborador | Colaborador × DP | Deadlock possível. A regularização também pode repor `pendente` a partir de uma justificativa anteriormente lida. |
| **C × C** | Edição integral: C(A), `app/colaboradores/services/colaborador.py:159,90` → C(B), maior matrícula, `app/colaboradores/models.py:429-438` | Adicionar ao posto: C(B) pela matrícula → UPDATE C(A), `app/colaboradores/views.py:708-710`, `app/colaboradores/services/colaborador.py:130-136`, `app/colaboradores/models.py:436-439` | Sim, se A ainda estiver sem matrícula e B for o mesmo gerador | Pessoa × pessoa | Deadlock possível. Existência dessa população em produção [nao verificado]. |
| **C × User** | Desligamento: C → User UPDATE, `app/colaboradores/services/desligamento.py:158,231`, `app/core/credenciais.py:114` | Regenerar senhas: User UPDATE → C UPDATE, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`, `app/core/credenciais.py:55-57`, `app/colaboradores/services/colaborador.py:136` | Sim, mesmo usuário e colaborador | Comando × cron de desligamento | Deadlock possível se o acesso precisar ser desligado. |
| **C × D** | Desligamento: todos C → todas D, `app/colaboradores/services/desligamento.py:157-179`, `app/chamados/models.py:3304,3315` | Revalidação pelo posto: C₁ → D₁ → Ch₁ → Q₁ → C₂, `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:2516-2524` | Pode haver interseção entre os donos e disputas | Pessoa × pessoa ou cron | Deadlock se os universos cruzarem. Interseção real [nao verificado]. |
| **C × Ch** | Desligamento: todos C → todos Ch, `app/colaboradores/services/desligamento.py:157-179`, `app/chamados/models.py:3304,3331` | Arquivamento em lote: C₁ → Ch₁ → C₂ → Ch₂, `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170`, `app/chamados/models.py:540` | Possível entre donos e chamados do mesmo lote | Pessoa × pessoa ou cron | Deadlock possível. A interseção e a ordenação concreta de dois lotes [nao verificado]. |
| **P × V** | Aplicar marca: P `FOR NO KEY UPDATE` → V UPDATE, `app/colaboradores/services/feriado_do_posto.py:366-372`, `app/colaboradores/services/vinculo.py:930` | Criação de vínculo: INSERT V → FK P, `app/colaboradores/services/vinculo.py:317-329`, `app/escala/models.py:1009` | Mesmo P. O V inserido é novo | Pessoa × pessoa ou cron | O ciclo histórico com P `FOR UPDATE` foi tratado. O `KEY SHARE` da FK é compatível com o modo atual de P, conforme `app/colaboradores/services/feriado_do_posto.py:321-324`. |
| **PA × AG** | Exclusão: PA `FOR UPDATE` → DELETE AG, `app/ferias/services.py:888-894,499`, `app/ferias/models.py:451-454` | Cancelar, remarcar e confirmar: AG `FOR UPDATE` → PA `FOR UPDATE`, `app/ferias/services.py:646-650,669,724,904,922` | Sim nominalmente. A exclusão recusa AG ativo e as outras portas recusam AG cancelado | Pessoa × pessoa | A guarda de estado elimina o ciclo direto demonstrável entre esses ramos. `app/ferias/services.py:889-891,647-654`, `app/ferias/models.py:305-308`. |
| **Pta × CP** | INSERT ou UPDATE Pta → UPDATE CP, `app/pautas/services.py:203-211,238,270,295,317,392` | E4B: CP `FOR UPDATE` → advisory → INSERT Pta, `app/chamados/services/fecho_runtime.py:130-142,92`, `app/pautas/services.py:375` | Mesmo CP do DP, quando o destinatário coincide. Pta do E4B é linha nova | Pessoa × máquina; cron de contador em `app/config/crons.py:417` | Espera pelo CP. Deadlock sobre a mesma Pta [nao verificado]. Há possibilidade independente de contador obsoleto gravado em silêncio, pois os COUNTs antecedem o UPDATE. `app/pautas/services.py:390-395`. |
| **Pta × Ch** | Cobertura passada com substituto: UPDATE Pta → transição Ch, `app/ponto/services/cobertura.py:312-327`, `app/pautas/services.py:295` | Sem substituto: transição Ch → INSERT Pta, `app/ponto/services/cobertura.py:318-347`, `app/pautas/services.py:203` | Mesmo dia e titular, mas Pta nova no segundo ramo | Pessoa × pessoa | Inversão de entidades demonstrada. Ciclo sobre a mesma linha de Pta [nao verificado]. |
| **CP × C** | Cobertura com substituto: UPDATE Pta → CP → transição de Ch que adquire C, `app/ponto/services/cobertura.py:312-327`, `app/pautas/services.py:295-299,392`, `app/chamados/models.py:325-337` | Cobertura sem substituto: C na transição → Pta de supervisão → CP, `app/ponto/services/cobertura.py:318-347`, `app/pautas/services.py:203-211,392` | A identidade departamental das pautas fechadas no primeiro ramo [nao verificado] | Pessoa × pessoa | Deadlock possível se disputarem o mesmo CP e C, conservando as travas em ambos os atos. |

### 2.2. Candidatos que ficam fora da tabela de inversões confirmadas

| Candidato | O que falta |
|---|---|
| V × CD por FK | V `FOR UPDATE` → CD está em `app/escala/folgas.py:668-671`. CD → FK V está em `app/ponto/portas/celula.py:352-356`, `app/escala/models.py:1850-1854`. Falta estabelecer a aquisição efetiva de `KEY SHARE` do mesmo vínculo durante a reescrita. [nao verificado] |
| Ch × J | Regularização escreve J e depois chama `ch.analisar()`, `app/ponto/services/regularizacao.py:104,135`. Falta fechar a chamada de `analisar` até a trava de Ch. [nao verificado] |
| C × RegularizaçãoExterna | Materializador adquire C antes de UPDATE da regularização, enquanto confirmação escreve a regularização antes de chamar o materializador. Falta atomic externo dos três chamadores, `app/chamados/services/regularizacao_ext.py:110,204,367-368`. [nao verificado] |
| D × Ch | Reatar beco depois de travar chamado pai. Falta a aquisição de uma D nova na mesma transação. [nao verificado] |
| A × TipoAusencia | A precede a validação travada do catálogo, `app/ponto/services/ausencia.py:541-564`. A aquisição inversa de A pelo escritor de tipo [nao verificado]. |
| AG/PA × C | Remarcação trava AG e PA e chega à aquisição dos donos, `app/ferias/services.py:724,742`, `app/ponto/services/ausencia.py:1722`. O sentido inverso [nao verificado]. |
| FM × CP | Publicação financeira posterior à trava do mensal e eventual caminho inverso [nao verificado]. |
| EventoCelula × C | A etapa financeira conserva EventoCelula no próprio atomic. A sequência contrária sobre a mesma linha do evento [nao verificado]. |
| C × Batida | O flip antigo tinha ordem invertida segundo x_b5. A implementação atual e os dois sentidos restantes [nao verificado] nesta consolidação. |
| C × Holerite | Faltam os modos das FKs e a ordem integral dos lotes. [nao verificado] |

### 2.3. Quais já derrubaram obra

O anexo x_d classifica **85 laudos causais, 80 defeitos distintos e 92 incidências por porta**, dos quais 10 defeitos seriam interceptados pela guarda existente de Colaborador e 33 dependem de ordem interentidades. São resultados fornecidos pelo anexo x_d, tabela 2.1. Numeração dos laudos originais [nao verificado].

| Classe | Obras bloqueadas segundo x_d | Situação na cópia conferida |
|---|---|---|
| C → E na declaração de folga | FT ft5, ORF or8_b | Caminho ainda presente. `app/ponto/services/declarar_dia.py:190-193`, `app/ponto/portas/celula.py:278` |
| C → E na reparação do passivo | INTERV c1, c3 | O plantio segura C antes da REGEN, que pode solicitar E. `app/chamados/services/passivo_validado.py:431-449,542-551`, `app/chamados/services/materializacao.py:2353`, `app/ponto/portas/celula.py:278` |
| V → E/C na correção retroativa | O317 f5 | x_d refere-se ao atomic externo da candidata. A cópia atual chama o escritor e depois a regeneração sem demonstrar esse atomic externo. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-234` |
| J → C e J → Ch | DP c2, c5, c11, c6a | Regularização ainda começa por J. O envio comum de justificativa já adquiriu C, D e Ch antes de J. `app/ponto/services/regularizacao.py:87-135`, `app/ponto/services/justificativa.py:71-73,132` |
| Ordem do admin de justificativa | DP c7, c9, c10 | Admin atual herda `SoLeitura`. `app/ponto/admin.py:19-23` |
| A → E/C | LOST c2b, c3b | Correção e rejeição de férias atualmente adquirem os donos antes de A. `app/ponto/services/ausencia.py:138-142,1750-1755` |
| C → E e ordem de PK do abandono | ABAND ab2, LOST c4, c6 | Comando atual toma E do lote antes da criação de ausências e ordena C por PK. Releitura de cadastro do lote ainda necessária. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-45,71-112` |
| Ordem da decisão HE | PAR v6_5b | Helper passou a adquirir E antes de C quando a entrada chega sem C registrado e requer a guarda da competência. `app/ponto/portas/he.py:151-167` |
| Ordem no espelho de férias | ABONO a8g_a | Remarcação ainda conserva AG/PA durante a aquisição dos donos. `app/ferias/services.py:724-742`, `app/ponto/services/ausencia.py:1722` |
| Cadastro futuro e propagação de template | O50 c3, c15b, c15d | Persistem aquisições condicionais da regeneração e geração por objetos anteriormente carregados. `app/ponto/portas/celula.py:267-285,1435-1471`, `app/escala/services/cadastro_tipo.py:325-372` |

Para ORDEM-GLOBAL-CONTADORPAUTA não foi apresentado em x_d um laudo causal que demonstre deadlock do mesmo par de linhas. [nao verificado]

**O que esses números provam é bloqueio de obra pelo verificador.** A quantidade de transações reais abortadas ou de trabalhadores atingidos pelos mesmos defeitos em produção permanece [nao verificado].

## 3. Cadastro lido antes da trava

Os resultados abaixo são consequências possíveis das sequências de código. Sua ocorrência efetiva em produção permanece [nao verificado].

| Porta | Dado errado possível | Guarda posterior |
|---|---|---|
| `executar_vinculo` | Vínculo criado ou reativado para desligado, posto ou template anterior, chave de feriado antiga | Aceite relê C e recusa desligado; execução direta continua sem essa conferência demonstrada. `app/colaboradores/services/vinculo.py:209-218,304-329,425,53-61` |
| `reverter_para_snapshot` | Restaurar vigência, tipo e demais atributos de retrato ultrapassado | Protege a célula editada contra exclusão. Não reconfirma o retrato do chamado. `app/chamados/services/acoes_chamado.py:138-149`, `app/colaboradores/services/vinculo.py:1056-1071` |
| `regenerar_celulas_vinculo` | `trabalha`, DNA e vínculo gerador antigos | Trava C condicionada à cobran

[truncado em 20000 de 44874 caracteres]

## 20/12 17:18 · sessao d8b32412dc8f · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: fechar cobertura dos escritores restantes e medir incidência dos ciclos por porta | onde: app/colaboradores/services/vinculo.py:244,425

# MAPA-TRAVAS — Síntese e minuta de contrato

**Hash solicitado:** `72b4c4691afdf64a6b251ba2bb031d450b4493fe`.

**Entrega parcial.** O material recebido termina no meio de x_c6, que inclusive declara outro hash. Os laudos x_c7 e x_c8 estão ausentes. A identidade independente do hash da cópia e a concordância integral dos 11 laudos ficam [nao verificado].

O achado central é a existência de ciclos entre escritores de cadastro e de ponto, mesmo com a ordem de atendimento já implementada. `app/chamados/models.py:3239-3342`, `app/colaboradores/services/vinculo.py:244,425`, `app/ponto/services/regularizacao.py:87-139`.

## 1. COBERTURA

### Escritores cuja cobertura terminal falta demonstrar

Lista dos grupos identificados nesta conferência. O caráter exaustivo perante os 11 laudos permanece [nao verificado].

| Escritores | O que falta ler até a trava |
|---|---|
| Plano de Folgas, confirmação individual e coletiva | Aquisição inicial Empresa → Colaborador → vínculo conferida. Descendência integral da correção, inclusive escrita de células e efeitos mensais. `app/escala/views_plano_folgas.py:115-124,154,214` |
| Cadastro de tipo de escala, inclusive admin | Travas mantidas pelo escritor do template antes da propagação retroativa e futura. `app/escala/services/cadastro_tipo.py:143,334,362,376` |
| Geração de células por período, reversão de regeneração, atualização de insumos em lote | Universo de donos, UPDATE/INSERT, FK e chamada posterior ao cartório. `app/ponto/portas/celula.py:1303,1415,1468,1873` |
| Decisão e revogação de HE, autorização e recusa em lote | Ordem completa do retrato HE, Empresa, Colaborador, DecisaoHE, célula e mensal, inclusive lotes. `app/ponto/portas/he.py:151-167,178,254,461,554` |
| REGEN exportada | Travas posteriores ao mensal e restituição dos carimbos. `app/ponto/portas/regen_exportada.py:146-177,186` |
| Exportação TXT e sua porta de medição | Trava de Empresa conferida. Relação com MetricaSnapshot, mensal, células, tentativa e entrega ainda incompleta. `app/folha/views.py:157`, `app/folha/porta_export.py:784,970,1038,1125,1257` |
| Cadastro de Empresa e Posto | INSERT, UPDATE, exclusões, signals e propagação de município até seus efeitos. `app/colaboradores/services/estrutura.py:13-28,43-106` |
| Férias | Agendamento, cancelamento, remarcação, alteração e exclusão de período, até Colaborador e Ausencia. `app/ferias/services.py:563,636-649,661,758,846,881` |
| Demais escritores de colaboradores por admin, signals e comandos | Fronteiras transacionais e cascatas. Cobertura pelo x_c7/x_c8 [nao verificado]. |
| Consumidor de EventoCelula e materialização de decisões | Universo completo adquirido antes das escritas de célula, ausência, Pauta e mensal. `app/chamados/reconciliador.py:1713,1760`, `app/chamados/services/materializacao.py:2353,2473` [nao verificado]. |

A lacuna mais relevante está em **escala, portas de ponto e folha**. Essas famílias contêm escritores próprios que ultrapassam a ordem das quatro entidades do atendimento. `app/escala/views_plano_folgas.py:115-124`, `app/ponto/portas/celula.py:267-279,737`, `app/ponto/portas/regen_exportada.py:148-153`.

## 2. INVERSÕES

Convenções usadas nesta seção:

- C = Colaborador.
- V = VinculoEscala, implementado por `EscalaColaborador`. `app/escala/models.py:1007`.
- CD = CelulaDia.
- E = Empresa.
- D = DisputaSupervisao.
- Ch = ChamadoColaborador.
- J = Justificativa.
- CP = ContadorPauta.

A aquisição central utiliza `FOR NO KEY UPDATE` para C e `FOR UPDATE` para D, Ch e PerguntaDisputa. `app/chamados/models.py:3304,3315,3331,3338`.

### 2.1. Tabela consolidada dos pares conferidos no código

As consequências descritas são resultados possíveis dos entrelaçamentos indicados. A ocorrência efetiva de qualquer deles em produção está [nao verificado].

| Par | Sequência 1 | Sequência 2 | Mesma linha? | Concorrência em produção | Resultado possível hoje |
|---|---|---|---|---|---|
| **C × V** | Desligamento: C `app/colaboradores/services/desligamento.py:158` → V UPDATE `app/colaboradores/services/desligamento.py:232`, `app/colaboradores/services/vinculo.py:669`. | Vínculo com aceite: V UPDATE `app/colaboradores/services/vinculo.py:244,313,669` → C `:425,57`. Alteração de feriado também faz V UPDATE `:930` → E → C `app/ponto/portas/celula.py:278-279`. | Sim, possível sobre o mesmo vínculo ativo e seu dono. | Pessoa × pessoa ou cron de desligamento, `app/colaboradores/views.py:478,1574`, `app/config/crons.py:481`. Sobreposição real [nao verificado]. | Espera e, fechado o ciclo, erro de deadlock para uma transação. |
| **C × CD** | Edição humana: C → CD `FOR UPDATE`, `app/ponto/portas/celula.py:728,737`. Desligamento também conserva C durante o suplemento futuro, `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:690`. | Vínculo com aceite, ramo futuro: CD `FOR UPDATE` `app/ponto/services/cadastro_futuro.py:32,54-57`, chamado por `app/colaboradores/services/vinculo.py:364` → C `:425,57`. | Sim, célula gerada futura do mesmo dono, alcançada pelas duas portas. | Pessoa × pessoa ou cron de desligamento. `app/ponto/views.py:3651`, `app/config/crons.py:481`. Sobreposição real [nao verificado]. | Deadlock possível quando a célula foi adquirida antes do dono. |
| **E × V** | Plano de Folgas confirmado: E → C → V `FOR NO KEY UPDATE`. `app/escala/views_plano_folgas.py:119-124,154`, `app/folha/export.py:612`. | Alteração de feriado do vínculo: V UPDATE `app/colaboradores/services/vinculo.py:930` → E `FOR NO KEY UPDATE` `app/ponto/portas/celula.py:278`, `app/folha/export.py:612`. | Sim, vínculo e empresa do mesmo colaborador, havendo cobrança viva no ramo regenerado. | Pessoa × pessoa ou comando de sincronização. `app/colaboradores/services/feriado_do_posto.py:365-372`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`. Execução real [nao verificado]. | Ciclo bloqueante entre duas travas incompatíveis. |
| **E × C** | Plano de Folgas: E → C `app/escala/views_plano_folgas.py:120-123`. Mensal serializado: E → C `app/ponto/services/fechamento.py:2324-2325`. | Declaração ordinária de folga: C `app/ponto/services/declarar_dia.py:190` → lançamento `app/escala/folgas.py:353-360` → regeneração `:305-311` → E, se houver cobrança viva, `app/ponto/portas/celula.py:268-279`. | Sim, mesmo colaborador e sua empresa. | Pessoa × pessoa ou efeito mensal de batida, `app/ponto/registro_batida.py:267-277`. Ocorrência simultânea [nao verificado]. | Deadlock possível. Em ramo distinto, o fechamento guardado reconhece a ordem incompatível e pula a escrita, `app/ponto/services/fechamento.py:1115-1125`. |
| **C × J** | Envio de justificativa: C → D → Ch `app/ponto/services/justificativa.py:71-72` → J `FOR UPDATE` `:132-134`. | Regularização de turno: J UPDATE `app/ponto/services/regularizacao.py:104` → C pela ausência intermediária `:116`, `app/ponto/services/ausencia.py:788,503,125`. Alternativamente, `ch.analisar()` em `app/ponto/services/regularizacao.py:135` chega a C em `app/chamados/models.py:896-897,798`. | Sim, justificativa pendente do mesmo colaborador e turno, com entrada correspondente. | Pessoa × pessoa, desde `app/api/views.py:1938,2828` e `app/ponto/views.py:1642,3391`. Simultaneidade real [nao verificado]. | Deadlock possível. |
| **D × J** | Envio: D `app/ponto/services/justificativa.py:72`, `app/chamados/models.py:3315` → J `app/ponto/services/justificativa.py:132`. | Regularização: J UPDATE `app/ponto/services/regularizacao.py:104` → análise de chamado `:135` → D `app/chamados/models.py:897,798,3315`. | Sim, quando a disputa aberta pertence ao universo do mesmo colaborador. | Mesmas portas do par C × J. | Ordem invertida adicional do mesmo ato. O conflito pode manifestar-se primeiro em C. |
| **Ch × J** | Envio: Ch `app/ponto/services/justificativa.py:72`, `app/chamados/models.py:3331` → J `app/ponto/services/justificativa.py:132`. | Regularização: J UPDATE `app/ponto/services/regularizacao.py:104` → Ch `:135`, `app/chamados/models.py:897,798,3331`. | Sim, quando o chamado pertence ao conjunto vivo comum. | Mesmas portas do par C × J. | Ordem invertida adicional, abrangida pela mesma cura. |
| **C × Ch** | Aquisição conjunta dos donos e atendimento: C do conjunto → Ch. `app/chamados/models.py:3277-3282,3304,3331`, usada no desligamento `app/colaboradores/services/desligamento.py:157-179`. | Arquivamento em lote: C₁ → Ch₁ → C₂ → Ch₂ no mesmo atomic. `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170-172`, `app/chamados/models.py:540`. | Ch₁ e C₂ pertencem a donos diferentes. Ciclo concreto entre os mesmos registros [nao verificado]. | Porta humana × atos coletivos. Uso efetivo do arquivamento em lote [nao verificado]. | Espera possível. Deadlock específico depende do universo e da ordem efetiva dos lotes. |
| **C × C, PKs distintos** | Atualização coletiva de situação: todos C por PK crescente. `app/colaboradores/services/colaborador.py:174-181,81`, `app/chamados/models.py:3304`. | Edição inteira de C sem matrícula: trava o C alvo → trava o C da maior matrícula. `app/colaboradores/services/colaborador.py:158-160,90`, `app/colaboradores/models.py:427-439`. | Sim, condicional a ambos os PKs estarem no lote e à ordem da matrícula divergir da ordem de PK. | Escritores de cadastro. Existência dessa combinação na frota [nao verificado]. | Deadlock possível entre dois colaboradores. |
| **Pauta × CP** | Pauta INSERT/UPDATE → CP UPDATE. `app/pautas/services.py:203,238,270,295,317,392`. | E4B: CP `FOR UPDATE` → advisory da competência → INSERT Pauta. `app/pautas/services.py:375`, `app/chamados/services/fecho_runtime.py:130-142,92`. | Mesmo CP departamental, sim. Mesma Pauta, o E4B cria linha nova. | Pessoa × máquina, incluindo cron de contador `app/config/crons.py:417`. Incidência real [nao verificado]. | Espera pelo contador. Contagem obsoleta pode ser gravada silenciosamente, pois o COUNT precede a aquisição no UPDATE, `app/pautas/services.py:390-395`. Deadlock por este par isolado [nao verificado]. |
| **Posto × V, por FK** | Marca do posto: Posto `FOR NO KEY UPDATE` → V UPDATE. `app/colaboradores/services/feriado_do_posto.py:366-372`, `app/colaboradores/services/vinculo.py:930`. | Vínculo novo ou modificado referencia Posto. `app/colaboradores/services/vinculo.py:305,313,317-329`, `app/escala/models.py:1009`. | Mesmo Posto possível. | Pessoa × pessoa ou comando, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`. | O `KEY SHARE` da FK é compatível com `NO KEY UPDATE`. O código documenta a correção desse ciclo histórico em `app/colaboradores/services/feriado_do_posto.py:321-324`. Momento efetivo da FK implantada [nao verificado]. |

**Resultado decisivo:** os quatro pares C × V, C × CD, E × V e E × C têm sequências incompatíveis abertas no código. A cura do cadastro precisa considerar simultaneamente as quatro relações. As três primeiras compartilham escritores de vínculo e regeneração nas referências acima.

### 2.2. Pares ainda pendentes

- V × CD por restauração de snapshot, DELETE e FK da geradora. `app/colaboradores/services/vinculo.py:1056-1068`, `app/escala/models.py:1850-1854` [nao verificado].
- CD × C em regeneração ordinária que só descobre cobrança depois da primeira escrita da célula, e no comando `celula_veredito_velho`. `app/ponto/portas/celula.py:356,547`, `app/ponto/management/commands/celula_veredito_velho.py:155,172` [nao verificado].
- Ch × D no comando `reatar_beco_folga_ao_limbo`. `app/chamados/services/fio.py:1215-1222` [nao verificado].
- PerguntaDisputa × C nos carimbos avulsos, ramo vazio de decisões e relavratura em lote. `app/chamados/models.py:5305-5310` [nao verificado].
- E × C pelos chamadores diretos de `julgar_colab` que já carregam C. `app/ponto/services/cartorio.py:1064-1100` [nao verificado].
- C × Ausencia em DELETE seguido de signal de julgamento com atomic externo. `app/ponto/signals.py:186-188` [nao verificado].
- AgendamentoFerias/PeriodoAquisitivo × Ausencia ou C. `app/ferias/services.py:646-649` [nao verificado].
- FechamentoMensal × C/E pelas portas de restauração e publicação. `app/ponto/services/fechamento.py:1741-1751` [nao verificado].
- CP × C/Ch nos chamadores que continuam escrevendo após o E4B, inclusive aquisição de outros contadores na mesma transação. `app/chamados/services/fecho_runtime.py:164-171` [nao verificado].

## 3. CADASTRO LIDO ANTES DA TRAVA

| Porta | Dado errado possível | Guarda posterior |
|---|---|---|
| `executar_vinculo` direto | Vínculo criado com posto anterior ou após desligamento concorrente. `app/colaboradores/services/vinculo.py:209-218,304-329` | Conferência do dono na entrada [nao verificado]. |
| `executar_vinculo` com aceite | Veredito de vínculo e snapshot anteriores à transferência ou correção concorrente. `app/colaboradores/services/vinculo.py:209-218,425,449-455` | A releitura tardia já veta desligado em `:53-61`. A recomposição do veredito permanece pendente. |
| `sincronizar_feriado_admin` | Flag de feriado correspondente a cargo ou marca antiga. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73` | O escritor compara o valor da instância recebida em `app/colaboradores/services/vinculo.py:926-930`. |
| `fechar_vigencia` | Foto de auditoria e alcance da regeneração calculados pela vigência anterior. `app/colaboradores/services/vinculo.py:666-692` | O UPDATE repete o filtro de início admissível em `:669`. |
| `salvar_inteiro`, `salvar_reativacao` | Campos de cadastro antigos sobrescrevendo edição concorrente. `app/colaboradores/services/colaborador.py:158-160,194-200` | A situação possui guarda própria. A instância inteira segue para o save. |
| Criação e edição de ausência | Ato protegido pela Empresa anterior à transferência. `app/ponto/services/ausencia.py:135-142,503-509` | Confere o proprietário da ausência. Conferência posterior da empresa [nao verificado]. |
| Criação de ausência | Data final calculada segundo configuração antiga de TipoAusencia. `app/ponto/services/ausencia.py:462,564` | Admissão relida em `FOR SHARE`, `:91-103`. Recomputação do fim após essa leitura [nao verificado]. |
| Declaração de folga | Folga associada ao vínculo anteriormente vigente. `app/ponto/services/declarar_dia.py:182-193` | O vínculo é escolhido antes da trava de C. |
| Regularização de turno | Justificativa criada para entrada que deixou de ser órfã durante a corrida. `app/ponto/services/regularizacao.py:52-66,87-104` | Nova conferência do pareamento antes da escrita [nao verificado]. |
| Recálculo mensal | Resultado produzido com insumos ou cadastro anteriores. | A guarda mensal identifica troca de Empresa e pula a escrita, `app/ponto/services/fechamento.py:1133-1138`. O callback serializado relê e repete a aquisição em `:2318-2330`. Proteção de todos os insumos [nao verificado]. |
| Abertura pelo DP | Contexto com Empresa, Posto ou nome antigos. `app/chamados/services/abertura.py:166-198` | Recusa de nascimento e dedup em `:168-175`. Releitura integral do cadastro usado no contexto [nao verificado]. |
| `anotar_contexto` e `renovar_contexto` | Perda de chave concorrente ou restauração de informação anteriormente removida. `app/chamados/services/contexto.py:70-78,97-104` | A trava vem depois da composição do JSON. |
| Arquivamento em lote | Silenciamento determinado por verbo ou estado anterior. `app/chamados/views_arquivar.py:135-159` | O filtro de elegibilidade do queryset e a permissão são reaplicados. A eleição do verbo continua anterior ao atomic. |
| Pauta e contador | Horários sobrescritos, cancelamento de pauta já realizada, contador desatualizado. `app/pautas/services.py:236-241,263-274,311-320,390-395` | Há guarda de autoria, destinatário e estado anterior. O refresh posterior à escrita pode chegar tarde. |

A incidência de cada gravação silenciosamente incorreta na frota ou em dinheiro exportado fica [nao verificado].

## 4. ORDEM

**Uma ordem única respeitada por todos os escritores atuais é impossível.** Basta o ciclo:

```text
Colaborador → VinculoEscala → CelulaDia
      ↑                           │
      └───────────────────────────┘
```

O desligamento fornece C → V → CD. O vínculo com aceite pode conservar V e CD antes de solicitar C. `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:669,690,364,425`, `app/ponto/services/cadastro_futuro.py:32`.

Existe também o ciclo E → C → E entre o Plano de Folgas/mensal e a declaração de folga com regeneração de cobrança viva. `app/escala/views_plano_folgas.py:120-123`, `app/ponto/services/declarar_dia.py:190`, `app/escala/folgas.py:308`, `app/ponto/portas/celula.py:278`.

### Ordem de referência para o contrato

A ordem de atendimento já escrita é:

**MetricaSnapshot HE, quando aplicável → Colaborador por PK → DisputaSupervisao → ChamadoColaborador → PerguntaDisputa**, com aquisição por conjunto no topo do ato. `app/chamados/models.py:3239-3342`.

Como ordenação candidata dos demais escritores examinados, proponho à minuta:

**Posto → Empresa → Colaborador → Disputa → Chamado → Pergunta → VinculoEscala → CelulaDia → Justificativa → Ausencia → FechamentoMensal → ContadorPauta → Pauta.**

A ordenação é técnica e provisória. Compatibilidade com todas as cascatas e FKs [nao verificado]. A precedência de E sobre C e V já exemplificada no Plano de Folgas sustenta parte dela. `app/escala/views_plano_folgas.py:119-124`.

### Contagem conferida

No recorte de **22 portas ou ramos distintos**, usando somente as sequências de aquisição examinadas:

| Classificação | Quantidade | Portas |
|---|---:|---|
| Seguem a ordem candidata no trecho examinado | 11 | Desligamento, Plano confirmado, edição de dia, envio de justificativa, análise de chamado, julgamento ordinário, mensal guardado, criação de ausência, E4B, anotação e renovação de contexto. `app/colaboradores/services/desligamento.py:158-232`, `app/escala/views_plano_folgas.py:119-124`, `app/ponto/portas/celula.py:728-737`, `app/ponto/services/justificativa.py:72-132`, `app/chamados/models.py:798,897`, `app/ponto/services/cartorio.py:1093-1100`, `app/ponto/services/fechamento.py:1127-1192`, `app/ponto/services/ausencia.py:503,542`, `app/chamados/services/fecho_runtime.py:130-142`, `app/chamados/services/contexto.py:77-104` |
| Violam a ordem candidata | 11 | Vínculo com aceite, mudança de feriado, declaração de folga, regularização de turno, arquivamento em lote, save inteiro sem matrícula no ramo invertido, escrever Pauta, marcar lida, marcar feita, marcar feita pelo sistema e cancelar. Referências e condições na tabela do item 2. |

O total global e a existência de uma ordem seguida pela maioria de **todos** os escritores permanecem [nao verificado].

### Batida de chão

A batida insere o fato em `app/ponto/registro_batida.py:223`. O julgamento pode ser acionado pelo signal em `app/ponto/signals.py:167-171`. O efeito mensal serializado tem proteção contra falha e reutiliza E → C. `app/ponto/registro_batida.py:244-251,267-277`, `app/ponto/services/fechamento.py:2324-2328`.

A aceitação do fato de chão continua regida pela zona inviolável de `CLAUDE.md:118-121`. A guarda de ordem pertence aos atos derivados que podem ser repetidos com segurança. A cobertura de todas as cascatas síncronas da batida fica [nao verificado].

## 5. MINUTA DE CONTRATO

A autoridade existente registra os donos adquiridos e permite conferi-los com `exigir_colaboradores_travados`. `donos_relidos_sob_a_trava` entrega a instância relida. `trava_do_colaborador` delega à aquisição central. `app/chamados/services/trava_do_colaborador.py:74-143`, `app/chamados/models.py:3230-3236`.

O contrato técnico candidato determina a aquisição no topo do ato, antes dos dados que decidem a escrita, seguida de conferência do universo e releitura. A guarda existente confere C e precisa ser utili

[truncado em 20000 de 30913 caracteres]

## 20/12 17:13 · sessao 3d43e1a41f3e · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | proximo: encaminhar o julgamento monetario a DIA-DA-BATIDA-JUIZ-UNICO e selar a protecao da entrega antes de abrir a fatia 2 | onde: app/ponto/motor_calculo_v2.py:1621

# O50-CELULA-APOS-DESLIGAMENTO — fatia 2/4

**PAPEL: leitura**

**PARECER: nenhuma das três opções demonstrou cumprir integralmente o contrato.** Existe um contraexemplo monetário mesmo quando `eh_dia_trabalho` permanece como está e apenas o previsto numérico passa a zero. `app/ponto/motor_calculo_v2.py:1612-1675`.

## 1. Contrato de leitura

O contrato vigente da função aritmética distingue três estados, e o leitor da célula preserva esses estados. `app/escala/models.py:1216-1243,1399-1402`.

| Resposta | Significado vigente |
|---|---|
| `True` | Trabalho previsto. |
| `False` | Folga prevista. |
| `None` | Âncora desconhecida. |

Fonte dos três significados: `app/escala/models.py:1401`.

O desligamento efetivado é uma informação cadastral adicional. Sua autoridade existente é `esta_desligado`, e a classe posterior já é reconhecida por `_fora`. `app/colaboradores/services/desligamento.py:27-55`, `app/escala/services/leitor_celula.py:38-59`.

### 1.1. Consumidores determinantes

Considere o dia posterior à demissão efetivada, com vínculo vigente e célula antiga `trabalha=True`.

| Consumidor | `True` | `False` | `None` | Efeito com e sem batida |
|---|---|---|---|---|
| `minutos_previstos_do_dia` | Calcula pelos marcos | Zero | Zero | Independente de batida. `app/escala/utils.py:2421-2456` |
| `intervalo_declarado_do_dia` | Calcula intervalo | Zero | Zero | Independente de batida. `app/escala/utils.py:2373-2392` |
| Motor, previsto do dia | Previsto calculado | Zero | Zero | Alimenta o cálculo monetário. `app/ponto/motor_calculo_v2.py:1375-1449` |
| Motor, partição de períodos | Período comum | Período de FT, salvo intermitente | Período comum | Com período trabalhado, `False` pode criar FT. Sem período, esse ramo não cria FT. `app/ponto/motor_calculo_v2.py:2729-2778` |
| Motor, banco semanal | Conta dia previsto | Exclui dia | Exclui dia | Altera a composição dos dias previstos, inclusive sem batida. `app/ponto/motor_calculo_v2.py:3743-3749` |
| Calculador, alimentação | Trabalho | Folga | Trabalho | A conversão `is not False` ocorre independentemente de batida. `app/ponto/calculador/alimentacao.py:503-516,604-619` |
| Calculador, regras de FT | Período ordinário | Candidato a FT | Trabalho pela alimentação anterior | Com minutos trabalhados, a rubrica depende de feriado, ciclo, escala certa e demais condições. Sem minutos, não nasce valor de FT. `app/ponto/calculador/regras.py:370-455,768-836` |
| Regra auxiliar `folga_trabalhada_do_dia` | Sem FT | FT | Consulta a folga semanal | Exige realizado positivo. Chamador efetivo da regra auxiliar [nao verificado]. `app/ponto/calculador/regras.py:471-503` |

### 1.2. Fechamento dos consumidores diretos adicionais

A busca nominal identificou os sítios produtivos abaixo. Excluí da tabela as chamadas identificadas como pertencentes ao método homônimo de `TipoEscala`, cuja distinção pode ser observada em `app/escala/models.py:816,1469,1516`. A conferência integral das referências em testes e eventuais chamadas dinâmicas permanece [nao verificado].

**Legenda:** T = `True`, F = `False`, N = `None`.

| Sítio | T | F | N | Relação com a batida |
|---|---|---|---|---|
| `app/api/views.py:266-286,913-930` | Horários | Sem horários | Sem horários, âncora ausente | A resposta da escala independe da batida. |
| `app/api/views_core.py:252-270` | Horários | Sem horários | Âncora ausente | Idem. |
| `app/api/views.py:1550-1587` | Marcos se dentro do vínculo | Marcos vazios | Marcos vazios | Ramo de preenchimento sem batidas. Resultados existentes seguem `_por_data`. |
| `app/colaboradores/views.py:296-301,2384-2396` | Marcos previstos | Sem marcos | Sem marcos | Leitura de agenda, independente de batida. |
| `app/colaboradores/views.py:3045-3056` | Possível retorno após F | Folga inicial | Não caracteriza folga inicial | Universo de ativos, conforme `:3021-3022`. |
| `app/ferias/management/commands/alertar_retornos.py:28-35` | Retorno | Folga inicial | Não caracteriza folga inicial | Universo de ativos. |
| `app/escala/views.py:56-59` | Marcos | Marcos vazios | Marcos vazios | Rótulo final [nao verificado]. |
| `app/escala/alimentacao.py:431` | Inclui a data | Exclui | Exclui | Efeito posterior com batida [nao verificado]. |
| `app/escala/utils.py:802` | Atribui T | Atribui F | Atribui N | Corpo subsequente [nao verificado]. |
| `app/escala/utils.py:1757` | Não reconhece folga | Reconhece folga | Não reconhece folga | Consequência integral [nao verificado]. |
| `app/escala/utils.py:1906` | Sem flag de indefinição | Sem flag de indefinição | Flag de indefinição | Consequência integral [nao verificado]. |
| `app/escala/regua_defesa.py:143,168` | Calculável, salvo defeito independente | Idem | Limbo | Resultado completo com batida [nao verificado]. |
| `app/escala/regua_defesa.py:191` | Não conta folga | Conta folga | Não conta folga | Resultado agregado [nao verificado]. |
| `app/escala/services/furos_diarios.py:321` | Não satisfaz o teste de indefinição | Idem | Satisfaz | Resultado final do diagnóstico [nao verificado]. |
| `app/escala/services/fase_na_tela.py:68` | T | F | N | Transporta previsto cru. |
| `app/escala/services/fase_na_tela.py:185,205-219` | Inclui plantão | Exclui | Exclui | T sem par pode contar furo previsto. F/N retiram essa ocorrência. |
| `app/escala/services/impacto_troca.py:39-48` | Examina furo | Descarta | Descarta | T sem turno completo pode contar furo. |
| `app/escala/services/escala_auto.py:144-155` | Candidato a proposta de folga | Descarta | Candidato em limbo | Depende do padrão de dias sem batida. |
| `app/escala/services/previsto_cego.py:95-114` | Previsto zero pode virar `CAUSA_MARCOS` | Segue caminho de causa anterior | `CAUSA_FASE` | Zero novo pode alterar diagnóstico. |
| `app/escala/views_plano_folgas.py:82-110` | Dia calculável | Folga projetada | Sem previsão | Independente de batida. |
| `app/chamados/detector_anomalias.py:143-171` | Analisa desvio | `batida_em_folga` grave | OK | Com batida, F pode criar anomalia atualmente inexistente. |
| `app/chamados/services/disputa_emissao.py:911-918` | Tem base | Sem base | Tem base | Com batida própria, já responde que há base. Sem batida, T/N mantêm base. |
| `app/escala/servico_jornada.py:532-557` | Falta real | Improcedente | Ambíguo | Com batidas, decide saldo antes dessa consulta. |
| `app/core/views.py:382-401` | Ausente hoje se sem entrada | Exclui | Exclui | Com entrada, pula a consulta de escala. |
| `app/core/services/painel_op.py:34-35` | Previsto | Folga | Escala suspeita | Independente de batida. |
| `app/core/services/painel_op.py:131-138` | Examina horário previsto | Exclui | Exclui | Independente de batida nessa condição. |
| `app/ponto/portas/celula.py:977-987` | Marcos | Sem turno | `_NaoSei` | Insumo do dia vizinho de permuta. |
| `app/ponto/portas/celula.py:998-1001` | Booleano T | Booleano F | Erro | Insumo de permuta. |
| `app/ponto/portas/celula.py:1058-1067` | Pode ceder | Pode assumir | Erro | Desligados vetados antes, em `:1032-1040`. |
| `app/ponto/precedencia.py:614-623` | Prossegue | Veta falta sem jornada | Prossegue como limbo | N conserva possibilidade de exigibilidade. |
| `app/ponto/services/diagnostico_escala.py:153` | Atribui T | Atribui F | Atribui N | Efeito posterior [nao verificado]. |
| `app/ponto/services/dia_pago.py:486` | Passa `is not False` | Toma outro ramo | Passa `is not False` | Efeito monetário integral [nao verificado]. |
| `app/ponto/services/fechamento.py:968` | Inclui previsto se elegível | Exclui | Exclui | Composição da competência. |
| `app/ponto/services/cartorio.py:2111-2112` | Examina marco para emissão | Não entra | Não entra | O veto ao desligado antecede esse sítio, em `:2089-2090`. |
| `app/ponto/services/cartorio.py:2302-2305` | Prossegue | Barra | Barra | Consequência integral [nao verificado]. |
| `app/ponto/services/espelho.py:234` | Inclui dia da semana | Exclui | Exclui | Efeito subsequente [nao verificado]. |
| `app/ponto/services/faltas_de_hoje.py:40` | Habilita condição | Depende do limbo | Depende do limbo | Resultado integral [nao verificado]. |
| `app/ponto/management/commands/censo_fase_12x36.py:179` | Conta previsto | Exclui | Exclui | Com turno real, F/N podem aumentar folga trabalhada na medida. |
| `app/ponto/management/commands/vigia_plantio_overnight.py:37-55` | Sem achado nesse teste | Achado | Sem achado nesse teste | Exige batida materializada aprovada. |
| `app/ponto/management/commands/detectar_ausencias.py:144-188` | Calculável, salvo defeito | Idem | Limbo | Passadas posteriores de emissão [nao verificado]. |
| `app/ponto/management/commands/emitir_furo_retroativo.py:144-157` | Pode emitir mediante demais condições | Conta limbo e pula | Conta limbo e pula | Depende do furo elegível. |
| `app/ponto/management/commands/diff_calculador.py:438` | Trabalho | Folga | Trabalho | Alimenta a medida monetária. |
| `app/ponto/management/commands/processar_alertas_avancados.py:49` | Prossegue | Pula | Pula | Resultado integral [nao verificado]. |
| `app/relatorios/furos.py:77-87` | Pula limbo | Pula limbo | Pode reconhecer limbo | Universo de ativos. |
| `app/relatorios/management/commands/diff_extrato_parcial.py:53-69` | Inclui dia previsto | Exclui | Exclui | Previsto e batidas alimentam motor. |

O fechamento nominal acima é mais abrangente que a verificação dos corpos. As linhas marcadas com `[nao verificado]` permanecem pendentes de leitura integral.

## 2. Escolha

### Opção A — devolver `False`

**Reprovada.**

Com par apurado, `False` pode transformar o período ordinário em folga trabalhada. A classificação posterior pode destiná-lo a FT, HE100 de feriado ou trabalho comum, conforme a régua aplicável. `app/ponto/motor_calculo_v2.py:2732-2753`, `app/ponto/calculador/regras.py:370-454`.

Além disso, `False` pode criar a anomalia grave `batida_em_folga` na detecção de anomalias. `app/chamados/detector_anomalias.py:143-171`.

Sem batida, o previsto fica zero e o ramo monetário de FT carece de realizado. `app/escala/utils.py:2431`, `app/ponto/calculador/regras.py:494-503`.

### Opção B — devolver `None`

**Reprovada.**

Zera previsto e intervalo, mas a alimentação do calculador interpreta `None` como trabalho possível. Outros consumidores interpretam a mesma resposta como limbo, fase indefinida ou base de cobrança. `app/escala/utils.py:2381,2431`, `app/ponto/calculador/alimentacao.py:514`, `app/ponto/precedencia.py:614-623`, `app/escala/services/previsto_cego.py:106`, `app/chamados/services/disputa_emissao.py:918`.

A alteração também alcança a composição dos dias previstos no cálculo semanal. `app/ponto/motor_calculo_v2.py:3743-3749`.

### Opção C — conservar a função e zerar na autoridade dos minutos

**É a candidata que conserva a semântica do vínculo, mas está reprovada para pouso isolado.** A autoridade numérica existente alimenta diretamente o motor, inclusive seu julgamento da janela de HE. `app/escala/models.py:1216-1243`, `app/ponto/motor_calculo_v2.py:1425,1612-1675`.

#### Contraexemplo decisivo

Caso de código a ser reproduzido por porta:

- Dia posterior com célula `trabalha=True`, feriado e previsto originalmente positivo. `app/escala/models.py:1242`, `app/escala/utils.py:2431-2456`.
- Par com minutos trabalhados, empresa sob janela de HE e ausência de autorização aplicável. `app/ponto/motor_calculo_v2.py:1612-1629`.
- Com previsto positivo, o bloqueio de dia sem previsto retorna sem aplicar sua transformação. `app/ponto/motor_calculo_v2.py:1625`.
- Com previsto zero, mantendo `True`, o feriado satisfaz a condição do bloqueio. Os minutos trabalhados e componentes de HE, intervalo e noturno podem passar à pendência da janela. `app/ponto/motor_calculo_v2.py:1621-1675`.

A execução desse contraexemplo e sua ocorrência em produção estão [nao verificado]. O caminho causal está identificado no código.

**Portanto, o zero numérico também pode mover dinheiro pela opção C**, mesmo sem criar FT pela resposta booleana. `app/ponto/motor_calculo_v2.py:1612-1675`.

Quanto à falta sem batida, o zero reduz a soma de minutos de falta que consulta `_jornada_do_dia`. A preservação integral do veredito, contador e demais caminhos de cobrança está [nao verificado]. `app/ponto/motor_calculo_v2.py:1451-1468`.

### 2.1. Sítio pertencente à DIA-DA-BATIDA-JUIZ-UNICO

| Sítio | Pergunta que precisa ser resolvida pela dona |
|---|---|
| `app/ponto/motor_calculo_v2.py:2729-2753` | Como o período atribuído ao dia posterior entra na partição monetária sem adquirir significado de folga prevista? |
| `app/ponto/motor_calculo_v2.py:1594-1675` | Como o previsto posterior zero conserva a classificação monetária anterior sob janela de HE? |
| `app/ponto/motor_calculo_v2.py:3743-3749` | Como preservar a composição semanal aplicável? |
| `app/ponto/calculador/alimentacao.py:514` e `app/ponto/calculador/regras.py:370-454` | Como o calculador recebe o mesmo julgamento sem interpretar o fato posterior como FT ou indefinição de escala? |

O motor está em zona inviolável. Uma dependência de juiz ainda em unificação segue a obra dona. `CLAUDE.md:119`, `app/docs/CORTES.md:854-855`.

### 2.2. O que sobra para a O50

Existem dois contratos de leitura distintos ainda pertinentes à O50.

- O leitor da célula já apresenta previsto zero nas classes posteriores. Sua classe DP/CURA precisa continuar respeitando a O66, inclusive quando existe batida apurável em outro dia. `app/escala/services/leitor_celula.py:26-31,38-59,514-521`, `app/chamados/tests/test_o66_classe_c_memoria.py:279,296`.
- A célula excepcional posterior precisa ficar fora das assinaturas A8/A2. Hoje o esmeril lê diretamente `trabalha is False`, turno e quantidade de batidas. A resposta de `eh_dia_trabalho` por si só não modifica esse sítio. `app/ponto/services/esmeril_espelho.py:81-91,122-132,178`.

A atribuição temporal do fato deve aproveitar o mapa de dias das batidas da autoridade existente. O uso da meia-noite civil por `_fora` pode confundir a saída do último turno noturno com fato posterior. `app/ponto/turnos.py:3341-3383`, `app/escala/services/leitor_celula.py:53-57`.

A fatia 1 fornecida encaminha o fato atribuído ao juiz do dono pelo novo insumo em `cadastro_do_dia` e `dono_da_divergencia`. Seu pouso efetivo está [nao verificado]. `app/ponto/supra_juiz.py:162-224`, `app/ponto/management/commands/e6_oraculo.py:98-110`, anexo `x_3_fatia1.patch`.

## 3. Competência entregue

**Não existe guarda demonstrada que garanta igualdade integral das três saídas dinâmicas após a alteração pretendida.**

| Saída | Guarda ou fonte existente | Resultado da conferência |
|---|---|---|
| Tela do espelho | `folha_manda` pode aplicar totais da folha ou da lavratura. | Proteção parcial. O serviço alimenta previsto e intervalo vivos e devolve dias e resultado apurados. `app/ponto/services/espelho.py:1211-1218,1295-1328,1369-1394`, `app/relatorios/cartao_pela_celula.py:353-396` |
| PDF reemitido | Consulta o mesmo espelho com `periodo_exato=True`. | Herda a leitura dinâmica dos dias. O serviço soma previsto vivo nesse modo. `app/relatorios/pdf_espelho.py:239-259,289-323`, `app/ponto/services/espelho.py:1337-1345` |
| Cartão, totais mensais | Fechamento gravado. | O previsto do cabeçalho pode permanecer protegido. A igualdade integral dos dias permanece [nao verificado]. `app/relatorios/cartao_pela_celula.py:110-114,325-328,353-396` |
| TXT reemitido | Porta de exportação, classificação e recálculo em somente leitura. | Há nova montagem das linhas e novo conteúdo. Igualdade após a mudança do previsto vivo [nao verificado]. `app/folha/views.py:155-162,177-210,254-260,282-303` |
| TXT original | Download de `ExportacaoDominio.conteudo`. | Preserva o conteúdo registrado. `app/folha/views.py:590-605` |

A autoridade que deve responder pela condição de entrega já existe:

- `competencia_entregue`, pela empresa, mês e ano do TXT vigente. `app/folha/export.py:668-700`.
- `competencia_fechada_para_celula`, que também contempla holerite publicado. `app/folha/export.py:709-740`.
- A competência de um dia corresponde à janela definida pelo corte da empresa, identificada pelo mês e ano do fim da janela. `app/ponto/janelas.py:22-45,66-75`.

A proteção dos escritores por estado aprovado/exportado existe em outra porta. Sua existência não prova congelamento da leitura dinâmica. `app/ponto/janelas.py:87-104`, `app/ponto/services/espelho.py:1337-1345`.

A L-113 permite recálculo fora da guarda especial. A restrição adicional desta obra é literal no aval x_2, itens 2 e 7 do texto fornecido, em conjunto com a preservação da versão entregue e do passivo. `app/docs/LEIS.md:160-161`, `app/docs/BACKLOG.md:1513`.

### Evidência fornecida

| Competência | Estado | Colaboradores | Dias | Previsto positivo posterior |
|---|---|---:|---:|---:|
| 10/2026 | Entregue | 1 | 1 | 660 min |
| 10/2026 | Não entregue | 4 | 91 | 41.250 min |
| 11/2026 | Não entregue | 4 | 76 | 38.550 min |
| 12/2026 | Não entregue | 4 | 74 | 37.430 min |

Transcrição de `x_1_censo.md`, seção 5. Execução independente e cobertura integral da sonda [nao verificado].

A proteção precisa demonstrar igualdade do conteúdo das saídas reemitidas para o caso entregue, além da igualdade dos registros históricos. O espelho e o PDF ainda possuem caminhos vivos de previsto. `app/ponto/services/espelho.py:1337-1345`, `app/relatorios/pdf_espelho.py:239-259`.

## 4. Ordem de pouso em relação à fatia 3 [nao verificado]

**O pouso antecipado sem regressão está impedido pelo contrato monetário e pela ausência de prova de proteção integral da entrega.** `app/ponto/motor_calculo_v2.py:1612-1675`, `app/ponto/services/espelho.py:1337-1345`, `CLAUDE.md:162-167`.

Os escritores vigentes demonstram ainda que mudar somente o leitor não materializa a regra de nascimento.

| Escritor | Comportamento vigente |
|---|---|
| `regenerar_celulas_vinculo` | Pode estender até o horizonte da competência. Nos dias cobertos, consulta `eh_dia_trabalho_calculado`, cria célula ausente e reescreve DNA de célula gerada conforme o cálculo. `app/ponto/portas/celula.py:223-229,282-285,336-365` |
| Regeneração fora da vigência | Pode converter célula gerada existente em F, alterar DNA e desfazer julgamento futuro nas condições da porta. `app/ponto/portas/celula.py:307-334` |
| `gerar_celulas_periodo` | Consulta diretamente a função aritmética e materializa célula. `app/ponto/portas/celula.py:1465-1480` |
| `editar_dia` | Aceita trabalho, folga e, sob condições, indefinição. Pode criar ou modificar célula. `app/ponto/portas/celula.py:705-725,749-753` |
| Reversão | Restaura DNA e determina trabalho pelos marcos do alvo. `app/ponto/portas/celula.py:1350,1366-1370` |
| Encerramento de vínculo | Vínculos futuros podem sobreviver ao desligamento. `app/colaboradores/services/vinculo.py:883-893` |
| Cartório e fechamento | Possuem escritas de ata e do previsto mensal. `app/ponto/services/cartorio.py:781`, `app/ponto/services/fechamento.py:1243,1343,1426` |

As duas portas de geração usam a função aritmética separada do leitor da célula. Alterar a leitura deixa essas escritas possíveis com as regras atuais. `app/escala/models.py:1242-1243,1399-1402`, `app/ponto/portas/celula.py:341-359,1465-1480`.

Isso demonstra a necessidade da fatia 3 para o nascimento. A possibilidade de uma etapa intermediária independente depois de resolvido o contrato monetário permanece [nao verificado].

## 5. Condição exata de abertura da fatia 2

Em substituição ao brief do construtor, ficam os seguintes portões.

**perguntas de lei: 0 para reconhecer o bloqueio atual.** A restrição de preservar entrega, passivo e julgamento da O66 consta do aval fornecido. A classificação monetária universal do fato posterior permanece [nao verificado]. `app/docs/BACKLOG.md:1513,1548`, anexo `x_2_aval.txt`, itens 2–4.

### DECISOES:

1. A DIA-DA-BATIDA-JUIZ-UNICO preci

[truncado em 20000 de 25010 caracteres]

## 20/12 17:11 · sessao d6a7191a7535 · - · - · origem=Ronald (tmux)

Grep produtivo fechado em 55 linhas de chamada fora de `motor_calculo_v2.py` e `calculador/alimentacao.py`. A tabela nominal foi encaminhada ao agente principal. A leitura de parte dos corpos ficou [nao verificado] por truncamento das saídas.

Os principais riscos adicionais são:

- `False` transforma batida posterior em anomalia grave de folga trabalhada. `app/chamados/detector_anomalias.py:153-165`.
- `False` projeta FD no plano de folgas. `None` caracteriza previsão indeterminada. `app/escala/views_plano_folgas.py:95-110`.
- Sem batida, `True` e `None` conservam a base de emissão de disputa. `False` a elimina. Com batida, a base subsiste independentemente do valor. `app/chamados/services/disputa_emissao.py:911-918`.
- Sem batida, `True` implica falta real, `False` improcedência e `None` ambiguidade. Com batida, o saldo E/S decide previamente. `app/escala/servico_jornada.py:532-557`.
- `None` pode alimentar diagnósticos de limbo e fase indefinida. `app/escala/regua_defesa.py:143,168`, `app/escala/services/previsto_cego.py:106-110`.
- A permuta já veta desligados antes de interpretar os três estados. `app/ponto/portas/celula.py:1032-1040`.

Quatro comandos utilizados, somente leitura. Nenhum teste executado ou arquivo alterado. [nao verificado]

## 20/12 17:10 · sessao 12207859f27d · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de trava dos escritores de colaborador, vinculo e regeneracao | onde: app/ferias/services.py:646-650,888-894; app/colaboradores/services/estrutura.py:74-78

Há uma inversão demonstrável entre **PeriodoAquisitivo e AgendamentoFerias**. A existência de uma ordem global entre Colaborador, Vínculo, Posto e CelulaDia permanece [nao verificado]. A materialização de férias chega à aquisição dos donos depois de travar o período ou agendamento. (`app/ferias/services.py:575-594,646-650,888-894`; `app/ponto/services/ausencia.py:115-125,1626`).

## 1. Mapa dos escritores

Referências utilizadas nas tabelas, relativas à raiz da cópia.

| Referência | Arquivo |
|---|---|
| S | `app/ferias/services.py` |
| V | `app/ferias/views.py` |
| M | `app/ferias/models.py` |
| A | `app/ponto/services/ausencia.py` |
| C | `app/colaboradores/views.py` |
| E | `app/colaboradores/services/estrutura.py` |
| F | `app/colaboradores/services/feriado_do_posto.py` |
| K | `app/colaboradores/services/vinculo.py` |
| T | `app/chamados/services/trava_do_colaborador.py` |
| H | `app/chamados/services/fecho_runtime.py` |

A coluna de ordem inclui escritas de linhas existentes por UPDATE e DELETE. Onde a FK está identificada, seu modo e momento efetivos de aquisição permanecem [nao verificado].

### 1.1. Férias

Três sequências verificadas são utilizadas na tabela.

- **PA** — `PeriodoAquisitivo.select_for_update()` (S:499).
- **AG → PA** — `AgendamentoFerias.select_for_update()`, seguido de `PeriodoAquisitivo.select_for_update()` quando o status admite a operação (S:646-654).
- **Espelho** — grava AgendamentoFerias → lê Colaborador e Empresa → compara dias → chama `travar_entrega(empresa_id)` se necessário → `PerguntaDisputa.trava_na_ordem(colaborador_id)` se necessário → DELETE Ausencia → chama criação de Ausencia → chama invalidação de fechamento → eventual escrita de Pauta. As implementações finais das travas de Empresa, Colaborador, FechamentoMensal e ContadorPauta estão [nao verificado]. (M:444-449; A:115-125,1609-1662,1670-1693).

Quando o espelho já corresponde ao agendamento, existe retorno anterior à aquisição das travas dos donos (A:1623-1626).

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `agendar_ferias_porta` | PA → INSERT AG → Espelho → UPDATE PA; eventual novo PA e abono (S:300-316,588-594) | S:297,574 | Parcial, saldo sob PA | Espelho na transação; eventual Pauta (A:1670-1693) | Saldo, fracionamento e colisão (S:301,347-354,585-587) | Pessoa (S:277-281) |
| `executar_agendamento` | PA → INSERT AG → Espelho → UPDATE PA (S:575-594) | S:574 | Parcial | Espelho | Duplicata, saldo e colisão (S:576-587) | Pessoa (V:315,690) |
| View `agendar_ferias` | Chama escritor acima (V:289,315) | S:574 | Parcial | Espelho | S:576-587 | Pessoa (V:289) |
| View `agendar_lote` | Agendamentos por item (V:639,675,690) | S:574; atomic geral do lote [nao verificado] | Parcial | Espelho | S:576-587 | Pessoa (V:639) |
| `registrar_gozo_historico` | PA → INSERT AG → Espelho → UPDATE PA (S:527-558) | S:526 | Parcial, saldo e venda sob PA | Espelho | Datas, teto de venda, saldo (S:524-552) | Pessoa (S:512-519) |
| `garantir_periodo_aquisitivo` | Advisory por Colaborador → PAs em ordem de pk → INSERT PA ou PA → UPDATE PA (S:424-434,482-487). FK Colaborador (M:119-121) | S:423,483 | Parcial, defaults recebidos (S:425-426) | [nao verificado] | Advisory e sobreposição (S:471-487; M:193-206) | Serviço público (S:416) |
| View `criar_periodo_aquisitivo` | Cadeia [nao verificado] | V:169 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:133) |
| `sincronizar_status_periodo` | PA → UPDATE PA (S:383-399) | S:382 | Parcial, faltas consultadas sob PA (M:144-150) | Nenhum explícito no corpo (S:382-402) | Juiz de status (S:385-399) | Cron/tela (M:152-158) |
| View `saldo_ferias` | Possível sincronização de PA (M:152-158); chamada específica [nao verificado] | S:382, quando chamada | Parcial | [nao verificado] | S:385-399 | Pessoa (V:108) |
| View `secao_ferias_colab` | Possível sincronização de PA (M:152-158); chamada específica [nao verificado] | S:382, quando chamada | Parcial | [nao verificado] | S:385-399 | Pessoa (V:852) |
| `aplicar_art130` | UPDATE PA opcional (S:405-412) | Sem atomic próprio (S:405-413) | Não, na chamada direta | Nenhum explícito (S:405-413) | Comparação de direito (S:409) | Serviço público (S:405) |
| `cancelar_agendamento_dp` | AG → PA → UPDATE PA → UPDATE AG → Espelho (S:669-674) | S:668 | Parcial | Espelho | Status terminal (S:669; M:305-308) | Pessoa (S:661) |
| View `cancelar_agendamento` | Cancelamento DP (V:349; S:668-674) | S:668 | Parcial | Espelho | Status terminal (S:669) | Pessoa (V:349) |
| `executar_cancelamento_admin` | AG → PA → UPDATE PA → rejeição de Ausencia → UPDATE AG → Espelho (S:696-706). UPDATE de Ausencia localizado (A:1763); cadeia completa [nao verificado] | S:691 | Parcial | Espelho | Status (S:695-696) | Pessoa (S:679) |
| View `cancelar_agendamento_admin` | Cancelamento administrativo acima (V:398) | S:691 | Parcial | Espelho | S:695-696 | Pessoa (V:372) |
| View `corrigir_concluida_admin` | Cancelamento administrativo permissivo (V:452) | S:691 | Parcial | Espelho | Permite concluído (S:695-696) | Pessoa (V:421) |
| View `cancelar_admin_massa` | Cancelamento administrativo por item (V:618) | S:691 | Parcial | Espelho | S:695-696 | Pessoa (V:575) |
| `corrigir_datas_agendamento` | AG → PA → apagar Ausencia → UPDATE AG → Espelho → UPDATE PA (S:724,742,746,748). Cadeia de apagar Ausencia [nao verificado] | S:723 | Parcial | Espelho | Status e saldo (S:724-731) | Pessoa (S:753-755) |
| View `editar_datas_admin` | AG → PA → correção de datas (V:537,542) | V:535; S:723 | Parcial | Espelho | S:724-731 | Pessoa (V:471) |
| `remarcar_agendamento` | AG → PA → apagar Ausencia → UPDATE AG → Espelho → UPDATE PA (S:724-748,762) | S:723 | Parcial | Espelho | Status, início e saldo (S:724-731) | Pessoa (S:758) |
| View `editar_agendamento` | Remarcação acima (V:744) | S:723 | Parcial | Espelho | S:724-731 | Pessoa (V:708) |
| `aprovar_solicitacao` | UPDATE Solicitação → PA escolhido pelo limite de concessão → INSERT AG → Espelho → UPDATE PA (S:773-806) | S:772,791 | Parcial, período e saldo relidos; solicitação recebida | Espelho | Saldo, `full_clean` (S:785-788,802) | Pessoa (S:765) |
| `rejeitar_solicitacao` | UPDATE Solicitação (S:818); FK Colaborador (M:510-512) | Sem atomic próprio (S:812-819) | Não na chamada direta (S:812-818) | [nao verificado] | Guarda de trava [nao verificado] | Pessoa (S:812) |
| View `avaliar_solicitacao` | Solicitação FOR UPDATE (V:802); sequência dos ramos [nao verificado] | V:801 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:795) |
| `editar_periodo_aquisitivo` | Advisory por Colaborador → PAs por pk → PA alvo → UPDATE PA (S:482-487,859-872) | S:854 | Parcial, PA relido; admissão sem trava Colaborador comprovada (S:866-867) | Nenhum explícito (S:854-878) | Direito cobre consumidos e sobreposição (S:861-874) | Serviço público (S:846) |
| View `editar_periodo` | [nao verificado] (V:884) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:884) |
| `excluir_periodo_aquisitivo` | PA → verificação de agendamentos ativos → apagar Ausencia e DELETE AG → DELETE PA (S:888-894; M:451-454) | S:887 | Parcial | Invalidação derivada [nao verificado] | PA sem agendamento ativo (S:889-891) | Serviço público (S:881) |
| View `excluir_periodo` | [nao verificado] (V:915) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:915) |
| `pedir_confirmacao` | AG → PA → UPDATE AG, sem alteração dos campos que disparam espelho (S:904-907; M:442-449) | S:903 | Sim, estado de AG | Nenhum explícito (S:903-909) | Recusa cancelado (S:904) | Pessoa/DP (S:897-899) |
| View `agendamento_enviar` | [nao verificado] (V:938) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:938) |
| `registrar_resposta_do_colab` | AG → PA → UPDATE AG, sem campos do espelho (S:922-929; M:442-449) | S:921 | Sim, estado de AG | Nenhum explícito (S:921-931) | Status e ação (S:919-922) | Pessoa (S:912-914) |
| View `agendamento_colab_responder` | [nao verificado] (V:983) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:983) |
| `vender_dias_do_periodo` | PA → UPDATE PA (S:939-952) | S:938 | Sim, saldo do PA | Nenhum explícito (S:938-954) | Teto e saldo (S:940-949) | Pessoa (S:938-952) |
| View `vender_dias` | Venda acima (V:1036) | S:938 | Sim, saldo do PA | Nenhum explícito (S:938-954) | S:940-949 | Pessoa (V:1024) |
| `alinhar_status_por_data` | AG FOR UPDATE → UPDATE AG → Espelho, quando muda status (S:969-973) | S:968 | Parcial | Espelho | Cancelado terminal (S:971) | Cron (S:957-964) |
| `realinhar_concedidos` | PA → UPDATE PA → auditoria (S:192-206) | S:191 | Sim, PA e soma | Trilha dentro do atomic (S:202-206,460-468) | Soma maior que concedidos (S:194) | Serviço público (S:191-206) |
| `reverter_realinhamento` | PA → UPDATE PA → auditoria (S:229-238) | S:228 | Sim, PA e último ato | Trilha dentro do atomic (S:237-238) | Identidade e último ato (S:230-232) | Serviço público (S:228-238) |
| Admin `AfastamentoAdmin` | CRUD com FK Colaborador (M:510-512). Aquisição efetiva [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (`app/ferias/admin.py:4-15`) |

### Comandos de férias

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `realinhar_concedidos_ferias --apply` | PA → UPDATE PA (S:192-206) | `app/ferias/management/commands/realinhar_concedidos_ferias.py:175` | Sim, PA | Arquivo de aplicação gravado e `fsync` antes do commit (mesmo arquivo:175-182) | S:194 | Pessoa, argumento `--por` (mesmo arquivo:96-106) |
| `realinhar_concedidos_ferias --reverter` | PAs em ordem de pk → PA reentrante por item (mesmo arquivo:123-133) | Mesmo arquivo:123 | Sim, PA | Auditoria (S:237-238) | S:230-232 | Pessoa |
| `listar_ferias_dp --simular` | Cancelamento administrativo → consultas dos demais PAs (`app/ferias/management/commands/listar_ferias_dp.py:98-111`) | Mesmo arquivo:98 | Parcial | [nao verificado] | Banco sombra e rollback (mesmo arquivo:52-53,109-111) | Pessoa; restrito à sombra |
| `alertar_ferias_vencendo` | PA → UPDATE PA, por período (`app/ferias/management/commands/alertar_ferias_vencendo.py:26-32`; S:383-399) | S:382 | Parcial, status anterior e Colaborador carregados antes (comando:22-32) | Push depois das portas (comando:48-85) | S:385-399 | Cron (comando:2) |
| `sincronizar_status_ferias` | Alinhamento de status descrito em S:957-973; corpo do comando [nao verificado] | S:968 | Parcial | Espelho | S:971 | Cron (S:957-959) |
| `pautas_de_ferias` | Consulta Pauta viva → `escrever` (`app/ferias/management/commands/pautas_de_ferias.py:145-170`). Trava Pauta/ContadorPauta [nao verificado] | [nao verificado] | [nao verificado] | Pauta com `--aplicar` (comando:161-170) | Duplicidade (comando:151-157) | [nao verificado] |
| `alertar_retornos` | Consulta e push DP (`app/ferias/management/commands/alertar_retornos.py:20-45`); escrita interna do push [nao verificado] | [nao verificado] | [nao verificado] | Push (comando:20-45) | [nao verificado] | [nao verificado] |

### 1.2. Cadastros de Empresa e Posto

O código lido utiliza `EscalaColaborador` para o vínculo consultado pelas regenerações (K:989-990). Sua equivalência integral à entidade denominada VinculoEscala no aval permanece [nao verificado].

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `form_empresa`, criação | INSERT Empresa (C:540-597; E:13-15) | Sem atomic próprio em E | Não, consulta de unicidade anterior (C:584) | [nao verificado] | CNPJ único (`app/colaboradores/models.py:43`) | Pessoa (C:540-597) |
| `form_empresa`, edição | UPDATE Empresa, save inteiro (C:543; E:18-22) | Sem atomic próprio em E | Não | [nao verificado] | Guarda de trava [nao verificado] | Pessoa (C:540-597) |
| `criar_empresa` | INSERT Empresa (E:13-15) | Sem atomic próprio | [nao verificado] | [nao verificado] | Unicidade do CNPJ (`app/colaboradores/models.py:43`) | Serviço público |
| `atualizar_empresa` | UPDATE Empresa, save inteiro (E:18-22) | Sem atomic próprio | Não (E:18-22) | [nao verificado] | Guarda de trava ausente no corpo (E:18-22) | Serviço público |
| `normalizar_cnpj_empresa` | UPDATE Empresa (E:25-28) | Atomic do comando abaixo | [nao verificado] | [nao verificado] | [nao verificado] | Serviço público |
| `form_posto`, criação | INSERT Posto (E:43-45). FKs Empresa, Praça, Município (C:899-915) | Sem atomic próprio em E | [nao verificado] | Nominatim/ViaCEP antes do serviço (C:858-872) | Validações do formulário (C:781-935) | Pessoa |
| `form_posto`, edição | UPDATE Posto → evento de mudança de município → consulta vínculos → regenerações (E:53-78; K:989-998). Travas internas das regenerações [nao verificado] | E:66 | Parcial, município anterior antes de UPDATE (E:74) | Nominatim/ViaCEP antes do atomic (C:858-872) | Recusa alteração de marca de feriado por essa porta (E:71-73) | Pessoa (C:781-935) |
| `criar_posto` | INSERT Posto (E:43-45), FKs acima | Sem atomic próprio | [nao verificado] | [nao verificado] | [nao verificado] | Serviço público |
| `atualizar_posto` | UPDATE Posto → regenerações condicionais (E:74-78; K:989-998) | E:66 | Parcial | Regenerações chamadas dentro do atomic (E:78) | E:71-73 | Serviço público |
| `toggle_posto` | UPDATE Posto (E:82-87) após contar Colaboradores ativos (C:951-953) | Sem atomic próprio em E | Não (C:947-960) | [nao verificado] | Validação de ativos antes da escrita (C:951-953) | Pessoa (C:943-961) |
| `gravar_posto_ativo` | UPDATE Posto (E:82-87) | Sem atomic próprio | Não (E:82-87) | [nao verificado] | Guarda de trava ausente no corpo (E:82-87) | Serviço público |
| `definir_municipio_posto` | UPDATE Posto → releitura Posto → regenerações condicionais (E:102-106; K:989-998) | E:98 | Parcial, município anterior antes do UPDATE | Regenerações dentro do atomic (E:106) | Comparação do município (E:102-106) | Serviço público |
| `aplicar_marca` | Três segmentos separados, detalhados abaixo (F:325-374) | F:325,347,365 | Parcial | Auditoria e chamadas de transição/regeneração dentro dos respectivos atomics (F:340-343,355-360,373-374) | Releitura Posto, revalidação marca e motivo (F:314-320,331-334,349,367) | Comando (`app/colaboradores/management/commands/marcar_feriado_do_posto.py:122`) |
| `reaplicar_marca` | Mesma sequência de `aplicar_marca` (F:377-379) | F:325,347,365 | Parcial | Mesmos efeitos (F:377-379) | Marca relida (F:327-330) | Serviço público |
| `previa_da_marca` | Simulação da alteração (F:390-428) | F:418-424 | Parcial | Rollback (F:418-424) | `HASNER_SOMBRA` (F:398-402) | Sombra; produção barrada por F:399-401 |
| Serviço de retomada do vínculo | UPDATE EscalaColaborador (K:930) → auditoria (K:932-934) → regenerações (K:943-952) | K:896 | Parcial, vínculo/cargo lidos antes da escrita (K:926-939) | Auditoria e regenerações no atomic (K:932-952) | Data de hoje e idempotência (K:924-926) | Chamado por F:373-374 |
| Serviço de regeneração por mudança de município | Consulta vínculos por `colaborador_id,pk` → `regenerar_celulas_vinculo` → `regenerar_futuras_do_cadastro` (K:989-998). Travas internas [nao verificado] | Chamadores E:66,98 | [nao verificado] | Regenerações durante o atomic do chamador | Vigência do vínculo (K:991) | Serviço público (K:962) |
| `form_praca` | INSERT/UPDATE Praça (C:613-642; E:31-40) | Sem atomic próprio em E | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| Comando `marcar_feriado_do_posto` | Chama `aplicar_marca` (`app/colaboradores/management/commands/marcar_feriado_do_posto.py:122`) | F:325,347,365 | Parcial | F:340-343,355-360,373-374 | F:349,367 | Cron/pessoa [nao verificado] |
| Comando `backfill_municipio_posto` | Chama `definir_municipio_posto` (`app/colaboradores/management/commands/backfill_municipio_posto.py:93`) | E:98 | Parcial | E:106 | E:102-106 | Cron/pessoa [nao verificado] |
| Comando `normalizar_identificadores` | UPDATE Empresa via `normalizar_cnpj_empresa` (comando:112; E:25-28); demais escritas [nao verificado] | `app/colaboradores/management/commands/normalizar_identificadores.py:106` | [nao verificado] | [nao verificado] | [nao verificado] | Cron/pessoa [nao verificado] |
| Comando `sincronizar_feriado_admin` | Porta localizada (`app/colaboradores/management/commands/sincronizar_feriado_admin.py:50`), cadeia [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `EmpresaAdmin` | Classe localizada (`app/colaboradores/admin.py:8`), permissões e escritas [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `PostoAdmin` | Declarado `SoLeitura` (`app/colaboradores/admin.py:33`) | — | — | — | Classe `SoLeitura` | Pessoa |

#### Ordem interna da marca de feriado

| Segmento | Ordem observada |
|---|---|
| Alteração da marca | Posto `FOR NO KEY UPDATE` (F:326) → releitura/plano (F:331-334) → UPDATE `opera_em_feriado` (E:90-96) → auditoria (F:340-343) |
| Tratamento de cada chamado | Posto `FOR NO KEY UPDATE` (F:348) → releitura de marca, candidato e dono (F:349-353) → `transicionar_com_pauta` (F:355) → `nota.anexar_ocorrencia` (F:356-360). Transição e escrita de pautas dentro de atomic (H:164-172); travas finais [nao verificado] |
| Tratamento de cada vínculo | Posto `FOR NO KEY UPDATE` (F:366) → releitura de marca e vínculo (F:367-370) → UPDATE EscalaColaborador (K:930) → auditoria (K:932-934) → regenerações (K:943-952) |

A trava de Posto protege a marca relida. A releitura dos chamados, vínculos e cargos ocorre sob Posto, sem prova de que as linhas de Colaborador e vínculo já estejam travadas nesse momento (F:349-353,367-370; K:926-939).

### 1.3. Colaboradores, signals e admin

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `passe_livre` | Colaborador via `gravar` (C:164-184). Trava interna [nao verificado] | [nao verificado] | Não na view | Auditoria depois da gravação (C:191-210) | Motivo obrigatório (C:171-180) | Pessoa (C:152-161) |
| `vincular_folga` | Vínculo via `trocar_calendario_de_folga` → histórico → foto de folgas (C:232-253). Travas internas [nao verificado] | [nao verificado] | Não na view | Histórico e foto depois do serviço (C:247-253) | Permissão `editar_escalas` (C:228-231) | Pessoa |
| `vincular_posto` | Escritor `salvar_inteiro` de Colaborador → HistoricoVinculo (C:377-379). Trava interna e FK Posto [nao verificado] | C:376 | Não na view (C:350-376) | Histórico dentro do atomic (C:378-379) | Permissão `editar_postos` (C:344-347) | Pessoa |
| `ColaboradorAdmin` | Declarado `SoLeitura` (`app/colaboradores/admin.py:48,65-71`) | — | — | — | Classe `SoLeitura` | Pessoa |
| `DeviceColaboradorAdmin` | Edição de Device com FK Colaborador/Posto (`app/colaboradores/admin.py:75-97`). Aquisição efetiva dos pais [nao verificado] | [nao verificado] | [nao verificado] | Signal candidato (`app/colaboradores/signals.py:105-106`) | [nao verificado] | Pessoa |

### Portas localizadas cuja cadeia de escrita ficou pendente

Estas linhas completam o inventário **localizado** de candidatos. Sua condição de escritor de entidade-alvo, quando ainda não demonstrada, está [nao verificado].

| Porta | Entidades e ordem | Atomic | Relê cadastro? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `vincular_escala` (C:428) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |

[truncado em 20000 de 40045 caracteres]

## 20/12 17:10 · sessao 8b1f29003ca7 · - · - · origem=Ronald (tmux)

**Item 3 — proteção das entregas ainda insuficiente para abrir a fatia.**

| Saída | Guarda existente | Resultado |
|---|---|---|
| Tela do espelho | `folha_manda` aplica os totais da folha ou lavratura, quando disponíveis. | Proteção parcial. A autoridade do período recebe previsto e intervalo vivos, e devolve dias e resultado apurados. `app/ponto/services/espelho.py:1211-1218,1295-1328,1369-1394`; `app/relatorios/cartao_pela_celula.py:353-396`. |
| PDF reemitido | Mesma autoridade da tela, com `periodo_exato=True`. | Herda a leitura dinâmica dos dias e a soma de previsto. Os totais mensais podem ser sobrescritos pela folha. `app/relatorios/pdf_espelho.py:239-259,289-323`; `app/ponto/services/espelho.py:1337-1345`. |
| TXT reemitido | Porta de exportação, classificação e recálculo em modo somente leitura. | Nova montagem a partir dos fechamentos lidos. Igualdade dos resultados [nao verificado]. `app/folha/views.py:155-162,177-210,254-260,282-303`. |
| TXT original | Download de `ExportacaoDominio.conteudo`. | Cópia fiel do registro gravado. `app/folha/views.py:590-605`. |

A autoridade existente da entrega é `competencia_entregue`, pela tripla empresa, mês e ano do TXT vigente. Sua extensão `competencia_fechada_para_celula` contempla também o holerite publicado. `app/folha/export.py:668-740`.

Qualquer proteção por dia deve consultar a competência pela ponta final de `janela_atual(data, empresa)`, que incorpora o corte da empresa. A data civil isolada é insuficiente. `app/ponto/janelas.py:22-45,66-75`.

Não foi demonstrada guarda de leitura integral comum às três saídas. A guarda atualmente existente em `competencia_fechada` protege escrita pelo estado aprovado/exportado. `app/ponto/janelas.py:87-104`.

**Saldo [nao verificado]** — corpo de `_ler_folha`, porta `abrir_a_porta` e comportamento integral do fechamento em `somente_leitura`, além da igualdade concreta dos documentos referentes aos 660 minutos entregues. Três comandos de shell utilizados. Nenhum arquivo alterado.

## 20/12 17:10 · sessao 1dbbcce27a35 · - · - · origem=Ronald (tmux)

**Nenhuma das três opções satisfaz integralmente o contrato.** O zero na fonte numérica já entra no julgamento monetário do motor, inclusive quando `eh_dia_trabalho` conserva `True`. `app/ponto/motor_calculo_v2.py:1425,1612-1675`.

| Consumidor | True | False | None |
|---|---|---|---|
| `minutos_previstos_do_dia`, `intervalo_declarado_do_dia` | Calculam pelos marcos | Zero | Zero |
| Motor, partição de períodos | Comum | FT, exceto intermitente | Comum |
| Motor, banco semanal | Conta dia previsto | Exclui | Exclui |
| Calculador, `_dia_de_trabalho` | True | False | True |
| Regra auxiliar `folga_trabalhada_do_dia` | Sem FT | FT | Consulta folga semanal |

Fontes respectivamente `app/escala/utils.py:2373-2392,2421-2456`, `app/ponto/motor_calculo_v2.py:2729-2778,3743-3749`, `app/ponto/calculador/alimentacao.py:503-516`, `app/ponto/calculador/regras.py:494-503`.

Com batida e período trabalhado, `False` pode criar FT, HE100 de feriado ou horas comuns conforme escala certa, feriado e ciclo. Sem minutos, inexiste valor de FT. `app/ponto/calculador/regras.py:370-376,398-455,494-503,795-796`.

**Contraexemplo para manter True ou devolver None.** Célula posterior True, previsto hoje positivo, feriado, período com minutos trabalhados, empresa na janela de HE e autorização ausente. O zero novo aciona o bloqueio de jornada sem previsto mesmo sem `_por_folga`, zera trabalhado, HE, intra e noturno e transfere os minutos para pendência. A resposta positiva atualmente impede esse bloqueio. `app/ponto/motor_calculo_v2.py:1612-1629,1637-1675,2732-2745`.

O sítio dependente da DIA-DA-BATIDA-JUIZ-UNICO é `app/ponto/motor_calculo_v2.py:2729-2745`, associado ao bloqueio em `1594-1675`. O banco semanal também requer conservação de comportamento, pois exclui `False` e `None` dos dias previstos. `app/ponto/motor_calculo_v2.py:3743-3749`.

Para falta sem batida, a soma de minutos pela fonte numérica passa a zero, mas a conservação da contagem e do veredito está [nao verificado]. `app/ponto/motor_calculo_v2.py:1451-1468`.

Três consultas de shell realizadas, exclusivamente de leitura. Execução dos casos, rubricas concretas em produção e chamadores efetivos da regra auxiliar `folga_trabalhada_do_dia` permanecem [nao verificado].

_5825 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
