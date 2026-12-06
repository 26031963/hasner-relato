# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 02:04** · publicado em **06/12/2026 02:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 02:04 · sessao ad370773588f · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code rodar o arquivo de testes no Django | onde: app/manage.py:11

leis lidas: `CLAUDE.md:22`, `CLAUDE.md:59`, `CLAUDE.md:123`, `app/docs/BACKLOG.md:1424` (O7), `app/docs/PROMPTS.md:3225` (RED-CERTO), `app/docs/LEIS.md:147` (L-126)

**Cura 5B.** A validação e o carimbo de materialização convergem para o único `strftime` do arquivo. Ele agora formata `timezone.localtime(quando)` com dia e hora, usando o fuso do Django. A fixture fixa de `19/11/2026 01:30Z` exibe `18/11/2026 22:30`. `app/ponto/services/procedencia_batida.py:74`, `app/ponto/services/procedencia_batida.py:99`, `app/config/settings/base.py:94`, `app/ponto/tests/test_procedencia_batida.py:33`

| Ramo | RED no código anterior à cura | Mutante executado em memória |
|---|---|---|
| Validação | O assert esperava `18/11/2026 22:30` e recebeu `Resposta validada em 19/11/2026 por Ana Souza.` `app/ponto/tests/test_procedencia_batida.py:48` | Usar `quando` cru só na validação fez esse assert falhar com `19/11/2026 01:30`. O teste da materialização passou. `app/ponto/services/procedencia_batida.py:99`, `app/ponto/tests/test_procedencia_batida.py:48` |
| Materialização | O assert esperava `18/11/2026 22:30` e recebeu o carimbo com `19/11/2026 por Ana Souza.` `app/ponto/tests/test_procedencia_batida.py:55` | Usar `quando` cru só na materialização fez esse assert falhar com `19/11/2026 01:30`. O teste da validação passou. `app/ponto/services/procedencia_batida.py:99`, `app/ponto/tests/test_procedencia_batida.py:55` |

Os dois testes passaram com a cura em memória, executando `procedencia` da cópia com dependências Django simuladas. A execução do arquivo completo parou na importação de `django.core`. Suite Django, hash da cópia e certificação pelo Code e pelo opus **[nao verificado]**. `app/ponto/tests/test_procedencia_batida.py:32`, `app/manage.py:11`, `app/docs/LEIS.md:147`

O relato e o corpo do commit ficam nesta resposta, conforme o perímetro de dois arquivos e a vedação de `git commit` no despacho. O glossário nomeia a fonte única da legenda como **Single Source of Truth / Aggregate Root**. Para a apresentação em fuso local, a referência direta é a seção 4. `app/docs/GLOSSARIO.md:11`, `CLAUDE.md:59`, `CLAUDE.md:123`

```text
LEI-AKITA: origem=app/ponto/services/procedencia_batida.py:99, testemunha=timezone.localtime (settings TIME_ZONE, app/config/settings/base.py:94), RED=app/ponto/tests/test_procedencia_batida.py::ProcedenciaBatidaFusoTest::test_validacao_exibe_dia_e_hora_locais + app/ponto/tests/test_procedencia_batida.py::ProcedenciaBatidaFusoTest::test_materializacao_exibe_dia_e_hora_locais, quem-mais-le=app/ponto/services/espelho.py:725 + app/relatorios/pdf_espelho.py:646 + app/colaboradores/services/calendario.py:771, juizes novos=0, padrao=Single Source of Truth / Aggregate Root
```

## 06/12 02:04 · sessao cd201b80fce6 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

Entreguei a fatia 1 da c79. O cartório lê `fora_vinculo` pela porta pública `grade_da_celula`, com a ata preparada para a própria lavra. A K9 passou a preservar as classes A/C da O66 em competência fechada. As demais células voltam ao fluxo de relavra, inclusive no pós-vínculo. [Cura, aval e escopo](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:10) [nao verificado]

Na medida em memória, o dia vazio pós-demissão com batida apurável distante passou de `furo` a `concorde`. Com batida no próprio dia, `FURO_PARCIAL` persistiu. Nas bordas, uma lâmpada dispensada fez o T4.2 reconhecer fato e, na fixture com outra lâmpada faltando, mudou `concorde` para `furo`. A matriz também registra o dia da demissão sem situação de desligado, a pré-admissão e os casos de órfã e minutos realizados. [Impacto por classe](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:16) [nao verificado]

**RED-CERTO local.** No c78, o escritor canônico gravou `veredito_em`, mas a guarda deixou `julgada_em` vazio. O replay teve 11 falhas de asserção e zero erros. Com a cura, os 11 testes O66 passaram, assim como o recorte ampliado de 100 testes. Um recorte adicional reproduziu o mesmo `ImportError: NAO_FECHADOS` no c78 e na cópia. Suite da casa, ORM e impacto em produção [nao verificado]. [Evidência](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:33) [nao verificado]

Os nove mutantes falharam por asserção. Eles reintroduzem a exigência de situação desligada, ignoram a lâmpada dispensada, anulam o T4.2 no pós-demissão, restauram a K9 genérica nos ramos sem adesão e normal, retiram a proteção A/C, congelam a classe DP ou restauram um dos dois rótulos antigos. [Mutantes e asserções](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:35)

Comando para o Code guardar `red_c79` na cópia com os testes c79 sobre o código de produção do c78. [Runner da casa](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/bin/suite.sh:26) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash bin/suite.sh --dir "$PWD" --parallel 1 \
  --only 'chamados.tests.test_o66_classe_c_memoria' -- -v 2
```

A mensagem de commit e o censo de leitores estão no [r.md](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md). [nao verificado]

## 06/12 01:55 · sessao 226597da193f · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

**C11 bloqueada.** O medidor direto saiu com `rc=1` porque `crontab -l` recebeu `Permission denied`. O único arquivo deixado na cópia foi o relatório. `cmp` confirmou que o JSON de trabalho é idêntico ao HEAD. [Execução direta](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:12) · [Estado da cópia](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:114)

O import de `crons.py` no c10 passou. Reproduzi o erro histórico depois do import, quando a linha 73 chamou o filtro e este leu o `sched` derivado da sombra. Nesse ponto, a chamada já estava fora do alcance do `except Exception` da linha 41. [Traceback e reprodução](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:4) [nao verificado]

O medidor real rodou com `rc=0` em uma sonda que usou o placar fornecido e a grade renderizada do c10 no lugar da grade instalada. O JSON da sonda teve **34 chaves alteradas e 14 novas**, incluindo `lavrar_cxr_do_motor` com **1101 s** e `selo_leitores_no_mesmo_numero` com **1830 s**. A sombra ficou às **00:13** e o noturno às **05:03**. A sonda não levantou `CronNaoCabe`. O impacto com a grade instalada fica **[nao verificado]**. [Tabela completa](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:36) · [Horários derivados](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:91) [nao verificado]

Com o JSON da sonda, `test_orcamento_cron.py` e os dois selos de shell passaram com `rc=0`. Os outros dois módulos do c10 saíram com `rc=1` no import de `django.core` e ficam **[nao verificado]**. O contrato de duração falhou no HEAD pelas duas chaves ausentes, passou com a sonda e voltou a falhar ao remover cada chave separadamente em memória. [Testes e mutantes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:100) [nao verificado]

## 06/12 01:51 · sessao 5cc38fcb14e0 · E4C-F8-FILA-POS-POUSO · censo · origem=Code

RESUMO: achado | bloqueia 0 | proximo: abrir item 2 pela leitura da tarefa | onde: app/chamados/services/tarefa_do_dia.py:174
leis lidas: CLAUDE.md:118, CLAUDE.md:123, CLAUDE.md:152, CLAUDE.md:174, app/docs/LEIS.md:60 (L-002), app/docs/LEIS.md:65 (L-007), app/docs/LEIS.md:71 (L-020), app/docs/LEIS.md:100 (L-073), app/docs/LEIS.md:119 (L-087), app/docs/LEIS.md:136 (L-110), app/docs/LEIS.md:138 (L-117), app/docs/LEIS.md:144 (L-123), app/docs/LEIS.md:150 (L-128), app/docs/LEIS.md:151 (L-130), app/docs/CORTES.md:594, app/docs/CORTES.md:596, app/docs/BACKLOG.md:1424 (O7), app/docs/PROMPTS.md:3224, app/docs/PROMPTS.md:3225, app/docs/PROMPTS.md:3336, app/docs/PROMPTS.md:3565

**E4C-F8-FILA-POS-POUSO · dossiê de leitura** [nao verificado]

A ordem vigente na cópia puxa os itens 1, 2, 4, 5 e 6 quando abre vaga. A cópia está no diretório do hash solicitado, mas `git rev-parse HEAD` falhou. Identidade Git, diffs integrais das obras em voo e logs originais ficam **[nao verificado]**. Os commits abaixo são os registrados no repositório. Nenhum arquivo foi gravado. Os casos com horários abaixo são fixtures propostas, sem inferência de incidência ou efeito financeiro em produção. `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:2407`, `app/docs/PROMPTS.md:3565`

## 1. Dois horizontes do C6 — curado no caminho do laudo

- **Estado e autoridade.** `_C6` é `pergunta_viva`. A entrada obtém `agora` da carga quando necessário, o corpo lê `DecisaoPergunta.composta(p, agora=agora)` e o degrau 6 recebe o mesmo instante. `_slot_esperado` exige coerência com `carga.agora` e recorta a sequência antes de derivar o slot. A consulta atual que sobra no slot serve para identificar `VETO_TEMPORAL`, sem fornecer texto ou slot ao cálculo histórico. A carga calcula e guarda o slot pelo mesmo helper. O encaixe OS6 está registrado em `f75961342` e o pouso OS6 em `e9e0f3e0e`. O commit exato de cada hunk do slot fica **[nao verificado]**. `app/core/juizes.py:298`, `app/chamados/juizes.py:961`, `app/chamados/juizes.py:982`, `app/chamados/juizes.py:1565`, `app/chamados/juizes.py:1653`, `app/chamados/juizes.py:366`, `app/chamados/services/carga_pergunta_viva.py:85`, `app/chamados/services/carga_pergunta_viva.py:115`, `app/docs/RELATO.md:2514`, `app/docs/RELATO.md:19772`, `app/docs/RELATO.md:245`
- **Censo da classe.** As duas leituras do corte estão no corpo do C6 e no slot. Leitores diretos do slot são o degrau 6, a carga, `explicador` pelo reexport de `chamados.models`, `validacao`, `vigia_carimbo` e `medir_ramo_slot_celula` via módulo `juizes`. A carga é construída pela tarefa e pela oferta plural do calendário. A derivação de plantio consultada pelo slot é `_ts_tipo_do_plantio`. A escrita da sequência passa por `DecisaoPergunta.registrar`, com as entradas listadas no item 2. Na outra ponta, o reconciliador passa `agora` para a rejunção e para a absolvição. A rejunção consulta C6 e entrega a costura a `salvar_costura`. `app/chamados/juizes.py:378`, `app/chamados/juizes.py:418`, `app/chamados/juizes.py:831`, `app/chamados/juizes.py:1567`, `app/chamados/services/carga_pergunta_viva.py:115`, `app/chamados/services/explicador.py:49`, `app/chamados/services/validacao.py:1330`, `app/chamados/services/vigia_carimbo.py:73`, `app/chamados/management/commands/medir_ramo_slot_celula.py:113`, `app/chamados/services/tarefa_do_dia.py:681`, `app/colaboradores/services/calendario.py:210`, `app/chamados/models.py:5067`, `app/chamados/reconciliador.py:1580`, `app/chamados/rejuncao.py:148`
- **Padrão e RED.** **Clock Injection**. No cadastro com volta de intervalo às 13h, uma resposta lançada um segundo depois do corte não fornece slot, mesmo se o slot já estiver no cache. No empate, fornece a entrada das 13h. O selo já cobre avulso, cache e empate. Há também o caso `data_hora` com duas respostas e a batida que prova apenas a primeira no corte. O mutante volta a reduzir a sequência inteira no slot, ou antecipa a devolução do cache ao veto. Este é um teste de regressão da cura já visível na cópia. `app/docs/GLOSSARIO.md:20`, `app/chamados/tests/test_marco_por_motivo.py:87`, `app/chamados/tests/test_marco_por_motivo.py:105`, `app/chamados/tests/test_os6_relogio_memoria.py:287`
- **Mão, arquivos e lei.** Mão dupla para o recorte `app/chamados/juizes.py`, `app/chamados/services/carga_pergunta_viva.py` e `app/chamados/tests/test_marco_por_motivo.py`. A fatia fecha por leitura, com zero arquivos propostos. Uma reabertura do chamador `app/chamados/reconciliador.py` cruzaria a E4B. **0 perguntas de lei**. O corte pelo instante e a autoridade do C6 já estão escritos. `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `app/docs/RELATO.md:358`, `app/docs/LEIS.md:100`, `app/docs/PLANO-PADROES.md:101`, `app/core/juizes.py:298`

