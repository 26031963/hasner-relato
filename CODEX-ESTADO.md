# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 20:27** · publicado em **13/12/2026 20:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 20:27 · sessao c4a724dcbd0a · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: qual é o impacto em HE, noturno e banco nas competências 11 e 12 com o recorte B? | onde: app/folha/porta_export.py:420

A cópia põe `grupo_he` nos períodos da apuração por jornada e a folha trata a presença desse campo como **HE não medida**. A condição da folha olha só mês e ano. No motor, o agrupamento admite `Motor12x36` e `Motor12x36ComEscala` antes de consultar a versão. O aval B limita a mudança de número a `Motor12x36ComEscala`, ciclo `12x36`, da competência `2026-11` em diante. A lei de 23/11 e o C9 do Partido e do Comercial vão para a fatia 2. `app/ponto/motor_calculo_v2.py:2766,3331–3345` · `app/folha/porta_export.py:388–424,669–693,789–798` · `x_aval_b_2005.txt:1`

### Destino dos itens do diff

**Fica** indica o delta necessário ao recorte. **Volta à main** restaura o comportamento anterior mostrado no lado `-` do anexo. **Sai** retira um acréscimo da raia ou o deslocamento que só o acompanha. Nas linhas que ficam, a porta é a decisão da HE por jornada no motor, com **classe exata + ciclo + versão da competência**. A cópia já tem a consulta da versão e o horizonte, mas ainda não reúne os três critérios no caminho de cálculo. As referências a linhas antigas identificam trechos removidos pelo diff. `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:2766,2889–2896,3331–3345` · `app/ponto/services/cartorio.py:163–166,286–307`

| Arquivo e item | Mudança da raia | Destino e obrigação, quando fica | Chamadores ou leitores verificados |
|---|---|---|---|
| `app/core/medida_turno_do_par.py:261` `_gap` | Troca a propagação por nome por dependências entre escritas para detectar herança de `_prev_dj`. | Volta à main. | `app/core/medida_turno_do_par.py:431` |
| `app/core/medida_turno_do_par.py:292` na main, `_gap.source` | Remove o leitor legado de aliases. | Volta à main com `_gap`. | `_gap`, lado `-` do hunk em `app/core/medida_turno_do_par.py:287` na main. |
| `app/core/medida_turno_do_par.py:302` `_gap.position` | Introduz ordenação de escritas por linha e coluna. | Sai. | `app/core/medida_turno_do_par.py:312` |
| `app/core/medida_turno_do_par.py:305` `_gap.reads` | Resolve origens pela escrita anterior, com leitura conservadora quando ela falta. | Sai. | `app/core/medida_turno_do_par.py:319` |
| `app/core/regua_cct.py:428` `get_motor_cct` | Captura a empresa e injeta o leitor da versão de HE com a CCT ligada ou desligada. | Fica a alimentação da versão da competência para a HE por jornada, consumida na porta do motor. A seleção de classe e a regra da CCT seguem a main. `app/core/regua_cct.py:457–484` · `app/ponto/motor_calculo_v2.py:2766,3331–3345,4040–4119` | Mensal `app/ponto/services/fechamento.py:959,1051`, espelho `app/ponto/services/espelho.py:1088`, calculador `app/ponto/calculador/alimentacao.py:459`, chamados `app/chamados/juizes.py:2250`. |
| `app/core/regua_cct.py:437` `get_motor_cct.versao_he_para` | Fecha sobre a empresa e resolve por dia a versão de apuração. | Fica para usar a competência da empresa no mesmo caminho da HE por jornada. `app/ponto/services/cartorio.py:302–307` · `app/ponto/motor_calculo_v2.py:3333` | `app/core/regua_cct.py:463,484` · `app/ponto/motor_calculo_v2.py:917,3333` |
| `app/core/regua_cct.py:438` import de `versao_para` | Liga a fábrica ao leitor de versão do cartório. | Fica como dependência da versão usada na porta da HE. `app/core/regua_cct.py:439` · `app/ponto/motor_calculo_v2.py:3333` | `app/core/regua_cct.py:439` |
| `app/escala/utils.py:315` `_celula_do_marco` | Recebe a ocorrência inteira e publica identidade da batida e, opcionalmente, instante ISO. | Volta à main. | `app/escala/utils.py:663,709,2209` · `app/ponto/services/cartorio.py:751,764` |
| `app/escala/utils.py:332` import de `identidade_da_batida` | Liga a célula ao identificador interno da batida. | Sai. | `app/escala/utils.py:334` |
| `app/escala/utils.py:625` `_match_marcos` | Usa `Ellipsis` para distinguir o modo legado do modo que publica instante e recebe o veredito de cadastro. | Volta à main. | `app/escala/utils.py:448,830,1810,1861` · `app/chamados/detector_anomalias.py:200` · `app/ponto/motor_calculo_v2.py:3506` |
| `app/escala/utils.py:1417` `montar_grade_prevista_periodo_por_turno` | Passa a batida inteira ao reassentar uma órfã na célula. | Volta à main. | Sítio alterado `app/escala/utils.py:2209`; demais chamadores [nao verificado]. |
| `app/folha/export.py:1439` `avisos_de_apuracao` | Decodifica o prefixo e a data do aviso mensal em registros para a medição. | Sai. | `app/folha/porta_export.py:593,676` |
| `app/folha/export.py:1441` import de `datetime` | Alimenta o parser da data do aviso. | Sai. | `app/folha/export.py:1453` |
| `app/folha/export.py:1443` import de `VereditoAusente` | Fornece ao parser o prefixo do aviso. | Sai. | `app/folha/export.py:1445` |
| `app/folha/export.py:1460` `motivos_retencao_espelho` | Acrescenta aos motivos da célula os avisos de apuração do mensal. | Volta à main. | `app/folha/export.py:1084–1089` |
| `app/folha/export.py:1467` import de `VereditoAusente` | Fornece o prefixo que passa a participar da retenção. | Sai. | `app/folha/export.py:1469–1471` |
| `app/folha/management/commands/regerar_txt_dominio.py:32` `_publicar_novo` | Extrai a escrita do arquivo `NOVO` e da mensagem de saída. | Sai. | `app/folha/management/commands/regerar_txt_dominio.py:124,157` |
| `app/folha/management/commands/regerar_txt_dominio.py:49` `Command.handle` | Confere emissões, adquire travas por lote e adia os arquivos `NOVO` nas competências sujeitas à medição. | Volta à main. | Entrada do comando `app/folha/management/commands/regerar_txt_dominio.py:38,49` · `app/config/crons.py:1106`. |
| `app/folha/management/commands/regerar_txt_dominio.py:56` import de `folha.porta_export` | Traz a exceção, a conferência e o corte por competência. | Sai. | `app/folha/management/commands/regerar_txt_dominio.py:70,84–86,140–151` |
| `app/folha/models.py:174` `ExportacaoDominio.registrar` | Confere a porta antes de calcular o hash e registrar o TXT. | Volta à main. | `app/folha/views.py:276` · `app/folha/management/commands/regerar_txt_dominio.py:138` |
| `app/folha/models.py:177` import de `conferir_nova_emissao` | Liga o registrador ao novo bloqueio. | Sai. | `app/folha/models.py:179` |
| `app/folha/porta_export.py:319` `he_acima_do_teto_por_dia` | Exige base publicada e pula o dia inteiro se faltar base em um dos períodos. | Volta à main. | `app/folha/porta_export.py:687` |
| `app/folha/porta_export.py:342` import de `ponto.motor_calculo_v2` | Retira `_trabalhado_da_base_da_he` e mantém `dobra_sem_o_suprimido`. | Volta à main com o leitor legado da base. | `app/folha/porta_export.py:352–373` · lado `-` do hunk em `app/folha/porta_export.py:338` na main. |
| `app/folha/porta_export.py:381` `MEDICAO_PAR_VIGENTE` | Introduz o selo `PAR-PELO-TURNO-v5.1`. | Sai. | `app/folha/porta_export.py:797,1000,1503` |
| `app/folha/porta_export.py:384` `EmissaoTxtRecusada` | Cria a exceção específica da nova conferência de emissão. | Sai. | `app/folha/porta_export.py:395` · `app/folha/views.py:154` · `app/folha/management/commands/regerar_txt_dominio.py:85,140,150` |
| `app/folha/porta_export.py:388` `exige_medicao_par` | Exige a nova medição pela competência, sem consultar o motor. | Sai. | `app/folha/porta_export.py:394,470,890,1502` · `app/folha/management/commands/regerar_txt_dominio.py:70` |
| `app/folha/porta_export.py:392` `conferir_nova_emissao` | Aplica a conferência da porta a entradas diretas de emissão. | Sai. | `app/folha/models.py:179` · `app/folha/management/commands/regerar_txt_dominio.py:84,149` |
| `app/folha/porta_export.py:398` `_teto_he_sem_medicao` | Marca como não medidos, entre outros, feriado, C9, HE agrupada, noturno reduzido e dobra. | Sai. | `app/folha/porta_export.py:675` |
| `app/folha/porta_export.py:400` import de `ponto.calculador.nucleo` em `_teto_he_sem_medicao` | Lê trabalho e folga e captura resultado sem períodos. | Sai. | `app/folha/porta_export.py:409–411` |
| `app/folha/porta_export.py:401` import de `VereditoAusente` | Inclui os dias da anomalia na lista de não medidos. | Sai. | `app/folha/porta_export.py:405` |
| `app/folha/porta_export.py:427` `medir` | Cruza avisos de retirados e períodos publicados, filtra dias da testemunha e soma os não medidos a `falhas`. | Volta à main. | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` |
| `app/folha/porta_export.py:439` import de `CelulaDia` | Troca o alias `_CelulaInv` pelo nome direto na testemunha movida. | Volta à main. | `app/folha/porta_export.py:685` |
| `app/folha/porta_export.py:440` import de `escala.utils` | Consolida os imports de previsto e intervalo e retira os aliases da testemunha anterior. | Volta à main. | `app/folha/porta_export.py:689–690` |
| `app/folha/porta_export.py:441` import de `folha.export` | Acrescenta o parser de avisos à classificação já usada. | Volta à main. | `app/folha/porta_export.py:585,593,676` |
| `app/folha/porta_export.py:442` import de `ponto.calculador.nucleo` em `medir` | Passa a ler os períodos da testemunha pelo leitor comum e a tratar ausência do resultado. | Sai desse sítio. | `app/folha/porta_export.py:679–681` |
| `app/folha/porta_export.py:872` `lavrar` | Grava no carimbo o selo da PAR e a lista de não medidos. | Volta à main. | `app/folha/porta_export.py:1385` |
| `app/folha/porta_export.py:917` `conferir` | Exibe a quantidade de casos sem HE medida e até oito ocorrências. | Volta à main. | `app/folha/porta_export.py:394,1547` |
| `app/folha/porta_export.py:985` `lavrar_verde_para_teste` | Acrescenta ao carimbo de teste o selo e uma lista vazia. | Volta à main. | O helper chama `concluir` em `app/folha/porta_export.py:998`; chamadores de teste [nao verificado]. |
| `app/folha/porta_export.py:1466` `estado_da_porta` | Recusa carimbo de valor zero se faltar o selo ou a lista vazia. | Volta à main. | `app/folha/porta_export.py:926,1525,1542` |
| `app/folha/views.py:105` `gerar_dominio_txt` | Extrai o corpo transacional e captura a recusa do registrador. | Volta à main. | `app/folha/urls.py:21` |
| `app/folha/views.py:133` import de `folha.porta_export` | Acrescenta `EmissaoTxtRecusada` ao import da porta já usada pela tela. | Volta à main. | `app/folha/views.py:136,154` |
| `app/folha/views.py:155` import de `resposta_acao` | Alimenta a resposta do novo `except`. | Sai desse sítio. | `app/folha/views.py:157` |
| `app/folha/views.py:156` import de `reverse` | Resolve a rota de volta no novo `except`. | Sai desse sítio. | `app/folha/views.py:157` |
| `app/folha/views.py:160` `_gerar_txt_conferido` | Move montagem, aprovações, auditoria, registro e resposta para dentro do helper. | Sai, com o corpo legado de volta em `gerar_dominio_txt`. | `app/folha/views.py:153` |
| `app/ponto/adaptador_motor.py:1` docstring | Substitui a descrição do trio legado pela descrição curta de transporte. | Volta à main. | Contrato consumido em `app/ponto/motor_calculo_v2.py:608–615`. |
| `app/ponto/adaptador_motor.py:3` import de `ponto.turnos` | Traz identidade, blocos e pausas ao módulo e antecipa o import de `intervalos_do_turno`. | Volta à main. | `app/ponto/adaptador_motor.py:29,61,109,130,145,153` |
| `app/ponto/adaptador_motor.py:22` `ParDoTurno` | Introduz uma tupla de pontas com identidade e origem. | Sai do recorte inventariado. Dependência dessa classe para calcular HE sobre os pares legados [nao verificado]. | `app/ponto/adaptador_motor.py:62–64,129,154,191` |
| `app/ponto/adaptador_motor.py:27` `ParDoTurno.__new__` | Guarda as duas horas, as identidades das marcas e a origem. | Sai com a classe. | `app/ponto/adaptador_motor.py:62–64,129,154,191` |
| `app/ponto/adaptador_motor.py:35` `_PeriodosComAta.__init__` | Troca `entradas_recusadas` por mapas de pares, vãos, fragmentos e fechos. | Volta à main. | `app/ponto/adaptador_motor.py:81` |
| `app/ponto/adaptador_motor.py:46` `_PeriodosComAta.descartar` | Exclui o candidato dos períodos, fechos, mapas e pausas pela identidade. | Sai. | `app/ponto/motor_calculo_v2.py:782,2714` |
| `app/ponto/adaptador_motor.py:56` `PeriodosDoMotor` | Nomeia o tipo do novo trio. | Sai com o contrato novo. | `app/ponto/adaptador_motor.py:74` · `app/ponto/motor_calculo_v2.py:608,3202,3943` |
| `app/ponto/adaptador_motor.py:59` `_blocos_julgados` | Abre um bloco em cada pausa marcada. | Sai. | `app/ponto/adaptador_motor.py:121,135,178` |
| `app/ponto/adaptador_motor.py:67` `_fragmento_contido` | Confere contenção e identidade nas pontas coincidentes. | Sai. | `app/ponto/adaptador_motor.py:181` |
| `app/ponto/adaptador_motor.py:74` `periodos_de_turnos` | Troca o trio por listas e mapas por identidade, com uma segunda receita, C9 e seleção de blocos. | Volta à main. | `app/ponto/motor_calculo_v2.py:613` |
| `app/ponto/adaptador_motor.py:76` import de `timezone` | Troca o alias `_tz` usado pelas mensagens. | Volta à main. | `app/ponto/adaptador_motor.py:114` |
| `app/ponto/adaptador_motor.py:90` `periodos_de_turnos.registrar` | Liga o par ao turno e à pausa pela identidade. | Sai. | `app/ponto/adaptador_motor.py:134,152,155,188` |
| `app/ponto/adaptador_motor.py:94` `periodos_de_turnos.acrescentar` | Deduplica os candidatos pela identidade. | Sai. | `app/ponto/adaptador_motor.py:146,160,166,168,189,192` |
| `app/ponto/adaptador_motor.py:99` `periodos_de_turnos.pergunta` | Deduplica avisos de abertura ou orfandade pela identidade da marca. | Sai. | `app/ponto/adaptador_motor.py:127,163,174` |
| `app/ponto/calculador/alimentacao.py:35` `pausas_descontadas_do_motor` | Prefere as pausas marcadas como descontadas na partição. | Volta à main. | `app/ponto/calculador/alimentacao.py:141` · `app/ponto/calculador/periodo.py:753` |
| `app/ponto/calculador/alimentacao.py:44` `segmentos_do_motor` | Troca o reconhecimento do bloqueio e trata base que termina na saída ou depois dela como integral. | Volta à main. | `app/ponto/calculador/alimentacao.py:327` |
| `app/ponto/calculador/alimentacao.py:412` `_HE_DO_MOTOR` | Mapeia rubricas da sombra aos campos de HE para C9 autorizado ou retido. | Sai. | `app/ponto/calculador/alimentacao.py:628,663` |
| `app/ponto/calculador/alimentacao.py:421` `rubricas_por_dia` | Troca a visita aos bloqueados, suprime pontualidade no L-084 e reaproveita HE e intra de C9. | Volta à main. | `app/ponto/services/fechamento.py:1535` · `app/ponto/management/commands/diff_calculador.py:416` |
| `app/ponto/calculador/alimentacao.py:449` import de `ponto.calculador.nucleo` | Acrescenta `periodos_do_resultado` para indexar estados e trabalho por dia. | Volta à main. | `app/ponto/calculador/alimentacao.py:546,569` |
| `app/ponto/calculador/periodo.py:159` import de `ponto.motor_calculo_v2` | Troca `MotorBase` e o leitor legado da base por `localizar` e helpers locais. | Volta à main. | `app/ponto/calculador/periodo.py:295,760,846` · lado `-` do hunk em `app/ponto/calculador/periodo.py:156` na main. |
| `app/ponto/calculador/periodo.py:287` `_trabalhado_da_base_da_he` | Passa a ler localmente a base publicada ou o trabalhado. | Sai desse módulo com a volta do import legado. | `app/ponto/calculador/periodo.py:846` |
| `app/ponto/calculador/periodo.py:294` `_intra_real` | Recalcula localmente a duração das pausas. | Sai. | `app/ponto/calculador/periodo.py:760` |
| `app/ponto/calculador/periodo.py:550` `reler` | Conserva publicações de partição e dobra e limita a redistribuição de HE aos períodos normais. | Volta à main. | Chamador de produção [nao verificado]. |
| `app/ponto/calculador/regras.py:391` `_noturna_da_dobra_cheia` | Usa noturno de relógio e trabalhado já publicados quando há partição. | Volta à main. | `app/ponto/calculador/regras.py:419,437,449,451` |
| `app/ponto/calculador/regras.py:400` `particionar_ft` | Dá precedência à partição ao separar a noturna da dobra de feriado. | Volta à main, inclusive no a6. | `app/ponto/services/fechamento.py:1233` · `app/ponto/management/commands/diff_calculador.py:160` · `x_aval.txt:2` |
| `app/ponto/calculador/regras.py:684` `do_dia` | Aceita intra e HE publicadas e, quando vem HE de C9, pula a recomposição da faixa e do split noturno. | Volta à main. | `app/ponto/calculador/alimentacao.py:629` |
| `app/ponto/calculador/regras.py:950` import de `he_noturna` | Move o import para o ramo que ainda calcula o split. | Volta ao ramo legado com `do_dia`. | `app/ponto/calculador/regras.py:960` |
| `app/ponto/janela_he.py:20` `marco_no_dia` | Altera a docstring sobre a origem do dia. | Volta o texto da main. | `app/ponto/janela_he.py:56,66,121,177` · `app/ponto/motor_calculo_v2.py:1866,1993,2036,2475` |
| `app/ponto/janela_he.py:72` `dentro_da_janela` | Atualiza na docstring a lista de leitores do limiar. | Volta o texto da main. | `app/ponto/janela_he.py:127,183,306` |
| `app/ponto/janela_he.py:82` `minutos_fora_da_extra` | Retira da docstring a referência ao montador legado. | Volta o texto da main. | `app/ponto/janela_he.py:126,182,305` |
| `app/ponto/janela_he.py:144` `saida_efetiva` | Recebe `entrada` e permite classificar após meia-noite o par que começou no marco efetivo ou depois dele. | Volta à main. | `app/ponto/motor_calculo_v2.py:1990–1998` |
| `app/ponto/janela_he.py:192` `minutos_inteiros` | Introduz arredondamento para as novas medidas de ponta e recorte. | Sai. | `app/ponto/motor_calculo_v2.py:1183,2150,2156` |
| `app/ponto/janela_he.py:197` `pendencias_dos_pares_por_dia` | Lê avisos ou pendências publicados no par, pelo dia julgado. | Sai. | `app/ponto/services/espelho.py:419` |
| `app/ponto/janela_he.py:199` import de `periodos_do_resultado` | Alimenta a leitura das pendências por par. | Sai desse sítio. | `app/ponto/janela_he.py:202` |
| `app/ponto/janela_he.py:210` `recortes_da_janela_por_dia` | Troca a diferença entre pontas pela publicação do motor e acrescenta chave por identidade e instante. | Volta à main. | `app/ponto/services/espelho.py:394,420` |
| `app/ponto/janela_he.py:235` `ponta_recortada` | Acrescenta casamento pela identidade do par e pelo instante. | Volta à main. | `app/ponto/janela_he.py:317` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:34` `Command.handle` | Alimenta a versão de HE na chamada direta à fábrica. | Fica a alimentação do vigia para medir o 12x36 atual com a versão da competência, sob a mesma decisão do motor. `app/ponto/management/commands/vigiar_motor_autoridade.py:58–61` · `app/ponto/motor_calculo_v2.py:2766,3333` · `x_aval.txt:4` | `app/config/crons.py:644` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:39` import de `versao_para` | Dá ao vigia a mesma fonte da versão de HE. | Fica com a alimentação do vigia e a mesma porta de HE. `app/ponto/management/commands/vigiar_motor_autoridade.py:59` · `app/ponto/motor_calculo_v2.py:3333` | `app/ponto/management/commands/vigiar_motor_autoridade.py:59` |
| `app/ponto/services/cartorio.py:32` import de `VERSAO_HE_POR_JORNADA` | Traz o identificador da regra de HE à declaração de horizontes. | Fica para declarar a versão que a porta da HE consulta. `app/ponto/services/cartorio.py:163–166,306` · `app/ponto/motor_calculo_v2.py:3334` | `app/ponto/services/cartorio.py:165,306` |
| `app/ponto/services/cartorio.py:163` `REGRA_VERSOES` | Acrescenta a versão de HE com horizonte `2026-11` ao lado da versão da razão da sobra. | Fica para o corte por competência da HE por jornada. `app/docs/PROMPTS.md:3840` · `app/ponto/motor_calculo_v2.py:3333–3341` | `app/ponto/services/cartorio.py:281,300–307` |
| `app/ponto/services/cartorio.py:286` `versao_para` | Separa a versão de apuração da versão da ata pelo argumento `assunto`. | Fica para resolver a competência pela janela da empresa e alimentar a porta da HE. O assunto padrão exclui a versão nova. `app/ponto/services/cartorio.py:302–307` · `app/ponto/janelas.py:72–75` · `app/ponto/motor_calculo_v2.py:3333` | `app/core/regua_cct.py:439` · `app/ponto/management/commands/vigiar_motor_autoridade.py:59` · leitores da ata `app/ponto/services/cartorio.py:1236,1403`. |
| `app/ponto/services/car

