# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 05:38** · publicado em **03/12/2026 05:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 05:38 · sessao c42de7b84fdc · INVENTARIO-PELA-REGRA · construtor · origem=Code

A C8 ficou na cópia `692a61b0a`, com alterações em testes, instrumento e fila. A [FILA.md](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:15) atribui `ESTRUTURA` aos sete achados restantes, com justificativa pela L-099. Os dez skips e o `CMP-13-MOVIMENTO` apontam para suas perguntas. Os skips de subteste também têm destino na fila. [Perguntas](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:27) · [Cobertura](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:43)

| Caso | Regra afirmada na suíte Django | Mutante proposto | [nao verificado]
|---|---|---|
| ESC-12 | A saída das 12h fecha 240 min de repouso trabalhado, com DSR preservado e rubrica própria na lavra. [Teste](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:425) | Reaplicar a pausa comercial das 12h à folga declarada. | [nao verificado]
| CMP-03 | A compensação integral preserva os 480 min trabalhados e o DSR, com zero dobra no TXT. [Teste](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:216) | Promover o trabalho em feriado à dobra mesmo com a compensação declarada. | [nao verificado]
| FOL-14 | A reemissão preserva o histórico e os 60 min de HE50. O aviso ao DP traz os dois valores de atraso, 30 e 0 min. [Teste](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_folha.py:365) | Suprimir o aviso após gravar o TXT corrigido ou omitir um dos valores. | [nao verificado]
| AUS-05 | A entrada aberta deixa 480 min previstos, furo lavrado e zero falta ou desconto. [Teste](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:105) | Apagar o furo da entrada aberta antes da lavra, mantendo o desconto zerado. | [nao verificado]

`controle`, `censo` e `git diff --check` passaram. O instrumento usa a base `dc4b9867d`. O `red-rescisao` falhou com a condição histórica pré-H12 para uma demissão em 24/12. O mutante `rescisao-qualquer-demissao` retirou o limite da competência e falhou no caso separado de 21/12. O mutante de férias removeu o ramo de classificação e falhou ao admitir no TXT um caso que a regra retém. O selo agora verifica a classe e o destino no TXT. [Instrumento](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:222) · [RED histórico](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:319) · [Selo de férias](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_celulas.py:45)

A invocação dos quatro módulos parou antes da suíte com `ModuleNotFoundError: No module named 'django.core'`. Os quatro REDs com os skips removidos e seus mutantes ficam **[nao verificado]**. O Ruff também estava ausente. O commit ficou pendente pela proibição explícita no brief. [Entrada da suíte](/home/ronald/wt-codex-inventario-pela-regra-192419/app/manage.py:11) · [Ruff da casa](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ruff.toml:1) [nao verificado]

```text
LEI-AKITA: origem=app/folha/tests + app/ponto/tests (casos pela regra), testemunha=motor/celula/folha lidos pelos casos, RED=ESC-12/CMP-03/FOL-14/AUS-05 na suite Django, quem-mais-le=app/docs/FILA.md (fila de achados por dono L-099), juizes novos=0, padrao=Architectural Invariants + Fitness Functions [nao verificado]
```

## 03/12 05:27 · sessao 495695a7f724 · ABONO-X-SAIDA-ANTECIPADA · verificador · origem=Code

## REPROVO — pre-verificação 5(a), volta 15

A cópia falha na catraca de linhas. A revisão também encontrou mudança no abono lavrado, perda de cobertura de parciais sem abono e uma divergência entre o dia que consome a parcial e o dia que o evento manda rejulgar. [app/core/tests/test_medida_turno_do_par.py:566] [app/ponto/services/dia_pago.py:428] [app/escala/utils.py:1235] [app/ponto/signals.py:120]

### Achados

1. **Uma parcial de 120 min pode acrescentar 360 min ao abono da grade.** Reproduzi em memória com previsto de 720 min, realizado de 360 min, E19/S01 e declaração 01–03 em D+1. Na base, D sai `trabalho`, com 0 de abono da grade. Na volta 15, D sai `ausencia` e `por_dia_da_grade` abona todo o saldo de 360 min. Na pontualidade, os mesmos dados abatem 120 min da ponta e deixam 240 min de saída antecipada, ou 4 h na 8069. São dois campos com efeitos distintos. `minutos_abonados` alimenta `FechamentoMensal`, `DiaPago` e a prontidão. O teste de TXT fixa a 8069, e o teste que soma 720 min usa um `abono` calculado no próprio teste. Nenhum dos dois confere os 360 min produzidos pela grade. [base `app/escala/utils.py:1230`] [app/escala/utils.py:1254] [app/escala/utils.py:1276] [app/ponto/services/dia_pago.py:319] [app/ponto/services/dia_pago.py:428] [app/ponto/services/fechamento.py:1181] [app/folha/export.py:400] [app/folha/export.py:1200] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:136] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:127]

2. **A grade perde a parcial sem abono que vencia B5-s.** `atraso` e `saida_antecipada` são tipos parciais com efeito `SUPRIME`. Na base, a grade aplicava o vencedor mesmo quando era parcial sem abono. A volta 15 descarta toda parcial do mapa B5-s e só recupera `TIPOS_PAGOS` pelos mapas novos. Reproduzi em memória com férias e `saida_antecipada` parcial de maior PK no mesmo dia. A base marca `ausencia`, a volta 15 deixa `trabalho`, e as férias continuam perdedoras porque o filtro vem **depois** do desempate. O teste B5-s cobre integral contra integral. Quando uma integral abonada vence em D e só há parcial em D+1, a integral limpa a grade e zera a pontualidade antes do abatimento parcial. [app/ponto/catalogo/ausencias.py:86] [base `app/escala/utils.py:1230`] [app/escala/utils.py:1234] [app/ponto/services/credito_parcial.py:35] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:185] [app/ponto/services/fechamento.py:788] [app/ponto/motor_calculo_v2.py:1179]

3. **A borda foi aberta para leitura, mas o evento ainda segue a data civil.** A parcial aprovada ou editada em 21/10 pode entrar no cálculo da jornada de 20/10. O signal de `Ausencia` manda rejulgar pela data civil do registro, e o invalidante escolhe a competência pelo intervalo civil do mesmo registro. O caminho do ato pode deixar a ata de 20/10 e a projeção da competência que fecha em 20/10 com o resultado anterior. Mesmo se D for rejulgado, o cartório ainda passa ao supra o `cobertura_status` consultado em D civil. Com confirmação só em D+1 e batida dentro da parcial, a grade de D pode dizer `dentro` enquanto o ramo `FATO_EM_AUSENCIA` recebe cobertura ausente. O RED da colisão injeta `cobertura_status='aprovada'`. O teste de TXT usa 10/10, lavra vereditos para preparar a exportação e força o recálculo. [app/ponto/services/credito_parcial.py:110] [app/ponto/signals.py:120] [app/ponto/signals.py:148] [app/ponto/services/ausencia.py:189] [app/ponto/services/ausencia.py:1123] [app/ponto/services/fechamento.py:1793] [app/ponto/services/cartorio.py:1390] [app/ponto/services/cartorio.py:1505] [app/ponto/supra_juiz.py:268] [app/ponto/supra_juiz.py:394] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:105] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:28] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:133] [nao verificado]

4. **A catraca de linhas está vermelha nesta cópia.** Rodei os dois testes AST em memória. A contagem passou com 9 pareadores e 81 derivações de dia. A igualdade de linhas passou na base e falhou na volta 15. Os endereços medidos são `[1547, 1567, 1577, 1590, 1601, 1891]` para a grade por turno, `[131]` para `dia_do_periodo`, `[3058]` para `_dia_das_batidas_puro` e `[3035]` para `dia_do_turno_da_batida`. O diff atualiza endereços de ocorrências, e o teto continua 9/81. Essa catraca mede AST. A consulta adicional está no carregamento das vésperas. [app/core/tests/test_medida_turno_do_par.py:111] [app/core/tests/test_medida_turno_do_par.py:288] [app/core/tests/test_medida_turno_do_par.py:325] [app/core/tests/test_medida_turno_do_par.py:342] [app/core/tests/test_medida_turno_do_par.py:550] [app/core/tests/test_medida_turno_do_par.py:566] [app/ponto/services/credito_parcial.py:101] [nao verificado]

### Contratos, leitores e efeito no número

| Estrutura | Quem produz e quem lê |
|---|---|
| Carga de ausências e cobertura integral | `ausencias_do_periodo` produz aprovadas que tocam a janela civil inclusiva, com os responsáveis quando `com_trilha=True`. A grade materializa uma vez em `[ini, ref+1]`. Repassa a carga ao mapa B5-s, recortado em `[ini, ref]`, e ao mapa civil de parciais, até `ref+1`. B5-s continua com uma ausência por dia, maior `(data, pk)`. Fora da grade, o carregador também atende fechamento, efeito de ausência, aviso de batida e jornada. [app/ponto/turnos.py:2548] [app/ponto/turnos.py:2560] [app/ponto/turnos.py:2848] [app/ponto/turnos.py:2870] [app/escala/utils.py:1232] [app/ponto/services/fechamento.py:744] [app/ponto/services/efeito_ausencia.py:47] [app/ponto/services/aviso_da_batida.py:88] [app/escala/servico_jornada.py:349] |
| Mapas de parciais | `parciais_pagas_por_dia` escreve por `Ausencia.data` civil. Crédito lê só as sem período nessa chave. `parciais_na_jornada` consulta vínculo, célula e marcos da véspera, chama `_data_do_turno` com os instantes declarados e entrega cada registro a um único dia. `parciais_com_ponta_por_dia` escreve a lista por **dia da jornada**, de `ini` a `fim`, inclusivos. Motor lê por dia, calculador lê por janela e grade lê `(Ausencia, período)`. [app/ponto/services/credito_parcial.py:18] [app/ponto/services/credito_parcial.py:52] [app/ponto/services/credito_parcial.py:68] [app/ponto/services/credito_parcial.py:110] [app/ponto/motor_calculo_v2.py:1362] [app/ponto/calculador/alimentacao.py:569] [app/ponto/calculador/alimentacao.py:604] [app/escala/utils.py:1237] |
| Limites e saída da grade | A porta `decidir` grava `hora_ini/hora_fim`. `limites_da_parcial_no_dia` lê `Ausencia` em minutos desde a data civil ou `PeriodoParcialNaJornada` em minutos desde o dia da jornada. O projetor lê esses limites para deslocar a parcial. O juiz registrado os lê para testar o marco com bordas inclusivas. O juiz da batida distingue E/S na borda, e o motor conta `[k,k+1)`. A grade escreve `cobertura_parcial`, `periodo_parcial` e as células dispensadas. O cartório materializa a ata, o leitor da célula transporta os campos e o supra consome o estado agregado. [app/ponto/services/ausencia.py:1051] [app/ponto/services/ausencia.py:1101] [app/ponto/turnos.py:2655] [app/ponto/services/credito_parcial.py:116] [app/ponto/turnos.py:2684] [app/ponto/turnos.py:2713] [app/ponto/motor_calculo_v2.py:470] [app/escala/utils.py:1286] [app/ponto/services/cartorio.py:765] [app/ponto/services/cartorio.py:785] [app/escala/services/leitor_celula.py:429] [app/ponto/supra_juiz.py:394] |

- **Ponta sobreposta e recorte.** D 23–02 mais D+1 01–03 cobrem, na ponta 01–07, 120 min na união. Cada minuto entra uma vez por ponta, as duas declarações ficam fora do crédito solto e a reaplicação do teto reconhece o par já abatido. A carga até `ref+1` permite o caso quando D é a última linha. A atribuição é do intervalo inteiro. Com turno 19–07, uma parcial D+1 06–12 termina depois do envelope das 11h e fica toda em D+1. Reproduzi que os 60 min de 06–07 deixam de abater em D. A C2 cobre 06–09, que cabe no envelope. [app/ponto/motor_calculo_v2.py:470] [app/ponto/motor_calculo_v2.py:1282] [app/ponto/services/credito_parcial.py:52] [app/ponto/services/credito_parcial.py:75] [app/ponto/turnos.py:78] [app/ponto/turnos.py:301] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:159]
- **HE e falta.** O abatimento escreve atraso e saída antecipada. A HE segue pelos resultados do motor e a falta decidida segue pelo catálogo de tipos que descontam e pelo rateio da ausência. O diff pode mudar marco faltante, veredito e retenção da folha pela grade. Variação de HE, falta paga ou total exportado na frota [não verificado]. [app/ponto/motor_calculo_v2.py:1286] [app/ponto/services/fechamento.py:1028] [app/ponto/services/fechamento.py:1070] [app/folha/export.py:125] [app/ponto/services/cartorio.py:1505] [app/ponto/services/fechamento.py:1187]
- **Autoridade, escrita e custo.** A grade é o quarto leitor das **parciais pagas** e usa os juízes registrados de marco e batida. Acrescenta uma regra local para a etiqueta, que prefere `a.data == d`, e agrega `periodo_parcial` sobre todos os períodos. Assim, `ausencia_id` pode apontar para uma declaração e `dentro` ter vindo de outra. Contei **0 `except` novos em produção e 0 em testes**. A conversão usa os instantes declarados, e o ramo sem bordas válidas devolve a data civil pelo juiz existente. No builder por turno chegam células, vínculos e folgas já carregados. Motor, calculador e chamadas da grade sem essa alimentação podem acrescentar duas consultas por chamada com parcial de ponta, mais uma se faltar célula e outra se faltar vínculo gerador na carga. No motor, o memo é por colaborador e dia. O total de queries medido em execução [não verificado]. [app/core/juizes.py:262] [app/core/juizes.py:274] [app/escala/utils.py:1257] [app/escala/utils.py:1292] [app/escala/utils.py:1244] [app/escala/utils.py:1922] [app/ponto/services/credito_parcial.py:97] [app/ponto/turnos.py:285] [app/escala/alimentacao.py:148] [app/ponto/motor_calculo_v2.py:1358] [nao verificado]

### Mordida dos REDs