## 2. Respondida no horizonte — ainda vale na tarefa

- **Estado e autoridade.** `pergunta_respondida` é o C21. A leitura de instantes e texto é `DecisaoPergunta.composta(agora=...)`. O C19 decide a ação da tarefa com esse insumo. Calendário avulso, oferta plural e C11 já passam `agora` ao compositor e consultam C21. O calendário duplica a composição em dois pontos. Na tarefa, `VistaNoHorizonte` recorta linha persistida, ato pendente e coluna. `_pela_decisao` ainda escolhe `validar` pelo `ato_texto` da última resposta. O modelo tem seu próprio recorte canônico, feito antes de reduzir, e conserva o texto corrente quando aquela resposta continua vigente. `app/core/juizes.py:311`, `app/core/juizes.py:313`, `app/chamados/juizes.py:1713`, `app/chamados/models.py:4810`, `app/chamados/models.py:4821`, `app/chamados/models.py:4922`, `app/colaboradores/services/calendario.py:202`, `app/colaboradores/services/calendario.py:606`, `app/escala/services/cadastro_realidade.py:574`, `app/chamados/services/tarefa_do_dia.py:405`, `app/chamados/services/tarefa_do_dia.py:428`, `app/chamados/services/tarefa_do_dia.py:174`
- **Censo dos leitores do recorte.** A composição temporal de resposta ou validação aparece no slot e no C6, `models` em respostas sem veredito e carimbo, API, emissão da disputa, calendário nas duas formas e C11. Há ainda `veredito_celula` e o instrumento `medir_ramo_slot_celula`. A tarefa tem dois consumidores do mesmo carregador, `exigencia_das_perguntas` e `CargaDaTarefa`, além da leitura de passivo com `composta(VistaNoHorizonte(...))`. `materializacao` compara a resposta **vigente agora** com o instante anterior da passagem para proteger a irmã de absorção. Esse predicado de escrita precisa continuar distinguindo as duas épocas. Apelidos conferidos nas chamadas relevantes incluem `_pv` para C6 no calendário e `_pergunta_respondida` para C21 na API. A face SQL corrente fica em `q_respondida_com_texto`. `app/chamados/juizes.py:378`, `app/chamados/juizes.py:1567`, `app/chamados/juizes.py:1745`, `app/chamados/models.py:2069`, `app/chamados/models.py:3681`, `app/api/views.py:2576`, `app/api/views.py:2580`, `app/chamados/services/disputa_emissao.py:1950`, `app/chamados/services/disputa_emissao.py:2179`, `app/chamados/services/disputa_emissao.py:2230`, `app/colaboradores/services/calendario.py:202`, `app/colaboradores/services/calendario.py:593`, `app/escala/services/cadastro_realidade.py:575`, `app/ponto/services/veredito_celula.py:375`, `app/chamados/management/commands/medir_ramo_slot_celula.py:204`, `app/chamados/services/tarefa_do_dia.py:484`, `app/chamados/services/tarefa_do_dia.py:520`, `app/chamados/services/tarefa_do_dia.py:593`, `app/chamados/services/materializacao.py:1126`
- **Censo dos escritores da resposta e da validação lidas no corte.** Resposta humana, automática, carimbo pela trilha e reabertura ou recusa passam por `disputa_emissao`. Validação, devolução e devolução do par de estoque passam por `validacao`. O modelo escreve pelo `carimbar`, pela ressuscitação e pela porta de lote `descarimbar_em_lote`. `linhas_da_projecao_sem_linha` sintetiza o passivo para leitura e para a entrada de estoque, que registra pela mesma porta. `fio.recusa_par_ilegal` guarda o par. A vista da tarefa e os outros consumidores do corte são leitores. `app/chamados/services/disputa_emissao.py:1531`, `app/chamados/services/disputa_emissao.py:1699`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1765`, `app/chamados/services/disputa_emissao.py:1800`, `app/chamados/services/validacao.py:164`, `app/chamados/services/validacao.py:310`, `app/chamados/services/validacao.py:388`, `app/chamados/services/validacao.py:485`, `app/chamados/models.py:1730`, `app/chamados/models.py:3686`, `app/chamados/models.py:3732`, `app/chamados/models.py:3846`, `app/chamados/models.py:4739`, `app/chamados/models.py:5067`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:358`, `app/chamados/services/fio.py:2059`
- **Padrão e RED.** **Single Writer Principle**, no sentido de um juiz por pergunta, com **Clock Injection** no leitor temporal. Reusar o cadastro do selo F5 com pergunta de marco, ato `RESPOSTA` às 12h com `07:13` e projeção antiga com o mesmo instante e texto vazio. Às 12h, C21 deve dar `False` e a tarefa deve pedir resposta, sem publicar `validar`. A extração em memória dos corpos reais retornou `False` no C21 e `aguarda_validacao` no C19. Controle com duas respostas completas, às 11h e às 13h, deve ler a das 11h no corte das 12h. Os mutantes restauram `ult.ato_texto` como critério ou reaplicam o corte depois de reduzir. Execução Django pela rota completa **[nao verificado]**. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:20`, `app/chamados/tests/test_e4c_f5_opus_models.py:43`, `app/chamados/tests/test_e4c_f5_opus_models.py:88`, `app/chamados/services/tarefa_do_dia.py:174`, `app/chamados/tests/test_os6_relogio_memoria.py:321`
- **Mão, arquivos e lei.** Mão dupla para o núcleo `app/chamados/models.py`, `app/chamados/services/tarefa_do_dia.py` e os testes de chamados. A migração dos consumidores pode tocar `app/chamados/juizes.py`, `app/escala/services/cadastro_realidade.py` e `app/colaboradores/services/calendario.py`. O último é comum à **RAZAO-DA-SOBRA**. O `RELATO` registra que a edição de `tarefa_do_dia.py` saiu do escopo do **BECO** naquele despacho. Delta integral atual **[nao verificado]**. **0 perguntas de lei**. L-130 define o par, o corte F8 preserva o texto corrente, e o corte F2 mantém a exceção da ressuscitação na escolha do último ato da tarefa. `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `app/docs/RELATO.md:257`, `app/docs/RELATO.md:188`, `app/docs/LEIS.md:151`, `app/docs/CORTES.md:594`, `app/docs/CORTES.md:596`, `app/chamados/models.py:4925`

## 4. Dia do turno e relógio da relavra do `--apply` — ambos vigentes

