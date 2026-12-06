# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 22:48** · publicado em **05/12/2026 22:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 22:48 · sessao 11aee1cd782f · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**c27 em memória: 45 mutantes, 45 mortos por asserção, 0 sobreviventes e 0 âncoras inválidas.** Atualizei as nove âncoras e preservei os 45 mutantes. O executor rejeita âncoras ausentes ou duplicadas antes do controle. As mudanças de código ficaram no executor e na bateria de testes. [Executor](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/e4b_c7_mutantes.py:275) [nao verificado]

- `cartorio_ignora_lavra_anterior` exclui a lavra anterior da reserva ao CSF. Com entrada às 19h e saída às 07h registradas, o cartório grava `concorde` e mantém o chamado aberto nessa passada. O mutante resolve o chamado, com e sem fio. [Teste do cartório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:1279) [nao verificado]
- `absolvicao_antes_da_relavra` executa a absolvição genérica antes do CSF. No teste, um chamado tem lavra CSF e o outro é de folga sem batidas. Os dois fecham, mas o mutante inverte a ordem esperada das notas de `34, 35` para `35, 34`. [Teste do consumidor](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:325) [nao verificado]

Os 56 testes da bateria de ponto em memória passaram, incluindo **col246, célula 136215, chamado 36424**. O recorte completo da c27, a execução ORM e a certificação pelo Code e pelo opus ficam [nao verificado]. [Caso col246](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:236) · [Relatório r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:1) [nao verificado]

## 05/12 22:47 · sessao 46c3b97dbe52 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · verificador · origem=Code

