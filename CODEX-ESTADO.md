# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 12:47** · publicado em **12/12/2026 12:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 12:47 · sessao cfa5e2fe4cbf · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: achado | bloqueia 2 | proximo: corrigir a classificação das corridas e os horários obsoletos fora da grade | onde: bin/crons_duracao.py:96

## 1. Bloqueios e estado das correções

A mensagem termina no meio de `x_diff_obra.patch`. O delta c18→c19, o laudo da c18, o laudo B1–B4 da c16 e a entrega citada não aparecem no material recebido. A correspondência entre os itens daqueles laudos e os achados abaixo, inclusive o estado individual de **B1, B2, B3 e B4**, fica **[nao verificado]**. A identidade Git da cópia e a instalação no host também ficam **[nao verificado]**.

| Ponto conferido na cópia | Estado e evidência |
|---|---|
| Sombra cabe com a medida versionada | **Fechado na grade fixa.** `00:13 + 11.986 s = 03:32:46`. Com arredondamento e dois minutos de tolerância, a reserva termina às **03:35**, 25 minutos antes do backup das 04:00. A falta de medida e o estouro continuam levantando exceção. `app/config/crons.py:240–241,284–305,386`; `app/config/crons_duracao.json:92`. |
| Cartório por empresa, virada de hora e prazo do primeiro elo | **Fechado para a grade atual.** Empresas 2, 3 e 4 disparam às 06:27, 07:10 e 07:22 e terminam, no orçamento, às 07:08:48, 07:21:18 e 07:23:27. O primeiro elo espera os três carimbos até **07:28:27**. Render e medidor usam o mesmo cálculo de deslocamento. `app/config/crons.py:672,1606–1634,2028,2464–2473`; `app/config/crons_duracao.json:65–67`; `app/config/orcamento_cron.py:40–50`; `bin/encadeado.sh:88–99`. |
| Durações que faltavam na cauda da corrente | **Fechado na cópia.** `lavrar_cxr_do_motor` tem 1.053 s e `selo_leitores_no_mesmo_numero` tem 934 s. A ausência de chave específica e global levanta `ValueError`. `app/config/crons_duracao.json:39,88`; `app/config/orcamento_cron.py:17–29`. |
| Domingo, segundas e leitura do fio pelo placar | **Fechado no orçamento.** Domingo, `vigiar_motor_autoridade` termina às **08:39:27** e o placar começa às **08:40**. Segunda, `detectar_vinculo_divergente` fica às **07:36**, `vigiar_familia_ausencia` às **08:42** e `vigiar_familia_escala` às **09:06**. O carimbo do fio fica orçado para **08:38:33**. `app/config/crons.py:644,647,791,796,802–804`; `app/config/crons_duracao.json:23,118–121`. |
| Entradas que só estavam no host e instalação pela grade | **Fechado no render.** As duas entradas ACORDA estão declaradas e passam pelo envelope. `check` e `install` chamam o mesmo `render`. O teste exige uma ocorrência de cada entrada. `app/config/crons.py:342–348`; `app/chamados/tests/test_contract_crons.py:118–136`; `bin/crons.sh:18–30`. |
| Medição pelo horário instalado, por empresa e por resultado | **Parcial.** A seleção usa o crontab instalado, separa empresas e preserva o JSON se a leitura do crontab falhar. A classificação por código de saída ainda confunde execução completa com falha. `bin/crons_duracao.py:43–66,92–122`; `bin/tests/test_medicao_de_cron_nao_expira.sh:118–161,198–203`. |
| Consulta única de horários | **Parcial.** As duas horas finais estão no código e na consulta. O teste da consulta ignora a linha que começa com `domingos`, e o comentário operacional do deploy ainda apresenta 03:30 como hora vigente e como motivo da isenção do portão. `app/docs/CRONS.md:98–99`; `app/core/tests/test_crons_na_documentacao.py:64–85`; `bin/deploy.sh:224–239`; `app/config/crons.py:360`. |

**BLOQUEIO 1 — o filtro novo reduz “corrida inteira” a dois códigos.** Um `crons.sh check` que termina a comparação e encontra divergência sai com `1` e perde a amostra. Um `crons.sh check` cujo render falha sai com `2` e **entra** na medida se passar pelos demais filtros. Assim, uma falha rápida pode substituir a medida anterior pelo piso. São dois efeitos da mesma classificação. `bin/crons.sh:18–23`; `bin/crons_duracao.py:31–36,92–118`.

**BLOQUEIO 2 — o novo horário do reload deixou uma instrução operacional falsa.** A grade passou a dispará-lo às 04:16, após o backup e após o fim orçado da sombra. `deploy.sh` ainda diz que o horário vigente é 03:30, antes do dump, e apresenta a indisponibilidade do carimbo como razão da isenção. A isenção continua implementada no ramo `AGENDADO`. `app/config/crons.py:235–241,356–361`; `bin/deploy.sh:132–145,224–239`.

**FILA — defeitos já presentes nas rotas de saída e nos leitores.** `sombra.sh --bloco` pode gravar `SOMBRA_STATUS=FALHOU` e terminar com `0` pelo `echo` final. O medidor também aceita o horário de uma execução semanal em outro dia, pois o comparador lê só hora e minuto. E o placar procura dependência na empresa do dependente ou em `-`: para um dependente global de `processar_cartorio`, isso deixa de fora os três registros `2/3/4`. `bin/sombra.sh:526–539,583`; `app/config/crons.py:2464–2480,672`; `app/core/management/commands/pipeline_placar.py:75–83,128–134`.

## 2. Sobreposições e dependências declaradas

**No recorte B6 da grade fixa, o resultado é zero pares em dia comum, zero no domingo e zero na segunda.** Recalculei com os segundos do JSON, cada disparo por empresa, as duas horas de `gerar_alertas`, RAW e a interseção dos dias da semana. Também deu **zero dependências declaradas com início anterior ao fim orçado** dos respectivos pré-requisitos, incluindo os elos que têm consumidores fixos. Exemplos de borda: `reconciliar_grade` termina às **06:23:44**, antes de `detectar_cluster_espurio` às **06:24** e `detectar_par_relampago` às **06:26**. `esmeril_espelho` termina às **09:04:33**, antes de `pautas_do_esmeril` às **09:05**. `app/config/orcamento_cron.py:17–24,67–112`; `app/config/crons.py:504,648,657,695–700`; `app/config/crons_duracao.json:28,82`.

O resultado B6 cobre a grade de horas fixas. Há concorrência orçada com os recorrentes e com os elos por carimbo. Por exemplo, `acorda.py` e `consumir_eventos_celula` disparam juntos a cada minuto, e ambos disparam durante a sombra. Para a corrente, estes são os cruzamentos com a grade fixa, usando o cenário serial de prazos da própria árvore. `app/config/crons.py:346–348,386,430,2039–2040`; `app/config/orcamento_cron.py:40–50,67–81`.

| Dia | Pares entre a corrente e a grade fixa no cenário orçado |
|---|---|
| Todos | `apurar_furos_diarios` × `reconciliar_vinculo`; `disparar_perguntas_competencia` × `detectar_intervalo_ausente` e `supra_juiz --executar/2`; `reconciliar_perguntas_orfas` e `lavrar_deslogados` × esse mesmo `supra_juiz`. `lavrar_he_pendente` cruza **todos os disparos fixos entre o `supra_juiz --executar/2` ainda em execução e `negou_fogo_diario.sh` às 08:27**, inclusive. `app/docs/CRONS.md:75–92,118–135`; `app/config/crons_duracao.json:10,24,40,44,83,95`. |
| Todos, continuação | `recusar_ponta_pequena` × `negou_fogo_diario.sh`, `lavrar_teto_do_dia` e `lavrar_jornada_lixo`; `vigiar_txt_dominio` × `lavrar_jornada_lixo`; `lavrar_retrato_folha` × `lavrar_previsto_cego` e `lavrar_furo_sem_canal`; `vigiar_pausa_export` e `vigiar_retido_calado` × `lavrar_furo_sem_canal`; `vigiar_fio_morto` × `censo_fase_12x36`; `vigiar_ausencia_x_veredito` e `vigia_pareador_celula` × `pipeline_placar`. `app/docs/CRONS.md:91–99`; `app/config/crons_duracao.json:43,49–51,85,114–124`. |
| Todos, cauda | `lavrar_cxr_do_motor` × todos os disparos fixos de **08:41 a 08:52**; `selo_leitores_no_mesmo_numero` × `esmeril_espelho` e `pautas_do_esmeril`. `app/docs/CRONS.md:100–111`; `app/config/crons_duracao.json:28,39,88`. |
| Domingo, adicionais | `vigiar_motor_autoridade` × `vigiar_fio_morto` e `vigiar_carimbo_sem_registro`. `app/config/crons.py:644,1857,1895`; `app/config/crons_duracao.json:117,120–121`. |
| Segunda, adicionais | `detectar_vinculo_divergente` × `lavrar_he_pendente`; `vigiar_familia_ausencia` × `lavrar_cxr_do_motor`; `vigiar_familia_escala` × `selo_leitores_no_mesmo_numero`. `app/docs/CRONS.md:77,101,112`; `app/config/crons_duracao.json:39,44,88`. |

## 3. O que entra na medida

- **Corrida boa que sai.** Um `check` que entregou um diff válido sai com `1`. Também sai uma corrida bem-sucedida em horário que já foi substituído no crontab, por exemplo cartório da empresa 3 às 06:29 depois da troca para 07:10. Um registro sem `exit` também é descartado, mesmo que a execução subjacente tenha sido boa. `bin/crons.sh:21–23`; `bin/crons_duracao.py:43–66,92–100`; `bin/tests/test_medicao_de_cron_nao_expira.sh:118–151`.
- **Corrida ruim que fica.** O render que falha com `2` passa pelo filtro de saída. O bloco da sombra que termina com `0` após gravar `FALHOU` também passa. O envelope grava segundos e código de saída, sem o estado do `.sombra_stamp` ou a causa do `2`. `bin/crons.sh:18`; `bin/sombra.sh:526–539`; `bin/cron_run.sh:11–13`; `bin/crons_duracao.py:94–101`.
- **Só houve falhas rejeitadas na janela.** Sem amostra aceita, a chave antiga fica com o mesmo valor. Sem chave antiga, nenhuma chave nova nasce. Na leitura, um disparo por empresa pode usar a chave global e, se ambas faltarem, o orçamento levanta `ValueError`. O JSON recebe `gerado_em` novo mesmo ao preservar a medida antiga. Quais desses casos ocorreram no host **[nao verificado]**. `bin/crons_duracao.py:100–124`; `app/config/orcamento_cron.py:17–29`.

## 4. Quem lê o carimbo do fio morto

A conta sai de **07:22 + 87 s + 5 min = 07:28:27**. Somando os dez elos anteriores, inclusive os 30 s de `vigiar_retido_calado` na ordem serial, sai **08:32:18** para o início orçado de `vigiar_fio_morto`. Com mais 375 s, o fim é **08:38:33**. Isso dá **87 s de folga** até o placar. Os prazos do shell valem para esperar carimbos. O comando iniciado pode ultrapassar sua duração orçada. `app/config/orcamento_cron.py:7–8,40–50`; `app/config/crons.py:1794–1803,1857`; `app/config/crons_duracao.json:10,24,40,44,50,67,83,85,120,122–124`; `bin/encadeado.sh:88–107`.

- **`pipeline_placar --alarme`, às 08:40**, lê `fio_morto.json` para `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. Carimbo velho, ausente, ilegível ou sem os campos esperados resulta em `FIO_MUDO NAO_MEDIDO`. `app/config/crons.py:804`; `app/core/management/commands/pipeline_placar.py:87–109,137–138,149–163`.
- **`ESTADO.md`**, via `relato.sh` → `gerar_estado.py` → `fio_estado.ler`, consulta o mesmo JSON na próxima passagem do timer de cinco minutos. A fase desse timer e a hora efetiva da leitura no host ficam **[nao verificado]**. A consulta avulsa de `fio_estado.py` também lê o JSON. `bin/hasner-relato.timer:4–8`; `bin/relato.sh:53`; `bin/gerar_estado.py:255–263`; `bin/fio_estado.py:53–65,98–114`.
- **`vigiar_carimbo_sem_registro`** espera o **arquivo de conclusão** do fio, com prazo orçado de **08:38:33**. O JSON de censo é gravado na corrida de frota antes do possível `exit 2`, e o envelope escreve o arquivo de conclusão depois da saída. `app/config/crons.py:1895–1897`; `bin/encadeado.sh:88–105`; `app/chamados/management/commands/vigiar_fio_morto.py:268–313`; `bin/cron_run.sh:19–25`.

## 5. Efeito para quem lê a saída

Os horários de **antes** abaixo são os do lado removido do diff da obra. Os de **depois** são os da cópia. Onde houve apenas mudança de hora, a coluna descreve a gravação ou saída que passa a ocorrer no novo disparo. Entregas efetivas, volume, pessoas atingidas e horários reais no host **[nao verificado]**.

| Cron | Antes → depois | Quem percebe e o que sai |
|---|---|---|
| `gerar_alertas` | 08:00/18:00 → **08:47/18:47** | O painel de Inteligência lê os `AlertaInteligencia` não lidos. Grava um alerta novo por tipo e colaborador no dia, ou por tipo nos alertas globais. Alerta crítico novo tenta push ao DP. `app/config/crons.py:799–801`; `app/inteligencia/management/commands/gerar_alertas.py:13–40`; `app/inteligencia/views.py:132–133`. |
| `alertar_disputas_pendentes` | 08:00 → **08:50** | O colaborador recebe tentativa de push para Meu Atendimento e a supervisão recebe o agregado por empresa. Grava `ultimo_alerta_diario`, trilha `push_disp_diario` e `disputa_velha` para pendências com mais de sete dias. O carimbo do colaborador precede o push. `app/config/crons.py:800`; `app/ponto/management/commands/alertar_disputas_pendentes.py:42–115`. |
| `detectar_par_relampago` | 06:26 → **06:26**, `--dias 2 --apply` | Controle pedido. O admin lê o C13 em Cadastro x Realidade. O cron grava o sinal de par relâmpago ou embutido em `MetricaSnapshot`, com as batidas do par para revisão humana. `app/config/crons.py:657`; `app/ponto/management/commands/detectar_par_relampago.py:244–278`; `app/ponto/services/par_relampago_na_lista.py:117–165`; `app/escala/services/cadastro_realidade.py:411–428`. |
| `processar_cartorio --apply` | 06:27/06:29/06:31 → **06:27/07:10/07:22** | Empresas 3 e 4 têm a varredura mais tarde. Colaborador, supervisão e leitores da célula podem ver depois a ata, o veredito, o chamado ou a pergunta produzidos pelo lote. Os caminhos por evento também chamam o juiz. `app/config/crons.py:672`; `app/ponto/management/commands/processar_cartorio.py:41–69`; `app/ponto/services/cartorio.py:10–14,1159–1171,2154–2183`. |
| `supra_juiz --executar` | 06:54/06:56/06:58 → **07:31/07:34/07:35** | Quem acompanha chamados vê mais tarde as retratações efetivas de cobranças indevidas. A porta protege chamados com conversa e registra os resultados no log. `app/config/crons.py:649`; `app/docs/CRONS.md:118–127`. |
| `supra_juiz --encerrada --alarme` e `supra_juiz --alarme` | 07:25/07:27/07:29 → **08:11/08:14/08:15** e 07:33/07:35/07:37 → **08:20/08:23/08:24** | Operação lê os dois alarmes A6, da competência anterior e da corrente. Saída em log e `exit 2` por divergência. `app/config/crons.py:652–656`; `app/docs/CRONS.md:128–135`. |
| `flip_automatico --competencia --apply` | 07:12 → **07:49** | Admin e DP veem o tipo da batida corrigido, trilha `flip_auto` e ocorrência nos chamados do dia. Quando há correções, o DP recebe push. `app/config/crons.py:757`; `app/ponto/management/commands/flip_automatico.py:64–91`. |
| `marcar_foto_ausente_retro --apply` | 07:26 → **08:25** | Nasce ou se atualiza a disputa `foto_ausente` que chega à fila, com referência à batida e origem `cron_foto_ausente`. Às 08:50, o alerta de disputas já pode encontrar uma disputa que a varredura das 08:25 abriu. `app/config/crons.py:734,800`; `app/ponto/management/commands/marcar_foto_ausente_retro.py:63–77,94–107`; `app/ponto/management/commands/alertar_disputas_pendentes.py:30–35`. |
| `escalonar_documentos_ausencia --apply` | 07:51 → **08:41** | Colaborador recebe cobrança D0/D+2/D+7. No vencimento, DP recebe a pauta de decisão e a ausência passa a `aguardando_decisao`. `app/config/crons.py:766–767`; `app/ponto/management/commands/escalonar_documentos_ausencia.py:1–7,24–29`; `app/ponto/services/ausencia.py:1153–1235`. |
| `alertar_justificativas_sla`, `alertar_retornos`, `alertar_ferias_vencendo` | 07:45 → **08:44**; 07:46 → **08:45**; 07:47 → **08:46** | DP recebe, respectivamente, push de justificativas vencidas, retornos e férias vencendo. O de férias também envia push ao colaborador elegível. Os comandos registram a saída da rodada nos logs da grade. `app/config/crons.py:659–660,759`; `app/ponto/management/commands/alertar_justificativas_sla.py:30–38`; `app/ferias/management/commands/alertar_retornos.py:39–47`; `app/ferias/management/commands/alertar_ferias_vencendo.py:50–87`. |
| `pautas_de_ferias`, `vigiar_familia_ausencia`, `vigiar_familia_escala` | 07:49 → **08:48**; segunda 07:53 → **08:42**; segunda 07:55 → **09:06** | Pautas de férias por competência e pauta semanal de ausência vão ao DP. A pauta semanal de escala vai à supervisão. Os vigias semanais escrevem quando há contador aceso e dão baixa quando zera. `app/config/crons.py:762,791,796`; `app/ferias/management/commands/pautas_de_ferias.py:145–171`; `app/ponto/management/commands/vigiar_familia_ausencia.py:1–7,20–27`; `app/ponto/management/commands/vigiar_familia_escala.py:1–7,26–35`. |
| `pre_fechamento --apply` | 05:25 → **05:35** | DP vê a pauta de bloqueios para fechar, por competência. `app/config/crons.py:448`; `app/folha/management/commands/pre_fechamento.py:41–67,85–110`. |
| `detectar_vinculo_divergente --lavrar` | segunda 06:52 → **07:36** | Admin e geofence passam a ler mais tarde a fotografia C8 gravada em `MetricaSnapshot`. `app/config/crons.py:647`; `app/ponto/management/commands/detectar_vinculo_divergente.py:23–30,43–54`; `app/escala/services/cadastro_realidade.py:395–400`; `app/ponto/services/geofence.py:71–76`. |
| `lavrar_teto_do_dia`, `lavrar_previsto_cego`, `censo_fase_12x36` | 07:42 → **08:28**; 07:33 → **08:30**; 07:38 → **08:33** | Admin em Cadastro x Realidade recebe mais tarde as lavras do teto do dia, previsto cego e desvio de fase 12x36. São snapshots. A pauta semanal de escala lê a lavra de fase. `app/config/crons.py:555–563,693–694`; `app/ponto/services/teto_na_lista.py:110–122`; `app/escala/services/previsto_cego.py:50–54`; `app/escala/services/fase_12x36.py:85–99`; `app/ponto/management/commands/vigiar_familia_escala.py:1–7`. |
| `lavrar_fase_conflitante`, `lavrar_vigencia_sem_trilha`, `lavrar_vigencia_impossivel`, `lavrar_jornada_lixo`, `lavrar_furo_sem_canal` | 07:14 → **07:53**; 07:16 → **07:55**; 07:17 → **08:16**; 07:31 → **08:29**; 07:36 → **08:31** | Leitores dos contadores de saúde e auditoria recebem as novas fotos nesses horários. Os cinco gravam `MetricaSnapshot`. `app/config/crons.py:535–546,564–580`; `app/escala/management/commands/lavrar_fase_conflitante.py:29–41`; `app/escala/management/commands/lavrar_vigencia_sem_trilha.py:27–38`; `app/escala/management/commands/lavrar_vigencia_impossivel.py:33–44`; `app/inteligencia/management/commands/lavrar_jornada_lixo.py:59–69`; `app/chamados/management/commands/lavrar_furo_sem_canal.py:43–57`. |
| `esmeril_espelho --apply` e `pautas_do_esmeril` | 08:30 → **08:52**; 08:40 → **09:05** | Placar, copiloto e leitores da lavra recebem mais tarde a foto de anomalias do Esmeril. `pautas_do_esmeril` roda em **dry-run** na grade e imprime quantas pautas da supervisão abriria, fecharia ou manteria. `app/config/crons.py:695–699`; `app/ponto/services/esmeril_espelho.py:1–7,323–360`; `app/ponto/management/commands/pautas_do_esmeril.py:10–22`. |
| `calcular_metricas` e `calcular_scores` | 03:20 → **04:07**; 03:25 → **04:09** | As métricas gravam `MetricaSnapshot`. Painel, relatório de Inteligência e `gerar_alertas` leem o `ScoreColaborador` regravado pelo segundo comando. `app/config/crons.py:436–439`; `app/inteligencia/metricas.py:36–55`; `app/inteligencia/management/commands/calcular_scores.py:104–115`; `app/inteligencia/views.py:138–143,525–542`; `app/inteligencia/management/commands/gerar_alertas.py:72–82`. |
| `reconciliar_grade`, `reconciliar_geofence`, `reconciliar_vinculo`, `detectar_intervalo_ausente` | 06:20 → **06:19**; 06:42/06:44/06:46 → **07:24/07:25/07:26**; 06:47 → **07:29**; 06:48 → **07:30** | Operação lê o diagnóstico da divergência grade/ata, de chamados sem premissa de GPS/vínculo e de furos de intervalo. A primeira entrada roda sem `--apply`, e as outras entram como vigias `--alarme`. `app/config/crons.py:504,529–534`; `app/ponto/management/commands/reconciliar_grade.py:1–8`; `app/ponto/management/commands/reconciliar_geofence.py:19–43`; `app/ponto/management/commands/reconciliar_vinculo.py:25–61`; `app/ponto/management/commands/detectar_intervalo_ausente.py:29–33`. |
| `reavaliar_ausencias_feriado`, `silenciar_chamados_isentos`, `fechar_becos_disputa` | 07:02/07:03/07:04 → **07:37/07:39/07:40**; 07:05 → **07:41**; 07:10 → **07:47** | Operação lê passivos de faltas em feriado/folga, chamados vivos de isentos e disputas fecháveis. As entradas são `--alarme`, com diagnóstico em log e sem aplicação. `app/config/crons.py:661–662,720`; `app/ponto/management/commands/reavaliar_ausencias_feriado.py:27–45`; `app/chamados/management/commands/silenciar_chamados_isentos.py:25–49`; `app/chamados/management/commands/fechar_becos_disputa.py:22–55`. |
| `verificar_nucleo`, `mapa_divergencia`, `auditar_invariantes_chamados`, `pipeline_placar` | 06:50 → **07:27**; 07:07 → **07:42**; 07:18 → **07:56**; 07:40 → **08:40** | Operação lê, respectivamente, divergência de turnos, relatório de correção, HTML `/media/invariantes_chamados.html` e placa

[truncado em 20000 de 24635 caracteres]

## 12/12 12:44 · sessao 326d3bd5c075 · LIMPEZA-2-ALARME-1212-0850 · leitura · origem=Code

RESUMO: achado | proximo: Code conferir e registrar a redução e verificar a c7 pelo contrato fechado | onde: bin/tests/test_fabricante_seco.sh:160

**DECIDIDO PELA LEI CLAUDE.md PARADA 3(c) e MENOS-E-MAIS: reduzir escopo | contestavel.** A c6 e a c7 apontam o mesmo selo com `2 → 2` bloqueios. A decisão é manter a c7 e limitar o aceite aos casos enumerados no LAÇO da c6. As contraprovas da c7 entram na fila de instrumento. A obra fica sem construtor até o Code conferir, aplicar e registrar esta decisão no RELATO. `x_ver_c6.md:1`, `x_ver_c7.md:1`, `CLAUDE.md:166–170`, `CLAUDE.md:203–210`, `x_laco_c6.md:40–47`.

### O que os bloqueios da c7 demonstram

| Bloqueio | Caso do contrato e resultado |
|---|---|
| **Runner com o comando em vários argumentos** | O item **3** exige a linha canônica, cujo comando inteiro chega em um argumento. Ela dá RED. `cron_run.sh exemplo - sh /x/bin/alarme_sem_fatia.sh` é uma forma adicional. A c7 lê só `args[2]`, enquanto o runner junta todos os argumentos restantes e entrega o resultado a `bash -c`. O achado procede para essa forma. `x_laco_c6.md:42`, `x_ver_c7.md:7`, `bin/tests/test_fabricante_seco.sh:210–211`, `bin/cron_run.sh:4–11`. |
| **Aspas concatenadas e impressão via variável** | O item **2** enumera `sh ./alarme_sem_fatia.sh --push`, que dá RED. `sh "/x/bin/"alarme_sem_fatia.sh` é outra forma e passa. Os itens **3 e 4** cobram variáveis que guardam um caminho e impressões `echo` literais. Esses casos passam com os resultados exigidos. Já `X="/bin/echo /x/bin/alarme_sem_fatia.sh"` seguido de `$X` agendado só imprime o caminho e dá RED. Esse falso positivo é real e a forma fica fora da lista. `x_laco_c6.md:41–43`, `x_ver_c7.md:8`, `bin/tests/test_fabricante_seco.sh:180–209`, `bin/tests/test_fabricante_seco.sh:304–328`. |

### O que pode aparecer na agenda

- **Na cópia**, o render produziu 104 entradas ativas, todas com `cron_run.sh`, zero menções aos dois alarmes e zero diagnósticos da c7. As formas contestadas estão ausentes. O `cd … && …` já existe para `noturno.py` e também sai de entradas com `cwd`. `app/config/crons.py:639–646`, `app/config/crons.py:2024–2041`, `app/config/crons.py:2104–2105`, `x_ver_c7.md:37`.
- **No render**, o comando do runner externo sai sempre como um argumento entre aspas simples. `RAW` pode carregar, **dentro** desse argumento, aspas concatenadas, um runner aninhado com vários argumentos ou uma atribuição seguida de expansão, desde que o comando caiba no envelope e produza um rótulo válido. A atribuição em linha própria da agenda e o `sh` direto da contraprova são formas de entrada manual. `app/config/crons.py:107–114`, `app/config/crons.py:1625–1632`, `app/config/crons.py:2024–2041`.
- **No host**, quem puder editar o crontab pode escrever as três contraprovas diretamente. O laudo demonstra como os comandos são interpretados e registra RED pela linha canônica antiga na linha 6. Permissão de edição, agenda atual, backup e D1 [nao verificado]. `x_ver_c7.md:7–8`, `x_ver_c7.md:38`, `bin/crons.sh:18–30`.

### Custo dos quatro desenhos

No render atual, as quatro opções têm zero falsos positivos nos casos medidos ou analisados abaixo. A coluna de texto inocente usa as contraprovas e fixtures. O resultado no host atual fica [nao verificado]. `app/config/crons.py:2024–2041`, `bin/tests/test_fabricante_seco.sh:320–328`, `x_laco_c6.md:22`, `x_ver_c7.md:38`.

| Desenho | Chamada que ainda passa | Texto inocente que reprova | Linhas físicas do selo |
|---|---|---|---:|
| Corrigir os dois pontos da c7 | `cd /copia && ./bin/alarme_sem_fatia.sh --push` dentro do runner segue verde. | Zero nos casos sondados, incluindo a impressão via `$X`. | **363** no esboço em memória, com os três casos novos. `bin/tests/test_fabricante_seco.sh:160–229`, `bin/tests/test_fabricante_seco.sh:304–328`, `x_ver_c7.md:7–8`. |
| Comparar linhas ativas do host com o render e vetar os dois nomes em `CRONS` | Se fonte e host concordarem, um `RAW` com `alarme_sem_fatia.sh --push && /bin/true /x/rotulo.sh` passa. O nome derivado é `rotulo.sh`. | Um `echo` inofensivo presente só no host reprova por divergência. | **258** no esboço em memória, com fixtures de paridade e leitura. `app/config/crons.py:1625–1632`, `app/config/crons.py:2453–2455`, `bin/crons.sh:18–23`, `bin/tests/test_fabricante_seco.sh:238–346`. |
| Veto textual só no cron | `a=alarme_; b=sem_fatia.sh; "./$a$b"` passa porque o nome inteiro está ausente do texto. | Reprova os `echo`, as atribuições sem uso e o rótulo ou log inocente. Também acusa a atribuição na linha 1 onde o contrato exige acusar só a chamada na linha 2. | **277** no esboço do LAÇO anterior. `x_laco_c6.md:28`, `x_laco_c6.md:42–43`, `bin/tests/test_fabricante_seco.sh:315–328`. |
| **Aceitar a c7 e enfileirar as formas adicionais** | O runner com vários argumentos, o `sh` com aspas concatenadas e o `cd … && …` passam. | A impressão via `$X` reprova. Os seis casos verdes contratados passam. | **353**, **zero linhas novas**. `x_ver_c7.md:7–8`, `bin/tests/test_fabricante_seco.sh:320–328`, `bin/tests/test_fabricante_seco.sh:353`. |

A comparação com `CRONS` tem o menor selo no esboço, mas troca o veto contratado por paridade de agenda. A c7 exige a menor mudança entre os desenhos que preservam a prova acordada. A paridade já tem porta própria em `bin/crons.sh`. A lei escrita fixa o rito, a preferência por simplicidade e a prova RED. A fronteira exata das formas manuais é decisão técnica da PARADA 5, apoiada na lista do LAÇO anterior. O literal do corte em `CORTES.md`, `PROMPTS.md` ou `BACKLOG.md` fica [nao verificado]. A lápide registra a retirada do cron de 20 minutos e a migração das provas. `CLAUDE.md:22–25`, `CLAUDE.md:166–170`, `CLAUDE.md:209–212`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `bin/crons.sh:18–30`, `app/docs/LAPIDES.md:980–985`, `x_laco_c6.md:7`.

### Contrato final

1. Manter a c7 com veto só em `render()` e `crontab -l`. Registrar o recorte no RELATO antes de novo despacho. `x_laco_c6.md:40`, `CLAUDE.md:203–207`.
2. RED nas duas fontes com `*/5 * * * *` para `./alarme_sem_fatia.sh`, `sh ./alarme_sem_fatia.sh --push`, `sh -e ./alarme_sem_fatia.sh --push`, `env -i sh ./alarme_sem_fatia.sh` e `python3 ./alarme_sessao_ociosa.py`. `bin/tests/test_fabricante_seco.sh:304–313`.
3. RED nas duas fontes para a canônica de 20 min, `X=/copia/bin/alarme_sem_fatia.sh; "$X"` agendado e `X="/copia/bin/alarme_sem_fatia.sh"` seguido de `*/5 * * * * sh "$X"`, com diagnóstico só na linha 2 neste último. `bin/tests/test_fabricante_seco.sh:294`, `bin/tests/test_fabricante_seco.sh:310–318`.
4. Verde nas duas fontes para vazio/comentário, `X` com caminho sem uso, `X=./alarme_sem_fatia.sh` agendado sozinho, `echo "./alarme_sem_fatia.sh"` direto ou no runner e runner com `true`, rótulo `alarme_sessao_ociosa.py` e log `/x/alarme_sem_fatia.log`. `bin/tests/test_fabricante_seco.sh:320–328`.
5. Render `rc=6` dá RED. Host `rc=7` dá AVISO no padrão e RED no exigido. Host legível com a canônica dá RED nos dois modos. `bin/tests/test_fabricante_seco.sh:333–346`.
6. Preservar reimpressão sem carimbo, `cadeia.done` com `rc=0` e `rc=1`, as duas origens isoladas de `dur_s` e as provas migradas de PARADA. `bin/tests/test_fabricante_seco.sh:153–158`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88–97`, `bin/tests/test_parei_estaciona_so_a_obra.sh:220–271`.
7. Fila de instrumento para as três contraprovas da c7, cobertura geral de shell e `bin/`, fatia viva, stdout, B3/disco e provas do RELATO. O279, ticket, nota do aval e pendência condicionada ao D1 são registros do marco. `x_ver_c7.md:7–8`, `x_ver_c7.md:19–20`, `x_laco_c6.md:46`.
8. Encerrar o LAÇO com RED discriminante, bateria da candidata verde e verificador sem bloqueio nos casos acima. Formas adicionais de shell entram na fila. O pouso ainda exige leitura real em modo `1`, backup, D1 com uma única remoção, inteira, Ruff e comboio [nao verificado]. `CLAUDE.md:22`, `CLAUDE.md:146–149`, `x_laco_c6.md:47`, `bin/crons.sh:25–30`.

