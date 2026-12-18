# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 22:29** · publicado em **17/12/2026 22:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 22:29 · sessao 1b2669136722 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: bateria de mutantes e opus final | onde: app/folha/retrato_folha.py:1184

**Parecer:** a c11 atende ao recorte B. O aviso nasce na lavra, usa os juízes existentes e chega à gaveta por data, preservando as portas do C19. Não identifiquei regressão bloqueante no diff. `app/folha/retrato_folha.py:1184–1216,1258,1306,1052–1055`

### 1. Autoridade cadastral

| Caso | Resultado na nova lavra |
|---|---|
| 6x1 indefinida, sem folga fixa nem `FolgaDia` no mês civil | Publica o aviso. `app/escala/models.py:1380–1389` |
| Vínculo trocado durante o mês | Consulta o vínculo da data, respeitando a geradora e sua vigência. `app/escala/alimentacao.py:282–299` |
| Desligado | Não produz dias de retenção para alimentar o aviso. `app/folha/export.py:1338–1344` |
| Afastado | Continua sujeito ao retentor. Se houver indefinida retida e defeito cadastral confirmado, recebe o aviso. `app/folha/export.py:1333–1345,1377–1384` |
| Dia sem vínculo | Não recebe o aviso de folga, embora a ausência de vínculo também possa ter dono CADASTRO. `app/folha/retrato_folha.py:1200–1202` `app/ponto/management/commands/e6_oraculo.py:98` |
| Outra causa de retenção | Fica fora da seleção. `app/folha/retrato_folha.py:1188–1190` |

Há uma particularidade preexistente: a geradora explicitamente nomeada pela célula pode vencer mesmo com vínculo inativo sem data final. Esse comportamento está selado na própria suíte da autoridade. `app/escala/alimentacao.py:282–299` `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:152–157`

### 2. Dono da divergência

Com os argumentos fornecidos, o juiz devolve necessariamente `CADASTRO` na implementação atual. A chamada consagra a classificação pela autoridade existente, e a condição seguinte respeita sua eventual mudança. O teste inclusive força outra resposta e exige a retirada do aviso. `app/ponto/management/commands/e6_oraculo.py:98–110` `app/folha/tests/test_bo_deise_destrava.py:134–138`

A importação dentro do laço acrescenta acoplamento ao módulo do comando, mas o padrão já existe em serviços de produção. O ramo chamado termina antes de qualquer processamento do oráculo. Dependência indevida ou ciclo de importação demonstrado: zero. `app/escala/services/previsto_cego.py:121,155` `app/ponto/management/commands/e6_oraculo.py:98–99`

### 3. Identidade da data

**Compatível.** Os motivos e as publicações usam strings ISO. O aviso converte temporariamente para `date` ao consultar o cadastro e volta para ISO antes de gravar. As chaves diárias correspondentes continuam sendo strings na gaveta. `app/folha/portas_retencao.py:309,191–244` `app/folha/retrato_folha.py:1188,1212`

O `setdefault` reaproveita o dia existente. Se faltar estado diário para aquela data, cria sua representação visual. O rótulo anterior, quando presente, é preservado. `app/folha/retrato_folha.py:1052–1055`

### 4. Censo de escritores e leitores

| Campo ou insumo | Escritor | Leitores pertinentes |
|---|---|---|
| `tipo_ciclo`, `folga_dia_semana` | `app/escala/services/cadastro_tipo.py:156–180,263,309` | `app/escala/models.py:1380–1389` |
| `FolgaDia`, vínculo e data | `app/escala/folgas.py:210–213,356–357` | `app/escala/models.py:1388–1389` |
| Vínculo, vigência, ativa | `app/colaboradores/services/vinculo.py:289,639,841–842` | `app/escala/alimentacao.py:150–162,282–299` |
| `escala_geradora`, `veredito` | `app/ponto/portas/celula.py:344–350,1696` | `app/escala/alimentacao.py:282–299` `app/folha/export.py:1415–1441` |
| `colab`, `datas`, `motivos_por_dia` | `app/folha/fora_da_folha.py:251–279` `app/folha/retrato_folha.py:1282–1304` | União, aviso, recorte, PDF, lista, raio-X e portas. `app/folha/retrato_folha.py:101–121,970–984,1188,1353` `app/folha/portas_retencao.py:136–159` |
| `dias_sem_leitura`, `dias_sem_porta` | `app/folha/fora_da_folha.py:256–272` `app/folha/retrato_folha.py:1289–1290` | `app/folha/portas_retencao.py:174–188` `app/folha/vigia_retido_calado.py:84–87` |
| `tarefas_retencao` | `app/folha/portas_retencao.py:285–314` `app/folha/retrato_folha.py:1295` | `app/folha/portas_retencao.py:130–244` `app/folha/retrato_folha.py:1033–1065,1113–1116` |
| `avisos_cadastrais.{data,dono,texto}` | `app/folha/retrato_folha.py:1211–1215,1305–1306` | União e apresentação diária. `app/folha/retrato_folha.py:979–984,1052–1055` |
| Rótulo diário | `app/folha/portas_retencao.py:266–269` `app/folha/retrato_folha.py:1055` | `app/colaboradores/views.py:1090` `app/templates/folha/_retrato_o_que_fazer.html:92–95` |

O escritor persistente dos campos da foto continua sendo `app/folha/management/commands/lavrar_retrato_folha.py:77–79`.

**Efeito nos demais leitores:**

- PDF, lista e raio-X continuam lendo os motivos diários, sem incorporar o aviso. `app/folha/views_retrato.py:294,442–455,537`
- O pacote de testes do PDF exercita essas mesmas portas HTTP. `app/folha/tests/test_retrato_pdf_pacote.py:160,169`
- A sonda retorna antes da composição do aviso, preservando inclusive a comparação literal de rótulo. `app/folha/retrato_folha.py:1049–1055` `app/folha/management/commands/sondar_botoes_do_retrato.py:69–82`
- Vigia, contador e legenda conservam suas fontes. `app/folha/vigia_retido_calado.py:77–87` `app/folha/retrato_folha.py:153–156,1141`
- A API de prontidão da folha usa `classificar_export`. Consumo do aviso por aplicativo externo [nao verificado]. `app/api/views_mensageria.py:166–181`

### 5. Dinheiro, TXT e foto

A chave é acrescentada ao JSON do Retrato após a classificação. O TXT continua lendo `classificar_export` e os fechamentos. Seu hash é calculado sobre o conteúdo do arquivo. `app/folha/retrato_folha.py:1256–1306` `app/folha/export.py:802–851,568–579`

A relavra atualiza a mesma foto, inclusive quando apenas o aviso muda. A unicidade permanece por empresa, mês e ano. Uma competência exportada pode ter sua foto informativa relavrada pela operação existente, sem alteração do registro financeiro pelo código novo. `app/folha/models.py:350–369` `app/folha/management/commands/lavrar_retrato_folha.py:77–79`

Foto antiga sem a chave continua abrindo. O comparativo de fotos verifica a existência de mais de um retrato, sem comparar seu conteúdo. `app/folha/retrato_folha.py:1052,761–791`

Igualdade efetiva dos hashes e valores exportados em produção [nao verificado].

### 6. Frescor da gaveta

O aviso permanece como publicado até a próxima relavra bem-sucedida daquela competência. Registrar uma folga corrige o cadastro e relavra células. A atualização do Retrato ocorre pelo lavrador próprio, encadeado após `vigiar_txt_dominio` e `processar_cartorio`. `app/escala/folgas.py:350–361` `app/config/crons.py:1769–1771`

A rodada automática cobre a competência atual e a anterior. Competências mais antigas exigem lavra explícita. O intervalo efetivo de atualização em produção [nao verificado]. `app/folha/retrato_folha.py:1425–1440` `app/folha/management/commands/lavrar_retrato_folha.py:57–65`

### 7. Custo

Por empresa e competência:

- Sem candidatas, zero consultas novas.
- Com candidatas, duas consultas de carga em lote, mais uma eventual para geradoras faltantes.
- Uma consulta `exists()` por vínculo e mês civil distintos que sejam 6x1 sem folga semanal.

`app/folha/retrato_folha.py:1188–1207` `app/escala/alimentacao.py:75–79,150–162,364–370` `app/escala/models.py:1385–1389`

Portanto, há custo proporcional aos vínculos-mês candidatos, com memoização eliminando a repetição por dia. Total de consultas e tempo adicional na frota inteira [nao verificado].

### 8. RED, mutantes e delta c11

O anexo x9 registra candidata verde com 1.378 testes e RED com duas falhas, ambas nos novos testes. As mensagens completas das asserções que falharam estão [nao verificado]. `x_9_red.txt:1–4` [nao verificado]

| Teste | O que efetivamente exige | [nao verificado]
|---|---|
| Lavra e gaveta | Datas exatas, vínculo histórico, mês civil, exclusão de outro motivo e de ausência de vínculo, independência de LIMBO, memoização e leitura do aviso gravado. `app/folha/tests/test_bo_deise_destrava.py:92–138` |
| Foto unida | Preservação da segunda linha, texto por perfil, resposta devida, portão, rótulo anterior, foto legada e estados da sonda. `app/folha/tests/test_bo_deise_destrava.py:140–191` |

**Delta c11 aprovado.** O e3 extrai a função adicional para executar a lavra real em memória. Sua fixture não contém `motivos_por_dia`, portanto percorre a saída vazia do auxiliar e mantém as asserções originais de publicações e URLs. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:934–976` `app/folha/retrato_folha.py:1188–1192`

Os lambdas passam a fixar o vínculo da iteração. As asserções de fio, destino, botão e alcance continuam presentes. `app/folha/tests/test_os6_fio_unico_sem_banco.py:480–510,534–560`

**Mutante adicional a conferir:** reaproveitamento do cache cadastral entre lavras. O cenário necessário é lavrar, cadastrar uma `FolgaDia` no mês, abrir a foto antiga e relavrar. O teste atual altera a resposta do dono, sem alterar realmente a folga. `app/folha/tests/test_bo_deise_destrava.py:134–138` `app/folha/retrato_folha.py:1197–1207`

Os dublês do C19 isolam a apresentação do aviso, mas limitam a prova sobre o caminho integral de revalidação das portas no GET. `app/folha/tests/test_bo_deise_destrava.py:97–105,145–154`

### 9. Classes de reprovação e fila

Juízes novos = 0. Derivação nova de retenção = 0. O dono cadastral ocupa campo próprio, enquanto o dono mensal conserva o significado de fio. O texto do aviso corresponde literalmente ao brief e é conferido no HTML. `app/folha/retrato_folha.py:1184–1216,1256–1258,1293,1306` `app/folha/tests/test_bo_deise_destrava.py:26–27,88–90`

**Fila 2, ambas preexistentes:**

1. **Relógio da classificação.** `dias_que_seguram` recebe o dia da borda, mas `classificar_export` ainda pode consultar outro instante próximo da meia-noite. A obra não acrescenta leitura de relógio. `app/folha/fora_da_folha.py:147–154,218`
2. **Revalidação viva no GET.** O caminho anterior de destinos pode alcançar C19, Resolver e calendário. A leitura do aviso ocorre depois dessa revalidação e não acrescenta chamada ao motor. `app/folha/portas_retencao.py:247–263` `app/chamados/services/tarefa_do_dia.py:758–767` `app/colaboradores/services/calendario.py:685` `app/folha/retrato_folha.py:1037–1055`

**Despacho:** liberar para a bateria de mutantes conforme MUTANTE-SO-NO-FIM-1712-1745, antes do opus final. Resultado dessa bateria [nao verificado]. `app/docs/CORTES.md:706`

## 17/12 22:26 · sessao 5aa8a932184f · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir o dia do aviso e completar a certificação dos REDs | onde: app/ponto/turnos.py:1473

## BLOQUEIOS

### B1 — O aviso pode utilizar o cadastro do dia errado

O fecho em fluxo consulta os marcos pela data civil da entrada. Os pós-passes O68b e O95 consultam pelo `data_turno`. O leitor do carimbo publica o dia atribuído pelo juiz, mesmo quando os marcos pertencem a outro dia. `app/ponto/turnos.py:1062`, `:1158`, `:1473`, `:205`.

Contraexemplo derivado pela regra:

| Insumo | Valor |
|---|---|
| Cadastro D | 21:30–05:42 |
| Cadastro D+1 | 04:00–06:00 |
| Batidas em D+1 | 00:00–08:00 |
| Dia atribuído pelo juiz | D |
| Duração registrada | 480 min |
| Teto correto de D | 732 min |
| Teto consultado no fecho | 360 min |

O juiz atribui o turno à véspera porque a saída cabe até 09:42. A candidata publica um C9 de 480 contra 360 minutos no dia D, embora o teto desse dia seja 732. `app/ponto/turnos.py:85`, `:225`, `:290`, `:1473`.

Na base, o corte inicial separaria as pontas, mas a O68b poderia fechá-las pelo teto correto de D. O leitor antigo então excluiria o par da lavra. A mudança introduz uma possibilidade de aviso indevido. `x_1_diff.patch:1`, `app/ponto/turnos.py:1062`.

**Falta um RED para essa divergência entre dia civil e dia do turno.** Execução do contraexemplo [nao verificado].

### B2 — A ajuda do comando descreve a regra revogada

`lavrar_teto_do_dia` continua anunciando pares separados pelo teto e nomeando o leitor removido. Sua execução já chama a lavra nova. O comentário do cron também descreve a separação antiga. `app/ponto/management/commands/lavrar_teto_do_dia.py:2`, `:7`, `:20`, `:27`, `app/config/crons.py:557`.

### B3 — A fixture perdeu a cobertura financeira do Comercial

A troca para `TIPO_BASE_TURNO_PARTIDO` resolve a validação do cadastro, que proíbe Comercial atravessando meia-noite. Entretanto, sem intervalo separando blocos, o motor escolhido para essa fixture noturna é `Motor12x36ComEscala`. `app/ponto/tests/test_teto_vira_aviso.py:128`, `app/escala/models.py:370`, `app/escala/servico_jornada.py:153`, `app/ponto/motor_calculo_v2.py:3989`.

Os dez domingos continuam exercitando o teto do pareador comum. A certificação financeira pelo `MotorComercial` ficou descoberta nessa fixture. O A6b cobre Comercial diurno com janela desligada. `app/ponto/turnos.py:1938`, `app/ponto/tests/test_o280_bateria_da_lei.py:2264`.

O tipo-base efetivamente gravado nos colaboradores da HJ026 [nao verificado]. Para certificar o Comercial exigido na pergunta 7, falta representar o cadastro legado correspondente.

### B4 — O RED informado não certifica a causa das falhas

O dado informa candidata verde com 9.875 testes. Entretanto, a rodada sem cura contém quatro erros de carregamento de módulos e um erro no A6. A remoção da cura também remove símbolos que os testes novos importam. `x_9_red.txt:1`, `:2`, `:3`, `app/ponto/tests/test_teto_vira_aviso.py:9`, `app/ponto/tests/test_o280_bateria_da_lei.py:2250`.

A geometria esperada pode ser conferida estaticamente. A mordida individual exige mutantes que conservem a interface nova e restaurem apenas o comportamento defeituoso. A execução dessa lista permanece [nao verificado].

## 1. Os três fechos

| Caminho | Resultado da conferência |
|---|---|
| Fluxo E→S | Corta acima de 26 h. Carimba o excesso após as guardas de pausa deslocada e degeneração. `app/ponto/turnos.py:1434`, `:1469`, `:1476` |
| O68b, inclusive L-115 posicional | Aceita acima do teto declarado, respeitando a próxima entrada. Conserva o limite sem marcos e uma exceção para candidatas recusadas na absorção. `app/ponto/turnos.py:1044`, `:1072` |
| O95 | Aceita acima do teto declarado quando existe fato posterior à pausa. Conserva o limite sem marcos. `app/ponto/turnos.py:1151`, `:1165` |
| Fecho por segmento de vínculo | Chama o mesmo pareador sobre cópias e filtra pelo dia do turno. `app/ponto/turnos.py:1929`, `:1938` |

**O teto diário ainda participa de um veto em O68b**, quando a candidata foi previamente recusada pela absorção. Essa exceção conserva o comportamento anterior dessa classe, expressamente preservada pelo brief. `app/ponto/turnos.py:1362`, `:1071`, `x_4_brief.md:1`.

O limite superior comum é `dur_s > 26 * 3600`. Assim, 1.560 minutos passam pela guarda e 1.561 são recusados nos três fechos, sujeitos às demais condições de aceitação. `app/ponto/turnos.py:377`, `:380`, `:1072`, `:1165`, `:1434`.

A igualdade nas três portas individualmente ainda carece de prova executada. Os controles novos cobrem o fluxo sem marcos e o cadastro de 23 horas. `app/ponto/tests/test_teto_vira_aviso.py:39`, `:49`.

## 2. Leitores e efeitos

| Leitor | O que lê | Antes | Depois |
|---|---|---|---|
| Lavra C9 | Carimbo do pareador | Aberto + saída órfã | Par fechado acima do teto. `app/ponto/services/teto_na_lista.py:56` |
| Cadastro x Realidade | Snapshot, dia e dono | Par separado | Excesso para conferência, com significado histórico preservado. `app/escala/services/cadastro_realidade.py:427` |
| Espelho | Turnos, grade, ata, resultado e DiaPago | Entrada potencialmente ausente | Pode recuperar a entrada e apresentar as duas pontas. `app/ponto/services/espelho.py:462`, `:632`, `:746`, `:784` |
| Gestão de HE | Pontas do espelho e decisão vigente | Pendência incompleta quando faltava a borda | Pendência pelos minutos das duas pontas. `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/gestao_he.py:295` |
| Motor | Geometria do par e cadastro da janela | Turno aberto ou órfão | Período fechado submetido às regras vigentes de apuração. `app/ponto/motor_calculo_v2.py:551`, `:1950`, `:3053` |
| Vigia do fio | Dia e dono da lista | Divergência do par separado | Dia e dono do aviso lavrado. `app/chamados/services/vigia_fio.py:197` |

Nenhum desses leitores converte diretamente `_excesso_do_teto` em HE, desconto ou falta. O único consumidor de produção do carimbo novo encontrado é o leitor de C9. A geometria alterada, por sua vez, chega ao cálculo financeiro existente. `app/ponto/turnos.py:186`, `app/ponto/services/teto_na_lista.py:56`, `app/ponto/motor_calculo_v2.py:1830`, `:1945`.

## 3. Escritores e leitores dos campos alterados

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `timestamp`, `tipo`, identidade da batida | Registro de batida e modelo | Pareador, atribuição de papel e leitor do carimbo. `app/ponto/registro_batida.py:223`, `app/ponto/models.py:28`, `app/ponto/turnos.py:190`, `:1392` |
| `marcos_por_dia`, `hi`, `hf` | Provedor do DNA | Teto e fechos. `app/escala/utils.py:85`, `app/ponto/turnos.py:73`, `:1938` |
| `papel_por_minuto` | Leitor da ata | Pareador e saída posicional. `app/ponto/turnos.py:1542`, `:974`, `:1291` |
| `entrada`, `saida`, `batidas`, `aberto`, `cross_meianoite`, `data_turno` | `_mk` e pós-passes | Motor, grade, espelho e C9. `app/ponto/turnos.py:306`, `:1077`, `:1170`, `:1938` |
| `separadas_na_absorcao` | Ramo de absorção, por identidade das instâncias | Exclusivamente O68b. `app/ponto/turnos.py:1211`, `:1362`, `:1071` |
| `_excesso_do_teto` | `_declara_excesso_do_teto`, chamado pelos três fechos | `pares_acima_do_teto`. `app/ponto/turnos.py:172`, `:196`, `:1076`, `:1169`, `:1476` |
| `teto_min`, `vao_min` | Leitor do carimbo, convertendo segundos em minutos | Lavra e detalhe C9. `app/ponto/turnos.py:205`, `app/ponto/services/teto_na_lista.py:70`, `app/escala/services/cadastro_realidade.py:439` |
| `colab`, `empresa`, `data`, `competencia`, `entrada`, `saida`, `hi`, `hf`, `ec`, `template_id`, `dono` | `medir`, com vínculo do dia e dono do E6 | Agregação, lista C9 e respectivas ações. `app/ponto/services/teto_na_lista.py:65`, `:83`, `app/escala/services/cadastro_realidade.py:434`, `:1094` |
| `pares_fechados`, `rotulo`, `onde_olha`, `itens`, totais e erros | `medir` | Lavra, comando e lista. Outros consumidores dos metadados [nao verificado]. `app/ponto/services/teto_na_lista.py:85`, `:96`, `app/ponto/management/commands/lavrar_teto_do_dia.py:28`, `app/escala/services/cadastro_realidade.py:431` |
| `chave`, `escopo`, `escopo_id`, `data_ref`, `data_ini`, `numerador`, `denominador`, `valor`, `detalhe` | `lavrar` | `ultimo_lavrado`, pela chave histórica e ordenação do snapshot. `app/ponto/services/teto_na_lista.py:96`, `:106` |
| `codigo`, `ec_do_dia`, `template_do_dia`, `dono_do_dia`, `detalhe` da assinatura | `_teto_do_dia` | Lista, ação por dono e vigia. `app/escala/services/cadastro_realidade.py:434`, `:1090`, `:1290` |

O carimbo conserva duração e teto em segundos, fazendo uma única conversão para minutos na publicação. A inconsistência encontrada está na associação dos marcos ao dia, descrita em B1. `app/ponto/turnos.py:183`, `:205`.

## 4. Snapshot histórico e competências

- **Snapshot antigo.** A chave `par_separado_pelo_teto` permanece. Ausência do marcador `pares_fechados` produz o texto «par separado na apuração da época». O teste cobre a leitura sem marcador e sem dono. `app/ponto/services/teto_na_lista.py:13`, `:106`, `app/escala/services/cadastro_realidade.py:431`, `app/ponto/tests/test_col129_teto_vira_lista.py:140`.
- **09 guardada.** A guarda continua cadastrada exclusivamente para 09/2026, condicionada à entrega da empresa, com veto no escritor financeiro. A integridade efetiva dos valores gravados e do TXT [nao verificado]. `app/ponto/services/fechamento.py:39`, `:747`, `:769`, `:1085`.
- **10, 11 e 12.** A geometria nova independe da competência. O recálculo por evento permanece sujeito à L-113 e à guarda preexistente. Isso atende à emenda COMP11-SEM-TRAVA. `app/ponto/turnos.py:1434`, `app/ponto/services/fechamento.py:2145`, `app/docs/LEIS.md:161`.

A lista financeira nominal ao DP, exigida antes do pouso, permanece [nao verificado]. [nao verificado]

## 5. Delta t3 e feriado

**A expectativa de 432 minutos está correta pela regra e pelo cadastro da fixture.** A L-086 emendada determina a dobra conforme o ciclo. O ciclo cadastrado é 6x1, com trabalho em feriado, jornada 21:30–05:42 e ausência de pausa batida. `app/docs/LEIS.md:120`, `app/ponto/tests/test_teto_vira_aviso.py:128`, `:139`, `:153`.

A conta é:

| Componente | Minutos |
|---|---:|
| Vão real | 780 |
| Antecipação pendente | 240 |
| Prorrogação pendente | 48 |
| Base da HE | 492 |
| Intrajornada suprimida indenizada | −60 |
| **Dobra prevista** | **432** |

A janela existente limita a base da HE aos marcos, preservando a cauda noturna no trabalhado. O escritor da dobra desconta o suprimido da base. `app/ponto/motor_calculo_v2.py:1945`, `:1994`, `:2011`, `:3057`, `:3076`.

A asserção t3 cobra `(432, 0, 432, 432)` nas quatro rubricas de extra. A decomposição específica da intrajornada e da base da HE poderia receber asserções próprias. `app/ponto/tests/test_teto_vira_aviso.py:219`.

### A lavra pelo cartório esvazia o RED do teto?

**Não.** O cartório monta a grade que consome o turno do juiz e grava as lâmpadas. A ata realimentará o pareador com os papéis das batidas. Mesmo quando a ata declara E e S, o fecho em fluxo continua sujeito à guarda de duração. `app/ponto/services/cartorio.py:1370`, `app/escala/utils.py:2084`, `app/ponto/turnos.py:1542`, `:1434`.

A fixture exige diretamente o par fechado e o C9 com teto 732 e vão real. Portanto, restaurar o corte diário deve derrubar essas asserções independentemente de a ata conseguir alimentar o cálculo financeiro. `app/ponto/tests/test_teto_vira_aviso.py:188`, `:194`. Execução desse mutante [nao verificado].

## 6. Selos e mutantes

| Teste novo ou invertido | Mordida esperada pela leitura estática | [nao verificado]
|---|---|
| Col129 A e col638 E | Fecho acima do teto, com aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36`, `:69` |
| F, cópias por PK | Uma única publicação do par. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:84` |
| Col879 | Par de 1.287 min com papel válido explicitamente fornecido. `app/ponto/tests/test_h_portao_teto_do_dia.py:23` |
| A6 | Par de 1.020 min, aviso sobre 960 e trabalhado preservado. `app/ponto/tests/test_o280_bateria_da_lei.py:2248` |
| A6b e v3 | Conservação da expectativa financeira com janela desligada. `app/ponto/tests/test_o280_bateria_da_lei.py:2264`, `:3854` |
| L-115 | Candidata posicional de 752 min fecha acima de 720. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:249` |
| Pausa deslocada | Somente a saída definitiva recebe o carimbo. `app/ponto/tests/test_teto_vira_aviso.py:81` |
| O95 | A candidata entra como pausa, há fato posterior e o fecho supera o teto. `app/ponto/tests/test_teto_vira_aviso.py:93` |
| 23 h previstas | 26 h + 1 min é recusado apesar do teto diário maior. `app/ponto/tests/test_teto_vira_aviso.py:49` |
| Lista C9, dono e correção cadastral | Publicação, ação pelo dono e retirada do aviso após correção. `app/ponto/tests/test_col129_teto_vira_lista.py:71`, `:212`, `:250` |
| Domingos e feriado | Par, C9, entrada do espelho, pendência e rubricas. `app/ponto/tests/test_teto_vira_aviso.py:224`, `:227` |

