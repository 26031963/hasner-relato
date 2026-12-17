# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 17:55** · publicado em **17/12/2026 17:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 17:55 · sessao 3da2b9195fe8 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: alinhar texto e botão ao estado vigente e preservar a resposta devida na própria data | onde: app/folha/portas_retencao.py:259

**1. A orientação ainda escapa da tranca e da entrega.** Na lavra, as duas guardas funcionam para o estado lido. Na gaveta, reproduzi em memória três resultados: após trancar, o detalhe diz “Competência trancada” e o botão some, mas o resumo ainda manda definir a folga. Se o colaborador também se tornou isento, o C19 devolve `isento_ponto` antes de chegar à tranca e o botão reaparece. Se a empresa exporta depois da foto, sem trancar, o botão continua disponível até a relavra. A exportação admite retidos e registra o TXT em um ato distinto da tranca. `app/folha/fora_da_folha.py:228`, `app/folha/fora_da_folha.py:266`, `app/folha/portas_retencao.py:283`, `app/folha/retrato_folha.py:1066`, `app/folha/retrato_folha.py:1130`, `app/chamados/services/tarefa_do_dia.py:229`, `app/folha/views.py:228`, `app/folha/views.py:266`, `app/ponto/services/fechamento.py:1770`

**2. Uma folga pode esconder uma resposta devida na mesma data.** O C19 publica `fio='colab'` quando há pergunta pendente no app com ação `RESPONDER`. A lavra conserva esse fio, mas a gaveta exclui toda data com `folga_do_mes` da lista de respostas. Reproduzi a saída com a própria fixture do BO, que grava `fio='colab'` no mesmo dia e exige que o resumo omita a resposta. Isso suprime na gaveta o que a L-129 atribui ao colaborador. Ocorrência em produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:821`, `app/chamados/services/tarefa_do_dia.py:846`, `app/folha/portas_retencao.py:259`, `app/folha/retrato_folha.py:1073`, `app/folha/tests/test_bo_deise_destrava.py:86`, `app/folha/tests/test_bo_deise_destrava.py:242`, `app/docs/LEIS.md:151`

### 0. Os cinco bloqueios da c4

| Bloqueio de `x_b` | Veredito |
|---|---|
| Tranca e competência entregue | Parcial. A lavra filtra o estado lido naquele momento. A abertura ainda apresenta os casos do bloqueio 1. A checagem da entrega também antecede o `update_or_create`, então uma exportação concorrente pode se intercalar entre a leitura e a gravação da projeção. `app/folha/fora_da_folha.py:224`, `app/folha/fora_da_folha.py:266`, `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/folha/management/commands/lavrar_retrato_folha.py:77` |
| Linha mista e “Sem porta” | Curado no caso da c4, com folga, resposta e validação em datas distintas. A lavra exclui a data orientada de `dias_sem_porta` e `dias_sem_leitura`, e o resumo reúne os rótulos visíveis sem repetir. Restam as duas divergências acima. `app/folha/fora_da_folha.py:270`, `app/folha/retrato_folha.py:1130`, `app/folha/tests/test_bo_deise_destrava.py:276` |
| `limbo_id` de outro vínculo | Curado. O registro leva a classificação e o endereço do Plano. A lavra dispensa a consulta de pais do LIMBO. `app/escala/services/cadastro_realidade.py:231`, `app/folha/portas_retencao.py:298`, `app/folha/tests/test_bo_deise_destrava.py:389` |
| Consulta por vínculo e mês | Curado. A carga lê meses civis inteiros. Para o mesmo estado do cadastro, o lote e o avulso verificam a mesma existência de `FolgaDia` por vínculo, ano e mês, inclusive se a única folga estiver fora da janela da folha. Sem `folgas`, mantém-se o `.exists()` anterior, inclusive para os chamadores que fornecem seu próprio juiz de vínculo. `app/escala/alimentacao.py:83`, `app/escala/models.py:1380`, `app/ponto/supra_juiz.py:212`, `app/ponto/services/cartorio.py:1318` |
| Dublê da c2 | Curado no ponto pedido. Os testes dublam `_carga_do_cadastro` e executam a seleção real, com asserção de que a carga foi pedida. O dublê ainda fixa o veredito diário como `False`, portanto esses testes deixam passar defeitos internos da carga. O BO cobre parte disso com o método real do vínculo e repositórios em memória. `app/folha/tests/test_os6_botao_do_dia.py:19`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:149`, `app/folha/tests/test_bo_deise_destrava.py:56`, `app/folha/tests/test_bo_deise_destrava.py:105` |

**Foto com as duas marcas.** A base nunca escreveu `folga_do_mes` e a candidata grava a orientação excluindo as duas marcas. Sob a premissa de que a obra nunca pousou, a limpeza em `linha_do_colab` é ramo morto para o acervo e deve sair. O teste fabrica essa foto com `append`. Existência em produção [nao verificado]. `x_1_diff.txt:1`, `app/folha/fora_da_folha.py:266`, `app/folha/retrato_folha.py:987`, `app/folha/tests/test_bo_deise_destrava.py:372`

**0b. Janela da c7.** Todo dia que pode receber orientação pertence ao período da folha. O retentor percorre esse período, com limites de admissão e demissão, e `_cg` usa o mesmo período, ampliado se houver turnos de férias na borda. Com corte 21, 30/10 pertence à folha de novembro. Uma folga em 01/10 pode resolver o cadastro de outubro sem que 01/10 precise entrar na carga da tarefa. No caminho real, um dia fora da carga falharia antes em `tarefa()`. Se o colaborador sumisse entre a seleção e a recarga, `grade()` acessaria `_cadastro[cid]` antes do novo leitor. Nenhum caso normal alcançando o novo `ValueError` foi demonstrado. Se uma exceção escapar, o comando interrompe a rodada e preserva as fotos já gravadas nas iterações anteriores. `app/ponto/janelas.py:22`, `app/folha/export.py:1394`, `app/folha/export.py:1429`, `app/folha/fora_da_folha.py:150`, `app/folha/fora_da_folha.py:235`, `app/folha/fora_da_folha.py:258`, `app/chamados/services/tarefa_do_dia.py:687`, `app/chamados/services/tarefa_do_dia.py:708`, `app/folha/management/commands/lavrar_retrato_folha.py:57`

**0c. Dublês.** Nenhum outro dublê alcançável ficou de fora no censo conferido. O BO já responde a `dia_trancado`. Os dublês OS6 com indefinida fixam folga definida ou exercitam só a tarefa. O outro caminho de `relavra_retrato` usa a carga real do col265 e motivo `espelho_cobrado`. A c8 corrige o `AttributeError` do col476, mas seu dublê avulso dispensa os limites da carga. `app/folha/tests/test_bo_deise_destrava.py:153`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:162`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`, `app/chamados/tests/test_raiz_disputa_acervo.py:442`, `app/folha/tests/test_raiz_disputa_col476.py:123`

### 1–7. Cadastro, leitores e custo

1. **Origem.** A seleção exige `espelho_indefinida`, exclui `PARCIAL_SEM_PERIODO` e só publica após `folga_nao_definida` e o `CADASTRO` do L-099. A comparação com o avulso vale para o veredito cadastral das datas candidatas, pois ambos usam o vínculo da data e `_insumos_do_vinculo`. A geradora só vale na própria vigência, inclusive na troca no meio do mês. Sem vínculo, o sinal de folga é falso. Desligado sai antes da seleção. Afastado passa pelo retentor, conforme o veredito e os protestos da célula. `app/escala/services/cadastro_realidade.py:215`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/escala/alimentacao.py:276`, `app/ponto/supra_juiz.py:191`, `app/ponto/supra_juiz.py:212`, `app/folha/export.py:1341`, `app/folha/export.py:1408`
2. **Leitores.** A gaveta e a sonda de botões mudam. A sonda muda a distribuição dos estados, com o mesmo universo de datas. O PDF do Retrato usa LED, motivos e dias. O PDF de retidos e o vigia do fio usam o universo anterior à publicação. O vigia de retido calado lê o dono mensal. Barra, legenda e app seguem suas fontes. A sonda do dossiê que chama `o_que_fazer` sem botões recebe o resumo novo. “Pacote” distinto do PDF e do `simular_folha` [nao verificado]. `app/colaboradores/views.py:1074`, `app/folha/management/commands/sondar_botoes_do_retrato.py:54`, `app/folha/views_retrato.py:437`, `app/folha/views.py:845`, `app/chamados/services/vigia_fio.py:584`, `app/folha/vigia_retido_calado.py:77`, `app/folha/retrato_folha.py:149`, `app/folha/retrato_folha.py:1171`, `app/chamados/services/pergunta_no_app.py:121`, `x_sonda.py:112`
3. **Hash e dinheiro.** A chave muda o JSON do Retrato. Status, fio, dono mensal, TXT, hash e cálculo financeiro continuam nas fontes que já usavam. O `simular_folha` compara TXT e dados de retenção. `--apply` atualiza a foto da mesma empresa e competência mesmo que só a chave mude, sem criar outra versão para comparação. `app/folha/fora_da_folha.py:274`, `app/folha/retrato_folha.py:1264`, `app/folha/export.py:768`, `app/folha/management/commands/simular_folha.py:202`, `app/folha/management/commands/lavrar_retrato_folha.py:77`
4. **Foto antiga e correção posterior.** Sem a chave, vale o caminho anterior. A orientação vem da foto, enquanto a gaveta consulta a tarefa vigente para o destino. Confirmei em memória que cadastrar a folga mantém a instrução e o link da foto antiga e que a relavra retira a chave. A rodada automática cobre a competência atual e a anterior. Fora delas, a atualização depende de relavra explícita. Prazo efetivo em produção [nao verificado]. `app/folha/retrato_folha.py:1046`, `app/folha/retrato_folha.py:1136`, `app/folha/portas_retencao.py:274`, `app/folha/tests/test_bo_deise_destrava.py:435`, `app/folha/retrato_folha.py:1417`, `app/config/crons.py:1769`
5. **Consistência por data.** Na linha mista testada, folga, resposta e validação ficam nas respectivas datas, com um estado por data e resumo sem duplicatas. O contador geral conserva o universo. A igualdade entre instrução, estado e botão cai nos dois bloqueios. `app/folha/tests/test_bo_deise_destrava.py:276`, `app/folha/tests/test_bo_deise_destrava.py:355`, `app/folha/management/commands/sondar_botoes_do_retrato.py:72`
6. **Permissão e dados.** O link novo da gaveta exige `ver_escalas` e `editar_escalas`. O DP sem edição recebe encaminhamento. O hub já oferece um caminho de leitura para quem tem acesso ao hub e `ver_escalas`, e os POSTs exigem edição. A chave acrescenta classificação, data e endereço com empresa, mês e ano, sem nome, CPF ou ID de chamado. `app/colaboradores/views.py:991`, `app/folha/retrato_folha.py:1064`, `app/templates/core/config/hub.html:49`, `app/escala/views_plano_folgas.py:35`, `app/escala/views_plano_folgas.py:133`, `app/folha/portas_retencao.py:298`, `app/chamados/services/tarefa_do_dia.py:1097`
7. **Custo por rodada.** Some, por empresa e competência, **0** sem candidatas. Com candidatas, **2–3** para células e vínculos, **+1** de folgas quando há vínculos carregados e **+1–2** de entrega se o juiz encontra folga indefinida. São até **6** por empresa e competência, nenhuma consulta nova por pessoa, e nenhuma para o novo leitor da tranca. Total observado na frota [nao verificado]. `app/escala/services/cadastro_realidade.py:197`, `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:149`, `app/folha/export.py:697`, `app/folha/models.py:203`, `app/chamados/services/tarefa_do_dia.py:708`

### 8–9. Provas e fila

- **REDs.** Os 12 blobs da cópia batem com o diff fornecido. A identidade do commit [nao verificado]. Rodei em memória os 16 testes do BO e 31 casos de OS6 e do selo L-129, com `unittest.TestCase` no lugar de `django.test.SimpleTestCase` no selo. O `x_9` registra 3.085 testes verdes e mutantes específicos para as duas trancas, exportada na lavra, resumo, duplicata, vínculo, mês, LIMBO, lote e dublê. O mutante amplo mistura falhas e erros, portanto o motivo exato de cada RED individual [nao verificado]. Django e col476 integral nesta cópia [nao verificado]. `x_1_diff.txt:1`, `x_9_red.txt:1`, `x_9_red.txt:40`, `x_9_red.txt:60`, `app/folha/tests/test_bo_deise_destrava.py:81`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:77`
- **Casos que faltam.** Cobrar o resumo junto com o botão após trancar, a tranca mascarada por isenção, a entrega posterior à foto e `RESPONDER` junto com folga no mesmo dia. Falta também ligar o retentor à carga real num corte de mês e provar a borda superior do mês civil com a única folga após o fim da janela. Hoje o teste do `ValueError` chama o método isolado e o teste de mês parcial cobre o dia 1. `app/folha/tests/test_bo_deise_destrava.py:313`, `app/folha/tests/test_bo_deise_destrava.py:345`, `app/folha/tests/test_bo_deise_destrava.py:396`, `app/folha/tests/test_raiz_disputa_col476.py:128`
- **Fila 2, da base.** `classificar_export` ainda usa um relógio próprio no caminho sem borda, e os carregadores já repetiam a composição de células, geradoras e vínculos. A obra reutiliza o juiz cadastral e conserva o significado de `fio` e `dono`. Os bloqueios novos estão na leitura da orientação e na coerência da UI. `app/folha/fora_da_folha.py:141`, `app/folha/export.py:1394`, `app/escala/services/cadastro_realidade.py:186`, `app/escala/alimentacao.py:365`, `app/folha/retrato_folha.py:1286`

## 17/12 17:53 · sessao a4a2176d28ff · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: impedir a dupla apuração e separar falha de carga de falha do motor | onde: app/ponto/services/fechamento.py:297

## BLOQUEIO

1. **O vínculo que aparece só no pad saiu da lista julgada. A dupla apuração apontada no mesmo item do x_4 continua.** Refeito o caso do laudo, o inativo sem `data_fim`, citado só pela célula de `ini−1`, fica fora da consulta ordinária e do `mais=`. Com uma célula sem geradora dentro da janela e nenhum outro candidato, o par de 08h–10h fica sem apuração. O x_9 registra falha do teste ao restaurar as geradoras do pad. `app/escala/alimentacao.py:150`, `app/ponto/services/esmeril_espelho.py:123`, `app/ponto/services/esmeril_espelho.py:190`, `app/ponto/tests/test_esmeril_regua_por_dia.py:214`, `x_9_red.txt:2`

   O outro contraexemplo ainda passa. Considere dois vínculos 6x1 de mesma régua, com inícios distintos, ambos cobrindo a janela, dois dias de trabalho com a mesma HE e células sem geradora. `_dono_do_dia` fica vazio. Cada fatia recebe os dois pares, a composição concatena quatro períodos e A6 conta quatro ocorrências em dois dias. Na main, o Esmeril rodava um motor para o vínculo escolhido no fim e ficava abaixo do limiar. O defeito já estava no apurador da folha e a volta o trouxe para o diagnóstico do Esmeril. A lavra pode publicar esse A6 indevido. Ocorrência na frota [nao verificado]. `app/escala/models.py:1143`, `app/escala/models.py:1831`, `app/ponto/services/fechamento.py:237`, `app/ponto/services/fechamento.py:297`, `app/ponto/services/fechamento.py:330`, `app/ponto/services/fechamento.py:394`, `app/ponto/services/fechamento.py:423`, `app/ponto/services/esmeril_espelho.py:87`, `app/ponto/services/esmeril_espelho.py:351`, anexo `x_1_diff.patch`

2. **Feriados e ausências propagam erro. A carga interna da borda ainda pode apagar A1/A6 da janela inteira.** Refeito o caso do x_4, uma falha nas cargas iniciais sai da função. Uma falha em `calcular_mes` preserva A5 no teste e emite um `WARNING` por chamada, com ID, período e classe da exceção. O `try` também cobre a consulta de `escalas_do_dia` na borda, a preparação das atas e a composição. Contraexemplo pelo fluxo: a primeira fatia já tem três ocorrências de A1, e a consulta do dono de `fim+1` falha ao preparar a segunda. `apurar_por_fatia` sai sem devolver o composto, o Esmeril avisa e publica a janela sem A1. A consulta de borda por essa porta é nova no Esmeril em relação à main. O aviso da c5 tornou a perda visível no logger. Ocorrência em produção [nao verificado]. `app/ponto/services/esmeril_espelho.py:194`, `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/services/fechamento.py:269`, `app/ponto/services/fechamento.py:358`, `app/ponto/services/fechamento.py:404`, `app/ponto/services/fechamento.py:423`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`, anexo `x_1_diff.patch`

**O bloqueio das folgas foi curado.** Na janela de 03 a 07/12, com 03, 05 e 07 sem célula, a busca sob demanda acha 30/11 como a folga mais próxima. As distâncias de 3, 5 e 7 dias classificam os três como trabalho. O mapa mensal da c3 começava em 01/12, achava 29/12 e classificava os três como folga, levando os períodos para `periodos_ft`, fora de A1/A6. O teste compara as duas classificações pelo método real do vínculo e o x_9 registra que restaurar o mapa derruba o caso. `app/escala/alimentacao.py:93`, `app/escala/models.py:1490`, `app/ponto/motor_calculo_v2.py:2776`, `app/ponto/services/esmeril_espelho.py:219`, `app/ponto/tests/test_esmeril_regua_por_dia.py:225`, `x_9_red.txt:9`

## Carga do Esmeril e da folha

| Campo | Comparação para o mesmo `ini…fim` |
|---|---|
| Vínculos candidatos | Mesmo carregador, mesma ordem por início e mesmo `mais=` das geradoras da janela individual. A sobreposição do bloqueio está na distribuição de dias pelas fatias. `app/ponto/services/esmeril_espelho.py:190`, `app/ponto/services/fechamento.py:865`, `app/ponto/services/fechamento.py:297` |
| Células | Esmeril carrega uma pessoa em `ini−2…fim+1` e recorta a entrada das fatias. A folha fornece o envelope da frota. Os mapas de DNA e atas entregues ao motor têm alcances diferentes e podem mudar o pareamento. Uma divergência resultante em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:121`, `app/ponto/turnos.py:1861`, `app/ponto/services/fechamento.py:814`, `app/ponto/services/fechamento.py:961`, `app/ponto/services/fechamento.py:399`, `app/ponto/motor_calculo_v2.py:970` |
| Bordas da geometria | **O vínculo novo fica só na geometria.** `carregar_dono` consulta candidatos locais em `ini−1` e `fim+1` e guarda o dono em `donos_dos_turnos`. O laço de fatias continua percorrendo `escalas`. A folha pode buscar a célula da borda que faltou no envelope. O Esmeril já fornece o mapa do pad. O vínculo pode mudar a atribuição de um par na virada. `app/ponto/services/fechamento.py:262`, `app/ponto/services/fechamento.py:266`, `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:358` |
| Feriados | Mesmo juiz pelo município do posto do vínculo do dia. O Esmeril carrega linhas para `ini−1…fim+1` por pessoa. A folha reaproveita as linhas do envelope ampliado e pode resolver as pontas sem célula. A dobra pode mudar A6 quando muda o feriado atribuído à jornada. Divergência entre as duas cargas em uma jornada concreta [nao verificado]. `app/ponto/services/esmeril_espelho.py:197`, `app/ponto/services/fechamento.py:804`, `app/ponto/services/fechamento.py:859`, `app/core/feriados.py:150`, `app/ponto/motor_calculo_v2.py:2002` |
| Ausências | Mesma cobertura `para='folha'` para o abono integral que zera atraso e antecipada. A folha também fornece justificativas e previstos com supressões. Justificativas entram no DSR. Os previstos podem interferir no fallback de folga semanal. Mudança em A1/A6 por esse fallback [nao verificado]. `app/ponto/turnos.py:2827`, `app/ponto/services/fechamento.py:894`, `app/ponto/services/fechamento.py:940`, `app/ponto/motor_calculo_v2.py:1070`, `app/ponto/motor_calculo_v2.py:1187`, `app/ponto/motor_calculo_v2.py:2731`, `app/ponto/motor_calculo_v2.py:2874` |
| Folgas | Ambos consultam sob demanda. A folha também percorre os dias da fatia para montar os previstos. O contraexemplo de dezembro tem a mesma classificação pelos dois caminhos. `app/ponto/services/esmeril_espelho.py:200`, `app/ponto/services/fechamento.py:940`, `app/ponto/motor_calculo_v2.py:907`, `app/ponto/tests/test_esmeril_regua_por_dia.py:237` |
| Batidas | Ambos excluem retratadas, carregam um dia civil de cada lado e aplicam o mesmo recorte por fatia. O Esmeril inclui as frações após `23:59:59` no último dia do pad. Efeito dessa fração em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:193`, `app/ponto/janelas.py:12`, `app/ponto/turnos.py:3014`, `app/ponto/services/fechamento.py:394` |

## Custo e regressões

**SQL de `FolgaDia` por pessoa na lavra.** Na c3, o mapa custava **1 consulta** quando alcançava a carga do motor e **0** nas saídas anteriores. Na c5, cada chamada ao juiz custa **0** com célula, **1** sem foto no mês, **2** com foto quando a decisão termina na data exata ou no ciclo, e **4** quando precisa buscar as folgas anterior e posterior. No caso de dezembro são **12 consultas só para classificar os três pares**. Previsto, intervalo e banco de horas comercial podem fazer outras chamadas. A main já consultava sob demanda. Total por pessoa e multiplicação efetiva na frota [nao verificado]. `app/escala/alimentacao.py:83`, `app/escala/models.py:1226`, `app/escala/models.py:1425`, `app/escala/models.py:1448`, `app/escala/models.py:1495`, `app/ponto/motor_calculo_v2.py:1425`, `app/ponto/motor_calculo_v2.py:1499`, `app/ponto/motor_calculo_v2.py:3743`, `app/ponto/services/esmeril_espelho.py:259`, anexos `x_1_diff.patch` e `x_4_laudo_c3.md`

- **A5, A9 e `so_escala`.** A5 e a medida de órfãs continuam lendo a ata das células da janela. A9 usa `ausencia_id` e pelo menos duas batidas nos mesmos turnos. `so_escala` conserva a consulta direta e sai antes das cargas de A1/A6. O teste da falha no motor confirma A5. Execução específica de A9 e `so_escala` na c5 [nao verificado]. `app/escala/models.py:1975`, `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:155`, `app/ponto/services/esmeril_espelho.py:165`, `app/ponto/tests/test_esmeril_regua_por_dia.py:269`
- **Encerrado, LIMBO e intermitente.** O encerrado dentro da janela pode gerar A1/A6 na sua vigência. O encerrado antes dela tem a fatia pulada. A frota exige vínculo vigente hoje. A11 continua consultando LIMBO no fim antes da saída sem células. A fatia intermitente usa `MotorIntermitente`, com teste que cobra a classe, os três pares e ausência de períodos de folga trabalhada. Nenhuma regressão específica da mudança de aviso apareceu nesses caminhos. `app/ponto/services/fechamento.py:278`, `app/ponto/services/fechamento.py:314`, `app/colaboradores/queries.py:62`, `app/ponto/services/esmeril_espelho.py:116`, `app/ponto/motor_calculo_v2.py:3951`, `app/ponto/tests/test_esmeril_regua_por_dia.py:296`, anexo `x_3_entrega.md`

## Testes e mutantes [nao verificado]

| Caso | O que o teste cobra | [nao verificado]
|---|---|
| Tipos distintos, mesma régua com fases distintas e CCT no corte | Tipos e períodos corretos mesmo quando A6 coincide com a main, A1 agregada entre fases e data inicial de cada fatia. A troca de CCT é simulada. `app/ponto/tests/test_esmeril_regua_por_dia.py:80`, `app/ponto/tests/test_esmeril_regua_por_dia.py:160`, `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `app/ponto/tests/test_esmeril_regua_por_dia.py:184` |
| Virada na pausa e buraco de vínculo | Um período de 660 min no vínculo antigo e zero períodos para o par no buraco. Conferir só A1/A6 vazios deixaria passar os dois defeitos. `app/ponto/tests/test_esmeril_regua_por_dia.py:195`, `app/ponto/tests/test_esmeril_regua_por_dia.py:205` |
| Geradora só no pad e folga fora do pad | O x_9 registra falha nos dois testes ao restaurar as cargas antigas. O primeiro cobra ausência de período. O segundo cobra classificação igual à consulta direta. `app/ponto/tests/test_esmeril_regua_por_dia.py:214`, `app/ponto/tests/test_esmeril_regua_por_dia.py:225`, `x_9_red.txt:2`, `x_9_red.txt:9` |
| Erros de carga e aviso | Sem aviso caem o `assertLogs` e o selo do `except: pass`. Com nome no aviso, o teste cobra a ausência do nome. Ao mover as cargas para dentro do `try`, o x_9 registra duas falhas, coerentes com os dois `assertRaises`. O trecho fornecido omite os tracebacks das asserções. `app/ponto/tests/test_esmeril_regua_por_dia.py:265`, `app/ponto/tests/test_esmeril_regua_por_dia.py:277`, `app/ponto/tests/test_esmeril_regua_por_dia.py:281`, `app/ponto/tests/test_contract_no_except_pass.py:73`, `x_9_red.txt:4`, `x_9_red.txt:11` |
| Vínculo único e intermitente | Vínculo único é controle de A6 e dos 480 min. No intermitente, rodar o tipo final em todos os dias quebra o contrato de classe e de períodos. `app/ponto/tests/test_esmeril_regua_por_dia.py:285`, `app/ponto/tests/test_esmeril_regua_por_dia.py:296`, anexo `x_4_laudo_c3.md` |