RESUMO: achado | proximo: fechar os sobreviventes de derivação e data antes do opus | onde: app/ponto/tests/test_contract_juiz_expiracao.py:115  
leis lidas: LEI-AKITA 2 e 5 (`CLAUDE.md:14`, `CLAUDE.md:22`), MÃO ÚNICA (`CLAUDE.md:154`), L-002, L-021 e L-113 (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:72`, `app/docs/LEIS.md:155`).

## 1. RED-CERTO

O anexo mostra dez falhas em asserções. A reconstrução em memória dos dois tetos descritos para a base reproduziu as dez. Na cura, os 14 testes isolados passaram com os corpos da cópia, `unittest` e dublês de ORM e fuso. A identidade da base e a reexecução do recorte Django de 15.389 testes ficam [nao verificado]. `app/docs/BACKLOG.md:1220` · `app/ponto/tests/test_colabs_em_turno_stored.py:81` · `app/ponto/tests/test_contract_juiz_expiracao.py:126` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:354`

| Falha | Motivo | Veredito |
|---|---|---|
| `test_escala_responde_pela_data_do_turno` | A base mantém a candidata às 21h30. O vínculo diurno encerrado ainda cobre `data_turno` e dá prazo às 21h. `app/ponto/tests/test_colabs_em_turno_stored.py:120` | **certo** |
| `test_sem_escala_ou_sem_fim_continua_viva` — sem escala | O teto pela entrada elimina a candidata. O juiz devolve `None` sem escala. `app/ponto/tests/test_colabs_em_turno_stored.py:111` · `app/ponto/turnos.py:1995` | **certo** |
| `test_sem_escala_ou_sem_fim_continua_viva` — escala sem hora de fim | O teto pela entrada elimina a candidata. A janela sem fim dá prazo `None`. `app/ponto/tests/test_colabs_em_turno_stored.py:112` · `app/ponto/turnos.py:1998` | **certo** |
| `test_vence_so_pela_entrada_e_segue_viva_pelo_juiz` | Entrada às 8h mais jornada e margem dá 20h. Às 20h30 a candidata ainda vive pelo juiz, cujo prazo é 21h. `app/ponto/tests/test_colabs_em_turno_stored.py:98` | **certo** |
| `test_vence_so_pelo_fim_gravado_e_segue_viva_pelo_juiz` | Fim gravado às 16h mais margem dá 20h. Às 20h30 a candidata ainda vive pelo juiz, cujo prazo é 21h. `app/ponto/tests/test_colabs_em_turno_stored.py:106` | **certo** |
| `test_vence_so_pelo_juiz_com_fim_gravado_tardio_ou_nulo` — fim às 18h | Os tetos antigos permitem a candidata às 21h30. O juiz vence às 21h. `app/ponto/tests/test_colabs_em_turno_stored.py:91` | **certo** |
| `test_vence_so_pelo_juiz_com_fim_gravado_tardio_ou_nulo` — fim nulo | O teto pela entrada permite a candidata às 21h30. A escala do turno dá prazo às 21h mesmo com o campo nulo. `app/ponto/tests/test_colabs_em_turno_stored.py:91` | **certo** |
| `test_ninguem_recalcula_o_prazo_da_aberta` | O AST detecta a soma de fim gravado e margem no leitor. A reconstrução aponta `turnos_em_turno_stored`. `app/ponto/tests/test_contract_juiz_expiracao.py:109` · `app/ponto/tests/test_contract_juiz_expiracao.py:129` | **certo** |
| `test_MORDE_sitio_novo_e_lista_velha_ficam_vermelhos` | A asserção esperava só o sítio sintético `regua_para`. O sítio antigo já presente no censo acrescenta um segundo resultado. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:408` | **errado** como RED da expiração |
| `test_a_arvore_nao_tem_sitio_novo_nem_lista_velha` | A guarda detecta `ativa=True` fora da lista. A reconstrução aponta `turnos_em_turno_stored`. É a guarda estrutural do mutante (d). `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:348` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:354` | **errado** como RED direto da expiração |

## 2. Mutantes executados em memória

| Mutante | Resultado |
|---|---|
| **(a)** Recalcular no leitor com `janela_turno_de` e `timedelta` sob apelidos | **Morto** por `test_ninguem_recalcula_o_prazo_da_aberta`. A variante equivalente `agora - margem > fim` **sobreviveu**. A guarda só procura soma. `app/ponto/tests/test_contract_juiz_expiracao.py:29` · `app/ponto/tests/test_contract_juiz_expiracao.py:115` |
| **(b)** Ignorar o fim gravado | **Sobreviveu por construção.** A mutação tem AST idêntica à cura. O juiz já usa o fim da janela da escala. O inverso, priorizar o fim gravado, **morreu** em `test_vence_so_pelo_fim_gravado_e_segue_viva_pelo_juiz` e no subcaso de fim tardio. `app/ponto/turnos.py:1987` · `app/ponto/tests/test_colabs_em_turno_stored.py:95` · `app/ponto/tests/test_colabs_em_turno_stored.py:108` |
| **(c)** Ignorar a escala da data do turno | Passar `tipo=None` **morreu** em `test_escala_responde_pela_data_do_turno`. Buscar o vínculo pela data de `agora` **sobreviveu** aos 14 testes. O caso de troca consulta às 21h30 do próprio `data_turno`, e a borda noturna mantém o mesmo vínculo. `app/ponto/selecao_periodo.py:271` · `app/ponto/tests/test_colabs_em_turno_stored.py:120` · `app/ponto/tests/test_colabs_em_turno_stored.py:127` |
| **(d)** Repor a exceção `ativa=True` no semselo5 | A exceção sozinha **morreu** por lista velha em `test_a_arvore_nao_tem_sitio_novo_nem_lista_velha`. Ao repor também o filtro, a guarda aceita a exceção e `test_escala_responde_pela_data_do_turno` **mata** a regressão de valor. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:348` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:360` · `app/ponto/tests/test_colabs_em_turno_stored.py:125` |

## 3. Censo AST dos leitores

- Nos 791 arquivos Python de produção examinados, resolvendo apelidos de import, a única soma encontrada de fim mais margem **para expirar** está no juiz. Os leitores diretos são `turnos_em_turno_stored`, `turno_aberto_vivo` e `_dia_encerrado_motivo_puro`. Entre os indiretos, `_tad_a8`, `_tad` e `_turno_vivo` resolvem para `turno_aberto_de`. `app/ponto/turnos.py:1981` · `app/ponto/turnos.py:2001` · `app/ponto/turnos.py:2090` · `app/ponto/selecao_periodo.py:277` · `app/api/views.py:621` · `app/ponto/services/triagem_batida.py:198` · `app/relatorios/cartao_pela_celula.py:404`
- A TV e o painel operacional somam 30 minutos para definir o status visual de uma jornada já julgada viva. O cron de lembretes lê `dt_fim_previsto` e chama `lembrete_fim_turno`. O cron avançado chama `nivel_turno_aberto`. `app/core/views.py:807` · `app/core/views.py:831` · `app/core/services/painel_op.py:167` · `app/core/services/painel_op.py:190` · `app/ponto/management/commands/processar_alertas_turno.py:100` · `app/ponto/management/commands/processar_alertas_turno.py:118` · `app/ponto/management/commands/processar_alertas_avancados.py:70`
- Ainda há diferenças na **inclusão em listas**. `/ponto/turnos_abertos/` usa um corte próprio de 26h pela entrada. O dashboard inicial e a lista do JSON pré-selecionam pelas batidas das últimas 24h. `turno_aberto_de` passa a escala de hoje ao juiz, enquanto o contador gravado passa a de `data_turno`. Assim, compartilhar o cálculo do prazo ainda permite respostas diferentes. `app/ponto/views.py:388` · `app/ponto/views.py:396` · `app/core/views.py:165` · `app/core/views.py:1184` · `app/ponto/turnos.py:2219` · `app/ponto/turnos.py:2282` · `app/ponto/selecao_periodo.py:271`

## 4. Contraexemplo além do golden

Entrada em **29/10 às 19h**, `dt_fim_previsto=None`, vínculo noturno **19h–07h** encerrado em 29/10 e vínculo **09h–17h** começando em 30/10. Em memória, a cura contou a candidata às **11h00** de 30/10 e a retirou às **11h00min01s**. O mutante que consulta a escala de `agora` já a retirou às **11h00**, pois calculou o fim diurno sobre 29/10. `app/escala/alimentacao.py:222` · `app/ponto/selecao_periodo.py:164` · `app/ponto/selecao_periodo.py:271` · `app/ponto/turnos.py:1998`

Retirando o vínculo do dia do turno e mantendo o fim nulo, o prazo fica `None`. A candidata ainda contou às **22h de 30/10**, 27h depois da entrada. Se essa entrada for a única batida, ela já fica fora do universo de 24h da lista no mesmo JSON. `app/ponto/turnos.py:1995` · `app/ponto/selecao_periodo.py:277` · `app/core/views.py:1166` · `app/core/views.py:1184`

## 5. Mão única e dinheiro gravado

**O caminho verificado é de leitura.** Ele consulta `TurnoMaterializado` e os vínculos do dia, monta um mapa em memória e entrega sua contagem ao `em_turno` do JSON. A escrita de turnos fica em `recompute_turnos`. O cartão consulta `turno_aberto_de` por outro caminho. A comparação integral do diff com a base e os valores ou hashes das competências exportadas em produção ficam [nao verificado]. `app/ponto/selecao_periodo.py:251` · `app/ponto/selecao_periodo.py:266` · `app/escala/alimentacao.py:362` · `app/core/views.py:1210` · `app/ponto/nucleo.py:61` · `app/relatorios/cartao_pela_celula.py:403`

## 05/12 22:47 · sessao d4164151962e · RAZAO-DA-SOBRA · sonda · origem=Code

RESUMO: verde | proximo: sessao decide o pouso | onde: app/docs/PROMPTS.md:3552  
leis lidas: L-007 (`app/docs/LEIS.md:65`), L-009 (`app/docs/LEIS.md:67`), L-092 (`app/docs/LEIS.md:125`), L-113 e DINHEIRO 2 (`app/docs/LEIS.md:155–156`). Aval conferido em `app/docs/PROMPTS.md:3552`.

**LIMPO — só carimbos.** Na empresa 2, competência 09/2026, a sonda comparou os 463 pares e reportou quatro diferenças em dois colaboradores. **Zero colaboradores com diferença de classe (c)**. Nenhum campo de dinheiro, horas, minutos, dias, DSR, status, motivos ou causa mudou entre as duas fotos. As referências `sonda_autopsia09c.stdout` numeram a saída colada a partir de `sonda_leitura`, contando a linha em branco. `sonda_autopsia09c.stdout:1–11`.

**1. Hashes.** Os dois AGORA batem em `48a90fc29725`. Com a mesma receita validada no AGORA e os mesmos 463 colaboradores, o ANTES das 04:00 deu `074370a06688`, igual à referência das 11:22. Nas quatro diferenças reportadas, apenas as duas de `previsto_em` entram no hash. `atualizado_em` fica fora. `sonda_autopsia09c.stdout:3–11`, `app/docs/RELATO.md:256`, `app/ponto/management/commands/lavrar_dias_pagos.py:68–78`.

**2. Todas as linhas DIF.** Datas em UTC. `sonda_autopsia09c.stdout:7–11`.

| Classe | colaborador_id | Campo | Antes | Agora | Fonte |
|---|---:|---|---|---|---|
| (a) | 612 | `previsto_em` | `2026-09-30T19:56:52.034336Z` | `NULL` | `sonda_autopsia09c.stdout:7` |
| (a) | 935 | `previsto_em` | `2026-09-30T19:56:46.635332Z` | `NULL` | `sonda_autopsia09c.stdout:9` |
| (b) | 612 | `atualizado_em` | `2026-09-30T19:56:52.035399Z` | `2026-12-04T14:35:00.816147Z` | `sonda_autopsia09c.stdout:8` |
| (b) | 935 | `atualizado_em` | `2026-09-28T03:44:52.971120Z` | `2026-12-04T14:30:39.398358Z` | `sonda_autopsia09c.stdout:10` |

**3. LOG e escritor.** Não há mudança (c) a explicar. A sonda informa 443 registros, e o trecho colado mostra eventos de `EscalaColaborador`. A porta do mensal registra `regen_em_exportada` em `FechamentoMensal`, com hashes e campos dos dois lados. A presença dessa ação entre os registros omitidos fica [nao verificado]. `sonda_autopsia09c.stdout:11–16`, `app/ponto/portas/celula.py:369–380`, `app/ponto/portas/regen_exportada.py:204–217`.

Na cópia, `recalcular_fechamento_mes` grava `motivos_espelho` via `QuerySet.update()` no ramo de escrita com status diferente de `aberto`. O `auto_now` não dispara nesse caminho, e o próprio `update()` passa `atualizado_em=timezone.now()`. **O escritor consulta a `GUARDA_COMPETENCIA`**. Setembro de 2026 consta nela, e o recálculo pula a escrita para a empresa cuja exportação vigente a guarda protege. `app/ponto/services/fechamento.py:38–44,1031–1056,1291–1323,1347–1350,1748–1760`.

Os quatro DIFs são compatíveis com `invalidar_previsto`, chamado no `post_save` de `EscalaColaborador`. Esse escritor filtra pelo colaborador e pelo `previsto_em` preenchido, zera `previsto_em` e avança `atualizado_em` sem consultar a guarda. A execução específica para 612 e 935 e a autoria ficam [nao verificado]. `app/escala/signals.py:137–146`, `app/ponto/services/fechamento.py:1835–1841`, `sonda_autopsia09c.stdout:7–10`.

## 05/12 22:46 · sessao 79c88d71e09d · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

**C75 implementada na lavra existente do cartório.** Na prova em memória, o dia da demissão sem batida apurável e o dia anterior à admissão passaram a `concorde`, com O66 de **1 para 0** em cada caso. Com batida no dia da demissão, o controle preservou `FURO_PARCIAL` e a pergunta viva. O ativo sem demissão conservou `furo` ou `cobrado`, conforme o fio. [cartorio.py:1403](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1403) · [red_c75_evidencia.txt:9](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/red_c75_evidencia.txt:9)

**RED-CERTO para conferência do Code.** Os quatro testes falharam no HEAD pelas asserções esperadas e passaram com a cura. O recorte em memória passou com 17 testes. Os oito mutantes mortos removeram a igualdade no dia da demissão, a condição anterior à admissão, a guarda de `FURO_PRE_ADOCAO`, a exigência de turno sem batida, a consulta a `esta_desligado`, a guarda da promoção a `cobrado`, a marca na impressão ou a proteção K9. [Comando e resultados](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/red_c75_evidencia.txt:16) [nao verificado]

**Quem mais lê a lavra.** A fábrica e o reconciliador do fio, a folha e a ação DP, a grade, o comando `supra_juiz` e os relatórios leem o resultado gravado ou seus campos derivados. O [r.md](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:16) traz os pontos de leitura com arquivo e linha.

O ORM ficou pendente porque o ambiente não encontra `django.core`. Suíte inteira c75, O66 em produção e rechecagem individual de `133670`, `148396` e `154650` [nao verificado]. A certificação fica com o Code e o opus verificador. [red_c75_evidencia.txt:101](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/red_c75_evidencia.txt:101) · [r.md:14](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:14) [nao verificado]

## 05/12 22:43 · sessao fc7c0b29fde6 · INVENTARIO-GERADOR · construtor · origem=Code

A c16 ficou verde no recorte local. O gerador e o censo usam o mesmo validador. Mantive as combinações de leis cadastradas da c15, com conferência de cada `L-NNN`. [Validador](/home/ronald/wt-codex-inventario-gerador-211854/app/folha/tests/_inventario_bateria.py:14) · [Relato](/home/ronald/wt-codex-inventario-gerador-211854/app/r.md:5) [nao verificado]

AUS-08 e ESC-09 passaram a `clt: art.`. ESC-09-HE50 e CMP-15 passaram a `sem lei:` porque a rubrica de HE50 e o formato do recibo seguem em aberto. A porta existente gerou o par local de 65 casos com histórico sintético. O Markdown bateu byte a byte com a projeção do JSON. [Decisões](/home/ronald/wt-codex-inventario-gerador-211854/app/r.md:7) · [Markdown](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/lista.md:1) · [JSON](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/lista.json:1) · [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:251)

Os sete testes novos falharam na c15, sem erros de execução, e passaram com a cura. Os dois módulos locais passaram 122 testes. [RED](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:89) · [Cura](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:111) · [Regressão](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:258) [nao verificado]

- **M1** removeu a exigência de corte cadastrado. Três testes detectaram a aceitação indevida de um artigo da CLT, de uma pendência da FILA e de um ID inventado. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:154) [nao verificado]
- **M2** aceitou `sem lei:` vazio. **M3** dispensou a âncora da FILA. Cada teste detectou a entrada indevida correspondente. [M2](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:178) · [M3](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:200) [nao verificado]
- **M4** tornou o número do artigo opcional. **M5** truncou a lei na primeira vírgula, e o teste de publicação detectou a perda do art. 134 em AUS-08. [M4](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:222) · [M5](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c16_evidencia.txt:246) [nao verificado]

Inteira c16, certificação pelo Code e pelo opus e publicação em produção [nao verificado].