Os controles de degeneração, L-084, nova entrada, 39 horas, absorção e plantão com pausa conservam suas expectativas geométricas. A inclusão de uma terceira batida nos testes de dono BATIDA preserva um furo real para o juiz existente. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:50`, `:96`, `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:133`, `app/ponto/tests/test_teto_vira_aviso.py:57`, `:67`, `app/ponto/tests/test_col129_teto_vira_lista.py:212`.

Além da lista prevista no brief, faltam estes mutantes ou contraexemplos:

- Selecionar os marcos pela data civil quando o par pertence à véspera, conforme B1. `app/ponto/turnos.py:1473`.
- Retirar a limpeza de `_excesso_do_teto` e reaproveitar as mesmas instâncias com cadastro corrigido. `app/ponto/turnos.py:1294`.
- Retirar isoladamente o limite de 26 h da O95, com candidata interna e fato posterior. `app/ponto/turnos.py:1165`.
- Exercitar o Comercial legado nas três portas com janela ativa. `app/ponto/motor_calculo_v2.py:3484`, `:3898`.

A execução individual permanece [nao verificado].

## 7. Vazamento do relógio

A correção com `enterClassContext` registra a limpeza mesmo quando o setup da classe falha. `app/ponto/tests/test_teto_vira_aviso.py:107`.

A hipótese do vazamento é compatível com as duas falhas anteriores:

- `regen_previsto_exato:321` compara hashes cuja representação depende de `repr`, sensível à representação dos datetimes. `app/ponto/management/commands/lavrar_dias_pagos.py:79`.
- `o140:123` exige avanço de `lavrado_em`. Um relógio congelado pode deixar os dois carimbos iguais. `app/ponto/tests/test_o140_apurar_furo_da_exportada.py:123`, `app/ponto/services/dia_pago.py:708`.

A causalidade efetiva das duas falhas [nao verificado]. O relato t2 informa reprodução isolada do hash, mas não execução integrada conclusiva do O140.

## FILA

1. **Substituição de geometria pela ata no motor.** O caminho preexistente pode inserir o período reconhecido pela ata sem consultar o novo limite comum. A prova integrada para uma ata com par acima de 26 h permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:678`, `:717`, `:736`.
2. **HE fora da vigência da janela.** O cálculo existente pode admitir as pontas cruas quando a janela não se aplica. O C9 é informativo. A incidência financeira disso na frota permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:1830`, `:1927`.

O laudo foi feito por leitura estática da cópia e dos anexos. A confirmação independente do hash Git, a execução dos mutantes e os valores de produção permanecem [nao verificado].

## 17/12 22:25 · sessao 86c0d95a5d74 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: executar prova do savepoint e medir com a drenagem corrigida | onde: app/ponto/services/fechamento.py:1476

### 1. Hipótese

O requirements fixa **Django 5.2.14**. A implementação instalada de `django/db/backends/base/base.py` estava indisponível na cópia. A tentativa de leitura pelo Docker encontrou uma restrição de acesso e a solicitação de execução externa foi rejeitada. A recomposição das tuplas permanece [nao verificado]. (`app/requirements.txt:13`)

A hipótese continua prioritária. O mensal executa a lavratura do oráculo dentro de um savepoint e captura suas exceções. O instrumento anterior conserva as entradas executadas na fila, permitindo que uma eventual reconstrução das tuplas provoque novas execuções da mesma função. (`app/ponto/services/fechamento.py:1476-1519`, `x_1_roteiro_c1.md`, função `executar_mensais`, linha [nao verificado])

O roteiro abaixo inclui uma prova executável desse mecanismo e imprime o arquivo e as linhas da implementação efetivamente instalada na sombra.

### 2. Recorte

Em 16/12 foram observados 1.143 POSTs, conforme o anexo. Aplicando o p50 de 1,24 s, uma passagem por 1.143 batidas demandaria aproximadamente **1.417 segundos**. Duas passagens demandariam 2.835 segundos. O número efetivo de batidas persistidas e o custo corrigido permanecem [nao verificado]. (`x_3_sonda_c1.md:7-29`, `x_1_fases.tsv:4-426`)

O roteiro calcula o universo na sombra e adota:

- Duas modalidades se a estimativa couber no orçamento.
- Uma passagem integral por `registrar` se couber. Nesse caso, **k=1**.
- Caso contrário, todas as batidas dos colaboradores lentos identificáveis e uma amostra sistemática do complemento, ordenado por `criado_em, pk`, com `k` calculado e publicado. [nao verificado]

**Limitação do dado recebido:** das 37 batidas lentas, somente três IDs estão disponíveis no texto. A identificação integral dos 28 colaboradores lentos e das batidas rápidas do x_2 permanece [nao verificado]. O roteiro declara essa limitação caso precise recorrer à amostragem. (`x_1_fases.tsv:283,287,408`)

### 3. Roteiro completo

Compatível por leitura com a porta `--rodar`. Executabilidade na sombra [nao verificado]. (`bin/sombra.sh:618-628`)

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# Segunda medida: drenagem destrutiva dos callbacks.
# Somente sombra. Cada batida termina em rollback.
# Executabilidade anterior ao ensaio: [nao verificado].

import io
import os
import sys
import json
import math
import signal
import inspect
import logging
import django

from collections import Counter, defaultdict
from contextlib import (
    contextmanager, ExitStack, redirect_stdout, redirect_stderr,
)
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

INICIO = perf_counter()
TETO = 1500
ATE_MEDIR = INICIO + 1470

from django.conf import settings
from django.db import connection, transaction
from django.db.models.signals import post_save

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro, turnos
from ponto.services import fechamento, dia_pago, cartorio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from folha import export
from chamados.services import disputa_emissao
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]

DIA = date(2026, 12, 16)
FUSO = ZoneInfo("America/Sao_Paulo")
P50_X2 = 1.24
LIMIAR_S = 5.0
NV = "[nao verificado]"

# IDs efetivamente presentes no anexo x_2.
# x_1_fases.tsv:283,287,408
BATIDAS_LENTAS_X2 = {183393, 183395, 183456}

# Pode receber a lista integral se disponibilizada posteriormente.
COLABS_LENTOS_X2 = set()

FASES = (
    "trava_empresa", "mensal", "dia_pago", "cartorio_celula",
    "emissao", "push_mock", "resto", [nao verificado]
)

SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)
SAIDA = sys.stdout
ATUAL = None
EMPRESAS = {}


class Prazo(BaseException):
    pass


def expirar(*args):
    raise Prazo()


def conferir_prazo():
    if perf_counter() >= ATE_MEDIR:
        raise Prazo()


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=str,
    ), file=SAIDA, flush=True)


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def exigir_sombra():
    # app/config/settings/sombra.py:47-65
    assert os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict["NAME"] == "sombra"
    assert connection.settings_dict["HOST"] == "sombra_db"
    assert connection.schema_name == "juliani"
    assert not connection.in_atomic_block
    assert connection.get_autocommit()
    assert not connection.run_on_commit

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        assert cursor.fetchone() == ("sombra", "juliani")


class Medidor:
    def __init__(self, colaborador_id=None):
        self.cid = colaborador_id
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []
        self.competencia = None
        self.competencias = []
        self.execucoes = Counter()
        self.eventos = []
        self.dias_salvamento = set()
        self.dias_cartorio = set()
        self.dias_ato = set()
        self.dias_cartorio_ato = set()
        self.eventos_ato = []
        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []
        self.push = Counter() [nao verificado]
        self.erros = Counter()
        self.avisos = 0
        self.callbacks = []
        self.callback_atual = None
        self.callbacks_restantes = 0
        self.callbacks_guardados_atomic = 0
        self.drenagem_completa = False

    @contextmanager
    def fase(self, nome):
        inicio = perf_counter()
        quadro = [nome, 0.0]
        competencia = self.competencia

        self.pilha.append(quadro)
        self.chamadas[nome] += 1
        try:
            yield
        finally:
            duracao = perf_counter() - inicio
            exclusivo = duracao - quadro[1]
            self.pilha.pop()
            self.segundos[nome] += exclusivo

            if competencia is not None:
                competencia["segundos_fases"][nome] += exclusivo
            if self.pilha:
                self.pilha[-1][1] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        conferir_prazo()
        fase = self.pilha[-1][0] if self.pilha else "resto"
        self.queries[fase] += 1

        if self.competencia is not None:
            self.competencia["queries_fases"][fase] += 1

        # app/folha/export.py:612-613
        aquisicao = (
            fase == "trava_empresa"
            and "FOR NO KEY UPDATE" in str(sql).upper()
        )
        inicio = perf_counter()

        try:
            resultado = execute(sql, params, many, context)
        except Exception as exc:
            self.erros[type(exc).__name__] += 1
            raise

        if aquisicao:
            fim = perf_counter()
            self.sql_trava.append((fim - inicio, fim))

        return resultado

    def repeticoes(self):
        return [
            {"empresa_id": emp, "ano": ano, "mes": mes,
             "colaborador_id": cid, "execucoes": n}
            for (emp, ano, mes, cid), n in self.execucoes.items()
            if n > 1
        ]

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {f: self.segundos[f] for f in FASES},
            "queries_fases": {f: self.queries[f] for f in FASES},
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),
            "competencias": self.competencias,
            "execucoes_mensais_por_competencia": [
                {"empresa_id": emp, "ano": ano, "mes": mes,
                 "colaborador_id": cid, "execucoes": n}
                for (emp, ano, mes, cid), n in self.execucoes.items()
            ],
            "repeticoes_mensais": self.repeticoes(),
            "eventos_mensais": self.eventos,
            "eventos_ato": self.eventos_ato,
            "dias_julgados": len(self.dias_ato),
            "dias_julgados_cartorio": len(self.dias_cartorio_ato),
            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(s for s, _ in self.sql_trava),
            "push_mock": dict(self.push), [nao verificado]
            "erros": sum(self.erros.values()),
            "classes_erro": dict(self.erros),
            "avisos": self.avisos,
            "callbacks": self.callbacks,
            "callbacks_total": len(self.callbacks),
            "callbacks_mensais": sum(c["mensal"] for c in self.callbacks),
            "callbacks_restantes": self.callbacks_restantes,
            "callbacks_guardados_atomic": self.callbacks_guardados_atomic,
            "drenagem_completa": self.drenagem_completa,
        }


def cronometrar(funcao, fase):
    @wraps(funcao)
    def executar(*args, **kwargs):
        m = ATUAL
        if m is None:
            return funcao(*args, **kwargs)

        with m.fase(fase):
            return funcao(*args, **kwargs)

    return executar


def instalar_wraps(patches):
    def instalar(objeto, nome, fase):
        patches.enter_context(patch.object(
            objeto, nome, cronometrar(getattr(objeto, nome), fase)
        ))

    # app/folha/export.py:599-627
    original_trava = export.travar_entrega

    @wraps(original_trava)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return original_trava(empresa_id)

        reentrada = empresa_id in export.entregas_travadas()
        indice = len(m.sql_trava)
        inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = original_trava(empresa_id)

        fim = perf_counter()
        sqls = m.sql_trava[indice:]

        if not reentrada:
            m.inicio_posse[empresa_id] = sqls[-1][1] if sqls else fim

        m.travas.append({
            "empresa_id": empresa_id,
            "reentrada": reentrada,
            "aquisicao_s": fim - inicio,
            "select_for_update_s": sum(s for s, _ in sqls),
            "selects": len(sqls),
        })
        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    original_escopo = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(cid):
        m = ATUAL
        inicio = perf_counter()
        indice = len(m.sql_trava) if m is not None else 0
        entrada = None

        try:
            with original_escopo(cid) as colab:
                entrada = perf_counter()
                EMPRESAS[colab.pk] = colab.empresa_id
                yield colab
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice:]
                m.escopos_mensais.append({
                    "colaborador_id": cid,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - entrada if entrada is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fechamento, "_colaborador_do_evento_travado", escopo_mensal
    ))

    # app/ponto/services/fechamento.py:627,697-728,2195-2197
    original_mensal = fechamento.recalcular_fechamento_mes

    @wraps(original_mensal)
    def mensal(mes, ano, empresa_id=None, colaborador_ids=None,
               *args, **kwargs):
        m = ATUAL
        if m is None:
            return original_mensal(
                mes, ano, empresa_id, colaborador_ids, *args, **kwargs
            )

        if colaborador_ids is not None:
            colaborador_ids = list(colaborador_ids)

        item = {
            "mes": mes,
            "ano": ano,
            "callback": m.callback_atual,
            "colaborador_ids": colaborador_ids,
            "processados": NV,
            "segundos_fases": Counter(),
            "queries_fases": Counter(),
        }

        anterior = m.competencia
        m.competencia = item
        m.competencias.append(item)
        inicio = perf_counter()

        try:
            with m.fase("mensal"):
                # O caminho da batida nomeia um colaborador.
                # Para eventual escopo amplo, usa o universo canonico.
                if colaborador_ids is None:
                    qs = fechamento.universo_da_competencia(
                        mes, ano, empresa_id
                    )
                    lote = kwargs.get("_empresas_do_lote")
                    if lote is not None:
                        qs = qs.filter(empresa_id__in=lote)

                    donos = list(qs.values_list("pk", "empresa_id"))
                    item["consulta_instrumentacao_escopo"] = True
                else:
                    donos = [
                        (cid, EMPRESAS.get(cid))
                        for cid in dict.fromkeys(colaborador_ids)
                    ]
                    item["consulta_instrumentacao_escopo"] = False

                chaves = []
                for cid, emp in donos:
                    if emp is None:
                        m.erros["empresa_desconhecida"] += 1
                    chave = (emp, ano, mes, cid)
                    chaves.append(chave)
                    m.execucoes[chave] += 1

                    if m.execucoes[chave] > 1:
                        m.erros["repeticao_mensal"] += 1

                item["chaves"] = chaves

                resultado = original_mensal(
                    mes, ano, empresa_id, colaborador_ids,
                    *args, **kwargs
                )

            if isinstance(resultado, int):
                item["processados"] = resultado
            elif isinstance(resultado, tuple) and isinstance(resultado[0], int):
                item["processados"] = resultado[0]

            return resultado
        finally:
            item["total_inclusivo_s"] = perf_counter() - inicio
            m.competencia = anterior

    patches.enter_context(patch.object(
        fechamento, "recalcular_fechamento_mes", mensal
    ))

    # app/ponto/registro_batida.py:254-262
    original_evento = fechamento.recalcular_por_evento

    @wraps(original_evento)
    def evento(colaborador, quando, **kwargs):
        if ATUAL is not None:
            dias = kwargs.get("dias_da_jornada")
            ATUAL.eventos.append({
                "colaborador_id": getattr(colaborador, "pk", colaborador),
                "dias": [
                    fechamento._so_a_data(d)
                    for d in ((quando,) if dias is None else dias)
                ],
                "motivo_batida": kwargs.get("motivo") in (
                    "batida", "batida com conflito revisado"
                ),
                "serializar": bool(kwargs.get("serializar")),
            })

        return original_evento(colaborador, quando, **kwargs)

    patches.enter_context(patch.object(
        fechamento, "recalcular_por_evento", evento
    ))

    # app/ponto/turnos.py:3281-3293
    original_julgamento = turnos.julgamento_do_salvamento

    @wraps(original_julgamento)
    def julgamento(batida, *args, **kwargs):
        resultado = original_julgamento(batida, *args, **kwargs)
        if ATUAL is not None:
            ATUAL.dias_salvamento.update(
                (batida.colaborador_id, d) for d in resultado.dias
            )
        return resultado

    patches.enter_context(patch.object(
        turnos, "julgamento_do_salvamento", julgamento
    ))

    # app/ponto/services/cartorio.py:2397-2503
    original_julgar = cartorio.julgar_celula

    @wraps(original_julgar)
    def julgar(colaborador, data, *args, **kwargs):
        m = ATUAL
        if m is None:
            return original_julgar(colaborador, data, *args, **kwargs)

        with m.fase("cartorio_celula"):
            resultado = original_julgar(
                colaborador, data, *args, **kwargs
            )

        if resultado is not None:
            m.dias_cartorio.add((colaborador.pk, data))
        return resultado

    patches.enter_context(patch.object(cartorio, "julgar_celula", julgar))
    instalar(cartorio, "julgar_colab", "cartorio_celula")

    # app/ponto/services/fechamento.py:1425-1519
    instalar(dia_pago, "lavrar", "dia_pago")

    # app/ponto/portas/celula.py:1488-1547,1615,1786-1821
    for nome in (
        "lavrar_veredito", "carimbar", "carimbar_precedencia",
        "salvar_e_emitir", "emitir_evento_celula",
    ):
        instalar(celula, nome, "cartorio_celula")

    # app/ponto/services/cartorio.py:32
    instalar(cartorio, "carimbar", "cartorio_celula")
    instalar(cartorio, "carimbar_precedencia", "cartorio_celula")

    # app/ponto/management/commands/detectar_ausencias.py:574,822
    instalar(Command, "_abrir_chamado", "emissao")
    instalar(Command, "_repassar_sem_par", "emissao")

    # app/chamados/services/disputa_emissao.py:301,649,1046,1347
    for nome in (
        "gerar_perguntas_disputa", "criar_ou_atualizar_disputa",
        "criar_disputa_a_partir_de_chamados_orfaos",
        "criar_disputa_ancora_de_chamado",
    ):
        instalar(disputa_emissao, nome, "emissao")

    # app/chamados/models.py:899-900,1120-1121,3313
    for classe, nome in (
        (ChamadoColaborador, "abrir"),
        (ChamadoColaborador, "criar"),
        (PerguntaDisputa, "abrir"),
    ):
        original = classe.__dict__[nome].__func__
        patches.enter_context(patch.object(
            classe, nome, classmethod(cronometrar(original, "emissao"))
        ))

    # app/chamados/push_utils.py:12-120
    # app/chamados/fcm_utils.py:49-106
    def mock_push(nome, retorno):
        def executar(*args, **kwargs):
            if ATUAL is not None:
                with ATUAL.fase("push_mock"): [nao verificado]
                    ATUAL.push[nome] += 1 [nao verificado]
            return retorno
        return executar

    for nome in ("push_dp", "push_supervisao"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, None) [nao verificado]
        ))

    for nome in ("push_colaborador", "_enviar_push_usuario"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, { [nao verificado]
                "ok": False, "motivo": "sombra",
                "enviadas": 0, "expiradas": 0, "falhas": 0,
            })
        ))

    for nome in ("push_fcm", "push_fcm_colaborador"): [nao verificado]
        patches.enter_context(patch.object(
            fcm_utils, nome, mock_push(nome, {
                "ok": False, "motivo": "sombra",
                "token_invalido": False,
            })
        ))

    def log_numerico(logger, record):
        m = ATUAL
        if m is None:
            return

        if record.levelno >= logging.WARNING:
            m.avisos += 1

        if record.exc_info and record.exc_info[0]:
            m.erros[record.exc_info[0].__name__] += 1
            return

        mensagem = str(re

[truncado em 20000 de 47885 caracteres]

## 17/12 22:15 · sessao dc952c1bf03b · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: corrigir a drenagem dos callbacks e repetir a medida estratificada | onde: app/ponto/services/fechamento.py:1477

**O mensal responde por 96,94% do tempo lento medido. Entretanto, todas as medições lentas atingiram o limite artificial de callbacks do instrumento.** Isso compromete a atribuição causal dos 527 POSTs lentos de produção. (`x_1_fases.tsv:4-426`, x_2, função `executar_mensais`, linha original [nao verificado]).

## 1. Distribuição dos tempos

O TSV entregue contém **423 medições de 212 batidas distintas**, envolvendo 158 colaboradores. São 212 reapresentações e 211 registros. Todas pertencem à recepção de 16/12. A conferência de 15/12 ficou pendente. (`x_1_fases.tsv:1-426`, numeração do anexo recebido).

Percentis calculados por interpolação linear, em segundos, sobre as 423 linhas, inclusive falhas. A participação usa exclusivamente as 70 linhas com `total_s > 5`. (`x_1_fases.tsv:4-426`).

| Fase | p50 | p90 | p99 | Max | Segundos nas lentas | Participação |
|---|---:|---:|---:|---:|---:|---:|
| Total | 1,240 | 50,853 | 104,981 | 126,022 | 4.602,257 | 100% |
| Mensal | 0,488 | 49,185 | 102,312 | 123,040 | 4.461,408 | **96,94%** |
| Trava Empresa | 0,001 | 0,061 | 0,067 | 0,073 | 4,362 | 0,09% |
| DiaPago | 0,013 | 0,693 | 0,949 | 1,035 | 53,385 | 1,16% |
| Cartório/célula | 0,433 | 0,890 | 1,324 | 1,916 | 38,639 | 0,84% |
| Emissão | 0 | 0 | 0,047 | 0,731 | 0 | 0% |
| Push mock | 0 | 0 | 0 | 0 | 0 | 0% | [nao verificado]
| Resto | 0,110 | 0,624 | 1,260 | 1,796 | 44,462 | 0,97% |

Há uma diferença residual de arredondamento entre a soma das fases e o total. O tempo foi contabilizado de maneira exclusiva pelo `Medidor.fase` do x_2.

### Estratificação

As 70 medições lentas correspondem a 37 batidas e 28 colaboradores distintos. Todas apresentam `estado=falha`, 101 callbacks mensais contabilizados, 100 avisos e 500 queries de DiaPago. (`x_1_fases.tsv:4-426`).

| Marcador diagnóstico | TP | FP | FN | TN |
|---|---:|---:|---:|---:|
| `q_mensal >= 1000` | 70 | 0 | 0 | 353 |
| `callbacks_mensais >= 100` | 70 | 0 | 0 | 353 |
| `q_mensal >= 1000`, reapresentar | 37 | 0 | 0 | 175 |
| `q_mensal >= 1000`, registrar | 33 | 0 | 0 | 178 |

Fonte da matriz: `x_1_fases.tsv:4-426`.

As rápidas têm até 486 queries mensais e as lentas começam em 15.501. Há uma separação perfeita pelo **volume de trabalho executado**, cuja causa ainda precisa ser identificada.

- `competencias_abertas_empresa` apresenta os mesmos valores de 3, 4 e 30 em rápidas e lentas. (`x_1_fases.tsv:4-426`).
- As listas de `competencias`, `eventos_mensais` e `escopos_mensais` estão truncadas. Suas cardinalidades completas e os atributos de pendências por colaborador permanecem [nao verificado].
- IDs foram utilizados exclusivamente para contar batidas e colaboradores.

**FOLHA-ESTRATIFICA ainda aberta.** Queries e callbacks são marcadores do trabalho realizado. O atributo antecedente que explica esse trabalho permanece [nao verificado]. Faltam também o universo integral e a conferência sem ajuste da competência anterior. (`app/docs/CORTES.md:710`).

## 2. O que roda dentro do mensal

### Disparo e custo

1. A API chama `registrar_batida`, que cria a batida e chama `_fechamento_por_evento`. (`app/api/views.py:660`, `app/ponto/registro_batida.py:222-229`).
2. A porta reúne os dias julgados e lavrados, acrescidos da data do turno quando disponível, e chama `recalcular_por_evento(serializar=True)`. (`app/ponto/registro_batida.py:254-262`).
3. `_rodar` determina as competências pela janela da empresa, deduplica as chaves empresa/competência e chama `recalcular_fechamento_mes` para aquele colaborador. (`app/ponto/services/fechamento.py:1926-1929,2178-2216`).
4. O escritor carrega os insumos da janela inteira, processa as fatias do período, atualiza o fechamento e lavra DiaPago motor e oráculo. (`app/ponto/services/fechamento.py:828-855,935-967,1386,1425-1508`).

A unidade de reconstrução é a competência do colaborador. Dois dias pertencentes a janelas distintas podem provocar dois recálculos. (`app/ponto/services/fechamento.py:2185-2205`).

A razão histórica está documentada na própria porta. O gravado ficava defasado em relação ao cálculo ao vivo. A escolha do mensal inline apoiou-se numa medida antiga de p50 de 122 ms e p95 de 243 ms. (`app/ponto/registro_batida.py:232-241`, `app/ponto/services/fechamento.py:2134-2140`).

### Achado central — as 100 passagens

| Batida de ensaio | Mensal acumulado | Primeiro escopo mensal | Queries mensal | Callbacks |
|---|---:|---:|---:|---:|
| 183393, registrar | 42,358 s | 0,427 s | 15.801 | 101 |
| 183395, registrar | 123,040 s | 1,309 s | 22.802 | 101 |
| 183456, reapresentar | 33,332 s | 0,350 s | 16.401 | 101 |

Fonte: `x_1_fases.tsv:283,287,408`.

A primeira competência visível nesses registros é 12/2026. A quantidade de competências distintas permanece [nao verificado].

O x_2 mantém as entradas executadas em `run_on_commit` e identifica uma entrada nova pela identidade da tupla, `entrada is antiga`. Seu contador chega a 101 e aborta antes de executar a 101ª entrada. O código também contém savepoints no processamento mensal e captura falhas do oráculo. (`app/ponto/services/fechamento.py:1477-1519`, x_2, função `executar_mensais`, linha original [nao verificado]).

**Hipótese prioritária:** o rollback de um savepoint recompõe as tuplas sobreviventes, fazendo o instrumento reconhecer novamente a mesma função como pendente. A implementação do Django responsável por essa recomposição e a exceção concreta de cada passagem permanecem [nao verificado].

Os 500 acessos de DiaPago, os 100 avisos e o primeiro escopo inferior a 1,4 s sustentam investigar essa hipótese antes de interpretar os 42 s como custo de uma única lavratura. (`x_1_fases.tsv:10-11,283,287,408`).

## 3. O que a sombra reproduz da produção

A trava de Empresa usa `select_for_update(no_key=True)` e permanece até o fim da transação. O mensal serializado adquire Empresa e Colaborador antes de carregar os insumos. (`app/folha/export.py:599-627`, `app/ponto/services/fechamento.py:2243-2263`).

Na sombra, `travar_entrega` consumiu apenas 4,362 s somados nas 70 medições lentas. A transação externa de ensaio prolonga a posse até o rollback e favorece reentradas. (`x_1_fases.tsv:4-426`, `app/folha/export.py:599-627`).

Em produção, POSTs de colaboradores da mesma empresa podem disputar a trava enquanto outra transação executa o mensal. A duração dessa fila permanece [nao verificado].

O x_3 registra:

| Recepção | POSTs > 5 s | POSTs rápidos com mensal |
|---|---:|---:|
| 16/12 | 260 | 678/883 (76,78%) |
| 15/12 | 267 | 716/852 (84,04%) |
| Total | 527 | 1.394/1.735 |

Fonte: `x_3_sonda_c1.md:7-29`.

**O custo intrínseco de uma execução mensal ainda não explica comprovadamente os 527 POSTs.** A repetição observada na sombra poderia inflar o custo medido, enquanto a concorrência de produção poderia inflar a espera. A atribuição dos 8.029,737 s de produção permanece [nao verificado]. (`x_3_sonda_c1.md:43-49`).

## 4. ENTRADA-DE-OBRA

### (1) Já faz?

**Parcialmente.** A obra já está registrada no BACKLOG. A arquitetura de consumidor financeiro existe para regenerações, com pedido persistido, execução idempotente e baixa após lavra ou veto reconhecido. A batida continua agendando o mensal inline. (`app/docs/BACKLOG.md:819`, `app/chamados/reconciliador.py:1635-1661`, `app/ponto/registro_batida.py:261-262`).

### (2) Quanto afeta?

| Unidade | Medida |
|---|---:|
| Colaboradores medidos | 158 |
| Colaboradores com medição lenta | 28 |
| Batidas distintas medidas | 212 |
| Batidas distintas lentas | 37 |
| Dia de recepção e fato | 16/12 |
| POSTs lentos em produção, 15 e 16/12 | 527 |

Fontes: `x_1_fases.tsv:4-426`, `x_3_sonda_c1.md:7-29`.

Os 28 colaboradores ultrapassam o limiar quantitativo da ENTRADA-DE-OBRA, mas a classe causal ainda precisa ser confirmada pelo instrumento corrigido. (`CLAUDE.md:233-239`, `app/docs/CORTES.md:710`).

### (3) Cabe na origem?

**A menor cura candidata no aplicativo é o Transactional Outbox**, já previsto para esta obra. (`app/docs/BACKLOG.md:819`, `app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10,15-22`).

Confirmado o custo relevante do mensal real, a porta da batida deve persistir o pedido de recálculo por competência afetada no atomic do fato. O consumidor financeiro existente executa o mesmo escritor mensal, com identidade do fato, idempotência e guardas transacionais.

Há infraestrutura aproveitável em `emitir_evento_celula`, `_emitir_pedido_recalculo` e `_consumir_recalculo_da_regen`. A representação deve cobrir também batidas sem célula materializada ou sem mudança de ata. (`app/ponto/portas/celula.py:1488-1546`, `app/escala/models.py:1987-2017`, `app/chamados/reconciliador.py:1635-1661`).

**Leitores afetados pelo momento da atualização:**

- Exportação e suas guardas (`app/folha/export.py:832,900`, `app/folha/porta_export.py:290,624`).
- Tela de fechamento e retrato da folha (`app/ponto/views.py:1158-1159`, `app/folha/retrato_folha.py:1171,1427`).
- DiaPago, espelho e calendário do aplicativo (`app/ponto/services/dia_pago.py:831-853`, `app/api/views.py:1508,1637`).

O RED proposto é uma batida pela porta real, com commit efetivo, que prove: [nao verificado]

- Pedido financeiro durável por competência atingida e zero recálculo mensal executado na pilha do POST.
- Após consumo, igualdade das lavras com o escritor mensal atual.
- Rollback sem pedido persistido, idempotência, preservação do pedido em falha e respeito às guardas financeiras.

Existe precedente para o RED do consumidor em `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-121`. O selo atual conta o agendamento do callback. (`app/ponto/tests/test_selo_chokepoint_escrita.py:301-319,344-347`).

**Leis lidas:** L-030, L-095, L-113, o corte do O-OUTBOX e ESPELHO-ONLINE. Trabalho longo deve ir para job. O prazo máximo admissível de defasagem financeira da batida permanece [nao verificado]. O contrato do consumidor de célula estabelece um minuto, e a norma de frescor exige atualização quando muda o cálculo. (`app/docs/LEIS.md:78,115,160`, `app/docs/INFRA.md:40`, `app/docs/CORTES.md:524,685`).

## 5. Recorte para decidir em menos de 30 minutos

A próxima sombra deve resolver **a origem das 100 passagens**.

1. Corrigir `executar_mensais` para identificar a função agendada por identidade estável, preservando sentinelas e distinguindo callbacks do preparo. Há precedente em `app/chamados/tests/_ato_da_fixture.py:22-26` e `app/chamados/services/foto_e4b.py:70-92`.
2. Selecionar três casos do estrato lento, um por empresa observada, e três controles rápidos. Executar os dois modos do x_2.
3. Imprimir as competências completas, a identidade ordinal de cada função, novos agendamentos, duração por execução e classe sanitizada da exceção.
4. Comparar a primeira execução com o acumulado, verificando se as 100 passagens desaparecem.

Com o máximo observado de 126,022 s, as 12 medições caberiam em aproximadamente 25,2 minutos antes do preparo. Tempo efetivo [nao verificado]. Aplicar teto de 1.800 s. (`x_1_fases.tsv:287`).

**Decisão de entrada: medida pendente.** Confirmar a repetição instrumental precede a escolha da cura do aplicativo. O contrato O-OUTBOX oferece a candidata estrutural para trabalho mensal comprovadamente longo. A estratificação causal e seu impacto em produção ainda estão abertos. (`app/docs/CORTES.md:710`, `app/ponto/services/fechamento.py:2137-2139`).

Leitura somente. Nenhum arquivo criado, editado ou apagado. Hash Git da cópia [nao verificado].

## 17/12 22:14 · sessao 8eab3baaefc5 · - · - · origem=Ronald (tmux)

**Cura candidata:** deslocar a lavra mensal da batida para o consumidor financeiro existente, reaproveitando `EventoCelula` e `pedido_recalculo`. Padrão Transactional Outbox (`app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10`). A própria porta declara que enfileiraria o trabalho caso ele passasse a custar segundos (`app/ponto/services/fechamento.py:2137-2139`).

O consumidor deve preservar a atualização das projeções, conforme `app/docs/CORTES.md:685`, e distinguir competência pendente de competência atualizada pelo carimbo existente (`app/ponto/services/fechamento.py:1963-2052`). Prazo máximo admissível de defasagem do dinheiro da batida [nao verificado].

**RED:** commit real da batida sem execução mensal inline, pedido durável por competência afetada, consumidor produzindo a mesma lavra, idempotência, rollback e preservação da guarda. Há precedente de testes financeiros do consumidor em `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-121`.

Os 100 avisos e 101 callbacks das medições lentas exigem primeiro confirmar a hipótese de repetição instrumental por identidade da tupla de `run_on_commit` em x_2. A causa dessas repetições em produção permanece [nao verificado].

## 17/12 22:12 · sessao 540c664d12fd · - · - · origem=Ronald (tmux)

A amostra contém 423 medições de 212 batidas, com 70 medições lentas, envolvendo 37 batidas e 28 colaboradores. As lentas somam 4.602,257 s, dos quais 96,94% estão no mensal (x1).

Todas têm a assinatura do limite artificial do roteiro, 101 callbacks contabilizados e apenas 100 executados. A hipótese de reexecução da mesma função após reconstrução da fila por rollback permanece [nao verificado]. O padrão existente de identificação pela callable pode ser consultado em `app/chamados/tests/_ato_da_fixture.py:22-26`.

A menor confirmação consiste em repetir os casos lentos com a drenagem corrigida, preservando as sentinelas e registrando a identidade dos callbacks e a classe da exceção. A transferência do mensal para o consumidor, caso a medição corrigida sustente a decisão, já possui mecanismo financeiro em `app/chamados/reconciliador.py:1590-1592,1635-1661`. A estratificação causal integral continua pendente conforme `app/docs/CORTES.md:710`.

## 17/12 22:11 · sessao d1754ee24d13 · - · - · origem=Ronald (tmux)

A assinatura dos lentos do x1 é compatível com reexecução artificial pelo instrumento. Todos atingem 101 callbacks, limite explícito do x2 após 100 execuções, com 100 avisos e 101–102 erros. O primeiro escopo mensal dura aproximadamente 0,33–1,31 s.

A hipótese principal é a reconstrução das tuplas de `run_on_commit` quando o savepoint do oráculo falha. O instrumento identifica entradas pela identidade da tupla, podendo executar novamente a mesma função. A implementação Django e o erro específico permanecem [nao verificado]. O caminho de recusa existe em `app/ponto/services/dia_pago.py:347-353`, isolado pelo savepoint de `app/ponto/services/fechamento.py:1474-1516`.

A batida já agrupa dias julgados em competências distintas e restringe a lavra ao colaborador. `app/ponto/registro_batida.py:254-262`, `app/ponto/services/fechamento.py:2178-2205`. A apuração percorre a janela inteira, inclusive motor por fatias, mensal e DiaPago. `app/ponto/services/fechamento.py:828-855,935-967,1386,1425-1508`.

Próxima medida: executar uma batida do estrato 101 e um controle rápido, em ambos os modos, retirando cada ocorrência mensal executada da fila e conservando as sentinelas. Censar novos agendamentos, funções, competências e classe do erro. A fila artificial e a concorrência real de Empresa precisam ser distinguidas antes de escolher a cura. `app/folha/export.py:582-627`.

## 17/12 22:11 · sessao b71c55053c84 · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir as quatro correções e encaminhar o censo herdado | onde: escala/tests/test_contract_juiz_escala.py:235

Entrega em [r.md](r.md), com o diff sem commit. [nao verificado]

- **Mypy:** quatro erros tratados com anotações de tipo no motor. Execução [nao verificado]. `motor_calculo_v2.py:2761`
- **Catraca:** composição registrada. Cinco testes locais passaram. Mutante retirando as três funções acrescentadas reproduziu o RED. `test_medida_turno_do_par.py:513` [nao verificado]
- **API:** fixture ajustado, asserções preservadas. `test_espelho_app_fonte_e_geometria.py:99`
- **Relógio:** gabarito `(735, 366, 0, 0)` pela regra V2. Mutante `e = e_anterior` recuperou o corte antigo de 726 minutos. `motor_calculo_v2.py:1921`

**Bloqueio restante:** o censo esperava `{}` e mediu um tomador no motor, existente desde a c53 da obra de intervalo. A alteração desse gabarito excederia o aval V2. `escala/tests/test_contract_juiz_escala.py:235`

Suíte integrada e certificação RED-CERTO [nao verificado]. [nao verificado]

## 17/12 22:02 · sessao 18910633befb · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: bateria de mutantes e inteira | onde: app/colaboradores/views_fase.py:108

## BLOQUEIO

**Os dois bloqueios da c9 caíram.** A redução decidida pelo LAÇO foi implementada.

- **Âncora inválida de 1940.** Saiu a comparação de igualdade entre fases. A tela apresenta a data proposta, independentemente da validade da âncora anterior. `app/escala/services/fase_na_tela.py:213`, `app/templates/colaboradores/partials/_fase_12x36.html:26`
- **Alteração de dias anteriores a D.** Saíram as promessas de preservação do resumo, dos três rádios e da legenda. O cinza identifica exclusivamente plantões projetados antes do início proposto. `app/colaboradores/views_fase.py:108`, `app/templates/colaboradores/partials/_fase_12x36.html:36`, `:40`, `:50`, `app/templates/colaboradores/partials/_calendario_fase.html:24`

## FILA

1. **Furos e mensagem do POST.** O POST ainda acrescenta a estimativa calculada antes da gravação. Ela pode divergir das células efetivamente regeneradas. A trilha também conserva os totais da prévia. Comportamento herdado da base. `app/escala/services/impacto_troca.py:39`, `app/colaboradores/services/vinculo.py:160`, `:369`, `:375`, `app/templates/colaboradores/partials/_salvar_vinculo.html:5`

2. **Outras recusas e histórico.** O botão inicial existe durante o carregamento do parcial. A antecipação da recusa funciona após a resposta HTMX. A porta continua responsável pelos demais vetos, e a projeção anterior a D continua baseada no vínculo ativo. `app/templates/colaboradores/partials/painel_vinculo.html:157`, `:173`, `app/colaboradores/services/vinculo.py:92`, `:109`, `:151`, `app/colaboradores/views_fase.py:47`

3. **Submit no drawer.** Permanece o alvo herdado da lista, `#row-{{ colab.pk }}`. O percurso completo em navegador pelas duas cascas está [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:138`