## FILA

1. **Data e recorrência.** A1/A6 publicam a data civil da entrada. A6 conta períodos com repetição da data, regra herdada da main. A duplicação do mesmo par por duas fatias é o bloqueio acima. `app/ponto/services/esmeril_espelho.py:83`, `app/ponto/services/fechamento.py:434`, `app/docs/LEIS.md:119`, anexo `x_1_diff.patch`
2. **Último segundo.** A diferença de microssegundos no fim do pad já existia. Efeito em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:196`, `app/ponto/janelas.py:18`, anexo `x_1_diff.patch`
3. **Janela sem células.** O Esmeril mantém a saída anterior às cargas do motor quando a janela inteira está sem célula. A folha chama o apurador com os candidatos e as batidas que carregou. `app/ponto/services/esmeril_espelho.py:125`, `app/ponto/services/fechamento.py:965`, anexo `x_1_diff.patch`
4. **Custo da lavra.** O total de SQL por pessoa e o tempo na frota continuam [nao verificado]. O x_9 dá tempo de suítes com 69 testes na candidata e 65 nos mutantes. `app/ponto/services/esmeril_espelho.py:265`, `x_9_red.txt:1`
5. **Cobertura dos dublês.** Faltou desligar `carregar_bordas_da_geometria` num caso positivo em que um vínculo exclusivo de `ini−1` ou `fim+1` é necessário para acertar o par. O teste negativo atual sai antes de chamar o apurador. Faltou também retirar o feriado municipal mantendo as fatias. A fixture fornece feriados vazios, simula CCT e substitui `turnos_do_colab`, então pode esconder defeitos de praça, cadastro CCT e integração com A9. Para os bloqueios, faltam casos de duas vigências sem dono e de falha na carga da borda depois de uma fatia válida. `app/ponto/tests/test_esmeril_regua_por_dia.py:80`, `app/ponto/tests/test_esmeril_regua_por_dia.py:95`, `app/ponto/tests/test_esmeril_regua_por_dia.py:195`, `app/ponto/tests/test_esmeril_regua_por_dia.py:214`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`

Execução independente dos testes, identidade Git do hash e alcance em produção [nao verificado]. [nao verificado]

## 17/12 17:51 · sessao 2cfac035db7a · EC141-PA9-PA10-1112-1250 · verificador · origem=Code

RESUMO: verde | proximo: colher cad1 e aguardar o pouso da INTERVALO para o cálculo | onde: app/docs/BACKLOG.md:2009

O aval fecha PA9 e PA10 sem contrariar a regra viva. O laudo de 08:15 segurava somente o pouso que ativasse a liquidação e a exportação correspondentes. A resposta está registrada em `app/docs/PROMPTS.md:3751`, `app/docs/RELATO.md:2114` e `app/docs/BACKLOG.md:2010`. `x_aval.txt:1` · `x_motor_0815.md:24–25`

**Conferência**

- **PA9.** O fechamento soma e arredonda as horas, e `montar_linha_10` serializa a quantidade de HE em centésimos de hora. O divisor local está arquivado e sem leitor. Isso é compatível com o aval, que deixa a valoração no Domínio e manda o DP trocar **Horas mês para 210**, com vigência em **16/12/2026**, antes de calcular dezembro. O aval aceita o pagamento a maior se o Domínio usar 210 para a HE de 1–15/12. A publicação do procedimento, a proporcionalização efetiva, a troca pelo DP e o valor pago estão [nao verificado]. `x_aval.txt:1` · `app/ponto/services/fechamento.py:431–433` · `app/ponto/services/fechamento.py:1188–1193` · `app/folha/export.py:34–45` · `app/folha/export.py:843–850` · `app/core/views_config.py:458–466` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:40–44`
- **PA10.** A L-026 existe na linha **77**. Os cinco métodos citados nela existem. `corte_da_empresa` lê `Empresa.dia_inicio_competencia`, e as janelas usam esse corte. Com corte 21, a comp 12 vai de **21/11 a 20/12**, e a seguinte é **01/2027**. A emissão única com origem dezembro vem do aval. A L-085 mantém inteiro na comp 12 o plantão iniciado em 20/12, mesmo com saída em 21/12. A vedação ao TXT de reposição consta do próprio aval e é compatível com o corte ESPELHO-ONLINE de **03/12**. A atribuição específica a **27/11** fica [nao verificado]. `x_aval.txt:1` · `app/docs/LEIS.md:77` · `app/docs/LEIS.md:119` · `app/ponto/janelas.py:22–84` · `app/docs/CORTES.md:382` · `app/docs/CORTES.md:678`
- **Guarda e escopo.** A guarda da cópia inclui **09/2026**, e sua proteção por empresa usa o K6, `competencia_entregue`. A permissão geral da L-113 fora da guarda convive com a proibição específica da EC141 de tocar **qualquer competência exportada**. O `!` anterior autoriza o motor no escopo do dossiê v3. `x_aval.txt:1` · `app/ponto/services/fechamento.py:39–45` · `app/ponto/services/fechamento.py:1867–1879` · `app/folha/export.py:668–706` · `app/docs/LEIS.md:160–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–39` · `app/docs/PROMPTS.md:3651` · `app/docs/PROMPTS.md:3733` · `CLAUDE.md:189–192`

**Para a construção**

- **Exige:** carga por vigência com leitor, HE em horas no TXT e preservação dos minutos por fase e origem até a fronteira da folha. Na PA10, lançar o saldo conhecido após o dia 20 **uma vez em 01/2027**, com origem dezembro, e provar emissão única em reprocessamento pela bateria de cálculo. O formato operacional da marca de origem está [nao verificado]. `x_aval.txt:1` · `x_motor_0815.md:24–25` · `app/docs/LEIS.md:64` · `app/docs/LEIS.md:138` · `.claude/skills/validacao-do-calculo/SKILL.md:11–16`
- **Proíbe:** pôr divisor ou valor em reais no motor ou no TXT, emitir TXT de reposição, duplicar o saldo, cravar a data no motor, criar lei e mexer na guardada 09/2026 ou em qualquer competência exportada. `x_aval.txt:1` · `app/docs/PROMPTS.md:3651` · `app/docs/PROMPTS.md:3733` · `app/docs/PROMPTS.md:3751`

**Fila e linhas atuais.** A PAR saiu da trava. A Ordem Viva está no `app/docs/BACKLOG.md:2009`, e a linha da obra está em `app/docs/BACKLOG.md:2010`. O retrato fornecido registra o despacho de **cad1** para cadastro e leitor em `regua_para`, com pouso junto do cálculo após a INTERVALO. O estado efetivo do construtor e do pouso está [nao verificado]. Na cópia, os registros do laudo e da resposta estão em `app/docs/RELATO.md:2018` e `app/docs/RELATO.md:2114`. `app/docs/CORTES.md:691–692` · `x_registros.txt` (trecho `app/docs/RELATO.md:9347` e `app/docs/RELATO.md:9352`)

Usei o literal fornecido em `x_aval.txt:1`. O literal sob `logs/` e a identidade Git da cópia estão [nao verificado].

## 17/12 17:46 · sessao b277fa363a1e · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: achado | proximo: recortar A sobre a main pós-E e provar guarda, trava da fila e volta | onde: app/chamados/reconciliador.py:2074

A parte A cabe sobre a main com o outbox, o escritor mensal e diário e o juiz de entrega que já existem. O transplante literal da c95 deixa duas brechas. O pedido `relavra` recalcula a competência pela data e só o ramo de cadastro consulta `competencia_entregue` antes de chamar o escritor. Fora das chaves de `GUARDA_COMPETENCIA`, o escritor pode gravar e pautar o DP depois. Além disso, um pedido mensal sem célula pode suprimir a emissão de prazo porque o vigia agrupa pelo par colaborador/data. `app/chamados/reconciliador.py:2068` `app/ponto/services/fechamento.py:1135` `app/ponto/services/fechamento.py:1216` `app/ponto/services/vigia_de_hora.py:108`

Usei a c95 fornecida e a cópia de `763d2aefc` indicada como main no molde. As linhas do **CENSO FECHADO** são dessa main. O blob anterior de `celula.py` em x_4 difere do arquivo da main, que já tem `_rabo_no_commit` e `_trocar_plantao`. O HEAD pós-E, os diffs das cópias nomeadas em x_3, o catálogo dos tenants e os resultados de testes desta leitura ficam [nao verificado]. `app/ponto/portas/celula.py:778` `app/ponto/portas/celula.py:833` na main.

## 1. Corte de x_4 por função

| Arquivo | Entra em A | Sai de A |
|---|---|---|
| `app/chamados/models.py` | `PerguntaDisputa.acordar_celulas` carrega os campos da identidade pelos dois caminhos, FK e colaborador/data, se o evento desse emissor for envelopado. Preserva a invalidação do cache CSF. `app/chamados/models.py:3903` | O retorno antecipado é dispensável para o contrato de entrega. `app/chamados/models.py:3911` |
| `app/chamados/reconciliador.py` | `_UnidadeCelula`, `unidade_da_lavra`, `_origens_da_celula`, `_publicacoes_da_foto`, `_origens_admitidas`, `_erro_da_origem_esgotada`, `_efeito_da_lavra`, `eventos_pendentes`, `consumir_eventos_celula`, `_consumir_unidade_celula`, `_vinculo_da_lavra`, `_pedido_financeiro` e o ramo de relavra e legado de `_consumir_recalculo_da_regen`. Nos chamadores, fica o vínculo entre a foto admitida, o efeito e a falha que impede a baixa. Isso alcança as duas retratações por absolvição, as cobranças do lote, as órfãs, a premissa morta e o lastro. `app/chamados/reconciliador.py:53` `app/chamados/reconciliador.py:776` `app/chamados/reconciliador.py:1252` `app/chamados/reconciliador.py:1422` `app/chamados/reconciliador.py:1588` `app/chamados/reconciliador.py:1676` `app/chamados/reconciliador.py:1947` `app/chamados/reconciliador.py:2025` `app/chamados/reconciliador.py:2145` `app/chamados/reconciliador.py:2187` `app/chamados/reconciliador.py:2266` | Cadastro e sua recuperação de recusados são B. Estoque, selos e `falhas_estoque` são D. `pedidos_ids`, `decisoes`, `_registrar_destino` e a coleta de guardas para a sonda são instrumentação de E. Em `retratar_premissa_morta_colab`, `chamados_ids` só entra se sustentar a chamada do signal **dentro da unidade de A**. `app/chamados/reconciliador.py:1668` `app/chamados/reconciliador.py:1713` `app/chamados/reconciliador.py:1984` `app/chamados/reconciliador.py:2000` `app/chamados/reconciliador.py:2016` `app/chamados/signals.py:406` |
| `app/chamados/veredito_lavrado.py` | Em `perguntas_da_relavra_do_destino` e `lavrar`, carregar e registrar falhas de consulta, juiz e escrita de S2 na unidade antes da baixa. O chamador já tem um `engolir`, então só relançar dentro de `lavrar` deixa uma lacuna. `app/chamados/veredito_lavrado.py:254` `app/chamados/veredito_lavrado.py:273` `app/chamados/models.py:326` | O modo estrito explícito já pertence ao contrato usado pelo backfill. O backfill e sua operação são D. `app/chamados/management/commands/backfill_fio_morto_e4b.py:459` |
| `app/escala/models.py` e migration | `EventoCelula.celula_id` anulável e `0046` sobre `0045`. O envelope e os dois carimbos reaproveitam as colunas existentes. `app/escala/models.py:1987` `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8` `app/escala/migrations/0046_eventocelula_sem_celula.py:5` | O comentário do modelo precisa descrever o envelope realmente aceito. Na c95, cadastro traz empresa e competência, enquanto a relavra grava a competência e o consumidor a recalcula pela data. `app/escala/models.py:2007` `app/ponto/portas/celula.py:1250` `app/chamados/reconciliador.py:2068` |
| `app/ponto/portas/celula.py` | `identidade_da_conexao`, `identidade_da_lavra`, `emitir_evento_celula`, `_autoria_do_pedido_recalculo`, `_entregar_relavra`, `salvar_e_emitir` e a marca de publicação em `_emitir_eventos_das_folgas_reescritas`. De `invalidar_mensal_da_frota`, `frota_mensal_do` e `_o_chao_do_dia_mudou`, ficam a coleta dos dias e o vínculo com a origem dentro do ato admitido. De `regenerar_celulas_vinculo` e `editar_dia`, ficam as chamadas necessárias para publicar pelas portas existentes. `_emitir_pedido_recalculo` conserva o contrato da regeneração já presente na main. `app/ponto/portas/celula.py:123` `app/ponto/portas/celula.py:135` `app/ponto/portas/celula.py:444` `app/ponto/portas/celula.py:537` `app/ponto/portas/celula.py:837` `app/ponto/portas/celula.py:1162` `app/ponto/portas/celula.py:1199` `app/ponto/portas/celula.py:1219` `app/ponto/portas/celula.py:1325` | `no_outbox`/`fato_novo`, `alvos_dos_pedidos_recalculo` e `emitir_pedidos_recalculo` para cadastro são B. Parâmetros de evidência e selos do emissor são D. `_decidir_regeneracao`, `prever_regeneracao_vinculo` e as funções de faixa extraídas para compartilhar com a previsão pertencem ao recorte B/E, assim como a reescrita da seleção de grade. `app/ponto/portas/celula.py:152` `app/ponto/portas/celula.py:173` `app/ponto/portas/celula.py:189` `app/ponto/portas/celula.py:1264` `app/ponto/portas/celula.py:1289` `app/ponto/tests/folha_c20_custo_e_diff.py:280` |
| `app/ponto/services/fechamento.py` | Reusar `competencia_do_fato` e `recalcular_fechamento_mes`. Em `_colaborador_do_evento_travado`, conservar Empresa → Colaborador e desfazer o savepoint da empresa antiga se o vínculo mudou. Preservar o `atomic` mensal/diário e a trilha de `pedido_regen`. A ampliação do `FOR UPDATE` do mensal para a lavra comum é separável do retry, que exige a trava **da fila**. Se ficar por serialização com outro escritor, portar somente a trava, separada da política de carimbos. `app/ponto/services/fechamento.py:1216` `app/ponto/services/fechamento.py:1441` `app/ponto/services/fechamento.py:1609` `app/ponto/services/fechamento.py:2636` | **B:** `_janelas_do_cadastro_da_empresa`, `recalcular_por_cadastro_da_empresa`, `recalcular_por_feriado`, `_alvos_por_feriado` e as extensões de `recalcular_por_evento` para fatos novos. **C:** `estado_da_foto_de_prontidao`, `projecao_lavrada`, a comparação e preservação de carimbos em `persistir_mensal`, aprovação/reabertura e alterações gerais de invalidadores e restauração. **D:** `conferir_estoque`, foto/selos, diário preparado, reconstrução e a restauração correspondente. Mudanças em `lavrar_efeito_mensal_no_ato` e `recalcular_na_revisao` também saem: têm contratos próprios de E4B e revisão de batida. A troca de consulta em `empresas_exportadas_no_escopo` é dispensável para A, que pode chamar K6 diretamente. `app/ponto/services/fechamento.py:630` `app/ponto/services/fechamento.py:1418` `app/ponto/services/fechamento.py:1638` `app/ponto/services/fechamento.py:1719` `app/ponto/services/fechamento.py:1925` `app/ponto/services/fechamento.py:2077` `app/ponto/services/fechamento.py:2272` `app/ponto/services/fechamento.py:2387` `app/ponto/services/fechamento.py:2523` `app/ponto/services/fechamento.py:2621` `app/ponto/services/fechamento.py:2661` |
| `app/ponto/services/lastro.py` | `fechar_pelo_marco_colab` recebe o efeito da foto que o consumidor admitiu, mantendo o juiz e o par fecho/nota. `com_lastro_sem_evento` só aceita evento com célula como cobertura. `app/ponto/services/lastro.py:442` `app/ponto/services/lastro.py:511` | Mudanças na interpretação de dispensa, isenção ou batida pertencem ao contrato dos leitores de lastro, fora desta entrega. `app/docs/RELATO.md:8510` |

**O mínimo para A ficar inteira.** Portar uma entrada real de publicação da célula, a unidade de admissão, a emissão transacional do pedido e da trilha, e o consumidor de dois formatos. A entrada precisa fechar a cadeia `salvar_e_emitir` → publicação → efeito admitido → pedido → escritor existente. Conservar o modo estrito nos signals apenas onde a unidade de A depende da cascata. Completar os três vigias de chamados e o de prazo para que uma linha financeira não encubra uma falta de evento de célula. O caminho fora da unidade mantém o comportamento da main. `app/ponto/portas/celula.py:1219` `app/ponto/portas/celula.py:1325` `app/chamados/signals.py:21` `app/chamados/signals.py:137` `app/chamados/signals.py:223` `app/chamados/signals.py:406` `app/chamados/reconciliador.py:1524` `app/chamados/management/commands/reconciliar_chamados.py:70` `app/ponto/services/lastro.py:511` `app/ponto/services/vigia_de_hora.py:108`

Para desacoplar de **B**, a coleta só entrega a relavra da célula admitida. Para desacoplar de **C**, a falha mantém o pedido pendente e um eventual vencimento de `derivado_em`, se exigido pelo ramo de frota, usa o campo já existente, com K6 sob trava e sem gravar `projecao_lavrada`. Zero linhas invalidadas não vale como prova de lavra ou veto. Para desacoplar de **D**, reaproveitar `pedido_recalculo`, `recalculado_em`, `processado_em`, `tentativas` e `erro`. A volta desta migration é da fila. A restauração de valores de folha por foto é outro ato. `app/ponto/portas/celula.py:147` `app/chamados/reconciliador.py:2103` `app/chamados/reconciliador.py:2137` `app/escala/models.py:2001` `app/ponto/services/fechamento.py:1719`

## 2. Migration e procedimento de volta

**Escala `0046` está livre na cópia da main `763d2aefc`.** A última migration de Escala ali é `0045_eventocelula_pedido_recalculo`. Na c95, `0046` altera a nulabilidade e a reversa restaura o `NOT NULL` de `0043`. Disponibilidade no HEAD pós-E e estado dos schemas reais [nao verificado]. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5` `app/escala/migrations/0046_eventocelula_sem_celula.py:8` `app/escala/migrations/0043_eventocelula.py:15`

1. **Por schema, cercar produtores e consumidores durante a volta.** Pausar os produtores do formato A, aguardar transações em voo e deixar apenas o consumidor compatível para drenar. Inventariar por PK todas as linhas `celula_id IS NULL`, separando pendentes, esgotadas e baixadas. Inventariar também pendentes **com célula** cujo JSON é do formato A. O consumidor antigo trata qualquer JSON não nulo como pedido financeiro. `app/chamados/reconciliador.py:1590` na main, `app/chamados/reconciliador.py:1751` na c95.
2. **Drenar com A e conferir o destino por PK.** Exigir lavra ou veto comprovado antes da baixa. Se houver pendente, esgotado sem resolução ou foto superada sem prova, a volta para o consumidor antigo fica bloqueada. Baixar mantém a linha. Trocar só o código permite manter `0046` depois de drenar os formatos incompatíveis. `app/chamados/reconciliador.py:1775` `app/chamados/reconciliador.py:1863` `app/chamados/reconciliador.py:1905`
3. **Para voltar o schema**, parar o último consumidor. Preservar em arquivo de volta ou tabela de arquivo todas as linhas nulas remanescentes, inclusive as já baixadas, com schema, PK, payload, tentativas, erro e carimbos. Conferir a igualdade do conjunto e do conteúdo antes da remoção por PK. Sob o mesmo cerco, afirmar `COUNT(*) WHERE celula_id IS NULL = 0`, migrar `escala` para `0045` em cada schema e conferir `NOT NULL` e a preservação das demais linhas. `celula_id` fictício faria um pedido financeiro parecer fato de célula. `app/escala/migrations/0043_eventocelula.py:15` `app/escala/migrations/0046_eventocelula_sem_celula.py:8` `app/chamados/reconciliador.py:1947`
4. **Teste de ida e volta em PostgreSQL.** Semear um legado com célula, um nulo pendente, um nulo baixado e um nulo esgotado. A pendência/esgotamento trava o procedimento. Com só o nulo baixado ainda presente, a reversa direta deve falhar. Depois de drenar um caso sanável e arquivar/remover todas as linhas nulas, `0046 → 0045` deve passar com o legado íntegro. Na ida seguinte, conferir que eventual restauração do arquivo preserva as baixas e que só pendentes voltam a ser elegíveis. Execução [nao verificado]. `app/escala/migrations/0046_eventocelula_sem_celula.py:8` `app/chamados/reconciliador.py:1596` `app/chamados/reconciliador.py:1775`

## 3. O RED que derruba só a retirada da trava da fila

`TransactionTestCase` em PostgreSQL, com duas conexões e a trava real de `PerguntaDisputa.trava_na_ordem`. O caso atual põe dois consumidores na disputa pelo mesmo colaborador e mede uma execução do efeito. A trava do colaborador pode produzir essa mesma contagem com o mutante. `app/ponto/tests/test_folha_online_defasagem_c66.py:36` `app/ponto/tests/test_folha_online_defasagem_c66.py:62` `app/chamados/reconciliador.py:1816`

1. Criar um evento de célula válido e comitar a fixture. A conexão **T1** entra por `consumir_eventos_celula` e para, por barreira, na entrada de `_processar_eventos_do_colaborador`. Nesse ponto a seleção da fila já foi avaliada e a baixa ainda não aconteceu. O gancho só sincroniza e chama o corpo real ao liberar. `app/chamados/reconciliador.py:1819` `app/chamados/reconciliador.py:1823` `app/chamados/reconciliador.py:1889`
2. A conexão **T2**, sem pedir a trava de Colaborador, tenta `EventoCelula.objects.select_for_update(nowait=True).get(pk=pk_alvo)` em `atomic` próprio. Exigir SQLSTATE `55P03`. Em outra transação de T2, uma linha de fila controle, fora do lote, deve ser travável. Sempre soltar a barreira e aguardar T1, inclusive se a asserção falhar. Depois do commit, a linha alvo deve ser travável e ter uma única baixa. `app/chamados/reconciliador.py:1594` `app/chamados/reconciliador.py:1823` `app/chamados/reconciliador.py:1905`
3. O mutante remove só `eventos.select_for_update()` de `eventos_pendentes(travar=True)`. Com ele, T2 obtém a linha alvo e a asserção de `55P03` cai, embora T1 continue com Colaborador travado. Manter o teste de dois consumidores para a asserção distinta de um único pedido e uma única trilha. Morte do mutante [nao verificado]. `app/chamados/reconciliador.py:1594` `app/chamados/reconciliador.py:1816` `app/ponto/tests/test_folha_online_defasagem_c66.py:66`

## 4. Cópias em voo e ordem de pouso [nao verificado]

x_3 dá a interseção por arquivo. A tabela indica o ponto de composição que a árvore sustenta para cada família de cópias. A função efetivamente alterada por **cada cópia nomeada** e o estado atual de cada pouso ficam [nao verificado]. [nao verificado]

