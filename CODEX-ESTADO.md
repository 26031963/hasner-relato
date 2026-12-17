# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 23:09** · publicado em **16/12/2026 23:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 23:09 · sessao 563aa1cf7f5e · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: provar a releitura da decisão em duas transações e isolar o corte | onde: app/ponto/services/fechamento.py:1387

**A trava da decisão de HE é a linha do Colaborador.** A candidata toma Empresa → Colaborador, relê a empresa do colaborador e compara a decisão vigente com a foto usada na apuração. Se a foto mudou, reapura com as travas já tomadas e descarta o resultado anterior. A trava da Empresa serializa a corrida com entrega do TXT ou publicação do holerite. A decisão humana, por sua vez, toma Colaborador → `DecisaoHE`, inclusive quando ainda precisa criar a primeira decisão. As sentinelas em `on_commit` registram a ordem. As travas de linha são adquiridas no banco. `app/ponto/services/fechamento.py:1350` · `app/ponto/services/fechamento.py:1387` · `app/chamados/models.py:3202` · `app/ponto/portas/he.py:151` · `app/ponto/portas/he.py:219` · `app/folha/export.py:615` · `app/holerite/management/commands/processar_lote_holerite.py:138`

### Censo de corte

O corte abaixo cobre as mudanças de produção listadas no anexo. **FICA** identifica o requisito do núcleo, sujeito às correções apontadas. Os números das fatias seguem `x_backlog_par.txt:1–5`. A atribuição de cada linha ao diff com a base está [nao verificado].

| Arquivo de produção | Corte |
|---|---|
| `app/core/regua_cct.py:428` | **FICA** — a fábrica recebe a competência empresarial e injeta a versão de HE que habilita o 12x36. |
| `app/escala/services/cadastro_realidade.py:430` | **FICA** — leitura de C9 na lista. Mostra o par fechado acima do teto a partir da lavra do indicador. |
| `app/folha/export.py:615` | **MISTO** — ficam a trava compartilhada onde entrega e lavra precisam se serializar e o impedimento cadastral usado pelo bloqueio mínimo. A montagem e classificação especiais do TXT, inclusive a projeção de abertos para o carimbo, vão para 3/5. A ampliação geral da trava fica com `PORTA-CONFERE-TRAVA`. `app/folha/export.py:63` · `app/folha/export.py:646` · `app/folha/export.py:957` · `app/docs/BACKLOG.md:2121` |
| `app/folha/management/commands/lavrar_retrato_folha.py:81` | **SAI → 5/5** — trava da Empresa e preservação seletiva de linhas elegíveis na foto entregue ou paga. `x_backlog_par.txt:5` |
| `app/folha/management/commands/regerar_txt_dominio.py:123` | **MISTO** — fica a recusa na emissão efetiva sem resultado certificado. Vão para 3/5 a reapuração e comparação de matrículas/rubricas, o fluxo de avisos e o protocolo de arquivo novo e recuperação. A retirada da comparação depende de uma conferência equivalente de que o conteúdo vem da lavra certificada. `app/folha/management/commands/regerar_txt_dominio.py:47` · `app/folha/management/commands/regerar_txt_dominio.py:133` · `app/folha/management/commands/regerar_txt_dominio.py:174` · `x_backlog_par.txt:3` |
| `app/folha/models.py:175` | **FICA** — a porta de registro precisa recusar a emissão sem certificação antes de criar o histórico do TXT. A recusa adicional por competência entregue ou paga é decidida no helper e segue o corte dele. `app/folha/models.py:186` · `app/folha/porta_export.py:1639` |
| `app/folha/porta_export.py:384` | **MISTO** — ficam a exigência de medição reconhecida e a recusa de elegível sem resposta. Vão para 3/5 a comparação detalhada de matrículas/rubricas, o teto diagnóstico e as verificações de formato que excedem o bloqueio mínimo. A publicação de avisos acompanha a Pauta DP. `app/folha/porta_export.py:703` · `app/folha/porta_export.py:935` · `app/folha/porta_export.py:1555` · `app/folha/porta_export.py:1606` · `app/folha/porta_export.py:1641` · `x_backlog_par.txt:3` · `app/docs/BACKLOG.md:2147` |
| `app/folha/views.py:142` | **MISTO** — ficam o bloqueio do POST e o transporte do resultado. Enquanto o POST apurar ao vivo, precisa travar os colaboradores elegíveis antes da leitura. Vão para 3/5 a reapuração específica do TXT, a comparação de conteúdo com o gravado e os efeitos administrativos associados à emissão. `app/folha/views.py:194` · `app/folha/views.py:214` · `app/folha/views.py:250` · `app/folha/views.py:300` · `x_backlog_par.txt:3` |
| `app/holerite/management/commands/processar_lote_holerite.py:130` | **SAI → COMPETENCIA-PAGA-UM-JUIZ** — protocolo de publicação Empresa → Colaborador quando o cadastro dá a empresa → Lote, com releitura do conjunto de empresas. É dependência da proteção contra corrida com o marco pago, se ela for mantida. `app/holerite/management/commands/processar_lote_holerite.py:138` · `app/docs/BACKLOG.md:2524` |
| `app/holerite/views.py:1173` | **SAI → COMPETENCIA-PAGA-UM-JUIZ** — locks e retentativa no upload avulso e veto à retirada do último comprovante de pagamento. `app/holerite/views.py:1177` · `app/holerite/views.py:1198` · `app/docs/BACKLOG.md:2524` |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:62` | **SAI → Pauta DP do pago × devido**, registrada na E1. O comando recebe a indisponibilidade e publica aviso com as evidências. O núcleo conserva o motivo da recusa em memória. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:193` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:234` · `app/docs/BACKLOG.md:2147` |
| `app/ponto/adaptador_motor.py:37` | **FICA** — transporta a identidade, o veredito do par e as pausas já julgadas para o motor. `app/ponto/adaptador_motor.py:85` |
| `app/ponto/calculador/alimentacao.py:555` | **SAI → O-DIA-PAGO S5** — projeção das rubricas da PAR para a versão `oraculo`. O fechamento chama esse trecho na lavra de sombra após gravar a versão `motor`. `app/ponto/calculador/alimentacao.py:574` · `app/ponto/services/fechamento.py:1719` · `app/ponto/services/fechamento.py:1761` · `app/docs/BACKLOG.md:1288` |
| `app/ponto/calculador/regras.py:395` | **FICA** — partição de folga trabalhada pelo dia da jornada, pelo juízo do feriado e pelo sinal C9. A partição alimenta mensal e diária. `app/ponto/calculador/regras.py:406` · `app/ponto/services/dia_pago.py:144` |
| `app/ponto/janela_he.py:203` | **FICA** — leitura das pontas líquidas, do estado e da resposta da consulta publicados por jornada. Usada pelo espelho e pelo leitor de HE. `app/ponto/services/espelho.py:430` · `app/ponto/services/he_pendente_lavrado.py:90` |
| `app/ponto/janelas.py:12` | **FICA** — envelope e carga das bordas para o mesmo par atravessar a competência como contexto, com crédito no dia dono. `app/ponto/janelas.py:22` · `app/ponto/services/fechamento.py:265` · `app/ponto/services/fechamento.py:404` |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:103` | **SAI → GUARDA-09-TODO-ESCRITOR / O140** — colheita e backfill do campo de furo em diária exportada, com vetos e reversão. O núcleo mantém a produção do furo na passagem normal. `app/ponto/management/commands/apurar_furo_da_exportada.py:122` · `app/ponto/services/fechamento.py:1406` · `app/docs/BACKLOG.md:1819` · `app/docs/BACKLOG.md:2692` |
| `app/ponto/management/commands/desvio_o68b.py:194` | **SAI → O68b** — ampliação de travas e retentativa por troca de empresa na reversão de um snapshot. Destino proposto pela operação que o comando executa. `app/ponto/management/commands/desvio_o68b.py:209` · `app/docs/BACKLOG.md:1268` |
| `app/ponto/management/commands/lavrar_he_pendente.py:37` | **SAI → Gestão de HE / O273** — mudança no comando de retrato, incluindo a saída por competência entregue ou paga. A decisão e a relavra de dinheiro ficam na porta de HE e no fechamento. `app/ponto/management/commands/lavrar_he_pendente.py:39` · `app/ponto/portas/he.py:564` · `app/docs/BACKLOG.md:1311` · `app/docs/BACKLOG.md:1752` |
| `app/ponto/management/commands/plano_b_no_dinheiro.py:78` | **SAI → MOTOR-LE-O-TURNO-DIA-DO-PAR** — instrumentação que cruza a identidade dos pares da ata com o resultado do motor. Destino proposto pelo objeto da medição. `app/ponto/management/commands/plano_b_no_dinheiro.py:86` · `app/docs/BACKLOG.md:2128` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:59` | **SAI → MOTOR-LE-O-TURNO** — adapta o vigia à competência, aos turnos e às pausas publicados pelo motor elegível. `app/ponto/management/commands/vigiar_motor_autoridade.py:73` · `app/ponto/management/commands/vigiar_motor_autoridade.py:86` · `app/docs/BACKLOG.md:2531` |
| `app/ponto/motor_calculo_v2.py:904` | **FICA no 12x36 liberado** — foto da decisão, identidade do par, C9, cálculo definitivo e HE consolidada por jornada. Partido e Comercial pertencem a 2/5. A emissão do alerta provisório e as duas chamadas que materializam dobra precisam de correção no núcleo. `app/ponto/motor_calculo_v2.py:1693` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:2173` · `app/ponto/motor_calculo_v2.py:3004` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3504` · `x_backlog_par.txt:2` |
| `app/ponto/portas/he.py:151` | **MISTO** — ficam a trava de Colaborador antes de consultar/criar/alterar `DecisaoHE` e a relavra pelo escritor canônico. Saem para a Gestão de HE/O273 o acoplamento ao retrato e a extensão da guarda de Empresa na revogação por causa desse retrato. A ordem e a proteção da folha entregue são tratadas com o escritor do mensal. `app/ponto/portas/he.py:219` · `app/ponto/portas/he.py:376` · `app/ponto/portas/he.py:518` · `app/ponto/portas/he.py:545` · `app/ponto/portas/he.py:564` · `app/docs/BACKLOG.md:1752` |
| `app/ponto/portas/regen_exportada.py:267` | **SAI → REGEN-EM-EXPORTADA** — veto novo e regra de ordem na regeneração de células. A chamada ao fechamento continua passando pela validação comum da lavra. `app/ponto/portas/regen_exportada.py:290` · `app/docs/PROMPTS.md:3562` |
| `app/ponto/services/cartorio.py:162` | **MISTO** — ficam a versão de HE por jornada a partir da comp. 11 e a seleção dessa versão. Vão para 4/5 a expansão do tratamento de ata/célula e os adiamentos associados. A expansão geral da disciplina de locks vai para `PORTA-CONFERE-TRAVA`. `app/ponto/services/cartorio.py:288` · `app/ponto/services/cartorio.py:1073` · `app/ponto/services/cartorio.py:1318` · `app/ponto/services/cartorio.py:2474` · `x_backlog_par.txt:4` · `app/docs/BACKLOG.md:2121` |
| `app/ponto/services/dia_pago.py:144` | **MISTO** — fica a lavra diária com jornada e rubricas da mesma passagem do mensal, inclusive C9. Saem a ampliação da guarda no backfill de furo para `GUARDA-09-TODO-ESCRITOR` e a guarda avulsa de acervo para a obra dona do `DiaPago`. Para a chamada pelo mensal, a validade da decisão é conferida no atomic do fechamento. `app/ponto/services/dia_pago.py:164` · `app/ponto/services/dia_pago.py:417` · `app/ponto/services/dia_pago.py:730` · `app/ponto/services/fechamento.py:1719` · `app/docs/BACKLOG.md:1287` · `app/docs/BACKLOG.md:2692` |
| `app/ponto/services/espelho.py:1016` | **MISTO** — ficam a entrada compartilhada de apuração com competência e a leitura mínima de dia e pendência. Vão para 4/5 a apresentação de recortes, o riscado e a projeção ampliada para o espelho. `app/ponto/services/espelho.py:421` · `app/ponto/services/espelho.py:802` · `app/ponto/services/espelho.py:1217` · `x_backlog_par.txt:4` |
| `app/ponto/services/fechamento.py:268` | **MISTO** — ficam apuração definitiva, vínculo canônico, crédito único por identidade, recusa por insumo indisponível, releitura sob trava, mensal e diária. Saem a publicação do aviso para Pauta DP, a reforma geral de travas de lote/evento para `PORTA-CONFERE-TRAVA` e a resposta nova da aprovação individual por decisão expressa do aval. A comparação própria da vigência deve ir para a juíza. `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:404` · `app/ponto/services/fechamento.py:979` · `app/ponto/services/fechamento.py:1216` · `app/ponto/services/fechamento.py:1387` · `app/ponto/services/fechamento.py:1719` · `app/ponto/services/fechamento.py:1923` · `app/ponto/services/fechamento.py:2610` · `app/escala/alimentacao.py:240` · `x_aval.txt:1` |
| `app/ponto/services/he_pendente_lavrado.py:58` | **MISTO** — fica o leitor de minutos da jornada e da consulta indisponível, usado na decisão automática. Vão para Gestão de HE/O273 a simulação de revogações, a publicação em lote e a relavra parcial do retrato. O retrato da folha e PDF seguem em 5/5. `app/ponto/services/he_pendente_lavrado.py:90` · `app/ponto/services/he_pendente_lavrado.py:175` · `app/ponto/services/he_pendente_lavrado.py:229` · `app/ponto/services/he_pendente_lavrado.py:300` · `app/ponto/services/ponta_pequena.py:65` · `app/docs/BACKLOG.md:1752` · `x_backlog_par.txt:5` |
| `app/ponto/services/ponta_pequena.py:65` | **FICA** — consome a medida da jornada e evita transformar consulta indisponível em recusa automática. `app/ponto/services/ponta_pequena.py:98` |
| `app/ponto/services/teto_na_lista.py:73` | **FICA** — para o 12x36 elegível, transporta o C9 publicado com estado e PKs para a lista. A leitura atual depende da autoridade compartilhada com o espelho. `app/ponto/services/teto_na_lista.py:89` · `app/ponto/services/teto_na_lista.py:113` |
| `app/ponto/turnos.py:51` | **FICA** — identidade estável pelos PKs, par certificado e C9 sinalizado pelo juiz, preservado o envelope de 26 h. Extensão da regra a Partido e Comercial segue em 2/5. `app/ponto/turnos.py:61` · `app/ponto/turnos.py:1115` · `app/ponto/turnos.py:1515` · `x_backlog_par.txt:2` |
| `app/ponto/views.py:1539` | **SAI por decisão expressa do aval** — retirar a resposta nova na aprovação individual e restaurar o contrato de segunda aprovação com `ValueError`. O teste anterior cobra a exceção e uma única linha. `app/folha/tests/test_porta_folha.py:58` · `x_aval.txt:1` |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:248` | **SAI → 3/5 / PORTA-MEDE-A-QUE-VAI-SAIR** — agregação e apresentação de metadados textuais do selo. A prova mínima de medição continua no carimbo da porta. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:312` · `app/folha/porta_export.py:935` · `app/docs/BACKLOG.md:2507` · `x_backlog_par.txt:3` |

### Dependências que condicionam o corte

- **Validade da decisão até a lavra.** Preservar a foto de entrada, a trava compartilhada de **Colaborador**, a releitura sob essa trava e a reapuração ou recusa antes de gravar. A foto é um mapa `dia → estado`; consulta que falha retorna `None`, e consulta bem-sucedida sem decisão retorna `{}`. A prova se aplica ao estado consumido pelo motor e aos escritores que participam da trava. A foto inclui recusas do sistema mesmo revogadas; equivalência com `vigentes()` para toda transição de revogação [nao verificado]. `app/ponto/motor_calculo_v2.py:1693` · `app/ponto/motor_calculo_v2.py:1726` · `app/ponto/services/fechamento.py:1204` · `app/ponto/services/fechamento.py:1379` · `app/ponto/services/fechamento.py:1387`
- **Entrega e pagamento.** Enquanto o caminho retiver o veto por marco, a ordem mínima dessa corrida é **Empresa → releitura do marco → Colaborador → releitura da decisão → mensal/diária**. Os escritores do marco precisam compartilhar a trava da Empresa. Retirar a participação da publicação do holerite enquanto se conta com esse veto abre a corrida. A proteção histórica da `GUARDA_COMPETENCIA` e a vedação nova para todo 12x36 elegível têm escopos distintos. O recorte da lei manda recalcular fora da guarda, preservando o TXT anterior e a trilha. Aval específico para o veto mais amplo [nao verificado]. `app/ponto/services/fechamento.py:1350` · `app/ponto/services/fechamento.py:1377` · `app/ponto/services/fechamento.py:2156` · `app/holerite/management/commands/processar_lote_holerite.py:138` · `LEIS.md:160` · `LEIS.md:161`
- **Export certificado.** Hoje, a prova está distribuída: o selo mede pela autoridade usada pelo espelho; o POST e o regerador confrontam a apuração com o gravado; `registrar` reconfere carimbo, versão, falta de medida e formato. Para transferir a comparação a 3/5, é preciso que a emissão ainda receba o resultado certificado ou valide que o conteúdo veio dele. A vinculação do conteúdo à lavra somente pelo carimbo atual está [nao verificado]. `app/folha/porta_export.py:577` · `app/folha/porta_export.py:1629` · `app/folha/views.py:250` · `app/folha/management/commands/regerar_txt_dominio.py:174` · `app/folha/models.py:186`
- **C9, pendência e avisos.** A lista C9, a medição do export e a decisão de ponta pequena ainda consomem a autoridade ou os campos que passam pelo espelho e pela Gestão de HE. O leitor mínimo fica junto com o núcleo. A recusa por falta de resposta precisa sobreviver à remoção de `publicar_aviso()` e `emissao_com_avisos()`. `app/ponto/services/teto_na_lista.py:89` · `app/folha/porta_export.py:587` · `app/ponto/services/he_pendente_lavrado.py:76` · `app/ponto/services/ponta_pequena.py:98` · `app/ponto/services/fechamento.py:1216` · `app/folha/porta_export.py:1555`

### Teste concorrente reproduzível do item 2 [nao verificado]

1. **Preparação.** Usar `TransactionTestCase` com duas conexões PostgreSQL independentes, relógio fixo, fixture confirmada antes de abrir as duas transações e comp. 11 aberta. Reaproveitar o caso da volta 15 com os mesmos PKs e `AUTORIZADO`, cujo gabarito é **8 h de HE100 no mensal e 8 h no `DiaPago`**. O teste existente intercala a recusa na mesma execução por mock. A corrida da volta 9 disputa publicação de holerite com fechamento. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:28` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:228` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`
2. **T2 confirma antes da releitura.** T1 abre o recálculo real e pausa na saída de `apurar_por_fatia`, depois de capturar `AUTORIZADO` e antes da trava de Colaborador. Esse é o ponto de encontro. T2 chama a porta real `decidir_he` para gravar `NAO` e confirma seu atomic. Só então liberar T1. Exigir que T1 detecte a diferença, reapure e deixe **0 h no mensal e 0 h na diária**, com um único crédito do par pelos mesmos PKs. O mutante que pula a releitura deve deixar T1 gravar a conta velha e falhar nesse teste. `app/ponto/services/fechamento.py:1201` · `app/ponto/services/fechamento.py:1387` · `app/ponto/portas/he.py:219` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:93`
3. **T1 releu antes de T2.** Pausar T1 após a releitura sob Colaborador e antes de escrever. T2 tenta `decidir_he` para o mesmo colaborador. Confirmar com `pg_blocking_pids` que T2 espera por T1, liberar T1 e observar o commit da lavra de **8/8** antes de autorizar T2 a concluir a troca. Depois que T2 confirmar a recusa e o evento relavrar, deve ficar **0/0**. Usar eventos com timeout nos pontos de encontro. Esse controle verifica o intervalo entre releitura e commit. `app/ponto/services/fechamento.py:1379` · `app/ponto/services/fechamento.py:1719` · `app/chamados/models.py:3202` · `app/ponto/portas/he.py:255` · `app/ponto/tests/test_f4e_ordem_batida.py:243`

**Pendências de prova.** Na candidata ainda há comparação própria de vigência, sucesso silencioso na segunda aprovação, publicação de alerta na passagem provisória e materialização de dobra em dois pontos. Proteger a segunda chamada de dobra pelo juiz, como pede o brief 19a2, ainda deixa duas chamadas quando ambas passam. O aval exige uma materialização após consolidar os minutos. A dupla materialização no código é verificável; dobra indevida em produção [nao verificado]. A matriz isolada dos construtores, o teste concorrente, o SQL incremental de C8, ruff e mypy estão [nao verificado]. `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:1923` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3393` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3504` · `x_aval.txt:1`

## 16/12 23:09 · sessao fb5c6709ab6e · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: resolver com Ronald o escopo do motor e corrigir o brief da 19a2 | onde: app/ponto/motor_calculo_v2.py:3169

A 19a2 corrige **quem autoriza** a segunda chamada da dobra, mas o brief conserva as duas materializações que o aval manda reduzir a uma. A autorização por linha também ficou ambígua. A condição de **PARADA para redesenho** ainda não está demonstrada. `x_aval.txt:1` · `x_brief_19a2.md:20` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3507`

