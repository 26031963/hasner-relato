# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 19:30** · publicado em **02/12/2026 19:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 19:30 · sessao bbc010711691 · - · - · origem=Ronald (tmux)

A função que julga o dia é `motivos_retencao_celula(colab, ini, fim, hoje=..., com_dias=True)`. Ela entrega as datas e causas retidas pelo mesmo laço que `classificar_export` usa para `furo_espelho` e que o fechamento consulta ao gravar `motivos_espelho`. [app/folha/export.py:1086] [app/folha/export.py:1300] [app/folha/export.py:1367] [app/folha/export.py:1438] [app/ponto/services/fechamento.py:1187]

A leitura oficial em lote, `dias_que_seguram`, mede o universo gravado cujo motivo primário é `furo_espelho`. O gerador real do TXT usa o mesmo juiz com fechamentos recalculados em memória. Os gates anteriores ao espelho podem mascarar dias e `ferias_com_batida` publica uma lista diária própria. `turno_aberto` em `travas_aprovacao` tem âmbito mensal e pode impedir o carimbo sem impedir a emissão no TXT. [app/folha/fora_da_folha.py:134] [app/folha/export.py:974] [app/folha/export.py:990] [app/folha/export.py:1077] [app/folha/views.py:215] [app/folha/views.py:224] [app/folha/export.py:938]

A sonda pode reutilizar `somente_leitura` em todos os aliases e abrir `tranca_em_lote` com o PK de `sistema` obtido por SELECT. Para as portas, uma carga da janela por empresa atende o laço, inclusive a consulta plural da oferta Resolver dia. O calendário lê `DiaPago` e a geometria em lote pode usar `CargaDaJanela.turnos`. [app/chamados/management/commands/diff_e3_sombra.py:30] [app/chamados/management/commands/diff_e3_sombra.py:109] [app/chamados/services/tarefa_do_dia.py:748] [app/colaboradores/services/calendario.py:293] [app/ponto/turnos.py:3112]

`validada_sem_efeito`, `efeito_sem_lampada` e `materializacao_recusada` são sinais positivos de B entregues pelo juiz da tarefa. `veredito_sem_lavra_vigente` é desconhecimento. Para C, conferir também os destinos do motivo publicados pelo Retrato. Uma oferta Resolver dia só garante retirada da retenção quando o ato autorizado realmente grava um veredito administrativo na célula. A escrita pode recusar por falta de marcos, ambiguidade ou ausência inválida. [app/chamados/services/tarefa_do_dia.py:145] [app/chamados/services/tarefa_do_dia.py:178] [app/folha/portas_retencao.py:80] [app/folha/portas_retencao.py:128] [app/ponto/services/veredito_celula.py:247] [app/ponto/services/veredito_celula.py:314] [app/ponto/services/veredito_celula.py:337] [app/ponto/services/veredito_celula.py:356] [app/escala/models.py:1772] [nao verificado]

Para D, existe o juiz `dono_da_divergencia`, acessível pelo montador `InsumosDoDono(sem_motor=True, cxr=...)`. Ausência de cobertura da lavra pode deixar o dono sem resposta. Cadastro sem turno tem uma face própria para comprovar encaminhamento ao DP. A data da avaliação requer uma fotografia do estado daquele momento, pois várias entradas da tarefa continuam lendo o estado atual mesmo quando se passa `agora`. [app/ponto/management/commands/e6_oraculo.py:53] [app/ponto/management/commands/e6_oraculo.py:182] [app/ponto/services/cxr_na_lista.py:165] [app/chamados/services/fabrica_da_celula.py:317] [app/chamados/services/tarefa_do_dia.py:554]

## 02/12 19:30 · sessao d74eb68b46c7 · - · - · origem=Ronald (tmux)

O retentor diário é `motivos_retencao_celula(..., com_dias=True)`. Para o universo dos dias que efetivamente explicam uma exclusão do TXT por espelho, `dias_que_seguram` aplica primeiro `classificar_export` e só abre os dias dos colaboradores com `furo_espelho`. O classificador também devolve motivos mensais e tem precedência própria. `app/folha/export.py:1086`, `app/folha/export.py:1300`, `app/folha/export.py:1438`, `app/folha/fora_da_folha.py:134`.

Precedência sugerida para evidência conclusiva:

1. **D** quando o mesmo dia tem destino causal inequívoco de cadastro/ausência e a tarefa publica cobrança ao colaborador. Os destinos por cadastro vêm de `_alvos_indefinida`; o app e `chamados_do_colab` são resultados da mesma carga. Há um segundo instrumento específico para chamadas de furo/turno em dia vetado. `app/folha/portas_retencao.py:37`, `app/chamados/services/tarefa_do_dia.py:741`, `app/chamados/services/tarefa_do_dia.py:802`, `app/ponto/services/furos_vetados.py:84`.
2. **B** para o mesmo fato que a tarefa apresenta como `materializacao_recusada`, `validada_sem_efeito` ou `efeito_sem_lampada`. `veredito_sem_lavra_vigente` exige pergunta. Uma recusa ou validação de um marco pode coexistir com outro motivo no mesmo dia. `app/chamados/services/tarefa_do_dia.py:178`, `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:485`.
3. **E** para `RESPONDER` efetivamente publicado no app, documentação exigida ou cadastro/ausência que o destino identifica como tarefa legítima do DP. A pauta de cadastro entregue pode estar fechada e não prova leitura. `app/chamados/services/tarefa_do_dia.py:191`, `app/chamados/services/tarefa_do_dia.py:324`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/fabrica_da_celula.py:317`.
4. **A** exige a porta, permissões, fato a decidir e evidência de que o ato remove a retenção pelo mesmo juiz. O código demonstra a cadeia, inclusive guardas e retornos de erro, mas uma foto do dia ainda retido não prova o resultado do ato. `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/ponto/views.py:3521`, `app/ponto/services/veredito_celula.py:247`, `app/ponto/services/veredito_celula.py:328`, `app/chamados/services/validacao.py:760`, `app/chamados/services/validacao.py:870`.
5. **C** exige ausência conhecida de rota da tarefa e de destino causal utilizável no retrato. Envelope com `nao_sei` e rota ausente é desconhecimento; tarefa vazia também não elimina destinos causais. `app/chamados/services/tarefa_do_dia.py:863`, `app/folha/retrato_folha.py:1025`.

`CargaDaTarefa.tarefa` lê a oferta do calendário até uma vez por colaborador. Essa oferta cai em `autoridade_do_periodo` e `motor.calcular_mes`. O opt-out existente `datas_em_aberto=NAO_PERGUNTADO` evita a chamada e preserva os insumos normais do predicado D4/C6. Ele também suprime a possibilidade de a falha desse leitor marcar a oferta desconhecida. Deve ser declarado na sonda, sem usar a variante para provar um resultado positivo real. `app/chamados/services/tarefa_do_dia.py:748`, `app/colaboradores/services/calendario.py:125`, `app/colaboradores/services/calendario.py:600`, `app/colaboradores/services/calendario.py:640`, `app/colaboradores/services/calendario.py:814`, `app/ponto/services/espelho.py:1225`.

`RESOLVER` cobre a oferta bloqueada por pergunta viva respondida no horizonte e a ordem entre decisão administrativa e encerramento do fio. `E4B-SCA-25` cobre a cobrança indevida com marco aceso e chamado vivo na fila, com `lastro.marcos_acesos` como evidência estreita. `OS6` tem escopo reduzido ao consumidor e ao RED delimitado, e o passivo sem marco nomeado está remetido a `TURNO-ABERTO-CLASSE`, com a questão de desenho ainda registrada. `app/colaboradores/services/calendario.py:491`, `app/docs/BACKLOG.md:2077`, `app/docs/BACKLOG.md:2435`, `app/ponto/services/lastro.py:153`, `app/docs/PROMPTS.md:3346`, `app/docs/RELATO.md:76`.

O `manage.py shell` padrão configura `saas`, que cria diretório e abre arquivos de log. A sonda deve entrar em shell já configurado para leitura ou inicializar com o perfil base, conexão e schema explícitos, sem bytecode e sem handlers em arquivo. `app/manage.py:9`, `app/config/settings/saas.py:83`, `app/config/settings/saas.py:118`, `app/config/settings/saas.py:137`.

## 02/12 19:27 · sessao 4a8e9adeb6c2 · RAMO2-HERANCA-VAO · leitura · origem=Code

# RAMO2-HERANCA-VAO · triagem de `bf2c373fc`

O anexo registra **10 falhas e 1 sucesso inesperado**. São **7 falhas e o sucesso inesperado ligados ao diff da c17b (a)**, mais **3 falhas de registro ou derivado desatualizado (b)**. A catraca e o MAPA já divergem na própria `c41ef452d`. Nenhum dos 11 resultados exigiu atribuição a uma falha preexistente no main (c) ou à interação do merge (d). `falhas.txt:8154`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/management/commands/gerar_diagrama.py:921`

Comparei as três árvores exportadas com `git diff --no-index`. A ancestralidade Git e a execução integral da suíte nos dois pais ficam **[nao verificado]**. As reproduções locais foram em memória e só leitura. Para conferir o MAPA localmente, mantive o total de portas da URLconf igual ao publicado e recalculei a cobertura pelo código. `bin/suite.sh:109`, `app/core/management/commands/gerar_diagrama.py:799`, `app/docs/MAPA.md:236`

## Resultado por falha

| Nº | Resultado | Classe e prova |
|---|---|---|
| 1 | `c4_lavras_separam…` · `motor` | **(a).** A HE100 de 4 h do turno de 02/11 foi parar na linha de 01/11. A c17b separa o dia usado para decidir a rubrica do dia publicado que a lavra usa para gravá-la. Ver o RED abaixo. `app/ponto/tests/test_feriado_um_juiz_porta.py:550`, `app/ponto/calculador/regras.py:433`, `app/ponto/services/dia_pago.py:261` |
| 2 | `c4_lavras_separam…` · `oraculo` | **(a).** A mesma partição chega ao oráculo, que também projeta as rubricas por `dia_da_jornada`. O anexo mostra `(4, 0, 4)` na véspera nas duas versões. `app/ponto/tests/test_feriado_um_juiz_porta.py:546`, `app/ponto/services/fechamento.py:1465`, `app/ponto/calculador/alimentacao.py:353` |
| 3 | `test_ruff_zero` | **(a).** `B023` no teste introduzido pela c17b. A `lambda` captura `feriado` do laço sem vinculá-lo na definição. `app/ponto/tests/test_ramo2_heranca_vao.py:93`, `app/ponto/tests/test_ramo2_heranca_vao.py:96`, `app/core/tests/test_contract_esmeril.py:22` |
| 4 | `test_MORDE_pendente_curado_sai_da_lista` | **(a).** O main contém `resultados_por_entrada[p.entrada] = p`. A c17b passa a agrupar pelo dia publicado, e a impressão antiga continua em `PENDENTES`. A checagem de texto passou no main e falhou na c17b e no pouso. `308f897ca/app/ponto/services/espelho.py:442`, `app/ponto/services/espelho.py:441`, `app/core/juizes.py:909`, `app/core/tests/test_contract_juiz_tela.py:34` |
| 5 | `test_o_censo_que_IMPEDE…` | **(a).** `carregar_dono` liga o carimbo a `geradora` e usa o nome em `escalas_do_periodo(…, mais=…)`. O AST do contrato só isenta o uso direto em `vinculo_do_dia` ou em teste com `None`. O censo externo deu `{}` no main e `{'ponto/services/fechamento.py': 1}` na c17b e no pouso. O código ainda chama `vinculo_do_dia` para decidir. `app/ponto/services/fechamento.py:304`, `app/escala/tests/test_contract_juiz_escala.py:97`, `app/escala/tests/test_contract_juiz_escala.py:228` |
| 6 | `test_CATRACA_linhas_reais…` | **(b).** O censo AST bate integralmente no main. Na c17b e no pouso, `heranca_por_gap` está registrada como `[2613]`, mas mede `[2624]` nos dois grupos. O B1 de `MotorBase.calcular_mes` está registrado como `[2608]`, mas mede `[2610, 2618, 2619]`. A entrada de `flip_automatico` já acompanha o main em `[65]` no pouso. `app/core/tests/test_medida_turno_do_par.py:259`, `app/core/tests/test_medida_turno_do_par.py:294`, `app/core/tests/test_medida_turno_do_par.py:307`, `app/core/tests/test_medida_turno_do_par.py:345`, `app/ponto/motor_calculo_v2.py:2610` |
| 7 | `test_MORDE_o_selo_nao_morde_a_propria_lapide` | **(a).** A reescrita do coletor suprimiu o comentário `trab_feriado/trab_normal morrem`. A checagem de texto passou no main e falhou na c17b e no pouso. O PDF ainda marca feriado lendo `dia['feriado']`. `308f897ca/app/relatorios/pdf_espelho.py:521`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96`, `app/relatorios/pdf_espelho.py:558` |
| 8 | `test_RED_pdf_e_espelho_leem_o_mesmo_corte…` | **(a).** O teste da c17b substitui a função que preenche o resumo. A geometria da tela passa na primeira asserção e o PDF recebe `0.0` na segunda. Ver o RED abaixo. `app/ponto/tests/test_ramo2_heranca_vao.py:493`, `app/ponto/tests/test_ramo2_heranca_vao.py:504`, `app/relatorios/pdf_espelho.py:238` |
| 9 | `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | **(b).** O selo confere os dois derivados. A divergência é no **MAPA**. A impressão do item 4 migra de `sem chamar` para `nao sei / impressao nao achada`. Na cobertura de `tela`, `67/5/37` vira `66/5/38`. O main bate na comparação local, e a c17b já apresenta a mesma diferença. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/management/commands/gerar_diagrama.py:603`, `app/core/management/commands/gerar_diagrama.py:921`, `app/docs/MAPA.md:216` |
| 10 | `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | **(b).** A asserção que caiu é o segundo check, depois de restaurar o MMD. Ele ainda retorna `1` pelo mesmo MAPA desatualizado. `app/core/tests/test_selo_diagrama_do_codigo.py:88`, `app/core/tests/test_selo_diagrama_do_codigo.py:95`, `app/core/management/commands/gerar_diagrama.py:923` |
| 11 | C2 `troca_12x36_para_6x1…` · **sucesso inesperado** | **(a).** O teste ainda tem `@expectedFailure`, e o anexo mostra que passou com `(0, 0, 4)`. Com as quatro batidas da fixture, os dois juízos confirmam os pares nos dias distintos. No recorte executado em memória, a c17b e o pouso publicaram o par `03:00–07:00` em D+1 e a L-097 preservou os 240 min na fatia 6x1. O laço do main herdou D, deixando o par fora da fatia nova. `app/ponto/tests/test_feriado_um_juiz_porta.py:1219`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1277`, `app/ponto/services/fechamento.py:399`, `app/ponto/motor_calculo_v2.py:2626`, `app/ponto/motor_calculo_v2.py:1645`, `308f897ca/app/ponto/motor_calculo_v2.py:2603` |

## RED dos dois testes de domínio [nao verificado]

- **C4, lavras dos dois turnos.** A fixture cria um único vínculo 6x1 com folgas em 01/11 e 02/11 e batidas `18:00–22:00` e `03:00–07:00`. O juiz separa os turnos. O vão de **5 h** ativa a herança no `MotorBase`, e o segundo par conserva 01/11 como dia publicado porque a exceção de cobertura é do Partido e a fixture tem um único vínculo. `particionar_ft` usa 02/11 para decidir a dobra, mas preserva 01/11 no mapa. O main reatribuía o mapa para 02/11 nesse ramo. Reproduzi a partição em memória nas três árvores: o main põe as 4 h normais em 01/11 e as 4 h de HE100 em 02/11, enquanto c17b e pouso põem as duas parcelas em 01/11. No anexo, ambas as versões param na asserção da véspera. O valor da linha de 02/11 naquela execução fica **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz_porta.py:29`, `app/ponto/tests/test_feriado_um_juiz_porta.py:461`, `app/ponto/tests/test_feriado_um_juiz_porta.py:550`, `app/ponto/services/fechamento.py:399`, `app/ponto/motor_calculo_v2.py:2583`, `app/ponto/motor_calculo_v2.py:2613`, `app/ponto/calculador/regras.py:450`, `308f897ca/app/ponto/calculador/regras.py:441`
- **PDF e espelho.** No subteste `22:00`, DNA `06:00–11:00`, a tela entrega os **300 min** na asserção sobre `tela['resultado']`. Para a asserção seguinte, o PDF chama `espelho_do_colab(periodo_exato=True)` e copia seu `resumo`. O resumo começa com `total_trabalhadas=0.0`, e `montar_dias` é quem o preenche com `somar_periodos`. O teste troca `montar_dias` por um mock que só devolve `[]` e também neutraliza `_folha_manda` do PDF. O `0.0` decorre dessa montagem da fixture. A asserção do anexo mede o resumo, e a geometria interna do PDF nessa execução fica **[nao verificado]**. `app/ponto/tests/test_ramo2_heranca_vao.py:455`, `app/ponto/tests/test_ramo2_heranca_vao.py:493`, `app/ponto/tests/test_ramo2_heranca_vao.py:501`, `app/ponto/services/espelho.py:458`, `app/ponto/services/espelho.py:1266`, `app/ponto/services/espelho.py:1298`, `app/relatorios/pdf_espelho.py:238`, `app/relatorios/pdf_espelho.py:320`

## CURA

- **Codex construtor na `wt-codex-ramo2-heranca-vao-000938`** — corrigir o c4 na origem do dia usado pelas duas lavras. Os dois turnos fechados da fixture devem produzir `(4, 0, 0)` na véspera e `(0, 0, 4)` no feriado. Preservar a herança das caudas reais cobertas pelo teste de turno que cruza a meia-noite. `app/ponto/tests/test_feriado_um_juiz_porta.py:543`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1282`, `app/ponto/services/fechamento.py:1426`, `app/ponto/services/fechamento.py:1483`
- **Mesmo construtor** — no teste do PDF, usar um `side_effect` de `montar_dias` que preencha o resumo via `somar_periodos`, como já faz o RED vizinho. No Ruff, vincular `feriado` na definição da `lambda`. No C2 da troca, retirar o `expectedFailure` desse caso ao fechar o verde. `app/ponto/tests/test_ramo2_heranca_vao.py:96`, `app/ponto/tests/test_ramo2_heranca_vao.py:517`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1277`
- **Mesmo construtor** — atualizar a impressão da dívida de `tela` para o cálculo de resumo que permanece em `montar_dias`. Encaminhar a carga de candidatos da borda pela alimentação de escala, mantendo `vinculo_do_dia` como decisor. Restaurar a lápide como comentário no PDF. `app/core/juizes.py:909`, `app/ponto/services/espelho.py:455`, `app/ponto/services/fechamento.py:304`, `app/escala/alimentacao.py:163`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96`
- **Na cópia de integração, após as correções de origem** — medir novamente e registrar `LINHAS_REGISTRADAS` no mesmo commit que muda as linhas. Regenerar os derivados com `python -B manage.py gerar_diagrama --settings=config.settings.ci`, a partir de `app/`, e conferir com `--check`. O anexo aponta somente o MAPA, e o gerador escreve os dois arquivos. `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/management/commands/gerar_diagrama.py:921`, `app/core/management/commands/gerar_diagrama.py:931`

## Comandos de reprodução

A partir de `app/`, em um ambiente de teste com as dependências e o banco descartável da suíte. O caso da aresta escreve e restaura o MMD e requer uma cópia gravável. Execução Django destes comandos nesta triagem **[nao verificado]**. `bin/suite.sh:564`, `bin/suite.sh:569`, `app/core/tests/test_selo_diagrama_do_codigo.py:85`

```bash
t() { python -B manage.py test "$@" --settings=config.settings.ci --noinput; }