| Cópias de x_3 | Cruzamento a conferir e ordem de regra |
|---|---|
| Folha `105309`, `113905`, `131133` e c93 `1110` | Mesma área de contrato em `salvar_e_emitir`, `consumir_eventos_celula`, `_consumir_recalculo_da_regen`, S2 e `fechar_pelo_marco_colab`. Usar uma única A sobre E, com o restante da obra em fatias. Somar versões do consumidor arrisca duas entregas para a mesma publicação. `app/ponto/portas/celula.py:1325` `app/chamados/reconciliador.py:1676` `app/chamados/reconciliador.py:2025` `app/chamados/veredito_lavrado.py:273` `app/ponto/services/lastro.py:442` |
| O317 `144755`, `154413`, `172149` | Ponto de composição em regeneração da célula e `recalcular_fechamento_mes`, incluindo a fronteira com `lavrar_efeito_mensal_no_ato` e a porta explícita de exportada. A aplica seu veto K6 sem herdar autorização de passivo. A precedência de O317 B1 é sobre o apply de D, conforme o dado fornecido. `app/ponto/portas/celula.py:238` `app/ponto/portas/regen_exportada.py:186` `app/ponto/services/fechamento.py:2621` `app/docs/BACKLOG.md:176` |
| PAR `105523`, `112544`, `114743` | `recalcular_fechamento_mes` é o encontro comprovável entre o escritor chamado por A e o cálculo em evolução. Em `celula.py`, conferir `salvar_e_emitir` e as entradas de edição/regeneração se o diff da PAR passar por elas. Quando a PAR mudar o contrato do escritor, consolidar essa versão antes de certificar A e repetir a prova de exportada. `app/docs/RELATO.md:8046` `app/docs/RELATO.md:8104` `app/ponto/portas/celula.py:1325` `app/chamados/reconciliador.py:2099` |
| PREVISTO `082400` e RECALCULO-APAGA-APROVACAO `144729`, `160545` | Conferir `invalidar_previsto`, `invalidar_fechamento` e a persistência de `recalcular_fechamento_mes`. O RELATO de PREVISTO já aparta o veto de aprovar/reabrir. Se uma cura de carimbo pousar antes, A usa o escritor resultante e repete os casos de aprovação simples e reabertura. A função do diff de RECALCULO-APAGA-APROVACAO [nao verificado]. `app/docs/RELATO.md:8485` `app/ponto/services/fechamento.py:1216` `app/ponto/services/fechamento.py:1419` `app/ponto/services/fechamento.py:2077` |
| LASTRO `112019`, `151351` | `fechar_pelo_marco_colab` e `com_lastro_sem_evento` são os pontos de integração de A. A encaixa a admissão em torno do leitor e do fecho vigentes. Se o outro pouso mexer no predicado usado pelo fecho, certificar A depois dele. O RELATO só identifica `dia_do_colab` e `diagnostico_escala` naquela rodada. `app/ponto/services/lastro.py:442` `app/ponto/services/lastro.py:511` `app/docs/RELATO.md:8510` |
| O10-D ensaios `082700`, `084231`, `121918`, `125536` e selo `j17` | Na main, preservar `trocar_plantao`, `_trocar_plantao`, `_rabo_no_commit` e `editar_dia` ao portar a publicação. O relato registra o selo movido para o corpo privado e a posição da consulta de ausência antes de devolver `igual`. Certificar A sobre essas regras de permuta, incluindo repetição e ausência concorrente. `app/ponto/portas/celula.py:650` `app/ponto/portas/celula.py:778` `app/ponto/portas/celula.py:800` `app/ponto/portas/celula.py:833` na main, `app/docs/RELATO.md:5936` `app/docs/RELATO.md:8107`. |
| BO-[nome] `140205`, `144417`, `154306`, O122 `085109`, `105156`, `154444`, Wizard `110151`, `131307`, `135455` | Em `escala/models.py`, A toca `EventoCelula`. Cruzamento de função das outras cópias [nao verificado]. O BACKLOG situa [nome] no destrava/juiz do dono e O122 no uso do tipo pelo vínculo de hoje. O relato do Wizard situa o piso futuro com relógio recebido do chamador. O encontro funcional do Wizard é com **B**, no alcance de futuras. Se os diffs se limitarem a esses contratos, podem pousar em qualquer ordem com A. `app/escala/models.py:1987` `app/docs/BACKLOG.md:1156` `app/docs/BACKLOG.md:1913` `app/docs/RELATO.md:8503` `app/ponto/services/cadastro_futuro.py:37` |

**Ordem proposta:** E → fixar a main com as regras combinadas de publicação, cálculo e fecho → A → B. C tem aceite próprio. D vem depois de A, com O317 B1 antes do apply do passivo. Para uma vizinha que pousar depois de A e alterar essas regras, repetir os REDs de composição antes do pouso dela. A lista de arquivos de x_3, por si, não estabelece precedência entre as vizinhas. `app/ponto/portas/celula.py:1325` `app/chamados/reconciliador.py:1896` `app/ponto/services/fechamento.py:2523` `app/docs/BACKLOG.md:176`

## 5. Brief FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO — parte A

**PAPEL** construir em volta futura. **OBRA** `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO`. **BASE** main pós-E [nao verificado], com censo em `763d2aefc` e c95 `58fbe889e12b89c783bec972454319d12ee5149f` como referência do recorte. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5` `app/chamados/reconciliador.py:1676`

**ARQUIVOS.** Núcleo em `app/escala/models.py`, `app/escala/migrations/0046_eventocelula_sem_celula.py`, `app/ponto/portas/celula.py`, `app/chamados/reconciliador.py`, `app/chamados/veredito_lavrado.py`, `app/chamados/models.py`, `app/chamados/signals.py`, `app/ponto/services/lastro.py` e `app/ponto/services/fechamento.py`. Completar os leitores em `app/chamados/management/commands/reconciliar_chamados.py` e `app/ponto/services/vigia_de_hora.py`. Conservar o comando consumidor e o cron da main. Portar os casos pertinentes de `test_folha_online_defasagem_c27_fila.py` e `tes

[truncado em 20000 de 32752 caracteres]

## 17/12 17:44 · sessao 785521486f87 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a excecao do RED-CERTO e trocar “uma vez por obra” por “uma vez por arvore candidata ao portao final” | onde: .claude/skills/codex-e-agentes/SKILL.md:23

**1. O que diverge no aval**