- **`test_abono_parcial_madrugada_com_abono_em_d`** morde a dispensa das 07h mesmo com parcial em D, a parcial de D+1 que perdeu o desempate civil e o saldo fixo de 240 min. O caso B5-s testa dois lançamentos integrais. A medição de carga usa ausência vazia e conta somente a chamada a `Ausencia.objects.filter`. [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:96] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:151] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:162] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:169] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:185] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:204]
- **`test_abono_parcial_madrugada_d1`** fixa motor, oráculo, fechamento e 8069 para 01–03, a dispensa com `ref=D`, a véspera de folga e o controle diurno. **`test_aus_celula_pelo_juiz`** morde os imports e as chamadas exatas, inclusive `ref+1` e reúso da carga. **`test_cobparc_marco_no_periodo`** preserva os controles de marco dentro, fora e sem período com a carga simulada. [app/ponto/tests/test_abono_parcial_madrugada_d1.py:118] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:167] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:189] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:202] [app/ponto/tests/test_aus_celula_pelo_juiz.py:43] [app/ponto/tests/test_cobparc_marco_no_periodo.py:49] [app/ponto/tests/test_cobparc_marco_no_periodo.py:75]
- **Mutante plausível sobrevivente:** forçar `periodo_parcial='fora'` quando houver dois ou mais períodos, preservando a dispensa por marco. Os asserts de colisão conferem `missing`, dispensa e saída antecipada. Falta um caso com duas parciais e uma batida dentro de apenas uma delas que exija `dentro` na grade e na ata. Sobrevivência por inspeção dos asserts. Execução do mutante [não verificado]. [app/escala/utils.py:1292] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:96] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:151] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:169]

RED v13 com 10 quedas, GREEN informado e `periodos=()` com 20 quedas, conforme o relato fornecido. Logs, DIFF por rubrica em produção, reversão com SHA e hashes das exportadas [não verificado].

## 03/12 05:22 · sessao adca140f283e · E4C-F5-82-FALTA · construtor · origem=Code

Implementei a c14 na cópia. A API v2, o cabeçalho do fio e o N3 leem o mesmo eleitor. O ID, o contador e a permissão de correção da API passam a usar a disputa eleita. [API v2](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1040) · [Fio](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:365) · [N3](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/ponto/management/commands/escalonar_chamados_supervisao.py:149)

Os três casos falharam na c13 e passaram com a cura na prova em memória. Os quatro mutantes isolados restauraram a eleição pela pergunta de menor PK na lista, a avaliação da permissão com todas as perguntas do cartão, o ID da disputa da pergunta-âncora no resumo do APK e o `.first()` sem desempate no N3. Cada mutante derrubou seu caso. Os dois RED da c12 estão preservados. [Mutantes](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:22) · [RED da c12](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:29)

`py_compile` passou em oito módulos. O Django local parou no import de `django.core`, então o RED-CERTO de integração está **[nao verificado]**. O `r.md` traz os comandos exatos e a mensagem com o censo atualizado da LEI-AKITA. A entrega ficou sem commit pela proibição expressa no brief. [Evidência local](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:51) · [Mensagem preparada](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:57) [nao verificado]

## 03/12 05:21 · sessao 6e65177cd2d9 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

A c2 substitui a leitura de `bin/fio_estado.py` por um dublê local que compara `censo` e `esperado` no carimbo. A única alteração está no [teste de publicação](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:38).

- **RED/GREEN local.** A c1 reproduziu o `FileNotFoundError` na linha 38 com a montagem exclusiva de `app/` simulada. A c2 passou na mesma simulação e verificou a publicação no JSON e na saída do vigia. [Teste corrigido](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:108) [nao verificado]
- **Mutante.** Em memória, troquei `_desl = sorted(cid for cid, c in _colabs.items() if esta_desligado(c))` por `_desl = []`. No subteste `furo_espelho`, o censo publicou `0` e a asserção esperava `1`. [Regra](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/folha/fora_da_folha.py:182) · [Asserção](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:118)
- **Três módulos.** A execução conjunta parou na importação de `django.core`. O resultado da suíte conjunta segue [nao verificado]. [Ponto da falha](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/manage.py:11) [nao verificado]

O commit ficou pendente pela restrição de escrita em `.git` declarada no ambiente. [nao verificado por tentativa de escrita] [nao verificado]

```text
LEI-AKITA: origem=app/chamados/tests/test_desligados_retidos_por_furo_espelho.py (teste dependia de bin/ do host), testemunha=esta_desligado, RED=o proprio teste no red1 refeito, quem-mais-le=bin/tests/test_fio_estado.sh (cobre o fio_estado real), juizes novos=0, padrao=Architectural Invariants + Fitness Functions [nao verificado]
```

## 03/12 05:12 · sessao 0bd36c9d1f10 · SITUACAO-LEITOR-CRU · construtor · origem=Code

C1 aplicada na cópia de trabalho. O fio, o refresh e a batida nos dois kernels usam o juiz existente `esta_desligado`. O refresh do não ativo segue em 401. A batida conserva os códigos de férias e situação inválida, além da passagem do afastado com aviso e cobrança à supervisão. [r.md:5](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:5) [nao verificado]

Na execução isolada, a base falhou nas cinco asserções esperadas, os três testes passaram com a cura e cada mutante falhou no ponto alterado. Os seis testes AST do L-030 também passaram. [r.md:21](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:21) [nao verificado]

- **Mutante do fio** — substitui o juiz por `colaborador.situacao != 'ativo'`. Com o juiz forçado a `False`, `desligada` volta a sair como `True`. [resumo.py:62](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/inteligencia/resumo.py:62)
- **Dois mutantes do refresh** — substituem, um kernel por vez, o juiz por `colab.situacao == 'desligado'` na escolha do `detail`. Com o juiz forçado a `True`, o 401 traz `colaborador inativo`. [views.py:119](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/views.py:119) [views_core.py:175](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/views_core.py:175)
- **Dois mutantes da batida** — fazem a mesma substituição na guarda de desligamento, um kernel por vez. Com o juiz forçado a `True`, o 403 cai em `colab_ferias`. [views.py:403](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/views.py:403) [views_core.py:389](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/views_core.py:389)

A suíte Django e a prova de zero gravação no PostgreSQL ficam [nao verificado]. A entrega segue sem commit, conforme a proibição do cabeçalho, com a mensagem pronta no relatório. [r.md:23](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:23) [Mensagem do commit](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/r.md:30) [nao verificado]

## 03/12 05:04 · sessao c9b6b9af13f5 · SITUACAO-LEITOR-CRU · censo · origem=Code

RESUMO: achado 3 | proximo: c1 construtor | onde: app/inteligencia/resumo.py:61

## CENSO

leitores:

- Fio: `fio_colaborador` chama `resumo_colaborador` e repassa o dicionário como `resumo` ao template. `app/chamados/views.py:695`, `app/chamados/views.py:712`
- Fio: o template lê `resumo.desligada` para exibir o banner “Colaboradora desligada.” e, quando preenchido, o motivo cadastrado. É a única leitura direta da chave encontrada na cópia. `app/templates/chamados/fio_colaborador.html:70`, `app/templates/chamados/fio_colaborador.html:72`
- Refresh: `test_refresh_colab_inativo_bloqueado` grava `situacao='inativo'`, exige 401 e procura `desligado` no `detail`. O teste da empresa inativa procura `empresa` no `detail`. `app/api/tests/test_api_login.py:238`, `app/api/tests/test_api_login.py:244`, `app/api/tests/test_api_login.py:253`
- Refresh: o contrato de troca de senha no core fixa o 401 com `detail` igual a `senha alterada; entre de novo`. O selo R15 exige `confere` e `CLAIM` nos dois kernels. `app/core/tests/test_contrato_trocar_senha.py:121`, `app/core/tests/test_contrato_trocar_senha.py:124`, `app/api/tests/test_r15_token_por_credencial.py:162`
- PWA/JS: a fila offline chama `/api/ponto/bater/`, trata sucesso e 400 e deixa o 403 pendente sem ler seu `codigo`. A tela V2 mostra `erro` no toast, sem ler `codigo`. A busca no JS da cópia não encontrou chamada ao refresh. O service worker só intercepta GET. `app/static/pwa.js:153`, `app/static/pwa.js:158`, `app/static/pwa.js:166`, `app/templates/ponto/bater_ponto_v2.html:360`, `app/templates/ponto/bater_ponto_v2.html:367`, `app/static/sw.js:36`
- Batida: o teste L-030 exige, nos dois kernels, 403 com `colab_desligado`, `colab_ferias` ou `colab_situacao_invalida`, conforme o caso, sem chamar a porta nem gravar batida. Também confirma que ativo e afastado gravam. `app/api/tests/test_l030_batida_pela_porta.py:59`, `app/api/tests/test_l030_batida_pela_porta.py:65`, `app/api/tests/test_l030_batida_pela_porta.py:74`
- Batida: a bateria BO-0611-05 lê `codigo` nos dois kernels e exige zero batidas nos casos barrados, incluindo férias F1s/F2s e desligamento D1/D2/D3. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:571`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:742`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:751`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:764`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:771`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:779`
- Batida: o selo de afastamento exige `colab_ferias` mesmo com afastamento cobrindo o dia e exige 200 sem código de bloqueio para afastado. O teste da API também exige o campo `aviso` e a pauta à supervisão. `app/ponto/tests/test_afastado_na_batida.py:110`, `app/ponto/tests/test_afastado_na_batida.py:118`, `app/api/tests/test_api_bater_ponto.py:75`
- Batida: dois selos fixam a forma atual. O selo AST exige uma guarda com a expressão exata `colab.situacao not in ('ativo', 'afastado')` e os três códigos no mesmo bloco. O outro exige literalmente a entrada `'desligado': (...)` do dicionário, com mensagem e código, nos dois kernels. `app/api/tests/test_l030_selo_porta.py:21`, `app/api/tests/test_l030_selo_porta.py:136`, `app/api/tests/test_l030_selo_porta.py:165`, `app/ponto/tests/test_afastado_nunca_bloqueia.py:24`, `app/ponto/tests/test_afastado_nunca_bloqueia.py:36`
- Outros clientes: há registro de chamadas do app ao refresh, e o código identifica o Android como cliente da mesma rota de batida. A dependência do `detail` ou dos códigos em clientes nativos ou externos está [nao verificado]. `app/docs/RELATO-ARQUIVO.md:14307`, `app/static/pwa.js:141`, `app/docs/[nome]-IOS-PASSO6.md:316`

escritores:

- Fio: `resumo_colaborador` escreve `desligada` com `colaborador.situacao != 'ativo'` e copia `motivo_desligamento` para o contexto. `app/inteligencia/resumo.py:61`, `app/inteligencia/resumo.py:62`
- Refresh: `HasnerTokenRefreshView.post` escreve o 401 com `detail='colaborador desligado'` para todo colaborador não ativo que chega à guarda, em UI e core. `app/api/views.py:115`, `app/api/views.py:118`, `app/api/views_core.py:171`, `app/api/views_core.py:174`
- Batida: `api_bater_ponto` usa a situação crua para escolher `colab_desligado`, `colab_ferias` ou `colab_situacao_invalida` e escreve 403 com `erro` e `codigo`. Afastamento segue para a cobrança à supervisão e o retorno da batida leva `aviso`. `app/api/views.py:403`, `app/api/views.py:411`, `app/api/views.py:412`, `app/api/views.py:823`, `app/api/views_core.py:389`, `app/api/views_core.py:397`, `app/api/views_core.py:398`, `app/api/views_core.py:817`
- Estado de origem: `executar_desligamento` grava `situacao='desligado'`. `esta_desligado` lê esse estado gravado. `app/colaboradores/services/desligamento.py:32`, `app/colaboradores/services/desligamento.py:129`, `app/colaboradores/services/desligamento.py:133`

decisoes:

- Recorte c1 = seção 2(b): fio, motivo do 401 de refresh e ramo de desligamento da batida nos dois kernels. Dinheiro, elegibilidade de `ativo` e lista operacional equivalente ficam fora do recorte informado. `CLAUDE.md:14`, `CLAUDE.md:24`, `app/docs/BACKLOG.md:739`, `app/inteligencia/resumo.py:61`, `app/api/views.py:116`, `app/api/views.py:403`, `app/api/views_core.py:172`, `app/api/views_core.py:389`
- Motivo desligado só pelo juiz `esta_desligado`: o banner, o motivo do refresh e a escolha de `colab_desligado` seguem seu veredito. `app/colaboradores/services/desligamento.py:23`, `app/core/juizes.py:283`
- Recusa do não ativo preservada: o refresh continua devolvendo 401 ao não ativo mesmo quando o juiz responde `False`. Atualizar o selo que hoje exige `desligado` para `inativo`. `app/api/views.py:116`, `app/api/views_core.py:172`, `app/api/tests/test_api_login.py:243`, `app/api/tests/test_api_login.py:244`
- Ramos férias, inválido e afastado preservados: manter `colab_ferias`, `colab_situacao_invalida`, a passagem do afastado, seu aviso e a cobrança à supervisão. Atualizar os selos que fixam a estrutura atual e manter as provas de código, status e ausência de gravação. `app/api/tests/test_l030_selo_porta.py:165`, `app/ponto/tests/test_afastado_nunca_bloqueia.py:36`, `app/api/tests/test_l030_batida_pela_porta.py:74`, `app/ponto/tests/test_afastado_na_batida.py:116`, `app/api/tests/test_api_bater_ponto.py:75`
- Zero juiz novo. Reusar o registro existente. `app/core/juizes.py:283`
- RED primeiro com `esta_desligado` forçado por patch. Com `situacao='ferias'` fixa, alternar o veredito e exigir que o banner acompanhe o juiz, que o refresh mantenha 401 e alterne o motivo, e que a batida mantenha 403 e alterne entre `colab_ferias` e `colab_desligado`. Cobrir os dois kernels nas provas da API. `CLAUDE.md:22`, `app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:137`, `app/inteligencia/resumo.py:61`, `app/api/views.py:118`, `app/api/views_core.py:174`, `app/api/tests/test_l030_batida_pela_porta.py:68`