### 1. Vigência, lei e triagem

- **Vigência.** Na cópia `35ae89c42`, identificada como HEAD no recorte, `fechamento.py:232` é o comentário que aponta para `vinculo_do_dia`. As chamadas estão em `:239` e `:274`. Na candidata, a juíza continua em `alimentacao.py:240`, com o mesmo arquivo da cópia `35ae89c42`. As chamadas equivalentes ficam em `fechamento.py:349` e `:385`. A linha `:232` da candidata importa o carregador de células, e `:254` completa os insumos da ata. A referência Git `main` independente dessas cópias está [nao verificado]. `35ae89c42/app/ponto/services/fechamento.py:232` · `35ae89c42/app/ponto/services/fechamento.py:239` · `35ae89c42/app/ponto/services/fechamento.py:274` · `app/escala/alimentacao.py:240` · `app/ponto/services/fechamento.py:232` · `app/ponto/services/fechamento.py:254` · `app/ponto/services/fechamento.py:349` · `app/ponto/services/fechamento.py:385`
- **A comparação própria existe.** Em `:389`, o fechamento compara o fim da vigência da geradora de uma célula editada para decidir se pede outro vínculo para a troca. A lei escrita responde à autoridade e à cobertura. Texto corrigido: **a juíza resolve a vigência, inclusive o fim da geradora. Uma geradora encerrada ainda vale no dia que sua vigência cobre. A troca confirmada conserva a precedência prevista no aval e consome a resposta da juíza.** É o que o brief da 19b pede. O resultado da implementação está [nao verificado]. `app/ponto/services/fechamento.py:385` · `app/ponto/services/fechamento.py:389` · `app/escala/alimentacao.py:284` · `app/escala/alimentacao.py:294` · `app/docs/PROMPTS.md:1443` · `LEIS.md:155` · `x_brief_19b.md:20`
- **L-086.** Confere a revogação **da cláusula de feriado**, pelo corte de **27/09, 03:xx**. Texto corrigido: **o feriado é o do dia de início julgado da jornada e a dobra segue `feriado_em_dobra` do ciclo, inclusive em plantão previsto. O 12x36 tem feriado simples como regra do ciclo, com exceção por cláusula de CCT cadastrada.** A cláusula de domingo previsto continua vigente. A emenda da L-097 de 27/11 manda pagar o feriado elegível diretamente pelo ciclo. O comentário da candidata em `:3494` ainda reproduz o critério revogado. `LEIS.md:117` · `LEIS.md:119` · `LEIS.md:120` · `app/ponto/motor_calculo_v2.py:1101` · `app/ponto/motor_calculo_v2.py:1140` · `app/ponto/motor_calculo_v2.py:3494` · `app/ponto/motor_calculo_v2.py:4308` · `app/core/regua_cct.py:477`
- **Triagem.** O anexo fecha em **118 ocorrências em 33 módulos**, com **74 erros + 44 falhas**. Os subtotais também fecham: **83 (a) + 17 (b) + 1 (c) + 11 (d) + 6 sem causa final**. Os seis são Inventário (1), O10b (2), RED7 (1) e REGEN ORM (2). O **+1 SQL** aparece nos quatro cenários do selo. A atribuição à trava de Empresa, as causas finais dos seis e a recontagem pelo resultado bruto estão [nao verificado]. `x_triagem.md:5` · `x_triagem.md:18` · `x_triagem.md:24` · `x_leitura_diag.md:7`
- **Demais afirmações do aval.** O código restringe HE por jornada a `Motor12x36ComEscala` do ciclo 12x36 a partir da comp. **11/2026**. Há teste dos **mesmos PKs creditados uma vez**, com **240 min** nas duas ordens de vínculos, e porta de TXT que recusa a passagem elegível sem testemunha pronta, versão reconhecida ou medição completa. A L-110 sustenta os gabaritos pela regra e as propriedades fixas. O resultado da matriz de isolamento, da suíte do núcleo, de ruff e de mypy na integração está [nao verificado]. `app/ponto/motor_calculo_v2.py:902` · `app/ponto/services/cartorio.py:162` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:76` · `app/folha/porta_export.py:1629` · `LEIS.md:138` · `x_aval.txt:1`

### 2. Quais linhas do motor estão liberadas

Pela letra do **COMBOIO-2130**, a autorização é **por escopo e invariantes, sem lista de linhas**. `:2094`, `:3168` e `:3393–3396` cabem nesse critério quanto ao assunto que tratam. O resultado ainda tem de preservar o juiz existente, o dia julgado, as regras de intervalo e tolerância, o escritor único de C9 e o rito de sombra e opus. A redação original sobre a flag também recebeu o corte posterior **L031-BATIDA-CURTA-2207**, que a restringe à pausa sem batida. `x_avais_motor.txt:9` · `app/docs/PROMPTS.md:3700` · `app/docs/PROMPTS.md:3704` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3168` · `app/ponto/motor_calculo_v2.py:3393`

Pela letra do **PAR-INTEGRADOR-V2**, “só nas linhas já liberadas” admite ler a autorização do COMBOIO como válida e também admite uma restrição nominal. O aval novo não identifica uma lista fechada nem um SHA de referência. As listas numeradas anteriores eram de cortes e bases específicos. A tabela 2 aparece no brief como mapa. **A lei escrita não resolve qual leitura Ronald quis.** Frase para decidir: **“O item 3 mantém o COMBOIO-2130 por escopo e invariantes ou passa a exigir lista fechada? Se for lista fechada, qual SHA e quais linhas estão autorizados?”** `x_aval.txt:1` · `x_avais_motor.txt:2` · `x_avais_motor.txt:9` · `x_brief_19a2.md:8` · `x_parada_19a.md:3`

### 3. Feriado e R8

| Ponto na candidata | O que escreve |
|---|---|
| `app/ponto/motor_calculo_v2.py:3504` | `calcular_periodo` faz a **primeira dobra por par** em `:3507`. No feriado simples que cai no `else`, `:3541` grava eventual HE50/100 e `:3550` grava o split noturno. O dia comum e o feriado simples autorizado com janela vigente saem antes, em `:3496`. |
| `app/ponto/motor_calculo_v2.py:1800` | O bloqueio de dia sem previsto zera HE, HE100 feriado e os splits noturnos quando o par cai nessa guarda. O mensal chama esse bloqueio em `:3016`. |
| `app/ponto/motor_calculo_v2.py:3166` | Com prorrogação noturna, mais de um par e janela unida, o mensal escreve novamente o noturno e chama de novo o escritor da dobra em `:3169`, por par, sob guarda do valor já gravado. O ramo alternativo reaplica o split de HE em `:3171`. |
| `app/ponto/motor_calculo_v2.py:2173` | O escritor de HE comum da jornada, chamado em `:3178`, grava total, HE50, HE100 e o indicador de HE100. O split de HE noturna sai de `:1259`. |
| `app/ponto/motor_calculo_v2.py:2192` | O helper da dobra é o mesmo nas duas chamadas. Usa os campos de HE como intermediários em `:2208`, chama o split e fixa total, HE100, HE100 feriado, HE100 noturna e indicador em `:2214`. |

**A lei escrita resolve a divergência da 19a2.** Texto corrigido: **na passagem `he_por_jornada`, recolher os minutos sem materializar a dobra por par e publicar as rubricas uma vez, no fechamento do grupo consolidado, sob o juízo positivo do dia.** O ponto da publicação fica no bloco de `:3152`, depois da união das janelas e antes do saldo de banco em `:3182`. A dobra usa a rotina existente, com os pares consolidados, sem usar as colunas finais como área de cálculo. A guarda nova em `:3168` sozinha ainda deixa a chamada de `:3507` e a chamada de `:3169`. O selo atual cobra juízo positivo em cada chamada. O aval novo também cobra **uma chamada efetiva de materialização**. `x_aval.txt:1` · `LEIS.md:65` · `LEIS.md:115` · `LEIS.md:120` · `app/ponto/motor_calculo_v2.py:835` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3507` · `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:367`

Na lavra da folga-feriado, o caminho elegível com C9 lê as rubricas do par. O helper compartilhado ainda deriva a dobra para folgas **sem** C9 nos caminhos que alcançam esse ramo. Mensal e `DiaPago` consomem esse helper. Isso localiza a derivação residual, sem evidência de dois pagamentos na passagem elegível. `app/ponto/calculador/regras.py:424` · `app/ponto/services/dia_pago.py:139` · `app/ponto/services/dia_pago.py:154` · `app/ponto/services/dia_pago.py:284` · `app/ponto/services/fechamento.py:1497`

**R8 procede e a letra alcança as duas pontas.** A candidata força `autorizado=False` para medir e só reaplica o sim depois. A saída provisória acusa em `:2094`. A entrada também recebe a janela provisória e pode acusar em `:2036`. Texto corrigido pelo aval: **a medição provisória das duas pontas não publica. O estado definitivo governa o alerta.** No caso R8, o sim espera **800/420/80/0** e nenhum alerta. Não e silêncio esperam alerta. A cobertura da entrada pelo diff final da 19a2 está [nao verificado]. `x_aval.txt:1` · `x_brief_19a2.md:21` · `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3393` · `app/ponto/motor_calculo_v2.py:3412` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:129`

### 4. Segunda aprovação

A base da obra chamava `save()`, que levantava `ValueError` ao reaprovar. A troca já está na **v6.8**: sob trava, o serviço passou a devolver o objeto aprovado sem salvar de novo. Na candidata, isso está em `fechamento.py:1923–1928`. A volta exata que introduziu a mudança, entre a v6.5 ainda com o contrato antigo e a v6.8, está [nao verificado]. `f07a83619/app/ponto/services/fechamento.py:1602` · `0ac3d393a/app/ponto/services/fechamento.py:1650` · `ba4dfa32f/app/ponto/services/fechamento.py:1688` · `app/ponto/models.py:500` · `app/ponto/services/fechamento.py:1923`

`test_porta_folha.py:58` exige a exceção na **segunda** aprovação. A view individual transforma o objeto devolvido em sucesso e trata `None` como recusa. Na candidata, `None` ocorre se a linha sumiu ou mudou de empresa. Os testes da volta 6 e do acervo cobram **primeira** aprovação bem-sucedida e preservação do dinheiro gravado. Lote e TXT chamam `aprovar_lote`, que tem contrato próprio. `app/folha/tests/test_porta_folha.py:58` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1921` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:342` · `app/ponto/tests/test_par_pelo_turno_acervo.py:627` · `app/ponto/views.py:1386` · `app/folha/views.py:264`

O aval responde diretamente: **sob a trava, a segunda aprovação volta a levantar `ValueError`, sem nova escrita nem carimbo.** Isso desfaz o sucesso silencioso da repetição. A releitura e o `save(update_fields=...)` da primeira aprovação têm cobertura própria contra a regravação de valores antigos. A 19b pede a volta do contrato. A 19a2 trata do motor e a 19c é só de testes. Pelos briefs, nenhuma das três contraria a volta. Os diffs finais estão [nao verificado]. `x_aval.txt:1` · `x_brief_19b.md:21` · `x_brief_19a2.md:5` · `x_brief_19c.md:7` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:342`

### 7. Condição de parada

**O bloqueio atual é de conferência do aval e da 19a2. Redesenho obrigatório está [nao verificado].** A comparação de vigência pode sair do fechamento para a juíza existente. A segunda materialização pode sair do cálculo por par e ficar no fechamento do grupo. Para a garantia transacional, o mensal já relê a foto de HE sob a trava do colaborador e refaz a apuração antes da escrita quando ela muda. O teste concorrente localizado disputa **publicação de holerite × fechamento**. A prova reproduzível de **mudança da decisão de HE entre apuração e lavra** está [nao verificado]. `app/escala/alimentacao.py:240` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/services/fechamento.py:1380` · `app/ponto/services/fechamento.py:1387` · `app/ponto/portas/he.py:219` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`

A comparação própria, a guarda da regravação e a janela provisória já aparecem em voltas anteriores. Isso prova **persistência no código**. O histórico também registra uma tentativa anterior encerrada por devoluções recorrentes de pausa/intra. Para a v6.18, a repetição da **mesma falha causal já diagnosticada** na volta integrada seguinte, ou uma cura que quebre outra invariante antes satisfeita, está [nao verificado]. O dado disponível sustenta devolver a divergência de escopo ao Ronald e aplicar a regra já escrita de uma materialização. `599f31bef/app/ponto/services/fechamento.py:329` · `7b1c25fb4/app/ponto/motor_calculo_v2.py:3172` · `ea7f08a32/app/ponto/motor_calculo_v2.py:3395` · `app/docs/PROMPTS.md:3728` · `x_triagem.md:17` · `x_aval.txt:1`

## 16/12 23:08 · sessao 508da40230a3 · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: preservar os motivos da recusa e fechar a corrida com férias | onde: app/ponto/portas/celula.py:1175

**BLOQUEIA**

1. **A ausência viva passou a esconder outros motivos.** Com cartas válidas, ausência e vínculo vencido, competência lavrada ou empresa diferente, a base informava esse impedimento. Com ausência e dia cedido sem plantão, a base acumulava os dois avisos. A j7 devolve só o aviso de ausência. Todo caminho que consultava ausência continua consultando. Data igual e cartas inválidas continuam saindo antes. `x_diff_j7.patch:40`, `app/ponto/portas/celula.py:1131`, `app/ponto/portas/celula.py:1163`, `app/ponto/portas/celula.py:1175`, `app/ponto/portas/celula.py:1201`
2. **A j7 amplia a janela de corrida com férias.** O atestado do DP usa a mesma trava dos donos. O agendamento de férias trava o período aquisitivo, e o espelho pula a trava do colaborador. Férias futuras podem confirmar entre a consulta nova e o ponto onde a base consultava. As trocas seguem sem reler a ausência. Execução concorrente em banco [nao verificado]. `app/ponto/views.py:2638`, `app/ponto/services/ausencia.py:442`, `app/ferias/views.py:315`, `app/ferias/services.py:498`, `app/ponto/services/ausencia.py:1574`, `app/ponto/services/cartorio.py:2415`, `x_diff_j7.patch:40`, `app/ponto/portas/celula.py:1211`

**J6 fechado na origem.** Por leitura, uma `suspensao` de 02 a 05/11 cobre os dias 03 e 04. Para A e B, isso alcança A cede, A assume, B cede e B assume. Os três estados vivos recusam antes da trilha e do `igual`, sem escrita. Rejeitada fica fora da consulta. `app/ponto/models.py:675`, `app/ponto/turnos.py:2972`, `app/ponto/services/ausencia.py:1030`, `app/ponto/portas/celula.py:993`, `app/ponto/portas/celula.py:1174`

**Mutantes.** O recorte registra seis falhas no RED da j7, J5.1–3 nos testes de porta pública, DNA/reedição e upload, e M1–M9 nos testes das regras indicadas. M10 atinge os testes de trilha, com duas falhas e um erro. A asserção exata de cada morte, o traceback de M10 e o vínculo da execução ao hash completo ficam [nao verificado]. `x_red.txt:1`, `x_red.txt:2`, `x_red.txt:8`, `x_red.txt:10`, `x_red.txt:14`, `app/ponto/tests/test_carta_permuta.py:42`

**FILA**

1. O selo de ordem diz cobrir as guardas, mas só intercepta `_barreiras_da_permuta`. Passaria com a nova consulta antes das travas. `app/ponto/tests/test_o10d_permuta_reciproca.py:516`, `app/ponto/tests/test_o10d_permuta_reciproca.py:539`
2. Rollback externo pode deixar o upload da carta. Chamador em produção [nao verificado]. `app/ponto/portas/carta_permuta.py:24`
3. Regeneração sem cobrança viva pode gravar sobre célula editada após ler `origem='gerada'`. Ocorrência [nao verificado]. `app/ponto/portas/celula.py:267`, `app/ponto/portas/celula.py:346`
4. P1 cobre o callback da troca. A edição avulsa segue sem esse selo. `app/colaboradores/tests/test_feriado_matriz_p1.py:205`, `app/ponto/portas/celula.py:770`
5. O BACKLOG ainda diz `d1=d2 aceito` e omite a tela como fatia 2. `app/docs/BACKLOG.md:2780`, `x_aval_v2.txt:2`, `x_aval_v2.txt:4`

A conferência foi estática. Duas janelas de leitura excederam o limite pedido. [nao verificado]

## 16/12 23:05 · sessao a05fdb8ae319 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: atualizar a documentação do gate | onde: app/docs/JUIZES.md:118

**BLOQUEIA — 0**

- O bloqueio da c1 fechou. Antes da recusa e antes do veredito, os testes exigem pai vivo, guarda ativa pelo juiz e exatamente uma recusa do próprio pai na trilha. O mutante libera o gate sem gravar essa trilha. Os dois testes falharam na nova asserção, com a mensagem dela. `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:69`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:199`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:216`, `x_relatorio_c3.md:13`, `x_red.txt:8`, `x_red.txt:10`
- A candidata passou 41 testes e a volta inteira passou 20.296, segundo o anexo. A docstring descreve a retenção inicial e os dois desfechos. `x_red.txt:2`, `x_red.txt:17`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:12`

