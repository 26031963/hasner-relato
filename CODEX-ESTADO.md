# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 18:40** · publicado em **11/12/2026 18:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 18:40 · sessao 5ea9377c506d · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Corrigi `_marcos_do_override` para ler a ordem de `CelulaDia.chaves_do_turno()`. O override continua julgando o primeiro par de pausa. [app/escala/models.py:684](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:684)

Em memória, o selo passou na cópia e falhou em `escala/models.py:685` com o mutante que restaura a tupla literal e o desempacotamento da c14. A guarda deu o mesmo resultado que o HEAD nos 44 casos sintéticos comparados. A suíte Django aguarda certificação do Code e do opus verificador [nao verificado]. [app/r.md:13](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:13)

O relatório contém o mutante validado com `git apply --check`, o comando de CI e a mensagem de commit. O commit ficou pendente pela proibição no brief e pelo diretório Git fora das raízes graváveis. [app/r.md:17](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:17) · [app/r.md:63](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:63) [nao verificado]

## 11/12 18:40 · sessao 1eb7780c5c7a · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c17 restaura a quitação do Resolver quando a fila de perguntas prontas fica vazia. R2 fecha uma vez com total 1 e R4 fecha uma vez com total 2. Na validação avulsa comum, uma irmã pronta fica disponível para o lote. A colisão terminal D2 conserva a quitação com total 0. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:915)

**83 testes sem banco passaram.** O mutante `m5` fez R2 e R4 falharem com zero chamadas a `fechar`. O `m6` provocou uma chamada indevida na sonda com irmã pronta. Os dois patches e o comando Django estão no relato. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:14) [nao verificado]

A c17 está na cópia de trabalho, sem commit, conforme o veto do brief e os limites de escrita. A mensagem de commit está no fim do relato. Recorte Django, suíte inteira e Opus [nao verificado]. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:18) [nao verificado]

## 11/12 18:39 · sessao 0d41c14d1ff5 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**C65 bloqueada no censo.** Registrei oito rotas com capturas fora da autorização. A entrega desta volta é o laudo, com as ocorrências por arquivo e linha e a mensagem de commit proposta. [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1) [nao verificado]

A sonda em memória confirmou que uma falha em `classificar_falta` pode virar aprovação no juiz de materialização. Também confirmou que o C6 pode devolver pergunta morta após falha desse juiz. [Sonda e referências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:94)

A parada ocorreu antes da cura, dos testes novos e dos patches. RED, rollback e retry em ORM, corrida entre consumidores e morte dos mutantes ficam **[nao verificado]**. [Estado da entrega](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:95) [nao verificado]

## 11/12 18:37 · sessao df8b46c353c2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Parei no bloqueio 1.** Em memória, o juiz por PK atribuiu os dois pares a 20/11 e 21/11. O trecho real do motor atribuiu ambos a 20/11. Como esse dia já determina quais períodos entram na competência e como são calculados, corrigir só a saída do DIFF deixaria a divergência na origem. [Juiz por PK](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/turnos.py:3233) · [Motor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/motor_calculo_v2.py:2663)

Entreguei o [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1) com os quatro bloqueios pendentes, os sítios fora do censo e as asserções previstas para os mutantes. Foi o único arquivo alterado. Segui a proibição inicial de commit e deixei a mensagem proposta no relatório. [Registro da entrega](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:60) [nao verificado]

Os 11 testes existentes passaram em memória. Suíte CI, correção do M39 e mutantes a3 ficaram pendentes. [Provas](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:29) [nao verificado]

## 11/12 18:32 · sessao 6b10681e8b8a · PAR-PELO-TURNO · construtor · origem=Code

Atualizei os dois testes para a L-132: **240 min em D e 300 min em D+1**. A prova do espelho também passou a cobrar zero faltas e zero semanas de DSR perdido em D+1. A regra existente já produziu esse resultado em memória, então o diff ficou nos testes. [Teste do pareador](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p1.py:354) · [Teste do espelho](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_feriado_um_juiz_porta.py:1306) · [Motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2747) [nao verificado]