## 05/12 22:42 · sessao b2d6432ea647 · RAZAO-DA-SOBRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter o COPY integral e a trilha desde a medição das 11:22 | onde: app/docs/RELATO.md:4  
leis lidas: L-007 (`app/docs/LEIS.md:65`), L-009 (`app/docs/LEIS.md:67`), L-092 (`app/docs/LEIS.md:125`), L-113 e DINHEIRO 2 (`app/docs/LEIS.md:155–156`), aval TRES-RESPOSTAS-0512-2235 item 1 (`app/docs/PROMPTS.md:3552`).

**PAREI !** O pouso de `f4dfc6bea` segue bloqueado. Há mudança de classe (c) em **2 colaboradores** entre 04:00 e AGORA, sem `regen_em_exportada` no LOG fornecido. A ligação dessas duas mudanças com a transição específica das 11:22 e a existência de REGEN fora do LOG fornecido ficam [nao verificado]. `app/docs/RELATO.md:4`, `fm09_0412_0400.tsv:2,108`, `sonda_autopsia09b.stdout:187,375,468–588`.

## 1. ANTES × AGORA

Das **463** linhas `ROW` da emp 2, **228** têm par completo no COPY recebido, **234** ficam sem par e **1** tem par parcial. O COPY termina no meio de `previsto_em` do col511. O total de colaboradores com diferença de classe (c) na competência inteira fica [nao verificado]. Nas referências abaixo, `sonda_autopsia09b.stdout` numera a saída colada a partir de `sonda_leitura`. `fm09_0412_0400.tsv:1–298`, `sonda_autopsia09b.stdout:4–467`.

### (a) `previsto_em` e `derivado_em`

| colaborador_id | campo | antes | agora |
|---|---|---|---|
| 612 | `previsto_em` | `2026-09-30T19:56:52.034336+00:00` | `NULL` (`fm09_0412_0400.tsv:153`, `sonda_autopsia09b.stdout:277`) |
| 935 | `previsto_em` | `2026-09-30T19:56:46.635332+00:00` | `NULL` (`fm09_0412_0400.tsv:125`, `sonda_autopsia09b.stdout:439`) |

### (b) `atualizado_em` e `aprovado_*`

| colaborador_id | campo | antes | agora |
|---|---|---|---|
| 612 | `atualizado_em` | `2026-09-30T19:56:52.035399+00:00` | `2026-12-04T14:35:00.816147+00:00` (`fm09_0412_0400.tsv:153`, `sonda_autopsia09b.stdout:277`) |
| 935 | `atualizado_em` | `2026-09-28T03:44:52.971120+00:00` | `2026-12-04T14:30:39.398358+00:00` (`fm09_0412_0400.tsv:125`, `sonda_autopsia09b.stdout:439`) |

### (c) Demais campos

| colaborador_id | campo | antes | agora |
|---|---|---|---|
| 430 | `motivos_espelho` | `["espelho_furo"]` | `["espelho_cobrado"]` (`fm09_0412_0400.tsv:108`, `sonda_autopsia09b.stdout:187`) |
| 859 | `motivos_espelho` | `["espelho_cobrado", "espelho_furo"]` | `["espelho_discordante"]` (`fm09_0412_0400.tsv:2`, `sonda_autopsia09b.stdout:375`) |

## 2. Hash do ANTES

**Recomputação fiel e igualdade com `074370a06688` [nao verificado].** O COPY recebido é parcial. A sonda informa `48a90fc29725` para AGORA. O hash das 11:22 é a referência registrada no aval, e a igualdade entre o estado das 04:00 e o das 11:22 fica [nao verificado]. `fm09_0412_0400.tsv:298`, `sonda_autopsia09b.stdout:3`, `app/docs/RELATO.md:4`.

A função ordena as linhas por `colaborador_id` e alimenta o MD5 com `repr(sorted(f.items())).encode()` de cada linha. Retorna os 12 primeiros caracteres hexadecimais. Uma reprodução precisa preservar `Decimal` com a escala do valor, `float` nos dois campos de ponto flutuante, `datetime` com a mesma representação de fuso do ORM, `None` para `\N` e os valores JSON como listas e dicionários. A ordem interna das chaves do dicionário afeta o `repr`. `previsto_em` e `derivado_em` entram no hash. `criado_em`, `atualizado_em` e `aprovado_*` ficam fora. `app/ponto/management/commands/lavrar_dias_pagos.py:68–78`, `app/ponto/models.py:415–431,454–482`.

## 3. Veredito no recorte

**FURO**

O LOG registra `regenerar_celulas_vinculo` em `EscalaColaborador`. A trilha exigida para a retificação do mensal é `regen_em_exportada` em `FechamentoMensal`, com competência e valores dos dois lados. Essa ação está ausente do trecho fornecido. Em 430 e 859, `atualizado_em` tem o mesmo valor nas duas fotos. Hora e autoria da troca dos motivos [nao verificado]. `app/ponto/portas/celula.py:369–380`, `app/ponto/portas/regen_exportada.py:204–217`, `sonda_autopsia09b.stdout:468–588`, `fm09_0412_0400.tsv:2,108`, `sonda_autopsia09b.stdout:187,375`.

Para **935** e **612**, os novos `atualizado_em` correspondem a **11:30:39.398358** e **11:35:00.816147** no fuso do LOG, dentro dos respectivos eventos de vínculo. A sequência é compatível com o `post_save` de `EscalaColaborador`, que zera `previsto_em` e avança `atualizado_em` em qualquer competência do colaborador com o previsto preenchido. Os registros de vínculo trazem autor `None`. Autoria pessoal [nao verificado]. `sonda_autopsia09b.stdout:277,439,516–542,569–588`, `app/escala/signals.py:137–146`, `app/ponto/services/fechamento.py:1835–1841`.

## 05/12 22:42 · sessao d66c62042af0 · - · - · origem=Ronald (tmux)

No trecho a partir do fechamento `4487`, o anexo tem 68 pares completos, 35 linhas fora do recorte e um par parcial. Os 68 pares completos não apresentam diferenças nas classes (a), (b) ou (c). O par parcial é o `col511`, fechamento `4572`, na 104ª linha do trecho. Os 30 campos até `dias_previstos` conferem. A linha termina no início de `previsto_em`, deixando os oito campos finais [nao verificado].

O código de `invalidar_previsto` explica como uma troca de escala pode alterar `previsto_em` e `atualizado_em` de setembro sem recalcular valores. A função é chamada pelo `post_save` do vínculo e filtra todos os fechamentos do colaborador cujo `previsto_em` está preenchido. [Signal](/home/ronald/codex_ws/0c12edce24ed179dd23d7cf5e65f1fc0a5a9bf67/app/escala/signals.py:137), [escrita](/home/ronald/codex_ws/0c12edce24ed179dd23d7cf5e65f1fc0a5a9bf67/app/ponto/services/fechamento.py:1835).

## 05/12 22:42 · sessao d15974f28499 · - · - · origem=Ronald (tmux)

No recorte de `fm09_0412_0400.tsv:2–104`, há 91 pares e 12 linhas de outros colaboradores excluídas. Encontrei uma diferença de classe (c), sem diferenças de classe (a) ou (b) nesse trecho.

| colaborador_id | campo | antes | agora |
|---|---|---|---|
| 859 | `motivos_espelho` | `["espelho_cobrado", "espelho_furo"]` | `["espelho_discordante"]` |

Fonte do par: `fm09_0412_0400.tsv:2` e sonda, `ROW 4820`. Autoria da alteração de `motivos_espelho` [nao verificado]. A trilha formal usa `regen_em_exportada`, modelo `FechamentoMensal` e ID do colaborador. `app/ponto/portas/regen_exportada.py:204`.

## 05/12 22:37 · sessao 52998c9b9988 · RAZAO-DA-SOBRA · sonda · origem=Code

RESUMO: bloqueia 2 | proximo: recuperar a foto de 11:22 por campo e a trilha de 11:30–11:35 | onde: app/docs/RELATO.md:254  
leis lidas: L-092 `app/docs/LEIS.md:125`, L-113 e recorte da GUARDA `app/docs/LEIS.md:155-156`, DINHEIRO 2 `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`

**Veredito — CARIMBO | REGEN | FURO: [nao verificado].** A troca de hash está registrada. Faltam os valores anteriores de 612 e 935 e a trilha que identifica a escrita. `app/docs/RELATO.md:254` `app/ponto/portas/regen_exportada.py:193-218`

### 1. O que mudou

Na empresa 2, competência 09/2026, o hash passou de `074370a06688` às 11:22 para `48a90fc29725` às 20:43 de 04/12. A cópia referencia `prova09_c22_antes`, e as reversões documentadas naquele trecho cobrem 10, 11 e 12. As pastas `logs/RAMO2-HERANCA-VAO/` e `logs/RAZAO-DA-SOBRA/` estão ausentes na cópia examinada. O snapshot de 09 por colaborador, anterior a 11:30, fica **[nao verificado]**. O relato de `+0,17 h` para 935 pertence ao `apply11`, da competência 11. `app/docs/RELATO.md:254` `app/docs/RELATO.md:20036` `app/docs/RELATO.md:20070-20072` `app/docs/RELATO.md:1235-1246`

O hash é da empresa inteira. Inclui `colaborador_id`, `status`, horas, minutos, DSR, `previsto_em`, `derivado_em` e os JSONs do espelho. `atualizado_em` fica fora. Os toques de 935 às 11:30:39 e de 612 às 11:35:00 aparecem na sonda fornecida. Sozinhos, eles não explicam a troca de hash nem identificam o campo que mudou. `app/ponto/management/commands/lavrar_dias_pagos.py:54-78` `app/ponto/models.py:401-482`