**FILA — 2**

1. `JUIZES.md` ainda cita o contador removido. A abertura da docstring também pode nomear a função que o gate chama diretamente, `perguntas_que_seguram_csf`. `app/docs/JUIZES.md:118`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:3`, `app/chamados/models.py:741`
2. O censo marcou **2 → 0** órfãos sem dono, restaurando as duas definições em memória para medir o antes. O selo completo ainda reprovaria pelos dois falsos escritores de `_vivas_entre`, ante a base de zero. `bin/esmeril_chamado_censo.py:191`, `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/tests/test_esmeril_chamado_censo.sh:50`, `app/chamados/models.py:383`, `app/chamados/models.py:398`

Hash da cópia, execução de M1/M2 e texto literal da troca no relato c1 [nao verificado].

## 16/12 23:04 · sessao 0aabf8d41318 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: identificar a marca vigente que vincula o aceite RED-CERTO ao SHA e à volta, ou autorizar esse vínculo na marca V6 da sessão | onde: app/docs/PROMPTS.md:3225

**Decisão 6.** O formato obrigatório do aceite registra obra, teste e resultado. Duas voltas da mesma obra que exercitem o mesmo teste podem produzir a mesma linha de aceite. O exemplo arquivado que cita um commit o faz em texto livre e com SHA abreviado. A marca V6 que a colheita valida identifica obra, caminho e minuto do recibo. Falta uma publicação da sessão que permita ao juiz distinguir o aceite da volta atual de um aceite anterior. (`app/docs/PROMPTS.md:3224–3225`, `app/docs/RELATO-ARQUIVO.md:57278`, `bin/rc_sem_colher.py:190–198`, `bin/colher_rc.py:94–107`)

**O vínculo do término cabe no escopo.** O titular envia `PID <n>` e depois `RC <n>`, com término por sinal representado por `128 + sinal`. O leitor destacado já sobrevive ao `--uma-vez` e hoje descarta esse RC. Esse leitor pode registrar o fim e a identidade do recibo pela trilha existente. O registro comprova o término para o relógio compartilhado pela ACORDA, pela colheita e pela espera. O aceite do motivo do RED e dos mutantes é um ato da sessão. (`bin/codex_admissao.py:135–136`, `bin/codex_admissao.py:303–308`, `bin/acorda.py:195–212`, `bin/acorda.py:232–245`, `bin/colher_rc.py:104–113`, `bin/disjuntor.py:3929–3932`, `app/docs/PROMPTS.md:3225`)

Parei antes de editar conforme a regra de escopo. A atualização de `colher_rc.py` ficou pendente da validação compartilhada da leitura de triagem. A porta já publica o candidato e a marca V6 sob `lanca.lock`. Cura, REDs, mutantes, suíte, disparo real em mão única e medição posterior [nao verificado]. (`bin/colher_rc.py:137–168`)

## 16/12 23:03 · sessao 178ad3766d8e · TESTE-RETRATADA-INTERMITENTE · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir a dupla Django na ordem fuso → retratada, com `--parallel 1` | onde: app/core/tests/test_contract_fuso_uma_fonte.py:75

Alterei apenas o teste de fuso. Ele importa o módulo compartilhado antes da troca de fuso, carrega uma instância isolada sob `Pacific/Kiritimati` e confere que `Marcacoes` continua sendo a mesma classe no módulo compartilhado. [app/core/tests/test_contract_fuso_uma_fonte.py:75](/home/ronald/wt-codex-teste-retratada-intermitente-230001/app/core/tests/test_contract_fuso_uma_fonte.py:75) [nao verificado]

Na sonda sem banco, fuso → retratada perdeu `('E', '22:00')` na base para avulso, lote e rescisão. A candidata passou nos três subcasos. A comparação de fuso ainda falhou com `America/Sao_Paulo` fixo. Execução da dupla pelo runner Django [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:235`, `app/core/tests/test_contract_fuso_uma_fonte.py:85`

A outra chamada direta a `reload` encontrada fica em `bin/backlog_estado.py:61`. O teste a executa em subprocesso. `bin/tests/test_hook_stop_borda.sh:175`

O mutante repõe `reload(mod)`. A comparação de fuso passa e a asserção de identidade falha na sonda. `app/core/tests/test_contract_fuso_uma_fonte.py:85`, `app/core/tests/test_contract_fuso_uma_fonte.py:87`

```diff
--- a/app/core/tests/test_contract_fuso_uma_fonte.py
+++ b/app/core/tests/test_contract_fuso_uma_fonte.py
@@ -79,9 +79,7 @@
 
         marcacoes_antes = mod.Marcacoes
         with override_settings(TIME_ZONE='Pacific/Kiritimati'):
-            spec = importlib.util.spec_from_file_location('relatorios._pdf_espelho_teste_fuso', mod.__file__)
-            isolado = importlib.util.module_from_spec(spec)
-            spec.loader.exec_module(isolado)
+            isolado = importlib.reload(mod)
             self.assertEqual(str(isolado.BRT_TZ), 'Pacific/Kiritimati',
                              'a constante nao acompanhou o settings')
         self.assertIs(mod.Marcacoes, marcacoes_antes, 'o teste trocou a classe no modulo compartilhado') [nao verificado]
```

## 16/12 23:00 · sessao 8320c2c8f983 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter o `lanca.sh` produtor e o `r.rc` raspado da mesma execução | onde: bin/codex_pergunta.sh:98

**A decisão 3 bloqueia a fatia 1.** A trilha grava o par gatilho/lançador, a geração, o SHA do plano e o PID do Bash lançado. O produtor de `logs/<OBRA>/<etapa>/r.rc` é o `lanca.sh` da sessão. Nos selos da cópia, o recibo simulado tem apenas o código de retorno, com ou sem hora. Com esses campos, um zero recém-gravado no mesmo caminho pode vir tanto da execução registrada quanto de outra execução. O campo que distingue os dois casos no recibo real está [nao verificado]. (`bin/acorda.py:109–113`, `bin/acorda.py:195–212`, `bin/acorda.py:238–245`, `bin/codex_pergunta.sh:95–100`, `bin/tests/test_acorda.sh:97–100`, `bin/tests/test_colher_rc.sh:315–329`)

**A mesma lacuna alcança a decisão 7.** O `.id` vincula o laudo à chamada do verificador. O vínculo entre essa chamada e o `r.rc` que abriria a leitura segue [nao verificado]. `colher_rc.py` já publica o plano separado e a marca V6 sob a trava, após consultar o juiz compartilhado. A evidência que falta fica no produtor do recibo. (`bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1603–1611`, `bin/colher_rc.py:94–113`, `bin/colher_rc.py:155–168`)

Parei antes de editar, conforme a regra de escopo. Para retomar, falta uma amostra raspada do produtor e do recibo da mesma execução que mostre qual dado existente identifica o lançamento. Com essa prova, a regra dos 180 s pode ser aplicada no predicado que já é consultado pela ACORDA, pela colheita e pela espera. (`x_2_texto_corrigido.md:8`, `bin/rc_sem_colher.py:399–410`, `bin/acorda.py:232–235`, `bin/colher_rc.py:104–125`, `bin/disjuntor.py:3919–3932`)

Cura, REDs, mutantes, suíte, lançamento real em mão única e medição depois [nao verificado]. [nao verificado]

## 16/12 22:58 · sessao 1781f055ef63 · TESTE-RETRATADA-INTERMITENTE · leitura · origem=Code

RESUMO: o teste de fuso recria `Marcacoes` e o extrator do teste fica com a classe antiga | proximo: isolar a carga do teste de fuso | onde: app/core/tests/test_contract_fuso_uma_fonte.py:88

**Onde some.** `_coletar_dados_espelho` usa `dia['batidas']` no avulso e no lote. Na rescisão, usa marcações cruas e copia a condição de órfã por PK. `_build_story` desenha as marcas vivas com a classe `Marcacoes` vigente. O teste importou essa classe antes dos dois `reload`s e seu `isinstance` rejeita o objeto novo, mesmo quando ele contém `('E', '22:00')`. A sonda em memória reproduziu esse `[]`. `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:569`, `app/relatorios/pdf_espelho.py:595`, `app/ponto/tests/test_retratada_um_jeito.py:24`, `app/ponto/tests/test_retratada_um_jeito.py:111`, `app/core/tests/test_contract_fuso_uma_fonte.py:88`

**Por que alterna.** A falha aparece quando o teste de fuso roda depois da importação do teste de retratada e antes dele no mesmo processo. A distribuição dos workers nas rodadas anexadas é [nao verificado]. Esse mecanismo independe de relógio, memo, ordem de query, PK reaproveitada e mapas de vínculo ou célula. O mensal, o espelho e o calendário conferem a retratada das 02h. A cobrança positiva das 22h só ocorre nos três subcasos por origem. `app/core/runner_quarentena.py:52`, `app/core/tests/test_contract_fuso_uma_fonte.py:88`, `app/ponto/tests/test_retratada_um_jeito.py:226`

**Entrada de obra.** Por esse mecanismo, o PDF de espelho ou rescisão preserva a entrada que o renderizador recebeu. O falso vermelho afeta três subcasos da suíte. Impacto real em produção [nao verificado]. A cura cabe no teste de fuso, com a biblioteca padrão. `app/relatorios/pdf_espelho.py:595`, `app/relatorios/pdf_espelho.py:754`, `app/relatorios/pdf_espelho.py:769`, `app/ponto/tests/test_retratada_um_jeito.py:235`, `app/core/tests/test_contract_fuso_uma_fonte.py:86`

**CENSO FECHADO — identidade de `Marcacoes`**

- **Leitores:** construtor do PDF `app/relatorios/pdf_espelho.py:595` e extrator do teste `app/ponto/tests/test_retratada_um_jeito.py:111`.
- **Escritores:** definição da classe `app/relatorios/pdf_espelho.py:116`, referência capturada `app/ponto/tests/test_retratada_um_jeito.py:24`, recargas da classe `app/core/tests/test_contract_fuso_uma_fonte.py:88` e `app/core/tests/test_contract_fuso_uma_fonte.py:94`.

**DECISÕES / ARQUIVOS.** Carregar uma instância isolada de `pdf_espelho` sob o fuso alternativo e conferir a identidade da classe no módulo compartilhado antes e depois. A alteração proposta fica em `app/core/tests/test_contract_fuso_uma_fonte.py:75`.

**RED / mutante.** Rodar `test_MORDE_o_espelho_acompanha_o_settings` seguido de `test_saida_02h_retratada_aparece_na_vespera_inclusive_na_borda`, com `--parallel 1`. O RED deve cair nas três origens. O mutante que repõe `reload(mod)` deve derrubar também a asserção de identidade. Execução Django [nao verificado]. `app/core/tests/test_contract_fuso_uma_fonte.py:76`, `app/ponto/tests/test_retratada_um_jeito.py:238`

## 16/12 22:54 · sessao 4d49dabc9422 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir os dois falsos verdes e repetir os selos | onde: bin/esmeril_chamado_censo.py:101

**BLOQUEIA**

1. Os três censos ignoram uma chamada real no argumento padrão de um `def` homônimo. Em memória, `def com_dia_sem_celula(self, c=com_dia_sem_celula()): ...` deixou o dono sem vermelho nominal. O mesmo ocorreu com `pausas_de_celulas` em célula e turno. `bin/esmeril_chamado_censo.py:219`, `bin/esmeril_celula_censo.py:174`, `bin/esmeril_turno_censo.py:272`
2. `_vivas_entre` ainda deixa passar escrita. Redefini o método sob `if True` na própria classe, com `update(**{"status_local": novo})`. O censo completo deu `rc=0`, **0 escritas vermelhas e 2 exceções**, ambas do corpo antigo. O mesmo `update` no corpo original revoga a exceção. `bin/esmeril_chamado_censo.py:101`, `bin/esmeril_chamado_censo.py:143`, `app/chamados/models.py:376`

**FILA**

- Na base da célula, falta a menção do selo de chamado a `com_dia_sem_celula`. Turno bate fora do **0 → 2 SEM DONO** previsto. Chamado bate integralmente. O leitor de `FAMILIA` rodou com **5/7**. `bin/esmeril_celula_censo_de_hoje.txt:31`, `bin/tests/test_esmeril_chamado_censo.sh:221`, `bin/esmeril_turno_censo_de_hoje.txt:6`, `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/esmeril_familias.py:38`

Os plantios simples de remoção, chamada e redefinição sob `if`, `try` ou decorador deram vermelho nominal nos três censos. Os donos atuais existem nos sítios declarados, com motivos sustentados pelo código e pelos testes da cópia. As duas portas antigas saíram, exceção sem escrita deu vermelho e o desligamento já usa `.fechar()`. `bin/esmeril_celula_censo.py:180`, `bin/esmeril_turno_censo.py:280`, `bin/esmeril_chamado_censo.py:159`, `bin/esmeril_chamado_censo.py:225`, `bin/esmeril_chamado_censo.py:290`, `app/chamados/models.py:861`, `app/chamados/models.py:3624`, `app/colaboradores/services/desligamento.py:205`

Reexecução dos selos completos, confirmação do hash e comportamento em produção [nao verificado].

## 16/12 22:53 · sessao f79a54dbbfb5 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver a catraca do juiz batida e o verificador compartilhado de praça, depois certificar no Code e no opus | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/contrato_feriado.py:66

**Decisão 1 · L-086.** A guarda em `3168` consultava o valor já gravado. Agora consulta `_feriado_dobra_no_dia(dia)` para o dia do grupo. A primeira gravação consulta o mesmo juiz em `3506`. Os nove RED existentes passaram na execução local e voltaram a falhar com o mutante. A comparação em memória de dois pares fictícios no mesmo feriado manteve os minutos, tanto no ciclo com dobra quanto no ciclo simples. Gabarito completo do anexo [nao verificado]. A rubrica é lida pelo fechamento, pelo `DiaPago` e pelo calculador de período. [Regravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168) · [Primeira gravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3506) · [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385) · [Fechamento](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:1486) · [DiaPago](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/dia_pago.py:230) · [Calculador](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/calculador/periodo.py:795)

**Decisão 2 · R8.** `2001` e `2041` recebem a opção de publicar. `2036` e `2094` usam a opção só na emissão. `3394` documenta a distinção e `3395` a `3398` passam a decisão às duas pontas. Com `sim`, o recorte só mede a base e o alerta fica ausente. Com `não` ou silêncio, o recorte é aplicado e sai um alerta de 80 minutos. O RED conferiu **800 trabalhados, 420 noturnos, 80 HE50 no sim, 0 HE50 no não e no silêncio, e 0 HE100 em todos**. Os controles com `he_por_jornada=False` deram a mesma resposta na candidata e na `main`, inclusive no alerta. O fechamento agrega a lista publicada, que também é lida pelo espelho e por Cadastro x Realidade. [Entrada](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2001) · [Saída](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2094) · [Medição](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3393) · [RED](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_ramo2b_turno_que_cruza.py:172) · [Fechamento](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:127) · [Espelho](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/espelho.py:752) · [Cadastro x Realidade](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/cxr_na_lista.py:79) [nao verificado]