## 12/12 12:42 · sessao 7293b62cbecb · SELOS-GRAVAM-NA-RAIZ · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: registrar os REDs A/B do furo no selo completo | onde: bin/tests/test_furo_encadeado_ao_cartorio.sh:105

## BLOQUEIO

**2. Evidência A/B — parcial.** O anexo compara a base com a candidata sob falha injetada em cada leitura de `git ls-files` e documenta as sondas de `cp`. Para o furo, o código retira cada carimbo de 2, 3 e 4 separadamente e exige `rc=2`, alarme de exatamente uma falta e nenhuma chamada. A execução integral do selo do furo, o RED anterior à cura e a rejeição dos mutantes do furo pelo motivo esperado ficam [nao verificado]. `x_entrega_c6.md:7` `x_entrega_c6.md:14` `x_ver_c5.md:9` `bin/tests/test_furo_encadeado_ao_cartorio.sh:105`

## Bloqueios fechados da c5

| Nº | Veredito |
|---|---|
| 1 | **Fechado.** No dublê da pista, tanto o `mktemp` quanto o `cp` agora identificam a operação em `stderr` e saem com `1`. Confirmei as duas falhas em memória. `bin/tests/test_suite_pouso_na_pista.sh:30` `bin/tests/test_suite_pouso_na_pista.sh:38` `bin/tests/test_suite_pouso_na_pista.sh:39` |
| 3 | **Fechado.** O novo caso exige que a escrita na classe interna homônima conte fora da porta e que o par externo continue isento. Rodei os 11 casos D4 em memória. Ao retirar só a guarda de classe diretamente no módulo, somente o caso novo falhou e o bloco saiu com `1`. `bin/esmeril_chamado_censo.py:113` `bin/tests/test_esmeril_chamado_censo.sh:155` `bin/tests/test_esmeril_chamado_censo.sh:188` |
| 4 | **Fechado para os dois REDs pedidos.** O anexo registra 29 testes verdes na candidata. O mutante de gravação falhou nas duas asserções da regra: apareceu um `UPDATE` e o mesmo PK mostrou `resolvido` durante o C6, quando devia mostrar `aberto`. Também houve falhas colaterais. O mutante da restauração teve uma única falha: o erro original subiu e a mesma instância ficou em `resolvido`. `x_red.txt:1` `x_red.txt:7` `x_red.txt:39` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:182` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:203` |

## Efeito no dublê e nas provas da base

- **Dublê.** O delta muda apenas o `stderr` nas duas falhas do ramo que recebe o SHA. A sonda em memória confirmou `stdout` vazio e `rc=1` em ambas. O sucesso com SHA ainda imprime o caminho e retorna `0`. A suíte da cópia chama o dublê com `--montagem`, cujo ramo imprime uma linha vazia e retorna `0`. Nenhum caso da suíte atual lê o diagnóstico novo. `bin/tests/test_suite_pouso_na_pista.sh:28` `bin/tests/test_suite_pouso_na_pista.sh:35` `bin/tests/test_suite_pouso_na_pista.sh:364` `bin/suite.sh:93` `bin/suite.sh:848`
- **Base.** Pelo patch integral, as asserções anteriores continuam presentes, incluindo o plantio rastreado do selo de vazios, a ordem e o alarme do furo, os plantios do censo e os casos da pista. A mudança deliberada no que o censo acusa são as duas atribuições exatas da janela, agora declaradas individualmente. A reexecução integral dos casos históricos e o vínculo Git com o commit inteiro ficam [nao verificado]. Os seis blobs tocados conferem com o patch. `x_diff_base_c6.patch:1` `bin/tests/test_selo_nao_nasce_vazio.sh:57` `bin/tests/test_furo_encadeado_ao_cartorio.sh:71` `bin/tests/test_esmeril_chamado_censo.sh:69` `bin/esmeril_chamado_censo.py:74` `bin/tests/test_suite_pouso_na_pista.sh:887`

## FILA

- **Escrita que ainda passa pelos dois testes novos.** Um `WITH … UPDATE` do mesmo PK após a leitura do observador escapa do filtro, que só reconhece `UPDATE`, `INSERT` e `DELETE` no início da consulta. Uma gravação ORM feita apenas no caminho de exceção também passa pelos dois oráculos se o erro original subir e a instância voltar ao estado anterior. O teste excepcional só confere esses dois resultados em memória. São contracasos por leitura, com execução em Django [nao verificado]. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:172` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:182` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:194` `app/chamados/tests/test_e4a2_disparar_e_vigia.py:264`
- **Restauração que ainda passa.** Restaurar só quando o C6 lança `RuntimeError` satisfaz o teste excepcional e deixa a instância com o pós-estado no retorno normal. O primeiro teste termina conferindo SQL e a amostra coletada durante o C6. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:178` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:188`
- **D6.** O censo em leitura mostrou zero escritores fora da porta e os dois órfãos já postos em fila. A linha de base da L-111 é zero, portanto essa comparação ainda deixa o selo vermelho. `bin/esmeril_chamado_censo_de_hoje.txt:29` `bin/tests/test_esmeril_chamado_censo.sh:44` `app/chamados/services/validacao.py:210` `app/chamados/juizes.py:2830`

## 12/12 12:34 · sessao ef3c26222f65 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: fechar o alcance da cura no O62-b e o fundamento da dispensa do piso de 60 | onde: app/ponto/juiz_batida.py:162

O aval manda a guarda consultar `intervalo_cadastrado` e restaurar as fixtures da c14. As fixtures citadas já recuperaram os valores da base na c27. A guarda ainda faz a própria conta, e o juiz, mesmo com `dia`, só usa a lista de pausas daquele dia quando há mais de uma. `x_aval.txt:1` · `app/escala/models.py:598–618` · `app/ponto/juiz_batida.py:156–180`

## 1. O que a c27 devolve

Usei segunda-feira, **07/12/2026**, e mantive `08:00–17:00` nos overrides diurnos. A coluna `marcos_do_dia` mostra `hi, hf, hii, hfi`. O modo é fixo, salvo em **b**. `app/escala/models.py:224–231,243–250,326–345`

| Caso | `intervalo_cadastrado(tipo, dia)` hoje | `pausas_do_dia` e `marcos_do_dia` |
|---|---|---|
| **a.** Padrão `12:00–13:00`, segunda `12:00–12:15` | `(60, 'janela declarada')`. Ignora a lista com um par e calcula `780 − 720 = 60` pelos campos do padrão. | `((12:00, 12:15),)` e `(08:00, 17:00, 12:00, 12:15)`. A pausa do dia tem `735 − 720 = 15` min. `app/ponto/juiz_batida.py:162–176` · `app/escala/models.py:304–308,335–342` |
| **b.** Override sem pausa, modo duração 60, campos de janela vazios | `(60, 'duracao declarada')`. Lê `intervalo_duracao_min`. | `()` e `(08:00, 17:00, None, None)`. A pausa tem duração e hora livre. Se um objeto legado ainda carregar o par escalar, o juiz atual devolve primeiro a duração desse par, mesmo em modo duração. `app/ponto/juiz_batida.py:169–180` · `app/escala/models.py:243–250,304–308,335–345` |
| **c.** Override sem pausa, modo fixo, padrão `12:00–13:00` | `(60, 'janela declarada')`, de `780 − 720`. | `()` e `(08:00, 17:00, None, None)`. O override fixo declara um dia sem janela de pausa. `app/ponto/juiz_batida.py:162–176` · `app/escala/models.py:298–308,335–342` |
| **d.** Padrão sem janela, override `12:00–13:00` | `(60, 'duracao declarada')` com o default de 60 do campo. Com `intervalo_duracao_min=0`, devolve `(0, 'sem intervalo declarado')`. | `((12:00, 13:00),)` e `(08:00, 17:00, 12:00, 13:00)`. O override declara `780 − 720 = 60` min **por janela** nos dois casos. `app/escala/models.py:109–110,304–308,335–342,784–788` · `app/ponto/juiz_batida.py:162–180` |
| **e.** Duas pausas, `09:15–10:40` e `14:15–15:40`, turno `07:00–19:00`, sem override | `(170, 'janela declarada')`, de `(640 − 555) + (940 − 855)`. | `((09:15, 10:40), (14:15, 15:40))` e `(07:00, 19:00, 09:15, 10:40)`. A 4-tupla carrega o primeiro par. `app/ponto/juiz_batida.py:153–168` · `app/escala/models.py:281–308,343–345` |
| **f.** Pausa fixa `23:45–00:15`, turno `19:00–07:00` | No padrão, `(30, 'janela declarada')`, de `15 − 1.425 + 1.440`. Se a mesma pausa estiver só no override e o padrão for `01:00–02:00`, devolve os **60** do padrão. | Nos dois exemplos, `((23:45, 00:15),)` e `(19:00, 07:00, 23:45, 00:15)`. O `dia` é o da entrada às 19:00. `app/ponto/juiz_batida.py:147–176` · `app/escala/models.py:304–308,335–345` |

## 2. Qual autoridade responde

- **Cadastro vivo do dia.** O corte W12X36-HPD diz literalmente: “marcos do plantao vem de horarios_por_dia quando declarado, senao do template”. O leitor de pausas explicita: “OVERRIDE MANDA SOZINHO” e “Dia com override que NAO declara pausa nao tem pausa”. A L-032 diz: “o intervalo CADASTRADO sempre sai da jornada”. A LEI-AKITA 2 diz: “TESTEMUNHA LE, NAO RECALCULA.” A cura da resposta datada é em `intervalo_cadastrado`. Ele deve medir as janelas que `pausas_do_dia(dia)` devolve, inclusive quando há uma só, e distinguir o vazio do modo fixo da duração declarada do modo livre. Assim, **a** dá 15 por janela, **b** dá 60 por duração, **c** dá zero, **d** dá 60 por janela, e **e/f** preservam a soma e a virada. `app/docs/CORTES.md:352` · `app/escala/models.py:281–308` · `app/docs/LEIS.md:80` · `CLAUDE.md:11–16` · `app/ponto/juiz_batida.py:153–180`
- **Dia já gerado.** A L-020 diz: “dia + marcos sao DADO com DNA congelado, irretroativo”. O corte do miolo diz: “a saida/retorno do intervalo sao lampadas do DNA da celula como qualquer outro marco”. O114 registra “Escritor = `gerar_celulas.py:17-62`” e “testemunha = `TipoEscala.marcos_do_dia`”. O119 autorizou `intervalos[ent] = itv.get('pausas') or [(_ii, _if)]`. Isso sustenta ler todos os pares e preservar a ata como fonte do batido. `app/docs/LEIS.md:71` · `app/docs/CORTES.md:424` · `app/docs/PROMPTS.md:343,670` · `app/ponto/management/commands/gerar_celulas.py:88–112` · `app/ponto/juiz_batida.py:375–389`
- **Limite do aval.** O62 entrou “pela L-032 (b) em ponto/juiz_batida.py”. O ramo livre diz literalmente: “Quem le o DNA congelado do dia e este ramo; o template so da o NUMERO.” O62-b deixou em aberto a fonte dos minutos quando o DNA diz livre e o cadastro mudou, inclusive a precedência do override fixo com um ou zero pares. O registro posterior diz “PROIBIDO curar O62-b”. O anexo atual autoriza a guarda a consultar o juiz. A extensão da mudança ao leitor histórico compartilhado precisa de decisão expressa de Ronald. `app/docs/PROMPTS.md:2808,2812–2813` · `app/docs/RELATO.md:4875` · `app/ponto/juiz_batida.py:399–409` · `x_aval.txt:1`

## 3. Chamadores e dinheiro

Há **um ponto de chamada com `dia` e seis sem `dia`** no código de produção e no comando de comparação. A matriz abaixo supõe a cura restrita ao ramo com `dia` explícito. Hoje, omitir `dia` ainda consulta `pausas_do_dia(date.today())` para o caso de múltiplos pares. `app/ponto/juiz_batida.py:147–180,367,409` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/alimentacao.py:471,579` · `app/ponto/calculador/periodo.py:514` · `app/ponto/management/commands/diff_calculador.py:170`

| Chamador | Resposta com essa cura |
|---|---|
| `periodos_do_dia`, ramo de DNA livre, **com** `dia=celula.data` | Pode mudar `intervalo.minutos` e `fonte`. Exemplo sintético com DNA livre antigo e template atual do caso **a** na segunda: `60 → 15`. O C2 subtrai esse número da jornada medida, então a jornada medida sobe 45 min nesse exemplo. O ramo continua sem inventar horários de pausa. `app/ponto/juiz_batida.py:399–432` · `app/escala/services/cadastro_realidade.py:295–325` |
| `periodos_do_dia`, leitura **sem** `dia` | Preserva `cadastrado_min`, `cadastrado_fonte` e o valor usado no ramo de pausa marcada com batida incompleta. O ramo de DNA fixo sem pausa segue com zero pelo próprio DNA. `app/ponto/juiz_batida.py:366–367,390–432` |
| `MotorBase.__init__`, **sem** `dia` | Preserva o par cadastrado e o insumo de `_intra_minima`. O consumo indireto da ata pelo motor usa os **instantes das pausas**, enquanto a mudança no ramo livre é no **total e na fonte**. `app/ponto/motor_calculo_v2.py:664,737–769,934–950,2058–2084` |
| `rubricas_por_dia`, duas chamadas **sem** `dia` | Preserva `intra_cadastrada_min`, tanto para o tipo recebido quanto para o tipo do vínculo do dia. Esse insumo entra no mínimo da indenização e, pelo suprimido, pode chegar ao limite de HE se o alcance da cura for ampliado. `app/ponto/calculador/alimentacao.py:471,570–606` · `app/ponto/calculador/regras.py:849–871` · `app/ponto/services/fechamento.py:1475–1505` |
| `regua_do_dia` e `diff_calculador`, ambos **sem** `dia` | Preservam respectivamente `Regua.intra_cadastrada_min` e o insumo cadastral do comparador. `app/ponto/calculador/periodo.py:195–208,510–517` · `app/ponto/management/commands/diff_calculador.py:163–170` |

No recorte datado, o efeito demonstrável é no número lido pelo **C2**. O desconto da pausa batida segue os pares, e os insumos diretos de extra e indenização seguem as chamadas sem `dia`. A retenção do export chama `periodos_do_dia(c, None)` e lê os papéis da ata. A rubrica exportada lê `horas_intra_indenizada` do fechamento. Template de produção com os formatos divergentes **a/c/d/f**, incidência e delta efetivo em folha ou TXT: **[nao verificado]**. `app/escala/services/cadastro_realidade.py:300–305` · `app/ponto/motor_calculo_v2.py:737–769,934–950` · `app/folha/export.py:462,1264–1281`

## 4–5. Datas e jornada da guarda

- Usar uma semana fixa. Chaves `0, 1, 2, 3, 4, 5, 6` correspondem a **07, 08, 09, 10, 11, 12 e 13/12/2026**, respectivamente. Validar a forma de todo o HPD e delegar a escolha do horário a `marcos_do_dia(data)`. Usar `_override_do_dia(data)` só para identificar se a ocorrência recebe o rótulo do dia ou `Padrão`. A chave legada `'00'` pode passar na validação de forma e continua fora da seleção normal de segunda. `app/escala/models.py:224–231,326–345,670–699,856–861` · `app/escala/tests/test_hpd_art71.py:11–18`
- Consultar `eh_dia_trabalho(data)` e pular `False`. Na personalizada, julgar só datas que o leitor marca como trabalho. Nas demais, julgar o padrão **uma vez**, na primeira data elegível sem override. Se todas as datas elegíveis tiverem override, o padrão não é usado. Para 12x36/24x48, `None` significa fase desconhecida no **tipo**. Cada weekday pode receber um plantão e deve ter seu desenho validado, sem atribuir trabalho ou folga a um vínculo real. `app/escala/models.py:810–862,1074–1101,1276–1300` · `app/docs/CORTES.md:352`
- A **jornada bruta** vem dos dois primeiros marcos de `TipoEscala.marcos_do_dia(data)`. Exemplo: `08:00–14:30 = 390`, com piso **60**, ainda que a pausa reduza o líquido a 360. Aplicar a virada à duração das pontas e respeitar a convenção existente de turno de 24 h com pontas iguais. A pausa vem separadamente do juiz. O piso fica em `piso_intervalo_art71`: até 240 → 0, de 241 a 360 → 15, acima de 360 → 60. `app/escala/models.py:6–21,326–345,632–636` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29–37`

## 6. Fixtures da c14 na c27

Comparei os arquivos da base `7f73a7391`, da cópia `65f62fddb` citada no laudo e da c27. A atribuição à c14 vem do laudo e dos deltas entre as cópias. O commit isolado da c14 fica **[nao verificado]**. `x_laudo_c15.md:3,7`

| Testes atingidos | Estado na c27 | [nao verificado]
|---|---|
| `PERSO_MT`, col46. `test_quarta_override_saida_pontual_sem_antecipada` e `test_segunda_padrao_antecipada_real_detectada` | Fixture compartilhada sem `intervalo_indenizavel=True`. Arquivo idêntico à base. `app/ponto/tests/test_motor_escala_marcos_do_dia.py:16–41` |
| `O263_COM` e `O263_COM2`, col297. `test_comercial_desconta_o_intervalo_batido` e `test_MORDE_comercial_sem_intervalo_batido_conta_a_janela_cheia` | Ambos sem a flag extra. O helper também voltou à assinatura original. Arquivo idêntico à base. `app/ponto/tests/test_noturno_desconta_intervalo.py:99,111–115,133–166` |
| `test_criar_perso_defaults` e `test_wizard_perso_hpd` | Ambos voltaram de `09–13` para `09–18`. Arquivos idênticos à base. `app/escala/tests/test_cadastro_tipo_service.py:47–56` · `app/escala/tests/test_wizard_views.py:80–90` |
| `ModoPorHpdTest`. `test_intervalo_declarado_no_hpd_deriva_modo_fixo`, `test_modo_fixo_pelo_hpd_nao_suprime_marcos_do_dia`, `test_dia_util_devolve_os_quatro_marcos_do_hpd`, `test_dia_curto_sem_pausa_segue_com_dois_marcos`, `test_hpd_sem_intervalo_nenhum_continua_duracao` e `test_escalar_declarado_continua_mandando` | Helper e override sem pausa voltaram a `09–18`. O teste escalar perdeu o `hora_fim='18:00'` compensatório. Arquivo idêntico à base. `app/escala/tests/test_intervalo_modo_hpd.py:19–60` |
| `HpdArt71Test`. Na base, `test_intervalo_curto_barra`, `test_intervalo_legal_passa`, `test_meio_periodo_sem_intervalo_passa` e `test_marcos_do_dia_le_intervalo_do_hpd` | `_te` voltou de `08–12` para `08–17`. O meio período real segue `08–12`. **O arquivo ainda difere da base**: os dois primeiros testes foram substituídos por testes de save/quadro e há cobertura adicional. `app/escala/tests/test_hpd_art71.py:11–78` |
| `PersoEscalaresTest`. `test_bordas_derivam_do_hpd_nao_do_literal`, `test_jornada_deriva_do_dia_de_maior_recorrencia`, `test_bordas_explicitas_do_payload_vencem_o_hpd`, `test_sem_hpd_mantem_o_default_historico` e `test_jornada_sem_pausa_em_dia_curto_nao_desconta` | Delta adicional encontrado na comparação: a cópia intermediária acrescentou janelas `12–13` no HPD e nos campos escalares. A c27 restaurou a fixture por duração, inclusive o caso curto. Arquivo idêntico à base. `app/escala/tests/test_wizard_perso_escalares.py:16–51` |

## 7. O `continue` do indenizável

O fundamento localizado para **conceder ou indenizar** é o art. 59-A citado no próprio modelo: “no 12x36 o intervalo pode ser concedido OU indenizado. So vale com previsao (acordo individual escrito ou norma coletiva).” Já a L-031 trata do **intervalo não batido**: “`True` = indeniza so o suprimido”. Para o `continue` geral da c27, que dispensa o piso de 60 com um booleano em qualquer ciclo e sem conferir a previsão, o fundamento autorizador é **[nao verificado]**. Só Ronald pode confirmar o alcance de uma dispensa cadastral ou o requisito que a comprova. A flag já tem um adiamento expresso de consumo pelo motor. `app/escala/models.py:106–110,582–586` · `app/docs/LEIS.md:79,138` · `app/ponto/motor_calculo_v2.py:925–930`

## 8. Contrato da c28

| Arquivo | Mudança |
|---|---|
| `app/ponto/juiz_batida.py:136–180` | Corrigir o ramo datado na origem. Somar `pausas_do_dia(dia)` com 0, 1 ou 2 pares e virada de meia-noite. Duração livre vem do cadastro de duração. Preservar o par `(minutos, fonte)` e a resposta legada sem `dia`. O alcance desse ramo em `periodos_do_dia:409` fica sujeito à decisão sobre O62-b. |
| `app/escala/models.py:577–618,670–699` | Separar validação de forma da escolha das datas. Ler `eh_dia_trabalho`, obter as pontas em `marcos_do_dia` e comparar o piso com os minutos do juiz. Manter `Padrão` só quando usado. Preservar a leitura de semana e de HPD legado. Se a seleção semanal for ilegível, levar o erro de cadastro ao quadro por tipo, sem tomar erro como folga. O `continue` de 60 fica sujeito à decisão do item 7. `app/escala/models.py:824–828` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:72–82` · `app/relatorios/pendencias.py:143–156` |
| `app/escala/tests/test_hpd_art71.py:27–78`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:12–102`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29–91,183–257` e `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:75–183` | Fixar a matriz abaixo no juiz, no save e no quadro. O quadro já consome a mesma lista de violações e projeta o piso 60. As fixtures restauradas servem como teste de regressão. `app/relatorios/pendencias.py:135–156` · `x_aval.txt:1` |