Perguntas de lei: 0

## NOTAS

O consumidor confirmado do texto `desligado` no `detail` do refresh é `app/api/tests/test_api_login.py:244`. Na batida, a chave crua coincide com o juiz real para `situacao='desligado'`. O patch é a prova de quem escolhe o ramo. `app/api/views.py:405`, `app/api/views_core.py:391`, `app/colaboradores/services/desligamento.py:32`

Censo estático pela cópia. Dossiê ausente e hash sem metadados Git para conferência [nao verificado].

## 03/12 05:04 · sessao 56af70e03339 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

A cura B está na cópia de trabalho. O produtor, o vigia e o carimbo agora publicam `desligados_retidos_por_furo_espelho`. A conta foi preservada, com zero juízes novos. O `git grep` por palavra inteira encontrou zero ocorrências do nome antigo fora de docs. [r.md](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/docs/DESLIGADOS-RETIDOS-UNIVERSO/c1/r.md:3)

O RED falhou na base pela ausência da chave em `censo`. Com a cura, o mesmo desligado produziu **0** em `fora/sem_codigo_dominio` e **1** em `fora/furo_espelho` no VFM e no carimbo. O ESTADO exibiu a divergência de 1 contra o esperado 0. [Teste RED](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos_por_furo_espelho.py:94) [nao verificado]

Os três mutantes falharam nas asserções esperadas. Restaurar o nome genérico em todo o fluxo derrubou a presença da chave no carimbo. Restaurá-lo só no VFM derrubou a asserção do log. Fixar a soma em zero derrubou o cenário que exigia 1. [Evidência dos mutantes](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/docs/DESLIGADOS-RETIDOS-UNIVERSO/c1/r.md:9)

Passaram 20 testes sem banco e 9 casos C5 com dublês adicionais. Os 14 arquivos Python compilaram em memória. A suíte Django e a certificação pelo Code e pelo opus seguem [nao verificado]. A proibição de `git commit` do brief foi respeitada, e a mensagem solicitada está no relatório. [Verificação local](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/docs/DESLIGADOS-RETIDOS-UNIVERSO/c1/r.md:15) [nao verificado]

## 03/12 04:52 · sessao b696e39a15b0 · DESLIGADOS-RETIDOS-UNIVERSO · censo · origem=Code

RESUMO: achado 9 | proximo: c1 construtor | onde: bin/gerar_estado.py:261

## CENSO

leitores:

- app/chamados/services/vigia_fio.py:580 — `censo_alcance` lê a lista `desligados_retidos` e soma seu tamanho por empresa e competência. A chamada à fonte está em app/chamados/services/vigia_fio.py:577.
- app/chamados/management/commands/vigiar_fio_morto.py:251 — lê o total de `alc` para a linha `VFM`. A mesma chave é lida para preencher `censo` no JSON em app/chamados/management/commands/vigiar_fio_morto.py:296.
- bin/fio_estado.py:125 — compara `censo` com `esperado` pelas chaves do próprio carimbo. O leitor começa em bin/fio_estado.py:121, exibe o nome da chave divergente em bin/fio_estado.py:191 e devolve o resultado pela CLI JSON em bin/fio_estado.py:215.
- bin/gerar_estado.py:261 — chama `ler` e `linha` de `fio_estado` para publicar a seção de fio morto do ESTADO. A publicação do documento inteiro passa por bin/relato.sh:128 e bin/raspar_publico.py:28.
- app/folha/tests/test_lei_desligado_nao_trava.py:175 — selo da lista vazia e do regressivo com apenas o desligado em app/folha/tests/test_lei_desligado_nao_trava.py:179. O comentário do selo está em app/folha/tests/test_lei_desligado_nao_trava.py:171.
- app/chamados/tests/test_o261_vigia_fio.py:954 — lê o campo de `censo_alcance` para conferir `censo` no carimbo. A asserção de `esperado` começa em app/chamados/tests/test_o261_vigia_fio.py:970 e exige a chave com zero em app/chamados/tests/test_o261_vigia_fio.py:977.
- bin/tests/test_fio_estado.sh:74 — selo indireto de `fora_do_esperado`. O caso indicado em bin/tests/test_fio_estado.sh:82 exercita `fio_morto`. O carimbo sintético em bin/tests/test_fio_estado.sh:48 não inclui `desligados_retidos`.

escritores:

- app/folha/fora_da_folha.py:183 — `dias_que_seguram` publica a lista de IDs. O recorte `furo_espelho` está em app/folha/fora_da_folha.py:165, o filtro `esta_desligado` em app/folha/fora_da_folha.py:181 e o contrato do retorno em app/folha/fora_da_folha.py:139.
- app/chamados/services/vigia_fio.py:565 — inicializa o contador em zero e grava a soma em app/chamados/services/vigia_fio.py:580.
- app/chamados/management/commands/vigiar_fio_morto.py:110 — declara `desligados_retidos=0` em `ESPERADO_DO_CARIMBO`, cuja definição começa em app/chamados/management/commands/vigiar_fio_morto.py:107.
- app/chamados/management/commands/vigiar_fio_morto.py:250 — publica `VFM|DESLIGADOS_RETIDOS` na saída do comando.
- app/chamados/management/commands/vigiar_fio_morto.py:271 — condiciona o carimbo à rodada de frota. O JSON recebe a chave em `esperado`, `censo` e `alcance` em app/chamados/management/commands/vigiar_fio_morto.py:282, app/chamados/management/commands/vigiar_fio_morto.py:296 e app/chamados/management/commands/vigiar_fio_morto.py:303.
- app/chamados/tests/e3_volta7_apoio.py:129 — dublê de `dias_que_seguram`.
- app/chamados/tests/e3_v8_apoio.py:85 — dublê de `dias_que_seguram`.
- app/chamados/tests/test_e4c_f5_voltaC_lotes.py:67 — dublê de `dias_que_seguram`.
- app/chamados/tests/test_n1_perguntas_do_app.py:405 — dublê de `dias_que_seguram`.
- app/chamados/tests/test_sombra_c1_resolver_em_lote.py:55 — dublê de `dias_que_seguram`.
- app/chamados/tests/test_e4a2_c5_memoria.py:126 — dublê de `censo_alcance`.
- app/core/tests/test_fio_mudo_placar.py:121 — dublê de `censo_alcance`.
- app/folha/tests/test_retrato_porta_pelo_motivo.py:92 — dublê do universo do retrato. O consumidor usa as outras chaves em app/folha/fora_da_folha.py:213 e app/folha/fora_da_folha.py:214.

decisoes:

- cura B — corrigir o rótulo para refletir o universo já contado, conforme a opção registrada em app/docs/BACKLOG.md:740.
- renomear para `desligados_retidos_por_furo_espelho` — nome pedido para a chave publicada em app/folha/fora_da_folha.py:183.
- a conta nao muda — conservar o recorte em app/folha/fora_da_folha.py:165, o filtro em app/folha/fora_da_folha.py:181 e a soma por empresa e competência em app/chamados/services/vigia_fio.py:580.
- zero juiz novo — reutilizar `classificar_export` em app/folha/fora_da_folha.py:156 e `esta_desligado` em app/folha/fora_da_folha.py:181.
- RED primeiro — CLAUDE.md:22. Usar os selos da lista e do carimbo em app/folha/tests/test_lei_desligado_nao_trava.py:175 e app/chamados/tests/test_o261_vigia_fio.py:936.

Perguntas de lei: 0

## NOTAS

Os nove achados são o caminho de publicação do ESTADO em bin/gerar_estado.py:261 e os oito dublês listados. O contrato documental do contador aparece em app/docs/BACKLOG.md:732, app/docs/BACKLOG.md:736 e app/docs/BACKLOG.md:740.

A busca na cópia não encontrou a chave em templates ou JSON estático. O `retidos` da API conta todos os itens `fora` em app/api/views_mensageria.py:301. O placar lê outros campos do mesmo carimbo em app/core/management/commands/pipeline_placar.py:135.

Censo feito por leitura do código. Dossiê e confirmação do hash via Git [nao verificado].

## 03/12 04:46 · sessao efef44ee05fd · INVENTARIO-PELA-REGRA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o modulo, conferir o RED e registrar o commit | onde: app/folha/tests/test_inventario_competencia.py:463

Acrescentei `'protestos': ()` ao gabarito do CMP-12, conforme o formato de `informativo_rescisao`. A alteração ficou em um único arquivo. [app/folha/tests/test_inventario_competencia.py:463](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:463) [app/folha/export.py:1345](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/export.py:1345)

`py_compile` em memória e `git diff --check` passaram. A execução do módulo depende de banco e fica com o Code. [app/folha/tests/test_inventario_competencia.py:50](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:50)

**RED e mutante.** O gabarito anterior omitia a chave que a saída inclui. O mutante proposto remove apenas `'protestos': protestos` do dicionário emitido por `_retem`. Com esse mutante, a igualdade do CMP-12 deve falhar pela ausência da chave. A execução do RED e do mutante segue [nao verificado]. [app/folha/export.py:1398](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/export.py:1398) [app/folha/tests/test_inventario_competencia.py:461](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:461)

O commit ficou pendente porque exige escrita nos metadados Git fora da área autorizada. O relato está nesta resposta, conforme o fluxo em que o wrapper grava `r.md`. [app/docs/MODO-CHAT-CODEX.md:27](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/MODO-CHAT-CODEX.md:27) [app/docs/MODO-CHAT-CODEX.md:38](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/MODO-CHAT-CODEX.md:38) [nao verificado]

## 03/12 04:43 · sessao 959a78a6ca48 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: vermelho | proximo: acrescentar `protestos: ()` ao gabarito do CMP-12 | onde: app/folha/tests/test_inventario_competencia.py:462

**Teste.** `InventarioCompetenciaTest.test_CMP_12_desligado_no_dia_20_vai_para_rescisao_com_informativo`, no subteste `leitura='retenção e informativo ao DP'`. (`suite.log:7858`, `app/folha/tests/test_inventario_competencia.py:433`, `app/folha/tests/test_inventario_competencia.py:459`)

**Asserção e valor.** Pela leitura da cópia, falha o `assertEqual` de `informativo_rescisao(...)` na linha 461. O esperado é uma lista com um registro de 15/01/2027, motivo `espelho_nunca_bateu`, veredito `nunca_bateu` e `celula_id=celula.pk`. Para essa pendência, o código devolve esses campos mais **`'protestos': ()`**. A asserção anterior espera `([], [])`, que é o retorno explícito para desligado com `com_dias=True`. O trecho de `FAIL` identifica o subteste. O diff exato da execução e o valor numérico de `celula.pk` ficam [nao verificado]. (`suite.log:7858`, `app/folha/tests/test_inventario_competencia.py:445`, `app/folha/tests/test_inventario_competencia.py:460`, `app/colaboradores/services/desligamento.py:32`, `app/folha/export.py:1335`, `app/folha/export.py:1352`, `app/folha/export.py:1397`, `app/folha/export.py:1422`, `app/folha/export.py:1431`)

**Causa e cura mínima.** O gabarito de um teste da própria obra omite uma chave obrigatória. Todo registro do informativo inclui `protestos`, então a comparação com o dicionário de quatro chaves falha independentemente de relógio, ordem ou dados. Acrescentar `'protestos': ()` ao dicionário esperado na linha 462 preserva a comparação da lista inteira. Resultado após a correção [nao verificado]. (`app/folha/tests/test_inventario_competencia.py:462`, `app/folha/export.py:1345`, `app/folha/export.py:1397`)

## 03/12 04:41 · sessao bf864c0abf6a · DESLIGADOS-RETIDOS-UNIVERSO · leitura · origem=Code

RESUMO: achado | proximo: escrever RED do rotulo no vigia e no carimbo | onde: app/folha/fora_da_folha.py:165

**Cura indicada para o construtor: B.** Publicar `desligados_retidos_por_furo_espelho` no lugar do rótulo genérico. Esse é o universo que a conta já mede e em que a LEI-DESLIGADO exige zero. A LEI-AKITA 8 admite ajustar a conta ou o rótulo. O BACKLOG registra as duas saídas. [app/folha/fora_da_folha.py:175] [app/folha/export.py:1321] [CLAUDE.md:29] [app/docs/BACKLOG.md:740]

### 1. Conta atual e censo de leitores

`dias_que_seguram` chama `classificar_export` uma vez, separa as linhas `furo_espelho`, carrega os colaboradores dessas linhas e devolve os IDs ordenados para os quais `esta_desligado` responde verdadeiro. A inclusão depende do **motivo publicado pelo export**, inclusive quando a lista de dias acusadores vem vazia. O vigia soma o tamanho da lista por empresa e competência. A mesma pessoa em duas competências soma duas vezes. O recorte é de empresas visíveis em operação, com a competência atual e a anterior enquanto esta não estiver entregue. [app/folha/fora_da_folha.py:155] [app/folha/fora_da_folha.py:168] [app/chamados/services/vigia_fio.py:554] [app/chamados/services/vigia_fio.py:574] [app/ponto/services/he_pendente_lavrado.py:337] [nao verificado]