[truncado em 20000 de 50548 caracteres]

## 13/12 20:26 · sessao f15127ea297d · PAR-PELO-TURNO · leitura · origem=Code



## 13/12 20:26 · sessao f15127ea297d · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: a comparação por motor e competência confirma zero fora do 12x36 atual desde 2026-11? | onde: app/ponto/motor_calculo_v2.py:2766

A porta atual deixa passar `Motor12x36` além de `Motor12x36ComEscala`. Ela testa o ciclo no mensal e só consulta a versão ao calcular o excedente, depois de o pareamento, a janela, a partição e o C9 já terem afetado o resultado. Mesmo na versão anterior, o ramo por par já usa a base e a regra de ponta autorizada da raia. `app/ponto/motor_calculo_v2.py:2701` · `app/ponto/motor_calculo_v2.py:2766` · `app/ponto/motor_calculo_v2.py:2881` · `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331`

O destino abaixo aplica o aval B. A HE por jornada desconta o previsto uma vez e publica as faixas e o reflexo no DSR para `Motor12x36ComEscala`, ciclo `12x36`, desde a competência `2026-11`. O mesmo C9 do juiz chega aos leitores desse recorte conforme o DESENHO. A lei de 23/11 e o C9 do Partido e do Comercial ficam na fatia 2. A6 segue a main. Os oito casos das competências 08–10 seguem a regra antiga e vão como aviso ao DP. O aval veda regravar mensal, DiaPago, ata ou retrato de competência exportada ou paga. `x_aval_b_2005.txt:1` · `x_aval.txt:2` · `x_aval.txt:3` · `app/docs/BACKLOG.md:2426` · `app/docs/RELATO.md:133`

## Inventário

**M** = `app/ponto/motor_calculo_v2.py`. **H** numera os cabeçalhos `@@` do anexo em ordem. Para símbolos removidos, a linha em M aponta a vizinhança na cópia e o hunk contém o corpo antigo. Nas linhas **fica**, **porta HE** indica o recorte único de classe exata, ciclo e versão da competência. As duas partes dessa decisão estão hoje separadas entre o mensal e o excedente. A versão vem de `get_motor_cct` e da competência empresarial do dia julgado em `versao_para`. `x_diff_raia_motor.txt:1` · `M:2766` · `M:3331` · `app/core/regua_cct.py:437` · `app/ponto/services/cartorio.py:301`

| H | Arquivo e símbolo | Mudança da raia | Destino | Chamadores ou leitores |
|---|---|---|---|---|
| 1 | `M:16` `import logging` | Sobe o logging usado na apuração. | **Sai** do topo com a volta dos imports locais da main. | `M:1502`, `M:1659` |
| 1 | `M:17` `from contextlib import nullcontext` | Dá contexto vazio à leitura sem transação. | **Sai**. | `M:177` |
| 1 | `M:20` import de `dataclasses` | Acrescenta `replace` para reclassificar janela e trechos. | **Volta à main**. | `M:1741`, `M:1771`, `M:2026` |
| 1 | `M:21` import de `typing` | Troca `Tuple` por `TYPE_CHECKING`, conservando `List` e `Optional`. | **Fica** `TYPE_CHECKING` para a anotação do C9 recebido do juiz sob a porta HE. Volta `Tuple` nas assinaturas legadas. | `M:23`, `M:272` |
| 1 | `M:24` import de `PeriodosDoMotor` | Anota o retorno do adaptador novo. | **Volta à main** no contrato compartilhado. | `M:608`, `M:3183`, `M:3202`, `M:3360`, `M:3653`, `M:3944` |
| 1 | `M:25` import de `C9` | Anota o veredito no período. | **Fica** para tipar o transporte do mesmo C9 do juiz aos leitores sob a porta HE. | `M:272`, `M:2900` |
| 2 | `M:81` `_JanelaHE` | Substitui o dicionário da janela por um registro tipado com decisão. | **Sai** com o contrato novo da janela. | `M:1795`, `M:1884` |
| 3 | `M:105` `_uniao_de_trechos` | Une intervalos sobrepostos e contíguos. | **Sai** desta fatia. | `M:131`, `M:143` |
| 3 | `M:117` `_janelas_noturnas` | Gera e une janelas de relógio com prorrogação e limite de 26 h. | **Sai** desta fatia. | `M:136`, `M:142` |
| 3 | `M:134` `minutos_noturnos` | Mede a união das janelas onde a main somava os segmentos. | **Volta à main**. | `M:494`, `app/ponto/calculador/regras.py:85` |
| 3 | `M:140` `minutos_noturnos_dos_intervalos` | Troca a medida legada por interseção com a união dos trechos. | **Volta à main**. | `M:495`, `M:1162`, `M:2312`, `app/ponto/calculador/regras.py:442` |
| 3 | `M:145` `MAX_TURNO_MIN` | Remove a constante de 26 h do módulo. | **Volta à main**. | Chamador de execução [nao verificado]. O juiz tem teto próprio em `app/ponto/turnos.py:379`. |
| 3 | `M:148` `VereditoAusente` | Acrescenta anomalia estruturada para par, previsto ou decisão sem resposta. | **Sai**. Aplica-se a lista única ao DP do aval. | `M:2777`, `M:3171`, `app/ponto/services/fechamento.py:432`, `app/ponto/services/fechamento.py:983`, `app/folha/porta_export.py:405` |
| 3 | `M:151` `VereditoAusente.PREFIXO` | Padroniza o prefixo do novo aviso. | **Sai**. | `M:166`, `app/ponto/services/fechamento.py:1198`, `app/folha/export.py:1445`, `app/folha/export.py:1470` |
| 3 | `M:159` `VereditoAusente.__new__` | Anexa causa, dia, marcas e rótulo ao texto. | **Sai**. | `M:2777`, `M:3171` |
| 3 | `M:170` `VereditoAusente.__getnewargs__` | Expõe os argumentos de reconstrução do aviso. | **Sai**. | Chamador explícito [nao verificado]. |
| 3 | `M:174` `_savepoint_da_leitura` | Abre savepoint para a foto das decisões e a consulta ao previsto. | **Sai** com esse tratamento de leitura. | `M:1494`, `M:1636` |
| 3 | `M:175` import de `django.db.connection, transaction` | Alimenta o savepoint condicional. | **Sai**. | `M:177` |
| 3 | `M:181` `_PontaDoPar` | Registra batida, marco, lado, decisão e identidade da ponta. | **Sai** com a partição. | `M:1737`, `M:2036`, `M:2039` |
| 3 | `M:190` `_MedidaDaPonta` | Registra minutos medidos e pendentes por ponta. | **Sai** com a partição. | `M:285`, `M:2152` |
| 3 | `M:197` `TrechoDoPar` | Modela base, cauda, recorte e pausa por par. | **Sai** desta fatia. | `M:284`, `M:2099`, `app/ponto/calculador/alimentacao.py:38` |
| 3 | `M:211` `TrechoDoPar.bruto` | Mede a duração do trecho em segundos. | **Sai**. | `M:2103`, `M:2124` |
| 3 | `M:215` `TrechoDoPar.liberavel` | Zera a medida liberável de pausa julgada ou vão sem gozo. | **Sai**. | `M:1178`, `M:2133` |
| 4–6 | `M:220` `PeriodoCalculo` | Acrescenta identidade, C9, grupo de HE e campos de partição, intra, rubricas, pendência e banco. | **Fica** o transporte de identidade e do mesmo C9 para os leitores sob a porta HE. A base volta ao contrato da main. Saem os campos exclusivos da partição e o `grupo_he` usado para excluir medição na folha. | `M:2881`, `M:2900`, `M:3344`, `app/ponto/calculador/periodo.py:754`, `app/ponto/janela_he.py:204`, `app/folha/porta_export.py:415` |
| 6 | `M:295` `PeriodoCalculo.__post_init__` | Troca escrita e validação conjuntas por validação isolada mais permissiva. | **Volta à main**. | Construtores em `M:3215`, `M:3367`, `M:3658` |
| 6 | `M:299` `PeriodoCalculo.trechos_da_rubrica` | Projeta base e cauda autorizada da partição. | **Sai**. | `M:1178`, `M:1191`, `M:2185`, `M:3387` |
| 6 | `M:304` `PeriodoCalculo.minutos_da_rubrica` | Soma base e cauda autorizada e exige base publicada. | **Sai**. | `M:2179`, `M:3241`, `M:3534`, `M:3679`, `M:3750` | [nao verificado]
| 7 | `M:320` `_trabalhado_da_base_da_he` | Remove o leitor que usava o trabalhado quando a base era `None`. | **Volta à main**. | Corpos antigos de dobra e banco em H43 e H83. O homônimo de `app/ponto/calculador/periodo.py:287` é separado. |
| 8 | `M:325` `ResultadoMes` | Remove `dias_sem_previsto_fora_da_janela`. | **Volta à main**. | Escritor antigo do mensal em H66, `M:3164`. Demais leitores [nao verificado]. |
| 9–10 | `M:464` `he_noturna` | Acrescenta `trechos_extra` à medição do split de HE noturna. | **Volta à main**. O split recebe as novas faixas elegíveis pela chamada já existente. | `M:1196`, `app/ponto/calculador/regras.py:394`, `app/ponto/calculador/regras.py:950`. Chamador do argumento novo [nao verificado]. |
| 11 | `M:536` `_MarcosComPrevisao` | Acrescenta um mapa que consulta previsão sob demanda. | **Sai**. | `M:1025` |
| 11 | `M:539` `_MarcosComPrevisao.__init__` | Guarda o mapa e a função de previsão. | **Sai**. | `M:1025` |
| 11 | `M:543` `_MarcosComPrevisao.get` | Preenche a borda faltante ao primeiro acesso. | **Sai**. | `app/ponto/turnos.py:997`, `app/ponto/turnos.py:1253`, `app/ponto/turnos.py:1306` |
| 12 | `M:550` `turnos_via_autoridade` | Troca DNA direto por marcos suplementados e muda a projeção do Partido. | **Volta à main**. | `M:612`, `app/ponto/management/commands/aplicar_09_corte_b.py:143`, `app/ponto/management/commands/vigiar_motor_autoridade.py:67` |
| 12 | `M:563` import de `escala.utils.marcos_dna_periodo` em `turnos_via_autoridade` | Remove a leitura direta do DNA. | **Volta à main**. | Corpo antigo em H12. |
| 13 | `M:608` `_periodos_via_autoridade` | Passa a reaproveitar turnos julgados e a pedir adaptação especial ao Partido. | **Fica** o repasse do mesmo veredito C9 e do par do juiz sob a porta HE. A adaptação geral e a seleção do Partido voltam à main. | `M:3211`, `M:3364`, `M:3655`, `M:3946`, `app/ponto/adaptador_motor.py:74` |
| 14–18 | `M:617` `_periodos_pelo_marco` | Troca substituição por dia por escolha de identidade e sobreposição, exige veredito e muda o tratamento de falha da ata. | **Volta à main**. O transporte do veredito elegível vem pela chamada de H13. | `M:614` |
| 15 | `M:679` import de `ParDoTurno` | Passa a construir um par identificado no ramo da ata. | **Sai** desse ramo. | `M:725` |
| 15 | `M:680` import de `identidade_da_batida` no ramo da ata | Permite distinguir luzes e batidas por identidade. | **Sai** desse ramo. | `M:695`, `M:744`, `M:756` |
| 15–16, 18 | `M:687` `_periodos_pelo_marco._instante_real` | Remove a recuperação legada do instante cru das pontas e pausas. | **Volta à main**. | Corpos antigos em H16 e H18. |
| 15–17 | `M:687` `_periodos_pelo_marco.batida_da_luz` | Resolve a luz por minuto e tenta eliminar a batida vizinha da ponta oposta. | **Sai**. | `M:721`, `M:745` |
| 15 | `M:699` import local de `logging` no ramo da ata | Remove o log local junto com a captura da falha de `periodos_do_dia`. | **Volta à main**. | Corpo antigo em H15. |
| 19 | `M:848` `VERSAO_HE_POR_JORNADA` | Declara a versão 6 para a HE por jornada. | **Fica** como corte de competência da porta HE. | `M:3334`, `M:3341`, `app/ponto/services/cartorio.py:32`, `app/ponto/services/cartorio.py:165`, `app/ponto/services/cartorio.py:306` |
| 19 | `M:858` `MotorBase.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO` | Muda o comentário para incluir o Partido, com o literal ainda `True`. | **Volta à main** no comentário. O efeito do Partido está nos chamadores. | `M:1991`, `M:3373` |
| 20–23 | `M:866` `MotorBase.__init__` | Recebe o callback de versão e inicializa estados de falha, decisão, janela e cobertura da ata. | **Fica** o callback para a obrigação de HE por competência, lido na porta HE. Os demais estados novos saem com seus ramos. | `M:3333`, `M:4110`, `M:3939` |
| 24 | `M:994` `MotorBase._marcos_do_pareamento` | Combina DNA, marcos do dia, previsão e consulta à véspera. | **Sai**. | `M:570`, `M:1045` |
| 24 | `M:996` import de `marcos_dna_do_pareamento` | Alimenta o mapa novo de bordas. | **Sai** deste caminho. | `M:1002` |
| 24 | `M:1009` import de `vinculo_cobre_a_data` | Condiciona a previsão complementar à vigência. | **Sai** deste caminho. | `M:1012` |
| 24 | `M:1011` `_marcos_do_pareamento.prever` | Consulta a previsão e devolve a borda de um dia coberto. | **Sai**. | `M:1025`, `M:1027` |
| 24 | `M:1032` `MotorBase._turnos_do_juiz` | Muda a alimentação do juiz com novas bordas previstas e papéis da ata. | **Volta à main** na receita. O veredito do juiz continua sendo a fonte para o transporte elegível. | `M:2700`, `app/ponto/services/fechamento.py:373` |
| 24 | `M:1037` import de `ponto.turnos` em `_turnos_do_juiz` | Acrescenta `papel_por_minuto_da_ata`. | **Volta à main**. | `M:1054` |
| 24 | `M:1042` import de `marcos_dna_periodo` em `_turnos_do_juiz` | Remove a leitura de DNA da receita legada. | **Volta à main**. | Corpo antigo em H24. |
| 24 | `M:1057` `MotorBase._dia_do_turno` | Remove o mapa de dia do juiz por instante de entrada. | **Volta à main**. | Mensal antigo, H57 em `M:2697`. Demais chamadas legadas [nao verificado]. |
| 24 | `M:1059` `MotorBase.remover_duplicatas` | Ordena por instante e identidade e exige marca oposta retida estritamente entre instantes. | **Volta à main**. | `M:1049`, `M:2702` |
| 24 | `M:1067` import de `identidade_da_batida` na deduplicação | Alimenta o desempate e a ordem do filtro novo. | **Sai** desse caminho. | `M:1069` |
| 25 | `M:1089` `MotorBase._feriado_dobra_no_dia` | Acrescenta a guarda de dia não nulo. | **Volta à main**, inclusive no a6. | `M:1677`, `M:2042`, `app/ponto/calculador/regras.py:363`, `app/ponto/calculador/regras.py:428` |
| 25 | `M:1111` `MotorBase._dia_do_turno_do_par` | Troca a resposta por instante com degradação civil por consulta de identidade que pode devolver `None`. | **Volta à main**. | `M:1834`, `M:2064`, `M:2430`, `M:3235`, `M:3673` |
| 26 | `M:1145` `MotorBase.calcular_noturnas` | Remove a função que calculava relógio, descontava pausa e aplicava o fator legal. | **Volta à main**. | Escritor antigo em H26. |
| 26 | `M:1153` `MotorBase._noturno_dos_trechos` | Mede noturno dos trechos selecionados na partição do par. | **Sai**. | `M:1170`, `M:1182`, `M:2186`, `M:3387` |
| 26 | `M:1167` `MotorBase._escrever_noturnas` | Publica noturno pela partição e passa a gravar o noturno da cauda autorizada. | **Volta à main**. | `M:1780`, `M:2999`, `M:3242`, `M:3382`, `M:3680` |
| 26 | `M:1175` `MotorBase._noturno_das_pontas_autorizadas` | Mede e arredonda o noturno por ponta autorizada. | **Sai**. | `M:1173` |
| 26 | `M:1176` import de `minutos_inteiros` em `_noturno_das_pontas_autorizadas` | Alimenta o arredondamento por ponta. | **Sai**. | `M:1183` |
| 26 | `M:1186` `MotorBase._aplicar_he_noturna` | Separa HE de duração e cauda autorizada e reparte o noturno pelo total das faixas. | **Volta à main** na fórmula de split. | `M:1701`, `M:1221`, `M:3313`, `M:3576`, `M:3715` |
| 26 | `M:1205` `MotorBase._escrever_he_diaria` | Distribui ponta autorizada no par correspondente e duração no último par. | **Sai** desta fatia. | Partido `M:3600`, Comercial `M:3832` |
| 27 | `M:1223` `MotorBase._aplicar_teto_pontualidade` | Zera atraso e antecipação em dia com falha do previsto. | **Volta à main**. | `M:3165`, `M:3637`, `M:3920`, `app/ponto/calculador/regras.py:281` |
| 28–31 | `M:1454` `MotorBase._previsto_do_dia` | Marca falha ou colaborador ausente em estado próprio e consulta sob savepoint. | **Volta à main**. | `M:1392`, `M:1523`, `M:1734`, `M:2224`, `M:2877`, `M:3042` |
| 31 | `M:1495` import de `Colaborador` em `_previsto_do_dia` | Move a importação para dentro do savepoint. | **Volta à main**. | `M:1498` |
| 31 | `M:1496` import de `minutos_previstos_do_dia` | Move a importação para o savepoint e tira o alias. | **Volta à main**. | `M:1499` |
| 31 | `M:1501` import local de `logging` em `_previsto_do_dia` | Remove o import local na exceção. | **Volta à main**. | Corpo antigo em H31. |
| 32 | `M:1512` `MotorBase._jornada_do_dia` | Deixa de usar o template quando o `None` veio de falha registrada. | **Volta à main** na resposta ao previsto ausente. | `M:3291`, `M:3332`, `M:3581` |
| 33 | `M:1557` `MotorBase._intervalo_descontado_no_dia` | Remove a captura de erro e o padrão `or 0` da leitura de intervalo. | **Volta à main**. | `M:2218` |
| 33 | `M:1570` import de `Colaborador` em `_intervalo_descontado_no_dia` | Move a importação para fora da antiga captura. | **Volta à main**. | `M:1573` |
| 33 | `M:1571` import de `intervalo_declarado_do_dia` | Tira o alias e move a importação para fora da antiga captura. | **Volta à main**. | `M:1577` |
| 33 | `M:1577` import local de `logging` em `_intervalo_descontado_no_dia` | Remove a importação com a captura antiga. | **Volta à main**. | Corpo antigo em H33. |
| 34 | `M:1581` `MotorBase._extra_declarada` | Troca o padrão `(0, 0)` por `None` sem função e deixa erro de leitura propagar. | **Volta à main**. | `M:1879` |
| 34 | `M:1600` import local de `logging` em `_extra_declarada` | Remove a importação com o tratamento de erro antigo. | **Volta à main**. | Corpo antigo em H34. |
| 35 | `M:1608` `MotorBase._empresa_da_janela_do_dia` | Remove captura de erro e lê `empresa` por acesso direto. | **Volta à main**. | `M:1671`, `M:1732`, `M:1837`, `M:2662` |
| 35 | `M:1618` import de `Colaborador as _Col` | Move a importação para fora da captura antiga. | **Volta à main**. | `M:1619` |
| 36 | `M:1630` `MotorBase._carregar_decisoes_he` | Troca o carregamento sob demanda por foto inicial sob savepoint. | **Volta à main**. | `M:2663`. Chamadas antigas em H36, H37 e H40. |
| 36 | `M:1643` `MotorBase._consultar_decisoes_he` | Extrai a consulta às vigentes e recusas do sistema. | **Sai** como auxiliar. A consulta volta ao carregador da main. | `M:1637` |
| 36 | `M:1644` import de `DecisaoHE` | Move o import da consulta extraída e retira o alias. | **Volta à main** no carregador. | `M:1646` |
| 36 | `M:1651` `MotorBase._decisao_he_no_dia` | Passa a publicar `desconhecida` e a registrar dia afetado. | **Sai**. | `M:1676`, `M:1736`, `M:1875` |
| 36 | `M:1663` `MotorBase._reter_he_do_c9` | Zera rubricas e decide sua liberação, inclusive em folga-feriado. | **Sai** desta fatia. O transporte do C9 elegível fica em `PeriodoCalculo` e no mensal. | `M:2903` |
| 36–38 | `M:1703` `MotorBase._dia_sem_previsto_fora_da_janela` | Troca o bloqueio legado pela republicação da partição e reclassifica o feriado autorizado. | **Volta à main**. | `M:2901` |
| 38 | `M:1789` `MotorBase._alimentacao_dos_marcos` | Injeta células na leitura de marcos do vínculo. | **Sai** com os deltas de janela e pontualidade. | `M:1848`, `M:2438` |
| 38–40 | `M:1795` `MotorBase._janela_do_dia` | Usa dia e identidade julgados, nova L-084, regra de célula sem `hi` e `_JanelaHE`. | **Volta à main**. | `M:1928`, `M:1981`, `M:2019` |
| 40 | `M:1857` import de `marco_no_dia` em `_janela_do_dia` | Troca o alias e passa a usar diretamente o marco do dia julgado. | **Volta à main**. | `M:1867`. Uso antigo em H40. |
| 40 | `M:1857` import de `minutos_ate_o_marco` em `_janela_do_dia` | Remove a régua de distância que a janela usava. | **Volta à main**. | Corpo antigo em H40. |
| 40 | `M:1862` import de `_borda_posicional` em `_janela_do_dia` | Remove a consulta à borda do último turno na L-084 do dia. | **Volta à main**. | Corpo antigo em H40. |
| 41 | `M:1895` `MotorBase._acusa_cadastro_x_realidade` | Acrescenta o instante da batida ao relato. | **Volta à main**. | `M:1947`, `M:2006` |
| 41–42 | `M:1913` `MotorBase._entrada_efetiva` | Permite suprimir diagnóstico e limita a entrada à saída do par. | **Volta à main**. | `M:2028`. Chamada avulsa antiga do 12x36 com escala em H93. |
| 42–43 | `M:1954` `MotorBase._saida_efetiva` | Classifica virada real, limita o recorte ao par e preserva certos pares inteiros após o marco. | **Volta à main**. | `M:2029` |
| 43 | `M:1989` import de `marco_no_dia` em `_saida_efetiva` | Calcula a meia-noite após o dia julgado. | **Sai** desse ramo. | `M:1993` |
| 43 | `M:2015` `MotorBase._janela_do_par` | Reavalia pontas de autorizados, registra trechos e altera a entrada que conta na dobra. | **Volta à main**. | `M:1684`, `M:3221`, `M:3373`, `M:3664` |
| 43 | `M:2032` import de `marco_no_dia` em `_janela_do_par` | Resolve o marco da ponta antecipada registrada. | **Sai** desse ramo. | `M:2036` |
| 43 | `M:2054` `MotorBase._escrever_base_da_he` | Remove o escritor conjunto dos minutos e do instante. | **Volta à main**. | Construtor antigo em H6 e escritores antigos em H43, H63 e H38. |
| 43 | `M:2054` `MotorBase._validar_base_da_he` | Introduz validação isolada que admite base zero sem instante. | **Sai** em favor do escritor da main. | `M:296` |
| 43 | `M:2059` `MotorBase._gravar_base_da_he` | Remove a gravação que usava `None` nos pares sem cauda. | **Volta à main**. | Corpos antigos em H68 e H79. |
| 43 | `M:2059` `MotorBase._montar_particao` | Corta o par pelas bordas efetivas, pausas, vãos e pontas. | **Sai** desta fatia. | `M:1687`, `M:3232`, `M:3378`, `M:3670` |
| 43 | `M:2109` `MotorBase._publicar_particao` | Passa a escrever trabalho, base, fora de janela, intra, medidas e pendências a partir dos trechos. | **Sai** desta fatia. | `M:1743`, `M:1774`, `M:2105`, `M:2998` |
| 43 | `M:2112` import de `min

[truncado em 20000 de 41006 caracteres]

## 13/12 20:25 · sessao 59bd2557819b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: quais trechos, decisões de HE e réguas a apuração em leitura devolve para fechar noturno, banco e C9 dos oito casos? | onde: 4a e 4b

### 4a. Oito históricos na competência de origem

Os oito grupos medidos usaram `Motor12x36ComEscala`, com cadastro de base e ciclo `12x36`, `feriado=False` e `dobra=False`. Em col820 há também um cadastro Partido 6x1, mas o grupo publicado na sonda é do 12x36. A versão indicada é a de HE, selecionada pela competência da empresa. As setas indicam entrada e saída **do par mostrado pela sonda**. O PK, o tipo gravado e o papel atribuído a cada marca ficam [nao verificado]. Os números de HE são da sonda por par. Continuam na regra antiga e seguem como aviso ao DP, com o gravado preservado. `x_motor_dos_casos.txt:2–23` · `x_aval.txt:2–3` · `x_leis.txt:12` · `app/ponto/services/cartorio.py:163–166,286–307`

A HE está em minutos, na ordem **HE50 / HE100**. Na comparação antiga, o limite é descontado em cada par. A faixa HE50 vai até 120 min por par, e o excedente segue em HE100. A tolerância de HE automática do 12x36 na cópia é de 10 min. O limite recebe de volta a menor medida entre a intra indenizada e a pausa já descontada do previsto. A regra da pausa vem da L-031/L-032. `app/ponto/motor_calculo_v2.py:58,2198–2218,3297–3306` · `app/docs/LEIS.md:79–82` · `x_leis.txt:12`

Na tabela, **N** é o noturno de relógio obtido dos horários exibidos, antes de localizar eventuais minutos de pausa ou recorte. As duas cifras, quando diferentes, são sem/com prorrogação pela geometria dos pares exibidos. Com hora reduzida, o noturno legal é `N × 8/7`; com hora normal concedida pela CCT, é `N`. **BH** é a contribuição em minutos dos pares mostrados se o trabalhado creditado for igual à soma das bases da sonda, pela conta `trabalhado − HE50 − HE100 − retirada da dobra`. A coluna BH usa retirada zero porque a sonda marca todos os grupos sem dobra. O saldo mensal e as rubricas efetivamente pagas ficam [nao verificado]. `app/docs/LEIS.md:85–86,115` · `app/ponto/motor_calculo_v2.py:117–145,1149–1173,2136–2140,3175–3181,3838–3865` · `app/ponto/services/dia_pago.py:399–409` · `x_motor_dos_casos.txt:2–13`

| Comp. · empresa · colaborador | Fatia, cadastro e versão HE | Batidas locais dos pares exibidos, em UTC−03 | HE antiga por faixa | Noturno e banco na geometria exibida |
|---|---|---|---|---|
| 08 · 2 · **col278**, 24/07 | Fatia 21/07; ec243, te230, `08:00–16:00`; previsto 420; versão `None`. | `14:59:08.083 → 17:11:49.743`; `18:11:25.148 → 23:12:16.152`. | **0/0**. Bases `132,694333 + 300,850067`; cada par fica abaixo de 420. | N **72,2692**, de `22:00` até a última saída; **82,5934** legais com redução. BH `433,5444 − 0 = 433,5444`. `x_motor_dos_casos.txt:2,15` |
| 08 · 2 · **col442**, 19/08 | Fatia 21/07; ec380, te434, `17:30–05:30`; previsto 720; versão `None`. | `15:15:29.978 → 17:25:49.061`; `17:26:12.653 → 20/08 05:25:28.752`. | **0/0**. Bases `130,318050 + 659,268317`; cada par fica abaixo de 720. | N bruto **420 / 445,4792**. O segundo par tem `719,268317` de relógio e `659,268317` de base. Onde recaem os **60 min** entre os dois? [nao verificado]. BH `789,5864 − 0 = 789,5864`. `x_motor_dos_casos.txt:3,16` |
| 09 · 2 · **col570**, 22/08 | Fatia 21/08; ec920, te179, `19:00–07:00`; previsto 720; versão `1`. | `07:03:08.735286 → 18:55:32.287585`; `18:55:49.731029 → 23/08 06:58:08.748742`. | **0/0**. Bases `712,392538 + 718,145812`; cada par fica abaixo de 720. | N bruto **420 / 538,1458**. Em que trecho estão os `722,316962 − 718,145812 = 4,171150` min que faltam na base do segundo par? [nao verificado]. BH `1.430,5384 − 0 = 1.430,5384`. `x_motor_dos_casos.txt:6,17` |
| 09 · 2 · **col820**, 03/09 | Fatia 21/08; ec949, te233, `19:00–07:00`; previsto 660; versão `1`. Cadastro adicional ec1380, te552, Partido 6x1, `16:00–00:00`. | `14:02:32.448820 → 16:33:58.923103`; `17:35:14.399083 → 04/09 07:03:18.062000`; `04/09 11:51:53.196893 → 13:00:53.867774`. | **0/0** nos três pares. Bases `151,441238 + 660 + 0`. | N bruto **420 / 543,3010**, todo no segundo par. A partição precisa explicar os `808,061049 − 660 = 148,061049` min desse par e os `69,011181` min brutos do terceiro com base zero. BH `811,4412 − 0 = 811,4412`. `x_motor_dos_casos.txt:7,20–21` |
| 09 · 3 · **col876**, 13/09 | Fatia 21/08; ec1159, te180, `19:00–07:00`; previsto 660; versão `1`. | `12:15:22.275 → 23:55:46.156`; `14/09 03:00:00 → 07:00:00`. | **0/0**. O primeiro par excede o previsto em, no máximo, `668,351383 − 660 = 8,351383`, dentro da tolerância. O segundo tem 240. | N bruto **235,7693 / 355,7693**, de `115,7693 + 120/240`. Onde estão os `700,398017 − 668,351383 = 32,046633` min que faltam na base do primeiro par? [nao verificado]. BH `908,3514 − 0 = 908,3514`. `x_motor_dos_casos.txt:9,22` · `app/ponto/motor_calculo_v2.py:58,3297–3306` |
| 10 · 2 · **col599**, 16/10 | Fatia 21/09; ec932, te353, `19:00–07:00`; previsto 660; versão `4`. | `11:28:42.318540 → 17:04:25.902348`; `18:04:33.384561 → 23:42:16.755918`. | **0/0**. Primeira base `335,726397`. A segunda está raspada no anexo de motores. As batidas dão `337,722856`, compatível com `337,7` na sonda e com a soma inferida da HE por jornada em 4b. | N **102,2793**, de `22:00` até a última saída; **116,8906** legais com redução. BH `673,4493 − 0 = 673,4493`, usando a segunda base reconstruída. `x_motor_dos_casos.txt:11,18` · `x_casos_medidos.txt:7` |
| 10 · 2 · **col788**, jornada de 30/09 | Fatia 21/09; ec1301, te241, `14:00–22:00`; previsto 420; versão `4`. A sonda conta três fechados e exibe dois neste grupo. | Ambos em 01/10: `03:48:50.654 → 04:46:16.201`; `06:00:17.574 → 22:58:18.207`. | **120/418,010550** no segundo par. `1.018,010550 − (420 + 60) = 538,010550`. A própria HE identifica o limite de **480**; a diferença de **60** aparece antes da divisão em faixas. | N **115,7292** nos pares separados, de `57,4258` na madrugada mais `58,3035` depois das 22h; **132,2620** legais com redução. BH `1.075,4363 − 538,0106 = 537,4258`. Qual é o terceiro fechado e a que dia/vínculo pertence? [nao verificado]. `x_motor_dos_casos.txt:12,19` · `x_casos_medidos.txt:8` · `app/ponto/motor_calculo_v2.py:2198–2218` |
| 10 · 2 · **col992**, 16/10 | Fatia 15/10; ec1428, te353, `19:00–07:00`; previsto 660; versão `4`. | `10:52:47.202 → 18:57:56.560`; `18:59:11.078 → 17/10 06:56:29.861`. | **0/0**. Bases `485,155967 + 656,342617`; ambas abaixo de 660 mesmo antes de devolver pausa ao limite. | N bruto **420 / 536,4977**. Onde recaem os `717,313050 − 656,342617 = 60,970433` min que faltam na base do segundo par? [nao verificado]. BH `1.141,4986 − 0 = 1.141,4986`. `x_motor_dos_casos.txt:13,23` |

**Consultas que fecham as perguntas.** Para localizar pausa, recorte, cauda, terceiro par e base zero, obter em leitura as `Batida` apuráveis, com PK, instante e tipo gravado, e a resposta do juiz por identidade, com dia, vínculo, papéis, pausa e C9. Da mesma apuração, obter `particao_do_par`, com os instantes dos trechos, e as decisões vigentes de HE. Para confirmar a devolução ao limite, obter o DNA da célula e os quatro marcos de `EscalaColaborador.marcos_do_dia`, `minutos_previstos_do_dia`, `intervalo_declarado_do_dia` e `minutos_intrajornada_indenizada` por par. Qual régua foi efetivamente aplicada? A consulta é `get_motor_cct` com a data da fatia, informando regime, convenção vigente, prorrogação e fator. Quais foram o pago e o saldo mensal? A leitura é de `DiaPago` por dia e versão, da linha de ajuste e do `FechamentoMensal` da competência. Essas respostas de produção ficam [nao verificado]. `app/ponto/turnos.py:3188` · `app/ponto/motor_calculo_v2.py:1032,1557–1578,1658–1661,2109–2168,2233–2238` · `app/ponto/models.py:284,401,1289` · `app/escala/models.py:1109–1136` · `app/escala/utils.py:2370–2410` · `app/core/regua_cct.py:297–343,428–475` · `app/ponto/services/dia_pago.py:399–409`

### 4b. Oito transpostos, em competência elegível

Usar a comp. 11 para os casos de 08/09 e a 12 para os de 10, conforme a distribuição de fixtures do rascunho. Reusar em cada linha os horários, a ordem, as viradas, o cadastro e a situação de feriado/dobra do § 4a. A fixture confirma `Motor12x36ComEscala`, ciclo `12x36`, versão HE `6` e competência pela janela da empresa. Para col820, alimentar também o segundo cadastro para que os dois juízos possam confirmar ou afastar uma troca. Os dias civis de destino e o resultado dessa montagem ficam [nao verificado]. `x_aval_b_2005.txt:1` · `x_motor_dos_casos.txt:2–23` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/janelas.py:72–75` · `app/ponto/motor_calculo_v2.py:848,2799–2815`