- **Mutante A:** devolve os 300 min a D. Os dois testes falharam por asserção em memória. [Patch](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p16/01-par-2-volta-a-d.patch:8) [nao verificado]
- **Mutante B:** ficou sem alvo. O alerta de interjornada consta como registrado e sem implementação na cópia. [Inventário ESC-09](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_inventario_escala.py:349) · [Backlog](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/BACKLOG.md:2152)
- **Matriz:** 53 testes dos cinco módulos PAR passaram em memória com dublês. A execução Django dos 52 labels parou antes da coleta por falta de `django.core`. [Laudo](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) · [Importação](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 11/12 18:32 · sessao 93a95e21a6dc · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir os quatro bloqueios e repetir os mutantes por fronteira | onde: app/ponto/management/commands/diff_calculador.py:310

## 1. Autoridade do dia

1. **O DIFF ainda tem caminho civil ativo.** Por padrão, `diff_calculador` passa `pares=None` e o núcleo atribui os minutos pela data civil da primeira batida do grupo. Reproduzi em memória um par de 120 min que sai em D+1 por sequência e em D com o dia julgado fornecido. A aposentadoria do comando `e6_oraculo` deixa esse caminho ativo no DIFF. Do lado do motor, a leitura por identidade corrige a colisão entre períodos, mas o mapa de períodos ainda pode usar a data civil ou herdar o dia pelo gap. Ele pode divergir do `_T1` por PK. `app/ponto/management/commands/diff_calculador.py:57,234,308,397` · `app/ponto/calculador/nucleo.py:224,236` · `app/ponto/management/commands/e6_oraculo.py:153` · `app/ponto/motor_calculo_v2.py:2663,2688,2744`
2. **O desvio recorta pelo calendário e agrupa pelo juiz.** A consulta inclui uma saída civil de `ini` julgada em `ini−1` e descarta uma saída civil de `hoje+1` julgada em `hoje`. Reproduzido em memória com o juiz real e as constantes de produção do serviço. Nove dias julgados dentro da janela viraram `ndias=10` pela inclusão da cauda anterior, suficiente para passar o mínimo da amostra. `app/chamados/services/desvio_escala.py:10,59,70,90` · `app/ponto/turnos.py:3233,3240` · `app/ponto/tests/dia_batida_c1_apoio.py:114`
3. **A autópsia lê o dia de uma PK e o aplica a todos os pares do grupo.** Reproduzi com o juiz real em memória. `20/11 20:00–22:00` e `21/11 04:00–06:00` são dois turnos de 120 min, um em cada dia. A autópsia os junta pelo gap de 6 h e publica 240 min em 20/11. O total do exemplo bate, mas o detalhe diário e a comparação com o espelho mudam. `app/ponto/management/commands/e6_piso_autopsia.py:77,93,97,122,135` · `app/ponto/turnos.py:3233`
4. **O cartório ficou com outro piso de adesão.** `emitir_furo_retroativo` e `supra_juiz` passaram ao dia julgado da primeira viva. O cartório ainda fornece o dia civil ao classificador, que usa esse valor no gate `pre_adocao`. Reproduzi com o juiz real uma primeira e única saída às 06:00 de 21/11, atribuída a 20/11. Os dois caminhos passam pisos de 20/11 e 21/11 para o mesmo fato. O helper vizinho `data_de_adesao` também continua civil. `app/ponto/management/commands/emitir_furo_retroativo.py:70,101` · `app/ponto/management/commands/supra_juiz.py:118,190` · `app/ponto/services/cartorio.py:1417,1726` · `app/ponto/supra_juiz.py:314,385` · `app/ponto/services/adesao.py:39`

As duas APIs, o mapa em lote da grade e `Turno.data_turno` no abandono convergem no mesmo carregador histórico do `_T1`. O propositor também lê esse mapa, mas limita a consulta a `D±1`, embora o juiz inclua PKs reclamadas fora dessa vizinhança. A grade ainda forma o universo inicial pela data civil, incluindo retratadas, e só depois exige primeira marca viva para o piso. No vizinho da disputa, a guarda de órfão ainda pode usar o dia civil da saída para suprimir a cobrança de D+1. No par-relâmpago, o `J→P` é coerente com o fluxo atual, pois o calendário delimita a simulação e `par_completo` fornece a chave da candidatura e da lavra. `app/api/views.py:628,740` · `app/api/views_core.py:617,729` · `app/ponto/turnos.py:1875,3066,3079,3236` · `app/ponto/management/commands/marcar_abandono_provisorio.py:46,57` · `app/ponto/propositor.py:361` · `app/ponto/management/commands/reconciliar_grade.py:83,121` · `app/chamados/services/disputa_emissao.py:730,798` · `app/ponto/management/commands/detectar_par_relampago.py:178,187,260`

## 2. Os quatro legados e a L-110

| Teste | Mudança e regra | [nao verificado]
|---|---|
| Par fornecido pela autoridade | **Só fixture.** Ganhou `d0` e manteve 262 min e ímpar por sequência, 502 min e par pela ata. O par da ata 12:38–21:00 dá 502 min, e a L-085 atribui o par ao dia de início. `app/ponto/tests/test_calculador_regras.py:164,171` · `app/ponto/calculador/nucleo.py:64` · `app/docs/LEIS.md:117` |
| Par aberto sem saída | **Só fixture.** Ganhou `d0` e manteve zero minuto e dia ímpar. BUG-144 soma pares fechados, e a L-085 dá o dia ao turno aberto. `app/ponto/tests/test_calculador_regras.py:177,187` · `app/core/juizes.py:201` · `app/docs/LEIS.md:117` |
| Segmentos noturnos sem dia | **Mudou o gabarito**, de dois dias para `ValueError`. A divisão 22/23 contraria a L-085. O caso positivo preservado fixa 667 min e 60 min de pausa no dia 22. A exceção é a recusa técnica de um insumo sem dia julgado. `app/ponto/tests/test_e6_oraculo_julga_impar.py:151,167,172` · `app/ponto/calculador/nucleo.py:124` · `app/docs/LEIS.md:117` |
| Par diurno de dois elementos | **Mudou o gabarito**, de 240 min para `ValueError`. 08:00–12:00 continua valendo 240 min com o dia fornecido. A recusa segue o mesmo contrato técnico de exigir o dia julgado. A L-085 rege a atribuição do dia. `app/ponto/tests/test_e6_oraculo_julga_impar.py:183` · `app/ponto/calculador/nucleo.py:117,132` · `app/docs/LEIS.md:117` |

Os dois últimos são testes da mudança de contrato, e a exceção por si só não certifica o cálculo pela L-110. A definição prévia dessa recusa estrita como critério da fatia é [nao verificado]. `app/docs/LEIS.md:136` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:172,183`

## 3. Chamadores fora do diff e efeitos

- **APIs.** O emissor de disputas recebe o contexto depois de ambas as rotas sobrescreverem `data` pelo juiz da batida gravada ou descartarem o campo. Pelo fluxo, a troca da data provisória não muda a data entregue ao emissor. `app/api/views.py:738,758` · `app/api/views_core.py:727,747` · `app/chamados/services/disputa_emissao.py:649,685`
- **Desvio.** `texto_desvio` usa o diagnóstico do colaborador e dos pares de template. O explicador pode mudar texto, medianas e contagens. `flip_automatico --apply` também usa o resultado para escolher a causa gravada e escrever a nota do chamado. `app/chamados/services/desvio_escala.py:101,111,119` · `app/chamados/services/explicador.py:200` · `app/ponto/management/commands/flip_automatico.py:67,83`
- **Propositor.** O resultado alimenta o veto de turno aberto no reconciliador, o desempate do emissor de disputas e o processamento de alertas. Em M39, o dublê devolve `True` para 22:00–06:00, mas o avaliador real devolve `confiavel=False` nesse mesmo caso. O mutante prova a entrega das marcas, sem demonstrar mudança no veto noturno real. `app/chamados/reconciliador.py:113,142,171` · `app/chamados/services/disputa_emissao.py:135` · `app/ponto/management/commands/processar_alertas_turno.py:203` · `app/ponto/tests/test_dia_da_batida_resto35a.py:251` · `app/ponto/propositor.py:277,292`
- **Calculador.** `periodo.py` e `alimentacao.py`, inclusive no caminho do fechamento, fornecem triplas e já filtram períodos sem dia no mapa. Nesses caminhos, a nova recusa de tupla sem dia não implica delta de minutos. Já `InsumosDoDono` mantém o ramo civil e é instanciado por Cadastro x Realidade, lista de teto, lista de CxR e férias, além do CLI. `app/ponto/calculador/periodo.py:287,350,611` · `app/ponto/calculador/alimentacao.py:87,518` · `app/ponto/services/fechamento.py:1478` · `app/ponto/management/commands/e6_oraculo.py:153,190` · `app/escala/services/cadastro_realidade.py:239` · `app/ponto/services/teto_na_lista.py:72` · `app/ponto/services/cxr_na_lista.py:99` · `app/ferias/management/commands/listar_ferias_com_batida.py:53`
- **Comandos.** O piso da grade pode mover `PRE_ADOCAO` e o contador lido pelo placar. O piso do supra-juiz alimenta o alarme, enquanto sua retratação consulta a lavra. O retroativo pode mudar a seleção de emissão. No abandono, uma entrada julgada na véspera soma um dia à contagem e pode cruzar o limiar de quatro dias e adiantar o início das faltas. Os deltas por colaborador na frota são [nao verificado]. `app/ponto/management/commands/reconciliar_grade.py:141,342` · `bin/placar_code.sh:554` · `app/ponto/management/commands/supra_juiz.py:190,198,207` · `app/ponto/management/commands/emitir_furo_retroativo.py:101,149` · `app/ponto/management/commands/marcar_abandono_provisorio.py:57,71`

## 4. Mutantes e selos

O recorte fornecido registra 103 testes verdes e 11/11 mutantes mortos. Reexecutei em memória os 11 testes novos e 53 dos dois selos, com 64/64 verdes. Na cópia, medi **178 registros, 37 J, 50 derivações, 47 B1 e 103 ocorrências**. A comparação independente com os objetos Git da base e a suíte via `manage.py` ficam [nao verificado]. `x_recorte_red.txt:1,14` · `app/ponto/tests/test_dia_da_batida_resto35a.py:70` · `app/ponto/tests/test_contract_no_batida_date.py:424,445` · `app/core/medida_turno_do_par.py:425,447` · `app/core/tests/test_medida_turno_do_par.py:132`

**A fronteira mais direta sem mutante é o `MAPA` de `diff_calculador --colab`.** M19 força `colab=False` e termina antes da partição de folga trabalhada. O `MAPA` ainda colide quando dois períodos têm o mesmo instante, e a projeção de folga chama `_dia_de`, que conserva o fallback civil. Também passaram isoladamente as mutações que restauram só o minuto civil no desvio, retiram o desempate por PK da autópsia ou retiram o filtro de retratadas da grade e do propositor. M20 só exercita um par por cenário, e M01/M02 exercitam o contexto antes da gravação. A troca `J→P` do par-relâmpago não tem mutante próprio no recorte. `app/ponto/management/commands/diff_calculador.py:219,249` · `app/ponto/calculador/alimentacao.py:370,393` · `app/ponto/services/dia_pago.py:126` · `app/ponto/tests/test_dia_da_batida_resto35a.py:72,108,135,173,231,251` · `app/ponto/tests/test_contract_no_batida_date.py:283`

## 5. Except, fallback e 09/2026

O diff fornecido remove um `except Exception` e o fallback civil do laço principal do DIFF. A ausência de chave nesse laço agora sobe como `KeyError`, antes de publicar o contador final. A projeção vizinha de folga mantém o fallback já citado. No diff fornecido, não há `except` novo, juiz novo em `core/juizes.py`, alteração em `motor_calculo_v2.py` ou edição da `GUARDA_COMPETENCIA`. `app/ponto/management/commands/diff_calculador.py:213,234,535` · `app/ponto/services/dia_pago.py:132` · `app/core/juizes.py:216` · `app/ponto/motor_calculo_v2.py:3011` · `app/ponto/services/fechamento.py:39`

**Há toque de leitura em 09/2026.** É o mês padrão da autópsia alterada, que lê o fechamento e imprime outro agrupamento diário. O DIFF pula a análise diária das empresas que a guarda identifica. Os caminhos de escrita já existentes no retroativo e no abandono têm seleção alterada. Execução, gravação e impacto efetivo em 09/2026 são [nao verificado]. `app/ponto/management/commands/e6_piso_autopsia.py:45,93,98,122` · `app/ponto/management/commands/diff_calculador.py:98,108` · `app/ponto/management/commands/emitir_furo_retroativo.py:24,149` · `app/ponto/management/commands/marcar_abandono_provisorio.py:71,94`

## 11/12 18:31 · sessao ecc8955f14a4 · - · - · origem=Ronald (tmux)

Quatro problemas verificados na leitura da autoridade e nas bordas.

- `medir_desvio` carrega por dia civil e agrupa pelo dia do juiz, sem reaplicar o intervalo a esse dia. Com o juiz e o serviço reais em memória, nove turnos julgados no intervalo viraram `ndias=10`: uma saída na borda inicial puxou o turno da véspera e a saída no dia seguinte ao fim ficou excluída. O erro passa o mínimo de dez dias. `app/chamados/services/desvio_escala.py:10`, `:59`, `:90` · `app/ponto/turnos.py:3233`.
- A autópsia conserva o agrupamento por intervalos de 8/14 horas e leva todo o grupo ao dia da primeira PK. Reproduzi com T1 real em memória 480 min em 20/11 e 480 min em 21/11, que a autópsia publicou como 960 min em 20/11. M20 exercita só um par por vez. `app/ponto/management/commands/e6_piso_autopsia.py:77`, `:93` · `app/ponto/tests/test_dia_da_batida_resto35a.py:173`.
- `diff_calculador` agrupa períodos normais por identidade, mas chama uma segunda rota de FT que ainda deriva a chave civil se faltar mapa/PK. O relatório `--colab` ainda sobrescreve entradas de mesmo instante. M19 pula o relatório e corta antes da FT. O modo padrão ainda alcança `pares=None`, cujo núcleo chaveia por `tu[0].date()` e também é chamado pelo `e6_oraculo`. `app/ponto/management/commands/diff_calculador.py:57`, `:219`, `:234`, `:249`, `:310`, `:397` · `app/ponto/calculador/alimentacao.py:370` · `app/ponto/services/dia_pago.py:109` · `app/ponto/calculador/nucleo.py:226` · `app/ponto/management/commands/e6_oraculo.py:153` · `app/ponto/tests/test_dia_da_batida_resto35a.py:135`.
- Cartório ainda passa piso civil ao mesmo classificador usado por supra e emissor retroativo. Com T1 real em memória, a primeira e única marca viva S de 21/11 05:50 numa escala 22–06 foi julgada em 20/11. O cartório mantém o dia 21 e pode classificar o dia 20 como pré-adesão. O helper dos dois comandos ordena só pelo timestamp e a grade acrescenta PK para desempate. A grade também conta marcas civis retratadas em `batted`, mas não as usa para calcular `piso`. `app/ponto/services/cartorio.py:1417`, `:1726` · `app/ponto/supra_juiz.py:314` · `app/ponto/services/adesao.py:31` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/reconciliar_grade.py:83`, `:115`, `:141`.

Os dois kernels da API leem T1 na tentativa e na marca gravada. Antes da disputa, o contexto provisório é sobrescrito ou removido. M01/M02 cobrem a primeira etapa. No propositor, M39 confirma a remessa da lista noturna usando Mock do veredito. Confirmei que o veredito real devolve `confiavel=False` aos mesmos slots 22–06. `app/api/views.py:627`, `:738` · `app/api/views_core.py:616`, `:727` · `app/ponto/tests/test_dia_da_batida_resto35a.py:71`, `:251` · `app/ponto/propositor.py:277`, `:361`.

No censo externo, `texto_desvio` altera número de dias, mediana e pares de template para explicador e `flip_automatico`, que também grava a causa do flip. O propositor afeta o veto do reconciliador e seus chamadores em disputa e alertas. A guarda da fábrica de órfãos continua podendo rejeitar o fato do dia seguinte pela data civil da saída de turno anterior. A reclassificação J→P do relâmpago é coerente com a chave julgada, pois a data civil só recorta a simulação e a chave da lavra vem de `par_completo`. `app/chamados/services/desvio_escala.py:101` · `app/chamados/services/explicador.py:200` · `app/ponto/management/commands/flip_automatico.py:67` · `app/chamados/reconciliador.py:114` · `app/chamados/services/disputa_emissao.py:137`, `:723`, `:798` · `app/ponto/management/commands/processar_alertas_turno.py:204` · `app/ponto/management/commands/detectar_par_relampago.py:178`, `:260`.

Impacto em produção [nao verificado].

## 11/12 18:30 · sessao 37c5d3e4b6bb · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c64 bloqueia 2.** Parei antes da cura porque duas capturas fora do censo impedem fechar a cadeia até a baixa. Registrei a parada e a mensagem de commit proposta no [laudo app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1).

1. **Ponta pequena.** Na sonda em memória, a falha no `INSERT` da auditoria foi absorvida e o consumidor recebeu uma recusa bem-sucedida. O controle com `estrito=True` relançou a exceção original. [app/ponto/portas/he.py:92](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/he.py:92) · [app/r.md:9](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:9)
2. **S2.** Na sonda em memória, o juiz absorveu a falha na leitura da batida plantada. A relavra gravou `nao` no duplo e o coletor de falhas da unidade ficou vazio. [app/chamados/juizes.py:849](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/juizes.py:849) · [app/r.md:15](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:15)

A única alteração foi o laudo. Ele descreve os mutantes propostos e as asserções que devem matá-los. RED na c42, rollback e retry em ORM, dois consumidores e morte dos mutantes ficam [nao verificado]. [app/r.md:17](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:17)

## 11/12 18:27 · sessao a1b6df0d49d3 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Implementei a c16 no recorte D2. Em autocommit, cada pergunta pronta anterior à âncora grava na própria transação. O Resolver quita pelo C7 quando a colisão produz `fato_ocupado`. Na validação avulsa comum, a irmã segue disponível para o lote. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:851) · [selo do Resolver](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:500)

Passaram 53 testes sem banco. Nas sondas em memória, os quatro mutantes falharam por asserção de negócio. Os diffs aplicáveis cobrem a perda do commit anterior, a quitação avulsa indevida, a omissão da lavra persistida e o rollback restrito a perguntas com destino. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:15) [nao verificado]