4. **24x48.** Continua a divergência herdada entre o projetor, que usa módulo 2, e o cálculo do vínculo, que usa módulo 3. `app/escala/services/propositor.py:221`, `app/escala/models.py:1436`

5. **Relógios restantes.** Juiz, executor, cópia de folgas e reconciliação ainda possuem leituras independentes. O calendário do editor de tipo conserva `date.today()`. `app/colaboradores/services/vinculo.py:88`, `:181`, `:213`, `app/colaboradores/services/pos_vinculo.py:62`, `app/escala/services/fase_na_tela.py:250`

6. **Cadastro legado.** Âncora inválida, geradora vencida e cobertura inconsistentes continuam sendo casos de cadastro. Os contraexemplos estão representados nos testes. Estoque em produção [nao verificado]. `app/escala/models.py:1431`, `app/escala/alimentacao.py:283`, `app/colaboradores/tests/test_fase_12x36_tela.py:168`, `:223`

A sexta pendência específica do laudo c9, referente à comparação com âncora ausente, desapareceu com a retirada da própria comparação. `app/escala/services/fase_na_tela.py:229`, `app/colaboradores/tests/test_fase_12x36_tela.py:807`

## 1. Datas apresentadas e enviadas

| Opção | `data_inicio` | `data_ancora` |
|---|---|---|
| Mudança | `desde_mudanca` | `ancora_derivada` |
| Vínculo | `desde_vinculo` | `ancora_derivada` |
| Declarada | `declarada` | `declarada` |

A origem dos três pares está em `app/colaboradores/views_fase.py:93`.