- **Dia da nota.** O comando usa `localdate(b.timestamp)` para medir desvio e procurar `contexto_json__data_turno`. A autoridade T1 é `turnos_do_colab`, com a face por PK `dia_do_turno_da_batida`. No mesmo fluxo há outras escolhas de dia a conferir pelo T1: fonte 1 da fila por data civil da segunda batida, fonte 2 por `loc.date()`, `avaliar_fila` consumindo esse `dia` para célula e encerramento, e `flip_batida` escolhendo `TurnoMaterializado.first()` ou a data corrente para recomputar. O instante exibido na nota mantém o horário local da marca. `app/core/juizes.py:216`, `app/ponto/turnos.py:2978`, `app/ponto/management/commands/flip_automatico.py:63`, `app/ponto/management/commands/flip_automatico.py:73`, `app/ponto/management/commands/flip_automatico.py:77`, `app/ponto/services/flip_auto.py:63`, `app/ponto/services/flip_auto.py:138`, `app/ponto/services/flip_auto.py:265`, `app/ponto/services/flip_auto.py:282`, `app/ponto/services/flip_batida.py:51`
- **Relógio e escritores.** O comando captura `agora` e o entrega à avaliação. `flip_tipo` chama `anotar`, que faz `save`, e o receiver chama `cartorio.julgar_celula` sem o instante do ato. O cartório ainda lê `localdate()` para determinar `hoje`, lê `now()` na guarda do fim do turno e pode ler outro `now()` para a lavra. A porta da célula grava `veredito_em` e `julgada_em`. O receiver de núcleo já obtém os dias pelo juiz do evento. O cartório reutiliza `dias_do_salvamento` e amplia para a véspera. A nota passa por `nota.anexar_ocorrencia`, importado como `_nota`. `app/ponto/management/commands/flip_automatico.py:24`, `app/ponto/management/commands/flip_automatico.py:69`, `app/ponto/management/commands/flip_automatico.py:79`, `app/ponto/services/flip_batida.py:47`, `app/ponto/registro_batida.py:271`, `app/ponto/registro_batida.py:314`, `app/ponto/signals.py:19`, `app/ponto/signals.py:97`, `app/ponto/signals.py:120`, `app/ponto/signals.py:159`, `app/ponto/turnos.py:3141`, `app/ponto/services/cartorio.py:2087`, `app/ponto/services/cartorio.py:2104`, `app/ponto/services/cartorio.py:2117`, `app/ponto/portas/celula.py:1149`, `app/ponto/portas/celula.py:1248`, `app/chamados/services/nota.py:75`
- **Leitores e entradas do fluxo.** `avaliar_fila` serve ao comando e à tela. O tripwire importa `pares_mesmo_tipo` e `classificar_pares` para a fonte 1. `flip_tipo` serve ao comando, ao POST manual e ao veredito humano. `flips_de` lê a trilha para o calendário. Entradas diretas de `julgar_celula` por import do símbolo são `celula`, `pos_vinculo`, `vigia_de_hora`, `furos_sem_cobranca`, `rejulgar_ausencia_em_folga` e `curar_residuo_bug115`. Por módulo `cartorio`, são os signals de ponto e chamados, `cobrar_dia` e o reconciliador. O `vigia_de_hora` já fornece `agora`. `app/ponto/views.py:3521`, `app/ponto/management/commands/tripwire_tipo_batida.py:42`, `app/ponto/management/commands/tripwire_tipo_batida.py:51`, `app/ponto/views.py:3458`, `app/ponto/services/veredito_celula.py:482`, `app/colaboradores/services/calendario.py:766`, `app/ponto/portas/celula.py:480`, `app/colaboradores/services/pos_vinculo.py:79`, `app/ponto/services/vigia_de_hora.py:183`, `app/ponto/services/furos_sem_cobranca.py:128`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`, `app/ponto/management/commands/curar_residuo_bug115.py:146`, `app/ponto/signals.py:105`, `app/chamados/signals.py:224`, `app/chamados/services/cobrar_dia.py:41`, `app/chamados/reconciliador.py:844`
- **Padrões e REDs.** **Single Writer Principle** para a decisão do dia e **Clock Injection** para a relavra. Cadastro de turno 19h–07h, iniciado em 18/11, com marca elegível às 02h de 19/11 e chamados nos dois dias. O flip aprovado deve anotar o chamado do turno de 18/11. Mata a troca de T1 por `localdate(timestamp)`. Para o relógio, fixe o instante do comando em 19/11 às 07h12, faça a gravação chegar ao receiver com o relógio de parede em 07h13 e force mudança real dos insumos da célula. O carimbo deve ficar em 07h12. Mata a releitura de `now()` no receiver ou no cartório. Acrescente a guarda do dia corrente com relógio injetado antes do fim previsto e relógio de parede depois dele, para morder a segunda leitura na própria decisão. Falhas e verde Django **[nao verificado]**. `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:20`, `app/docs/LEIS.md:100`, `app/ponto/turnos.py:2978`, `app/ponto/management/commands/flip_automatico.py:77`, `app/ponto/services/cartorio.py:2104`, `app/ponto/portas/celula.py:1244`
- **Mão, arquivos e lei.** Mão única. Perímetro proposto: `app/ponto/management/commands/flip_automatico.py`, `app/ponto/services/flip_auto.py`, `app/ponto/services/flip_batida.py`, `app/ponto/registro_batida.py`, `app/ponto/signals.py`, `app/ponto/services/cartorio.py` e testes do fluxo. `app/ponto/services/cartorio.py` cruza **E4B**, **BECO** e **CRON** nos deltas documentados. **0 perguntas de lei**. T1 responde a chave do turno e L-073 com Clock Injection responde o corte. A porta da célula já responde pela escrita. `bin/mao_unica.py:199`, `app/docs/RELATO.md:139`, `app/docs/RELATO.md:387`, `app/docs/RELATO.md:1487`, `app/core/juizes.py:216`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:100`, `app/docs/PLANO-PADROES.md:101`, `app/ponto/portas/celula.py:1086`

## 5. Validação da fila e data da procedência — duas correções