**Decisão 3 · Selos.**

- **O93.** Antes cobrava `saida` ou `None` como fim anterior. Agora cobra a saída julgada, com a saída do par como alternativa e `None` para o aberto. O selo passou na execução local. [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_o93_dia_da_jornada.py:109) · [Motor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2959) [nao verificado]
- **Juiz batida.** A cobrança segue em **13** auxiliares privados com `dia` ou `jornada` no nome. O censo mede **14** porque inclui `_apurar_he_por_jornada`, que distribui HE pelos pares do dia recebido. Atualizar o número exigiria subir a catraca. [Censo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_contract_juiz_batida.py:145) · [Catraca](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_contract_juiz_batida.py:355) · [Auxiliar](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2173)
- **Feriado com praça.** A cobrança segue em **zero** chamadas ao juiz sem lugar. O verificador compartilhado reconhece `self.eh_feriado`, mas acusa `motor.eh_feriado` no fechamento, onde `elegivel` identifica um `MotorBase` e a montagem injeta os feriados do colaborador. A correção do verificador compartilhado pede `app/core/contrato_feriado.py`, fora dos arquivos de escrita. [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/core/tests/test_contract_feriado_com_praca.py:40) · [Verificador](/home/ronald/wt-codex-par-pelo-turno-224101/app/core/contrato_feriado.py:66) · [Tipo do motor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:472) · [Leitor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:616) · [Injeção](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:1185)

**Invariantes e verificação.** O diff reutiliza o juiz e o dia já resolvido. As mudanças do R8 controlam a emissão e preservam a medição da pausa, o cadastro que decide seu desconto e a indenização. A atribuição de `PeriodoCalculo.c9` segue no mesmo sítio. A comparação local usou a cópia e dados fictícios. Foram **46 de 48 testes** com adaptadores mínimos de Django em memória, com as duas falhas acima. Suíte Django, sombra integral do gabarito e certificação por Code e opus [nao verificado]. [Dia do grupo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3150) · [Cadastro da pausa](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:992) · [Medição da pausa](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3439) · [C9](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3385) [nao verificado]

**Mutante 1 · Restaura a guarda pelo valor gravado.** [L-086](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3166,5 +3166,5 @@
                         for p in pares:
                             self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if self._feriado_dobra_no_dia(dia):
+                            if p.minutos_extra_100_feriado:
                                 self._escrever_dobra_do_dia([p], janelas=janelas)
                             elif p.minutos_extra:
```

**Mutante 2 · Restaura a emissão durante a medição da base.** Só o cenário elegível com `sim` voltou a falhar, pelo alerta de 80 minutos. [R8](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_ramo2b_turno_que_cruza.py:207)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3394,7 +3394,7 @@
             # Com o sim, o recorte mede a base. Sem o sim, ele também é a janela aplicada. [nao verificado]
             e, _min_fora_janela = self._entrada_efetiva(
-                periodo.entrada, periodo.saida, _j=padrao, publicar_alerta=not autorizado)
+                periodo.entrada, periodo.saida, _j=padrao)
             s, _min_fora_saida, _s_he = self._saida_efetiva(
-                periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True, publicar_alerta=not autorizado)
+                periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True)
             marco_da_ponta = _s_he
             if (periodo.c9 is not None and _s_he == periodo.saida
```

## 16/12 22:52 · sessao 52b8fea53526 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: incluir o arquivo da volta 6 no escopo da extração | onde: app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36

**153 testes em memória passaram.** A única asserção editada foi a de tipo de data no C5b. Os gabaritos de número e veredito foram preservados. `app/ponto/tests/test_cadastro_futuro_c5b.py:228`

1. **Dublês do cartório.** O66 e NB passaram a responder `entregas_travadas`. Adiamento, C13, OS6 e E4b receberam o sentinela e a consulta de ordem da entrega. E4b lê da fonte a versão aplicável ao dia e alimenta os casos sem vínculo elegível para HE por jornada. A tela usa essa mesma fixture. `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:158` · `app/ponto/tests/test_cartorio_adiamento.py:33` · `app/ponto/tests/test_cartorio_c13_sem_banco.py:35` · `app/ponto/tests/test_os6_turno_aberto_saida.py:469` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1253` · `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:24`
2. **C7.** A extração AST agora carrega a declaração anotada e as constantes de que `versao_para` depende. O teste e o cartório leem os valores da mesma fonte. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:56` · `app/ponto/services/cartorio.py:162` · `app/ponto/services/cartorio.py:288`
3. **Empresa e elegibilidade.** C15 usa uma empresa fictícia na trava em memória do retrato. Feriado e a testemunha compartilhada por C2L e C2U entregam elegibilidade vazia para os casos legados e `motivo=None` para os itens classificados como `entra`. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:54` · `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:354` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:26` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:9` · `app/ponto/tests/test_ramo2b_c2u_export.py:11` · `app/folha/porta_export.py:577`
4. **Fixture congelada.** A análise AST do selo ainda aponta um empréstimo. A extração precisa do arquivo que define o `setUp`, fora da lista autorizada. A volta 9 também toma esse setup. `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:115` · `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:30`
5. **Atos sucessivos.** Furo parcial e queda do veto passaram a `TransactionTestCase` com relógio fixo para que os registros de trava terminem no commit de cada ato. As cobranças esperadas continuam nas asserções originais. `app/ponto/tests/test_furo_parcial_sem_cobranca.py:35` · `app/ponto/tests/test_furo_parcial_sem_cobranca.py:122` · `app/ponto/tests/test_veto_que_cai_rejulga.py:26` · `app/ponto/tests/test_veto_que_cai_rejulga.py:146` · `app/chamados/services/trava_do_colaborador.py:58`
6. **C5b.** A asserção distingue dia civil de instante sem exigir identidade exata com a classe que o freeze substitui. Ela verifica o valor encaminhado pelo sinal de feriado. `app/ponto/tests/test_cadastro_futuro_c5b.py:228` · `app/core/signals.py:22`

A execução integral de porta do export, feriado, C2L, C2U, 7a, furo parcial e queda do veto fica **[nao verificado]**. A execução local usou os testes em memória e a extração da asserção pura do veto. A certificação cabe ao Code e ao Opus. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:8` · `app/ponto/tests/test_veto_que_cai_rejulga.py:135`

### RED do veto

A asserção extraída passou na candidata e falhou no mutante porque a impressão com veto ficou igual à impressão sem veto. `app/ponto/tests/test_veto_que_cai_rejulga.py:139` · `app/ponto/services/cartorio.py:533`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -530,8 +530,6 @@
         ','.join('%s:%s' % (c.pk, c.status_local) for c in chamados),
         str((dna or {}).get('dna_versao')) + str((dna or {}).get('marcos')),
     ]
-    if veto:
-        partes.append('veto:%s' % veto)
     # VIGIA-DE-HORA (18/09): o dia CORRENTE julgado ate o teto guarda quantos marcos ja venceram -- o relogio e insumo.
     # Sem isto o marco que vence as 13:30 nao mudava nada, a celula carimbada as 07:35 era pulada e o furo da tarde so
     # aparecia no cartorio de amanha. Dia passado (teto=None) guarda a impressao de sempre.
```

### RED da trava da entrega

O teste do lote passou na candidata e falhou no mutante porque a releitura encontrou zero chamadas à trava da empresa, quando exigia uma. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1280`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1108,8 +1108,6 @@
             # lavra ordinária pode prosseguir, sem tocar a ata sem par.
             if ato_unitario is not None and ato_unitario.ordem_inversa:
                 transacoes.enter_context(_tx_fecho.atomic())
-            else:
-                _travar_entrega()
             if ato_unitario is not None:
                 ato_unitario.em_transacao = True
             from chamados.services.trava_do_colaborador import colaboradores_travados
```

## 16/12 22:51 · sessao ef4ed3ae17f3 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: a ordem das travas barra G01, G03 e RED7 | proximo: corrigir as fixtures e medir o SQL incremental | onde: app/ponto/services/fechamento.py:1366 · app/ponto/services/dia_pago.py:172

### Onde a lavra para

| Caso | Caminho e decisão |
|---|---|
| **ESC_03** | `fechar` materializa e julga em lote, depois chama o mensal. O lote da fixture usa `reler_lote=False`; a fábrica ainda pode abrir disputa e registrar **Colaborador** antes de **Empresa**. O ramo compatível é `ordem_travas`. Primeiro registro e veto efetivo **[nao verificado]**. A sonda é `retornar_barrados=True` e a fila de sentinelas entre as duas chamadas. Confirmado esse ramo, curar a **fixture** com uma fronteira real entre os atos e preservar **480/660/0**. `app/ponto/tests/test_inventario_escala.py:159` · `app/folha/tests/_celulas.py:26` · `app/ponto/services/cartorio.py:1024` · `app/ponto/services/cartorio.py:1199` · `app/chamados/services/disputa_emissao.py:540` · `app/ponto/services/fechamento.py:1366` · `app/ponto/tests/test_inventario_escala.py:244` |
| **G01 e G03** | A matrícula automática trava o colaborador anterior ao criar o próximo. O `TestCase` retém essas travas e o mock executa o mensal antes do commit. A fatia 12x36 chega a `ordem_travas` por faltar **Empresa antes de Colaborador**. Ambos falham no controle, antes de `_trocar`. Curar a **fixture** com commits reais entre cadastro, controle e troca. Preservar o furo previsto do cedente, a folga trabalhada do controle e o adicional noturno do substituto. `app/ponto/tests/test_o10b_editar_dia_troca.py:69` · `app/ponto/tests/test_o10b_editar_dia_troca.py:87` · `app/colaboradores/models.py:427` · `app/chamados/services/trava_do_colaborador.py:58` · `app/ponto/tests/test_o10b_editar_dia_troca.py:119` · `app/ponto/services/fechamento.py:2562` · `app/ponto/services/fechamento.py:1366` · `app/ponto/tests/test_o10b_editar_dia_troca.py:146` · `app/ponto/tests/test_o10b_editar_dia_troca.py:170` |
| **RED7** | O cadastro em série também deixa **Colaborador** travado pela matrícula automática. A chamada avulsa de `lavrar` encontra a fatia 12x36 elegível, recusa a ordem e devolve `0` antes do `bulk_create`. O teste descarta esse retorno. Curar a **fixture** com matrículas explícitas ou transações separadas e exigir retorno positivo, **1.041 min e 0 HE**. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:184` · `app/colaboradores/models.py:427` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:291` · `app/ponto/services/dia_pago.py:164` · `app/ponto/services/dia_pago.py:417` |

A recusa é da passagem de **HE por jornada v6**, vigente a partir de 11/2026 na candidata. O diff exato com a **main** **[nao verificado]**. A sonda é comparar os escritores no SHA-base e repetir com a mesma fronteira transacional. O teste identifica **col1010 em 05/11** como origem da geometria do RED7. Colaborador real exposto ao veto de ordem **[nao verificado]**. A sonda é cruzar fatia elegível, competência aberta e a sequência de travas do ato real. `app/ponto/services/cartorio.py:162` · `app/ponto/services/fechamento.py:1350` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113`

### C8 e a rodada serial

- **C8.** O anexo registra **+1** nos quatro cenários. O `SELECT … FOR NO KEY UPDATE` de Empresa sai de `app/folha/export.py:628`, mas sua atribuição ao delta **[nao verificado]**. Os chamados do setup já disparam o cartório antes da captura. Outra fonte é a releitura de vínculos e células para julgar elegibilidade. Compare SQL normalizado com pilha e sentinelas nos quatro cenários. Se for releitura, reaproveite o cadastro e a célula relida sob trava. Se for o lock, preserve a aquisição de Empresa antes de Colaborador e teste se ela cabe numa leitura que já ocorre nessa fronteira. **Sem subir o teto nesta volta.** `x_serial.txt:554` · `x_serial.txt:573` · `x_serial.txt:592` · `x_serial.txt:611` · `app/chamados/signals.py:230` · `app/ponto/services/cartorio.py:1094` · `app/ponto/services/cartorio.py:1120` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1367` · `PLANO_PISCADA.md:10`
- **Ordem, freeze e paralelo.** A fuga identificável é `ParPeloTurnoVolta6Test.setUp(self)`, que inicia o freeze da classe emprestada sem o `tearDown` correspondente. O vínculo com as falhas da REGEN ou do Chromium **[nao verificado]**. A sonda é rodar isolado, depois imediatamente após `EmissaoVolta9Test` no mesmo processo e, por fim, no paralelo com traceback interno. O verde serial preserva `dry = projeção = gravado`. O smoke pulado segue sem veredito. O O66 já expõe em série o `ImportError` do dublê. `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4` · `app/ponto/tests/test_regen_previsto_exato_orm.py:85` · `app/core/tests/smoke_processo.py:54` · `app/ponto/services/cartorio.py:1319` · `app/chamados/tests/test_o66_classe_c_memoria.py:95`

### Brief da cura

**CENSO FECHADO**

leitores:
- `app/ponto/services/fechamento.py:1207`, `app/ponto/services/fechamento.py:1366`, `app/ponto/services/fechamento.py:1882`
- `app/ponto/services/dia_pago.py:172`, `app/ponto/services/cartorio.py:1325`, `app/escala/alimentacao.py:240`, `app/ponto/portas/regen_exportada.py:166`

escritores:
- `app/folha/export.py:628`, `app/chamados/models.py:3202`, `app/ponto/services/fechamento.py:1464`, `app/ponto/services/dia_pago.py:419`, `app/ponto/motor_calculo_v2.py:2094`

| DECISÕES | ARQUIVOS | RED, um mutante por cura |
|---|---|---|
| Separar os atos das fixtures e cobrar a lavra | `app/ponto/tests/test_inventario_escala.py:159` · `app/ponto/tests/test_o10b_editar_dia_troca.py:119` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:299` | Restaurar, respectivamente, o atomic compartilhado, o callback imediato e a matrícula automática no atomic. |
| Tratar C8 após identificar o SQL | `app/ponto/services/cartorio.py:1325` e `app/ponto/services/fechamento.py:2217` se for releitura. `app/folha/export.py:628` se for aquisição duplicada. | Reintroduzir a consulta identificada e fazer os quatro tetos morderem. `app/ponto/tests/test_selo_chokepoint_escrita.py:349` |
| Extrair setup sem freeze e completar os dublês do acervo | `app/folha/tests/test_porta_do_export.py:909` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36` · `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:156` | Reemprestar o `setUp` decorado. Para os dublês, retirar `entregas_travadas` e reproduzir o erro. |
| Corrigir em produção o alerta provisório do R8 | Na cópia do motor, coordenar `_saida_efetiva` e o cálculo da base em `app/ponto/motor_calculo_v2.py:2094` e `app/ponto/motor_calculo_v2.py:3393`. Se C8 for releitura, coordenar o trecho de elegibilidade de `fechamento.py:2217` pelo leitor já existente em `app/escala/alimentacao.py:240`. | Voltar a publicar o alerta durante a medição provisória. O **sim** deve dar **800/420/80/0** e nenhum alerta. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:137` |

## 16/12 22:51 · sessao 566a6a3541d6 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs ORM e encaminhar ao opus | onde: app/folha/causas.py:119

A candidata está nos dois arquivos pedidos, sobre a base `766c4704b09feae2a4c458d2b8c164f13765a803`. O diff passa em `git diff --check`. [app/folha/causas.py:39](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-224104/app/folha/causas.py:39) · [app/folha/tests/test_causas.py:715](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-224104/app/folha/tests/test_causas.py:715)

### Decisões

| Decisão | Resultado na candidata | Fonte e demais leitores |
|---|---|---|
| **1. P** | Conserva o juiz e a previsão positiva lavrada para incluir a parcial com `trabalha=False`. O intermitente `360/360` entra em P. A folga `0/210` fica fora. `app/folha/causas.py:39` | Juiz em `app/chamados/juizes.py:507`. Projeção em `app/escala/services/leitor_celula.py:549`, consumida pelo fechamento em `app/folha/export.py:329`. |
| **2. F** | Conta datas previstas fora de CADASTRO pela mesma leitura do Raio-X. A ponta sem par conta com as nominais acesas. O `n_missing` cobre atas agregadas sem lâmpadas. `app/folha/causas.py:130` | `app/ponto/services/lastro.py:120` · `app/relatorios/furos.py:46` · `app/relatorios/furos.py:231` |
| **3. O e C** | O conta uma vez por data com sobra. C abrange toda parcial `sem_periodo` dentro da janela elegível. A folga trabalhada com duas sobras contribui uma data para O e uma para C. `app/folha/causas.py:127` · `app/folha/causas.py:139` | `app/escala/services/leitor_celula.py:249` · `app/escala/services/leitor_celula.py:559` · `app/ponto/supra_juiz.py:433` |
| **4. Promoções** | Saem `furos_sem_sinais` e as duas promoções. Os casos retestados passam a `indeterminado`, com a precedência da régua e da fase lavrada. `app/folha/causas.py:141` | O fechamento grava a causa em `app/ponto/services/fechamento.py:1326`. A lista e o Retrato leem o JSON gravado em `app/ponto/services/fechamento_lista.py:126` e `app/folha/retrato_folha.py:1173`. |
| **5. Evidência** | `indeterminado` registra a ponta sem par lavrada, o subtotal de CADASTRO e, quando presente, o realizado da parcial com zero previsto. A frase de `0/210` sai também com F=0. `app/folha/causas.py:164` | A linha e o lote exibem a evidência em `app/templates/ponto/_fech_linha.html:31` e `app/templates/ponto/_fech_lote.html:8`. |
| **6. Legado** | Fora da janela elegível, o classificador usa o mesmo bloco legado. A folga isolada tem asserção do JSON inteiro. Minutos, valores, retenção e TXT seguem por suas entradas próprias. `app/folha/causas.py:28` · `app/folha/causas.py:58` · `app/folha/tests/test_causas.py:907` | `app/folha/export.py:551` · `app/folha/export.py:838` · `app/folha/export.py:1093` · `app/folha/export.py:1448`. O hash lê o JSON gravado em `app/ponto/portas/regen_exportada.py:56`. |