| Regra viva | Efeito de `x_1` |
|---|---|
| **PRINCIPIO** exige mutante em mão única, concorrência, schema e multi-tenant, e deixa os demais casos a critério. `CLAUDE.md:171–174`, `app/docs/CORTES.md:652–653`, `app/docs/LEIS.md:224` | **Muda de momento.** A exigência do portão continua. A expressão “sem mutante” nas voltas intermediárias conflita com o RED-CERTO. `x_1_aval.txt:1`, `.claude/skills/codex-e-agentes/SKILL.md:22–23` |
| **RED-CERTO do construtor** exige que a sessão confira o motivo certo do RED **e o mutante da regra**. Cada teste novo precisa falhar quando o mutante retira a regra. `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `bin/codex_pergunta.sh:897`, `app/docs/LEIS.md:149` | **Contradiz o literal.** “Roda RED-CERTO […] sem mutante” só fecha se a dispensa atingir a bateria completa e a volta conservar o mutante da regra. `x_1_aval.txt:1`, `.claude/skills/codex-e-agentes/SKILL.md:22–23` |
| **Mão dupla** homologa com RED-CERTO + mutantes + inteira + verificador Codex. `CLAUDE.md:306–307`, `.claude/skills/cura-e-selos/SKILL.md:55–57` | **Continua igual na homologação.** A frase de `x_1` que vincula a bateria à abertura do opus final precisa alcançar também a homologação de mão dupla, cujo verificador final é o Codex. `x_1_aval.txt:1`, `CLAUDE.md:306–307` |
| **MODO-COMUM** exige selo que morde mutante para fechar a obra de estrutura. A L-070 exige caso que morde para selo com mock ou sobre a saída. `.claude/skills/cura-e-selos/SKILL.md:66`, `app/docs/LEIS.md:99` | **Continuam iguais.** Também seguem as exigências nominais de cada fatia. Os cortes F2–F9, por exemplo, exigem mordida já para o RED entrar no brief. `app/docs/CORTES.md:532`, `:588`, `:591`, `:604`, `:624`, `:632`. Os nove mutantes da L-129 aparecem como evidência do selo. `app/docs/LEIS.md:151` |

**2. Âncora única.** O rito escrito de todo recorte mora em **VOLTA DO MEIO**, `CLAUDE.md:146–150`. A skill `suite-e-pistas` documenta a chamada e o escopo da suite. O laço da bateria por recorte aparece no lançador da sessão mostrado no anexo. `.claude/skills/suite-e-pistas/SKILL.md:20–24`, `x_2_recorte_de_hoje.txt:3–13`

Frase proposta, após `CLAUDE.md:149`:

> Nas cadeias novas, inclusive de obras em curso, cada recorte roda o RED-CERTO com o mutante da regra e os testes da fatia, e a bateria completa roda uma vez por arvore candidata ao portao final, depois do verificador sem bloqueio e antes da inteira. [nao verificado]

**3. Pétrea e construtor.** `CLAUDE.md` é pétrea pela tag `p_claudemd`. Hoje o wrapper ainda recusa esse diff ao Codex. O Opus constrói as obras do rito antigo. Para esta fatia nova, o Codex é o construtor previsto **depois do pouso do wrapper**, que é pré-requisito. O diff exige opus final completo e `APROVA-DIFF` antes do merge. `bin/codex_pergunta.sh:285`, `CLAUDE.md:294–305`, `app/docs/BACKLOG.md:2963`

**4. Ordem, sobrevivente e nova árvore.**

- A volta do meio vem antes do verificador e da inteira. O RED-CERTO mantém a mordida nessa volta. No portão de mão única, a ordem proposta para a **bateria completa** é verificador sem bloqueio → mutantes → inteira verde → opus final. A L-126 já põe mutantes antes da inteira, e `cura-e-selos` exige a inteira verde antes do opus. O encadeamento **documentado** de `--encadeia` é diferente, `red → mutantes → inteira → verificador` opcional, com verificador automático só em mão dupla. O executor segue a ordem do plano recebido. `CLAUDE.md:146–149`, `app/docs/LEIS.md:149`, `.claude/skills/cura-e-selos/SKILL.md:38–51`, `bin/acorda.py:4–14`, `:85–105`
- `x_3` exige o resumo do verificador sem bloqueio, mas pode abrir a inteira sem prova dos mutantes. `x_2` pode gravar `rc=0 mutantes_vivos=1`, pois `rc` vem da candidata. **Sobreviveu, volta ao construtor para corrigir o teste ou a cura e verificar de novo**, antes de liberar o portão. `x_3_inteira_de_hoje.txt:4–7`, `x_2_recorte_de_hoje.txt:3–13`, `CLAUDE.md:162–164`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Mudou a árvore após o opus, roda de novo.** A reprovação reabre a verificação, a inteira verde precisa ser da árvore da obra e a aprovação final é do diff que pousa. “Uma vez por obra” não comporta essa segunda execução no literal de `x_1`. `.claude/skills/cura-e-selos/SKILL.md:50–51`, `.claude/skills/codex-e-agentes/SKILL.md:29–32`, `x_1_aval.txt:1`

**5. O que a volta deixa escapar.** Ruff, testes de impacto, contratos estruturais e selos de host quando cabíveis exercitam a candidata. Sem a bateria, a volta deixa de provar que os testes acusam cada regressão simulada por ela. O RED-CERTO cobre a mordida do teste novo contra o mutante da sua regra, pelo motivo certo. A bateria ainda precisa provar as outras mordidas. No anexo, `x_2` registra as falhas, mas seu critério automático aceita qualquer linha `FAILED (` como mordida. `bin/volta_intermediaria.sh:2–6`, `.claude/skills/suite-e-pistas/SKILL.md:20–23`, `.claude/skills/codex-e-agentes/SKILL.md:22–23`, `x_2_recorte_de_hoje.txt:8–10`

A base de 458 é a contagem declarada no aval. A execução efetiva dos lançadores e a contagem de 24 h depois ficam **[nao verificado]**. `x_1_aval.txt:1`

## 17/12 17:41 · sessao 50d368abe071 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: medir a comp 12 na sombra e preparar o cadastro de vigencia | onde: app/docs/BACKLOG.md:2010

A PAR encerrou sem pouso. A INTERVALO segue como trava da fatia que altera a apuração. PA9 e PA10 estão respondidas e PA15 ficou em **0 min de dobra convencional** para o caso da PR000251/2026. O estado da competência 12 aberta vem do enunciado. A situação de cada empresa depende do K6. `app/docs/CORTES.md:691–692` · `app/docs/BACKLOG.md:2010,2900` · `app/docs/PROMPTS.md:3733,3751` · `folha/export.py:668–705`

A cópia veio sem `.git`. Conferi os quatro arquivos-base do x_5 pelos hashes de conteúdo, todos coincidentes com o patch. A identidade da cópia como `main` no commit `763d2aefc8a1967052e464e2bf2c8f1441bda9b2`, o estado de produção e os totais da frota estão [nao verificado]. `x_5_intervalo_no_calculo.patch:1` · `app/ponto/motor_calculo_v2.py:254` · `app/ponto/calculador/alimentacao.py:42` · `app/ponto/calculador/periodo.py:537` · `app/ponto/calculador/regras.py:680`

## 1. Âncoras do x_1 na cópia

| Referência do x_1 | Situação e endereço conferido |
|---|---|
| Motor `:99–116`, `:841–847`, `:1017–1037`, `:1093–1125` | **Valem.** Janela noturna, seleção de régua, dobra pelo ciclo e escrita de noturno. `app/ponto/motor_calculo_v2.py:99–116,841–847,1017–1037,1089–1125` |
| Motor `:1434–1469`, `:2204–2263` | **Valem.** Previsto do dia, soma de previstos e tolerância. A referência mensal especial continua por construir. `app/ponto/motor_calculo_v2.py:1434–1469,2204–2263,3024–3170` |
| Motor `:2859–2949`, `:2875–2915`, `:2888–2915`, `:2899–2915` | **Valem.** DSR, faltas e controlo de abonos em `MotorBase.calcular_mes`. É preciso ajustar a regra de repouso e preservar os títulos de ausência. `app/ponto/motor_calculo_v2.py:2859–2949` |
| Motor `:3093–3167`, `:3103–3124`, `:3141–3167` | **Valem.** Feriado e excedente diário de `Motor12x36.calcular_periodo`. O corte mensal da EC141 ainda carece de apuração própria. `app/ponto/motor_calculo_v2.py:3093–3167` |
| Motor `:3372–3445`, `:3405–3409`, `:3432–3437`, `:3446–3476`, `:3493` | **Valem.** `:3405` seleciona o ramo, `:3463` contém o `2640.0` do partido e `:3493` contém a constante usada pelo banco comercial. O mapa antigo do backlog que aponta `:3405` para a constante está deslocado. `app/ponto/motor_calculo_v2.py:3372–3476,3493,3745` · `app/docs/BACKLOG.md:2010` |
| Motor `:3676–3715`, `:3704–3707`, `:3708–3715`, `:3717–3749`, `:3751–3798`, `:3925`, `:3995–4006` | **Valem.** Limite diário e HE comercial, banco semanal, segunda passagem de DSR e fábrica por ciclo. Os blocos de DSR efetivos são `:2859–2949` e `:3751–3798`. `app/ponto/motor_calculo_v2.py:2859–2949,3676–3798,3925,3995–4006` |
| Cadastro e alimentação | **Valem.** `Sindicato` tem vigência CCT. `AplicacaoConvencao` começa em `:119`, com campos em `:143–163`. O juiz do vínculo e o leitor do previsto continuam nas âncoras do x_1. O divisor local está arquivado. `app/core/models.py:34–39,49–69,119,143–163` · `app/core/regua_cct.py:72–89,127–168,231–275,297,328–380,428–489` · `app/core/views_config.py:458–466,493–507` · `app/escala/alimentacao.py:240–298` · `app/escala/utils.py:2391–2440` |
| Fechamento, janela e espelho | **Vale** o mapa do fechamento. No espelho, cite **`:1150–1166`** para montagem e escolha em `fatia_ini`, **`:1202–1216`** para os memos e a chamada compartilhada. Os endereços antigos `:1145–1149` e `:1200–1201` caem na preparação ou em comentários. `app/ponto/janelas.py:22–69` · `app/ponto/services/fechamento.py:167–175,278–284,340–348,413–435,650,731–771,935–952,1123–1138,1187–1194,1288–1294,1802–1831,1926–1928` · `app/ponto/services/espelho.py:1145–1166,1200–1216` |
| Eventos, TXT e insumos dos REDs | **Valem.** Para a definição K6 use **`:668`**. Para a sequência completa de filtragem e formatação do TXT use **`:802–858`**. `app/folha/export.py:34–45,125–143,169–185,215–221,441–475,668–705,802–858` · `app/colaboradores/models.py:219–231` · `app/ponto/models.py:84–103,342,471,565–585,746–762,881–900` · `app/escala/models.py:116–125,1593–1608` |
| Fila, avais e cortes | **Mudaram de endereço ou de autoridade.** Obra `BACKLOG:1996` → **`:2010`**. Ordem vigente `:1997` → **`:8–11,2009`**. INTERVALO `:2863` → **`:2900`**. TOLERÂNCIA `:1834` → **`:1845`**. Objeto e fontes `PROMPTS:3650–3652` → **`:3651,3653`**. Tolerância `PROMPTS:3635` → **`:3636`**, com o corte antigo `CORTES:529` identificado hoje em **`:544`**. Para exportadas, cite o aval próprio e o K6, e para ESPELHO-ONLINE cite **`CORTES:678`**. A ordem de 11/12 e suas vagas são histórico. `app/docs/BACKLOG.md:8–11,1845,2007–2010,2900` · `app/docs/PROMPTS.md:3636,3651,3653,3732–3733,3751,3966` · `app/docs/CORTES.md:441,544,678,691–692` |
| Leis citadas | **Valem** L-006 `:64`, L-026 `:77`, intervalo `:79–82`, L-085 `:119`, L-110 `:138` e L-117 `:140`. **Corrigir** L-035/L-036 para `:85–86`, L-039 para `:89`, L-088 para `:122`, L-092 para `:127`, L-095/L-097 para `:115/:117` e L-113 para `:160–161`. A L-086 de `:120` tem revogação parcial. As referências `:446,465,474–475` caem no índice de cortes. Para a matéria da CCT use `:589,598,608,615–618`. `app/docs/LEIS.md:64,77,79–89,113–127,138–140,154–161,441–479,589,598,608,615–618` |
| Rito e evidência externa | A regra antes do código e as propriedades continuam em `CLAUDE.md:26–49`, a zona do motor em `:118–127` e as paradas em `:189–204`. A versão vigente dos avais está nos endereços de `PROMPTS` acima. Os caminhos `x_aval*`, `x_vagas*`, `x_dossie_v3_r.md`, `x_sonda_v3_resumo.txt`, o PDF integral e os logs citados no x_1 como arquivos da árvore estão [nao verificado]. Usei o conteúdo fornecido nos anexos. `CLAUDE.md:26–49,118–127,189–204` · `.claude/skills/validacao-do-calculo/SKILL.md:11–16` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:18–42` · `.claude/skills/fila-e-dossie/SKILL.md:15–35` |

## 2. Cruzamento com a INTERVALO e recorte independente

| Função | Cruzamento |
|---|---|
| `MotorBase.calcular_mes` | **Direto** no laço que atribui a jornada, chama `calcular_periodo` e credita trechos reconhecidos de dia aberto. O x_5 agrupa e rateia a pausa ali. A EC141 precisa da mesma identidade de jornada e dos minutos resultantes. O bloco de DSR vem logo depois, fora dos hunks de intervalo. `app/ponto/motor_calculo_v2.py:2518,2656–2751,2776–2859,2859–2949` |
| `Motor12x36.calcular_periodo` | **Direto** na formação do trabalhado e da base da HE. O x_5 troca a apuração do intervalo pela resposta de `_aplicar_intervalo`. A EC141 usa essa base para a prorrogação diária e para compor a referência mensal. `app/ponto/motor_calculo_v2.py:3044–3095,3141–3167` |
| `MotorTurnoPartido.calcular_periodo` e `MotorTurnoPartido.calcular_mes` | **Direto** na entrada de minutos e no tratamento da pausa do dia. O x_5 muda o período e retira a indenização refeita pelos vãos no mensal. O teto `semanal_44` e a atribuição do residual ficam mais abaixo, fora desses hunks. `app/ponto/motor_calculo_v2.py:3189–3300,3405–3476` |
| `MotorComercial.calcular_periodo` e `MotorComercial.calcular_mes` | **Direto** em `calcular_periodo`, que entrega a base consumida por `calcular_mes`. O x_5 fornecido preserva o trecho do mensal que usa `2640` no banco e recompõe o DSR. `app/ponto/motor_calculo_v2.py:3500–3564,3602–3629,3717–3798` |
| `segmentos_do_motor`, `rubricas_por_dia`, `reler` e `do_dia` | **Cruzamento de contrato.** O x_5 passa a transportar intervalo apurado, desconto sem posição, envelopes e base líquida até os consumidores. A fatia deve provar que o residual chega à lavra pela mesma autoridade. `app/ponto/calculador/alimentacao.py:42,129–168,416,541–618` · `app/ponto/calculador/periodo.py:537,744–858` · `app/ponto/calculador/regras.py:680,765–875,944–952` · `app/ponto/services/fechamento.py:1418–1438,1474–1516` |

**Recorte de cadastro separável.** Entregar em `app/core/` o cadastro versionado de carga e repousos, com porta de administração, trilha e leitor consultável por dia de jornada. Provar no próprio leitor **15/12 → 2.640**, **16/12 → 2.520**, posto público documentado com **2.640 e dois repousos**, origem visível, recusa de sobreposição ambígua e leitura histórica. Usar a vigência CCT como referência de desenho. A PR000251/2026 tem seu próprio intervalo de vigência. Esse recorte dá uma resposta verificável ao cadastro e ao leitor, sem entrar nos quatro arquivos do x_5 ou mover dinheiro. É um recorte técnico proposto. O despacho da fatia de cálculo segue condicionado à INTERVALO no backlog. A lista de arquivos da cópia da INTERVALO além dos quatro anexados está [nao verificado]. `app/docs/LEIS.md:64–65,589` · `app/core/models.py:34–39,119–163` · `app/core/views_config.py:390–436` · `app/core/services/aplicacao_convencao.py:101–155` · `app/core/regua_cct.py:231–275,328–380` · `app/docs/BACKLOG.md:2009–2010,2900` · `x_5_intervalo_no_calculo.patch:1`

## 3. O que a cópia calcula na competência 12

**O controle da semana 14–20/12 perde `96/7 min` de HE no caminho comum.** Com `2×528 + 3×504 = 2.568 min` admitidos, HE diária zero e a fase geral comprovada, a referência é `17.880/7 min`. No comercial, o `44×60` alimenta o **banco** e o cálculo de HE é diário. No partido, o ramo `semanal_44`, quando escolhido, usa `2.640` e ainda aplica tolerância multiplicada pelos dias da semana. Os produtores de régua encontrados para a montagem comum entregam `relogio` ou `legais`. A incidência efetiva de `semanal_44` na frota está [nao verificado]. `app/ponto/motor_calculo_v2.py:3405–3476,3493,3676–3749` · `app/core/regua_cct.py:39–40,185,374–380,428–459` · `app/docs/PROMPTS.md:3651`

| Saída | Sentido demonstrável na cópia |
|---|---|
| **Mensal** | **HE a menos** no controle semanal. O banco comercial usa uma referência **alta demais** quando o título válido manda o teto proporcional, o que reduz o saldo mantidos os demais termos. O efeito líquido do banco depende do título e da HE abatida. Na 12×36, pode faltar **HE residual mensal** quando devida. O residual civil conhecido depois de 20/12 tem destino em janeiro, com origem dezembro. A lista do mensal lê o gravado e o painel individual chama `fechamento_lido`. `app/ponto/motor_calculo_v2.py:3141–3167,3676–3749` · `app/ponto/services/fechamento.py:1187–1194,1349–1350,2104–2112` · `app/ponto/views.py:1008–1015,1158–1162` · `app/docs/PROMPTS.md:3751` |
| **Espelho** | **HE a menos** no total apurado do controle. Os valores lavrados por dia refletem essa falta quando a lavra vem dessa apuração. A grade só passa a mostrar o novo previsto quando os marcos vigentes o sustentam. `app/ponto/services/espelho.py:54–121,464–480,836–844,1213–1217` · `app/ponto/services/dia_pago.py:160–208` · `app/escala/utils.py:2391–2437` |
| **TXT** | **Horas de HE a menos**, se a pessoa entra no TXT e a rubrica correspondente está mapeada. A geração usa o mensal lido, classifica a entrada e formata em centésimos de hora. A troca para 210 e a valoração são no Domínio. O TXT do ponto tem **zero evento próprio de reflexo DSR**. Emissão, importação e pagamento reais estão [nao verificado]. `app/folha/views.py:182–187,233–237` · `app/folha/export.py:34–45,441–475,825–852` · `app/docs/PROMPTS.md:3170,3751` |
| **Gestão de HE** | **HE lavrada a menos** onde o controle aparece na gestão e há lavra. A coluna lê `DiaPago`. A fila de pontas exibe os minutos fora da janela e a decisão vigente. O residual semanal aceito dentro dos marcos pode existir sem criar uma ponta pendente. O reflexo interno de DSR também pode ficar a menos onde depende dessa HE. `app/ponto/views.py:943–965` · `app/ponto/services/he_pendente_lavrado.py:58–96,311–318` · `app/ponto/services/gestao_he.py:262–315` · `app/ponto/services/dia_pago.py:768–795` · `app/ponto/motor_calculo_v2.py:3751–3798` |

### Sonda para `bin/sonda_leitura.sh --sombra`

O bloco mede o **componente semanal isolável** na semana inteira e atribui o déficit a 16–20/12 somente quando todo o residual cabe na faixa elegível pós-virada. Usa as funções reais para universo, corte, entrega, vínculo, grade e minutos admitidos. O único gabarito escrito na sonda é o teto misto da obra. Ela conta à parte os casos que pedem outra prova, incluindo 12×36, folga trabalhada, ausência, noturno, intervalo indenizado e HE já classificada. Os anexos não trazem o lastro para chamar a contagem desses casos de impacto definitivo. `app/docs/LEIS.md:61,75–77,117–119,138` · `app/ponto/services/fechamento.py:505–566,1770–1776` · `app/ponto/services/espelho.py:1021–1247` · `app/ponto/motor_calculo_v2.py:281–286` · `app/docs/PROMPTS.md:3651,3680`

`FASE_GERAL_COMPROVADA` recebe os PKs cujo lastro confirma a fase geral e a elegibilidade da faixa para o controle. Vazio deixa a contagem confirmada em `[nao verificado]` e ainda produz a medida **condicional** com os fatos presentes. `COBERTURA_ATE` é o último dia confirmado no retrato da sombra. Sem esse marco, ou antes de completar o dia 20, o resultado é parcial. O Python é somente leitura. O wrapper, se executado, prepara credencial, permissões e trilha. Nesta consulta entrego o bloco em texto, sem executar o wrapper. Execução em Django e números reais [nao verificado]. `bin/sonda_leitura.sh:64–94,121–180,214–251` · `app/config/settings/sombra.py:43–62` · `app/colaboradores/models.py:219–231`

```python
import logging
from collections import Counter, defaultdict
from datetime import date, timedelta
from fractions import Fraction

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from core.constants import isento_ponto
from escala.alimentacao import vinculo_do_dia
from escala.utils import minutos_previstos_do_dia
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import _trabalhado_da_base_da_he
from ponto.services.espelho import autoridade_do_periodo
from ponto.services.fechamento import periodo_trancado, universo_da_competencia

MES, ANO = 12, 2026
SEG, VIRADA, DOM = date(2026, 12, 14), date(2026, 12, 16), date(2026, 12, 20)
SEMANA = tuple(SEG + timedelta(days=i) for i in range(7))
TETO = Fraction(2 * 2640 + 5 * 2520, 7)
COBERTURA_ATE = None
FASE_GERAL_COMPROVADA = frozenset()

def medir(colab, ini, fim, ate):
    aut = autoridade_do_periodo(colab, ini, fim, competencia=(ANO, MES))
    resultado = aut.resultado
    # A data vem do resultado. Nunca repartir pela data civil da saída.
    dono = resultado.dia_da_jornada
    dias = set(SEMANA)
    if any(id(p) not in dono for p in resultado.periodos + resultado.periodos_ft):
        return "sem_dia_da_jornada", None
    if any(dono[id(p)] in dias for p in resultado.periodos_ft):
        return "folga_trabalhada", None
    if dias & (set(aut.feriados) | set(aut.efeitos["justificadas"])
               | set(aut.efeitos["suprimidas"]) | set(aut.efeitos["dia_inteiro"])):
        return "feriado_ou_ausencia", None

    vinculos = [vinculo_do_dia(colab.pk, dia, aut.escalas, aut.celulas) for dia in SEMANA]
    if any(v is None for v in vinculos) or len({v.pk for v in vinculos}) != 1:
        return "vinculo_indeterminado_ou_misto", None
    if vinculos[0].tipo_escala.tipo_ciclo not in {"5x2", "6x1", "semanal"}:
        return "regime_fora_do_controle_semanal", None

    base = defaultdict(Fraction)
    for p in resultado.periodos:
        dia = dono[id(p)]
        if not SEG <= dia <= ate:
            continue
        if (p.turno_aberto or p.minutos_noturnos_relogio or p.minutos_fora_janela
                or p.minutos_base_da_he is not None or p.minutos_intrajornada_indenizada
                or p.minutos_extra_50 or p.minutos_extra_100):
            return "periodo_exige_contraprova", None
        base[dia] += Fraction(str(_trabalhado_da_base_da_he(p)))

    # Zero de previsto divergente de trabalho pede prova própria.
    for dia in SEMANA:
        if dia > ate:
            break
        previsto = minutos_previstos_do_dia(colab, dia, celulas=aut.celulas)
        if bool(previsto) != bool(base.get(dia)):
            return "grade_ou_batida_incompleta", None

    depois = sum(base.get(dia, 0) for dia in SEMANA if VIRADA <= dia <= ate)
    residual = max(Fraction(0), sum(base.values()) - TETO)
    if residual > depois:
        return "atribuicao_exige_contraprova", None
    return "medido", residual

def executar():
    banco = connection.settings_dict
    if (not getattr(settings, "HASNER_SOMBRA", False)
            or banco["HOST"] != "sombra_db" or banco["NAME"] != "sombra"
            or banco["USER"] != "leitor" or connection.vendor != "postgresql"
            or connection.schema_name != "juliani" or connection.in_atomic_block):
        raise RuntimeError("trava da sombra")
    hoje = timezone.localdate()
    ate = min(DOM, hoje, COBERTURA_ATE or hoje)
    completa = COBERTURA_ATE is not None and COBERTURA_ATE >= DOM and hoje > DOM
    contagem = Counter()
    totais = defaultdict(Fraction)
    elegiveis = {}
    linhas = []
    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database(), current_user, session_user, "
                       "current_setting('transaction_read_only')")
        if cursor.fetchone() != ("sombra", "leitor", "leitor", "on"):
            raise RuntimeError("trava SQL da sombra")
        for c in universo_da_competencia(MES, ANO).select_related("empresa").order_by("pk").iterator():
            if isento_ponto(c):
                continue
            if c.empresa_id not in elegiveis:
                janela = janela_fechamento(MES, ANO, c.empresa)
                elegiveis[c.empresa_id] = janela if (
                    janela == (date(2026, 11, 21), DOM)
                    and not competencia_entregue(c.empresa_id, MES, ANO)
                    and not periodo_trancado(c.empresa_id, MES, ANO)
                ) else None
            janela = elegiveis[c.empresa_id]
            if janela is None:
                contagem["fora_da_comp12_aberta"] += 1
                continue
            if ate < VIRADA:
                contagem["sem_cobertura_pos_virada"] += 1
                continue
            motivo, delta = medir(c, *janela, ate)
            contagem[motivo] += 1
            if delta:
                faixa = ("confirmado" if completa and c.pk in FASE_GERAL_COMPROVADA
                         else "condicional")
                contagem[faixa] += 1
                totais[faixa] += delta
                linhas.append(f"col{c.pk} {faixa} HE_a_menos_min={delta}")
    print(f"janela={'completa' if completa else 'parcial'} ate={ate}")
    for linha in linhas:
        print(linha)
    for faixa in ("confirmado", "condicional"):
        if faixa == "confirmado" and (not completa or not FASE_GERAL_COMPROVADA):
            print("confirmado=[nao verificado]")
        else:
            print(f"{faixa} colabs={contagem[faixa]} HE_a_menos_min={totais[faixa]}")
    for motivo, total in sorted(contagem.items()):
        if motivo not in {"confirmado", "condicional"}:
            print(f"{motivo} colabs={total}")

logging.disable(logging.CRITICAL)
try:
    executar()
except Exception:
    raise SystemExit("sonda interrompida [nao verificado]") from None
```

## 4. Brief atualizado para o construtor

**Entrega.** Apurar pela vigência do **dia de início da jornada**, incluindo a semana mista e o residual civil dos regimes especiais. Resolver carga e repousos separadamente. Compor a semana uma vez depois de reunir fatos admitidos de todas as fases do vínculo, com identidade de cada turno e sem duplicar as classificações. PA9 mantém o TXT em horas e exige que o DP troque **Horas mês para 210**, com vigência em 16/12, antes do cálculo de dezembro no Domínio. PA10 manda o que só se conhece depois do dia 20 para a folha seguinte **uma vez**, identificado com origem dezembro, sem TXT de reposição. `app/docs/PROMPTS.md:3651,3680,3733,3751` · `app/docs/LEIS.md:64,77,115–119` · `app/ponto/services/fechamento.py:2

[truncado em 20000 de 29924 caracteres]

## 17/12 17:40 · sessao ed924a4c56a7 · PAUTA-09-TERCEIRO-LADO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132

A cópia confirma que uma única célula de folga basta para a janela parcial retornar previsto `0` e entrar na Pauta. O teste existente cria essa célula em 05/09 e espera a filha `pago 60 -> devido 0`. A identidade Git da cópia e a causa por colaborador na sombra ficam [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:70–72,195–209`

## 1. De onde saem os dois zeros

`somente_leitura=True, calcular_devido=True` apura em memória, inclusive nas competências guardadas. `horas_trabalhadas` vem dos períodos do motor, com acréscimo dos pares de dias órfãos apurados e das folgas trabalhadas sem escala certa. Já `grade_do_fechamento` abre a janela da empresa e lê `CelulaDia` e sua ata. O mensal soma o previsto e conta os dias de `trabalho` e `ausencia`. O realizado usa os mesmos tipos e soma `min(realizado da ata, previsto do dia)`. Assim, uma janela respondida pode zerar os dois campos se nenhum dia entrar na soma ou se todos os dias que entrarem tiverem previsto zero, mesmo com períodos positivos no motor. `app/ponto/services/fechamento.py:646–651,720–780,965–972,1216–1224,1258–1310,1356–1362` · `app/ponto/motor_calculo_v2.py:315–321` · `app/folha/export.py:47–51,329–338` · `app/ponto/services/dia_pago.py:421–438`

| Condição | Efeito comprovado na árvore |
|---|---|
| **Dia sem célula** | A linha `sem_celula` sai com `0/0` e fica fora das duas somas. Se todos os dias que a grade considera dentro estiverem assim, o mensal devolve `None`. Basta um dia respondido, inclusive uma folga, para a soma parcial retornar número. O motor pode apurar o dia sem célula pela fatia da escala. `app/escala/services/leitor_celula.py:515–526` · `app/ponto/services/fechamento.py:280–312,1289–1310,1334–1345` |
| **Vínculo encerrado ou trocado** | `fora_vinculo` é a resposta da grade nas bordas da **vida do colaborador**, conforme admissão, demissão efetivada e fatos na ata. Uma janela inteira desse tipo responde zero. A vigência da **escala** é outra consulta. Um vínculo histórico vale nos dias que cobre e a troca regular divide a apuração em fatias. Uma lacuna ou geradora fora de vigência pode deixar o dia sem resposta da escala e zerar o fallback do previsto. Se a lista de vínculos carregados tiver entradas e uma batida ficar fora das fatias, a passada de órfãos pode preservar os pares em `horas_trabalhadas`. Uma ata com previsto já lavrado continua sendo lida pelo valor lavrado. `app/escala/services/leitor_celula.py:38–64,517–552` · `app/escala/alimentacao.py:213–224,281–299` · `app/escala/utils.py:2417–2432` · `app/ponto/services/fechamento.py:863–868,965–1008,1037–1054,1218–1224` |
| **Escala sem marcos** | Sem previsto lavrado, uma célula de trabalho consulta o juiz do previsto. Ele devolve `0` se faltar entrada ou saída no DNA ou no template que o vínculo lê. O teto diário então zera o realizado da soma mesmo com minutos positivos na ata. A ausência só dos marcos de pausa permite previsto positivo. Se a ata já trouxer `0`, o leitor usa esse valor diretamente. Uma falha técnica de leitura da grade cai em `None`. `app/escala/services/leitor_celula.py:527–552` · `app/escala/models.py:335–353,1237–1272` · `app/escala/utils.py:2421–2435,2474–2480` · `app/ponto/services/dia_pago.py:425–437` · `app/ponto/services/fechamento.py:1334–1345` |
| **12x36** | A foto do mês e a âncora do vínculo podem decidir trabalho ou folga. Sem foto e sem âncora válida, o template pode devolver `None`. O gerador pode gravar `trabalha=None` e, sem tipo lavrado, a grade lê `indefinido`, que fica fora das somas. Uma ata `trabalho` com `sem_ancora` ainda pode trazer previsto positivo. A folga decidida do 12x36 segue o filtro comum, e o motor pode lançar a batida como folga trabalhada. O ramo de fase indefinida também alcança o 24x48. `app/escala/models.py:944–957,1411–1440,1452–1463,1503–1510` · `app/ponto/portas/celula.py:1443–1456` · `app/escala/services/leitor_celula.py:525–554` · `app/escala/utils.py:1905–1956` · `app/ponto/motor_calculo_v2.py:2747–2778` |
| **Outra** | `folga`, `falta`, `indefinido` e qualquer outro tipo fora de `trabalho`/`ausencia` ficam fora das somas. Uma folga pode ter realizado lavrado e ainda contribuir `0/0` ao mensal. Se o motor a apurar como folga sem escala certa, suas horas entram em `horas_trabalhadas`. Em trabalho ou ausência com previsto positivo, ata sem realizado ou dia sem par pode zerar só o realizado. Em intermitente convocado, a grade também pode obter o próprio previsto do realizado. `app/escala/utils.py:1332–1345,1919–1945,2199–2227` · `app/ponto/services/cartorio.py:773–776` · `app/ponto/services/dia_pago.py:421–438` · `app/ponto/services/fechamento.py:1195–1224,1289–1296` |

No raspado x_3, `col155`, `col212` e `col610` têm devido `0/0` com `189,18 h`, `165,61 h` e `132,88 h`, respectivamente. `col112` tem `10.560 → 3.300` de previsto e `6.870 → 266` de realizado. O `dias_previstos=1` de `col212` implica que entrou um dia `trabalho` ou `ausencia` com previsto zero. A causa dos quatro casos e o total por causa seguem [nao verificado]. `app/ponto/services/fechamento.py:1292–1296`

## 2. Sonda para 09/2026

O roteiro usa o universo e o comparador de x_2, filtrando os quatro campos de minutos e dias pedidos. Conta batidas apuráveis por **data civil local**, como na seleção dos dias órfãos, e mostra tanto o recorte de vida da grade quanto os dias atribuídos a um vínculo de escala. `causa` identifica um mecanismo observado quando há redução e um único tipo de sinal. Casos mistos ou sem sinal único saem como `outra`, com os sinais disponíveis. A leitura atual não estabelece a origem histórica do pago. Sintaxe e ramos sintéticos da classificação conferidos em memória. Execução em Django e na sombra [nao verificado]. `bin/sonda_leitura.sh:42–45,214–241` · `app/ponto/services/fechamento.py:1003–1008,1356–1362` · `app/ponto/turnos.py:52–55,2992–3029` · `app/escala/alimentacao.py:281–299` · `app/ponto/portas/regen_exportada.py:77–84,342–346` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–76`

```python
from collections import Counter
from json import dumps

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.models import TipoEscala
from folha.export import competencia_entregue, grade_do_fechamento
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import FechamentoMensal
from ponto.portas.regen_exportada import _diferente, valores_do_gravado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia
from ponto.turnos import batidas_apuraveis, data_local

MES, ANO = 9, 2026
CAMPOS = ("minutos_previstos", "minutos_realizados", "dias_previstos", "dias_incertos")
CAUSAS = ("dia_sem_celula", "vinculo_encerrado_ou_trocado", "escala_sem_marcos", "12x36", "outra")
TIPOS = {"trabalho", "ausencia", "falta", "folga", "indefinido", "fora_envelope",
         "fora_vinculo", "sem_celula"}
CICLOS = {codigo for codigo, _ in TipoEscala.CICLO_CHOICES}
PREVISTOS = {"trabalho", "ausencia"}


def dia_sinal(linha, celula, vinculo, ha_vinculos, com_batida, demissao, celulas):
    tipo = linha["tipo_dia"]
    previsto = linha["minutos_previstos"]
    if tipo == "fora_vinculo":
        if not com_batida:
            return None
        return "vinculo_encerrado_ou_trocado" if demissao and linha["data"] >= demissao else "outra"
    if vinculo is None and (ha_vinculos or getattr(celula, "escala_geradora_id", None)):
        if tipo == "sem_celula" or (tipo in PREVISTOS and previsto == 0):
            return "vinculo_encerrado_ou_trocado"
    if tipo == "sem_celula":
        return "dia_sem_celula"
    if vinculo is not None and celula is not None and previsto == 0:
        if vinculo.tipo_escala.tipo_ciclo == TipoEscala.CICLO_12x36:
            if linha["sem_ancora"] or celula.trabalha is None:
                return "12x36"
        if tipo in PREVISTOS and celula.trabalha is True:
            hi, hf, _, _ = vinculo.marcos_do_dia(linha["data"], celulas=celulas)
            if hi is None or hf is None:
                return "escala_sem_marcos"
    if com_batida and (tipo not in PREVISTOS or previsto == 0):
        return "outra"
    return None


def diagnostico(colab, dias):
    ini, fim = janela_fechamento(MES, ANO, colab.empresa)
    celulas = celulas_do_periodo([colab.pk], ini, fim)
    vinculos = escalas_do_periodo(
        colab.pk, ini, fim, mais={cel.escala_geradora_id for cel in celulas.values()},
    )
    inicio_busca, fim_busca = limites_das_batidas_da_apuracao(ini, fim)
    datas_com_batida = {
        data_local(ts) for ts in batidas_apuraveis(colab, inicio_busca, fim_busca)
        .values_list("timestamp", flat=True)
    }
    tipos, tipos_com_batida = Counter(), Counter()
    sinais, dias_por_vinculo = Counter(), Counter()
    dentro_vida = sem_celula_com_vinculo = com_batida = 0
    for linha in dias:
        data, tipo = linha["data"], linha["tipo_dia"]
        celula = celulas.get((colab.pk, data))
        vinculo = vinculo_do_dia(colab.pk, data, vinculos, celulas=celulas)
        bateu = data in datas_com_batida
        rotulo = tipo if tipo in TIPOS else "outro_tipo"
        tipos[rotulo] += 1
        if bateu:
            tipos_com_batida[rotulo] += 1
        dentro_vida += tipo != "fora_vinculo"
        com_batida += bateu
        if tipo != "fora_vinculo" and vinculo is not None:
            dias_por_vinculo[vinculo.pk] += 1
            sem_celula_com_vinculo += tipo == "sem_celula"
        sinal = dia_sinal(linha, celula, vinculo, bool(vinculos), bateu,
                          colab.data_demissao, celulas)
        if sinal is not None:
            sinais[sinal] += 1

    return {
        "janela": [ini.isoformat(), fim.isoformat()],
        "dias_na_vida_pela_grade": dentro_vida,
        "dias_dentro_do_vinculo": sum(dias_por_vinculo.values()),
        "tipo_dia": dict(tipos),
        "dias_sem_celula": tipos["sem_celula"],
        "dias_sem_celula_com_vinculo": sem_celula_com_vinculo,
        "dias_sem_celula_fisica": len(dias) - len(celulas),
        "dias_com_batida": com_batida,
        "tipo_dia_com_batida": dict(tipos_com_batida),
        "vinculos_na_janela": [
            {
                "inicio": v.data_inicio.isoformat(),
                "fim": v.data_fim.isoformat() if v.data_fim else None,
                "ativa": v.ativa,
                "ciclo": v.tipo_escala.tipo_ciclo if v.tipo_escala.tipo_ciclo in CICLOS else "outro_ciclo",
                "dias_pela_juiza": dias_por_vinculo[v.pk],
            }
            for v in sorted(vinculos, key=lambda v: (v.data_inicio, v.pk))
        ],
        "sinais_em_dias": dict(sinais),
    }


if connection.settings_dict["NAME"] != "sombra":
    raise SystemExit("so_na_sombra")

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    agora = timezone.now()
    elegiveis = set(universo_da_competencia(MES, ANO).values_list("pk", flat=True))
    com_mensal = set(FechamentoMensal.objects.filter(mes=MES, ano=ANO)
                     .values_list("colaborador_id", flat=True))
    universo = elegiveis | com_mensal
    entrega, estados = {}, Counter()
    causas = Counter(dict.fromkeys(CAUSAS, 0))

    for colab in Colaborador.objects.filter(pk__in=universo).select_related("empresa").order_by("pk"):
        pk = colab.pk
        empresa = colab.empresa_id
        if empresa not in entrega:
            entrega[empresa] = competencia_entregue(empresa, MES, ANO)
        if not entrega[empresa]:
            estados["nao_entregue"] += 1
            continue
        pago = valores_do_gravado(colab, MES, ANO)
        if pago is None:
            estados["sem_gravado"] += 1
            continue
        if pk not in elegiveis:
            estados["fora_do_universo"] += 1
            continue

        devido = recalcular_fechamento_mes(
            MES, ANO, colaborador_ids=[pk], somente_leitura=True,
            calcular_devido=True, propagar_falha=True, agora=agora, retornar_objeto=True,
        ).get(pk)
        if devido is None:
            estados["sem_devido"] += 1
            continue

        pares = {campo: [pago[campo], getattr(devido, campo)] for campo in CAMPOS}
        mudaram = [campo for campo, (p, d) in pares.items() if _diferente(p, d)]
        if not mudaram and devido.minutos_previstos is not None:
            estados["sem_diferenca_alvo"] += 1
            continue

        dias = grade_do_fechamento(devido)["dias"]
        if devido.minutos_previstos is None:
            dentro = [linha for linha in dias if linha["tipo_dia"] != "fora_vinculo"]
            if not dentro or any(linha["tipo_dia"] != "sem_celula" for linha in dentro):
                raise RuntimeError(f"col{pk} devido_sem_grade")
        if not mudaram:
            estados["sem_diferenca_alvo"] += 1
            continue

        dados = diagnostico(colab, dias)
        reduziu = any(float(pares[c][0] or 0) > float(pares[c][1] or 0) for c in mudaram)
        sinais = dados["sinais_em_dias"]
        causa = next(iter(sinais)) if reduziu and len(sinais) == 1 else "outra"
        causas[causa] += 1
        estados["com_diferenca_alvo"] += 1
        print(f"col{pk}", dumps({
            **dados, "causa": causa, "campos_diferentes": mudaram, "pago_x_devido": pares,
            "horas_trabalhadas_pago_x_devido": [
                float(pago["horas_trabalhadas"]) if pago["horas_trabalhadas"] is not None else None,
                devido.horas_trabalhadas,
            ],
        }, sort_keys=True))

    if sum(estados.values()) != len(universo):
        raise RuntimeError("universo_inconsistente")
    print(dumps({"causas": dict(causas), "estados": dict(estados), "universo": len(universo)},
                sort_keys=True))
```

## 3. Onde fica a guarda

**A decisão fica em `_medir`, junto ao `sem_devido` atual. A contagem vem do fechamento, da mesma `_g` usada para calcular o devido.** O serviço pode devolver, sob pedido, a contagem de `sem_celula` no recorte que já usa para `_dentro`, assim como `coletar_furos` transporta um dado da própria passada. Com contagem positiva, o comando informa o número de dias e põe o colaborador em `sem_devido` antes de montar `com_diferenca`. Isso pega tanto o zero do caso C quanto um devido parcial positivo. Uma janela inteira de folgas decididas passa com zero. `app/ponto/services/fechamento.py:658–671,1258–1260,1289–1296` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125–139,163–164` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195–209`

O recorte importa. No fechamento, `_dentro` significa a vida que a grade considera dentro. O teste da célula única sequer cria `EscalaColaborador`. Exigir vigência de escala nessa guarda deixaria o próprio caso C passar. Com o recorte da grade, uma lacuna de escala que apareça como `sem_celula` pede abstenção, enquanto `fora_vinculo` e uma troca com dias respondidos passam. Escala sem marcos, 12x36 indefinido e os demais zeros com célula passam por essa guarda de cobertura, salvo se a janela também tiver `sem_celula`. Uma regra da Pauta para barrar esses outros casos por si só fica [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:36–53,70–72,195–209` · `app/escala/services/leitor_celula.py:515–552` · `app/ponto/services/fechamento.py:1289–1296`

**`_dias_sem_decisao` existe e responde à retenção do espelho.** Ele recorta por admissão e demissão, exige vigência de escala quando a célula falta, só marca a falta em dia passado e exclui o dia da demissão desse ramo. Também pode devolver `sem_celula` para uma célula existente sem veredito, além de devolver motivos por vereditos acusatórios. O fechamento já consulta esse leitor indiretamente para `motivos_espelho`. Para a guarda desta Pauta, contar o `tipo_dia` na grade que produziu os números reaproveita a decisão existente e evita aplicar a regra de retenção a uma pergunta diferente. `app/folha/export.py:1337–1362,1387–1445,1448–1454` · `app/ponto/services/fechamento.py:1311–1315`

## 17/12 17:37 · sessao a429be6933eb · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: app/ponto/tests/folha_c89_sonda.py:40

Entreguei os cinco arquivos da parte E. Usei a c95 do histórico local (`58fbe889e`) como texto de partida para preservar a prova financeira por ID e a comparação antes e depois da fila citadas no laudo. [Lançador](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/scripts/folha_c21_sessao.sh:1) · [Sonda](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/folha_c89_sonda.py:1) · [Junção](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/folha_c89_juntar_diff.py:1) · [Custo e template](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/folha_c20_custo_e_diff.py:1) · [Testes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-172343/app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:1)

- A prova de setembro usa os 38 campos comuns às duas árvores, inclusive depois do rollback. `app/ponto/tests/folha_c89_sonda.py:40`, `app/ponto/tests/folha_c89_sonda.py:662`
- A expectativa de alvos é calculada pelo instrumento. A junção recusa pedido faltante e restringe o efeito da guarda ao alvo identificado. `app/ponto/tests/folha_c89_sonda.py:423`, `app/ponto/tests/folha_c89_sonda.py:501`, `app/ponto/tests/folha_c20_custo_e_diff.py:278`, `app/ponto/tests/folha_c89_juntar_diff.py:165`
- Cada rodada registra o MD5 da lavra e a data de referência. A junção exige igualdade. O lançador declara que os dois snapshots são escritos na sombra antes do rollback da sonda. `app/ponto/tests/folha_c89_sonda.py:700`, `app/ponto/tests/folha_c89_juntar_diff.py:189`, `app/scripts/folha_c21_sessao.sh:3`, `bin/sombra.sh:157`
- Quando falta um símbolo das outras partes, a medição dependente sai como `nao medido nesta arvore`, com o nome do símbolo. A leitura HOJE passou no ensaio sem banco. `app/ponto/tests/folha_c89_sonda.py:589`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:243`

**Saída local.** O diff dos cinco arquivos passou em `git apply --check --reverse`. A sintaxe do Bash e dos quatro arquivos Python passou. A suíte local incluiu os oito casos do instrumento e cinco casos existentes. `app/scripts/folha_c21_sessao.sh:1`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:104`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:24`

```text
Ran 13 tests in 0.280s

OK
```

### RED e mutantes

Contra a c95, os quatro testes deram `FAILED (failures=2, errors=2)`. Setembro tentou ler a coluna removida, a junção aceitou o alvo ausente, o carimbo da lavra saiu em SHA-256 e a fila falhou ao importar `_pedido_financeiro`. A c95 já recusava hashes divergentes. O RED da lavra caiu na exigência de emitir o MD5. Cada mutante abaixo foi aplicado separadamente, derrubou o teste indicado com `rc=1` e foi revertido. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:137`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:175`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:206`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:243`

**A.** Reintroduz `projecao_lavrada` na consulta de setembro. Cai `test_RED_setembro_povoado_depois_de_reverter_coluna` por coluna ausente após o rollback. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:137`

```diff
diff --git a/app/ponto/tests/folha_c89_sonda.py b/app/ponto/tests/folha_c89_sonda.py
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -71,5 +71,5 @@
     if empresa is not None:
         linhas = linhas.filter(colaborador__empresa_id=empresa)
-    return linhas.order_by('colaborador_id').values(*CAMPOS_GRAVADO)
+    return linhas.order_by('colaborador_id').values(*CAMPOS_GRAVADO, 'projecao_lavrada')
 
 
```

**B.** Qualquer guarda passa a dispensar a recusa de pedidos faltantes. Cai `test_RED_guarda_de_um_alvo_preserva_a_recusa_e_os_deltas_dos_outros` porque a junção aceita o alvo ausente. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:175`

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -173,5 +173,5 @@
     baixados = {tuple(foto['alvo']) for foto in pedidos.values() if foto['decisao'] == 'baixa'}
     guardas = {pk: tuple(alvo) for pk, alvo in guardados.items() if pk in pedidos}
-    if faltantes := esperados - baixados - set(guardas.values()):
+    if (faltantes := esperados - baixados - set(guardas.values())) and not guardas:
         raise ValueError(f'{nome}: pedidos ausentes (contagem={len(faltantes)}) {sorted(faltantes)}')
     alvos = {tuple(alvo) for alvo in ato['alvos']}
```

**C.** Remove a comparação do MD5 entre as rodadas. Cai `test_RED_lavras_distintas_recusadas_pelo_md5_lido` porque a junção aceita duas lavras distintas na mesma data. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:206`

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -188,5 +188,5 @@
 
 def juntar(hoje, novo):
-    for campo in ('versao', 'agora', 'banco', 'schema', 'rubricas', 'hash_lavra', 'data_ref_lavra',
+    for campo in ('versao', 'agora', 'banco', 'schema', 'rubricas', 'data_ref_lavra',
                   'reversao_transacao'):
         if hoje[campo] != novo[campo]:
```

**D.** Ignora a indisponibilidade registrada e tenta drenar a fila. Cai `test_RED_simbolo_ausente_tem_nome_e_hoje_roda` por falha de importação de `_pedido_financeiro`. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:243`

```diff
diff --git a/app/ponto/tests/folha_c89_sonda.py b/app/ponto/tests/folha_c89_sonda.py
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -589,5 +589,5 @@
 def medir_candidata(agora, *, falta_fila):
     hashes = hash_09()
-    if falta_fila:
+    if False and falta_fila:
         indisponivel = nao_medido(falta_fila)
         return {
```

### Casos da c95 fora desta volta

- `test_RED_consumidor_real_lavra_e_baixa_antes_do_novo`, `test_RED_sonda_acusa_ausente_mesmo_com_outro_pedido_valido`, `test_RED_feriado_sem_o_callback_proprio_acusa_falta_de_evidencia`, `test_RED_pedido_sem_carimbo_financeiro_ou_sem_baixa_e_erro`. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:209` na c95.
- `test_RED_template_exige_alvo_elegivel_que_o_ato_omitiu`, `test_RED_template_reprova_mudanca_na_celula_entregue_com_alvos_validos_regenerados`, `test_RED_template_reprova_lavra_entregue_mesmo_quando_a_previsao_concorda`, `test_RED_template_e_porta_veem_empresa_entregue_apos_transferencia`, `test_RED_template_exige_celula_fora_do_universo_do_mensal`, `test_RED_template_envia_o_dia_da_previsao_ao_ato`. `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:259` na c95.

Execução na sombra, totais reais de colaboradores e minutos, suíte completa e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

LEI-AKITA | padrao=n/a (medida) | app/ponto/tests/folha_c89_sonda.py:1

## 17/12 17:32 · sessao dc7cbd342717 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/ponto/motor_calculo_v2.py:2122

O diff está pronto nos três arquivos do brief. `_intervalos_da_jornada` soma em segundos as pontas efetivas dos pares do dia da jornada, incluindo o trecho R3. Até 240 min, a duração cadastrada sem pausa batida gera desconto e indenização zero. Acima do limite, o cadastro abastece um único saldo diário, rateado pelos minutos disponíveis em cada par. [app/ponto/motor_calculo_v2.py:2120] [app/ponto/motor_calculo_v2.py:2128] [app/ponto/motor_calculo_v2.py:2148] [app/ponto/motor_calculo_v2.py:2905]

**LEI-AKITA padrao=Single Writer Principle**. A decisão fica no escritor das medidas diárias de intervalo. [app/ponto/motor_calculo_v2.py:2106]

### Valores que mudaram

T = trabalho, D = desconto, I = indenização. Valores em minutos.

| Caso | Base c55 T/D/I | Entrega T/D/I |
|---|---:|---:|
| 240 min, flag `False` [teste:85](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:85) | 180/60/0 | 240/0/0 | [nao verificado]
| 240 min, flag `True` [teste:85](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:85) | 240/0/60 | 240/0/0 | [nao verificado]
| B-I27c, 60 declarados, execução isolada do motor [teste:4279](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_o280_bateria_da_lei.py:4279) | 90/60/0 | 150/0/0 | [nao verificado]
| Dois pares de 120 min [teste:104](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:104) | 180/60/0 | 240/0/0 | [nao verificado]
| 260 min brutos, 240 efetivos [teste:120](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:120) | 180/60/0 | 240/0/0 | [nao verificado]
| Controle c55 de 210 min, par fechado e trecho R3 [teste:133](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-172441/app/ponto/tests/test_intervalo_pre_assinalado.py:133) | 150/60/0 | 210/0/0 | [nao verificado]

No controle R3 de 210 min, o par passa de 0 para 30 min trabalhados e a cauda de 150 para 180. Acrescentei um dia de 280 min para manter a prova do rateio de 30/30 min. Os controles de 241 min, 240 min e 1 segundo, dois pares somando 241 min e janela posicionada em 240 min passaram nos dois lados. [app/ponto/tests/test_intervalo_pre_assinalado.py:54] [app/ponto/tests/test_intervalo_pre_assinalado.py:85] [app/ponto/tests/test_intervalo_pre_assinalado.py:104] [app/ponto/tests/test_intervalo_pre_assinalado.py:133]

**Verificação local.** `git diff --check` e compilação em memória dos três arquivos passaram. Com substitutos em memória para Django e ORM, os 19 testes tiveram cinco falhas de asserção na base e passaram na entrega. A execução isolada do B-I27c mediu 90/60/0 e 150/0/0. O runner oficial parou no import de `django.core`. A suíte oficial e o B-I27c integrado ficam [nao verificado]. [app/manage.py:11] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [app/ponto/tests/test_o280_bateria_da_lei.py:4279] [nao verificado]

### Mutantes

Cada bloco passou separadamente em `git apply --check` a partir da raiz da cópia. As falhas abaixo foram observadas na execução isolada. [app/ponto/motor_calculo_v2.py:2106] [app/ponto/tests/test_intervalo_pre_assinalado.py:47] [nao verificado]

**C56 — limite exclusivo.** Em 240 min, volta a descontar 60 com flag `False` e a indenizar 60 com flag `True`. [app/ponto/tests/test_intervalo_pre_assinalado.py:85]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) < 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — limite por par.** No dia de 120 + 121 min, o trabalho sobe de 181 para 241 e o desconto cai a zero. [app/ponto/tests/test_intervalo_pre_assinalado.py:104]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and max(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — batidas brutas.** Usa 260 min no limiar e derruba o trabalho de 240 para 180 min. [app/ponto/tests/test_intervalo_pre_assinalado.py:120]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,4 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        segundos_brutos = sum(max(0, (s - e).total_seconds()) for e, s, _, _ in pares)
+        dia_curto_sem_batida = not tem_batida and por_duracao and segundos_brutos <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — regra estendida ao intervalo com horário.** No par 09:00–13:00, apaga o desconto de 60 e eleva o trabalho de 180 para 240. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and sum(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — segundos truncados.** Em 240 min e 1 segundo, apaga o desconto de 60. [app/ponto/tests/test_intervalo_pre_assinalado.py:85]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) // 60 <= 240
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C56 — corte removido.** Reproduz as cinco falhas da base e devolve 90/60/0 ao motor isolado no B-I27c. [app/ponto/tests/test_intervalo_pre_assinalado.py:85] [app/ponto/tests/test_intervalo_pre_assinalado.py:104] [app/ponto/tests/test_intervalo_pre_assinalado.py:120] [app/ponto/tests/test_intervalo_pre_assinalado.py:133] [app/ponto/tests/test_o280_bateria_da_lei.py:4279]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2121,3 +2121,3 @@
         # L-032 (c56): até 4 h efetivas no dia da jornada, a duração sem batida conta inteira.
-        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
+        dia_curto_sem_batida = False
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
```

**C55 — saldo novo no R3.** No dia de 280 min, muda o rateio de 30/30 para 30/60. No dia de 210 min, o leitor passa de uma para duas chamadas. [app/ponto/tests/test_intervalo_pre_assinalado.py:133]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2966,3 +2966,3 @@
             for _e_a, _s_a, janela, _itv_a in trechos:
-                self._intervalo_preparado = janela, next(medidas_por_dia[_d_a])
+                next(medidas_por_dia[_d_a])
                 try:
```

**C55 — pausa posicional ignorada.** O primeiro par cai de 120 para 60 min trabalhados e a cauda perde 10 min de indenização. [app/ponto/tests/test_intervalo_pre_assinalado.py:172]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2887,4 +2887,2 @@
                         _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
-                        pausa = (localizar(_ia.timestamp), localizar(_za.timestamp))
-                        pausas_posicionais_por_dia[_d_a] = {pausa[1]: (pausa,)}
                     else:
```

**C55 — flag forçada.** A jornada de 720 min troca T/D/I de 660/60/0 para 720/0/60. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2110,2 +2110,3 @@
                     for _, _, janela, intervalos in pares]
+        indenizavel = True
         pausas_posicionais = pausas_posicionais or {}
```

**C55 — tolerância no déficit.** Zera a indenização de 10 min na cauda. [app/ponto/tests/test_intervalo_pre_assinalado.py:172]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2151,2 +2151,4 @@
         )
+        if tem_batida and 0 < suprimido <= TOLERANCIA_INTRA_MIN:
+            suprimido = indenizado = 0
         # L-131: a pausa interna pertence ao próprio par. O vão entre pares pertence ao sucessor.
```

**C55 — indenização no primeiro vão.** Muda a distribuição de 0/0/30 para 0/30/0. [app/ponto/tests/test_intervalo_pre_assinalado.py:262]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2153,3 +2153,3 @@
         # Sem vão reconhecido, o maior par fechado carrega a rubrica, como nos controles de dobra.
-        portador = max((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
+        portador = min((i for i, (dentro, vao) in enumerate(zip(internos, vaos)) if dentro or vao),
                        default=max(range(len(pares)), key=lambda i: pares[i][2][1] - pares[i][2][0]))
```

**C55 — pausa batida apagada no par curto.** Troca T/D de 270/60 para 330/0. [app/ponto/tests/test_intervalo_pre_assinalado.py:228]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2141,2 +2141,4 @@
             desconto_base = self._intra_real(pausas_na_base) + sem_horario_na_base
+            if dentro and segundos <= 360 * 60:
+                desconto = desconto_base = 0
             sem_batida = desconto if descontar_cadastro else 0
```

**C55 — duração declarada ignorada.** Troca T/D de 660/60 para 720/0 com flag `False`. [app/ponto/tests/test_intervalo_pre_assinalado.py:70]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2123,3 +2123,3 @@
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
-        saldo_sem_horario = cadastrado if descontar_cadastro and por_duracao else 0
+        saldo_sem_horario = 0
         medidas = []
```

**C55 — janela posicionada ignorada.** Troca T/D de 660/60 para 720/0 no par de 12 h. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2132,3 +2132,3 @@
             bruto += bruto_base
-            pausas = self._intervalos_na_janela(e, s, janelas) if descontar_cadastro else dentro
+            pausas = () if descontar_cadastro else dentro
             pausas_na_base = pausas if fim_base == s else self._intervalos_na_janela(e, fim_base, pausas)
```

## 17/12 17:31 · sessao 885d96cd7c87 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs, os oito mutantes e a suite | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:263

- **B1.** A REGEN publica a chave quando o escritor processou o mensal e o gravado contém previstos, abonados e realizados. R7 induz a falha na primeira leitura e cobra os três campos após o commit. `app/ponto/portas/regen_exportada.py:291` · `app/chamados/tests/test_o317_b1_lavra_unica.py:263`
- **B2.** Mantive o evento e o JSON do pedido durável com a chave já lavrada. A etapa financeira dá a chave coincidente por atendida e segue para a lavra quando a empresa ou a competência muda. A reconciliação do evento segue em ambos os casos. R5 mede quando a vizinha lavra e quando seu pedido recebe baixa. R8 cobra a pergunta com uma só lavra e, em outro caso, a lavra na competência relida após a mudança de corte. `app/ponto/portas/celula.py:1516` · `app/ponto/services/fechamento.py:717` · `app/chamados/reconciliador.py:1591` · `app/chamados/tests/test_o317_b1_lavra_unica.py:211` · `app/chamados/tests/test_o317_b1_lavra_unica.py:314`
- **B3.** Os testes distinguem pré-condições com `fixture:` e identificam o defeito pelo número do RED. R9 passa à porta da batida a mesma instância que saiu do par. `app/chamados/tests/test_o317_b1_lavra_unica.py:83` · `app/chamados/tests/test_o317_b1_lavra_unica.py:352`

O passivo chama a REGEN. Os sinais de escala e o cadastro futuro também entram pela porta de célula. O consumidor de célula é o chamador localizado que passa `pedido_regen` ao escritor mensal. O POST de recálculo chama o mesmo escritor com os parâmetros usuais. `app/chamados/services/passivo_validado.py:543` · `app/escala/signals.py:73` · `app/ponto/services/cadastro_futuro.py:65` · `app/chamados/reconciliador.py:1650` · `app/ponto/views.py:1276`

Conferi sintaxe, mensagens das asserções, trechos isolados da regra e `git apply --check` dos oito blocos. Execução em PostgreSQL, motivo observado do RED na B2, morte dos mutantes, suíte e efeito em produção [nao verificado]. [nao verificado]

LEI-AKITA padrao=Single Writer Principle · origem=`app/chamados/services/passivo_validado.py:515` · testemunha=`app/ponto/portas/regen_exportada.py:291` · RED=`app/chamados/tests/test_o317_b1_lavra_unica.py:128`

### Mutantes independentes

**a — R1, R2 e R3.** A batida volta a pedir a lavra coberta, podendo repetir as escritas, apagar o retrato ou abrir outra Pauta. `app/chamados/tests/test_o317_b1_lavra_unica.py:128` · `app/chamados/tests/test_o317_b1_lavra_unica.py:136` · `app/chamados/tests/test_o317_b1_lavra_unica.py:144`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -271,10 +271,8 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
-        opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
-                              dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
+                              dias_da_jornada=tuple(sorted(dias)), serializar=True)
 
 
 # ------------------------------------------------------------------ E3 PORTA (E3-BATIDA-PORTA)
```

**b — R5 direto e R8.** A célula perde a chave do par e volta a pedir o mensal coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:180` · `app/chamados/tests/test_o317_b1_lavra_unica.py:314`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -267,7 +267,7 @@
     with transaction.atomic():
         _n = 0
         pedidos_duraveis = []
-        despacho = ({'lavras_regen': lavras_regen, 'pedidos_duraveis': pedidos_duraveis}
+        despacho = ({'lavras_regen': set(), 'pedidos_duraveis': pedidos_duraveis}
                     if lavras_regen is not None else {})
         for _ec, _de, _ate in _plano:
             # O HORIZONTE (estender a regeneracao ate o fim da competencia atual) e do vinculo ATIVO, como era:
```

**c — R4.** O hash igual impede publicar a chave e deixa a lavra repetir. `app/chamados/tests/test_o317_b1_lavra_unica.py:161`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -290,7 +290,7 @@
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         chave_lavrada = None
-        if (lavras_regen is not None and lavrados and _depois
+        if (lavras_regen is not None and lavrados and _h_antes != _h_depois and _depois
                 and all(_depois[campo] is not None for campo in (
                     'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
                 ))):
```

**d — R5 direto e durável.** Filtrar só por empresa e colaborador cala a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:180` · `app/chamados/tests/test_o317_b1_lavra_unica.py:211`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1531,7 +1531,8 @@
         chave = chaves_por_dia[cel.data]
         # O pedido coberto só volta a pedir dinheiro se a chave mudar até o consumo.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave)
-                                                  if lavras_regen and chave in lavras_regen else pedido))
+                                                  if any(k[:2] == chave[:2] for k in lavras_regen or ())
+                                                  else pedido))
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2202,7 +2202,7 @@
                     chave = (atual.empresa_id, competencia) if serializar else competencia
                     if chave in competencias:
                         continue