### 2. Quem podia escrever e quem escreveu

| Caminho na cópia | O que grava |
|---|---|
| `recalcular_fechamento_mes` | É o escritor declarado dos valores mensais. Grava horas, minutos, dias, DSR, motivos e causa do espelho. Usa `save()` para aberto e `update()` para os demais, com `derivado_em=now()` nos dois. O recálculo por evento chama esse mesmo serviço. `app/core/portas.py:503` `app/ponto/services/fechamento.py:1298-1351` `app/ponto/services/fechamento.py:2051-2068` |
| `invalidar_previsto` e `invalidar_fechamento` | São dois caminhos compatíveis com o estado da sonda. Cada um exige seu carimbo anterior preenchido, zera esse carimbo e atualiza `atualizado_em`, sem consultar a GUARDA. O primeiro vem do `post_save` de vínculo de escala e alcança todas as competências do colaborador. O segundo recorta as competências do fato. A execução para 612 ou 935 é **[nao verificado]**. `app/escala/signals.py:137-146` `app/ponto/services/fechamento.py:1835-1841` `app/ponto/services/fechamento.py:1874-1887` |
| Aprovar, reabrir e restaurar | As rotinas de aprovação e reabertura escrevem `status` e dados de aprovação, com `observacao` opcional na aprovação em lote. A aprovação individual faz `save()` inteiro. `restaurar_fechamento` aceita campos do snapshot, mas recusa 09/2026 pela presença na GUARDA. `app/ponto/services/fechamento.py:1505-1537` `app/ponto/services/fechamento.py:1557-1582` |
| Escritas diretas fora do serviço | Os dois restores legados em `bin/` fazem `save(update_fields=...)` direto. Ambos usam snapshots destinados a 10/2026. Qualquer execução deles no incidente é **[nao verificado]**. `bin/restore_o263_comp10.py:23-53` `bin/restore_relavratura_10_2026.py:31-35` `bin/restore_relavratura_10_2026.py:66-84` |

**REGEN.** O chamador encontrado na aplicação é o passivo validado. A porta exige um colaborador, ator staff e motivo. Ela registra `regen_em_exportada` com hash e campos antes/depois, e registra também no log da aplicação. Seu hash é por colaborador e exclui `previsto_em` e `derivado_em`. Nesta cópia, a porta delega ao recálculo comum apenas com `motivo_exportada`, que não libera a GUARDA. Com TXT vigente da empresa 2 no instante do ato, o recálculo da 09 é barrado mesmo por esse caminho. A vigência naquele instante e uma execução da porta para os dois IDs são **[nao verificado]**. `app/chamados/services/passivo_validado.py:479-506` `app/ponto/portas/regen_exportada.py:35-38` `app/ponto/portas/regen_exportada.py:109-122` `app/ponto/portas/regen_exportada.py:174-218` `app/ponto/services/fechamento.py:1031-1039` `app/ponto/services/fechamento.py:1470-1486` `app/folha/export.py:661-679`

**11:30 e 11:35.** A sonda informa 224 linhas de `LogAuditoria` entre 11h e 12h e exibe 40 pares de ação/modelo. Nesses 40 não aparece `FechamentoMensal`, `regen_em_exportada` nem `recalculo_barrado_guarda`. A gravação da auditoria pode falhar sem derrubar o ato. O cron declarado tem rotinas recorrentes nesses minutos, mas `recalcular_fechamento` é explicitamente avulso. O `pre_fechamento` das 05:25 grava pauta, e o elo `recusar_ponta_pequena` roda como vigia. A execução efetiva dos crons, o escritor e a passagem por REGEN ou por outro caminho ficam **[nao verificado]**. Para fechar a autoria, faltam as linhas de auditoria filtradas por competência e colaborador, com antes/depois, e os logs de execução do horário. `app/core/auditoria.py:17-27` `app/core/observ.py:94-102` `app/config/crons.py:362-406` `app/config/crons.py:1174-1181` `app/config/crons.py:1612-1617` `app/folha/management/commands/pre_fechamento.py:7-14` `app/docs/CRONS.md:7-11` `app/docs/CRONS.md:19-49`

### Anexo — saída raspada da sonda fornecida

`sonda_autopsia09.py [ef8f252f47468d26]`, leitura, cpuset 4–7. A saída fornecida mostra 463 fechamentos. Na faixa de 11h a 12h, `atualizado_em` selecionou 2 (`612`, `935`), `previsto_em` selecionou 0 e `derivado_em` selecionou 0. Execução independente **[nao verificado]**. A tabela transcreve o estado posterior e usa `?` para **[nao verificado]** no anterior. Os nomes dos campos seguem `app/ponto/models.py:401-482`.

| Campo | 612 antes | 612 depois | 935 antes | 935 depois |
|---|---:|---:|---:|---:|
| `status` | ? | `aberto` | ? | `aprovado` |
| `horas_trabalhadas` | ? | 105.00 | ? | 87.17 |
| `horas_noturnas` | ? | 86.83 | ? | 62.94 |
| `horas_extras` | ? | 0.00 | ? | 0.00 |
| `horas_extras_50` | ? | 0.00 | ? | 0.00 |
| `horas_extras_50_noturna` | ? | 0.00 | ? | 0.00 |
| `horas_extras_100` | ? | 0.00 | ? | 0.00 |
| `horas_extras_100_feriado` | ? | 0.00 | ? | 0.00 |
| `horas_extras_100_noturna` | ? | 0.00 | ? | 0.00 |
| `horas_folga_trabalhada` | ? | 0.00 | ? | 0.00 |
| `horas_atraso` | ? | 0.93 | ? | 0.00 |
| `horas_saida_antecipada` | ? | 0.00 | ? | 0.00 |
| `horas_falta` | ? | 0.00 | ? | 0.00 |
| `horas_intra_indenizada` | ? | 1.43 | ? | 0.00 |
| `turnos_abertos` | ? | 1 | ? | 0 |
| `minutos_previstos` | ? | 10560 | ? | 5040 |
| `dias_incertos` | ? | 0 | ? | 0 |
| `minutos_abonados` | ? | 1980 | ? | 0 |
| `minutos_realizados` | ? | 6763 | ? | 4623 |
| `dias_previstos` | ? | 18 | ? | 7 |
| `motivos_espelho` | ? | `['espelho_furo']` | ? | `[]` |
| `causa_espelho` | ? | `falta_real`, `dias_furo=4`, `dias_previstos=13`, evidência `4 de 13 dia(s) previsto(s) sem batida` | ? | `sem_furo`, `dias_furo=0`, `dias_previstos=7`, evidência `nenhuma celula missing` |
| `previsto_em` | ? | `None` | ? | `None` |
| `derivado_em` | ? | `None` | ? | `None` |
| `semanas_dsr_ok` | ? | 3 | ? | 2 |
| `semanas_dsr_perdido` | ? | 2 | ? | 0 |
| `horas_reflexo_dsr` | ? | 0.0 | ? | 0.0 |
| `saldo_banco_horas` | ? | 0.0 | ? | 0.0 |
| `inconsistencias` | ? | 2 | ? | 2 |
| `observacao` | ? | vazia | ? | vazia |
| `aprovado_em` | ? | `None` | ? | `2026-09-28T16:54:17.667406-03:00` |
| `criado_em` | ? | `2026-09-20T18:11:59.588671-03:00` | ? | `2026-09-20T18:11:56.351742-03:00` |
| `atualizado_em` | ? | `2026-12-04T11:35:00.816147-03:00` | ? | `2026-12-04T11:30:39.398358-03:00` |

**Auditoria exibida na sonda, agrupada por ação/modelo.** Recorte de 40 dos 224 registros informados. A íntegra da janela e o vínculo dos eventos com 612 ou 935 ficam **[nao verificado]**. O modelo de auditoria guarda ação, objeto, antes/depois e horário. `app/core/models.py:285-307`

| Ação | Modelo | Ocorrências exibidas |
|---|---|---:|
| `anexar_foto_batida` | `Batida` | 10 |
| `veredito_celula` | `CelulaDia` | 8 |
| `pergunta_emitida` | `PerguntaDisputa` | 7 |
| `nascimento_chamado` | `ChamadoColaborador` | 5 |
| `estado_chamado` | `ChamadoColaborador` | 4 |
| `urgencia_escalada` | `ChamadoColaborador` | 3 |
| `carimbo_desfeito_por_lastro` | `PerguntaDisputa` | 2 |
| `recusar_ponta_pequena` | `DecisaoHE` | 1 |

## 05/12 22:26 · sessao 5faac8938f16 · RAZAO-DA-SOBRA · sonda · origem=Code

RESUMO: vermelho | proximo: conferir em producao a contagem das 463 linhas por faixa de horario | onde: bin/sonda_leitura.sh:71  
leis lidas: DINHEIRO 1(b) e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:21 e :30), L-113 (app/docs/LEIS.md:155), LEI-AKITA 8 (CLAUDE.md:29)

O wrapper local retornou `sonda_leitura: sonda_prova09.py nao existe` e saiu com código 1. Entrego o conteúdo de `r.md` aqui, conforme a regra de somente leitura. `bin/sonda_leitura.sh:71`

Transcrição integral da saída raspada fornecida. A execução em produção está [nao verificado] nesta cópia.