O resumo usa `data_inicio`. O script escreve essa mesma variável no formulário. A data do turno e o campo oculto usam igualmente `cal.ancora`. O motivo da opção declarada também foi corrigido para «data declarada». `app/colaboradores/views_fase.py:92`, `:108`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `:26`, `:54`

O POST lê os dois campos diretamente, preservando seus significados. `app/colaboradores/services/vinculo.py:81`, `:85`

## 2. Piso e Salvar

**Um único juiz do piso.** GET e POST chamam `piso_do_inicio_do_vinculo` e `recusa_do_piso_do_vinculo`. A comparação é estritamente `<`, admitindo a igualdade. O corte vem da empresa. `app/colaboradores/services/vinculo.py:53`, `:72`, `:88`, `app/colaboradores/views_fase.py:106`, `app/ponto/janelas.py:78`

A view injeta o dia civil local uma vez. O POST também usa `timezone.localdate()`. O parcial consome `recusa_piso` para retirar ou recolocar o botão pelo mesmo componente OOB. `app/colaboradores/views_fase.py:55`, `:106`, `app/colaboradores/services/vinculo.py:88`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`

O selo diferencia corretamente a véspera e o dia do corte 15, inclusive com processo em UTC e data local ainda no dia anterior. `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `:578`

## 3. Remoções e selos existentes

- O censo por `rg` encontrou `mesma_fase` somente na asserção que exige a ausência da chave. Não encontrei consumidor de produção remanescente da comparação. `app/colaboradores/tests/test_fase_12x36_tela.py:807`
- `contra` continua necessário para determinar o início da vigência que cobre o dia errado. A retirada da chave de contexto é correta. `app/colaboradores/views_fase.py:69`, `:75`
- As asserções sobre ausência de vínculo ativo e âncora não informada permanecem cobertas pelo O308, apesar da retirada dos testes específicos da comparação. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:94`, `:99`, `:106`
- **O207 íntegro.** Conserva as três opções, a declaração anterior à sugestão, o POST extraído do HTML, a recusa direta, a idempotência e a proteção do DNA exportado. `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:130`, `:146`, `:192`, `:236`, `:271`, `:330`
- **`_fase_ciclo.html` íntegro.** Consome o calendário compartilhado com `com_batidas=False`, sem receber `mostrar_alcance`. O teste exige que a legenda nova fique exclusivamente no vínculo. `app/templates/colaboradores/partials/_fase_ciclo.html:4`, `app/colaboradores/views_fase.py:145`, `app/colaboradores/tests/test_fase_12x36_tela.py:883`

## 4. Selos da c10

Os contraexemplos mantêm as precondições, o GET, o POST com os parâmetros conferidos na prévia e as asserções de releitura.

| Caso | Asserção de antes e depois | Selo |
|---|---|---|
| c8 — vínculo com fim | Plantão sem cobertura passa a possuir vínculo gerador. | `app/colaboradores/tests/test_fase_12x36_tela.py:127` |
| c8 — geradora vencida | Geradora substituída e `trabalha=None` convertido em `False`. | `app/colaboradores/tests/test_fase_12x36_tela.py:168` |
| c9 — âncora de 1940 | Fase desconhecida passa a plantão calculável com a âncora declarada. | `app/colaboradores/tests/test_fase_12x36_tela.py:223` |
| c9 — fechamento em D−1 | Em 22/10, antes de D=24/10, a célula ganha cobertura e passa de `False` a `True`. | `app/colaboradores/tests/test_fase_12x36_tela.py:263` |

Os dois testes novos falham estaticamente contra a c9 pelas asserções dos textos propostos. Ambos também verificam a ausência das antigas promessas no HTML. `app/colaboradores/tests/test_fase_12x36_tela.py:241`, `:285`, `:32`

Os testes ajustados conservam as verificações de datas, âncoras e projeções. A expectativa retirada corresponde à comparação abandonada pelo LAÇO. `app/colaboradores/tests/test_fase_12x36_tela.py:416`, `:633`, `:728`, `:793`

O recorte registra **1.824 testes verdes** na candidata e **29 falhas em 120 testes** sem a cura da volta, incluindo os dois contraexemplos novos. `x_9_red.txt:1`, `:2`, `:5`, `:6` [nao verificado]

A linha exata de cada falha RED e a execução individual dos mutantes estão [nao verificado]. A bateria posterior permanece pendente conforme o corte informado.

## 5. Quem escreve e quem lê

| Campo ou dado | Escritor | Leitor |
|---|---|---|
| `modo_inicio`, `data_declarada`, `dia`, `ancora`, `mes`, `ano` | Controles em `app/templates/colaboradores/partials/_fase_12x36.html:22`, `:33`, `:46` e `_calendario_fase.html:8` | `app/colaboradores/views_fase.py:56`, `:83`, `:96` |
| `template_id`, `data_inicio`, `data_ancora`, `modo`, `confirm_txt` | `app/templates/colaboradores/partials/painel_vinculo.html:155`, `_fase_12x36.html:19`, `:54`, `_salvar_vinculo.html:4` | `app/colaboradores/services/vinculo.py:79`, `:163` |
| `EscalaColaborador.data_inicio`, `data_ancora_colaborador`, `origem_ancora`, `tipo_escala`, `posto`, `ativa`, `data_fim` | `app/colaboradores/services/vinculo.py:293`, `:307`, `:656`, `:989`, `:999` | `app/colaboradores/views_fase.py:47`, `app/escala/services/fase_na_tela.py:161`, `app/escala/alimentacao.py:283`, `app/escala/models.py:1414` |
| `Colaborador.empresa_id`, `Empresa.dia_inicio_competencia` | `app/colaboradores/views.py:563`, `:574`, `:1288`, `:1418` | `app/colaboradores/services/vinculo.py:67`, `app/ponto/janelas.py:59` |
| `TipoEscala.tipo_ciclo`, horários, `folga_calendario_padrao` | `app/escala/services/cadastro_tipo.py:179`, `:194`, `:220`, `:309` | `app/colaboradores/views_fase.py:53`, `app/escala/services/propositor.py:218`, `app/colaboradores/services/vinculo.py:175` |
| `EscalaColaborador.folga_calendario` | `app/colaboradores/services/vinculo.py:179`, `:477` | `app/colaboradores/views.py:243`, `app/escala/folgas.py:175` |
| `FolgaCalendario.modo`, `celulas`, tamanhos | `app/escala/folgas.py:634`, `:643`, `:693` | `app/escala/folgas.py:43`, `app/colaboradores/views.py:309` |
| `FolgaDia.data`, vínculo e `calendario_origem` | `app/escala/folgas.py:210`, `:374`, `:380` | `app/escala/alimentacao.py:97`, `app/escala/models.py:1421` |
| `CelulaDia.data`, `colaborador_id`, `trabalha`, `escala_geradora`, `origem`, `dna` | `app/ponto/portas/celula.py:341`, `:347`, `:725`, `:1041` | `app/escala/alimentacao.py:77`, `:283`, `app/escala/models.py:1233` |
| `trabalha_em_feriado` | `app/colaboradores/services/vinculo.py:316`, `:916` | `app/escala/models.py:1515`, `:1540` |
| `Posto.municipio` e dados do feriado | `app/colaboradores/services/estrutura.py:67`, `:103`, `app/core/views_config.py:65`, `:83` | `app/core/feriados.py:57`, `:70`, `:124` |
| Batidas usadas na projeção | `app/ponto/registro_batida.py:223` | `app/ponto/turnos.py:2992`, `app/escala/services/fase_na_tela.py:40` |
| `cal`, três prévias, `casa_pct`, totais, `mes_anterior_ao_inicio` | `app/escala/services/fase_na_tela.py:205`, `:228`, `app/colaboradores/views_fase.py:102` | `app/templates/colaboradores/partials/_fase_12x36.html:6`, `:26`, `:36`, `:40`, `:50` |
| `resumo_inicio`, `aviso_mes`, `recusa_piso`, `mostrar_alcance` | `app/colaboradores/views_fase.py:108` | `app/templates/colaboradores/partials/_fase_12x36.html:51`, `_calendario_fase.html:24`, `_salvar_vinculo.html:3` |

Os demais escritores e consumidores externos à cópia estão [nao verificado].

## 6. Equivalência com a base

**Porta.** O diff da c10 conserva o executor, fechamento, regeneração e guardas. Em relação à main fornecida, as alterações da porta são a extração do piso e a adoção da data civil local. `app/colaboradores/services/vinculo.py:53`, `:88`, `:181`, `x_1_diff.patch:1`

**Grade.** Para dados estáveis, a leitura em lote conserva a precedência da célula, a foto do mês e o juiz de feriado. A margem de 31 dias inclui qualquer folga externa que possa ser mais próxima que uma folga existente no próprio mês. `app/escala/services/fase_na_tela.py:177`, `app/escala/alimentacao.py:83`, `app/escala/models.py:1233`, `:1495`, `:1540`

**Relógio.** Existe a mudança intencional na virada civil entre processo UTC e data local. Painel e ambos os caminhos de gravação da foto passam a usar o mês local. `app/colaboradores/views.py:248`, `:287`, `app/colaboradores/services/vinculo.py:181`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:249`

Ensaio comparativo executado contra a main [nao verificado].

## 7. Classes de reprovação

- **Juiz duplicado e derivação paralela:** o piso e o predicado de feriado possuem fonte compartilhada. A comparação adicional saiu. `app/colaboradores/services/vinculo.py:72`, `app/escala/models.py:1515`, `app/escala/services/fase_na_tela.py:229`
- **Escritor fora da porta:** a prévia apenas lê; a gravação continua pelo juiz e executor existentes. `app/colaboradores/views_fase.py:130`, `app/colaboradores/views.py:454`, `:465`
- **Campo com dois significados:** D e âncora possuem campos próprios. A igualdade na opção declarada decorre do O207. `app/colaboradores/views_fase.py:93`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:150`
- **Leis de UI:** a recusa e o botão do parcial compartilham a fonte do juiz (L2/L4), o resumo vem do contexto (L7) e a confirmação permanece inline (L8). `app/colaboradores/views_fase.py:107`, `app/templates/colaboradores/partials/_salvar_vinculo.html:3`
- **Selo sem mordida:** o RED fornecido comprova a existência de falhas. A mordida individual ainda depende da bateria posterior. `x_9_red.txt:2`

**Limites do laudo.** O dado fornecido indica 360 pessoas em 12x36, 83 candidatas, 63 abaixo do piso e 20 restantes. `x_1_medidas.txt:3`, conforme citado no anexo x_6. Dano financeiro efetivo, incidência dos cenários em produção, latência e identidade Git independente do hash [nao verificado].

Conferência estática em série, somente leitura. Nenhum arquivo alterado.

## 17/12 21:46 · sessao b105ffe422cd · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte Django e os mutantes | onde: app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134

**Causa confirmada.** A transação do B2 era aberta antes da relavra, provocando os oito vermelhos no `SimpleTestCase`. O comando também é responsável pela lavratura do carimbo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`, `app/folha/porta_export.py:1261`.

**Cura:** completei os dublês da transação e da relavra na costura comum dos oito testes. Todas as asserções foram preservadas. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:129`.

### RED e mutante

Executei os 12 testes do arquivo em memória, com o comando real e adaptadores mínimos para Django. [nao verificado]

| Versão | Passaram | Falharam |
|---|---:|---:|
| Base c4 | 4 | 8 |
| Cura c5 | 12 | 0 |
| Mutante | 4 | 8 |

Mutante aplicado em memória: retirar o dublê de `transaction.atomic`. Os oito vermelhos reapareceram pelo motivo do anexo x_1. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134`.

### Entrega

- Execução Django antes e depois bloqueada por `ModuleNotFoundError: No module named 'django.core'`. `app/manage.py:11`.
- `git diff --check` retornou RC 0. Diff de um único arquivo, sem commit, sobre `dee75eac2`. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:111`.

Certificação RED-CERTO e recorte Django completo: [nao verificado].

## 17/12 21:38 · sessao 170757950204 · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: achado | proximo: Code executar a suíte Django e os mutantes | onde: app/manage.py:11

As cinco curas estão no diff da cópia, sobre o HEAD `92c31fa2f5ca253f0111f7c33ae835a9c5d79815`. São 11 arquivos alterados, sem commit.

## Curas e mutantes

### B1 — Segunda geração

A retenção passa a considerar as matrículas presentes no TXT vigente. Quem ficou retido na primeira geração continua sujeito à decisão de HE. `app/folha/export.py:1119`.

**RED esperado:** a segunda geração inclui indevidamente a pessoa retida. Teste `test_segundo_txt_e_previa_ainda_retem_a_he_da_primeira_geracao`, `app/folha/tests/test_he_retem_so_o_colab.py:318`. Execução [nao verificado].

Mutante que restaura a dispensa empresarial após a primeira entrega:

```diff
-    if getattr(empresa, 'he_pendente_trava_export', False) and empresa.janela_he_ativa:
+    if (getattr(empresa, 'he_pendente_trava_export', False)
+            and empresa.janela_he_ativa and not competencia_entregue(empresa.pk, mes, ano)):
```

### B2 — Medição e retrato

Quando a relavra altera o retrato ou o universo retido, o comando repete a medição antes de carimbar. Uma segunda mudança impede a conclusão daquela tentativa. `app/folha/porta_export.py:770`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:260`.

**RED esperado:** carimbo PRONTA apesar da divergência do builder da pessoa liberada. O teste cobre também o caminho inverso. `app/folha/tests/test_he_retem_so_o_colab.py:328`. Execução [nao verificado].

Mutante que volta a carimbar a primeira medição:

```diff
-                    for _ in range(2):
-                        r = medir(emp, mes, ano)
-                        with transaction.atomic():
-                            if _atualizar_retrato_he(emp, mes, ano, r):
-                                continue
-                            res = concluir(emp, mes, ano, linha, r)
-                            break
-                    else:
-                        raise RuntimeError('O retrato de HE mudou durante a conferência. Confira novamente.')
+                    r = medir(emp, mes, ano)
+                    _atualizar_retrato_he(emp, mes, ano, r)
+                    res = concluir(emp, mes, ano, linha, r)
```

### B3 — Batida entre medição e POST

A porta real da batida fornece `apos_lavra=relavrar_colaborador` ao recálculo por evento. `app/ponto/registro_batida.py:264`.

**RED esperado:** o TXT inclui a pessoa cuja nova batida criou HE pendente. O teste registra a batida pela porta real e executa os callbacks. `app/folha/tests/test_he_retem_so_o_colab.py:372`. Integração Django [nao verificado].

**RED observado em memória:** o teste complementar recebeu zero chamadas à relavra com a fonte da base. Com a cura, recebeu a chamada esperada e passou. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:253`.

```diff
-        from ponto.services.he_pendente_lavrado import relavrar_colaborador
@@
-                              dias_da_jornada=tuple(sorted(dias)), serializar=True,
-                              apos_lavra=relavrar_colaborador)
+                              dias_da_jornada=tuple(sorted(dias)), serializar=True)
```

### B4 — Ranking

O template renderiza o endereço publicado, com link visível e minutos. `app/templates/relatorios/ranking_furos.html:79`.

**RED esperado:** ausência do link no HTML renderizado. `app/folha/tests/test_he_retem_so_o_colab.py:530`. Execução [nao verificado].

```diff
-          {% for dia in l.folha_destinos %}<div><a href="{{ dia.href }}">Gestão de HE · {{ dia.dia_minutos }}</a></div>{% endfor %}
```

### B5 — Prévia da proposta

O retido por HE com jornada completa permanece na lista, com zero propostas e efeito `continua fora`. Incluí também sua publicação no CSV da mesma prévia. `app/folha/previa.py:117`, `app/folha/views.py:751`.

**RED esperado:** lista vazia apesar da retenção por HE. `app/folha/tests/test_he_retem_so_o_colab.py:409`. Execução [nao verificado].

```diff
-            elif item['motivo'] == 'he_sem_decisao':
-                base['efeito'] = 'continua fora'
-                linhas.append(base)
```

## Execução

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  --settings=config.settings_test \
  folha.tests.test_he_retem_so_o_colab \
  folha.tests.test_previa_proposta \
  ponto.tests.test_e5_evento_mantem_o_gravado \
  ponto.tests.test_juiz_unico_eventos \
  ponto.tests.test_razao_sobra_c15n_sem_banco \
  ponto.tests.test_atela_pergunta_sem_par \
  relatorios.tests.test_selo_leitores_no_mesmo_numero
```

Resultado antes e depois das curas: importação bloqueada por `ModuleNotFoundError: No module named 'django.core'`, em `app/manage.py:11`.

Execuções adicionais:

| Comando | Resultado |
|---|---|
| `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_razao_sobra_c15n_sem_banco` | 11 passaram |
| `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_juiz_unico_eventos` | 45 passaram, 1 erro de ambiente (`app/ponto/tests/test_juiz_unico_eventos.py:469`) |
| `git diff --check` | RC 0 |
| Compilação em memória dos 10 arquivos Python alterados | RC 0 |

Os dublês vizinhos receberam o contrato do callback e as asserções da medição foram ajustadas à repetição autorizada pelo B2. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:121`, `app/ponto/tests/test_juiz_unico_eventos.py:143`, `app/folha/tests/test_he_retem_so_o_colab.py:348`.

**Certificação RED-CERTO, suíte Django e comportamento integral em produção permanecem [nao verificado].** Os mutantes acima estão descritos para a verificação pelo Code. [nao verificado]

## 17/12 21:26 · sessao 55c815bd5fb8 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir Ruff e REDs da obra | onde: app/folha/tests/test_os6_fio_unico_sem_banco.py:491

### Causa e cura

- **B023:** as duas lambdas capturavam a variável `vinculo` do laço. Ambas agora vinculam seu valor no parâmetro default. `app/folha/tests/test_os6_fio_unico_sem_banco.py:491` e `:510`.
- **NameError:** o e3 executava funções extraídas por AST em um namespace próprio, cuja lista de dependências estava incompleta. Incluí `_avisos_cadastrais`, preservando as asserções sobre ações, publicações e links. `app/chamados/tests/e4_apoio.py:14` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:964–976`.

### Diff aplicado [nao verificado]

```diff
--- a/app/chamados/tests/test_e3_degrau_dono_e_porta.py
+++ b/app/chamados/tests/test_e3_degrau_dono_e_porta.py
@@ -964,3 +964,3 @@
-        for nome in ('_fio_cru', '_tipo_cru', '_saldo_cru'):
+        for nome in ('_fio_cru', '_tipo_cru', '_saldo_cru', '_avisos_cadastrais'):
             funcao('folha/retrato_folha.py', nome, env)
         with patch.dict(sys.modules, {
--- a/app/folha/tests/test_os6_fio_unico_sem_banco.py
+++ b/app/folha/tests/test_os6_fio_unico_sem_banco.py
@@ -491,1 +491,1 @@
-                                                 vinculos_dos_dias=lambda pares: dict.fromkeys(pares, vinculo)),
+                                                 vinculos_dos_dias=lambda pares, vinculo=vinculo: dict.fromkeys(pares, vinculo)),
@@ -510,1 +510,1 @@
-                    carga.vinculo = lambda *a: vinculo
+                    carga.vinculo = lambda *a, vinculo=vinculo: vinculo
```

### Testes executados [nao verificado]

Todos os comandos Python foram executados com `PYTHONDONTWRITEBYTECODE=1`.

```bash
python3 -m unittest -v chamados.tests.test_e3_degrau_dono_e_porta.PersistenciaDasPortasLU2.test_retrato_grava_as_acoes_da_folha_e_reabre_suas_telas
```

- Base: **RED**, `NameError` reproduzido.
- Cura: **1 teste, OK**. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:944`.

```bash
python3 -m unittest folha.tests.test_os6_fio_unico_sem_banco folha.tests.test_os6_botao_do_dia
```

- **28 testes, OK**. `app/folha/tests/test_os6_fio_unico_sem_banco.py:455`, `app/folha/tests/test_os6_botao_do_dia.py:113`.

```bash
python3 -m unittest chamados.tests.test_e3_degrau_dono_e_porta
```

- 76 testes, um erro de importação por ausência de `django.db`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:283`.

```bash
RUFF_NO_CACHE=1 python3 -m unittest -v \
  core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero \
  folha.tests.test_bo_deise_destrava \
  folha.tests.test_retrato_porta_pelo_motivo

ruff check . --output-format concise --no-cache
```

- Importações de Django indisponíveis e executável Ruff ausente, rc 127. Resultado desses testes após a cura **[nao verificado]**. [nao verificado]

### Mutante 1 — remover a vinculação de `vinculo`

```diff
--- a/app/folha/tests/test_os6_fio_unico_sem_banco.py
+++ b/app/folha/tests/test_os6_fio_unico_sem_banco.py
@@ -491,1 +491,1 @@
-                                                 vinculos_dos_dias=lambda pares, vinculo=vinculo: dict.fromkeys(pares, vinculo)),
+                                                 vinculos_dos_dias=lambda pares: dict.fromkeys(pares, vinculo)),
@@ -510,1 +510,1 @@
-                    carga.vinculo = lambda *a, vinculo=vinculo: vinculo
+                    carga.vinculo = lambda *a: vinculo
```

Teste que deve derrubá-lo — `ContratoEsmerilTest.test_ruff_zero`, por B023. `app/core/tests/test_contract_esmeril.py:22–24`. Execução local do mutante **[nao verificado]**.

### Mutante 2 — retirar a dependência do namespace e3

```diff
--- a/app/chamados/tests/test_e3_degrau_dono_e_porta.py
+++ b/app/chamados/tests/test_e3_degrau_dono_e_porta.py
@@ -964,1 +964,1 @@
-        for nome in ('_fio_cru', '_tipo_cru', '_saldo_cru', '_avisos_cadastrais'):
+        for nome in ('_fio_cru', '_tipo_cru', '_saldo_cru'):
```

Teste que o derruba — `PersistenciaDasPortasLU2.test_retrato_grava_as_acoes_da_folha_e_reabre_suas_telas`. RED reproduzido na base por `NameError` em `app/folha/retrato_folha.py:1258`, seguido de verde após a cura.

A entrega consiste nas três linhas do diff acima. Certificação pendente do Code.

## 17/12 21:25 · sessao 944786520fc3 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte com Django | onde: app/ponto/tests/test_f4e_ordem_batida.py:163