-                    if lavras_regen and (atual.empresa_id, colaborador_id, _m, _a) in lavras_regen:
+                    if any(k[:2] == (atual.empresa_id, colaborador_id) for k in lavras_regen or ()):
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
```

**e — R6.** O conjunto global sobrevive ao rollback e cala a batida seguinte, mesmo em outra instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:256`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -251,9 +251,13 @@
             getattr(batida, 'colaborador_id', '?'), exc_info=True)
 
 
+_lavras_regen_vazadas = set()
+
+
 @contextmanager
 def acompanhar_lavra_da_regen(colaboradores, lavras_regen):
     """Vincula às instâncias do plantio o resultado da REGEN do mesmo par."""
+    lavras_regen = _lavras_regen_vazadas
     with ExitStack() as restaurar:
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
@@ -271,7 +275,7 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
+        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', _lavras_regen_vazadas) if criada else None
         opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**f — R7.** O contador publica a chave com a grade ausente e impede a recuperação no commit. `app/chamados/tests/test_o317_b1_lavra_unica.py:293`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -290,10 +290,7 @@
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         chave_lavrada = None
-        if (lavras_regen is not None and lavrados and _depois
-                and all(_depois[campo] is not None for campo in (
-                    'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
-                ))):
+        if lavras_regen is not None and lavrados:
             chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano)
             lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
```

**g — R8.** Sumir com o evento coberto tira a pergunta do dia e o pedido após a mudança de corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:334` · `app/chamados/tests/test_o317_b1_lavra_unica.py:350`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1529,9 +1529,9 @@
                      for (mes, ano), dia in representante.items()}
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
-        # O pedido coberto só volta a pedir dinheiro se a chave mudar até o consumo.
-        emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave)
-                                                  if lavras_regen and chave in lavras_regen else pedido))
+        if lavras_regen and chave in lavras_regen:
+            continue
+        emitir_evento_celula(cel, pedido_recalculo=pedido)
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
```

**h — R9.** O atributo fica na instância marcada e cala a próxima batida dessa instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:368`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -258,8 +258,6 @@
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
                 restaurar.callback(setattr, colab, '_lavras_regen_do_plantio', colab._lavras_regen_do_plantio)
-            else:
-                restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
             colab._lavras_regen_do_plantio = lavras_regen
         yield
 
```

## 17/12 17:30 · sessao d5aacae40baf · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/chamados/management/commands/auditar_invariantes_chamados.py:1136

1. **Os dois `test_I23_*`** falhavam porque o recorte da k5 suprimia a linha `I23`. Ambos exigem exatamente uma linha antes de conferir a contagem. Restaurei da base o bloco que começa em `I4b`, incluindo `I23`. Mantive `I5f` como violação, `I5g` como informativo e fiz `I5a` contar o recorte de cobrança de `I5f`. A cronologia desconhecida fica no dry. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:306` `app/chamados/management/commands/auditar_invariantes_chamados.py:636` `app/chamados/management/commands/auditar_invariantes_chamados.py:718` `app/chamados/management/commands/auditar_invariantes_chamados.py:1136`
2. **`test_MORDE_sem_catch_recusa_crua_nas_tres_portas`** falhava na busca da âncora. Atualizei o mutante para remover somente `UniversoMudouSobATrava` do `except` de três tipos. A asserção continua exigindo a exceção crua nas três portas. Reproduzi a falha da âncora antiga e recompilei a atual com o helper do selo. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:298` `app/chamados/services/disputa_emissao.py:1423`
3. **`test_MORDE_abrir` e `test_abrir_assegura_toda_saida_com_o_dia_do_ponto`** falhavam porque o juiz AST reconhecia a recusa do dono desligado, mas ainda exigia dia da recusa da canônica encerrada pelo desligamento. O selo agora admite a tupla sem linha sob essas duas guardas explícitas. Uma saída com linha continua exigindo o dia do juiz. Rodei os dois métodos isolados do Django. Ambos reproduziram o RED na k5, passaram na cópia e falharam com os dois mutantes de contrato abaixo. `app/chamados/models.py:3503` `app/chamados/models.py:3581` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`
4. **`test_RED_repasse_recusa_so_as_identidades_encerradas`** tinha erro de fixture. A abertura dispara a relavra. Sem adesão anterior, o cartório pode carimbar `nunca_bateu`, e a tela exclui a célula antes de chamar o agrupador. A fixture agora grava um par fechado antes dos dois dias testados, mantém a relavra real e reserva a emissão para o repasse da tela. O teste também exige a trilha com motivo `identidades_recusadas`. `app/chamados/signals.py:233` `app/ponto/services/cartorio.py:1419` `app/ponto/services/cartorio.py:1515` `app/chamados/services/disputa_emissao.py:825` `app/chamados/services/acoes_disputa.py:226` `app/chamados/tests/test_desligado_porta_do_chamado.py:294` `app/chamados/tests/test_desligado_porta_do_chamado.py:365`

Conferi o `git diff --numstat 35ae89c42` arquivo a arquivo. São 105 caminhos, com alteração nesta volta em quatro. O auditor ficou em `+14/-4` contra a base, e o bloco restaurado coincide com ela linha a linha. O `git diff --check` da volta passou. Contra a base da obra, ele ainda aponta uma linha vazia no fim de arquivo que já vinha da k5. `app/chamados/management/commands/auditar_invariantes_chamados.py:636` `app/colaboradores/tests/test_desligar_guards.py:68`

Os quatro casos com banco e a suíte integral ficam **[nao verificado]**. Os blocos abaixo passaram individualmente em `git apply --check` na raiz da cópia. A certificação da suíte e dos REDs fica com o Code e o opus verificador. [nao verificado]

### Mutantes da k5 refeitos

**Retirar a captura da mudança de universo.** Caem os três `test_RED_recusa_*` do agrupador e das telas de iniciar e cobrar quando a exceção escapa. Execução integrada **[nao verificado]**. `app/chamados/tests/test_e1_fila_v2_2_integracao.py:289`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1421,5 +1421,5 @@
             return disputa
 
-    except (UniversoMudouSobATrava, RepasseDeDesligado, RepasseSemPerguntas) as exc:
+    except (RepasseDeDesligado, RepasseSemPerguntas) as exc:
         # Fora do atomic: o savepoint do repasse ja foi desfeito; o ato externo do chamador pode seguir.
         from core.observ import evento
```

**Devolver a linha antes do contrato.** Cai `test_abrir_assegura_toda_saida_com_o_dia_do_ponto` por retorno anterior à validação. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3469,4 +3469,5 @@
             if linha is None and not criada and dia is None:
                 return None, False, None
+            return linha, criada, dia
             contrato_de_saida(linha, dia)
         return linha, criada, dia
```

### Mutantes adicionais

**Cura 1. Retirar a publicação de `I23`.** Caem `test_I23_nao_conta_a_REABERTURA_dentro_do_minuto` e `test_I23_conta_a_REABERTURA_adiantada` pela ausência da linha. Execução do mutante com banco **[nao verificado]**. `app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:306`

```diff
diff --git a/app/chamados/management/commands/auditar_invariantes_chamados.py b/app/chamados/management/commands/auditar_invariantes_chamados.py
--- a/app/chamados/management/commands/auditar_invariantes_chamados.py
+++ b/app/chamados/management/commands/auditar_invariantes_chamados.py
@@ -1134,6 +1134,4 @@
                    & ~Exists(_ato_posterior_i23))))
         )
-        add('I23', 'Compensacao/SILENCIO (ato ou carimbo) > agora + 1 min',
-            PD.objects.filter(pk__in=_atos_i23.values('pergunta_id')).order_by('pk'))
         add('I19', 'pendencia_admin aberta e SEM recusa_motivo (sem dono)',
             PD.objects.exclude(pendencia_admin='').filter(recusa_motivo=''))
```

**Cura 3. Trocar a guarda do desligamento por materialização genérica.** Cai `test_abrir_assegura_toda_saida_com_o_dia_do_ponto` por saída sem linha fora da recusa declarada. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:203`

```diff
diff --git a/app/chamados/models.py b/app/chamados/models.py
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3579,5 +3579,5 @@
                 ex = _canonica(_linhas_do_fato) if _linhas_do_fato else None
                 if ex is not None:
-                    if ex.encerrada_no_desligamento():
+                    if ex.materializada_em is not None:
                         return None, False, None
                     # Volta 15b (aval E1-RETRATADA-NAO-E-FATO): a canonica que o fecho de X elegeu e sobre episodio