```text
sonda_leitura: sonda_prova09.py [3d1b0ca20da02d9e] no cpuset 4-7, lendo saas_hasner como leitor (LEITURA)

hash 9 1 eb1f07c6f69e
hash 9 2 48a90fc29725
hash 9 3 bf7a22509bc7
hash 9 4 e396fbee4b26
hash 9 20 d41d8cd98f00
hash 9 21 d41d8cd98f00
hash 9 29 d41d8cd98f00
hash 10 1 42a2bbb60a66
hash 10 2 690ea07aae02
hash 10 3 9b4d5a8621f4
hash 10 4 6f6d5bf0b8de
hash 10 20 d41d8cd98f00
hash 10 21 d41d8cd98f00
hash 10 29 d41d8cd98f00
emp2_comp09 linhas 463
emp2_comp09 col 612 criado 20/09 18:11 atualizado 04/12 11:35
emp2_comp09 col 935 criado 20/09 18:11 atualizado 04/12 11:30
emp2_comp09 col 287 criado 20/09 18:11 atualizado 03/12 05:59
emp2_comp09 col 415 criado 20/09 18:12 atualizado 01/12 16:36
emp2_comp09 col 947 criado 20/09 18:12 atualizado 01/12 12:50
emp2_comp09 col 670 criado 20/09 18:12 atualizado 01/12 12:48
emp2_comp09 col 567 criado 20/09 18:11 atualizado 01/12 12:45
emp2_comp09 col 860 criado 20/09 18:12 atualizado 01/12 05:53
emp2_comp09 col 566 criado 20/09 18:12 atualizado 30/11 11:05
emp2_comp09 col 97 criado 20/09 18:14 atualizado 30/11 07:19
emp2_comp09 col 824 criado 20/09 18:12 atualizado 27/11 16:59
emp2_comp09 col 348 criado 20/09 18:12 atualizado 24/11 09:33
emp2_comp09 col 639 criado 20/09 18:14 atualizado 19/11 12:32
emp2_comp09 col 572 criado 20/09 18:12 atualizado 18/11 14:29
emp2_comp09 col 788 criado 20/09 18:12 atualizado 17/11 21:25
```

Comparação dos valores fornecidos. O RELATO registra a `prova09_depois` às 20:43 e a referência à foto das 11:22. Os hashes históricos em produção estão [nao verificado] nesta cópia. `app/docs/RELATO.md:21041`

```text
PROVA09: emp2=48a90fc29725 igual_antes_1122=nao igual_depois_2043=sim
```

Das 15 linhas detalhadas no recorte, **2** têm `atualizado` em 04/12 entre 11:22 e 20:43 (`col 935` às 11:30 e `col 612` às 11:35) e **0** depois das 20:43. A contagem entre todas as 463 linhas está [nao verificado].

O cálculo do hash exclui `atualizado_em`. Quais campos ou linhas explicam a divergência em relação à foto das 11:22 fica [nao verificado]. `app/ponto/management/commands/lavrar_dias_pagos.py:68`

## 05/12 22:07 · sessao cf21e8d5989f · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Entreguei a cura da c26 e registrei a verificação em [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:1).

1. **Vigia O168.** Mantive `agora=` porque `reconciliaria` já declara esse parâmetro e o lastro também o passa. Ajustei só a expectativa da chamada para o mesmo instante congelado. Em memória, o vigia contou uma recusa sem gravar trilha. [Contrato](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/models.py:686) · [Lastro](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/services/lastro.py:338) · [Teste](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/test_laco_hx_x_bug31.py:155) [nao verificado]
2. **Vitalidade e carimbo.** O reconciliador consulta `pergunta_viva` e delega a baixa a `DisputaSupervisao.remover_motivo`, com escopo de uma pergunta. A porta preserva carimbo, validação e resposta vigentes. Os selos de vitalidade e de chamadores falharam com a fonte da c25 e passaram com a fonte final. [Fecho CSF](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/reconciliador.py:607) · [Porta](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/models.py:2428) · [Selo de vitalidade](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/test_contract_leitores_vitalidade.py:359) · [Selo de chamadores](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/test_o261e_f2_porta_carimbo.py:657)

**RED-CERTO.** O novo teste falhou na c25 e no mutante que chama `remover_motivo` mas ignora sua recusa. Nos dois casos, o fecho devolveu `True` indevidamente. Com a cura, a recusa marca rollback e impede a transição. [RED](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:1199) [nao verificado]

Passaram **111 testes sem banco**, incluindo col246/célula 136215. A bateria de mutantes revelou **11 achados já presentes na c25**: nove âncoras textuais inválidas e dois mutantes sobreviventes. O recorte completo, os casos ORM de col246 e do vigia, e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [Col246](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_e4b_c5_sem_banco.py:236) · [Resultados](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:14) [nao verificado]

## 05/12 22:04 · sessao 0931f80ae994 · INVENTARIO-GERADOR · construtor · origem=Code

Implementei os itens 1, 3 e 4 da c15. CMP-16 agora cita o aval `FIM-DE-SEMANA-JA-OS-6-DO-RETRATO-2811-0100`. O selo confere cada `L-NNN` em `LEIS.md` e recusa leis que citem `RELATO.md:<linha>`. As 65 etiquetas passaram pelo validador. [Etiqueta CMP-16](/home/ronald/wt-codex-inventario-gerador-211854/app/folha/tests/test_inventario_competencia.py:475) · [Aval](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/PROMPTS.md:3195) · [Selo](/home/ronald/wt-codex-inventario-gerador-211854/app/folha/tests/_inventario_bateria.py:35) · [Conferência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15_evidencia.txt:241)

`bash app/red_c15.sh` reproduziu os quatro REDs da c14 sobre `3564c24e1` e os dois da c15 após aplicar o pré-requisito da c14 à mesma cópia temporária. Com a cura, passaram 115 testes locais e o censo. [Roteiro](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15.sh:42) · [Log](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15_evidencia.txt:1) · [Verificação local](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15_evidencia.txt:223)

Os seis mutantes fizeram falhar os testes correspondentes. [nao verificado]

- Suprimir a recusa de `frase` ou `lei`, em mutantes separados, e projetar o campo ausente como vazio. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15_evidencia.txt:111)
- Pular a comparação de `espinha_v0.md` ou `lista.md` com a projeção do JSON, em mutantes separados. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15_evidencia.txt:149)
- Suprimir a recusa de `L-NNN` fora do cadastro ou a recusa de linha do RELATO, em mutantes separados. [Evidência](/home/ronald/wt-codex-inventario-gerador-211854/app/red_c15_evidencia.txt:183)

A conferência futura de cortes buscaria o ID citado no registro de avais ou cortes e recusaria IDs ausentes. O desenho de AUS-08, ESC-09, ESC-09-HE50 e CMP-15 fica para decisão do Ronald. [r.md](/home/ronald/wt-codex-inventario-gerador-211854/app/r.md:6)

Suíte inteira e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 05/12 21:56 · sessao 4f93cec1b3bc · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A cura c1 está na cópia, sem commit. `turnos_em_turno_stored` carrega em lote o vínculo da `data_turno` e delega a expiração de cada candidata gravada a `expiracao_da_aberta`. Retirei a exceção `ativa=True` desse leitor. A mudança chega ao campo JSON `em_turno`. O dashboard inicial, a lista de turnos abertos e os alertas seguem caminhos próprios. `app/ponto/selecao_periodo.py:256` · `app/ponto/turnos.py:1987` · `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:244` · `app/r.md:29`

**RED-CERTO em memória.** No HEAD, sete asserções de valor falharam pelas divergências da matriz, e a guarda apontou a soma do fim gravado com a margem. As bordas diurna e noturna passaram. Com a cura, passaram 21 testes em memória. Repor os dois tetos inline fez os REDs e a guarda falharem novamente. Repor a conta equivalente com `janela_turno_de` e `timedelta` sob apelidos fez a guarda falhar e preservou os resultados de valor. `app/r.md:10` · `app/r.md:23`

**Recorte Django pendente.** O Python da cópia parou ao importar `django.core`. A certificação fica com o Code e o opus. `app/manage.py:11` · `app/r.md:36`

```sh
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto core escala chamados --settings=config.settings.ci
```

[Relatório c1](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:1) · [Mensagem de commit](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/msg_c1.txt:1) [nao verificado]

## 05/12 21:46 · sessao 62fc914b3c30 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: verde 0 | proximo: abrir construtor no leitor gravado e nos testes | onde: app/docs/BACKLOG.md:1220
leis lidas: LEI-AKITA 1/2/4 (CLAUDE.md:11), LEI-SO-QUANDO-NOVA (CLAUDE.md:180), L-011/L-020/L-073/L-085/L-087/L-092/L-110/L-111/L-123 (app/docs/LEIS.md:69,71,100,117,119,125,136,137,144), ORFAS #6 (app/ponto/turnos.py:1987), cortes de dia, par, vínculo e QUATRO-PRAZOS (app/docs/CORTES.md:62,63,434,435,436), RAIAS 1 (.claude/skills/raias-e-pouso/SKILL.md:36).

**1. Citações do anexo, antiga → atual**