| Superfície | Leitura verificada |
|---|---|
| Vigia e log | `censo_alcance` consome a lista. `vigiar_fio_morto` imprime `VFM\|DESLIGADOS_RETIDOS`, com esperado zero e caráter informativo. [app/chamados/services/vigia_fio.py:577] [app/chamados/management/commands/vigiar_fio_morto.py:250] |
| JSON e painel ESTADO | O carimbo de frota publica a chave em `censo`, `esperado` e `alcance`. `bin/fio_estado.py` compara genericamente `censo` com `esperado`. O ESTADO exibe a chave em **FORA DO ESPERADO** quando diverge. O placar de pipeline consulta outras chaves desse mesmo carimbo. [app/chamados/management/commands/vigiar_fio_morto.py:107] [app/chamados/management/commands/vigiar_fio_morto.py:271] [app/chamados/management/commands/vigiar_fio_morto.py:296] [bin/fio_estado.py:121] [bin/fio_estado.py:191] [bin/gerar_estado.py:260] [app/core/management/commands/pipeline_placar.py:135] |
| Tela, template e API | A chave termina no retorno de `dias_que_seguram`. `fora_da_folha` projeta `itens` e `colabs` para o Retrato. O drawer rende `informativo`. Prévia, Raio-X e API de mensageria leem os vereditos do export e publicam seus próprios números. [app/folha/fora_da_folha.py:212] [app/folha/fora_da_folha.py:273] [app/folha/retrato_folha.py:1233] [app/templates/folha/_retrato_o_que_fazer.html:53] [app/folha/views.py:356] [app/folha/views.py:616] [app/api/views_mensageria.py:265] [app/api/views_mensageria.py:283] |
| Selos | O teste do contador força `furo_espelho` para um desligado e um ativo e exige só o ID do desligado. O selo do carimbo confere o valor vindo do censo e o esperado zero. O selo do ESTADO cobre a comparação genérica. [app/folha/tests/test_lei_desligado_nao_trava.py:171] [app/chamados/tests/test_o261_vigia_fio.py:950] [app/chamados/tests/test_o261_vigia_fio.py:970] [bin/tests/test_fio_estado.sh:82] | [nao verificado]

### 2. Universo prometido e autoridade

- **Fora do TXT mensal** é todo `status='fora'` entre os fechamentos da empresa e competência. `classificar_export` já enumera esse universo por pessoa e motivo. Inclui rescisão pelo módulo próprio, código Domínio ausente ou inválido, férias com batida, cadastro zero, furo de espelho e código não homologado. A prévia chama esse conjunto de “Retidos do TXT”. [app/folha/export.py:869] [app/folha/export.py:889] [app/folha/views.py:356] [app/folha/views.py:414]
- **Bloqueado no Retrato** é o conjunto que `linhas_do_retrato(retrato, 'bloqueado')` já enumera da foto gravada. A rescisão fica no balde `modulo_proprio`. O fechamento lê o mesmo `classificar_export` para o tique de entrada, preserva `motivo_juiz` e lê `travas_aprovacao` para uma pergunta distinta. `esta_desligado` responde pelo estado gravado da pessoa. `sai_pela_rescisao` responde pela data de demissão perante o fim da janela. [app/folha/retrato_folha.py:32] [app/folha/retrato_folha.py:125] [app/folha/retrato_folha.py:134] [app/ponto/services/fechamento_lista.py:32] [app/ponto/services/fechamento_lista.py:69] [app/ponto/services/fechamento_lista.py:97] [app/colaboradores/services/desligamento.py:23] [app/folha/export.py:54]
- **Retenção por dia de espelho** é a pergunta de `motivos_retencao_celula`. Para desligados, a resposta da trava é vazia. Os dias sem decisão saem pelo mesmo laço como informativo ao DP. O rótulo genérico omite justamente essa delimitação ao espelho. [app/folha/export.py:1321] [app/folha/export.py:1340] [app/folha/fora_da_folha.py:175]

### 3. O que a lei decide

**A e B cabem com zero juízes novos.** A pode cruzar `esta_desligado` com os `itens` já retornados pelo export. Se a métrica for “fora do TXT”, ela inclui rescisão. Se for “bloqueados”, a referência escrita para excluir rescisão é o contrato do Retrato. Em ambos os casos, código Domínio ausente pode produzir um positivo legítimo. **B preserva o sentido do esperado zero da LEI-DESLIGADO** e pede a migração conjunta da chave no produtor, no censo, no log e no carimbo. O painel usa a chave publicada no próprio carimbo. [CLAUDE.md:14] [CLAUDE.md:29] [app/folha/fora_da_folha.py:182] [app/folha/export.py:974] [app/folha/retrato_folha.py:32] [app/chamados/management/commands/vigiar_fio_morto.py:107] [app/chamados/management/commands/vigiar_fio_morto.py:250] [app/chamados/management/commands/vigiar_fio_morto.py:296] [bin/fio_estado.py:121] [nao verificado]

### 4. RED e mutante

- **A, RED de universo.** Colaborador desligado com `FechamentoMensal`, demissão depois do fim da janela e código Domínio vazio. O juiz publica `fora/sem_codigo_dominio`. A conta atual dá `[]` → **0**. Para A, o esperado é `[id]` → **1**. Use um ativo com o mesmo motivo para detectar a perda do filtro de desligamento e um desligado em `rescisao_modulo_proprio` para fixar se a métrica mede bloqueio ou qualquer saída. O RED mata o mutante que volta a filtrar candidatos por `furo_espelho`. Executei o caso em memória com as funções reais e dublês do ORM. A execução em Django/banco fica [nao verificado]. [app/folha/export.py:889] [app/folha/export.py:974] [app/folha/fora_da_folha.py:155] [nao verificado]
- **B, RED de publicação.** Na mesma fixture, exigir **0 sob a chave explícita**. Em seguida, forçar um veredito `fora/furo_espelho` para o desligado e exigir **1 sob a mesma chave** no log e no carimbo, com esperado **0** e a divergência visível no ESTADO. O teste mata tanto o retorno do rótulo genérico quanto uma conta fixada em zero. O selo atual já oferece o controle positivo, limitado à lista interna. [app/folha/tests/test_lei_desligado_nao_trava.py:171] [app/chamados/management/commands/vigiar_fio_morto.py:250] [app/chamados/management/commands/vigiar_fio_morto.py:288] [bin/fio_estado.py:191] [nao verificado]

### 5. Dinheiro e cruzamento das obras

- **Valor gravado e exportada.** A como projeção dos vereditos e B como ajuste de rótulo atuam só na medição. A escrita financeira segue no gerador do TXT, que usa `status='entra'`, monta o arquivo e registra `ExportacaoDominio`. O efeito verificável desta fatia é no log e no carimbo do vigia. [app/folha/fora_da_folha.py:155] [app/chamados/management/commands/vigiar_fio_morto.py:133] [app/folha/views.py:220] [app/folha/views.py:254] [app/folha/views.py:276] [app/folha/views.py:305]
- **RAIOX-DIAS-DERIVA.** A prévia e o Raio-X em `app/folha/views.py` compartilham a fonte `classificar_export`. Os pontos desta outra obra são a contagem de motivos como dias na prévia e a releitura com `furos_por_dia` e corte por demissão no Raio-X. B cabe no produtor da métrica, no vigia e nos selos. O diff da raia em voo está [nao verificado]. [app/docs/BACKLOG.md:738] [app/folha/views.py:425] [app/folha/views.py:613] [app/folha/views.py:632]
- **RETRATO-DOIS-RELOGIOS.** O arquivo em comum é `app/folha/fora_da_folha.py`. A métrica fica em `134–183`. Em `296–302`, `o_que_segura` calcula `_hoje` e o passa para os dias, enquanto `classificar_export` segue pelo caminho que pode ler o relógio interno. A chamada do classificador em `dias_que_seguram` tem o mesmo resíduo. B pode ficar na chave e no rótulo, fora desses pontos de propagação de `hoje`. [app/docs/BACKLOG.md:741] [app/folha/fora_da_folha.py:146] [app/folha/fora_da_folha.py:296] [app/folha/export.py:1086] [app/folha/export.py:1374]

O item 5 do opus está referenciado no BACKLOG. O texto original do opus e o hash Git da cópia estão [nao verificado]. [app/docs/BACKLOG.md:740]

## 03/12 04:39 · sessao b47989cccc23 · SITUACAO-LEITOR-CRU · leitura · origem=Code

RESUMO: achado | proximo: RED do fio e dos dois refreshes, selo de delegacao nos vetos equivalentes e decisao de escopo para os filtros de dinheiro | onde: app/inteligencia/resumo.py:61, app/api/views.py:116, app/api/views_core.py:172, app/folha/export.py:918, app/ponto/services/fechamento.py:502

## 1. O que o juiz responde

A obra pede **Single Source of Truth** para a pergunta “o colaborador está desligado?”. O juiz registrado retorna exatamente `getattr(colaborador, 'situacao', None) == 'desligado'`. Para a mesma instância de `Colaborador`, a igualdade literal produz o mesmo booleano. A diferença é a autoridade da resposta. O juiz também aceita um objeto sem o atributo e retorna `False`. Ele recebe só o colaborador e ignora data de demissão, relógio, competência, ausência e vínculo. `app/docs/BACKLOG.md:739` · `app/core/juizes.py:280` · `app/colaboradores/services/desligamento.py:23`

O **agendamento** grava data e motivo e mantém a situação. A **efetivação** grava `desligado`; o cron busca data vencida e revalida pela porta antes de executar. Exemplo sintético em **12/11/2026**: cadastro `ativo`, demissão marcada para **18/11** → campo literal e juiz respondem `False`. Se em **19/11** o cadastro ainda estiver `ativo`, ambos continuam em `False`. Cadastro `desligado` com data nula ou futura → ambos respondem `True`. Cadastro `afastado` → ambos respondem `False`. `app/colaboradores/services/desligamento.py:28` · `app/colaboradores/services/desligamento.py:102` · `app/colaboradores/services/desligamento.py:128` · `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:37` · `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:51`

A **competência** tem autoridade própria. Na janela **21/10–20/11**, alguém efetivado em **25/11** continua no universo de novembro e a data da saída fica fora da rescisão desse TXT. Consultado após a efetivação, o juiz de estado diz `True`. Já o retentor de furo pergunta por esse estado e devolve vazio para o desligado. São três decisões com saídas distintas, cada uma com a sua fonte. `app/ponto/janelas.py:10` · `app/ponto/services/fechamento.py:490` · `app/folha/export.py:54` · `app/folha/export.py:974` · `app/folha/export.py:1330`

**Base do censo.** AST em 778 arquivos Python elegíveis, com 231 linhas candidatas e zero falhas de parse, mais busca textual em templates e resolução das travessias e aliases. Esses números contam candidatos, inclusive escritores e payloads. Analisei a árvore no diretório com o hash solicitado. Identidade do commit por Git, impacto em banco/frota e execução dos REDs propostos [nao verificado]. [nao verificado]

## 2. Censo e REDs para o construtor

Nos exemplos abaixo, **A** é um cadastro `afastado` sem demissão em **12/11/2026**, **F** é `ferias` sem demissão na mesma data, **D** é `desligado` já efetivado e **G** é `ativo` com desligamento agendado para **18/11**. Para A, F, D e G, o juiz responde, respectivamente, `False`, `False`, `True`, `False`. `app/colaboradores/models.py:295` · `app/colaboradores/services/desligamento.py:23` · `app/colaboradores/services/desligamento.py:102`

Quando a comparação atual é equivalente, **o RED de delegação precisa mudar a resposta do juiz durante o teste**, mantendo o cadastro, e verificar a saída da porta real. Um teste que só confere o resultado com o juiz real também passa com o mutante `situacao == 'desligado'`. Já existe esse padrão de patch e inspeção AST na folha. `app/folha/tests/test_lei_desligado_nao_trava.py:201` · `app/folha/tests/test_lei_desligado_nao_trava.py:207`

### (a) Dinheiro, folha e export — mão única