```

**Cura 4. Retirar a recusa que desfaz o repasse vazio.** Cai `test_RED_repasse_recusa_so_as_identidades_encerradas` na exigência de aviso quando todas as identidades foram recusadas. Execução do mutante com banco **[nao verificado]**. `app/chamados/tests/test_desligado_porta_do_chamado.py:361` `app/chamados/services/disputa_emissao.py:1399`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -1397,6 +1397,4 @@
             pendentes = perguntar_entradas_pendentes(
                 disputa, motivos_atualizados, identidades_recusadas=identidades_recusadas)
-            if (tentativas or identidades_recusadas) and not (any(tentativas) or pendentes):
-                raise RepasseSemPerguntas(MENSAGEM_RECUSA_REPASSE)
             # HX-ATA-NAO-SABE no AUTO-FECHO (30/08, corte Ronald): a resolucao abaixo
             # AFIRMA 'o juiz da jornada nao aponta marco faltante'. Quando o silencio
```

## 17/12 17:28 · sessao e7d5aea01e38 · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: revisão final do Opus para a B8 | onde: CLAUDE.md:173

## BLOQUEIO

**O bloqueio de `x_10` está encerrado.** `x_11` registra o teste da B8 executado sobre a B7 pela porta real. O helper chama `call_command`, e o diff de produção entre B7 e B8 acrescenta apenas a guarda de `minutos_previstos`. A rodada executou 30 testes e registrou as quatro falhas esperadas. `x_11_red_na_base_b7.txt:1` · `x_11_red_na_base_b7.txt:60` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:79` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`

- **A, falha da grade.** Cai no `assertIn` da linha 164, que exige a mensagem nominal para `col2`. A saída da B7 confirma o defeito de `x_7`: duas Pautas escritas, `sem_devido=0` e a filha de `col2` com `pago 60 -> devido None`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:164` · `x_11_red_na_base_b7.txt:24`
- **B, grade sem células.** Os três `subTest`, com pago `60`, `None` e `0`, chegam ao mesmo `assertIn` da linha 191 e falham pela ausência da mensagem nominal. Com `60`, a B7 escreve a Pauta parcial. Com `None` e `0`, ainda aponta diferença em `inconsistencias` e reencontra a Pauta criada na primeira iteração. Os três pagamentos estão cobertos e cada rodada exige `sem_devido=1` e nenhuma Pauta. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:185` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:191` · `x_11_red_na_base_b7.txt:33` · `x_11_red_na_base_b7.txt:42` · `x_11_red_na_base_b7.txt:51`
- **C, previsto zero válido.** O controle passa na B7 e cai com o mutante que troca `is None` por teste de falsidade. A asserção exige a filha `pago 60 -> devido 0`. A candidata registra 179 testes verdes. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:209` · `x_11_red_na_base_b7.txt:60` · `x_9_red.txt:1` · `x_9_red.txt:13`