A tabela fixa o **contrafactual de HE pura da sonda**, com as bases originais. Pela HE-12X36-1212-1530, o limite é consumido uma vez por jornada e a faixa de 120 min é consumida uma vez; a L-085 governa o dia da jornada e a L-132 governa a troca. As bases seguem a mesma ordem do § 4a, e toda HE da sonda cai no segundo par. O **BH condicional** usa a mesma hipótese do § 4a. O **N condicional** repete o cruzamento das janelas com a geometria exibida; os minutos legais saem do fator da régua. A segunda lei exige reapurar o pareamento e a partição: o teto do dia é sinal C9, o teto de 26 h ainda separa e o C9 pendente mantém o trabalhado creditado com HE automática zero, inclusive em dia de dobra. `x_leis.txt:8,12` · `app/docs/LEIS.md:82,85–86,119,155` · `app/docs/PROMPTS.md:2852,3667` · `app/ponto/turnos.py:105–120,1462–1468,1613–1622` · `app/ponto/motor_calculo_v2.py:1663–1701,3175–3181,3315–3345`

| Comp. alvo · caso do § 4a | Conta por jornada, em min | N e BH se a geometria e o crédito da sonda se conservarem | Pergunta para o gabarito combinado |
|---|---|---|---|
| **11 · col278** | `132,694333 + 300,850067 − 420 = 13,544400` → **13,5444/0**, exibidos **13,5/0**. A diferença de **0,1** vem de arredondar as parcelas primeiro: `132,7 + 300,9 − 420 = 13,6`. | N **72,2692**; legal **82,5934** com redução. BH `433,5444 − 13,5444 = 420`. | O juiz conserva os dois pares e atribui os dois ao mesmo grupo? O fator legal vem da régua efetiva. [nao verificado]. `x_motor_dos_casos.txt:2,15` · `x_casos_medidos.txt:2` |
| **11 · col442** | `130,318050 + 659,268317 − 720 = 69,586367` → **69,5864/0**. | N bruto **420 / 445,4792**; BH `789,5864 − 69,5864 = 720`. | Quais 60 min deixam a segunda base e quais deles atingem o noturno, se o juiz conservar os pares com apenas `0,3932` min entre eles? Consultar a partição e a régua. [nao verificado]. `x_motor_dos_casos.txt:3,16` |
| **11 · col570** | `712,392538 + 718,145812 − 720 = 710,538351` → **120/590,5384**. | N bruto **420 / 538,1458**; BH `1.430,5384 − 710,5384 = 720`. | O vão de `0,2907` min conserva dois pares ou há envelope único? Pelos marcos informados, um envelope único de `1.435,0002` min supera o teto diário `720 + 240 = 960`. Confirmar C9, papéis, decisão de HE e partição no juiz. [nao verificado]. `x_motor_dos_casos.txt:6,17` · `app/ponto/turnos.py:105–120,1613–1622` |
| **11 · col820** | `151,441238 + 660 + 0 − 660 = 151,441238` → **120/31,4412**. | N bruto **420 / 543,3010**; BH `811,4412 − 151,4412 = 660`. | Qual dos dois vínculos governa cada par, inclusive o terceiro de base zero, e qual é a saída julgada para medir o vão? Confirmar a troca pelos dois juízos e a partição dos três pares. [nao verificado]. `x_motor_dos_casos.txt:7,20–21` · `app/ponto/motor_calculo_v2.py:2785–2815` |
| **11 · col876** | `668,351383 + 240 − (660 + 27,953367) = 220,398017` → **120/100,3980**. O ajuste exato fecha **27,953367**, exibidos **28,0**. A conta que reproduz a sonda é `60 − (700,398017 − 668,351383) = 27,953367`: o cadastro externo `19–07` dá 720 brutos frente a 660 previstos, e as pontas do primeiro par mostram 32,046633 a mais que a base. A atribuição desses 32,046633 a pausa julgada deve ser confirmada na partição e os 60 no leitor do desconto do previsto. [nao verificado]. | N bruto **235,7693 / 355,7693**; BH `908,3514 − 220,3980 = 687,9534`. | Com vão de `184,2307` min, acima do separador de 3 h da classe, o juiz reconhece pausa pela ata, dois pares da mesma jornada financeira ou duas jornadas? Consultar a ata, o dia e o grupo de HE publicados. [nao verificado]. `x_motor_dos_casos.txt:9,22` · `x_leis.txt:8` · `app/ponto/motor_calculo_v2.py:2198–2218,2785–2815` |
| **12 · col599** | A segunda duração pelas marcas é `337,722856`. `335,726397 + 337,722856 − 660 = 13,449253` → **13,4493/0**, exibidos **13,4/0**. | N **102,2793**; legal **116,8906** com redução. BH `673,4493 − 13,4493 = 660`. | A partição confirma as duas bases e a mesma jornada? O fator vem da régua efetiva, e o número integral da base raspada vem da coluna de base da apuração. [nao verificado]. `x_motor_dos_casos.txt:11,18` · `x_casos_medidos.txt:7` |
| **12 · col788** | `57,425783 + 1.018,010550 − (420 + 60) = 595,436333` → **120/475,4363**. O limite de 480 é o mesmo deduzido da coluna antiga. `14–22` dá 480 brutos contra 420 previstos, e a base do par longo coincide com sua duração bruta. Sob L-032 isso é compatível com devolver 60 de intra indenizada, limitado pelos 60 que saíram do previsto. A pausa cadastrada e a indenização desse par se confirmam no DNA e nas rubricas. [nao verificado]. | Sem mudar o pareamento, N **115,7292** e BH `1.075,4363 − 595,4363 = 480` no contrafactual puro. Se o par longo for C9 pendente e os dois trabalhados exibidos forem creditados integralmente, a variante dá **0/0** de HE automática e BH **1.075,4363**. | O par longo de `1.018,0106` min supera o teto de relógio `480 + 240 = 720` e cabe em 26 h. O juiz confirma o C9 com os marcos do dia, e qual é a decisão e a geometria do terceiro fechado? Consultar juiz, partição e Gestão de HE. [nao verificado]. `x_motor_dos_casos.txt:12,19` · `x_casos_medidos.txt:8` · `app/ponto/turnos.py:105–120,1613–1622` · `app/ponto/motor_calculo_v2.py:1663–1701,2198–2218` |
| **12 · col992** | `485,155967 + 656,342617 − (660 + 60) = 421,498583` → **120/301,4986**. O limite inferido é **720**, coerente com os marcos `19–07`. Os **60 min devolvidos ao limite** se distinguem dos **60,970433 min** de diferença entre o relógio e a base do segundo par. A sonda só fecha a primeira conta; a partição, a intra indenizada e o desconto do previsto confirmam a origem de cada parcela. [nao verificado]. | N bruto **420 / 536,4977**; BH `1.141,4986 − 421,4986 = 720`. | O juiz conserva os dois pares ou fecha um envelope de `1.203,7110` min, acima do teto de `960`? Confirmar C9 e localizar pausa, recorte ou cauda antes de publicar N e BH. [nao verificado]. `x_motor_dos_casos.txt:13,23` · `x_casos_medidos.txt:9` · `app/ponto/turnos.py:105–120,1613–1622` · `app/ponto/motor_calculo_v2.py:2198–2218` |

Para cada transposição, a resposta final sai das consultas do § 4a pela porta do fechamento em leitura. Conferir o grupo e as faixas por identidade, o noturno de relógio e legal sobre os trechos creditados, a parcela noturna de cada faixa de HE e a contribuição ao banco por par. A parcela noturna da HE depende do fim da base e da localização da ponta autorizada; o saldo mensal sai da apuração da janela inteira e da linha de ajuste. Esses números combinados ficam [nao verificado]. `app/ponto/services/fechamento.py:947–980,1402–1415` · `app/ponto/motor_calculo_v2.py:1149–1203,3175–3181,3331–3345` · `app/ponto/services/dia_pago.py:399–409`

# Os 19 itens um a um

A numeração é a da triagem. O destino aplica o recorte do aval B. Os retornos à main são exigências de paridade dos §§ 4d e 5; a execução comparativa fica [nao verificado]. `x_triagem.md:5–29` · `x_aval.txt:2–4` · `x_aval_b_2005.txt:1`