| Sítio e decisão | Contraexemplo, troca mínima e RED |
|---|---|
| **Âncora 12×36.** `classificar_export` só põe `sem_ancora_12x36` para cadastro `ativo` com vínculo ativo 12×36 sem âncora. A aprovação consome `travas_aprovacao`. `app/folha/export.py:914` · `app/folha/export.py:943` · `app/ponto/views.py:1328` | **A**, com esse vínculo, fechamento com horas e sem turno aberto → cru omite a trava; `esta_desligado(A)` é `False`, então um filtro por `not esta_desligado` incluiria A. O filtro ativo está documentado e tem selo. Uma migração que preserve a saída mantém a elegibilidade de ativo e delega somente o veto de desligamento sobre os colaboradores já carregados. **RED:** A e F continuam sem a trava, G recebe a trava e D fica sem ela. Um G com juiz forçado a `True` deve perder a trava, o que mata a volta ao filtro cru como autoridade única. O mutante `ativo` → `not esta_desligado` cai em A. Se a intenção for passar a reter A/F por âncora, isso muda a aprovação. `app/folha/export.py:907` · `app/folha/export.py:918` · `app/folha/tests/test_contrato_export_um_juiz.py:154` |
| **Universo de fechamento.** O `Q` inclui quem está fora do estado desligado e também quem está desligado com `data_demissao >= início da janela` da sua empresa. Alimenta o recálculo e a tela. `app/ponto/services/fechamento.py:444` · `app/ponto/services/fechamento.py:490` · `app/ponto/services/fechamento.py:616` · `app/ponto/views.py:1146` | **D**, saída em **25/11**, janela **21/10–20/11** → cru composto inclui; o juiz responde `True`, e usá-lo sozinho excluiria. Saída em **20/10** ou data nula → cru composto exclui. A parcela booleana é equivalente; a janela precisa sobreviver. A troca integral do predicado preservando a API `QuerySet` depende da lacuna da seção 3. **RED:** duas empresas com cortes 21 e 25, D com saída em **22/10** entra só na primeira; D com saída exatamente na abertura entra; D sem data fica fora; A entra. Isso mata retirar a exceção histórica, trocar `>=` por `>` ou usar corte único. Para matar a volta ao `Q` cru, o selo também precisa observar a delegação quando houver uma interface em lote autorizada. `app/ponto/services/fechamento.py:470` · `app/ponto/services/fechamento.py:490` · `app/ponto/janelas.py:36` |
| **Matriz de holerite.** Projeta `situacao` em `values_list` e usa `sit == 'desligado'` para excluir quem está sem admissão **e** sem demissão. Com datas, decide pela interseção do vínculo com o mês. `app/holerite/matriz.py:79` · `app/holerite/matriz.py:87` · `app/holerite/matriz.py:97` | **D** sem datas sai e juiz diz `True`. **D** admitido em **01/10** e demitido em **12/11** entra no universo de novembro, embora o juiz diga `True`. A igualdade é equivalente. Troca mínima no **ramo sem datas**, usando o mesmo objeto de projeção simples já aceito pelo juiz na porta de colaborador, com a consulta em lote preservada. **RED:** D sem datas fora, D com interseção dentro e A sem datas dentro. Forçar juiz `False` para o primeiro D o põe no universo e mata o mutante `sit == 'desligado'`; o segundo D mata o veto aplicado a todos os meses. `app/holerite/matriz.py:91` · `app/colaboradores/services/colaborador.py:62` |
| **Caderno de espelhos.** `colaboradores_do_lote` aceita uma lista de estados. A geração padrão do PDF usa `ativo/afastado/ferias`; o helper chamado sozinho usa só `ativo`; seleção explícita segue por `colabs`. `app/relatorios/services.py:101` · `app/relatorios/services.py:165` · `app/relatorios/services.py:217` | Para os quatro estados declarados, a lista padrão da folha equivale a excluir D. No default do helper, **A** fica fora e o juiz diz `False`. Um D com trabalho na janela fica fora da seleção automática de estados, mas pode entrar por seleção explícita. Se o caminho automático migrar a pergunta de desligamento, preservar o filtro solicitado e a seleção explícita. Para um lote já materializado, consultar o juiz ali. **RED:** D com espelho gravado, A e G na janela. PDF padrão inclui A/G, seleção explícita de D entrega D, e forçar o juiz a desligar G retira G do lote automático migrado. Mata substituir todos os modos por um único conjunto ou reaplicar o filtro à seleção explícita. `app/colaboradores/models.py:295` · `app/relatorios/services.py:101` · `app/relatorios/services.py:217` |
| **HE pendente e ponta pequena.** `apurar` só mede colaboradores `ativo`, inclusive candidatos à revisão de recusas. `motivo_de_nao_decidir` devolve `nao ativo` antes de olhar decisão, célula ou encerramento. O vigia de hora também pula D antes de chegar ao evento de prazo. `app/ponto/services/he_pendente_lavrado.py:154` · `app/ponto/services/he_pendente_lavrado.py:193` · `app/ponto/services/ponta_pequena.py:49` · `app/ponto/services/vigia_de_hora.py:166` | **A**, afastado em 12/11 com pendência de um turno encerrado anterior ao afastamento → o retrato não o mede e a ponta pequena responde `nao ativo`; o juiz diz `False`. As duas primeiras portas operam com elegibilidade de ativo. A troca segura para a pergunta de desligamento é delegar o veto separado dessa elegibilidade. No vigia, substituir diretamente a igualdade por `esta_desligado(c)`, preservando isenção. **REDs:** retrato com A/G e decisão anterior candidata à revisão, só G chega à medição; ponta abaixo do limite, A conserva `nao ativo` e G chega à porta; com juiz forçado a `True` para G, G fica fora nos caminhos migrados. No vigia, célula vencida de G com juiz forçado a `True` entra em `fora` sem julgar nem emitir evento. Matam trocar elegibilidade por `not esta_desligado`, restaurar o veto cru ou migrar só um dos caminhos. `app/ponto/services/he_pendente_lavrado.py:157` · `app/ponto/services/ponta_pequena.py:88` · `app/ponto/services/vigia_de_hora.py:162` |

Outros consumidores financeiros da **elegibilidade de ativo** merecem constar do dossiê. Para todos, A dá “fora dos ativos” enquanto o juiz dá `False`. Isso identifica o efeito de uma substituição indiscriminada, sem estabelecer que a regra da obra deva incluir A.

| Sítios | O que muda se aceitar todo não desligado e qual RED protege |
|---|---|
| `app/colaboradores/views.py:1758`, `:1817`, `:1839`, `:1900` | Cobertura de benefícios, postos do filtro, escolha avulsa e **criação em lote**, respectivamente. O POST avulso usa a ID para chamar o escritor; o lote itera o queryset. **RED:** A e G na empresa, sem benefício naquela competência. Conferir cobertura, opções e que o POST de lote cria para G apenas. O mutante `ativo` → `not esta_desligado` inclui A e pode criar uma verba. A troca de elegibilidade exige regra de benefício; a pergunta sobre D, se separada, vai ao juiz. `app/colaboradores/views.py:1765` · `app/colaboradores/views.py:1815` · `app/colaboradores/views.py:1862` · `app/colaboradores/views.py:1900` |
| `app/inteligencia/views.py:158`, `:479` | Estimativa mensal de VA no painel e no detalhamento. **RED:** VA de R$ 100, um G e um A na empresa. Ambos mostram um ativo e R$ 100; o mutante que conta todo não desligado dá dois e R$ 200. A definição de “ativos no custo VA” precisaria mudar para autorizar essa troca. `app/inteligencia/views.py:153` · `app/inteligencia/views.py:471` |
| `app/holerite/views.py:1150`, `app/relatorios/views.py:521`, `app/relatorios/management/commands/diff_extrato_parcial.py:86` | Seletor de upload de holerite, universo do extrato parcial e diagnóstico do extrato. O upload resolve o POST por PK, separadamente do seletor. **RED:** A e G da mesma empresa, ambos com dados na janela. Conferir G na lista e A fora enquanto o contrato for de ativos. Mata substituir o universo pelo complemento de desligado. Se o requisito for cobrir quem tinha vínculo na competência, a pergunta vira temporal. `app/holerite/views.py:1145` · `app/holerite/views.py:1167` · `app/relatorios/views.py:521` · `app/holerite/matriz.py:79` |

### (b) Divergência fora de dinheiro

| Sítio | Caso, troca mínima e RED |
|---|---|
| **Fio do colaborador.** O resumo define `desligada` com `!= 'ativo'`; o template usa o booleano para dizer “Colaboradora desligada”. `app/inteligencia/resumo.py:61` · `app/chamados/views.py:695` · `app/templates/chamados/fio_colaborador.html:70` | A ou F em 12/11 → cru diz desligada, juiz diz `False`. Trocar só a origem de `desligada` para `esta_desligado(colaborador)`. **RED:** abrir o fio de A e de D, com histórico em ambos; A sem o banner, D com o banner e motivo. G antes de efetivar fica sem banner. Mata `!= 'ativo'`; forçar o juiz a `False` em D também mata a volta a `== 'desligado'`. `app/inteligencia/resumo.py:53` · `app/templates/chamados/fio_colaborador.html:70` |
| **Refresh nos dois kernels.** `!= 'ativo'` devolve `401` com `detail='colaborador desligado'`. Os dois URLconfs expõem a renovação. `app/api/views.py:115` · `app/api/views_core.py:171` · `app/api/urls.py:63` · `app/api/urls_core.py:12` | A ou F com usuário e credencial válidos → cru diz desligado, juiz diz `False`. Troca mínima: reservar o motivo “desligado” ao juiz e preservar a recusa de quem falha na elegibilidade de ativo, com motivo de inatividade. O login já tem erro próprio `colab_inativo`. **RED:** passar pelas duas URLs com credencial válida, empresa ativa e A, D e G. A recebe recusa sem o motivo de desligamento, D recebe recusa por desligamento, G passa esse portão. Mata voltar a chamar todo não ativo de desligado ou permitir A por consultar só o juiz. Compatibilidade de consumidores com alteração do texto `detail` [nao verificado]. `app/api/login_helpers.py:38` · `app/api/login_helpers.py:141` · `app/api/views.py:105` · `app/api/views_core.py:171` |
| **Barreira de batida nos dois kernels.** O cru participa da decisão de bloquear e de selecionar o código; o mesmo `if` também atende férias e situação inválida. `app/api/views.py:403` · `app/api/views.py:408` · `app/api/views_core.py:389` · `app/api/views_core.py:394` | F → a porta barra com `colab_ferias`, juiz diz `False`; para D, o código `colab_desligado` coincide com o juiz. Troca mínima: o juiz escolhe o ramo `colab_desligado`; preservar os ramos de férias, inválido e o aviso de afastamento. **RED:** na mesma empresa e com credencial válida, D dá `403/colab_desligado`, F dá `403/colab_ferias`, A chega ao tratamento do afastado. Forçar o juiz a `True` para G devolve o 403 de desligado, matando o despacho cru. F mata o mutante que reduz todo o portão ao juiz. O corte registrado preserva os dois 403. `app/api/views.py:398` · `app/api/views_core.py:380` · `app/docs/RELATO.md:5295` |
| **Lançamento de ausência.** O seletor `ativo/afastado` também restringe a busca da PK no POST; o INSS já revalida a linha travada pela porta que consulta o juiz. `app/ponto/views.py:2510` · `app/ponto/views.py:2546` · `app/ponto/views.py:2573` | F fica fora da lista e do POST, juiz diz `False`. D fica fora dos dois. O recorte de formulário é explícito. Preservá-lo e usar a guarda existente para o desligamento no ato de INSS. **RED de fronteira:** F por POST fica fora; A lança normalmente; G efetivado entre seleção e escrita de INSS recebe recusa com zero `Ausencia` nova e continua `desligado`. Os mutantes são trocar a lista inteira por `not esta_desligado` e retirar a guarda transacional. O segundo caso já tem selo. `app/ponto/views.py:2543` · `app/ponto/views.py:2561` · `app/colaboradores/services/colaborador.py:55` · `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:80` |

**`ativo` como requisito operacional.** Estes sítios também excluem A enquanto o juiz diz `False`. O código usa a elegibilidade para acesso, emissão, audiência ou diagnóstico. Para um RED de migração em qualquer um deles, a fixture é A e G com o restante das condições satisfeito; a asserção é conservar a elegibilidade de G e o resultado atual de A; o mutante troca a condição inteira por `not esta_desligado`. Quando houver uma pergunta separada sobre D, a asserção de delegação força o juiz a `True` em G e verifica o veto correspondente. `app/colaboradores/models.py:295` · `app/colaboradores/services/desligamento.py:32` · `app/core/juizes.py:483`

- Login `app/api/login_helpers.py:141`; gestão de usuários `app/colaboradores/views.py:1517`; onboarding em massa `app/colaboradores/views.py:1609`; senhas provisórias `app/colaboradores/services/senha_provisoria.py:17`; audiência e seletor de comunicados `app/comunicados/services.py:57` e `app/comunicados/views.py:125`; universo de push `app/core/canal.py:36`.
- Elegibilidade de adesão `app/chamados/services/adesao.py:34`; renascimento e reemissão `app/chamados/models.py:1079` e `app/chamados/reconciliador.py:959`; pergunta automática `app/chamados/services/disputa_emissao.py:1433` e `app/chamados/services/fabrica_da_celula.py:112`, `:201`; medição de cobrança `app/chamados/services/pergunta_no_app.py:203`, `app/ponto/services/furos_sem_cobranca.py:62` e `app/ponto/services/pautas_dos_discordantes.py:79`; comando de emissão retroativa `app/ponto/management/commands/emitir_furo_retroativo.py:52`.
- Cobertura e vínculo por GPS `app/ponto/utils.py:170`, `:172`, `:180`, `app/ponto/services/geofence.py:46` e `app/ponto/services/vinculo_na_lista.py:83`; conciliação de cluster `app/ponto/services/cluster_espurio.py:183`, `:260`; colegas para desvio/sugestão `app/chamados/services/desvio_escala.py:107` e `app/escala/regua_defesa.py:260`; universo de escala/folga `app/escala/models.py:940`, `app/escala/folgas.py:75` e `app/escala/views.py:245`.
- Retornos, pauta e situação de férias `app/ferias/management/commands/alertar_retornos.py:30`, `app/ferias/management/commands/pautas_de_ferias.py:66`, `:77`, `app/ferias/situacao.py:173`; candidatos a turno aberto e filtro da lista de ausências `app/ponto/views.py:395`, `:2333`. `ferias/situacao.py:173` usa ativo para um caso sem período aquisitivo. A pergunta é se cabe aquele aviso. `app/ferias/situacao.py:173`

### Decisões operacionais equivalentes que ainda duplicam o juiz

Aqui o booleano de desligamento coincide com o juiz para A, F, D e G. Esses sítios continuam no censo de migração porque controlam uma ação, universo ou auditoria. Para os sítios em Python, a troca mínima é consultar `esta_desligado` no ponto citado. Para SQL, vale a seção 3. `app/colaboradores/services/desligamento.py:32` · `app/docs/BACKLOG.md:739`

| Sítio | Decisão e RED de delegação |
|---|---|
| `app/ponto/services/cartorio.py:1803`, `:1868` | Cala a emissão para furo inteiro/morto/limbo e para furo parcial. Um caso elegível de cada ramo, G com juiz forçado a `True` → zero emissão em ambos; D sem patch também não emite. O mutante que restaura a igualdade em só um dos dois ramos cai no seu caso. O segundo ramo também atualiza os marcos do chamado vivo nas condições próprias dele. `app/ponto/services/cartorio.py:1800` · `app/ponto/services/cartorio.py:1817` · `app/ponto/services/cartorio.py:1868` |
| `app/chamados/services/adesao.py:67` | Veto de abrir/reabrir pai de adesão depois de montar o universo. Fixture com G que já saiu da consulta de `universo_adesao`, célula `nunca_bateu`, sem batida, ausência ou isenção. Forçar juiz `True` deve dar zero pais. Mata o guarda cru mesmo com o filtro inicial de ativos. `app/chamados/services/adesao.py:59` · `app/chamados/services/adesao.py:63` · `app/chamados/services/adesao.py:75` |
| `app/colaboradores/services/vinculo.py:91` e `app/colaboradores/views.py:1477` | Veto de escala nova e guarda de reativação, respectivamente. Vínculo: G com posto e proposta válida, juiz `True`, recusa por desligamento. Reativação: D com juiz `False`, porta informa que não está desligado e o executor fica sem chamada. Isso mata cada comparação crua. `app/colaboradores/services/vinculo.py:75` · `app/colaboradores/services/vinculo.py:91` · `app/colaboradores/views.py:1471` |
| `app/templates/colaboradores/editar.html:211` e `app/templates/colaboradores/partials/painel_colaborador.html:163` | A primeira condição abre o bloco de transferência/gestão; a segunda exibe a ação de reativar. Passar o booleano do juiz pelos contextos das views. **RED:** renderizar G com juiz `True`, sem bloco de transferência e com ação de reativar no painel. Mata restaurar a leitura direta em cada template. `app/colaboradores/views.py:1028` · `app/colaboradores/views.py:1412` |
| `app/ponto/services/vinculo_na_lista.py:71`, `:152`; `app/ponto/services/furos_vetados.py:62`; `app/escala/services/cadastro_realidade.py:668` | Excluem desligado do detector GPS, da leitura da revisão lavrada, 