- **5A · Teto SQL.** A face `q_validada_pelo_ato` já aceita `desde` e `agora`. O teto incide sobre atos e passivo antes de reduzir. O encaixe OS6 está registrado e há selo de paridade por PK. O resíduo é `fila_flip_recusas(dias, agora=...)`, que calcula `desde` e chama a face SQL sem passar `agora`. A autoridade é a leitura de `DecisaoPergunta` e sua face SQL, com o relógio entregue pela borda do flip. As entradas de validação e compensação são as do item 2. A via de recusa de paridade que delimita a fonte é carimbada na materialização. `app/chamados/models.py:3937`, `app/chamados/models.py:3954`, `app/chamados/models.py:3972`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:179`, `app/docs/RELATO.md:19772`, `app/ponto/services/flip_auto.py:116`, `app/ponto/services/flip_auto.py:129`, `app/chamados/services/materializacao.py:1616`
- **Censo SQL.** O consumidor positivo externo é `fila_flip_recusas`. A negação é usada por ancoradas, `q_vivas`, absolvição do reconciliador, seleção de relavra do destino, `encerrar_perguntas_com_fato`, `medir_passivo_slot_celula` e `auditar_invariantes_chamados`, que importa `PerguntaDisputa` como `PD`. `com_validacao_vigente` usa as mesmas fontes para a leitura de instante e autor pela procedência. `app/ponto/services/flip_auto.py:129`, `app/chamados/models.py:372`, `app/chamados/models.py:3982`, `app/chamados/models.py:4001`, `app/chamados/models.py:4049`, `app/chamados/reconciliador.py:777`, `app/chamados/veredito_lavrado.py:259`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:33`, `app/chamados/management/commands/medir_passivo_slot_celula.py:141`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1603`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1634`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1798`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1811`, `app/ponto/services/procedencia_batida.py:71`
- **RED 5A.** **Clock Injection**. Em competência aberta, com batida vizinha elegível, via `paridade_recusada` e `agora` às 07h12, uma validação às 07h13 fica fora da fonte 2. Uma validação às 07h11 seguida de devolução às 07h13 entra. Repetir para validação legada e para empate às 07h12. Asserção pelo conjunto de PKs, com a fonte 1 vazia na fixture. Mata omitir `agora`, cortar depois da redução ou excluir o empate. Perímetro `app/ponto/services/flip_auto.py` e teste da fila, **mão única**. **0 perguntas de lei**. Execução Django e efeito em AUTO em produção **[nao verificado]**. `app/docs/GLOSSARIO.md:20`, `app/docs/LEIS.md:100`, `app/ponto/services/flip_auto.py:126`, `app/ponto/services/flip_auto.py:144`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:179`, `bin/mao_unica.py:199`
- **5B · Procedência.** A autoridade para escolher o instante e o autor é `com_validacao_vigente`. `procedencia` é a derivação de apresentação. Ela usa a validação vigente ou identifica expressamente o carimbo da materialização. Nos dois ramos formata o datetime cru com `strftime`. Os consumidores diretos são calendário e espelho, ambos como `_procedencia`, e o PDF lê a mesma frase por `_frase_papel`. Gravação de origem e vínculo da batida passa por `registrar_batida` e `anotar`; o plantio vincula `pergunta_origem` por essa porta. A legenda em si é derivada para exibição. `app/chamados/models.py:3977`, `app/ponto/services/procedencia_batida.py:71`, `app/ponto/services/procedencia_batida.py:98`, `app/ponto/services/procedencia_batida.py:112`, `app/colaboradores/services/calendario.py:771`, `app/ponto/services/espelho.py:725`, `app/relatorios/pdf_espelho.py:646`, `app/ponto/registro_batida.py:119`, `app/ponto/registro_batida.py:271`, `app/chamados/services/materializacao.py:1690`
- **RED 5B.** **Single Source of Truth / Aggregate Root**, pela frase única de procedência lida pelos três canais. Para batida de disputa com validação em `19/11/2026 01:30Z`, O7 deve exibir **18/11/2026** no fuso do projeto. Em memória, a função real e a face de papel devolveram **19/11/2026** com esse instante. Repe

[truncado em 20000 de 25257 caracteres]

## 06/12 01:42 · sessao 9cfd9ef61f2b · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code roda a suite Django, confere os REDs e encaminha ao opus | onde: app/manage.py:11  
leis lidas: LEI-AKITA 5, 7, 9 e 10, L-092, L-113 × DINHEIRO 2, L-126 e RED-CERTO. [r.md:2](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:2)

Cura aplicada na cópia. Removi o helper genérico, restaurei o `.update(...)` literal de `main` e fiz a porta recusar `dry=False` sem `registrar_snapshot` antes da transação. O teste verifica zero alteração da linha, zero atualização e zero auditoria. [fechamento.py:1322](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/services/fechamento.py:1322) [regen_exportada.py:136](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/portas/regen_exportada.py:136) [test_regen_previsto_exato.py:327](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/tests/test_regen_previsto_exato.py:327) [nao verificado]

**Diff dos corpos contra `git show main:app/ponto/services/fechamento.py`.** [r.md:11](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:11)

```text
recalcular_fechamento_mes: diff=''
restaurar_fechamento: diff=''
```

**REDs na base `9928b52347b5c6e5bd3b7832bb00103d7fc99244`.** [r.md:22](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:22)

```text
AssertionError: True is not false : O módulo ainda expõe o escritor genérico do FechamentoMensal.
AssertionError: RegenRecusada not raised
Ran 2 tests in 0.050s
FAILED (failures=2)
```

- **Mutante A** recolocou só o helper. O teste de ausência falhou. **Mutante B** removeu a recusa e pulou o callback ausente. Gravou uma linha simulada e o teste de recusa falhou. Cada rodada deu `Ran 2 tests` / `FAILED (failures=1)`. [r.md:33](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:33) [nao verificado]
- **Cópia curada** deu `Ran 2 tests` / `OK` nos REDs e `Ran 20 tests` / `OK` no módulo unitário da obra. [r.md:35](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:35)
- **Selos no executor estático.** Escritor único `Ran 3` / `OK`, chokepoint folha/export `Ran 5` / `OK`, carimbo `Ran 3` e `Ran 1` / `OK`, catraca `Ran 12` / `OK`. Os demais chokepoints deram `Ran 22` / `FAILED (errors=3)` por imports ausentes. Os dois casos estáticos de célula passaram na repetição. [r.md:39](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:39)

**Bloqueios.** A suíte completa de `ponto` parou na importação de `django.core`, antes de `Ran`. O teste ORM também ficou bloqueado na importação de Django. O commit ficou pendente pela proibição expressa do brief, com a linha `LEI-AKITA` preparada no relatório. Certificação pelo Code e pelo opus [nao verificado]. [r.md:49](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:49) [r.md:55](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:55) [nao verificado]

## 06/12 01:41 · sessao bb59625b064c · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Apliquei a cura da c29 na cópia. A regeneração encaminha ao cartório as folgas reescritas com cobrança viva antes de publicar o evento, inclusive no caminho com recálculo. A lavra passa por `CelulaDia.lavrar_veredito`. A triagem por classe, as leis lidas e a mensagem de commit com LEI-AKITA estão no relatório. [Origem da cura](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/portas/celula.py:335) · [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:1) [nao verificado]

**Verificação local** · `Ran 190 tests in 54.401s` / `OK`. A bateria matou `49/49` mutantes. [Resultados](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:33)

- O mutante `regen_julga_folga_sem_cobranca` remove o filtro de cobrança viva e carimba a folga histórica sem cobrança. O teste falhou nas duas variantes contra a c28 e contra o mutante. [RED e mutante](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:38) [nao verificado]
- O mutante `regen_so_lavra_antes_do_evento_sem_recalculo` restringe a lavra antecipada a `recalculo=False`. O teste falhou contra a c28 e contra o mutante ao ler o julgamento antigo no momento da publicação. [RED e mutante](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:39) [nao verificado]

A falha do Chromium já estava registrada em outra obra. A origem do `DiaPago.DoesNotExist` da competência 09 permanece [nao verificado]. [Triagem](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:20)

O recorte Django ficou em `--seco` pelas restrições de Docker, rede e banco. O commit também ficou pendente pela proibição explícita de `git commit` no brief. [Pendências e mensagem de commit](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:41) [nao verificado]

## 06/12 01:39 · sessao 1234d9f7c343 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

**C10 entregue com a cura e dois elos pendentes de duração.** `duracao_s` perdeu o `padrao=60`. A função consulta `nome:empresa`, depois `nome`, e levanta `ValueError` com a chave e a instrução de declarar ou medir. Adaptei os testes que dependiam do valor implícito. O censo, os comandos, os logs e a mensagem de commit estão no `r.md`, fora do índice. [Cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/config/orcamento_cron.py:17) · [Entrega](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:8) [nao verificado]

- **RED-CERTO.** O teste da exceção falhou no HEAD por `ValueError not raised` e passou com a cura. Repor o retorno de 60 s reproduziu a falha. O selo da corrente segue vermelho com exatamente `lavrar_cxr_do_motor` e `selo_leitores_no_mesmo_numero`. Com as duas chaves preenchidas em memória, remover a chave da raiz ou de um elo fez o selo falhar pela chave removida. [Comandos e logs](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:27) [nao verificado]
- **Selo do furo.** `test_furo_encadeado_ao_cartorio.sh` retornou **rc 2**. Com só a primeira duração na fixture, o erro passou para o segundo elo. Com ambas, os três cenários passaram com **rc 0**. O selo do medidor passou os seis testes. Django **[nao verificado]**. A porta aceitou `-k` em modo seco, e a execução exige Docker, banco e rede. [Logs dos recortes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:80) [nao verificado]

**Os dois elos rodaram.** O medidor aceitou sete corridas de cada um na reexecução em memória. O JSON versionado herdou a lista de 31/10 e acrescentou apenas as três chaves do cartório. Para a sonda, o campo `dur` dos dois está em `../app/logs/placar.jsonl`, relativo a `logs/`. Os inícios também estão em `encadeado/lavrar_cxr_do_motor.log` e `encadeado/selo_leitores_no_mesmo_numero.log`, com os fins correspondentes em `fim/`. A declaração das duas durações fica com o opus. [Placar, caminhos e evidência](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:16)

## 06/12 01:20 · sessao 4ec005d99ec7 · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

Implementei o corte nominal na cópia. O escritor de `FechamentoMensal` aceita a chamada direta de `restaurar_previsto_exato` apenas para 09/2026, empresa 2, colabs 612 e 935. Ele grava o `previsto_em` exato recebido pela porta e `atualizado_em=timezone.now()`. Comparei os corpos de `recalcular_fechamento_mes` e `restaurar_fechamento` com a base. Ambos são idênticos. ([fechamento.py](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/services/fechamento.py:1551), [r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:6))

**RED na base `d9a9d82a9`, sem banco.** O teste acusou o carimbo parado, a chamada direta aceita e os seis casos fora do universo aceitos no dry e no apply. ([saída do RED](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:11))

```text
Ran 3 tests in 0.039s
FAILED (failures=8)
```

**Mutantes avaliados**

- Reenviar `mensal.atualizado_em` no update fez o teste falhar pelo carimbo parado. ([r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:35)) [nao verificado]
- Retirar o filtro de colaborador fez o teste falhar porque aceitou col936 no dry e no apply. Retirar isoladamente o filtro de competência ou de empresa também causou falha. ([r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:36)) [nao verificado]
- Mover o `update()` para a porta fez os selos de escritor único e chokepoint falharem. Desativar a identificação do chamador fez o teste de chamada direta falhar. Os selos e allowlists ficaram fora do diff. ([r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:38)) [nao verificado]

**Execuções na cópia.** Obra sem banco `Ran 19 / OK`. Selos estáticos `Ran 3 / OK` para escritor único, `Ran 5 / OK` para chokepoint, `Ran 5 / OK` para carimbo e `Ran 22 / OK` para catracas. O runner Django retornou `rc=1` no import de `django.core`, antes de emitir `Ran`. Os testes com ORM real e o app `ponto` inteiro ficam [nao verificado]. ([r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:41)) [nao verificado]

O commit ficou pendente pela proibição expressa do brief. A mensagem com `LEI-AKITA` está em `r.md`. O hash de produção `074370a06688`, o resultado em 463/463 e o opus final ficam [nao verificado]. ([r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:52))

## 06/12 00:48 · sessao eaf170ff9502 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

C28 implementada na cópia. A regen sem recálculo julga a folga reescrita antes de publicar o evento. O dia passado além do fim do vínculo também recebe o carimbo de reescrita. A regen chama o cartório existente, que lavra por `CelulaDia.lavrar_veredito`. O reconciliador lê a lavra, e `pode_executar_csf` responde somente se o sistema pode executar o CSF. Juízes novos = 0. `app/ponto/portas/celula.py:285`, `:321`, `:411`, `app/ponto/services/cartorio.py:1955`, `app/chamados/reconciliador.py:1638`, `app/ponto/supra_juiz.py:724`.

**RED-CERTO.** Em `5710be966`, `Ran 2 tests / FAILED (failures=2)`. O cadastro manteve `julgada_em` às 13:59 após reescrever às 14:00, e o consumidor despachou uma vez com `forcar=True`. O subcaso acrescentado depois também caiu no HEAD por falta de carimbo além do fim do vínculo. Na cópia curada, `Ran 2 tests / OK`. `app/ponto/tests/test_e4b_c5_sem_banco.py:416`, `:1186`, `:1237`.

**Mutantes.** `TOTAL: 47/47 mortos`. Recolocar o despacho no reconciliador quebra a asserção de zero chamadas. Suprimir o julgamento na regen deixa `julgada_em` antigo. Suprimir o carimbo além do fim do vínculo quebra o subcaso de borda. `app/chamados/tests/e4b_c7_mutantes.py:90`, `:99`, `:105`.

**Selos atualizados.** O cadastro exige lavra e trilha antes do consumo, retenção enquanto a guarda impede e uma única retratação após a liberação. O consumidor isolado exige zero despacho e zero CSF sem lavra. O teste dos três chamadores também exige recusa para `furo/cartorio` sem lavra de CSF. O E2 ORM passou a exigir lavra e trilha antes do consumo, mantendo a transição única e os outros chamados vivos. As fixtures E4B e OS6 carregam o consumidor atual, com as asserções de OS6 preservadas. `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `:416`, `:1189`, `:1426`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`.

**Execução na wt.** E4B, OS6 e regressões de cadastro e reversão em memória deram `Ran 135 tests / OK`. A tentativa direta de E2, O168, outbox e executor deu `Ran 4 tests / FAILED (errors=4)` na importação do Django. Isoladamente, a catraca AST do O168 deu `Ran 4 tests / OK`, a do outbox deu `Ran 2 tests / OK` e o executor com dublês deu `Ran 7 tests / OK`. A suíte Django e a certificação seguem [nao verificado]. [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:20) [nao verificado]

O commit ficou pendente pela vedação expressa de `git commit` e de escrita em `.git` no brief. A linha `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:28), fora do índice. [nao verificado]

## 06/12 00:46 · sessao 79772fd3d868 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

Adaptei os consumidores à tupla de cinco campos. O render continua enviando o prazo Unix no quarto argumento de `bin/encadeado.sh`. O censo com arquivo e linha, os comandos e a mensagem `LEI-AKITA` estão em `app/r.md`, fora do índice. [Orçamento da corrente](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/config/orcamento_cron.py:39) · [Render](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/core/management/commands/crons.py:47) · [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:1)

O teste `test_MORDE_corrente_sem_teto_s_na_grade_nem_na_tupla` rodou via `unittest` no host. Em `5bdd3f182`, falhou por duas asserções, com 16 entradas contendo `teto_s` e 16 tuplas de seis campos. Na c9, passou. Na cópia temporária, recolocar `teto_s=900` no `ENC` de `apurar_furos_diarios` derrubou o subteste da grade. Inserir `900` na quarta posição de `corrente()` derrubou o subteste da tupla. [Teste](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/chamados/tests/test_contract_crons.py:153) · [Comandos e log do RED](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/cron-c9-red.txt:1)