| Nº | Laudo de origem | Achado | Destino | Motivo e prova |
|---:|---|---|---|---|
| 1 | A1 | Envelope e fragmento do Partido podem creditar o mesmo trecho e a mesma ponta. | **cai pela redução** | Sai a segunda seleção da PAR nesse motor. Comparar o lote de quatro marcas e o controle de blocos legítimos com a main. A cura da c43c foi sondada na raia. `x_triagem.md:11` · `x_entrega_c43c.md:9` · `x_aval.txt:2–3` |
| 2 | A2 | O fecho posicional pode levantar `StopIteration` quando a última marca já está no próprio turno. | **cai pela redução** | Volta à main a passagem compartilhada que produz o erro na figura Partido. Preservar a L-115 e provar o fecho no caminho elegível; alcance do mesmo defeito em 12x36 atual [nao verificado]. `x_triagem.md:12` · `x_entrega_c43c.md:10` · `app/docs/LEIS.md:158` |
| 3 | A3 | O Intermitente ganha a saída bruta pelo C9 e amplia o crédito. | **cai pela redução** | Restaurar juiz e corte da main. O controle com par aceito é T720/R30; no vetor 975 > 960, provar primeiro o estado do par pela porta inteira. `x_triagem.md:13` · `x_entrega_c43c.md:11` |
| 4 | A4 | O ramo antigo do 12x36 passa a usar a cauda autorizada como piso de HE. | **cai pela redução** | O RED de outubro cobra HE **0/0** em par, mensal e DiaPago para T240, previsto 480 e autorização de 30. `x_triagem.md:14` · `x_entrega_c43c.md:12` · `x_aval.txt:2–3` |
| 5 | A5 | Comercial e Partido diário atribuem ao último par HE que ultrapassa o trabalhado daquele par e desequilibram a contribuição ao banco. | **cai pela redução** | Retirar a publicação nova fora do 12x36 elegível. No vetor T540/T30, conferir a main por par e nos totais; HE60/30 e BH480/0 são o gabarito da cura proposta, cuja paridade com a main fica [nao verificado]. `x_triagem.md:15` · `x_entrega_c43c.md:13` |
| 6 | A7 | A foto de HE nasce depois do primeiro juiz e pode mudar entre fatias da mesma apuração. | **cura no 12x36 atual** | Uma foto antes do primeiro juiz elegível, reutilizada pelas fatias elegíveis. O RED grava o `sim` após o início e cobra T240/HE0/G30 na primeira passagem e T270/HE30/G0 na seguinte. O Comercial serve de controle da main. `x_triagem.md:16` · `x_entrega_c43c.md:14` |
| 7 | A8 | A segunda passada de DSR do Comercial dá veredito para semana com decisão de HE desconhecida. | **cai pela redução** | Restaurar o DSR Comercial da main. Comparar uma semana com falha e uma sadia, incluindo o resultado do motor e o mensal. `x_triagem.md:17` · `x_entrega_c43c.md:15` |
| 8 | A9 | O fechamento descarta o aviso do segundo motor do O85 e pode somar um parcial silencioso. | **cai pela redução** | O produtor do RED é o motor órfão com `tipo_escala=None`, fora da porta elegível. Restaurar a passada legada e provar que ela não absorve marcas sem veredito do caminho elegível. A c43c comprovou a agregação em sonda; a preservação pelo escritor ficou [nao verificado]. `x_triagem.md:18` · `x_entrega_c43c.md:16` · `app/ponto/services/fechamento.py:1050–1077` |
| 9 | A10 | A busca de empresa pode abortar antes da fronteira protegida da leitura de HE. | **lista ao DP** | Pela porta existente, preservar linha e lavra e encaminhar a falha da consulta elegível com motivo, marcas e escala. Cobrir o vínculo sem cache pelo espelho e pelo fechamento; no Comercial, conferir a resposta da main. `x_triagem.md:19` · `x_entrega_c43c.md:17` · `x_leis.txt:1` |
| 10 | A11/B1/B2 | A PAR alcança caminhos que podem regravar mensal, DiaPago, ata ou retrato de competência entregue. | **cura no 12x36 atual** | Excluir o acervo exportado ou pago da escrita da candidata desde a entrada. Provar os quatro gravados, inclusive a exportada fora da guarda, os avisos com e sem data e as portas próprias de ata/retrato. A c43c retirou a chave nova da ata; a paridade das outras escritas fica [nao verificado]. `x_triagem.md:20` · `x_entrega_c43c.md:38` · `x_aval.txt:3` |
| 11 | B3/C3 | A testemunha do TXT pode perder dia, base e estado e carimbar lista limpa sem evidência. | **cura no 12x36 atual** | Manter o transporte e o veto do § 6. Cobrir zero publicado, ausência em `cadastro_zero`, aviso sem dia com outro colaborador apto e a lista não vazia isolada nas três entradas. A cobertura matemática semanal e Comercial fica na fatia do TXT. `x_triagem.md:21` · `app/folha/porta_export.py:797,889,1495–1507` · `x_fila_da_obra.txt:3` |
| 12 | B4 | A testemunha compara HE com ponta autorizada a um teto cuja base exclui

[truncado em 20000 de 31838 caracteres]

## 13/12 20:23 · sessao 027ea198e4ab · - · - · origem=Ronald (tmux)

A versão 6 recorta a HE por competência em `app/ponto/services/cartorio.py:286`, mas o agrupador admite `Motor12x36` e `Motor12x36ComEscala` em `app/ponto/motor_calculo_v2.py:2766`. A comparação com a versão vem após pareamento, janela e partição. Esses caminhos já podem alterar outros motores e períodos anteriores. `app/ponto/motor_calculo_v2.py:2703` · `app/ponto/motor_calculo_v2.py:2894` · `app/ponto/motor_calculo_v2.py:3334`

Os 54 primeiros hunks e os chamadores foram enviados ao agente principal. A contagem reconciliada é de 95 hunks no anexo. `x_diff_raia_motor.txt:1`

A união das janelas noturnas, a nova classificação de caudas, a troca de identidade da ata, a retenção C9 e o caminho de falha de previsto ou decisão têm efeito antes da comparação de versão. Para o recorte dos avais, os auxiliares exclusivos desses deltas saem e os corpos compartilhados voltam à main. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:117` · `app/ponto/motor_calculo_v2.py:687` · `app/ponto/motor_calculo_v2.py:1494` · `app/ponto/motor_calculo_v2.py:1663` · `app/ponto/motor_calculo_v2.py:1991`

O único consumidor externo localizado de `grupo_he` é a medição da folha. A raia preenche o campo até no caminho legado por par, inclusive abaixo do horizonte, e isso pode incluir o dia entre os sem medição. `app/ponto/motor_calculo_v2.py:3342` · `app/folha/porta_export.py:420` · `app/folha/porta_export.py:675`

## 13/12 20:22 · sessao 7bc23c816a81 · - · - · origem=Ronald (tmux)

Contei **95 hunks** no anexo. O hunk final entrega `versao_he_para` à fábrica e fecha a função, como na cópia. A alegação de truncamento do rascunho não se aplica ao material fornecido. `x_diff_raia_motor.txt:1` · `app/ponto/motor_calculo_v2.py:4119` · `x_1a_rascunho.md:19`

A separação existente da HE por jornada combina a condição de classe/ciclo com a versão resolvida pela competência da empresa. A condição aceita também `Motor12x36` e passa pelos ramos compartilhados de pareamento, partição e C9 antes de consultar a versão. O ramo anterior à versão 6 já calcula a HE por par com outra base e outra regra para ponta autorizada. `app/ponto/motor_calculo_v2.py:2703` · `app/ponto/motor_calculo_v2.py:2766` · `app/ponto/motor_calculo_v2.py:2900` · `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/motor_calculo_v2.py:3331` · `app/core/regua_cct.py:437` · `app/ponto/services/cartorio.py:301`

Ficam a alimentação da versão, o consumo único do previsto e a distribuição de HE 50/100 e do seu subconjunto noturno por jornada elegível. O caminho legado recupera a conta por par, inclusive a versão ausente. O `RuntimeError` hoje pode atingir qualquer competência quando falta callback e as duas contas divergem. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:3308` · `app/ponto/motor_calculo_v2.py:3315` · `app/ponto/motor_calculo_v2.py:3338`

Revertem o pareamento e as rubricas do Partido, Comercial, Plantão e Intermitente. Saem da fatia 1 os auxiliares exclusivos dessa expansão, inclusive `_escrever_he_diaria`, `_ganho_noturno_na_base` e `_publicar_contribuicoes_ao_banco`. O único leitor de produção encontrado para a contribuição publicada é o Comercial. `app/ponto/motor_calculo_v2.py:3360` · `app/ponto/motor_calculo_v2.py:3385` · `app/ponto/motor_calculo_v2.py:3600` · `app/ponto/motor_calculo_v2.py:3832` · `app/ponto/motor_calculo_v2.py:3845` · `app/ponto/motor_calculo_v2.py:3948` · `app/ponto/motor_calculo_v2.py:3980`

Os principais desvios de número estão no descarte de pares/fragmentos e na troca de dia julgado, na retenção C9 e na supressão por falha, no crédito parcial de aberto com publicação de noturno, e nas alterações de DSR e banco. O rascunho também dá como necessárias partição, dobra e união de noturno sem demonstrar vínculo com a HE por jornada sob o último aval. A união muda um caso estático de 00h–23h com prorrogação de 1.440 para 1.380 minutos noturnos, por remover a sobreposição de 22h–23h. Incidência e valores de produção [nao verificado]. `app/ponto/motor_calculo_v2.py:117` · `app/ponto/motor_calculo_v2.py:2714` · `app/ponto/motor_calculo_v2.py:2774` · `app/ponto/motor_calculo_v2.py:2902` · `app/ponto/motor_calculo_v2.py:2999` · `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3855` · `x_1a_rascunho.md:9` · `x_1a_rascunho.md:11` · `x_1a_rascunho.md:12` · `x_aval_b_2005.txt:1`

## 13/12 20:21 · sessao b1c8ac734131 · - · - · origem=Ronald (tmux)

O anexo contém 95 hunks, todos de `app/ponto/motor_calculo_v2.py`. Adaptador, juiz, cartório, fechamento, DiaPago, calculador, espelho e folha são dependências ou leitores na cópia. Seus próprios deltas sobre a main ficam [nao verificado]. `x_diff_raia_motor.txt:1`

A porta atual é parcial. O mensal inclui `Motor12x36` e `Motor12x36ComEscala` quando o ciclo é `12x36`. A versão ≥6 só seleciona a fórmula de múltiplos pares depois de pareamento, janela, partição e C9. O callback usa a competência empresarial do dia julgado. A versão 6 fica fora do assunto padrão do cartório. `app/ponto/motor_calculo_v2.py:2766` · `app/ponto/motor_calculo_v2.py:2881` · `app/ponto/motor_calculo_v2.py:3331` · `app/ponto/services/cartorio.py:163` · `app/ponto/services/cartorio.py:302` · `app/core/regua_cct.py:437`

`grupo_he` é publicado mesmo com versão antiga e um único par. A folha trata qualquer grupo como sem medição de HE e exclui o dia da verificação de teto. A partição altera os leitores da pausa e da FT, inclusive no ramo histórico. A sombra lê os estados retidos e a HE publicada de C9. `app/ponto/motor_calculo_v2.py:3341` · `app/folha/porta_export.py:415` · `app/folha/porta_export.py:675` · `app/ponto/calculador/periodo.py:753` · `app/ponto/calculador/regras.py:391` · `app/ponto/calculador/alimentacao.py:619`

O rascunho atribui permanência à lei de 23/11, à partição e ao novo canal de veredito por necessidade geral. O aval B põe a lei de 23/11 e o C9 do Partido e Comercial na fatia 2. O aval A veta mecanismo novo de desconhecido. A obrigação explícita de HE é descontar uma vez o previsto por jornada, com uma faixa de 50% e reflexo correspondente. O mesmo C9 do juiz nos leitores é um requisito de desenho limitado pelo aval B ao 12x36 atual elegível. `x_1a_rascunho.md:9` · `x_1a_rascunho.md:11` · `x_1a_rascunho.md:16` · `x_aval_b_2005.txt:1` · `x_aval.txt:3` · `app/docs/BACKLOG.md:2426` · `app/docs/RELATO.md:133` · `app/ponto/tests/test_he_12x36_por_jornada.py:59`

## 13/12 20:17 · sessao ae6a982c1b87 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: quais são as batidas, os cadastros e as linhas da triagem que faltam para fechar os gabaritos e os destinos? | onde: §§ 4a–4d e Os 19 itens um a um

# Contrato v6 da PAR-PELO-TURNO

**Raia `78d23fccc412f804f782baa2f6c72ff38ca0381e`, nascida de `07659dc8a`. Este contrato substitui integralmente o v5.2.** Vale o PAR-REDUZ-1312-1945 com a precedência do PAR-REDUZ-B-1312-2005. A comparação da candidata é contra a **main viva inteira**. O SHA da main viva e a paridade executada ficam [nao verificado]. `x_aval.txt:1–5` · `x_aval_b_2005.txt:1` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:44`

## 0. Objetivo e alcance

- **HE do 12x36 por jornada.** Desde a competência 2026-11, no 12x36 atual, descontar o previsto uma vez por jornada e consumir a faixa de HE50 uma vez. Até 2026-10 vale a HE por par da competência. O adendo exige versão com horizonte em `REGRA_VERSOES` e a diferença da 09 por rubrica na Pauta DP, calculada em memória. `app/docs/PROMPTS.md:3839–3840` · `app/docs/LEIS.md:119` · `app/ponto/services/cartorio.py:162–166` · `app/ponto/motor_calculo_v2.py:3315–3345`
- **Lei de 23/11 no mesmo recorte.** Antecipação e prorrogação pertencem à jornada julgada. Preservar o separador pausa × jornada da classe. Acima do teto do dia, o juiz fecha o par e sinaliza C9. Acima de 26 h, o juiz separa. Motor e calculador consomem o mesmo C9 do juiz do turno. A cauda que vira entra no trabalhado e no noturno segundo o regime, com zero HE automática na cauda e pendência na Gestão, inclusive em dia de dobra. Em dia sem C9, o acumulador semanal lê a base. `app/docs/PROMPTS.md:2852,3667` · `app/docs/LEIS.md:85,117,119` · `app/ponto/turnos.py:1462,1613` · `x_aval_b_2005.txt:1`
- **Entradas.** Batidas apuráveis, vínculo, escala, célula e grade quanto ao previsto, pausa julgada na ata, calendário, CCT e decisões de HE. A identidade do par é a das duas marcas. A apuração publica o dia, a partição e as rubricas pela lavra existente. A seleção de envelope ou fragmento nova só pode atuar dentro do recorte e quando necessária aos casos fechados. `x_aval.txt:2–3` · `app/docs/LEIS.md:115,119,121` · `app/ponto/motor_calculo_v2.py:2697–2716`
- **Acervo.** O pouso da PAR preserva mensal, `DiaPago` diário e ajuste, ata e retrato de toda competência exportada **ou** paga, inclusive desde 2026-11. `marcos_da_competencia` é a porta dos dois marcos. Até 2026-10 prevalece também a regra antiga. Fato novo fora deste pouso segue a regra da competência e a guarda aplicável. Provar a preservação dos quatro gravados por leitura anterior e posterior em fixture. O hash existente do mensal cobre apenas o seu universo de campos. `x_aval.txt:3` · `app/docs/RELATO.md:3682` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:1879–1903` · `app/ponto/portas/regen_exportada.py:62–85`

### Fatia 2

Registrar no BACKLOG **PAR-PELO-TURNO — Fatia 2 — lei de 23/11 e C9 do Partido e do Comercial**. O alcance adiado conserva o número da main viva no v6, inclusive no motor, no calculador e na lista C9. A Fatia 2 recebe esse alcance para entrega posterior. A fila de emissão do TXT continua identificada como **TXT, fatia 2/4**. `x_aval_b_2005.txt:1` · `app/docs/RELATO.md:133,3682` · `app/docs/BACKLOG.md:3323` · `app/ponto/services/teto_na_lista.py:39–70`

A linha de pouso passa a dizer **“DESENHO PAR-PELO-TURNO: lei=juiz unico; C9 do juiz do turno (`_turnos_do_juiz`) nos leitores do 12x36 atual desde 2026-11; merge so da arvore que o opus final NOVO aprovar.”** `x_aval_b_2005.txt:1` · `app/docs/RELATO.md:133` · `app/ponto/motor_calculo_v2.py:1032`

## 1. Porta única das duas leis e destino do código

**Porta contratada.** No caminho real, `recalcular_fechamento_mes` monta o motor do vínculo por `get_motor_cct` → `get_motor` e chama `apurar_por_fatia` com a competência `(ano, mes)`. Usar nessa montagem **uma única decisão** de habilitação: `type(motor) is Motor12x36ComEscala`, `tipo_escala.tipo_ciclo == '12x36'` e a regra de HE selecionada pelo horizonte a partir de 2026-11. A competência é a da janela da empresa para o dia julgado, conforme `versao_para(..., assunto='he')` e `janela_atual`. Repassar a mesma habilitação ao pareamento e à HE. Cobrar o mesmo valor nos leitores que montam o motor por outra entrada. `app/ponto/services/fechamento.py:947–980` · `app/core/regua_cct.py:428–464` · `app/ponto/motor_calculo_v2.py:4040–4119` · `app/ponto/services/cartorio.py:286–307` · `app/ponto/janelas.py:72–75` · `app/ponto/services/espelho.py:1088`