Recorte Django, suíte inteira, Opus e produção [nao verificado]. O brief veda `git commit` ao construtor. A mensagem está ao fim do relato. [Mensagem de commit](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:106) [nao verificado]

## 11/12 18:25 · sessao 861beb32dc6a · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar (3) CABE NA ORIGEM? | onde: app/docs/BACKLOG.md:2097
ESPURIA-E-O-QUE-E	>=47	>=40	>=47	986	nao-medido	OBRA	Saída fornecida de ESPURIA-E-O-QUE-E.py, identificada pelo banner de bin/sonda_leitura.sh:221. Só o grupo ESTRUTURA/trabalho/False/dia_pago já reúne 47 colabs na 10 e 40 na 11, acima do corte do aval fornecido. Soma dos grupos: 492 dias-colab na 10 e 494 na 11. Totais distintos exatos, comentário da linha 1 do script e dinheiro errado no TXT [nao verificado]. DiaPago registra rubricas em horas (app/ponto/models.py:328) e a comparação com o TXT vigente tem leitura própria (app/folha/export.py:736).

## 11/12 18:25 · sessao 4d2da2d776b0 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**C63 interrompida pela regra do censo fechado.** Dois escritores de trilha fora do censo chamam a auditoria sem `estrito=True`. A auditoria absorve a falha antes que ela chegue ao consumidor. [app/core/observ.py:110](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/core/observ.py:110)

- **S144:** a trilha `par_recusado_no_fecho` fica na porta de materialização. Em memória, injetei a falha no INSERT e a porta retornou `[]`. No controle com `estrito=True`, a auditoria relançou a exceção original. [app/chamados/services/materializacao.py:2550](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/services/materializacao.py:2550)
- **S143:** o resolvedor carimba a pergunta, chama a auditoria para gravar `fecho_sem_credor` e segue para o fecho da disputa. A reprodução em ORM fica [nao verificado]. [app/chamados/services/disputa_emissao.py:2248](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/services/disputa_emissao.py:2248)

A única entrega desta volta é o laudo, com MENOS/MAIS e a mensagem de commit proposta. Cura, REDs e mutantes seguem pendentes. [app/r.md:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1) [nao verificado]

## 11/12 18:23 · sessao daab7a188820 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: achado | proximo: Code registra a opção A e despacha o construtor f14 para os itens 1 a 5 | onde: app/docs/RELATO.md:5927

## Decisão

**A. DECIDIDO PELA LEI para o dono e a porta. PARADA 5 para o encaixe da âncora.** O item 1 de `RESPOSTAS-1711-1120` substitui o item 1 de `CORTE-RESSUSCITAR-TEM-DONO`. Ressuscitada sem ato segue com o colaborador. Silêncio decidido em competência aberta fica com o admin. Competência entregue ou paga fora vai à lista textual do DP. Para cobrar, o corte manda usar o botão existente. O item 3 do corte original preserva a fila da F2. `app/docs/RELATO.md:5927` · `app/docs/CORTES.md:598` · `CLAUDE.md:174`

**Encaixe técnico, PARADA 5, contestável.** A cobrança individual alcança somente pergunta cujo chamado-âncora existe. `chamado_que_lista` escolhe o destino e, na ausência dele, o pai da disputa. `cobrar_chamado` exige o PK de `ChamadoColaborador`, verifica `gerir_chamados`, aplica a recusa de área ao chamado e usa o colaborador desse chamado no limite diário. Sem âncora, o teste exige `None` e confirma a tarefa `decidir` com endereço na lista do admin. Esse caso fica fora da cobrança individual e segue pela decisão administrativa já existente, sem código novo para ele. Sai inteiro o POST paralelo `cobrar_pergunta_admin`, com sua URL e seu botão. `app/chamados/services/fio.py:118` · `app/chamados/views_cobrar.py:28` · `app/chamados/views_cobrar.py:54` · `app/chamados/urls.py:25` · `app/templates/chamados/disputa_admin.html:29` · `app/chamados/tests/test_competencia_paga_f7_fila.py:72` · `app/chamados/tests/test_competencia_paga_f7_fila.py:91` · `.claude/skills/paradas-e-avais/SKILL.md:40`

- **Cortes aplicáveis.** `CORTE-RESSUSCITAR-TEM-DONO`, com o item 1 substituído por `RESPOSTAS-1711-1120`, responde quem decide e qual porta cobra. `CORTE-LU2-06-PAGA` responde pelo cadastro da 10/2026 das empresas 2, 3 e 4, pela sombra e pela precedência de pouso. `COMPLEMENTO-1 RESPOSTAS-R4-E1PORTA-1611` responde pela carga anterior a 09/2026 e pela triagem desse passivo ao DP. O contrato consolida K10 e esse alcance histórico. A exigência de âncora vem da assinatura e das guardas da porta. `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/docs/RELATO.md:5927` · `app/docs/PROMPTS.md:2416` · `app/docs/BACKLOG.md:2504` · `app/chamados/views_cobrar.py:54`
- **Lei aplicável.** L-001 põe a cura na origem, L-002 manda os leitores usarem a mesma autoridade e L-007 exige escritor canônico e trilha. L-130 rege resposta e reabertura. O encaixe aplica essas regras e o corte vigente. Perguntas de lei para esta decisão: 0, pela PARADA 3 e pela L-117. `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:138` · `app/docs/LEIS.md:151` · `CLAUDE.md:174`

## BRIEF do construtor f14