# 1 e 2
t ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_c4_lavras_separam_os_dois_turnos_de_datas_distintas

# 3
t core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero

# 4
t core.tests.test_contract_juiz_tela.JuizTelaContratoTest.test_MORDE_pendente_curado_sai_da_lista

# 5
t escala.tests.test_contract_juiz_escala.JuizEscalaContratoTest.test_o_censo_que_IMPEDE_a_declaracao_e_MEDIDO_a_cada_run

# 6
t core.tests.test_medida_turno_do_par.CatracaTurnoDoParTest.test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit

# 7
t relatorios.tests.test_chave_sem_leitor_nao_volta.ChaveSemLeitorNaoVoltaTest.test_MORDE_o_selo_nao_morde_a_propria_lapide

# 8
t ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera

# 9 e 10
d=core.tests.test_selo_diagrama_do_codigo.DiagramaSaiDoCodigoTest
t "$d.test_MORDE_o_mmd_commitado_bate_com_o_codigo"
t "$d.test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo"

# 11
t ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_regra_c2_troca_12x36_para_6x1_feriado_em_D1_paga_o_feriado_6x1
```

## 02/12 19:25 · sessao dc583a34f89b · CLAUDE-MD-ENXUTO-2 · verificador · origem=Code

BLOQUEIA 16

O corte de 02/12 exige que as regras de todo turno fiquem no `CLAUDE.md`. O núcleo do rascunho mantém o escopo literal do aval, o RED primeiro, a suíte verde antes de todo pouso e o deploy exclusivo por `bin/deploy.sh`. As listas abaixo somam 16 achados. `app/docs/PROMPTS.md:3353`, `CLAUDE.md:28–29,37–38,90,255–264`.

## PERDIDAS

1. **Painel e respostas em português.** `IDIOMA-2611` está registrado como conduta aplicada no ato. Falta no núcleo e nas 16 skills do anexo. A regra está fora do inventário das 540 linhas. `app/docs/PROMPTS.md:3036`.
2. **Pergunta de lei exige ler e citar cada candidata, explicando por que ela não responde.** O anexo mantém a busca de lei existente e o rito de registrar a lacuna, mas omite a justificativa por candidata exigida por `LEI-SO-QUANDO-NOVA-2611`. `app/docs/PROMPTS.md:3028`, `CLAUDE.md:25–27,282–287`.

## REBAIXADAS

1. **Zonas invioláveis de ponto e escala.** O núcleo só cita o nome da guarda. Os limites do motor v2, da batida de chão, da identificação, do fuso, da grade, da célula e do universo de apuração ficam em `ponto-e-escala`. `CLAUDE.md:145–172,261–262`.
2. **Escrita em produção e dado pessoal.** A regra de que POST de smoke em produção conta como escrita e a proibição de exportar dado pessoal ficam em `infra-operacional`. `CLAUDE.md:209–210`.
3. **Atos que exigem `!`.** O núcleo cita «os `!`» e o escopo literal. A enumeração que permite reconhecer um ato vedado fica em `paradas-e-avais`, e o limite da competência guardada fica em `dinheiro-e-exportacao`. `CLAUDE.md:37–38,261–262,278–281,489–498`, `app/docs/LEIS.md:156`.
4. **PAREI, pergunta de lei e devolução do turno.** A regra fica em `paradas-e-avais`. A lacuna de lei vai ao topo do RELATO e a esteira segue pelo próximo item independente. Só o `!` devolve o turno. `CLAUDE.md:72–73,270–287,293–299`, `bin/hook_stop_fila1.py:73–79,1611–1627`.
5. **Espera única da sessão.** Acordar no primeiro `.rc` de qualquer obra viva ou em cinco minutos, colher os retornos e evitar espera por alvo único e polling ficam em `codex-e-agentes`. A retomada de 02/12 reafirma a espera única. `CLAUDE.md:339–353`, `bin/disjuntor.py:2129–2133,2144–2151`, `app/docs/PROMPTS.md:3355`.
6. **Um run por banco, contando o push.** O núcleo mantém «um run por banco». A cláusula operativa «push conta como run» fica em `suite-e-pistas`. `CLAUDE.md:135–137,261–262`, `bin/trava_teste.sh:2–9`.
7. **Proibição de editar a árvore viva.** O núcleo mantém «construir em cópia». A proibição explícita e o requisito de partir do HEAD ficam em `raias-e-pouso`. `CLAUDE.md:39–40,261,324–328`. [nao verificado]

## ALTERADAS

1. **Alcance da LEI-AKITA.** «Fatia que fura qualquer linha abaixo não fecha» abrangia os 13 itens. No núcleo do rascunho há sete abaixo desse enunciado. Os itens 6, 7 e 10–13 foram para três skills sem uma remissão que estenda a condição de fecho aos seis. O patch conta a numeração distribuída. `CLAUDE.md:14–51`, `bin/tests/test_lei_akita.sh:37–47`.
2. **Escalonamento após três voltas.** No anexo raspado de `cura-e-selos`, `[nome] ao opus sem esperar` virou `[nome] ao opus sem esperar`. A ação também consta em PISTA. O texto do rascunho antes da raspagem está [nao verificado]. `CLAUDE.md:456–460`, `app/docs/PISTA.md:105–116`.
3. **Alvo da manutenção.** «Manutenção deste arquivo» passa a titular `relato-e-pendentes/SKILL.md`. O texto mandava atualizar o `CLAUDE.md` quando mudassem infra, comando de teste, juiz, zona inviolável ou cron. O destino precisa ser nomeado após a mudança de arquivo. `CLAUDE.md:537–539`.
4. **Remissões para conteúdo movido.** `validacao-do-calculo` ainda manda buscar as três condições de dinheiro «logo abaixo na seção 7b» e aponta para o item 13 da seção 0. As condições estão em `dinheiro-e-exportacao` e o item 13 na própria skill de validação. `paradas-e-avais` ainda remete o motor à seção 4, agora em `ponto-e-escala`. `CLAUDE.md:45–60,145–146,278–281,484–488,504–505`.
5. **Nome inexato de teste, herdado do texto vivo.** `front-ui` conserva `::test_MORDE_as_DUAS_cascas`. O método no HEAD se chama `test_MORDE_as_DUAS_cascas_carregam_o_dialogo`. `CLAUDE.md:207`, `app/core/tests/test_selo_modal_nao_nasce_vazio.py:115`, `app/docs/LEIS.md:98`.

## LEITORES ORFAOS

1. **Publicação raspada do RELATO.** `relato.sh` entrega à raspagem apenas o `CLAUDE.md` da raiz. O comentário identifica as antigas seções 2 e 6 como motivo da publicação, e o selo continua cobrando só o arquivo raiz nas três etapas. A publicação proposta deixa de levar os trechos transferidos às skills. `bin/relato.sh:113–142,147,156–157`, `bin/raspar_publico.py:23–40`, `bin/tests/test_relato_publica_claude_md.sh:10–31`, `app/docs/PROMPTS.md:1774`.
2. **Anexo do Codex e guarda de volta.** `--anexo CLAUDE.md` incorpora apenas o arquivo indicado. O disjuntor reconhece o basename `CLAUDE.md` como anexo cheio e deixa `SKILL.md` fora desse conjunto. Os seis diffs não atualizam essa via. `bin/codex_pergunta.sh:148–151,787–799`, `bin/disjuntor.py:1622–1625,1753–1759`.

A busca em `bin/`, `.claude/` e `app/` também encontrou guardas de caminho e referências às seções em mensagens e docstrings. Outro leitor de conteúdo em `app/` ou `.claude/` está [nao verificado]. `bin/raia_agente.sh:29`, `bin/codex_pergunta.sh:270,810`, `.claude/settings.json:14–76`, `app/ponto/management/commands/supra_juiz.py:19`.

## Selos

Os seis diffs do anexo passaram no `git apply --check` contra a cópia. A execução integral dos selos, a ativação dos hooks, o carregamento das skills e o vínculo Git da cópia com o HASH informado estão [nao verificado]. `bin/tests/test_lei_akita.sh:44–47`, `bin/tests/test_suite_sh.sh:15–53`, `bin/tests/test_segredo_fora_do_argv.sh:31–36`, `bin/tests/test_agente_no_modelo.sh:26–28,290–345,355–400`, `bin/tests/test_teto_construtores_fonte_unica.sh:13–18,43–48`, `bin/tests/test_claude_md_regras_preservadas.sh:55–117`.

| Selo | Regra que o patch continua cobrando |
|---|---|
| LEI-AKITA | Cabeçalho na raiz, itens 1 a 13 uma vez cada nos blocos da raiz e das skills do mesmo alvo Git, literal de conduta no conjunto. O teste do literal continua textual. `bin/tests/test_lei_akita.sh:19–47,60–73`. |
| Suíte | Título canônico único em `suite-e-pistas`, mesmo recorte do comando e mesmo juiz para um único `--motivo` válido. Os casos negativos continuam passando pelo recortador. `bin/tests/test_suite_sh.sh:22–53,92–137`. |
| Segredo fora do argv | A mesma varredura passa pelo núcleo e pelas skills. Conserva a exceção existente para linhas com crase. O par de mutantes do HEAD cobre código e comentário em shell. `bin/tests/test_segredo_fora_do_argv.sh:19–36,51–57`. |
| Modelo de agente | Os blocos em `codex-e-agentes` continuam comparados ao disjuntor. Oito mutantes de texto passaram a apontar para a skill. `bin/tests/test_agente_no_modelo.sh:293–345,355–400`. |
| Teto de construtores | Compara a frase em `paradas-e-avais` e o recorte em `codex-e-agentes` à fonte única. Conserva os oito mutantes e impede que um recorte atravesse arquivos. `bin/tests/test_teto_construtores_fonte_unica.sh:13–18,32–75`. |
| Regras preservadas | A união passa a incluir as skills. Continua cobrando nomes, ponteiros, hashes de PISTA e os quatro mutantes. Conferi as 17 âncoras e hashes na cópia. O selo mede esses marcadores. `bin/tests/test_claude_md_regras_preservadas.sh:43–117`, `bin/tests/claude_md_regras.ref:1–115`, `bin/tests/pista_blocos.ref:1–17`. |

## Cobertura do inventário

Os números são do `CLAUDE.md` vivo. Cada nome de skill indica `.claude/skills/<nome>/SKILL.md`. Os desvios de alcance, texto e referência estão nas listas acima. `CLAUDE.md:1–540`, `app/docs/PROMPTS.md:3353`.

| Destino no rascunho | Linhas do `CLAUDE.md` vivo |
|---|---|
| `CLAUDE.md` | 1, 10–29, 35–38, 193, 255–264 até «a criterio.» |
| `mapa-sistema` | 2, 7–8, 74–83, 93–94, 186–189 |
| `front-ui` | 9, 206–207 |
| `raias-e-pouso` | 3–6, 39–40, 90–91, 131, 202–203, 315–328, 354–363, 371–376, 506–509 | [nao verificado]
| `cura-e-selos` | 30–34, 41–44, 62–71, 190–191, 194–201, 364–370, 444–469 |
| `validacao-do-calculo` | 45–61, 205, 504–505 |
| `infra-operacional` | 84–89, 92, 204, 208–210 |
| `suite-e-pistas` | 95–129, 132–144 | [nao verificado]
| `ponto-e-escala` | 145–172, 192, 510–511 |
| `crons-e-tabuleiro` | 173–179, 211–212, 243–254, 532–536 |
| `estrutural` | 180–185 |
| `cct-vigilantes-londrina` | 213–242 |
| `paradas-e-avais` | 72–73, 264 a partir de «VIRA AVISO», 265–312, 329–330 |
| `codex-e-agentes` | 331–353, 377–438 |
| `fila-e-dossie` | 313–314, 439–443, 470–474 |
| `dinheiro-e-exportacao` | 475–503 |
| `relato-e-pendentes` | 512–531, 537–539 até «Compacto e a funcao.» |
| `app/docs/LAPIDES.md` | 130 já tem a lápide 42 e `holerite` consta em `LABELS`. O plano antigo em 539–540 aponta para o mandato por família, com gatilho 20/20. `app/docs/LAPIDES.md:491–497`, `bin/regua.sh:23`, `app/docs/BACKLOG.md:1621`. |

## FILA

- **Duas filas.** As redações antigas de PARADA 6 e DINHEIRO 1 foram copiadas. Elas mandam lançar «aplicado, revise» em PENDENTES. A regra DUAS FILAS e o selo destinam a trilha do ato executado ao `FABRICANTE.md`. `CLAUDE.md:300–305,484–488,525–527`, `app/docs/FABRICANTE.md:96–99`, `app/core/tests/test_selo_pendentes_so_decisao.py:30–47`.
- **Roteamento e contador de raias.** A cópia ainda roteia a inteira de pouso para a VM por essa porta e já contém o medidor de raias. O pouso da rota nova em produção e a efetivação do portão da fila 2 com selo de pre-push estão [nao verificado]. `CLAUDE.md:99–103,321–323`, `bin/suite.sh:501–507`, `app/docs/BACKLOG.md:1944–1947`, `bin/raias_estado.py:117–124`, `bin/gerar_estado.py:213–224`.
- **Cron SUPRA_JUIZ.** A redação herdada «9 entradas, 1 por empresa» diverge da configuração da cópia, que declara três entradas por empresa e nove no total. A instalação em produção está [nao verificado]. `CLAUDE.md:250–252`, `app/config/crons.py:17,29–33,599–604`.
- **Gerador de contexto do Codex.** `bin/gerar_agents_md.py` aparece no BACKLOG como instrumento pendente dependente das antigas seções 2, 4, 4a e 4b. O arquivo não apareceu na cópia. `app/docs/BACKLOG.md:1102`, `app/docs/PROMPTS.md:1716`.

## 02/12 19:24 · sessao 68e0199befc7 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

BLOQUEIA 1

- **I23 ainda pode contar a mesma pergunta duas vezes.** O `OR` conta uma linha uma vez quando `ato_em` e `materializada_em` estão adiantados nela. O `~Exists` restringe apenas o ramo de `materializada_em`. Assim, dois `SILENCIO` com `ato_em` adiantado na mesma pergunta retornam duas linhas. Um `SILENCIO` histórico com `ato_em` adiantado e outro selecionado pelo carimbo atual também retornam duas. Ocorrência em produção [nao verificado]. `auditar_invariantes_chamados.py:1127–1135`
- **Comentário curado.** Descreve o `max` dos compensadores, o instante compartilhado por `SILENCIO.ato_em` e `materializada_em` sob a trava e o instante recebido da `RESPOSTA`, em linha com o código descrito na c8. Comentário e vigia estão no mesmo delta. Mesmo commit [nao verificado], pois a cópia veio sem metadados Git. `models.py:4510–4513`, `models.py:4902–4910` no laudo c8, `auditar_invariantes_chamados.py:1122–1135`, `logs/E4C-F5/CONTRATO-V2.md:4`
- **Os dois RED mordem pelo motivo certo, por inspeção.** O primeiro exige a contagem por `ato_em` sozinho e depois exige `1` com os dois campos adiantados na mesma linha. O segundo exige a contagem só pelo carimbo diante de dois `SILENCIO` com `ato_em` dentro do limite. Ambos esperariam `1` onde o I23 antigo retornaria `0`. A duplicação entre linhas fica sem caso. Execução [nao verificado]. `test_f5_contrato_v2_itens_3_5.py:175–190`, `auditar_invariantes_chamados.py:1132–1134` no laudo c8
- **Leitores, relógio e exceção.** O delta altera a leitura no I23. O único `timezone.now()` novo calcula o limite do comando. O filtro por maior `pk` só atribui o carimbo no vigia. O delta não altera outro leitor nem acrescenta `except` ou juiz de negócio. Inventário de leitores fora do delta [nao verificado]. `auditar_invariantes_chamados.py:1126–1135`, `models.py:4510–4513`, `test_f5_contrato_v2_itens_3_5.py:175–190`

**FILA**

- A c8 já apontava duas leituras de “último ato” e a cópia do predicado de admin em `_exigir_admin`. `models.py:4908`, `models.py:4936`, `views_disputa_admin.py:38–40` no laudo c8
- Efeito em folha do carimbo `ADMIN_DECIDIU` na competência 11 [nao verificado].

## 02/12 19:24 · sessao 54576e2b66e8 · INVENTARIO-PELA-REGRA · leitura · origem=Code

# Brief C4 · INVENTÁRIO-PELA-REGRA

**Base C3 indicada: `39cac5b51f20d6bd161a3d71f47133f8b3f4c182`.** Os quatro blobs dos testes da cópia coincidem com o lado antigo de `wt_suja.diff`. A leitura estática contou 50 métodos, sete skips LEI e 39 chamadas a `sem_campo`. O ensaio local `controle` passou. O hash do commit pelo Git e a execução nominal da suíte ficam **[nao verificado]**. `wt_suja.diff:2` · `app/folha/tests/_inventario_c3_mutantes.py:12–22,74–103,174–178` · `app/ponto/tests/test_inventario_escala.py:173–175`

## Arquivos a tocar

- `app/ponto/tests/test_inventario_escala.py` para ESC-08/09 e `app/ponto/tests/test_inventario_ausencia.py` para AUS-05/09/11/12. Reusar as fixtures da bateria. `app/ponto/tests/test_inventario_escala.py:45–175,300–332` · `app/ponto/tests/test_inventario_ausencia.py:98–128,167–212`
- `app/folha/tests/test_inventario_competencia.py` para os casos CMP abaixo e `app/folha/tests/test_inventario_folha.py` para FOL-15 quando houver especificação externa. Ajustar apenas os instrumentos de teste necessários em `app/folha/tests/_celulas.py` e `app/folha/tests/_inventario_c3_mutantes.py`. O verificador exige ID único, etiqueta com nascente válida, contagem de 50 métodos e a lista explícita de skips LEI. Atualizar a contagem com o censo nominal da ampliação. `app/folha/tests/_celulas.py:7–29` · `app/folha/tests/_inventario_c3_mutantes.py:12–22,74–103,146–156` · `parcial_interrompida.diff:242–246`
- BAT-01–15, CCT-01–12 e INT-01–05 entram no censo `ID → teste → rodada → hash`. Os três grupos estão ausentes dos quatro módulos C3. Recuperar os enunciados e implementar somente os IDs com gabarito decidido. A correspondência nas outras rodadas, os gabaritos por ID e os mutantes correspondentes ficam **[nao verificado]**. `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L3/r.md:9–23` · `L5/r.md:15–38`

## REDs da retomada

Escrever a resposta da regra na docstring antes da asserção e manter a `ETIQUETA`. Os mutantes abaixo são alvos de teste. A morte deles no recorte fica **[nao verificado]**. `app/docs/LEIS.md:136,154` · `app/folha/tests/_inventario_c3_mutantes.py:74–103`

| Caso | Regra escrita primeiro e asserção RED | Mutante que deve morrer |
|---|---|---|
| **ESC-08** | **L-086/L-095 e corte CLASSE3-FOLGA-100.** Em folga comum autorizada com escala certa, 240 min vão uma vez para `horas_folga_trabalhada`. Previsto, trabalhadas comuns, HE50, HE100 e HE100 feriado ficam em zero na lavra. | Lançar os 240 em trabalhadas comuns, duplicá-los em HE100 ou tratá-los como feriado. `parcial_interrompida.diff:371–391` · `app/ponto/services/dia_pago.py:202–210,234–250` · `app/folha/export.py:441–446` |
| **ESC-09** | **CLT art. 66.** Das 22h às 8h há 600 min de descanso, com déficit de 60 min sobre o mínimo de 660. Aproveitar a fixture e a prova do intervalo. A OJ 355 e os 60 min na HE50 do dia seguinte e do fechamento constam do rascunho. O aval desse lançamento na bateria está **[nao verificado]**. | Aceitar 600 min como descanso integral. Para o RED monetário, a confirmação do gabarito HE50 é a pendência. `parcial_interrompida.diff:393–412` · `app/ponto/utils.py:152–154` · `app/docs/BACKLOG.md:2029` · `app/folha/export.py:439–448` |
| **AUS-05** | **L-039/L-088.** Uma entrada às 8h com pergunta aberta mantém o furo, com 480 min previstos e zero falta decidida e descontada. Conferir pergunta sem resposta e sem validação, `furo_apurado=True` e `horas_falta=0`. O desconto de DSR por evento segue SEM-CAMPO. | Converter marco faltante em falta ou apagar o furo enquanto a pergunta está aberta. `app/docs/LEIS.md:87,120` · `app/ponto/tests/test_inventario_ausencia.py:98–128` · `app/ponto/services/dia_pago.py:340–357` |
| **AUS-09** | **L-088 e efeito `suprime` do afastamento INSS.** Nos cinco dias aprovados, de 26 a 30/10, esperar lista de faltas vazia, zero falta/atraso/saída antecipada e zero cobrança viva. Usar o retorno batido de 31/10 como controle da borda. | Tratar o dia coberto como falta ou continuar cobrando durante o afastamento. `parcial_interrompida.diff:271–286,296–306` · `app/docs/LEIS.md:120` · `app/ponto/catalogo/ausencias.py:86–95` · `app/ponto/tests/test_o322_afastado_nao_se_cobra.py:135–164` |
| **AUS-11** | **Regra disponível do cadastro.** `TipoAusencia.efeito` distingue `abona`, `desconta` e `suprime`. O diff acrescenta apenas um SEM-CAMPO para `remunerada`. O enunciado e o aval que escolhem os efeitos da licença particular ficam **[nao verificado]**, assim como o RED específico do ID. | Com o enunciado recuperado, o alvo é decidir pelo nome ou código da licença, ignorando o efeito cadastrado. `parcial_interrompida.diff:316–320` · `app/ponto/models.py:562–586` |
| **AUS-12** | **CLT arts. 130/134 e L-026/L-088/L-090.** Um gozo contínuo de 09/11 a 08/12 tem 12 dias na competência 11 e 18 na 12. Nos dois recortes, conferir as datas do mesmo gozo, zero falta e zero cobrança. Férias e terço saem pelo módulo próprio do Domínio. | Perder dias no corte, transformar dia de gozo em falta 8792 ou emitir cobrança durante o gozo. `app/ponto/tests/test_inventario_ausencia.py:149–165` · `parcial_interrompida.diff:322–337` · `app/folha/export.py:207–214,749–753` |
| **CMP-09** | **L-026/L-088, Lei 605/49 arts. 6º–7º.** Preservar 04/12 fora do vínculo, 240 min na admissão de 05/12 e o repouso de 06/12 na competência 12. Acrescentar o RED de zero falta, desconto e cobrança no repouso. | Cobrar o primeiro repouso ou incluir 04/12 no vínculo. `app/folha/tests/test_inventario_competencia.py:273–289` · `app/docs/LEIS.md:77,120` · `parcial_interrompida.diff:117–136,271–286` |
| **CMP-10** | **L-026/L-088, Lei 605/49 arts. 6º–8º.** Feriado de 20/11 fora do vínculo e na competência 11. Admissão em 21/11 com 240 min e repouso em 22/11 na competência 12. Esperar zero falta, desconto e cobrança no repouso. | Levar o dia 20 para a competência 12 ou cobrar o repouso de 22/11. `app/folha/tests/test_inventario_competencia.py:291–310` · `app/docs/LEIS.md:77,120` · `parcial_interrompida.diff:138–157,271–286` |
| **CMP-11** | **L-026/L-088, Lei 605/49 arts. 6º–7º.** Dia 19/01 fora do vínculo, 240 min em cada dia de 20 a 22/01, dia 20 na competência 01 e dias 21 a 24 na 02. Esperar zero falta, desconto e cobrança nos dois repousos, 23 e 24/01. | Perder o trabalho de 20/01 na virada ou cobrar qualquer um dos repousos. `app/folha/tests/test_inventario_competencia.py:312–333` · `app/docs/LEIS.md:77,120` · `parcial_interrompida.diff:159–183,271–286` |
| **CMP-15** | **CLT arts. 130/142/145, CF art. 7º XVII e L-026.** Gozo único de 15/11 a 14/12, com 6 e 24 dias nos recortes, sem falta, desconto ou cobrança. Preservar os feriados dentro do gozo e o retorno de 480 min em 15/12. O export documenta férias e terço no módulo próprio. | Perder dias na virada, emitir 8792 durante o gozo ou suprimir o dia de retorno. `app/folha/tests/test_inventario_competencia.py:408–444` · `app/folha/export.py:207–214` · `parcial_interrompida.diff:191–225,271–286` |
| **FOL-15** | **Contrato externo do Domínio.** O diff só reserva o ID com `skip externo`. Códigos, unidades, arredondamento, sinal e zeros exigem especificação externa **[nao verificado]**. O montador e o catálogo da cópia servem para confronto com a especificação. | Registrar, com a especificação em mãos, um mutante por divergência de código, unidade, arredondamento, sinal ou emissão de zero. `parcial_interrompida.diff:242–246` · `app/folha/export.py:34–45,739–753` · `app/folha/catalogo_rubricas.py:13–46` |

## Evidência nominal pedida para C5

O censo pede nova saída com instrumento corrigido para CMP-02/03/04 e AUS-05, com H12 para CMP-12/13, e o veredito específico de DSR de CMP-14. A saída e o hash da C5 ficam **[nao verificado]**. Na cópia, `_EmissorMudo._espelhar_marcos` já aceita `reaberto` por nome e retorna `False`. Preservar essa assinatura e exigir falha na asserção de regra ao matar cada mutante. `vermelhos.txt:1–8` · `app/folha/tests/_celulas.py:7–29` · `app/ponto/services/cartorio.py:1895,1904` · `app/folha/tests/_inventario_c3_mutantes.py:45–71`

| Caso | Regra e RED | Mutante que deve morrer |
|---|---|---|
| **CMP-02** | **Lei 605/49 art. 9º, Súmula 146 e L-026/L-095.** Feriado municipal trabalhado sem compensação, com 480 min de base em dobro e `800` na rubrica de feriado da fixture. DSR preservado. | Zerar a rubrica, deslocá-la para outra competência ou duplicar a base para `1600`. `app/folha/tests/test_inventario_competencia.py:77–90,162–183` · `app/folha/tests/test_inventario_folha.py:33–41` |
| **CMP-03** | **Lei 605/49 arts. 6º/9º, Súmula 146 e L-026.** A compensação integral de 11/12 mantém 480 min trabalhados no feriado de 10/12, zera a rubrica de dobra e preserva o DSR. | Ignorar a compensação e emitir a dobra, ou apagar os 480 min trabalhados. `app/folha/tests/test_inventario_competencia.py:185–211` |
| **CMP-04** | **Lei 605/49 arts. 1º/6º–9º e L-023/L-026.** O domingo da fixture é feriado estadual e conta um repouso, com uma semana de DSR preservado, zero perdido e zero reflexo. | Contar dois repousos pela coincidência ou perder o DSR. `app/folha/tests/test_inventario_competencia.py:77–82,213–228` |
| **CMP-12** | **CLT art. 477, L-026/L-095, H12 e corte DESLIGADO-NAO-TRAVA.** Dia 20/01 pertence à competência 01. Preservar 720 min até o último dia. A pendência de 15/01 deixa de reter, fica informativa para o DP e a classificação é `fora/rescisao_modulo_proprio`. | Exigir demissão estritamente antes do fim da janela, manter a retenção ou incluir o acerto no TXT mensal. `app/folha/tests/test_inventario_competencia.py:335–359` · `app/folha/export.py:54–60,865–880,1206–1237` |
| **CMP-13** | **CLT art. 477, L-026/L-095 e H12.** Preservar 240 min em cada competência. A demissão em 21/12 libera dezembro do motivo rescisório e classifica janeiro como `fora/rescisao_modulo_proprio`. A entrada efetiva de dezembro passa pelos demais portões. Os `400` centesimais de normais no TXT ficam **[nao verificado]**. | Reter dezembro só pela presença da data de demissão ou liberar janeiro para o TXT mensal. `app/folha/tests/test_inventario_competencia.py:120–141,361–380` · `app/folha/export.py:54–60,865–890` · `app/folha/tests/test_rescisao_modulo_proprio.py:43–49` |
| **CMP-14** | **L-026/L-095 e H12.** Preservar 1.920 min até 10/12. De 11 a 13/12, conferir fora do vínculo, zero previsto e trabalhado, zero semana de DSR e zero reflexo. Colher o resultado de DSR em subteste próprio. Dezembro segue pela rescisão. | Contar o repouso de 13/12 após o desligamento ou levar o acerto ao TXT mensal. `app/folha/tests/test_inventario_competencia.py:382–406` · `app/folha/export.py:54–60,865–880` |

O ensaio local `red-rescisao` caiu em **CMP-12/01, CMP-13/01 e CMP-14/12**, exatamente onde ainda exige a entrada do gabarito antigo. Atualizar o oráculo do ensaio para H12 junto com os testes. Validar a classificação pelo motivo e os minutos no espelho. O helper de movimento da C3 aceita qualquer registro `10` com o valor esperado, excetuadas duas rubricas, e por isso é insuficiente para provar normais. `app/folha/tests/_inventario_c3_mutantes.py:146–156` · `app/folha/tests/test_inventario_competencia.py:120–141` · `app/folha/export.py:54–60,439–460`

## Aproveitamento de `wt_suja.diff`

- **Reaproveitar** as fixtures de ESC-08/09 e AUS-09/12 e a ideia de conferir falta, descontos e cobrança por dia. Para provar cobrança zero, conferir que a célula foi julgada pelo emissor real e usar um controle que emita cobrança. `julgar_celula` pode retornar sem julgamento se faltar a célula. Para provar ausência de 8792 no TXT, cadastrar `falta_diurna` na fixture e provar a emissão no controle positivo. A fixture atual de CMP só cadastra feriado e adicional noturno. `parcial_interrompida.diff:271–306,322–337,371–412` · `app/ponto/services/cartorio.py:2078–2096,2113–2115` · `app/ponto/tests/test_o322_afastado_nao_se_cobra.py:139–164` · `app/folha/tests/test_inventario_competencia.py:52–56` · `app/folha/export.py:749–753`
- **Preservar as asserções da C3 em CMP-09/10/11/15.** O diff remove os skips LEI e substitui verificações de janela, vínculo, minutos, gozo e retorno por ausência de falta e cobrança. Aproveitar essa última verificação em testes dedicados, com os sete skips legais preservados. O código documenta reflexo de DSR calculado pelo Domínio e férias no módulo próprio. Fórmula, divisor, arredondamento e código de primeiro DSR, códigos de férias e terço e o literal do aval citado pelo diff ficam **[nao verificado]**. `app/folha/tests/test_inventario_competencia.py:273–333,408–444` · `app/folha/tests/_inventario_c3_mutantes.py:22,95–103` · `app/folha/export.py:207–214,453–460` · `app/folha/models.py:31`
- **CMP-06/07/08 e ESC-14 ficam fora desta construção.** O diff troca os três skips por dobra zero no 12×36 e acrescenta controles 6×1. Para ESC-14, a fixture histórica representa o ACT com um vínculo sintético. A C3 registra a pergunta de cláusula e base, e o export prevê dobra quando há cláusula aplicável. O ACT de 2016 e a cláusula aplicável aos vigilantes ficam **[nao verificado]**. `app/folha/tests/test_inventario_competencia.py:92–113,247–271` · `app/folha/export.py:402–423` · `parcial_interrompida.diff:421–444`

## Recorte e fechamento do censo

Comando para o construtor, em cópia executável. `bin/suite.sh:25–33,310–326`

```bash
bin/suite.sh --dir <copia> --only "folha ponto"
```

Anexar `ID → método → asserção → veredito`, motivo de cada skip, saída dos mutantes e hash da árvore rodada. Para saída nominal, a porta aceita `-- --verbosity 2`, que encaminha a execução para a VM. Recuperar L2/L4 e a saída nominal **da própria C3** para AUS-07, FOL-03, FOL-13, CMP-01 e CMP-05. As cinco marcas resumidas em `s.log` deixam esses verdes **[nao verificado]** por nome. `bin/suite.sh:109–131,234–245,354,558–569` · `censo_item1b/r.md:56` · `s.log:9–16`

A sonda fica fechada pelo dado fornecido, `pk=32`, 10/12/2026, municipal, PR, Londrina, com data e localidade iguais às fixtures CMP-02/03. Nome, fonte e conferência independente em produção ficam **[nao verificado]**. O catálogo efetivamente importado também fica **[nao verificado]**. `app/core/models.py:5–22` · `app/folha/tests/test_inventario_competencia.py:58–63,166–169,189–192` · `app/folha/catalogo_rubricas.py:13–46`

## 02/12 19:23 · sessao 3e29407be9ca · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

BLOQUEIA 1

- **B2 segue aberto no S143.** Reproduzi em memória uma resposta vigente no corte com validação posterior só na coluna. O carimbo monta o ato histórico e preserva a coluna posterior, mas a guarda de instantes compara o ato novo com a coluna e ignora o legado que seria gravado junto. Resultado: `par_ato_coluna`, zero carimbos. `app/chamados/models.py:3511–3538,3556–3557,4590–4594,4757–4769`
- **O S143 ainda pode ler o dia da máquina.** A prova direta de lastro recebe `agora` sem `hoje`. Mantive o corte fixo e avancei o dia da máquina de 20 para 21. O fallback do destino mudou de `False` para `True`. `app/chamados/services/disputa_emissao.py:2032,2118`, `app/chamados/juizes.py:643–650,841–852`
- **S144 e juiz das irmãs curados.** S144 deriva o dia civil por `_hoje(agora)` e passa o mesmo corte ao lastro e ao carimbo. O teto é inclusivo nas batidas da janela, na última batida que prova a pausa e na batida reapresentada. A reabertura consulta o juiz existente das irmãs com o corte. `app/chamados/services/materializacao.py:2361–2381`, `app/chamados/juizes.py:450–453,872–873,2230–2233`, `app/ponto/turnos.py:1870–1873,1905–1908,1921–1929`, `app/chamados/services/disputa_emissao.py:2140–2149`
- **K6 curado.** A retenção por item chama `evento(estrito=True)`. A exceção do `INSERT` sai do `atomic` do grupo, e o consumidor grava tentativa e erro com o evento pendente. Nenhum `except` novo engole a falha. `app/core/observ.py:94–110,137–153`, `app/chamados/reconciliador.py:528,1523–1547,1566–1569`
- **REDs.** Os 17 testes em memória passaram. Reverti as mudanças isoladamente em memória. Os REDs barraram a saída às 01:01, a prova futura da pausa, o veto pela coluna corrente, a perda do corte nas irmãs e a baixa após falha no `INSERT`. O selo do dia civil verifica a chamada a `_hoje`. O RED de validação posterior usa uma linha real e deixa o caso legado de fora. `app/chamados/tests/test_os6_relogio_memoria.py:163–182,222–229,261–264,332–335,396–404`, `app/ponto/tests/test_os6_turno_aberto_saida.py:406–410,549–585`
- **Fora do fecho.** API, espelho PDF e reapresentação C13 chamam `turnos_do_colab` sem `ate` e mantêm o recorte anterior. A leitura avulsa do C6 com `agora`, inclusive no app, passa a limitar a prova do turno. A materialização comum e a de irmãs chamam `carimbar` sem `agora` e seguem pela coluna. `evento` mantém o padrão anterior, inclusive em `evento_kw`. `app/api/views.py:1447`, `app/relatorios/pdf_espelho.py:451`, `app/ponto/turnos.py:1850,1870–1873,2999`, `app/chamados/services/pergunta_no_app.py:65`, `app/chamados/juizes.py:450–453,872–873,1593–1596`, `app/chamados/services/materializacao.py:1124,2116–2117`, `app/chamados/models.py:3506–3529`, `app/core/observ.py:94–110,156–162`

**FILA**

- O lote do C6 segue pela carga, que recorta por dias e pode divergir da leitura avulsa com `agora`. `app/chamados/juizes.py:450–453`, `app/chamados/services/carga_pergunta_viva.py:165–184`
- E4C-F1-B2b segue na fila. Cartório ordinário e batida ainda chamam E2 com o coletor desligado. `app/ponto/services/cartorio.py:1019–1027`, `app/chamados/reconciliador.py:1614–1619`, `app/chamados/services/fio.py:1702–1704`
- Hash da cópia, execução com ORM/PostgreSQL e efeito nos seis casos em produção [nao verificado].

## 02/12 19:19 · sessao ccdfd304e10e · E4C-F5-82-FALTA · verificador · origem=Code

APROVA

1. **Eleitor.** Cabeçalho e corpo compartilham o mapa do fio. Guarda e API v2 chamam o mesmo eleitor, com a ordem `-aberta_em, -pk` definida no serviço. A guarda recorta por chamado e a API por colaborador. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:154`, `app/chamados/services/fio.py:256`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016`.
3. **Lote.** A ação da mensageria dispara a proposta. Só `fila_validar_classificada()['refs_lote']` abastece a sessão lida pelo `sim`. O teste compara a lista ordenada recebida pelo executor com a da tela. `app/core/views_ia.py:133`, `app/core/views_ia.py:140`, `app/core/views_ia.py:149`, `app/core/views_ia.py:180`, `app/chamados/tests/test_fila_validar_lote.py:224`, `app/chamados/tests/test_fila_validar_lote.py:243`.

- **RED.** Trocar o eleitor por consulta própria derruba a asserção de chamada. Restaurar a exigência de `refs` derruba o caso sem refs no `sim`. Usar a ordem sugerida derruba a igualdade de listas. Restaurar a comparação por conjunto para decidir o texto derruba a asserção do rótulo no caso invertido. Execução dos mutantes [nao verificado]. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:341`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:351`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:362`, `app/chamados/tests/test_fila_validar_lote.py:228`, `app/chamados/tests/test_fila_validar_lote.py:241`.
- **Outros leitores.** `disputas_do_chamado_em_lote`, também chamado por `_disputa_do_chamado`, conserva o recorte de abertas e recebe os mesmos IDs para o fallback. A carga do fio conserva o recorte do histórico e a ordem. Outros leitores fora do delta [nao verificado]. `app/chamados/services/fio.py:133`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:172`, `app/chamados/services/fio.py:256`.

**FILA**

- **Relógio e exceções.** O chat continua passando `agora` da borda. A leitura interna preexistente continua disponível para proposta, contador e prévia da tela. Os trechos alterados não acrescentam `except`. `app/core/views_ia.py:139`, `app/chamados/services/validacao.py:1367`, `app/chamados/views_cobrar.py:306`, `app/chamados/views_cobrar.py:369`, `app/chamados/views_cobrar.py:382`, `app/chamados/services/fio.py:136`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016`.
- **Segundo juiz.** A mensageria conserva o recorte de exibição registrado no c11. As refs desse recorte ficam sem efeito no lote executável. `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/core/views_ia.py:140`, `app/core/views_ia.py:149`.