Na cópia, a HE por jornada ainda considera as **duas** classes de 12x36, e o fechamento até 26 h ainda está no pareador compartilhado. A porta única acima é o desenho da candidata. Sua implementação e a prova pelos chamadores ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:2766–2769,3331–3345` · `app/ponto/turnos.py:1461–1468`

| Caminho | Destino |
|---|---|
| `Motor12x36ComEscala`, ciclo `12x36`, comp. 2026-11 em diante | Aplica as duas leis pela porta única. A fábrica aceita a base explícita `12x36_com_escala` e a base `12x36` com hora de início. `app/ponto/motor_calculo_v2.py:3956–3968,4006–4018,4067–4072` |
| `Motor12x36ComEscala`, ciclo `12x36`, até 2026-10 | Número da main viva, com HE antiga por par. `x_aval.txt:2–3` · `app/ponto/services/cartorio.py:286–307` |
| `Motor12x36ComEscala`, ciclo diferente de `12x36` | Número da main viva. Inclui Partido contínuo que cruza a meia-noite e cai nessa classe pela geometria. `app/ponto/motor_calculo_v2.py:4071–4105` |
| `Motor12x36` legado, com ou sem versão de HE e inclusive sem escala | Número da main viva. `app/ponto/motor_calculo_v2.py:3193,4053–4058` · `x_aval.txt:2` |
| `MotorTurnoPartido` | Número da main viva em cada versão. `app/ponto/motor_calculo_v2.py:3348,4006–4018` · `x_aval_b_2005.txt:1` |
| `MotorTurnoPartidoNoturno` | Número da main viva em cada versão. `app/ponto/motor_calculo_v2.py:3971–3978,4006–4018` · `x_aval.txt:2` |
| `MotorComercial` | Número da main viva em cada versão, inclusive regra semanal e DSR. `app/ponto/motor_calculo_v2.py:3641,3729,3842–3919` · `x_aval_b_2005.txt:1` |
| `MotorPlantao` | Número da main viva em cada versão, com a receita própria de pausa e envelope. `app/ponto/motor_calculo_v2.py:3922–3951` · `x_aval.txt:2` |
| `MotorIntermitente` | Número da main viva em cada versão, com a política própria de cauda e feriado. A herança de classe fica fora da porta. `app/ponto/motor_calculo_v2.py:3980–3995,4061–4066` · `x_aval.txt:2` |

### 1a. Destino das funções identificáveis

**Fica** significa que o trecho serve a uma obrigação do v6 sob a porta única. Para cada função compartilhada, o ramo de fora conserva o corpo ou a resposta da main viva. **Sai** se refere a acréscimo da PAR sem chamador necessário no recorte. `x_aval.txt:2–3` · `app/docs/LEIS.md:139`

| Função ou conjunto de funções | Destino |
|---|---|
| `get_motor`, `get_motor_cct`, `versao_para`, `MotorBase.__init__` | **Fica** a fábrica da main e a alimentação da versão de HE no recorte. A versão de HE continua fora da impressão da ata. `app/ponto/motor_calculo_v2.py:866,4040` · `app/core/regua_cct.py:428–464` · `app/ponto/services/cartorio.py:286–307` |
| `_apurar_excedente_da_jornada`, `_faixas_do_excedente_da_jornada`, `_faixas_do_excedente_do_par`, `_publicar_excedente` | **Fica** a diferença necessária à HE por jornada. **Volta à main** a conta por par fora da porta, inclusive o tratamento legado de versão ausente e de ponta autorizada. `app/ponto/motor_calculo_v2.py:3297–3345` · `x_aval.txt:2` |
| `_turnos_do_juiz`, `turnos_via_autoridade`, `_periodos_via_autoridade`, `_periodos_pelo_marco`, `_dia_do_turno_do_par`, `periodos_de_turnos`, `parear_turnos` | **Fica** o transporte de par, pausa, dia e C9 do juiz para a lei de 23/11 no recorte. **Volta à main** o pareamento, a adaptação e o corte compartilhados fora da porta. **Sai** a seleção adicional de envelope e fragmento do Partido. Manter os chamadores legados da main, inclusive `_dia_do_turno` onde ela o usa. `x_diff_raia_motor.txt:1` · `app/ponto/motor_calculo_v2.py:550–617,676–790,1032–1057,1111,2703–2716` · `app/ponto/adaptador_motor.py:59–74` · `app/ponto/turnos.py:1462` |
| `_marcos_do_pareamento`, `_MarcosComPrevisao.get`, `remover_duplicatas` | **Volta à main** a alimentação e a filtragem gerais. **Sai** o auxiliar novo que ficar sem chamador. Se P9 ou P10 morderem no recorte, fica somente a correção necessária nesse caminho, com prova antes do juiz e identidade no resultado. `x_diff_raia_motor.txt:1` · `app/ponto/motor_calculo_v2.py:536–547,994–1057,1059–1086` · `app/docs/LEIS.md:139` |
| `_uniao_de_trechos`, `_janelas_noturnas`, `minutos_noturnos`, `minutos_noturnos_dos_intervalos`, `he_noturna`, `_noturno_dos_trechos`, `_escrever_noturnas`, `_noturno_das_pontas_autorizadas`, `_aplicar_he_noturna` | **Fica** a medida por união e a leitura da partição no 12x36 atual elegível. **Voltam à main** os chamadores compartilhados fora da porta e o seu cálculo noturno. `x_diff_raia_motor.txt:1` · `app/ponto/motor_calculo_v2.py:105–145,464–502,1153–1203` |
| `_janela_do_dia`, `_entrada_efetiva`, `_saida_efetiva`, `_janela_do_par`, `_montar_particao`, `_publicar_particao`, `_reter_he_do_c9`, `_escrever_dobra_do_dia`, `_publicar_contribuicoes_ao_banco` | **Fica** a escrita única indispensável aos casos elegíveis. **Voltam à main** os ramos de janela, dobra e banco fora da porta. `app/ponto/motor_calculo_v2.py:1663–1701,1795,1913,1954,2015,2059–2196,3175–3181` · `x_aval.txt:2–3` |
| `_escrever_he_diaria`, `MotorTurnoPartido._finalizar_rubricas_do_mes`, `MotorComercial._finalizar_rubricas_do_mes` e os `montar_periodos` e `calcular_periodo` das classes fora do recorte | **Voltam à main** as rubricas diárias, semanais e por bloco, a pontualidade e o DSR. **Saem** os auxiliares exclusivos desses deltas sem chamador necessário. `app/ponto/motor_calculo_v2.py:1205,3360–3390,3653–3729,3922–3995` · `app/docs/LEIS.md:139` |
| `MotorBase.calcular_mes`, `apurar_por_fatia`, `recalcular_fechamento_mes`, `DiaPago.lavrar` | **Fica** a passagem da mesma decisão aos leitores elegíveis e a lavra existente. **Voltam à main** a segunda passada sem vínculo e as demais apurações fora da porta. Preservar o código da main viva de trava do mensal. **Sai** o tratamento adicional de desconhecido da raia sempre que só sustentar o mecanismo novo. `app/ponto/motor_calculo_v2.py:2610,2760–2829` · `app/ponto/services/fechamento.py:167,983–989,1050–1066,1194–1205` · `app/ponto/services/dia_pago.py:168,390–410` · `x_diff_main_viva.txt`, hunk `fechamento.py:1157` |
| `_celula_do_marco`, `lampadas_do_dia`, `_pares_marcados`, `realizado_dos_turnos` | **Voltam à main** a forma da célula e da ata e a leitura compartilhada do realizado. **Sai** `identidade_batida` acrescentada à célula e à lâmpada pela raia. Se a L-115 exigir ajuste no recorte, a identidade continua interna ao par. `app/escala/utils.py:315–335` · `app/ponto/services/cartorio.py:751–765` · `app/ponto/turnos.py:698,789` · `x_diff_c43c.txt`, hunks `utils.py:327`, `cartorio.py:748`, `turnos.py:789` |
| `avisos_de_apuracao`, `medir`, `lavrar`, `concluir`, `conferir`, `estado_da_porta` da folha | **Fica** o transporte e o bloqueio mínimos do § 6. **Voltam à main viva** a classificação, a emissão por rubrica e os números apresentados em preview, Raio-X, retrato e PDFs. Preservar a contagem de dias retidos da main viva. `app/folha/export.py:869,1439–1459` · `app/folha/porta_export.py:427,872,917,1367,1466–1507` · `x_diff_main_viva.txt`, hunks `fora_da_folha.py:178`, `views.py:314`, `retrato_folha.py:1238` |
| Calculador, espelho, Gestão e sombra | **Ficam** os leitores da mesma publicação enumerados no § 2, no uso elegível. **Voltam à main** a releitura legada, os demais usos e a sombra. `app/ponto/calculador/nucleo.py:367` · `app/ponto/calculador/regras.py:391–400` · `app/ponto/janela_he.py:197` · `app/ponto/services/espelho.py:398` |

O inventário acima cobre os trechos identificáveis na cópia e nos hunks recebidos. O final de `x_diff_raia_motor.txt` veio truncado, e o conteúdo de `x_diff_raia_outros.txt` está [nao verificado]. A disposição **função por função** dos hunks faltantes fica pendente para conferência antes de construir. `x_diff_raia_motor.txt:1` · [nao verificado]

### 1b. a6, feriado

A troca confirmada pelos dois juízos vem primeiro. Sem troca, no mesmo vínculo, o vão medido pela saída julgada `< 360 min` aciona a herança de feriado. No caso de troca, `20:00–00:00` e `05:00–09:00` dão **240 em D e 240 em D+1**. No controle de mesmo vínculo com vão de 300 min, os mesmos pares dão **480 em D**. O teste confere os IDs, os dois dias e a ordem dos ramos. A paridade rodada na main viva fica [nao verificado]. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2799–2813` · `app/ponto/tests/test_par_pelo_turno_p1.py:442–461`

## 2. Escritores, leitores e lista ao DP

| Número ou dado | Escritor e leitura contratados |
|---|---|
| Par, dia, pausa julgada e C9 | O juiz do turno decide. A ata fornece os papéis. Motor, adaptador e calculador transportam a mesma decisão, com os IDs de E e S e o vínculo. `app/docs/LEIS.md:119,121,158` · `app/ponto/motor_calculo_v2.py:1032,2697–2716` · `app/ponto/turnos.py:1613–1622` |
| Trabalhado, base e recorte | A publicação da partição soma `base + cauda` no trabalhado, `base` na base da HE e o recorte bruto no campo de fora da janela. Pausa julgada e desconto aplicado ficam distinguíveis. `app/ponto/motor_calculo_v2.py:2109–2145` |
| Noturno de relógio e legal | Um escritor intersecta os trechos trabalhados com a união das janelas noturnas da jornada. A régua de empresa e CCT determina a prorrogação e o fator legal. `app/ponto/motor_calculo_v2.py:105–145,1149–1174` · `app/core/regua_cct.py:153–175,428–475` · `app/docs/LEIS.md:85–86` |
| HE por faixa e dobra | Um escritor de HE normal por jornada elegível. O escritor da dobra preserva o tratamento da pausa e a decisão aplicável ao C9. HE100 de feriado é subconjunto, com as mesmas unidades nas leituras. `app/ponto/motor_calculo_v2.py:1663–1701,2173–2219,3308–3345` |
| Ponta da Gestão | A publicação soma os segundos liberáveis da ponta, desconta uma vez a pausa julgada que a atinge e arredonda uma vez na ponta consolidada. A medida fundamenta a decisão, a pendência zera após decisão, e a recusa fica na trilha existente. `app/ponto/motor_calculo_v2.py:2110–2168` · `app/ponto/janela_he.py:192–197` |
| Banco e lavra | Contribuição do par = trabalhado − HE paga − minutos retirados da dobra daquele par. O saldo mensal lê o acumulador aplicável e a meta, quando houver. A lavra escreve rubricas por dia e versão e põe o saldo e o reflexo no ajuste existente. `app/ponto/motor_calculo_v2.py:3175–3181,3842–3865` · `app/ponto/services/dia_pago.py:390–410` · `app/docs/LEIS.md:115` |

**Leitores fechados desta entrega.** No uso elegível, entram a fábrica, o juiz e o adaptador para transporte de identidade, pausa, dia e C9. Entram também o motor mensal, o calculador que lê os períodos, o fechamento, `DiaPago`, o espelho na leitura da publicação e a Gestão da HE na leitura da ponta. No TXT entram apenas aviso, transporte da publicação e veto da tentativa. Emissão por família e rubrica, projeção de grade, ata e calendário, apresentação de retrato e PDF e a sombra seguem seus donos. `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `app/ponto/calculador/nucleo.py:367` · `app/ponto/services/espelho.py:398` · `app/ponto/janela_he.py:197` · `app/folha/porta_export.py:670–693,1500–1507`

**Decisão desconhecida.** Distinguir consulta respondida vazia de consulta indisponível, ausência de dia julgado e ausência de cadastro. Preservar a linha e a lavra anterior. Uma lista ao DP reúne por competência, colaborador, par ou dia quando conhecido, causa e rubricas sem resposta. Usar a porta existente `pautas.services.escrever`, com destino `dp` e a âncora de competência já usada pela Pauta pago × devido. O aviso segue pelo canal existente do fechamento e da folha quando já publicado ali. O v6 conserva o veto mínimo da tentativa TXT. Um tipo, uma tabela ou um fluxo adicional para “não sei” ficam fora do contrato. A ligação automática da lista ao DP na candidata está [nao verificado]. `x_aval.txt:3` · `app/pautas/services.py:176–211` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:194–205` · `app/ponto/services/fechamento.py:1194–1205` · `app/folha/export.py:1439–1471` · `CLAUDE.md:167–172`

**Aviso dos oito medidos.** Para 08 e 10, são cinco avisos simples pelos deltas históricos, com entrega ao DP pelo Ronald conforme o registro. Para 09, a porta é a Pauta pago × devido por rubrica, para os três colaboradores, com o gravado lido e preservado. Comparar em memória `pago`, `devido pela regra antiga` e `devido com HE por jornada sobre os mesmos insumos`. A diferença entre os dois devidos isola a cura. `calcular_devido=True` permite a leitura em memória na guarda, mas o comando aberto usa leitura comum. A comparação contrafactual da 09 precisa selecionar a conta pura de HE, sem ligar a lei de pareamento de 23/11 na competência histórica. O envio ao DP fica [nao verificado]. `app/docs/RELATO.md:3683,3830` · `app/docs/PROMPTS.md:3839–3840` · `app/ponto/services/fechamento.py:639–662,778` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–131,194–205`

## 3. Propriedades fixas

| Propriedade | Asserção e mutante |
|---|---|
| P1 · Partição | `base + cauda = trabalhado` e `base + cauda + recorte + pausa = duração julgada`, ao segundo. Matar crédito ou desconto duplicado. `app/ponto/motor_calculo_v2.py:2059–2145` |
| P2 · Noturno | Relógio ≤ trabalhado. Legal = relógio × fator cadastrado. Matar soma de janelas sobrepostas e prorrogação aplicada a trecho avulso. `app/ponto/motor_calculo_v2.py:105–145,1149–1174` |
| P3 · Ponta | Medida = soma liberável da cauda e do recorte da ponta, arredondada uma vez. O `sim` libera a medida. Matar arredondamento por fragmento e segunda dedução da pausa. `app/ponto/motor_calculo_v2.py:2109–2168` · `app/ponto/janela_he.py:192–197` |
| P4 · Dinheiro | Nenhum minuto entra simultaneamente em HE paga e banco. Matar omissão do abatimento da HE ou da retirada por dobra. `app/ponto/motor_calculo_v2.py:3175–3181` |
| P5 · Idempotência | Repetir com o mesmo insumo gera a mesma partição, aviso e lavra. Matar duplicação de crédito ou aviso na segunda passada. `app/docs/LEIS.md:115,124` · `app/ponto/services/fechamento.py:1194–1205` |
| P6 · Previsto | Variar somente as batidas conserva o cadastro e o previsto usado como previsão. Matar leitura do realizado para preencher o previsto. `app/ponto/services/fechamento.py:947–966` · `app/docs/LEIS.md:138` |
| P7 · Crédito único | O mesmo segundo pertence a um único par creditado. Matar envelope e fragmento creditados juntos no caminho elegível. `app/ponto/motor_calculo_v2.py:2703–2716` |
| P8 · Linha preservada | Dia sem resposta é identificado como tal e o colaborador continua no fechamento. Matar o descarte da linha, a criação de zero financeiro por ausência e a recunhagem do ajuste. `app/ponto/services/fechamento.py:983–989,1194–1205` · `app/ponto/services/dia_pago.py:390–410` |
| P9 · Identidade | Conferir os dois IDs, dia, vínculo, papel, pausa e rubricas. Sem par, conferir a marca órfã. Matar o casamento por instante apenas. `app/ponto/motor_calculo_v2.py:676–760,2772–2782` · `app/ponto/turnos.py:56–70` |
| P10 · Ordem | Permutar as marcas, incluindo as E de mesmo instante `101/111`. Contato entre S e E conserva os dois pares. O menor PK é evidência da fixture. A decisão para marcas simultâneas legítimas e indistinguíveis fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1059–1086` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:218` · `app/ponto/tests/test_par_pelo_turno_he_c31.py:20,43` |
| P11 · Fragmentação | Dividir em trechos contíguos a mesma jornada preserva a medida noturna e o arredondamento da ponta. Dois blocos julgados separados seguem o separador da classe. `app/pon

[truncado em 20000 de 56873 caracteres]

## 13/12 20:14 · sessao f8319bf57fbc · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte com banco e o mutante c3 | onde: app/ponto/tests/test_retratada_um_jeito.py:247

- **E1.** A sondagem busca só a PK de uma retratada do colaborador, sem filtro de data. Sem retratada, devolve `{}` em uma consulta. Com retratada, `marcacoes_cruas_por_dia` decide o dia. Mantive `.first()` para preservar o contrato do dublê do calendário. `app/ponto/services/marcacao_exibida.py:10` `app/ponto/tests/test_retratada_um_jeito.py:181` `app/ponto/turnos.py:3126` `app/chamados/tests/e3_lu3_apoio.py:16`
- **E2.** Em memória, com o juiz real e a carga ORM dublada, o plantão 24×48 com entrada às 23h30 de 08/09 reclamou a saída das 01h de 10/09 para 08/09. O teste com banco fecha o mensal em D e confere o dia e o rótulo no calendário, no espelho web e nos quatro PDFs. Também compara presença, minutos e totais com os valores anteriores à inclusão da retratada. A execução com banco e os renders ficam **[nao verificado]**. `app/ponto/turnos.py:3239` `app/ponto/tests/test_retratada_um_jeito.py:75` `app/ponto/tests/test_retratada_um_jeito.py:118` `app/ponto/tests/test_retratada_um_jeito.py:247`
- **E3.** O teste cadastra uma única retratada em D−45 e exige que ela fique fora das seis saídas. Em memória, a cura devolveu `{}` após três leituras simuladas. A c3 também devolveu `{}`, encerrando na primeira leitura. O teste com banco exige as três consultas para provar que a decisão chegou ao juiz. `app/ponto/tests/test_retratada_um_jeito.py:287` `app/ponto/turnos.py:3131` `app/ponto/turnos.py:3201`

**E4. Consultas adicionais sobre a c3**, por colaborador com apenas a retratada antiga, bem fora da janela. A conta vem dos caminhos de leitura. SQL real **[nao verificado]**.

| Saída | Consultas a mais | Onde |
|---|---:|---|
| Calendário | +2 | `app/colaboradores/services/calendario.py:361` |
| Espelho web | +2 | `app/ponto/services/espelho.py:182` |
| PDF mensal | +2 | `app/relatorios/pdf_espelho.py:271` |
| PDF avulso | +2 | `app/relatorios/views.py:1155` `app/relatorios/pdf_espelho.py:741` |
| PDF lote | +2 por coleta. +4 se coletar no mensal e repetir no informacional | `app/relatorios/services.py:265` |
| PDF e prévia de rescisão | +0. A coleta já passa o mapa cru | `app/relatorios/pdf_espelho.py:264` `app/folha/services/rescisao.py:104` |

As duas consultas leem o histórico cru e o apurável. Se houver marca viva na vizinhança, o custo adicional passa a +6 a +8 por coleta nos leitores que passam pela sondagem, conforme a carga de vínculos. O teto do calendário segue em 55. A medição da rota com retratada antiga fica **[nao verificado]**. `app/ponto/turnos.py:3131` `app/ponto/turnos.py:3171` `app/ponto/turnos.py:3211` `app/escala/alimentacao.py:148` `app/core/tests/test_selo_performance.py:260`

**RED-CERTO.** O mutante abaixo restaura a c3. Em memória, ele apagou a saída D+2 do mapa e reduziu de três para uma as leituras da antiga. Essas são as condições que derrubam a asserção de dia de E2 e a de consultas de E3. O patch passou no `git apply --check`. `app/ponto/services/marcacao_exibida.py:13` `app/ponto/tests/test_retratada_um_jeito.py:271` `app/ponto/tests/test_retratada_um_jeito.py:294`

```diff
--- a/app/ponto/services/marcacao_exibida.py
+++ b/app/ponto/services/marcacao_exibida.py
@@ -1,18 +1,26 @@
+import datetime
+
+from django.utils import timezone
+
+
 ROTULO_RETRATADA = 'Marcação retratada'
 
 
 def retratadas_por_dia(colab, ini, fim, *, marcacoes_cruas=None):
     """Retratadas por PK e pelo dia publicado pelo juiz da marcação. [nao verificado]
 
-    Só o juiz recorta por dia: um turno pode incluir marcas fora da janela civil.
     A rescisão já carrega a projeção crua para exibir também as marcas vivas.
     """
     if marcacoes_cruas is None:
         from ponto.models import Batida
 
+        um_dia = datetime.timedelta(days=1)
+        inicio = timezone.make_aware(datetime.datetime.combine(ini - um_dia, datetime.time.min))
+        limite = timezone.make_aware(datetime.datetime.combine(fim + 2 * um_dia, datetime.time.min))
         candidata = Batida.objects.filter(
             colaborador_id=getattr(colab, 'pk', colab), retratada_em__isnull=False,
-        ).only('pk').order_by('pk').first()
+            timestamp__gte=inicio, timestamp__lt=limite,
+        ).order_by('pk').first()
         if candidata is None:
             return {}
         from ponto.turnos import marcacoes_cruas_por_dia
```

Passaram 16 testes selecionados de Resolver e três catracas estáticas, estas com `unittest.TestCase` no lugar de `SimpleTestCase`. A suíte nova parou no import de `django.contrib`. Os ensaios de template e C11 encontraram módulos Django ausentes. Certificação com banco **[nao verificado]**. `app/ponto/tests/test_resolver_f1a_grade.py:62` `app/ponto/tests/test_resolver_passa_na_frente.py:378` `app/core/tests/test_medida_turno_do_par.py:506` `app/ponto/tests/test_retratada_um_jeito.py:5` `app/ponto/tests/test_resolver_f1a_grade.py:23` `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:294`

## 13/12 20:12 · sessao 8656b9a55220 · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: rodar a suíte Django | onde: app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26

**BLOQUEIA — 0.** O bloqueio anterior fechou. O patch passou em `git apply --check` e recompôs exatamente os dois blobs de produção da c2 indicados no diff, com os testes da c3. O RED anexado rodou quatro testes e falhou apenas nas duas comparações esperadas, pela frase antiga no modelo e na migration. `x_red_c2_patch.txt:1` `x_diff_c3.txt:1` `x_red.txt:12` `x_red.txt:18` [nao verificado]

Reli os dois diffs completos. Os três arquivos cumprem D1–D4. A mudança de produção se limita ao `help_text` do modelo e da `0080`. Os testes cobrem recebimento, anexo posterior, aprovação administrativa e férias avulsas com e sem anexo, exigindo `ferias_derivada` e ausência de gravação. `x_diff_obra.txt:1` `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86`

**FILA — 4 preexistentes**

1. PWA mostra “obrigatório” e permite envio vazio. A ajuda generaliza a espera ao lançamento administrativo. `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23`
2. Aprovação em lote atribui bloqueio por falta de documento a “anexo com tipo que desconta”. `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472`
3. A frase antiga consta na `0051`, e a descrição do selo A4 ainda fala em recusa. `app/ponto/migrations/0051_tipoausencia.py:20` `app/ponto/tests/test_a4_estados_com_porta.py:26`
4. PWA e API oferecem Férias, e a porta veta férias avulsas pela falta de origem. `app/ponto/views.py:2791` `app/api/views.py:1842` `app/ponto/services/ausencia.py:330`

Hash do commit da cópia, execução da suíte Django, persistência real, SQL efetivo e produção [nao verificado]. [nao verificado]

## 13/12 20:08 · sessao 85490d7b3385 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar o RED do espelho na c11 e o erro de Pauta no dry antes da suíte inteira | onde: app/ponto/tests/test_lost_update_ausencia_c7.py:144, app/ponto/services/ausencia.py:1330

O recorte fornecido registra 166 testes verdes na candidata, com uma falha esperada, e os mesmos 166 verdes com `c7_04`. As duas correções da c10 fecham os casos de erro SQL exercitados no recorte. Conferi a cópia em leitura. Identidade Git da cópia, execução independente da suíte, frequência em produção e tempos de espera [nao verificado]. Os testes das duas correções estão em `app/ponto/tests/test_lost_update_ausencia_c10.py:69` e `app/ponto/tests/test_lost_update_ausencia_c10.py:105`.

## BLOQUEIO