- **Host** — `TMPDIR="$PWD/bin" PYTHONDONTWRITEBYTECODE=1 bash bin/tests/test_furo_encadeado_ao_cartorio.sh` passou com rc 0 nos três cenários, incluindo o alarme em 1.550 s. [Log do host](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/cron-c9-host.txt:1)
- **Django [nao verificado]** — `bin/suite.sh` aceitou o recorte em `--seco`. A execução com `-k` segue para a VM e usa Docker em rede. A conferência do RED, dos mutantes e da suite fica com o Code e o opus verificador. [Comando completo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/r.md:25) · [Log do modo seco](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/cron-c9-suite.txt:1) · [Executor](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/suite.sh:890)

## 06/12 00:37 · sessao e8008297dd08 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

A regressão nasceu na **c76 (`d6db74eea`)**. Em `d6db74eea:app/ponto/services/cartorio.py:1264`, a K9 passou a pular a primeira lavra da célula sem adesão porque a fixture já trazia `ok`, sem carimbos. A pergunta ficou fora da lista de vivas que a porta `desligamento` carimba. A falha do anexo ocorre em `[CONTROLE]`, com `materializada_em=None`. [Fixture da cerca](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_e4c_b2_cerca_retratar.py:543)

Corrigi a guarda do cartório para permitir a primeira lavra quando faltam `julgada_em` e `veredito_em`. A K9 continua protegendo a lavra registrada e os dias inexigíveis da O66. O teste da cerca ficou intacto. [Cura](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1171) [nao verificado]

**RED em memória.** Base `2779507b4`, c74 e c75 deram `Ran 1 / OK` cada. c76 e c77 deram `Ran 1 / FAILED (failures=1)` cada. O mutante remove a condição que libera a primeira lavra e seu `return False`. Deu `Ran 1 / FAILED (failures=1)` ao manter `('ok', None, None)` onde o teste exige `nunca_bateu` e os dois carimbos. [Asserção do RED](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/chamados/tests/test_o66_classe_c_memoria.py:243)

**Contagens.** O66 em memória `Ran 9 / OK`, pós-suite E3 `Ran 7 / OK`, impressão sem adesão `Ran 24 / OK` e OS6 `Ran 8 / OK`. Juntos, `Ran 48 / OK`. A cerca, o RED ORM da O66 e `chamados` inteiro saíram com rc 1 antes de `Ran`, por falta de `django.core`. Integração ORM [nao verificado]. [Contagens por módulo](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:10) [nao verificado]

O commit ficou pendente pela proibição de escrever em `.git`. A mensagem com `LEI-AKITA` e `padrao=Single Writer Principle` está no `r.md`, fora do índice. [Mensagem proposta](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:19) [nao verificado]

## 06/12 00:35 · sessao 90b8eec0478c · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

O render agora entrega ao encadeado um prazo absoluto. Para o cartório, a grade e o orçamento dão **06:52:50**, com a folga de **5 min** que adotei. Nos elos seguintes, o prazo avança pelo orçamento de cada elo. O Bash continua liberando a execução pelos carimbos. [Cálculo do prazo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/app/config/orcamento_cron.py:23) · [Espera no Bash](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/encadeado.sh:88)

**Selo de host, rc 0.** Nos casos de 254 s e 588 s, o furo rodou após o último carimbo, sem ALARME. Com o último carimbo ausente, alarmou às 06:52:50 com rc 2. Os três casos falharam por asserção na base. O mutante recolocou `t0` no início da espera e restaurou os 900 s relativos. Os três casos voltaram a falhar, incluindo o de 588 s. [Verde](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/cron-c8-host-verde.txt:1) · [RED](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/cron-c8-host-red.txt:1) · [Mutante](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/cron-c8-host-mutante.txt:3) [nao verificado]

O `r.md` traz o censo do quarto argumento, o antes/depois para o opus aplicar em `crons.py` e a mensagem `LEI-AKITA` para o commit, que ficou pendente pela restrição de escrita em Git. Suite Django, produção e certificação Code/opus [nao verificado]. [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-221243/bin/r.md:25) [nao verificado]

## 06/12 00:34 · sessao d3643629643e · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter corte literal do Ronald para a escrita de previsto_em | onde: app/ponto/services/fechamento.py:1037  
leis lidas: LEI-AKITA 4, 5 e 7 (CLAUDE.md:19, :22 e :26), L-123 e L-126 (app/docs/LEIS.md:144 e :147).

O selo identifica `recalcular_fechamento_mes` como dono da escrita em lote. A porta REGEN exige uma competência guardada. Para essa mesma condição, o dono retorna `competencia_entregue` antes de escrever, inclusive na reconferência após a trava de Empresa. `restaurar_fechamento` também recusa a competência listada na guarda. (app/ponto/tests/test_selo_gravado_um_escritor_em_lote.py:10, app/ponto/portas/regen_exportada.py:143, app/ponto/services/fechamento.py:1037, :1054 e :1578)

O hash de frota exclui `atualizado_em` antes da consulta dos campos e do cálculo. Avançar o carimbo preserva o hash para os mesmos valores incluídos. O valor `074370a06688` em produção fica [nao verificado]. (app/ponto/management/commands/lavrar_dias_pagos.py:68)

Registrei a parada exigida no item 2 em [r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:1). A cura ficou pendente, e teste com banco, mutantes e contagens ficaram [nao verificado]. O commit ficou pendente pela proibição expressa no brief. [nao verificado]

Ronald, você autoriza um corte explícito no escritor canônico para restaurar `previsto_em` e avançar `atualizado_em` em competência guardada, preservando o veto ao recálculo? (app/ponto/services/fechamento.py:1037, app/ponto/portas/regen_exportada.py:143)

## 06/12 00:27 · sessao b691a9c7d1ca · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: fixar o RED da folga pós-julgamento na regen de frota | onde: app/escala/services/cadastro_tipo.py:355  
leis lidas: L-002 app/docs/LEIS.md:60, L-007 app/docs/LEIS.md:65, L-061 app/docs/LEIS.md:95, P13 app/docs/ADR/0002-celula-e-o-dia.md:44, juiz CSF app/docs/CORTES.md:522, E4B-CONTRATO-UNICO app/docs/PROMPTS.md:3549. Registro na árvore do aval E4B-PERGUNTA-SAI-DO-RECONCILIADOR-0612-0020 [nao verificado].

### 1. Definição

- `app/ponto/supra_juiz.py:724` | `pode_executar_csf(ch, cel, *, agora, janelas_regen, motivo_dia_encerrado=None, motivos=False, quando_aplicavel=False, para_relavra=False)`.
- `app/ponto/supra_juiz.py:735` | `para_relavra=True` responde se a folga deve ser encaminhada ao cartório. Devolve `False` sem célula, se `trabalha is not False` ou se a via é `admin`. Fora disso, devolve `True` quando há carimbo de reescrita e `julgada_em` é nulo ou estritamente anterior a ele. O carimbo é o mais recente entre `regenerada_em` e `editada_em`. `app/ponto/supra_juiz.py:738`, `app/ponto/supra_juiz.py:741`, `app/escala/services/regeneracao.py:72`
- `app/ponto/supra_juiz.py:742` | Com o padrão `False`, responde se o sistema pode executar a cobrança sem furo. Exige lavra de cobrança indevida do cartório, código reconhecido, dia encerrado, ausência de marco pendente, de cobrança órfã e de conversa sem veredito. Devolve booleano por padrão, lista de impedimentos com `motivos=True`, ou `None` com `quando_aplicavel=True` se falta lavra ou se ela tem outro veredito. `app/ponto/supra_juiz.py:601`, `app/ponto/supra_juiz.py:613`, `app/ponto/supra_juiz.py:628`, `app/ponto/supra_juiz.py:744`

### 2. Censo de chamadas e referências em `app/` e `bin/`