## 02/12 19:19 · sessao 42e2681bc4dc · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

| Item | Sítio arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|
| 1(a) Comentário | [models.py:4510](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/models.py:4510) | O comentário agora descreve o máximo aplicado a `SILENCIO.ato_em` e `materializada_em`. | — | Compilação `0` | [nao verificado]
| 1(b) I23, ato adiantado | [auditar_invariantes_chamados.py:1128](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1128) · [test_f5_contrato_v2_itens_3_5.py:175](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:175) | Na c8, um `SILENCIO` com `ato_em` futuro retorna `0` e o teste exige `1`. Com os dois campos adiantados, exige uma única contagem. | Retirar do I23 o ramo `SILENCIO`, mantendo `ATOS_QUE_COMPENSAM`. O teste volta a falhar com `0 != 1`. | c8 `1` · cura `0` · mutante `1` | [nao verificado]
| 1(b) I23, carimbo adiantado | [auditar_invariantes_chamados.py:1133](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1133) · [test_f5_contrato_v2_itens_3_5.py:183](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:183) | Na c8, só `materializada_em` está adiantado e o contador dá `0`. O teste exige `1` mesmo com um silêncio anterior no histórico. | Retirar só o filtro por `materializada_em`. O teste volta a falhar com `0 != 1`. | c8 `1` · cura `0` · mutante `1` | [nao verificado]