[truncado em 20000 de 28687 caracteres]

## 03/12 04:35 · sessao 39f10c9454a2 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs e opus verificar | onde: bin/crons_duracao.py:35

O medidor passou a usar o crontab instalado no momento da medição e reaproveita o filtro de horário existente. No ensaio, a corrida das 04:11 atualizou **5188 → 4680 s**. Corridas manuais fora da janela foram excluídas. Sem amostra elegível, o JSON conservou 5188 s. `bin/crons_duracao.py:35–58,84–114` · `bin/tests/test_medicao_de_cron_nao_expira.sh:88–126`

A sondagem do teto confirmou **4680 s → 04:05**, **4681 s → `CronNaoCabe`** e **duração ausente → `ValueError`**. Com data injetada de 05/12, a função de render usada pelo install recusou 4681 e 5188 s. Horário instalado real, nova medida em produção e suíte Django inteira [nao verificado]. `app/config/crons.py:245–278` · `app/core/management/commands/crons.py:91–99`

Os cinco REDs falharam no HEAD antes da edição do medidor. Na cura, o selo completo retornou `Ran 6 tests` e `OK`. Os comandos individuais, as saídas e os mutantes estão no relatório. [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-042720/app/r.md:11)

| RED | Saída no HEAD, rc 1 | Mutante, rc 1 |
| --- | --- | --- |
| Recuperar de 5188 s | `CronNaoCabe` antes da gravação | Remover `mod.CRONS = instalados` reproduz a exceção. `bin/tests/test_medicao_de_cron_nao_expira.sh:88` · `bin/crons_duracao.py:53` |
| Usar o horário instalado com medida dentro do teto | `6000 != 4500` | A mesma remoção volta a contar a corrida manual e grava 6000. `bin/tests/test_medicao_de_cron_nao_expira.sh:94` · `bin/crons_duracao.py:53` |
| Preservar sem amostra elegível | `CronNaoCabe` | Suprimir a chamada ao filtro grava 5250 em vez de 5188. `bin/tests/test_medicao_de_cron_nao_expira.sh:111` · `bin/crons_duracao.py:56` |
| Excluir corrida sem linha instalada | `CronNaoCabe` | Retirar a guarda de nomes ausentes grava 4680 em vez de 5188. `bin/tests/test_medicao_de_cron_nao_expira.sh:121` · `bin/crons_duracao.py:56` |
| Propagar falha da leitura do crontab | `CalledProcessError not raised` | Trocar a leitura por `crontab = ''` reproduz a falha. `bin/tests/test_medicao_de_cron_nao_expira.sh:128` · `bin/crons_duracao.py:37` |

Arquivos tocados na cópia: [bin/crons_duracao.py](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-042720/bin/crons_duracao.py:35), [bin/tests/test_medicao_de_cron_nao_expira.sh](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-042720/bin/tests/test_medicao_de_cron_nao_expira.sh:5) e [app/r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-042720/app/r.md:1).

## 03/12 04:34 · sessao c11f63ffaea2 · E4C-F5-82-FALTA · construtor · origem=Code

Reapliquei o delta funcional da c12 e seus testes sobre `dc4b9867d`, preservando as regras da OS6. O delta tem **24 arquivos, 552 inserções, 123 remoções e 0 `except` adicionados**. O [r.md](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:1) registra a composição dos oito arquivos e o diff stat.

Passaram 21 testes sem banco e os cinco casos da guarda S127 com dublês. Em memória, retirar `-pk` derrubou a asserção do desempate. Restaurar a regra da c11 que exige referências sugeridas e condiciona o rótulo à diferença entre conjuntos derrubou os casos sem referências e com a ordem inversa. [Verificação e mapa dos mutantes](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:51). [nao verificado]

**Recorte Django e RED-CERTO de integração [nao verificado].** As quatro importações pararam por falta de Django no ambiente local. A certificação segue com o Code e a revisão com o opus. [Limite da verificação](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/r.md:56).

## 03/12 04:28 · sessao dab583bf5a1c · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: carga única de ausências até `ref + 1`, com cobertura civil até `ref` | proximo: Code medir os cinco tetos na suite | onde: `app/escala/utils.py:1232`

A grade entrega a mesma carga de ausências aprovadas ao juiz da cobertura e às duas funções do universo único de parciais. A cobertura mantém uma ausência por dia com desempate B5-s por maior `(data, pk)`. A grade por turno também reaproveita as células, escalas e folgas da janela. `app/escala/utils.py:1232`, `:1922` · `app/ponto/turnos.py:2848` · `app/ponto/services/credito_parcial.py:103`

**Ensaio local com ORM simulado.** Os 13 testes passaram, incluindo o RED da madrugada, os três invariantes e o selo AST. Com o código da volta 13, o RED encontrou um faltante na grade e na ata e acusou `FURO_PARCIAL`. O teste novo de custo contou duas cargas na volta 14 e ao retirar `ausencias=ausencias` do leitor de parciais. Com a cura, contou uma. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:89`, `:110`, `:119`, `:136`, `:204`

**Mutantes executados em memória.** A correspondência literal com os patches da volta 14 fica [nao verificado].

- **(a)** Limitar a leitura das parciais a `ref` fez a dispensa das 07h desaparecer. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:151`
- **(b)** Guardar só a última parcial de cada data civil fez a grade perder a parcial que dispensava as 07h. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:162`
- **(c)** Trocar a sobrescrita da cobertura por `setdefault` fez vencer a ausência errada nos desempates por data e por PK. Remover apenas a ordenação da carga compartilhada também derrubou os dois subcasos na grade. `app/ponto/turnos.py:2880` · `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:185`
- **Controle de dinheiro.** Excluir D+1 do leitor de pontas deixou 300 minutos de saída antecipada no motor e no calculador. A expectativa é 240 nos dois. `app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:169`

O selo AST exige as chamadas às funções autorizadas, `para='folha'`, a carga compartilhada até `ref + 1` e a cobertura até `ref`. O mutante que reintroduz `cobertura.setdefault(...)` na grade continua caindo na trava contra expansão local. `app/ponto/tests/test_aus_celula_pelo_juiz.py:48`, `:54`, `:62`

Os tetos continuam em **62, 254, 148, 318 e 224**. A contagem SQL dos cinco casos fica [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:134`, `:218`, `:277`, `:254`, `:291`

Comando para o Code, conforme `bin/suite.sh:26`.

```bash
bin/suite.sh --dir /home/ronald/wt-codex-abono-x-saida-antecipada-235957 --only "ponto escala folha chamados"
```

## 03/12 04:23 · sessao 28a8bad1a156 · RAIOX-DIAS-DERIVA · construtor · origem=Code

RESUMO: c2 registrou retidos_pdf em B2_menos_B1 | proximo: Code rodar core folha e opus verificar | onde: app/core/tests/test_medida_turno_do_par.py:429

Registrei a única entrada nova em `CLASSIFICAR`, com o comentário `RAIOX-DIAS-DERIVA`. A alteração ficou na cópia de trabalho, sem commit. [test_medida_turno_do_par.py:429](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/core/tests/test_medida_turno_do_par.py:429) · [r.md:1](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:1) [nao verificado]

| Chave | Antes → depois | Entradas | Saídas |
|---|---:|---|---|
| `A2_menos_A1` | 9 → 9 | Nenhuma | Nenhuma |
| `B2_menos_B1` | 113 → 114 | `folha/views.py::retidos_pdf` | Nenhuma |

O teste com `maxDiff=None` mostrou esse delta exato. A comparação do censo entre o pai do c1 e o c1 confirmou o resultado. [r.md:5](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:5) [nao verificado]

O c1 passou a fornecer `agora.date()` como `hoje` a `dias_que_seguram` no PDF de retidos. O medidor reconhece `.date()` sem argumentos como B2, e `agora` carece das marcas lexicais exigidas por B1. O preview e a matriz chamam `timezone.localdate()` sem argumento, o que deixa vazio o operando que o medidor procura. [folha/views.py:885](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:885) · [folha/views.py:358](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:358) · [folha/views.py:617](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:617) · [core/medida_turno_do_par.py:215](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/core/medida_turno_do_par.py:215) [nao verificado]

- **RED e mutante:** antes do registro, a igualdade falhou com `publicacao mudou: registrar CLASSIFICAR no MESMO commit`. Remover em memória apenas a entrada `folha/views.py::retidos_pdf` de `CLASSIFICAR['B2_menos_B1']` reproduziu a mesma `AssertionError`, com `rc 1`. [r.md:18](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:18)
- **GREEN local:** o teste isolado e os 35 testes do módulo passaram. Como `django.test` estava indisponível no host, usei o procedimento documentado com `unittest.TestCase` em memória. [r.md:20](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/r.md:20) [nao verificado]

Comando para o Code. Resultado do recorte [nao verificado]. [bin/suite.sh:26](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:26) [nao verificado]

```sh
bin/suite.sh --dir /home/ronald/wt-codex-raiox-dias-deriva-033939 --only "core folha"
```

## 03/12 04:23 · sessao f0bba7b7beac · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO — Recomendo seguir **(c)(1), reduzir o custo na origem e recuperar a medição automática**. N1 e `lavrar_he_pendente` já constam como entregues. O portão por comando de (c)(2) mudaria a prova exigida no deploy, mas a linha atual continuaria rodando a sombra inteira. Nenhum dos dois tem fechamento demonstrado até 04/12. Com os `5188 s` da cópia, o render segue recusando e os 15 testes perdem a marca em 05/12. `app/docs/BACKLOG.md:868–869,894–897,2016`, `app/config/crons.py:266–276,350–352`, `app/core/tests/marca_cron15.py:27–30,52–65` [nao verificado: resultado da suíte inteira em 05/12].

### 1. As duas curas e a duração medida

- **(c)(1) N1-PERGUNTAS-DO-APP → `lavrar_he_pendente`.** N1 reutiliza a mesma instância do colaborador nos laços de perguntas, de modo que a consulta da tranca possa ser reaproveitada por competência. Entram `perguntas_do_app`, `_marco_ja_perguntado`, a alimentação do vigia e a ficha, que passa a ler `perguntas_do_app`. O BACKLOG registra `214.516 → 101.944` consultas no `censo_alcance`, com SHA igual. Na sequência, `apurar_por_fatia` entrega aos vínculos o mapa de `CelulaDia` já carregado. Dentro da janela, o vínculo lê o mapa. Fora dela, consulta o banco. O BACKLOG registra `611.739 → 386.047` consultas, oito retratos com SHA igual e zero diferenças de fechamento na frota medida. `app/chamados/services/pergunta_no_app.py:45–65,173–187`, `app/chamados/juizes.py:1275–1296,1742–1783`, `app/chamados/services/vigia_fio.py:596–613`, `app/colaboradores/services/ficha.py:164–166`, `app/ponto/services/fechamento.py:324–344`, `app/escala/alimentacao.py:24–51`, `app/escala/models.py:1059–1078,1098–1107,1128–1135`, `app/docs/BACKLOG.md:894–895`.
- **A continuação de (c)(1)** registra um corte posterior de cerca de **139 s/dia**, associado à resolução do vigia e ao uso do conjunto de feriados já injetado no motor. A fila nomeia, em ordem, `pergunta_viva` no alarme passivo, alimentação em lote de `minutos_previstos_do_dia` e `dia_encerrado`. É o caminho que pode reduzir a duração da corrida agendada preservando o bloco. Atingir **p95 bruto ≤ 3120 s** com esses cortes está [nao verificado]. `app/docs/RELATO.md:6114,6139`, `app/docs/BACKLOG.md:2016`, `app/ponto/motor_calculo_v2.py:867–872,1050–1061`, `app/config/crons.py:350–352`.
- **(c)(2) SOMBRA-PORTAO-POR-COMANDO.** Prevê que `bin/deploy.sh` exija prova de hoje para os comandos atingidos pela fatia, identificados pelo fecho de imports do diff. A base existente é `bin/sombra.sh --refazer --incremental`, `bin/sombra_incremental.sh` e `app/core/sombra_cobertura.py`. O incremental exige base completa de hoje, atualiza quatro tabelas da janela com prova e carimba `SOMBRA_BLOCO_NA_JANELA=nao`. O deploy desta cópia ainda pede o `--conferir` global. Para retirar trabalho do corredor, seria preciso alterar também a corrida agendada, que hoje executa `--refazer && --bloco`. O aval posterior exige todas as etapas e horário de produção preservado. `app/docs/BACKLOG.md:897,2317`, `app/docs/PROMPTS.md:3193`, `bin/deploy.sh:151–166`, `bin/sombra.sh:194–232,410–433`, `bin/sombra_incremental.sh:31–38,70–85`, `app/core/sombra_cobertura.py:32–49`, `app/config/crons.py:350–352`.

**Últimas sete noites e decomposição dos 5188 s [nao verificado].** O anexo traz o agregado e a cópia o data de **31/10**. O medidor lê `app/logs/placar.jsonl`, que tem um tempo total por corrida, incluindo as duas invocações da sombra. O detalhamento vem de outros registros. `resultado_hist` guarda os tempos por comando, com o cronômetro começando depois da reposição da lavra. A espera pelas travas vai para `logs/sombra_espera.jsonl`. A cópia não contém esses registros brutos. `app/config/crons_duracao.json:78,106–109`, `bin/crons_duracao.py:25–30,54–76`, `bin/cron_run.sh:6–13`, `app/config/crons.py:350–352`, `bin/sombra.sh:378–398,436–451`, `bin/sombra_trava.sh:15–31` [nao verificado: logs brutos].