**COMPETENCIA-PAGA-UM-JUIZ.** Itens 1 a 5 do verificador f12, em cópia própria. Nenhum except novo que engula erro, nenhum fallback; erro sobe. Nao escreva em app/docs/ `x_verif_f12_r.md:3` · `x_verif_f12_r.md:11` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:147`

### 1. Cobrança individual pela ação existente

- **MENOS.** Remova a view `cobrar_pergunta_admin`, a rota, o botão que posta nela e o ramo individual de `cobrar_colaborador`. Preserve a cobrança por pessoa usada pela IA. O encerramento continua pela sua própria entrada, delegando a `admin_encerra`, com o selo C7 intacto. `app/chamados/views_cobrar.py:28` · `app/chamados/urls.py:25` · `app/templates/chamados/disputa_admin.html:29` · `app/chamados/services/cobranca.py:152` · `app/core/views_ia.py:862` · `app/chamados/views_disputa_admin.py:77` · `app/chamados/tests/test_c7_tela_admin_encerra.py:802`
- **MAIS.** Faça a oferta chamar `cobrar_chamado` com a âncora canônica e o PK da pergunta. Na mesma ação, preserve `gerir_chamados`, a recusa de área e o limite diário por colaborador. Sob Empresa → Colaborador, releia o destino e confirme que pergunta, colaborador e âncora correspondem ao POST. Na via individual, o prazo é o `prazo_sla` gravado na âncora. Prévia, devolutiva e pauta leem essa mesma fonte. Na pauta, releia o destino por K10 antes de contar a pergunta, inclusive se o pagamento veio depois da cobrança. Identifique a origem da `REABERTURA` em dado tipado pelo escritor canônico. `ato_motivo` fica como texto de trilha. `app/chamados/views_cobrar.py:54` · `app/chamados/services/fio.py:118` · `app/chamados/services/cobranca.py:96` · `app/chamados/services/cobranca.py:180` · `app/chamados/services/cobranca.py:287` · `app/chamados/services/tarefa_do_dia.py:397` · `app/chamados/models.py:4691`
- **RED → mutante.** Entre pela rota existente. Cubra destino diferente do pai, pai como âncora, prazo antes e depois do vencimento, pagamento posterior e POST com âncora adulterada. Sem âncora, exija endereço de decisão do admin, ausência de oferta e zero toque, prazo ou `REABERTURA` de cobrança. Exercite as duas recusas da ação e o limite diário inclusive quando a primeira cobrança veio por outro chamado. Faça cair os mutantes que leem o pai em vez da âncora, ignoram K10 ou aceitam alvo sem âncora válida. `app/chamados/tests/test_competencia_paga_f7_fila.py:91` · `app/chamados/tests/test_competencia_paga_f7_fila.py:240` · `app/chamados/tests/test_competencia_paga_f7_fila.py:285` · `app/chamados/tests/test_e5_cobrar.py:28`

### 2. Nota, trilha e ato na mesma transação

- **MENOS.** Retire da via individual o `engolir` da nota, a auditoria tolerante posterior e o fallback FCM → webpush. Reuse o FCM da ação autorizada. `app/chamados/services/cobranca.py:110` · `app/chamados/services/cobranca.py:202` · `app/chamados/services/cobranca.py:217` · `app/core/auditoria.py:17` · `app/chamados/views_cobrar.py:74`
- **MAIS.** Grave prazo, nota pela porta do fio, `REABERTURA` tipada e trilha com `evento(..., estrito=True)` no mesmo `atomic`. Registre ator, motivo, antes e depois. O toque só sai após o commit. A devolutiva de envio reflete o retorno do FCM. **RED → mutante.** Injete falha de nota e de auditoria em casos separados. Em cada um, exija propagação, prazo anterior preservado, zero nota e ato novos e zero toque. Mate os mutantes que engolem uma dessas falhas ou antecipam o toque. `app/chamados/models.py:600` · `app/chamados/services/nota.py:75` · `app/core/observ.py:94` · `app/docs/LEIS.md:65` · `x_verif_f12_r.md:5`

### 3. Atomicidade da resposta HTML, API e declaração PWA

- **MENOS.** Troque as duas inspeções de `call_args.args[3]` por provas do efeito de correção a partir do ato vigente relido sob a trava. A API e o HTML já passam três argumentos posicionais. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:83` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:142` · `app/api/views.py:2608` · `app/chamados/views.py:1277`
- **MAIS.** Faça a transação da entrada comum abranger releitura, veto, resposta, projeção, resgate e materialização. Preserve Empresa → Colaborador. Pela API, com `TransactionTestCase`, injete falha real após a gravação da resposta no caminho de resgate ou materialização. Exija propagação e compare, após a falha, a resposta, a projeção e os efeitos derivados com o estado anterior. Na declaração de hora PWA, exercite uma candidata real destinada ao admin e outra ao DP, sem dublê do seletor. Se a entrada alcançar o mesmo PK, aplique o mesmo veto antes de costurar ou gravar. O alcance atual está [nao verificado]. **RED → mutante.** Remova a transação externa ao ato e, onde a candidata for alcançável, desligue o veto da declaração. Cada mutante deve cair na asserção do efeito correspondente. `app/chamados/services/disputa_emissao.py:1526` · `app/chamados/services/disputa_emissao.py:1617` · `app/chamados/services/disputa_emissao.py:1647` · `app/chamados/services/disputa_emissao.py:1672` · `app/chamados/views.py:1090` · `app/chamados/services/declaracao_texto.py:391` · `app/chamados/services/declaracao_texto.py:447`

### 4. Reuso serializado com a marca de pagamento

- **MENOS.** No R4, confira estado e trilha antes de `set_rollback(True)`. No teste legado de encerramento, troque o mock de K6 por TXT registrado na tripla real e preserve as asserções de encerramento. `app/chamados/tests/test_e1_v15d.py:122` · `app/chamados/tests/test_e1_v15d.py:149` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:113`
- **MAIS.** Na entrada de escrita que pode reusar, tome a mesma trava de Empresa de `marcar` e `desfazer` antes da primeira trava de Colaborador, inclusive nos chamadores que chegam com transação aberta. Mantenha a leitura de K10 dos dois dias e o rechaveamento sob a trava. **RED → mutante.** Use duas conexões e transações reais com sincronização. Com a marca ainda em transação, prove que o reuso espera. Após o commit, exija recusa, PK, dia e célula intactos e zero trilha de rechaveamento. Após desfazer, prove o reuso do mesmo PK. Mate o mutante que retira a trava de Empresa. `app/chamados/models.py:3374` · `app/chamados/models.py:3480` · `app/chamados/services/disputa_emissao.py:540` · `app/chamados/services/declaracao_texto.py:359` · `app/chamados/services/fio.py:1406` · `app/folha/export.py:599` · `app/folha/services/competencia_paga.py:89` · `app/folha/services/competencia_paga.py:112`

### 5. RED-CERTO e recibo por caso

- **MENOS.** Use totais apenas como índice do recibo. A causa dos oito `errors` do mx23, a queda do mx44 pela asserção esperada e a execução de mx25 na f12 estão [nao verificado]. `x_verif_f12_r.md:11` · `app/docs/PROMPTS.md:3224`
- **MAIS.** Antes da cura, rode cada RED no HEAD e guarde a falha pela asserção esperada. Depois, rode o mesmo caso na candidata limpa e no mutante que retira a regra. Junte por caso a linha da matriz, o teste, a asserção, o patch e o traceback da falha, com o resultado nas três árvores. Registre controles já verdes no HEAD como controles e prove a queda do mutante. Isole mx23 e explique cada erro. Recupere a regra atacada por mx25 e rode um patch equivalente se o antigo deixou de aplicar. Repita mx43 contra C7. Para mx44, ataque as guardas da rota que fica. A recusa de área deve dar `403`. A falta de `gerir_chamados` deve seguir o redirecionamento da ação existente. Nos dois casos, exija zero toque e ato. `app/docs/LEIS.md:136` · `app/docs/PROMPTS.md:3224` · `app/docs/PROMPTS.md:3225` · `app/chamados/tests/test_c7_tela_admin_encerra.py:802` · `app/chamados/views_cobrar.py:54` · `app/chamados/tests/test_e5_cobrar.py:28`

**Item 6 fica com o Code.** Sombra com cadastro real, censo e DRY da carga por empresa e tripla até 08/2026, frase literal do corte, mapa regenerado com K10 e descrição de K9 atualizada, inteira e opus final. Na sombra, inclua saídas da cobrança por destino, mudanças de estado dos colaboradores, lista do DP por `pk`/`colNN`, estoque do admin por colaborador, dia e empresa, DIFF da 10 por colaborador e rubrica, e hashes do gravado e do TXT da 09. Surpresa frente às referências de 1.134 chamados e 620 colaboradores pede **PAREI com a tabela**. Primeiro mês, sombra, hashes reais, vaga, precedência na árvore de pouso e execução dos REDs e mutantes desta volta estão [nao verificado]. `x_verif_f12_r.md:13` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/docs/BACKLOG.md:2504` · `app/folha/management/commands/carregar_competencias_pagas.py:73` · `app/core/juizes.py:365` · `app/docs/MAPA-JUIZES.md:126` · `bin/tests/test_juiz_novo_tem_corte.sh:39`

## CENSO

leitores:

- Tela e JS de cobrança, seleção da oferta e destino da tarefa. `app/templates/chamados/disputa_admin.html:13` · `app/templates/chamados/partials/_js_cobranca.html:47` · `app/chamados/templatetags/chamados_tags.py:18` · `app/chamados/services/tarefa_do_dia.py:397`
- Pauta, IA, entradas HTML/API/PWA, C7 e compatibilidade E5. `app/escala/services/fase_12x36.py:272` · `app/core/views_ia.py:862` · `app/chamados/views.py:1277` · `app/api/views.py:2608` · `app/chamados/views.py:1090` · `app/chamados/tests/test_c7_tela_admin_encerra.py:802` · `app/chamados/tests/test_e5_cobrar.py:28`

escritores:

- **Arquivos permitidos para os itens 1–2.** `app/chamados/urls.py:25` · `app/chamados/views_cobrar.py:28` · `app/chamados/services/cobranca.py:152` · `app/chamados/services/tarefa_do_dia.py:397` · `app/chamados/templatetags/chamados_tags.py:18` · `app/templates/chamados/disputa_admin.html:29` · `app/templates/chamados/partials/_js_cobranca.html:47` · `app/chamados/models.py:4691`
- **Migração permitida, se necessária para a origem tipada.** `app/chamados/migrations/0061_decisao_origem_cobranca_individual.py`, caminho novo proposto após a migração da cópia. `app/chamados/migrations/0060_perguntadisputa_origem_marco.py:4`
- **Arquivos permitidos para os itens 3–4.** `app/chamados/services/disputa_emissao.py:1526` · `app/chamados/services/declaracao_texto.py:359` · `app/chamados/models.py:3334`
- **Arquivos de teste permitidos.** `app/chamados/tests/test_competencia_paga_f7_fila.py:91` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:83` · `app/chamados/tests/test_declaracao_texto.py:117` · `app/chamados/tests/test_e1_v15d.py:122` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:113`

DECISOES:

- Ação existente somente com âncora canônica. Silêncio aberto sem âncora segue com o admin. Itens 1–5 no f14 e item 6 com o Code. `app/docs/RELATO.md:5927` · `app/chamados/services/fio.py:118` · `app/chamados/tests/test_competencia_paga_f7_fila.py:91` · `x_verif_f12_r.md:13`

perguntas de lei: 0

## 11/12 18:21 · sessao 001879424bba · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os dois módulos no CI | onde: app/manage.py:11

# INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · c14

Corrigi três entradas de fixture que a guarda da c13 recusava. Em memória, a guarda recusou as três entradas do HEAD `6bbc36019` e aceitou as três ajustadas. Conferi os mesmos horários, marcos, nomes de testes e asserções. Suíte Django [nao verificado]. `app/escala/models.py:583`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:17`, `app/ponto/tests/test_noturno_desconta_intervalo.py:112`, `app/manage.py:11`.