Os rcs de RED, cura e mutante são do ensaio em memória com o bloco do I23 e os dois testes novos. O recorte Django parou com `rc 1` no import de `django.test`. A execução com ORM fica [nao verificado]. [test_f5_contrato_v2_itens_3_5.py:30](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:30) [nao verificado]

## 02/12 19:18 · sessao 501c2e69fa4c · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

O recorte dos dois módulos alterados passou com **17 testes, `rc=0`**. Os seis REDs da tabela falharam na base r3 por asserção. Cada mutante listado foi executado isoladamente em memória. [nao verificado]

| Item | Sítio arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|
| B2 · S144, saída | `chamados/juizes.py:451`, `chamados/juizes.py:872`, `ponto/turnos.py:1872` | A saída de 01:01 deixa a pergunta pendente às 01:00 e autoriza o carimbo às 01:01. Exercita a consulta e o pareador reais. `chamados/tests/test_os6_relogio_memoria.py:337` | Omitir o corte na chamada ao juiz do turno, omiti-lo na consulta ou retirar `timestamp__lte`. | r3 `1`, cada mutante `1`, cura `0` |
| B2 · S144, pausa | `ponto/turnos.py:1908` | Uma batida futura fora da janela do turno deixa a pausa aberta no corte. `chamados/tests/test_os6_relogio_memoria.py:340` | Restaurar o agregado da última batida sem teto de instante. | r3 `1`, mutante `1`, cura `0` |
| B2 · S144, dia civil | `chamados/services/materializacao.py:2365` | O fecho obtém `hoje` pelo `_hoje` compartilhado. `chamados/tests/test_os6_relogio_memoria.py:310` | Voltar a chamar `_tz.localdate(agora)` em linha. | r3 `1`, mutante `1`, cura `0` |
| B2 · S143, validação | `chamados/models.py:3518`, `chamados/models.py:3527` | Grava o ato para a resposta vigente no corte e preserva a projeção da validação posterior. `chamados/tests/test_os6_relogio_memoria.py:160` | Voltar a barrar o ato histórico pela coluna corrente ou forçar a projeção histórica sobre o ato posterior. | r3 `1`, cada mutante `1`, cura `0` |
| B2 · S143, reabertura | `chamados/services/disputa_emissao.py:2147` | A irmã que aguardava validação no corte faz o pai reabrir. `chamados/tests/test_os6_relogio_memoria.py:231` | Omitir `**corte` na chamada ao juiz das irmãs. | r3 `1`, mutante `1`, cura `0` |
| K6 · trilha de setembro | `core/observ.py:110`, `chamados/reconciliador.py:528`, `chamados/reconciliador.py:1532` | A falha injetada no `LogAuditoria.objects.create` deixa o evento pendente e registra a tentativa. A segunda passada grava a retenção e dá baixa. `ponto/tests/test_os6_turno_aberto_saida.py:410`, `ponto/tests/test_os6_turno_aberto_saida.py:550` | Retirar `estrito=True` da retenção por item ou fazer `evento` engolir a exceção mesmo em modo estrito. | r3 `1`, cada mutante `1`, cura `0` |

O recorte ampliado retornou `rc=1`. Reproduzi na r3 os dois erros de importação do Django isolados nessa rodada. `chamados/tests/test_e4b_c4v14_memoria.py:51`, `chamados/tests/test_e3_c8b_sem_banco.py:347`. Execução com PostgreSQL e efeito nos seis casos de produção [nao verificado].

### FILA

- A leitura de turnos em lote do C6 ainda recorta por janela de datas. O efeito sobre a paridade entre lote e consulta avulsa [nao verificado]. `chamados/juizes.py:451`, `chamados/services/carga_pergunta_viva.py:165`

## 02/12 19:18 · sessao d3df7d196b55 · INVENTARIO-PELA-REGRA · sonda · origem=Code

**A linha da Sonda é `FERIADO pk=32`**, o único registro da janela de 21/11/2026 a 20/12/2026. Ela traz **Aniversario de Londrina**, em **10/12/2026**, com abrangência **municipal**, UF **PR**, município **LONDRINA** e fonte `Lei municipal de Londrina (aniversario da cidade)`. Dado raspado, linhas `FERIADO pk=32` e `FERIADO total=1`. [app/core/models.py:5–22](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/core/models.py:5)

**Os casos são CMP-02**, feriado municipal trabalhado sem compensação, **e CMP-03**, folga compensatória integral que tira a dobra. O relato da L4 confirma **10/12** e a abrangência **municipal** para os cenários de dobra e compensação. Os endereços dos casos vêm do anexo fornecido, `app/folha/tests/test_inventario_competencia.py:162–183` e `:185–211`. [app/docs/RELATO.md:15084](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/docs/RELATO.md:15084)

**O cadastro coincide nos quatro campos com a fixture disponível na cópia**: 10/12/2026, municipal, PR, Londrina. O código normaliza `LONDRINA` e `Londrina` para a mesma grafia e exige coincidência de UF e município para aplicar o feriado. A conferência direta da UF e do município nas fixtures de **CMP-02/03** fica **[nao verificado]**, pois o módulo da C3 só está referenciado no anexo. [app/colaboradores/tests/test_feriado_por_posto.py:46](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/colaboradores/tests/test_feriado_por_posto.py:46), [app/colaboradores/tests/test_feriado_por_posto.py:69–70](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/colaboradores/tests/test_feriado_por_posto.py:69), [app/core/feriados.py:32–66](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/core/feriados.py:32)

**O que falta:** a linha raspada fecha a pendência de cadastro da **Sonda**. Para fechar os casos, falta a saída nominal da **C5** com a fixture corrigida. A triagem da C3 registrou posto sem município em CMP-02/03/04. O resultado após a correção segue **[nao verificado]**. [app/docs/RELATO.md:15195](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/docs/RELATO.md:15195), [app/docs/RELATO.md:15200](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/app/docs/RELATO.md:15200)

## 02/12 19:17 · sessao 680a95b9bc18 · E4C-F5-82-FALTA · construtor · origem=Code

| Item | Sítio arquivo:linha | RED na c11 | Mutante | rc em memória |
|---|---|---|---|---|
| 1 | Cabeçalho, corpo, guarda e API v2 usam o eleitor de `app/chamados/services/fio.py:136`, com ordem `-aberta_em, -pk` e recortes por parâmetro. `app/chamados/services/fio.py:256`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016` | A guarda e a API passam consultas prontas em vez dos parâmetros de recorte. As duas asserções falham. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:352`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:363` | Em duas execuções, a guarda ou a API volta a fazer consulta própria com `-aberta_em, pk`. O selo falha por zero chamadas ao eleitor. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:351`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:362` | c11 **1**, cura **0**, guarda **1**, API **1** |
| 3 | Com `validar_classe_a`, o core monta a confirmação a partir da fila e guarda `refs_lote` na ordem recebida. O `sim` entrega essa lista ao executor. `app/core/views_ia.py:133`, `app/core/views_ia.py:140`, `app/core/views_ia.py:180` | Sem `refs`, o `sim` não aplica. Com as mesmas 200 refs em ordem inversa, a confirmação deixa de usar o rótulo da fila. `app/chamados/tests/test_fila_validar_lote.py:241`, `app/chamados/tests/test_fila_validar_lote.py:244` | Guardar `p.get('refs', [])` na sessão. A comparação da lista ordenada do chat com a da tela falha nos três cenários de sugestão. `app/core/views_ia.py:150`, `app/chamados/tests/test_fila_validar_lote.py:243` | c11 **1**, cura **0**, mutante **1** |

O recorte em memória passou com **14 testes**, usando dublês de Django, consultas e sessão. O recorte pelo `manage.py test` saiu com **rc 1** na importação de `django.core`. Integração Django [nao verificado]. `app/manage.py:11`, `app/chamados/tests/test_disputa_s127.py:39`, `app/core/tests/test_ia_escreve_com_sim.py:97`, `app/core/tests/test_ia_escreve_com_sim.py:155`

### FILA

A API v2 usa a disputa da pergunta de menor PK como representante de um destino sem entrada no mapa de eleitas. Efeito em produção [nao verificado]. `app/api/views.py:1037`

## 02/12 19:17 · sessao c33779661a81 · RAMO2-HERANCA-VAO · leitura · origem=Code

# BRIEF DO APPLY — RAMO2-HERANCA-VAO c17b

**Escopo proposto de escrita: empresa 2, competência 11/2026, somente col922.** O dado raspado mede `horas_reflexo_dsr` de `0` para `5,4463 h` na sombra. Esse é o único colaborador identificado com efeito na 11. A prova cobre a frota inteira do schema `juliani`. O col297 fica na lista do DP, fora da escrita. Pouso em produção, valores gravados e vigência atual da 10 **[nao verificado]**. (`aviso_dp.md:2–4`, `app/docs/RELATO.md:10`, `app/docs/RELATO.md:24`, `app/docs/RELATO.md:16920`)

## 1. Conferir a porta de recálculo

O comando é `recalcular_fechamento`. Recebe `--mes` e `--ano` obrigatórios, `--empresa` opcional, `--colabs` com PKs separados por vírgula, `--apply` para gravar e `--motivo-exportada` para a trilha. Sem `--colabs`, processa o universo da empresa na competência. Sem `--apply`, só fotografa os mensais já gravados da empresa, inclusive quando `--colabs` é informado. A simulação real é `recalcular_fechamento_mes(11, 2026, empresa_id=2, colaborador_ids=[922], somente_leitura=True)`. (`app/ponto/management/commands/recalcular_fechamento.py:57–71`, `app/ponto/management/commands/recalcular_fechamento.py:77–97`, `app/ponto/management/commands/recalcular_fechamento.py:110–132`, `app/ponto/services/fechamento.py:528–550`, `app/ponto/services/fechamento.py:611–624`)

```bash
docker exec -w /app saas_core python manage.py tenant_command recalcular_fechamento \
  --schema=juliani --empresa 2 --mes 11 --ano 2026 --colabs 922
```

O roteiro usa o serviço diretamente para reunir snapshot prévio, apply e verificação em uma transação externa. O `--apply` do comando existente grava sua foto em `/app/logs/recalculo` **depois** do recálculo e pode terminar com aviso de falha ao gravar a foto. A lista em `GUARDA_COMPETENCIA` contém a 09. O serviço genérico pode recalcular uma exportada fora dessa guarda, por isso o roteiro consulta `competencia_entregue` antes de autorizar a escrita na 11. (`app/ponto/management/commands/recalcular_fechamento.py:130–151`, `app/ponto/services/fechamento.py:37–51`, `app/ponto/services/fechamento.py:568–581`, `app/ponto/services/fechamento.py:611–642`, `CLAUDE.md:484–488`)

## 2. Fotografar o que o recálculo grava

- **`FechamentoMensal`** pode nascer por `get_or_create`. A escrita recalcula as 24 rubricas e contadores de `CAMPOS` além das chaves `mes` e `ano`, incluindo horas, extras e seus desdobramentos, previsto, realizado, abono, DSR e banco. Também grava `motivos_espelho`, `causa_espelho`, `previsto_em`, `derivado_em` e `atualizado_em`. A reversão deve guardar a linha inteira com PK, `colaborador_id`, chaves, decimais e nulos. (`app/ponto/services/fechamento.py:1031–1054`, `app/ponto/services/fechamento.py:1238–1291`, `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/models.py:401–488`)
- **`DiaPago`** é apagado e recriado por colaborador, competência e versão. O serviço lavra `motor` e tenta `oraculo` a partir da 10/2026. A recusa de procedência do oráculo tem tratamento próprio. Guardar todas as colunas e linhas das duas versões, inclusive `data=NULL` no ajuste mensal, `furo_apurado`, `detalhe`, versões, origem e `lavrado_em`. O reflexo de DSR fica no ajuste mensal. O snapshot também precisa representar conjuntos vazios. (`app/ponto/services/fechamento.py:1292–1348`, `app/ponto/services/fechamento.py:1364–1404`, `app/ponto/services/dia_pago.py:372–395`, `app/ponto/models.py:314–391`)

## 3. Ler os hashes da competência 10

O hash existente de `FechamentoMensal` por empresa é `lavrar_dias_pagos.Command()._hash_dos_fechamentos(2, 10, 2026)`. É um MD5 truncado a 12 caracteres com exclusões de campos de controle. Para `ExportacaoDominio`, `competencia_entregue(2, 10, 2026, registro=True)` retorna o registro vigente ou `None`. A prova do TXT usa `registro.pk`, `registro.hash_sha256` e `hash_do_txt(registro.conteudo)`. O roteiro acrescenta SHA-256 da linha inteira do mensal, da lavra diária e do histórico de exportações da empresa para cobrir também carimbos, substituições e invalidações. (`app/ponto/management/commands/lavrar_dias_pagos.py:54–78`, `app/folha/export.py:568–579`, `app/folha/export.py:661–699`, `app/folha/models.py:75–102`)

**Condição de parada.** O código registra que a 10 saiu da guarda após uma medição sem TXT em 25/11. Se o juiz devolver `None` no marco, registrar `PAROU: 10/2026 da emp2 sem TXT vigente para a prova pedida`. O hash das linhas da 10 continua legível. A condição de *exportada* para a 10 nesse marco **[nao verificado]**. (`app/ponto/services/fechamento.py:37–50`, `app/folha/export.py:677–699`, `CLAUDE.md:484–490`)

## 4. No marco do apply, gravar o snapshot antes e conferir o depois

O bloco usa o escopo acima, grava `reversao.json` com criação exclusiva e `fsync` antes da chamada de escrita e só confirma o apply se o mensal reproduzir o delta esperado, o ajuste `motor` conferir e os hashes da 10 forem iguais. `frota_11` guarda a base por PK para a prova posterior. Se o gravado já tiver mudado, ou se a leitura real mostrar outra rubrica, a checagem para antes de escrever. O invólucro abaixo é uma composição proposta, com execução **[nao verificado]**. (`CLAUDE.md:484–488`, `app/ponto/management/commands/aplicar_09_corte_b.py:219–224`, `app/folha/export.py:599–611`, `app/ponto/services/fechamento.py:1397–1409`, `app/ponto/services/fechamento.py:1430–1433`)

```bash
cd /home/ronald/saas-hasner
MARCO=$(date -u +%Y%m%dT%H%M%SZ)
PASTA="/app/logs/RAMO2-HERANCA-VAO/$MARCO"