### Casos RED

Os testes de integração usam aprovação pelo DP, cartório e leitura da ata com relógio fixo. A execução dessas portas com ORM fica **[nao verificado]**. `app/folha/tests/test_causas.py:430` · `app/folha/tests/test_causas.py:484` · `app/folha/tests/test_causas.py:522` · `app/folha/tests/test_causas.py:535`

| Caso | P/F/O/C | Causa e evidência esperadas | Teste | [nao verificado]
|---|---|---|---|
| Intermitente `360/360` com outra parcial furada | `2/1/1/0` | `indeterminado` | `app/folha/tests/test_causas.py:835` |
| Parcial fechada, com previsto e realizado positivos | `1/0/0/0` | `sem_furo` | `app/folha/tests/test_causas.py:755` |
| Nominais acesas e saída sem par lavrada | `1/1/0/0` | `indeterminado`, com a ponta na evidência | `app/folha/tests/test_causas.py:736` |
| Parcial furada e folga `0/210` com duas sobras na mesma data | `1/1/1/0` | `indeterminado`, com `0/210` | `app/folha/tests/test_causas.py:886` |
| Parcial dispensada e duas datas com sobra | `1/0/2/0` | `orfa_isolada` | `app/folha/tests/test_causas.py:945` |
| A mesma janela, com folga `0/210` na terceira data com sobra | `1/0/3/0` | `indeterminado`, com `0/210` | `app/folha/tests/test_causas.py:950` |
| Parcial furada e folga trabalhada sem período | `1/1/1/1` | `indeterminado`, com CADASTRO | `app/folha/tests/test_causas.py:913` |
| Parcial dispensada e parcial com um marco vencido apagado | `2/1/0/0` | `indeterminado`. Com `FASE_INVERTIDA`, `escala_fase_deslocada` | `app/folha/tests/test_causas.py:715` |
| Folga `0/210` isolada | `0/0/1/0` na montagem | JSON legado completo com `sem_previsao_escala` | `app/folha/tests/test_causas.py:907` |

**Testes antigos que perdem a promoção.** Cada caso mantém a asserção de contagem e passa a exigir `indeterminado`. [nao verificado]

- Parcial, dia comum e CADASTRO com ou sem sobra em folga, recorte do marco apagado fora de CADASTRO, marcador de isenção com furo e dia previsto sem ata. `app/folha/tests/test_causas.py:135` · `app/folha/tests/test_causas.py:144` · `app/folha/tests/test_causas.py:149` · `app/folha/tests/test_causas.py:231`
- Furo e sobra junto de outro furo, sinais coexistentes e realizado sem hora identificada junto de dia comum furado. `app/folha/tests/test_causas.py:330` · `app/folha/tests/test_causas.py:351` · `app/folha/tests/test_causas.py:356`
- Parcial dispensada junto da furada, folga com e sem sobra, intermitente com e sem parcial no dia da sobra e entrada isolada em folga intermitente. `app/folha/tests/test_causas.py:715` · `app/folha/tests/test_causas.py:774` · `app/folha/tests/test_causas.py:816` · `app/folha/tests/test_causas.py:835` · `app/folha/tests/test_causas.py:860`
- Dia comum antes de receber batidas, realizado noturno junto de furo comum, vencimento no teto inclusivo e sobra lavrada junto de outro dia furado. `app/folha/tests/test_causas.py:955` · `app/folha/tests/test_causas.py:971` · `app/folha/tests/test_causas.py:1010` · `app/folha/tests/test_causas.py:1053`

**Execução local.** Passaram 5 testes de `app/folha/tests/test_causas_sem_previsao.py:33`, 42 testes sem ORM de `app/folha/tests/test_causas.py:50` com dependências de Django isoladas e 10 comparações de JSON em memória com lavra e leitor reais sobre insumos fictícios. Cada mutante abaixo quebrou a comparação correspondente. A base já acertava P no caso `0/210`. Nesse caso o RED é contra o mutante, que eleva P de 1 para 2. Os outros quatro casos divergiram da candidata também na base. A suíte ORM, a certificação e o efeito em produção ficam **[nao verificado]**. `app/folha/causas.py:39` · `app/folha/causas.py:119` · `app/folha/tests/test_causas.py:715`

### Mutantes contra a candidata

**1. P pela guarda de batida casada com realizado.** A folga `0/210` entra em P e o placar vira `2/1/1/0`. `app/folha/tests/test_causas.py:886`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -39,7 +39,7 @@
     uteis = [d for d in (grade.get('dias') or []) if d and d.get('tipo_dia') not in IGNORADOS]
     if any(d.get('tipo_dia') == 'ausencia' for d in uteis):
         from chamados.juizes import ausencia_parcial_cobra_o_resto
-        from ponto.supra_juiz import _dia_sem_trabalho_pelo_juiz
+        from ponto.supra_juiz import _celulas_com_hora, _dia_sem_trabalho_pelo_juiz
 
         # O leitor entrega uma linha por data. Grades sem data usam a posicao da linha.
         dias = {d.get('data') or i: d for i, d in enumerate(uteis)}
@@ -47,7 +47,10 @@
         # A previsao lavrada distingue convocacao de folga trabalhada.
         parciais_previstas = {
             data for data in parciais
-            if not _dia_sem_trabalho_pelo_juiz(dias[data]) or (dias[data].get('minutos_previstos') or 0) > 0
+            if not _dia_sem_trabalho_pelo_juiz(dias[data]) or (
+                _celulas_com_hora(dias[data].get('celulas'))
+                and (dias[data].get('minutos_realizados') or 0) > 0
+            )
         }
         if parciais_previstas:
             return _classificar_com_parcial(dias, parciais, parciais_previstas, regua)
```

**2. F só por `missing`.** A ponta lavrada cai de F e a janela devolve `sem_furo`. `app/folha/tests/test_causas.py:736`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -129,8 +129,7 @@
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: dias previstos com lastro de furo fora do CADASTRO, e o recorte das parciais com periodo.
     faltas = {data: faltas_na_ata(d) for data, d in dias.items() if data in previstos and data not in cadastro}
-    furos = {data for data, marcos in faltas.items()
-             if marcos or (not atas[data].get('lampadas') and (atas[data].get('n_missing') or 0) > 0)}
+    furos = {data for data in previstos - cadastro if _miss(dias[data])}
     furos_parciais = {data for data in furos & parciais_previstas if dias[data].get('periodo_parcial')}
     # A e AP: dias do vinculo sem celula ou ata, e o recorte previsto.
     sem_apuracao = {data for data in dias if not atas.get(data)}
```

**3. C restrito a P.** O CADASTRO da folga desaparece e C cai de 1 para 0. `app/folha/tests/test_causas.py:913`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -125,7 +125,7 @@
     # P: dias de trabalho e parciais elegiveis.
     previstos = {data for data, d in dias.items() if d.get('tipo_dia') == 'trabalho'} | parciais_previstas
     # C e CA: parciais sem periodo na janela inteira, e quantas tem marco nominal apagado.
-    cadastro = {data for data in parciais if dias[data].get('periodo_parcial') == 'sem_periodo'}
+    cadastro = {data for data in parciais_previstas if dias[data].get('periodo_parcial') == 'sem_periodo'}
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: dias previstos com lastro de furo fora do CADASTRO, e o recorte das parciais com periodo.
     faltas = {data: faltas_na_ata(d) for data, d in dias.items() if data in previstos and data not in cadastro}
```

**4. Aviso condicionado a furo sem sinais.** Desaparece a frase de `0/210` na janela com três datas com sobra e F=0. `app/folha/tests/test_causas.py:930`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -117,7 +117,7 @@
 
 
 def _classificar_com_parcial(dias, parciais, parciais_previstas, regua):
-    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO
+    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO, _celulas_com_hora
     from relatorios.furos import faltas_na_ata
 
     atas = {data: d[INSUMO_DIA_SEM_TRABALHO]['ata'] for data, d in dias.items()
@@ -174,8 +174,14 @@
                 if marco.get('marco') == 'batida_sem_par':
                     _, detalhe = FURO_PARCIAL_SEM_PAR[marco['tipo']]
                     evidencia += f' {detalhe}.'
+        ha_furo_sem_sinais = any(
+            not (_celulas_com_hora(dias[d].get('celulas')) or d in orfas
+                 or any(c and c.get('pendente') for c in dias[d].get('celulas') or [])
+                 or (dias[d].get('minutos_realizados') or 0) > 0)
+            for d in furos
+        )
         for data, dia in dias.items():
-            if data in parciais and data not in parciais_previstas:
+            if ha_furo_sem_sinais and data in parciais and data not in parciais_previstas:
                 realizados = dia.get('minutos_realizados') or 0
                 if (dia.get('minutos_previstos') or 0) == 0 and realizados > 0:
                     evidencia += f' dia com parcial aprovada, 0 minuto previsto e {realizados} minutos realizados.'
```

**5. Furo sem sinal promovido a `falta_real`.** A janela `2/1/0/0` troca a causa mesmo com o mesmo placar. `app/folha/tests/test_causas.py:715`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -117,7 +117,7 @@
 
 
 def _classificar_com_parcial(dias, parciais, parciais_previstas, regua):
-    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO
+    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO, _celulas_com_hora
     from relatorios.furos import faltas_na_ata
 
     atas = {data: d[INSUMO_DIA_SEM_TRABALHO]['ata'] for data, d in dias.items()
@@ -158,6 +158,13 @@
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
         causa = 'sem_furo'  # (vii)
+    elif not (orfas - previstos) and any(
+        not (_celulas_com_hora(dias[d].get('celulas')) or d in orfas
+             or any(c and c.get('pendente') for c in dias[d].get('celulas') or [])
+             or (dias[d].get('minutos_realizados') or 0) > 0)
+        for d in furos
+    ):
+        causa = 'falta_real'
     else:
         causa = 'indeterminado'  # (ix)
 
```

## 16/12 22:50 · sessao a34f59604e8a · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde 11 | proximo: Code e opus verificarem a candidata | onde: app/ponto/services/fechamento.py:388

Passaram 10 testes do repositório e uma sonda de escrita e carimbo, em execução isolada com relógio fixo e dublês em memória. Os três mutantes produziram as falhas esperadas. Suíte Django completa e integração com banco [nao verificado]. `app/escala/tests/test_contract_juiz_escala.py:230` · `app/folha/tests/test_e4_parte5_dinheiro.py:120` · `app/folha/tests/test_porta_folha.py:58` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:49` · `app/ponto/tests/test_ramo2_heranca_vao.py:569`

1. **Vigência.** O fechamento comparava o fim da geradora com o dia. Agora consulta `vinculo_do_dia` para a geometria da troca, cuja confirmação continua governando o crédito. O censo identifica as duas linhas que carregam candidatas para o juiz da batida. O espelho também chama a apuração por fatia. Nos dois casos fictícios, o par rendeu 240 minutos uma vez, na geradora quando ela ainda cobria o dia e no vínculo escolhido pela vigência quando a edição apontava para a geradora já vencida. `app/ponto/services/fechamento.py:254` · `app/ponto/services/fechamento.py:385` · `app/ponto/services/fechamento.py:536` · `app/escala/alimentacao.py:297` · `app/escala/tests/test_contract_juiz_escala.py:89` · `app/ponto/juiz_batida.py:250` · `app/ponto/services/espelho.py:1218` · `app/folha/tests/test_e4_parte5_dinheiro.py:180`
2. **Segunda aprovação.** O retorno silencioso virou `ValueError` após a releitura travada, antes de chamar o relógio e o `save()`. A view consome essa porta. O teste da main passou com ORM em memória. `app/ponto/services/fechamento.py:1915` · `app/ponto/models.py:501` · `app/ponto/views.py:1539` · `app/folha/tests/test_porta_folha.py:58`
3. **Leitura.** O selo confundia `leitura.update(refeitos)` com persistência. Agora examina o alvo da chamada nos ramos de leitura. A apuração usa esse dicionário como retorno, e o leitor individual consome o resultado. O `QuerySet.update` plantado em memória foi detectado. `app/ponto/services/fechamento.py:1396` · `app/ponto/services/fechamento.py:1877` · `app/ponto/services/fechamento.py:2476` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:56`
4. **Herança da virada.** Os dublês do espelho e do PDF passaram a fornecer a empresa fictícia e a resposta de elegibilidade, e as chamadas da virada passaram o mapa por `_turnos_na_virada`. Os quatro testes passaram com as expectativas anteriores. O PDF lê o espelho, e o motor consome o mapa. `app/ponto/tests/test_ramo2_heranca_vao.py:580` · `app/ponto/tests/test_ramo2_heranca_vao.py:878` · `app/ponto/services/espelho.py:1068` · `app/relatorios/pdf_espelho.py:241` · `app/ponto/motor_calculo_v2.py:2867`

### Mutante 1 · devolve a comparação ao fechamento

Os selos acusaram a decisão local. O teste da juíza recebeu `None` para a edição vencida, e o teste do dinheiro acusou a ausência da consulta à juíza para a troca. `app/escala/tests/test_contract_juiz_escala.py:245` · `app/escala/tests/test_contract_juiz_escala.py:290` · `app/folha/tests/test_e4_parte5_dinheiro.py:185` · `app/folha/tests/test_e4_parte5_dinheiro.py:211`

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -295,8 +295,6 @@
         if e is None:
             return None
         if e.data_fim is not None and e.data_fim < data:
-            if para_troca and getattr(cel, 'origem', None) == 'editada':
-                return vinculo_do_dia(colaborador_id, data, escalas)
             return None
         if e.data_inicio is not None and e.data_inicio > data:
             return None
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -383,10 +383,13 @@
                     celulas_dos_turnos.update(celulas_do_periodo([colab.pk], dia, dia))
                 candidatos = escalas_do_dia(colab.pk, dia, celulas=celulas_dos_turnos)
             dono = vinculo_do_dia(colab.pk, dia, candidatos, celulas=celulas_dos_turnos)
+            celula = celulas_dos_turnos.get((colab.pk, dia))
             vinculo_da_edicao = dono
-            if dono is None:
-                vinculo_da_edicao = vinculo_do_dia(
-                    colab.pk, dia, candidatos, celulas=celulas_dos_turnos, para_troca=True)
+            if dono is None and getattr(celula, 'origem', None) == 'editada' and any(
+                e.pk == celula.escala_geradora_id and e.data_fim is not None and e.data_fim < dia
+                for e in candidatos
+            ):
+                vinculo_da_edicao = vinculo_do_dia(colab.pk, dia, candidatos)
             donos_dos_turnos[dia] = dono, vinculo_da_edicao
         return donos_dos_turnos[dia]
 
```

### Mutante 2 · devolve sucesso silencioso na segunda aprovação

A asserção que exige `ValueError` falhou. `app/folha/tests/test_porta_folha.py:64`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1917,9 +1917,7 @@
         if atual is None or atual.colaborador.empresa_id != empresa_id:
             return None
         if atual.status == 'aprovado':
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. Reabra explicitamente antes de editar.'
-            )
+            return atual
         atual.status = 'aprovado'
         atual.aprovado_por = por
         atual.aprovado_em = timezone.now()
```

### Mutante 3 · isenta todo `update`

O selo devolveu uma lista vazia diante do `QuerySet.update` plantado, e a asserção falhou. `app/ponto/tests/test_e5_fechamento_como_leitura.py:56` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:71`

```diff
diff --git a/app/ponto/tests/test_e5_fechamento_como_leitura.py b/app/ponto/tests/test_e5_fechamento_como_leitura.py
--- a/app/ponto/tests/test_e5_fechamento_como_leitura.py
+++ b/app/ponto/tests/test_e5_fechamento_como_leitura.py
@@ -64,9 +64,7 @@
             )
             gravacoes = [
                 ast.get_source_segment(codigo, n) for n in chamadas
-                if n.func.attr in ('save', 'update', 'create')
-                and not (n.func.attr == 'update' and isinstance(n.func.value, ast.Name)
-                         and n.func.value.id == 'leitura')
+                if n.func.attr in ('save', 'create')
             ]
             self.assertEqual(esperado, gravacoes)
 
```

## 16/12 22:46 · sessao 84dcc9aba351 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado | CONTINUAR | proximo: volta com host, inteira pre-opus e opus final | onde: bin/suite_impacto_host.sh:18

**Censo dos três bloqueios.** Os três nasceram no r3. A main do diff fornecido não criava arquivo de prova e devolvia `1` em qualquer falha do `timeout`. O laço disparou pelo mesmo arquivo e pela subida de 1 para 3 bloqueios. `bin/suite_impacto_host.sh:14–20` na preimagem de `x_diff_total.patch`; `x_laudo_r2.md:1`, `x_laudo_r3.md:1`, `CLAUDE.md:212–219`.

1. **Prova preenchida ou apagada.** O `rg` dos 138 `test_*.sh` não achou selo que escreva, apague ou varra o `/tmp` compartilhado de forma a atingir a prova. O `ls /tmp` é texto de fixture, e o `chmod` atua em pasta própria. Vagas e censo podem propagar `124` pelo prazo interno de 1800 s, depois dos tetos externos de 300/420 s, ou propagar `137` se o filho receber SIGKILL. Ocorrência na bateria [nao verificado]. Os outros `124/137` encontrados são internos a fixtures. `bin/suite_impacto_host.sh:8–17,68–75`, `bin/tests/test_censo_antes_da_vaga.sh:43–111,130,1874`, `bin/tests/test_codex_n_vagas.sh:38–106,123`, `bin/tests/test_rm_com_guarda.sh:237–240`, `bin/tests/test_acorda.sh:417–424`, `bin/tests/test_colher_rc.sh:431–440`.
2. **Abertura falha.** O redirecionamento acontece antes de iniciar o selo. Se falhar, sai `1` sem selo executado. Produtor real [nao verificado]. `bin/suite_impacto_host.sh:18–32`.
3. **Limpeza falha ou é interrompida.** O `rm` pode falhar e preservar `0`, deixando o arquivo. A interrupção pode deixar sobra na rota direta. Na jaula, o `/tmp` é da montagem. Ocorrência real [nao verificado]. `bin/suite_impacto_host.sh:34–44,68–79`.