## Censo e RED-CERTO

O censo estático percorreu `test*.py` e os helpers em `tests/`, seguindo construtores, gravações, chamadas de cadastro e mudanças em `horarios_por_dia`. Usei as condições da c13 para o turno padrão, inclusive na personalizada com mapa, e para cada override. A guarda aplica 60 minutos acima de 6h líquidas e 15 minutos acima de 4h até 6h, com a exceção existente para jornada curta em modo fixo sem par de pausa. `app/escala/models.py:17`, `app/escala/models.py:583`, `app/escala/models.py:707`, `app/escala/models.py:799`, `app/escala/services/cadastro_tipo.py:309`.

| Fixture | Recusa no HEAD e testes afetados | Ajuste | [nao verificado]
|---|---|---|
| `PERSO_MT`, em `app/ponto/tests/test_motor_escala_marcos_do_dia.py:17` | Segunda, 9h líquidas e pausa zero. O `setUpTestData` barraria `test_quarta_override_saida_pontual_sem_antecipada` e `test_segunda_padrao_antecipada_real_detectada`. `app/ponto/tests/test_motor_escala_marcos_do_dia.py:23`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:33`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:38`. | `intervalo_indenizavel=True` preserva os turnos com duas batidas e as expectativas de saída antecipada de `0.0` e `> 50.0`. `app/ponto/tests/test_motor_escala_marcos_do_dia.py:21`, `app/ponto/motor_calculo_v2.py:2470`. |
| Helper `_te`, em `app/ponto/tests/test_noturno_desconta_intervalo.py:99` | `O263_COM` e `O263_COM2` declaram sexta `23:00–07:00`, 8h líquidas e pausa zero. Cairiam `test_comercial_desconta_o_intervalo_batido` e `test_MORDE_comercial_sem_intervalo_batido_conta_a_janela_cheia`. `app/ponto/tests/test_noturno_desconta_intervalo.py:112`, `app/ponto/tests/test_noturno_desconta_intervalo.py:134`, `app/ponto/tests/test_noturno_desconta_intervalo.py:156`. | Os dois chamadores passam `intervalo_indenizavel=True`. A geometria continua igual nos casos de 296 minutos com pausa batida e 356 sem pausa batida. Os outros dois chamadores declaram pausas de 60 minutos e usam o valor padrão `False`. `app/ponto/tests/test_noturno_desconta_intervalo.py:141`, `app/ponto/tests/test_noturno_desconta_intervalo.py:154`, `app/ponto/tests/test_noturno_desconta_intervalo.py:163`, `app/ponto/tests/test_noturno_desconta_intervalo.py:170`, `app/ponto/tests/test_noturno_desconta_intervalo.py:188`, `app/ponto/tests/test_noturno_desconta_intervalo.py:216`, `app/ponto/motor_calculo_v2.py:1103`. |

**Mutante de dados.** Remover `intervalo_indenizavel=True` de `PERSO_MT` e dos dois chamadores comerciais devolve as três entradas à recusa acima. Conferi o RED com os dados do HEAD e a guarda extraída da cópia, sem persistência. Os testes existentes exercitam os mesmos nomes e asserções. A certificação da suíte e do RED cabe ao Code e ao opus verificador. `app/escala/models.py:587`, `app/escala/models.py:623`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:21`, `app/ponto/tests/test_noturno_desconta_intervalo.py:144`, `app/ponto/tests/test_noturno_desconta_intervalo.py:166`.

### Casos fora do ajuste

- **Recusa esperada pelo teste.** O helper de `test_intervalo_piso_art71_cadastro` cobre 8h/30, 6h01/59, a tentativa de renomear o legado 157, o sábado longo sem pausa, o override no domingo de folga, o padrão curto de pausa da personalizada, o segundo par isolado e o override sem duração herdada. Os demais casos de recusa deliberada cobrem override com 15 minutos abaixo do piso de 60, janela curta de 10 minutos abaixo do piso de 15, janela ou duração de 30 minutos em turno longo e duração zero em turno longo. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:17`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:21`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:39`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:79`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:91`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:100`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:108`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116`, `app/escala/tests/test_hpd_art71.py:13`, `app/escala/tests/test_intervalo_piso_legal.py:24`, `app/escala/tests/test_intervalo_piso_legal.py:32`, `app/escala/tests/test_intervalo_piso_legal.py:51`, `app/escala/tests/test_wizard_intervalo.py:43`.
- **Estados legados simulados.** Os testes do DP criam tipos aceitos pelo cadastro e usam `QuerySet.update()` para representar a janela de 30 minutos, a duração zero e o override longo legado. A recusa posterior no primeiro caso é esperada. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:63`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:79`.
- **Construção em memória.** A régua com overrides de 9h, o override até meia-noite e os turnos de 8h do rótulo são lidos diretamente pelos testes. O caso de 30 minutos antes da meia-noite de O87 chama especificamente a validação da posição da janela. `app/escala/tests/test_marcos_def_hpd.py:13`, `app/escala/tests/test_marcos_override_meia_noite.py:7`, `app/escala/tests/test_rotulo_hpd.py:10`, `app/escala/tests/test_o87_intervalo_dentro_do_turno.py:27`, `app/escala/tests/test_o87_intervalo_dentro_do_turno.py:52`.
- **Entradas que passam pela c13.** O padrão sem janelas usa a duração padrão de 60 minutos, como no helper `dar_vinculo`. Os overrides de 4h têm piso zero. O domingo de 6h sem par cadastrado em `W12-COM` entra na exceção de jornada curta da guarda. A personalizada de 4h com duração zero deriva o padrão de `07:00–11:00`. `app/escala/models.py:110`, `app/escala/models.py:615`, `app/chamados/tests/_vinculo_do_dia.py:16`, `app/escala/tests/test_intervalo_modo_hpd.py:15`, `app/escala/tests/test_w12x36_hpd.py:36`, `app/escala/tests/test_wizard_perso_escalares.py:49`, `app/escala/services/cadastro_tipo.py:219`.

## Menos-e-Mais e verificação

O diff contém somente dados das fixtures nos dois módulos de teste e usa a flag que a guarda já lê. A validação de cadastro e a lista do DP continuam nas portas existentes. Os três ajustes couberam no dado de entrada. Quantidade de colaboradores, dias atingidos e valores exportados em produção [nao verificado]. `app/ponto/tests/test_motor_escala_marcos_do_dia.py:21`, `app/ponto/tests/test_noturno_desconta_intervalo.py:116`, `app/escala/models.py:587`, `app/relatorios/pendencias.py:148`.

A sintaxe dos dois módulos e `git diff --check` passaram. A execução abaixo parou com `ModuleNotFoundError: No module named 'django.core'`. Persistência e asserções pelo runner de CI [nao verificado]. `app/manage.py:11`, `app/config/settings/ci.py:40`.

```sh
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  ponto.tests.test_motor_escala_marcos_do_dia \
  ponto.tests.test_noturno_desconta_intervalo
```

Entrego o `r.md` nesta resposta, conforme o censo fechado de escrita. O commit ficou pendente porque os metadados Git do worktree ficam fora das raízes autorizadas. `.git:1`. [nao verificado]

```text
Regulariza fixtures de escala com intervalo indenizável

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: guarda em app/escala/models.py:587 e motor em app/ponto/motor_calculo_v2.py:1103
LEI-AKITA 2 padrao=Single Source of Truth
```

## 11/12 18:21 · sessao ce28f6d1cb6f · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: fechar a unidade da lavra publicada em cópia e reter o pouso até certificar o contrato inteiro | onde: app/chamados/reconciliador.py:1812

**DECIDIDO PELA LEI L-001, L-007 e L-099 e pela PARADA 3: (C) manter o contrato e dividir a construção em voltas da mesma obra | contestável.** A próxima volta fecha a cadeia da célula já publicada na conexão padrão. A edição de calendário e a prova de isolamento completo seguem abertas, com dono **ESTRUTURA** e um único aceite de pouso. Ampliar pelos nomes do laudo deixaria escritores fora do censo e alcançaria uma trava compartilhada com a guardada. A c62 ainda carece de um recorte independente certificado para pousar. `CLAUDE.md:11` · `CLAUDE.md:153` · `CLAUDE.md:174` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:122` · `app/docs/CORTES.md:502` · `app/docs/CORTES.md:638` · `app/docs/BACKLOG.md:2589`

### Os três bloqueios