1. **O RED do SELECT de insumo perdeu a capacidade de provar a fronteira exigida pela c7 D3.** A c10 passou a limpar o arquivo também na cauda. Com `c7_04`, o SELECT roda fora do `atomic` do INSERT, a limpeza da cauda apaga o PDF e o `atomic` genérico desfaz a linha. O teste continua verde. No espelho **sem transação externa**, o INSERT confirma antes do SELECT deslocado, a exceção sobe e o dia fica gravado. Com o código atual, o erro nesse SELECT desfaz o dia. A lacuna de teste foi criada pela combinação c8/c10. O espelho de produção usa essa porta sem upload, e os chamadores de férias conferidos abrem sua própria transação. Chamador de produção do espelho em autocommit [nao verificado]. O RED da c11 precisa observar o dia gravado ou desfeito pela porta real do espelho, em autocommit. `app/ponto/tests/test_lost_update_ausencia_c7.py:46`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:704`, `app/ponto/services/ausencia.py:1557`, `app/ferias/services.py:575`, `app/ferias/services.py:735`, `app/ferias/services.py:968`.
2. **O dry do cron ganhou duas consultas que podem derrubar a rodada.** Para candidato vencido, erro recuperável no SELECT de Pauta aberta ou de autor escapa do dry, interrompe a fila e impede a linha final de contagem. No apply da c10, o mesmo erro é registrado, a ausência avança, o resultado conta `vencidos=1, pautas=0` para o item e a fila continua. Na main o dry chegava à saída sem consultar Pauta nem autor. É regressão da obra no comando manual e quebra a paridade pedida na c5. O cron agendado usa `--apply`. Ocorrência em produção [nao verificado]. `app/ponto/services/ausencia.py:1324`, `app/ponto/services/ausencia.py:1330`, `app/ponto/services/ausencia.py:1336`, `app/ponto/services/ausencia.py:1408`, `app/ponto/services/ausencia.py:1430`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:24`, `app/config/crons.py:766`.

## 1 e 9. Decisões da c7 e itens da escalada

| Decisão | Veredito na cópia |
|---|---|
| D1 | Cumprida. Abandono percorre Colaboradores por PK, com um único `atomic` e rollback no dry. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:98`. |
| D2 | Cumprida no commit da própria porta. Limpa criada ou reaberta, e preserva a viva devolvida. `app/ponto/services/ausencia.py:427`, `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:487`, `app/ponto/services/ausencia.py:1496`. |
| D3 | Cumprida no código. SELECT do insumo no `atomic` do INSERT. Evento e acordador depois dele. A c10 acrescenta a limpeza da cauda. A prova da fronteira do INSERT está aberta no bloqueio 1. `app/ponto/services/ausencia.py:665`, `app/ponto/services/ausencia.py:690`, `app/ponto/services/ausencia.py:704`. |
| D4 | Cumprida. Compara somente `colaborador_id` após a trava. Se tem Colaborador e falta a Empresa nova, o cartório permite a lavra ordinária e adia a que exige a trava da entrega. `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:102`, `app/ponto/services/cartorio.py:2426`, `app/ponto/services/cartorio.py:2445`, `app/ponto/services/cartorio.py:2495`. |
| D5 | Cumprida. Gate e foto usam peça local. O clique na irmã sem peça é recusado e o clique na raiz pode aprovar o grupo. O dublê tem `documento` e autor. `app/ponto/services/ausencia.py:863`, `app/ponto/services/ausencia.py:880`, `app/ponto/services/ausencia.py:1197`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1790`. |
| D6 | Cumprida no predicado, por status e prazo, com férias fora. O RED de peça local permanece e o de releitura sob trava ficou com a mudança de prazo. `app/ponto/services/ausencia.py:1341`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`, `app/ponto/tests/test_lost_update_ausencia_c5.py:356`. |
| D7 | Cumprida por leitura. Seis casos no arquivo c7, relógio fixo e nenhum callback definido dentro de laço capturando variável. Ruff desta cópia [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:25`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D8 | Sete patches fornecidos. Seis ficam vermelhos no recorte e `c7_04` sobrevive, bloqueio 1. Motivo observado de cada morte sem traceback [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:72`, `app/ponto/tests/test_lost_update_ausencia_c7.py:95`, `app/ponto/tests/test_lost_update_ausencia_c7.py:124`, `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`, `app/ponto/tests/test_lost_update_ausencia.py:402`, `app/ponto/tests/test_lost_update_ausencia_c7.py:212`. |
| D9 | O inventário do código está abaixo. A entrega integral da c7 e a completude do seu `r.md` [nao verificado]. O fallback de tipo vazio já existia na view da main e agora usa a linha travada. `app/ponto/views.py:3044`, `app/ponto/services/ausencia.py:736`. |

| Item da escalada | Fechamento e produtor |
|---|---|
| 1. Abandono por nome | **Fechou** a inversão específica com a regularização de vários donos. A main já podia tomar Colaborador por nome via lavra. A obra ampliou isso aos dias já cobertos e depois ordenou por PK. Há produtor manual de RH e regularização externa. `app/ponto/management/commands/marcar_abandono_provisorio.py:35`, `app/chamados/services/regularizacao_ext.py:104`, `app/config/crons.py:1516`. |
| 2. Órfão no commit e após INSERT | **Fechou no código** para commit recusado da reabertura, SELECT de insumo e cauda do nascimento genérico/INSS. A regressão do órfão após rollback nasceu com a transação externa da obra. Painel, PWA e app produzem upload. A fronteira de férias tem a lacuna de prova do bloqueio 1. `app/ponto/services/ausencia.py:450`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:706`, `app/ponto/views.py:2631`, `app/ponto/views.py:2766`, `app/api/views.py:1777`. |
| 3. Troca de Empresa interrompe a fila | **Fechou** a recusa criada na obra. Cadastro de Colaborador é produtor da troca. Troca do próprio FK de Colaborador da Ausência ainda recusa, com escritor de produção desse FK [nao verificado]. `app/colaboradores/views.py:1390`, `app/colaboradores/views.py:1418`, `app/ponto/services/ausencia.py:102`, `app/ponto/tests/test_lost_update_ausencia_c7.py:183`. |
| 4. Gate pela raiz | **Fechou**, voltando ao gate local da main. Alinhar a peça referenciada entre portas saiu do escopo por decisão escrita no laço. O painel consome irmãs legadas. Escritor atual de `documento_referencia` [nao verificado]. `app/ponto/services/ausencia.py:880`, `app/ponto/views.py:2844`, `app/ponto/tests/test_lost_update_ausencia.py:402`. |
| 5. Vencida com peça local fora da fila | **Fechou**, voltando ao universo da main. O cron alcança a combinação legada. O anexo normal muda estado no mesmo ato. A exigência antiga de documento continua no texto da Pauta mesmo nesse caso. Estoque legado e produtor normal dessa combinação [nao verificado]. `app/ponto/services/ausencia.py:1157`, `app/ponto/services/ausencia.py:1341`, `app/ponto/services/ausencia.py:1415`. |

A c7 introduziu um problema de teste no ponto de injeção, corrigido pela c8 conforme o histórico fornecido. A cauda ainda exposta após o SELECT e a transação que podia perder o vencimento já vinham da c6. Defeito de produção novo atribuível especificamente ao delta c7 [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c7.py:144`, `app/ponto/services/ausencia.py:667`, `app/ponto/services/ausencia.py:704`, `app/ponto/services/ausencia.py:1358`.

## 2. Campos, escritores e leitores

| Campos | Quem escreve e quem lê |
|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | Lançamento e edição escrevem as entradas. `Ausencia.save` deriva fim, dias e minutos. Transição e curador persistem derivados. H06 chama a edição e lê identidade/valor sob trava. Leem precedência, sobreposição, folha, cartório e H06. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:759`, `app/ponto/services/ausencia.py:1119`, `app/ponto/services/ausencia.py:1923`, `app/ponto/models.py:881`, `app/ponto/precedencia.py:430`, `app/ponto/turnos.py:2950`, `app/folha/export.py:70`, `app/ponto/signals.py:142`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:144`. |
| `status`, `prazo_documento` | Lançamento inicializa. `mudar_estado` grava o estado e derruba o prazo ao sair da espera de documento. Reabertura e rejulgamento podem repor prazo. Anexo, DP e cron delegam. Férias têm rejeição pela origem. Leem painel, app, cron, folha e consumidores do signal. `app/ponto/services/ausencia.py:580`, `app/ponto/services/ausencia.py:809`, `app/ponto/services/ausencia.py:1110`, `app/ponto/services/ausencia.py:1163`, `app/ponto/services/ausencia.py:1341`, `app/ponto/services/ausencia.py:1490`, `app/ponto/services/ausencia.py:1664`, `app/ponto/views.py:2845`, `app/api/views.py:3066`, `app/folha/export.py:87`, `app/ponto/signals.py:277`. |
| `documento`, `descricao` | Lançamento, anexo e reabertura gravam documento. Lançamento, edição, decisão e reabertura gravam descrição. Gate, download, reenvio, lote de atestados e troca leem a peça. Reabertura e backfill leem descrição. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:768`, `app/ponto/services/ausencia.py:880`, `app/ponto/services/ausencia.py:1157`, `app/ponto/services/ausencia.py:1236`, `app/ponto/services/ausencia.py:1484`, `app/ponto/services/ausencia.py:1674`, `app/ponto/views.py:2206`, `app/api/views.py:1807`, `app/ponto/services/atestados_lote.py:46`, `app/ponto/portas/celula.py:801`. |
| `aprovado_por`, `aprovada_em`, `hora_ini`, `hora_fim`, `atualizado_em` | Lançamento aprovado e decisão carimbam. O modelo preenche `aprovada_em` quando falta. Decisão com período grava as horas. Edição, curador, alteração de período e rejeição de férias gravam `atualizado_em`. Leem cartão, cobertura parcial, cartório e H06. `app/ponto/services/ausencia.py:594`, `app/ponto/services/ausencia.py:767`, `app/ponto/services/ausencia.py:1174`, `app/ponto/services/ausencia.py:1226`, `app/ponto/services/ausencia.py:1664`, `app/ponto/services/ausencia.py:1923`, `app/ponto/models.py:827`, `app/ponto/models.py:881`, `app/ponto/services/dia_decidido.py:555`, `app/ponto/turnos.py:2731`, `app/ponto/services/cartorio.py:383`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:154`. |
| `colaborador`, `registrado_por`, `chamado_origem`, `agendamento_ferias`, `hora_extra_100`, `criado_em`, `documento_referencia` | INSERT grava dono, autor, origens e opção de HE. O modelo carimba criação. O backfill e sua reversão gravam a origem de férias. Dono é lido no escopo e na trava, autor no gate, chamado na materialização, agendamento no espelho, criação na API, referência no download e nos grupos. A exclusão da raiz pode zerar sua referência. Leitor produtivo de `Ausencia.hora_extra_100`, produtor atual da referência e escritor de CID da F3 [nao verificado]. `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:599`, `app/ponto/services/ausencia.py:1760`, `app/ponto/services/ausencia.py:1868`, `app/ponto/models.py:788`, `app/ponto/models.py:804`, `app/ponto/models.py:826`, `app/ponto/services/ausencia.py:95`, `app/ponto/services/ausencia.py:889`, `app/ponto/views.py:2206`, `app/api/views.py:1817`, `app/docs/BACKLOG.md:2658`. |

**FILA herdada, com produtor.** Rejeição em lote e cancelamento individual/em lote ainda compõem `descricao` com a foto anterior à trava. Podem sobrescrever a descrição que Corrigir gravou no meio. O antes da auditoria de cancelamento também vem da foto. Os dois saves integrais do pedido literal foram substituídos por `update_fields`, e o escritor de estado decide depois da releitura. A prova específica do CID na árvore F3 [nao verificado]. `app/ponto/views.py:2494`, `app/ponto/views.py:2530`, `app/ponto/views.py:2978`, `app/ponto/services/ausencia.py:773`, `app/ponto/services/ausencia.py:1099`, `app/ponto/services/ausencia.py:1236`, `app/ponto/services/ausencia.py:1923`.

## 3. Ordem de trava e retenção

| Caminhos que se cruzam | Ordem, volta e comparação com a main |
|---|---|
| Genérico × genérico, inclusive abandono × primeiro INSERT/reabertura | A main podia começar por Ausência ou pela chave viva do INSERT e só então pedir Empresa e Colaborador pelo signal. O caminho novo toma Empresa → Colaborador → Ausência ou chave, antes do conflito. A volta específica entre produtores genéricos fecha. Empresa e Colaborador usam `FOR NO KEY UPDATE`. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:99`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:665`, `app/ponto/signals.py:170`, `app/ponto/services/cartorio.py:1084`, `app/folha/export.py:612`, `app/chamados/models.py:3201`. |
| Genérico × INSS, Resolver e plantio | INSS e Resolver entram com Colaborador e então vão para Ausência. Plantio entra com Colaborador → Disputa → Chamado → Pergunta e depois pode escrever Ausência. O signal pode percorrer Ausência → lavra → Disputa/Chamado. Para o mesmo dono, Colaborador comum serializa esses percursos. Com Colaborador sem a Empresa correspondente, a porta pula Empresa e o cartório adia a lavra que a exige. A main já tinha as origens com travas e a volta pelo signal. Fecho de ciclo por vínculos entre donos distintos [nao verificado]. `app/ponto/views.py:2628`, `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/veredito_celula.py:505`, `app/chamados/services/materializacao.py:1105`, `app/chamados/services/materializacao.py:2344`, `app/chamados/services/materializacao.py:2463`, `app/ponto/services/cartorio.py:1128`, `app/ponto/services/cartorio.py:2426`. |
| Abandono × regularização externa ou backfill de fio | Regularização externa fecha o conjunto de Colaboradores por PK, depois Disputas, Chamados e Perguntas. O backfill executável toma Empresas por PK antes dos donos. O abandono agora percorre Colaboradores por PK. O conserto fecha a inversão por nome. O abandono ainda pode passar ao próximo dono carregando travas da lavra do anterior. Ciclo adicional sobre o mesmo fio [nao verificado]. `app/chamados/services/regularizacao_ext.py:104`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`, `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`. |
| Troca de plantão × ato de Ausência | A troca trava as cartas de Ausência por PK e depois pede Colaborador em `editar_dia`. Os atos genéricos passam no sentido Colaborador → Ausência. A volta já era possível na main por portas que entravam com Colaborador e reabriam uma linha. Corrigir e Anexar ampliam o lado inverso na obra. **FILA.** Chamador de produção da troca [nao verificado]. `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:812`, `app/ponto/services/ausencia.py:99`, `app/ponto/services/ausencia.py:1142`, `app/ponto/views.py:2628`. |
| Férias × Empresa/Colaborador/Ausência | Criar Agendamento começa por Período. Cancelar/remarcar começa Agendamento → Período → Ausência. O save/delete do espelho pode chegar a Empresa e Colaborador pelo signal. Backfill da origem trava Agendamentos com Período no join e depois Ausências. São ordens herdadas. Na direção oposta, a porta genérica recusa a derivada, e conflito/precedência fazem leitura. Caminho de volta que espere pelo mesmo Agendamento, Período ou espelho [nao verificado]. `app/ferias/services.py:575`, `app/ferias/services.py:646`, `app/ferias/services.py:691`, `app/ferias/services.py:735`, `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:1653`, `app/ponto/services/ausencia.py:1847`, `app/ponto/turnos.py:2950`. |
| Intervalo × ato sobre outro dono | O intervalo conserva a seleção de irmãs abertas e a percorre na ordem do queryset. A obra passou a tomar Colaborador antes de cada Ausência. Se houver grupo legado com mais de um dono, essa ordem pode divergir da ordem global de Colaboradores por PK. A main já podia tomar donos via lavra. Produtor atual do grupo, existência do dado e fechamento de ciclo [nao verificado]. `app/ponto/views.py:2845`, `app/ponto/views.py:2870`, `app/ponto/views.py:2932`, `app/ponto/views.py:2942`, `app/ponto/models.py:833`, `app/chamados/models.py:3180`. |

Além de INSS, Resolver, plantio e férias, entram em transação o abandono, que acumula travas, e a regularização de turno órfão, que já gravou a Justificativa e pode ter tomado donos pelo signal. A resposta simples da disputa chama a materialização depois do seu `atomic` local. O backfill executável citado pode carregar travas do lote até a materialização. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/regularizacao.py:87`, `app/ponto/services/regularizacao.py:116`, `app/ponto/signals.py:188`, `app/chamados/services/disputa_emissao.py:1520`, `app/chamados/services/disputa_emissao.py:1632`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:467`.

| Porta | Até onde Empresa pode ficar presa |
|---|---|
| Batida | A batida comum não chama `criar_ausencia`. A lavra síncrona e o recálculo podem esperar a Empresa que a ausência segura. Retenção própria vai até a fronteira da lavra ou do recálculo. `app/ponto/registro_batida.py:222`, `app/ponto/registro_batida.py:254`, `app/ponto/signals.py:159`, `app/ponto/services/cartorio.py:1064`, `app/ponto/services/fechamento.py:2256`. |
| App, PWA, painel comum, copiloto | Do início da consulta de conflito ao commit ou rollback local. Reenvio pode tomar Empresa de novo no ato separado de anexar. INSS chega com Colaborador e pula Empresa quando não a detém, inclusive na lavra que precise dela. `app/ponto/services/ausencia.py:81`, `app/ponto/services/ausencia.py:437`, `app/api/views.py:1809`, `app/ponto/views.py:2628`, `app/ponto/views.py:2766`, `app/core/views_ia.py:997`. |
| Painel de decisão e lotes | Aprovar/rejeitar intervalo segura até o fim do grupo ou da transação externa. Lotes HTTP fecham por item. H06 segura por linha, inclusive no dry e durante o `fsync` do apply. `app/ponto/views.py:2451`, `app/ponto/views.py:2492`, `app/ponto/views.py:2870`, `app/ponto/views.py:2942`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:136`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:259`. |
| Cron e comandos | Cron de documento segura por item com ação, inclusive durante Pauta, e solta antes da cobrança na execução agendada. Passivo de status e curador, por linha. Abandono segura desde a primeira aquisição até o fim do comando inteiro, inclusive no dry. Na main, dia já coberto podia retornar sem travar e a retenção de Empresa dependia da lavra. O TXT disputa essa mesma Empresa. Duração e impacto medidos [nao verificado]. `app/ponto/services/ausencia.py:1324`, `app/ponto/services/ausencia.py:1358`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/services/ausencia.py:1911`, `app/ponto/management/commands/marcar_abandono_provis

[truncado em 20000 de 44388 caracteres]

## 13/12 20:07 · sessao b19e5085ca58 · CONFERENCIA-MAO-DUPLA-1312-1940 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se a passada única dispensa a reconferência quando o recibo é exigível | onde: CLAUDE.md:223

**1. Divergências da conferência anterior**

- Regressão criada pela volta — respondida. Barra. `x_aval.txt:1`, `CLAUDE.md:163`.
- Bug provado no caminho da fatia — respondida. Barra e exige cura. `x_aval.txt:1`, `CLAUDE.md:24–25`, `CLAUDE.md:163–165`.
- Entrega obrigatória ou PRONTO faltante — respondida. Barra. `x_aval.txt:1`, `CLAUDE.md:164`.
- Dúvida de origem, alcance ou regra — respondida. Vai à lista em mão dupla abrangida pelo aval. `x_aval.txt:1`, `CLAUDE.md:167`.
- Inteira vermelha — respondida. Barra pelo portão da suíte. `x_aval.txt:1`, `CLAUDE.md:172`. [nao verificado]
- Laço — em aberto. Quando o laço dispara, ele segura novo construtor? **A)** Sim, até aplicar a decisão. **B)** Só se houver bloqueio provado pelo PRINCÍPIO. `x_aval_1940.txt:2`, `x_aval.txt:1`, `CLAUDE.md:212–218`.
- Reconferência — em aberto. A correção de redação exige nova passada quando o recibo é exigível? **A)** Reconferência verde. **B)** Passada única com dispensa literal por ID. `x_aval_1940.txt:2`, `x_aval.txt:1`, `CLAUDE.md:221–225`, `bin/disjuntor.py:3388–3398`.
- Concorrência, schema e multi-tenant — respondida. Ficam fora da regra nova, com rito inteiro mesmo se o juiz der falso. `x_aval.txt:1`, `CLAUDE.md:172–174`.
- Pétrea — respondida. Fica fora da regra nova e segue como mão única, com opus final completo e `APROVA-DIFF` antes do merge. `x_aval.txt:1`, `CLAUDE.md:293–302`.

**2. Pouso** [nao verificado]

Em mão dupla abrangida, barram **dinheiro gravado errado, mexer em competência exportada, corromper ou misturar dado em silêncio e mudança sem volta**, além de regressão da volta, bug provado no caminho, entrega obrigatória ou PRONTO faltante e inteira vermelha. Dúvida e demais achados sem bloqueio vão ao RELATO. Com os portões satisfeitos, a obra pousa com a lista. Diff ilegível é mão única pelo juiz. `x_aval_1940.txt:2–3`, `x_aval.txt:1`, `CLAUDE.md:159–172`, `bin/mao_unica.py:220–237`.

A edição da regra também tem uma pendência de execução. Qual vaga vale para o Codex escrever o `CLAUDE.md`? **A)** A primeira após o pouso do wrapper que permite a escrita. **B)** A próxima vaga de ferramenta, com aval para opus escrever e outro opus conferir. O wrapper da cópia ainda recusa esse diff. Vigência em produção [nao verificado]. `x_aval_1940.txt:4`, `CLAUDE.md:297–305`, `bin/codex_pergunta.sh:283–290`, `bin/codex_pergunta.sh:355–366`.

**3. Trechos a alinhar**

- `CLAUDE.md` — “Duvida bloqueia”, “a criterio”, “sem construtor novo”, “reconferencia verde” e “mao dupla homologa pela evidencia”, que enumera mutantes sem remeter à proporcionalidade. `CLAUDE.md:167`, `CLAUDE.md:172–174`, `CLAUDE.md:212–225`, `CLAUDE.md:306–307`. [nao verificado]
- `.claude/skills` — na cura, “Bloqueio confirmado volta para cura”, “LACO [...] e B3 valem nos proprios termos” e o alcance de “verificacao FINAL pelo Codex”. Em paradas, vincular “reprovacoes vao a lista” ao escopo do aviso B3 no merge. Na conferência, explicitar a ressalva do recibo conforme a decisão. `.claude/skills/cura-e-selos/SKILL.md:42–57`, `.claude/skills/paradas-e-avais/SKILL.md:20–28`, `.claude/skills/codex-e-agentes/SKILL.md:68`.
- `CORTES.md` — registrar a emenda ao lado de “MAO DUPLA pousa com a lista do que falta” e “nos demais, a criterio”, pela fonte `CORTES.json`. `app/docs/CORTES.md:3`, `app/docs/CORTES.md:645–646`.
- `LEIS.md` — remeter “TODA obra [...] opus final [...] sem excecao” e o ciclo da L-126 à proporcionalidade do PRINCÍPIO. `app/docs/LEIS.md:149`, `app/docs/LEIS.md:224`, `app/docs/CORTES.md:645`.
- Verificador — trocar “Produtor incerto = [nao verificado] e bloqueia” pela regra com seu alcance e aplicar o mesmo critério aos itens que “voltam a bloqueio”. `.claude/agents/verificador.md:19–25`.