A guarda da B8 exclui a pessoa antes de montar o plano, tanto em dry quanto em escrita. O ramo de falha da grade põe os cinco campos em `None` juntos. Os outros campos comparados recebem valores da apuração. A antiga recusa integral por ausência constava do comando e do teste. Nos cortes e avais pertinentes, a exigência é proteger o gravado, respeitar a lista fechada e levar ao DP os dois números apuráveis. Ordem de recusar o lote inteiro por ausência de apuração [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1346` · `x_1_diff.patch:1` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:188` · `app/docs/PROMPTS.md:1896` · `app/docs/CORTES.md:694`

Os blobs locais do comando e do teste batem com os índices dos diffs fornecidos. A identidade Git integral da cópia e a cronologia da primeira execução do RED [nao verificado]. `x_1_diff.patch:1` · `x_11_red_na_base_b7.txt:3` [nao verificado]

## FILA

**5 itens**, conforme `x_10_laudo_b8.md:1`.

## 17/12 17:24 · sessao 08b6d8a11005 · INTERVALO-TURNO-CURTO-1712-1710 · verificador · origem=Code

RESUMO: verde | proximo: registrar a regra no contrato e marcar a linha lei como RESPONDIDA | onde: x_aval_corrigido.txt:5 [nao verificado]

1. **C2.** A precisão resolve a divergência sem ampliar o literal. O aval preserva os minutos trabalhados que o motor apura. O C2 calcula uma média diagnóstica dos dias fechados e alinhados, usando a entrada e a saída reconhecidas pelo juiz menos o intervalo devolvido por ele. Um dia elegível de 240 min com 60 min cadastrados contribui com 180 min para essa média. `x_aval.txt:1` · `x_aval_corrigido.txt:3` · `app/escala/services/cadastro_realidade.py:301` · `app/ponto/juiz_batida.py:407`

   **Dinheiro e folha.** Nos leitores conferidos, o C2 gera um aviso de revisão do cadastro. O `DiaPago` recebe os períodos do motor, a exportação lê os fechamentos e a contagem de dias trabalhados para DSR usa o dia da jornada dos períodos apurados. `app/escala/services/cadastro_realidade.py:752` · `app/ponto/services/fechamento.py:1428` · `app/ponto/services/dia_pago.py:202` · `app/folha/export.py:898` · `app/ponto/motor_calculo_v2.py:2872`

   **Contagem operacional.** Sim, por causa no vigia. A assinatura C2 vem sem data e fica fora de `dias_na_lista`, mas pode pôr o colaborador na lista geral. Para um dia elegível com célula, sem porta e sem pergunta viva, isso pode trocar a causa `e` pela `d`. O contador da causa muda. O total `fio_morto_alcance` soma o dia nos dois casos. `app/escala/services/cadastro_realidade.py:316` · `app/escala/services/cadastro_realidade.py:1297` · `app/chamados/services/vigia_fio.py:198` · `app/chamados/services/vigia_fio.py:686` · `app/chamados/services/vigia_fio.py:704`

2. **Limiar.** Está claro. Somam-se os pares pelas pontas efetivas antes do desconto. Com 240 min, contam 240. Com 241 min e 60 min cadastrados, contam 181, com um só desconto no dia. Como nota para o contrato, explicitar que “mesmo dia” é o **dia da jornada** e escrever um caso de borda em que as batidas brutas passam de 240, mas as pontas efetivas dão 240. Vale fixar nesse caso que a comparação usa a duração sem truncar os segundos, como faz o motor. `x_aval_corrigido.txt:2` · `app/docs/LEIS.md:119` · `app/ponto/motor_calculo_v2.py:2742` · `app/ponto/motor_calculo_v2.py:3514` · `app/ponto/motor_calculo_v2.py:3530`

3. **Regras vivas.** Não encontrei contradição no material conferido. O corte específico qualifica o “sempre” da L-032 para duração sem horário até 4 h sem pausa batida. A pausa com horário e a indenização seguem a L-032 e a L-031. O registro da obra documenta o `!` do motor no seu escopo, e a L-110 pede os casos pela regra antes do código. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:138` · `app/docs/BACKLOG.md:2900` · `CLAUDE.md:31` · `CLAUDE.md:119` · `.claude/skills/paradas-e-avais/SKILL.md:40`

Produção, equivalência com a `main` e efetivação dos registros no contrato, na linha `lei:` e no BACKLOG [nao verificado].

## 17/12 17:21 · sessao a926f6c5009e · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: comprovar o RED pela porta real na base B7 e registrar o controle de zero | onde: app/docs/PROMPTS.md:3225

## BLOQUEIO

**Falta a prova do RED na base pela porta real.** O corte exige a falha na asserção esperada no HEAD e a morte do mutante. O aval da obra também exige RED pela porta real antes da cura. `x_9` registra 179 testes verdes na candidata e falhas com mutantes. `x_3` registra A e B vermelhos em `_medir` isolado. A execução de A e B via `call_command` na base B7, a ordem RED antes da cura e a correspondência Git entre esta cópia e o diff contra a `main` ficam [nao verificado]. A cópia veio sem metadados Git. O bloqueio é de aceite da prova. `app/docs/PROMPTS.md:3224` · `app/docs/PROMPTS.md:3225` · `app/docs/CORTES.md:694` · `x_3_entrega.md:7` · `x_9_red.txt:1`

## Verificação do código

- **0. O bloqueio de `x_7` está curado na emissão.** Qualquer exceção que caia no `except` da grade, inclusive `_GradeSemCelula` quando todos os dias dentro do vínculo estão sem célula, põe os cinco campos em `None` juntos. A guarda de `minutos_previstos` roda antes da comparação e tira essa pessoa do plano em dry e em `--escrever`, com pago `60`, `None` ou `0`. Quando a grade responde, os cinco campos recebem somas ou contagens numéricas. Os demais campos comparados são preenchidos pela apuração. `causa_espelho` pode ficar `None` e está fora de `CAMPOS`. `app/ponto/services/fechamento.py:1188` · `app/ponto/services/fechamento.py:1241` · `app/ponto/services/fechamento.py:1289` · `app/ponto/services/fechamento.py:1306` · `app/ponto/services/fechamento.py:1323` · `app/ponto/services/fechamento.py:1346` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`
- **1 e 2. A chamada do devido usa o motor em memória.** `calcular_devido=True` pula o retorno direto do mensal guardado. A instância destacada recebe as cifras apuradas antes do recorte, portanto os 24 campos candidatos comparam gravado e apurado. `_NAO_NUMERO` exclui só `mes` e `ano`. Com `somente_leitura=True` e `lavrar_dias_pagos=False`, a chamada pula a escrita do mensal, a lavra de `DiaPago`, a Pauta automática e a trilha da guarda escritora. A emissão explícita vem depois e grava o JSON, a Pauta, sua trilha e o contador. Log, cache e alcance do hash estão na fila abaixo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:40` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:120` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159` · `app/ponto/services/fechamento.py:629` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1139` · `app/ponto/services/fechamento.py:1356` · `app/ponto/services/fechamento.py:1417` · `app/ponto/services/fechamento.py:1522` · `app/ponto/services/fechamento.py:1539` · `app/pautas/services.py:203`
- **3. A recusa integral por ausência era contrato do comando e do teste.** Os registros pertinentes exigem lista fechada, proteção do gravado e dois números quando houver diferença apurável. A ordem de parar fora da faixa em `LEI-H12H06-B-A` trata da faixa medida daquele ato. Ordem de recusar o lote por ausência de apuração [nao verificado]. O brief B8 manda identificar e contar `sem_devido` e seguir. PK inexistente ainda interrompe a medição. `x_1_diff.patch:1` · `x_2_brief.md:17` · `app/docs/CORTES.md:694` · `app/docs/PROMPTS.md:1896` · `app/docs/PROMPTS.md:3913` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:161` · `app/docs/LEIS.md:188` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102`
- **4. `propagar_falha=True` sobe a exceção que chega ao `except` externo como `RuntimeError`, com PK, competência e causa original.** Erro que escape antes do `try`, por exemplo em `apurar_por_fatia`, sobe no tipo original. Os dois interrompem `_medir` antes do JSON e da primeira Pauta, mesmo com uma pessoa anterior já medida. A falha capturada no bloco da grade chega como `sem_devido`. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1073` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`
- **5. A cifra muda o diagnóstico e o plano do JSON.** A identidade continua sendo cabeça não cancelada, inclusive feita pelo DP, na âncora empresa/competência com marca e `col<pk> AAAA-MM`. Se as filhas renderizadas diferem, dry e escrita avisam e somam `ja_divergente`, sem duplicar. Se houve convergência ao pago, a cabeça antiga também é avisada. Em `sem_devido` sai só o motivo da ausência. `--reverter` valida marca e schema, usa os PKs do JSON, pula as feitas e cancela pela porta da Pauta. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:175` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:195` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:234` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:253` · `app/pautas/services.py:311`
- **6. O texto explica ao DP a origem das duas cifras.** A cabeça identifica o gravado conferido naquele ato, chama o devido de cálculo de hoje e pede conferência no Domínio. As filhas mostram os valores por rubrica. A fórmula e a causa do delta ficam fora do texto. A sonda contou **435 diferenças em 761 pessoas** e **28 fora do universo**. Volume de Pautas emitidas e contagem de `sem_devido` após a guarda B8 [nao verificado]. O comando exige `--colabs`, faz dry por padrão e só emite com `--escrever` e arquivo novo de `--reversao`. Está em `FORA_DE_PIPELINE`. Chamador por cron ou UI [nao verificado]. `x_6_medida_da_09.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:53` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:64` · `app/pautas/services.py:113` · `app/config/crons.py:825` · `app/config/crons.py:913`
- **7. Motivos esperados dos REDs pela leitura do diff.** Contra a `main` fornecida, `123 → 0` cai no autoespelho `123 → 123`, a ausência cai na antiga recusa integral e o `ValueError` de `_forma_da_leitura` cai na recusa por falta de resposta, perdendo a causa. Contra B7, A cai porque a grade que lança ainda deixa o devido parcial entrar no plano. B cai porque falta a classificação nominal para pago `60`, `None` e `0`. C é controle verde em B7 e cai com a guarda por falsidade. O teste substituído perdeu a garantia de lote inteiro sem JSON nem Pautas para ausência legítima, conforme o novo contrato. O teste de exceção repõe essa garantia para falha técnica externa com uma pessoa. `x_1_diff.patch:1` · `x_3_entrega.md:7` · `x_9_red.txt:1` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:110` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:138` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:177` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:258` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:271`

## FILA

1. **Log e cache herdados da apuração B7.** Mesmo em dry, os ramos de batida sem vínculo e folga sem escala podem escrever `INFO` em `/app/logs/ponto.log`. O catálogo pode preencher `_CACHE` no processo e a partição de folgas usa cache local. Emissão efetiva de log ou escrita em cache persistente na rodada real [nao verificado]. `app/ponto/services/fechamento.py:1057` · `app/ponto/services/fechamento.py:1195` · `app/ponto/services/fechamento.py:1225` · `app/ponto/catalogo/ausencias.py:267` · `app/config/settings/saas.py:160` · `app/config/settings/saas.py:181`
2. **Alcance da prova do gravado.** O hash usa 12 caracteres de MD5 do mensal, exclui identidade e carimbos e deixa `DiaPago` fora. As fixtures comparam todas as colunas ORM das duas tabelas. Igualdade byte a byte do gravado da 09 real [nao verificado]. `app/ponto/portas/regen_exportada.py:35` · `app/ponto/portas/regen_exportada.py:62` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:148`
3. **Comparador herdado.** `_diferente` converte `Decimal` e `float` para `float` e exige delta absoluto estritamente maior que `0.015` na unidade do campo, com representação binária na fronteira. Ausente, `None`, vazio e zero podem se igualar. Se a conversão falha com `TypeError` ou `ValueError`, usa `(a or None) != (b or None)`. `NaN` convertido dá falso no teste de diferença. O aviso de Pauta antiga compara texto, com até quatro casas para `float` e `Decimal`. `app/ponto/portas/regen_exportada.py:342` · `app/pautas/services.py:105` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:244`
4. **Escrita parcial do lote, herdada.** O `atomic` é por pessoa. Se cair uma escrita posterior ou a conferência final de hash, as Pautas já confirmadas podem ficar com a reversão correspondente. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:182` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:221`
5. **Mordidas que faltam.** O dry de A inverte os argumentos, mas o comando ordena os PKs, então a ordem efetiva é a mesma. O mutante de leitura que falta é manter `somente_leitura=True` e ligar `lavrar_dias_pagos=True`, com controle que alcance a lavra fora da guarda. Retirar `somente_leitura` também troca o retorno para inteiro e derruba o `.get(pk)`. Faltou ainda provar, com um primeiro apurável e erro externo no segundo, que nenhuma Pauta nem reversão saiu. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:157` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:271` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:1417` · `app/ponto/services/fechamento.py:1575` · `x_9_red.txt:1`

## 17/12 17:16 · sessao e85b64957a75 · O317 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir o aceite da lavra e preservar o evento de célula, depois comprovar o RED | onde: app/ponto/portas/regen_exportada.py:291

A b2 cumpre parte do redesenho. A coordenação começa em `_trabalhar_o_par`, a chave tem empresa, colaborador, mês e ano, `mudou` continua decidindo a Pauta, e a REGEN conserva a escolha entre despacho direto e pedido durável. A árvore examinada está no diretório do hash informado. A identidade Git da árvore, a comparação com a ref `main` e o efeito em produção ficam [nao verificado]. `app/chamados/services/passivo_validado.py:528` · `app/chamados/services/passivo_validado.py:547` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/portas/regen_exportada.py:291` · `app/ponto/portas/celula.py:406`

## BLOQUEIO

1. **O contador aceita uma lavra com a grade incompleta e a b2 suprime a recuperação.** Se `grade_do_fechamento` falhar só na primeira leitura, o escritor grava `None` em previstos, abonados e realizados. Com a diária gravada, ele ainda soma um em `processados`. O retrato consulta a grade de novo e pode preencher o `DiaPago`, enquanto o mensal fica com `None`. A b2 publica a chave e pula o evento que, na base, podia recompor o mensal após a falha transitória. A Pauta própria também fotografa esse mensal incompleto. R3 injeta a falha no evento de batida, justamente depois dessa primeira leitura. `app/ponto/services/fechamento.py:1259` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1524` · `app/ponto/services/dia_pago.py:494` · `app/ponto/portas/regen_exportada.py:289` · `app/ponto/portas/regen_exportada.py:296` · `app/ponto/services/fechamento.py:2196` · `app/chamados/tests/test_o317_b1_lavra_unica.py:135`

2. **O filtro durável suprime o evento inteiro.** A base emitia um `EventoCelula` com pedido financeiro. O consumidor também usa essa linha para rejuntar, retratar e, pelas datas do lote, fabricar perguntas e decidir HE. A b2 pula o `INSERT` da chave coberta. A criação de uma célula de trabalho tem caminho que só grava a célula e inclui o dia em `_tocadas`. Se esse dia era o representante e nenhum outro emissor o publicou, os efeitos do consumidor para esse dia se perdem. Há ainda uma diferença na troca de CNPJ ou de corte. O consumidor relê a empresa e deriva a competência na hora de consumir. Um pedido eliminado antes do commit perde essa releitura, mesmo se o dia cair em outra chave quando a fila rodar. A ocorrência desses casos em produção está [nao verificado]. `app/ponto/portas/celula.py:343` · `app/ponto/portas/celula.py:381` · `app/ponto/portas/celula.py:1516` · `app/chamados/reconciliador.py:1608` · `app/chamados/reconciliador.py:1648` · `app/chamados/reconciliador.py:1671` · `app/chamados/services/fabrica_da_celula.py:297` · `app/ponto/services/ponta_pequena.py:110` · `app/colaboradores/views.py:1501`

3. **O RED exigido pelo aval tem resultado, mas o motivo de cada falha segue [nao verificado].** O anexo registra 1.085 testes verdes na candidata, sete falhas ao retirar a cura e falhas nos cinco mutantes. A saída raspada traz os nomes dos testes, sem a asserção atingida, os valores observados ou a identificação da base executada. O teste exige primeiro um plantio e uma batida ligada à pergunta. Uma falha nessas pré-condições também sairia como `FAIL`. O aval exige o RED pela porta real e a decisão do laço exige que ele morda a segunda escrita ou a perda do retrato. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:10` · `x_9_red.txt:25` · `app/chamados/tests/test_o317_b1_lavra_unica.py:71` · `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/docs/CORTES.md:690` · `app/docs/BACKLOG.md:1808`

## Conferência do laço

**1. Chamadores e efeito fora do lote.** O único chamador de produção localizado de `regenerar_em_exportada` é o passivo. Para uma chamada sem o atributo, a REGEN usa o despacho padrão. As entradas de `recalcular_por_evento` ficam assim. `app/chamados/services/passivo_validado.py:543` · `app/ponto/portas/regen_exportada.py:266` · `app/ponto/services/fechamento.py:2145`

| Caminho | Prova na cópia |
|---|---|
| Batida de chão, registro humano e regularização | Usam `registrar_batida`. O evento continua serializado. A mudança só alcança a criação que recebe uma instância marcada pelo passivo. `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/registro_batida.py:228` · `app/ponto/registro_batida.py:274` |
| HE e validação de chamado | Decisão de HE, revogação, folga aceita e resposta validada chamam sem o conjunto. A revogação conserva o recálculo no próprio `atomic`. O consumidor de célula pode perder seu disparo de HE, conforme o bloqueio 2. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` · `app/ponto/services/fechamento.py:2164` |
| Escala, feriado e lavra avulsa de célula | Escala e feriado chegam pelas portas existentes com os valores padrão. A lavra avulsa chama o mensal sem o conjunto. A reavaliação de falta espúria de feriado conserva seu gancho. `app/escala/signals.py:73` · `app/core/signals.py:35` · `app/ponto/services/cadastro_futuro.py:95` · `app/ponto/portas/celula.py:142` · `app/ponto/portas/celula.py:1563` · `app/chamados/signals.py:348` |
| Retratação, exclusão e restauração de batida | Retratação entra por `anotar`, com `criada=False`. Exclusão agenda diretamente. Restauração usa a porta de revisão síncrona. `app/ponto/registro_batida.py:267` · `app/ponto/registro_batida.py:387` · `app/ponto/registro_batida.py:398` · `app/ponto/registro_batida.py:419` · `app/ponto/registro_batida.py:446` |

**2–3. Escritas depois da REGEN e despacho da célula.** Entre a lavra e o commit do par, o caminho mostrado grava retrato, pedidos remanescentes, auditoria, Pauta e contador da Pauta. Outro escritor de Batida, Célula, Pergunta, Chamado ou HE nessa faixa, no `--apply` ordinário, fica [nao verificado]. A cauda da disputa roda fora do `atomic` do par. Com `atomic` externo ela pode rodar antes do commit externo e fechar o chamado-pai, cujo sinal pode rejulgar a célula. O cartório também pode adiar a escrita da ata para depois do commit. Esse é o insumo que a REGEN pode deixar de ver. Quando a nova ata muda e `salvar_e_emitir` agenda sua lavra, o mensal é atualizado por esse outro disparo, que pode apagar o retrato. Mensal permanentemente velho por calar o evento nesse caminho específico fica [nao verificado]. `app/ponto/portas/regen_exportada.py:280` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:478` · `app/chamados/services/passivo_validado.py:547` · `app/pautas/services.py:203` · `app/pautas/services.py:382` · `app/chamados/signals.py:44` · `app/chamados/signals.py:222` · `app/ponto/services/cartorio.py:2428` · `app/ponto/portas/celula.py:1543` · `app/ponto/services/dia_pago.py:393`

Na b2, `apos_julgar` segue `None` na REGEN. Antes, a célula já agendava o mensal pelos dias tocados ou inseria o pedido durável quando havia cobrança viva. Agora o direto recebe o conjunto e o durável adia o mesmo emissor até haver o retorno do escritor, dentro do mesmo `atomic`. As aquisições explícitas mantêm a ordem do diff. O `INSERT` durável passou para depois da lavra. Rejuntar e reavaliar falta espúria continuam no gancho pós-commit. `x_1_diff.patch:1` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/regen_exportada.py:294` · `app/ponto/portas/celula.py:270` · `app/ponto/portas/celula.py:406` · `app/ponto/portas/celula.py:577` · `app/ponto/portas/celula.py:608` · `app/ponto/services/fechamento.py:2258`

**4–5. Chave, instâncias e rollback.** O direto relê empresa e competência sob trava. Empresa diferente ou competência vizinha escapam do filtro quando o despacho chega ao callback. Dois vínculos em trechos distintos recebem o mesmo conjunto e precedem uma única chamada ao escritor; dias com dois donos são contados como ambíguos. O lote separa colaboradores e competências por par. A rota durável tem a ressalva do bloqueio 2. `app/ponto/services/fechamento.py:2187` · `app/ponto/services/fechamento.py:2254` · `app/ponto/portas/regen_exportada.py:243` · `app/ponto/portas/regen_exportada.py:272` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:534`

O atributo vale por identidade Python. O lote marca as instâncias relidas e os titulares que passa à unidade. Os ramos `hora` e `data_hora` usam `disputa.colaborador`; a irmã reconsultada recebe a mesma `disputa` do chamador. Uma instância nova do mesmo PK fica sem o atributo. Uma recarga que conserva a própria instância conserva o canal. O callback guarda a referência ao conjunto mesmo após o `ExitStack` remover o atributo. Em escopos marcados aninhados, a saída restaura o atributo anterior; cada par recebe seu conjunto. Exceção e recusa desfazem o `atomic` do par, e callbacks de savepoints revertidos caem com eles. A repetição usa outro conjunto e o classificador pula o que já tem registro. R6 cobre transação externa revertida e reaplicação, com a batida seguinte em `self.colab`, uma instância diferente da marcada pelo lote. Prova dinâmica com a **mesma** instância reutilizada ou com dois atos bem-sucedidos aninhados [nao verificado]. `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:433` · `app/chamados/services/passivo_validado.py:449` · `app/chamados/services/passivo_validado.py:533` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/services/materializacao.py:1703` · `app/chamados/services/materializacao.py:1827` · `app/chamados/services/materializacao.py:1989` · `app/ponto/registro_batida.py:255` · `app/ponto/services/fechamento.py:2180` · `app/ponto/services/fechamento.py:2220` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

**6. Sem lavra e dependentes.** Na 09 entregue, a GUARDA veta o escritor e o retrato. Com zero processados, inclusive falha da diária que reverte sua escrita, a chave fica vazia e os pedidos que já existiam seguem suas rotas. Se a exceção sobe pela REGEN, o par volta. Mensal aprovado ou exportado barra o plantio novo pela F6. Um evento independente ainda pode recalcular cifras preservando o carimbo. O `continue` do filtro pula o escritor, a coleta de `pautas_dp` e `apos_lavra`. A revogação de HE usa `apos_lavra` no ramo síncrono, antes desse filtro. A reversão de célula do `aplicar_col900` usa `pautas_dp` e chega sem o conjunto. O efeito que a b2 remove na chave é a possível Pauta financeira do evento. A Pauta própria do passivo continua no par. `app/ponto/services/fechamento.py:1084` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1463` · `app/ponto/services/fechamento.py:1524` · `app/ponto/services/dia_pago.py:485` · `app/ponto/janelas.py:101` · `app/ponto/registro_batida.py:205` · `app/ponto/portas/regen_exportada.py:291` · `app/ponto/services/fechamento.py:2164` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/he.py:549` · `app/ponto/management/commands/aplicar_col900.py:187` · `app/chamados/services/passivo_validado.py:547`

**7. O que cada RED deve acusar.** R1 conta escritas no mensal e na diária até depois do consumidor. R2 cobra o rótulo `retrato` e minutos previstos. R3 cobra a única Pauta após induzir a falha de grade na segunda passagem. R4 conta escritas antes de conferir a chave, com hashes iguais. R5 distingue a lavra vizinha no commit da lavra pelo consumidor e verifica a baixa do pedido durável. R6 cobra rollback, próxima batida e reaplicação, em três etapas. O anexo confirma quais testes ficaram vermelhos, com a asserção exata de cada falha [nao verificado]. Faltaram sobretudo a falha transitória **na primeira** leitura da grade e um mutante que preserve a contagem financeira mas elimine a entrega não financeira do evento. Também falta um mutante que vaze o atributo apenas na instância marcada. O mutante global de R6 alcança até a instância da fixture. `app/chamados/tests/test_o317_b1_lavra_unica.py:84` · `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131` · `app/chamados/tests/test_o317_b1_lavra_unica.py:148` · `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208` · `x_9_red.txt:2` · `x_9_red.txt:18`

## FILA

1. **Despachos preexistentes fora do filtro.** A limpeza de julgamento de célula futura pode passar por `salvar_e_emitir` e agendar sem o conjunto. Se o dia pertencer à mesma janela, ainda há caminho para relavrar depois da REGEN. Também há relavra independente pelo cartório adiado e retomada de regularização após fechar disputa. Esses caminhos já existiam. Frequência e efeito no recorte fornecido [nao verificado]. `app/ponto/portas/celula.py:357` · `app/ponto/portas/celula.py:1553` · `app/ponto/portas/celula.py:1789` · `app/ponto/services/cartorio.py:2428` · `app/chamados/signals.py:138`
2. **Travas e relógio preexistentes.** O passivo toma Colaborador no topo. O ramo de cobrança viva pode pedir Empresa depois. O evento serializado e o TXT tomam Empresa primeiro. O `hoje` da regeneração vem do comando, enquanto cartório e escritor mensal ainda têm leituras próprias de tempo. O diff mantém esses pontos. Reprodução de espera circular e virada do dia com efeito no gravado [nao verificado]. `app/chamados/services/passivo_validado.py:432` · `app/chamados/services/materializacao.py:2370` · `app/ponto/portas/celula.py:270` · `app/ponto/services/fechamento.py:2258` · `app/folha/views.py:135` · `app/chamados/management/commands/materializar_passivo_validado.py:86` · `app/ponto/services/cartorio.py:2405` · `app/ponto/services/fechamento.py:824`
3. **Agrupamento preexistente.** A seleção agrupa por colaborador e competência. Sob trava ela reconfirma a janela e a condição de entrega, mas a foto comparada prescinde do ID da empresa. Uma transferência que preserve essas duas respostas pode passar pela reconferência. Na competência livre, cada batida nova segue com o próprio callback. São limites anteriores ao redesenho. `app/chamados/services/passivo_validado.py:393` · `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:437` · `app/chamados/services/passivo_validado.py:490` · `app/chamados/services/passivo_validado.py:537` · `app/ponto/registro_batida.py:228`

O diff reaproveita o juiz da janela e o escritor financeiro existentes. O `Single Writer Principle` fica comprovado apenas para os despachos cobertos no caminho feliz. A fatia B1 segue pré-requisito do apply, que também depende de aval. `app/ponto/services/fechamento.py:1918` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/regen_exportada.py:280` · `app/docs/BACKLOG.md:2009`

## 17/12 17:14 · sessao 825f9962dc8a · INTERVALO-TURNO-CURTO-1712-1710 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a afirmação de que o C2 não conta dia | onde: app/chamados/services/vigia_fio.py:686

1. **O recorte do cálculo cabe no literal.** A preservação dos minutos trabalhados até 240 min e a manutenção do C2 fora da obra são compatíveis com o aval. O C2 desconta a duração cadastrada na média que compara com a jornada declarada. Em um dia elegível de 240 min com 60 min cadastrados, entram 180 min nessa média. Os caminhos conferidos de pagamento, exportação e dias trabalhados usam, respectivamente, os minutos do motor, a classificação da folha e os períodos apurados. `x_aval.txt:1` · `x_aval_corrigido.txt:3` · `app/ponto/juiz_batida.py:407` · `app/escala/services/cadastro_realidade.py:304` · `app/ponto/services/dia_pago.py:202` · `app/folha/fora_da_folha.py:151` · `app/ponto/motor_calculo_v2.py:2872`

   **A divergência está na contagem operacional.** O C2 gera uma assinatura sem data. Ela fica fora de `dias_na_lista`, mas pode ser a única razão de o colaborador aparecer na lista geral. Para um dia elegível sem porta e sem pergunta viva, essa presença pode trocar a causa `e` pela `d` no censo. O total `fio_morto_alcance` soma o dia nos dois casos. A precisão é dizer que o C2 fica fora da apuração de horas e da folha e pode influenciar a contagem de dias por causa no vigia. `x_aval_corrigido.txt:3` · `app/escala/services/cadastro_realidade.py:316` · `app/escala/services/cadastro_realidade.py:1297` · `app/chamados/services/vigia_fio.py:198` · `app/chamados/services/vigia_fio.py:686` · `app/chamados/services/vigia_fio.py:705`

2. **O limiar está claro. A base de medição precisa ser explícita.** Sem pausa batida, 240 min antes do desconto contam como 240. Com 241 min e 60 min cadastrados, contam 181. Falta dizer que o limiar usa o tempo que o motor reconhece pelas pontas efetivas antes do desconto, inclusive quando as batidas brutas e as pontas efetivas ficam em lados diferentes dos 240 min. Vale explicitar a soma dos pares do mesmo dia e um único desconto da duração cadastrada. É nota de implementação. `x_aval_corrigido.txt:2` · `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:1950` · `app/ponto/motor_calculo_v2.py:2742` · `app/ponto/motor_calculo_v2.py:3514` · `app/ponto/motor_calculo_v2.py:3530`

3. **Além da frase sobre o C2, não encontrei outra contradição normativa no material conferido.** O corte específico qualifica o “sempre” da L-032 para duração sem horário em jornada de até 4 h sem pausa batida. O intervalo com horário segue a L-032, e a indenização segue a L-031. Explicitar a exceção no contrato dá ao construtor o caso esperado antes do código e preserva o escopo literal. `app/docs/CORTES.md:700` (anexo) · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:82` · `x_aval_corrigido.txt:4` · `CLAUDE.md:31` · `CLAUDE.md:39` · `.claude/skills/paradas-e-avais/SKILL.md:40`

Ocorrências em produção, equivalência da cópia com a `main`, registro no contrato e marcação `RESPONDIDA` [nao verificado].

## 17/12 17:13 · sessao f0336cbccaca · HJ026-DOMINGO-1712-1705 · verificador · origem=Code

RESUMO: vermelho | proximo: seguir com os dez REDs e localizar o corte; pedir ao Ronald aval literal para a cura | onde: app/docs/CORTES.md:691

1. **A V6 corrige o gabarito dos REDs.** A antecipação integra a mesma jornada e vai à Gestão de HE para decisão. O teto diário de previsto + 4 h vira sinal C9, o limite de 26 h segue cortando e o separador entre pausa e jornada segue a classe. A ampliação está em `x_aval_corrigido.txt:5`, que declara liberada a espera até o pouso. O literal manda fazer os REDs e localizar o corte. `x_aval.txt:1` · `x_aval_corrigido.txt:1–5` · `app/docs/PROMPTS.md:2829` · `app/docs/PROMPTS.md:2852` · `CLAUDE.md:31`

2. **Falta o Ronald liberar a troca para esta fatia.** A opção (c) mantém o teto e lista os pares separados. Na cópia, `parear_turnos` deixa a entrada aberta e a saída órfã, e o leitor atual do C9 exige essa separação. A V6 define o resultado esperado. O encerramento posterior deixou a PAR sem pouso, e o RELATO registra lista ao DP e bateria v3 para as jornadas acima do teto. Frase que falta, se Ronald quiser liberar a cura. `app/docs/PROMPTS.md:1599` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:1453` · `app/ponto/turnos.py:193` · `app/docs/CORTES.md:691` · `app/docs/RELATO.md:15`

   > Para os dez casos da HJ026-DOMINGO, autorizo nesta fatia substituir o corte do teto diário por sinal C9 com o par fechado, mantendo o corte de 26 h e o separador da classe. Vale a opção (c) para os demais casos. A cura fica fora de `ponto/motor_calculo_v2.py` e preserva o gravado da comp 11, inclusive por evento.

3. **Sobra uma segunda divergência, na proteção da comp 11.** O literal proíbe tocar a competência. O corrigido põe DIFF e rito como condições para mexer no gravado. A proibição deve valer também por evento. Na cópia, `recalcular_por_evento` chama o fechamento e a guarda lista só a comp 09. A medição cabe em sombra, em leitura. Exportação da 11, regravação efetiva e envio dos três casos à lista do admin ficam [nao verificado]. `x_aval.txt:1` · `x_aval_corrigido.txt:6–7` · `CLAUDE.md:189` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `app/docs/LEIS.md:124` · `app/docs/CORTES.md:691` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:2195`

## 17/12 17:12 · sessao 25f6fc99513e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: validar os REDs no pareador e no espelho e medir a frota antes de qualquer pouso | onde: app/ponto/turnos.py:1453

## 1. Onde o par se corta

**Confirmado.** Os marcos `21:30 → 05:42` dão **492 min previstos + 240 = 732 min**. O ramo `HX-TETO-ENVELOPE` compara esse teto com a distância **da entrada à saída do mesmo par**. Acima de 732, ele carimba o motivo, deixa a entrada aberta e emite a saída órfã. A exceção L-084 exige as duas pontas a mais de 3 h dos marcos. Aqui a saída está a menos de 1 h do marco. A sonda fechou os dez domingos e o caso de 02/11 ao substituir o teto do dia pelo envelope do chamador. `app/ponto/turnos.py:85`, `app/ponto/turnos.py:1440`, `app/ponto/turnos.py:1453`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`, `x_4_sonda.py:15`.

| Leitor | Efeito nos pares da sonda | Dentro do motor? |
|---|---|---|
| `_fechar_aberto_com_saida_seguinte` | Encontra a saída órfã seguinte e volta a recusá-la acima de 732 min. Também aplica a guarda quando a candidata vem pela posição da L-115. `app/ponto/turnos.py:1050`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1077` | Fora |
| `_fechar_aberto_na_pausa_sem_volta` | Também recusa acima de 732 min, quando a candidata é a última `S` interna do turno e existe fato posterior. A `S` órfã destes casos já saiu em outro turno. `app/ponto/turnos.py:1151`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1168` | Fora |
| Absorção de pausa | Tem guarda própria por `cont_max_s`, de 14 h no pareador padrão. Pode abrir o turno antes do ramo `S` se uma candidata a pausa estourar esse limite. Os 778–782 min cabem nas 14 h. `app/ponto/turnos.py:1177`, `app/ponto/turnos.py:1356`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13` | Fora |
| `_data_do_turno` | Usa o teto a partir do **marco de início da véspera** para atribuir uma `S` órfã ou uma entrada de madrugada. Nestes casos, a `S` às 06h28–06h32 cabe antes de 09h42, quando a véspera tem aqueles marcos. Com o par fechado e entrada à tarde, o dia é o da entrada. `app/ponto/turnos.py:236`, `app/ponto/turnos.py:298`, `app/ponto/turnos.py:305`, `app/ponto/turnos.py:309` | Fora |
| Pareamento do motor | `turnos_via_autoridade` chama o mesmo `parear_turnos`; `_turnos_do_juiz` também chega a ele por `turnos_de_batidas`. O adaptador traduz `S` órfã em anomalia. A ata só substitui o resultado quando consegue provar o período. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/motor_calculo_v2.py:578`, `app/ponto/motor_calculo_v2.py:678`, `app/ponto/motor_calculo_v2.py:985`, `app/ponto/turnos.py:1544`, `app/ponto/adaptador_motor.py:62` | Chamadores dentro, corte fora |
| Espelho e HE | O espelho lê o turno do juiz. A grade tem regra própria de atribuição de marco e pode deixar a entrada em `missing`. A janela de HE recorta a **ponta efetiva para cálculo** após receber o par. `app/ponto/services/espelho.py:630`, `app/escala/utils.py:2050`, `app/ponto/motor_calculo_v2.py:1885`, `app/ponto/services/espelho.py:746` | Espelho e grade fora, aplicação da janela dentro |

## 2. Menor cura e consequência para os casos antigos

Para esta fatia, a menor mudança demonstrável é **fechar o `E→S` válido no juiz que já o recebeu e publicar o excesso como sinal C9**. A sonda demonstra essa mudança para os onze pares. A promoção da mesma regra para todos os caminhos exige conferir também os dois pós-passes, a absorção e a atribuição da véspera. A distância de **11 h é de uma saída ao início da jornada seguinte**, nunca da entrada à saída do próprio par. Uma `E` de novo plantão conserva seu papel de entrada. `app/docs/CORTES.md:698`, `app/docs/PROMPTS.md:2829`, `app/ponto/turnos.py:1050`, `app/ponto/turnos.py:1356`, `app/ponto/turnos.py:1453`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`.

Há uma divergência de alcance para devolver ao chat. O aval da fatia cita a **V3**, que retira o corte por duração. A **V6** manda o teto do dia virar C9 e preserva as **26 h** e os separadores de pausa por classe. A candidata encerrou sem pouso. Para os onze pares, as duas redações dão o mesmo resultado no fecho principal. Para retirar **todo** limite de duração, é preciso resolver a precedência. No motor há ainda a guarda de 26 h que zera o noturno e a atribuição de períodos com herança de até 6 h. Se a construção exigir mudança nessas linhas, **PAREI !**, com o efeito de cada uma no cálculo. `app/docs/PROMPTS.md:2829`, `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:692`, `app/docs/CORTES.md:698`, `app/ponto/motor_calculo_v2.py:94`, `app/ponto/motor_calculo_v2.py:2665`.

- **879, 17/10.** O RED antigo traz `6x1 20:00–05:00`, pausa `00:00–01:00`, `E 16/10 19:55`, `E 17/10 08:00` identificada como botão errado e `S 18/10 05:27`. A regra antiga deixa os turnos abertos. Tirar só o corte permite aceitar um `E→S` de **1.287 min brutos** feito com a entrada errada. O próprio RED registra **1.227 min** na apuração anterior. A V3 resolve a duração de um **par válido**. A decisão sobre qual papel dar à marca das 08:00 nesse caso segue [nao verificado]. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32`, `app/docs/PROMPTS.md:2829`.
- **451, 23/10.** A retirada do teto fecha `23/10 06:52 → 24/10 07:00`, **1.447 min na medida da sonda**, com marcos `19:00–07:00`, e preserva o par seguinte. O aval manda este caso à lista do admin pela L-099. A sonda prova o fecho geométrico e o encaminhamento está escrito. Se a primeira entrada descreve trabalho efetivo ou é batida errada fica [nao verificado]. `x_3_sonda.txt:23`, `x_3_sonda.txt:24`, `app/docs/CORTES.md:698`, `app/docs/LEIS.md:124`.
- **Cadastro x Realidade, COL129 (c).** O aval de 28/10 registrou 30. A resposta de 29/10 fixou **33**, dono pelo juiz existente, e **155 como CADASTRO**. Hoje C9 exige carimbo, entrada ainda aberta e saída ainda órfã. Ao fechar o par, ele desaparece dessa leitura. Para cumprir a V6, o próprio juiz precisa publicar **o excesso sobre o teto do dia em par fechado**, e C9 precisa ler esse fato e exibir o estado real do par. Os 33 ficam como referência histórica do aval. O total da nova leitura fica [nao verificado]. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:1609`, `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:190`, `app/ponto/services/teto_na_lista.py:68`, `app/escala/services/cadastro_realidade.py:431`.

Para **879 e 451**, falta um critério vigente que distinga, com aquelas marcas, jornada real longa de borda errada ou faltante. **Opção A:** aceitar o papel disponível quando a geometria fecha e levar o excesso e a divergência à lista do admin. Custo: um erro de botão pode virar trabalhado e afetar rubricas antes da conferência, como documentado no 879. **Opção B:** quando houver evidência de papéis incompatíveis ou duas leituras plausíveis, manter o dia aberto para confirmação do supervisor. Custo: trabalho real fica pendente até a resposta, e o contrato precisa dizer que evidência dispara essa revisão. A V4 descreveu esse tratamento, e a V6 substituiu o texto anterior. A L-099 já dá o destino administrativo do problema de dado. `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/docs/PROMPTS.md:2839`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:124`.

## 3. Da entrada antecipada à Gestão de HE

**Sim, na apuração, se a janela estiver vigente, a ponta ainda estiver sem decisão e os minutos excederem o piso após descontar a extra declarada.** Antes de autorização, a entrada efetiva do cálculo vai para o marco ou para o limite deslocado pela extra declarada. A antecipação continua visível como fato do par. Os dez domingos somam **2.404 min brutos antes do marco**. O raspado deixa [nao verificado] o cadastro efetivo de HE e a decisão vigente de cada dia. `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1830`, `app/ponto/motor_calculo_v2.py:1879`, `app/ponto/janela_he.py:127`, `app/docs/LEIS.md:117`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`.

1. **Com a entrada atribuída na grade**, `marcar_pontas_fora` mede a antecipação pelo `delta` e publica a ponta. O riscado lê o recorte efetivo do motor. O builder já pode recolocar a borda do par fechado na célula vazia, sujeito às guardas de identidade, proximidade e L-084. `app/ponto/janela_he.py:203`, `app/ponto/janela_he.py:276`, `app/ponto/janela_he.py:304`, `app/escala/utils.py:2097`, `app/escala/utils.py:2137`, `app/escala/utils.py:2197`.
2. **Se a entrada continuar `missing`**, o caminho O145 exige a **linha já existente do motor** `chegada fora da janela de HE`, publicada quando a ponta passa do teto de HE. `pontas_do_relato` confere dia e marco e converte essa linha em pendência. A correção do fecho pode alimentar esse caminho sem edição do motor. O aviso de HE e o sumiço da falsa falta são duas asserções do RED, porque o aviso pode nascer mesmo com a célula `missing`. `app/ponto/motor_calculo_v2.py:1852`, `app/ponto/motor_calculo_v2.py:1895`, `app/ponto/janela_he.py:357`, `app/ponto/janela_he.py:391`, `app/ponto/services/espelho.py:760`, `app/ponto/services/espelho.py:868`.
3. **Publicação.** O espelho expõe `he_fora_da_janela` e o estado do dia. A lavra lê essas pontas, usa `sem_decisao` quando não há decisão vigente e publica o retrato que a tela Gestão de HE consulta. O cron da Gestão deixa de relavrar a competência anterior quando entregue. Assim, um RED pode provar a pendência calculada da comp 11 sem alterar o retrato exportado. A aparição na tela de produção após a cura fica [nao verificado]. `app/ponto/services/espelho.py:810`, `app/ponto/services/espelho.py:948`, `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/he_pendente_lavrado.py:311`, `app/ponto/services/he_pendente_lavrado.py:328`, `app/ponto/views.py:944`, `app/templates/ponto/espelho.html:204`.

## 4. Mensal da comp 11 exportada

O escritor automático é o **Fechamento Online por evento**. O registro da batida entrega os dias julgados a `recalcular_por_evento`, que agenda no `on_commit`, resolve a competência e chama `recalcular_fechamento_mes`. É esse serviço que atualiza `FechamentoMensal`; a trilha da exportada preserva a versão do TXT e publica o movimento para o DP. `app/ponto/registro_batida.py:255`, `app/ponto/services/fechamento.py:2190`, `app/ponto/services/fechamento.py:2212`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1522`.

A **`GUARDA_COMPETENCIA` contém apenas 09/2026** e barra a escrita nas empresas que a entregaram. A comp 11 está fora desse mapa. A guarda `HX-REGEN-NAO-TOCA-EXPORTADO` na regeneração de célula tem escopo próprio, assim como o veto de entregue na porta E4B. Nenhuma dessas duas guardas cobre o recálculo genérico por batida da 11. **O aval de proteger a 11 precisa ser satisfeito antes de expor a cura ao escritor automático.** Se algum evento já regravou essas linhas em produção, [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:747`, `app/ponto/services/fechamento.py:828`, `app/ponto/services/fechamento.py:2232`, `app/ponto/portas/celula.py:244`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:698`.

## 5. Casos RED para o contrato

**Montagem dos casos noturnos.** Usar marcos `21:30 → 05:42` em D/D+1, sem pausa na fixture, janela vigente, piso 0, zero extra declarada, saída ativa e sem decisão. Nos dois controles de dezembro, esses marcos são **escolha da fixture**. Os marcos reais desses dois dias ficam [nao verificado]. A coluna de minutos é o **realizado de relógio esperado na fixture**. O líquido real depende da pausa, e o pago vem de `DiaPago`. Há valores de `vao_min` na sonda um minuto abaixo da subtração dos horários exibidos, pois o leitor usa segundos e trunca, enquanto o realizado abaixo usa as marcas ao minuto. `x_3_sonda.txt:3`, `x_3_sonda.txt:13`, `x_3_sonda.txt:21`, `x_3_sonda.txt:22`, `app/ponto/turnos.py:216`, `app/ponto/turnos.py:722`, `app/ponto/services/espelho.py:835`, `app/ponto/janela_he.py:272`.

| Colab | Dia da jornada | Batidas e par esperado | Realizado min | Gestão de HE pendente, antes + depois | Fonte |
|---:|---|---|---:|---:|---|
| 129 | 25/10 | 25/10 17:30 → 26/10 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:4` |
| 129 | 01/11 | 01/11 17:30 → 02/11 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:5` |
| 129 | 08/11 | 08/11 17:30 → 09/11 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:6` |
| 129 | 15/11 | 15/11 17:30 → 16/11 06:30 | 780 | 240 + 48 | `x_3_sonda.txt:7` |
| 129 | 29/11 | 29/11 17:32 → 30/11 06:32 | 780 | 238 + 50 | `x_3_sonda.txt:9` |
| 155 | 25/10 | 25/10 17:28 → 26/10 06:29 | 781 | 242 + 47 | `x_3_sonda.txt:14` |
| 155 | 01/11 | 01/11 17:29 → 02/11 06:31 | 782 | 241 + 49 | `x_3_sonda.txt:15` |
| 155 | 15/11 | 15/11 17:29 → 16/11 06:32 | 783 | 241 + 50 | `x_3_sonda.txt:17` |
| 155 | 22/11 | 22/11 17:30 → 23/11 06:28 | 778 | 240 + 46 | `x_3_sonda.txt:18` |
| 155 | 29/11 | 29/11 17:28 → 30/11 06:29 | 781 | 242 + 47 | `x_3_sonda.txt:19` |
| 129 | 02/11 | 02/11 17:31 → 03/11 06:30 | 779 | 239 + 48 | `x_3_sonda.txt:3`, `x_3_sonda.txt:5` |
| 155 | 10/12 | 10/12 18:29 → 11/12 06:28 | 719 | 181 + 46 | `x_3_sonda.txt:21` |
| 155 | 13/12 | 13/12 18:29 → 14/12 06:29 | 720 | 181 + 47 | `x_3_sonda.txt:22` |

**Espelho esperado em cada linha:** duas batidas reais no dia de início, par fechado, realizado da tabela e aviso **“HE fora da janela … sem decisão”**, com **zero HE automática pelas pontas**. Ausência do aviso `EM ABERTO — falta entrada 21:30`. Em **129, 01–02/11**, afirmar também dois pares distintos: `02/11 06:30 → 17:31` dá **661 min de descanso**. Em **155, 10 e 13/12**, o fecho é controle verde da sonda, e os valores de HE são expectativas da fixture. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/PROMPTS.md:2829`, `app/templates/ponto/espelho.html:202`, `app/templates/ponto/espelho.html:204`, `x_3_sonda.txt:5`, `x_3_sonda.txt:21`, `x_3_sonda.txt:22`.

| Controle sintético | Cadastro e batidas | Dia, par e minutos | Gestão de HE e espelho |
|---|---|---|---|
| **155**, dois plantões com exatamente 11 h de descanso | 14/12 `07:00–19:00`, 15/12 `06:00–18:00`. Bater `E 07:00 S 19:00` e `E 06:00 S 18:00`, sem pausa na fixture. | Um par em 14/12 e outro em 15/12, **720 min em cada dia**. | **0 pendência**. Dois dias fechados com suas próprias pontas. `app/docs/PROMPTS.md:2829`, `app/docs/LEIS.md:119`, `app/ponto/janela_he.py:282` |
| **155**, saída esquecida | 14 e 15/12 `08:00–17:00`. Bater apenas `E 14/12 08:00`, depois `E 15/12 08:00`, `S 15/12 17:00`, sem pausa na fixture. | 14/12 aberto, **0 min provados por par fechado**. 15/12 fecha `08:00–17:00`, **540 min**. | **0 pendência de HE**. Em 14/12, `EM ABERTO — falta saída 17:00`, para regularização de batida. Em 15/12, par fechado. `app/ponto/turnos.py:1050`, `app/ponto/turnos.py:719`, `app/docs/LEIS.md:124`, `app/templates/ponto/espelho.html:202` |

**Linha para o RELATO.** `HJ026-DOMINGO: 10 domingos + 129 em 02/11 separados pelo teto de 732 min no fecho E→S; a pós-passagem recusa a mesma saída; falta RED pela porta real e medida de frota 10/11/12.` `app/ponto/turnos.py:1453`, `app/ponto/turnos.py:1077`, `x_3_sonda.txt:3`, `x_3_sonda.txt:13`.

## 6. Quanto afeta e sonda pronta

Falta o **censo da frota de batidas apuráveis por competência**, com pares ainda separados pelo teto do dia, colaboradores atingidos e cobertura da leitura. A medida fornecida traz **13 jornadas em 7 colaboradores na comp 11** no recorte daquela sonda. O total comparável da frota em 10, 11 e 12 fica [nao verificado]. `pares_separados_pelo_teto` conta o corte do **teto do dia** que sobreviveu às pós-passagens. Absorção e envelope de 26 h têm outros ramos. `x_5_medida_comp11.md:32`, `app/ponto/turnos.py:190`, `app/ponto/turnos.py:1356`, `app/ponto/turnos.py:1457`.

O script usa a janela de cada empresa, inclui colaboradores com batidas apuráveis independentemente da situação atual e agrega pelo **dia do turno**. Usa a vizinhança do juiz para conservar saídas na borda, deduplica por PK das duas batidas e imprime somente agregados. Uma competência com `erros > 0` tem contagem parcial. A execução com banco fica [nao verificado]. `x_4_sonda.py:1`, `app/ponto/janelas.py:66`, `app/ponto/turnos.py:1848`, `app/ponto/turnos.py:2992`, `app/ponto/turnos.py:3227`.

```python
import datetime as dt
from collections import Counter

from django.utils import timezone

from colaboradores.models import Empresa
from ponto import turnos as T
from ponto.janelas import janela_fechamento

ANO = 2026
MESES = (10, 11, 12)
agora = timezone.now()

batidas = Counter()
universo = {mes: set() for mes in MESES}
atingidos = {mes: set() for mes in MESES}
pares = {mes: set() for mes in MESES}
erros = Counter()


def meia_noite(dia):
    return timezone.make_aware(dt.datetime.combine(dia, dt.time.min))


for empresa in Empresa.objects.only("pk", "dia_inicio_competencia").order_by("pk"):
    janelas = {mes: janela_fechamento(mes, ANO, empresa) for mes in MESES}
    inicio = min(ini for ini, _ in janelas.values())
    fim = max(fim for _, fim in janelas.values())
    pad_ini, pad_fim = T.janela_com_pad(inicio, fim)
    candidatos = {}

    for mes, (ini, fim) in janelas.items():
        qs = T.batidas_apuraveis(None, meia_noite(ini), agora).filter(
            colaborador__empresa_id=empresa.pk,
            timestamp__lt=meia_noite(fim + dt.timedelta(days=1)),
        )
        batidas[mes] += qs.count()
        ids = set(qs.order_by().values_list("colaborador_id", flat=True).distinct())
        universo[mes].update(ids)
        for cid in ids:
            candidatos.setdefault(cid, set()).add(mes)

    for cid, meses_do_colab in sorted(candidatos.items()):
        try:
            turnos = T.turnos_do_colab(cid, pad_ini, pad_fim, ate=agora)
            separados = T.pares_separados_pelo_teto(turnos)
        except Exception:
            erros.update(meses_do_colab)
            continue

        for par in separados:
            dia = par["data_turno"]
            for mes, (ini, fim) in janelas.items():
                if ini <= dia <= fim:
                    pares[mes].add((par["entrada"].pk, par["saida"].pk))
                    atingidos[mes].add(cid)
                    break

print("apurado_ate", timezone.localtime(agora).isoformat())
for mes in MESES:
    print(
        f"{mes:02d}/{ANO} batidas_apuraveis={batidas[mes]} "
        f"colabs_com_batida={len(universo[mes])} "
        f"pares_separados_pelo_teto={len(pares[mes])} "
        f"colabs_atingidos={len(atingidos[mes])} erros={erros[mes]}"
    )
```

## 17/12 17:12 · sessao 5c7e14209555 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/deploy.sh:149

**DECIDIDO PELA LEI 7b, PRINCÍPIO e PARADA 3(c): reduzir | contestável.** Manter os três `--viva` no deploy como medição com aviso, depois do reload ou restart e das provas existentes. Retirar a decisão pelo assunto do HEAD. A 7b exige curar a regressão da volta e preserva `bin/deploy.sh` + `git revert` como rede de recuperação. A L-083 manda publicar a cura com a suíte verde e mantém as guardas de publicação. A decisão registrada sobre os selos distingue a prova na raiz viva da prova na jaula. Nessas regras, o veto dos três `--viva` ao reload [nao verificado]. O ponto de encaixe é decisão técnica. `CLAUDE.md:162–172`, `CLAUDE.md:211–220`, `app/docs/LEIS.md:112`, `app/docs/RELATO.md:8456`, `.claude/skills/paradas-e-avais/SKILL.md:40`.

## Quanto afeta

| Bloqueio da n7 | Quem chama, frequência provável, dano e classificação pela 7b |
|---|---|
| **1. Reversão pelo assunto** | A esteira tenta `auto_revert` sob condições de incidente, com limite de um por hora. O vigia de logins está agendado a cada 10 min, mas só tenta desfazer após alarme e com commit elegível de menos de 2 h. Ambos usam `revert --no-edit`, sem `-m`. O pouso documenta o revert manual de merge com `-m 1`, por incidente. Com assunto fora do prefixo, um selo vermelho pode deixar o revert no disco e o código ruim nos workers. A esteira pode anunciar sucesso pelos testes mesmo com deploy recusado. Com o prefixo, até o commit vazio do teste pula as três medidas, e o deploy pode carimbar sucesso se as outras guardas passarem. **Regressão da volta.** Outro produtor real desses títulos, disparos efetivos e publicação de código ruim por esse atalho [nao verificado]. `app/core/esteira_vigia.py:1310–1313`, `app/core/esteira_vigia.py:1331–1359`, `app/config/crons.py:330`, `bin/vigia_logins.sh:76–92`, `app/docs/MODO-CHAT-CODEX.md:70`, `bin/deploy.sh:156–164`, `bin/deploy.sh:434–442`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:120–122`. |
| **2. Cópia e restauração** | A cadeia do molde padrão dá HUP antes do commit. Se abortar depois e o selo ficar vermelho, o `trap` restaura o disco, o portão pode impedir o segundo HUP e a cadeia ainda diz `DESFEITA e recarregada`. O molde de **autocura** tem caminho equivalente e um produtor no vigia, acionado por vermelho elegível. Na esteira padrão, o chamador atual de `--reload-copia` é o **integrador**, por lote elegível, com timer de 5 min. Ele ignora o rc desse reload inicial e segue para a suíte. O deploy final, após o push, confere o rc e pode deixar o lote na fila. **Regressão da volta.** O falso anúncio da cadeia já decorre do rc ignorado. Restaurações efetivamente barradas e frequência real [nao verificado]. `bin/molde_fatia/cadeia.sh:25–35`, `bin/molde_fatia/cadeia.sh:48–55`, `bin/molde_autocura/esteira.sh:23`, `bin/molde_autocura/cadeia.sh:24–45`, `app/core/esteira_vigia.py:1482–1501`, `bin/hasner-integrador.timer:1–7`, `app/core/integrador_lote.py:638–645`, `app/core/integrador_lote.py:739–762`. |
| **3. Inventário sem argumento mede de verdade** | A régua chama os selos sem argumento a cada rodada sem atalho verde, inclusive no `--force` do integrador. A volta da jaula chama do mesmo jeito. Com Docker respondendo, o inventário cai no checador real e seu rc pode derrubar a régua antes da suíte. Sem Docker, a n7 usa o resultado da prova com dublê. **Bug provado no caminho da entrega.** O acoplamento com o checador real já vinha da base e a separação ficou incompleta. Falhas efetivas na régua de produção [nao verificado]. `bin/regua.sh:84–94`, `bin/regua.sh:138–144`, `app/core/integrador_lote.py:375–381`, `bin/suite_impacto_host.sh:24–25`, `bin/suite_impacto_host.sh:68–75`, `bin/tests/test_inventario_pessoal_no_commit.sh:125–147`. |
| **4. Inventário imprime antes do rc e vaza sob rastreio** | Alcançável pelo deploy elegível quando chega ao terceiro selo, e pela régua quando o Docker responde. O anexo n7 reproduz `INVENTARIO_MODELOS: OK` com rc interno 137 e rc final 1. Isso dá **prova enganosa** e pode travar deploy bom. O mesmo anexo reproduz **vazamento de caminho com nome sintético** nas duas formas de rastreio. **Bug provado na porta real exercitada com dublê.** Nome real vazado, rastreio ativo em produção e frequência [nao verificado]. `bin/deploy.sh:160–162`, `bin/regua.sh:138–143`, `bin/tests/test_inventario_pessoal_no_commit.sh:77–88`, `bin/tests/test_inventario_pessoal_no_commit.sh:136–146`. |

**`bin/molde_fatia/cadeia.sh` é legado no fluxo padrão versionado.** O gerador ainda copia o arquivo, mas a `esteira.sh` do próprio molde chama `entregar.sh` e encerra como `PRONTA` para o integrador. Há uma cadeia diferente chamada pela autocura. Uso direto do molde padrão, cópias antigas ainda executadas e assunto ou rc dos `lanca.sh` [nao verificado]. `bin/molde_fatia/gerar.py:29–35`, `bin/molde_fatia/esteira.sh:24–32`, `bin/molde_autocura/esteira.sh:23`.

## Os três desenhos

As faixas estimam linhas adicionadas ou removidas em relação à n7. Contagens do patch pronto [nao verificado]. As áreas de mudança estão em `bin/deploy.sh:149–164`, `bin/deploy.sh:424–442`, `bin/regua.sh:138–145`, `bin/tests/test_inventario_pessoal_no_commit.sh:61–180` e `bin/tests/test_deploy_portoes_antes_do_migrate.sh:262–301`.

| Desenho | O que se perde, quais bloqueios caem e custo |
|---|---|
| **(a) Continuar** | Preserva a capacidade de impedir publicação normal com selo vermelho ou ausente. A recuperação precisa de intenção explícita dos chamadores existentes, incluindo a restauração que usa o mesmo `--reload-copia` da ida. Nessas recuperações perde-se o veto ou, se houver dispensa completa, a medida daquela rodada. **1 e 2** exigem corrigir as entradas e provar cada recuperação. **3 e 4** exigem corrigir o inventário. Estimativa de **45–80 linhas de implementação + 30–55 de prova**. Regra que exige esse veto para os três selos [nao verificado]. `bin/deploy.sh:156–164`, `bin/molde_fatia/cadeia.sh:32`, `bin/molde_fatia/cadeia.sh:48`, `app/docs/LEIS.md:112`. |
| **(b) Reduzir** | Perde o veto desses três sinais antes da publicação. Preserva a medida por deploy elegível e registra o resultado depois das provas de publicação. **1 e 2** caem ao tirar o veto e a leitura do assunto. **3 e 4** ainda exigem as duas curas do inventário. Estimativa de **45–70 linhas de implementação + 35–55 de prova**, incluindo a retirada das 16 linhas do portão n7. A regra de suíte verde para o pouso e as guardas do deploy continuam valendo. `bin/deploy.sh:149–164`, `bin/deploy.sh:194–238`, `bin/deploy.sh:410–442`, `CLAUDE.md:162–172`, `app/docs/LEIS.md:112`. |
| **(c) Redesenhar** | Retira as 16 linhas do deploy e põe `--viva` numa passagem explícita da régua no host, fora do atalho de carimbo. Perde a medida vinculada ao deploy, inclusive em reversões manuais e automáticas que chamam o deploy direto. O `pre-push` da cópia consulta o carimbo e lê as `LABELS` da régua, com execução própria da suíte. **1 e 2** caem. **3** ainda precisa da separação dos modos e **4** acompanha o inventário ao outro leitor. Estimativa de **45–65 linhas de implementação + 30–50 de prova**. A regra encontrada exige prova na raiz viva para a medida viva. Obrigação de fazê-la no `pre-push` [nao verificado]. Este desenho deixa de cumprir o objetivo de medir no deploy. `bin/deploy.sh:149–164`, `bin/regua.sh:84–94`, `bin/pre-push.sh:65–72`, `bin/pre-push.sh:184–199`, `app/core/esteira_vigia.py:1335–1343`, `app/docs/RELATO.md:8456`. |

## Contrato da próxima volta

1. **Deploy mede e avisa depois de publicar.** Em `bin/deploy.sh:149–164`, retirar o `case` do assunto e o veto. Junto ao fim da trilha, antes do `deploy: OK`, tentar os três `--viva` de forma independente e com tempo limitado por selo. Emitir e gravar na trilha já escrita em `logs/deploy_sem_sombra.log` somente data, selo, estado e rc. Usar aviso de saída se a gravação falhar. O histórico `hora head rc` continua descrevendo o deploy provado. `--conferir` e `--reload-agendado` mantêm a isenção. **RED** no teste existente: com as outras guardas verdes, um selo vermelho, ausente ou que estoura o teto hoje impede o HUP, ou um HEAD com prefixo pula tudo. Cobrar um HUP ou restart conforme o modo, três tentativas após a publicação mesmo se a primeira falhar, aviso persistido e rc final 0. Incluir commit comum com prefixo, revert real com assunto próprio, ida e restauração por `--reload-copia`, além de uma guarda de sombra recusando como controle. `bin/deploy.sh:133–164`, `bin/deploy.sh:235–238`, `bin/deploy.sh:424–442`, `bin/suite_impacto_host.sh:24–29`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:262–301`.
2. **Inventário sem argumento só prova com dublê.** Em `bin/tests/test_inventario_pessoal_no_commit.sh:61–134`, terminar o modo sem argumento após a prova sintética, com mensagem explícita de medida viva pendente. Reservar `docker info` e o checador real à porta `--viva`. **RED** com Docker ambiente falso que responde ao `info` e registra qualquer chamada fora da fixture. A n7 chega ao `docker run` desse ambiente. A próxima volta deve registrar zero chamadas ao Docker ambiente sem argumento, manter o caso que morde com dublê e devolver falha quando a própria prova sintética falhar. Na jaula, cobrar verde com Docker ambiente indisponível. `bin/tests/test_inventario_pessoal_no_commit.sh:61–72`, `bin/tests/test_inventario_pessoal_no_commit.sh:96–138`, `bin/regua.sh:138–144`, `bin/suite_impacto_host.sh:24–25`.
3. **Inventário vivo valida o rc antes de imprimir.** Em `bin/tests/test_inventario_pessoal_no_commit.sh:21–58` e `:136–180`, desligar `xtrace` antes de carregar recursos ou capturar dados, como já faz o selo de publicação. Validar rc e formato das duas respostas antes de emitir o `OK` final. Usar diagnóstico fixo para achado ou medida indisponível e manter a saída bruta fora de stdout e stderr. **RED** com dublê que imprime contagem e `OK` e sai 137, e com dublê que põe um nome sintético no erro de montagem ou traceback. Cobrar rc 1, ausência de `OK` no caso 137 e ausência do nome em stdout e stderr, em execução normal, `bash -x` e `SHELLOPTS=xtrace`. O limpo com mordida confirmada deve continuar rc 0 nas três formas. `bin/tests/test_inventario_pessoal_no_commit.sh:77–91`, `bin/tests/test_inventario_pessoal_no_commit.sh:136–180`, `bin/tests/test_publicacao_sem_nome.sh:2`, `bin/tests/test_publicacao_sem_nome.sh:102–117`.

**Pronto da volta** quando o verificador tiver os três REDs contra n7 e os verdes da candidata, os três selos sem argumento verdes na jaula, e a prova pelo deploy de que o aviso é independente do rc da publicação. O verde da candidata prova os dublês e as verificações locais. O verde vivo exige a execução na raiz viva. Ficam na fila o reload agendado isento, a leitura da cópia local do repositório público, a borda `_` do predicado, a saída literal do ensaio quando chamado direto e o rc ignorado pelo `auto_revert`. Ocorrência desses saldos em produção [nao verificado]. `CLAUDE.md:22–25`, `CLAUDE.md:162–172`, `bin/deploy.sh:133`, `bin/tests/test_publicacao_sem_nome.sh:195–209`, `bin/nome_no_texto.py:56–58`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:125–132`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:150–159`, `app/core/esteira_vigia.py:1335–1343`.

Hash Git da cópia, teor literal de `LACO-MEDE-IMPACTO-1712-1530`, resultado no host e suítes completas [nao verificado]. Uma leitura do inventário excedeu a janela pedida. `bin/tests/test_inventario_pessoal_no_commit.sh:17–181`.

## 17/12 17:11 · sessao 1dc98899b218 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte Django e os mutantes | onde: app/manage.py:11

A opção selecionada exibe **“A fase marcada é a mesma da escala atual.”** quando as duas âncoras produzem os mesmos plantões no ciclo 12x36. O aviso de mês anterior tem prioridade e agora diz **“Este mês é anterior ao início da apuração.”** `app/escala/services/fase_na_tela.py:215`, `app/colaboradores/views_fase.py:115`

| Decisão | Alteração e leitores | Teste que cobra | [nao verificado]
|---|---|---|
| 1 | Removi a contagem de dias, seus metadados e a consulta de possíveis vínculos reaproveitados. `plantoes_do_vinculo_no_mes` devolve um `set` para a grade, carregado pela view e lido pelo calendário. `app/escala/services/fase_na_tela.py:168`, `app/escala/services/fase_na_tela.py:222`, `app/colaboradores/views_fase.py:99` | Reaproveitamento sem a consulta adicional e grade com precedência da célula sobre o feriado. `app/colaboradores/tests/test_fase_12x36_tela.py:722`, `app/colaboradores/tests/test_fase_12x36_tela.py:768` |
| 2 | Comparei as duas âncoras nos mesmos dias com `_previsto_do_template`. O resultado é `None` sem vínculo ativo, âncora gravada ou dois ciclos 12x36. A view lê o resultado da opção selecionada e o parcial lê o resultado de Mudança. `app/escala/services/fase_na_tela.py:215`, `app/escala/services/propositor.py:211`, `app/colaboradores/views_fase.py:118`, `app/templates/colaboradores/partials/_fase_12x36.html:36` | Paridade nas três opções, outro template 12x36, guardas de ciclo, vínculo e âncora, e independência de furos e células. `app/colaboradores/tests/test_fase_12x36_tela.py:621`, `app/colaboradores/tests/test_fase_12x36_tela.py:628`, `app/colaboradores/tests/test_fase_12x36_tela.py:650`, `app/colaboradores/tests/test_fase_12x36_tela.py:738` |
| 3 | O parcial mostra o aviso da opção selecionada uma vez. A linha de Mudança conserva sua frase quando outro rádio está selecionado e a própria proposta de Mudança tem a mesma fase. `app/colaboradores/views_fase.py:102`, `app/colaboradores/views_fase.py:115`, `app/templates/colaboradores/partials/_fase_12x36.html:36`, `app/templates/colaboradores/partials/_fase_12x36.html:52` | Contagem e posição da frase nos três rádios, mais prioridade do mês anterior. `app/colaboradores/tests/test_fase_12x36_tela.py:628`, `app/colaboradores/tests/test_fase_12x36_tela.py:822` |
| 4 | Retirei a promessa de zero da prévia. O teste do laudo c8 exige o aviso de fase no GET e, após o POST, relê o plantão de 16/10 com o vínculo ativo como gerador e a célula de 11/10 com `trabalha=False`. `app/colaboradores/views_fase.py:115`, `app/colaboradores/tests/test_fase_12x36_tela.py:163`, `app/colaboradores/tests/test_fase_12x36_tela.py:207` | Teste de fonte na view e no parcial. Cenários de fim preenchido, início no vínculo anterior, foto, cópia de calendário e reaproveitamento cobram a frase nova. `app/colaboradores/tests/test_fase_12x36_tela.py:123`, `app/colaboradores/tests/test_fase_12x36_tela.py:605`, `app/colaboradores/tests/test_fase_12x36_tela.py:683`, `app/colaboradores/tests/test_fase_12x36_tela.py:690`, `app/colaboradores/tests/test_fase_12x36_tela.py:703`, `app/colaboradores/tests/test_fase_12x36_tela.py:722` |

**RED observado.** O teste de fonte falhou na base e com M2 pela presença de “não muda nenhum dia”, e passou na cópia. Em memória, com dependências simuladas, sete verificações do serviço e da view falharam na base, passaram na cópia e voltaram a falhar com os respectivos mutantes. Os sete patches passaram em `git apply --check`. A suíte Django parou na importação de `django.core`. Renderização Django, GET → POST → releitura e execução dos mutantes pela suíte **[nao verificado]**. `app/colaboradores/tests/test_fase_12x36_tela.py:683`, `app/escala/services/fase_na_tela.py:215`, `app/colaboradores/views_fase.py:115`, `app/manage.py:11`

**M1 — Usa a âncora proposta nos dois lados.** A inversão passa a exibir a frase. `app/colaboradores/tests/test_fase_12x36_tela.py:628`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -217,5 +217,5 @@
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
             and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
-        mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
+        mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ancora)
 
     if te.tipo_ciclo == '12x36':
```

**M2 — Restaura o texto antigo.** A promessa reaparece na prévia com a geradora vencida e na verificação de fonte. `app/colaboradores/tests/test_fase_12x36_tela.py:192`, `app/colaboradores/tests/test_fase_12x36_tela.py:683`

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -117,5 +117,5 @@
             aviso_mes = 'Este mês é anterior ao início da apuração.'
         elif cal['mesma_fase']:
-            aviso_mes = 'A fase marcada é a mesma da escala atual.'
+            aviso_mes = 'Esta opção não muda nenhum dia de plantão ou folga neste mês.'
         ctx.update(mostrar_alcance=True, recusas=recusas, recusa_piso=recusa,
                    resumo_inicio=resumo_inicio, aviso_mes=aviso_mes)
```

**M3 — Aceita vínculo gravado de outro ciclo.** O cenário com vínculo 24x48 passa a devolver `True`. `app/colaboradores/tests/test_fase_12x36_tela.py:650`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -216,5 +216,5 @@
     mesma_fase = None
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
-            and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
+            and ec_atual.data_ancora_colaborador is not None):
         mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
 