| O que o RELATO registra | Duração |
|---|---|
| Histórico de 28/10 a 04/11 | Soma dos comandos de **2865 a 3240 s** entre as pontas da série. `vigiar_fio_morto` saltou de **75 para 258 s** e `lavrar_he_pendente` chegou a **825 s**. `app/docs/RELATO.md:6259` |
| Janela registrada de 15 a 28/11 | **5095 s de p95 do bloco serial**. Maiores p95 por comando, em segundos: `selo_leitores` **1222**, `lavrar_he` **670**, `lavrar_cxr` **634**, cartório empresa 2 **497**, auditoria de invariantes **334** e esmeril **333**. `refazer` foi estimado em **357 s** entre travas, com **261 s** na máscara pessoal. O RELATO registra que o p95 ponta a ponta ficou sem medir. `app/docs/RELATO.md:15714` |

### 2. Censo de leitores

| Artefato | Leitores encontrados na cópia |
|---|---|
| `crons_duracao.json`, leitura direta | `config/crons.py` carrega `dur_s` no import e alimenta `DUR_MAX_S`. O próprio escritor lê o JSON anterior para conservar chaves sem amostra nova. Testes com JSON fabricado exercitam essas duas leituras. `app/config/crons.py:146–160`, `bin/crons_duracao.py:77–98`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:255–288`, `bin/tests/test_medicao_de_cron_nao_expira.sh:32–62` |
| Medida ou horário derivado, por `config.crons` | `manage.py crons render`, usado por `check` e `install`, e `pipeline_placar`, ao montar os horários esperados. O `placar_code.sh` chama `check`. `gerar_diagrama` importa a configuração e lê horários do bloco de comandos, filtrando os RAW nessa passagem. Os contratos usam a medida para testar dependências, sobreposição e presença de duração dos RAWs. `app/core/management/commands/crons.py:23,43–60`, `bin/crons.sh:19–33`, `app/core/management/commands/pipeline_placar.py:9,39–50`, `bin/placar_code.sh:33–39`, `app/core/management/commands/gerar_diagrama.py:164–172`, `app/chamados/tests/test_contract_crons.py:250–266,277–294,331–353,369–382` |
| `marca_cron15` | O `install` lê prazo e item de fila no fallback que preserva a linha exata do host. Importam o decorador **11 casos** de `test_contract_crons`, **3** de `test_cron_longo_sai_da_medida` e **1** de `test_contract_crons_duracao_horario`. `test_marca_cron15` fiscaliza lista e prazo, e `test_crons_marca_cobre_install` testa o fallback. `app/core/management/commands/crons.py:91–119`, `app/chamados/tests/test_contract_crons.py:16,49–397`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:27,53–125`, `app/core/tests/test_contract_crons_duracao_horario.py:11,52–57`, `app/core/tests/test_marca_cron15.py:18,48–91`, `app/core/tests/test_crons_marca_cobre_install.py:21,94–172` |

### 3. Prazo e casos RED

**Há um bloqueio na própria medição.** Confirmei em memória, com uma amostra sintética, que o medidor importa a configuração e depois, ao filtrar uma corrida de `sombra.sh`, avalia o horário a partir dos **5188 s antigos**. O `CronNaoCabe` sobe antes de o escritor abrir o JSON de saída. O `check --medir` então segue com o JSON anterior. A sonda também mostrou que, com **4680 s**, o horário derivado é **04:05** e o filtro descarta um início às **04:11**. A medição precisa reconhecer o horário que realmente disparou a corrida para comprovar a cura. `bin/crons_duracao.py:34–43,54–98`, `app/config/crons.py:92–99,266–278,2341–2369`, `bin/crons.sh:19–27` [nao verificado: horário instalado e efeito em produção].

**Prazo.** Com sete corridas elegíveis, o p95 implementado é a maior delas. Uma corrida lenta ainda na janela pode segurar a cura. No corredor do render, **3120 s brutos → 4680 s com folga** cabe exatamente às 04:05. Se a linha instalada ainda for **04:11** e esse minuto tiver de ser preservado, o orçamento até 05:23 é **4320 s com folga**, ou **2880 s brutos**. O aval posterior registra ainda o alvo de **04:05–05:00**, equivalente a **2200 s brutos**, e o dossiê da cópia registra o desenho como pendente. A decisão sustentada para 05/12 é deixar o vermelho aparecer se a medida válida ainda exceder o corredor. `bin/crons_duracao.py:28–30,46–76`, `app/config/crons.py:182–183,219,266–278`, `app/docs/RELATO.md:6259,15958`, `app/docs/BACKLOG.md:868,2317`, `app/core/tests/marca_cron15.py:27–30,52–65` [nao verificado: cumprimento do prazo].

**Casos RED para (c)(1)**

1. **Medição recuperável.** Com JSON anterior em `5188`, uma amostra válida da sombra no horário efetivamente instalado deve chegar ao cálculo e à gravação em memória. Corrida manual fora do horário fica excluída. Sem amostra elegível, o valor anterior permanece. `bin/crons_duracao.py:54–98`, `app/core/tests/test_contract_crons_duracao_horario.py:16–34`, `bin/tests/test_medicao_de_cron_nao_expira.sh:51–62`.
2. **Teto e expiração.** `4680` deve derivar `04:05`. `4681` deve levantar `CronNaoCabe`. Duração ausente deve levantar erro. Em 05/12, `install` deve recusar a sombra que excede o corredor. A aceitação final exige render com medida real e os 15 testes verdes sem a marca. `app/config/crons.py:259–278`, `app/core/tests/test_crons_marca_cobre_install.py:109–133`, `app/core/tests/marca_cron15.py:12–14,27–32,52–65`, `app/docs/BACKLOG.md:2317`.
3. **Ganho com paridade.** Reintroduzir a consulta da tranca por pergunta deve quebrar o caso de três perguntas na mesma competência. Reintroduzir a busca de `CelulaDia` por dia deve quebrar o contador de queries. Trocar o DNA congelado pelo template deve quebrar a apuração esperada. A prova de tempo deve cobrir a corrida inteira e os resultados do bloco, pois o script registra `SOMBRA_STATUS=FALHOU` no carimbo mesmo quando chega ao `echo` final. `app/chamados/tests/test_n1_perguntas_do_app.py:84–105`, `app/ponto/tests/test_he_pendente_identity_map.py:109–137,149–169`, `bin/sombra.sh:390–407`, `bin/cron_run.sh:6–13`.

## 03/12 04:19 · sessao d050fc5a60af · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO — Sonda para os 14 IDs de novembro e os 30 maiores deltas absolutos de noturno de dezembro, com desempate pelo menor ID. O 30º é o 965, com +7,00 h. `comparacao.txt:29–43` · `comparacao.txt:49` · `comparacao.txt:58–411`

O diário vem de `ponto.services.dia_pago.lavrar`, na versão `motor`. A sonda captura os insumos da própria chamada a `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False)` e usa `lavrar` para montar as linhas em memória, substituindo o destino de persistência. O DSR diário sai como `null`. O reflexo e os contadores de semanas saem no mensal, onde o sistema os publica. `app/ponto/services/fechamento.py:528` · `app/ponto/services/fechamento.py:1222–1237` · `app/ponto/services/fechamento.py:1300–1327` · `app/ponto/services/dia_pago.py:367–396`

A borda marca a véspera ou o dia seguinte a um feriado do calendário aplicável ao colaborador. O comparador conta cada par colaborador/data uma vez e, se os lados discordarem sobre a borda, mostra as duas marcas e conta o dia em borda quando qualquer lado marcar `sim`. `app/ponto/services/fechamento.py:697–698` · `app/ponto/services/fechamento.py:752–753` · `app/core/feriados.py:135–166`

O Python aceita o `exec` de `bin/sombra.sh --rodar` e abre uma transação PostgreSQL `READ ONLY`. O wrapper, antes de chamar o Python, lê a lavra de produção, grava arquivos e atualiza snapshots na sombra. Para uma rodada integralmente de leitura, a entrada é o mesmo `tenant_command shell --schema=juliani` em uma sessão já configurada para a sombra. Execução nas duas árvores e resultados diários **[nao verificado]**. `bin/sombra.sh:136–167` · `bin/sombra.sh:483–493` · `app/config/settings/sombra.py:47–51`

### `logs/sombra/diff_ramo2_rubrica.py`

```python
import json
import sys
from datetime import timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from core.feriados import feriados_do_colab
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento


ANO = 2026
AMOSTRA = {
    11: (39, 82, 114, 215, 242, 269, 278, 468, 549, 887, 922, 991, 1040, 1041),
    12: (
        155, 70, 92, 101, 154, 157, 168, 218, 857, 217,
        163, 195, 198, 281, 284, 290, 340, 347, 396, 411,
        414, 442, 496, 658, 668, 739, 854, 866, 888, 965,
    ),
}
UM_DIA = timedelta(days=1)
CAMPOS_HORAS = tuple(
    campo for campo in dia_pago.CAMPOS_DIA if campo.startswith("horas_")
)
CAMPOS_DIA = (*CAMPOS_HORAS, "horas_extras", "horas_reflexo_dsr")
CAMPOS_MES = sorted(
    campo.name
    for campo in FechamentoMensal._meta.fields
    if campo.get_internal_type() in {
        "FloatField", "DecimalField", "IntegerField",
        "PositiveIntegerField", "SmallIntegerField", "PositiveSmallIntegerField",
    }
    and campo.name not in {"id", "mes", "ano"}
)


class ErroSonda(RuntimeError):
    pass


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    captura = {}

    def colher(objeto, retornar_objeto):
        # app/ponto/services/fechamento.py:671 e :1237 chamam a mesma função.
        # O objeto da apuração corrente está no local `fechamento`.
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals
            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
                    janela_feriados=(dados["_fer_ini"], dados["_fer_fim"]),
                    feriados=set(dados["feriados"]),
                    # A ligação é a do escritor motor em fechamento.py:1300–1327.
                    insumos=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                    ),
                )
        return forma_original(objeto, retornar_objeto)

    with patch.object(fechamento, "_forma_da_leitura", new=colher):
        leitura = recalcular(
            mes, ANO, colaborador_ids=[cid], somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente no retorno")
    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("fechamento sem captura da apuração corrente")

    return leitura[cid], captura


def montar_diario(mes, captura):
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **_filtros: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )
    colab = captura["colab"]
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(colab, mes, ANO, versao="motor", **captura["insumos"])

    por_data = {linha.data: linha for linha in linhas if linha.tipo == DiaPago.TIPO_DIA}
    ajustes = [linha for linha in linhas if linha.tipo == DiaPago.TIPO_AJUSTE]
    if len(ajustes) != 1 or len(por_data) + 1 != total or total != len(linhas):
        raise ErroSonda("materialização do DiaPago incompleta ou duplicada")

    ini, fim = captura["janela"]
    datas = sorted(set(por_data) | {ini + i * UM_DIA for i in range((fim - ini).days + 1)})
    fer_ini, fer_fim = captura["janela_feriados"]
    feriados = captura["feriados"]
    vizinhos = {vizinho for dia in datas for vizinho in (dia - UM_DIA, dia + UM_DIA)}
    for dia in sorted(vizinhos):
        if not fer_ini <= dia <= fer_fim:
            feriados.update(feriados_do_colab(colab, dia, dia))

    diario = {}
    for dia in datas:
        linha = por_data.get(dia)
        horas = {
            campo: float(getattr(linha, campo, 0.0))
            for campo in CAMPOS_HORAS
        }
        horas["horas_extras"] = dia_pago.rubricas_do_dia(linha)["minutos_extra"] / 60
        horas["horas_reflexo_dsr"] = None
        diario[dia.isoformat()] = {
            "borda_feriado": dia - UM_DIA in feriados or dia + UM_DIA in feriados,
            "rubricas": horas,
        }
    return diario, ajustes[0]


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise ErroSonda("use uma sessão autocommit configurada para sombra_db")

    erros = 0
    ok = 0
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo sombra/juliani")

        emitir(tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO,
               amostra=AMOSTRA, campos_dia=CAMPOS_DIA, campos_mes=CAMPOS_MES)

        for mes, ids in AMOSTRA.items():
            for cid in ids:
                etapa = "fechamento"
                try:
                    with transaction.atomic():
                        objeto, captura = apurar(mes, cid)
                        etapa = "diario"
                        dias, ajuste = montar_diario(mes, captura)
                        mensal = {}
                        for campo in CAMPOS_MES:
                            valor = getattr(objeto, campo)
                            mensal[campo] = None if valor is None else float(valor)
                        mensal["horas_reflexo_dsr"] = float(ajuste.horas_reflexo_dsr)
                        janela = [dia.isoformat() for dia in captura["janela"]]
                        if transaction.get_rollback():
                            raise ErroSonda("transação do colaborador marcada para rollback")
                    etapa = "JSON"
                    emitir(tipo="colab", mes=mes, colab=cid, janela=janela,
                           mensal=mensal, dias=dias)
                except Exception as exc:
                    erros += 1
                    detalhe = (
                        str(exc) if isinstance(exc, ErroSonda)
                        else type(exc.__cause__ or exc).__name__
                    )
                    emitir(tipo="erro", mes=mes, colab=cid, etapa=etapa, erro=detalhe)
                else:
                    ok += 1

        transaction.set_rollback(True)

    emitir(tipo="resumo", esperados=sum(map(len, AMOSTRA.values())), ok=ok, erros=erros)


try:
    main()
except Exception as exc:
    detalhe = str(exc) if isinstance(exc, ErroSonda) else type(exc).__name__
    emitir(tipo="fatal", erro=detalhe)
    raise SystemExit(2)
```

### `compara_rubrica.py`