**4. Minuta mínima, com a opção A para laço e reconferência**

Substituir `Duvida bloqueia.` por `Dúvida bloqueia fora da exceção de mão dupla abaixo.` Inserir o bloco após `a criterio.`, antes de `MENOS-E-MAIS`. `CLAUDE.md:167`, `CLAUDE.md:174–175`.

> Em mão dupla pelo juiz único, fora de concorrência, schema, multi-tenant e pétrea, dúvida e achado de verificador, conferência de aval ou laço sem bloqueio deste PRINCÍPIO vão ao RELATO e, por si, não seguram construtor nem pouso. O laço mantém a pausa até a decisão. Cumpridos os portões, a obra pousa com a lista. A conferência tem uma passada e corrige redação no ato. Se o recibo for exigível, texto corrigido requer reconferência verde ou dispensa literal. (`x_aval_1940.txt:2–3`, `x_aval.txt:1`, `CLAUDE.md:162–174`, `CLAUDE.md:212–225`) [nao verificado]

## 13/12 20:07 · sessao 4d0d5f332942 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: escrever o contrato v6 e registrar a fatia 2 | onde: x_aval.txt:1 [nao verificado]

**1. O aval fecha a divergência.** A opção B limita a entrega da lei de 23/11 e do C9 ao 12x36 atual desde 2026-11 e leva o restante à fila. Nesse recorte, motor e calculador recebem o mesmo C9 do juiz do turno. O V3 item 1 segue exigindo cauda no trabalhado integral, 0 HE automática na cauda, pendência na Gestão inclusive com dobra e banco igual à base em dia sem C9. O PAR-POUSO mantém o gravado preservado neste pouso e o B3 condicionado ao opus final novo. `x_aval.txt:1` · `x_aval_1945.txt:2–3` · `x_par_pouso.txt:1` · `app/docs/PROMPTS.md:2852,3668` · `app/docs/RELATO.md:4719`

**2. Fora do recorte, os dois caminhos ficam no legado da main.** Isso vale para `Motor12x36` legado, `MotorTurnoPartido`, `MotorTurnoPartidoNoturno`, `MotorComercial`, `MotorPlantao`, `MotorIntermitente` e `Motor12x36ComEscala` com ciclo diferente de `12x36`. Vale também para o 12x36 atual antes de 2026-11. Em todos esses casos, o motor mantém o pareamento legado, o calculador lê os períodos legados e o C9 existente da lista continua lendo as separações pelo teto do dia. A paridade numérica da candidata com a main e o `PROXIMO` ficam [nao verificado]. `x_aval.txt:1` · `x_aval_1945.txt:2–4` · `app/ponto/motor_calculo_v2.py:578,3896,3983` · `app/ponto/calculador/nucleo.py:367` · `app/ponto/services/teto_na_lista.py:68`

**3. Linhas propostas**

`DESENHO PAR-PELO-TURNO: lei=juiz unico; C9 do juiz do turno (_turnos_do_juiz, app/ponto/motor_calculo_v2.py:970) nos leitores do 12x36 atual desde 2026-11; merge so da arvore que o opus final NOVO aprovar.` `x_aval.txt:1` · `app/docs/RELATO.md:175,4719`

`PAR-PELO-TURNO — fatia 2 (lei de 23/11 e C9) — após o pouso do v6, entregar o alcance adiado da lei de 23/11 e unificar no juiz do turno o C9 do Partido e do Comercial no motor e no calculador.` O título distingue a nova linha da fatia 2/4 do TXT. `x_aval.txt:1` · `app/docs/BACKLOG.md:3323`

## 13/12 20:04 · sessao 799cd53c793b · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: anexar o patch e a saída do RED da c2 | onde: x_brief.md:26

**BLOQUEIA**

1. **Entrega da c3.** Falta o patch do RED pedido no brief. A entrega relata duas falhas de literal, e a saída da volta traz apenas `rc=0`. Reconstituí a c2 em memória e confirmei as duas falhas esperadas. A execução original na base exata fica [nao verificado]. `x_brief.md:26` `x_entrega.md:8` `x_red.txt:1`

**Brief**

- **D1 — Cumprida.** Frase exata no modelo e na mesma `0080`. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2 — Cumprida.** O selo confere os dois literais, recebimento, anexo posterior e aprovação administrativa com e sem exigência. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37`
- **D3 — Cumprida.** Datas fixas, com e sem anexo, código `ferias_derivada` e consulta de ausência de linha. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86`
- **D4 — Cumprida no diff fornecido.** Três arquivos, com a alteração de produção restrita ao `help_text`. `x_diff_obra.txt:1` `x_diff_c3.txt:1`

**Migration.** Depende de `0079_alter_batida_origem_s84` e é a única folha de `ponto` na cópia. O `AlterField` muda só o estado do Django. No banco, o efeito esperado é o registro em `django_migrations`, sem DDL nem alteração dos dados de ausência. SQL efetivo e colisão com a main viva [nao verificado]. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:7` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:11` `app/ponto/migrations/0051_tipoausencia.py:20`

**Portas.** PWA e API recebem pedido novo válido em `aguardando_documento` quando o fluxo exige o comprovante. Painel e INSS administrativo gravam `aprovada` sem arquivo. Férias agendadas também nascem `aprovada`. O avulso é recusado pela origem, com ou sem anexo. Atestados Lote consulta e exporta. Aprovação em lote pode barrar a decisão de um pedido já recebido. O cron de documentos encaminha vencidos ao DP, e o comando de abandono lança falta sem anexo. O envio de anexo a uma ausência existente exige arquivo no painel e na API. Cliente nativo e produção [nao verificado]. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/ponto/services/ausencia.py:938` `app/ponto/views.py:2631` `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:1389` `app/relatorios/views.py:385` `app/ponto/views.py:2455` `app/ponto/services/ausencia.py:1177` `app/ponto/management/commands/marcar_abandono_provisorio.py:76` `app/ponto/views.py:2236` `app/api/views.py:3092`

**FILA**

1. **Preexistente.** PWA mostra “obrigatório” por tipo pago e permite envio vazio. A ajuda generaliza a espera ao lançamento administrativo. Cadastro e lista exibem rótulos próprios. `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/templates/ponto/tipos_ausencia.html:43`
2. **Preexistente.** Aprovação em lote atribui o bloqueio sem documento a “anexo com tipo que desconta”. `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472`
3. **Preexistente.** Literal antigo na `0051`, recusa histórica no ticket e descrição no presente no selo A4, cujo teste confirma recebimento. `app/ponto/migrations/0051_tipoausencia.py:20` `app/docs/TICKETS.md:1039` `app/ponto/tests/test_a4_estados_com_porta.py:27` `app/ponto/tests/test_a4_estados_com_porta.py:112`
4. **Preexistente.** PWA e API oferecem Férias entre os tipos do catálogo, embora o pedido avulso seja vetado pela origem. `app/ponto/views.py:2791` `app/api/views.py:1824` `app/ponto/migrations/0052_seed_tipoausencia.py:23` `app/ponto/services/ausencia.py:330`

**RED e mutantes.** Na repetição independente em memória, a c3 passou 4/4, a c2 reconstituída falhou nos dois literais e os nove patches passaram em `git apply --check`. Os mutantes morreram, em ordem, pelo texto do modelo, texto da migration, recusa, prazo do pedido, transição após anexo, aprovação administrativa, prazo administrativo ausente, prazo indevido e falta da guarda de férias. Suíte Django e persistência real [nao verificado]. `x_red.txt:2` `x_red.txt:3` `x_red.txt:11` [nao verificado]

## 13/12 20:04 · sessao 6788b30a24d0 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte HTTP e Opus verificar os mutantes | onde: app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154

A cura está nos três arquivos do brief. A falha na leitura do aviso agora propaga antes de gravar posto ou histórico. O teste novo do `fetch` passa contra a BASE indicada, que já entrega o aviso no corpo, e falha com o mutante que restringe o aviso da retirada a HTMX. `app/colaboradores/views.py:348`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:721`, `app/colaboradores/views.py:1497`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154`

| Decisão | Implementação e RED contra `bdb7f8bf63f342e83270c728d253ab774d862eb3` |
|---|---|
| **E1** | As quatro portas leem o vínculo após as validações de entrada e permissão e antes do `atomic` de escrita. Com duplos em memória, a BASE falhou nas quatro portas ao conferir posto e histórico intactos e ao conferir o estado no instante da leitura. O mutante reproduziu as duas falhas na transferência. `app/colaboradores/views.py:331`, `app/colaboradores/views.py:681`, `app/colaboradores/views.py:711`, `app/colaboradores/views.py:1478`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:173`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:206` |
| **E2** | O código captura os nomes antes da escrita. O formatador recebe valores já carregados. Na BASE e no mutante, a falha ao ler o nome do posto do vínculo encontrou posto e histórico já alterados. A verificação abrange a montagem do aviso. A renderização do painel e da linha HTMX também faz suas consultas preexistentes. `app/colaboradores/services/aviso_posto.py:4`, `app/colaboradores/services/aviso_posto.py:12`, `app/colaboradores/views.py:394`, `app/colaboradores/views.py:644`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:217` |
| **E3** | O carregador **não lê o posto do cadastro**. Ele extrai a chave do colaborador, consulta células e vínculos por essa chave e carrega o posto pelo FK do vínculo. A BASE passou no caso sem vínculo. O mutante que usa o posto do cadastro produziu um aviso indevido nesse caso. `app/escala/alimentacao.py:328`, `app/escala/alimentacao.py:361`, `app/escala/alimentacao.py:150`, `app/colaboradores/services/aviso_posto.py:6`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:116` |
| **E4** | Cada porta lê `localdate()` uma vez. `vincular_posto` reutiliza essa data no histórico. Inclusão, retirada e transferência conservam `date.today()` no histórico. A exceção do aviso fica fora do tratamento legado de erro. As respostas preservam os textos, os casos sem aviso, o cabeçalho HTMX e o corpo do painel. A BASE passou na data isolada e falhou na ordem da leitura. O mutante da data foi detectado pelas duas chamadas a `localdate()`. `app/colaboradores/views.py:348`, `app/colaboradores/views.py:366`, `app/colaboradores/views.py:393`, `app/colaboradores/views.py:647`, `app/colaboradores/views.py:701`, `app/colaboradores/views.py:728`, `app/colaboradores/views.py:1512`, `app/colaboradores/views.py:1523`, `app/colaboradores/services/aviso_posto.py:12`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:173` |
| **E5** | Inclusão e retirada conferem o aviso no corpo sem `HX-Request`, como no `fetch` da tela. As duas passam contra a BASE. O mutante falhou na asserção do aviso no corpo da retirada, com os controles de inclusão por `fetch` e retirada por HTMX passando. `app/templates/colaboradores/postos.html:98`, `app/templates/colaboradores/postos.html:130`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:147`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154` |

Passaram 21 verificações estruturais com `unittest.TestCase` no lugar de `SimpleTestCase`. Os REDs acima foram executados com os corpos das views e dos testes e duplos em memória para requisição, persistência, relógio e renderização. Suíte HTTP com Django e banco, navegador e produção [nao verificado]. A divergência para a certificação é o RED contra a BASE em E5, pois o comportamento já existe nesse hash. `app/core/tests/test_contract_excecoes_engolidas.py:112`, `app/ponto/tests/test_bo0611_05_leitores_geo.py:114`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352`, `app/core/tests/test_contract_juiz_tela.py:22`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154`

Os patches passaram individualmente em `git apply --check` na raiz da cópia.

**E1. Voltar a ler o vínculo depois de gravar a transferência.** `app/colaboradores/views.py:1496`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -1496,4 +1496,2 @@
     empresa_anterior = colaborador.empresa
-    hoje = timezone.localdate()
-    posto_vinculo = carregar_posto_do_vinculo(colaborador, hoje)
     nome_posto = novo_posto.nome
@@ -1522,2 +1520,4 @@
     from django.urls import reverse
+    hoje = timezone.localdate()
+    posto_vinculo = carregar_posto_do_vinculo(colaborador, hoje)
     aviso = aviso_posto(posto_vinculo, novo_posto.pk, nome_posto)
```

**E2. Adiar a leitura do nome do posto do vínculo até a montagem do texto.** `app/colaboradores/services/aviso_posto.py:9`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -8,3 +8,3 @@
         return None
-    return vinculo.posto_id, vinculo.posto.nome
+    return vinculo.posto_id, lambda: vinculo.posto.nome
 
@@ -23,2 +23,2 @@
         cadastro = f'Posto do cadastro: {posto_nome}.'
-    return f'{cadastro} Para escala e feriado, o vínculo de hoje segue no posto {vinculo_posto_nome}.'
+    return f'{cadastro} Para escala e feriado, o vínculo de hoje segue no posto {vinculo_posto_nome()}.'
```

**E3. Usar o posto do cadastro como fonte do vínculo.** `app/colaboradores/services/aviso_posto.py:4`

```diff
--- a/app/colaboradores/services/aviso_posto.py
+++ b/app/colaboradores/services/aviso_posto.py
@@ -1,10 +1,6 @@
-from escala import alimentacao
-
-
 def carregar_posto_do_vinculo(colaborador, hoje):
     """Carrega o id e o nome do posto do vínculo antes da troca no cadastro."""
-    vinculo = alimentacao.vinculo_do_dia_carregado(colaborador, hoje)
-    if vinculo is None or vinculo.posto_id is None:
+    if colaborador.posto_id is None:
         return None
-    return vinculo.posto_id, vinculo.posto.nome
+    return colaborador.posto_id, colaborador.posto.nome
 
```

**E4. Ler `localdate()` novamente ao gravar o histórico.** `app/colaboradores/views.py:366`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -365,3 +365,3 @@
             salvar_inteiro(colaborador, 'posto')