ramo2() {
  docker exec -i -w /app -e "RAMO2_PASTA=$PASTA" -e "RAMO2_MODO=$1" \
    saas_core python manage.py tenant_command shell --schema=juliani <<'PY'
import hashlib
import json
import os
from pathlib import Path

from django.db import connection, transaction
from colaboradores.models import Colaborador
from folha.export import competencia_entregue, hash_do_txt, travar_entrega
from folha.models import ExportacaoDominio
from ponto.management.commands.lavrar_dias_pagos import Command as Lavra
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, restaurar_fechamento

pasta = Path(os.environ["RAMO2_PASTA"])
modo = os.environ["RAMO2_MODO"]
escopo = dict(mes=11, ano=2026, colaborador__empresa_id=2, colaborador_id=922)
fm = FechamentoMensal.objects.filter(**escopo)
dp = DiaPago.objects.filter(**escopo, versao__in=("motor", "oraculo"))

def exigir(condicao, motivo):
    if not condicao:
        raise SystemExit(f"PAROU: {motivo}")

def json_texto(dado):
    return json.dumps(dado, default=str, sort_keys=True, ensure_ascii=False)

def linhas(qs):
    return list(qs.order_by("pk").values())

def sha(dado):
    return hashlib.sha256(json_texto(dado).encode()).hexdigest()

def salvar(nome, dado):
    pasta.mkdir(parents=True, exist_ok=True)
    with (pasta / nome).open("x", encoding="utf-8") as arquivo:
        arquivo.write(json_texto(dado) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())

def foto_alvo():
    return {"fm": linhas(fm), "dp": linhas(dp)}

def foto_frota():
    return {
        str(r.pop("colaborador_id")): r
        for r in FechamentoMensal.objects.filter(mes=11, ano=2026)
        .order_by("colaborador_id").values("colaborador_id", *RUBRICAS)
    }

def prova_10():
    escopo10 = dict(mes=10, ano=2026, colaborador__empresa_id=2)
    mensal = linhas(FechamentoMensal.objects.filter(**escopo10))
    diario = linhas(DiaPago.objects.filter(**escopo10))
    historico = linhas(ExportacaoDominio.objects.filter(empresa_id=2, mes=10, ano=2026))
    vigente = competencia_entregue(2, 10, 2026, registro=True)
    return {
        "fm_md5_12": Lavra()._hash_dos_fechamentos(2, 10, 2026),
        "fm_sha256": sha(mensal), "fm_linhas": len(mensal),
        "dp_sha256": sha(diario), "dp_linhas": len(diario),
        "ed_sha256": sha(historico), "ed_linhas": len(historico),
        "vigente": None if vigente is None else {
            "pk": vigente.pk, "gravado": vigente.hash_sha256,
            "conteudo": hash_do_txt(vigente.conteudo),
        },
    }

exigir(connection.schema_name == "juliani", "schema diferente de juliani")

if modo == "hash10":
    print(json_texto(prova_10()))
else:
    exigir(modo in ("aplicar", "reverter"), "modo desconhecido")
    with transaction.atomic():
        travar_entrega(2)
        Colaborador.objects.select_for_update(no_key=True).get(pk=922, empresa_id=2)
        exigir(not competencia_entregue(2, 11, 2026), "11/2026 emp2 tem TXT vigente")
        if modo == "aplicar":
            hash_antes = prova_10()
            print("10 ANTES", json_texto(hash_antes))
            exigir(hash_antes["vigente"] is not None, "10/2026 emp2 sem TXT vigente")
            vigente = hash_antes["vigente"]
            exigir(vigente["gravado"] == vigente["conteudo"], "SHA do TXT vigente divergente")
            antes = foto_alvo()
            exigir(len(antes["fm"]) == 1, "mensal anterior do col922 ausente")
            gravado = antes["fm"][0]
            lido = recalcular_fechamento_mes(
                11, 2026, empresa_id=2, colaborador_ids=[922],
                somente_leitura=True, propagar_falha=True,
            ).get(922)
            exigir(lido is not None, "motor sem leitura para col922")
            delta = {k: (gravado[k], lido[k]) for k in RUBRICAS if gravado[k] != lido[k]}
            exigir(delta == {"horas_reflexo_dsr": (0, 5.4463)}, repr(delta))
            salvar("reversao.json", {
                "empresa": 2, "competencia": [11, 2026], "colaborador": 922,
                "alvo": antes, "frota_11": foto_frota(), "hash_10": hash_antes,
            })
            n = recalcular_fechamento_mes(
                11, 2026, empresa_id=2, colaborador_ids=[922], propagar_falha=True,
            )
            depois = foto_alvo()
            exigir(n == 1 and len(depois["fm"]) == 1, "processamento diferente de um mensal")
            exigir(all(depois["fm"][0][k] == lido[k] for k in RUBRICAS), "gravado difere do motor")
            ajuste = dp.get(versao="motor", tipo=DiaPago.TIPO_AJUSTE, data__isnull=True)
            exigir(ajuste.horas_reflexo_dsr == 5.4463, "reflexo divergente no ajuste motor")
            hash_depois = prova_10()
            print("10 DEPOIS", json_texto(hash_depois))
            exigir(hash_depois == hash_antes, "a prova da 10 mudou")
            salvar("apply.json", {
                "alvo": depois, "frota_11": foto_frota(), "hash_10": hash_depois,
            })
        else:
            antes = json.loads((pasta / "reversao.json").read_text())
            depois = json.loads((pasta / "apply.json").read_text())
            exigir(json.loads(json_texto(foto_alvo())) == depois["alvo"],
                   "col922 mudou desde o apply")
            velho = antes["alvo"]["fm"][0]
            campos = (*RUBRICAS, "motivos_espelho", "causa_espelho", "previsto_em", "derivado_em")
            escritos, veto = restaurar_fechamento(
                922, 11, 2026, {k: velho[k] for k in campos},
                motivo=f"Reversão RAMO2-HERANCA-VAO c17b {pasta.name}", retornar_motivo=True,
            )
            exigir(not veto and set(escritos) == set(campos), f"restauro mensal: {veto}")
            linhas_antigas = antes["alvo"]["dp"]
            dp.delete()
            DiaPago.objects.bulk_create([DiaPago(**r) for r in linhas_antigas])
            for r in linhas_antigas:
                dp.filter(pk=r["id"]).update(lavrado_em=r["lavrado_em"])
            exigir(json.loads(json_texto(linhas(dp))) == linhas_antigas, "restauro DiaPago divergente")
    print(modo, "confirmado", pasta)
PY
}

ramo2 hash10
```

Após confirmar o pouso pelo carimbo de deploy, executar o apply abaixo. O carimbo real do deploy **[nao verificado]**. (`bin/deploy.sh:430–436`, `app/docs/RELATO.md:10`)

```bash
ramo2 aplicar
```

## 5. Produzir a prova de frota depois do apply

A sonda chama **`ponto.services.fechamento.recalcular_fechamento_mes(..., somente_leitura=True)`**, a mesma função escritora, sem filtro de empresa ou colaborador. A prova compara **gravado antes × gravado depois × motor depois** por PK e rubrica, imprime o total de horas de cada colaborador (`horas_trabalhadas + horas_folga_trabalhada`) e conserva `horas_reflexo_dsr` a quatro casas. O coletor roda pelo `bin/sonda_frota.sh`, que usa `tenant_command shell --schema=juliani` no CPU de teste. (`app/ponto/services/fechamento.py:528–550`, `app/ponto/services/fechamento.py:611–620`, `app/ponto/services/fechamento.py:1889–1893`, `app/ponto/management/commands/aplicar_09_corte_b.py:155–157`, `bin/sonda_frota.sh:14–21`, `bin/sonda_frota.sh:38–47`)

```bash
OUT="/home/ronald/saas-hasner$PASTA"
(
  set -e
  {
    python3 -c 'import json, sys
for nome, arq in zip(("antes", "depois"), sys.argv[1:]):
    with open(arq) as f:
        print(nome + " = " + repr(json.load(f)["frota_11"]))' \
      "$OUT/reversao.json" "$OUT/apply.json"
    cat <<'PY'
import json
from decimal import Decimal
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

motor = {str(pk): r for pk, r in recalcular_fechamento_mes(
    11, 2026, somente_leitura=True, propagar_falha=True,
).items()}
universo = {str(pk) for pk in universo_da_competencia(11, 2026).values_list("pk", flat=True)}

def num(v):
    return None if v is None else Decimal(str(v))

def total(linha):
    if linha is None:
        return None
    return sum(num(linha[k]) for k in ("horas_trabalhadas", "horas_folga_trabalhada"))

def dif(a, b):
    if a is None or b is None:
        return None
    return {k: (a[k], b[k]) for k in RUBRICAS if num(a[k]) != num(b[k])}

mudaram = set()
for pk in sorted(universo | set(antes) | set(depois) | set(motor), key=int):
    a, d, m = antes.get(pk), depois.get(pk), motor.get(pk)
    delta = dif(a, d)
    if a != d:
        mudaram.add(pk)
    print(json.dumps({
        "colab": pk, "total_h_antes_depois_motor": [total(r) for r in (a, d, m)],
        "dsr_antes_depois_motor": [None if r is None else r["horas_reflexo_dsr"] for r in (a, d, m)],
        "presenca_antes_depois_motor": [r is not None for r in (a, d, m)],
        "delta_apply": delta, "divergencia_gravado_motor": dif(d, m),
    }, default=str))
print("universo", len(universo), "motor", len(motor), "gravado_antes", len(antes),
      "gravado_depois", len(depois), "mudaram", sorted(mudaram, key=int))
if (set(motor) != universo or mudaram != {"922"}
        or dif(antes.get("922"), depois.get("922")) != {"horas_reflexo_dsr": (0.0, 5.4463)}
        or dif(depois.get("922"), motor.get("922")) != {}):
    raise SystemExit("PAROU: prova de frota divergiu")
PY
  } > "$OUT/sonda.py"
  bash bin/sonda_frota.sh "$OUT/sonda.py" > "$OUT/frota.out"
  ramo2 hash10
)
```

No mesmo marco, anexar `frota.out` e os hashes antes/depois ao `RELATO`, com contagens de cobertura, o delta do col922 e o resultado da comparação da 10. Registrar em `PENDENTES` `aplicado, revise` se as verificações conferirem, ou `PAROU: <motivo>` se houver surpresa. Os resultados de produção **[nao verificado]**. (`CLAUDE.md:484–488`) [nao verificado]

## 6. Reverter, se necessário

Usar o mesmo `MARCO` e `PASTA`. `ramo2 reverter` confere o estado deixado pelo apply antes de restaurar, repõe o mensal pela porta `restaurar_fechamento` e recompõe o conjunto fotografado de `DiaPago` das duas versões na mesma transação. A porta registra um novo `atualizado_em` e restaura `derivado_em` quando ele é passado explicitamente. Se o mensal anterior estiver ausente, o roteiro para no apply, antes de qualquer criação. O restaurador antigo do repositório tem escopo 10/2026 e versão `motor`. (`app/ponto/services/fechamento.py:1480–1524`, `app/ponto/services/dia_pago.py:391–395`, `app/ponto/models.py:376–383`, `bin/restore_relavratura_10_2026.py:31–34`, `bin/restore_relavratura_10_2026.py:68–86`)

```bash
ramo2 reverter
ramo2 hash10
```

Execução do roteiro, hashes de produção e confirmação Git independente do hash da cópia **[nao verificado]**.

## 02/12 19:17 · sessao fb017d9316df · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 2

1. **Pre-opus após aceite — curado.** Recusa `71`, com ou sem cabeçalho, termina em infra quando falta recibo completo. A mesma mudança vale para recorte com `--dir`. `bin/suite.sh:542–548,602–622,662–689`
2. **Exceção antes de `pede` — curada.** Cabeçalho, `inicio=` ou `fim=` repetido descarta a amostra. Se nenhuma medir duração, a fila segue pela saída existente para a VM. `bin/suite.sh:483–504,537–548`
3. **Borda de 30 min — curada.** O corte compara a estimativa dobrada com `2 * lim`. Conferi em memória que `1799,5` e `1800` passam, e `1800,5` e `1801` excedem o teto. O cálculo usa o relógio do `ping`. Um `rodando desde` futuro ainda pode inflar o restante. `bin/suite.sh:359–361,462–470,475–479,505–512`
4. **Entrega parcial — curada no caso do pre_ver15.** Cabeçalho seguido de dois `255` vazios pode ficar guardado, mas sem a linha `imagem=` sai `71` antes de `log` e do certificador. `bin/suite.sh:574–610,624–640`
5. **BLOQUEIA — ainda há veto de OOM no pouso com `espera` não zero.** Com `espera` efetivo `0`, `oom=` duplicado ou ausente chega ao certificador. No outro ramo, a suite ainda exige `oom=0` antes de buscar o log, o que pode impedir a repetição de um vermelho remoto. `bin/suite.sh:390–419,605–626,640–670`, `bin/pista_certifica.sh:60–72`

**BLOQUEIA — selos anteriores incompatíveis com a c16.** O de rota ainda exige trava nas duas recusas após aceite e usa âncoras removidas. O de pouso ainda exige infra para OOM na coleta e histórico ambíguo. A régua roda esses selos e aborta antes da suíte se um falhar. `bin/tests/test_suite_rota_pista.sh:327–339,379–380,407–446`, `bin/tests/test_suite_pouso_na_pista.sh:451–465,544–546,592–610,981–985`, `bin/regua.sh:138–145`

- **RED novos.** Por leitura, as mutações atingem os efeitos esperados: avanço após recusa ou coleta parcial, descarte incorreto do histórico, passagem de `1800,5 s` e veto antes do juiz. `reprova` exige o diagnóstico esperado. `bin/tests/test_suite_pista_c16.sh:151–203,247–281`
- **Chamadores.** Pre-push roda via trava própria, sombra usa sua própria trava e `--only` efetivamente recortado sem `--dir` segue pela trava local. A régua ganha o selo c16 pelo glob de host. A volta intermediária entra com `--volta --dir` e lê `71` como vermelho. `bin/pre-push.sh:142–145`, `bin/sombra.sh:20–21,87,182–190`, `bin/suite.sh:681–689,756–766`, `bin/regua.sh:138–145,165–169`, `bin/volta_intermediaria.sh:32–40`

**FILA**

- Alinhar os selos anteriores e resolver o veto de OOM no ramo de vermelho remoto. `bin/tests/test_suite_rota_pista.sh:327–339,430–446`, `bin/tests/test_suite_pouso_na_pista.sh:451–465,544–546,592–610`, `bin/suite.sh:618–626,662–670`
- Execução integral dos selos, `--red-base` e comportamento do relógio e dos recibos na pista real [nao verificado].

## 02/12 19:15 · sessao 6c22282c264a · CLAUDE-MD-ENXUTO-2 · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 02/12 19:14 · sessao 949b3a8cbb16 · INVENTARIO-PELA-REGRA · censo · origem=Code

## A. Skips e vereditos da C3

A cópia tem **50 métodos**, **7 decoradores `@unittest.skip` de LEI** e **39 chamadas a `sem_campo`**: 13 de ESC, 10 de AUS e 16 de FOL. Cada chamada registra um skip de subteste com a mensagem `sem campo: {campo}. {motivo}`. O total coincide com os 7 skips LEI e 39 SEM-CAMPO informados para a C3. Quatro IDs combinam skip de subteste e falha, e aparecem como **vermelho** na tabela. `app/folha/tests/_inventario_c3_mutantes.py:12–22,74–103` · `app/ponto/tests/test_inventario_escala.py:173–175` · `censo_item1b/r.md:3` · `vermelhos.txt:1–10` (resumo fornecido)

O trecho fornecido resume `s.log:9–16` como cinco marcas `.`. A confirmação nominal pelo log fica **[nao verificado]** para os cinco métodos sem skip e fora dos vermelhos. Usei a cópia indicada para `39cac5b51`. A confirmação independente do hash pelo Git ficou **[nao verificado]**.

| ID | Método | Decorador ou skip e motivo | Arquivo:linha | Veredito C3 |
|---|---|---|---|---|
| ESC-01 | `test_ESC_01_comercial_semana_com_sabado_e_dsr` | SEM-CAMPO · “classificação DSR. A grade classifica o domingo como folga.”<br>“normais 2.640. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:180,191–192` | Skip SEM-CAMPO |
| ESC-02 | `test_ESC_02_plantoes_diurnos_e_descanso` | SEM-CAMPO · “normais 660 / 0 / 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:201,211` | Skip SEM-CAMPO |
| ESC-03 | `test_ESC_03_troca_de_vinculo_na_competencia` | SEM-CAMPO · “normais 480 / 660 / 0. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_escala.py:219,232` | Skip SEM-CAMPO |
| ESC-04 | `test_ESC_04_plantao_noturno_cct_pertence_a_entrada` | SEM-CAMPO · “normais 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:243,252` | Skip SEM-CAMPO |
| ESC-05 | `test_ESC_05_plantao_noturno_clt_relogio_e_hora_reduzida` | SEM-CAMPO · “diurno de relógio 240. O período expõe trabalhado total e noturno de relógio.” | `test_inventario_escala.py:263,272` | Skip SEM-CAMPO |
| ESC-06 | `test_ESC_06_plantao_previsto_em_feriado` | SEM-CAMPO · “normais 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:285,295` | Skip SEM-CAMPO |
| ESC-07 | `test_ESC_07_feriado_na_folga_do_plantao` | SEM-CAMPO · “normais 0. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:300,311` | Skip SEM-CAMPO |
| ESC-08 | Ausente na C3 | — | `test_inventario_escala.py:300–317` · `parcial_interrompida.diff:371–391` | Não rodou | [nao verificado]
| ESC-09 | Ausente na C3 | — | `test_inventario_escala.py:300–317` · `parcial_interrompida.diff:393–412` | Não rodou | [nao verificado]
| ESC-10 | `test_ESC_10_hora_extra_autorizada` | SEM-CAMPO · “normais 480. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:317,327` | Skip SEM-CAMPO |
| ESC-11 | `test_ESC_11_extra_integral_acima_de_duas_horas` | SEM-CAMPO · “normais 480. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:332,342` | Skip SEM-CAMPO |
| ESC-12 | `test_ESC_12_domingo_dsr_trabalhado` | SEM-CAMPO · “normais 0 e HE100 específica de DSR 240. DiaPago não distingue essas parcelas.” | `test_inventario_escala.py:353,366` · `vermelhos.txt:9` | **Vermelho** |
| ESC-13 | `test_ESC_13_comercial_trabalhado_em_feriado_dispensado` | SEM-CAMPO · “normais 0. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_escala.py:374,385` | Skip SEM-CAMPO |
| ESC-14 | Ausente na C3 | — | `test_inventario_escala.py:374–392` · `parcial_interrompida.diff:421–444` | Não rodou | [nao verificado]
| ESC-15 | `test_ESC_15_quatro_horas_e_saida_antecipada` | SEM-CAMPO · “normais 240 / 210. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:392,402` | Skip SEM-CAMPO |
| AUS-01 | `test_AUS_01_falta_decidida_e_dsr_do_horista` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“DSR descontado 240 e DSR devido 0 em minutos. A apuração expõe semanas com DSR e reflexo, sem essas duas bases.” | `test_inventario_ausencia.py:31,42–44` | Skip SEM-CAMPO |
| AUS-02 | `test_AUS_02_atestado_de_dia_previsto` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.” | `test_inventario_ausencia.py:50,59` | Skip SEM-CAMPO |
| AUS-03 | `test_AUS_03_atestado_em_folga_de_plantao` | SEM-CAMPO · “consumo de saldo 0 por atestado. O atestado não expõe consumo de saldo.” | `test_inventario_ausencia.py:65,76` · `vermelhos.txt:1–2` | **Vermelho** |
| AUS-04 | `test_AUS_04_atraso_sem_falta_integral` | SEM-CAMPO · “normais 450. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:83,92` | Skip SEM-CAMPO |
| AUS-05 | `test_AUS_05_uma_batida_com_pergunta_em_aberto` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.” | `test_inventario_ausencia.py:98,120` · `vermelhos.txt:1–2` | **Vermelho** |
| AUS-06 | `test_AUS_06_ferias_de_trinta_dias_com_salario_fixo` | SEM-CAMPO · “férias brutas R$ 3.000, terço R$ 1.000, total R$ 4.000 e pagamento até 28/02. O agendamento expõe gozo e dias. A apuração de ponto não expõe verbas nem pagamento de férias.” | `test_inventario_ausencia.py:130,143–144` | Skip SEM-CAMPO |
| AUS-07 | `test_AUS_07_gozo_continuo_no_corte_do_dia_21` | Sem skip | `test_inventario_ausencia.py:149–165` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| AUS-08 | `test_AUS_08_feriado_conta_dentro_do_gozo` | SEM-CAMPO · “normais 480 no retorno. A apuração não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:167,178` | Skip SEM-CAMPO |
| AUS-09 | Ausente na C3 | — | `test_inventario_ausencia.py:167–187` · `parcial_interrompida.diff:296–306` | Não rodou | [nao verificado]
| AUS-10 | `test_AUS_10_licenca_casamento_tres_dias` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.”<br>“normais 480 no retorno. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:187,204–205` | Skip SEM-CAMPO |
| AUS-11 | Ausente na C3 | — | `test_inventario_ausencia.py:187–212` · `parcial_interrompida.diff:316–320` | Não rodou | [nao verificado]
| AUS-12 | Ausente na C3 | — | `test_inventario_ausencia.py:187–212` · `parcial_interrompida.diff:322–337` | Não rodou | [nao verificado]
| FOL-01 | `test_FOL_01_dia_comum_contribui_para_folha` | SEM-CAMPO · “480 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:130,138` | Skip SEM-CAMPO |
| FOL-02 | `test_FOL_02_extra_autorizada_no_txt` | SEM-CAMPO · “480 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:146,155` | Skip SEM-CAMPO |
| FOL-03 | `test_FOL_03_dsr_trabalhado_em_rubrica_propria` | Sem skip | `test_inventario_folha.py:159–173` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| FOL-04 | `test_FOL_04_feriado_trabalhado_em_rubrica_propria` | SEM-CAMPO · “0 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:175,185` | Skip SEM-CAMPO |
| FOL-05 | `test_FOL_05_noturno_cct_base_da_0025` | SEM-CAMPO · “660 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:189,198` | Skip SEM-CAMPO |
| FOL-06 | `test_FOL_06_semana_integral_do_horista` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“1.440 normais, DSR devido 240 e DSR descontado 0 no TXT. O emissor não publica normais nem as duas bases de DSR.” | `test_inventario_folha.py:204,210–212` | Skip SEM-CAMPO |
| FOL-07 | `test_FOL_07_falta_decidida_na_rubrica` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“240 minutos na linha de falta. O TXT registra faltas em dias, com as datas em registros 11.” | `test_inventario_folha.py:218,226–227` | Skip SEM-CAMPO |
| FOL-08 | `test_FOL_08_falta_e_dsr_ficam_em_rubricas_distintas` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“DSR descontado 240 e DSR devido 0 no TXT. O emissor não publica essas duas bases em minutos.” | `test_inventario_folha.py:239,245–246` | Skip SEM-CAMPO |
| FOL-09 | `test_FOL_09_atraso_sem_falta_nem_antecipada` | SEM-CAMPO · “450 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:254,262` | Skip SEM-CAMPO |
| FOL-10 | `test_FOL_10_partes_do_trabalhado_e_desconto` | SEM-CAMPO · “1.410 normais no TXT e soma das parcelas com normais. O emissor não tem evento de normais e a lavra não tem essa parcela exclusiva.” | `test_inventario_folha.py:268,282–283` | Skip SEM-CAMPO |
| FOL-11 | `test_FOL_11_quatro_dias_de_borda_do_corte` | SEM-CAMPO · “480 normais de 21/10 no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:292,305` | Skip SEM-CAMPO |
| FOL-12 | `test_FOL_12_noturno_na_virada_da_competencia` | SEM-CAMPO · “660 normais no TXT de outubro. O emissor não tem evento de normais.” | `test_inventario_folha.py:315,324` | Skip SEM-CAMPO |
| FOL-13 | `test_FOL_13_gerar_duas_vezes_mesmos_bytes_e_totais` | Sem skip | `test_inventario_folha.py:333–354` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| FOL-14 | `test_FOL_14_correcao_reemite_e_preserva_historico_e_controles` | SEM-CAMPO · “normais de 450 para 480 no TXT. O emissor não tem evento de normais.”<br>“antes/depois estruturado no aviso ao DP. Pauta expõe texto livre, sem campos de valores por rubrica.” | `test_inventario_folha.py:356,376–377` · `vermelhos.txt:10` | **Vermelho** |
| FOL-15 | Ausente na C3 | — | `test_inventario_folha.py:356–420` · `parcial_interrompida.diff:242–246` | Não rodou | [nao verificado]
| CMP-01 | `test_CMP_01_feriado_fecha_competencia_e_sabado_abre_a_seguinte` | Sem skip | `test_inventario_competencia.py:143–160` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| CMP-02 | `test_CMP_02_feriado_municipal_trabalhado_sem_compensacao` | Sem skip | `test_inventario_competencia.py:162–183` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-03 | `test_CMP_03_folga_compensatoria_integral_tira_a_dobra` | Sem skip | `test_inventario_competencia.py:185–211` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-04 | `test_CMP_04_feriado_estadual_coincide_com_um_dsr` | Sem skip | `test_inventario_competencia.py:213–228` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-05 | `test_CMP_05_plantao_diurno_previsto_no_natal_sem_dobra` | Sem skip | `test_inventario_competencia.py:230–245` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| CMP-06 | `test_CMP_06_vigilante_entra_no_feriado_de_ano_novo` | `@unittest.skip` · “lei: A CCT dos vigilantes concede dobra ao plantão previsto e com qual base?” | `test_inventario_competencia.py:247–248` | Skip LEI |
| CMP-07 | `test_CMP_07_vigilante_entra_na_vespera_de_natal` | `@unittest.skip` · “lei: Havendo dobra na CCT, qual corte aplica a rubrica às horas civis do Natal diante da L-085?” | `test_inventario_competencia.py:257–258` | Skip LEI |
| CMP-08 | `test_CMP_08_vigilante_entra_na_vespera_de_ano_novo` | `@unittest.skip` · “lei: Havendo dobra na CCT, qual corte aplica a rubrica às horas civis do Ano-Novo diante da L-085?” | `test_inventario_competencia.py:265–266` | Skip LEI |
| CMP-09 | `test_CMP_09_horista_admitido_no_sabado_de_dezembro` | `@unittest.skip` · “lei: Qual fórmula e arredondamento apuram o primeiro DSR do horista admitido no sábado?” | `test_inventario_competencia.py:273–274` | Skip LEI |
| CMP-10 | `test_CMP_10_horista_admitido_no_dia_21_apos_feriado` | `@unittest.skip` · “lei: Qual fórmula e arredondamento apuram o DSR do horista admitido no primeiro dia da competência?” | `test_inventario_competencia.py:291–292` | Skip LEI |
| CMP-11 | `test_CMP_11_horista_admitido_no_dia_20_com_dois_repousos` | `@unittest.skip` · “lei: Qual base, divisor e arredondamento apuram os dois DSR quando a primeira semana cruza o corte?” | `test_inventario_competencia.py:312–313` | Skip LEI |
| CMP-12 | `test_CMP_12_desligado_no_dia_20_com_pendencia_entra_no_txt` | Sem skip | `test_inventario_competencia.py:335–359` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-13 | `test_CMP_13_desligado_no_dia_21_entra_em_dois_txt` | Sem skip | `test_inventario_competencia.py:361–380` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-14 | `test_CMP_14_desligado_no_meio_da_semana_nao_gera_dsr_posterior` | Sem skip | `test_inventario_competencia.py:382–406` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-15 | `test_CMP_15_ferias_de_30_dias_atravessam_o_dia_21` | `@unittest.skip` · “lei: Qual competência e unidade da rubrica de férias e do terço no TXT quando o gozo cruza o corte?” | `test_inventario_competencia.py:408–409` | Skip LEI |
| BAT-01–15 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L3/r.md:9–23` · `censo_item1b/r.md:14` | Não rodaram |
| CCT-01–12 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L5/r.md:15–26` · `censo_item1b/r.md:23` | Não rodaram |
| INT-01–05 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L5/r.md:34–38` · `censo_item1b/r.md:15` | Não rodaram |

## B. Conferência do catálogo

[`app/folha/catalogo_rubricas.py:13`](/home/ronald/codex_ws/39cac5b51f20d6bd161a3d71f47133f8b3f4c182/app/folha/catalogo_rubricas.py:13) importa linhas TSV para `RubricaCatalogo`. O arquivo inteiro contém **zero entradas literais de rubrica**. A existência de registros importados fica **[nao verificado]**. O código associa falta diurna ao **8792** no TXT, e um teste cadastra esse código como `Falta Diurna` na sua fixture. `app/folha/catalogo_rubricas.py:1–46` · `app/folha/export.py:233–236,749–753` · `app/folha/tests/test_pdf_export_conservacao.py:44–46`

| ID | O que o caso espera e onde | Rubrica e linha no código |
|---|---|---|
| CMP-09 | A C3 descreve o primeiro DSR do horista, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança no DSR de 06/12. `app/folha/tests/test_inventario_competencia.py:273–289` · `parcial_interrompida.diff:117–136,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-10 | A C3 descreve o primeiro DSR após admissão no dia 21, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança no repouso seguinte. `app/folha/tests/test_inventario_competencia.py:291–310` · `parcial_interrompida.diff:138–157,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-11 | A C3 descreve dois repousos após admissão no dia 20, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança nos dois repousos. `app/folha/tests/test_inventario_competencia.py:312–333` · `parcial_interrompida.diff:159–183,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-15 | A C3 menciona férias e terço como lançamentos candidatos, sem código fixado. O parcial C4 checa ausência de falta, desconto e cobrança nos dois recortes. `app/folha/tests/test_inventario_competencia.py:408–414,434–442` · `parcial_interrompida.diff:191–225,271–286` | O export documenta férias e terço no módulo próprio do Domínio e identifica **8792** como a falta a evitar. Códigos de férias e terço **[nao verificado]**. Sem entradas literais em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:207–214` |
| AUS-09 | O caso aparece no parcial C4, que checa ausência de falta, desconto e cobrança nos cinco dias de afastamento INSS. Código de rubrica esperado pelo caso **[nao verificado]**. `parcial_interrompida.diff:271–286,296–306` | A referência no export para falta diurna é **8792**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:233–236,749–753` |
| AUS-12 | O caso aparece no parcial C4, que checa ausência de falta, desconto e cobrança nos recortes de 12 e 18 dias de férias. Código de rubrica esperado pelo caso **[nao verificado]**. `parcial_interrompida.diff:271–286,322–337` | O export identifica **8792** como a falta a evitar durante férias. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:207–214` |

## FALTA PARA FECHAR O ITEM 1

- **Censo.** Recuperar as entregas L2/L4 e a saída nominal da C3 para confirmar os verdes de **AUS-07, FOL-03, FOL-13, CMP-01 e CMP-05**. `censo_item1b/r.md:56` · `s.log:9–16`
- **Sonda.** Obter a linha raspada do `Feriado` da A1 com nome, data, abrangência, UF, município e fonte. A data municipal da competência 12 segue **[nao verificado]**. `app/docs/RELATO.md:15054` · `app/core/models.py:5–22`
- **Leitura.** Obter a cláusula de feriado no 12×36 e a decisão sobre dobra e base de apuração para CMP-06/07/08 e ESC-14. Recuperar o texto e a decisão de Q1–Q7 da L2. `censo_item1b/r.md:58` · `app/docs/RELATO.md:149,15042,15167,15187`
- **Leitura.** Fechar as quatro perguntas de BAT-02/03/04/05/12 e as sete perguntas de regra da L5. Vincular INT-01–05 ao corte de 17/11 e reconciliar INT-03 com o S6. `L3/r.md:34–37` · `L5/r.md:42–49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110`
- **Censo.** Obter a especificação externa do Domínio para FOL-15. A presença de rubricas no catálogo efetivamente importado segue **[nao verificado]**. `parcial_interrompida.diff:242–246` · `app/folha/catalogo_rubricas.py:13–43`
- **Construtor.** Confirmar `ID → teste` de BAT, CCT e INT nas demais rodadas, implementar os casos faltantes com gabarito decidido e colher saída nominal com hash. Colher a mesma evidência para a C4 retomada, incluindo as seis checagens da tabela B. `L3/r.md:3,9–23` · `L5/r.md:3,15–38` · `app/docs/RELATO.md:15169–15175,15187`
- **Construtor.** Colher a saída nominal da C5 para CMP-02/03/04 e AUS-05 com o instrumento corrigido, e para CMP-12/13 com H12. Registrar o veredito posterior da asserção de DSR de CMP-14. `app/docs/RELATO.md:15171,15176` · `app/folha/export.py:54–60` · `app/docs/BACKLOG.md:2264`

## 02/12 19:14 · sessao 3e374c886cda · PISTA3-NA-ESTEIRA · construtor · origem=Code

A cura dos cinco itens está na worktree em `bin/suite.sh` e `bin/tests/test_suite_pista_c16.sh`. O HEAD segue em `f36297260f971e546f46281425695ea6a62a8353` pelo veto a `git commit` do brief. O selo de host e o modo `--red-base` retornaram `0`. Em cada RED, a asserção do cenário retornou `1` pelo motivo esperado. `bin/suite.sh:390–419,483–512,548–670`, `bin/tests/test_suite_pista_c16.sh:195–281`

| Item | Sítio | RED na c15 | Mutante acusado | rc do selo |
|---|---|---|---|---|
| 1 | `bin/suite.sh:548,602–618` | `pre-opus` aceito com `espera` rc `71`, com e sem cabeçalho, chamava a trava. A cura devolve `71` sem chamar a trava. `bin/tests/test_suite_pista_c16.sh:154–157,212–214` | `repete_recusa` reinsere a ida à VM após o aceite. `bin/tests/test_suite_pista_c16.sh:247–256` | `0` |
| 2 | `bin/suite.sh:483–504` | Cabeçalho, `inicio=` ou `fim=` repetido interrompia a estimativa antes da próxima amostra. Com outra amostra válida, o pouso certifica e chama a trava zero vezes. `bin/tests/test_suite_pista_c16.sh:158–169,215–218` | `infra_historico` e `infra_data` restauram o rc `71` prematuro. `usa_cabecalho_ambiguo` e `usa_data_repetida` deixam a amostra ambígua contaminar a estimativa. `bin/tests/test_suite_pista_c16.sh:257–270` | `0` |
| 3 | `bin/suite.sh:508–512` | `1800,5 s` chegava a `pede`. O cenário também confere que `1800 s` exatos passam. `bin/tests/test_suite_pista_c16.sh:170–179,219` | `trunca_espera` volta a dividir por dois antes de comparar. `bin/tests/test_suite_pista_c16.sh:271–272` | `0` |
| 4 | `bin/suite.sh:595–610` | Cabeçalho seguido de dois `255` vazios chegava ao juiz, inclusive na variante com `oom=0` no cabeçalho. A cura dá `71` na terceira tentativa, com zero chamadas a `log`, juiz e trava. `bin/tests/test_suite_pista_c16.sh:180–184,220–222` | `entrega_cabecalho` substitui a exigência de `imagem=` pela presença de qualquer bloco. `bin/tests/test_suite_pista_c16.sh:273–277` | `0` |
| 5 | `bin/suite.sh:390–419,635–645`, `bin/pista_certifica.sh:60–72,106–112` | `oom=` contraditório ou ausente na releitura barrava a prova antes do juiz. O selo compara os bytes entregues, confere a recusa do juiz e uma única ida à trava. `bin/tests/test_suite_pista_c16.sh:51–62,185–191,223–225` | `veto_oom` devolve `oom=` aos campos julgados pelo coletor no pouso. `bin/tests/test_suite_pista_c16.sh:278–281` | `0` |

No item 2, se o recibo descartado era a única amostra, vale a regra já selada de **fila sem medida**. A trava entra antes do aceite, com zero `pede`. `bin/suite.sh:483–504`, `bin/tests/test_suite_pouso_na_pista.sh:660–676`, `bin/tests/test_suite_pista_c16.sh:158–163`

### FILA

- As âncoras de `veredito_de_outro_job`, `id_do_recibo_frouxo` e `sha_do_recibo_frouxo` já estão ausentes na c15. A execução integral do selo de rota está [nao verificado]. A preparação original dele cria commits Git. `bin/tests/test_suite_rota_pista.sh:145–151,407–414,427,442–443`, `bin/suite.sh:599`
- O selo estático retornou `0`. A proposta abaixo passou em `patch --dry-run` e o selo de pouso proposto retornou `0` numa cópia, com as pausas retiradas e o juiz redirecionado para a fixture. Certificação pelo Code, verificação pelo opus e pista real estão [nao verificado]. `bin/tests/test_suite_sh.sh:139–140`, `bin/tests/test_suite_pouso_na_pista.sh:45–61,981–1003,1176`, `CLAUDE.md:387–392`

### Patch para o opus

Os dois selos referenciam o certificador da lista fechada. O diff fica na resposta para aplicação pelo opus. `CLAUDE.md:389–393`, `bin/tests/test_suite_rota_pista.sh:35`, `bin/tests/test_suite_pouso_na_pista.sh:45–47`

```diff
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -8,5 +8,5 @@
 # antes do aceite, recusa do certificador e vermelho remoto ficam no selo test_suite_pouso_na_pista.sh); o RECORTE de pouso, [nao verificado]
-# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel) e na
-# recusa sem execucao (71) a porta cai na VM pela trava com `ROTA VM: <motivo>`; DEPOIS do aceite nunca cai: o veredito
-# e o do job, e a falha de transporte e `ERRO-INFRA PISTA` (rc 71).
+# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel)
+# a porta cai na VM pela trava com `ROTA VM: <motivo>`; depois do aceite, para recorte e pre-opus, vale o veredito do
+# job e falha de transporte sai `ERRO-INFRA PISTA` (rc 71).
 #
@@ -326,6 +326,6 @@
   /bin/grep -q '^ROTA ESTIMATIVA: ' "$a/out" || { echo "  fila cheia: o calculo da estimativa nao foi ao log"; ok=1; }
-  _caso_vm "$a" recusa 'recusa' 1 --dir "$c" --only appA || ok=1
+  _caso_infra "$a" recusa 'recibo incompleto' || ok=1
   _caso_vermelho "$a" || ok=1
   _caso_cai "$a" || ok=1
-  _caso_infra "$a" recusa255 || ok=1
+  _caso_infra_recusa255 "$a" || ok=1
   _caso_infra_parcial "$a" || ok=1
@@ -338,3 +338,3 @@
   _caso_infra_ran0 "$a" || ok=1
-  _caso_vm_recusa_nua "$a" || ok=1
+  _caso_infra "$a" recusa_nua 'espera sem o recibo' || ok=1
   _caso_infra_recusa_nua_ran "$a" || ok=1
@@ -359,3 +359,3 @@
   _caso_rc "$a" curto_verm 1 || ok=1
-  _caso_rc "$a" recusa_img 71 || ok=1
+  _caso_rc_recusa_img "$a" || ok=1
   _caso_pouso "$a" || ok=1
@@ -367,3 +367,3 @@
 