- `app/ponto/turnos.py:66→73, :230→237, :731→714, :768→751, :1086→1071, :1177→1162` — mesmo sentido nas referências de teto e turno longo. `:1434→1440` — envelope de 26 h passou à constante em `app/ponto/turnos.py:390`, com o mesmo valor.
- `app/ponto/turnos.py:1868→1874` — mudou o sentido da carga. O leitor delega ao histórico apurável e recorta os turnos julgados por `data_turno`. O `pad` agora integra a carga e a apresentação em `app/ponto/turnos.py:3019,3026,3056,3080`.
- `app/ponto/turnos.py:2013→1971, :2019→1977, :2023→1981, :2024→1982, :2029→1987, :2032→1990, :2037→1995, :2040→1998, :2043→2001, :2071→2029, :2132→2090, :2135→2093` — mesmo sentido para expiração e motivações do dia.
- `app/ponto/turnos.py:2252→2219, :2315→2282` — mesma janela de três dias e mesma delegação ao juiz, com mudanças no pareador que pode produzir os candidatos (`app/ponto/turnos.py:1292,1315,1810`). `:2941→2908` — ganhou `*, batidas=None` para filtrar lote em memória. A consulta mantém pendentes de DP, exclui retratadas e usa limites inclusivos (`app/ponto/turnos.py:2911,2930,2935`).
- `app/ponto/nucleo.py:47→47–51` — passou a aceitar os turnos já julgados pelo signal e a recortá-los por dia. `:55→59` — mesma gravação do fim previsto, calculado pela escala da `data_turno` (`app/ponto/nucleo.py:31,37,40`, `app/ponto/signals.py:27,30`).
- Mesmas linhas e sentido em `app/ponto/selecao_periodo.py:144,145,164,173,209,251,256,269,270,278,281,284,287,288,290` e `app/core/views.py:206,827,831,1167,1184,1212`. O JSON `em_turno` segue no leitor gravado. O JavaScript `app/templates/core/dashboard2.html:171→179` segue usando `feed_html` (`app/templates/core/dashboard2.html:181`).
- Mesmas linhas e sentido nos alertas e na ausência: `app/config/crons.py:362`, `app/ponto/management/commands/processar_alertas_turno.py:100,109,118`, `app/ponto/management/commands/processar_alertas_avancados.py:71,72`, `app/ponto/management/commands/detectar_ausencias.py:313`.
- Outras referências de código deslocadas, com o mesmo sentido no trecho citado: `app/ponto/motor_calculo_v2.py:2291→2344, :2387→2440, :3243→3331`, `app/ponto/calculador/alimentacao.py:290→307`, `app/core/juizes.py:1471→1474`, `app/escala/alimentacao.py:273→281, :289→297`.
- Na trilha documental, `app/docs/BACKLOG.md:1216→1220`, `app/docs/CORTES.md:433→434, :434→435` e `CLAUDE.md:122→123, :157→154, :183→180–183`. A espera antiga foi de `app/docs/RELATO.md:451→1385` e foi cumprida pelo merge `0747ffc92` (`app/docs/RELATO.md:66`). ORFAS-FOLHA-E-ALARME também consta como pousada (`app/docs/RELATO.md:1232,19663`).

**2. Cópia e autoridade**

- A cópia existe. Entre registros gravados abertos com entrada, o leitor mantém o mais recente que passa pelos dois limites: entrada real + jornada + margem e, quando presente, fim gravado + margem. A jornada vem da escala ativa, com reserva de 24 h (`app/ponto/selecao_periodo.py:256,269–292`).
- `expiracao_da_aberta(turno, tipo_escala=None, margem_horas=4)` manteve assinatura, prazo e fonte desde o anexo, inclusive após o merge da DIA. Lê o template vivo em `janela_turno_de(tipo_escala, turno.data_turno)`, sem `ec`. Devolve `None` sem escala ou fim. A borda é inclusiva. O fim congelado via `ec` entra no juízo de encerramento do dia (`app/ponto/turnos.py:1981–2001,2029–2035,2088–2096`, `app/ponto/selecao_periodo.py:151`).

**3. Matriz (e), gravado → autoridade para a mesma candidata**

- A matriz temporal se confirmou em memória com as funções da cópia e dublês de ORM. Às 20:00 e 21:00, conta → conta. Às 21:00:01, fora → fora. No noturno 19–07, às 11:00 D+1 conta → conta e às 11:00:01 sai em ambos (`app/ponto/selecao_periodo.py:164–169,288–290`, `app/ponto/turnos.py:1982,1998–2001`, `app/chamados/tests/test_orfas_pelo_evento.py:412`).
- Vence só pela entrada às 20:30, fora → conta até 21:00. Vence só pelo fim gravado às 20:30, fora → conta. Vence só pelo juiz às 21:30, com fim gravado às 18:00 ou nulo, conta → fora (`app/ponto/selecao_periodo.py:287–291`, `app/ponto/turnos.py:1982,1998–2001`).
- Sem escala ou fim, no exemplo de 29 h, fora → viva enquanto candidata, com `expira=None`. Sem célula, com vínculo vigente e fim, vale o prazo normal (`app/ponto/selecao_periodo.py:269,287–291`, `app/ponto/turnos.py:1982,1995–2000`, `app/escala/alimentacao.py:297`).
- O RED estrutural segue devido. O selo de propriedade morde a troca de margem. Os regex atuais cobrem última batida e `hi`/`hf`. O BACKLOG pede guarda AST para a cópia inline, inclusive se ela produzir o mesmo valor (`app/chamados/tests/test_orfas_pelo_evento.py:428`, `app/core/juizes.py:1474–1480`, `app/docs/BACKLOG.md:1220`). Impacto em produção [nao verificado].

**4. Interseção com obras em voo**

- Pelo `git worktree list`, diff desde a base comum e status dos quatro caminhos, a interseção viva é `app/ponto/turnos.py`: RAZÃO-DA-SOBRA `…-183024` na carga histórica e UI-RESCISÃO `…-210800` no turno ao vivo e na carga. [RAZÃO](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/turnos.py:3010) · [UI-RESCISÃO](/home/ronald/wt-codex-ui-rescisao-210800/app/ponto/turnos.py:2282) · `app/docs/RELATO.md:223,225`.
- Zero interseção nos outros três caminhos: `app/ponto/selecao_periodo.py:256`, `app/ponto/tests/test_colabs_em_turno_stored.py:46`, `app/ponto/tests/test_contract_juiz_turno.py:37`. E4B, O66, INVENTÁRIO, CRON, CUSTO tf2 e a recomposição da SMOKE deram zero nos quatro (`app/docs/RELATO.md:64,139,219,221,222,226,237`). DIA e E4C do anexo já pousaram (`app/docs/RELATO.md:66,1571`).
- A abertura em paralelo cabe no leitor e nos selos. Escrita em `turnos.py` depende da raia pelo critério de arquivo em comum (`app/docs/BACKLOG.md:1220`, `.claude/skills/raias-e-pouso/SKILL.md:36`).

**5. Perguntas de lei — 0**

- A LEI-AKITA manda o leitor consultar a autoridade. ORFAS #6 responde prazo, borda e ausência de fim. O corte do vínculo responde quem vale na `data_turno`. Alimentar o juiz a partir das candidatas gravadas e escrever a guarda são decisões técnicas (`CLAUDE.md:11–21`, `app/ponto/turnos.py:1981–2001`, `app/docs/CORTES.md:434`, `.claude/skills/paradas-e-avais/SKILL.md:35`).
- L-020 não responde porque rege o DNA da célula. L-073 não responde porque prescreve instante ou fato encerrado, sem fixar a margem. L-085/L-087 e o corte do cálculo por par não respondem porque regem dia, papel e geometria da batida. O corte de dia encerrado rege o veredito composto (`app/docs/LEIS.md:71,100,117,119`, `app/docs/CORTES.md:62,63`, `app/ponto/turnos.py:2088–2096`).
- QUATRO-PRAZOS não responde porque rege idade desde a entrada e lembretes. L-092 não responde porque rege competência exportada. L-110 dá o gabarito pela regra. L-011/L-111/L-123 regem registro, retirada de duplicação e padrão. Padrão da cura: fonte única, com zero juízes novos (`app/docs/CORTES.md:435,436`, `app/docs/LEIS.md:69,125,136,137,144`, `app/docs/GLOSSARIO.md:11`, `app/docs/BACKLOG.md:1220`).

## 05/12 21:45 · sessao 183f456bc080 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

A cura da classe A ficou no cartório. Após a demissão, sem batida apurável posterior e com a competência elegível pela K9, o dia sem protestos lavra `concorde` pela porta existente. [cartorio.py:1358](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1358) · [cartorio.py:1940](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/services/cartorio.py:1940)

Na sonda em memória, o HEAD lavrou `furo` e o O66 contou **1**. Com a cura, lavrou `concorde` e o O66 contou **0**. Os três controles conservaram o resultado do HEAD. O mutante que troca `data > demissao_sem_batidas` por `False` restaurou `furo` e O66 **1**, além de `cobrado` no caso com fio vivo. [r.md:11](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:11) · [r.md:23](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:23)

O teste de integração e o recorte `chamados ponto escala colaboradores` pararam no import de `django.core`. O RED-CERTO ORM e o placar de produção seguem [nao verificado]. O relatório traz os comandos para o Code, as quatro chamadas de produção a `classificar_dia` e os leitores da lavra. [r.md:29](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:29) · [r.md:44](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:44) [nao verificado]

Diff e [msg_c74.txt](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/msg_c74.txt:1) ficaram na cópia, com o índice vazio e o HEAD em `2779507b4`. [nao verificado]

## 05/12 21:41 · sessao 558b6c2008d6 · RAZAO-DA-SOBRA · construtor · origem=Code

**c37 verde no caso dirigido.** Fixei `turno_aberto_de` em `None` no teste existente. O código mostrou a direção inversa à frase do brief. Com a sobra vinculada, o calendário recebe `em_aberto=False`. Com o mapa vazio, recebe `True`. [Teste](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:543) · [Regra do veto](/home/ronald/wt-codex-razao-da-sobra-183024/app/ponto/juiz_dia_aberto.py:19) [nao verificado]