| Arquivo:linha | Passa `para_relavra`? | O que faz com a resposta |
|---|---|---|
| `app/chamados/reconciliador.py:626` | Não | Se `False`, recusa o fecho. Se `True`, prossegue para a baixa das perguntas ancoradas e o fecho. `app/chamados/reconciliador.py:633` |
| `app/chamados/reconciliador.py:1226` | Não | Qualquer resposta diferente de `None` retira a folga da absolvição genérica. `app/chamados/reconciliador.py:1228` |
| `app/chamados/reconciliador.py:1691` | **Sim, `True`** | Se `True`, consulta a competência e, se aberta, chama o cartório com `forcar=True`. `app/chamados/reconciliador.py:1697` |
| `app/chamados/reconciliador.py:1729` | Não | `None` pula, lista com impedimentos adia, lista vazia tenta retratar e conta o fecho. `app/chamados/reconciliador.py:1731` |
| `app/chamados/reconciliador.py:1826` | Não | Devolve `(cel, csf)`, convertendo `None` em `False` se há conversa. A premissa morta usa `True` para tentar CSF e `None` para seguir ao fecho comum. `app/chamados/reconciliador.py:1827`, `app/chamados/reconciliador.py:1802` |
| `app/ponto/management/commands/supra_juiz.py:218` | Não | Conta impedimentos no placar. Lista vazia permite simular ou tentar retratação, conforme a opção e a trava. `app/ponto/management/commands/supra_juiz.py:220` |
| `app/ponto/services/cartorio.py:1199` | Não | Pula a cobrança se `False`. Se `True`, tenta retratar com o motivo da lavra. `app/ponto/services/cartorio.py:1202` |
| `app/ponto/services/lastro.py:201` | Não | Suprime o fecho por marco quando o CSF se aplica ou há conversa. `app/ponto/services/lastro.py:204` |
| `app/ponto/services/lastro.py:336` | Não | Usa `False` como retenção. Com `None`, consulta a conversa antes de classificar o chamado no placar do lastro. `app/ponto/services/lastro.py:337` |
| `app/ponto/services/lastro.py:434` | Não | `True` tenta CSF, `False` preserva, `None` segue para as guardas do fecho por marco. `app/ponto/services/lastro.py:435` |
| `app/ponto/services/triagem_batida.py:607` | Não | Qualquer resposta diferente de `None`, ou conversa, impede o fecho pela batida. `app/ponto/services/triagem_batida.py:609` |
| `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339` | Não | Confere `CSF_COM_CONVERSA_PRESERVADO` com o dia trancado. |
| `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:82` | Não | Confere `CSF_COM_CONVERSA_PRESERVADO` nos destinos da conversa. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:275` | Não | Confere o impedimento por conversa redirecionada. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:500` | Não | Confere os impedimentos por veredito ou código incompatível. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:865` | Não | Confere `CSF_MARCO_PENDENTE` na célula da FK. |
| `app/ponto/tests/test_o_outbox_celula.py:959` | Não | Confere lista vazia antes da retratação da foto 36424. |
| `app/ponto/tests/test_o_outbox_celula.py:1037` | Não | Confere a preservação de conversa sem veredito. |
| `app/ponto/tests/test_supra_juiz_executor.py:63` | Não | Devolve o booleano aos testes com e sem conversa. `app/ponto/tests/test_supra_juiz_executor.py:66` |

| Arquivo:linha | Passa `para_relavra`? | Referência ou uso do parâmetro |
|---|---|---|
| `app/ponto/supra_juiz.py:725` | — | Declara o parâmetro com padrão `False`. |
| `app/ponto/supra_juiz.py:732` | — | Documenta o modo de encaminhamento. |
| `app/ponto/supra_juiz.py:735` | — | Lê o parâmetro e seleciona a pergunta. |
| `app/core/juizes.py:316` | — | Registra a função pelo nome como juiz do CSF. |
| `app/chamados/models.py:755` | — | Cita a função no texto da recusa por conversa. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:102` | — | Extrai a função pelo nome para o módulo em memória. `app/ponto/tests/test_e4b_c5_sem_banco.py:103` |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:422` | — | Entrega a função a `Mock(wraps=...)`. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:423` | — | Instala o mock para inspecionar as chamadas anteriores à lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:427` |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:696` | — | Lê e substitui a função por um mock que delega à original. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:710` | — | Lê `call_args_list` para conferir o dia consultado. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1253` | — | Injeta um dublê que responde `True`. |
| `app/ponto/tests/test_os6_turno_aberto_saida.py:516` | — | Injeta a função real no módulo de teste. `app/ponto/tests/test_os6_turno_aberto_saida.py:23` |
| `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:353` | — | Procura a definição pelo nome na AST. |
| `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:355` | — | Usa o nome como raiz da travessia de chamadas. As definições sintéticas da catraca estão em `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:418`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:438`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:451`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:456`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:461`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:466`. |
| `app/chamados/tests/e4b_c7_mutantes.py:38` | Não, texto | Copia a chamada de lastro como alvo de mutação. |
| `app/chamados/tests/e4b_c7_mutantes.py:78` | — | Procura `para_relavra=False` na assinatura como âncora textual. |
| `app/chamados/tests/e4b_c7_mutantes.py:79` | — | Reescreve a assinatura no mutante, mantendo `para_relavra=False` e acrescentando `evento_de_celula`. |
| `app/chamados/tests/e4b_c7_mutantes.py:93` | Não, texto | Troca a consulta do cartório por um trecho que ignora a resposta. |

Chamadas adicionais por apelido de import, `getattr` ou em `bin/` [nao verificado].

### 3. Segunda pergunta no reconciliador

- `app/config/crons.py:394` → `app/chamados/management/commands/consumir_eventos_celula.py:31` → `app/chamados/reconciliador.py:1593` → `app/chamados/reconciliador.py:1640` | O consumidor chega ao despacho depois da rejunção, antes de carimbar perguntas e tentar CSF. A regen e a edição de dia emitem eventos para folgas reescritas até hoje. `app/chamados/reconciliador.py:1638`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:699`, `app/ponto/portas/celula.py:1017`
- `app/chamados/reconciliador.py:1676` | Seleciona folgas do lote com `regenerada_em` ou `editada_em`. Escolhe o primeiro chamado vivo de `FURO_MODULES` por dia forte, em ordem de PK. `app/chamados/reconciliador.py:1683`, `app/chamados/juizes.py:89`
- `app/chamados/reconciliador.py:1691` | **Sim:** competência entregue pula o dia. Na aberta, força `julgar_celula`, que pode lavrar a cobrança da folga. **Não:** pula o despacho, inclusive se o julgamento já alcançou a reescrita ou se a via é `admin`. Em ambos os casos, a etapa seguinte relê a célula e usa a pergunta normal de CSF. `app/chamados/reconciliador.py:1693`, `app/chamados/reconciliador.py:1697`, `app/ponto/supra_juiz.py:738`, `app/ponto/services/cartorio.py:1955`, `app/chamados/reconciliador.py:1713`, `app/chamados/reconciliador.py:1729`

### 4. Cobertura na regen

- **Sim, na regen com recálculo.** A reescrita da célula gerada carimba `regenerada_em` e conserva o julgamento anterior para dias até hoje. `_o_chao_do_dia_mudou` força `julgar_celula` nos dias tocados até hoje, excluídos os vereditos humanos. A edição usa o mesmo caminho com `editada_em`. `app/ponto/portas/celula.py:297`, `app/ponto/portas/celula.py:308`, `app/ponto/portas/celula.py:312`, `app/ponto/portas/celula.py:393`, `app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:481`, `app/ponto/portas/celula.py:676`, `app/ponto/portas/celula.py:700`
- **A porta viva já recebe a folga pós-julgamento.** O cartório usa a reescrita e o código do classificador para selecionar cobranças legadas vivas na fila sem `marcos_faltantes`. Passa `(reescrita, ids)` a `CelulaDia.lavrar_veredito` no ramo normal e no ramo sem adesão. A porta delegada grava ou retira `ata.lavra_csf`, respeita o admin, e `carimbar` registra `julgada_em`. `app/ponto/services/cartorio.py:2201`, `app/ponto/services/cartorio.py:2220`, `app/ponto/services/cartorio.py:1355`, `app/ponto/services/cartorio.py:1955`, `app/escala/models.py:1839`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1145`, `app/ponto/portas/celula.py:1279`
- **Não, no ato da regen de frota.** `salvar_tipo` passa `recalculo=False`, então a regen emite o evento e pula aquela chamada síncrona ao cartório. Hoje o despacho de `:1691` cobre essa passagem. A troca de município e a regen de hoje pelo cron também passam `recalculo=False`. `app/escala/services/cadastro_tipo.py:323`, `app/escala/services/cadastro_tipo.py:355`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:469`, `app/chamados/reconciliador.py:1691`, `app/colaboradores/services/vinculo.py:972`, `app/ponto/management/commands/gerar_celulas.py:324`
- **Borda da cobertura.** O ramo de dia passado fora do fim do vínculo grava `trabalha` e `dna` sem novo carimbo. Se não havia carimbo de reescrita, a lavra específica da folga fica sem esse insumo. `app/ponto/portas/celula.py:272`, `app/ponto/portas/celula.py:279`, `app/ponto/services/cartorio.py:2207`

### 5. Testes e RED [nao verificado]

- `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` | É o selo direto do **sim** com `julgada_em` anterior à reescrita. Exige que o consumidor consulte o juiz, despache uma vez e feche pela lavra fabricada no dublê. A exigência de despacho muda de sentido com (b). O mutante correspondente retira essa chamada. `app/ponto/tests/test_e4b_c5_sem_banco.py:418`, `app/ponto/tests/test_e4b_c5_sem_banco.py:426`, `app/ponto/tests/test_e4b_c5_sem_banco.py:441`, `app/chamados/tests/e4b_c7_mutantes.py:88`
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271:test_red_2_intervalo_frota_sem_recalculo` | Fixa a ordem em ORM: antes do consumo, folga e evento pendente sem `lavra_csf`; depois, `resolvido/sistema` e trilha de lavra. A fixture cria o dia sem armar `julgada_em` anterior, por isso o caso pós-julgamento precisa do RED próprio. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:285`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:295`, `app/chamados/tests/_dia_regularizado.py:11`
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:309:test_red_2_editar_dia_entrega_a_folga` | Controle do **não** por `admin`: a edição gera evento, preserva `trabalhou/admin` e o chamado segue vivo. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:315`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:329`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:387:test_RED_folga_de_hoje_reentrega_amanha_e_fecha` | Controle com julgamento posterior à edição e lavra já válida. O evento espera a virada e retrata uma vez. `app/ponto/tests/test_e4b_c5_sem_banco.py:391`, `app/ponto/tests/test_e4b_c5_sem_banco.py:405`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1345:test_RED_juiz_responde_igual_para_os_tres_chamadores` | Fixa a pergunta normal de CSF. A âncora do mutante depende da assinatura antiga. As fixtures E4B e OS6 também extraem o helper do reconciliador por nome. `app/chamados/tests/e4b_c7_mutantes.py:78`, `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_os6_turno_aberto_saida.py:340`
- **RED de cadastro.** Alterar o template de um vínculo ativo para transformar em folga um dia passado de competência aberta, antes de trabalho, com `furo/cartorio`, `julgada_em=t0` e `intervalo_pendente` vivo da fila sem `marcos_faltantes`. Após reescrita em `t1 > t0`, esperar que a regen julgue a nova folga pela porta P13 antes do consumo. Conferir `julgada_em >= t1` e a trilha de `COBRANCA_EM_DIA_SEM_TRABALHO` para o chamado antes do fecho. O CSF retrata uma vez quando as guardas liberam. A segunda passada pode retirar a chave da ata depois do fecho. `app/escala/services/cadastro_tipo.py:353`, `app/ponto/tests/test_e4b_c5_sem_banco.py:415`, `app/ponto/portas/celula.py:1131`, `app/ponto/portas/celula.py:1141`, `app/ponto/portas/celula.py:1279`, `app/ponto/services/cartorio.py:1996`, `app/ponto/services/cartorio.py:1047`, `app/ponto/portas/celula.py:1136`
- **RED do consumidor.** Entregar isoladamente o evento dessa folga com `julgada_em=t0 < t1`, `furo/cartorio` antigo e sem lavra de CSF da reescrita. Esperar zero despacho ao cartório pelo consumidor, `None` na consulta com `quando_aplicavel=True` e zero retratação **por CSF**. Hoje a segunda pergunta aceita o despacho. Execução dos RED [nao verificado]. `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1697`, `app/chamados/reconciliador.py:1729`, `app/ponto/supra_juiz.py:606`, `app/ponto/supra_juiz.py:744`

### 6. Leitores do resultado