**Cura entregue.** O teste injeta um cursor falso em `_espera_ou_insert`, preservando as guardas do `SimpleTestCase` e dispensando acesso ao banco. As chamadas da classe vizinha continuam usando o cursor habitual. (`app/ponto/tests/test_f4e_ordem_batida.py:157`, `:257`)

### Causa

A hipótese é compatível com o erro registrado em `django/test/testcases.py:289`. O `patch.object` procura o atributo no `__dict__` do alvo e, quando o atributo é delegado pelo proxy, pode removê-lo na saída do patch. Reproduzi essa perda de `.wrapped` com um proxy mínimo. (`/usr/lib/python3.12/unittest/mock.py:1420`, `:1583`)

A confirmação pelo código-fonte do Django ficou bloqueada. O diretório local do pacote está vazio e `django.core` não pode ser importado. [nao verificado]

### Diff

```diff
--- a/app/ponto/tests/test_f4e_ordem_batida.py
+++ b/app/ponto/tests/test_f4e_ordem_batida.py
@@ -11 +11 @@
-from unittest.mock import patch
+from unittest.mock import MagicMock, patch
@@ -163,8 +163,8 @@
-        with patch.object(connection, 'cursor') as cursor:
-            consulta = cursor.return_value.__enter__.return_value
-            consulta.fetchone.return_value = ([abertura.pid], 'SELECT anterior', 103)
+        cursor = MagicMock()
+        consulta = cursor.__enter__.return_value
+        consulta.fetchone.return_value = ([abertura.pid], 'SELECT anterior', 103)

-            def executar(sql, params, many, context):
-                return OrdemBatidaF4e._espera_ou_insert(self, abertura, correcao)
+        def executar(sql, params, many, context):
+            return OrdemBatidaF4e._espera_ou_insert(self, abertura, correcao, cursor=cursor)

-            espera = correcao._rastrear(executar, trava, (1,), False, None)
+        espera = correcao._rastrear(executar, trava, (1,), False, None)
@@ -257,4 +257,4 @@
-    def _espera_ou_insert(self, primeira, segunda, *, apos_insert=None):
+    def _espera_ou_insert(self, primeira, segunda, *, apos_insert=None, cursor=None):
         """Retorna a operacao que espera o PID dono ou o marco do INSERT concluido."""
         limite = monotonic() + PRAZO
-        with connection.cursor() as cur:
+        with (connection.cursor() if cursor is None else cursor) as cur:
```

### Execução

Comandos executados na cópia.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_f4e_ordem_batida --settings=config.settings.ci
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_f4e_ordem_batida.OrdemBatidaF4e --settings=config.settings.ci
```

Ambos retornaram `rc=1` por `ModuleNotFoundError: No module named 'django.core'`, antes da execução dos testes. (`app/manage.py:11`)

O recorte isolado, executado em memória com `unittest.TestCase`, passou **1/1** teste. (`app/ponto/tests/test_f4e_ordem_batida.py:158`)

### MUTANTE

Restaura a identificação da operação pelo SQL antigo de `pg_stat_activity`.

```diff
--- a/app/ponto/tests/test_f4e_ordem_batida.py
+++ b/app/ponto/tests/test_f4e_ordem_batida.py
@@ -282 +282 @@
-                    return _operacao(comando[0])
+                    return _operacao(sql)
```

**RED observado no recorte isolado:** `AssertionError: None != ('trava', 'colaborador')`, na asserção de `app/ponto/tests/test_f4e_ordem_batida.py:171`.

A certificação pelo Code permanece pendente. Diff restrito ao arquivo de testes, `git diff --check` limpo e HEAD conferido em `3d60f57c5fe863bc198f20e10ac887734e4181d1`.

## 17/12 21:25 · sessao 4fbe5f612260 · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir as portas de geração e repetir o RED pela porta real | onde: app/folha/export.py:1109

## Bloqueios

**B1. A segunda geração pode incluir o colaborador que a primeira reteve.**

Depois do primeiro TXT parcial, `competencia_entregue` passa a responder verdadeiro. A condição em `classificar_export` desativa toda a retenção por HE. O próximo POST monta outro TXT, inclui o colaborador ainda sem decisão e registra uma nova exportação vigente. A prévia também perde a retenção que o aviso do primeiro download manda consultar. `app/folha/export.py:1109`, `app/folha/views.py:188`, `app/folha/views.py:239`, `app/folha/views.py:279`, `app/folha/views.py:290`, `app/folha/models.py:174`.

O teste de competência entregue elimina a pendência **antes da primeira geração**. Falta testar duas gerações consecutivas com a mesma HE pendente. `app/folha/tests/test_he_retem_so_o_colab.py:298`.

**B2. O carimbo pode liberar um colaborador que escapou das testemunhas estruturais.**

`medir` classifica pelo retrato antigo e exclui os retidos por HE das demais conferências. O comando atualiza o retrato posteriormente e conclui com o resultado anterior. Se a pendência desaparecer nessa atualização, a pessoa entra no TXT sem ter passado pelas testemunhas da medição. O caminho inverso pode manter uma recusa estrutural de alguém que passou a ficar fora. `app/folha/porta_export.py:533`, `app/folha/porta_export.py:544`, `app/folha/porta_export.py:563`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:250`.

O próprio teste estabelece que uma divergência do builder fecharia a porta se a pessoa entrasse no universo conferido. Falta combinar esse caso com a retirada da retenção. `app/folha/tests/test_he_retem_so_o_colab.py:170`, `app/folha/tests/test_he_retem_so_o_colab.py:316`.

**B3. Uma batida entre a medição e o POST pode introduzir HE que o juiz desconhece.**

A porta normal de batida agenda o recálculo mensal sem fornecer `apos_lavra=relavrar_colaborador`. O recálculo só chama essa função quando recebe o callback. O juiz do TXT continua lendo os minutos do retrato anterior. `app/ponto/registro_batida.py:254`, `app/ponto/services/fechamento.py:2146`, `app/ponto/services/fechamento.py:2200`, `app/folha/export.py:1120`.

O teste da corrida chama diretamente `relavrar_colaborador`. Isso garante artificialmente a atualização cuja ocorrência pela porta real deveria provar. `app/folha/tests/test_he_retem_so_o_colab.py:340`.

**B4. O ranking perdeu a porta visível para decidir.**

A view publica `folha_destinos`, mas o template renderiza apenas o tique ou a cruz com o motivo no atributo `title`. O endereço da Gestão de HE nunca chega ao HTML. O teste confere o endereço no contexto, permitindo que esse defeito passe. `app/relatorios/views.py:1738`, `app/templates/relatorios/ranking_furos.html:78`, `app/folha/tests/test_he_retem_so_o_colab.py:428`.

**B5. A prévia da proposta pode esconder um retido por HE.**

O motivo novo é acrescentado à linha, mas um colaborador com batidas e sem marcos apagados cai no `continue` e desaparece da lista. É precisamente um cenário possível para HE fora da janela com jornada completa. `app/folha/previa.py:105`, `app/folha/previa.py:109`, `app/folha/previa.py:112`.

B1–B3 comprometem a geração e a conferência do TXT. B4–B5 descumprem a publicação dos casos e destinos exigida pelo brief. A classificação segue `CLAUDE.md:158` e `app/docs/CORTES.md:690`. Execução independente dos contraexemplos com Django e banco [nao verificado].

## Conferência das nove perguntas

### 1. Portas do TXT

| Porta | Resultado da leitura |
|---|---|
| POST `gerar_txt` | Consome o juiz e monta somente os IDs `entra`. A segunda geração apresenta B1. `app/folha/urls.py:21`, `app/folha/views.py:188`, `app/folha/export.py:828` |
| Prévia do export | Consome `dias_que_seguram`, que chama o juiz. Apresenta o problema de B1 após a primeira entrega. `app/folha/views.py:338`, `app/folha/fora_da_folha.py:151` |
| PDF de validação | Usa o mesmo juiz e montador. `app/folha/validacao_pdf.py:65` |
| Comando `simular_folha` | Usa o mesmo juiz e montador. `app/folha/management/commands/simular_folha.py:133` |
| Comando `regerar_txt_dominio` | Usa o montador, mas pode gerar sem exigir o carimbo atualizado da porta. Herda B1 e o risco de retrato desatualizado de B3. `app/folha/management/commands/regerar_txt_dominio.py:90` |
| TXT parcial de retificação | Usa o montador sobre competências exportadas, nas condições próprias da retificação. `app/chamados/management/commands/materializar_passivo_validado.py:276` |

### 2. Recusas estruturais

As cinco testemunhas próprias continuam somadas, juntamente com `cartao_x_txt`. Falha de medição e carimbo divergente continuam recusando a geração. Carimbo antigo que somava HE exige nova conferência. B2 demonstra a falha na cobertura efetiva dessas testemunhas. `app/folha/porta_export.py:717`, `app/folha/porta_export.py:783`, `app/folha/porta_export.py:1397`, `app/folha/porta_export.py:1404`.

### 3. Decisão viva

Sim e não devolvem a elegibilidade na competência aberta. Decisão revogada deixa de contar como vigente. O predicado conserva o limite estrito, inclusive 15 versus 16 minutos. A atualização dos minutos apresenta B3. `app/ponto/services/gestao_he.py:69`, `app/ponto/services/gestao_he.py:94`, `app/folha/porta_export.py:225`, `app/folha/export.py:1130`.

### 4. Leitores

| Leitor | Veredito |
|---|---|
| Prévia principal | Lê o juiz e publica destino. `app/folha/views.py:338`, `app/folha/views.py:411` |
| PDF dos retidos | Lê dias publicados e inclui links. `app/folha/retidos_pdf.py:94` |
| Retrato | Projeta motivo, tipo e tarefas publicados. `app/folha/retrato_folha.py:1225`, `app/folha/retrato_folha.py:1235` |
| Lista do fechamento | Lê o juiz em lote e renderiza os destinos. `app/ponto/services/fechamento_lista.py:81`, `app/templates/ponto/_fech_linha.html:27` |
| Ranking | Bloqueio B4. `app/templates/relatorios/ranking_furos.html:78` |
| Tarefa do dia | Publica o endereço, dono, minutos e ação por dia. `app/chamados/services/tarefa_do_dia.py:1230` |
| Prévia da proposta | Bloqueio B5. `app/folha/previa.py:112` |

### 5. Cadastro desligado

A elegibilidade conserva a cadeia anterior. A medição passa a excluir desligados e o comando pode atualizar o retrato mesmo com o cadastro de retenção desligado. Portanto, há diferença no comportamento da medição. `app/folha/export.py:1109`, `app/folha/porta_export.py:541`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:39`.

### 6. Escritas

Com todos retidos, `_entra_ids` fica vazio, nenhuma aprovação automática ocorre e a resposta antecede a trilha e o registro do TXT. `app/folha/views.py:192`, `app/folha/views.py:217`, `app/folha/views.py:244`, `app/folha/views.py:270`.

A proteção da competência exportada apresenta B1.

### 7. Testes alterados [nao verificado]

Conferência caso a caso do B1, comparando o diff fornecido com a cópia.

| Caso anterior | Cobertura atual |
|---|---|
| Cadastro nasce desligado | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:11` |
| Desligado soma zero | Coberto pela nova regra e pela geração testada. `app/folha/tests/test_he_retem_so_o_colab.py:232` |
| Ligado soma um | Inversão autorizada pelo aval. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:21`, `app/docs/CORTES.md:690` |
| Dia pequeno libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:84` |
| Decisão não libera | Preservado o sentido de que a decisão `nao` libera. `app/folha/tests/test_o214_item3_trava_export.py:76` |
| Fonte da medição e identificação das pontas | Preservadas. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:36`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:75` |
| Mensagem empresarial de HE | Substituição prevista pelo aval, com testes da mensagem individual. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/folha/tests/test_he_retem_so_o_colab.py:154` |

### 8. Multiempresa, dados pessoais e N+1

- O retrato é consultado por empresa e janela. As decisões são filtradas pelos IDs elegíveis. `app/ponto/services/he_pendente_lavrado.py:260`, `app/folha/export.py:1118`, `app/ponto/services/gestao_he.py:90`.
- O nome completo aparece no HTML escapado, conforme o aval. O aviso novo do download contém quantidade, sem CPF ou nome. `app/folha/views.py:247`, `app/folha/views.py:290`.
- A lista do fechamento mantém uma chamada ao juiz por empresa. O novo destino é construído sobre o item já carregado. Nenhuma consulta HE por colaborador foi introduzida nesse caminho. `app/ponto/services/fechamento_lista.py:81`, `app/ponto/services/fechamento_lista.py:112`, `app/folha/portas_retencao.py:96`.

### 9. Dublês e vocabulário

O juiz real inicializa `nome` e `motivo` antes das saídas antecipadas e publica a constante de rótulo. `app/folha/export.py:876`, `app/folha/export.py:954`.

A correção da c3 é coerente com o cenário de batida sem par e preserva suas asserções. `app/ponto/tests/test_atela_pergunta_sem_par.py:329`, `app/ponto/tests/test_atela_pergunta_sem_par.py:361`.

A passagem de oito para nove tipos é compatível com a inclusão de Hora extra exigida pelo aval. A soma dos bloqueados continua cobrada. `app/docs/CORTES.md:690`, `app/folha/tests/test_retrato_folha_quadros.py:1085`.

## Fila

1. Conferir a equivalência da medição com cadastro desligado e o custo da atualização adicional do retrato. `app/folha/porta_export.py:541`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:39`.
2. Conferir o escopo da relavra diante de transferência concorrente de colaborador, pois o comando busca novamente os IDs sem filtrar a empresa original. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:56`.
3. Restaurar a asserção de existência da docstring de `conferir`, retirada na substituição do teste B1. A docstring permanece presente. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/folha/porta_export.py:827`.

## Evidência pendente