**RED local, rc 1.** Troquei em memória `sobras_por_data=sobras_por_data` por `sobras_por_data={}` na chamada ao resumo do espelho. O teste falhou com `(0, 0, 0, True) != (0, 0, 0, False)` e a mensagem “escritor, tela, PDF e calendário devem vetar a mesma entrada”. Retirei o mutante e rodei o caso novamente com sucesso. O arquivo de produção ficou intacto. [Ponto da mutação](/home/ronald/wt-codex-razao-da-sobra-183024/app/colaboradores/services/calendario.py:699) · [Evidência local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:6) [nao verificado]

O módulo executou 33 testes, com 31 aprovados e dois erros de importação de `django.template` também reproduzidos na base. Suite inteira e certificações do Code e do opus [nao verificado]. [Resultado local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:7) [nao verificado]

Entreguei [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:1) e [msg_c37.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c37.txt:1) fora do índice, sem commit. [nao verificado]

## 05/12 21:36 · sessao a9c16c7c8c60 · RAZAO-DA-SOBRA · construtor · origem=Code

Reapliquei a c36 nos dois conflitos. O censo ficou em **89 e 72 asserções**, com a asserção do OS6 incluída. O calendário voltou a publicar a razão da sobra por PK e a ler os dias em aberto e os recortes de HE pelo espelho. A validação do OS6 usa o mesmo `agora` do calendário. [Censo](/home/ronald/wt-codex-razao-da-sobra-183024/app/chamados/tests/test_e4c_f5_duble_conforme.py:18) · [Calendário](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:9)

Nas provas locais, falharam por asserção os mutantes que restauram as contagens 87 e 66, retiram a véspera da carga, descartam os recortes de HE, trocam o PK pelo minuto, passam sobras vazias ao espelho ou fixam `validada_em=None`. O teste existente do veto deixou sobreviver o mutante das sobras vazias. A prova dirigida detectou a regressão ao retirar do dublê a jornada em curso. [RED e mutantes](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:15) [nao verificado]

O recorte OS6 terminou com 84 testes e 4 pulados. O recorte ampliado teve 3 erros de importação por falta de Django. Suite inteira e certificação final [nao verificado]. [Resultado local](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:22) [nao verificado]

O índice está vazio. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:1) · [msg_c36.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c36.txt:1)

## 05/12 21:32 · sessao 2994b9a4e0c7 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 1 | proximo: selar a célula 147016 como RED do cartório com o O66 como testemunha | onde: app/ponto/services/cartorio.py:1506  
leis lidas: LEI-AKITA 1 e 2 (`CLAUDE.md:11–16`), O66-CURA-0512-1945 (`app/docs/PROMPTS.md:3550`), GRADE-E-O66-LEI-0512-2045 item 2 (`app/docs/PROMPTS.md:3551`), LEI-DESLIGADO-NAO-TRAVA e DESLIGAR-LIQUIDA-TUDO (`app/docs/PROMPTS.md:2219`, `app/docs/PROMPTS.md:2222`).

### 1. Quem lavra e onde nasce o `furo`

**O cartório lavra, via `cartorio`.** O comando `processar_cartorio --apply` é uma entrada configurada. O julgamento por evento converge em `julgar_colab` pela entrada `julgar_celula`. O gatilho, o instante e o código de protesto da lavra efetiva da 147016 são **[nao verificado]** no recorte fornecido. `app/config/crons.py:616` · `app/ponto/management/commands/processar_cartorio.py:36–51` · `app/ponto/management/commands/processar_cartorio.py:59–65` · `app/ponto/signals.py:97–105` · `app/ponto/services/cartorio.py:2116–2119` · `app/ponto/services/cartorio.py:1912` · `c72_r.md:1`

1. `julgar_colab` chama `_julgar_colab_corpo`, que monta a grade prevista e entrega o dia, as batidas casadas ou órfãs e os insumos de cadastro a `classificar_dia`. A grade pode aceitar uma geradora cuja vigência cobre a data. No classificador, `data_demissao` só restringe o insumo de cadastro do ramo em que a consulta já retornou **sem vínculo**. Quando a geradora ainda cobre o dia, o cartório pode julgá-lo com previsto de trabalho, embora o leitor devolva `fora_vinculo`. `app/ponto/services/cartorio.py:1017` · `app/ponto/services/cartorio.py:1172–1178` · `app/ponto/services/cartorio.py:1201–1210` · `app/ponto/services/cartorio.py:1454–1461` · `app/ponto/services/cartorio.py:1506–1517` · `app/escala/utils.py:1353–1362` · `app/escala/alimentacao.py:283–298` · `app/ponto/supra_juiz.py:194–214` · `app/escala/services/leitor_celula.py:385–393`
2. `classificar_dia` abre o ramo de furo quando o dia é de cobrança, tem previsto, está encerrado e está sem batida, cobertura integral ou fio vivo. Pode devolver `FURO_SEM_COBRANCA` ou `FURO_COM_COBRANCA_MORTA`, conforme o histórico de chamados. Para `cobrado`, o próprio cartório escolhe `_vd='cobrado'` quando saem zero protestos e sobra fio vivo de chamado que ainda protesta. As duas decisões ocorrem antes da consulta a `esta_desligado`, que hoje barra a **emissão**. `app/ponto/supra_juiz.py:317–329` · `app/ponto/supra_juiz.py:373–385` · `app/ponto/services/cartorio.py:1419–1424` · `app/ponto/services/cartorio.py:1497–1502` · `app/ponto/services/cartorio.py:1521–1546` · `app/ponto/services/cartorio.py:1803–1804`
3. `_julgar_colab_corpo` chama `CelulaDia.lavrar_veredito`, que delega à porta P13. A porta usa o veredito explícito ou deriva `furo` dos códigos pelo mapa do modelo. Ela atribui o valor e devolve os campos para `carimbar` persistir no mesmo save. `app/ponto/services/cartorio.py:1906–1917` · `app/escala/models.py:1832–1841` · `app/ponto/portas/celula.py:1024–1038` · `app/escala/models.py:1622–1643` · `app/ponto/portas/celula.py:1122–1123` · `app/ponto/portas/celula.py:1144–1152` · `app/ponto/services/cartorio.py:1934–1935` · `app/ponto/portas/celula.py:1253–1255` · `app/ponto/portas/celula.py:1011–1019`

### 2. Onde é a cura

A cura é **no julgamento que alimenta a lavra**, em `_julgar_colab_corpo` na chamada a `classificar_dia`, antes do ramo sem batida e da escolha de `cobrado`. O cartório deve aplicar a lei já decidida com `esta_desligado`, a data da demissão e o fato do dia, e lavrar pela P13. O O66 é a testemunha: seleciona `furo` e `cobrado` gravados na janela e, na linha 105, conta os que ficaram sem rota. Para as 22 células A, a tarefa já devolve `fora_vinculo` com `instancias=[]`. `CLAUDE.md:11–16` · `app/docs/PROMPTS.md:3550–3551` · `app/colaboradores/services/desligamento.py:25–39` · `app/ponto/services/cartorio.py:1506–1554` · `app/chamados/services/furo_sem_canal.py:41` · `app/chamados/services/furo_sem_canal.py:82–110` · `app/chamados/services/tarefa_do_dia.py:224–229` · `c72_r.md:35–37`

Para o RED começar com uma célula já lavrada, a entrada precisa efetivamente rejulgá-la. O cartório pula impressão igual por padrão. O aval restringe a cura às competências cujo gravado pode ser tocado. `app/ponto/services/cartorio.py:1433–1450` · `app/docs/PROMPTS.md:3550`

### 3. Quem mais lê

| Superfície | Leitura no código |
|---|---|
| Tela do espelho e calendário | Leem `status_dia` e `status_rotulo`, campos lavrados junto do veredito. `furo` e `cobrado` podem produzir `irregular`. A exibição concreta da 147016 é **[nao verificado]**. `app/ponto/views.py:203` · `app/ponto/services/espelho.py:168–175` · `app/colaboradores/services/calendario.py:755–761` · `app/ponto/status_dia.py:68` · `app/ponto/status_dia.py:147–160` · `app/ponto/status_dia.py:286–290` |
| PDF do espelho | Imprime `palavra_dia`, saída de `dia_decidido.do_dia`. A leitura da grade pela célula entrega `fora_vinculo` para A e só transporta `cel.veredito` no ramo dentro do vínculo. O conteúdo de um PDF da 147016 é **[nao verificado]**. `app/relatorios/pdf_espelho.py:322–326` · `app/relatorios/pdf_espelho.py:615–616` · `app/ponto/services/espelho.py:308–325` · `app/escala/services/leitor_celula.py:389–424` |
| TXT mensal e informativo da rescisão | O TXT usa `classificar_export`, cuja retenção lê `VEREDITOS_ACUSAM`. Para A, a rescisão sai antes desse crivo, a retenção por célula retorna vazia para desligados e o informativo do DP corta a janela na demissão. `app/folha/export.py:54–60` · `app/folha/export.py:819–833` · `app/folha/export.py:974–979` · `app/folha/export.py:1086–1091` · `app/folha/export.py:1328–1351` · `app/folha/export.py:1383–1392` · `app/folha/export.py:1426–1430` |
| Chamado e pergunta | `pergunta_viva` e `q_vivas` consomem `VEREDITOS_ACUSAM`, que inclui `furo` e `cobrado`. O reconciliador lê o veredito ao testar se a célula absolve o chamado. A resposta tardia também o lê antes de tentar reabrir. O vigia de fio lê células apontadas por chamados vivos. Quais desses caminhos alcançaram a 147016 é **[nao verificado]**. `app/escala/models.py:1780–1781` · `app/chamados/juizes.py:1617–1621` · `app/chamados/models.py:4045–4051` · `app/chamados/reconciliador.py:1161–1174` · `app/chamados/services/resposta_tardia.py:37–48` · `app/chamados/services/vigia_fio.py:319–325` · `app/chamados/services/vigia_fio.py:363–365` |