- `app/chamados/reconciliador.py:1640` | Único chamador do despacho. Descarta o dicionário de `julgar_celula`. Os leitores recebem a célula e o estado do chamado gravados. `app/chamados/reconciliador.py:1697`, `app/ponto/services/cartorio.py:2198`
- `app/ponto/supra_juiz.py:563` | Lê semanticamente `ata.lavra_csf` se a cobrança está nomeada e o carimbo coincide com a reescrita. Alimenta a autorização e o motivo da retratação usados pelos chamadores do item 2. `app/ponto/supra_juiz.py:569`, `app/ponto/supra_juiz.py:581`, `app/ponto/supra_juiz.py:603`
- `app/chamados/reconciliador.py:1642` | Carimba perguntas absolvidas pela célula. `app/chamados/reconciliador.py:847`
- `app/chamados/reconciliador.py:1645` | Relê a lavra para CSF e devolve fechados e adiamento. `app/chamados/reconciliador.py:1713`, `app/chamados/reconciliador.py:1738`
- `app/chamados/reconciliador.py:1647` | Testa a absolvição genérica, que cede quando há CSF aplicável. O mesmo predicado é lido pelo vigia e pelas guardas de nascimento de chamados de turno. `app/chamados/reconciliador.py:1226`, `app/chamados/reconciliador.py:1498`, `app/chamados/models.py:1029`, `app/chamados/models.py:1138`, `app/chamados/models.py:1182`
- `app/chamados/reconciliador.py:1651` | A etapa de premissa morta relê célula e CSF. O vigia usa a mesma consulta para medir retenções. `app/chamados/reconciliador.py:1802`, `app/chamados/management/commands/reconciliar_chamados.py:89`
- `app/chamados/reconciliador.py:1654` | Órfãs leem lâmpadas e vitalidade. `app/chamados/reconciliador.py:1287`
- `app/chamados/reconciliador.py:1662` | O fechador de lastro relê célula, marcos e CSF. `app/ponto/services/lastro.py:431`
- `app/chamados/reconciliador.py:1603` | A fábrica relê as células dos dias do lote e sai para dia sem trabalho. `app/chamados/services/fabrica_da_celula.py:112`, `app/chamados/services/fabrica_da_celula.py:299`
- `app/chamados/reconciliador.py:1604` | A ponta pequena verifica a presença de veredito para os dias do lote. `app/ponto/services/ponta_pequena.py:55`, `app/ponto/services/ponta_pequena.py:118`
- `app/chamados/reconciliador.py:1593` | O consumidor lê o adiamento e acumula os contadores. Na baixa, falha gasta tentativa, adiamento conserva a pendência e sucesso grava `processado_em`. `app/chamados/reconciliador.py:1594`, `app/chamados/reconciliador.py:1611`
- `app/chamados/management/commands/consumir_eventos_celula.py:31` | Único leitor de produção do dicionário retornado pelo consumidor. O comando do cron exibe `retratados`, `premissa`, `orfas`, `disputas_barradas`, `adiados` e `falhas`. Os vigias de reconciliação, órfãs e lastro consultam o estado persistido da fila. `app/chamados/management/commands/consumir_eventos_celula.py:35`, `app/config/crons.py:394`, `app/chamados/management/commands/reconciliar_chamados.py:69`, `app/chamados/reconciliador.py:1417`, `app/ponto/services/lastro.py:465`

## 06/12 00:25 · sessao 70db488e4e7f · - · - · origem=Ronald (tmux)

6. Censo do resultado

- `app/chamados/reconciliador.py:1640` | Único chamador de `_julgar_folgas_reescritas_do_lote`. O efeito é persistido na célula e no chamado. O retorno de `julgar_celula` é descartado em `app/chamados/reconciliador.py:1697` e produzido em `app/ponto/services/cartorio.py:2198`.
- `app/chamados/reconciliador.py:1642` | Perguntas absolvidas leem a célula e a vitalidade para carimbar. `app/chamados/reconciliador.py:732`, `app/chamados/reconciliador.py:747`, `app/chamados/reconciliador.py:847`.
- `app/chamados/reconciliador.py:1645` | O CSF relê as células dos dias do lote e retorna fechos e adiamento. `app/chamados/reconciliador.py:1713`, `app/chamados/reconciliador.py:1729`.
- `app/chamados/reconciliador.py:1647` | A absolvição genérica de turno relê a célula e cede quando o CSF se aplica. `app/chamados/reconciliador.py:1190`, `app/chamados/reconciliador.py:1218`, `app/chamados/reconciliador.py:1226`. A mesma leitura abastece o vigia e a guarda de nascimento. `app/chamados/reconciliador.py:1498`, `app/chamados/models.py:1029`, `app/chamados/models.py:1138`, `app/chamados/models.py:1182`.
- `app/chamados/reconciliador.py:1651` | Premissa morta reconsulta a célula e o CSF. `app/chamados/reconciliador.py:1802`, `app/chamados/reconciliador.py:1825`. O vigia usa o mesmo retorno para contar retidos. `app/chamados/management/commands/reconciliar_chamados.py:89`.
- `app/chamados/reconciliador.py:1654` | Órfãs consultam lâmpada e vitalidade. `app/chamados/reconciliador.py:1287`.
- `app/chamados/reconciliador.py:1662` | Lastro relê célula e CSF. `app/ponto/services/lastro.py:431`.
- `app/chamados/reconciliador.py:1603` | A fábrica relê as células do lote e sai para dia sem trabalho. `app/chamados/services/fabrica_da_celula.py:299`, `app/chamados/services/fabrica_da_celula.py:112`.
- `app/chamados/reconciliador.py:1604` | A decisão de ponta pequena por dia do lote verifica se há veredito. `app/ponto/services/ponta_pequena.py:55`, `app/ponto/services/ponta_pequena.py:118`.
- `app/chamados/reconciliador.py:1593` | O consumidor lê o adiamento para deixar o evento pendente, registrar falha ou marcá-lo processado. `app/chamados/reconciliador.py:1611`.
- `app/chamados/management/commands/consumir_eventos_celula.py:31` | Único leitor de produção do dicionário do consumidor. Exibe retratados, premissa, órfãs, disputas barradas, adiados e falhas. `app/chamados/management/commands/consumir_eventos_celula.py:35`, `app/config/crons.py:394`.
- `app/chamados/management/commands/reconciliar_chamados.py:69` | Vigia do estado persistido. Também leem a pendência os vigias de órfãs e lastro. `app/chamados/reconciliador.py:1417`, `app/ponto/services/lastro.py:464`.
- `app/ponto/supra_juiz.py:563` | Único leitor semântico de `ata['lavra_csf']`. A autorização e o texto da retratação consomem sua resposta. `app/ponto/supra_juiz.py:569`, `app/ponto/supra_juiz.py:581`, `app/ponto/supra_juiz.py:603`.
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:271:test_red_2_intervalo_frota_sem_recalculo` | O teste ORM exige evento pendente sem `lavra_csf` após regen e, após consumo, resolução via sistema e auditoria da lavra. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:285`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:295`. A fixture grava ata e DNA. O `julgada_em` anterior à regen não está demonstrado nela. `app/chamados/tests/_dia_regularizado.py:11`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` | O teste com `julgada_em` anterior à reescrita exige despacho e consulta do consumidor e uma única ocorrência. `app/ponto/tests/test_e4b_c5_sem_banco.py:418`, `app/ponto/tests/test_e4b_c5_sem_banco.py:437`, `app/ponto/tests/test_e4b_c5_sem_banco.py:441`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:224` | A fixture extrai a função privada por nome. Outra extração está em `app/ponto/tests/test_os6_turno_aberto_saida.py:340`. O mutante da chamada ao cartório está em `app/chamados/tests/e4b_c7_mutantes.py:88`.

## 06/12 00:25 · sessao 57db95eeecf7 · - · - · origem=Ronald (tmux)

- `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` fixa o SIM de `para_relavra`. A célula está em folga editada, com `furo/cartorio` e `julgada_em` anterior à reescrita. O teste exige que o consumidor consulte o juiz, chame o cartório uma vez e resolva o chamado pela lavra criada no dublê. Essa ordem muda com (b). `app/ponto/tests/test_e4b_c5_sem_banco.py:416`, `app/ponto/tests/test_e4b_c5_sem_banco.py:441`
- `app/chamados/tests/e4b_c7_mutantes.py:88` remove o despacho ao cartório para matar o teste acima. `app/chamados/tests/e4b_c7_mutantes.py:78` usa `para_relavra=False` como âncora textual em outro mutante. A igualdade da resposta CSF entre consumidor, comando e cartório continua coberta em `app/ponto/tests/test_e4b_c5_sem_banco.py:1345:test_RED_juiz_responde_igual_para_os_tres_chamadores`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:523:test_RED_E_folga_reescrita_contorna_a_lavra`, `app/ponto/tests/test_e4b_c5_sem_banco.py:527:test_RED_c21_consumidor_so_le_a_lavra_gravada` e `app/ponto/tests/test_e4b_c5_sem_banco.py:535:test_RED_evento_entrega_folga_reescrita_com_lavra_humana` testam a leitura da lavra gravada e a precedência do admin. A fixture chama diretamente `_retratar_cobrancas_das_celulas_do_lote`. `app/ponto/tests/test_e4b_c5_sem_banco.py:448`, `app/ponto/tests/test_e4b_c5_sem_banco.py:457`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:224` e `app/ponto/tests/test_os6_turno_aberto_saida.py:340` extraem `_julgar_folgas_reescritas_do_lote` por nome. Se a definição sair, a extração falha em `app/chamados/tests/e4_apoio.py:18`.
- RED de cadastro. Edite um template compartilhado para tornar folga um dia passado em competência aberta. A célula anterior é de trabalho, `furo/cartorio`, `julgada_em=t0`, com cobrança legada da fila sem `marcos_faltantes`. A reescrita marca `t1>t0`. Esperado em (b) é julgamento da nova folga na regen, lavra `COBRANCA_EM_DIA_SEM_TRABALHO` para o chamado pela porta P13, seguida de execução CSF quando as guardas permitem. O ato de lavra deve poder ser visto na trilha, pois uma segunda passada após o fecho pode retirar `ata.lavra_csf`. A frota passa `recalculo=False` e hoje pula o julgamento explícito da regen. `app/escala/services/cadastro_tipo.py:323`, `app/escala/services/cadastro_tipo.py:355`, `app/ponto/portas/celula.py:308`, `app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1141`, `app/ponto/services/cartorio.py:1047`
- RED do consumidor. Entregue o evento de uma folga reescrita em `t1`, com `julgada_em=t0<t1`, veredito anterior `furo/cartorio` e ata sem lavra CSF aplicável. Esperado em (b) é zero despacho ao cartório, zero retratação CSF e `None` na consulta com `quando_aplicavel=True`. Hoje a segunda pergunta permite o despacho. `app/ponto/tests/test_e4b_c5_sem_banco.py:415`, `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1697`, `app/chamados/reconciliador.py:1729`, `app/ponto/supra_juiz.py:606`, `app/ponto/supra_juiz.py:744`
- Leis lidas: `app/docs/LEIS.md:60` L-002, `app/docs/LEIS.md:65` L-007, `app/docs/LEIS.md:95` L-061, `app/docs/ADR/0002-celula-e-o-dia.md:44` porta P13, `app/docs/PROMPTS.md:3549` E4B-CONTRATO-UNICO-0512-1930. Registro do aval E4B-PERGUNTA-SAI-DO-RECONCILIADOR-0612-0020 na árvore [nao verificado].

## 06/12 00:24 · sessao def412e67c2e · - · - · origem=Ronald (tmux)

4. **Sim na regen com recálculo.** A regeneração atualiza `trabalha` e `regenerada_em`, preserva o julgamento anterior no passado e chama `julgar_celula(..., forcar=True)` nos dias tocados até hoje, excluídos os vereditos humanos. `app/ponto/portas/celula.py:297`, `app/ponto/portas/celula.py:308`, `app/ponto/portas/celula.py:312`, `app/ponto/portas/celula.py:393`, `app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:481`

- O cartório recebe a folga com reescrita registrada e usa o classificador para identificar a cobrança legada viva sem `marcos_faltantes` na fila. Passa `(reescrita, ids)` a `CelulaDia.lavrar_veredito` nos dois ramos. A porta grava ou retira `ata['lavra_csf']` e preserva o veredito do admin. `app/ponto/services/cartorio.py:1335`, `app/ponto/services/cartorio.py:1355`, `app/ponto/services/cartorio.py:1613`, `app/ponto/services/cartorio.py:1955`, `app/ponto/services/cartorio.py:2205`, `app/ponto/services/cartorio.py:2220`, `app/escala/models.py:1839`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1145`
- **Não no ato da regen de frota.** A alteração de template chama a regen com `recalculo=False`; a folga tocada gera evento, e hoje o reconciliador encaminha ao cartório se `julgada_em` for anterior à reescrita. O teste da frota fixa essa ordem, inclusive a consulta à segunda pergunta antes da lavra. `app/escala/services/cadastro_tipo.py:353`, `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:469`, `app/ponto/supra_juiz.py:741`, `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1697`, `app/ponto/tests/test_e4b_c5_sem_banco.py:415:test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf`
- A folga decorrente de encerramento de vínculo no passado tem um ramo que grava apenas `trabalha` e `dna`. Sem carimbo anterior de regeneração ou edição, essa folga não entra na lavra específica de reescrita. `app/ponto/portas/celula.py:272`, `app/ponto/portas/celula.py:279`, `app/ponto/services/cartorio.py:2207`