O recorte fornecido informa 624 testes verdes e um RED associado ao dublê da c3. A inteira, a morte dos mutantes de produção e o PRONTO da competência 11 nas três empresas com os 18 dias da sonda permanecem [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos cinco bloqueios.**

## 17/12 21:23 · sessao 93bc7da45a4c · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir escopo mediante corte expresso, aproveitando a estratificacao comprovada | onde: app/docs/CORTES.md:710

## 1. Resultado da rodada 4

| Comp. | Universo comparável | Afetados | VP | FP | FN | VN | Só gravado | Só recálculo |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 09 | 579 | 421 | 8 | 0 | 413 | 158 | 28 | 154 |
| 10 | 653 | 161 | 148 | 0 | 13 | 492 | 31 | 41 |
| 11 | 614 | 0 | 0 | 0 | 0 | 614 | 11 | 36 |
| 12 | 591 | 4 | 0 | 0 | 4 | 587 | 15 | 8 |
| **Total** | **2.437** | **586** | **156** | **0** | **430** | **1.851** | **85** | **239** |

Fonte: `x_1_saida_rodada4.txt:3`, chaves `uniao`, `total.afetadas`, `universo_com_gravado_e_recalculo` e `r4_universo_sem_rotulo`. As somas representam pares pessoa–competência.

A rodada 4 eliminou os 11 FP restantes da rodada 3 na comp. 10, ao custo de mais um FN. Nas demais competências, a classificação permaneceu igual (`x_1`, `mudanca_uniao_vs_rodada_3`).

Os 324 registros presentes em apenas um dos lados permanecem sem rótulo comparativo. Sua classificação é [nao verificado].

### Tabela causa × pessoas × minutos

Minutos absolutos observados nos campos mensais das pessoas selecionadas, provenientes de `x_1:3`, `por_causa.<causa>.minutos_absolutos_por_campo`.

**Legenda:** T = trabalhadas, N = noturnas, I = intrajornada indenizada, E = extras, E100 = extras 100%, EF = extras 100% feriado, EN = extras 100% noturnas, P = previstos, R = realizados, BH = banco de horas, A = atraso.

| Comp. | Causa | Pessoas afetadas | FP | Minutos absolutos por campo |
|---|---|---:|---:|---|
| 09 | Batida criada | 3 | 0 | T 1.339,8 · N 420 · I 120 · E/E100/EF 439,8 cada · P 420 · R 1.340 · BH 180 |
| 09 | Cauda do turno | 4 | 0 | T 4.087,2 · N 12.311,4 · I 1.260 · E/E100/EF 60 cada · EN 0,6 · P 14.580 · R 14.572 |
| 09 | Dobra de feriado | 3 | 0 | T 545,4 · I 60 · E/E100/EF 559,8 cada · EN 0,6 · R 440 |
| 10 | Cauda do turno | 133 | 0 | T 7.350 · N 2.534,4 · E/E100/EF 11,4 cada · EN 124,2 · A 57,6 · P 420 · DSR 11,028 |
| 10 | Dobra de feriado | 8 | 0 | T 1.268,4 · N 102,6 · I 60 · E/E100/EF 1.296,6 cada · EN 90 |
| 10 | Liberação L-097 | 11 | 0 | T 1.639,2 · N 102,6 · I 60 · E/E100/EF 4.375,8 cada · EN 90 |
| 11 | Todas as causas | 0 | 0 | 0 |
| 12 | Todas as causas | 0 | 0 | 0 |

Todas as demais causas registram zero pessoas selecionadas (`x_1`, `por_causa`).

Há sobreposição de causas na 09, batida/dobra e cauda/dobra, uma pessoa cada. Na 10, cauda/dobra tem uma pessoa e L-097/dobra tem três. Por isso as uniões resultam em 8 e 148 pessoas respectivamente (`x_1`, chaves `r4_sobreposicao_*` e `uniao`). Os minutos exclusivamente provocados por cada causa são [nao verificado].

### Resíduo sem atribuição causal concluída

| Comp. | FN | Minutos absolutos por campo | Mudariam projeção TXT |
|---|---:|---|---:|
| 09 | 413 | T 164.184,6 · N 147.765 · folga trabalhada 111.639,6 · R 108.856 · P 56.268 · abonados 56.264 · BH 25.731,6 · saída antecipada 17.323,2 · A 12.383,4 · E 9.012,6 · E100 8.343,6 · EF 5.139,6 · EN 4.783,2 · I 4.091,4 · falta 2.340 · DSR 1.172,766 · HE50 1.146 · HE50 noturna 169,8 | 132 |
| 10 | 13 | T 1.565,4 · abonados 1.014 · BH 610,2 · saída antecipada 570,6 · E/E100/EF 236,4 cada · A 60,6 · I 60 · N 0,6 | 3 |
| 11 | 0 | 0 | 0 |
| 12 | 4 | T 3.259,2 · I 14,4 | 0 |

Fonte: `x_1:3`, `r4_residuo.minutos_absolutos_por_campo` e `r4_residuo.afetadas_que_mudariam_linha_txt`.

Na 09, 14 pessoas ainda apresentam minutos incomparáveis nos campos abonados, previstos e realizados (`r4_residuo.pessoas_sem_minuto_comparavel_por_campo`).

### Atributos presentes nos FN

| Atributo em `atributos_dos_falsos_negativos.pessoas_por_atributo_presente` | 09 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|
| Referência histórica mensal ausente | 412 | 1 | 0 | 0 |
| Dia pago sem elo com derivação mensal | 399 | 1 | 0 | 0 |
| Vínculo sem par de fotos | 1 | 2 | 0 | 0 |
| Cadeia conjunta de vínculos incompleta | 0 | 1 | 0 | 0 |
| Régua de classe do vínculo alterada | 1 | 9 | 0 | 4 |
| Janela histórica da folga não reconstituída | 19 | 1 | 0 | 0 |
| Intervalo sem horário | 137 | 1 | 0 | 0 |
| Jornada até 4h sem pausa batida | 103 | 4 | 0 | 2 |
| Turno curto com duração de intervalo cadastrada | 21 | 0 | 0 | 0 |
| Turno curto com flag indenizável falsa | 7 | 0 | 0 | 0 |
| Efeito contrafactual mensal da cauda | 140 | 1 | 0 | 0 |
| Efeito contrafactual mensal da dobra | 6 | 0 | 0 | 0 |
| Ramo de pontualidade comercial executado | 116 | 9 | 0 | 1 |
| Ramo de folga trabalhada sem marco executado | 44 | 3 | 0 | 3 |
| Ramo de liberação L-097 executado | 2 | 0 | 0 | 1 |

Fonte: `x_1:3`, chave indicada no cabeçalho. Os atributos se sobrepõem. A atribuição dos minutos residuais individualmente a esses atributos é [nao verificado].

## 2. FILTRO ou FONTE?

**O maior impedimento está na fonte histórica disponível**, conforme as faixas disjuntas publicadas pela rodada 4. [nao verificado]

| Comp. | FN por falta de referência | FN com referência, sem fotos | FN fora dessas faixas, candidatos à revisão do filtro | FP restantes |
|---|---:|---:|---:|---:|
| 09 | 412 | 1 | 0 | 0 |
| 10 | 1 | 2 | 10 | 0 |
| 11 | 0 | 0 | 0 | 0 |
| 12 | 0 | 0 | 4 | 0 |
| **Total** | **413** | **3** | **14** | **0** |

Fonte: `x_1:3`, `r4_faixa_sem_referencia.fn`, `r4_faixa_fn_com_referencia_e_sem_fotos.fn`, `r4_faixa_fn_fora_dessas_faixas.fn` e `uniao.falso_positivo`. A interseção entre ausência de referência e ausência de fotos é zero nas quatro competências.

Portanto:

- **FONTE impeditiva na leitura disponível:** 416 FN.
- **FILTRO comprovadamente insuficiente por causa identificada:** quantidade [nao verificado]. Há 14 FN candidatos à investigação.
- **Impossibilidade definitiva de recuperar qualquer fonte alternativa:** [nao verificado].

### Competência 09

Dos 579 comparáveis, 565 estão sem referência histórica mensal. Entre estes há 412 FN e 153 VN. Selecionar pela ausência de referência introduziria 153 FP (`x_1`, `r4_faixa_sem_referencia`).

A recuperação pelo acervo também falhou na rodada 4: oito registros examinados, oito sem prova válida, nenhum bloco TXT conferido (`avisos_txt.acervo_registros_lidos:8`, `acervo_sem_prova_valida:8`, `referencia_historica.txt_com_bloco_conferido:0`).

O código admite a perda do carimbo de derivação por invalidação. O carimbo de atualização registra toque, que não permite recuperar o instante original da lavra. `app/ponto/models.py:459-469`, `app/ponto/services/fechamento.py:2007`.

Os 413 FN da 09 têm impedimento histórico demonstrado pela sonda. Uma quinta rodada exclusivamente de filtros não fornece a referência faltante.

### Competências 10 e 12

Existe um candidato concreto à revisão do leitor: `regua_classe_do_vinculo_alterada`, presente em nove FN da 10 e nos quatro FN da 12.

A régua participa do juiz de escala certa, inclusive no tratamento da folga e da HE100. `app/escala/services/escala_certa.py:31-33`, `app/ponto/motor_calculo_v2.py:1630-1642`.

Entretanto, promover a simples presença desse atributo a filtro produziria 76 FP na 11 e 13 FP na 12, calculados pelos grupos de `hipotese_jornada_curta.universo_inteiro` e respectivos totais de afetados do `x_1:3`.

A contraprova histórica precisaria demonstrar a alteração efetiva do insumo consumido pelo juiz no dia, posterior à lavra. Quantos FN seriam recuperados dessa forma é [nao verificado].

**Atenção às lacunas universais:** contrato histórico completo do template, importação de feriado, data de alteração de rubrica e restauração da derivação original aparecem em todas as pessoas de cada universo. A incidência causal dessas lacunas é [nao verificado] (`x_1`, `fonte_incompleta_pessoas`).

## 3. Decisão pelo LACO (c)

**Escolha (b) — reduzir o escopo da certificação histórica, mediante corte expresso do Ronald.**

A PARADA 3 autoriza decidir entre continuar, reduzir ou redesenhar. O corte LACO-MEDE-IMPACTO exige considerar a quantidade efetivamente afetada antes dessa decisão. `CLAUDE.md:212-221`, `app/docs/CORTES.md:703`.

A estratificação atual permite estes encaminhamentos:

| Comp. | Situação perante o aval |
|---|---|
| 09 | Controle executado, reprovado e com 413 FN impedidos pela fonte disponível. |
| 10 | 148 de 161 afetados capturados. Restam 13 FN. |
| 11 | Zero FP e FN no universo comparável. |
| 12 | Quatro afetados, todos FN, sem causa selecionada. |

Fonte: `x_1:3`, `uniao` e `r4_faixa_*`.

### Os 165 afetados já têm dona?

**Parcialmente.** Dos 165, 148 foram capturados por causas com obras identificadas no BACKLOG (`x_1`, `2026-10.por_causa`).

| Causa na 10 | Pessoas | Dona |
|---|---:|---|
| Cauda do turno | 133 | RAMO2-B-EM-TURNO-QUE-CRUZA — `app/docs/BACKLOG.md:2326` |
| Dobra de feriado | 8 | FERIADO-SEM-LIMITE-DO-SUPRIMIDO — `app/docs/BACKLOG.md:2141` |
| Liberação L-097 | 11 | FERIADO-L097-MOTOR — `app/docs/BACKLOG.md:2333` |
| Resíduo da 10 | 13 | [nao verificado] |
| Resíduo da 12 | 4 | [nao verificado] |

A união é de 148 pessoas após descontar as quatro sobreposições. A versão histórica exata da lavra permanece [nao verificado] (`x_1`, `r4_versao_historica_exata`).

Na 10, doze afetados mudariam a projeção do TXT, dos quais nove estão capturados. Na 12, nenhum mudaria a projeção. A entrega histórica de TXT permanece [nao verificado]. `x_1`, `total.afetadas_que_mudariam_linha_txt`, `minutos_e_txt_da_uniao`, `referencia_historica.txt_com_bloco_conferido`.

Pela ENTRADA-DE-OBRA, os quatro casos da 12 podem resultar em lista ou aviso se confirmada a condição de ausência de dinheiro exportado errado. Essa confirmação é [nao verificado]. `CLAUDE.md:233-238`.

### A conferência da competência anterior

O mesmo predicado foi aplicado nas quatro competências (`mesmo_predicado_nas_quatro:true`, mesmo `sha256_texto_predicado`). [nao verificado]

A exigência de conferência **sem ajuste na 09 foi satisfeita quanto à identidade do predicado, mas reprovada quanto ao resultado**, pelos 413 FN. O pronto escrito continua pendente. `app/docs/BACKLOG.md:2618`, `app/docs/CORTES.md:710`.

### O que está decidido pela lei

**DECIDIDO PELA LEI — CLAUDE.md:193-221 e app/docs/CORTES.md:710:** manter a FOLHA-ONLINE encerrada, encaminhar as causas comprovadas às respectivas donas e manter pendente a certificação da estratificação | contestavel.

A exceção ao pronto é uma **lacuna real**:

- L-099 resolve a destinação de cadastro, batida e estrutura. Não autoriza dispensar a conferência histórica. `app/docs/LEIS.md:124`.
- L-113 resolve a destinação das divergências exportadas. Não substitui a prova causal exigida pelo aval. `app/docs/LEIS.md:160-161`.
- ENTRADA-DE-OBRA define o limite para abrir obras. O corte específico exige FP/FN zero e conferência na 09. `CLAUDE.md:233-238`, `app/docs/CORTES.md:710`.

**Linha para o topo do RELATO:**

> lei: FOLHA-ESTRATIFICA-1712-1845 | rodada 4: FP=0, FN=430 (09=413, 10=13, 11=0, 12=4); 416 FN com fonte impeditiva e 14 candidatos à revisão causal. (b) Aceitar 09 como controle executado e historicamente indeterminado, costurando o restante da 10/12 nas donas existentes — custo: renunciar à certificação integral da 09, ainda resolver 17 FN e declarar os universos sem rótulo. (c) Manter o aval integral e redesenhar a recuperação das referências históricas — custo: investigar 416 casos com impedimento de fonte, sem recuperação garantida [nao verificado]. CLAUDE.md:220; CORTES.md:710; x_1:3.

## 4. Limites do próximo passo

Toda investigação permanece em leitura. Os destinos autorizados são lista ao DP pela L-113, lista ao admin pela L-099 e obras de motor já identificadas. `app/docs/CORTES.md:710`.

A FOLHA-ONLINE permanece encerrada sem pouso. `app/docs/BACKLOG.md:2617`.

**A tabela quantitativa está disponível. O pronto causal integral permanece vermelho.** `x_1.fp_fn_zero_nas_quatro:false`.

## 17/12 20:53 · sessao 46865bc00a67 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: liberar c8 e registrar os passivos | onde: app/templates/chamados/meu_atendimento.html:202

## BLOQUEIO

**Os dois bloqueios da c7 fecharam.**

1. A posição salva é consumida no `finally`, inclusive quando a URL determina a aba, quando falta posição salva ou quando a leitura do JSON falha. `app/templates/chamados/meu_atendimento.html:202`
2. `trocarAba` verifica a existência do painel antes de alterar a visibilidade. Se Solicitações desapareceu, abre Justificativas, a primeira aba presente. `app/templates/chamados/meu_atendimento.html:152`

| Caso solicitado | Resultado |
|---|---|
| Resposta clássica | O POST redireciona para Meu Atendimento sem query, permitindo restaurar a posição salva. `app/chamados/views.py:1304`, `app/core/respostas.py:167` |
| Recarga com `aba` na URL | A URL prevalece e a posição salva é descartada. `app/templates/chamados/meu_atendimento.html:205` |
| Visita seguinte | A posição anterior já foi removida. `app/templates/chamados/meu_atendimento.html:217` |
| `cid` ausente ou cartão fora da página | A aba permanece visível, sem rolagem ao cartão. O caminho da sessão ainda admite restauração por `y`. `app/templates/chamados/meu_atendimento.html:212` |
| POST recusado no detalhe | Quando a volta é ao detalhe local, o GET recalcula a pendência. O ramo HTMX devolve feedback ou fragmento. O defeito legado do POST GLPI permanece na fila 7. `app/chamados/views.py:414`, `app/chamados/views.py:439`, `app/chamados/views.py:574`, `app/core/respostas.py:154` |

O dado fornecido registra **103 testes verdes e RED com exatamente duas falhas**, correspondentes aos dois bloqueios anteriores. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:3`, `x_9_red.txt:4` [nao verificado]

Incidência e quantidade de pessoas em produção [nao verificado].

## Verificação dos nove pontos

**1. Escritores, leitores e significados.**

- `status_local` registra o estado persistido. `abrir` e `criar` inicializam o campo. `transicionar` passa pelo núcleo `_gravar_estado`. `_vivas_entre` altera temporariamente a instância para julgamento. `app/chamados/models.py:141`, `app/chamados/models.py:242`, `app/chamados/models.py:383`, `app/chamados/models.py:398`, `app/chamados/models.py:1005`, `app/chamados/models.py:1162`
- `ESPERA_COLAB` fornece a espera da pessoa. `ESTADO_TITLE` fornece o diagnóstico do estado, também consumido pela fila e pelo seletor de movimento. `app/chamados/services/verbos.py:100`, `app/chamados/services/verbos.py:114`, `app/chamados/services/verbos.py:140`, `app/chamados/services/verbos.py:149`
- O seletor do histórico envia o código persistido, lido por igualdade no HTML e no PDF. A gestão também usa `status=historico` como nome de um recorte. `app/templates/relatorios/historico_chamados.html:55`, `app/relatorios/views.py:767`, `app/relatorios/views.py:799`, `app/relatorios/views.py:974`, `app/chamados/services/painel.py:302`

**2. Exposição do estado cru.** Os leitores remanescentes estão nas filas 1, 2, 4 e 8. A investigação adicional encontrou o calendário administrativo, cujo tooltip imprime diretamente o código persistido. `app/colaboradores/services/calendario.py:553`, `app/templates/colaboradores/partials/_calendario_grade.html:115`

**3. Público das telas.**

- Meu Atendimento pertence ao colaborador vinculado. A pergunta viva ainda sem resposta determina a pílula, inclusive quando seu chamado está terminal e continua visível. `app/chamados/views.py:584`, `app/chamados/services/fio.py:602`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:366`
- Os detalhes atendem também ao gestor. A mensagem pessoal e o link são reservados ao titular. `app/chamados/views.py:213`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:402`
- Histórico e painel da justificativa exigem, respectivamente, `ver_relatorios` e `ver_justificativas`. Ambos exibem o desfecho terminal no texto. `app/relatorios/views.py:750`, `app/ponto/views.py:1741`, `app/chamados/services/verbos.py:170`

**4. Histórico.** Os quatro filtros preservam seus conjuntos e a composição cumulativa.

| Valor | Texto da opção e da linha |
|---|---|
| `aberto` | Com o DP |
| `em_analise` | Em apuracao |
| `resolvido` | Encerrado · Resolvido |
| `fechado` | Encerrado · Fechado |

`app/chamados/catalogo/motor.py:29`, `app/chamados/templatetags/chamados_tags.py:89`, `app/chamados/services/verbos.py:170`, `app/relatorios/views.py:799`

Estados fora do seletor permanecem na fila 3.

**5. Pauta tardia.** Mantém a porta `escrever`, a âncora, o destinatário e o marcador `[RESPOSTA-TARDIA]`. A API entrega o texto e o Copiloto o apresenta. As buscas semanais e as regex conferidas usam marcadores próprios. O selo antigo exige a âncora e o marcador. Dependência da frase anterior em outros consumidores [nao verificado]. `app/chamados/services/resposta_tardia.py:59`, `app/pautas/views.py:40`, `app/templates/core/_copiloto.html:406`, `app/pautas/semanal.py:199`, `app/chamados/services/fabrica_da_celula.py:326`, `app/chamados/tests/test_resposta_tardia.py:66`

**6. Templates e leis.** As duas abas incluem o mesmo cartão, que carrega sua biblioteca e fecha seu `with`. Os dois detalhes, o histórico e o painel AJAX carregam suas próprias bibliotecas. L2, L4 e L7 estão atendidas na mudança conferida. Os botões PDF seguem L9. Os passivos de L6 e L10 permanecem na fila. `app/templates/chamados/meu_atendimento.html:127`, `app/templates/chamados/meu_atendimento.html:144`, `app/templates/chamados/partials/_card_atendimento.html:4`, `app/templates/chamados/detalhe.html:4`, `app/templates/chamados/detalhe_local.html:4`, `app/templates/relatorios/historico_chamados.html:2`, `app/templates/ponto/partials/painel_justificativa.html:1`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:77`

**7. Selos.**

- O primeiro teste novo compartilha a sessão entre dois carregamentos e detecta a ressurreição da posição. O segundo detecta a área vazia quando Solicitações inexiste. Ambos mordem pela razão esperada. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:111`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:125`, `x_9_red.txt:3`, `x_9_red.txt:4`
- Os selos anteriores cobrem rótulo, desfecho, opções, pauta, quantidade de consultas, pergunta mista, destino, silêncio, materialização e gestor. Parte dos esperados usa a mesma fonte da tela. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:134`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:182`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:224`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:235`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:287`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:349`
- O DOM falso executa somente o carregamento, com sessão simulada. Faltam mutantes que quebrem a gravação no `submit`, a restauração quando o cartão desaparece e o retorno após POST recusado. Falta aferição HTTP dos conjuntos do histórico. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:38`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:66`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:484`
- Os testes antigos localizados continuam exigindo os textos corretos dos seletores administrativos e da pílula de espera. `app/chamados/tests/test_bo_rotulo_encerrado.py:99`, `app/chamados/tests/test_o137_esmeril_chamado.py:123`

**8. Lote de créditos.** Cartão e detalhe usam o lote compartilhado e `aguarda_o_colaborador`. A fila administrativa conserva seu universo de crédito, com divergências preexistentes descritas na fila 6. `app/chamados/views.py:225`, `app/chamados/services/fio.py:226`, `app/chamados/services/fio.py:298`, `app/chamados/services/raiox.py:65`

**9. Classes de regressão.** A obra reutiliza os juízes de aba, âncora e vitalidade, e conserva as portas de escrita. A derivação paralela permanece no crédito administrativo e nos filtros HTML/PDF. O campo homônimo `status` conserva os dois usos. Os dois selos novos mordem os bloqueios da c7. `app/chamados/views.py:228`, `app/chamados/views.py:638`, `app/chamados/services/fio.py:98`, `app/chamados/models.py:214`, `app/relatorios/views.py:799`, `app/relatorios/views.py:974`, `app/chamados/services/painel.py:302`, `x_9_red.txt:2`

## FILA

1. **API e app.** `/api/chamados/v2/` mantém o mapa manual e a chave `em_atendimento`. Para `em_analise`, `registrado`, `cancelado` e `superado`, retorna o código cru em `status_display`. A mensageria também transporta códigos. Renderização no APK [nao verificado]. `app/api/views.py:1113`, `app/api/views_mensageria.py:430`, `app/api/views_mensageria.py:1101`

2. **PDF e L6.** O leitor administrativo recebe `status_local` cru no PDF. Os filtros HTML e PDF continuam implementados separadamente. `app/relatorios/pdf_chamados.py:116`, `app/relatorios/views.py:799`, `app/relatorios/views.py:974`

3. **Filtro fora das quatro opções.** `registrado`, `cancelado` e `superado` filtram pela URL. Um literal desconhecido tende ao conjunto vazio. O seletor exibe Todos e um novo envio pode perder o recorte. `app/relatorios/views.py:767`, `app/relatorios/views.py:799`, `app/templates/relatorios/historico_chamados.html:55`

4. **Vocabulário legado visível.** Os detalhes ainda dizem “Resolvido em” e “Este chamado está fechado”. Manual, SLA, mapa remoto GLPI e emojis preservam o passivo. No JS da fila, o código atende ao filtro e a célula apresenta o verbo. Os pushes conferidos levam mensagem ou motivo. Outros e-mails, pushes e JS [nao verificado]. `app/templates/chamados/detalhe.html:61`, `app/templates/chamados/detalhe_local.html:411`, `app/templates/core/manual.html:207`, `app/chamados/management/commands/alertar_chamados_sla.py:44`, `app/chamados/glpi_client.py:126`, `app/templates/chamados/painel_gestao.html:392`, `app/chamados/services/acoes_chamado.py:310`

5. **Vocabulário do gestor.** O gestor ainda pode ler “Com o DP” no detalhe, fio, painel de turno e modal, embora a fila lhe atribua um verbo operacional. A espera já era exibida nesses detalhes na base. `app/chamados/views.py:215`, `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/fio_colaborador.html:192`, `app/templates/chamados/partials/painel_chamado_turno.html:19`, `app/templates/chamados/partials/modal_fio.html:103`

6. **Créditos divergentes.** Destino existente vence o pai no cartão. Na fila, o destino precisa pertencer ao universo vivo. Cancelamento pode transferir o crédito ao pai, silêncio pode retirar o cartão, e perguntas mistas podem resultar em Validar na fila enquanto o titular ainda precisa responder. `app/chamados/services/fio.py:98`, `app/chamados/services/raiox.py:166`, `app/chamados/services/janela_colab.py:70`, `app/chamados/catalogo/natureza.py:41`

7. **POST GLPI.** O formulário passa `chamado.pk` à rota de `ticket_id`. Quando divergem, pode ocorrer 404 antes do retorno ao detalhe. `app/templates/chamados/detalhe.html:127`, `app/chamados/urls.py:13`, `app/chamados/views.py:305`

8. **Calendário administrativo — achado adicional.** O tooltip do chamado imprime diretamente `dia.ticket_falta.status`, abastecido pelo `status_local` cru. É visível no calendário, drawer de diagnóstico e relatório de furos. Esse código está fora do diff da obra. A auditoria também exibe os códigos técnicos das transições. `app/colaboradores/services/calendario.py:553`, `app/templates/colaboradores/partials/_calendario_grade.html:115`, `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/relatorios/furos.html:44`, `app/chamados/models.py:307`, `app/templates/core/log_auditoria.html:73`

---

Os hashes dos 12 arquivos alterados coincidem com os blobs de `x_1_diff.patch`. Identidade do commit completo, execução independente da suíte, navegador real e contagens em produção [nao verificado]. [nao verificado]

## 17/12 20:48 · sessao 65778a2890cb · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: certificar os mutantes restantes | onde: app/pautas/tests/test_pauta_pago_x_devido_exportada.py:297

## BLOQUEIO

**Zero. O bloqueio da b9 foi sanado.** A nova filha descreve corretamente o universo da conta e o teto diário do realizado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:177` · `app/ponto/services/dia_pago.py:421`

### 1. Conferência da frase

| Caso | Comportamento confirmado |
|---|---|
| Folga com realizado positivo | Excluída da soma. `app/ponto/services/dia_pago.py:421` |
| Ausência | Entra no previsto e no realizado limitado ao previsto diário. `app/ponto/services/dia_pago.py:428` |
| Férias e afastamento | Entram quando lavrados como `ausencia`. `app/escala/utils.py:1275` |
| Dia incerto | `sem_ancora` entra na contagem de incertos quando classificado como trabalho ou ausência. `app/ponto/services/fechamento.py:1292` |
| Demissão | Fora do universo, resulta em `sem_devido`. Dias classificados como `fora_vinculo` ficam fora da soma. `app/ponto/services/fechamento.py:556` · `app/escala/services/leitor_celula.py:520` |
| Competência sem células dentro do vínculo | Resulta em `sem_devido`, sem filha. `app/ponto/services/fechamento.py:1289` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` |
| Dias previstos maiores que zero | A frase usa a contagem devolvida pela apuração, com singular e plural. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:181` |

O contraexemplo da b9 agora está exercitado com 240 minutos na grade de folga e zero na rubrica de realizado. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:232` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:259`

Nos quatro colaboradores descritos pelo anexo x_6, a redação é compatível com as classificações relatadas, inclusive o dia previsto com zero minutos de col212. Causa individual e pagamento efetivo no Domínio [nao verificado].

### 2. Leitores das filhas

| Leitor | Efeito |
|---|---|
| Dry e escrita | Usam a mesma lista ordenada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:186` |
| Reversão | Percorre PKs registrados e cancela individualmente as elegíveis. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:283` |
| `_diz_existente` | Compara os textos completos em ordem de PK. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:260` |
| Tela DP | Mostra filhas como pautas individuais e como respostas no fio. `app/pautas/services.py:345` · `app/pautas/views.py:46` |
| Copiloto | Renderiza os textos. `app/templates/core/_copiloto.html:406` · `app/templates/core/_copiloto.html:417` |
| Mensageria | Conta pautas vivas e transmite seus textos. `app/api/views_mensageria.py:1348` · `mensageria/nucleo/ferramentas.py:2245` |
| Contadores | Cada filha nova acrescenta uma pauta viva e não lida. `app/pautas/services.py:357` · `app/pautas/services.py:382` |

A nota com prefixo, para col212 e um dia previsto, ocupa 433 dos 500 caracteres permitidos. O empacotador também verifica o teto antes da escrita. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:177` · `app/pautas/services.py:146`

Leitor que interprete a primeira filha como número [nao verificado].

### 3. Pauta antiga divergente apenas no texto

A diferença textual produz `ja_existia=1`, `ja_divergente=1` e `escritas=0`. O balde permanece igual e a divergência, isoladamente, termina normalmente. O aviso agora descreve a diferença entre filhas. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:211` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:262`

O teste confirma a preservação dos PKs e textos antigos, além da lista de reversão vazia. Ato posterior do DP em decorrência do aviso [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:358`

### 4. Gravado da 09 e consultas

- A b10 altera a montagem textual em memória. Zero consulta nova nessa volta. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:173`
- Contra a main, `calcular_devido=True` passa a percorrer a apuração da competência guardada. A chamada mantém `somente_leitura=True` e a lavratura de `DiaPago` desativada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:766`
- O teste compara todas as colunas de `FechamentoMensal` e `DiaPago` antes e depois do dry e da escrita. Igualdade byte a byte em produção [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118`

### 5. REDs e mutantes

O anexo x_9 informa 184 testes verdes e cinco falhas entre os 35 testes sem a cura da volta. As primeiras asserções esperadas pela leitura da árvore são estas. [nao verificado]

| Caso | Asserção que deve cair sem a b10 |
|---|---|
| Folga com 240 minutos | Frase nova ausente. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:251` |
| Um dia previsto | Singular novo ausente. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:284` |
| Dois dias previstos | Plural novo ausente. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:297` |
| Realizado sem resposta | Frase nova ausente. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:328` |
| Pauta b9 | `ja_divergente=0` quando o teste exige `1`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359` |

Os quatro mutantes entregues têm asserções correspondentes. Os tracebacks e os resultados individuais pelo `call_command` estão [nao verificado].

## FILA

1. **Limites dos leitores.** Permanecem as 50 posições da aba, 20 respostas do fio, inclusive canceladas, e 30 posições da mensageria. A filha ocupa uma posição nesses leitores. `app/pautas/views.py:46` · `app/pautas/views.py:61` · `app/api/views_mensageria.py:1344`

2. **Alcance da prova do gravado.** O hash existente é truncado, exclui carimbos e cobre o mensal. A prova envolvendo todas as colunas de `DiaPago` está no cenário de teste. `app/ponto/portas/regen_exportada.py:35` · `app/ponto/portas/regen_exportada.py:56` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118`

3. **Mutantes faltantes.** Trocar `elif dias > 1` por `elif dias == 2` preservaria os casos de um e dois dias. Falta provar três ou mais. Também falta, no teste da Pauta, um dia de trabalho ou ausência com previsto zero e realizado positivo para exercitar diretamente o teto diário. A autoridade já possui teste próprio desse teto. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:184` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:286` · `app/ponto/tests/test_retrato_exportada.py:47`

**Identidade da cópia.** Os blobs locais do comando e do teste coincidem com `d7ff8ec15` e `f5f2ce5eb` dos anexos. Identidade integral com o hash solicitado [nao verificado], por ausência de metadados Git. Nenhum arquivo foi alterado.

## 17/12 20:38 · sessao 221552c12edd · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: executar a decomposicao na sombra | onde: app/ponto/services/fechamento.py:2185

### Desenho da medida

Há duas particularidades importantes na cópia.

- `registrar_batida` dispensa request, mas devolve uma batida existente antes de alcançar o mensal. Repetir diretamente as batidas gravadas de 16/12 mediria predominantemente a deduplicação. (`app/ponto/registro_batida.py:171-205`)
- O mensal é agendado por `on_commit`. Uma transação desfeita descartaria o callback. O roteiro precisa executar explicitamente o callback real enquanto a transação de ensaio ainda está aberta. (`app/ponto/services/fechamento.py:2178-2219`)

Por isso, o roteiro contém duas medidas por batida gravada.

| Medida | Caminho real |
|---|---|
| `registrar` | Remoção preparatória pela porta autorizada de ensaio, seguida de `registrar_batida`, cronometrado integralmente. (`app/ponto/registro_batida.py:171-230,483-489`) |
| `reapresentar` | Reapresentação do `post_save` da batida existente, seguida da porta original do mensal, conservando os dias lavrados pelos sinais. (`app/ponto/signals.py:45-58,167-171,245-279`, `app/ponto/registro_batida.py:30-52,254-262`) |

A primeira mede inclusive o plantio. A segunda permite conferir os custos dos efeitos sobre a fotografia existente. A equivalência de ambas com a fotografia imediatamente anterior ao POST original permanece [nao verificado].

### Roteiro completo

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# Execucao exclusivamente na sombra.
# Roteiro proposto por leitura da copia; executabilidade [nao verificado].
#
# 16/12: medida. 15/12: conferencia sem ajuste.
# app/docs/CORTES.md:710

import io
import os
import sys
import json
import logging

from collections import Counter, defaultdict
from contextlib import contextmanager, ExitStack, redirect_stdout, redirect_stderr
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.conf import settings
from django.db import connection, transaction
from django.db.models.signals import post_save

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro
from ponto.services import fechamento, dia_pago, cartorio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from folha import export
from chamados.services import disputa_emissao
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]


DIAS = [date(2026, 12, 16), date(2026, 12, 15)]
FUSO = ZoneInfo("America/Sao_Paulo")
LIMIAR_S = 5.0
MODOS = ("reapresentar", "registrar")

FASES = (
    "trava_empresa",
    "mensal",
    "dia_pago",
    "cartorio_celula",
    "emissao",
    "push_mock", [nao verificado]
    "resto",
)

NV = "[nao verificado]"
SAIDA = sys.stdout
ATUAL = None


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=str,
    ), file=SAIDA, flush=True)