**Quem lê o RC.** Impacto e `suite.sh --volta` abortam e propagam ambos. O wrapper grava `VOLTA_VERMELHA` para `1` e `VOLTA_INFRA` para `71`, salvo Ruff vermelho, que vence. Ambos barram a inteira quando vêm do host. ACORDA só avança com `0`, e o pouso exige recibo `0`. `1 → 71` esconde um selo vermelho sob infra. `71 → 1` manda ao construtor um vermelho sem veredito. `bin/suite_impacto.py:301–306`, `bin/vizinhos_da_volta.py:33`, `bin/suite.sh:266–277`, `bin/volta_intermediaria.sh:16–32,74–109`, `bin/acorda.py:81–101`, `bin/pista_certifica.sh:76–79`.

**Decisão.** O r3 preserva a prova do disparo e carrega os três riscos acima. Fechar só os casos com produtor demonstrado dá o mesmo delta: nenhum reparo adicional. Usar só `124/137` elimina o temporário e perde a distinção da saída espontânea. Preservar essa distinção sem arquivo exigiria outro canal para o stderr. Os três itens ficam em fila pelo PRINCÍPIO. `CLAUDE.md:162–179,233–238`, `app/docs/LEIS.md:103`, `app/docs/BACKLOG.md:1524,3350`, `bin/tests/test_suite_impacto.py:996–1033`.

**Construir: nenhum arquivo.** O r3 segue como está para volta com host, inteira e opus final. A sonda anexada registra RED na base e nos mutantes, com timeout real `124`. Volta com host, inteira e SHA certificado [nao verificado]. Os portões e tetos seguem os vigentes. Adiar a bateria da volta ou da inteira, ou afrouxar os tetos, exige palavra do Ronald. `x_red.txt:1–4`, `bin/tests/test_suite_impacto.py:1023–1033`, `CLAUDE.md:146–150,189–192`, `app/docs/CORTES.md:674,678`.

## 16/12 22:46 · sessao 3f16dc8ab3cf · ESMERIL-3B-V3-1612-2232 · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor Codex da fatia 1 para os arquivos fora da pétrea | onde: x_aval.txt:1 [nao verificado]

## Reconferência

As divergências da fatia 1 têm resposta no V3 ou na lei escrita. A abertura passa `--encadeia` na chamada efetiva da sessão. A ACORDA julga a cabeça e os elos pelo papel e pela execução, admite pré-verificador Codex em mão única e limita a triagem automática à leitura. A sessão mantém o aceite de RED novo e mutantes, o julgamento e destino de cada achado, o LAÇO, a escrita da triagem e os despachos vedados à ACORDA. O V3 libera a abertura antes do pouso da ACORDA-NA-PORTA-USO e mantém prioridade total da PAR-PELO-TURNO. `x_aval.txt:1`, `bin/acorda.py:85–105`, `bin/acorda.py:195–205`, `app/docs/PROMPTS.md:3659`, `CLAUDE.md:212–218`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `.claude/skills/cura-e-selos/SKILL.md:38–57`

**Ressalva ao item 8.** A guarda desta cópia recusa `bin/tests/test_acorda.sh` ao Codex. O V3 delega ao Code a escolha da via do selo sem parar a construção comum. A frase que fixa Opus na mesma cópia fica sujeita à vigência da pétrea. Para a parte entregue ao Codex em obra nova, a cláusula reserva ao Opus a conferência e condiciona a construção do selo ao pouso da mudança da guarda. Todo diff pétreo exige Opus final completo e `APROVA-DIFF`. A abertura do Codex para os arquivos comuns já tem autorização. `x_aval.txt:1`, `x_texto_corrigido.md:10`, `CLAUDE.md:293–305`, `bin/codex_pergunta.sh:297–302`, `bin/codex_pergunta.sh:347–357`, `bin/tests/test_acorda.sh:60–69`

**Item 4 — cabe com o wrapper atual.** A sessão usa o `r.rc` do verificador como gatilho de um **novo** `PROXIMO.md`, com a leitura como cabeça, e fornece a marca V6 e o candidato a `rito.py colheita` ou a `colher_rc.py` diretamente. `_prepara` confere obra, caminho e hora do recibo, avalia o candidato por `Acorda` e `proximo_colhido` e protege o plano anterior se ainda houver passo utilizável. `colher()` publica primeiro o plano e depois a marca, sob `lanca.lock`. O construtor precisa fazer o juiz compartilhado reconhecer e validar essa cabeça de leitura. A lista de tipos do `--encadeia` continua servindo ao plano original. `bin/rito.py:41–47`, `bin/colher_rc.py:94–125`, `bin/colher_rc.py:137–180`, `bin/rc_sem_colher.py:547–559`, `bin/acorda.py:93–105`, `bin/codex_pergunta.sh:576–594`

**Item 6 — a trilha prova o lançamento, e o recibo precisa de vínculo com ele.** `bin/acorda.py::_registra` grava hora, gatilho, lançador e geração. `_passagem` grava o SHA em `SHA_PLANO` e o PID em `LANCADO`. Obra e passos constam dos caminhos. `_trilha` hoje ignora `SHA_PLANO` e descarta geração e detalhe, então falta aproveitar esses campos no leitor. Para provar que o `r.rc` tardio veio daquela execução e daquela publicação, caminho e hora sozinhos são insuficientes. O escritor do `r.rc` é o `lanca.sh` produtor. A cópia identifica esse papel, mas o gravador efetivo de cada recibo real e um campo de vínculo já gravado nele ficam [nao verificado]. O `.id` do wrapper prova a identidade do laudo. `bin/acorda.py:109–113`, `bin/acorda.py:232–245`, `bin/rc_sem_colher.py:287–310`, `bin/rc_sem_colher.py:386–410`, `bin/codex_pergunta.sh:95–105`, `bin/codex_pergunta.sh:1171–1183`

**Fatia 4 — fica sem despacho e a 1 pode abrir.** A espera específica de 14/12 continua vigente. A substituição literal do V3 alcança os avais ESMERIL-3B de 16/12 e a ordem põe a fatia 4 depois da 3. Qualquer mudança nessa espera sobe ao Ronald para a fatia 4. `x_aval.txt:1`, `x_contrato_3b.md:55–58`, `app/docs/PROMPTS.md:3915`, `app/docs/BACKLOG.md:3332`, `app/docs/LEIS.md:62`, `CLAUDE.md:193–211`

## Brief do construtor Codex

**BASE** `35ae89c4287f9d4d77ae372b850938aa341160bd`, em cópia própria conforme LEI-AKITA 10. A exportação fornecida carece de metadados Git para confirmar o HEAD [nao verificado]. `CLAUDE.md:33–34`

**ARQUIVOS** `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py`, `bin/tests/test_rito.sh` e `bin/tests/test_colher_rc.sh`. Incluir `bin/colher_rc.py` somente se a publicação validada exigir ajuste na própria porta. `bin/tests/test_acorda.sh` segue o despacho pétreo do Code. Diff sem `app/`, sem mudança em `bin/codex_pergunta.sh`, sem juiz ou instrumento novo. A marca V6 em `app/docs/RELATO.md` é escrita operacional da porta existente. `x_texto_corrigido.md:10–11`, `x_aval.txt:1`, `bin/colher_rc.py:137–168`, `bin/codex_pergunta.sh:297–302`, `bin/tests/test_acorda.sh:60–69`

**Leitores**

- `bin/acorda.py:93` — seleciona o passo. Em `bin/acorda.py:232–245`, consulta a elegibilidade antes do GO.
- `bin/rc_sem_colher.py:287` — lê a trilha. `bin/rc_sem_colher.py:351–410` julga pendência e consumo, usados pela foto de recibos, pela colheita e pelas paradas. `bin/rc_sem_colher.py:273–277`, `bin/rc_sem_colher.py:547–559`, `bin/rc_sem_colher.py:650–653`
- `bin/colher_rc.py:104` — valida candidato e plano instalado pelo mesmo juiz. `bin/colher_rc.py:104–125`
- `bin/disjuntor.py:3929` — `ESPERA_UNICA` consulta o mesmo juiz. O rito prepara a consulta ao `vercode`. `bin/rito.py:86–101`
- `bin/hook_stop_fila1.py:1732` — autoridade para estacionamento da obra por `lei:` ou `PAREI: !`. `CLAUDE.md:187`
- `bin/disjuntor.py:1562` — lê o `.id`; a validação existente vincula papel e hash ao laudo. `bin/disjuntor.py:1603–1611`

**Escritores**

- `bin/codex_pergunta.sh:587` — escreve o plano da entrada pelo wrapper. `bin/codex_pergunta.sh:1185–1194`
- `bin/colher_rc.py:155` — publica o plano separado e a marca V6 sob a trava. `bin/colher_rc.py:155–168`
- `bin/acorda.py:109` — escreve `disparos.tsv`, com `SHA_PLANO`, `RESERVADO` e `LANCADO`. `bin/acorda.py:227–245`
- `bin/pausar.sh:74` — grava a geração e publica a pausa. `bin/pausar.sh:74–89`
- `bin/codex_pergunta.sh:98` — atribui o `r.rc` ao lançador da sessão. Caminhos dos produtores reais [nao verificado].
- `bin/codex_pergunta.sh:1175` — publica a identidade do laudo da chamada. `bin/codex_pergunta.sh:1175–1183`
- `bin/disjuntor.py:1580` — escreve o veredito de triagem pela chamada da sessão. `bin/disjuntor.py:1622–1628`, `bin/disjuntor.py:4822–4825`

**Decisões e provas exigidas**

| Nº | Decisão | RED | Um mutante |
|---|---|---|---|
| 1 | Armar na chamada efetiva. `rito.py` só prepara e a sessão passa a cadeia também na chamada direta. | Exercitar as duas entradas e verificar o plano armado com SHA e gatilho da volta. | Omitir `--encadeia` na chamada direta. `bin/rito.py:70–83`, `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:1185–1194` |
| 2 | Aplicar `< 180 s` desde a publicação para a cabeça e desde o recibo elegível para o elo tardio, no juiz compartilhado. | Recorte que termina aos 270 s abre o próximo elo. Aos 179 s da origem aplicável há pendência e aos 180 s há devolução. Exercitar cron, colheita e espera. | Usar o mtime do plano também para o elo tardio. `x_texto_corrigido.md:8`, `bin/rc_sem_colher.py:399–410`, `bin/disjuntor.py:3918–3932`, `bin/tests/test_colher_rc.sh:315–333` |
| 3 | Provar continuidade da mesma publicação, obra, volta, SHA e geração, ligando o recibo ao lançamento anterior. Respeitar pausa global e estacionamento da obra. | Zero novo em plano velho sem início provado, recibo reaproveitado, SHA ou geração trocados, plano substituído e obra pausada devolvem à sessão. | Aceitar zero recente como prova suficiente. `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:287–310`, `bin/hook_stop_fila1.py:1732–1750`, `x_texto_corrigido.md:8` |
| 4 | Reservar e deduplicar pelo par gatilho/lançador e identidade da execução, sob a trava existente. Só repetir reserva vencida com prova de que o GO anterior ficou sem execução. | Duas passagens concorrentes produzem um GO e um `LANCADO`. Par errado e reserva inconclusiva ficam sem prova de consumo. | Deduplicar só pelo lançador. `x_contrato_3b.md:42`, `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:386–397` |
| 5 | Validar papel e execução desde a cabeça, inclusive em plano legado. | Em ambas as mãos, testar construtor, Opus, pouso, deploy, apply, export, `!` e sonda de banco na cabeça e no elo. Incluir lançador com rótulo permitido e execução vedada. Todos ficam sem GO. | Restaurar a exceção da cabeça. `x_aval.txt:1`, `bin/acorda.py:64–105`, `bin/acorda.py:195–205`, `bin/codex_pergunta.sh:875–878`, `bin/sonda_leitura.sh:137–164` |
| 6 | Admitir pré-verificador Codex de leitura em mão única com diff identificado e aceite da mesma volta. | Controle em mão única lança o pré-verificador. Aceite ausente, diff ilegível e rota com sonda devolvem à sessão. | Restaurar mão dupla como requisito para o pré-verificador. `x_aval.txt:1`, `bin/acorda.py:85–90`, `bin/mao_unica.py:220–229`, `.claude/skills/cura-e-selos/SKILL.md:38–57` |
| 7 | Publicar a leitura da triagem pela colheita após o verificador. Vincular recibo, laudo e `.id` da chamada. | Laudo correspondente abre uma leitura pelo plano separado. Laudo ou `.id` trocado devolve. Achado novo chega à sessão sem escrita de veredito nem promoção da inteira. | Aceitar `rc=0` sem conferir a identidade do laudo. `bin/colher_rc.py:104–125`, `bin/colher_rc.py:155–168`, `bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1603–1628` |

**Pronto** exige `LANCADO > 0` no `vercode` para uma volta real de mão única, com hora, SHA e PID conferidos na trilha, sem pouso nem `!` disparado. Os 14 `LANCADO` do anexo são agregados de 03–05/12 e a mão das obras fica [nao verificado]. A régua antes/depois usa janelas comparáveis de 99 min. O antes registrado é de 276 turnos e 1,208 ponto de `%COTA` em `COLHE-AUTO`, contando todo o trabalho atribuído às janelas. O depois, o lançamento de aceite e os resultados dos REDs ficam [nao verificado]. `x_aval.txt:1`, `x_disparos.txt:2–9`, `x_contrato_3b.md:47–51`, `app/docs/RELATO.md:5843–5845`, `bin/acorda.py:242–245`

## 16/12 22:43 · sessao 0ee8cc96c93b · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: isolar a prova do selo e tratar falhas do temporário | onde: bin/suite_impacto_host.sh:18

**BLOQUEIA**

1. O falso `71` por `SECONDS` foi corrigido. O redirecionamento tira o stderr original do selo e dos filhos que o herdam, mas o temporário fica no `/tmp` gravável compartilhado com eles. Um selo com o mesmo UID pode preencher ou apagar a prova. Isso permite `1 → 71` na classificação de uma saída espontânea `124/137`, ou `71 → 1` num disparo real. `bin/suite_impacto_host.sh:18–32,68–75`
2. Se a abertura do temporário falhar após `mktemp`, o selo nem roda e a falha cai no ramo vermelho `1`. A falha do próprio `mktemp` tem diagnóstico e retorna `71`. `bin/suite_impacto_host.sh:18–34`
3. A falha de `rm` é ignorada e pode deixar o temporário para trás com retorno `0`. Também falta limpeza na interrupção após a criação. `bin/suite_impacto_host.sh:18–44`

A função exportada recebe a pasta por argumento e o `bwrap` fornece `/tmp` e `TMPDIR`. O anexo registra timeout real com `124`, mas só cobre a falsificação pelo stderr comum. Outros diagnósticos do GNU `timeout -v` junto de `124/137`, inclusive por sinal externo encaminhado, ficam [nao verificado]. `bin/suite_impacto_host.sh:6–7,68–75` `bin/tests/test_suite_impacto.py:1009–1033` `x_red.txt:1–4`

**FILA**

- Filho em segundo plano pode manter aberto o pipe de `saida` além do teto. `bin/suite_impacto_host.sh:24–25`
- `timeout` indisponível vira vermelho. `bin/suite_impacto_host.sh:24–32`
- A rota remota converte `75` em `1`. `bin/suite.sh:807`
- Falha ao gravar `.fim` pode preservar `0`. `bin/volta_intermediaria.sh:107–109`

Reexecução das sondas, `bwrap` real, hash e produção [nao verificado].

## 16/12 22:42 · sessao e2b493ea5636 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: liberar na tabela 2 a guarda da dobra e os pontos da medição provisória de R8 | onde: app/ponto/motor_calculo_v2.py:3168 e app/ponto/motor_calculo_v2.py:3393

- **L-086.** A faixa `3147–3167` da tabela 2 termina antes da guarda por `minutos_extra_100_feriado`. A cura exige liberar a linha `3168` para usar o mesmo juízo do dia que a primeira gravação já consulta na linha `3504`. [Guarda da regravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168) · [Primeira gravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3504)
- **R8.** A janela provisória força `autorizado=False` antes de medir a saída. Essa medição pode publicar o alerta antes de o motor reaplicar o `sim`. A cura exige liberar o trecho da medição em `3393–3396` e o controle da emissão em `2094`, fora da tabela 2. [Medição provisória](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3393) · [Emissão](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2094) · [Reaplicação do sim](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3412)

Parei antes da primeira edição. Candidata, ajustes dos selos, testes e patches dos mutantes ficaram pendentes. Execução e preservação dos minutos [nao verificado]. [nao verificado]

## 16/12 22:41 · sessao 936594b9019e · ESMERIL-3B-V3-1612-2232 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief da fatia 1 e resolver a ordem do corte | onde: bin/acorda.py:103

## 1. O que confere no V3