Leis lidas — escritor único e juiz único em `app/docs/PROMPTS.md:3549`, testemunha lê em `app/docs/LEIS.md:60`, declaração do juiz CSF em `app/docs/CORTES.md:522`. Aval nominal c28 na árvore [nao verificado].

## 06/12 00:24 · sessao a4e3cf9812d4 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

Cura c3 implementada na cópia. O leitor gravado consulta `turno_aberto_de` pela forma em lote e devolve a linha materializada cuja entrada coincide com a julgada. O dashboard inicial e o JSON usam a mesma lista para o número e o card. A rota `/ponto/turnos-abertos/` também consulta o juiz em lote. Apliquei na cópia a baixa desse pendente, com zero juízes novos. [r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:6) [nao verificado]

Na base `5bc408acf`, os cinco testes focados produziram seis falhas por asserção, contando as duas variantes sem prazo. Com a cura, 39 testes passaram na execução local com dublês do Django. A contagem de carga foi de cinco chamadas para um colaborador e cinco para seis. [REDs e contagem](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:11)

Cada mutante derrubou o teste correspondente: [nao verificado]

- **M1** restaurou o prazo pelo vínculo da data gravada, desligando a consulta ao juiz. [r.md:15](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:15)
- **M2** voltou a incluir linhas com prazo `None` que o juiz não selecionou. [r.md:16](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:16)
- **M3** retirou do lote as bordas da véspera, fazendo a batida solta das 06h59 contar às 23h30. [r.md:17](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:17)
- **M4a** restaurou a contagem do dashboard pelo estoque e o recorte de 24h do card. **M4b** restaurou o pareamento histórico e o corte de 26h da tela de abertos. [r.md:18](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:18)

O runner padrão parou no import de `django.core`. A comparação SQL está no teste para a inteira. PostgreSQL, execução no runner da casa e impacto em produção [nao verificado]. O censo e o corpo do commit estão no `r.md` para conferência pelo Code e pelo Opus. [r.md:23](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:23) [nao verificado]

## 06/12 00:10 · sessao ec26c34e85ca · INVENTARIO-GERADOR · construtor · origem=Code

Implementei a cura c18. O validador único aceita `corte:` pela frase literal `corte Ronald` em `CORTES.md` ou pelo ID da mesma linha. A auditoria registrou as 65 etiquetas e corrigiu 28. AUS-06 passou a citar os artigos de férias da CLT. CMP-16 e CMP-14-DSR ficaram com pendências explícitas. [Validador](/home/ronald/wt-codex-inventario-gerador-211854/app/folha/tests/_inventario_bateria.py:51) · [Auditoria](/home/ronald/wt-codex-inventario-gerador-211854/app/r.md:8) [nao verificado]

O RED reproduziu a aceitação indevida de `aval`, `corte`, `RETOMA` e `LU-01` na base. O selo passou após a cura. [Evidência do RED e do aceite local](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:152) [nao verificado]

- **M1** voltou a importar IDs de `PROMPTS.md`. O selo falhou para `aval`, `corte` e `RETOMA`. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:194)
- **M2** retirou a exigência de `corte Ronald` na frase literal. O selo falhou para `LU-01`. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:214)
- **M3** retirou a frase literal e conservou só o ID. O selo falhou para a frase registrada. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:235)
- **M4** restaurou o formato restrito de ID e prefixo. O selo falhou para `RESPOSTAS-COERENCIA-1.6`. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:256)

Selo dirigido, publicação, censo e controle locais retornaram `rc 0`. Suíte em banco, produção e certificação pelo Code e pelo opus [nao verificado]. [Resultados finais](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c18_evidencia.txt:312) [nao verificado]

## 06/12 00:03 · sessao d652be3dd4d3 · REGEN-09-PREVISTO-612-935 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: declarar regen_previsto_exato em FORA_DE_PIPELINE e rodar o recorte no Code | onde: app/config/crons.py:769  
leis lidas: LEI-AKITA 1, 5, 7 e 9 (`CLAUDE.md:11`, `:22`, `:26`, `:31`), L-092, L-123 e L-126 (`app/docs/LEIS.md:125`, `:144`, `:147`).

Na cópia, a REGEN usa a trava canônica de Colaborador entre as travas de Empresa e `FechamentoMensal`. A restauração e o recálculo compartilham o mesmo `update` no serviço de fechamento. A restauração repassa o `atualizado_em` lido sob trava para que só `previsto_em` mude de valor. O snapshot precede a escrita e a auditoria estrita a sucede. [Porta REGEN](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/portas/regen_exportada.py:133) · [Escritor](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/services/fechamento.py:1548)

| Falha da c1 | Base `82de75956` → HEAD `37f1e3464` |
| --- | --- |
| 1. Command sem casa | Command novo na c1, em `ponto/management/commands/regen_previsto_exato.py:33`. O contrato lê a mesma casa nos dois hashes, em `chamados/tests/test_contract_crons.py:220` e `config/crons.py:769`. |
| 2. Trava | Trava direta nova na c1, em `ponto/portas/regen_exportada.py:135`. Na base, a REGEN delegava o recálculo em `ponto/portas/regen_exportada.py:184`. O dono da trava está em `chamados/tests/test_e1_v7_catracas.py:85`. |
| 3. Porta da folha | Escrita nova fora do dono, em `ponto/portas/regen_exportada.py:164` na c1. O escritor do recálculo está em `ponto/services/fechamento.py:1321` nos dois hashes. |
| 4. Carimbo | A escrita nova da c1 passa só `previsto_em`, em `ponto/portas/regen_exportada.py:164`. O escritor preexistente já passava `atualizado_em` nos dois hashes, em `ponto/services/fechamento.py:1322`. |
| 5. Lote do gravado | O mesmo `update` novo da c1 aparece fora do dono. O selo identifica o dono pelo arquivo e usa a linha para reportar o achado, em `ponto/tests/test_selo_gravado_um_escritor_em_lote.py:39` e `:85`. |

A mudança preservou as âncoras e as listas dos selos. O bloqueio B6.1 fica na casa pétrea. A entrada exata para `app/config/crons.py:769` é:

```python
    'regen_previsto_exato':
        'CORRECAO AVULSA SOB ORDEM (REGEN-09-PREVISTO-612-935): restaura previsto_em exato '
        'pela porta REGEN, com trilha e snapshot de reversao; nao agendar.',
```

**Contagens locais.** O runner Django tentou os seis módulos e parou antes de executar testes porque faltava `django.core`. Pelo `unittest`, a c1 original passou **16/16** e a REGEN da cópia passou **18/18**. Os recortes auxiliares deram catracas **22/22**, porta da folha **5/5**, escritor em lote **3/3** e carimbo **4/4** no recorte estático. B6.1 deu **1/2** na cópia e **2/2** com a entrada proposta aplicada só em memória. [Import do runner](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/manage.py:11) · [Contagens e limites](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:32) [nao verificado]

**RED-CERTO.** Os dois testes novos falharam na c1. O mutante que omite `PerguntaDisputa.trava_do_colaborador` quebrou a asserção de ordem. O mutante que restaura o `update` direto da c1 deixou o escritor compartilhado com zero chamadas. Cada mutante produziu uma falha no teste correspondente. [Testes RED](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/ponto/tests/test_regen_previsto_exato.py:209) [nao verificado]

O patch ficou na cópia, fora do índice e sem commit, conforme a vedação de escrita em `.git` do brief. O corpo proposto com `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-regen-09-previsto-612-935-231936/app/r.md:50). Suite Django, certificação Code/opus e estado de produção [nao verificado]. [nao verificado]

_10820 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