1. **Suspensão até a baixa — defeito do produto, ESTRUTURA.** A c62 grava a identidade da lavra e as duas flags junto ao save. O fecho reúne as origens dos carimbos feitos na própria passada, o callback do pai leva apenas IDs e o lastro fecha e anota sem vincular o efeito à publicação que leu. São origens distintas do comportamento: o reconciliador reúne a prova do fecho, o signal agenda o pai e o lastro executa a transição. No calendário, `core/signals.py` é a borda que conhece as duas fotos, `cadastro_futuro.py` abre a frota que pode despachar e o receiver de chamados ainda reavalia por callback próprio. `app/ponto/portas/celula.py:1162` · `app/ponto/portas/celula.py:1266` · `app/chamados/reconciliador.py:819` · `app/chamados/reconciliador.py:843` · `app/chamados/signals.py:362` · `app/chamados/signals.py:411` · `app/ponto/services/lastro.py:425` · `app/core/signals.py:41` · `app/ponto/services/cadastro_futuro.py:109`

2. **Isolamento e rollback — defeito do produto, ESTRUTURA, com lacuna de prova.** A fila confere alias/schema, relê sob trava e recusa efeitos fora de `default`. A foto do feriado ainda é lida por PK no manager padrão, a exclusão do POST grava trilha antes do delete sem unidade comum e os pedidos financeiros sem célula usam `bulk_create` sem alias. O roteamento precisa passar pelas origens que leem, travam e escrevem: foto do feriado, catraca e seu registro transacional, contexto da órfã, nota e auditoria. M11/M12 adulteram o envelope na mesma conexão, e M03 simula a baixa concorrente. Dois bancos com PKs homônimos, dois schemas reais e rollback de POST ficam [nao verificado]. `app/chamados/reconciliador.py:1755` · `app/chamados/reconciliador.py:1812` · `app/core/feriados.py:86` · `app/core/views_config.py:185` · `app/ponto/portas/celula.py:1239` · `app/chamados/models.py:3190` · `app/chamados/services/trava_do_colaborador.py:76` · `app/chamados/services/contexto.py:101` · `app/chamados/services/nota.py:103` · `app/core/observ.py:137` · `app/ponto/tests/test_folha_online_defasagem.py:187` · `app/ponto/tests/test_folha_online_defasagem.py:428`

3. **Propagação até a baixa — defeito do produto, ESTRUTURA.** A unidade já reverte quando fábrica, ponta ou S2 devolvem falha. Ainda pode dar baixa após uma falha absorvida dentro da rejunção, da precedência, do receiver S144 ou da trilha de estado de chamado e disputa. A cura cabe nesses pontos de captura e nos chamadores da auditoria canônica, que já aceita `estrito=True`. O adaptador de trilha do POST também absorve falhas e entra na volta de calendário. `app/chamados/reconciliador.py:1817` · `app/chamados/rejuncao.py:88` · `app/chamados/rejuncao.py:107` · `app/ponto/services/cartorio.py:2273` · `app/chamados/signals.py:185` · `app/chamados/models.py:306` · `app/chamados/models.py:2337` · `app/core/observ.py:94` · `app/core/auditoria.py:17`

**Fronteira do aval.** `fechamento.py:2569` é despacho de calendário de hoje/passado. A borda de calendário já controla essa chamada. `fechamento.py:2634` também serve ao carimbo individual e à restauração sob guarda, portanto fica fora do censo desta decisão, junto com `GUARDA_COMPETENCIA`, K6/K9 e os caminhos do gravado e do TXT de 09/2026. O defeito de feriado de hoje/passado **com célula prévia** no motor é a única exigência externa a este contrato e segue com o dono indicado no 0830. Estado atual de C45 e hashes da guardada [nao verificado]. `app/core/signals.py:51` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1665` · `app/ponto/services/fechamento.py:1773` · `app/ponto/services/fechamento.py:2569` · `app/ponto/services/fechamento.py:2634` · `app/folha/export.py:695` · `app/folha/export.py:724` · `app/docs/LEIS.md:156` · `x_aval_0830.txt:1`

**Certificação da c62.** Dos itens 1–5, a cópia mostra publicação no JSON existente, retenção do legado sem vínculo, releitura sob trava e baixa no savepoint dos efeitos de chamado. O item 6 tem asserções para ordem, limites, relavra e pais, com concorrência simulada. Os itens 7–8 seguem sem prova integral. Compilei os sete módulos em memória e confirmei a falta de `django.core`. Os selos sem banco de emissão e sonda passaram, enquanto os duplos da fila C27 e da C5 falharam por falta de `DEFAULT_DB_ALIAS` e `_state`. Isso é defeito do **instrumento**. Nenhum caso ORM tem pouso certificado pelo material disponível. SHA/base por Git, RED de negócio, morte dos mutantes, inteira, opus/B3 e impacto atual em produção [nao verificado]. O BACKLOG registra 417/602 na relavra de controle de 24/11. `app/escala/models.py:1881` · `app/chamados/reconciliador.py:1744` · `app/ponto/tests/test_folha_online_defasagem.py:163` · `app/ponto/tests/test_folha_online_defasagem.py:229` · `app/ponto/tests/test_folha_online_defasagem.py:362` · `app/manage.py:11` · `app/ponto/tests/test_folha_online_defasagem_c27_emissao.py:11` · `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:209` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:35` · `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:125` · `app/docs/BACKLOG.md:2589`

### Brief do próximo construtor

- **OBRA FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO.** Evoluir a c62 em cópia pela cadeia da célula já publicada. O pouso depende do contrato inteiro. `app/docs/BACKLOG.md:2589` · `CLAUDE.md:153`
- **CENSO fechado de produto.** `app/ponto/portas/celula.py:665`, `app/chamados/reconciliador.py:1744`, `app/chamados/signals.py:390`, `app/chamados/models.py:306`, `app/chamados/rejuncao.py:88`, `app/chamados/services/feriado_reavaliar.py:44`, `app/ponto/services/lastro.py:425`, `app/ponto/services/cartorio.py:2273`.
- **CENSO fechado de prova.** `app/ponto/tests/test_folha_online_defasagem.py:163`, `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:25`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:233`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:125`. Entregar laudo em `app/r.md`, conforme `x_q_c62.md`.
- **RED da referência.** Reproduzir na c42 ambas as ordens e limites 1/2, relavra do mesmo dia, legado sem vínculo, carimbo e fecho em passadas distintas, Defesa 1, pai agregador e lastro. Exigir zero pedidos do ato suspenso e despacho do fato independente. `app/ponto/tests/test_folha_online_defasagem.py:174` · `app/ponto/tests/test_folha_online_defasagem.py:362` · `app/chamados/reconciliador.py:843` · `app/ponto/services/lastro.py:425`
- **RED da baixa.** Injetar falha abaixo das capturas reais de rejunção, precedência, trilha de chamado e disputa, S2, S143 e S144, além de nota dos pais e ponta. Atingir dois eventos, conferir rollback, origem/erro/tentativa em ambos e retry com um efeito por origem. Exercitar dois consumidores ORM. `app/chamados/reconciliador.py:1810` · `app/chamados/rejuncao.py:88` · `app/ponto/services/cartorio.py:2273` · `app/chamados/models.py:2337` · `app/chamados/signals.py:132` · `app/chamados/signals.py:185`
- **MENOS.** Retirar dos callbacks alcançados a execução direta dos efeitos da lavra publicada. Excluir suspensão por lote legado, varredura inteira sob política do filho e escolha pelo último JSON. `app/ponto/portas/celula.py:665` · `app/chamados/signals.py:411` · `app/docs/CORTES.md:502`
- **MAIS.** Pós-commit acorda pela referência persistida. O escritor existente recebe a origem efetivamente lida, com `estrito` e `despachar` independentes. Sem vínculo demonstrável, conservar pendência diagnosticada. Reusar o JSON, a catraca e a auditoria canônica. `app/ponto/portas/celula.py:1162` · `app/chamados/reconciliador.py:1830` · `app/chamados/reconciliador.py:1849` · `app/core/observ.py:94`
- **Pronto da volta.** RED de negócio na c42, verde ORM na candidata, selos em memória corrigidos sem afrouxar asserções e mutantes aplicados e mortos nas fronteiras alteradas. Informar entradas e saídas por arquivo, leitores alcançados e `LEI-AKITA` no commit com `Transactional Outbox` e zero juízes novos. `CLAUDE.md:22` · `CLAUDE.md:58` · `CLAUDE.md:159` · `app/docs/GLOSSARIO.md:17`
- **Fatia seguinte da mesma obra, ESTRUTURA.** Fechar as quatro edições mistas nos dois sentidos, dentro e entre competências, com ata, baixa, zero pedidos e fotos preservadas. No ato só futuro, consumir o pedido real e conferir gravado pela regra e segunda passada idempotente. `app/core/signals.py:41` · `app/ponto/services/cadastro_futuro.py:109` · `app/chamados/reconciliador.py:1923` · `app/docs/LEIS.md:122`
- **Completar isolamento antes do pouso.** Fechar o censo transitivo dos escritores e provar dois bancos com PKs homônimos, dois schemas reais, rollback de calendário, célula, outbox e trilha, descarte do callback e sucesso do outro tenant e do ato seguinte. Preservar os vetos e a ordem da guarda. `app/core/views_config.py:185` · `app/chamados/models.py:3146` · `app/chamados/reconciliador.py:1812` · `app/ponto/services/fechamento.py:1136`
- **Aceite da sessão.** Mesma árvore com inteira, bateria L-114, mutantes, censo, revisão Codex/opus e estado B3. Medir impacto em sombra da comp. 11 nas empresas 2, 3 e 4 por rubrica e dono, ensaiar reversão preservando pendências e conferir em leitura os hashes de 09/2026. Zero lei nova, juiz novo ou obra nova. `CLAUDE.md:153` · `CLAUDE.md:170` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:154` · `app/docs/CORTES.md:636` · `app/docs/CORTES.md:638`

## 11/12 18:21 · sessao 2bdfb692f4e2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code roda a suíte CI e consolida o commit | onde: app/core/tests/test_medida_turno_do_par.py:132

Os bloqueios 2 e 3 foram fechados nos três arquivos de teste autorizados. A cópia já estava no `HEAD ff36d814e`, com a volta a commitada sobre `7f73a7391`. Os ajustes da a2 ficaram na cópia de trabalho. Consolidar as duas voltas exigiria gravar no `.git` da árvore viva, onde fica o índice desta cópia. O `r.md` é este relato. `app/core/tests/test_medida_turno_do_par.py:132` · `app/ponto/tests/test_calculador_regras.py:171` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:172` · `/home/ronald/saas-hasner/.git/worktrees/wt-codex-dia-da-batida-juiz-unico-175937/HEAD:1`