| Afirmação | Conferência |
|---|---|
| Só o verificador para por mão única | **Confere entre os tipos mecânicos admitidos.** `red`, `mutantes` e `inteira` passam sem consultar o diff. `verificador` exige mão dupla. `triagem` ainda fica fora em qualquer mão. A cabeça do plano geral passa sem julgamento de tipo, então “construtor, opus, pouso, deploy, apply, export e `!` continuam parando” ainda tem um furo na cópia. [bin/acorda.py:85](/home/ronald/codex_ws/35ae89c4287f9d4d77ae372b850938aa341160bd/bin/acorda.py:85), `bin/acorda.py:93–105`, `bin/mao_unica.py:220–229`. |
| `rito.py` abre sem `--encadeia` | **Confere.** `abertura` prepara e imprime o comando, e o parser carece dessa opção. A decisão QUATRO manda a sessão chamar o wrapper direto. Se o `lanca.sh` próprio já chama o wrapper, mudar só `rito.py` deixa essa chamada sem o flag. O lugar obrigatório é o comando efetivamente executado pela sessão. Quais lançadores reais usam cada caminho fica [nao verificado]. [bin/rito.py:50](/home/ronald/codex_ws/35ae89c4287f9d4d77ae372b850938aa341160bd/bin/rito.py:50), `bin/rito.py:70–83,115–125`, `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:95–105,1185–1194`. |
| O plano vence em 180 s e há passos de 270 a 704 s | **Confere com uma ressalva de medida.** O limite é estrito, `< 180 s` desde a publicação da versão do plano, inclusive para elos tardios. A própria ACORDA consulta esse predicado. O RELATO registra selos de **270 s** e **348 s**, e **704 s** como maior medição usada no despacho seguinte. Isso prova durações acima do teto. A execução desses três tempos em uma cadeia real armada e a causa de cada falta de `LANCADO` ficam [nao verificado]. `bin/rc_sem_colher.py:157,399–404`, `bin/acorda.py:232–245`, `app/docs/RELATO.md:5797,5809`. |
| Os dois acréscimos estavam mapeados e fora das fatias | **Confere.** O mapa já identifica a abertura sem flag, a devolução do verificador em mão única e a triagem pela sessão. A seção 6 original não manda corrigir a entrada nem automatizar esses dois passos em mão única. `x_contrato_3b.md:9,12,55–58`, `x_aval.txt:1`, `app/docs/BACKLOG.md:2616`. |

## 2. Contrato, ordem e corte do envelope

O contrato vale naquilo que o V3 incorpora. A frase que faz a construção esperar a **ACORDA-NA-PORTA-USO** foi superada expressamente. Nos passos das três primeiras fatias, a dependência de código é a porta `--encadeia`, que já existe na cópia, mais seus lançadores e recibos. A referência ao fluxo da ACORDA-NA-PORTA-USO fornece a ordem dos aceites. Nenhum passo descrito exige, por si, o merge daquela obra. A disponibilidade da rota real no host fica [nao verificado]. `x_aval.txt:1`, `x_contrato_3b.md:3,26,38,55–57`, `bin/codex_pergunta.sh:95–105,117,1185–1194`, `app/docs/BACKLOG.md:2539`.

A sequência **1 → 2 → 3** é executável com a fatia 1 ampliada e os portões da sessão preservados desde o início. Há uma correção de escopo no contrato: a linha que permite à ACORDA abrir uma tentativa de correção só cabe para um passo mecânico já autorizado. Se a tentativa abre **construtor**, a ACORDA devolve à sessão, mesmo com autorização prévia para a cura. O aceite de RED novo, o julgamento de achado e o LAÇO também continuam com a sessão. `x_aval.txt:1`, `x_contrato_3b.md:31–32,38,55–57`, `CLAUDE.md:212–218`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `.claude/skills/cura-e-selos/SKILL.md:42–53`.

**Fatia 4 tem choque de autorização.** O V3 põe as quatro fatias em ordem e manda a quarta pelo rito pétreo. O `ANEXO-CORTADO-ESPERA-1412-0015` é um aval próprio de **14/12** e deixa aquele corte só registrado, sem construtor e sem data. A substituição expressa do V3 alcança os avais ESMERIL-3B de **16/12**. Pela regra de escopo literal, as três primeiras concluídas estabelecem a vez no contrato, mas deixam em aberto se caiu a espera específica do corte. Eu manteria a fatia 4 sem despacho até essa ordem ser resolvida. O congelamento da troca em sete etapas é outro ponto e é compatível com uma futura cura localizada do `head -c 300000`. `x_aval.txt:1`, `x_aval_2012_corrigido.txt:6`, `x_contrato_3b.md:58,62–64`, [app/docs/PROMPTS.md:3915](/home/ronald/codex_ws/35ae89c4287f9d4d77ae372b850938aa341160bd/app/docs/PROMPTS.md:3915), `app/docs/BACKLOG.md:3332,3359`, `CLAUDE.md:31`, `app/docs/LEIS.md:62`, `bin/codex_pergunta.sh:873–884`.

## 3. O teto e as divergências de 19:53

Os 180 s limitam quanto tempo um zero fica tratado como “a ACORDA vai consumir” sem lançamento. Vencida a pendência, voltam a valer os critérios de escrita, marca e fim da obra. A decisão posterior fixou o relógio na **publicação do plano** para que um recibo antigo pudesse ser encaminhado por uma publicação nova e para que um recibo novo, sozinho, não reativasse um plano velho. Também mandou execução, colheita e espera lerem o mesmo juiz. O mapa antigo descreve uma cópia em que o executor podia lançar depois do teto. Nesta cópia, a ACORDA já chama `vai_consumir`. `app/docs/PROMPTS.md:3453,3600`, `app/docs/RELATO.md:275,847`, `bin/rc_sem_colher.py:76–86,386–410,487–500`, `bin/acorda.py:232–245`.

A mudança mínima mantém o relógio da publicação para admitir a **cabeça** e dá ao **elo tardio** 180 s desde um recibo elegível da execução já iniciada. Para isso, a trilha tem de provar o lançamento anterior da mesma obra, volta, SHA e geração, e o recibo tem de pertencer àquele lançamento. A trilha atual grava SHA e geração, mas o leitor descarta esses campos ao indexar os eventos. Plano velho sem início provado, plano substituído ou abandonado, recibo reaproveitado e obra pausada devolvem o passo. A pausa global já é lida pelos dois lados. Para `lei:` ou `PAREI !` da obra, a fonte existente é `_estacionadas`. A mesma decisão de elegibilidade serve ao cron, à colheita e ao vigia. Vaga, saúde e PID ainda determinam se houve lançamento efetivo. A espera recebe a devolução quando consulta o juiz, com o gatilho de `ctime` e o teto próprios dela. `x_contrato_3b.md:30,42,55`, `bin/rc_sem_colher.py:287–310,351–410,808`, `bin/acorda.py:218–245`, `bin/pausar.sh:74–85`, `bin/hook_stop_fila1.py:1732–1755`, `bin/disjuntor.py:3918–3932`, `app/docs/LEIS.md:59–65`.

1. **RED, mutantes e inteira já passam em mão única.** O V3 corrige a premissa anterior. `bin/acorda.py:85–90`, `x_aval.txt:1`.
2. **Triagem ainda falta como tipo.** A lei permite preparar a leitura do laudo e do `.id`. Conferir cada achado, decidir procedência e destino e gravar a triagem continuam com a sessão. `--triagem` é o escritor do veredito e do estado, portanto fica fora do lançador de leitura. Pré-verificador Codex em mão única cabe no rito. Opus final completo e `APROVA-DIFF` continuam exigidos onde a lei manda. `bin/codex_pergunta.sh:579–582,1171–1183`, `bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:38–57`, `CLAUDE.md:171–174,301–307`, `app/docs/LEIS.md:149`.
3. **A cabeça fora da guarda segue de pé.** A porta `--encadeia` exige RED na cabeça, mas o leitor geral aceita o caminho de um lançador sem verificar seu papel. A cura precisa cobrir também planos legados admitidos pela colheita. `bin/acorda.py:64–78,93–105`, `bin/codex_pergunta.sh:576–595`, `bin/colher_rc.py:104–125`.
4. **O rótulo sozinho ainda permite efeito proibido.** O executor passa o lançador ao Bash. A sonda padrão pode alterar papel ou privilégios no PostgreSQL de produção antes de o CLI entrar em leitura. A lei já decide a vedação. A fatia precisa vincular cada papel à execução admitida e excluir a sonda desse despacho automático. Uso concreto dessa rota pela ACORDA fica [nao verificado]. `bin/acorda.py:195–205`, `bin/codex_pergunta.sh:875–884,1088`, `bin/sonda_leitura.sh:93–97,137–164`, `CLAUDE.md:152–155,190–192`, `app/docs/LEIS.md:67`.

A **tf1 `568e1ba29`** entrega outra parte da família: uma leitura de pouso vigente no HEAD para `FIM DA OBRA` e `OBRA PARADA` nos ramos de pouso e prosa, com `Revert` reabrindo. O diff dado não cobre relógio, entrada `--encadeia`, verificador ou triagem. Na cópia lida, `encerradas` ainda consulta pousos e o ramo de trava por pouso em `paradas` ainda consulta o BACKLOG. Integração da tf1 ao hash fica [nao verificado]. `x_tf1.txt:3–15`, `app/docs/RELATO.md:423`, `bin/rc_sem_colher.py:431–455,630–645,899–903`.

## 4. Quem constrói

| Arquivo | Mão de construção |
|---|---|
| `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` | **Codex.** Fora da JUIZ-FECHADA. `bin/codex_pergunta.sh:297–303`, `CLAUDE.md:278–284`. |
| `bin/tests/test_rito.sh` e `bin/tests/test_colher_rc.sh`, se usados | **Codex** enquanto base e candidata ficarem fora do predicado da lista. O selo de `rito` já testa a separação entre preparar e executar. `bin/tests/test_rito.sh:124–159`, `bin/tests/test_colher_rc.sh:254–282,352–373`, `bin/codex_pergunta.sh:297–303,347–357`. |
| `bin/tests/test_acorda.sh` nas fatias 1 e 3, `bin/tests/test_rc_sem_colher.sh` na 2, e `bin/codex_pergunta.sh` com `bin/tests/test_codex_sonda.sh` na 4 | **Pétrea.** Os selos nomeiam itens fechados na base. Em obra nova, a cláusula entrega esses arquivos ao Codex após o pouso que efetiva a mudança da guarda. A guarda desta cópia ainda recusa. Para o selo da fatia 1, cabe à sessão escolher a via pétrea autorizada, com Opus enquanto a guarda recusa, conforme a saída expressa do V3. Todo diff pétreo exige Opus final completo e `APROVA-DIFF`. `bin/tests/test_acorda.sh:60–69`, `bin/tests/test_rc_sem_colher.sh:3–14,82–90`, `bin/tests/test_codex_sonda.sh:2–14`, `bin/codex_pergunta.sh:297–303,347–357`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `app/docs/LEIS.md:528–529`, `x_aval.txt:1`. |

**O flag em si dispensa mudança no wrapper.** Para `triagem` ser um elo autônomo da **mesma cadeia publicada por `--encadeia`**, a porta atual exige uma alteração pontual na lista de tipos, pelo rito pétreo. Com o wrapper atual, cabe preparar a leitura dentro do despacho admitido do verificador, ou publicar um passo separado pela colheita existente. Essas opções entregam formatos operacionais diferentes. Para o brief abaixo, adotei a interpretação de **elo autônomo no plano original**. `bin/codex_pergunta.sh:117,576–595`, `bin/colher_rc.py:104–125,146–168`, `x_aval.txt:1`.

## 5. Brief condicional da fatia 1 ampliada

**CENSO FECHADO** para o despacho, o relógio e seus recibos na cópia. Os comandos reais gerados no host e a instalação dos consumidores externos ficam [nao verificado]. `bin/codex_pergunta.sh:95–105`, `app/config/crons.py:345–347`, `bin/rito.py:86–91`.

leitores:

- `bin/acorda.py:93–105,215–245` — seleção, trava, admissão e GO.
- `bin/rc_sem_colher.py:287–410,547–558,576–593,630–653` — trilha, plano, `colheu`, `sem_proxima` e parada por caminho. `sem_colher` herda a seleção em `bin/rc_sem_colher.py:273–277,487–500`.
- `bin/colher_rc.py:104–125` — candidato, plano instalado e substituição. `bin/disjuntor.py:3918–3932` e `bin/rito.py:86–101` — espera e consulta. `vercodex` é chamado pelo rito em `bin/rito.py:87`. Sua implementação no host fica [nao verificado].
- `bin/tests/test_acorda.sh:724–813`, `bin/tests/test_colher_rc.sh:254–282,352–373`, `bin/tests/test_rc_sem_colher.sh:1042–1079`, `bin/tests/test_rito.sh:124–159` — leitores de prova.

escritores:

- `bin/codex_pergunta.sh:587–615,1185–1194` — plano da porta. `bin/colher_rc.py:66–81,137–168` — plano e marca V6 da colheita, sob a mesma trava.
- `bin/codex_pergunta.sh:95–105` — atribui o `r.rc` ao lançador da sessão. O produtor concreto de cada `r.rc` real fica [nao verificado].
- `bin/acorda.py:109–113,242–245` — trilha de disparo. `bin/pausar.sh:34–40,74–85` — pausa e geração. `bin/codex_pergunta.sh:1171–1183` — laudo e `.id`. `bin/disjuntor.py:1580–1628` — veredito de triagem da sessão.