-            registrar_mudanca(colaborador, 'posto', str(_posto_antes or '-'), str(posto), hoje,
+            registrar_mudanca(colaborador, 'posto', str(_posto_antes or '-'), str(posto), timezone.localdate(),
                               autor=request.user, posto=posto, motivo='transferencia')
```

**E5. Entregar o aviso de retirada apenas por HTMX.** `app/colaboradores/views.py:732`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -731,3 +731,4 @@
         )
-    return painel_posto(request, pid, aviso=aviso_posto(posto_vinculo, None, None))
+    aviso = aviso_posto(posto_vinculo, None, None) if request.headers.get('HX-Request') == 'true' else ''
+    return painel_posto(request, pid, aviso=aviso)
 
```

## 13/12 20:03 · sessao f7a8747404f3 · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o teste em PostgreSQL na base e com c7_04 | onde: app/ponto/tests/test_lost_update_ausencia_c10.py:106

- **G1.** O teste persiste um agendamento sem disparar seu espelho, chama `criar_ausencia` e confirma que a linha já existe antes da injeção. O `execute_wrapper` injeta divisão por zero no `SELECT` do insumo. O teste exige uma única falha com SQLSTATE `22012` e confirma que a mesma exceção chega ao chamador. `app/ponto/tests/test_lost_update_ausencia_c10.py:106`, `:128`, `:134`, `:140`
- **G2.** A contagem do agendamento roda depois da exceção, fora do wrapper e em autocommit. O teste não faz rollback antes dessa consulta. `app/ponto/tests/test_lost_update_ausencia_c10.py:25`, `:134`, `:143`, `:144`
- **G3.** A alteração ficou no arquivo de teste. O relógio usa `AGORA` fixo e as datas da fixture usam literais e `HOJE`. `app/ponto/tests/test_lost_update_ausencia_c10.py:29`, `:106`, `app/ponto/tests/test_lost_update_ausencia.py:28`, `:30`

**RED esperado para `c7_04`.** O mutante move `_insumo_da_folha` de dentro do `atomic` do `INSERT` para a chamada de projeção. Com agendamento, a porta usa `nullcontext`. Assim, quando o `SELECT` falha no mutante, o `INSERT` já foi confirmado e a contagem deve encontrar uma linha. Mensagem esperada: `1 != 0 : A falha no SELECT do insumo deve desfazer o INSERT do espelho.` `app/ponto/services/ausencia.py:437`, `:665`, `:667`, `:704`, `app/ponto/tests/test_lost_update_ausencia_c10.py:144`

A sintaxe do teste e o deslocamento do mutante em memória foram conferidos. `app/ponto/tests/test_lost_update_ausencia_c10.py:106`, `app/ponto/services/ausencia.py:665`

**Pendências.** A passagem na base e a falha do mutante pela mensagem prevista ficam para o Code confirmar em PostgreSQL. Ruff ficou pendente porque o executável estava indisponível. [nao verificado]

## 13/12 20:03 · sessao cf918939c9bb · ESPURIA-TELA-RETRATADA-UM-JEITO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir a borda D+2 e entregar os patches da c1 | onde: app/ponto/services/marcacao_exibida.py:18

**BLOQUEIA**

1. **A borda perde uma retratada.** Reproduzi em memória uma entrada às 23h30 de D e uma saída retratada à 01h de D+2. O juiz põe a saída em D. Com a janela terminando em D, a sondagem devolve vazio no calendário, no espelho e no PDF comum. A rescisão recebe o mapa cru e exibe a marca em D. O teste das 02h cobre D+1. `app/ponto/turnos.py:3126`, `app/ponto/services/marcacao_exibida.py:18`, `app/relatorios/pdf_espelho.py:264`, `app/ponto/tests/test_retratada_um_jeito.py:186`
2. **Patches da c1 ausentes da cópia e do diff fornecido.** D10 pede os seis patches aplicáveis na raiz. O relatório lista os caminhos. Aplicabilidade e causas exatas das falhas dos mutantes 01–08 [nao verificado]. `x_brief.md:37`, `x_red.txt:26`

**FILA 1.** O recorte anterior já permite hoje no calendário e no espelho, enquanto PDF e prévia param em ontem. `app/colaboradores/services/calendario.py:344`, `app/ponto/services/espelho.py:1286`, `app/relatorios/cartao_pela_celula.py:37`, `app/folha/services/rescisao.py:104`

**Demais verificações**

- **Exibição e apuração.** As quatro saídas usam “Marcação retratada”. A única marca abre faixa e card. Às 08h, o teste da c2 exige a PK da viva na sobra e duas ocorrências distintas no PDF: `*08:00` e `08:00 (Marcação retratada)`. O calendário e o espelho leem `retratadas` nos templates, o PDF em `_build_story`. PDF e prévia leem `marcacoes` da rescisão. A faixa lê `tem_card` e a view passa o retorno de `montar_semanas` ao template. Pelo diff, minutos, presença, totais, status e linhas de folha seguem as fontes anteriores. Produção [nao verificado]. `app/ponto/services/marcacao_exibida.py:6`, `app/ponto/tests/test_retratada_um_jeito.py:153`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/templates/ponto/espelho.html:153`, `app/templates/ponto/espelho.html:267`, `app/relatorios/pdf_espelho.py:570`, `app/templates/folha/_rescisao_posicao.html:51`, `app/ponto/views.py:203`, `app/ponto/services/espelho.py:182`, `app/ponto/turnos.py:3026`, `app/folha/porta_export.py:557`
- **Decisão humana.** O calendário exige que a última transição corresponda ao instante vigente e à ação da porta humana. Restaurar limpa o estado. Retratar depois por geofence deixa só o rótulo-base, inclusive com empate de relógio, pois a trilha desempata por ID. `app/ponto/services/retratar_humano.py:59`, `app/ponto/services/retratar_humano.py:98`, `app/ponto/services/retratar_humano.py:217`, `app/chamados/services/acoes_chamado.py:277`, `app/templates/colaboradores/partials/_calendario_grade.html:140`
- **Consultas, por leitura.** Sem candidata, calendário e rescisão somam **+0**, espelho web e PDF mensal/avulso/lote **+1 por janela e colaborador**. Com candidata, a carga histórica soma **4–8**. No calendário, some uma trilha se houver marca exibida e desconte as duas antigas se havia retratada no recorte civil. No lote, a queda do mensal para o informacional pode repetir a coleta. O teto do calendário continua **55** e a fixture cobre o cenário sem retratadas. Medição com retratadas [nao verificado]. `app/ponto/services/marcacao_exibida.py:15`, `app/ponto/turnos.py:3131`, `app/escala/alimentacao.py:148`, `app/colaboradores/services/calendario.py:367`, `app/relatorios/pdf_espelho.py:264`, `app/relatorios/services.py:265`, `app/core/tests/test_selo_performance.py:260`, `app/core/tests/test_selo_performance.py:314`
- **Testes e RED.** Rescisão troca o texto pedido em D6. Caracterização e sobras dublam a nova leitura e preservam as asserções anteriores. A catraca registra a remoção da derivação civil, com **55→54** e **B1 52→51**. Seus três testes selecionados passaram com `unittest.TestCase` no lugar de `SimpleTestCase`. O RED fornecido lista as falhas de regra e também erros de montagem. O 06 derruba a restauração junto com testes de apoio. Tracebacks e suíte com banco [nao verificado]. `x_brief.md:33`, `app/folha/tests/test_rescisao.py:499`, `app/ponto/tests/test_caracterizacao_espelho_unit.py:33`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:289`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:620`, `app/core/tests/test_medida_turno_do_par.py:30`, `x_red.txt:3`, `x_red.txt:49`
- **C3.** Só teste. O caso novo compara a função real por identidade com o pacote sem o atributo e `sys.modules` ocupado pelo dublê. Passou na cópia. Em memória, mover o import de volta matou o teste por falta de `sobras_das_linhas`. O apoio continua entregando a grade dublada. Os imports de topo ocorrem antes de `django.setup()` no `unittest` direto e o leitor só importa biblioteca padrão no topo. Os seis renders originais e a suíte integral ficam [nao verificado]. `app/chamados/tests/e3_lu3_apoio.py:127`, `app/ponto/tests/test_resolver_f1a_grade.py:10`, `app/ponto/tests/test_resolver_f1a_grade.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:63`, `app/ponto/tests/test_resolver_passa_na_frente.py:14`, `app/escala/services/leitor_celula.py:11`

## 13/12 19:50 · sessao 537277911aff · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o alcance da lei de 23/11 e do C9 nos motores que voltam à main | onde: x_aval.txt:2

**1. As três perguntas**

- **Alcance.** Sim. Entrega funcional desde 2026-11 no 12x36 atual. Os oito casos de 08 a 10 ficam na regra antiga e vão ao DP. `x_conferencia_1915.md:22` · `x_aval.txt:2`
- **HE por jornada.** Sim. Fica no v6, com a versão nova desde 11 e o devido da 09 em memória. `x_conferencia_1915.md:24` · `x_aval.txt:2` · `x_leis.txt:12`
- **Lei de 23/11 e C9.** Parcialmente. O aval escolhe onde o v6 entrega a lei, mas deixa sem conciliação a volta à main e o C9 exigido em todos os leitores. `x_conferencia_1915.md:26` · `x_aval.txt:2` · `app/docs/RELATO.md:133`

**2. Porta e horizonte.** O mensal chama `get_motor_cct` → `get_motor`. A fábrica escolhe `Motor12x36ComEscala` por base `12x36` com `hora_inicio`, também aceita a base explícita `12x36_com_escala` e usa a classe para Partido cadastrado que o juiz considera contínuo e cruza a meia-noite, inclusive em ciclo 6x1. O recorte é executável combinando classe exata, `tipo_ciclo == '12x36'` e competência desde 2026-11. A HE já tem o corte de versão 6, que também alcança `Motor12x36`; a lei de 23/11 precisa do recorte no pareamento compartilhado. `app/ponto/services/fechamento.py:958` · `app/core/regua_cct.py:437` · `app/ponto/motor_calculo_v2.py:2766` · `:3331` · `:4018` · `:4071` · `:4101` · `app/ponto/services/cartorio.py:163` · `app/ponto/turnos.py:1462`

**3. Pauta DP.** Cabem juntos. São cinco avisos simples de 08/10 e, para os três casos da 09, aviso com Pauta pago × devido por rubrica. Compare o gravado intacto com as duas regras sobre os mesmos insumos em memória, discriminando a parcela da cura. A sonda reporta **+1.082,3 min** na 09. `calcular_devido=True` em leitura passa pela guarda, mas a regra nova precisa ser selecionada explicitamente nessa medição. O comando atual faz uma leitura comum. Impacto da cura fora de 09/11 volta ao chat antes do pouso. `app/docs/RELATO.md:3683` · `x_casos_medidos.txt:4–6` · `:11` · `x_leis.txt:12` · `app/ponto/services/fechamento.py:778` · `app/ponto/services/cartorio.py:303` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126`

**4. Lei viva e avais**

- **23/11 e PAR-POUSO, a divergência.** A lei de 23/11 mantém os separadores por classe, troca o corte `previsto + 4 h` pelo sinal C9 e mantém o teto de 26 h. O PAR-POUSO exige C9 do juiz do turno em todos os leitores, com Partido e Comercial expressamente alcançados. A triagem registra que, na main do diff, o teto podia separar o par que a cópia fecha com C9. **Ronald, o v6 preserva a lei de 23/11 e o C9 nos leitores fora do 12x36 atual ou o restante fica para uma fatia própria?** **A)** Autorizar as exceções à paridade com a main exigidas pela lei e pelo C9. **B)** Manter a paridade, nomear a fatia restante e ajustar expressamente o portão do PAR-POUSO. `app/docs/PROMPTS.md:2852` · `:3667` · `:3674` · `app/docs/RELATO.md:133` · `x_triagem.md:28` · `x_aval.txt:2`
- **a6 confere.** A troca confirmada pelos dois juízos prevalece, com 240 min em D e 240 em D+1. A herança de feriado com vão `< 6 h` vale no mesmo vínculo. Paridade com a main atual [nao verificado]. `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `app/ponto/motor_calculo_v2.py:2808` · `app/ponto/tests/test_par_pelo_turno_p1.py:442`
- **Demais itens do PAR-POUSO e rito.** Preservar o gravado neste pouso convive com fato novo pela regra da competência e com a L-113 fora da guarda. Seguem a ordem do pouso, a fila seguinte, a lista existente ao DP, a bateria pela regra, o DIFF como impacto, a inteira verde e o opus final novo da árvore que o B3 libera. `app/docs/RELATO.md:3682` · `app/docs/PROMPTS.md:3859` · `app/docs/LEIS.md:147` · `:159–161` · `CLAUDE.md:163–172` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `.claude/skills/cura-e-selos/SKILL.md:44` · `.claude/skills/paradas-e-avais/SKILL.md:29`

**5. Triagem.** Sim. Dos 23 apontamentos, A6/C1 saem pela L-132, A11/B1/B2 e B3/C3 são consolidados, C4 conta uma vez e o riscado entra como nº 19. As oito linhas de fila seguem rastreáveis. `x_triagem.md:5–7` · `:11–40`

**Outros achados**

- A sonda encontrou zero delta de HE por jornada nos 16 dias da 11 e nos 7 da 12. Impacto de noturno, banco e jornada estendida nessas competências [nao verificado]. `x_casos_medidos.txt:1` · `app/docs/RELATO.md:3830`
- A lista cobre C3 no nº 11. Os vetores semanal e Comercial diurno do laudo ficaram sem RED próprio nomeado na triagem. `x_triagem.md:21` · `x_laudo_c.md:11`

## 13/12 19:46 · sessao 9812e8f53b51 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code rodar a matriz Django e os mutantes na pista | onde: app/folha/tests/test_causas.py:196

A cura está em [app/folha/causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-193505/app/folha/causas.py:28), com os casos 1 a 7 em [app/folha/tests/test_causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-193505/app/folha/tests/test_causas.py:196).

### Decisões

| Decisão | Implementação e prova |
|---|---|
| D1 | `trabalho` e parcial reconhecida por `ausencia_parcial_cobra_o_resto` entram nos previstos. A previsão continua vindo dos minutos ou das células do dia. `app/folha/causas.py:43–50,83–88` |
| D2 | Cada dia previsto com `missing` soma um furo. Dispensa e pendência somam zero. O teste do teto exige `1/0` um microssegundo antes e `1/1` no instante inclusivo. `app/folha/causas.py:23–25,53–60`, `app/folha/tests/test_causas.py:298–318` |
| D3 | `sem_periodo` entra nos previstos. A evidência de CADASTRO informa quantos dias há e quantos têm marco apagado. Com marco apagado e sem outro furo, a causa é `indeterminado`. `app/folha/causas.py:53–70,114–115`, `app/folha/tests/test_causas.py:357–368` |
| D4 | Com parcial, zero realizado e zero furos, o ramo devolve `indeterminado` e registra o zero e os estados lavrados das pontas quando presentes. `app/folha/causas.py:105–113`, `app/folha/tests/test_causas.py:150–170` |
| D5 | `_celulas_com_hora` identifica a batida casada. O dia parcial furado com batida continua em `dias_furo`. Se todos os furos forem assim, a causa é `indeterminado`; na janela mista, a evidência discrimina os dias que sustentam a causa. `app/folha/causas.py:60,96–98,134–149`, `app/folha/tests/test_causas.py:108–136,345–355` |
| D6 | A régua vem antes das heurísticas. `sem_ancora` lavrado na parcial furada alcança `escala_fase_nao_declarada`, inclusive quando todos os previstos têm furo. Na integração, o teste fornece o sinal de fase à lavra e confere a leitura da ata. `app/folha/causas.py:91–103`, `app/folha/tests/test_causas.py:138–148,242–256,336–343` |
| D7 | O teste compara o dicionário inteiro da janela sem parcial. O caso 7 confere o `missing` anônimo da ata agregada e o resultado legado. `app/folha/tests/test_causas.py:180–186,370–384` |
| D8 | A guarda da parcial fica antes do ramo legado de `realizado_zero`. A edição de produção se limita ao classificador do JSON. O fechamento atribui a coluna mensal em separado. `app/folha/causas.py:105–131`, `app/ponto/services/fechamento.py:1323–1330` |

### RED e verificação

- **Antes da cura**, cinco testes unitários novos deram seis falhas de asserção, incluindo dois subcasos da janela mista. Os REDs mostraram parcial omitida, causa indevida ou contadores incorretos. O teste de compatibilidade já passava na base. `app/folha/tests/test_causas.py:108–155,180–186`
- **Com a cura**, passaram 28 testes no recorte sem banco e as três asserções do selo de vocabulário do Retrato. O recorte carregou em memória o predicado original de parcial e as classes unitárias. Cada mutante abaixo falhou por asserção e passou em `git apply --check --no-index` na raiz da cópia. `app/chamados/juizes.py:494–504`, `app/folha/tests/test_causas.py:27–186`, `app/folha/tests/test_causas_sem_previsao.py:36–69`, `app/folha/tests/test_retrato_folha_quadros.py:284–311`
- **Pendência para o Code.** A execução da matriz Django e dos seus REDs continua **[nao verificado]**. O ambiente local falhou ao importar `django.test`, antes das fixtures. O encaixe com `a73c61dd4` também está **[nao verificado]**. `app/folha/tests/test_causas.py:4,196`, `app/requirements.txt:13`, `app/docs/RELATO-ARQUIVO.md:45894`

### Mutantes independentes

**D1 — Excluir parciais.** A parcial furada com batida passa de `1/1` para `0/0`. `app/folha/tests/test_causas.py:108`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
 
-        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d)]
+        parciais = []
     prev = trabalho + parciais
```

**D1 — Restringir `_preve` aos dias de trabalho.** A janela só com parcial cai em `sem_escala`. `app/folha/tests/test_causas.py:138`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -83,3 +83,3 @@
     _preve = any((d.get('minutos_previstos') or 0) or (d.get('celulas') or [])
-                 for d in prev)
+                 for d in trabalho)
     if not prev or not _preve:
```

**D2 — Contar ponta sem hora.** A janela com dispensa e pendência ganha um furo. `app/folha/tests/test_causas.py:157`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -55,3 +55,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        elif any(isinstance(c, dict) and not c.get('hora') for c in d.get('celulas') or []):
             furos_parciais.append(d)
```

**D2 — Admitir integral.** O previsto sobe de um para dois. `app/folha/tests/test_causas.py:95`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
 
-        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d)]
+        parciais = ausencias
     prev = trabalho + parciais
```

**D2 — Desligar a saída por isenção.** A janela isenta passa de `0/0` para `1/1`. `app/folha/tests/test_causas.py:103`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -34,3 +34,3 @@
                 'evidencia': 'grade ausente'}
-    if grade.get('isento_ponto'):
+    if False and grade.get('isento_ponto'):
         return {'causa': 'sem_furo', 'dias_furo': 0, 'dias_previstos': 0,
```

**D3 — Somar CADASTRO em `dias_furo`.** A parcial sem período ganha um furo de marcação. `app/folha/tests/test_causas.py:172`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -55,3 +55,3 @@
             cadastro.append(d)
-        elif _miss(d):
+        if _miss(d):
             furos_parciais.append(d)
```

**D3 — Suprimir a saída de CADASTRO com marco apagado.** O diagnóstico passa a dizer `sem_furo` com “nenhuma celula missing”. `app/folha/tests/test_causas.py:172`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -113,3 +113,3 @@
         return resultado(causa='indeterminado', evidencia=evidencia)
-    if not n_furo and furos_cadastro:
+    if False and not n_furo and furos_cadastro:
         return resultado(causa='indeterminado')
```

**D4 — Desligar o ramo de zero realizado com parcial.** O caso com órfã passa a `orfa_isolada`. `app/folha/tests/test_causas.py:150`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,3 @@
     # Na parcial, a evidencia de realizado zero inclui o estado lavrado das pontas.
-    if not n_furo and parciais and not sum((d.get('minutos_realizados') or 0) for d in uteis):
+    if False and not n_furo and parciais and not sum((d.get('minutos_realizados') or 0) for d in uteis):
         evidencia = '%d dia(s) previsto(s), %d com cobertura parcial e zero minuto realizado.' % (n_prev, len(parciais))
```

**D5 — Ignorar a batida casada.** A evidência da janela mista passa a atribuir dois dias sem batida à causa. `app/folha/tests/test_causas.py:115`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,3 @@
     n_furo = sum(bool(_miss(d)) for d in trabalho) + len(furos_parciais)
-    com_batida_casada = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in furos_parciais)
+    com_batida_casada = 0
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**D5 — Tratar qualquer hora como batida casada.** O marcador sintético de isenção passa a sustentar `indeterminado`. `app/folha/tests/test_causas.py:131`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -59,3 +59,4 @@
     n_furo = sum(bool(_miss(d)) for d in trabalho) + len(furos_parciais)
-    com_batida_casada = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in furos_parciais)
+    com_batida_casada = sum(any(isinstance(c, dict) and c.get('hora')
+                                for c in d.get('celulas') or []) for d in furos_parciais)
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**D6 — Suprimir a régua quando há parcial.** `FASE_INVERTIDA` perde a precedência. `app/folha/tests/test_causas.py:145`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -92,3 +92,3 @@
     cls = (regua or {}).get('classe')
-    if cls in DA_REGUA:
+    if cls in DA_REGUA and not parciais:
         return resultado(causa=DA_REGUA[cls], evidencia=(regua or {}).get('evidencia') or cls)
```

**D6 — Suprimir a precedência de `sem_ancora` na parcial.** A janela `1/1` passa a `adesao_zero`. `app/folha/tests/test_causas.py:138`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -95,3 +95,3 @@
 
-    fase_parcial = any(d.get('sem_ancora') for d in parciais)
+    fase_parcial = False
     if n_furo == n_prev and not com_orfa and not com_batida_casada and not fase_parcial:
```

**D6 — Ler `sem_ancora` só nos dias de trabalho.** O sinal da parcial some da causa de escala. `app/folha/tests/test_causas.py:138,336`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -99,3 +99,3 @@
     if n_furo:
-        n_sem_ancora = sum(1 for d in prev if d.get('sem_ancora'))
+        n_sem_ancora = sum(1 for d in trabalho if d.get('sem_ancora'))
         if n_sem_ancora:
```

**D7 — Promover ausência histórica a parcial pelo `missing`.** A janela legada do teste passa de `2/1` para `3/2`. `app/folha/tests/test_causas.py:180`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
 
-        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d)]
+        parciais = [d for d in ausencias if ausencia_parcial_cobra_o_resto(d) or _miss(d)]
     prev = trabalho + parciais
```

**D8 — Alterar a palavra no ramo legado de zero.** O selo existente recebe `indeterminado` onde espera `realizado_zero`. `app/folha/tests/test_causas.py:60`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -127,3 +127,3 @@
         if _prev_min and not _real_min:
-            return dict(base, causa='realizado_zero',
+            return dict(base, causa='indeterminado',
                         evidencia='%d dia(s) previsto(s) com celulas ok e zero minuto realizado'
```

## 13/12 19:41 · sessao 28a37e4f0777 · CONFERENCIA-MAO-DUPLA-1312-1940 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se regressão da volta, bug provado, entrega obrigatória ou PRONTO e dúvida ainda barram mão dupla | onde: CLAUDE.md:162

**1. Referências do aval.** O “a critério” está em `CLAUDE.md:174`, com o rito proporcional em `:172–173`. As linhas `:164–166` tratam de entrega, PRONTO e prova. Os quatro danos estão em `:162–163`; `:159` classifica caminhos. `bin/mao_unica.py:220` aponta certo para a função, que devolve mão dupla em `:237`. (`x_aval.txt:2`, anexo)

**2. O que barra hoje e o que o aval faz.** (`x_aval.txt:2`, anexo)

| Item | Hoje | Aval |
|---|---|---|
| Dinheiro errado | Barra. `CLAUDE.md:162` | Mantém. |
| Competência exportada | Barra. `CLAUDE.md:162` | Mantém. |
| Dado corrompido ou misturado em silêncio | Barra. `CLAUDE.md:163` | Mantém. |
| Sem volta | Barra. `CLAUDE.md:163` | Mantém. |
| Regressão criada pela volta | Barra. `CLAUDE.md:163` | Muda para lista se nenhum dos quatro danos for provado. |
| Bug provado no caminho | Barra. `CLAUDE.md:163–165` | Muda para lista na mesma condição. |
| Entrega obrigatória ou PRONTO descumpridos | Barram. `CLAUDE.md:164` | Muda para lista quando tratados como achado. O efeito como portão próprio ficou aberto. |
| Dúvida | Barra. `CLAUDE.md:167` | Silêncio expresso. A exigência de prova permite mandar a dúvida para lista. |
| Inteira vermelha | Barra por portão próprio. `CLAUDE.md:172` | Silêncio expresso. “A obra pousa com a lista” precisa ressalvar esse portão. |

**3. Alcance.** Concorrência, schema e multi-tenant podem cair na frase do aval se o juiz devolver falso. Migration já dá mão única. A regra viva exige revisão Codex, opus final, mutante e censo também nos três casos. Na pétrea, vale mão única com opus final completo e `APROVA-DIFF` mesmo com falso. No código, a aprovação do diff guardado é checada antes do aviso B3. (`x_aval.txt:2–4`, `bin/mao_unica.py:23`, `bin/mao_unica.py:199–237`, `CLAUDE.md:172–174`, `CLAUDE.md:301`, `.claude/skills/cura-e-selos/SKILL.md:55–57`, `bin/disjuntor.py:2395–2407`)

**4. Divergências para o chat.** As opções A preservam os portões e o alcance da regra atual. As B exigem alteração expressa. (`x_aval.txt:2–5`, anexo)

- **Regressão da volta ainda barra?** A) Barra. B) Vira lista fora dos quatro danos. `CLAUDE.md:163`, `CLAUDE.md:146–150`.
- **Bug provado no caminho ainda exige cura antes do pouso?** A) Exige. B) Vira lista fora dos quatro danos. `CLAUDE.md:24–25`, `CLAUDE.md:163–165`, `app/docs/LEIS.md:110`.
- **Entrega obrigatória ou PRONTO faltante ainda barra?** A) Barra. B) Pode pousar com a falta registrada. `CLAUDE.md:164`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:159`.
- **Dúvida sobre o produtor ainda barra?** A) Barra. B) Vai à lista até haver prova de um dos quatro danos. `CLAUDE.md:167`, `.claude/agents/verificador.md:19–22`.
- **Inteira vermelha ainda barra?** A) Barra. B) Pode virar lista e permitir o pouso. `CLAUDE.md:172`, `.claude/skills/cura-e-selos/SKILL.md:50–51`, `.claude/skills/codex-e-agentes/SKILL.md:61–67`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `app/docs/CORTES.md:646`, `app/docs/LEIS.md:112`, `app/docs/LEIS.md:133`.
- **O laço ainda segura construtor até a decisão quando dispara?** A) Sim. B) Só com prova de um dos quatro danos. `CLAUDE.md:212–218`, `.claude/skills/cura-e-selos/SKILL.md:42–50`.
- **Correção de redação exige reconferência quando o recibo é exigível?** A) Sim, ou dispensa literal. B) A passada única basta também nesse caso. `CLAUDE.md:221–225`, `bin/disjuntor.py:3809–3822`.
- **O regime de lista alcança concorrência, schema ou multi-tenant com juiz falso?** A) Ficam fora, com rito obrigatório. B) A lista vale também nesses casos, com o rito obrigatório preservado. `CLAUDE.md:173`, `.claude/skills/cura-e-selos/SKILL.md:54–57`, `app/docs/CORTES.md:645–646`.
- **Juiz falso pode tirar o diff pétreo do rito integral?** A) Prevalece a pétrea. B) Prevalece o falso, mediante alteração expressa do rito. `CLAUDE.md:301`, `app/docs/CORTES.md:681–682`, `.claude/skills/cura-e-selos/SKILL.md:57`.

Também precisam de remissão explícita ao PRINCÍPIO a triagem que manda bloqueio confirmado de volta à cura, o aviso B3 limitado ao merge e a L-126, que ainda diz “TODA obra” com opus final “sem exceção”, embora a regra proporcional já tenha sido registrada. (`.claude/skills/cura-e-selos/SKILL.md:42–57`, `.claude/skills/paradas-e-avais/SKILL.md:20–28`, `app/docs/LEIS.md:149`, `app/docs/LEIS.md:224`, `app/docs/CORTES.md:645`)

**5. Minuta mínima, se prevalecerem as opções A.** Inserir no PRINCÍPIO após `CLAUDE.md:174`, antes de `MENOS-E-MAIS` em `:175`. O aval pede registro imediato no RELATO e inclusão pela próxima vaga de ferramenta, com Codex escrevendo e opus conferindo. Cumprimento [nao verificado]. (`x_aval.txt:4`, `CLAUDE.md:297–301`)

> Em mão dupla fora da pétrea e do rito obrigatório acima, achado de verificador, conferência de aval ou laço que não configure bloqueio deste PRINCÍPIO vai ao RELATO e não segura construtor nem pouso. Cumpridos os portões, pousa com a lista. A conferência de aval tem uma passada, com correção de redação no ato, observada a reconferência quando exigível. [nao verificado]

_3144 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