Outros leitores diretos de `furo` são o vigia de furos sem cobrança, o de furos vetados e a lista de afastados, cujos filtros excluem A. O rejulgamento da régua também seleciona `furo` no intervalo do vínculo. A seleção efetiva da 147016 por essa última porta é **[nao verificado]**. `app/ponto/services/furos_sem_cobranca.py:59–63` · `app/ponto/services/furos_vetados.py:64–66` · `app/escala/services/cadastro_realidade.py:669–685` · `app/escala/regua_defesa.py:680–696`

### 4. Arquivos do caminho no HEAD para cotejo com E4B

- `app/escala/models.py:1832`
- `app/chamados/juizes.py:501` · `app/chamados/juizes.py:1675`
- `app/ponto/management/commands/processar_cartorio.py:65`
- `app/ponto/management/commands/detectar_ausencias.py:571`

### 5. RED pela regra

**147016, col970, dia posterior à demissão, zero batidas depois da demissão.** Pela porta existente do cartório, o resultado esperado é **`concorde`**, o veredito já previsto para zero protestos e sem cobrança exigível. `fora_vinculo` é a razão do leitor. O RED exige que a célula saia de `alvo`: **O66 da 147016 = 0**, contra a contribuição atual de **1**. Aplicado à classe A inteira, o esperado é **22 → 0**. Os **75** pares B/C são o saldo aritmético do recorte se só A sair. O alvo global do aval é **O66 = 0** nas empresas 2, 3 e 4, competências 11 e 12. `c72_r.md:1` · `c72_r.md:10–16` · `c72_r.md:35–37` · `app/docs/PROMPTS.md:3550–3551` · `app/escala/models.py:1635–1642` · `app/escala/services/leitor_celula.py:389–393` · `app/chamados/services/furo_sem_canal.py:41` · `app/chamados/services/furo_sem_canal.py:82–110`

## 05/12 21:31 · sessao a3efbb1b789b · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte chamados core escala ponto na imagem de teste | onde: app/manage.py:11  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:239`), JUIZ-FECHADA (`bin/codex_pergunta.sh:293`), E4B-CONTRATO-UNICO-0512-1930 (`app/docs/PROMPTS.md:3549`), O168/FIO-DUP (`app/docs/JUIZES.md:118`), estampa como chave de memo (`app/docs/PROMPTS.md:3062`) e varredura como vigia (`.claude/skills/crons-e-tabuleiro/SKILL.md:14`).

A c25 está na cópia. A mensagem para a porta `--encadeia` contém `OBRA` e `LEI-AKITA`, com `padrao=Single Writer Principle`. [msg_c25.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/msg_c25.txt:8) · `bin/codex_pergunta.sh:618`.

| Grupo da triagem | Cura e teste | [nao verificado]
|---|---|
| UTC e Ruff | O vigia usa o alias do Django para `.now()`, mantém `datetime.timezone.utc` no carimbo e vincula o colaborador no callback. Carimbo e Ruff **[nao verificado]**. `app/chamados/management/commands/reconciliar_chamados.py:48`, `:90`, `:131`, `app/chamados/tests/test_selo_universo_reconciliador.py:86`, `app/core/tests/test_contract_esmeril.py:22`. |
| Contrato CSF e dublês | Os dois testes usam `motivo_dia_encerrado`. O teste de restauração passou em memória. O teste da segunda passada isola a conversa e exige as duas datas em ordem. Os testes Django ficam **[nao verificado]**. `app/ponto/tests/test_supra_juiz_executor.py:63`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:339`, `app/chamados/tests/test_e4b_c4_tranca_memoria.py:124`, `app/chamados/tests/test_o261e_f1_codex_v5.py:165`. |
| Cerca e C8/C9 | O fantasma retido chega ao resolver cercado. C8/C9 voltam a `transicionar_com_pauta` com o ato `reconciliar`. Os testes da cerca e `PRESERVA_fio_dup` ficam **[nao verificado]**. `app/ponto/management/commands/reconciliar_fantasmas.py:284`, `:292`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:408`, `app/ponto/services/cartorio.py:1748`, `:1765`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:463`. |
| 36424, col246, célula 136215 | A fixture serializa a entrada relida. Sob a cerca S128, a lavra aprovada pelo CSF permite baixar a pergunta ancorada sem resposta antes do fecho. O teste em memória passou. A classe ORM exige baixa, trilha única e reprocessamento e fica **[nao verificado]**. `app/ponto/tests/test_o_outbox_celula.py:856`, `:935`, `app/chamados/reconciliador.py:607`, `:651`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1186`. |
| Estampa, C12 e D2 | O seletor do memo está em `chamados/juizes.py`. O selo da estampa passou por AST. Os 55 mutantes de sítio C12 falharam no subteste correspondente, os seis de runtime falharam por valor e os dois D2 atingiram as asserções previstas. `app/chamados/juizes.py:1255`, `app/chamados/tests/test_estampa_nao_decide.py:121`, `app/chamados/tests/e4b_c12_verificar.py:236`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:458`. |
| Diagrama e mapa | Os dois arquivos foram regenerados e conferidos pelo gerador em modo isolado. Como `django.core` está indisponível, o MAPA reutilizou o censo de URLs da cópia. O comando Django e o selo completo ficam **[nao verificado]**. `app/docs/ARQUITETURA.mmd:191`, `app/docs/MAPA.md:185`, `:241`, `app/core/management/commands/gerar_diagrama.py:911`, `app/core/tests/test_selo_diagrama_do_codigo.py:42`, `app/manage.py:11`. |

**RED-CERTO local.** Os dois testes novos passaram na cópia e falharam por valor com os corpos da base e com os respectivos mutantes em memória. `app/ponto/tests/test_e4b_c5_sem_banco.py:1186`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:20`.

- **Baixa S128.** O mutante pula `_fechar_pela_lavra_csf` e segue pelo fecho comum. O chamado fica `aberto`, com recusa `pergunta_viva_na_competencia_aberta`, onde o teste exige `resolvido`. `app/chamados/tests/e4b_c7_mutantes.py:116`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1106`.
- **Memo.** O mutante devolve `consulta['memo']` diretamente. Ao mudar a aquisição da trava, o teste recebe `[30]` onde exige `[31]`. `app/chamados/juizes.py:1255`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:36`.
- **D2.** Um mutante retira a rejeição de `_porm`. O outro insere rejeição local no fecho CSF. Ambos atingiram a asserção que delimita os fechos com rejeição. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:470`, `:482`.

O ensaio local sem banco passou **100 testes**. Os oito mutantes C7 focados falharam por valor. A execução integral do C7 ainda tem nove âncoras textuais ausentes já no hash de entrada. A certificação na imagem e qualquer efeito em produção ficam **[nao verificado]**. `app/chamados/tests/test_e4b_c12_selo.py:21`, `app/chamados/tests/e4b_c7_mutantes.py:273`, `bin/suite.sh:26`, `CLAUDE.md:245`.

## 05/12 21:31 · sessao dca6b1d33adf · INVENTARIO-GERADOR · construtor · origem=Code

**Volta c14 verde nos selos locais.** A rodada simulada publicou as 65 linhas da bateria com nascente, frase e lei lidas das etiquetas. `lista.md` e `espinha_v0.md` foram reconstruídos byte a byte dos respectivos JSONs. Os cinco bloqueios da c13 estão rastreados no relato. [r.md](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/r.md:4) [nao verificado]

Os casos sem frase e sem lei falharam antes da cura porque a base devolvia rc 0. Com a cura, ambos recusam a etiqueta e indicam a linha. Os quatro mutantes abaixo fizeram o selo sair com rc 1. [RED-CERTO](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/r.md:20)

- **m1** Emite a frase vazia. [bin/gerar_inventario.py:272](/home/ronald/wt-codex-inventario-gerador-211854/bin/gerar_inventario.py:272)
- **m2** Emite a lei vazia. [bin/gerar_inventario.py:272](/home/ronald/wt-codex-inventario-gerador-211854/bin/gerar_inventario.py:272)
- **m3** Remove a comparação dos bytes do Markdown com a projeção do JSON e deixa passar o título adulterado com hash recalculado. [bin/tests/test_grade_publicada.py:911](/home/ronald/wt-codex-inventario-gerador-211854/bin/tests/test_grade_publicada.py:911)
- **m3b** Acrescenta uma quebra de linha só ao `lista.md` e provoca a retenção por divergência. [bin/tests/test_grade_publicada.py:927](/home/ronald/wt-codex-inventario-gerador-211854/bin/tests/test_grade_publicada.py:927)

`test_inventario_gerador.sh`, `test_placar_grade.sh` e `test_grade_publicada.py` inteiros saíram com rc 0. Ruff teve zero achados nos Python tocados. [Conferências](/home/ronald/wt-codex-inventario-gerador-211854/app/docs/INVENTARIO-GERADOR/r.md:31) · [msg_c14.txt](/home/ronald/wt-codex-inventario-gerador-211854/app/msg_c14.txt:1)

Certificação pelo Code, laudo do opus e publicação em produção [nao verificado].

_10787 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