-_caso_infra_recusa255() { _caso_infra "$1" recusa255; }
+_caso_infra_recusa255() { _caso_infra "$1" recusa255 'status do ssh'; }
 _caso_infra_parcial() { local ok=0; _caso_infra "$1" parcial 'recibo incompleto' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
@@ -378,4 +378,2 @@
 _caso_infra_ran0() { _caso_infra "$1" ran0 'rc 0 sem prova no log'; }
-# 71 SEM cabecalho depois do aceite: so e recusa (VM) se nada rodou; com Ran ou com o recibo de outro job e ERRO-INFRA [nao verificado]
-_caso_vm_recusa_nua() { _caso_vm "$1" recusa_nua 'sem recibo nem Ran' 1 --dir "$1_copia" --only appA; }
 _caso_infra_recusa_nua_ran() { _caso_infra "$1" recusa_nua_ran 'espera sem o recibo'; }
@@ -424,3 +422,3 @@
 _mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
-  "_caso_infra_recusa255" 'caiu na VM depois do aceite'
+  _caso_infra_recusa255 "o ERRO-INFRA nao nomeia 'status do ssh'"
 # (o recibo parcial sem imagem= cai em DUAS guardas, completo e oom=0: o mutante oom_ignorado prova a segunda)
@@ -429,4 +427,2 @@
 _mutante ran_so_do_recibo '{ [ -z "$ran_r" ] || [ "$ran_r" = "$ran_l" ]; }' '[ "$ran_r" = "$ran_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
-_mutante recusa_com_imagem '[ "$jrc" = 71 ] && [ -z "$completo" ] && [ -z "$ran_r" ]' '[ "$jrc" = 71 ] && [ -z "$ran_r" ]' \
-  _caso_rc_recusa_img 'caiu na VM depois do aceite'
 _mutante foto_leva_o_index_inteiro '&& GIT_INDEX_FILE="$idx/foto" git -C "$DIR" write-tree)' '&& GIT_INDEX_FILE="$idx/index" git -C "$DIR" write-tree)' \
@@ -437,12 +433,6 @@
 _mutante rc0_com_ran0_no_log ' && [[ "$ran_l" =~ ^Ran\ [1-9] ]]' '' _caso_infra_ran0 'rc 0 (esperado 71)'
-_mutante recusa_nua_vira_infra '&& { _rota_vm "recusa sem execucao (job=$id: espera rc 71 sem recibo nem Ran)"; return; }' '&& :' \
-  _caso_vm_recusa_nua 'esperado 1 ida a trava, veio 0'
-_mutante recusa_nua_com_ran '[ -z "$ran_r$ver_r" ] && ' '' _caso_infra_recusa_nua_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_de_outro_id " && ! /bin/grep -q '^id=' <<< \"\$esp\"" '' _caso_infra_recusa_outro_id 'caiu na VM depois do aceite'
 _mutante id_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' _caso_infra_outro_id 'rc 0 (esperado 71)'
 _mutante sha_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=$id sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
-_mutante recusa_nua_com_imagem '[ -z "$ran_r$ver_r" ] && [ -z "$completo" ] && ' '[ -z "$ran_r$ver_r" ] && ' _caso_infra_recusa_nua_img 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_ran '[ -z "$ran_r" ] && [ -z "$ver_r" ] && { _rota_vm' '[ -z "$ver_r" ] && { _rota_vm' _caso_infra_recusa_cab_ran 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_veredito '[ -z "$ver_r" ] && { _rota_vm' '{ _rota_vm' _caso_infra_recusa_cab_ver 'caiu na VM depois do aceite'
-_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra' 'true || { _rota_infra' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra "job=$id recibo incompleto' \
+  'true || { _rota_infra "job=$id recibo incompleto' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
 _mutante veredito_so_do_recibo '{ [ -z "$ver_r" ] || [ "$ver_r" = "$ver_l" ]; }' '[ "$ver_r" = "$ver_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
@@ -455,4 +445,2 @@
 _mutante espera_71_sem_break '[ "$erc" = 71 ] && break' ':' _caso_infra_recusa_cab_ran 'espera chamado 3 vez(es) (esperado 1)'
-_mutante recusa_nua_ignora_ran '[ -z "$ran_r$ver_r" ]' '[ -z "$ver_r" ]' _caso_infra_recusa_nua_so_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_ignora_veredito '[ -z "$ran_r$ver_r" ]' '[ -z "$ran_r" ]' _caso_infra_recusa_nua_so_ver 'caiu na VM depois do aceite'
 _mutante rc0_com_qualquer_veredito '[[ "$ver_l" == OK* ]]' '[ -n "$ver_l" ]' _caso_infra_rc0_failed 'rc 0 (esperado 71)'
--- a/bin/tests/test_suite_pouso_na_pista.sh
+++ b/bin/tests/test_suite_pouso_na_pista.sh
@@ -183,3 +183,5 @@
           1:*) ;;
-          2:recibo_mais_novo) ;;
+          2:recibo_mais_novo)
+            printf 'id=%s sha=%s rc=0 oom=0 leitura=2\nimagem=sha256:remota\n' "$2" "$sha" | tee "$SELO_DIR/espera.job"
+            exit 0 ;;
           2:255_com_saida_contraditoria)
@@ -417,4 +419,4 @@
   pouso recibo_mais_novo 7 [nao verificado]
-  igual 3 "$(conta "^pista3 espera $JOB$")" 'coleta com dois recibos perdeu o limite de tres esperas' \
-    && igual 1 "$(conta "^juiz $SELO_HEAD$")" 'recibo mais novo nao chegou ao certificador uma vez' \
+  igual 1 "$(conta "^juiz $SELO_HEAD$")" 'recibo mais novo nao chegou ao certificador uma vez' \
+    && igual 2 "$(conta "^pista3 espera $JOB$")" 'coleta ignorou o recibo completo da segunda espera' \
     && contem out "RECIBO PISTA: id=$JOB sha=$SELO_HEAD rc=0 oom=0 leitura=2" 'segundo recibo nao substituiu o primeiro' \
@@ -543,3 +545,3 @@
 