def exigir_sombra():
    # bin/sombra.sh:80,183-191
    # app/config/settings/sombra.py:29,47-60
    assert os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict["NAME"] == "sombra"
    assert connection.settings_dict["HOST"] == "sombra_db"
    assert connection.schema_name == "juliani"
    assert not connection.in_atomic_block

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        assert cursor.fetchone() == ("sombra", "juliani")


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


class Medidor:
    def __init__(self):
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []
        self.competencia = None
        self.competencias = []
        self.eventos = []
        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []
        self.push = Counter() [nao verificado]
        self.erros = 0
        self.avisos = 0
        self.callbacks_mensais = 0
        self.callbacks_restantes = 0

    @contextmanager
    def fase(self, nome):
        # Tempo exclusivo: uma fase filha desconta seu tempo da mae.
        inicio = perf_counter()
        quadro = [nome, 0.0]
        competencia = self.competencia

        self.pilha.append(quadro)
        self.chamadas[nome] += 1
        try:
            yield
        finally:
            duracao = perf_counter() - inicio
            exclusivo = duracao - quadro[1]

            self.pilha.pop()
            self.segundos[nome] += exclusivo

            if competencia is not None:
                competencia["segundos_fases"][nome] += exclusivo

            if self.pilha:
                self.pilha[-1][1] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        fase = self.pilha[-1][0] if self.pilha else "resto"
        self.queries[fase] += 1

        if self.competencia is not None:
            self.competencia["queries_fases"][fase] += 1

        # app/folha/export.py:612-613
        # Tempo do SELECT de aquisicao, incluindo a ida ao banco.
        # Espera pura do PostgreSQL: [nao verificado].
        aquisicao = (
            fase == "trava_empresa"
            and "FOR NO KEY UPDATE" in str(sql).upper()
        )

        inicio = perf_counter()
        try:
            resultado = execute(sql, params, many, context)
        except Exception:
            self.erros += 1
            raise
        else:
            if aquisicao:
                fim = perf_counter()
                self.sql_trava.append((fim - inicio, fim))
            return resultado

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {
                f: self.segundos[f] for f in FASES
            },
            "queries_fases": {
                f: self.queries[f] for f in FASES
            },
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),
            "competencias": self.competencias,
            "eventos_mensais": self.eventos,
            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(
                segundos for segundos, _ in self.sql_trava
            ),
            "push_mock": dict(self.push), [nao verificado]
            "erros": self.erros,
            "avisos": self.avisos,
            "callbacks_mensais": self.callbacks_mensais,
            "callbacks_restantes": self.callbacks_restantes,
        }


def cronometrar(funcao, fase):
    @wraps(funcao)
    def executar(*args, **kwargs):
        medidor = ATUAL
        if medidor is None:
            return funcao(*args, **kwargs)

        with medidor.fase(fase):
            return funcao(*args, **kwargs)
    return executar


def instalar_wraps(patches):
    def instalar(objeto, atributo, fase):
        original = getattr(objeto, atributo)
        patches.enter_context(patch.object(
            objeto, atributo, cronometrar(original, fase)
        ))

    # app/folha/export.py:599-618
    trava_original = export.travar_entrega

    @wraps(trava_original)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return trava_original(empresa_id)

        ja_travada = empresa_id in export.entregas_travadas()
        primeira_sql = len(m.sql_trava)
        inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = trava_original(empresa_id)

        fim = perf_counter()
        sqls = m.sql_trava[primeira_sql:]

        if not ja_travada:
            m.inicio_posse[empresa_id] = (
                sqls[-1][1] if sqls else fim
            )

        m.travas.append({
            "empresa_id": empresa_id,
            "reentrada": ja_travada,
            "aquisicao_s": fim - inicio,
            "select_for_update_s": sum(s for s, _ in sqls),
            "selects": len(sqls),
        })
        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    escopo_original = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(colaborador_id):
        m = ATUAL
        inicio = perf_counter()
        indice_sql = len(m.sql_trava) if m is not None else 0
        aquisicao_fim = None

        try:
            with escopo_original(colaborador_id) as colaborador:
                aquisicao_fim = perf_counter()
                yield colaborador
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice_sql:]
                m.escopos_mensais.append({
                    "colaborador_id": colaborador_id,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - aquisicao_fim
                        if aquisicao_fim is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fechamento, "_colaborador_do_evento_travado", escopo_mensal
    ))

    # app/ponto/services/fechamento.py:627-635,2195-2197
    mensal_original = fechamento.recalcular_fechamento_mes

    @wraps(mensal_original)
    def mensal(mes, ano, *args, **kwargs):
        m = ATUAL
        if m is None:
            return mensal_original(mes, ano, *args, **kwargs)

        anterior = m.competencia
        item = {
            "mes": mes,
            "ano": ano,
            "colaborador_ids": list(kwargs.get("colaborador_ids") or []),
            "processados": NV,
            "segundos_fases": Counter(),
            "queries_fases": Counter(),
        }
        m.competencias.append(item)
        m.competencia = item
        inicio = perf_counter()

        try:
            with m.fase("mensal"):
                resultado = mensal_original(mes, ano, *args, **kwargs)

            if isinstance(resultado, int):
                item["processados"] = resultado
            elif isinstance(resultado, tuple) and isinstance(resultado[0], int):
                item["processados"] = resultado[0]

            return resultado
        finally:
            item["total_inclusivo_s"] = perf_counter() - inicio
            m.competencia = anterior

    patches.enter_context(patch.object(
        fechamento, "recalcular_fechamento_mes", mensal
    ))

    # Captura os argumentos produzidos pela propria porta.
    # app/ponto/registro_batida.py:254-262
    evento_original = fechamento.recalcular_por_evento

    @wraps(evento_original)
    def evento(colaborador, quando, **kwargs):
        if ATUAL is not None:
            dias = kwargs.get("dias_da_jornada")
            ATUAL.eventos.append({
                "colaborador_id": getattr(colaborador, "pk", colaborador),
                "dias": [
                    fechamento._so_a_data(d)
                    for d in ((quando,) if dias is None else dias)
                ],
                "motivo_batida": kwargs.get("motivo") in (
                    "batida", "batida com conflito revisado"
                ),
                "serializar": bool(kwargs.get("serializar")),
            })

        return evento_original(colaborador, quando, **kwargs)

    patches.enter_context(patch.object(
        fechamento, "recalcular_por_evento", evento
    ))

    # As duas lavras, motor e oraculo, usam a mesma funcao.
    # app/ponto/services/fechamento.py:1421-1466,1477-1508
    instalar(dia_pago, "lavrar", "dia_pago")

    # app/ponto/services/cartorio.py:2397-2503
    instalar(cartorio, "julgar_celula", "cartorio_celula")
    instalar(cartorio, "julgar_colab", "cartorio_celula")

    # app/ponto/portas/celula.py:1488-1547,1615,1786-1821
    for nome in (
        "lavrar_veredito", "carimbar", "carimbar_precedencia",
        "salvar_e_emitir", "emitir_evento_celula",
    ):
        instalar(celula, nome, "cartorio_celula")

    # Alias importados anteriormente pelo cartorio.
    # app/ponto/services/cartorio.py:32
    instalar(cartorio, "carimbar", "cartorio_celula")
    instalar(cartorio, "carimbar_precedencia", "cartorio_celula")

    # app/ponto/management/commands/detectar_ausencias.py:574,822
    instalar(Command, "_abrir_chamado", "emissao")
    instalar(Command, "_repassar_sem_par", "emissao")

    # app/chamados/services/disputa_emissao.py:301,649,1046,1347
    for nome in (
        "gerar_perguntas_disputa",
        "criar_ou_atualizar_disputa",
        "criar_disputa_a_partir_de_chamados_orfaos",
        "criar_disputa_ancora_de_chamado",
    ):
        instalar(disputa_emissao, nome, "emissao")

    # Preserva o descritor classmethod.
    # app/chamados/models.py:899-900,1120-1121,3313
    for classe, nome in (
        (ChamadoColaborador, "abrir"),
        (ChamadoColaborador, "criar"),
        (PerguntaDisputa, "abrir"),
    ):
        original = classe.__dict__[nome].__func__
        patches.enter_context(patch.object(
            classe, nome, classmethod(cronometrar(original, "emissao"))
        ))

    # Mock exclusivamente contador.
    # app/chamados/push_utils.py:12-120
    # app/chamados/fcm_utils.py:49-106
    def mock_push(nome, retorno):
        def executar(*args, **kwargs):
            if ATUAL is not None:
                with ATUAL.fase("push_mock"): [nao verificado]
                    ATUAL.push[nome] += 1 [nao verificado]
            return retorno
        return executar

    for nome in ("push_dp", "push_supervisao"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, None) [nao verificado]
        ))

    for nome in ("push_colaborador", "_enviar_push_usuario"): [nao verificado]
        patches.enter_context(patch.object(
            push_utils, nome, mock_push(nome, { [nao verificado]
                "ok": False, "motivo": "sombra",
                "enviadas": 0, "expiradas": 0, "falhas": 0,
            })
        ))

    for nome in ("push_fcm", "push_fcm_colaborador"): [nao verificado]
        patches.enter_context(patch.object(
            fcm_utils, nome, mock_push(nome, {
                "ok": False, "motivo": "sombra",
                "token_invalido": False,
            })
        ))

    # O mensal pode engolir falhas e registrar texto com nome.
    # app/ponto/services/fechamento.py:1534-1540,2206-2219
    # app/core/observ.py:75-92
    def log_numerico(logger, record):
        m = ATUAL
        if m is None:
            return

        if record.levelno >= logging.WARNING:
            m.avisos += 1

        mensagem = str(record.msg)
        if (
            record.levelno >= logging.ERROR
            or record.exc_info
            or mensagem.startswith("fechamento por evento falhou")
            or mensagem.startswith("fechamento por evento: nao consegui agendar")
            or mensagem.startswith("fechamento por evento: porta indisponivel")
        ):
            m.erros += 1

    patches.enter_context(patch.object(
        logging.Logger, "handle", log_numerico
    ))


SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)


def callback_mensal(fn):
    # app/ponto/services/fechamento.py:2178-2216
    # app/ponto/services/efeito_mensal.py:6-12
    return (
        isinstance(fn, EfeitoMensalDeUmDia)
        or (
            getattr(fn, "__module__", None) == fechamento.__name__
            and getattr(fn, "__qualname__", "").endswith(
                "recalcular_por_evento.<locals>._rodar"
            )
        )
    )


def executar_mensais(m, fila_anterior):
    # Preserva o registro transacional de Empresa e Colaborador.
    # app/folha/export.py:582-627
    # app/chamados/services/trava_do_colaborador.py:16-68
    executadas = list(fila_anterior)

    def nova(entrada):
        return not any(entrada is antiga for antiga in executadas)

    while True:
        pendentes = [
            e for e in connection.run_on_commit
            if nova(e) and callback_mensal(e[1])
        ]

        if not pendentes:
            break

        entrada = pendentes[0]
        executadas.append(entrada)
        m.callbacks_mensais += 1

        # O limite aborta uma eventual cadeia anormal de callbacks.
        if m.callbacks_mensais > 100:
            raise RuntimeError("limite_callbacks")

        # Funcao real agendada pelo sistema.
        entrada[1]()

    m.callbacks_restantes = sum(
        nova(e) and not isinstance(e[1], SENTINELAS)
        for e in connection.run_on_commit
    )


def reapresentar(b):
    # Os receivers reais reutilizam julgamento_do_salvamento.
    # app/ponto/signals.py:19-58,167-171,245-279
    # app/ponto/turnos.py:3281-3293
    with registro._batida_que_agenda_mensal(
        b.colaborador, b.timestamp
    ) as dias_lavrados:
        post_save.send(
            sender=Batida,
            instance=b,
            created=True,
            raw=False,
            using=connection.alias,
            update_fields=None,
        )

    # A propria porta monta os argumentos de recalcular_por_evento.
    # app/ponto/registro_batida.py:254-262
    registro._fechamento_por_evento(
        b.colaborador,
        b.timestamp,
        "batida",
        batida=b,
        criada=True,
        data_turno=None,
        dias_lavrados=dias_lavrados,
    )


def plantar(b):
    # Argumentos disponiveis na fotografia da batida.
    # app/api/views.py:565-570,660-674
    # app/ponto/models.py:26-96
    return registro.registrar_batida(
        b.colaborador,
        b.timestamp,
        b.tipo,
        "app",
        autoridade_humana=False,
        canal=b.canal,
        sequencia=b.sequencia,
        latitude=b.latitude,
        longitude=b.longitude,
        gps_accuracy=b.gps_accuracy,
        timestamp_dispositivo=b.timestamp_dispositivo,
        ordem_substituicao_id=b.ordem_substituicao_id,
        posto_efetivo_id=b.posto_efetivo_id,
    )


def medir_batida(pk, modo):
    global ATUAL

    m = Medidor()
    preparacao = Medidor()
    estado = "ok"
    posse_final = set()
    pre_travas = []
    pre_callbacks = 0
    rollback_fim = None

    try:
        with transaction.atomic():
            try:
                b = Batida.objects.get(pk=pk)

                # Prepara a variante que entra pela porta completa.
                # A delecao e suas cascatas ficam no mesmo rollback.
                # app/ponto/registro_batida.py:458-489
                if modo == "registrar":
                    if b.retratada_em is not None:
                        estado = "retratada"
                    else:
                        ATUAL = preparacao
                        with connection.execute_wrapper(
                            preparacao.executar_sql
                        ), preparacao.fase("resto"):
                            registro.apagar_em_ensaio(
                                Batida.objects.filter(pk=pk),
                                comando="pilha_batida_sonda",
                            )
                        ATUAL = None

                        if preparacao.erros:
                            estado = "falha_preparacao"

                fila_anterior = list(connection.run_on_commit)
                pre_travas = sorted(export.entregas_travadas())
             

[truncado em 20000 de 36721 caracteres]

## 17/12 20:34 · sessao 9c5b9659ed2d · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: RODADA 4 na sombra, com contraprova mensal do motor e recuperação da trilha disponível | onde: app/docs/BACKLOG.md:2618

## 1. De onde vêm os FN e FP

A rodada 3 manteve o mesmo predicado nas quatro competências, mas ainda descumpre o aval em três delas. Os quatro resultados constam de `x_4_saida_estrat3_resumo.json:1`, chave `uniao`.

| Comp. | Universo comparável | VP | FN | FP | VN |
|---|---:|---:|---:|---:|---:|
| 09 | 579 | 8 | 413 | 0 | 158 |
| 10 | 653 | 149 | 12 | 11 | 481 |
| 11 | 614 | 0 | 0 | 0 | 614 |
| 12 | 591 | 0 | 4 | 0 | 587 |

### Competência 09

**412 dos 413 FN ficaram sem referência temporal mensal.** O roteiro exige `derivado_em` ou, para as causas de motor, um TXT com bloco conferido. Encontrou zero blocos conferidos. Dos 412, 399 também carregam `dia_pago_sem_elo_com_derivacao_mensal`. `x_2_roteiro_estrat3.py:275`, `:306`, `:1699`; `x_4_saida_estrat3_resumo.json:1`.

| Atributo nos FN | Pessoas | Leitor do roteiro |
|---|---:|---|
| `referencia_ausente_cauda_...` | 143 | x_2_roteiro_estrat3.py:1479 |
| `referencia_ausente_pontualidade_...` | 115 | x_2_roteiro_estrat3.py:1523 |
| `referencia_ausente_folga_...` | 44 | x_2_roteiro_estrat3.py:1446 |
| `referencia_ausente_janela_he_...` | 12 | x_2_roteiro_estrat3.py:1356 |
| `referencia_ausente_dobra_...` | 8 | x_2_roteiro_estrat3.py:1567 |
| `referencia_ausente_feriado_herdado_...` | 2 | x_2_roteiro_estrat3.py:1428 |
| `referencia_ausente_liberacao_l097_...` | 2 | x_2_roteiro_estrat3.py:1415 |
| `referencia_ausente_noturno_...` | 2 | x_2_roteiro_estrat3.py:1500 |
| `referencia_ausente_pausa_...` | 2 | x_2_roteiro_estrat3.py:1607 |

Contagens de `atributos_dos_falsos_negativos`, em `x_4_saida_estrat3_resumo.json:1`.

São 330 incidências, cobrindo entre 143 e 330 pessoas distintas. A quantidade efetivamente explicada por cada mudança do motor permanece **[nao verificado]**, pois falta a referência que permitiria atribuir a mudança à época da lavra.

O FN restante tem derivação mensal e apresenta `vinculo_sem_par_de_fotos`. O leitor de vínculo só chega a produzir esse atributo quando existe referência. Há possibilidade de recuperação da contraprova. `x_2_roteiro_estrat3.py:906`, `:956`; `x_4_saida_estrat3_resumo.json:1`.

### Competências 10 e 12

| Comp. | Erro | Pessoas | Constatação |
|---|---|---:|---|
| 10 | FP | 8 | Predicado da cauda aceitou exposição ao ramo |
| 10 | FP | 3 | Predicado da dobra aceitou exposição ao ramo |
| 10 | FN | 1 | Cauda sem referência histórica mensal |
| 10 | FN | 8 | `vinculo_sem_par_de_fotos`, com referência disponível |
| 10 | FN | 3 | Causa ainda indeterminada |
| 12 | FN | 4 | `vinculo_sem_par_de_fotos`, todos com referência disponível |

Fontes dos números e da decomposição em `x_4_saida_estrat3_resumo.json:1`, atributos dos FP e FN. Os leitores estão em `x_2_roteiro_estrat3.py:306`, `:906`, `:956`, `:1479`, `:1567`.

Os onze FP da 10 estão integralmente distribuídos entre cauda e dobra, sem sobreposição entre eles. A correção do predicado é necessária. Quantos desaparecerão com a contraprova corrigida permanece **[nao verificado]**.