**RED pela regra, com cadastro e resposta esperada**

| Cadastro | Resposta esperada |
|---|---|
| Segunda fixa `08–17`, escalar `12–13`, HPD `12–12:15`, flag falsa | Juiz `15` por janela. Save recusa `15 < 60`. Quadro exibe `Seg, 15, 60`. Variante HPD com `12–13`, escalar vazio e duração `0` dá `60` por janela e passa. `app/escala/models.py:6–21,298–308` · `app/escala/tests/test_hpd_art71.py:27–40` |
| Personalizada `09–18` em duração 60, HPD sem janela. Variante com envelope escalar sintético `06–19` e HPD fixo válido | Primeiro caso passa com 60. Segundo julga só os dias do HPD e passa sem ocorrência `Padrão`. Um override curto de pausa em folga de uma semanal fica fora da guarda. `app/escala/models.py:326–345,824–861` · `app/escala/services/cadastro_tipo.py:63–71,74–86` |
| Padrão trabalhável `07–19`, duração `0`; padrão fixo `08–17` com duas pausas de 30; turno `19–07` com pausa `23:45–00:15` | Respectivamente, recusa e lista `0 < 60`, aceita `30 + 30 = 60`, e recusa e lista `30 < 60`. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13–25` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:63–65` · `app/ponto/juiz_batida.py:162–176` |
| Override fixo sem pausa em `08–12` e em `08–13`, com padrão `12–13` | Ambos têm zero no dia. O de 4 h passa. O de 5 h falha no save com piso 15 e fica fora do quadro de 60. Para os testes de dispensa no piso 60, o resultado positivo depende do fundamento do item 7. `app/escala/models.py:6–21,298–308,582–586` · `app/relatorios/pendencias.py:135–140` |

**Quatro mutantes**

1. Voltar a aceitar a lista do dia só com `len(pausas) > 1`. O override de 15 vira 60 e o RED da segunda falha. `app/ponto/juiz_batida.py:162–176`
2. Omitir `dia` na chamada da guarda. A mesma segunda julgada com o relógio em weekdays distintos tem de continuar dando 15. `app/ponto/juiz_batida.py:147–159` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157–183`
3. Voltar a incluir todos os HPDs e o padrão indiscriminadamente. O padrão sintético da personalizada e a folga semanal passam a produzir ocorrências indevidas. `app/escala/models.py:602–618,824–861`
4. Herdar a janela escalar quando o override fixo retorna vazio. O caso de 5 h passa indevidamente no save. `app/escala/models.py:298–308,335–342` · `app/ponto/juiz_batida.py:169–179`

O aceite pede RED pelo resultado da regra, os quatro mutantes mortos, suíte da cópia e **opus final novo** sobre a cura. Os retornos da tabela foram conferidos em memória com os corpos das funções da c27. Suíte, mutantes executados e efeito em produção: **[nao verificado]**. `CLAUDE.md:22–25,39–42` · `app/docs/LEIS.md:147` · `x_aval.txt:1`

## 12/12 12:33 · sessao 65911f45b6fe · CRON-MORTO-APARECE-1212-1226 · leitura · origem=Code

RESUMO: achado | proximo: selar o RC 1 do elo e publicar as flags no ESTADO e no RELATO | onde: bin/encadeado.sh:102-107

### A. Entrada e alcance

**O elo que chega a executar já passa pelo juiz de morte.** A cópia chama `cron_run.sh` nas duas saídas de execução do `encadeado.sh`, com ou sem `ENC_LOG`. Isso diverge da explicação do anexo para `lavrar_retrato_folha`. A versão efetivamente executada em produção e a causa da falta de flag de 06/12 a 12/12 ficam [nao verificado]. `bin/encadeado.sh:102-107`, `app/config/crons.py:1757-1772`, `x_aval.txt:1`

- **Linha direta, por empresa e RAW do host.** O render da cópia deu **107 linhas envelopadas**: 68 diretas, 24 por empresa e 15 RAW. São **0 linhas** fora do juiz para o comando agendado. Em **3 linhas**, as de `processar_cartorio` para as empresas 2, 3 e 4, o disparo de `encadeado.sh --corrente` vem depois do `;`, fora do envelope da raiz. Cada elo que começa usa o próprio envelope. `app/config/crons.py:17,669-671,1592-1603,2012-2042`, `bin/encadeado.sh:102-107`
- **Elo encadeado e lavra por dia.** São **16 elos declarados e 0 corpos de elo fora do juiz**. Os 16 podem sair antes de executar, por trava, carimbo já existente ou espera vencida. A lavra diária do retrato é um desses elos: uma execução com `emp=-` percorre internamente as empresas visíveis. A lavra do dia de `lavrar_abriu_nao_bateu.sh` entra como RAW e o envelope recebe o status final do script. `app/config/crons.py:317,1643-1932,1982-2002`, `bin/encadeado.sh:71-107`, `app/folha/management/commands/lavrar_retrato_folha.py:48-79`, `bin/lavrar_abriu_nao_bateu.sh:9-24`
- **Os 16 elos** são `apurar_furos_diarios`, `disparar_perguntas_competencia`, `reconciliar_perguntas_orfas`, `lavrar_deslogados`, `lavrar_he_pendente`, `recusar_ponta_pequena`, `vigiar_txt_dominio`, `lavrar_retrato_folha`, `vigiar_pausa_export`, `vigiar_retido_calado`, `vigiar_fio_morto`, `vigiar_carimbo_sem_registro`, `vigiar_ausencia_x_veredito`, `vigia_pareador_celula`, `lavrar_cxr_do_motor` e `selo_leitores_no_mesmo_numero`. O encaixe na origem já existe: o envelope fica **depois** das guardas, na execução real de cada comando. `app/config/crons.py:1643-1932`, `bin/encadeado.sh:82-107`

### B. Censo de escrita e leitura

| Registro | Quem escreve | Quem lê |
|---|---|---|
| `logs/crons_quebrados/<nome>_<empresa>.flag` | `cron_run.sh` faz `touch` após o comando de abertura da pauta retornar com sucesso e `rm` após a recuperação retornar com sucesso. | O próprio `cron_run.sh` consulta a existência para evitar reabrir e para decidir se chama a recuperação. `bin/cron_run.sh:29-36` |
| Pauta `[CRON QUEBRADO]` | `cron_quebrado.Command.handle()` chama `avisar_quebra()` ou `avisar_recuperacao()`. As duas passam pelas portas de escrita de Pauta. | `_vivas(nome, emp)` lê as pautas vivas de TI para deduplicar e fechar. A caixa de Pautas lê pela porta `listar_por_aba()`. `app/core/management/commands/cron_quebrado.py:21-38`, `app/core/services/crons_quebrados.py:51-83`, `app/pautas/views.py:33`, `app/pautas/services.py:334-354` |
| `app/logs/placar.jsonl` | `cron_run.sh` acrescenta uma linha com nome, empresa, início, fim, duração e exit. **O elo que executa já grava essa linha.** | `crons_quebrados()` lê a última corrida por `(nome, empresa)` em 26 h. `placar_code.sh` consome o total de `--contar`. `pipeline_placar.medidos()` lê as corridas, mas monta os esperados só de `CRONS`, então um elo medido pode sair como órfão. `crons_duracao.py` lê as corridas 0 e 2 para medir duração. `bin/cron_run.sh:5-13`, `bin/encadeado.sh:102-107`, `app/core/services/crons_quebrados.py:20-48`, `bin/placar_code.sh:477-482,558`, `app/core/management/commands/pipeline_placar.py:40-83,112-139`, `bin/crons_duracao.py:77-100` |
| `logs/fim/<nome>.<empresa>.<dia>` | `cron_run.sh` grava o instante de fim nos exits 0 e 2. | `encadeado.sh` testa o próprio carimbo diário e os carimbos das empresas do gatilho. `bin/cron_run.sh:15-26`, `bin/encadeado.sh:77-97` |

O **juiz de morte que abre e fecha** é o bloco de topo do script `bin/cron_run.sh:29-36`, sem função nomeada. `crons_quebrados()` é o leitor retrospectivo do placar. O exit do comando é capturado em `RC` e devolvido pelo envelope. A corrente o captura em `_rc`, registra o elo em `_corrente.<raiz>.log` e devolve só **o último não zero**, que pode ser `2` de um elo posterior. É nesse retorno agregado que se perde a identidade da falha. O exit individual já ficou no JSONL. `bin/cron_run.sh:11-13,29-38`, `bin/encadeado.sh:40-68`, `app/core/services/crons_quebrados.py:24-48`

### C. Códigos pela lei escrita

- **0 e 2 recebidos pelo envelope** carimbam o fim e fecham eventual quebra da chave. **Qualquer outro status recebido** abre quebra e deixa o fim sem carimbo. A regra também se aplica a `143` se o filho devolver esse status e o envelope sobreviver. Se o próprio envelope for terminado antes do pós-comando, ele só tem a limpeza da marca em `EXIT`. O comportamento do sinal no caso de produção fica [nao verificado]. `bin/cron_run.sh:8-13,19-38`
- **Dependência pendente no prazo** dá `2` e alarme em log antes de chamar o envelope. **Trava ocupada ou carimbo próprio já presente** dá `0` antes de chamar o envelope. Nenhum desses atalhos abre ou fecha a flag do elo. `bin/encadeado.sh:82-100`
- **Orçamento** determina o prazo da espera. Na cópia, duração ausente levanta no render da corrente, e falha de render ou corrente vazia vira `2` no log da corrente. Um código próprio para “pulo de orçamento” fica [nao verificado]. `app/config/orcamento_cron.py:17-29,32-50`, `app/core/management/commands/crons.py:41-48`, `bin/encadeado.sh:44-53`

### D. A volta e a chave por empresa

Um `0` ou `2` da **mesma chave** chama `--recuperou`, fecha as pautas vivas correspondentes e, se o comando confirmar sucesso, remove a flag. Empresa 2 quebrada e empresa 3 boa ficam separadas no arquivo, na pauta e no placar. Nas **nove execuções de `supra_juiz`**, porém, as três variantes de argumentos de **cada** empresa partilham a chave. Uma variante boa pode fechar a quebra de outra variante da mesma empresa. Já o retrato encadeado tem uma só chave `lavrar_retrato_folha_-` para a execução de frota. `bin/cron_run.sh:29-36`, `app/core/services/crons_quebrados.py:41-47,51-54,76-83`, `app/config/crons.py:649-656,1749-1752`, `bin/encadeado.sh:102-107`

### E. ESTADO

`bin/relato.sh` chama `bin/gerar_estado.py::gerar()`. O gerador hoje lê a fotografia de Disco e a de Fio morto, e o molde ainda não contém a linha de crons. O `--contar` existente lê o **JSONL**, com janela de 26 h, e entrega o início da última corrida. Para `crons quebrados: N (nome, desde)`, o encaixe proposto é junto de Fio morto, lendo as flags ativas do host. O `desde` pode vir do `mtime` da flag original: o primeiro `touch` registra a abertura confirmada, e falhas seguintes deixam a flag existente em paz. Esse horário mede a abertura da flag. Para uma quebra que nunca teve flag, o `desde` fica [nao verificado]. `bin/relato.sh:50-53`, `bin/gerar_estado.py:254-262,321-322,339-365`, `app/core/services/crons_quebrados.py:17,24-48`, `bin/cron_run.sh:29-35`

### F. Topo do RELATO

O escritor canônico é `app/core/esteira_vigia.py`, com trava e troca atômica. `no_topo()` insere o censo. O precedente de **subir, substituir e descer** uma linha automática é `disco_estado.no_topo_disco()`: usa `linhas_do_topo()`, preserva a faixa de censo e as duas linhas do Stop, e insere abaixo delas, dentro do bloco. O bloco acaba na primeira seção `## ` ou no segundo `# RELATO` que encerra o bloco. `app/core/esteira_vigia.py:850-896,919-937`, `bin/disco_estado.py:413-446`, `bin/hook_stop_fila1.py:540-569,585-591`

A forma proposta é **`PAREI: PRODUÇÃO — CRON-VIGIA <nome>/<empresa> desde <data>`**, abaixo da janela, enquanto houver flag com **mais de 24 h**. Validei em memória que essa forma está dentro do bloco, mantém a janela e não estaciona obra, mesmo quando o nome coincide com um item andável. `PAREI: !` e `lei:` podem estacionar a obra nomeada. O turno só volta por essa regra quando há pelo menos um `!` e nenhuma obra despachável. `ESPERANDO:` é outra porta e exige prova de produtor. A volta do cron retira a linha de produção pelo mesmo escritor. `x_aval.txt:1`, `bin/hook_stop_fila1.py:986-1019,1757-1802`, `bin/disco_estado.py:429-446`

### G. Primeiro dia

**Lista e total de crons quebrados hoje: [nao verificado].** A cópia veio sem `logs/` e `app/logs/`. O único nome trazido no anexo é `lavrar_retrato_folha`, com RC 1 relatado de 06/12 a 12/12 e sem flag no relato da sonda. Se continuar saindo 1 pelo envelope e a abertura da pauta retornar com sucesso, aparece no ESTADO no próximo ciclo de publicação. Sobe ao topo quando a flag passar de 24 h. O trecho de 06/12 em diante, sozinho, não fornece um carimbo de abertura. `x_aval.txt:1`, `.gitignore:53`, `app/.gitignore:3`, `bin/cron_run.sh:29-35`, `bin/hasner-relato.timer:6`

### H. Contrato por peça

| Peça | Arquivos de escrita propostos | Aceite |
|---|---|---|
| Prova do elo | Novo `bin/tests/test_cron_vigia_elo.sh` | Exercitar `--corrente` com carimbos válidos e envelope real em fixture. Elo com RC 1 deixa JSONL, flag e pedido de pauta, com carimbo de fim ausente. Nova falha preserva o `desde`. Volta com 0 ou 2 fecha a mesma chave. `bin/encadeado.sh:44-68,82-107`, `bin/cron_run.sh:11-38` |
| ESTADO | `bin/gerar_estado.py` e novo `bin/crons_quebrados_estado.py` | Um leitor de flags para os dois consumidores. ESTADO imprime `crons quebrados: N (nome, desde)`, com empresa quando houver. Flag antiga segue visível enquanto existir. `bin/gerar_estado.py:254-262,355-365`, `bin/cron_run.sh:29-35` |
| RELATO | `bin/relato.sh`, `bin/disco_estado.py` e novo `bin/tests/test_cron_vigia_topo.py` | Reusar a operação de atualização do topo do Disco, com marcador próprio e a mesma trava. Inserir ao passar de 24 h, atualizar sem duplicar e retirar na recuperação. Preservar faixa, janela e linhas de outras obras. `bin/relato.sh:41-53`, `bin/disco_estado.py:413-446`, `bin/hook_stop_fila1.py:540-569` |

**RED e quatro mutantes.** Na base, o cenário do RC 1 já tem caminho para acender a flag. O RED da obra deve exigir que **essa mesma flag** apareça no ESTADO e, depois das 24 h, no topo. Os quatro mutantes propostos são: **1.** executar o elo direto, pulando o envelope. **2.** tratar RC 2 como morte. **3.** tirar a empresa da chave. **4.** inserir o aviso acima da janela do Stop. Os selos completos e os mutantes não foram executados nesta leitura. `bin/encadeado.sh:102-107`, `bin/cron_run.sh:22-38`, `bin/gerar_estado.py:355-365`, `bin/disco_estado.py:429-446`

**Wrapper e arquivos comuns.** `bin/hook_stop_fila1.py`, `bin/disjuntor.py` e `bin/deploy.sh` estão na `JUIZ-FECHADA`. Um selo em `bin/tests/` que nomeie o hook também entra, inclusive pela versão da base. Isso alcança `test_disco_estado.sh`, `test_parei_estaciona_so_a_obra.sh` e o selo proposto do topo se chamar o hook pelo nome. `app/config/crons.py` é fechado pela tag `p_crons`. A grade, `bin/encadeado.sh`, `app/config/orcamento_cron.py` e `test_furo_encadeado_ao_cartorio.sh` são pontos comuns com CRON-NAO-CABE. O contrato de carimbos também é comum à CRON-15-FIM-B. `bin/cron_run.sh` é comum a DEPLOY-ESPERA-CRON. `bin/gerar_estado.py` e `bin/relato.sh` já estão previstos na VIGIA-ORFAS-NO-ESTADO. Os arquivos de RETRATO-CAI-NO-LINK ficam [nao verificado]. `bin/codex_pergunta.sh:273-302,347-357`, `bin/tests/test_disco_estado.sh:29-32`, `bin/tests/test_parei_estaciona_so_a_obra.sh:313-322`, `app/docs/RELATO.md:490,1654-1656`, `app/docs/BACKLOG.md:877,2176`, `app/docs/TICKETS.md:1164`, `x_aval.txt:1`

## 12/12 12:32 · sessao a2cc09eb5ecd · CRON-15-PRAZO-1412 · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e pelo opus verificador | onde: app/core/tests/marca_cron15.py:30

O aval `CRON-DECIDE-1212-1225` está no cabeçalho e na constante. A marca vale durante todo o dia **14/12/2026 em Brasília** e vence em **15/12 às 00:00:00**. O diff contém os dois arquivos do selo. [app/core/tests/marca_cron15.py:8](/home/ronald/wt-codex-cron-15-prazo-1412-122330/app/core/tests/marca_cron15.py:8) · [app/core/tests/test_marca_cron15.py:119](/home/ronald/wt-codex-cron-15-prazo-1412-122330/app/core/tests/test_marca_cron15.py:119)

**RED-CERTO local.** Com os testes atualizados e o prazo da base em 12/12, os seis testes de prazo falharam nas asserções: a data literal divergiu e a marca já estava expirada nos casos que exigiam vigência. Com a correção, passaram nove testes, incluindo os controles da lista, da causa e do item de fila. Usei `unittest` com `SimpleTestCase` substituído em memória porque `django.test` estava indisponível. A suíte Django fica [nao verificado]. `app/core/tests/test_marca_cron15.py:51,70,76,93,100,115,119,125,140`

### Conversão dos instantes

Cada literal recebe `172_800 × 1_000_000_000 = 172_800_000_000_000 ns`. A divisão por `1_000_000_000` dá os segundos do epoch e o resto dá os nove dígitos da fração. Para Brasília nessas datas, subtraem-se `10_800 s` da hora UTC. `app/core/tests/marca_cron15.py:55,58`

| Linha em `app/core/tests/test_marca_cron15.py` | ns anterior | ns com +2 dias | UTC em 15/12/2026 | Brasília |
|---|---:|---:|---|---|
| 116 | `1_797_123_600_000_000_000` | `1_797_296_400_000_000_000` | `01:00:00.000000000` | `14/12 22:00:00.000000000` |
| 120, 141 | `1_797_130_799_000_000_000` | `1_797_303_599_000_000_000` | `02:59:59.000000000` | `14/12 23:59:59.000000000` |
| 128 | `1_797_130_799_999_999_999` | `1_797_303_599_999_999_999` | `02:59:59.999999999` | `14/12 23:59:59.999999999` |
| 129 | `1_797_130_799_999_999_000` | `1_797_303_599_999_999_000` | `02:59:59.999999000` | `14/12 23:59:59.999999000` |
| 130 | `1_797_130_799_999_999_762` | `1_797_303_599_999_999_762` | `02:59:59.999999762` | `14/12 23:59:59.999999762` |
| 131 | `1_797_130_799_999_999_523` | `1_797_303_599_999_999_523` | `02:59:59.999999523` | `14/12 23:59:59.999999523` |
| 122, 132, 151 | `1_797_130_800_000_000_000` | `1_797_303_600_000_000_000` | `03:00:00.000000000` | `15/12 00:00:00.000000000` |

### Mutantes executados em memória

**13/12.** Antecipa o vencimento. `test_RED_a_marca_vence_a_meia_noite_de_brasilia` morre no `assertTrue` de 14/12 às 23:59:59. Os seis testes de prazo falharam. `app/core/tests/test_marca_cron15.py:121`

```diff
--- a/app/core/tests/marca_cron15.py
+++ b/app/core/tests/marca_cron15.py
@@ -29,3 +29,3 @@
 
-PRAZO = datetime.date(2026, 12, 14)     # CRON-15-PRAZO-1412 (aval Ronald CRON-DECIDE-1212-1225, 12/12; era 12/12 pelo CRON-15-PRAZO-1212)
+PRAZO = datetime.date(2026, 12, 13)     # CRON-15-PRAZO-1412 (aval Ronald CRON-DECIDE-1212-1225, 12/12; era 12/12 pelo CRON-15-PRAZO-1212)
 ITEM_DE_FILA = 'CRON-NAO-CABE-SOMBRA-87-MIN'
```

**15/12.** Estende a marca pela virada. `test_RED_a_marca_vence_a_meia_noite_de_brasilia` morre no `assertFalse` de 15/12 às 00:00:00. Cinco dos seis testes de prazo falharam. `app/core/tests/test_marca_cron15.py:123`

```diff
--- a/app/core/tests/marca_cron15.py
+++ b/app/core/tests/marca_cron15.py
@@ -29,3 +29,3 @@
 
-PRAZO = datetime.date(2026, 12, 14)     # CRON-15-PRAZO-1412 (aval Ronald CRON-DECIDE-1212-1225, 12/12; era 12/12 pelo CRON-15-PRAZO-1212)
+PRAZO = datetime.date(2026, 12, 15)     # CRON-15-PRAZO-1412 (aval Ronald CRON-DECIDE-1212-1225, 12/12; era 12/12 pelo CRON-15-PRAZO-1212)
 ITEM_DE_FILA = 'CRON-NAO-CABE-SOMBRA-87-MIN'
```

### Referências ao prazo antigo encontradas com `git grep`

- `app/docs/BACKLOG.md:876,2414,2415`
- `app/docs/PROMPTS.md:3524,3530,3531`
- `app/docs/RELATO.md:854,1357,1358,1941,2587,2605,2648,2649,2657,2665,2729,2744,2832,2846`

O literal `datetime.date(2026, 12, 12)` também aparece como data de fixture em `app/chamados/tests/test_jv1_volta3_municipio_e_quem_chegou.py:18`, `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:36`, `app/ponto/tests/test_a2_precedencia.py:82`, `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:36`, `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:39` e `app/ponto/tests/test_precedencia_vinculo_encerrado.py:76`.

## 12/12 12:29 · sessao 0e42744017ad · RETRATO-CAI-NO-LINK · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o RED, a suíte e os quatro mutantes na régua | onde: app/folha/tests/test_retrato_destinos_no_core.py:62

O diff está na cópia. O C19 publica o destino em JSON, e `link_do_endereco` usa o `href` lavrado ou resolve a rota na apresentação. A deduplicação usa rota, argumentos e consulta normalizados e preserva a exceção do calendário de férias. A sonda usa a mesma projeção de estados da gaveta e retorna antes de montar os botões. `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1154`, `app/chamados/services/tarefa_do_dia.py:1175`, `app/folha/retrato_folha.py:1037`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.

O acervo tem testes para endereço com `href`, `destino` estruturado e referências `tela/id`. As referências `tela/id` são a forma sem rota. O leitor recupera a rota pela tabela do motivo. Outros formatos no banco **[nao verificado]**. `app/chamados/services/tarefa_do_dia.py:1099`, `app/folha/tests/test_retrato_destinos_no_core.py:160`, `app/folha/tests/test_retrato_destinos_no_core.py:173`, `app/folha/tests/test_retrato_destinos_no_core.py:187`.

### Verificação e testes a rodar [nao verificado]

- **RED da lavra.** Escrito antes da cura, com foto anterior na mesma chave, retenção `furo_espelho` e formulário da Central disponível. A tentativa local parou ao importar `django.contrib`. O `NoReverseMatch` da base, a execução Django com a cura e a morte dos mutantes seguem **[nao verificado]**. `app/folha/tests/test_retrato_destinos_no_core.py:11`, `app/folha/tests/test_retrato_destinos_no_core.py:54`, `app/folha/tests/test_retrato_destinos_no_core.py:62`.
- **Regressão local.** A OS6 sem banco teve 104 aprovados e 4 pulados. O recorte E3 adicional teve 112 aprovados e um erro de importação de `django.db`. O recorte final C11/C14 com o teste migrado para a saída de apresentação teve 38 aprovados. `app/folha/tests/test_os6_botao_do_dia_c2.py:336`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:285`, `app/chamados/tests/test_e3_r3_c11_sem_banco.py:25`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:1`.
- **Na régua do Code.** Rodar `folha.tests.test_retrato_destinos_no_core` inteiro na base com os testes, na cura e com cada mutante aplicável. O módulo cobre lavra, sonda, acervo, chave, todas as ofertas e os oito `href`s literais da gaveta sob `config.urls`. No teste da UI, o dublê de importação cobre `tenant_ask`; a resolução usa o URLconf real. Depois, rodar a suíte da cópia, incluindo `folha.tests.test_retrato_porta_pelo_motivo`, `folha.tests.test_retrato_portas_ferias_com_batida`, `folha.tests.test_retrato_folha_contador`, `colaboradores.tests.test_retrato_no_drawer` e `chamados.tests.test_e3_portas_tarefa`. `app/folha/tests/test_retrato_destinos_no_core.py:62`, `app/folha/tests/test_retrato_destinos_no_core.py:91`, `app/folha/tests/test_retrato_destinos_no_core.py:136`, `app/folha/tests/test_retrato_destinos_no_core.py:211`, `bin/suite.sh:28`, `app/docs/LEIS.md:147`.

### Reversão depois de uma foto nova

A foto nova fica gravada. No código revertido, o leitor de endereços lavrados repassa o registro como veio, e a chave antiga acessa `destino['href']`. Uma leitura que chegue a esse endereço pode cair com `KeyError: 'href'`. A gaveta diária com contexto vivo recalcula o destino vigente e pode continuar exibindo o botão. A próxima lavra revertida no core volta a cair antes da gravação quando alcançar uma oferta da Central. Efeito em produção **[nao verificado]**. `6d4b3f39324760a49e807bc0cf0fb11d814a53e9:app/chamados/services/tarefa_do_dia.py:913`, `6d4b3f39324760a49e807bc0cf0fb11d814a53e9:app/chamados/services/tarefa_do_dia.py:1101`, `6d4b3f39324760a49e807bc0cf0fb11d814a53e9:app/chamados/services/tarefa_do_dia.py:1164`, `app/folha/portas_retencao.py:247`, `app/folha/management/commands/lavrar_retrato_folha.py:65`.

### Mutantes

Os quatro patches passaram em `git apply --check` sobre o diff entregue. A execução dos testes mutados segue **[nao verificado]**. `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1154`, `app/chamados/services/tarefa_do_dia.py:1175`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.

**M1. Recoloca `href` na publicação.** Deve derrubar `test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` com `NoReverseMatch` antes da gravação. Também alcança o teste de classe, os leitores que reconstroem destinos no core e a publicação que alimenta os oito casos da UI. `app/folha/tests/test_retrato_destinos_no_core.py:62`, `app/folha/tests/test_retrato_destinos_no_core.py:136`, `app/folha/tests/test_retrato_destinos_no_core.py:173`, `app/folha/tests/test_retrato_destinos_no_core.py:187`, `app/folha/tests/test_retrato_destinos_no_core.py:211`.

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -911,6 +911,7 @@
     endereco = dict(destino, args=list(destino.get('args', ())), consulta=consulta,
                     data=str(dia) if dia is not None else None)
     endereco.pop('href', None)