## Menos e mais por bloqueio

- **1 · n.16.** Sai da lista de bloqueios desta volta pelo corte `APOSENTA-ORACULO-1112-1645` fornecido no brief. O sítio segue em J até a retirada do comando. A catraca mediu **49 → 37 J** no conjunto da volta a, com **189 → 178 registros**. `app/ponto/tests/test_contract_no_batida_date.py:270` · `app/ponto/tests/test_contract_no_batida_date.py:424` · `app/ponto/management/commands/e6_oraculo.py:152`
- **2 · Selo externo.** Removi cinco identidades B1 de `REGISTRO` e suas cinco ocorrências. A contagem B1 de `minutos_do_oraculo` passou de 3 para 2. Em `B2_menos_B1`, saíram os dois kernels da API, `_dia_do` do DIFF e a autópsia. Entrou `supra_juiz.Command.handle`. A medição deu **55 → 50 derivações**, **52 → 47 em B1** e **109 → 103 ocorrências**. `app/core/tests/test_medida_turno_do_par.py:130` · `app/core/tests/test_medida_turno_do_par.py:192` · `app/core/tests/test_medida_turno_do_par.py:277` · `app/core/tests/test_medida_turno_do_par.py:313` · `app/core/tests/test_medida_turno_do_par.py:413`
- **3 · Quatro testes legados.** Os dois testes aritméticos receberam `d0` como terceiro elemento. As asserções de **262, 502 e 0 minutos** e de paridade foram preservadas. Nos outros dois, retirei as asserções de aceitação da tupla sem dia e acrescentei a expectativa de `ValueError` com `sem dia da jornada`. Os casos noturno e diurno continuam em métodos próprios, renomeados pela recusa que exercitam. `app/ponto/tests/test_calculador_regras.py:164` · `app/ponto/tests/test_calculador_regras.py:187` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:172` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:183` · `app/ponto/calculador/nucleo.py:124`

Executei a função real `core.medida_turno_do_par.censo()` sobre `app/`. Para medir a base, usei a mesma função e substituí em memória a leitura dos arquivos de produção alterados pelas versões de `7f73a7391` obtidas com `git show`. Cada execução leu 799 arquivos. Comparei `numero`, os critérios, as identidades de `itens`, a soma de `len(item['linhas'])` por identidade e a publicação `a_classificar_pela_regra`. Com os registros antigos, falharam os três testes esperados, de números, ocorrências e publicação. Com os registros atualizados, os três passaram. `app/core/medida_turno_do_par.py:425` · `app/core/medida_turno_do_par.py:447` · `app/core/tests/test_medida_turno_do_par.py:520` · `app/core/tests/test_medida_turno_do_par.py:550` · `app/core/tests/test_medida_turno_do_par.py:618`

## RED-CERTO

Na base, os 11 testes novos da volta a produziram **12 falhas de asserção e zero erros**. Repeti a leitura da base em memória, restaurando um arquivo por vez. Cada teste voltou à mesma asserção da base. Os dois casos legados de recusa também falharam com `ValueError not raised` ao carregar o núcleo da base, que volta a aceitar o par sem dia. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_dia_da_batida_resto35a.py:70` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:172` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:183` · `app/docs/PROMPTS.md:3225` · `app/docs/PROMPTS.md:3258`

| Mutante da volta a | Regra revertida |
|---|---|
| M01 | Volta a usar a data civil no contexto provisório de `api/views.py`. `app/ponto/tests/test_dia_da_batida_resto35a.py:102` |
| M02 | Volta a usar a data civil no contexto provisório de `api/views_core.py`. `app/ponto/tests/test_dia_da_batida_resto35a.py:105` |
| M05 | Restaura o agrupamento civil com recuo heurístico de madrugada. `app/ponto/tests/test_dia_da_batida_resto35a.py:108` |
| M15 | Restaura a chave civil quando o par com entrada tem dois elementos ou dia `None`. `app/ponto/tests/test_dia_da_batida_resto35a.py:125` |
| M19 | Volta a indexar por instante e usar a data civil na ausência do dia. `app/ponto/tests/test_dia_da_batida_resto35a.py:150` |
| M20 | Descarta as PKs da autópsia e usa a data civil do primeiro instante. `app/ponto/tests/test_dia_da_batida_resto35a.py:173` |
| M21 | Restaura a primeira marca física e seu dia civil no piso da emissão. `app/ponto/tests/test_dia_da_batida_resto35a.py:199` |
| M22 | Volta a contar as ausências a partir da data civil da entrada aberta. `app/ponto/tests/test_dia_da_batida_resto35a.py:226` |
| M23 | Restaura `Min(timestamp)` e a projeção civil no piso da grade. `app/ponto/tests/test_dia_da_batida_resto35a.py:243` |
| M24 | Restaura a primeira marca física e seu dia civil no piso do supra-juiz. `app/ponto/tests/test_dia_da_batida_resto35a.py:248` |
| M39 | Restaura o filtro civil das marcas do dia. `app/ponto/tests/test_dia_da_batida_resto35a.py:251` |

## Verificação

Passaram em memória **103 testes**. Foram 11 da volta a, 12 C1 das APIs, 43 do selo externo, 10 do contrato e 27 dos dois módulos legados. Os selos usaram `unittest.TestCase` no lugar de `SimpleTestCase`. Os legados usaram dublês dos pontos de importação do Django e a função real do piso do Art. 71 extraída da fonte. Os 16 arquivos Python da entrega compilaram em memória e `git diff --check 7f73a7391` passou. `app/ponto/tests/test_dia_da_batida_resto35a.py:70` · `app/api/tests/test_dia_batida_c1.py:15` · `app/core/tests/test_medida_turno_do_par.py:45` · `app/ponto/tests/test_contract_no_batida_date.py:445` · `app/ponto/tests/test_calculador_regras.py:26` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:41` · `app/escala/models.py:6`

A execução via `manage.py` ficou **[nao verificado]**. O Python disponível falha ao importar `django.core`, e `config.settings.ci` aponta para PostgreSQL. Produção e competência 09/2026 **[nao verificado]**. `app/manage.py:11` · `app/config/settings/ci.py:6`

Comando para o Code, a partir de `app/`, com os labels conferidos nos módulos acima.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test --settings=config.settings.ci \
  ponto.tests.test_dia_da_batida_resto35a \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  ponto.tests.test_calculador_regras \
  ponto.tests.test_e6_oraculo_julga_impar \
  api.tests.test_dia_batida_c1
```

## Mensagem do commit único [nao verificado]

```text
RESTO-35 A: ler o dia julgado e atualizar os selos

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
quem-mais-le: APIs e emissor de disputas (app/api/views.py:758), desvio e explicador (app/chamados/services/explicador.py:201), rubricas (app/ponto/management/commands/diff_calculador.py:234), adoção e abandono (app/ponto/management/commands/emitir_furo_retroativo.py:101 e app/ponto/management/commands/marcar_abandono_provisorio.py:71), grade e reconciliador (app/ponto/management/commands/reconciliar_grade.py:121 e app/chamados/reconciliador.py:114)
LEI-AKITA: origem=app/docs/LEIS.md:117 e app/docs/CORTES.md:665, testemunha=app/ponto/turnos.py:3036 e app/ponto/turnos.py:3079, RED=app/ponto/tests/test_dia_da_batida_resto35a.py:70, juizes novos=0, padrao=juiz unico
```

## 11/12 18:20 · sessao b77b488bcf15 · - · - · origem=Ronald (tmux)

**Bloqueio 1 é defeito de produto, dono ESTRUTURA.** A c62 publica a identidade da foto e as duas opções no mesmo `atomic` do `save`. A fila distingue a publicação de um despertar. Isso sustenta os REDs de referência, ordem/limite e relavra, mas a execução em ORM fica [nao verificado]. `app/docs/LEIS.md:122` · `app/ponto/portas/celula.py:1162` · `app/ponto/portas/celula.py:1266` · `app/chamados/reconciliador.py:70` · `app/ponto/tests/test_folha_online_defasagem.py:163` · `app/ponto/tests/test_folha_online_defasagem.py:362` · `app/ponto/tests/test_folha_online_defasagem.py:398`

- `app/core/signals.py` conhece data e abrangência antes/depois e o relógio civil. Ali nasce a decisão de despacho do ato misto. `cadastro_futuro.py` cria o contexto da publicação futura e habilita o pedido direto. A borda pode suprimir a chamada direta de hoje/passado no ato misto, preservando o seletor atual. Outro receiver agenda reavaliação de feriado, cuja função abre de novo a frota e fecha, anota e audita. Encampar esse caminho na unidade existente ou preservar o escritor com a referência explícita. `app/core/signals.py:14` · `app/core/signals.py:41` · `app/core/signals.py:56` · `app/ponto/services/cadastro_futuro.py:109` · `app/ponto/services/fechamento.py:2569` · `app/chamados/signals.py:362` · `app/chamados/services/feriado_reavaliar.py:44` · `app/chamados/services/feriado_reavaliar.py:98`
- `app/ponto/services/lastro.py` lê a célula que o juiz efetivamente usa e ali executa retratação ou fecho com nota. É origem do efeito obrigatório, chamado antes da baixa. Na disputa, `_disputas` retém apenas fontes dos carimbos recém-feitos e `_origens_da_celula` consulta publicações pendentes. Exigir RED com carimbos em passadas distintas. O callback da porta ainda chama rejunção e reavaliação diretamente e o do agregador ordinário leva apenas IDs. A varredura comum pode convergir em `reconciliador.py`, mantendo o signal de batida como chamador e o comando como vigia. `app/ponto/services/lastro.py:425` · `app/ponto/services/lastro.py:441` · `app/chamados/reconciliador.py:2032` · `app/chamados/reconciliador.py:79` · `app/chamados/reconciliador.py:830` · `app/ponto/portas/celula.py:665` · `app/chamados/signals.py:411` · `app/chamados/reconciliador.py:2084` · `app/ponto/signals.py:241` · `app/chamados/management/commands/reconciliar_chamados.py:72`
- Para a fronteira de alias, `core/feriados.py` perde o alias na foto do calendário, apesar de o `save` já fazer lock e escrita com `using`. O carregador único de vínculos também consulta managers padrão e abastece os dois despachos. O emissor de pedido financeiro, já no censo, cria o JSON sem identidade e pelo manager padrão. `app/core/feriados.py:86` · `app/core/models.py:33` · `app/escala/alimentacao.py:77` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:346` · `app/ponto/services/cadastro_futuro.py:94` · `app/ponto/services/fechamento.py:2610` · `app/ponto/portas/celula.py:1230`
- A fronteira permitida de `fechamento.py`, se necessária, é o despacho de feriado. Alterar globalmente `_colaborador_do_evento_travado` alcança carimbo individual e restauração da 09/2026. O motor hoje/passado com célula prévia fica no dono do aval 0830. `app/ponto/services/fechamento.py:2569` · `app/ponto/services/fechamento.py:2634` · `app/ponto/services/fechamento.py:1665` · `app/ponto/services/fechamento.py:1773` · `app/ponto/services/fechamento.py:39` · `app/docs/LEIS.md:156` · `app/ponto/motor_calculo_v2.py:2732` · `x_aval_0830.txt:1`