-caso_oom_contraditorio() {
+caso_oom_contraditorio_historico() {
   releitura_infra oom_contraditorio oom 'primeiro oom contraditorio chegou ao juiz e a VM'
@@ -547,2 +549,23 @@
 
+caso_oom_contraditorio() {
+  pouso oom_contraditorio 7 [nao verificado]
+  igual 7 "$RC" 'OOM contraditorio perdeu o rc da repeticao' \
+    && contem out 'oom= no recibo: 2)' 'juiz nao contou as duas chaves oom=' \
+    && contem out 'certifica_rc=1' 'recusa nao veio do juiz' \
+    && igual 1 "$(conta '^juiz ')" 'juiz nao recebeu o recibo bruto uma vez' \
+    && igual 1 "$(conta '^trava$')" 'recusa do juiz nao repetiu uma vez pela trava'
+}
+
+coleta_incompleta() {
+  local modo="$1" origem="$2"
+  pouso "$modo" 7 [nao verificado]
+  igual 3 "$(conta "^pista3 espera $JOB$")" 'coleta incompleta perdeu o limite' \
+    && contem out "ROTA PISTA: coleta job=$JOB espera_rc=255 recibo_rc=$origem" 'coleta perdeu a origem do recibo' \
+    && igual 71 "$RC" 'bloco sem imagem saiu da coleta' \
+    && igual 0 "$(conta '^(pista3 log |juiz |trava$|vm )')" 'bloco sem imagem avancou alem da espera'
+}
+caso_queda_incompleta() { coleta_incompleta recibo_antes_da_queda 0; }
+caso_255_identico_incompleto() { coleta_incompleta releitura_identica 255; }
+caso_dois_255_identicos_incompletos() { coleta_incompleta releitura_identica_2x 255; }
+
 caso_parcial_255() {
@@ -856,4 +879,5 @@
 brancos=(CR VT FF)
-casos=(caso_rota caso_recibo_parcial caso_imagem_com_tab caso_recibo_antes_da_queda caso_recibo_sem_sucesso caso_recibo_mais_novo
-       c_255_com_saida_contraditoria caso_perde_oom caso_releitura_rc71 caso_releitura_sha caso_releitura_identica caso_releitura_identica_2x caso_releitura_retorna
+casos=(caso_rota caso_recibo_parcial caso_imagem_com_tab caso_queda_incompleta caso_recibo_sem_sucesso caso_recibo_mais_novo
+       c_255_com_saida_contraditoria caso_releitura_rc71 caso_releitura_sha
+       caso_255_identico_incompleto caso_dois_255_identicos_incompletos caso_releitura_retorna
        caso_releitura_duplicada caso_releitura_cr caso_releitura_vt caso_releitura_ff
@@ -861,3 +885,3 @@
        caso_legado_cabecalho caso_legado_oom caso_legado_imagem_de_outro caso_legado_rc_contraditorio
-       caso_estimativa_brancos caso_estimativa_duplicada caso_estimativa_inicio_repetido caso_estimativa_fim_repetido
+       caso_estimativa_brancos
        caso_certificacao caso_fora caso_vermelho caso_raiz_limpa caso_sha_log caso_sha_vm caso_infra caso_limites
@@ -894,3 +918,3 @@
   done
-  reprova base_c13_oom caso_oom_contraditorio 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
+  reprova base_c13_oom caso_oom_contraditorio_historico 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
   reprova base_c13_legado_cabecalho caso_legado_cabecalho 'legado_cabecalho: brancos esconderam o vermelho da pista (esperado 7, veio 71)' || falhou=1
@@ -1015,6 +1039,6 @@
   '        recibo_efetivo=' \
-  caso_recibo_antes_da_queda 'queda nas releituras apagou o primeiro recibo (esperado 0, veio 71)' || falhou=1
+  caso_queda_incompleta 'coleta perdeu a origem do recibo' || falhou=1
 mutante guarda_recibo_sem_sucesso 'if [ "$erc" = 255 ] && [ "$recibo_efetivo" = 0 ]' \
   'if [ "$erc" = 255 ] && [ -n "$recibo_efetivo" ]' \
-  caso_recibo_sem_sucesso 'coleta recuperou recibo de espera sem rc 0 (esperado 71, veio 7)' || falhou=1
+  caso_recibo_sem_sucesso 'coleta sem sucesso perdeu a falha de transporte' || falhou=1
 publicacao='if [ "$ultimo_erc" != 255 ] || [ -s "$_RP_PROVAS/espera.leitura" ] || [ "$erc" != 0 ]; then'
@@ -1022,3 +1046,3 @@
   'if [ "$recibo_rc" != 0 ]; then' \
-  caso_recibo_mais_novo 'segundo recibo nao substituiu o primeiro' || falhou=1
+  caso_recibo_mais_novo 'recibo mais novo nao chegou ao certificador uma vez' || falhou=1
 saida_contraditoria='if { [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera" ]; } || [ "$faixa" = d ]; then'
@@ -1026,3 +1050,3 @@
   'if [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
-  c_255_com_saida_contraditoria '255 com saida contraditoria certificou recibo antigo (esperado 71, veio 0)' || falhou=1
+  c_255_com_saida_contraditoria 'infra perdeu a contradicao ou confundiu os status' || falhou=1
 preserva_guardado=$(cat <<'SH'
@@ -1037,7 +1061,5 @@
 # Preservar o guardado quando o bloco novo perde oom=.
-mutante preserva_guardado_ao_perder_oom '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' "$preserva_guardado" \
-  caso_perde_oom 'perda de oom= certificou recibo antigo (esperado 71, veio 0)' || falhou=1
 mutante preserva_guardado_ao_perder_oom/rc71 '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' "$preserva_guardado" \
-  caso_releitura_rc71 'releitura com rc=71 certificou recibo antigo (esperado 71, veio 0)' || falhou=1
-mutante ignora_sha_da_releitura 'for campo in rc sha oom; do' 'for campo in rc oom; do' \
+  caso_releitura_rc71 'infra sem o campo contraditorio' || falhou=1
+mutante ignora_sha_da_releitura 'local -a tokens=() campos=(rc sha)' 'local -a tokens=() campos=(rc)' \
   caso_releitura_sha 'releitura com SHA diferente chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
@@ -1057,3 +1079,3 @@
 mutante aceita_primeiro_campo_contraditorio 'if [[ -n "${atual[$campo]:-}" && "${atual[$campo]}" != "$token "* ]]; then' 'if false; then' \
-  caso_oom_contraditorio 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
+  caso_legado_rc_contraditorio 'legado tomou o primeiro rc= contraditorio (esperado 71, veio 0)' || falhou=1
 mutante 255_aceita_bytes_novos 'cmp -s "$_RP_PROVAS/espera" "$_RP_PROVAS/espera.job"' 'true' \
@@ -1066,10 +1088,5 @@
   caso_estimativa_brancos 'brancos esconderam a duracao do recibo da estimativa (esperado 0, veio 7)' || falhou=1
-mutante estimativa_awk_campo_1 'if (cabecalho == pedido)' 'if ($1 == pedido)' \
-  caso_estimativa_duplicada 'estimativa aceitou recibo com cabecalho duplicado (esperado 71, veio 0)' || falhou=1
-for campo in inicio fim; do
-  mutante "estimativa_aceita_campo_repetido/$campo" 'if [[ " $l " == *" $campo="*" $campo="* ]]; then' 'if false; then' \
-    "caso_estimativa_${campo}_repetido" "estimativa tomou o ultimo $campo= (esperado 71, veio 0)" || falhou=1
-done
+# Historico ambiguo, corte da fila e OOM do pouso: test_suite_pista_c16.sh. [nao verificado]
 mutante rejeita_releitura_identica 'cmp -s "$_RP_PROVAS/espera" "$_RP_PROVAS/espera.job"' 'false' \
-  caso_releitura_identica 'releitura identica com SSH 255 foi tratada como contradicao (esperado 0, veio 71)' || falhou=1
+  caso_255_identico_incompleto 'coleta incompleta perdeu o limite (esperado 3, veio 2)' || falhou=1
 # recibo_rc x recibo_efetivo (verificador ver8 item 3, laudo c10): a linha `coleta` diz o status do SSH que trouxe os
@@ -1077,17 +1094,17 @@
 mutante grava_erc_normalizado 'recibo_rc=$ultimo_erc' 'recibo_rc=$erc' \
-  caso_releitura_identica 'recibo_rc nao e o status do SSH que trouxe os bytes publicados' || falhou=1 [nao verificado]
+  caso_255_identico_incompleto 'coleta perdeu a origem do recibo' || falhou=1
 mutante origem_sobrescrita_a_cada_leitura '      esp=$(<"$_RP_PROVAS/espera.job")' \
   $'      recibo_rc=$ultimo_erc\n      esp=$(<"$_RP_PROVAS/espera.job")' \
-  caso_recibo_antes_da_queda 'recuperacao confundiu os status da ultima espera e do recibo' || falhou=1
+  caso_queda_incompleta 'coleta perdeu a origem do recibo' || falhou=1
 mutante reaproveita_pelo_rc_do_ssh 'if [ "$erc" = 255 ] && [ "$recibo_efetivo" = 0 ]' \
   'if [ "$erc" = 255 ] && [ "$recibo_rc" = 0 ]' \
-  caso_releitura_identica 'releitura identica parou por outro motivo' || falhou=1
+  caso_255_identico_incompleto 'coleta perdeu a origem do recibo' || falhou=1
 mutante compara_pelo_rc_do_ssh '[ "$recibo_efetivo" = 0 ] && cmp -s' '[ "$recibo_rc" = 0 ] && cmp -s' \
-  caso_releitura_identica_2x 'releitura identica 2x reaproveitou pelo status do SSH, nao pelo efetivo' || falhou=1
+  caso_dois_255_identicos_incompletos 'coleta perdeu a origem do recibo' || falhou=1
 mutante ignora_leitura_ssh_nao_zero '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
   '      if [ "$erc" = 0 ] && [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
-  caso_releitura_retorna 'terceira leitura apagou a contradicao da segunda (esperado 71, veio 0)' || falhou=1
+  caso_releitura_retorna 'infra sem o campo contraditorio' || falhou=1
 mutante ignora_blocos_duplicados "$saida_contraditoria" \
   'if [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera" ]; then' \
-  caso_releitura_duplicada 'releitura com blocos conflitantes do job foi descartada (esperado 71, veio 0)' || falhou=1
+  caso_releitura_duplicada 'infra sem contradicao na leitura duplicada' || falhou=1
 mutante sem_juiz 'bash "$RAIZ/bin/'"$juiz"'" "$sha" "$_RP_PROVAS/log" "$_RP_PROVAS/espera.job"; cert_rc=$?' 'cert_rc=0' \
@@ -1105,4 +1122,2 @@
   caso_sha_vm 'repetiu com HEAD alterado' || falhou=1
-mutante fallback_depois_da_recusa '&& [ "$_RP_POUSO" = 0 ] && { _rota_vm' '&& { _rota_vm' \
-  caso_infra 'recusa apos aceite virou fallback de pouso' || falhou=1 [nao verificado]
 mutante inclui_recorte 'in 0:pouso*) _rota_vm' 'in 0:pousoXX*) _rota_vm' \ [nao verificado]
```

## 02/12 19:08 · sessao 37cf0dcb5190 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## Item 1 — Inventário pela regra

A C3 rodou quatro módulos na VM sobre `39cac5b51`. O resultado foi `Ran 50`, `rc=1`, 17 falhas em **10 IDs** e 46 skips. O registro da publicação discrimina **7 `skip LEI` e 39 `skip SEM-CAMPO`**. As cinco marcas `.` do log compacto e os skips `SEM-CAMPO` ficam **[nao verificado] por ID**. Os sete `skip LEI` têm identificação pelos decoradores da base da C3, visíveis no lado removido do diff da C4. `s.log:9–16,397–399` · `s.rc:1` · `vermelhos.txt:1–10` · `app/docs/RELATO.md:15074,15082,15167,15170` · `parcial_interrompida.diff:74,89,103,117,138,159,191`

### Tabela refeita

Os três anexos chamados `r.md` aparecem abaixo como `censo_item1/r.md`, `L3/r.md` e `L5/r.md`. As linhas são contadas a partir do conteúdo de cada anexo.

| Requisito | Caso escrito e veredito por ID | Lacuna |
|---|---|---|
| **Escala** | 15 casos escritos. **Vermelho C3:** ESC-12, com 0 de 240 min. **Não rodado na C3:** ESC-08, ESC-09 e ESC-14, cujos métodos entram no parcial da C4. **Verde C2:** ESC-11. `censo_item1/r.md:9` · `vermelhos.txt:9` · `s.log:18–36` · `parcial_interrompida.diff:371–412,421–444` · `app/docs/RELATO.md:15063` | C3 para ESC-01–07, ESC-10, ESC-11, ESC-13 e ESC-15 **[nao verificado]**. `s.log:9–16` |
| **Ausência/férias** | 12 casos escritos. **Vermelho C3:** AUS-03 e AUS-05. **Não rodado na C3:** AUS-09, AUS-11 e AUS-12, cujos métodos entram no parcial. A T2 classificou a asserção de AUS-05 como problema de instrumento. `censo_item1/r.md:10` · `vermelhos.txt:1–2` · `parcial_interrompida.diff:296–306,316–337` · `app/docs/RELATO.md:15171` | C3 para AUS-01, AUS-02, AUS-04, AUS-06–08 e AUS-10 **[nao verificado]**. `s.log:9–16` |
| **Folha/export** | 15 casos escritos. **Vermelho C3:** FOL-14, nas verificações de reemissão, vigência e aviso ao DP. **Não rodado na C3:** FOL-15, cujo método entra no parcial com skip externo. **Verde C2:** FOL-03 e FOL-13. `censo_item1/r.md:11` · `vermelhos.txt:10` · `s.log:337–394` · `parcial_interrompida.diff:242–246` · `app/docs/RELATO.md:15063` | C3 para FOL-01–13 e especificação do leiaute Domínio de FOL-15 **[nao verificado]**. `s.log:9–16` · `parcial_interrompida.diff:242–246` |
| **Batida/espúria — L3** | **15 escritos**, BAT-01–15. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para BAT-01–15: **não rodado**. `L3/r.md:3,9–23` · `app/docs/RELATO.md:15073–15074,15082` | Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. A rodada histórica do cartão pertence à CADEIA-20. `L3/r.md:3` · `app/docs/RELATO.md:2483` |
| **Intermitente — L5** | **5 escritos**, INT-01–05. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para INT-01–05: **não rodado**. O S6 tem execução histórica própria, `Ran 31 OK`, e asserção de 720 min trabalhados, zero HE100 e zero HE100-feriado. `L5/r.md:3,34–38` · `app/docs/RELATO.md:15073–15074,15082,3087` · `app/ponto/tests/test_s6_intermitente_feriado.py:115–137` | Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. INT-03 escreve 240 min em dobro para a chamada avulsa em feriado. Falta registrar como esse gabarito se aplica ao corte de 17/11 e ao complemento de 18/11. `L5/r.md:3,36,49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110` |
| **Feriado da comp. 12** | **Vermelho C3:** CMP-02, municipal trabalhado, CMP-03, compensação integral, e CMP-04, estadual coincidente com DSR. Os três falharam na presença do feriado no conjunto da fixture. A T2 registrou município ausente no posto. `vermelhos.txt:3–5` · `s.log:98–167` · `app/docs/RELATO.md:15171` | Data do cadastro municipal e rodada com fixture corrigida **[nao verificado]**. 10/12 é a data usada no teste. Veredito nominal de CMP-01 e CMP-05 **[nao verificado]**. `s.log:9–16,98–143` · `app/docs/RELATO.md:15054,15060,15176` |
| **Admissão na borda 20/21** | **Skip LEI C3:** CMP-09, admissão no sábado e primeiro DSR, CMP-10, admissão no dia 21 após feriado, e CMP-11, admissão no dia 20 com dois repousos. `parcial_interrompida.diff:117–125,138–146,159–169` · `app/docs/RELATO.md:15167,15170` | A C4 escreveu a checagem de falta e cobrança para os três. Conferência do catálogo e execução **[nao verificado]**. `parcial_interrompida.diff:136,157,183` · `app/docs/RELATO.md:15169–15175` |
| **Desligamento na borda 20/21** | **Vermelho C3:** CMP-12, desligamento no dia 20, CMP-13, no dia 21, e CMP-14, DSR posterior ao desligamento. Em CMP-14, a asserção de DSR recebeu 1 semana e esperava 0. H12 manda as verbas para a rescisão quando a demissão ocorre até o fim da janela. `vermelhos.txt:6–8` · `s.log:170–334` · `app/folha/export.py:54–60` | Rodada da C5 com CMP-12/13 revistos e veredito posterior de CMP-14 **[nao verificado]**. `app/docs/RELATO.md:15171,15176` · `app/docs/BACKLOG.md:2264` |
| **Férias na borda 20/21** | **Skip LEI C3:** CMP-15, férias de 30 dias cruzando o dia 21. O parcial troca a checagem pela ausência de falta e cobrança nos dois recortes. `parcial_interrompida.diff:191–225` · `app/docs/RELATO.md:15167,15169–15170` | Conferência do catálogo e execução da nova checagem **[nao verificado]**. O código registra férias e terço no módulo próprio do Domínio. `app/folha/export.py:207–214` · `app/docs/RELATO.md:15169–15175` |

### CCT vigilantes — L5

**12 escritos**, CCT-01–12, cobrindo os dez parâmetros pedidos e dois casos adicionais das cláusulas 10 e 38-d. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para CCT-01–12: **não rodado**. Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. A L5 inteira soma **17 escritos**, com os cinco INT. `L5/r.md:3,15–26,34–38` · `app/docs/PROMPTS.md:3156` · `app/docs/RELATO.md:15073–15074,15082`

| ID | Parâmetro ou cláusula escrita |
|---|---|
| CCT-01, CCT-02, CCT-03, CCT-04 | `regua_excedente`, `prorrogacao_noturna_pos5h`, `hora_reduzida_afastada_12x36`, `adicional_noturno_pct`, respectivamente. `L5/r.md:15–18` |
| CCT-05, CCT-06, CCT-07 | `tolerancia_marcacao_min`, `tolerancia_dia_min`, `intrajornada_minima_min`, respectivamente. `L5/r.md:19–21` |
| CCT-08, CCT-09, CCT-10 | `compensacao_autorizada`, `compensacao_janela`, `teto_prorrogacao_dia_min`, respectivamente. `L5/r.md:22–24` |
| CCT-11, CCT-12 | Cl. 10 com janela 22h–05h fixada no caso e cl. 38-d com hora de 60 min, respectivamente. `L5/r.md:25–26` |
| `feriado_12x36_em_dobra` | Campo adicional da cópia. **Skip LEI C3** para CMP-06, CMP-07 e CMP-08. **Não rodado na C3** para ESC-14. Os quatro estão registrados como suspensos pela cláusula de feriado. `L5/r.md:15–26` · `app/core/regua_cct.py:473–478` · `parcial_interrompida.diff:74,89,103,421–444` · `app/docs/RELATO.md:149,15187` |

### C4 — conteúdo do parcial

O parcial contém **12 IDs com asserção nova ou substituída**, um caminho `SEM-CAMPO` e um skip externo declarado. **Execução das alterações [nao verificado] para todos os IDs.** O `rc 143` registra a interrupção e não traz veredito de suíte. `parcial_interrompida.diff:38–66,74–225,242–246,271–286,296–337,371–444` · `app/docs/RELATO.md:15174–15175`

| ID | Asserção nova no parcial |
|---|---|
| CMP-06 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e acrescenta controle 6×1 com 240 min de dobra quando o turno começa no feriado. `parcial_interrompida.diff:38–66,74–87` |
| CMP-07 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e controle 6×1 com zero de dobra na madrugada de Natal atribuída a 24/12. `parcial_interrompida.diff:38–66,89–101` |
| CMP-08 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e controle 6×1 com zero de dobra na madrugada de Ano-Novo atribuída a 31/12. `parcial_interrompida.diff:38–66,103–115` |
| CMP-09 | **Sim.** Troca as checagens de janela e vínculo por ausência de falta, desconto e cobrança no DSR de 06/12. `parcial_interrompida.diff:117–136,271–286` |
| CMP-10 | **Sim.** Aplica a mesma checagem ao DSR após admissão no dia 21. `parcial_interrompida.diff:138–157,271–286` |
| CMP-11 | **Sim.** Aplica a checagem aos dois repousos após admissão no dia 20. `parcial_interrompida.diff:159–183,271–286` |
| CMP-15 | **Sim.** Aplica a checagem aos dias de férias em cada lado do corte. `parcial_interrompida.diff:191–225,271–286` |
| ESC-08 | **Sim.** Cobra 240 min na parcela exclusiva de folga trabalhada, com zero de normais, HE50 e HE100. `parcial_interrompida.diff:371–391` |
| ESC-09 | **Sim.** Confere 600 min entre jornadas e 60 min de HE50 no dia seguinte e no fechamento. `parcial_interrompida.diff:393–412` |
| ESC-14 | **Sim.** Registra TXT histórico e confere 660 min previstos e trabalhados, com zero de extras e folga trabalhada. `parcial_interrompida.diff:421–444` |
| AUS-09 | **Sim.** Checa ausência de falta, desconto e cobrança nos cinco dias de afastamento INSS. `parcial_interrompida.diff:271–286,296–306` |
| AUS-11 | **Não.** O corpo chama `sem_campo('remunerada', ...)`. O modelo da cópia declara `efeito` com `abona`, `desconta` ou `suprime`. `parcial_interrompida.diff:316–320` · `app/ponto/models.py:574–585` |
| AUS-12 | **Sim.** Checa ausência de falta, desconto e cobrança nos recortes de 12 e 18 dias de férias. `parcial_interrompida.diff:271–286,322–337` |
| FOL-15 | **Não.** Método com docstring e skip `externo`, à espera dos códigos, unidades, arredondamento, sinal e zeros do leiaute Domínio. `parcial_interrompida.diff:242–246` |

### FALTA PARA FECHAR O ITEM 1

- **Censo · sem dependência de lei** — Recuperar a lista de skips por ID e sítio de `39cac5b51`, a entrega L2/L4 e a saída nominal da C3 para fechar os verdes e `SEM-CAMPO` ainda sem identificação. `app/docs/RELATO.md:15042,15060,15082,15167` · `s.log:9–16`
- **Sonda · sem dependência de lei** — Colher a linha raspada de `Feriado` da A1, com nome, data, abrangência, UF, município e fonte, para fechar a data municipal da comp. 12. `app/docs/RELATO.md:15054` · `app/core/models.py:5–22`
- **Leitura · depende de lei** — Obter a cláusula aplicável de feriado no 12×36 e a decisão sobre dobra e base de apuração para CMP-06/07/08 e ESC-14. Recuperar o texto e a decisão de **Q1–Q7 da L2**, registrados como perguntas sem caso. Texto e resolução individual de Q1–Q7 **[nao verificado]**. `app/docs/RELATO.md:149,15042,15167,15187`
- **Leitura · depende de lei nos IDs com pergunta aberta** — Fechar as quatro perguntas de BAT-02/03/04/05/12 e as sete perguntas de regra da L5. Vincular INT-01–05 ao corte de 17/11 e reconciliar o gabarito de INT-03 com o S6. `L3/r.md:34–37` · `L5/r.md:42–49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110`
- **Censo · sem dependência de lei** — Registrar a conferência do catálogo para CMP-09/10/11/15 e AUS-09/12 e obter a especificação externa do Domínio para FOL-15. `app/docs/RELATO.md:15169–15170` · `app/folha/catalogo_rubricas.py:1–5` · `parcial_interrompida.diff:242–246`
- **Construtor · depende de lei nos quatro suspensos da C4 e nos gabaritos abertos de L3/L5** — Confirmar a correspondência `ID → teste` de BAT, CCT e INT, implementar os casos faltantes com gabarito decidido e colher saída nominal com hash. Para a C4, colher a mesma evidência sobre o parcial retomado, após a conferência do catálogo nos seis casos fora do TXT. `L3/r.md:3,9–23` · `L5/r.md:3,15–38` · `app/docs/RELATO.md:15169–15175,15187`
- **Construtor · sem nova dependência de lei na C5** — Colher resultado nominal de CMP-02/03/04 e AUS-05 com o instrumento corrigido e de CMP-12/13 com H12. Registrar o veredito posterior de CMP-14 para a asserção de DSR após desligamento. `app/docs/RELATO.md:15171,15176` · `app/folha/export.py:54–60` · `app/docs/BACKLOG.md:2264`

## 02/12 19:08 · sessao 65251c400603 · E4C-F5-82-FALTA · verificador · origem=Code

BLOQUEIA 3

1. **Disputa aberta.** Cabeçalho e corpo compartilham a eleição por `-aberta_em, -pk`. A guarda usa o mesmo seletor em consulta própria. O selo exige duas eleições, uma no cartão e outra na guarda. A API v2 também consulta o seletor por conta própria, com recorte por colaborador. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:333`, `app/chamados/services/fio.py:360`, `app/chamados/juizes.py:2591`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:350`, `app/api/views.py:1017`.

2. **RED anterior.** A citação de `red9_recibo.txt` no corpo do commit e o `FAIL` pré-cura pela asserção esperada seguem [nao verificado]. A cópia não tem metadados Git e o anexo não traz o recibo. [nao verificado] [nao verificado]

3. **Lote.** Para a mesma fila, tela e chat entregam a mesma lista ordenada ao executor. `fila_validar_classificada` escreve `refs_lote` com seu `TETO_LOTE = 200`, pela ordem `respondida_em, pk`. A tela lê as refs no JSON e no formulário oculto. O chat guarda essas refs na sessão antes do `sim`, que lê e aplica a lista guardada. Ainda há uma seleção paralela: a mensageria fatia os itens de exibição com outro `TETO_LOTE = 200` e envia `refs` como sugestão. O core compara os conjuntos e troca a resposta quando divergem. O selo de 201 itens simula a sugestão e compara o chat por conjunto, deixando a ordem do chat sem asserção. `app/chamados/juizes.py:1876`, `app/chamados/services/validacao.py:1357`, `app/chamados/services/validacao.py:1380`, `app/chamados/views_cobrar.py:307`, `app/chamados/views_cobrar.py:385`, `app/templates/chamados/partials/_lote_preview.html:22`, `app/core/views_ia.py:135`, `app/core/views_ia.py:148`, `app/core/views_ia.py:153`, `app/core/views_ia.py:184`, `app/core/views_ia.py:887`, `app/api/views_mensageria.py:545`, `mensageria/nucleo/ferramentas.py:53`, `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/chamados/tests/test_fila_validar_lote.py:218`, `app/chamados/tests/test_fila_validar_lote.py:232`.

**FILA**

- **Relógio.** O chat lê `timezone.now()` na borda e passa `agora`. Proposta, contador e prévia da tela ainda acionam a leitura interna preexistente. O delta não acrescenta `except`. `app/core/views_ia.py:142`, `app/core/views_ia.py:923`, `app/chamados/services/validacao.py:1367`, `app/chamados/views_cobrar.py:306`, `app/chamados/views_cobrar.py:369`, `app/chamados/views_cobrar.py:382`.
- **Campo com dois significados.** `data_evento` continua sendo dia do turno ou dia civil da conversa. Canal e dia do colaborador leem a data bruta. Efeito em produção [nao verificado]. `app/chamados/models.py:3094`, `app/chamados/models.py:3112`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`.

## 02/12 19:08 · sessao fdf0c83ae398 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 2**

1. **Sim. E2 e segunda tentativa.** No outbox, `estrito=True` propaga as exceções de C6/C20 que chegam ao iterador e as falhas de carimbo e C7. O rollback desfaz o carimbo, e a tentativa grava `tentativas` e `erro` sem dar baixa. O RED confirma que a segunda passada fecha a disputa. `app/chamados/reconciliador.py:675–736,791–811,1523–1547,1566–1567`, `app/ponto/tests/test_os6_turno_aberto_saida.py:531–553`
2. **Não. O corte ainda diverge no fecho síncrono.** O delta corrige o texto histórico do S143, o slot anterior do S2 e a passagem do corte por O168/C7. No S144, reproduzi em memória uma saída às 01:01 autorizando carimbo às 01:00. O juiz recebe `agora`, mas a consulta do turno usa limites por dia e entrega a saída posterior. O RED do S144 simula o juiz e só confere os argumentos. O S143 ainda consulta `validada_em` corrente para decidir a validação histórica e chama o juiz das irmãs sem corte na reabertura do pai. `app/chamados/models.py:713–746,2041–2056,3504–3523`, `app/chamados/juizes.py:368–385,438–452,870–872`, `app/ponto/turnos.py:1867–1871`, `app/chamados/services/materializacao.py:2360–2378`, `app/chamados/services/disputa_emissao.py:2140–2151`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`
3. **Sim. O RED de 42148 morde.** Dos 22 testes focados em memória, todos passaram. Retirar isoladamente a religação, o E2, a retratação por premissa, a fábrica ou o corte na leitura e na lavra da religação fez o RED falhar. `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,380–394,482–495,544–583`, `app/chamados/rejuncao.py:148–152`, `app/chamados/reconciliador.py:1565–1589`, `app/chamados/tests/test_os6_relogio_memoria.py:113–283`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:42–46`
4. **Sim no consumidor.** O coletor ativa K6 na porta existente. A pergunta de setembro com C20 liberado chega à porta, é retida antes da escrita e novembro segue. O RED falha ao desligar o coletor ou o veto na porta. `app/chamados/reconciliador.py:1566–1569`, `app/chamados/models.py:3541–3553`, `app/chamados/services/fio.py:1697–1712`, `app/ponto/tests/test_os6_turno_aberto_saida.py:496–512,554–562`

**Novo bloqueio — exceção engolida na trilha de K6.** Confirmei em memória que a falha do `INSERT` da retenção vira `False` e o grupo segue sem falha nem adiamento, permitindo a baixa. O RED de setembro confere a chamada de um mock. O selo F0 injeta falha apenas na leitura. `app/core/observ.py:85–91,108–110,138–154`, `app/chamados/reconciliador.py:518–528,1535–1547,1568–1569`, `app/ponto/tests/test_os6_turno_aberto_saida.py:396–398,554–562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:493–501`

**Demais classes.** O S144 deriva `hoje` em linha, em paralelo a `_hoje`, já usado por C6 e S2. É parte do bloqueio 2. Por inspeção do delta, C6/C7 e K6 seguem como autoridades, `carimbar` e `evento` seguem como portas de escrita, e a ordem continua `Colaborador → Disputa → Chamado → Pergunta`. `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:940–942`, `app/chamados/veredito_lavrado.py:95–104,260–265`, `app/chamados/models.py:2043–2056,2949–2969,3541–3553`, `app/chamados/reconciliador.py:688–702,1525–1529`, `app/core/observ.py:138–154`

### Quem escreve e quem lê

| Campos | Escrita e leitura |
|---|---|
| `agora`, `corte`, `_agora_do_fecho`, `quando`, `hoje` | O consumidor captura `agora` na entrada. Chamado e Disputa expõem `_agora_do_fecho` durante o `save`. Os receivers do pai, S143 e S144 leem o atributo. `agora` limita a leitura dos atos. `quando` data o carimbo e seus atos. S144 deriva `hoje` para o lastro, e a consulta do turno segue pelo dia. `app/chamados/reconciliador.py:1504–1508`, `app/chamados/models.py:309–314,2204–2213,3444–3448,3485–3489,3511–3523,4640–4643`, `app/chamados/signals.py:42–48,119–121,159–173`, `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:438–452` |
| `respondida_em`, `resposta_colab`, `validada_em`, `validada_por` e `DecisaoPergunta.{pergunta_id,ato,ato_em,ato_por,ato_texto,ato_motivo,resposta_mantem_validacao}` | Respostas humana/automática, validação/devolução e `carimbar` montam projeção e atos. `registrar` persiste. `leitura`/`composta` alimentam C6, C7, S2 e o carimbo. `_slot_esperado` também consulta o `respondida_em` corrente quando falta resposta no corte, para o `VETO_TEMPORAL`. `app/chamados/services/disputa_emissao.py:1531–1546,1761–1768`, `app/chamados/services/validacao.py:164–179,307–319`, `app/chamados/models.py:3504–3526,4629–4665,4730–4739,4891–4898`, `app/chamados/juizes.py:368–385,1505–1509` |
| `materializada_em`, `materializada_por`, `via_resolucao`, `fechada_em`, `fechada_por` | As portas de carimbo gravam os três primeiros. A composta, C6/C7 e os seletores do E2/S144 leem carimbo e via. `Disputa.fechar` grava instante e autor do fecho, lidos pelo E2 e pelos receivers. `app/chamados/models.py:2043–2056,2204–2213,3444–3448,3552–3554,3589–3605,4736–4739`, `app/chamados/reconciliador.py:711–726,754–774`, `app/chamados/services/materializacao.py:2364–2378`, `app/chamados/signals.py:159–171` |
| Vínculos e insumos de K6 | Emissão, nascimento e costura gravam os vínculos e os campos `conversa`, `data_evento` e `celula_id`. O168 lê origem e destino, e a retenção das irmãs lê também `status_local`, gravado por `_gravar_estado`. K6 lê dia, conversa e empresa do dono. A janela lê `Empresa.dia_inicio_competencia`, gravado no cadastro. `ExportacaoDominio.registrar` e `invalidar` gravam os dados de entrega que K6 consulta. `app/chamados/services/disputa_emissao.py:601,3347`, `app/chamados/models.py:287–314,3347`, `app/chamados/services/fio.py:962–995,1573–1595`, `app/chamados/juizes.py:2228–2232`, `app/ponto/supra_juiz.py:558–575`, `app/colaboradores/views.py:524–563`, `app/ponto/janelas.py:36–63`, `app/folha/models.py:143–188`, `app/folha/export.py:685–699` |
| Coleta e auditoria da retenção | `coletor_de_retidas` abre `retidas`, `memo` e `empresa`. `reter_se_vetada` alimenta o conjunto e o consumidor o drena. `evento` grava `LogAuditoria.{acao,modelo,objeto_id,descricao,valor_depois}`. O dedup lê a chave e o JSON `perguntas_retidas`/`motivo`. Outros leitores específicos da ação [nao verificado]. `app/chamados/services/fio.py:1667–1679,1697–1712`, `app/chamados/reconciliador.py:518–528,1566–1569`, `app/core/observ.py:138–154` |

### FILA

- **E4C-F1-B2b.** Cartório ordinário e batida ainda chamam o E2 por colaborador inteiro com o coletor desligado. `app/ponto/services/cartorio.py:1019–1027`, `app/chamados/reconciliador.py:1614–1619`, `app/chamados/services/fio.py:1702–1704`
- Execução com ORM/PostgreSQL, estado de 42148 e 36403 e efeito nos seis casos de produção [nao verificado].

_9617 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