+    endereco['href'] = _href_do_endereco(endereco)
     return endereco
 
 
```

**M2. Ignora o `href` antigo.** Deve derrubar `test_RED_endereco_com_href_lavrado_e_lido_sem_resolver_a_rota` ao tentar resolver a rota no core em vez de entregar o prefixo lavrado. `app/folha/tests/test_retrato_destinos_no_core.py:160`.

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1152,9 +1152,6 @@
 
 
 def _href_do_endereco(destino):
-    if 'href' in destino:
-        return destino['href']
-
     from urllib.parse import urlencode
 
     from django.urls import reverse
```

**M3. Retira a consulta da chave.** Deve derrubar `test_RED_chave_iguala_formatos_e_distingue_a_consulta` porque `somente_decisao=0` e `somente_decisao=1` passam a ter a mesma chave. `app/folha/tests/test_retrato_destinos_no_core.py:199`.

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1178,8 +1178,7 @@
     if motivo == 'ferias_com_batida' and destino['tela'] in ('resolver_dia', 'retratar_marcacao'):
         data = None
     args = tuple(str(valor) for valor in destino.get('args', ()))
-    consulta = tuple(sorted((str(chave), str(valor)) for chave, valor in destino.get('consulta', {}).items()))
-    return str(data) if data is not None else None, str(destino['rota']), args, consulta
+    return str(data) if data is not None else None, str(destino['rota']), args
 
 
 def porta_da_tarefa(tarefa):
```

**M4. Faz a sonda montar botões.** Deve derrubar `test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta` com `NoReverseMatch` quando o estado `com_botao` chegar à formatação. `app/folha/tests/test_retrato_destinos_no_core.py:91`.

```diff
diff --git a/app/folha/management/commands/sondar_botoes_do_retrato.py b/app/folha/management/commands/sondar_botoes_do_retrato.py
--- a/app/folha/management/commands/sondar_botoes_do_retrato.py
+++ b/app/folha/management/commands/sondar_botoes_do_retrato.py
@@ -67,7 +67,7 @@
                 if colab is None or colab.empresa_id != retrato.empresa_id:
                     continue
                 _, dias = portas_e_dias_da_linha(linha, colab=colab, agora=agora,
-                                                 usuario=usuario, pode_abrir=pode_abrir, somente_estados=True)
+                                                 usuario=usuario, pode_abrir=pode_abrir)
                 dias_lidos.update({(cid, data): dia for data, dia in dias.items()})
             dias_gravados = dict(dias_lidos)
             nao_lidos = universo - dias_lidos.keys()
```

## 12/12 12:28 · sessao c8f610b4a68b · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir o DSR da herança e rodar a suite | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

Pacotes 1, 2 e 4 gravados em 16 arquivos de teste. O ensaio em memória, com dublês de Django e ORM, passou em **54 de 55 métodos**. O método de herança falhou na asserção original de DSR nos dois subcasos. O Ruff 0.17.4 local passou e reproduziu F821 ao retirar o import. A suite com banco e a certificação por Code e opus ficam **[nao verificado]**. (`app/ponto/tests/test_ramo2_heranca_vao.py:515`, `app/ponto/tests/test_ramo2b_c2u_export.py:4`, `app/core/tests/test_contract_esmeril.py:22`, `app/requirements.txt:34`)

| Pacote | Arquivo | Mudança e mutante que volta a falhar |
|---|---|---|
| 1 | `app/ponto/tests/test_atraso_cross_midnight.py:16` | `_TE` declara `False`. Retirar a flag devolve os dois `AttributeError`. |
| 1 | `app/ponto/tests/test_factory_e_turno_partido_noturno.py:28` | O dublê declara `True` no cenário de pausa cumprida. Retirar a flag devolve `AttributeError`. |
| 1 | `app/ponto/tests/test_motor_comercial_dia_do_turno.py:36` | `TE` declara `False`. Retirar a flag derruba também o controle de meia-noite que importa esse `TE`. (`app/ponto/tests/test_turno_meia_noite_comercial.py:22`) |
| 1 | `app/ponto/tests/test_motor_partido_dia_do_turno.py:40` | `TE` declara `False` e cada célula recebe a data da própria chave. Retirar a flag restaura `AttributeError`. (`app/ponto/tests/test_motor_partido_dia_do_turno.py:114`) |
| 1 | `app/ponto/tests/test_regua_excedente.py:34` | Os três `TE` declaram `False`. Retirar as declarações restaura os cinco erros da régua. (`app/ponto/tests/test_regua_excedente.py:99`, `app/ponto/tests/test_regua_excedente.py:128`) |
| 1 | `app/ponto/tests/test_tolerancia_he.py:22` | `TE` declara `False`. Retirar a flag restaura os dois erros da tolerância semanal. |
| 1 | `app/ponto/tests/test_motor_pareia_pelo_dna.py:24` | `_Stub` declara `True` e `_dna` recebe a data da chave. Retirar a flag ou a data restaura o `AttributeError` correspondente. (`app/ponto/tests/test_motor_pareia_pelo_dna.py:64`, `app/ponto/juiz_batida.py:266`) |
| 2 | `app/ponto/tests/test_ramo2b_c2u_export.py:4` | Import restaurado. Retirá-lo reproduz `NameError` e F821. |
| 2 | `app/chamados/tests/test_e4c_f5_duble_conforme.py:26` | O contador confirmou 144. Suprimir a asserção de chamadas à autoridade produz 143 e derruba o selo. (`app/chamados/tests/test_e3_degrau_dono_e_porta.py:828`) |
| 2 | `app/ponto/tests/test_par_pelo_turno_p25.py:170` | Valores preservados. O mock exige vínculo e cache do ato. Omitir os argumentos ou passar uma cópia do cache derruba o teste. |
| 2 | `app/ponto/tests/test_par_pelo_turno_p27.py:49` | Valores preservados. O mock exige `vinculo=None` e o cache. Omitir os argumentos derruba o teste. |
| 4 | `app/ponto/tests/test_a6_12x36_tolerancia.py:36` | A chamada informa o dia e o dublê declara a flag. Omitir o dia zera os 11 min de HE. Retirar a tolerância faz o controle de 10 min pagar HE. (`app/ponto/tests/test_a6_12x36_tolerancia.py:40`) |
| 4 | `app/ponto/tests/test_plantao_he_8a_hora.py:38` | A chamada informa o dia de início. Omiti-lo zera a HE esperada de `1.440 − 480 = 960 min`. (`app/ponto/tests/test_plantao_he_8a_hora.py:30`) |
| 4 | `app/ponto/tests/test_plantao_he_distribuicao.py:28` | A chamada informa o dia de início. Omiti-lo zera a HE50 de 120 min. As duas expectativas, 120 e 840, foram preservadas. (`app/ponto/tests/test_plantao_he_distribuicao.py:29`) |
| 4 | `app/ponto/tests/test_ramo2_heranca_vao.py:509` | Previsto por data, com prova das duas consultas ao dia herdado. Consultar pelo dia civil da cauda derruba sua HE de 120 para 0 min. O DSR segue aberto. |
| 4 | `app/ponto/tests/test_ramo2b_c2t_escopo.py:54` | Mesmo par efetivo de 19h–21h e mesma pausa de 20h–20h15. Com 15 min publicados, `120 − 15 = 105` trabalhados. Com zero publicado, `120 − 0 = 120`. Rededuzir pela geometria produz `105/0` no controle de `120/0`. (`app/docs/LEIS.md:113`, `app/ponto/calculador/periodo.py:746`) |

**Aberto na peça.** Na herança, os pares de 20h–00h e 01h–05h têm 240 min cada. Ambos consultam o previsto de 120 min do dia herdado e recebem 120 min de HE. Na janela do teste, a soma de 240 min, com um dia trabalhado e um de repouso, produz **4 h de DSR**. A expectativa original de **2 h** segue vermelha nos dois subcasos. (`app/ponto/tests/test_ramo2_heranca_vao.py:501`, `app/ponto/motor_calculo_v2.py:3231`, `app/ponto/motor_calculo_v2.py:3014`, `app/docs/LEIS.md:117`)

Os demais vermelhos da p34 ficam **[nao verificado]** nesta rodada.

## 12/12 12:25 · sessao 062fd5a5edcd · LIMPEZA-2-ALARME-1212-0850 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: corrigir a leitura do comando inicial e do comando do runner, com RED nas duas fontes | onde: bin/tests/test_fabricante_seco.sh:180–212

O blob do selo confere com o patch c7. Em memória, as 33 fixtures deram zero falhas. Repondo o veto textual da c6 no mesmo ensaio, apareceram 12 falhas. A identidade Git do commit e a suíte integral ficam [nao verificado]. O ensaio substituiu as duas leituras por dados em memória, pois o selo integral cria e apaga temporários. `x_diff_c6_c7.patch:2–5`, `x_entrega_c7.md:5–7`, `bin/tests/test_fabricante_seco.sh:82–86,129–135,238–346`

## BLOQUEIO

1. **O runner executa um comando que o selo pode truncar.** `*/5 * * * * /x/bin/cron_run.sh exemplo - sh /x/bin/alarme_sem_fatia.sh` passa nas duas fontes. O selo testa apenas `sh`, o terceiro argumento. O runner junta todos os argumentos depois de `exemplo -` e entrega `sh /x/bin/alarme_sem_fatia.sh` ao Bash. A c6 acusava a menção. O render atual sempre põe o comando inteiro entre aspas simples. `bin/tests/test_fabricante_seco.sh:201–212,215–229`, `bin/cron_run.sh:4–11`, `app/config/crons.py:1629–1632`, `x_ver_c6.md:13`
2. **O selo pode errar o executável inicial.** `*/5 * * * * sh "/x/bin/"alarme_sem_fatia.sh` passa nas duas fontes. O shell entrega um único caminho a `sh`, e o selo o divide em dois tokens. No sentido inverso, com `X="/bin/echo /x/bin/alarme_sem_fatia.sh"` na linha 1, a linha 2 `*/5 * * * * $X` dá RED nas duas fontes. Ela só imprime o caminho, como confirmei com `/bin/sh`. O selo pega o basename do valor inteiro de `X` e o toma pelo executável. `bin/tests/test_fabricante_seco.sh:170–209,215–229`

## Contrato do LAÇO

| Item | Estado | Evidência |
|---|---|---|
| 1. Só cron e registro da redução | **Parcial** | `crontab -l` e `render()` entram no mesmo veto. A varredura de `bin/`, o AST, o tratamento de heredocs e suas fixtures saíram. Registro no RELATO antes do despacho [nao verificado]. `x_laco_c6.md:40`, `x_diff_c6_c7.patch:5`, `bin/tests/test_fabricante_seco.sh:215–265,291–303` |
| 2. Cinco chamadas RED | **Cumprido** | Direta, `sh`, `sh -e`, `env -i sh` e `python3` dão RED nas duas fontes nos formatos enumerados. `x_laco_c6.md:41`, `bin/tests/test_fabricante_seco.sh:297–313` |
| 3. Runner e variáveis | **Parcial** | A canônica e as duas formas de variável enumeradas dão RED nas duas fontes. Na variável da agenda, acusa só a linha 2. O runner com o comando em vários argumentos escapa. `x_laco_c6.md:42`, `bin/tests/test_fabricante_seco.sh:210–211,294,310–318`, `bin/cron_run.sh:4–11` |
| 4. Linhas inocentes verdes | **Parcial** | Vazio/comentário, as duas atribuições sem execução, os dois `echo` literais e o runner com `true` passam. A impressão via `$X` ainda reprova. `x_laco_c6.md:43`, `bin/tests/test_fabricante_seco.sh:180–183,221–229,320–328` |
| 5. Falhas de leitura | **Cumprido** | Render `rc=6` dá RED. Host `rc=7` dá AVISO no padrão e RED no exigido. Host legível com a canônica dá RED nos dois modos. `x_laco_c6.md:44`, `bin/tests/test_fabricante_seco.sh:238–262,333–346` |
| 6. Provas migradas | **Cumprido** | O delta preserva reimpressão sem carimbo, `cadeia.done` com `rc=0` e com `rc=1`, as duas origens isoladas de `dur_s` e as provas de PARADA. O anexo do host mostra os três resultados de `--estado`. Nova execução de `dur_s` e PARADA [nao verificado]. `x_diff_c6_c7.patch:5`, `bin/tests/test_fabricante_seco.sh:137–158`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88–97`, `bin/tests/test_parei_estaciona_so_a_obra.sh:220–271`, `x_selo_host.log:4–6` |
| 7. Fila e registros do marco | **Parcial** | As ampliações ficaram fora do delta. O279, ticket, nota do aval e atualização da pendência após D1 ficam para o marco. Conclusão desses registros [nao verificado]. `x_laco_c6.md:46`, `app/docs/BACKLOG.md:1749`, `app/docs/TICKETS.md:611`, `app/docs/PROMPTS.md:3613`, `app/docs/PENDENTES_RONALD.json:507–514` |
| 8. Encerramento e pouso | **Aberto** | Há RED discriminante e fixtures verdes, com dois bloqueios no veto. Bateria da candidata, aceite real em modo `1`, backup, D1 com uma única remoção, inteira, Ruff e comboio [nao verificado]. `x_laco_c6.md:47`, `x_entrega_c7.md:5–7,16`, `x_selo_host.log:7–9`, `bin/crons.sh:25–30`, `bin/volta_intermediaria.sh:24–32,44–51` |

## Mutantes que sobreviveram às 33 fixtures

| Regra | Mutante sobrevivente | Onde |
|---|---|---|
| Chamada direta | Deixar passar `alarme_sessao_ociosa.py` direto sem `--push`. | `bin/tests/test_fabricante_seco.sh:206–212,294,304–313` |
| Interpretadores e `-e` | Aceitar só `sh` entre os shells, ou aceitar `-e` só com `sh`. Remover `python` e manter `python3`. | `bin/tests/test_fabricante_seco.sh:168–169,206–209,306–309` |
| `env -i` | Desembrulhar apenas quando o próximo token é `sh`. | `bin/tests/test_fabricante_seco.sh:203–205,308` |
| Runner | Inspecionar o comando só quando o rótulo é o nome de um alarme. | `bin/tests/test_fabricante_seco.sh:210–211,294,310,325–326` |
| Variáveis | Resolver só `"$X"`, ou ignorar a variável da agenda na chamada direta. Vazar a tabela de variáveis do host para o render também sobrevive. | `bin/tests/test_fabricante_seco.sh:170–182,194–198,215–228,311–318` |
| Linhas inocentes | Dar RED em comentário que só menciona o `.sh`, atribuição sem uso ou `echo` que menciona o `.py`, ou log terminado em `alarme_sessao_ociosa.log`. | `bin/tests/test_fabricante_seco.sh:320–328` |
| Leitura e diagnósticos | Suprimir o RED de falha do render no modo exigido, descartar o render quando o host é ilegível, dar RED no padrão para falhas do host com rc diferente de `7`, ou emitir só o primeiro diagnóstico quando há duas ocorrências. | `bin/tests/test_fabricante_seco.sh:238–262,297–346` |

## FILA e efeito do host

- **Forma fora do recorte que existe hoje.** O comando `cd /copia && sh ./alarme_sem_fatia.sh` dentro de `cron_run.sh` passa nas duas fontes, assim como `bash -c 'sh ./alarme_sem_fatia.sh'`. O `cd … && …` existe no render de `noturno.py` e é gerado para entradas com `cwd`. Renderizei 104 entradas, todas com `cron_run.sh` e zero menções aos dois alarmes. `bin/crons.sh` compara ou instala esse render. Cobertura geral de chamadas, inclusive `bin/`, prova de fatia viva, contrato de stdout, B3/disco e provas do RELATO seguem na fila. `bin/tests/test_fabricante_seco.sh:160,201–229`, `app/config/crons.py:639–640,1629–1632,2024–2041,2104–2105`, `bin/crons.sh:18–30`, `x_laco_c6.md:46`
- **O selo muda de rc conforme o host.** Com as demais provas verdes, host legível e limpo dá `0`. A linha canônica legível dá `1` nos dois modos. Host ilegível dá AVISO e `0` no padrão, RED e `1` com `FABRICANTE_SECO_EXIGIR_CRONTAB=1`. Falha do render dá `1` em ambos. O anexo registrou `rc=1` pela linha 6 antiga, cuja retirada está prevista para o pouso. Modo usado no anexo, estado atual do host e D1 [nao verificado]. `bin/tests/test_fabricante_seco.sh:238–262,333–353`, `x_selo_host.log:7–9`, `x_laco_c6.md:47`
- **Régua e pre-push.** Se chegar ao laço dos selos, a régua propaga o vermelho como `rc=1` e segue quando o selo retorna `0` com AVISO. `JA VERDE` pode sair antes do laço. Os pre-push versionados não executam este selo, então o rc dele não entra diretamente no rc do push. O hook instalado no host fica [nao verificado]. `bin/regua.sh:84–95,134–145`, `bin/pre-push.sh:9–26,65–74,159–200`, `app/core/hooks/pre-push.sh:5–28,54–89`, `bin/hooks.sh:9–11,63–71`

## 12/12 12:23 · sessao a34add836e9f · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 60 | proximo: limitar a p35 às correções decididas, devolver a leitura da flag à obra INTERVALO e certificar o comboio | onde: app/docs/LEIS.md:147

Os 60 são métodos vermelhos da p34, conforme o anexo. Os valores abaixo são de ensaio ou contas da regra escrita. P35 verde, diferença no TXT e impacto na folha real estão [nao verificado]. `x_laco_p34.md:3` · `app/docs/LEIS.md:61` · `app/docs/LEIS.md:154`

### 1. Férias F1/F1s

**Se a marca entrou e o motor julgou a ponta, a tela publica `[('depois', 120)]`.** A L-097 manda que a ponta “aparece riscado e vira pendencia”, e a L-002 manda a tela ler a mesma autoridade. O espelho já projeta a ponta publicada. A L-030 e o aval BO-0611-05-POUSO conservam o 403 de F1s na entrada da API. O teste F1s primeiro prova o 403, depois planta a marca e compara a apuração. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:78` · `app/docs/LEIS.md:115` · `app/docs/PROMPTS.md:2066` · `app/ponto/services/espelho.py:484` · `app/ponto/services/espelho.py:788` · `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:669`

**Sítio: teste.** Atualizar `MEDIDO['F1'][True]` nas duas cascas. A divergência visível é a pendência de 120 min, com **8 h pagas e zero HE50/HE100** no ensaio. A L-089 delimita o efeito da ausência aos dias previstos. A escolha entre hora e abono segue aberta no BACKLOG, e o aval do Retrato encaminha a retenção à porta competente “sem decidir pagamento”. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:157` · `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:675` · `app/docs/LEIS.md:121` · `app/docs/BACKLOG.md:2575` · `app/docs/PROMPTS.md:3216` · `app/docs/PROMPTS.md:3222`

### 2. P17 — `{}` e `None` no C9