Reproduzi em memória os 17 verdes de emissão e sonda C27 e os 11 erros de instrumentação em 23 testes da fila C27 e C5. Faltam `DEFAULT_DB_ALIAS` e `_state` nos duplos. Corrigir os duplos, preservando a semântica e a força dos casos. A sonda C27 já exige identificação do callback próprio e deve continuar mordendo a ausência da entrega se a passagem migrar para o outbox. O teste de ato só futuro em C18 confirma chamada mockada, e a baixa financeira em ORM continua [nao verificado]. `app/ponto/tests/test_folha_online_defasagem_c27_emissao.py:11` · `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:209` · `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:233` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:35` · `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:125` · `app/ponto/tests/test_folha_online_defasagem_c18.py:136`

## 11/12 18:20 · sessao e3ac8d90496a · - · - · origem=Ronald (tmux)

**Bloqueio 2 é defeito de produto, dono ESTRUTURA, com prova pendente.** A c62 valida alias e schema, relê eventos e trava as células, mas recusa todos os efeitos de chamado e pedidos financeiros no alias alternativo. A marcação de órfã também recusa o escritor de contexto fora do padrão. `app/chamados/reconciliador.py:1660–1669`, `:1693–1707`, `:1755–1775`, `:1812–1813`, `:1849–1864` · `app/ponto/management/commands/gerar_celulas.py:251–267` · `app/docs/LEIS.md:122`

A lista do laudo omite origens indispensáveis. `app/core/feriados.py:86–91` decide de onde vem a foto anterior do calendário. `app/chamados/models.py:294–326` e `:3146–3216` governam a escrita de estado e a catraca. `app/chamados/services/trava_do_colaborador.py:76–100` confere o registro e relê o dono pela conexão padrão. `app/core/observ.py:94–152` é o escritor único de auditoria e sua opção estrita ainda usa savepoint e manager sem alias. `app/chamados/signals.py:362–375` agenda uma reavaliação do feriado capaz de escrever depois do commit, porém agenda e relê pelo padrão. `app/chamados/services/fabrica_da_celula.py:169–174` e `:288–301`, `app/chamados/rejuncao.py:131–152` e `app/ponto/services/ponta_pequena.py:53–60` e `:94–105` fazem I/O obrigatório em caminhos próprios. A origem da propagação de precedência está na captura de `app/ponto/services/cartorio.py:2273–2280`.

`Feriado.save` já resolve o alias e abre o `atomic` certo. A borda de exclusão grava auditoria antes do `delete`, sem transação comum, e o adaptador `registrar_log` absorve erros. Aplicar transação na view requer usar a trilha canônica estrita e preservar autoria/IP. `app/core/models.py:33–43` · `app/core/views_config.py:185–201` · `app/core/auditoria.py:17–27` · `app/core/observ.py:94–110`

A borda financeira de calendário em `app/ponto/services/fechamento.py:2569–2583` emite pedidos. A função de trava do financeiro `app/ponto/services/fechamento.py:2634–2655` também serve ao carimbo individual e à restauração sob guarda, portanto não cabe admiti-la integralmente no censo. A trava de Empresa que ela chama pertence à entrega do TXT. A própria emissão de pedidos sem célula ainda usa `bulk_create` sem alias e a seleção lê os juízes de competência existentes. `app/ponto/services/fechamento.py:1665–1672`, `:1773–1780` · `app/folha/export.py:601–613` · `app/ponto/portas/celula.py:1205–1253` · `app/docs/LEIS.md:156`

M11/M12 adulteram JSON dentro de um único `TestCase`. M03 simula uma baixa dentro do hook, e `ci_tenants` define só o alias `default`. Dois bancos reais, schemas reais, rollback de POST e execução RED/verde em ORM ficam [nao verificado]. `app/ponto/tests/test_folha_online_defasagem.py:42`, `:187–200`, `:428–448` · `app/config/settings/ci_tenants.py:9–19` · `x_c62_r.md:5`

Recomendo **(C), manter retido o pouso e fechar a próxima volta pelo contrato da mesma obra**. A ampliação nominal proposta não cobre a cadeia e inclui uma função compartilhada com a guarda. A redução com pouso tampouco tem certificado independente. Manter diagnóstico e pendência durável e medir os efeitos, sem tratar o esgotamento de tentativas como baixa. `CLAUDE.md:11–15`, `:153–161`, `:170–183` · `app/docs/CORTES.md:502`, `:638` · `app/docs/BACKLOG.md:2589` · `app/docs/LEIS.md:122`, `:154`, `:156` · `app/chamados/reconciliador.py:1519–1521`, `:1558–1574`

## 11/12 18:15 · sessao 36f7b331f352 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

**PAREI no item 1.** A ação `cobrar_chamado` exige o PK de um chamado e usa esse chamado para aplicar a recusa por área. O teste da pergunta sem âncora confirma que ela chega à lista do admin sem esse vínculo. Cabe ao Code registrar o corte para esse caso. [Ação existente](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/chamados/views_cobrar.py:54) · [Teste sem âncora](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/chamados/tests/test_competencia_paga_f7_fila.py:91) [nao verificado]

Entreguei o [r.md parcial](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) com os itens pendentes, os patches recebidos de mx43 e mx44, os labels conferidos e a mensagem de commit. A volta ficou sem alteração de código e sem commit, conforme a regra da cópia. [Laudo](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:89) [nao verificado]

O teste local parou antes da coleta por falta de `django.core`. REDs, mutantes novos e os oito erros do mx23 ficam [nao verificado]. [Entrada dos testes](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/manage.py:11) [nao verificado]

## 11/12 18:15 · sessao d40c88ea56a6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**Bloqueia 3.** A entrega parcial está em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1), com o censo de leitores, as contagens do diff e a mensagem de commit proposta. [nao verificado]

A porta persiste a referência da lavra no JSON existente. A fila relê as pendências sob trava, valida a referência e dá baixa após os efeitos de chamado. O escopo acompanha o fecho da disputa, a Defesa 1 e a execução síncrona dos pais que listam o filho. [Porta da célula](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/celula.py:1162) · [Unidade da fila](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1744) · [Cascata do pai](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/signals.py:390)

O fechamento do contrato depende de fronteiras fora do censo. O calendário separa os dois lados da edição mista, a catraca usa a conexão padrão e a rejunção e a auditoria ainda absorvem falhas. [Calendário](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/core/signals.py:41) · [Catraca](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/models.py:3190) · [Rejunção](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/rejuncao.py:88) · [Auditoria](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/core/observ.py:110)

Passaram 17 testes sem banco de emissão e sonda, a compilação em memória e o `git apply --check` dos 12 mutantes. Dois testes da fila C27 e nove subtestes da C5 deram erro nos dublês. O runner ORM parou no import de `django.core`. RED, verde e morte dos mutantes em ORM ficam **[nao verificado]**. [Conferência local](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:50) · [Import do runner](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/manage.py:11) [nao verificado]

Os mutantes removem a política publicada (M01), baixam legado sem vínculo (M02), pulam a releitura sob trava (M03), antecipam a baixa (M04), absorvem falhas da Defesa 1, do agregador e de S143 (M05–M07), perdem a falha de S2 (M08), forçam o despacho suspenso (M09), misturam duas fotos (M10) e ignoram alias ou schema (M11–M12). [Patches e testes correspondentes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:33) [nao verificado]

## 11/12 18:15 · sessao cd1ed3169556 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code



_12089 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