Nos FN da 10 existem ainda oito exposições à pontualidade e três à folga trabalhada. Na 12 existem três exposições à folga, uma à L-097 e uma à pontualidade. Esses ramos foram observados, mas suas referências temporais não satisfizeram a condição de pouso posterior do roteiro. A atribuição causal permanece **[nao verificado]**. `x_2_roteiro_estrat3.py:306`; `x_4_saida_estrat3_resumo.json:1`. [nao verificado]

### A hipótese da jornada curta

| Comp. | Hipótese no universo | Hipótese entre os FN |
|---|---:|---:|
| 09 | 24 | 21 |
| 10 | 19 | 0 |
| 11 | 18 | 0 |
| 12 | 20 | 0 |

A igualdade entre a hipótese e o marcador `desconto_pre_assinalado_do_contrato_historico` decorre da própria construção do roteiro. `x_2_roteiro_estrat3.py:570`, `:583`, `:607`; `x_4_saida_estrat3_resumo.json:1`.

Promover essa hipótese a filtro introduziria necessariamente 18 FP na 11 e 20 na 12. Na 09, sete dos 21 FN possuem `intervalo_indenizavel=False`, campo que o motor explicitamente não consome nesse cálculo. `app/ponto/motor_calculo_v2.py:925`; `x_4_saida_estrat3_resumo.json:1`.

A causa histórica dos 21 continua **[nao verificado]**.

## 2. Predicados que precisam de correção

### CAUDA e DOBRA

O erro está em `Evidencias.pouso`, que transforma exposição temporal a um ramo em seleção da pessoa. A observação local pode não corresponder a uma alteração do resultado mensal após bloqueios, agregações e arredondamentos. `x_2_roteiro_estrat3.py:306`; `app/ponto/services/fechamento.py:1188`.

Há também um caminho da dobra que o observador da rodada 3 deixa de abranger. A promoção mensal da folga-feriado chama a mesma função pura `dobra_sem_o_suprimido`. `app/ponto/services/fechamento.py:1201`; `app/ponto/services/dia_pago.py:147`.

**Predicado corrigido a testar nas quatro competências:**

```python
referencia_comprovada_anterior_ao_pouso and any(
    valor_devido_atual[campo] != valor_devido_com_ato_revertido[campo]
    for campo in fatores
)
```

As duas derivações usam os mesmos insumos atuais e o mesmo corte temporal. A contraprova da cauda desativa `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`. A da dobra devolve a dobra cheia, revertendo isoladamente a supressão da intrajornada. `app/ponto/motor_calculo_v2.py:833`, `:1945`, `:774`.

Trocar a seleção dessas duas causas em `x_2_roteiro_estrat3.py:333` e executar as contraprovas mensais antes da criação do rótulo do juiz, em `x_2_roteiro_estrat3.py:2220`.

A identidade da versão histórica completa executada na produção permanece **[nao verificado]**. A contraprova proposta mede o efeito isolado das duas mudanças no código disponível.

### Vínculo

`contraprova` retorna `None` tanto quando os campos relevantes não mudaram quanto quando a foto posterior não corresponde ao objeto atual. Edições sucessivas podem provocar a segunda condição mesmo com fotos válidas de cada ato. `x_2_roteiro_estrat3.py:352`, `:369`, `:955`.

Corrigir `ler_vinculos` para retroceder os atos em ordem inversa, validando cada foto contra o estado intermediário. A seleção exige alteração comprovada do insumo do dia dentro da vigência. A foto da célula precisa ser compatível com o vínculo reconstruído. `app/colaboradores/services/vinculo.py:29`, `:366`; `app/escala/alimentacao.py:281`.

Na 12, o atributo `vinculo_sem_par_de_fotos` está em quatro FN **e 17 VN**. Usá-lo diretamente como predicado produziria 17 FP. `x_4_saida_estrat3_resumo.json:1`.

### Template

Retirar o descarte integral de dias com `dna.marcos`. O DNA congela os marcos, mas o motor ainda consulta componentes vivos do template, inclusive a duração cadastrada do intervalo. `x_2_roteiro_estrat3.py:1029`; `app/escala/models.py:1237`; `app/ponto/motor_calculo_v2.py:917`.

Quantidade recuperável por essas duas correções de cadastro **[nao verificado]**.

## 3. Fontes inexistentes e cobertura parcial

**Achado importante:** os quatro atributos universais de `fonte_incompleta_pessoas` são adicionados incondicionalmente pelo próprio roteiro. `x_2_roteiro_estrat3.py:199`, `:255`.

| Atributo universal | 09 | 10 | 11 | 12 |
|---|---:|---:|---:|---:|
| `contrato_intervalo_historico_completo_do_template` | 579 | 653 | 614 | 591 |
| `feriado_data_de_importacao_sem_trilha` | 579 | 653 | 614 | 591 |
| `rubrica_data_da_alteracao` | 579 | 653 | 614 | 591 |
| `restauracao_direta_do_mensal_data_da_derivacao_original` | 579 | 653 | 614 | 591 |

Fonte `x_4_saida_estrat3_resumo.json:1`, chave `fonte_incompleta_pessoas`.

As quantidades de pessoas cuja divergência foi realmente causada por cada uma dessas quatro lacunas permanecem **[nao verificado]**.

| Fonte | Trilha necessária | Situação do aval |
|---|---|---|
| Derivação mensal original | `FechamentoMensal.derivado_em` original, versão do motor e elo com a restauração | Impossível atribuir temporalmente pela referência disponível para 412 FN da 09 e 1 da 10 |
| Vínculo | `LogAuditoria.criado_em`, `valor_antes`, `valor_depois`, sequência dos atos e geradora histórica da célula | Cobertura parcial. Investigar 1 FN da 09, 8 da 10 e 4 da 12 |
| Template | Versões datadas de `TipoEscala`, incluindo `intervalo_duracao_min`, modo e demais parâmetros vivos usados na lavra | Cobertura parcial pelo DNA e pelas fotos existentes. Aval impossível para alterações históricas sem foto recuperável |
| Feriado importado | Data do ato de inclusão e alcance anterior/posterior em `Feriado` ou auditoria da importação | Aval impossível para importação sem trilha. Edição manual possui cobertura parcial |
| Rubrica | Histórico datado de `RubricaDominio.evento`, `codigo_fopag`, `empresa`, `ativo` | Aval impossível para alterações de rubrica sem histórico. Seu efeito mensurável está na projeção do TXT |
| Jornada curta | Contrato de intervalo efetivamente consumido na lavra e versão da regra histórica | 21 FN candidatos na 09. Causalidade [nao verificado] |

Fundamentação das fontes:

- `derivado_em` pode ser apagado pela restauração ou invalidação. `atualizado_em` registra toque. `DiaPago.versao_motor` registra a impressão da régua, e `lavrado_em` pode ser de backfill. `app/ponto/models.py:458`, `:379`; `app/ponto/services/fechamento.py:1685`, `:2007`, `:1457`.
- Existem operações de vínculo com fotos parciais e operações sem fotos estruturadas. O histórico legado também contém ambiguidades na identificação do objeto auditado. `app/colaboradores/services/vinculo.py:636`, `:734`, `:982`; `app/escala/services/vigencia_sem_trilha.py:10`.
- O DNA não contém uma versão completa do contrato de intervalo. `app/escala/models.py:102`; `app/ponto/management/commands/gerar_celulas.py:104`.
- A importação de feriados usa `get_or_create`, enquanto a edição manual registra fotos. `app/core/views_config.py:75`, `:126`.
- A rubrica não dispõe de trilha datada completa no modelo e no escritor consultados. `app/folha/models.py:46`; `app/folha/rubricas.py:17`.

**A faixa de 412 FN da 09 é impossível de certificar com as referências efetivamente utilizadas na rodada 3.** Há 565 pessoas sem derivação no universo de 579, três hashes de TXT inválidos e zero blocos conferidos. O acervo de exportações anteriores ainda pode ser consultado com a prova de hash exigida pelo juiz da casa. A existência de uma referência alternativa válida permanece **[nao verificado]**. `x_4_saida_estrat3_resumo.json:1`; `app/folha/services/vigia_txt.py:287`.

## 4. Tabela para o Pronto

A rodada já produz a tabela quantitativa dos grupos selecionados. O fechamento causal ainda depende do aval de FP/FN zero. Os FN calculados individualmente por `comparar_causa` usam o conjunto global de afetados, sem rótulo causal individual independente. `x_2_roteiro_estrat3.py:2322`; `x_1_aval.txt:1`.

**Minutos absolutos observados por campo**, conforme `por_causa` de `x_4_saida_estrat3_resumo.json:1`.

Legenda de campos: T = trabalhadas, N = noturnas, I = intra indenizada, E = extras, E100 = extras 100%, EF = extras 100% feriado, EN = extras 100% noturnas, P = previstos, R = realizados, BH = saldo banco de horas, A = atraso.

| Comp. | Causa selecionada | Colabs afetados | FP | Minutos absolutos |
|---|---|---:|---:|---|
| 09 | Batida criada | 3 | 0 | T 1.339,8; N 420; I 120; E/E100/EF 439,8 cada; P 420; R 1.340; BH 180 |
| 09 | Cauda | 4 | 0 | T 4.087,2; N 12.311,4; I 1.260; E/E100/EF 60 cada; EN 0,6; P 14.580; R 14.572 |
| 09 | Dobra | 3 | 0 | T 545,4; I 60; E/E100/EF 559,8 cada; EN 0,6; R 440 |
| 09 | Vínculo alterado | 1 | 0 | E/E100/EF 60 cada |
| 10 | Cauda | 133 | 8 | T 7.350; N 2.534,4; E/E100/EF 11,4 cada; EN 124,2; A 57,6; P 420; DSR 11,028 |
| 10 | Dobra | 9 | 3 | T 1.699,8; N 102,6; I 120; E/E100/EF 1.296,6 cada; EN 90 |
| 10 | L-097 | 11 | 0 | T 1.639,2; N 102,6; I 60; E/E100/EF 4.375,8 cada; EN 90 |
| 11 | Todos os filtros | 0 | 0 | 0 |
| 12 | Todos os filtros | 0 | 0 | 0 |

Todos os demais filtros têm zero pessoas selecionadas na rodada 3. Os grupos se sobrepõem, pois a soma das capturas por causa é 11 na 09 e 153 na 10, enquanto as uniões são 8 e 149. A sobreposição por par e os minutos exclusivamente atribuíveis a cada causa permanecem **[nao verificado]**. `x_4_saida_estrat3_resumo.json:1`.

A faixa residual também pode ser quantificada pela diferença entre `total` e `minutos_e_txt_da_uniao`.

| Comp. | FN sem causa fechada | Minutos de trabalhadas | Minutos de intra indenizada | Demais minutos relevantes |
|---|---:|---:|---:|---|
| 09 | 413 | 164.184,6 | 4.091,4 | 147.765 N; 111.639,6 folga trabalhada; 108.856 realizados; 56.268 previstos; 56.264 abonados |
| 10 | 12 | 1.134 | 0 | 1.014 abonados; 610,2 BH; 570,6 saída antecipada; 236,4 extras; 60,6 atraso; 0,6 N |
| 11 | 0 | 0 | 0 | 0 |
| 12 | 4 | 3.259,2 | 14,4 | 0 |

Valores derivados dos agregados de `x_4_saida_estrat3_resumo.json:1`. Na 09 há ainda 14 pessoas sem minuto comparável em cada um dos três campos `minutos_abonados`, `minutos_previstos` e `minutos_realizados`.

Um limite adicional do censo é que o universo avaliado possui gravado e recalculado em comum. Há respectivamente 154, 41, 36 e 8 pessoas com somente recálculo. O rótulo comparativo dessas pessoas permanece **[nao verificado]**. `x_2_roteiro_estrat3.py:2212`; `x_4_saida_estrat3_resumo.json:1`.

## 5. Destinos pelo aval

O destino depende da causa comprovada e da entrega efetiva. `x_1_aval.txt:1`; `app/docs/BACKLOG.md:2618`.

| Causa | Destino quando comprovada |
|---|---|
| Batida, ausência, justificativa, decisão HE, vínculo, célula, template, ajuste automático, cadastro de feriado e rubrica | Lista do admin, L-099 |
| Diferença em TXT efetivamente entregue | Lista ao DP, L-113 |
| Cauda | RAMO2-B-EM-TURNO-QUE-CRUZA, `60b7c7c0a`, app/docs/BACKLOG.md:2326 |
| Dobra | FERIADO-SEM-LIMITE-DO-SUPRIMIDO, `03e430f59`, app/docs/BACKLOG.md:2141 |
| Liberação L-097 | FERIADO-L097-MOTOR, `b81fa076e`, app/docs/BACKLOG.md:2333 |
| Âncora HE | NOTURNO-A-JANELA-NO-DIA-DO-TURNO, `0d1e5ddf5`, app/docs/BACKLOG.md:2129 |
| Herança do feriado | RAMO2-HERANCA-VAO, `54f9b267e`, app/docs/BACKLOG.md:2351 |
| Noturno | O263, NOTURNO-NO-SITIO-UNICO, `5d157d1f`, app/docs/BACKLOG.md:1743 |
| Folga trabalhada | O263-FT, `8c851906`, app/docs/RELATO-ARQUIVO.md:42625 |
| Pontualidade | O271, BUG-COMERCIAL-SEM-PONTUALIDADE, `7ea7d4028`, app/docs/BACKLOG.md:1752 |
| Pausa | O272, BUG-INTRA-FORA-DA-JANELA, `aad64415`, app/docs/BACKLOG.md:1753 |
| Hipótese de jornada curta | INTERVALO-PRE-ASSINALADO-CONTRATO, app/docs/BACKLOG.md:2902. Commit causal **[nao verificado]** |

### Faixa da L-113

| Comp. | Afetados que mudariam projeção TXT | Capturados pela união | TXT vigentes |
|---|---:|---:|---:|
| 09 | 133 | 1 | 3 |
| 10 | 12 | 9 | 0 |
| 11 | 0 | 0 | 0 |
| 12 | 0 | 0 | 0 |

`x_4_saida_estrat3_resumo.json:1`, chaves `total`, `minutos_e_txt_da_uniao` e `avisos_txt`.

Na 09, os três hashes inválidos impedem a confirmação do conteúdo efetivamente entregue por essa sonda. A quantidade definitiva da lista da L-113 permanece **[nao verificado]**. A projeção da 10 tem zero TXT vigentes registrados. A eventual entrega histórica deve ser confirmada pelo acervo. `x_2_roteiro_estrat3.py:2041`, `:2092`; `app/folha/services/vigia_txt.py:287`.

## 6. Decisão pela lei do aval

**RODADA 4.**

O fecho agora seria prematuro. Existem duas correções testáveis nos predicados de motor, uma recuperação possível de fotos encadeadas de vínculo e uma fonte alternativa de referência TXT ainda consultável. A extensão da faixa definitivamente impossível continua **[nao verificado]**. `x_1_aval.txt:1`; `x_2_roteiro_estrat3.py:352`, `:1479`, `:1567`, `:2018`.

A rodada 4 deve preservar a guarda temporal, publicar os cruzamentos que vieram cortados, testar os mesmos atributos nas quatro competências e medir quanto da faixa sem trilha continua inacessível.

A leitura foi feita sem criar, editar ou apagar arquivos. Os números da rodada 4 permanecem **[nao verificado]**.

## Roteiro integral de lançamento da RODADA 4

O texto abaixo utiliza o anexo `x_2_roteiro_estrat3.py` existente como entrada, monta a rodada 4 integralmente em memória e executa o envelope original. A dependência do x2 permite conservar os leitores, o juiz real e as proteções da sonda anterior. O código verifica as âncoras das substituições e o hash do predicado-base. Nenhum identificador individual integra a saída. Execução **[nao verificado]**.

```python
# OBRA: FOLHA-ESTRATIFICA-1712-1845
# RODADA 4
# HASH DA COPIA DE LEITURA:
# 8ec7d974db9f62a39f0dad0b8f0ef8c446100ced
# AVAL: x_1_aval.txt:1
# BASE: x_2_roteiro_estrat3.py
# Execucao na sombra: [nao verificado].

import sys

sys.dont_write_bytecode = True

import ast
import hashlib
import json
from pathlib import Path

# Localizacao do anexo original, ja existente no ambiente.
X2 = Path("x_2_roteiro_estrat3.py")

SHA_R3 = (
    "31fb8fb08b33b72b001c039f06d31052429ad535a5ae85a53ddac850b7403b35"
)


def trocar(texto, antes, depois):
    if texto.count(antes) != 1:
        raise RuntimeError("Ancora da rodada 4 divergente")
    return texto.replace(antes, depois, 1)


def substituir_funcao(texto, nome, seguinte, fonte):
    inicio = texto.index("\ndef " + nome + "(")
    fim = texto.index("\ndef " + seguinte + "(", inicio)
    return texto[:inicio] + "\n" + fonte.strip() + "\n\n" + texto[fim:]


# x_2_roteiro_estrat3.py:906
# app/colaboradores/services/vinculo.py:29
# app/escala/alimentacao.py:281

VINCULOS_R4 = r'''
def ler_vinculos(e, vinculos, celulas, feriados, logs, historicos, leituras):
    from escala.services.escala_auto_executor import MARCA, MARCA_DESFEITO

    campos = {
        "tipo_escala", "posto", "ativa", "data_inicio", "data_fim",
        "data_ancora_colaborador", "origem_ancora",
        "folga_calendario", "trabalha_em_feriado",
    }
    campos_foto_criacao = campos - {"trabalha_em_feriado"}

    for chave, lista in vinculos.items():
        ini, fim = e.janelas[chave]
        ref, _ = e.referencia(chave)

        if ref is None:
            continue

        anteriores = []
        instantes = []
        cadeia_incompleta = False

        for ec in lista:
            estado = ec
            atos = sorted(
                (
                    log for log in logs.get(
                        ("EscalaColaborador", ec.pk), ()
                    )
                    if posterior(log.criado_em, ref)
                    and log.acao != "regenerar_celulas_vinculo"
                ),
                key=lambda log: (log.criado_em, log.pk),
                reverse=True,
            )

            def retroceder():
                atual = estado
                carimbos = []

                for pos, log in enumerate(atos):
                    a, z = fotos(log)

                    if (
                        log.acao == "criar"
                        and log.valor_antes is None
                        and isinstance(z, dict)
                        and campos_foto_criacao <= z.keys()
                        and pos == len(atos) - 1
                    ):
                        confere = all(
                            getattr(
                                atual, atual._meta.get_field(c).attname
                            ) == valor_de_campo(atual, c, z[c])
                            for c in campos & z.keys()
                        )
                        if not confere:
                            return Ellipsis, []

                        carimbos.append(log.criado_em)
                        return None, carimbos

                    if not isinstance(a, dict) or not isinstance(z, dict):
                        return Ellipsis, []

                    presentes = (a.keys() | z.keys()) & campos

                    if not presentes:
                        if a and z and a.keys() == z.keys():
                            e.atributos[chave].add(
                                "foto_de_vinculo_fora_dos_campos_comparados"
                            )

                            # A regua LIMBO participa da escala certa.


[truncado em 20000 de 36662 caracteres]

## 17/12 20:34 · sessao a6963f9719ef · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir suíte Django, RED e mutantes | onde: app/ponto/tests/test_o280_bateria_da_lei.py:5053

Corrigi os sete testes vizinhos conforme o aval **ENTRADA-IGUAL-SAIDA-V2-1712-1915**, com as contas escritas a partir das fixtures. [nao verificado]

| Caso | Resposta da regra | Referência |
|---|---|---|
| Noturno comum | 720 + 5 = **725 min** | `test_noturno_v4_janela_dia_do_turno.py:188` |
| Noturno col1010 | 720 + 26 + 2 = **748 min** | `test_noturno_v4_janela_dia_do_turno.py:197` |
| I28 | 733 − 60 + 11 = **684 min** | `test_o280_bateria_da_lei.py:5255` |
| P4c | D12, 05h30–06h30, efetivo invertido 07h00–06h30 | `test_o280_bateria_da_lei.py:5053` |
| RED6 | 710 + 10 = **720 min** | `test_ramo2b_turno_que_cruza.py:266` |
| RED7 | 746 + 2 = **748 min** | `test_ramo2b_turno_que_cruza.py:271` |
| RED7 DiaPago | (748 + 295)/60 = **17,3833 h** | `test_ramo2b_turno_que_cruza.py:299` |

**Quarto campo.** É `minutos_fora_janela`, complemento do trabalhado usado pelo teto da L-093. A cobertura permanece idêntica quando o minuto recuperado passa da sobra ao trabalhado. A base da HE e o desconto da pausa conservam seus limites anteriores. A candidata atende ao V2 nesse recorte, dispensando alteração no motor. `app/ponto/motor_calculo_v2.py:1297`, `:1936`, `:2167`, `app/ponto/calculador/alimentacao.py:109`, `:159`, `:578`, `app/ponto/calculador/periodo.py:810`

**I28.** A entrada 18h51 pertence ao turno 19h–07h. A cauda independente de 07h32–07h43 continua com seus 11 minutos pela regra anterior. Mantive as asserções de HE, pontualidade e CxR. `app/ponto/tests/test_o280_bateria_da_lei.py:5163`, `:5224`, `:5255`

**RED-CERTO em memória.** As sete asserções passaram com as entradas fornecidas em memória, incluindo a releitura e a lavratura simulada do DiaPago. Os dois mutantes produziram falhas de asserção:

- Substituir a atribuição condicional de `e` por `e = e_anterior` derrubou os seis casos de recuperação da entrada. `app/ponto/motor_calculo_v2.py:1917`
- Retirar `turno_cruza_meia_noite(j['hi'], j['hf'])` do predicado derrubou o P4c, pois o par diurno perdeu a inversão. `app/ponto/motor_calculo_v2.py:1913`

A suíte Django integral, a execução pelo ORM e o impacto em competências exportadas ficam [nao verificado]. A certificação cabe ao Code e ao Opus. [nao verificado]

O commit fica pendente em respeito à proibição expressa de executar `git commit` no cabeçalho da tarefa. [nao verificado]

Linha para o corpo do commit: [nao verificado]

`LEI-AKITA: Single Source of Truth — preservar a autoridade da janela do motor e conferir os gabaritos pelo aval V2.`

_3991 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