Uso: `python3 compara_rubrica.py MAIN.out OBRA.out`. O sumário indica cobertura parcial e o comparador sai com código 2 quando há erro de coleta, de cobertura ou de leitura dos logs. O ajuste mensal aparece em `MENSAL`, sem entrar no contador de dias. `app/ponto/services/dia_pago.py:380–389`

```python
import argparse
import json
import math
from datetime import date, timedelta


PREFIXO = "JSONDUMP "


def ler_log(caminho):
    inicio = resumo = None
    registros = {}
    with open(caminho, encoding="utf-8") as arquivo:
        for numero, linha in enumerate(arquivo, 1):
            if not linha.startswith(PREFIXO):
                continue
            try:
                dado = json.loads(linha[len(PREFIXO):])
                tipo = dado["tipo"]
                if tipo == "fatal":
                    raise ValueError(f"sonda falhou ({dado['erro']})")
                if inicio is None:
                    if tipo != "inicio" or dado["versao"] != 1:
                        raise ValueError("cabeçalho ausente ou versão incompatível")
                    inicio = dado
                elif resumo is not None:
                    raise ValueError("registro depois do resumo")
                elif tipo == "resumo":
                    resumo = dado
                elif tipo in {"colab", "erro"}:
                    chave = (dado["mes"], dado["colab"])
                    if chave in registros:
                        raise ValueError(f"colaborador duplicado {chave}")
                    registros[chave] = dado
                else:
                    raise ValueError(f"tipo de registro inesperado {tipo}")
            except (ValueError, TypeError, KeyError) as exc:
                raise ValueError(f"{caminho}:{numero} {exc}") from exc

    if inicio is None or resumo is None:
        raise ValueError(f"{caminho} sem cabeçalho ou resumo final")
    esperados = {(int(mes), cid) for mes, ids in inicio["amostra"].items() for cid in ids}
    erros = sum(r["tipo"] == "erro" for r in registros.values())
    if (
        set(registros) != esperados
        or resumo["esperados"] != len(esperados)
        or resumo["erros"] != erros
        or resumo["ok"] != len(registros) - erros
    ):
        raise ValueError(f"{caminho} com cobertura ou contagem inconsistente")
    return inicio, registros, erros


def diferente(antes, depois):
    if antes is None or depois is None:
        return antes is not depois
    return not math.isclose(antes, depois, rel_tol=0, abs_tol=1e-9)


def mudancas(campos, antes, depois):
    return {
        campo: [antes[campo], depois[campo]]
        for campo in campos
        if diferente(antes[campo], depois[campo])
    }


def dias_do_registro(registro):
    ini, fim = map(date.fromisoformat, registro["janela"])
    dias = registro["dias"]
    esperados = {
        (ini + timedelta(days=i)).isoformat() for i in range((fim - ini).days + 1)
    }
    if fim < ini or not esperados <= dias.keys():
        raise ValueError("janela inválida ou com dias ausentes")
    return dias


def sim_nao(valor):
    return "sim" if valor else "nao"


def comparar(caminho_main, caminho_obra):
    meta_main, main, erros_main = ler_log(caminho_main)
    meta_obra, obra, erros_obra = ler_log(caminho_obra)
    if meta_main != meta_obra:
        raise ValueError("cabeçalhos diferem em amostra, fonte ou campos")

    ano = meta_main["ano"]
    movidos = {True: 0, False: 0}
    comparados = falhas_cobertura = 0

    for mes, cid in sorted(main):
        antes, depois = main[(mes, cid)], obra[(mes, cid)]
        rotulo = f"{mes:02d}/{ano} colab={cid}"
        if antes["tipo"] == "erro" or depois["tipo"] == "erro":
            for lado, registro in (("main", antes), ("obra", depois)):
                if registro["tipo"] == "erro":
                    print(f"ERRO {rotulo} lado={lado} etapa={registro['etapa']} "
                          f"erro={registro['erro']}")
            continue

        mensal = mudancas(meta_main["campos_mes"], antes["mensal"], depois["mensal"])
        if mensal:
            print(f"MENSAL {rotulo} main_obra={json.dumps(mensal, sort_keys=True)}")

        dias_main, dias_obra = dias_do_registro(antes), dias_do_registro(depois)
        if antes["janela"] != depois["janela"] or dias_main.keys() != dias_obra.keys():
            falhas_cobertura += 1
            print(f"COBERTURA {rotulo} janela_main={antes['janela']} janela_obra={depois['janela']} "
                  f"so_main={sorted(dias_main.keys() - dias_obra.keys())} "
                  f"so_obra={sorted(dias_obra.keys() - dias_main.keys())}")

        for dia in sorted(dias_main.keys() & dias_obra.keys()):
            comparados += 1
            a, b = dias_main[dia], dias_obra[dia]
            rubricas = mudancas(meta_main["campos_dia"], a["rubricas"], b["rubricas"])
            if not rubricas:
                continue
            borda_main, borda_obra = a["borda_feriado"], b["borda_feriado"]
            borda = borda_main or borda_obra
            movidos[borda] += 1
            print(f"DIA {rotulo} data={dia} borda_feriado={sim_nao(borda)} "
                  f"borda_main={sim_nao(borda_main)} borda_obra={sim_nao(borda_obra)} "
                  f"main_obra={json.dumps(rubricas, sort_keys=True)}")

    incompleto = bool(erros_main or erros_obra or falhas_cobertura)
    estado = "incompleto" if incompleto else "completo"
    print(f"SUMARIO estado={estado} dias_comparados={comparados} "
          f"dias_movidos_observados_em_borda={movidos[True]} "
          f"dias_movidos_observados_fora_de_borda={movidos[False]} "
          f"erros_main={erros_main} erros_obra={erros_obra} "
          f"colabs_com_cobertura_divergente={falhas_cobertura}")
    return 2 if incompleto else 0


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("main")
    parser.add_argument("obra")
    args = parser.parse_args()
    try:
        codigo = comparar(args.main, args.obra)
    except (OSError, ValueError, TypeError, KeyError) as exc:
        print(f"SUMARIO estado=incompleto erro={exc}")
        codigo = 2
    raise SystemExit(codigo)
```

## 03/12 04:18 · sessao 4ccbf1d18d91 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO — A volta 14 introduz uma consulta de ausências por montagem da grade, mesmo quando a lista de parciais vem vazia. Isso explica pelo código o padrão dos cinco estouros de teto. A atribuição SQL de cada contagem, o resultado dos cinco testes na base e o efeito de integrar `dc4b9867d` ficam [nao verificado]. O sexto é um selo AST que precisa acompanhar a mudança autorizada. [app/escala/utils.py:1231](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1231) · [app/ponto/services/credito_parcial.py:32](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/credito_parcial.py:32) · [app/ponto/tests/test_aus_celula_pelo_juiz.py:54](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_aus_celula_pelo_juiz.py:54)

- `test_gate_da_premissa_fecha_com_dia_e_celula` — **63/62, regressão de custo da obra.** O fechamento salva o chamado e o `post_save` aciona o cartório, que monta a grade. Na volta 15, alimentar o juiz da cobertura e o leitor de parciais com a mesma carga de ausências aprovada até `ref + 1`, mantendo o recorte civil da cobertura até `ref` e o teto 62. [app/ponto/tests/test_selo_chokepoint_escrita.py:454](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:454) · [app/chamados/models.py:308](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/chamados/models.py:308) · [app/chamados/signals.py:218](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/chamados/signals.py:218) · [app/ponto/services/cartorio.py:1205](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1205)
- `test_registrar_batida_com_1_furo_vivo_que_ela_fecha` — **256/254, regressão de custo da obra.** A batida aciona o julgamento e o fecho aciona a segunda passada do cartório. Os dois pontos de montagem explicam o padrão de +2 sobre o teto. Na volta 15, eliminar a consulta duplicada em ambas as passadas e manter 254. [app/ponto/tests/test_selo_chokepoint_escrita.py:494](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:494) · [app/ponto/signals.py:140](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/signals.py:140) · [app/ponto/services/cartorio.py:1016](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1016) · [app/ponto/services/cartorio.py:1049](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1049)
- `test_registrar_batida_com_1_furo_vivo_que_fica` — **149/148, regressão de custo da obra.** A saída segue faltante e a montagem inicial já paga a leitura adicional. Na volta 15, usar a carga compartilhada também no ramo sem fecho e manter 148. [app/ponto/tests/test_selo_chokepoint_escrita.py:501](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:501) · [app/ponto/tests/test_selo_chokepoint_escrita.py:529](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:529) · [app/escala/utils.py:1233](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1233)
- `test_registrar_batida_com_3_furos_vivos_que_ela_fecha` — **320/318, regressão de custo da obra.** Os três chamados fecham na mesma célula, que entra uma vez no rejulgamento. O excesso de +2 é o mesmo do caso com um chamado. Na volta 15, aplicar a mesma carga em lote às duas passadas e manter 318. [app/ponto/tests/test_selo_chokepoint_escrita.py:499](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:499) · [app/ponto/services/cartorio.py:1034](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1034) · [app/ponto/services/cartorio.py:1042](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/cartorio.py:1042)
- `test_registrar_batida_com_3_furos_vivos_que_ficam` — **225/224, regressão de custo da obra.** O ramo sem fecho tem o mesmo excesso de +1 do caso com um chamado. Na volta 15, reutilizar a carga de ausências e, quando houver parcial com ponta, alimentar o juiz da jornada com as células, escalas e folgas já carregadas para a janela. Manter 224. [app/ponto/tests/test_selo_chokepoint_escrita.py:534](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_selo_chokepoint_escrita.py:534) · [app/escala/utils.py:1355](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1355) · [app/escala/utils.py:1491](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1491) · [app/ponto/services/credito_parcial.py:96](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/services/credito_parcial.py:96)
- `test_MORDE_a_grade_pergunta_a_cobertura` — **Causado pela volta 14, mudança legítima do sítio.** A asserção isolada passa na base, no main e no pai `25e472806`. Em `cb411fb4a`, ela encontra zero atribuições a `_aus_por_dia`, embora a chamada ao juiz continue na compreensão. Na volta 15, trocar a asserção para verificar a delegação com `para='folha'`, a cobertura única por dia com desempate B5-s e a leitura das parciais pelos dois serviços, incluindo D+1. Preservar a trava contra expansão local. [app/ponto/tests/test_aus_celula_pelo_juiz.py:45](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/tests/test_aus_celula_pelo_juiz.py:45) · `25e472806:app/escala/utils.py:1231` · [app/ponto/tests/test_aus_celula_pelo_juiz.py:48](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/tests/test_aus_celula_pelo_juiz.py:48) · [app/escala/utils.py:1231](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/escala/utils.py:1231) · [app/ponto/turnos.py:2849](/home/ronald/wt-codex-abono-x-saida-antecipada-235957/app/ponto/turnos.py:2849)

## 03/12 04:16 · sessao 4ab26abec203 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — Em 03/12/2026, `render()` levanta o mesmo `CronNaoCabe` nas duas cópias. A WT `48e42ef7a` registra os 15 casos como erros porque seu prazo venceu em 27/11. O main `dc4b9867d` ainda os classifica como falhas esperadas até 04/12 inclusive. `app/config/crons.py:266–276`, `app/core/tests/marca_cron15.py:27,32–65` nas duas cópias.

**1. Arquivos e ponto da avaliação.** Comparei as cópias byte a byte. O `crons_duracao.json` é idêntico no main, na WT e em `cf4ddbd76`, com `sombra.sh = 5188`. Em `crons.py`, a única diferença entre o main e a WT é a entrada `estoque_ato_x_coluna` em `FORA_DE_PIPELINE`, presente no main. O cálculo da sombra é igual. `app/config/crons_duracao.json:78,108`, `app/config/crons.py:245–278,350–352,769,801–805`.

O import carrega a duração e guarda o horário como uma `lambda`. A avaliação ocorre quando `render()` chama `linhas()` e esta lê `e['sched']`, o que executa a `lambda` via `_SchedDerivado.__getitem__`. `test_sem_duplicata` chega lá por `linhas()`. `test_o_derivado_respeita_o_PISO_do_dump` chama `inicio_derivado` diretamente. A conta dá `05:25 − 2 min − 87 min = 03:56`, antes do piso `04:05`. `app/config/crons.py:92–109,146–160,182–183,219,266–276,350,1905–1911,1985–1986`, `app/chamados/tests/test_contract_crons.py:49–51`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:64–68`.

**2. Escritor, data e commit.** `bin/cron_run.sh` grava a duração de cada corrida no placar. O escritor do JSON é `bin/crons_duracao.py`, chamado às `04:05` por `crons.sh check --medir`. Ele calcula o p95 da janela de sete dias, aplica o fator 1,5 e preserva valores anteriores quando faltam amostras novas. O arquivo com `5188 s` traz `gerado_em: 2026-10-31`. O relato atribui a entrada de `2457 → 5188 s` no main ao pouso `7f275efd`, em 04/11, e registra os 15 erros no push de `308b58bc`. Histórico Git e amostras originais [nao verificado]. `bin/cron_run.sh:6–13`, `app/config/crons.py:318`, `bin/crons.sh:17–21`, `bin/crons_duracao.py:54–98`, `app/config/crons_duracao.json:78,106–110`, `app/docs/RELATO.md:6258–6259,13799,13807`.

**3. Diferença que explica a inteira6.** É `app/core/tests/marca_cron15.py:27`. A WT tem `2026-11-27`, e o main e `cf4ddbd76` têm `2026-12-04`. O decorador lê a data local no import e aplica `unittest.expectedFailure` até o prazo inclusive. O relato registra a prorrogação no merge `93e305860`. Duas sondas em memória, uma pelo render e outra pela chamada direta, confirmaram em 03/12 dois erros na WT e duas falhas esperadas no main. A partir de 05/12, com a mesma medida e o mesmo código, os 15 voltam a contar como erros no main. Execução da suíte inteira no main [nao verificado]. `app/core/tests/marca_cron15.py:27,32–65`, `app/config/crons.py:266–276`, `app/docs/RELATO.md:15601–15603`.

_9742 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