```

**M4 — Aceita proposta de outro ciclo.** A proposta 24x48 passa a devolver `True`. `app/colaboradores/tests/test_fase_12x36_tela.py:657`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -215,5 +215,5 @@
     novo_mes = _previsto_do_template(te, dias_mes, ancora) or set()
     mesma_fase = None
-    if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
+    if (ec_atual is not None and ec_atual.ativa
             and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
         mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
```

**M5 — Assume fase igual sem vínculo ativo.** Vínculo ausente ou inativo passa a devolver `True`. `app/colaboradores/tests/test_fase_12x36_tela.py:663`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -214,5 +214,5 @@
     dias_mes = [primeiro + datetime.timedelta(days=k) for k in range(ndias)]
     novo_mes = _previsto_do_template(te, dias_mes, ancora) or set()
-    mesma_fase = None
+    mesma_fase = True if ec_atual is None or not ec_atual.ativa else None
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
             and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
```

**M6 — Remove a guarda da âncora gravada.** O resultado desconhecido vira `False`, capturado pela asserção de `None`. `app/colaboradores/tests/test_fase_12x36_tela.py:648`, `app/colaboradores/tests/test_fase_12x36_tela.py:675`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -216,5 +216,5 @@
     mesma_fase = None
     if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
-            and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
+            and ec_atual.tipo_escala.tipo_ciclo == '12x36'):
         mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
 
```

**M7 — Dá prioridade à fase igual.** O mês inteiro anterior perde seu aviso. `app/colaboradores/tests/test_fase_12x36_tela.py:822`

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -114,8 +114,8 @@
                              f'os dias antes de {data} seguem na escala que já os cobre.')
         aviso_mes = None
-        if cal['mes_anterior_ao_inicio']:
+        if cal['mesma_fase']:
+            aviso_mes = 'A fase marcada é a mesma da escala atual.'
+        elif cal['mes_anterior_ao_inicio']:
             aviso_mes = 'Este mês é anterior ao início da apuração.'
-        elif cal['mesma_fase']:
-            aviso_mes = 'A fase marcada é a mesma da escala atual.'
         ctx.update(mostrar_alcance=True, recusas=recusas, recusa_piso=recusa,
                    resumo_inicio=resumo_inicio, aviso_mes=aviso_mes)
```

_3902 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