**ARQUIVOS** — `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` se a sessão usa o preparador, o `lanca.sh` efetivamente despachado e seus lançadores mecânicos sob a obra, a alteração pontual de `bin/codex_pergunta.sh` para o elo `triagem`, e os selos existentes `bin/tests/test_acorda.sh`, `bin/tests/test_codex_pergunta.sh` e, para o preparador, `bin/tests/test_rito.sh`. Diff sem `app/`, sem juiz ou instrumento novo. `colher_rc` e `ESPERA_UNICA` exercitados como consumidores existentes. `x_aval.txt:1`, `bin/rito.py:70–83`, `bin/codex_pergunta.sh:576–582`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_pergunta.sh:1169`, `bin/tests/test_rito.sh:129`.

**DECISÕES, RED e mutantes**

| # | Decisão | RED e um mutante |
|---|---|---|
| 1 | A sessão passa `--encadeia` na chamada real, inclusive no lançador direto. O wrapper continua publicando. | **RED** O lançador direto arma com o SHA da volta e o `r.rc` certo. **Mutante** Retirar o flag só da chamada direta. `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:587–615,1185–1194`. |
| 2 | Cabeça na janela da publicação. Elo em voo na janela do recibo elegível, pelo mesmo predicado nos dois leitores. | **RED** Recorte lançado em tempo termina aos 270 s e o próximo abre uma vez. Pendência aos 179 s ainda vale e aos 180 s devolve. **Mutante** Usar o mtime original do plano para todo elo. `bin/acorda.py:232–245`, `bin/rc_sem_colher.py:399–410`. |
| 3 | Exigir continuidade comprovada e respeitar pausa, geração e plano atual. | **RED** Plano abandonado com zero novo, recibo antigo ou de outro SHA, e obra pausada ficam sem GO e sem pendência automática. **Mutante** Aceitar o zero recente como prova suficiente de continuidade. `bin/rc_sem_colher.py:287–310,351–369`, `bin/acorda.py:218–245`, `bin/hook_stop_fila1.py:1732`. |
| 4 | Reservar e deduplicar por gatilho, lançador e identidade da volta sob a trava existente. Reserva inconclusiva não autoriza repetição. | **RED** Duas passagens concorrentes produzem um GO e um `LANCADO`. Retry com o par errado ou só reserva não prova consumo. **Mutante** Deduplicar sem o gatilho. `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:386–397`. |
| 5 | Julgar papel e execução também na cabeça. | **RED** Casos separados para **construtor**, **opus**, **pouso**, **deploy**, **apply**, **export** e **`!`**, na cabeça e como próximo elo, em ambas as mãos. Em todos, zero GO. Acrescentar o caso de rótulo permitido com execução vedada. **Mutante** Restaurar a exceção da cabeça. `bin/acorda.py:64–78,93–105,195–205`, `bin/codex_pergunta.sh:579–582`. |
| 6 | Admitir o pré-verificador Codex em mão única pela rota de leitura admitida. Preservar aceite do RED e finais na sessão. | **RED** Com aceite da mesma volta, mão única lança o pré-verificador. Aceite ausente, rota com sonda e pedido de Opus final devolvem. **Mutante** Restaurar a exigência de mão dupla para o pré-verificador. `bin/acorda.py:85–90`, `bin/codex_pergunta.sh:875–884`, `.claude/skills/cura-e-selos/SKILL.md:38–57`. |
| 7 | Admitir triagem de leitura vinculada ao laudo da chamada. Julgamento e gravação seguem na sessão. | **RED** Laudo e `.id` correspondentes geram a leitura, sem alterar a trilha de triagem. Laudo trocado ou achado novo devolve sem promover a inteira. **Mutante** Promover pelo zero do verificador sem conferir a prova da chamada. `bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:42–53`. |

Para **`LANCADO > 0` em mão única**, além do código é preciso uma obra real admitida pela sessão, com a prioridade da PAR-PELO-TURNO respeitada, lançadores prontos, plano efetivamente armado, recibo elegível e os portões de execução disponíveis. O aceite é achar no vercode e na trilha o par real com hora, SHA e PID, ligar a obra ao veredito de mão única e registrar a prova no RELATO, sem disparo de pouso ou `!`. As 14 linhas `LANCADO` somadas no anexo são de 03–05/12 e não trazem a identidade ou a mão das obras. A base da seção 5 registra **276 turnos e 1,208 ponto de cota de COLHE-AUTO**, ou **72,8%** de 1,659, em 99 min. Ela mede todo o trabalho nas janelas atribuídas. O depois comparável e o `LANCADO` exigido pelo V3 ficam [nao verificado]. `x_aval.txt:1`, `x_disparos.txt:1–9`, `x_contrato_3b.md:47–51`, `app/docs/RELATO.md:5834`, `bin/acorda.py:232–245`.

A conferência foi só em leitura. Algumas janelas de código e de skills se sobrepuseram. Os selos, o hash da `main` e o estado do host ficam [nao verificado].

## 16/12 22:36 · sessao 44f0513ac7aa · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: corrigir o aval e reconferir a fatia 1 | onde: bin/colher_rc.py:163

## Conferência do aval

| Afirmação | Veredito |
|---|---|
| **Só o verificador para por mão única.** | Confere **entre os elos classificados**. `red`, `mutantes` e `inteira` passam sem consultar o diff. `verificador` exige mão dupla pelo juiz único, que trata diff ilegível como `NAO SEI = mão única`. `triagem` para em qualquer mão. A cabeça `- lanca` passa sem classificação de tipo. `bin/acorda.py:85–105`, `bin/mao_unica.py:220–229` |
| **`rito.py` e `colher_rc.py` não armam cadeia.** | Confere para `rito.py abertura`: ele imprime o comando, sem `--encadeia`. **Diverge para `colher_rc.py`**: ele valida e publica um `PROXIMO.md` candidato que pode conter cadeia, sob `lanca.lock`, antes da marca V6. A sessão também tem rota documentada por `lanca.sh` próprio que chama o wrapper direto. Mexer só no rito deixa essa rota de fora. Quais lançadores foram usados em 16/12: [nao verificado]. `bin/rito.py:70–83`, `bin/colher_rc.py:104–113`, `bin/colher_rc.py:146–168`, `app/docs/MODO-CHAT-CODEX.md:22–30`, `app/docs/PROMPTS.md:3659` |
| **A ACORDA exige menos de 180 s e há passos de 270 a 704 s.** | Confere o corte estrito: aos 180 s vence, pelo `mtime` da publicação **do plano inteiro**. O RELATO registra selos verdes de 270 s e 348 s e cita o maior de 704 s. Esses tempos demonstram que o teto pode vencer durante a execução. O vínculo de cada medição com uma cadeia armada que perdeu o elo seguinte em 16/12 fica [nao verificado]. `bin/rc_sem_colher.py:157`, `bin/rc_sem_colher.py:351–369`, `bin/rc_sem_colher.py:399–404`, `bin/acorda.py:233–245`, `app/docs/RELATO.md:5797`, `app/docs/RELATO.md:5806` |
| **Zero em 16/12, por essas duas causas e só por elas.** | O recorte lista **14 `LANCADO`, todos entre 03 e 05/12**, e traz zero linhas de 16/12. Cobertura integral do dia, zero real e atribuição exclusiva: [nao verificado]. As duas barreiras existem no código. Também podem impedir `LANCADO` a pausa, o recibo vermelho, a reserva, a falta de vaga e o portão de saúde. Ocorrência dessas condições no dia: [nao verificado]. `x_disparos.txt:1–9`, `bin/acorda.py:93–105`, `bin/acorda.py:147–189`, `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:355–368` |

O V3 substitui integralmente o aval das 20:12 e retira **daquele texto** a espera pelo pouso da ACORDA-NA-PORTA-USO. A opção `--encadeia` existe na cópia. Sua presença prova a disponibilidade da porta, e a ordem escrita ainda dá precedência à PAR-PELO-TURNO e preserva o contrato v2 da ACORDA-NA-PORTA-USO. Uma dependência concreta ou sobreposição de arquivos entre as candidatas precisa ser conferida antes do despacho. O pouso dessa obra após o último registro fornecido fica [nao verificado]. `x_aval.txt:1`, `bin/codex_pergunta.sh:95–106`, `app/docs/BACKLOG.md:2006`, `app/docs/PROMPTS.md:3883`, `.claude/skills/raias-e-pouso/SKILL.md:36–38`, `app/docs/RELATO.md:5920–5924`

## O que os 180 s protegem

A decisão da FATIA2 resolveu dois defeitos. Um rc antigo impedia publicar um plano novo, e um rc recém-chegado podia manter um plano velho como «a consumir» para a sessão enquanto o executor seguia outra regra. A publicação passou a dar a janela inicial de três passagens do cron. Sem `LANCADO` dentro da janela, o recibo volta à avaliação do vigia. O consumo já comprovado continua valendo pelo par exato e pela data do recibo. `app/docs/PROMPTS.md:3600`, `app/docs/RELATO.md:275`, `bin/rc_sem_colher.py:157`, `bin/rc_sem_colher.py:386–410`, `bin/rc_sem_colher.py:547–559`

Para o próximo elo, a menor mudança é **manter os 180 s para despachar e tirar a duração do trabalho anterior dessa conta**. A cabeça mantém o relógio da publicação. Cada elo posterior ganha sua janela quando chega o verde comprovado do predecessor lançado pela própria ACORDA, ligado à mesma obra, volta, versão do plano, SHA, par e geração. Um plano sem esse lastro vence pelo relógio original. Recibo antigo, refeito ou de outro par, plano substituído, pausa global ou obra estacionada devolvem o caso à sessão. Se o verde novo ficar 180 s sem despacho, a sessão volta a vê-lo. ACORDA, RC SEM COLHER e colheita consultam o mesmo veredito, com rechecagem sob a trava antes do GO. Hoje a trilha grava SHA e geração, mas seu leitor descarta esses campos. A prova precisa reaproveitar essa trilha e o escritor existente. `bin/rc_sem_colher.py:287–309`, `bin/rc_sem_colher.py:351–410`, `bin/colher_rc.py:104–124`, `bin/acorda.py:215–245`, `bin/pausar.sh:74–89`, `bin/hook_stop_fila1.py:1732–1750`

**TF1 `568e1ba29`: não.** O diff fornecido unifica a leitura de pouso vigente no HEAD para `FIM DA OBRA` e `OBRA PARADA` nos ramos (a)/(c), com os respectivos selos. É outra pergunta do mesmo juiz. O RELATO identifica o commit na cópia tf1. A presença do commit no histórico da main fica [nao verificado]; na cópia de leitura, os dois ramos de `paradas()` ainda consultam o BACKLOG. `x_tf1.txt:3–12`, `app/docs/RELATO.md:419–423`, `bin/rc_sem_colher.py:639–663`

## As quatro divergências das 19:53 e a lei

1. **RED, mutantes e inteira já passam.** A observação segue correta. O V3 já a incorporou, portanto esse ponto deixou de ser divergência do texto novo. Executar o passo mecânico cabe à ACORDA. Conferir o motivo do RED e a mordida do mutante continua no RED-CERTO da sessão. `x_aval.txt:1`, `bin/acorda.py:85–89`, `.claude/skills/codex-e-agentes/SKILL.md:21–28`
2. **Triagem continua ausente como tipo de elo.** Cabe leitura Codex que devolve achados e sugestão de classe, motivo e destino, inclusive como parte da pré-verificação. O Code confere, aceita e grava pela porta de triagem. `--triagem` escreve na trilha e atualiza o estado do B3. O pré-verificador Codex em mão única cabe no rito e antecede a inteira e o Opus final. O final continua obrigatório nesse caso. `bin/acorda.py:85–105`, `bin/codex_pergunta.sh:579–582`, `bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:35–57`, `CLAUDE.md:171–174`, `app/docs/PROMPTS.md:3420`
3. **A cabeça ainda escapa da classificação.** A porta F1 põe RED ali. O leitor geral e a colheita aceitam um plano cuja cabeça é só um caminho. A exigência de parada em qualquer obra precisa valer desde a cabeça, incluindo planos legados. `bin/acorda.py:64–73`, `bin/acorda.py:93–105`, `bin/codex_pergunta.sh:579–594`, `bin/colher_rc.py:104–113`, `CLAUDE.md:189–192`
4. **O rótulo ainda pode encobrir escrita.** A ACORDA entrega o lançador ao Bash. Um `verificador` com `--sonda` pode chegar ao envelope que executa `ALTER ROLE` e `GRANT` antes do sandbox de leitura. A lei já exige preservar a fronteira de produção e dinheiro. O selo precisa provar a rota executada, inclusive na cabeça. Execução desse caso em produção: [nao verificado]. `bin/acorda.py:195–200`, `bin/codex_pergunta.sh:877–884`, `bin/codex_pergunta.sh:1088`, `bin/sonda_leitura.sh:140–164`, `CLAUDE.md:152–154`, `app/docs/LEIS.md:149`

A frase «divergência volta ao chat» também precisa de correção. O Code confere e registra a solução já dada pela lei no RELATO. Sobe ao Ronald a lacuna real, com as candidatas lidas. Quando a guarda de aval se aplicar, o texto corrigido leva reconferência verde e recibo próprios. O recibo das 20:29 corresponde ao aval anterior. `x_aval.txt:1`, `CLAUDE.md:193–225`, `app/docs/LEIS.md:140`, `app/docs/RELATO.md:5841–5845`, `app/docs/RELATO.md:5859`

## Quem constrói e o limite do wrapper

| Arquivo | Mão |
|---|---|
| `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` e eventual ajuste em `bin/colher_rc.py` | **Codex construtor**, em cópia. São `bin/` comum. O Code confere. `CLAUDE.md:274–283`, `bin/codex_pergunta.sh:297–302` |
| `bin/tests/test_rito.sh`, `bin/tests/test_colher_rc.sh` | **Codex** pelo conteúdo atual. Se o diff passar a nomear item da fechada, cai na pétrea. O selo do rito já protege a chamada direta pela sessão. `bin/tests/test_rito.sh:124–159`, `bin/tests/test_colher_rc.sh:273–282`, `bin/codex_pergunta.sh:294–302` |
| `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_codex_pergunta.sh` | **Pétrea**. O selo da ACORDA já exige que o verificador em mão única pare, então precisa mudar nesta fatia. Em obra pétrea nova pós-0950, a cláusula entrega esses selos ao Codex **após** a habilitação da guarda. A cópia ainda os recusa. Obra pétrea anterior segue com Opus construtor. Em ambos os casos, Opus final completo e `APROVA-DIFF` da árvore do pouso. `bin/tests/test_acorda.sh:60–69`, `bin/tests/test_acorda.sh:750–794`, `bin/tests/test_rc_sem_colher.sh:3–14`, `bin/tests/test_codex_pergunta.sh:16`, `bin/codex_pergunta.sh:347–366`, `CLAUDE.md:293–307`, `app/docs/CORTES.md:681–682`, `app/docs/BACKLOG.md:3348` |
| `app/config/crons.py` | **Opus** se houver mudança. A fatia usa o cron já declarado. `CLAUDE.md:279–283`, `app/config/crons.py:345–347` |

A fatia cabe com o wrapper atual **se «triagem» for leitura no passo `verificador` e a sessão passar a cadeia nas aberturas Codex**. Um token `triagem=` próprio na entrada `--encadeia` exige mudar o wrapper. Obrigar também chamadas diretas que omitam a opção exige uma regra na porta comum ou adesão comprovada de todos os chamadores. A abertura Opus segue o rito próprio da sessão. O corte de 300.000 bytes fica registrado, sem construtor e sem data. `bin/codex_pergunta.sh:117–121`, `bin/codex_pergunta.sh:570–594`, `bin/codex_pergunta.sh:884`, `CLAUDE.md:241–249`, `app/docs/PROMPTS.md:3915`

## Brief mínimo da fatia 1, condicionado à reconferência

### CENSO FECHADO

leitores:

- `bin/acorda.py:93` · seleção de cabeça e elos; `bin/acorda.py:233` · despacho
- `bin/rc_sem_colher.py:271` · recibos; `bin/rc_sem_colher.py:557` · plano colhido; `bin/rc_sem_colher.py:587` · `SEM PROXIMA`; `bin/rc_sem_colher.py:650` · `OBRA PARADA`
- `bin/colher_rc.py:109` · candidato; `bin/colher_rc.py:120` · versão instalada; `bin/codex_pergunta.sh:607` · plano existente
- `bin/disjuntor.py:3929` · espera; `bin/rito.py:86` · estado; `bin/rito.py:94` · espera; `bin/suite.sh:420` · SHA, pausa e geração
- `bin/tests/test_rito.sh:129`, `bin/tests/test_colher_rc.sh:273`, `bin/tests/test_acorda.sh:723`, `bin/tests/test_rc_sem_colher.sh:1079`, `bin/tests/test_codex_pergunta.sh:16` · selos

escritores:

- `bin/codex_pergunta.sh:599` · `PROXIMO.md` F1; `bin/colher_rc.py:163` · `PROXIMO.md` pela colheita
- `bin/colher_rc.py:168` · marca V6; `app/docs/MODO-CHAT-CODEX.md:24` · lançador da sessão; `app/docs/MODO-CHAT-CODEX.md:28` · recibo da etapa
- `bin/acorda.py:109` · `disparos.tsv`; `bin/pausar.sh:74` · pausa e geração; `bin/disjuntor.py:1624` · aceite registrado pela sessão

decisoes:

1. **Armação na abertura Codex.** A sessão entrega `--encadeia` com lançadores preparados também na rota direta. `rito.py` só prepara o comando, quando usado. `NAO armou` devolve à sessão mesmo se o wrapper sair com zero. `bin/rito.py:70–83`, `app/docs/MODO-CHAT-CODEX.md:24–30`, `bin/codex_pergunta.sh:1185–1194`
2. **Janela por elo comprovado.** Preservar a janela de publicação da cabeça. Para elos posteriores, usar o verde fresco do predecessor comprovado na mesma versão do plano. Ambos os leitores aplicam a mesma regra. `bin/rc_sem_colher.py:351–410`, `bin/acorda.py:233–245`
3. **Plano abandonado, pausa e repetição.** Recusar identidade vencida, rc velho ou alheio, geração anterior e paralisação vigente. Preservar reserva e consumo pelo par. Sob a trava, passagem repetida ou concorrente produz um único `LANCADO`. `bin/rc_sem_colher.py:287–309`, `bin/rc_sem_colher.py:386–397`, `bin/acorda.py:215–245`, `bin/pausar.sh:74–89`, `bin/hook_stop_fila1.py:1732–1750`
4. **Só executar rotas mecânicas autorizadas.** Conferir a rota efetiva desde a cabeça e aceitar a pré-verificação e a recomendação de triagem em mão única. Preservar RED-CERTO e a conferência do laudo na sessão. Parar em construtor, Opus, pouso, deploy, apply, export e `!`, inclusive se o lançador vier com rótulo permitido. `bin/acorda.py:85–105`, `bin/acorda.py:195–200`, `.claude/skills/codex-e-agentes/SKILL.md:21–28`, `.claude/skills/cura-e-selos/SKILL.md:38–57`

### ARQUIVOS

`bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` e os selos `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_rito.sh`. A colheita e o wrapper entram como controles de integração pelas portas atuais. A adoção do argumento no `lanca.sh` da sessão é parte da entrega operacional. Escopo em `bin/`, com os escritores e o cron existentes. `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:399–410`, `bin/rito.py:70–83`, `bin/colher_rc.py:104–124`, `bin/tests/test_acorda.sh:750–794`, `bin/tests/test_rc_sem_colher.sh:1440–1444`, `app/config/crons.py:345–347`, `x_aval.txt:1`

### RED e mutantes

| Decisão | RED | Um mutante |
|---|---|---|
| 1 | Abrir pelo rito e pelo `lanca.sh` direto. Em ambas as rotas, provar plano armado após entrega limpa e devolução se `NAO armou` vier com rc 0. | Omitir `--encadeia` na rota direta. `bin/rito.py:70–83`, `app/docs/MODO-CHAT-CODEX.md:24–30`, `bin/codex_pergunta.sh:1185–1194` |
| 2 | Predecessor leva 270 s e, em outro caso, 704 s. Ao sair verde, o vigia vê pendência e a ACORDA lança o próximo dentro da janela. Aos 180 s **desde o verde**, sem despacho, os dois devolvem. | Usar o `mtime` original do plano para todos os elos. `bin/rc_sem_colher.py:399–410`, `bin/acorda.py:233–245` |
| 3 | Plano abandonado com rc velho ou recém-refeito, par/SHA errado e obra pausada ficam em zero. No controle ativo, duas passagens concorrentes produzem um único `LANCADO`. | Renovar a janela por qualquer `r.rc` verde com `mtime` novo. `bin/rc_sem_colher.py:287–309`, `bin/rc_sem_colher.py:386–410`, `bin/acorda.py:215–245`, `bin/pausar.sh:74–89` |
| 4 | Sete casos separados, **construtor, Opus, pouso, deploy, apply, export e `!`**, cada um na cabeça e depois de rc verde. Zero `LANCADO` para o proibido, inclusive disfarçado, e devolução à sessão. Controles: pré-verificador em mão única lança, `--sonda` para e leitura de triagem deixa a trilha do B3 intacta. | Validar só os elos posteriores, pulando a cabeça. `bin/acorda.py:93–105`, `bin/acorda.py:195–200`, `bin/disjuntor.py:1603–1628`, `bin/tests/test_acorda.sh:750–794` |

**Para `LANCADO > 0` real**, falta uma volta elegível de mão única, com a sessão usando a rota armada, lançadores preparados, SHA e recibo verde da mesma volta, cron efetivamente rodando, vaga e pista disponíveis. O aceite é observar no vercode o `LANCADO` dessa obra, identificar a linha e a hora na trilha, conferir a devolução antes de qualquer passo proibido e registrar no RELATO. A medida antes/depois do veraval fica em janela comparável de `COLHE-AUTO`: o antes registrado é 276 turnos e 1,208 ponto percentual de cota, abrangendo todo o trabalho das janelas. Execução dos REDs, uso no host, primeiro efeito e medida depois: [nao verificado]. `bin/codex_pergunta.sh:1054–1066`, `bin/acorda.py:233–245`, `app/config/crons.py:345–347`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `app/docs/RELATO.md:5834`, `app/docs/RELATO.md:5844–5845`, `x_aval.txt:1`

_3448 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