**A lei escrita deixa a equivalência em aberto.** A L-020 protege o DNA da célula existente. A L-084 exige confrontar o dia declarado. O V6(b) transforma o teto da jornada em sinalização, mas deixa em aberto o significado dos dois argumentos. A própria L-097 explicita `{}` versus `None` para **consulta de decisões de HE**, outro argumento. O teste P17 espera C9 com `None`, ausência de C9 com `{}` ou célula explicitamente sem bordas, e C9 com mapa que só contém o dia seguinte. Isso documenta a expectativa do teste. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:115` · `app/docs/LEIS.md:116` · `app/docs/PROMPTS.md:2852` · `app/ponto/tests/test_par_pelo_turno_p17.py:26`

**Sítio: produção, onde nasce a divergência.** `_bordas_do_dia` entrega as bordas gerais nos dois casos. As três portas sem célula também carimbam C9 no recibo. O par continua fechado com **540 min** no teste mensal. O que muda no ensaio é o carimbo contra o teto de **480 min**. Qual gabarito adotar para o literal `{}` e qual seria o delta de folha estão [nao verificado]. `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1543` · `app/ponto/tests/test_par_pelo_turno_p17.py:35` · `app/ponto/tests/test_par_pelo_turno_p17.py:49` · `app/ponto/tests/test_par_pelo_turno_p17.py:66`

### 3. P30 — folga e entrada às 00:30

- **Folga de 21/11: par fechado, C9 ausente.** “PONTUALIDADE SO CONTRA O DIA DECLARADO” e o “teto previsto+4h” exigem bordas pertinentes ao dia. A previsão de 20/11 só declara 20/11. **Produção:** corrigir a fonte das bordas usadas no C9. Sai o carimbo indevido de **1.020 min contra 960 min**. O controle do dia efetivamente previsto sem célula conserva esse C9. A folga volta ao tratamento regular, sem a retenção de HE específica do C9. O valor resultante em folha está [nao verificado]. `app/docs/LEIS.md:116` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1567` · `app/ponto/motor_calculo_v2.py:1587` · `app/ponto/tests/test_par_pelo_turno_p30.py:79` · `app/ponto/tests/test_par_pelo_turno_p30.py:89`
- **Entrada às 00:30: jornada de 20/11 nas duas consultas.** A véspera está prevista das 19:00 às 07:00 e a L-085 diz que “A JORNADA PERTENCE AO DIA DE INICIO”. **Produção:** `_turnos_do_juiz` precisa receber a previsão da véspera mesmo quando `data_ini` é 21/11. Hoje o intervalo de carga inclui a véspera, mas o filtro dos previstos a exclui. **Teste:** esperar 20/11 nos dois recortes. O par tem **390 min brutos** atribuídos a 20/11, dia de referência para feriado, semana e DSR. O valor pago está [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/CORTES.md:337` · `app/ponto/motor_calculo_v2.py:1002` · `app/ponto/tests/test_par_pelo_turno_p30.py:67`

### 4. P1 — chave ausente com template noturno

**O teste descreve uma célula sem marcos e fornece um mapa sem a chave de 20/11.** A L-020 decide o caso da célula existente. Para a chave ausente, a L-085 e o corte COL200 exigem um marco previsto da véspera, mas deixam em aberto se o template genérico, sozinho, declara essa véspera. O corte RAMO2-LEI-A manda herdar os **240 + 300 min** no caso de feriado. O ensaio usa `feriados=()`. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:117` · `app/docs/CORTES.md:337` · `app/docs/CORTES.md:658` · `app/ponto/tests/test_par_pelo_turno_p1.py:394`

**Sítio: teste** para a figura que ele alega. Declarar a célula sem bordas em 20/11 e conferir **240 min em 20/11 e 300 min em 21/11**. Para o mapa como escrito, o efeito vem de `_vespera` em produção, que consulta as bordas gerais e move os **300 min de 21/11 para 20/11**, com **540 min brutos** no total. O gabarito da chave ausente e o efeito por rubrica em folha estão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p1.py:399` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1275` · `app/ponto/turnos.py:1589`

### 5. O272b — aviso de 120 min

**O aviso deve mostrar 120 min**, de 05:00 a 07:00. A L-097 manda listar a chegada acima do teto de 60 min. O corte da janela exige `efetivo_entrada <= efetivo_saida` e `fora_janela <= duracao bruta`. O O272 recorta a pausa à janela efetiva. **Produção:** em `_entrada_efetiva`, preservar a distância apurada para `_acusa_cadastro_x_realidade` e limitar o recorte do primeiro fragmento a **60 min**. A asserção de folha já passou no ensaio com **720 trabalhados, 0 de pausa descontada, 60 de intra indenizada e 0 de HE**. `app/docs/LEIS.md:115` · `app/docs/CORTES.md:654` · `app/docs/PROMPTS.md:1224` · `app/ponto/motor_calculo_v2.py:1891` · `app/ponto/tests/test_o280_bateria_da_lei.py:2549`

### 6. `intervalo_indenizavel` — obra, comboio e pausa de 45 min

**A leitura cabe à INTERVALO-PRE-ASSINALADO-CONTRATO. As duas obras têm pouso conjunto previsto.** O aval de 03/12 nomeia a dona, e o V2 circunscreve o `!` de motor ao item INTERVALO. O selo da p18 atribui ao aval 2130(c) a leitura única em `_publicar_intervalo`. O literal desse aval está [nao verificado]. O DOIS-BANG-V3 limita a autorização da PAR ao C9 pelo juiz e aos efeitos da cauda e do banco. O aval de 07/12 exige “pouso em comboio com a INTERVALO”, prioridade mantida pelo COMBOIO-PRIMEIRO-0912-2010. Pouso efetivo deste hash [nao verificado]. `app/docs/PROMPTS.md:3419` · `app/docs/BACKLOG.md:2863` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:9` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:165` · `app/docs/PROMPTS.md:3667` · `app/docs/PROMPTS.md:3622` · `app/docs/PROMPTS.md:3638` · `app/docs/BACKLOG.md:1996`

**Pausa batida de 45 min com `False`: 15 min de indenização.** A L-031 fala em “intervalo NAO BATIDO”. O V2 diz “batido curto = como hoje (indeniza o suprimido)”. A conta é **60 − 45 = 15 min**, acima da tolerância de 10 min. **Produção e teste, na obra INTERVALO:** ajustar o ramo de pausa batida em `_publicar_intervalo` e o selo de `False` que hoje exige `(60, 15, 0)` para `(60, 15, 15)`. No ensaio, a rubrica de intra indenizada ganha **15 min**. Para o dia sem batida de pausa, o V2 manda deduzir o cadastrado e publicar intra zero, inclusive quando a pausa foi cadastrada só por duração. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/BACKLOG.md:2863` · `app/docs/PROMPTS.md:3651` · `app/ponto/motor_calculo_v2.py:72` · `app/ponto/motor_calculo_v2.py:2098` · `app/ponto/tests/test_intra_tolerancia.py:40`

### 7. Gabaritos pela regra escrita

| Caso | Valor esperado, sítio e efeito em folha |
|---|---|
| **col129, dois testes** | **Par fechado, C9, `['ESTRUTURA']`, URL `None`** com o cenário atual. **07:00–17:00 = 600 min** e **08:00–12:00 + 4 h = 480 min** de teto. O V6(b) sinaliza e o juiz da L-099 dá o dono. **Teste:** corrigir as duas expectativas. Para testar a rota `BATIDA`, montar falta ou sobra real que chegue ao juiz. A regra da PAR prevê **0 HE automática** no C9 e conferência na Gestão. Os dois testes de lista deixam o valor pago [nao verificado]. `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3618` · `app/docs/LEIS.md:122` · `app/ponto/tests/test_col129_teto_vira_lista.py:174` · `app/ponto/tests/test_col129_teto_vira_lista.py:209` · `app/ponto/services/teto_na_lista.py:71` · `app/ponto/management/commands/e6_oraculo.py:104` · `app/escala/services/cadastro_realidade.py:813` |
| **Inversões, B-P4c** | A janela entrega **18:30 → 18:30**, então **0 min efetivos e 0 inversões por esse par**. **Teste:** conferir essa geometria e exercitar `reler` com um par já publicado como invertido. Para esse segundo caso, o contrato continua **1 inversão, 0 relidos**, com os dois instantes registrados. As asserções de releitura após a falha da p34 e o delta de folha estão [nao verificado]. `app/docs/CORTES.md:654` · `app/ponto/motor_calculo_v2.py:1891` · `app/ponto/calculador/periodo.py:701` · `app/ponto/calculador/periodo.py:746` · `app/ponto/tests/test_o280_bateria_da_lei.py:4857` |
| **G03** | **6,857142857 h de AN** no `DiaPago` do dia assumido, com **0 HE100 e 0 de folga trabalhada**. São **420 min** entre 22:00 e 05:00, menos **60 min** da pausa 23:00–00:00. **360 ÷ 52,5 = 6,857142857 h**, ante **420 ÷ 52,5 = 8 h** no controle em folga. **Teste:** corrigir a igualdade da linha 186 para a conta do dia normal com a pausa do seu DNA. `app/docs/CORTES.md:338` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:83` · `app/ponto/motor_calculo_v2.py:1121` · `app/ponto/tests/test_o10b_editar_dia_troca.py:79` · `app/ponto/tests/test_o10b_editar_dia_troca.py:170` |
| **P5** | No comboio com a preassinalação, **780 min trabalhados, 0 HE automática e 0 intra indenizada**. **08:00–22:00 = 840 min brutos**, menos **60 min** de pausa fixa sem batida. O C9 conserva vão **840** e teto **780**, de **540 min** entre 08:00 e 17:00 mais **240 min**. **Teste:** corrigir o gabarito de trabalhado nos dois motores junto da aplicação da obra INTERVALO. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/BACKLOG.md:2863` · `app/docs/PROMPTS.md:3618` · `app/ponto/turnos.py:78` · `app/ponto/tests/test_par_pelo_turno_p5.py:67` |
| **R3** | **`(0, 7.5)`** no mensal e **`(DIA, 0, 7.5)`** na linha de `DiaPago`. A janela deixa **0 h pagáveis**, mas o teto da L-093 usa o tempo real anterior à janela: **480 − 30 = 450 min = 7,50 h** de saída antecipada, **30 min a mais de desconto** que no gabarito anterior. **Teste:** atualizar as duas asserções numéricas e conservar a prova de recusa sem dono. A execução dessa última asserção na p34 está [nao verificado]. `app/docs/LEIS.md:111` · `app/docs/PROMPTS.md:14` · `app/ponto/motor_calculo_v2.py:1352` · `app/ponto/tests/test_feriado_um_juiz.py:387` · `app/ponto/tests/test_feriado_um_juiz.py:507` |

## 12/12 12:23 · sessao 23c3e63fd8bb · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte, os REDs e os mutantes, seguido do opus verificador | onde: app/ponto/turnos.py:1275

A cura está em uma linha de `_vespera`. Com `marcos_por_dia` fornecido, a consulta lê apenas as bordas declaradas para a véspera. Se a chave faltar, inclusive em `{}`, a borda geral da escala não atribui a marca ao dia anterior. Se a véspera estiver declarada e a cauda couber no envelope, ela segue para a véspera. Com `None`, a consulta usa a borda geral. [Consulta da véspera](/home/ronald/wt-codex-par-pelo-turno-121944/app/ponto/turnos.py:1275) · [Julgamento do dia](/home/ronald/wt-codex-par-pelo-turno-121944/app/ponto/turnos.py:254) · `app/docs/LEIS.md:71`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:665`

### RED e controles

Executei seis métodos existentes em memória, com dublês de infraestrutura Django. Na cópia antes da cura, os quatro REDs falharam por asserção e os dois controles passaram. Com a cura, passaram os seis. A suíte completa e o efeito em produção ficam **[nao verificado]**. `app/ponto/tests/dia_batida_c1_apoio.py:131`

| Caso | Antes da cura → com a cura |
|---|---|
| Folga com saída órfã | A saída de `30/09` caía em `29/09` → fica em `30/09`. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:160` |
| Folga com par de madrugada | O par de `02/09` caía em `01/09` → fica em `02/09`, tanto com mapa parcial quanto com `{}`. `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:42` |
| C13 | Uma opção → entradas de `06:00` e `19:00`. A de `19:00` foi selecionada e aprovada nos modos avulsa e lote, com saída às `21:00`. `app/ponto/tests/test_justificativa_entrada_c13.py:173` |
| Pauta | `4, 03/12, dias_avulsos` → `4, 23/11, parou_no_meio`. `app/ponto/tests/test_dia_batida_c1.py:244` |
| Controles | O fragmento e a saída órfã com véspera declarada ficam em `29/09`. A chamada sem mapa mantém a cauda em `01/09` pela borda geral. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:113`, `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:25` |

### Chamadores

- **`_vespera`** é chamada pelo laço de `parear_turnos` ao publicar turnos abertos, pares fechados e saídas órfãs. `_fechar_aberto_na_pausa_sem_volta` a recebe como callback para julgar a saída que ficou órfã. O pareador também a chama ao reavaliar o segundo bloco após o fechamento do primeiro. Todos leem a mesma véspera, pela entrada ou, na falta dela, pela saída. `app/ponto/turnos.py:1231`, `:1346`, `:1411`, `:1418`, `:1454`, `:1457`, `:1461`, `:1463`, `:1469`, `:1476`, `:1152`
- **`_turnos_do_colab_puro`** passa o mapa histórico por segmento, inclusive quando vazio. A chave ausente deixa de permitir que o template daquele segmento reclame a marca para a véspera. É o caminho de `turnos_do_colab` no C13 e de `dia_das_batidas` na pauta. Com segundo intervalo completo, o segmento passa `None` e usa as bordas gerais. `app/ponto/turnos.py:1972`, `:2055`, `:2063`, `:3333`, `app/ponto/views.py:1604`, `app/ponto/services/dias_em_aberto.py:120`
- **`turnos_via_autoridade`** passa o mapa quando há ID inteiro de colaborador, marcas datadas e até dois marcos de intervalo. **`turnos_de_batidas`** repassa o valor recebido. O motor, via `_turnos_do_juiz`, pode alimentar essa porta com DNA e bordas de dias previstos. Nos dois caminhos, mapa fornecido exige a chave da véspera e `None` usa a borda geral. O propositor chama `turnos_de_batidas` sem mapa. `app/ponto/motor_calculo_v2.py:541`, `:578`, `:998`, `:1014`, `app/ponto/turnos.py:1639`, `app/escala/services/propositor.py:117`, `:152`
- **Chamadas diretas sem mapa, com bordas gerais**: `_turno_aberto_puro`, `pares_abaixo_do_piso`, `triagem_bater_ponto` e `_completude` usam as bordas que passam ao pareador. `app/ponto/turnos.py:2420`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/triagem_batida.py:178`, `app/ponto/management/commands/reconciliar_fantasmas.py:96`
- **Chamadas diretas sem mapa nem bordas**: `detectar_bloqueio_turno_orfao`, `diagnostico_escala`, `julgar` do lastro, `particionar` da fila, `diagnostico_regua`, `_bateram` e `observado_meio_periodo` chamam só com as marcas. A consulta da véspera devolve `None`. `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:144`, `app/ponto/services/lastro.py:317`, `app/chamados/services/fila_por_causa.py:197`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/ponto/turnos.py:1275`

### Mutantes

**1. Reintroduzir a borda geral para a chave ausente.** Morrem os quatro REDs da tabela, com seis falhas de asserção contando os subtestes de folga e C13. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:165`, `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:48`, `app/ponto/tests/test_justificativa_entrada_c13.py:178`, `app/ponto/tests/test_dia_batida_c1.py:252`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1273,5 +1273,5 @@
                for t in turnos):
             return None
-        marcos = _bm_all if marcos_por_dia is None else marcos_por_dia.get(ontem, ())
+        marcos = _bordas_do_dia(ontem)
         return tuple(marcos[:2]) if len(marcos) >= 2 and all(marcos[:2]) else None
     _ult_iv_s = None  # S163: ultima S absorvida como intervalo do turno corrente
```

**2. Descartar as bordas declaradas quando há mapa.** Morre `test_RED_col250_a_saida_ORFA_das_06_00_29_fecha_o_turno_da_VESPERA`. O fragmento e a saída órfã caem em `30/09`, onde o teste exige `29/09` para ambos. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:126`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1273,5 +1273,5 @@
                for t in turnos):
             return None
-        marcos = _bm_all if marcos_por_dia is None else marcos_por_dia.get(ontem, ())
+        marcos = _bm_all if marcos_por_dia is None else ()
         return tuple(marcos[:2]) if len(marcos) >= 2 and all(marcos[:2]) else None
     _ult_iv_s = None  # S163: ultima S absorvida como intervalo do turno corrente
```

## 12/12 12:18 · sessao ea4ce2a73782 · LIMPEZA-2-ALARME-1212-0850 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e Opus verificar | onde: bin/tests/test_fabricante_seco.sh:160

Alterei só `bin/tests/test_fabricante_seco.sh`. Saíram a varredura de `bin/` e suas fixtures. O veto ficou nas duas fontes de cron e verifica o executável agendado ou o comando entregue a `cron_run.sh`. O comentário no topo delimita o recorte. **80 linhas ganhas, 121 perdidas, de 394 para 353.** `bin/tests/test_fabricante_seco.sh:160–230,291–353`

**RED na c6, antes da edição.** Foram 12 falhas, seis por fonte. A variável usada na linha 2 acusava a atribuição da linha 1. Cinco casos que deveriam ficar verdes também foram acusados em cada fonte: atribuição da agenda sem uso, atribuição agendada sem comando, `echo` direto, `echo` no runner e runner com `true` e menções apenas no rótulo e no log. `bin/tests/test_fabricante_seco.sh:260–267` na c6, `bin/tests/test_fabricante_seco.sh:314–328` na candidata.

**Candidata.** As 33 fixtures passaram. No selo completo, com render da cópia e host simulado, a agenda limpa passou nos dois modos. Host ilegível deu AVISO no padrão e RED no exigido. A linha canônica deu RED nos dois. A fixture de render com `rc=6` deu RED. Os três cenários de `--estado`, as duas origens isoladas de `dur_s` e as provas de PARADA foram preservados. `bin/tests/test_fabricante_seco.sh:153–158,291–353`, `bin/tests/test_medicao_de_cron_nao_expira.sh:88–97`, `bin/tests/test_parei_estaciona_so_a_obra.sh:243–265`

**Mutantes.** Os 18 foram mortos pelas fixtures em cópias de `mktemp`:

- Ignorar a chamada direta, retirar `sh`, parar em `-e`, ignorar `env -i`, retirar `python3` ou descartar o comando do runner. `bin/tests/test_fabricante_seco.sh:304–313`
- Omitir a atribuição local ou omitir o registro da variável da agenda, impedindo a resolução no ponto de uso. `bin/tests/test_fabricante_seco.sh:310–318`
- Acusar menção em comentário, acusar atribuição da agenda sem uso, acusar atribuição agendada sem comando, tratar o argumento de `echo` como executável ou acusar menção no rótulo e no log do runner. `bin/tests/test_fabricante_seco.sh:320–328`
- Suprimir o RED do render, suprimir o AVISO do host no padrão, suprimir o RED do host no exigido, descartar a leitura bem-sucedida no padrão ou descartá-la no exigido. `bin/tests/test_fabricante_seco.sh:333–346`

Suíte da candidata, crontab real e parecer do Opus [nao verificado]. [nao verificado]

## 12/12 12:18 · sessao 99fac8363d1c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 60 | proximo: reduzir o escopo da p35 e certificar a árvore antes do pouso | onde: app/ponto/motor_calculo_v2.py:2100

A p34 teve **60 métodos vermelhos**. O recibo soma 31 erros e 35 falhas porque seis registros são ocorrências adicionais de subtestes. A comparação fornecida lista 11 métodos repetidos e 49 exclusivos da p34. Conferi cinco blobs da cópia contra o lado novo do diff, incluindo motor, pareador e espelho. A cópia não contém metadados Git para confirmar o `HEAD` completo. Da p33, o anexo permite comparar os nomes dos testes. Os tracebacks e os valores daquela volta ficam **[nao verificado]**. (`x_falhas_p34.txt`, recibo fornecido; `x_comparacao.txt:2`; `app/ponto/motor_calculo_v2.py:2100`; `app/ponto/turnos.py:1220`; `app/ponto/services/espelho.py:1147`.)

## 1. Os 60 vermelhos por causa

Os números abaixo contam métodos. **Teste** abrange o dublê, a montagem do cenário ou a asserção, conforme indicado. Os erros de montagem mostram onde o teste parou. As asserções que ficaram atrás desses erros estão **[nao verificado]**. (`app/docs/LEIS.md:136`; `app/ponto/motor_calculo_v2.py:2098`.)

| Nº | Causa e lado a corrigir | Regra e evidência |
|---:|---|---|
| **29** | **Dublês incompletos.** `_publicar_intervalo` passou a ler `intervalo_indenizavel` antes de verificar se há supressão. Atributo ausente em `atraso_cross_midnight` (2), `factory_e_turno_partido_noturno` (1), `motor_comercial_dia_do_turno` (4), `motor_pareia_pelo_dna` (2), `motor_partido_dia_do_turno` (12), `regua_excedente` (5), `tolerancia_he` (2) e `turno_meia_noite_comercial` (1). | O atributo faz parte de `TipoEscala`. A L-031 decide o efeito dos valores declarados. **[sem lei]** para interpretar objeto sem o atributo como `False` ou `True`. Corrigir os dublês resolve a incompatibilidade demonstrada, enquanto a autorização e o alcance da leitura são questões da produção. `app/ponto/motor_calculo_v2.py:2100`, `:3388`, `:3639`; `app/escala/models.py:108`; `app/docs/LEIS.md:79`. |
| **1** | **Dublê de célula incompleto.** O teste do intervalo do DNA ganhou `ata={}`, mas `_dna` ainda omite `data`. O juiz usa essa data para encadear os marcos. | L-020 e L-087. A célula fornece dia e marcos congelados. `app/ponto/tests/test_motor_pareia_pelo_dna.py:63`, `:73`; `app/ponto/juiz_batida.py:265`; `app/docs/LEIS.md:71`, `:119`. |
| **2** | **Um erro de teste, dois vermelhos.** O diff removeu a importação de `SimpleNamespace`, que `test_resultado_composto_vazio` ainda usa. O mesmo sítio derruba `test_ruff_zero` com F821. | Contrato técnico do selo. `app/ponto/tests/test_ramo2b_c2u_export.py:3`, `:15`; `app/core/tests/test_contract_esmeril.py:22`. |
| **1** | **Censo de teste desatualizado.** O caso de falha da folha agora verifica duas contagens de chamadas. O contador mede **144**, com **143** registrados. | Contrato técnico de `_contar_asserts`. Recontagem conferida na cópia. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:822`; `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `:40`, `:88`. |
| **2** | **Expectativa de mock desatualizada.** P25 e P27 passam nas asserções de valores e falham na chamada, que agora inclui `vinculo=` e `cache_aplicacoes=`. P27 recebe `vinculo=None` porque o próprio teste fornece a lista vazia. | L-034 e corte da tolerância. A regra é usar a régua aplicável ao dia. Os argumentos carregam a resposta do vínculo e o cache do ato. `app/ponto/tests/test_par_pelo_turno_p25.py:170`; `app/ponto/tests/test_par_pelo_turno_p27.py:42`, `:49`; `app/ponto/motor_calculo_v2.py:2261`; `app/ponto/calculador/alimentacao.py:636`; `app/docs/LEIS.md:82`; `app/docs/CORTES.md:529`. |
| **4** | **Foto de férias divergente.** F1/F1s, nas duas cascas, esperam `[]`. O espelho publica `[('depois', 120)]` a partir da pendência do motor. O 403 de F1s já passou quando a comparação da apuração falha. | A L-097 manda publicar a ponta julgada. **[sem lei]** para uma exceção que suprima a ponta durante férias ou para decidir hora contra abono quando a marca entrou. L-030 conserva o 403. A foto do teste, por si, não autoriza mudar a produção. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:143`, `:165`, `:669`; `app/ponto/services/espelho.py:484`, `:788`; `app/docs/LEIS.md:78`, `:115`, `:121`; `app/docs/BACKLOG.md:2575`. |
| **2** | **Expectativa anterior ao V6.** Os dois C9 de col129 exigem `BATIDA` e a rota de regularização porque o fixture pressupõe que 07:00–17:00 ficou aberto com saída órfã. O V6 conserva o par fechado e sinaliza C9. A lista consulta o juiz vigente, que devolve `ESTRUTURA` no ensaio. | V6(b) e L-099. Para provar a rota `BATIDA`, o teste precisa de uma falta ou sobra real que chegue ao juiz. `app/ponto/tests/test_col129_teto_vira_lista.py:174`, `:197`, `:213`, `:220`; `app/ponto/turnos.py:1416`, `:1567`; `app/ponto/services/teto_na_lista.py:53`, `:71`; `app/ponto/management/commands/e6_oraculo.py:98`; `app/docs/BACKLOG.md:2150`; `app/docs/LEIS.md:122`. |
| **4** | **Produção atribui uma véspera que o mapa fornecido não declara.** `_vespera` passou a usar as bordas gerais quando falta a chave. Os dois testes de folga migram um dia para trás. Na justificativa C13, a entrada das 06:00 é julgada como dia 20 num segmento e dia 19 no outro. Cada segmento descarta o seu resultado e o formulário oferece só a entrada das 19:00. Na pauta, a marca de 04/12 00:00 vira a última de 03/12, embora esteja fora do volume por instante. | L-020, L-085 e corte da C.1. Em memória, restaurar somente a distinção da véspera fez passar **C13 e pauta**, com as fixtures intactas. `app/ponto/turnos.py:1220`, `:1275`, `:2066`; `app/ponto/views.py:1602`; `app/ponto/services/dias_em_aberto.py:118`; `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:165`; `app/ponto/tests/test_turno_da_madrugada_pertence_a_vespera.py:48`; `app/ponto/tests/test_justificativa_entrada_c13.py:173`; `app/ponto/tests/test_dia_batida_c1.py:244`; `app/docs/LEIS.md:71`, `:117`; `app/docs/CORTES.md:665`. |
| **2** | **C9 com mapa vazio, P17.** `_bordas_do_dia` faz `{}` e `None` responderem com as mesmas bordas. Os vermelhos são o subcaso `{}` e o subcaso sem célula nas três portas. Os subcasos com célula explicitamente sem bordas não são esses vermelhos. | **[sem lei]** para obrigar `{}` e `None` a significarem a mesma coisa, ou para fazer o literal `{}` provar sozinho que há folga. L-020 protege a célula existente, L-084 requer marcos e V6(b) define o que fazer com o teto, sem escolher o contrato desse argumento. A mudança observada nasce na **produção**. `app/ponto/turnos.py:1220`, `:1543`; `app/ponto/tests/test_par_pelo_turno_p17.py:26`, `:49`, `:69`, `:72`, `:80`; `app/docs/LEIS.md:71`, `:116`; `app/docs/BACKLOG.md:2150`. |
| **1** | **Produção fabrica C9 na folga sem célula, P30.** O mapa só tem previsão para 20/11, mas a consulta de 21/11 usa o template e carimba C9 de 1.020 min contra teto de 960. | L-084 e V6(b). O teto sinaliza um par contra a jornada descrita para aquele dia. Previsão de outro dia não declara marcos para a folga. `app/ponto/tests/test_par_pelo_turno_p30.py:89`; `app/ponto/turnos.py:1220`, `:1543`, `:1567`; `app/docs/LEIS.md:116`; `app/docs/BACKLOG.md:2150`. |
| **1** | **Expectativa dependente da janela, P30.** A mesma entrada de 00:30, dentro da jornada prevista de 19:00–07:00, é esperada em 20/11 ou 21/11 conforme o início da consulta. | L-085 decide **20/11** nos dois recortes desse caso. O motor ainda restringe os dias previstos alimentados por `data_ini`, um sítio relevante para provar a cura sem recorrer ao template indiscriminadamente. `app/ponto/tests/test_par_pelo_turno_p30.py:67`; `app/ponto/motor_calculo_v2.py:1002`; `app/docs/LEIS.md:117`. |
| **1** | **P1 mistura célula sem bordas com chave ausente.** O comentário diz que há célula sem marcos em 20/11, mas o mapa só contém 21/11. O template noturno passa a puxar o segundo par de 300 min para 20/11. | **Teste** precisa representar a célula que alega. O resultado correto do cenário de **chave ausente**, como escrito, fica **[sem lei]** entre L-020, L-085 e o corte de herança no feriado. O selo usa `feriados=()`, portanto o corte do feriado não resolve esse cenário. `app/ponto/tests/test_par_pelo_turno_p1.py:394`; `app/ponto/turnos.py:1220`, `:1275`; `app/docs/LEIS.md:71`, `:117`; `app/docs/CORTES.md:658`. |
| **3** | **Chamadas avulsas sem dia julgado.** A6 (1) e Plantão (2) chamam `calcular_periodo` sem `dia_jornada`. O motor passa a zerar HE quando não tem dia e, assim, nem consulta o limite da jornada. **Teste** para os cenários que pretendem medir HE de um dia conhecido. A compatibilidade de outros chamadores avulsos fica **[nao verificado]**. | L-085 e CLT art. 58 §1 para A6. Para Plantão, base de 8 h no contrato S108 e CF art. 7º XIII. **[sem lei]** para generalizar o degrau de 100% sem a CCT aplicável. `app/ponto/tests/test_a6_12x36_tolerancia.py:31`; `app/ponto/tests/test_plantao_he_8a_hora.py:38`; `app/ponto/tests/test_plantao_he_distribuicao.py:27`; `app/ponto/motor_calculo_v2.py:1068`, `:3231`, `:3912`, `:3927`; `app/docs/LEIS.md:82`, `:117`; `app/docs/CORTES.md:529`. |
| **1** | **Mock de previsto atrelado ao instante civil.** O RED de herança só devolve 120 de previsto quando recebe o timestamp da cauda. O motor agora pede o previsto pela data julgada. O mock responde 240 aos dois pares. | **Teste**. L-085 manda testar o previsto e o DSR pelo dia da jornada. O corte do feriado também preserva a herança nas condições que enuncia. `app/ponto/tests/test_ramo2_heranca_vao.py:501`, `:509`; `app/ponto/motor_calculo_v2.py:3231`; `app/docs/LEIS.md:117`; `app/docs/CORTES.md:658`. |
| **1** | **Produção encurta o aviso de Cadastro × Realidade.** B-O272b passa na conta de folha. Ao limitar a entrada efetiva à saída do primeiro fragmento, o motor reutiliza a medida de **60** no aviso que identifica a distância **05:00–07:00, 120 min**. | L-097 exige o aviso acima do teto e o corte da janela exige geometria efetiva válida. **[sem lei]** para redefinir a distância do aviso como a duração do fragmento. `app/ponto/motor_calculo_v2.py:1836`, `:1891`; `app/ponto/tests/test_o280_bateria_da_lei.py:2547`, `:2552`; `app/docs/LEIS.md:115`; `app/docs/CORTES.md:654`. |
| **1** | **Fixture do contador de inversões perdeu a inversão.** B-P4c exigia efetivo 19:00→18:30. A produção passou a entregar 18:30→18:30. | **Teste**. O corte exige `efetivo_entrada <= efetivo_saida`. O contador de `reler` continua com contrato próprio para um par efetivamente invertido. `app/ponto/tests/test_o280_bateria_da_lei.py:4857`, `:4865`; `app/ponto/motor_calculo_v2.py:1891`; `app/ponto/calculador/periodo.py:701`; `app/docs/CORTES.md:654`. |
| **1** | **G03 compara dois cadastros de dia diferentes.** No dia assumido, a troca escreve DNA de trabalho com pausa 23:00–00:00. O controle continua em folga trabalhada, cuja célula não declara pausa. A asserção exige AN igual. | **Teste**. O10 exige dia normal com AN e intra, sem HE100. L-020, L-032 e L-035 sustentam a conta com a pausa declarada naquele dia. `app/ponto/tests/test_o10b_editar_dia_troca.py:79`, `:170`, `:186`; `app/ponto/portas/celula.py:711`; `app/ponto/management/commands/gerar_celulas.py:86`; `app/escala/models.py:1213`; `app/docs/CORTES.md:338`; `app/docs/LEIS.md:71`, `:80`, `:83`. |
| **1** | **P5 confunde vão bruto com trabalhado.** Os dois subtestes preservam C9 de vão **840**, teto **780** e HE automática **0**. A asserção também quer 840 trabalhados, embora declare pausa fixa de 60 e `False`. | **Teste**, quando se aplica a regra da preassinalação. L-031/L-032 dão **780 trabalhados**. A autorização para embarcar essa aplicação em PAR é uma questão separada. `app/ponto/tests/test_par_pelo_turno_p5.py:67`, `:78`; `app/ponto/motor_calculo_v2.py:3169`, `:3634`; `app/docs/LEIS.md:79`, `:80`; `app/docs/BACKLOG.md:2863`. |
| **1** | **Fixture de releitura pede um desconto que não veio publicado.** O primeiro cenário conserva 20 min. No segundo, o teste injeta uma geometria com pausa interna de 15, grava `intra_descontada=0` e espera que `reler` escreva 15. | **Teste** para o contrato de releitura. Pela L-095, o consumidor lê o desconto publicado. Se uma pausa realmente gozada chegou do motor com desconto zero, a origem exige RED próprio pela L-032. O cenário fornecido fabrica o resultado em memória. `app/ponto/tests/test_ramo2b_c2t_escopo.py:46`, `:54`; `app/ponto/calculador/periodo.py:540`, `:746`; `app/docs/LEIS.md:80`, `:113`. |
| **1** | **R3 acopla a prova de dono ao gabarito antigo de antecipada.** No caso 06:00–06:30, a escala prevê 480 min. A janela deixa 0 min pagáveis no par e o teto considera os 30 min reais. O desconto apurado é **450 min**, contra **420** no teste. | **Expectativa numérica do teste**. L-093 limita a antecipada a `480 − 30`. A asserção que prova a recusa sem dono vem depois da asserção que falhou, portanto o resultado dela na p34 fica **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz.py:387`, `:507`; `app/ponto/motor_calculo_v2.py:1352`, `:1891`; `app/docs/LEIS.md:111`, `:115`. |

## 2. Por que os 11 repetidos ficaram vermelhos

- **Férias, 4.** A p34 manteve o caminho que publica a ponta do par no espelho e a foto F1 que espera a lista vazia. A decisão pendente sobre férias permanece no BACKLOG. (`app/ponto/services/espelho.py:484`, `:788`; `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:165`; `app/docs/BACKLOG.md:2575`.)
- **C9 col129, 2.** O fixture continuou esperando o efeito do teto que abria o par. O pareador já fecha e sinaliza pelo V6. O diff da p34 também deixou a classificação do dono no juiz existente. (`app/ponto/tests/test_col129_teto_vira_lista.py:174`, `:213`, `:220`; `app/ponto/turnos.py:1416`, `:1574`; `app/ponto/services/teto_na_lista.py:71`.)
- **Pauta, 1.** Na p34, a borda geral da escala é causa suficiente para puxar para 03/12 a marca de 04/12. Retirar essa leitura da `_vespera` somente em memória restaurou **4, 23/11, `parou_no_meio`**. O mecanismo que derrubou o mesmo método na p33 é **[nao verificado]**. (`app/ponto/turnos.py:1275`; `app/ponto/services/dias_em_aberto.py:118`; `app/ponto/tests/test_dia_batida_c1.py:244`.)
- **DNA, 1.** A p34 acrescentou `ata`, mas o objeto continuou sem a data que `periodos_do_dia` exige. A exceção da p33 é **[nao verificado]**. (`app/ponto/tests/test_motor_pareia_pelo_dna.py:63`; `app/ponto/juiz_batida.py:265`.)
- **Troca G03 e C9 contínuo, 2.** A p34 concentrou a preassinalação em `_publicar_intervalo`. Os dois testes conservaram as expectativas que conflitam com a pausa preassinalada nos respectivos cenários. (`app/ponto/motor_calculo_v2.py:2103`, `:3169`; `app/ponto/tests/test_o10b_editar_dia_troca.py:186`; `app/ponto/tests/test_par_pelo_turno_p5.py:80`.)
- **Releitura, 1.** O teste continuou publicando zero de desconto e esperando que o leitor o reconstruísse a partir dos intervalos. A p34 manteve a leitura de `intra_descontada` como fonte. (`app/ponto/tests/test_ramo2b_c2t_escopo.py:54`; `app/ponto/calculador/periodo.py:746`.)

## 3. `intervalo_indenizavel`

**Há autoridade escrita para a leitura, com escopo.** A L-031 registra a política do art. 71 §4 da CLT e também registra que a E3 de 26/09 adiou o consumo até haver cadastro com trilha. O selo acumulado atribui ao **aval 2130(c), p18**, a leitura direta e única em `_publicar_intervalo`. O literal desse aval fica **[nao verificado]**. A confirmação escrita de 03/12 atribui a aplicação à obra **INTERVALO-PRE-ASSINALADO-CONTRATO**. O V2 dessa obra distingue ausência de batida de pausa de pausa batida curta. O diff p34 lê a flag antes dessa distinção e inclui selo novo exigindo **0 em vez de 15 min** de indenização para pausa batida de 45 min com `False`. A autorização desse efeito geral dentro do escopo da PAR fica **[nao verificado]**. (`app/docs/LEIS.md:79`; `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:9`, `:152`; `app/docs/PROMPTS.md:3419`, `:3667`; `app/docs/BACKLOG.md:2150`, `:2863`; `app/ponto/motor_calculo_v2.py:2098`; `app/ponto/tests/test_intra_tolerancia.py:40`, `:45`.)

**Quem grava.** O campo pertence a `TipoEscala`. A migration o introduz com `default=False`, também declarado no modelo. O Django admin persiste o objeto do formulário por `salvar_tipo_no_admin` → `tipo.save()`. O wizard grava horários e duração, e a cópia de template omite a flag. Quem escolheu os valores da frota, com qual trilha e em quais escalas, fica **[nao verificado]**. (`app/escala/models.py:108`; `app/escala/migrations/0018_escala_universal_intervalo.py:18`; `app/escala/admin.py:7`; `app/escala/services/cadastro_tipo.py:231`, `:309`, `:376`, `:391`.)

**Omissão tem três efeitos distintos.** Um `TipoEscala` criado sem valor explícito recebe `False`. Um objeto de escala sem o atributo lança `AttributeError`, como nos 29 vermelhos. Sem objeto de escala, a leitura resulta em `None` e o publicador não entra nos ramos de preassinalação nem de indenização. Separadamente, com `False` e sem horário de pausa, `_pausa_pre_assinalada` não produz janela. Isso merece prova na obra dona, pois o aval de 10/12 declara a duração, inclusive os 60 min padrão, como pausa cadastrada também sem janela fixa. (`app/escala/models.py:108`, `:110`; `app/ponto/motor_calculo_v2.py:2081`, `:2100`, `:2114`; `app/docs/PROMPTS.md:3651`.)

## 4. Valores de folha

**Nenhum par p33 → p34 de folha em produção está demonstrado.** Os pares abaixo são **esperado → observado na p34**, com a conclusão que cada ensaio permite. (`app/docs/LEIS.md:61`, `:136`; `app/ponto/tests/test_o10b_editar_dia_troca.py:186`; `app/ponto/tests/test_feriado_um_juiz.py:511`.)

| Caso | Esperado → observado | O que a regra sustenta |
|---|---|---|
| G03, adicional noturno no `DiaPago` | **8,00 → 6,857142857 h** | A diferença equivale a 60 min de relógio na janela noturna. A pausa declarada do dia assumido sustenta o desconto pelas L-032/L-035. A igualdade com o controle em folga não está no corte da troca. `app/ponto/tests/test_o10b_editar_dia_troca.py:170`, `:186`; `app/ponto/motor_calculo_v2.py:1121`; `app/docs/CORTES.md:338`; `app/docs/LEIS.md:80`, `:83`. |
| R3, saída antecipada no fechamento em memória | **7,00 → 7,50 h**, com **0 h trabalhadas pagáveis** nos dois lados | O teto de 480 menos os 30 min reais dá 450 min. O aumento frente ao gabarito tem regra escrita. `app/ponto/tests/test_feriado_um_juiz.py:507`; `app/ponto/motor_calculo_v2.py:1352`; `app/docs/LEIS.md:111`. |
| P5 e c2t | **840 → 780 min** trabalhados no motor. **105/15 → 120/0 min** de trabalho/pausa na releitura. | P5 tem pausa cadastrada de 60 min. Em c2t, o próprio teste publica desconto zero e a releitura o respeita. `app/ponto/tests/test_par_pelo_turno_p5.py:67`, `:80`; `app/ponto/tests/test_ramo2b_c2t_escopo.py:54`; `app/docs/LEIS.md:80`, `:113`. |
| A6, Plantão, herança e P1 | HE **11 → 0**, **960 → 0**, HE50 **120 → 0**, e HE da cauda **120 → 0 min**. P1 move **300 min de 21/11 para 20/11**. | A6 e Plantão exercitam chamadas avulsas sem dia. O RED da herança usa um mock de previsto por timestamp. P1 mostra mudança de data com um mapa que não representa a célula descrita. Efeito no TXT ou na folha real **[nao verificado]**. `app/ponto/tests/test_a6_12x36_tolerancia.py:42`; `app/ponto/tests/test_plantao_he_8a_hora.py:30`, `:39`; `app/ponto/tests/test_plantao_he_distribuicao.py:28`; `app/ponto/tests/test_ramo2_heranca_vao.py:509`; `app/ponto/tests/test_par_pelo_turno_p1.py:400`; `app/docs/LEIS.md:117`. |

Os **120 → 60 min** do O272b são do aviso de Cadastro × Realidade. O teste já tinha conferido **720 trabalhados, 0 de pausa descontada, 60 de intra indenizada e 0 de HE** antes de falhar no aviso. Nas férias F1/F1s, as **8 h pagas** aparecem dos dois lados da diferença visível. (`app/ponto/tests/test_o280_bateria_da_lei.py:2549`, `:2552`; `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:157`, `:165`, `:675`.)

## 5. Decisão do laço

**Reduzir o escopo da p35.** Pela PARADA 3, a próxima volta pode resolver o que a lei escrita já decide. A PAR tem um contra

[truncado em 20000 de 24237 caracteres]

## 12/12 12:17 · sessao 3b2a2ce78b42 · RETRATO-CAI-NO-LINK · leitura · origem=Code

RESUMO: bloqueia 8 | proximo: provar o RED no core e resolver o href na apresentacao do C19 | onde: app/chamados/services/tarefa_do_dia.py:913

A falha está na lavra. O C19 já tem a rota e os identificadores do cartão, mas tenta convertê-los em `href` usando o URLconf do processo antes de gravar o retrato. `config.urls_core` inclui `health/` e a API do core. A rota da Central está em `config.urls`. Consultei a cópia fornecida em modo somente leitura. A identidade Git da cópia, o `docker-compose.yml` citado e a medição em produção ficam **[nao verificado]** independentemente. `app/chamados/services/tarefa_do_dia.py:889`, `app/chamados/services/tarefa_do_dia.py:908`, `app/config/urls_core.py:4`, `app/config/urls.py:28`, `app/config/settings/saas.py:77`.

## 1. Já faz?

- **O destino exato já existe como dado no C19.** `alvo` e `alvos` publicam `chamados:painel_gestao` com `colab_id`, `chamado_id` e `pergunta_id` quando existe. `_destino_do_cartao` acrescenta ação, rótulo e modo de abertura. O único materializador que encontrei para esse destino completo é `_publicar_endereco`. Há links fora da UI para a Central genérica e para a Central filtrada pelo colaborador. Eles têm recortes diferentes do cartão da data. `app/chamados/services/tarefa_do_dia.py:889`, `app/chamados/services/tarefa_do_dia.py:919`, `app/pautas/semanal.py:136`, `app/chamados/services/cobranca.py:274`, `app/escala/services/cadastro_realidade.py:15`.
- **A classe já está no BACKLOG.** `NOREVERSE-UI-NO-CORE` pede censo dos `reverse` alcançáveis pelo core e RED sob `config.urls_core`. A cura anterior foi na Pauta do Dia, que passou a ler `TELA_CALENDARIO` da ponte existente. O próprio BACKLOG registra o risco de o literal ficar órfão se o prefixo mudar. `RETRATO-PARADO-2010` tinha o mesmo sintoma, mas nasceu de uma recusa no render do cron. `BUG-RETRATO-VELHO-NA-TELA` e `RETRATO-PDF-HORA-DA-GERACAO` cobrem efeitos da foto velha. `app/docs/BACKLOG.md:1101`, `app/docs/BACKLOG.md:1102`, `app/pautas/services.py:462`, `app/ponto/services/diagnostico_escala.py:39`, `app/docs/BACKLOG.md:1243`, `app/docs/BACKLOG.md:1682`, `app/docs/BACKLOG.md:1683`.
- **O corte aplicável é OS6-BOTAO-DO-DIA.** A gaveta deve mostrar a porta daquela data publicada pelo mesmo juiz. O corte veda regra própria na gaveta, porta nova e botão genérico. L-001, L-002 e L-007 dão o limite da cura: origem, uma autoridade e um escritor. O relato registra o pouso da OS6 em 05/12 às 21:12 com smoke GET 200/302. Registro específico desta ocorrência no BACKLOG **[nao verificado]**. `app/docs/PROMPTS.md:3499`, `app/docs/BACKLOG.md:2380`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:65`, `app/docs/RELATO.md:376`.

## 2. Quanto afeta?

O `update_or_create` vem depois de `montar_linhas`. A competência que lança a exceção conserva a foto anterior inteira. A rodada pode já ter gravado outras chaves empresa/competência antes de chegar à que falhou. Quais chaves ficaram em 05/12 e quantas pessoas foram afetadas **[nao verificado]**. `app/folha/management/commands/lavrar_retrato_folha.py:56`, `app/folha/management/commands/lavrar_retrato_folha.py:65`, `app/folha/management/commands/lavrar_retrato_folha.py:77`.

| Leitor | Efeito com a foto de 05/12 |
|---|---|
| **Tela, parcial, PDF do Retrato e Raio-X** | Reusam o recorte gravado. Status, motivos, dono e dias podem ficar velhos, com cadastro juntado na leitura. O PDF pode sair recém-gerado com conteúdo velho. O Raio-X também pode mostrar aceite vivo no filtro Colab. `app/folha/views_retrato.py:194`, `app/folha/views_retrato.py:348`, `app/folha/views_retrato.py:394`, `app/folha/views_retrato.py:430`, `app/folha/views_retrato.py:474`, `app/folha/views_retrato.py:520`, `app/folha/views_retrato.py:547`. |
| **Frescor** | Nas competências atual e anterior, acusa `desatualizado` quando há `FechamentoMensal.atualizado_em` posterior à foto. Sem fechamento posterior, a barra pode continuar mostrando `atualizado HH:MM` da foto antiga. A view restringe os avisos às empresas com foto no recorte, então uma falta parcial pode ficar fora do aviso. `app/folha/retrato_folha.py:1387`, `app/folha/retrato_folha.py:1430`, `app/folha/views_retrato.py:203`, `app/templates/folha/_retrato_barra.html:22`. |
| **Gaveta e sonda** | A foto fornece as datas e os verbos. Para os botões diários, o C19 confere o destino e o acesso vigentes. Uma data que nunca entrou na foto fica fora desse universo. A sonda conta o universo gravado e os estados que a gaveta encontraria. `app/colaboradores/views.py:1040`, `app/folha/retrato_folha.py:1034`, `app/folha/portas_retencao.py:191`, `app/folha/portas_retencao.py:247`, `app/folha/management/commands/sondar_botoes_do_retrato.py:43`. |
| **Vigia do retido calado** | O elo fica sem rodar. Avulso, o vigia considera a foto velha existente, conta os bloqueados gravados e combina com a lista viva de quem nunca bateu. Ele acusa competência ausente ou censo cego. Sua seleção depende da competência, sem comparação de `lavrado_em`. `app/config/crons.py:1718`, `app/folha/vigia_retido_calado.py:59`, `app/folha/vigia_retido_calado.py:71`, `app/folha/management/commands/vigiar_retido_calado.py:30`. |
| **Preview, Raio-X e PDFs do export** | Leem `classificar_export` da fonte, e o PDF de validação usa também a montagem do TXT. O preview pode mostrar a porta sem medição. `app/folha/views.py:317`, `app/folha/views.py:353`, `app/folha/views.py:574`, `app/folha/views.py:848`, `app/folha/validacao_pdf.py:58`. |
| **TXT, porta e histórico** | O TXT liberado usa a apuração, os turnos em `FechamentoMensal`, `classificar_export` e `montar_linhas_export`. A foto velha fica fora da cadeia de valores, aprovação e bytes do TXT. O efeito indireto é atraso ou recusa: sem o último elo, falta a medição automática, e a porta exige selo verde de hoje, da empresa, competência e tentativa concluída. O clique pode pedir a medição em segundo plano. O histórico serve o conteúdo já registrado. Exportações efetivamente recusadas **[nao verificado]**. `app/folha/views.py:133`, `app/folha/views.py:181`, `app/folha/views.py:231`, `app/folha/views.py:265`, `app/folha/views.py:536`, `app/folha/porta_export.py:1390`, `app/folha/porta_export.py:1453`. |

**Oito elos.** O `rc=1` da lavra entra no placar e fica sem carimbo de fim. O invólucro continua tentando os elos, mas cada um espera o carimbo do próprio gatilho e expira antes do `cron_run.sh`. Perdem-se os registros de execução e os carimbos dos oito. `vigiar_retido_calado` e `vigiar_fio_morto` são ramos irmãos. `vigiar_txt_dominio`, que mede o TXT vigente contra o gravado, vem antes da falha. `bin/cron_run.sh:11`, `bin/cron_run.sh:22`, `bin/encadeado.sh:54`, `bin/encadeado.sh:84`, `app/config/crons.py:1687`, `app/config/crons.py:1718`, `app/config/crons.py:1774`, `app/folha/management/commands/vigiar_txt_dominio.py:59`.

| Elo | Saída perdida |
|---|---|
| `vigiar_pausa_export` | Censo e alarme de barrados só pela pausa, dias isentos retidos e universo cego. O censo lê a retenção ao vivo. `app/config/crons.py:1711`, `app/folha/services/vigia_pausa.py:100`, `app/folha/management/commands/vigiar_pausa_export.py:45`. |
| `vigiar_retido_calado` | Censo de bloqueados, calados, roteados e sem leitura, mais alarme de cego ou competência sem foto. `app/config/crons.py:1718`, `app/folha/vigia_retido_calado.py:105`, `app/folha/management/commands/vigiar_retido_calado.py:30`. |
| `vigiar_fio_morto` | Censo, alarme e renovação de `app/logs/fio_morto.json`. O painel passa a `NAO MEDIDO` quando o carimbo excede 26 h. `app/config/crons.py:1774`, `app/chamados/management/commands/vigiar_fio_morto.py:133`, `app/chamados/management/commands/vigiar_fio_morto.py:268`, `bin/fio_estado.py:127`. |
| `vigiar_carimbo_sem_registro` | Censo e alarme sobre pergunta validada sem batida no espelho. `app/config/crons.py:1812`, `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:65`. |
| `vigiar_ausencia_x_veredito` | Censo de célula que acusa apesar de ausência aprovada cobrir o dia, e alarme de universo cego. `app/config/crons.py:1819`, `app/ponto/services/vigia_ausencia_veredito.py:63`, `app/ponto/management/commands/vigiar_ausencia_x_veredito.py:46`. |
| `vigia_pareador_celula` | Censo de borda órfã de par fechado e alarme de universo cego. `app/config/crons.py:1825`, `app/ponto/management/commands/vigia_pareador_celula.py:56`. |
| `lavrar_cxr_do_motor --apply` | `MetricaSnapshot` diário `cxr_do_motor`. C12 e os leitores C5/C11 ficam com a última lavra. Para colaborador/competência sem cobertura, a consulta devolve `None`. `app/config/crons.py:1836`, `app/ponto/services/cxr_na_lista.py:142`, `app/ponto/services/cxr_na_lista.py:174`, `app/escala/services/cadastro_realidade.py:205`, `app/escala/services/cadastro_realidade.py:446`. |
| `selo_leitores_no_mesmo_numero --rollout --origem cron` | Tentativas e carimbos da competência corrente das empresas em rollout, a eventual recusa crítica e a varredura de tentativas abertas. `app/config/crons.py:1846`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:195`, `app/folha/porta_export.py:1291`. |

## 3. Censo de `reverse` no core e do `href`

| Sítio | Alcance e resultado sob `config.urls_core` |
|---|---|
| **`app/chamados/services/tarefa_do_dia.py:913`** | **Quebra na lavra** quando há oferta. Entra por `montar_linhas` → `fora_da_folha` → `publicacoes_dos_dias`. Além da Central, ali passam destinos `ponto`, `colaboradores`, `escala` e, nas projeções de destinos antigos, `ferias` e `folha`. Esses namespaces estão no URLconf da UI. `app/folha/retrato_folha.py:1216`, `app/folha/fora_da_folha.py:239`, `app/folha/fora_da_folha.py:285`, `app/folha/portas_retencao.py:280`, `app/chamados/services/tarefa_do_dia.py:932`, `app/folha/portas_retencao.py:34`, `app/config/urls.py:26`, `app/config/urls_core.py:4`. |
| **O mesmo `:913`, pela sonda avulsa** | **Também quebra** se executada com o URLconf core sobre uma foto com destino que precise de resolução. A sonda chama a projeção da gaveta, que alcança tanto os destinos vigentes quanto a leitura do legado, e descarta a lista de botões depois. `app/config/crons.py:786`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1037`, `app/folha/portas_retencao.py:261`, `app/chamados/services/tarefa_do_dia.py:1101`. |
| **`app/ponto/services/ausencia.py:76`** | **Quebraria se a recusa de férias fosse alcançada.** A porta monta a mensagem com `ferias:saldo_ferias`. Nos caminhos core identificados, os crons de prazo e reparo filtram férias, abandono e regularização passam `falta`, a materialização usa `falta`/`atestado`, e o espelhamento de férias fornece agendamento. O sinal de ausência vai para reconciliação e fechamento. Quebra em execução normal do core **[nao verificado]**. `app/ponto/services/ausencia.py:92`, `app/ponto/services/ausencia.py:330`, `app/ponto/services/ausencia.py:1168`, `app/ponto/services/ausencia.py:1389`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:34`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/regularizacao.py:116`, `app/chamados/services/materializacao.py:1283`, `app/ponto/signals.py:277`. |

O `reverse` de `modal_fio` está atrás de uma tag. Os de `bloco_do_estado`, `drawer` e `destino_volta` estão em caminhos de apresentação ou request, inclusive o webview da API da UI. Esses nomes de UI falhariam se invocados com o resolver core. O censo estático encontrou a lavra e a sonda como entradas não HTTP que atingem o `reverse` do C19. A Pauta do Dia, alcançável pelo outbox, já usa o caminho literal publicado. Chamadores externos à árvore e alcance dinâmico **[nao verificado]**. `app/chamados/services/tarefa_do_dia.py:905`, `app/chamados/templatetags/chamados_tags.py:19`, `app/folha/porta_export.py:1447`, `app/folha/views.py:296`, `app/colaboradores/services/drawer.py:131`, `app/colaboradores/services/drawer.py:163`, `app/core/respostas.py:100`, `app/api/urls.py:65`, `app/chamados/reconciliador.py:1608`, `app/chamados/services/fabrica_da_celula.py:275`, `app/pautas/services.py:462`.

**O `href` diário é gravado** em `RetratoFolha.linhas[*].tarefas_retencao[*].enderecos[*].href`. `enderecos_da_foto` devolve esse endereço pronto ou adapta os formatos antigos. `chave_do_endereco` usa o `href` para deduplicar, com exceção da data no calendário de férias. `link_do_endereco` o entrega ao botão. Na gaveta normal, os botões **diários** usam o destino vigente com base na data e no verbo da foto. Os agregados e o leitor sem contexto vivo passam por `_destinos_publicados`. Os agregados do escritor atual guardam referências `tela/id`; o leitor também aceita endereços prontos no acervo. O texto de destrave usa o rótulo. `o_que_segura` devolve links montados ao vivo; chamador de produção dessa função **[nao verificado]**. `app/chamados/services/tarefa_do_dia.py:916`, `app/folha/portas_retencao.py:309`, `app/folha/retrato_folha.py:1259`, `app/folha/models.py:350`, `app/chamados/services/tarefa_do_dia.py:1101`, `app/chamados/services/tarefa_do_dia.py:1156`, `app/chamados/services/tarefa_do_dia.py:1164`, `app/chamados/services/tarefa_do_dia.py:1203`, `app/folha/retrato_folha.py:1037`, `app/folha/portas_retencao.py:317`, `app/folha/portas_retencao.py:365`, `app/templates/folha/_retrato_o_que_fazer.html:71`, `app/folha/fora_da_folha.py:315`.

## 4. Curas

**Escolho (a).** O C19 continua dono do destino, da data, do rótulo e da seleção do cartão. Converter a rota já escolhida em URL é formatação. A fonte da rota continua sendo o URLconf da UI, e a lavra deixa de depender dele. O contrato atual de `href` pronto deve ser provado na saída de apresentação do C19. `app/chamados/services/tarefa_do_dia.py:919`, `app/chamados/services/tarefa_do_dia.py:1036`, `app/folha/tests/test_os6_botao_do_dia_c2.py:336`, `app/docs/RELATO.md:8414`, `app/docs/LEIS.md:60`.

| Opção | Arquivos, leitores, acervo e risco |
|---|---|
| **(a) Gravar rota, args e consulta** | Alterar C19, `portas_retencao.py`, `retrato_folha.py` e a sonda. Gaveta, leitor do acervo e `o_que_segura` continuam recebendo links pelo formatador único. A sonda pede só estados. Ler o `href` antigo quando presente e manter os formatos anteriores aceitos. O risco é um worker antigo encontrar a nova forma sem `href`, ou mudar a deduplicação. Publicar o leitor compatível antes da primeira nova lavra e provar equivalência dos botões. **`crons.py` fica fora do diff.** `app/chamados/services/tarefa_do_dia.py:1101`, `app/chamados/services/tarefa_do_dia.py:1156`, `app/folha/portas_retencao.py:317`, `app/folha/retrato_folha.py:1037`, `app/folha/fora_da_folha.py:319`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `bin/deploy.sh:305`. |
| **(b) Resolver contra a UI explicitamente** | Alterar `_publicar_endereco` para usar `reverse(..., urlconf='config.urls')`. Corrige a escolha do resolver no sítio da falha, preserva um derivador e o contrato atual para todos os leitores. O acervo mantém a mesma forma. O core passa a importar a árvore de URLs da UI, inclusive `tenants.views`, também na sonda. A CI comum tem uma incompatibilidade documentada com esse import. Exige prova sob settings SaaS reais. **`crons.py` fica fora do diff.** `app/chamados/services/tarefa_do_dia.py:908`, `app/config/urls.py:19`, `bin/prova_de_casca.py:61`, `app/pautas/tests/test_pauta_do_dia.py:95`, `bin/pre-push.sh:198`. |
| **(c) Rodar o elo na UI** | O executor efetivo fixa `saas_core` em dois pontos de `bin/encadeado.sh`. Uma exceção no shell dispensa mudança em `crons.py`. Uma solução declarativa por elo exige mudar `ENC`, `corrente`, o command que renderiza e o executor. O contrato do acervo e dos leitores permanece o mesmo. O custo da frota passa a disputar a casca que serve admin e a sonda no core ainda pode cair. `bin/encadeado.sh:102`, `bin/encadeado.sh:104`, `app/config/crons.py:36`, `app/config/crons.py:1916`, `app/core/management/commands/crons.py:40`, `bin/deploy.sh:391`, `app/folha/management/commands/lavrar_retrato_folha.py:8`. |
| **(d) Estender a ponte de caminhos literais** | Alterar o catálogo da ponte e o materializador C19 para manter o mesmo `href` para os leitores e o acervo. O padrão já serve ao calendário, mas cobrir todas as ofertas do Retrato exige espelhar paths, argumentos e mudanças de prefixo do URLconf. Reusar só o literal da Central cobre uma parte da classe. **`crons.py` fica fora do diff.** `app/ponto/services/diagnostico_escala.py:39`, `app/pautas/services.py:462`, `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:932`, `app/folha/portas_retencao.py:42`, `app/docs/BACKLOG.md:1101`. |

## 5. Por que os testes passaram e qual é o RED? [nao verificado]

A suíte usa `config.settings.ci`, cujo URLconf inclui a UI. Os testes OS6 mais próximos usam dublê de `django.urls.reverse`. O teste ORM que roda a lavra verifica universo e fila sob o URLconf da suíte. O teste de escritor usa fechamentos aprovados e um colaborador sem código. A prova de casca importa as árvores de rotas e o smoke de deploy usa GET. Já existe teste sob `config.urls_core` para a Pauta do Dia, pelo incidente anterior. `bin/suite.sh:895`, `app/config/settings/ci.py:5`, `app/config/urls_ci.py:7`, `app/folha/tests/test_os6_botao_do_dia_c2.py:104`, `app/folha/tests/test_os6_botao_do_dia_c6.py:52`, `app/chamados/tests/test_e3_portas_tarefa.py:380`, `app/folha/tests/test_retrato_folha_contador.py:245`, `bin/prova_de_casca.py:72`, `app/docs/RELATO.md:376`, `app/pautas/tests/test_pauta_do_dia.py:83`.

**RED proposto, só texto.**

1. Monte a fixture ORM de empresa visível, colaborador com código Domínio, vínculo e fechamento, célula `furo` e chamado local com ação `decidir`. Congele a data dentro da competência e semeie foto anterior para a mesma chave. Afirme as precondições `furo_espelho` e alvo C19 `chamados:painel_gestao` para o colaborador e chamado da fixture. `app/chamados/tests/test_e3_leitores_c17_chamadores.py:34`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:74`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:126`, `app/chamados/tests/test_e3_portas_tarefa.py:338`.
2. Com `override_settings(ROOT_URLCONF='config.urls_core')` e sem URLconf residual na thread, chame `call_command('lavrar_retrato_folha', '--apply', '--empresa', ..., '--mes', ..., '--ano', ...)` com escritor, C19 e resolver reais. Afirme sucesso, uma foto na chave, avanço de `lavrado_em` e publicação diária com rota, consulta, data, ação e chamado corretos. Hoje a falha prevista é `NoReverseMatch` em `:913`, antes do `update_or_create`. RED executado **[nao verificado]**. `app/pautas/tests/test_pauta_do_dia.py:83`, `app/folha/management/commands/lavrar_retrato_folha.py:65`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/chamados/services/tarefa_do_dia.py:913`.
3. No teste da borda UI, confira o botão real com `colab_id` e `chamado_id`, a variante `validar` com `pergunta_id`, e a recusa sem permissão. Repita a leitura com foto de `href` pronto e com o formato legado. A sonda sob core deve produzir os mesmos estados da gaveta para a fixture. `app/chamados/services/tarefa_do_dia.py:889`, `app/chamados/services/tarefa_do_dia.py:1041`, `app/chamados/services/tarefa_do_dia.py:1101`, `app/folha/tests/test_os6_botao_do_dia_c2.py:328`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.

## CENSO

**leitores:** Retrato HTML/parcial, PDF e Raio-X em `app/folha/views_retrato.py:194`, `app/folha/views_retrato.py:394`, `app/folha/views_retrato.py:520`. Frescor em `app/folha/retrato_folha.py:1431`. Gaveta e sonda em `app/colaboradores/views.py:1043`, `app/folha/management/commands/sondar_botoes_do_retrato.py:43`. Vigia em `app/folha/vigia_retido_calado.py:59`. Destinos, deduplicação e transformação em link em `app/chamados/services/tarefa_do_dia.py:1101`, `app/cha

[truncado em 20000 de 22682 caracteres]

## 12/12 12:16 · sessao d24dc3e13d85 · SELOS-GRAVAM-NA-RAIZ · construtor · origem=Code

RESUMO: vermelho | proximo: rodar os dois testes de produto e seus mutantes na sessao | onde: app/chamados/tests/test_o261e_f1_porta_encerramento.py:162

A pista completa retornou `0`, com 52 casos OK e 65 REDs esperados. O selo de módulos vazios retornou `0`. O selo do censo retornou `1` só pelos dois órfãos L-111, `irma_da_validacao` e `pais_segurados_pela_conversa`, com zero escritores fora da porta e os 11 casos D4 passando. `bin/tests/test_suite_pouso_na_pista.sh:1018` `bin/tests/test_selo_nao_nasce_vazio.sh:81` `bin/tests/test_esmeril_chamado_censo.sh:44` `app/chamados/services/validacao.py:210` `app/chamados/juizes.py:2830`

### Evidência A/B

Injetei `128` em cada leitura de `git ls-files` e `55` em cada `cp`, separadamente, em cópias de `mktemp`. As leituras usaram uma lista sintética de arquivos rastreados. Os `cp` da outra raiz e da reposição do mutante foram exercitados com os casos correspondentes selecionados na cópia temporária. `bin/tests/test_selo_nao_nasce_vazio.sh:29` `bin/tests/test_suite_pouso_na_pista.sh:810` `bin/tests/test_suite_pouso_na_pista.sh:1026`

| Passo | `7f7f38cf1` | `HEAD` |
|---|---|---|
| Módulos vazios | `0`, stderr vazio, stdout de OK | `1`, stderr `selo_nao_nasce_vazio: VERMELHO -- preparo falhou: git ls-files da candidata (modulos vazios)` `bin/tests/test_selo_nao_nasce_vazio.sh:29` |
| Módulos sem caso | `0`, stderr vazio, stdout de OK | `1`, stderr `selo_nao_nasce_vazio: VERMELHO -- preparo falhou: git ls-files da candidata (modulos sem caso)` `bin/tests/test_selo_nao_nasce_vazio.sh:43` |

Os nove `cp` retornaram `1` nas duas versões. Em `7f7f38cf1`, todos tiveram stderr vazio. No `HEAD`, cada stderr veio com o prefixo `suite_pouso_na_pista: VERMELHO -- preparo falhou: ` seguido do passo abaixo. `bin/tests/test_suite_pouso_na_pista.sh:4`

| Passo em stderr no `HEAD` | Onde na cópia c6 |
|---|---|
| `cp da fixture app para o commit` | `bin/tests/test_suite_pouso_na_pista.sh:25` |
| `cp do juiz da candidata para a fixture` | `bin/tests/test_suite_pouso_na_pista.sh:56` |
| `cp de appB para restaurar a fixture` | `bin/tests/test_suite_pouso_na_pista.sh:362` |
| `cp da fixture bin para a outra raiz` | `bin/tests/test_suite_pouso_na_pista.sh:810` |
| `cp do suite.sh da base de transporte` | `bin/tests/test_suite_pouso_na_pista.sh:979` |
| `cp do suite.sh da base de coleta` | `bin/tests/test_suite_pouso_na_pista.sh:984` |
| `cp do suite.sh da base informada` | `bin/tests/test_suite_pouso_na_pista.sh:1006` |
| `cp do suite.sh da candidata` | `bin/tests/test_suite_pouso_na_pista.sh:1017` |
| `cp do suite.sh para repor a fixture do mutante` | `bin/tests/test_suite_pouso_na_pista.sh:1026` |

No dublê `arvore_do_push.sh`, as falhas de `mktemp` e `cp` deram `1` com stderr vazio em `7f7f38cf1` e no `HEAD`. Na cópia c6, ambas deram `1` com o mesmo prefixo de preparo e, respectivamente, `mktemp da arvore do push` e `cp da fixture app para a arvore do push`. `bin/tests/test_suite_pouso_na_pista.sh:30` `bin/tests/test_suite_pouso_na_pista.sh:38` `bin/tests/test_suite_pouso_na_pista.sh:39`

### D4

O caso `classe homonima interna` cobra uma escrita interna contada e o par externo isento. No mutante em diretório temporário, retirei apenas `and isinstance(pais.get(classe), ast.Module)`. Só o caso novo falhou no D4, com `rc=1`. O censo encontrou duas ocorrências para `self.status_local = novo`, contou ambas fora da porta e conservou a restauração externa como isenta. `bin/tests/test_esmeril_chamado_censo.sh:155` `bin/tests/test_esmeril_chamado_censo.sh:188` `bin/esmeril_chamado_censo.py:113` `bin/esmeril_chamado_censo.py:246`

### Produto

O primeiro teste captura `UPDATE`, `INSERT` e `DELETE` na janela e relê o mesmo PK enquanto o C6 vê `resolvido` na instância. O segundo injeta a exceção no C6 e cobra que o mesmo objeto de exceção suba e que a mesma instância recupere o status anterior. A sintaxe passou. A execução com Django e os dois REDs de produto ficam [nao verificado]. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:163` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:188`

**Mutante A.** Grava o pós-estado dentro da janela. O RED esperado é SQL de escrita capturado e pós-estado visível na leitura do mesmo PK. `app/chamados/models.py:384` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:182`

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -382,6 +382,7 @@
         _antes = self.status_local
         self.status_local = novo  # pos-estado em memoria (O261-E F1); volta no finally
         try:
+            self.save(update_fields=['status_local'])
             # IDENTITY MAP (N1-PERGUNTAS-DO-APP, aval Ronald N1-IDENTITY-MAP 04/11 18:0x): uma instancia do colaborador por
             # laco (`chamados/juizes.py::um_colaborador_por_identidade`), nao uma por pergunta.
             for _p in um_colaborador_por_identidade(ancoradas):
```

**Mutante B.** Move a restauração para depois do `finally`. O RED esperado é a instância reter `resolvido` quando a exceção sobe. `app/chamados/models.py:397` `app/chamados/tests/test_o261e_f1_porta_encerramento.py:204`

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -395,7 +395,8 @@
                 if pergunta_viva(_p, **corte):
                     _vivas.append(_p)
         finally:
-            self.status_local = _antes
+            pass
+        self.status_local = _antes
         return _vivas
 
     def _plano_pergunta_viva(self, novo, **corte):
```

**Fila.** A variante do laudo que libera com carimbo ausente só quando `ENC_LOG` está preenchido, e a cobertura do censo para `bulk_update` e `update(**dict)`. O selo esvazia `ENC_LOG`, e o detector ORM usa uma lista de verbos e nomes explícitos de argumentos. `bin/tests/test_furo_encadeado_ao_cartorio.sh:114` `bin/esmeril_chamado_censo.py:60` `bin/esmeril_chamado_censo.py:136`

## 12/12 12:15 · sessao ab70733cfabe · - · - · origem=Ronald (tmux)

- O `reverse()` de `app/chamados/services/tarefa_do_dia.py:913` alcança o cron da lavra e a sonda avulsa de botões. Ambas falham sob `config.urls_core` quando chegam a um destino, pois o core só registra `health/` e `api`. A sonda também pode cair pela leitura de agregados ou de retrato legado. `app/config/urls_core.py:4`, `app/config/crons.py:787`, `app/config/crons.py:1687`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1037`, `app/folha/portas_retencao.py:261`, `app/folha/portas_retencao.py:323`.
- `ponto/services/ausencia.py:76` falharia se a recusa de férias fosse executada sob o core. Os comandos de escalonamento, cura sem fim e rejulgamento filtram férias. H06 compara com sua lista fechada de faltas e atestados. Regularização, abandono e declaração fixam `falta`. O espelho de férias entrega o agendamento e pula dias já vinculados. Nenhuma quebra em entrada normal do core foi encontrada. `app/ponto/services/ausencia.py:1168`, `app/ponto/services/ausencia.py:1384`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:34`, `app/ponto/management/commands/rejulgar_status_por_tipo.py:27`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:48`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:142`, `app/ponto/services/regularizacao.py:116`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/declarar_dia.py:214`.
- Tag do modal, bloco HTML da porta de export, drawer de diagnóstico e retorno contextual são caminhos da UI. A API WebView também só está no urlconf da UI. Seus respectivos `reverse()` quebrariam com a configuração do core se chamados. `app/chamados/services/tarefa_do_dia.py:905`, `app/chamados/templatetags/chamados_tags.py:18`, `app/folha/porta_export.py:1447`, `app/folha/views.py:296`, `app/folha/views.py:354`, `app/colaboradores/services/drawer.py:131`, `app/colaboradores/services/drawer.py:163`, `app/colaboradores/views.py:3049`, `app/core/respostas.py:85`, `app/core/respostas.py:102`, `app/api/urls.py:65`, `app/api/views.py:3024`.
- O outbox chega à Pauta de dia, cujo link de calendário já vem de `TELA_CALENDARIO`. Existem a base da Central e links com `colab_id` fora da UI. O descritor exato do cartão com `chamado_id` e `pergunta_id` opcional nasce no C19. `app/chamados/reconciliador.py:1608`, `app/chamados/services/fabrica_da_celula.py:275`, `app/pautas/services.py:192`, `app/pautas/services.py:462`, `app/pautas/semanal.py:136`, `app/chamados/services/cobranca.py:274`, `app/escala/services/cadastro_realidade.py:15`, `app/chamados/services/tarefa_do_dia.py:890`.
- O `href` diário é persistido em `linhas[].tarefas_retencao[].enderecos[]`. Os consumidores diretos são a projeção de link e a deduplicação. A gaveta com contexto usa o verbo/data gravados e o endereço diário vigente do mesmo C19, mais os destinos agregados da foto. A ferramenta Haiku `o_que_segura` usa o mesmo publicador para devolver links do diagnóstico individual. `app/chamados/services/tarefa_do_dia.py:916`, `app/folha/portas_retencao.py:309`, `app/folha/fora_da_folha.py:267`, `app/folha/retrato_folha.py:1259`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/chamados/services/tarefa_do_dia.py:1156`, `app/chamados/services/tarefa_do_dia.py:1164`, `app/folha/retrato_folha.py:1037`, `app/folha/fora_da_folha.py:315`.

## 12/12 12:14 · sessao f27859a305d7 · - · - · origem=Ronald (tmux)

**Impacto da foto parada em 05/12.** A lavra monta a lista inteira antes de atualizar a chave empresa/competência. A exceção preserva a foto anterior dessa chave. O laço pode já ter gravado chaves anteriores na rodada. `app/folha/management/commands/lavrar_retrato_folha.py:56–79`.

| Leitor | Efeito |
|---|---|
| Retrato HTML/parcial | Status, motivos, dono e dias vêm da foto, com cadastro vivo e filtros aplicados na leitura. Competência inteiramente ausente mostra “Sem retrato lavrado”. `app/folha/views_retrato.py:194–214,225–232,279–296,325–349`, `app/templates/folha/_retrato_lista.html:17–21`. |
| Frescor | Só avalia competências atual e anterior e compara `lavrado_em` com `Max(FechamentoMensal.atualizado_em)`. Exibe `DESATUALIZADO` se o fechamento for posterior. Sem fechamento mais novo, mantém a hora antiga na barra. A view filtra o aviso para empresas que têm foto, de modo que falta parcial pode ficar sem aviso. O contador `retratos_desatualizados` é órfão de produção. `app/folha/retrato_folha.py:1387–1402,1427–1464,1467–1474`, `app/folha/views_retrato.py:203–214`, `app/templates/folha/_retrato_barra.html:22`, `app/docs/BACKLOG.md:2598`. |
| PDF do Retrato e Raio-X | Usam o mesmo recorte velho. O PDF pode sair recém-gerado sem aviso de frescor e com os dados antigos. O Raio-X pode combinar esse recorte com placar de aceite vivo quando o filtro Colab está ativo. Não há segunda foto por chave para o comparativo ontem–hoje. `app/folha/views_retrato.py:394–401,426–456,474–488,520–557`, `app/folha/retrato_folha.py:761–786`, `app/docs/BACKLOG.md:1683`. |
| Gaveta e sonda | Combinam foto velha com disponibilidade atual. Datas e verbos vêm da foto, ações diárias voltam ao C19 e passam pelo portão vigente. Botões agregados podem ler endereços gravados. A sonda conta cobertura contra o universo daquela foto. `app/colaboradores/views.py:944–950,1040–1061`, `app/folha/retrato_folha.py:1034–1062`, `app/folha/portas_retencao.py:247–262`, `app/folha/management/commands/sondar_botoes_do_retrato.py:43–87`. |
| Vigia retido calado | Na corrente, fica sem execução. Avulso, usa competências atual/anterior, a lista de bloqueados gravada e o C5 vivo para distinguir roteados. Detecta falta de foto ou universo cego, mas aceita foto velha existente. `app/config/crons.py:1718–1720`, `app/folha/vigia_retido_calado.py:59–101`, `app/folha/management/commands/vigiar_retido_calado.py:16–42`. |
| Preview, Raio-X e PDFs do export | Consultam `classificar_export`, e o PDF de validação usa também a montagem do TXT. O preview mostra o estado da porta, que pode estar sem medição. `app/folha/views.py:317–318,353–354,574–577,848–849,857–875`, `app/folha/validacao_pdf.py:58–69`. |
| TXT e porta | A foto não alimenta valores, aprovação nem bytes do TXT. O POST consulta a porta, recalcula a apuração, lê turnos em `FechamentoMensal`, classifica e monta as linhas. Histórico baixa o conteúdo persistido. Sem o elo do selo, a porta exige carimbo verde do próprio dia, empresa, competência e tentativa concluída. Sem ele, o clique pode disparar medição independente da corrente e o TXT aguarda ou recusa. Quantos exports foram afetados em produção [nao verificado]. `app/folha/views.py:133–140,155–188,226–269,536–550`, `app/folha/porta_export.py:1390–1428,1453–1467,1483–1496`. |

**Oito elos sem suas saídas.**

1. `vigiar_pausa_export`: perde stdout e alarme de barrado só por pausa, dia retido isento e censo cego. Lê `FechamentoMensal` e `motivos_retencao_celula` ao vivo, embora o comentário do cron fale da foto. `app/config/crons.py:1711`, `app/folha/services/vigia_pausa.py:100–142`, `app/folha/management/commands/vigiar_pausa_export.py:43–51`.
2. `vigiar_retido_calado`: perde stdout de bloqueados, calados, roteados, falta de leitura e alarme de cego/competência ausente. `app/config/crons.py:1718`, `app/folha/vigia_retido_calado.py:105–118`, `app/folha/management/commands/vigiar_retido_calado.py:16–42`.
3. `vigiar_fio_morto`: perde stdout, alarme e renovação do carimbo de frota `app/logs/fio_morto.json`. O painel marca `NAO MEDIDO` acima de 26 h. `app/config/crons.py:1774`, `app/chamados/management/commands/vigiar_fio_morto.py:117,133–152,268–306`, `bin/fio_estado.py:66,127–145`.
4. `vigiar_carimbo_sem_registro`: perde censo e alarme sobre pergunta validada sem registro no espelho. `app/config/crons.py:1812`, `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:56–78`.
5. `vigiar_ausencia_x_veredito`: perde censo e alarme de cego sobre célula que acusa embora ausência aprovada cubra o dia. `app/config/crons.py:1819`, `app/ponto/management/commands/vigiar_ausencia_x_veredito.py:37–56`, `app/ponto/services/vigia_ausencia_veredito.py:63–68`.
6. `vigia_pareador_celula`: perde censo e alarme de cego sobre borda órfã de par fechado. `app/config/crons.py:1825`, `app/ponto/management/commands/vigia_pareador_celula.py:56–74`.
7. `lavrar_cxr_do_motor`: não grava o `MetricaSnapshot` diário `cxr_do_motor`. C12 fica na última lavra e sua projeção percolab devolve `None` se a competência não tiver cobertura. Essa projeção também serve aos donos C5/C11 e à razão de sobra na grade. `app/config/crons.py:1836`, `app/ponto/management/commands/lavrar_cxr_do_motor.py:27–41`, `app/ponto/services/cxr_na_lista.py:24,142–184`, `app/escala/services/cadastro_realidade.py:205–233,446–465,586–597`, `app/escala/utils.py:1028–1055`.
8. `selo_leitores_no_mesmo_numero`: perde as tentativas e os carimbos da competência corrente das empresas ativas em rollout, a recusa crítica nos resultados ruins e a varredura de tentativas abertas. `app/config/crons.py:1846`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–51,70–77,195–222`, `app/folha/porta_export.py:804–843,1291–1316`.

O `rc=1` do retrato fica no placar, não cria carimbo de fim e aciona `cron_quebrado`. O script tenta cada elo, que aguarda o carimbo do próprio gatilho e expira antes de invocar `cron_run.sh`, deixando a ausência no log do encadeado. `vigiar_retido_calado` e `vigiar_fio_morto` são ramos irmãos. `vigiar_txt_dominio` precede a falha e segue como vigia do TXT vigente x gravado. `bin/cron_run.sh:11–35`, `bin/encadeado.sh:54–68,81–104`, `app/config/crons.py:1647,1687,1718,1774`, `app/folha/management/commands/vigiar_txt_dominio.py:59–72`.

## 12/12 12:12 · sessao 175f0039068f · - · - · origem=Ronald (tmux)

O precedente direto é **NOREVERSE-UI-NO-CORE**, cujo item pede censo de `reverse` chamado pelo core e RED sob `config.urls_core`. A correção anterior resolveu a Pauta do Dia, que hoje usa o endereço de calendário já publicado pela ponte. Os literais de Central da pauta semanal, da cobrança e do Cadastro x Realidade são links parciais. A publicação com `colab_id`, `chamado_id` e `pergunta_id` quando cabível está no C19. Fontes `app/docs/BACKLOG.md:1101-1102`, `app/pautas/services.py:462-467`, `app/ponto/services/diagnostico_escala.py:39-45`, `app/pautas/semanal.py:136`, `app/chamados/services/cobranca.py:269-282`, `app/escala/services/cadastro_realidade.py:15,784,809`, `app/chamados/services/tarefa_do_dia.py:889-898,919-923`.

O corte **OS6-BOTAO-DO-DIA** exige a porta da data publicada pelo mesmo juiz e veda regra própria na gaveta, rota nova ou botão genérico. A L-001 pede cura na origem, a L-002 preserva uma autoridade e a L-007 preserva um escritor. O corte O256 exige ler os retratos gravados. Fontes `app/docs/PROMPTS.md:3499`, `app/docs/BACKLOG.md:2380`, `app/docs/LEIS.md:59-65`, `app/docs/CORTES.md:409`.

A suíte corrente injeta `config.settings.ci`, cujo `config.urls_ci` inclui `chamados`. Os casos OS6 em memória usam o dublê de `django.urls.reverse`. O teste ORM da lavra valida universo e fila sob o URLconf da suíte. Já existe um teste sob `config.urls_core` para a Pauta do Dia, pelo antecedente. O deploy da OS6 registrou smoke GET 200/302. Fontes `bin/suite.sh:895-896`, `app/config/settings/ci.py:5`, `app/config/urls_ci.py:7-10`, `app/folha/tests/test_os6_botao_do_dia_c2.py:33-48,104-109`, `app/folha/tests/test_os6_botao_do_dia_c6.py:36-64,66-87`, `app/chamados/tests/test_e3_portas_tarefa.py:380-399`, `app/pautas/tests/test_pauta_do_dia.py:83-103`, `app/docs/RELATO.md:376,383`.

**RED proposto.** Use a fixture ORM de célula `furo` com chamado local que publica `decidir`, mais empresa visível, código Domínio, `FechamentoMensal` e data congelada dentro da competência. Confirme a retenção `furo_espelho` e o alvo `chamados:painel_gestao`. Sob `override_settings(ROOT_URLCONF='config.urls_core')`, chame `call_command('lavrar_retrato_folha', '--apply', '--empresa', ..., '--mes', ..., '--ano', ..., stdout=StringIO())` com resolvedor, destino e escritor reais. Afirme sucesso, avanço de `lavrado_em` e registro diário com alvo e consulta corretos. No código atual a falta de namespace causa `NoReverseMatch` antes de `update_or_create`. Depois verifique o link e a permissão na borda de apresentação e repita com `validar` e `pergunta_id`. Fontes `app/chamados/tests/test_e3_leitores_c17_chamadores.py:74-104,125-133`, `app/chamados/tests/test_e3_portas_tarefa.py:338-370,380-387`, `app/config/urls_core.py:4-7`, `app/chamados/services/tarefa_do_dia.py:908-923`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`. RED não executado [nao verificado].

Para (a), `link_do_endereco` e `chave_do_endereco` são os dois pontos de contrato relevantes, `o_que_segura` também entrega links, e a autorização usa a identidade estruturada do cartão. O acordo é preservar as faces antiga e nova do JSON e centralizar a formatação, mantendo seleção e validação no C19. Para (b), `config.urls` importa `tenants.views`, e há prova de que importar esse URLconf na CI sem `TENANT_MODEL` contamina a suíte. Use prova separada na casca real ou configuração explícita de CI com paridade. Para (c), o executor fixa `saas_core` em `bin/encadeado.sh`. Fontes `app/chamados/services/tarefa_do_dia.py:1041-1054,1101-1129,1132-1168`, `app/folha/fora_da_folha.py:315-323`, `app/config/urls.py:19`, `app/pautas/tests/test_pauta_do_dia.py:95-103`, `bin/pre-push.sh:198-199`, `bin/encadeado.sh:102-104`.

## 12/12 12:06 · sessao 8416797086b8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e rodar a suite, depois opus verificador | onde: app/ponto/portas/celula.py:1341

Corrigi os itens 1, 2, 3 e 4a na cópia. O recorte em memória passou com **179 testes**. Os quatro mutantes abaixo passaram em `git apply --check` e, executados em memória um por vez, falharam nas asserções indicadas. ORM, suite inteira e C8 **[nao verificado]**. O recorte ORM exige Django, e o import de `django.contrib` falhou neste ambiente. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:306` · `app/ponto/tests/test_os6_turno_aberto_saida.py:712` · `app/chamados/tests/test_os6_relogio_memoria.py:662` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:544` · `app/ponto/tests/test_lastro_rele_o_chamado.py:17`

### 1. A lavra comum publica a foto

`emitir_evento_celula` grava `publicacao` no JSON e usa o valor para carregar as opções da frota. A reescrita de folga já passava `True`. Agora `salvar_e_emitir` também passa `True` fora da frota e da unidade. Na fila, `_vinculo_da_lavra` exige um booleano e `_publicacoes_da_foto` usa `True` para encontrar a publicação ainda sem baixa, inclusive no teto. O C20 voltou a exigir `True`, e o selo de origem esgotada passou a usar uma lavra comum. `app/ponto/portas/celula.py:1172` · `app/ponto/portas/celula.py:1318` · `app/ponto/portas/celula.py:1341` · `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1820` · `app/chamados/reconciliador.py:1920` · `app/chamados/tests/test_c20_juiz3_outbox.py:301` · `app/ponto/tests/test_folha_online_defasagem.py:189`

**RED.** O mutante volta a gravar `False` para a lavra comum. O selo em memória falha no argumento de emissão. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:306`

Labels de `manage.py test`:

```text
ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk
ponto.tests.test_cadastro_futuro_c5.C5Test.test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha
chamados.tests.test_c20_juiz3_outbox.ConsumidorJulgaAPremissa.test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo
ponto.tests.test_folha_online_defasagem.FolhaOnlineDefasagemTest.test_RED_publicacao_esgotada_mantem_a_mesma_foto_pendente_com_diagnostico
```

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1338,7 +1338,7 @@ def salvar_e_emitir(cel, campos, *, lavrados=None, recalculo_no_outbox=False):
             em_unidade = frota is None and unidade_da_lavra(cel.colaborador_id, using) is not None
             # Um save parcial pode deixar na instância campos de uma foto anterior.
             gravada = type(cel).objects.using(using).get(pk=cel.pk)
-            origem = emitir_evento_celula(gravada, publicacao=True)
+            origem = emitir_evento_celula(gravada, publicacao=frota is not None or em_unidade)
         if entrega_mensal:
             if frota is not None:
                 frota.dias.add(cel.data)
```

### 2. A trilha exige veto na porta do carimbo

A recusa de admissão encerra o processamento daquela pergunta. Para a pergunta admitida, o veto consultado por `carimbar` alimenta o coletor, e o consumidor grava `pergunta_retida_competencia_entregue`. Ajustei o controle positivo para admitir setembro e manter a prova de retenção e de rollback quando o `INSERT` da trilha falha. `app/chamados/reconciliador.py:847` · `app/chamados/models.py:3750` · `app/chamados/services/fio.py:1825` · `app/chamados/reconciliador.py:2100` · `app/ponto/tests/test_os6_turno_aberto_saida.py:141` · `app/ponto/tests/test_os6_turno_aberto_saida.py:665`

**RED.** O mutante consulta o veto depois da recusa de admissão. A pergunta 23 ganha uma trilha no cenário que exige lista vazia. `app/ponto/tests/test_os6_turno_aberto_saida.py:712`

```text
ponto.tests.test_os6_turno_aberto_saida.SaidaDepoisDaVarreduraTest
chamados.tests.test_e4c_b2b_f0_espinha.SeloEspinhaDesligadaTest.test_censo
```

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -846,6 +846,11 @@ def retratar_perguntas_absolvidas_por_celula(colab, *, agora=None, estrito=False
                                                      estrito=estrito, **corte):
                 origens = _origens_da_celula(p.celula)
                 if not _origens_admitidas(frescas[0].disputa.colaborador, origens):
+                    if origens is None and estrito:
+                        # Fora da unidade não há carimbo. A retenção do fato ainda precisa chegar ao coletor.
+                        from chamados.services.fio import reter_se_vetada
+
+                        reter_se_vetada(p)
                     continue
                 try:
                     with transaction.atomic(), _efeito_da_lavra(p.disputa.colaborador, origens):
```

### 3. A releitura usa `eventos_pendentes`

Sob a trava, a fila usa o seletor comum no mesmo alias e acrescenta `colaborador_id` e `criado_em__lte=agora`. **RED.** O mutante repõe os predicados locais. O evento da mesma célula que o seletor excluiu recebe baixa. `app/chamados/reconciliador.py:1585` · `app/chamados/reconciliador.py:1792` · `app/chamados/tests/test_os6_relogio_memoria.py:662`

```text
chamados.tests.test_os6_relogio_memoria.OutboxRelogioTest.test_RED_evento_chegado_na_primeira_consulta_entra_no_lote_com_seu_instante
```

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1775,7 +1780,7 @@ def _consumir_unidade_celula(colab_id, selecionados, agora, out, using, lidos):
     from chamados.models import PerguntaDisputa
     from chamados.services.fabrica_da_celula import perguntar_por_eventos
     from colaboradores.models import Colaborador
-    from escala.models import CelulaDia
+    from escala.models import CelulaDia, EventoCelula
     from ponto.portas.celula import identidade_da_conexao, identidade_da_lavra
     from ponto.services.ponta_pequena import decidir_eventos
 
@@ -1791,7 +1796,10 @@ def _consumir_unidade_celula(colab_id, selecionados, agora, out, using, lidos):
                 using = banco[0]
                 if using == DEFAULT_DB_ALIAS:
                     PerguntaDisputa.trava_na_ordem(colab_id)
-                pendentes = eventos_pendentes(using=using).filter(colaborador_id=colab_id, criado_em__lte=agora)
+                pendentes = EventoCelula.objects.using(using).filter(
+                    colaborador_id=colab_id, criado_em__lte=agora,
+                    processado_em__isnull=True, tentativas__lt=MAX_TENTATIVAS_EVENTO,
+                )
                 fila = pendentes.filter(celula_id__in={e.celula_id for e in selecionados})
                 # O financeiro preserva a ordem de travas do mensal. A unidade de chamados só trava eventos prontos.
                 prontos = [e.pk for e in fila.exclude(pk__in=lidos - selecionados_ids)
```

### 4a. O lastro admite a célula antes de interpretar a ata

Na c82, `marcos_acesos` interpretava a ata antes da admissão. Uma lâmpada malformada de A podia entrar em `falhas` e reverter o savepoint da unidade de B. Agora o lastro consulta a admissão antes de chamar `marcos_acesos`. Se a ata de uma célula admitida falhar, a exceção continua registrada em `falhas`, e o consumidor reverte a unidade antes da baixa. `app/ponto/services/lastro.py:90` · `app/ponto/services/lastro.py:433` · `app/ponto/services/lastro.py:454` · `app/chamados/reconciliador.py:1789` · `app/chamados/reconciliador.py:1858`

**RED.** O mutante volta a interpretar a ata antes da admissão. A lâmpada `None` da célula fora da unidade põe um `AttributeError` na lista que deveria ficar vazia. `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:540`

```text
ponto.tests.test_folha_online_defasagem_c27_fila.TestAdmissaoDoLastroC79.test_RED_lastro_fecha_so_pela_foto_admitida
```

```diff
diff --git a/app/ponto/services/lastro.py b/app/ponto/services/lastro.py
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -431,10 +431,10 @@ def fechar_pelo_marco_colab(colab, falhas=None, *, agora=None, efeito_da_celula=
             if d is None:
                 continue
             cel = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=d).first()
-            if cel is None:
+            if cel is None or marcos_acesos(ch, cel) is not True:
                 continue
             efeito = efeito_da_celula(cel)
-            if efeito is None or marcos_acesos(ch, cel) is not True:
+            if efeito is None:
                 continue
             with efeito:
                 csf = pode_executar_csf(ch, cel, agora=agora, janelas_regen=janelas, quando_aplicavel=True)
```

### 4b. A falha ao gravar o diagnóstico já tem isolamento

Com `DatabaseError` e a mesma conexão e schema, **A fica pendente com a tentativa e o erro anteriores**. O savepoint reverte os diagnósticos daquele bloco, a exceção é registrada e o placar soma uma falha. **B, se já baixou, conserva a baixa**, e o dreno segue para o próximo colaborador dentro do prazo. Confirmei em memória com A falhando, B válido no mesmo lote e C de outro colaborador. Se B também aguardava diagnóstico nesse savepoint, sua atualização também reverte. Se a identidade mudar ou escapar uma exceção de outra classe, a rodada é interrompida. O trecho já implementa esse isolamento, por isso ficou sem alteração. `app/chamados/reconciliador.py:1754` · `app/chamados/reconciliador.py:1870` · `app/chamados/reconciliador.py:1886` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:110`

No ramo de **pedido financeiro**, o erro de escrita do diagnóstico sobe e reverte as baixas daquele bloco. Esse caminho já existia na c42, antes do trecho apontado no item 4b. `app/chamados/reconciliador.py:1748` · `69f2c2380:app/chamados/reconciliador.py:1640`

## 12/12 12:06 · sessao e95ff2e35f71 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: sincronizar o placar com o carimbo, validar a primeira medição da grade e corrigir a instrução de operação | onde: app/config/crons.py:803

## BLOQUEIO

1. **O placar das 08:35 pode ler antes do carimbo do fio morto.** Pelo JSON, o último cartório termina às 07:23:27 e `vigiar_fio_morto` termina às 08:33:33 se os elos rodarem imediatamente em série. A margem é de **87 s**. Se o último carimbo do cartório vier no limite permitido de 07:28:27, o mesmo cálculo põe o fim do vigia às **08:38:33**. Às 08:35, o placar já exige `hoje`, `censo` e `esperado` no arquivo. Sem o carimbo, emite `NAO_MEDIDO` para os dois contadores e sai com 2 em `--alarme`. `depende=` do placar só cita o auditor. Ocorrência no host [nao verificado]. `app/config/crons.py:803`, `app/config/crons.py:1856`, `app/config/crons_duracao.json:10`, `app/config/crons_duracao.json:44`, `app/config/crons_duracao.json:65`, `app/config/crons_duracao.json:120`, `app/config/orcamento_cron.py:40`, `app/chamados/management/commands/vigiar_fio_morto.py:268`, `app/core/management/commands/pipeline_placar.py:93`, `app/core/management/commands/pipeline_placar.py:137`, `app/core/management/commands/pipeline_placar.py:160`.
2. **A troca de grade cria uma janela em que o orçamento do comando novo pode cair para 30 s com uma única falha.** Depois da instalação, a sombra antiga das 04:11 fica fora do horário aceito. Se a única amostra no novo horário for, por exemplo, `dur=1, exit=1`, ela substitui os 11.986 s por 30 s. Sem amostra aceita, ficam os 11.986 s, mas `gerado_em` avança do mesmo jeito. A aceitação de falhas já existia. O que a troca cria é a eliminação do histórico antigo justamente quando muda o comando da sombra e começa a acumular amostras novas. O `check --medir` grava antes de renderizar e a renderização apenas confere se o horário derivado cabe. Primeira medição real [nao verificado]. `app/config/crons.py:386`, `app/config/crons.py:2476`, `app/config/crons_duracao.json:92`, `bin/cron_run.sh:11`, `bin/crons_duracao.py:49`, `bin/crons_duracao.py:89`, `bin/crons_duracao.py:113`, `bin/crons.sh:14`, `app/config/crons.py:284`.
3. **A instrução operacional ficou divergente da grade.** `INFRA.md` ainda manda conferir a sombra contra métricas às **03:20** e informa reload às **03:30**. Pelo orçamento atual a sombra termina às **03:32:46**, ou **03:35** com arredondamento e tolerância. A parede é o backup das **04:00**, métricas roda às **04:07** e o reload às **04:16**. Seguir o horário documentado dá um diagnóstico errado de que a sombra invade o próximo cron e direciona a conferência para a hora errada. `app/docs/INFRA.md:58`, `app/docs/INFRA.md:89`, `app/config/crons.py:241`, `app/config/crons.py:309`, `app/config/crons.py:360`, `app/config/crons.py:436`, `app/config/crons_duracao.json:92`.

## 1. Laudo da c16

**B1 [nao verificado], B2 [nao verificado], B3 [nao verificado], B4 [nao verificado].** O material recebido termina no meio do diff de `bin/encadeado.sh`. O texto do laudo e a entrega da c17 não aparecem no material recebido nem na cópia acessível. A cópia está no diretório do hash pedido, mas veio sem metadados Git que permitam confirmar o commit. Os blobs de `crons.py` e do JSON conferem com o diff fornecido. O brief liga B3 ao pouso com SELO-SO. Aprovação desse portão e instalação no host [nao verificado].

Na árvore, a janela fixa da sombra **cabe**, a passagem de hora do cartório **funciona** e a corrida da empresa 3 às 06:29 **é rejeitada** quando a empresa vem identificada e seu horário instalado é 07:10. As duas entradas que o brief diz existir só no host **estão declaradas** e têm teste de render exato. A igualdade com o crontab real e a origem da medição versionada [nao verificado]. `app/config/crons.py:241`, `app/config/crons.py:346`, `app/config/crons.py:672`, `app/config/crons.py:1614`, `app/config/crons.py:2463`, `app/chamados/tests/test_contract_crons.py:117`, `app/core/tests/test_contract_crons_duracao_horario.py:133`, `app/config/crons_duracao.json:128`.

## 2. Sobreposições e `depende=`

**Dia comum, domingo e segunda têm zero pares no juiz de horários fixos.** Com o JSON da cópia, o cartório das empresas 2, 3 e 4 termina respectivamente às **07:08:48, 07:21:18 e 07:23:27**. Nenhum consumidor fixo com `depende=` começa antes do fim orçado da dependência declarada, inclusive com os elos modelados em série e os cinco minutos de espera da raiz. O juiz compara segundos e aceita intervalos que apenas se encostam. O contrato de dependência arredonda os fins para minutos e a execução dos elos espera arquivos. `app/config/crons.py:644`, `app/config/crons.py:672`, `app/config/crons.py:791`, `app/config/crons_duracao.json:65`, `app/config/orcamento_cron.py:67`, `app/config/orcamento_cron.py:98`, `app/chamados/tests/test_contract_crons.py:259`, `app/chamados/tests/test_contract_crons.py:288`, `bin/encadeado.sh:88`.

Expandi também os disparos excluídos. A tabela conta pares de **disparos** com interseção de duração, incluindo empresas separadamente. Para os elos, usei a simulação em que o primeiro começa às 07:23:27 e cada elo começa no fim orçado do anterior. Ela mede concorrência possível, sem inferir duração real nem disputa de banco. `app/config/crons.py:309`, `app/config/crons.py:398`, `app/config/crons.py:782`, `app/config/crons.py:1967`, `app/config/orcamento_cron.py:17`, `app/config/orcamento_cron.py:70`.

| Pares | Dia comum | Domingo | Segunda |
|---|---:|---:|---:|
| Fixos × fixos | 0 | 0 | 0 |
| Fixo × minuto fixo com hora `*` | 37 | 38 | 38 |
| Fixo × minuto `*` ou `*/N` | 1.991 | 2.018 | 2.014 |
| Minuto fixo com hora `*` × minuto `*` ou `*/N` | 1.512 | 1.512 | 1.512 |
| Minuto `*` ou `*/N` × minuto `*` ou `*/N` | 33.816 | 33.816 | 33.816 |
| Elo × fixo | 57 | 58 | 60 |
| Elo × minuto fixo com hora `*` | 10 | 10 | 10 |
| Elo × minuto `*` ou `*/N` | 504 | 504 | 504 |

- **Hora `*` e minuto `*`/`*/N`.** Cada linha dispara pela própria expressão. Por exemplo, SLA coincide com o backup às 04:00 e `vigia_arvore.sh` com a medição às 04:05. `consumir_eventos_celula` e `acorda.py` entram a cada minuto, inclusive durante a sombra e o cartório. O outbox pula se outro consumidor detiver a exclusão, `vigia_arvore.sh` pula com a própria trava ocupada e `acorda.py` espera sua trava. Essas travas têm escopo próprio. A exclusão do juiz abrange toda essa classe de horários. `app/config/crons.py:309`, `app/config/crons.py:323`, `app/config/crons.py:347`, `app/config/crons.py:352`, `app/config/crons.py:430`, `app/config/crons.py:434`, `app/config/orcamento_cron.py:70`, `bin/vigia_arvore.sh:25`, `bin/acorda.py:218`, `app/chamados/management/commands/consumir_eventos_celula.py:17`.
- **Elos.** A corrente aguarda os três carimbos do cartório e cada elo aguarda seu gatilho. A trava e o carimbo próprio controlam repetição. Falta de carimbo no prazo dá exit 2. A corrente pode rodar junto dos crons de relógio. Na simulação, `apurar` cruza geofence/2 às 07:24, `disparar_perguntas` cruza geofence/3 e /4 às 07:25/26, `lavrar_he_pendente` ocupa **07:27:36–08:22:20** e atravessa o auditor, e o selo final ocupa **08:53:18–09:08:52** e cruza esmeril e pautas. Domingo acrescenta `vigiar_motor_autoridade` às 08:36. Segunda acrescenta `detectar_vinculo_divergente` às 07:36, `vigiar_familia_ausencia` às 08:42 e `vigiar_familia_escala` às 09:06. O ensaio da sombra ordena elos por minuto sintético e executa um comando por vez, portanto esse ensaio não mede a concorrência. `app/config/crons.py:529`, `app/config/crons.py:583`, `app/config/crons.py:644`, `app/config/crons.py:695`, `app/config/crons.py:791`, `app/config/crons.py:1645`, `app/config/crons.py:1928`, `app/config/crons.py:2074`, `app/config/crons_duracao.json:44`, `app/config/crons_duracao.json:88`, `bin/encadeado.sh:82`, `bin/sombra.sh:478`.

## 3. Entradas que mudam a medição

| Entrada ou condição | Resultado |
|---|---|
| `27 6 * * *` + 43 ou +55 | Render e medidor chegam a **07:10** e **07:22**. `50 23 * * *` +15 chega a 00:05. `50 23 * * 1` +15 é recusado no render. `50 6 * * 1` +1440 passa e preserva segunda, embora o deslocamento seja até terça. `50 * * * 1` +15 gera `5 * * * 1`, incluindo 00:05 de segunda e omitindo 00:05 de terça. `*/10` com passo não zero é devolvido intacto, embora `esperados()` desloque os minutos. `app/config/crons.py:1614`, `app/config/crons.py:1624`, `app/core/management/commands/pipeline_placar.py:40`. |
| Cartório às 06:29 com `emp='3'`, `emp='2'` ou `emp` ausente | Na grade nova, rejeita `3`, aceita `2`, aceita também legado sem empresa usando o slot de `2` e grava esse legado na chave global. Um disparo com `empresa='-'` também aceita qualquer empresa para o filtro. Variantes do mesmo nome e empresa, como os três modos do supra, compartilham slots e chave. `app/config/crons.py:649`, `app/config/crons.py:2457`, `app/config/orcamento_cron.py:11`, `bin/crons_duracao.py:93`. |
| `2026-12-12T10:10:00+00:00` para cartório/3 | É o mesmo instante que 07:10 em São Paulo e é descartado. `07:10+00:00` é aceito. O filtro recorta os caracteres de hora e minuto, ignora offset e calendário, aceita horário ilegível por exceção e libera hora `*`, minuto `*/N` e nome desconhecido. Assim também aceita uma corrida dominical às 07:36 do detector de segunda. `app/config/crons.py:647`, `app/config/crons.py:1618`, `app/config/crons.py:2468`, `app/config/settings/base.py:94`. |
| Linha instalada com outro runner, placar ausente, `crontab -l` falhando ou JSON anterior ilegível | Outro runner deixa um nome declarado sem slot aceito. Placar ausente ou falha de leitura do crontab aborta a medição. JSON anterior inválido perde a base para preservar chaves sem amostra. `dur=0` ou `dur=true` passa como inteiro e pode substituir a chave pelo piso de 30 s. A data é filtrada só pelo piso textual, inclusive, então em 12/12 entra 05/12 e não há limite superior para datas futuras. `bin/crons_duracao.py:42`, `bin/crons_duracao.py:48`, `bin/crons_duracao.py:74`, `bin/crons_duracao.py:89`, `bin/crons_duracao.py:97`, `bin/crons_duracao.py:113`. |

**Primeira medida após instalar.** A referência muda para o crontab novo imediatamente. Se o histórico for todo dos horários velhos, perdem-se as amostras fora dos slots novos de sombra, métricas, scores, reload e das empresas 3/4 do cartório. Cartório/2 mantém o slot 06:27. Os elos continuam contando por nome sem horário, e uma corrida antiga ainda entra se cair na janela do slot novo da própria empresa. Exemplo de borda, `reconciliar_grade` das 06:20 ainda cabe na janela de 06:19–06:21. Cada chave sem amostra preserva o valor anterior. A primeira amostra aceita recalcula aquela chave sem exigir tamanho mínimo de amostra. O JSON leva uma data única para valores de idades diferentes. Quais amostras efetivamente existiam e a comparação com `json_real.json` [nao verificado]. `app/config/crons.py:360`, `app/config/crons.py:386`, `app/config/crons.py:436`, `app/config/crons.py:504`, `app/config/crons.py:672`, `app/config/crons.py:2473`, `bin/crons_duracao.py:48`, `bin/crons_duracao.py:66`, `bin/crons_duracao.py:89`, `bin/crons_duracao.py:113`.

## 4. Escritores, leitores, unidades e fuso

| Campo | Caminho verificado |
|---|---|
| `sched`, `passo`, `por_empresa`, empresa, `args`, `cwd`, `log`, `estagio`, `depende` | `C`/`RAW` e `ENC` declaram. O render expande minutos e empresa, monta comando e caminho do log. O instalador envia o render ao crontab. O medidor lê os cinco campos de agenda, nome e empresa do crontab instalado. B6 lê o render em segundos do dia. O placar deriva `esperado`/`ultimo` em minutos e lê `estagio`/`depende`. O ensaio usa minutos para ordenar e rotular. `app/config/crons.py:29`, `app/config/crons.py:41`, `app/config/crons.py:107`, `app/config/crons.py:2004`, `app/config/crons.py:2011`, `app/config/crons.py:2044`, `app/config/orcamento_cron.py:67`, `app/core/management/commands/pipeline_placar.py:13`, `app/core/management/commands/pipeline_placar.py:40`, `bin/crons.sh:25`, `bin/crons_duracao.py:48`. |
| `nome`, `emp`, `ini`, `fim`, `dur`, `exit` | `cron_run.sh` escreve a identidade recebida no argv, ISO local com offset, duração inteira em segundos e código de saída. O medidor lê `nome`, `emp`, `ini`, `dur`. O placar lê também `exit`, distingue 2 de erro e calcula máximo em segundos. `crons_quebrados` interpreta o offset de `ini` e usa `exit`. Leitor funcional de `fim` nesses caminhos [nao verificado]. `bin/cron_run.sh:4`, `bin/cron_run.sh:13`, `bin/crons_duracao.py:89`, `app/core/management/commands/pipeline_placar.py:63`, `app/core/services/crons_quebrados.py:24`. |
| `dur_s`, `gerado_em`, `janela_dias`, `piso_s`, `folga`, `fonte` | O medidor grava. `dur_s` é p95 × 1,5 arredondado em segundos e com piso 30, por `nome` ou `nome:empresa`. A leitura usa a chave específica, depois o nome global, ou levanta ausência. `inicio_derivado` arredonda o orçamento global para minutos. Os metadados são gravados pelo medidor. Uso deles para validar frescor [nao verificado]. `bin/crons_duracao.py:28`, `bin/crons_duracao.py:95`, `bin/crons_duracao.py:113`, `app/config/crons.py:154`, `app/config/crons.py:284`, `app/config/orcamento_cron.py:11`. |
| `gatilho`, lista de empresas, `prazo_epoch`, carimbos de fim | `corrente()` entrega cinco campos. O orçamentador combina dia de Django, fuso padrão, disparo em hora local, passo em minutos e duração/folga em segundos. O command imprime `log<TAB>cmd gatilho empresas prazo_epoch args`. O shell compara com `date +%s` e procura `logs/fim/<nome>.<emp>.<dia>`. O runner grava esse arquivo em rc 0 ou 2. A comparação do prazo usa segundos Unix dos dois lados. O sufixo de dia do carimbo usa `date` do host nos dois lados. `app/config/crons.py:1967`, `app/config/orcamento_cron.py:32`, `app/core/management/commands/crons.py:45`, `bin/encadeado.sh:58`, `bin/encadeado.sh:71`, `bin/encadeado.sh:89`, `bin/cron_run.sh:22`. |
| `hoje`, `censo`, `esperado` de `fio_morto.json` | O vigia de frota grava data civil e contagens inteiras, além de `medido_em` ISO local. O placar exige a mesma data civil e compara contagens das chaves `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. O vigia usa `timezone.localdate()` e o command do placar usa `date.today()`/`datetime.now()` do processo. Igualdade do fuso efetivo do host, do cron e do processo do placar [nao verificado]. `app/chamados/management/commands/vigiar_fio_morto.py:182`, `app/chamados/management/commands/vigiar_fio_morto.py:277`, `app/core/management/commands/pipeline_placar.py:93`, `app/core/management/commands/pipeline_placar.py:149`, `app/config/settings/base.py:94`. |

## 5–7. Leitores antigos, comandos e dados que chegam mais tarde

- **03:20 e 03:24.** O endpoint de desvio ainda diz 03:20 e devolve o último snapshot de cada empresa. A ferramenta de saúde ainda comenta 03:20 e pode conservar a resposta anterior por 900 s. A nova lavra só começa às 04:07. Scores passa de 03:24 para 04:09 e grava `ScoreColaborador` por mês civil, com leitura pela tela e pelo gerador de alertas. Entre os disparos antigo e novo esses leitores podem mostrar a rodada anterior. Um leitor executável preso literalmente a 03:24 [nao verificado]. `app/api/views_mensageria.py:1177`, `mensageria/nucleo/ferramentas.py:227`, `mensageria/nucleo/ferramentas.py:253`, `app/inteligencia/metricas.py:47`, `app/inteligencia/management/commands/calcular_scores.py:104`, `app/inteligencia/views.py:138`, `app/inteligencia/management/commands/gerar_alertas.py:73`, `app/config/crons.py:436`.
- **03:30 e janela de deploy.** Gunicorn e scripts ainda trazem a hora antiga nos comentários. O selo do host procura só `deploy.sh --reload-agendado`, então dá verde com a linha das 03:30 ou das 04:16. O reload às 04:16 continua pulando `sombra.sh --conferir` e continua recusando migrations pendentes. As travas de raia e os moldes ainda aplicam a janela literal, inclusive 03:40–04:45 para estrutural/tela. Os moldes continuam aptos a avançar antes de 03:40 durante o novo ensaio. O deploy comum ainda exige o carimbo. `app/gunicorn.conf.py:33`, `bin/selo_reciclagem.sh:70`, `bin/deploy.sh:132`, `bin/deploy.sh:186`, `bin/trava.sh:26`, `bin/molde_fatia/cadeia.sh:87`, `bin/molde_autocura/cadeia.sh:84`, `bin/integrador.sh:18`.
- **06:29, 07:17 e outros horários movidos.** 06:29 aparece como histórico e caso de regressão do cartório. Um consumidor operacional com esse literal [nao verificado]. 07:17 consta no relato datado da tela de estrutura sobre `lavrar_vigencia_impossivel`, agora às 08:16. O espelho exibe a prova antiga e não a usa para agendar. A tela de flip ainda diz 07:25, mas consulta a fila na hora e pode mostrar automações pendentes até o novo `--apply` das 07:49. Os testes de feriado às 07:02, isenção às 07:05 e supra às 06:54 exercitam eventos ou o leitor da ata. Os horários antigos nesses testes estão em mensagens e docstrings. O placar de shell comenta esmeril às 08:30, mas chama o comando sob demanda e raspa a saída. `app/core/tests/test_contract_crons_duracao_horario.py:133`, `app/core/espelho_verdade.py:48`, `app/config/crons.py:545`, `app/templates/ponto/flip_fila.html:6`, `app/ponto/views.py:3564`, `app/config/crons.py:757`, `app/chamados/tests/test_varredura_feriado_evento.py:69`, `app/chamados/tests/test_varredura_isentos_evento.py:46`, `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:67`, `bin/placar_code.sh:388`.
- **Mudança de comando.** No diff da obra, `sombra.sh --refazer` ganha `--dump-agora` antes de `--bloco`. Passa a gravar `logs/sombra/dumps/{juliani,public}_agora.dump`, restaurar esses dumps na sombra e carimbar o dia da captura local. `--refazer` grava `SOMBRA_DIA`, `SOMBRA_DUMP`, `SOMBRA_STATUS` e os marcadores da restauração. `--bloco` grava resultados, contagens e status final. `--conferir` lê dia/status e verifica o banco de ensaio. No delta da c16, entram também os dois RAW envelopados. Eles passam a gravar placar, marcas de execução, carimbos e, em falha, podem abrir Pauta de TI. `acorda.py` ainda registra os lançamentos em `disparos.tsv`. O corpo de `acorda_code.sh` fica fora da cópia [nao verificado]. `app/config/crons.py:346`, `app/config/crons.py:386`, `bin/sombra.sh:82`, `bin/sombra.sh:327`, `bin/sombra.sh:427`, `bin/sombra.sh:524`, `bin/sombra.sh:542`, `bin/cron_run.sh:8`, `bin/cron_run.sh:22`, `bin/cron_run.sh:29`, `bin/acorda.py:215`.
- **Quem lê antes de o cartório acabar.** Às **07:00**, SLA lê chamados vivos e pode anexar ocorrência e mandar push antes da retratação da varredura. Às **07:10 e 07:20**, `vigia_de_hora` lê chamados e células e pode reavaliar os alvos elegíveis das empresas que ainda estão rodando. Às **07:15**, reconciliadores leem chamados/perguntas. A cada cinco minutos, `lavrar_perguntas_stale` lê perguntas ligadas a chamados vivos. O consumidor do outbox processa apenas os eventos já publicados. As telas sob demanda podem mostrar `FuroDiario` ou retrato anterior por mais tempo. `apurar`, `disparar_perguntas` e `reconciliar_perguntas_orfas` esperam a corrente. Entre os demais consumidores fixos, geofence às 07:24 tem só **33 s** após o fim orçado da última empresa e lê chamados sem esperar carimbo. `detectar_intervalo_ausente` às 07:30 lê a ata, o supra `--executar` às 07:31 lê a lavra para retratar, e ambos ficam depois do fim orçado. Quais registros, pushes ou telas efetivamente mudariam em produção [nao verificado]. `app/config/crons.py:403`, `app/config/crons.py:426`, `app/config/crons.py:529`, `app/config/crons.py:534`, `app/config/crons.py:649`, `app/config/crons.py:1645`, `app/chamados/management/commands/alertar_chamados_sla.py:30`, `app/ponto/services/vigia_de_hora.py:159`, `app/chamados/management/commands/lavrar_perguntas_stale.py:53`, `app/ponto/management/commands/reconciliar_fantasmas.py:154`, `app/ponto/management/commands/reconciliar_geofence.py:28`, `app/ponto/management/commands/detectar_intervalo_ausente.py:47`, `app/ponto/management/commands/supra_juiz.py:166`, `app/relatorios/views.py:1704`, `app/templates/folha/_retrato_lista.html:20`.



[truncado em 20000 de 23012 caracteres]

_12709 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
