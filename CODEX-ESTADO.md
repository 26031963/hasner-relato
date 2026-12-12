# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 08:18** · publicado em **12/12/2026 08:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 08:18 · sessao 0a64d00bf8ec · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: PAREI, devolver as duas divergencias do aval ao chat antes da proxima volta | onde: x_avais.txt:3

# TOLERANCIA-SEM-LEITOR — Conferência do 0115

**Dois achados da classe AVAL.** A referência à montagem do TXT e o tratamento do DNA sem chave. Os desvios de implementação da c10 ficam separados da contagem. `x_avais.txt:1–3` · `x_verif_c10_r.md:3`

## 1. Divergências do aval

### D01 — A regra (d) nomeia outra função

O aval escreve literalmente “a porta do export (classificar_export/montar_linhas) NAO muda no comboio”. `x_avais.txt:3`

- `classificar_export` existe e classifica os itens da exportação. `app/folha/export.py:869` · `app/folha/views.py:185–188`
- `montar_linhas` existe, mas produz o **retrato da folha**, uma linha por pessoa. `app/folha/retrato_folha.py:1175–1184`
- A montagem do TXT chama `montar_linhas_export`, declarada como autoridade única das linhas do TXT. `app/folha/export.py:795–800` · `app/folha/views.py:231–237`

**DIVERGÊNCIA DE REFERÊNCIA.** A função nomeada pelo aval e a função que monta o TXT são distintas. A proibição de fazer colaborador desaparecer por exceção ou `continue` continua inteligível e seu cumprimento é trabalho do construtor. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1529–1537`

### D02 — DNA sem chave não recebe resposta das referências citadas

O aval determina que “zero declarado e DNA sem chave seguem L-020 e o corte das 11:15”. `x_avais.txt:3`

- A L-020 estabelece “dia + marcos sao DADO com DNA congelado, irretroativo”. Não especifica o valor do intervalo quando falta a chave do modo. `x_leis_vivo.md:71`
- O corte das 11:15 estabelece “DESCONTA -- TipoEscala.intervalo_duracao_min, inclusive o 60 padrao, e pausa declarada sem janela fixa”. Não menciona DNA sem a chave `intervalo_livre`. `app/docs/PROMPTS.md:3651`
- A cópia distingue duração cadastrada, DNA sem modo e dia declarado sem pausa. Esses estados têm respostas e fontes distintas no juiz e nos testes. `app/ponto/juiz_batida.py:399–419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105–130,138–155`

**DIVERGÊNCIA DE SUFICIÊNCIA DA CITAÇÃO.** Para DNA sem chave, as duas referências não determinam se o período recebe o desconto cadastrado, conserva o zero identificado pelo juiz ou fica pendente. Essa distinção alcança o tratamento da ausência nos itens 05 e 11. `x_avais.txt:3,5` · `x_verif_c10_r.md:16–17`

## 2. As nove divergências da conferência 0105

| Nº | Veredito no 0115 | Conferência |
|---|---|---|
| 03 | **RESOLVIDO pelo aval — implementação pendente** | “um alinhamento pelo juiz” confere com a autoridade única da L-002. O segundo alinhamento da c10 é trabalho do construtor. `x_confere_0105_r.md:11` · `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO pelo aval — implementação pendente** | “sem data civil” confere com a L-085, que atribui a jornada ao dia de início. Os conversores restantes pertencem à implementação. `x_confere_0105_r.md:12` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO pelo aval quanto à pendência** | “nao sei so no periodo pendente, o lavrado fica” delimita a propagação. Permanecem os defaults da c10. A insuficiência específica do DNA sem chave está contada uma vez em D02. `x_confere_0105_r.md:13` · `x_avais.txt:3,5` · `x_verif_c10_r.md:15–17` |
| 08 | **RESOLVIDO pelo aval — implementação pendente** | “teto de HE por pausa suprimida volta a base (intervalo e da INTERVALO)” resolve a propriedade da alteração. `x_confere_0105_r.md:16` · `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO quanto à obrigação anterior** | O 0115 substitui integralmente o 0105, mantém a porta existente e proíbe sumiço por exceção ou `continue`. A exigência anterior de ligar uma nova lista à porta perdeu seu fundamento nesse texto. A referência errada da nova redação está contada em D01. `x_confere_0105_r.md:17` · `x_avais.txt:1,3` · `x_verif_c10_r.md:43` |
| 11 | **RESOLVIDO pelo aval — implementação pendente** | “o lavrado fica” responde ao caso dos 30 minutos de HE50 decididos na mesma rubrica de outro período pendente. A L-095 manda todo leitor ler a lavratura. `x_confere_0105_r.md:19` · `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO pelo aval** | “L-093 vence o dossie (4 min)”. O teto de pontualidade é `480 − 476 = 4`. A L-093 limita atraso e saída antecipada, sem determinar a HE50 dessa fixture. `x_confere_0105_r.md:20` · `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:28–35` · `app/ponto/motor_calculo_v2.py:1334–1344` |
| 13 | **RESOLVIDO pelo aval — correção documental pendente** | “referencia de linha corrigida pelo construtor” atribui a correção. A linha 610 continua sendo `perg.fechar_por_admin(autor)`. A referência ao lote está em 1240 e a declaração dos dois campos em `regua_cct.py`. `x_confere_0105_r.md:21` · `x_avais.txt:5` · `app/chamados/services/validacao.py:610,1240` · `app/core/regua_cct.py:74–75` |
| 14 | **RESOLVIDO pelo aval quanto à lista** | “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le” identifica a lista interna `tipo_escala.pausas_do_dia(dia)`, inclusive o override de uma pausa. A soberania da célula permanece pela hierarquia. O retorno agregado atual do leitor é questão de implementação. `x_confere_0105_r.md:29` · `x_avais.txt:1,3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:153–176` · `app/escala/models.py:298–308,1184–1219` |

## 3. Itens anteriormente resolvidos

| Nº | Veredito | Evidência |
|---|---|---|
| 01 | **CONFERE** | A L-031 complemento determina devido pelo cadastro, supressão integral sem tolerância e indenização independentemente da flag. `x_avais.txt:3,5` · `x_leis_vivo.md:80` |
| 02 | **CONFERE** | O estado da L-031 registra literalmente “leitura da flag adiada ate virar cadastro com trilha”. A L-032 determina o desconto cadastrado. A flag existe e nasce `False`. `x_avais.txt:3` · `x_leis_vivo.md:79,82` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` |
| 06 | **CONFERE** | “sem campo novo, C9 do juiz” coincide com os cortes do juiz único. `PeriodoCalculo` não declara `c9` e `_turnos_do_juiz` existe. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/motor_calculo_v2.py:208–262,970–985` |
| 07 | **CONFERE** | O corte 529 escreve “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. O 0115 recupera a parada literal. O `0 → 15` semanal do dossiê não concede dispensa. `x_avais.txt:5` · `x_cortes_obra.txt:529` · `x_dossie.md:8–11` · `x_leis_vivo.md:62` |
| 10 | **CONFERE** | A L-033 mantém pagável o dia com E/S e furo exclusivo de intervalo. A porta existente contém a exceção. O corte do miolo mantém a pergunta por lâmpada apagada e a exceção da pausa deslizante. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/folha/export.py:1274–1299` |

## 4. Cláusulas comuns e limites da obra

| Item | Conferência |
|---|---|
| Hierarquia | **CONFERE.** A precedência escrita resolve o conflito entre o RED de atraso do dossiê e a L-093, assim como a prevalência do corte 529 sobre a expectativa de impacto semanal. `x_avais.txt:1,5` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_dossie.md:9,28–35` |
| Contrato da TOLERANCIA | **CONFERE.** Atraso e HE compartilham os dois campos do Sindicato. Ausência de valor da tolerância recebe 5/10. Tolerância por turno pertence a outra fatia. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635` · `app/core/models.py:59–62` · `app/core/regua_cct.py:45–46` |
| Quatro invariantes do 2130 | A existência de quatro invariantes e a liberação do motor no escopo aparecem no BACKLOG vivo. O conteúdo integral e a correspondência individual dos quatro com o 0115 [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_0105_r.md:25` |
| Dia do par e HE | **CONFERE** nas interfaces da obra. L-085 atribui a jornada ao início, L-115 trata a saída posicional após pausa fechada e L-097 disciplina a classificação da HE e a pendência. `x_avais.txt:4–5` · `x_leis_vivo.md:117,119,155` · `app/ponto/turnos.py:255,621` |
| SDF | **CONFERE.** A L-031 SDF exige cadastro com leitor e gera zero de indenização. O aval restringe o uso do nome à lista de homologação. `x_avais.txt:3` · `x_leis_vivo.md:81` |
| Piso e O316 | **CONFERE** para o caso de 60 devidos. O316 exclui pares de zero ou um minuto. O código usa eco de até 60 segundos e piso de gozo de 900 segundos. O exemplo de 120 segundos tem teste que exige 60 indenizados. `x_avais.txt:3` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:137–138,482,527–529` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99` |
| Regra (d) | **DIVERGÊNCIA D01** na função citada. A preservação do colaborador e a manutenção da porta são obrigações distintas. `x_avais.txt:3` · `app/folha/views.py:182–188,231–237` |
| Guarda e flag da FOLHA | A guarda de 09/2026 confere. `--motivo-exportada` existe e a ajuda diz “Sem ela, competencia exportada recusa”. A implementação aceita vazio. A diferença entre exigência e execução pertence ao construtor da FOLHA, fora da contagem desta obra. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–48,733–739` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| Pronto em cada uma | **CONFERE.** Bateria pela regra como certificado, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 como medida de impacto e opus final. A parada específica do corte 529 permanece. `x_avais.txt:5,8` · `x_leis_vivo.md:138,149,156` · `x_cortes_obra.txt:529` |
| Pouso | **CONFERE.** O BACKLOG vivo posiciona TOLERANCIA depois do comboio PAR+INTERVALO. A L-105 separa o pouso do instrumento daquele do produto. `x_backlog_linha.txt:1` · `x_avais.txt:7` · `x_leis_vivo.md:133` | [nao verificado]

## 5. TRABALHO DO CONSTRUTOR — fora da contagem

- **03 — Alinhamento.** Eliminar o segundo julgamento da volta e a seleção por posição sem turno único. `x_verif_c10_r.md:14` · `app/ponto/motor_calculo_v2.py:2370–2372` · `app/escala/utils.py:440–441`
- **04 — Dia do turno.** Retirar os retornos à data civil nas consultas e no mensal. `x_verif_c10_r.md:44` · `app/ponto/motor_calculo_v2.py:1054,1485,2663`
- **05 — Folga.** Tratar os 20 minutos de HE50 sem causa registrados fora da janela ativa. `x_verif_c10_r.md:15`
- **05 — Previsto.** Distinguir cadastro incompleto, ausência de resposta e zero efetivamente declarado. `x_verif_c10_r.md:16` · `app/escala/utils.py:2417–2432` · `x_leis_vivo.md:113,131`
- **05 — Intervalo.** Eliminar o zero produzido pela ausência de colaborador ou pela falha de leitura, observado o impedimento D02. `x_verif_c10_r.md:17` · `app/ponto/motor_calculo_v2.py:1490–1506`
- **08 — Escopo.** Devolver à base o teto de HE introduzido pela pausa suprimida. `x_verif_c10_r.md:13` · `app/ponto/motor_calculo_v2.py:3151–3156`
- **09 — Mensal/TXT.** Impedir que a exceção propagada pela obra termine no `continue` que omite o colaborador. `x_verif_c10_r.md:43` · `app/ponto/services/fechamento.py:630,1529–1537`
- **11 — Leitura.** Preservar os 30 minutos de HE50 lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11` · `x_leis_vivo.md:115`
- **12 — RED misto.** Adequar a expectativa de atraso ao teto de quatro minutos e conferir separadamente a HE50 que a c10 alterou de quatro para zero. `x_avais.txt:5` · `x_verif_c10_r.md:38` · `x_leis_vivo.md:113`
- **13 — Referência documental.** Corrigir a indicação de `validacao.py:610` no diagnóstico. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610,1240` · `app/core/regua_cct.py:74–75`
- **14 — INTERVALO.** Consumir individualmente as pausas do dia, considerando a diferença existente entre a lista lida e o retorno agregado do leitor. `app/ponto/juiz_batida.py:159–176,367` · `app/escala/models.py:298–308`
- **Integração INTERVALO.** A cópia ainda usa `max(cadastro, piso)` e tolerância indenizatória de dez minutos. `app/ponto/motor_calculo_v2.py:2084,3084–3085,3289–3290` · `x_leis_vivo.md:80`

## 6. Limites da conferência

A c10 é identificada como `4bd0a9327` pelo BACKLOG e pelo laudo anexado. Seus resultados foram considerados evidência daquela revisão. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, brief integral, texto integral do 2130, caso c44, composição final do comboio, bateria integrada, DIFF sombra por empresa, população efetiva do TXT e opus final [nao verificado].

**Veredito: PAREI somente pelas duas divergências do texto do 0115.** Os demais desvios relacionados acima permanecem na classe trabalho do construtor. `x_avais.txt:2–3`

## 12/12 08:17 · sessao 03b94cf4782d · - · - · origem=Ronald (tmux)

O `!` cabe na lei como dispensa temporária e literal dos três selos nomeados, somente para `rc=124` e zero `FALHA` até o corte. A prova integral separada, sem teto, uma vez por SHA de pouso continua obrigatória e qualquer vermelho nela barra o pouso. A dispensa termina quando pousar a SELOS-LENTOS com os três verdes abaixo de 300 s ou em 72 horas, com limite registrado em 15/12 às 07:15. `CLAUDE.md:31–32,180–183,195–202`, `app/docs/LEIS.md:62,67,101`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` (anexo).

A aplicação diverge do rito canônico. O lançador executa os três diretamente, os demais em outra árvore e prevê a suíte `pre-opus` diretamente na candidata. A volta intermediária exige `bin/volta_intermediaria.sh` com Ruff, disjuntor e `--volta`, e a bateria normal usa a candidata montada com `bwrap`. O literal dispensa apenas o efeito bloqueante dos três timeouts. As duas tentativas saíram antes da suíte ao receber vermelho dos demais selos. Os recibos não mostram um pouso nem alteração do teto. `CLAUDE.md:146–149`, `bin/volta_intermediaria.sh:23–50`, `bin/suite_impacto_host.sh:13–16,36–55`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/lanca.sh:3–18`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_b/r.rc:1`, `recibos_v3.md` [nao verificado quanto a eventos posteriores].

Os bloqueios foram `test_baixa_diferida_host.sh` pela falta de `.esteira` na primeira tentativa e `test_codex_limite.sh` por escrita em sistema somente leitura na segunda. O aval não os dispensa. Os HEADs idênticos e o status apenas da árvore filtrada mostram as três deleções observadas, mas não provam igualdade das árvores de trabalho e do estado consumido pelos selos. `.esteira` e `logs` são ignorados e o primeiro selo exige `.esteira`. Falta status/diff dos dois lados e recibo dos insumos efetivamente montados em cada rodada. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/selos.log:1–2`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_b/selos.log:1–25`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:6–15`, `.gitignore:53–54,63`.

`CORTES.md` exige registro no mesmo turno. O ID está ausente da cópia de `CORTES.md` e seu JSON fonte. O registro no CORTES vivo permanece [nao verificado], pois o recorte fornecido não o inclui. A lacuna sozinha não sustenta vermelho. `app/docs/CORTES.md:3–7`.

## 12/12 08:14 · sessao 11fd5227df62 · SELOS-GRAVAM-NA-RAIZ · construtor · origem=Code

RESUMO: achado | proximo: sessão executar os cinco selos na montagem e conferir o RED | onde: bin/tests/test_furo_encadeado_ao_cartorio.sh:23

A cura ficou nos cinco selos autorizados. Cada fixture nasce em `mktemp -d` sob `${TMPDIR:-/tmp}`, tem limpeza por `trap` e identifica falha de alocação. Conferi `bash -n` nos cinco arquivos, `git diff --check` e a presença de exatamente uma ocorrência de cada âncora do encadeado. A execução dos casos, os REDs e a limpeza efetiva na montagem ficam [nao verificado]. `bin/tests/test_furo_encadeado_ao_cartorio.sh:23` `bin/tests/test_rc_sem_colher_trava_vencida.sh:6` `bin/tests/test_selo_nao_nasce_vazio.sh:54` `bin/tests/test_suite_pista_c16.sh:5` `bin/tests/test_suite_pouso_na_pista.sh:5` `bin/encadeado.sh:37,78`

**Encadeado ao cartório.** A cópia de `encadeado.sh` recebe a raiz e o lock da fixture após conferir as duas âncoras. O dublê de `cron_run.sh` registra a chamada efetiva, com os argumentos. A ordem e o teto exercitam a mesma cópia. Antes e depois, os quatro casos são o carimbo do envelope, o furo declarado sem minuto próprio, a ordem com três carimbos e chegada tardia do terceiro, e a ausência de carimbos com rc `2` e `ALARME`. O código da base passava `CRON_RUN_FAKE` e emitia `furo-rodou` após qualquer retorno. O auxiliar efetivamente chama `cron_run.sh` e usa o lock derivado de `_echo_teste`. `bin/tests/test_furo_encadeado_ao_cartorio.sh:23,34,44,50,56,71,93` `6d4b3f3:bin/tests/test_furo_encadeado_ao_cartorio.sh:18,55` `bin/encadeado.sh:78,101`

**Trava vencida.** Mudou a alocação. Antes e depois, os 24 casos são `inventario`, `so-c15`, `pousada`, `pousada-sem-pasta`, `pouso-com-volta-passada`, `pouso-composto`, `aberta-sem-volta`, `nada`, `prosa-sem-id`, `prosa-com-id`, `id-parcial`, `job-vivo`, `ja-listada`, `lease-viva`, `encerrada`, `autocitacao`, `autocitacao-pouso`, `c15-antes-de-c15b`, `c15b-depois-de-c15`, `c15b-antes-de-c16`, `c16-depois-de-c15b`, `c9-antes-de-c10`, `outra-serie` e `volta-em-arquivo`. Permanecem `--sem-mutantes` e os três mutantes `ramo-c-desligado`, `ordem-invertida` e `pouso-aceita-autocitacao`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:6,117,152,174`

**Selo vazio.** Antes e depois, os três casos são módulo rastreado de zero bytes, módulo rastreado sem `def test` e reconhecimento do arquivo vazio plantado. As duas varreduras continuam na candidata, conforme a linha específica do anexo. O plantio usa um repositório descartável com metadados em `$T/repositorio`, o mesmo caminho relativo, `git add -N` e o mesmo filtro de `git ls-files`. `bin/tests/test_selo_nao_nasce_vazio.sh:24,37,48,54,59,68`

**Pista C16.** Mudou a alocação. Antes e depois, os 15 casos são `recusa_nua`, `recusa_com_cabecalho`, `historico_cabecalho`, `historico_inicio`, `historico_fim`, `historico_sem_amostra`, `meio_segundo`, `parcial`, `parcial_com_oom`, `oom_duplo`, `oom_sumiu`, `vermelho_oom_ausente`, `vermelho_oom_duplo`, `vermelho_oom_um` e `vermelho_chromium`. Permanecem os modos históricos `--red-c14` e `--red-base`, com os mesmos mutantes e motivos esperados. `bin/tests/test_suite_pista_c16.sh:5,254,262,265,272,301,317`

**Pouso na pista.** Mudou a alocação. Os modos `--red-base`, os mutantes e os motivos esperados permanecem. Antes e depois, os 53 casos são `caso_rota`, `caso_recibo_parcial`, `caso_imagem_com_tab`, `caso_recibo_antes_da_queda`, `caso_recibo_sem_sucesso`, `caso_recibo_mais_novo`, `c_255_com_saida_contraditoria`, `caso_perde_oom`, `caso_releitura_rc71`, `caso_releitura_sha`, `caso_releitura_identica`, `caso_releitura_identica_2x`, `caso_releitura_retorna`, `caso_releitura_duplicada`, `caso_releitura_cr`, `caso_releitura_vt`, `caso_releitura_ff`, `caso_cabecalho_cr`, `caso_cabecalho_vt`, `caso_cabecalho_ff`, `caso_cabecalho_legado`, `caso_oom_contraditorio`, `caso_parcial_255`, `caso_legado_cabecalho`, `caso_legado_oom`, `caso_legado_imagem_de_outro`, `caso_legado_rc_contraditorio`, `caso_estimativa_brancos`, `caso_estimativa_duplicada`, `caso_estimativa_inicio_repetido`, `caso_estimativa_fim_repetido`, `caso_certificacao`, `caso_fora`, `caso_vermelho`, `caso_raiz_limpa`, `caso_sha_log`, `caso_sha_vm`, `caso_infra`, `caso_limites`, `caso_recibo_misto`, `caso_imagem_de_outro`, `caso_verde_outro_job`, `caso_vermelho_outro_job`, `caso_ignorado_no_log`, `caso_ignorado_na_trava`, `caso_recorte_por_metodo`, `caso_edicao_ao_montar`, `caso_esparsa`, `caso_ignorado_fora_pouso`, `caso_sem_ok_verde`, `caso_sem_ok_vermelho`, `caso_oom_no_cabecalho` e `caso_outra_raiz`. `bin/tests/test_suite_pouso_na_pista.sh:5,879,890,900,1015,1034`

**RED a conferir.** Nos cinco selos, o mutante que restaura a escrita na candidata deve falhar na montagem. São `logs/` no encadeado, o arquivo plantado e o índice da candidata no selo vazio, e o `mktemp` sob `bin/` nos três restantes. Para a ordem do encadeado, o mutante que retorna `0` depois da espera sem chamar `cron_run.sh` deve produzir apenas `cartorio-terminou` e falhar pela asserção de ordem. Esses resultados ficaram [nao verificado]. `bin/tests/test_furo_encadeado_ao_cartorio.sh:23,84,87` `bin/encadeado.sh:99,104` `bin/tests/test_selo_nao_nasce_vazio.sh:54,68` `bin/tests/test_rc_sem_colher_trava_vencida.sh:6` `bin/tests/test_suite_pista_c16.sh:5` `bin/tests/test_suite_pouso_na_pista.sh:5`

## 12/12 08:13 · sessao 36922b8b0e22 · SELOS-GRAVAM-NA-RAIZ · construtor · origem=Code

RESUMO: achado 3 | proximo: sessao provar os seis selos na montagem | onde: bin/tests/test_esmeril_celula_censo.sh:38

Os seis selos agora criam uma pasta privada com `mktemp -d` sob `${TMPDIR:-/tmp}` e a limpam por `trap`. A leitura limpa e as leituras com plantio usam a mesma cópia. Falhas de preparo saem com `VERMELHO` e o nome da etapa. A cópia exclui `.git`, `logs/`, `media` e `staticfiles`. [Preparo dos censos que copiam árvores](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:22) · [Preparo de famílias](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:12)

| Selo | O que mudou | Casos antes e depois |
|---|---|---|
| Batida | Cópia de `app/`, do censo e do auxiliar. Os dois plantios ficam em `app/ponto/services/` da fixture. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:16) | Base de escrita, leitura crua e órfãos. Plantios de escritor por construtor e de órfão via módulo extra. [Base](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:32) · [Plantios](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:68) |
| Célula | Cópia de `app/`, `bin/` e `scripts/`. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:22) | Base de sítios sem chamador e plantio de um órfão via módulo extra. [Base](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:34) · [Plantio](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:52) |
| Chamado | Cópia de `app/`, do censo e do auxiliar. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:21) | Bases de escritores fora da porta e órfãos sem dono. O plantio exige um órfão e dois escritores novos, por atributo e por ORM. [Bases](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:33) · [Plantio](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:65) |
| Famílias | Cópia do contador, dos censos e de `contratos_estruturais.py`. A checagem lê o `placar_code.sh` original. [Preparo e placar](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:12) | Formato `N/M`, chamada do contador pelo placar, recusa de família inválida e aumento do numerador pela primeira família válida faltante, quando houver. [Casos](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:22) |
| Turno | Cópia de `app/`, `bin/` e `scripts/`. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:29) | Bases de sítios sem chamador, juízes declarados sem chamador externo e literais de teto. Plantios de órfão via módulo extra e de `30 * 3600`. [Bases](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:42) · [Plantios](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:85) |
| Vínculo | Cópia de `app/`, do censo e do auxiliar. [Preparo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_vinculo_censo.sh:17) | Comparação com a base e, quando há igualdade, plantio de leitor que escolhe o vínculo por ordem de `data_inicio`. [Casos](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_vinculo_censo.sh:27) |

**Divergências medidas na cópia.** Célula tem **7 contra 6** sítios sem chamador. Chamado tem **2 contra 0** escritores fora da porta e também **2 contra 0** sítios sem chamador e sem dono, contagem ausente do resumo do anexo. Turno tem **5 contra 3** sítios sem chamador e **12 contra 13** literais de teto, redução que aciona `OK e ENCOLHEU`. [Base de célula](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_celula_censo_de_hoje.txt:5) · [Base de escritores de chamado](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_chamado_censo_de_hoje.txt:2) · [Base de órfãos de chamado](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_chamado_censo_de_hoje.txt:29) · [Base de órfãos de turno](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_turno_censo_de_hoje.txt:5) · [Base de tetos](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/esmeril_turno_censo_de_hoje.txt:30) · [Veredito de encolhimento](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:79)

Na batida, o primeiro plantio contém uma leitura crua, como diz o comentário. A asserção dessa rodada mede apenas o escritor por construtor. Preservei essa asserção. [Plantio e comparação](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:78)

**RED-CERTO.** O RED esperado na base é a recusa da escrita do plantio na raiz somente leitura. O mutante de cada selo troca `$T` por `$RAIZ` apenas no destino do plantio, conservando o caminho relativo e o censo na fixture. O resultado esperado é `rc=1` com o diagnóstico do preparo daquele plantio. Para célula, chamado e turno, a mensagem distingue a regressão de caminho do vermelho já produzido pela comparação limpa. [Batida](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_batida_censo.sh:70) · [Célula](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_celula_censo.sh:55) · [Chamado](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_chamado_censo.sh:66) · [Famílias](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_familias.sh:20) · [Turno](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_turno_censo.sh:36) · [Vínculo](/home/ronald/wt-codex-selos-gravam-na-raiz-081200/bin/tests/test_esmeril_vinculo_censo.sh:46)

`bash -n` e `git diff --check` passaram. A comparação com a base confirmou os mesmos plantios, predicados e mensagens de veredito nos seis arquivos listados. Para cada selo, a execução na montagem, a limpeza efetiva por `trap` e o RED com o mutante ficam com a sessão **[nao verificado]**.

## 12/12 08:11 · sessao f62b87881ab7 · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: identificar o selo que barrou a volta e conferir a prova integral no SHA do pouso | onde: logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1

**1. Executor — confere.** Os três selos existem na cópia. `selos_host()` percorre `test_*.sh`, aplica `timeout --foreground -k 5 300` a cada selo e devolve `1` no primeiro retorno diferente de zero. O `124` do selo aparece nos recibos individuais. A volta intermediária chega à bateria por `suite.sh --volta` e `suite_impacto.py`; a volta com motivo final chama a bateria diretamente. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`, `bin/volta_intermediaria.sh:40–50`, `bin/suite.sh:270–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:275–279`.

**2. Medidas de 12/12 — os três atingiram o teto na rodada anexada.** `recibos.md` atribui a rodada a `47b0257abc443e3f72142c0280c70472aae87fa8`. O lançador usou os mesmos 300 s e contou as linhas de falha emitidas até o corte. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/lanca.sh:3–11`.

| Selo | Recibo |
|---|---|
| `test_codex_n_vagas.sh` | `rc=124`, `falhas=0`, 07:19:13. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1` |
| `test_censo_antes_da_vaga.sh` | `rc=124`, `falhas=0`, 07:24:13. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:2` |
| `test_b3_solta_sozinho.sh` | `rc=124`, `falhas=0`, 07:29:14. A rodada separada de 03:58 terminou verde sem teto em 302 s. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:3`, `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1` |

Os 2401 s de `n_vagas`, os 3602 s de `censo_antes` e a atribuição do vermelho das 03:51 exclusivamente ao B3 vêm do RELATO **do anexo**. Os recibos correspondentes a essas três afirmações ficam **[nao verificado]**. `app/docs/RELATO.md:17`, `app/docs/RELATO.md:2494–2497`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5/r.rc:1`.

**3. Lei e aplicação — o `!` cabe no escopo literal, mas a volta ficou vermelha.** A PARADA 2 e a L-009 exigem `!` para o atalho. A LEI-AKITA 9 e a L-004 limitam a autorização à condição escrita. Aqui ela vale só para os três nomes nas voltas intermediária e inteira do comboio, com `rc=124` e zero `FALHA` até o corte. Exige prova integral, separada e sem teto, uma vez no SHA de cada pouso. Vermelho nessa prova barra o pouso. É proibido alterar `bin/suite_impacto_host.sh`, mudar o teto de outro selo ou pular falha real. Expira no pouso que deixar os três verdes abaixo de 300 s ou em 72 h, o que vier primeiro. O BACKLOG do anexo registra **15/12 às 07:15**. `CLAUDE.md:31–32`, `CLAUDE.md:180–183`, `CLAUDE.md:195–202`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:67`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` (anexo).

A regra geral de volta e pouso continua exigindo a volta canônica e a suite verde da árvore que pousa. A L-074 mantém o veredito no `rc` do processo; a contagem por `grep` no anexo é evidência do que foi emitido até o corte. `CORTES.md` prevê o registro do aval no mesmo turno. A entrada desse aval no `CORTES.md` vivo está **[nao verificado]**. `CLAUDE.md:146–149`, `CLAUDE.md:162–165`, `app/docs/LEIS.md:101`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:5–7`, `.claude/skills/suite-e-pistas/SKILL.md:20–25`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`.

**Vermelho comprovado:** após os três cortes, o lançador chamou a bateria restante em `wt-volta-sem3-0715`, recebeu `rc=1 motivo=SELOS` às 07:30:34 e saiu antes da suite `pre-opus`. A equivalência dessa segunda árvore à candidata fora dos três selos, o selo que falhou e a prova integral dos três no SHA de algum pouso estão **[nao verificado]**. Na cópia, o selo do alarme ainda chama `crontab -l` diretamente, sem ler `SELOS_HOST_CRONTAB`, portanto o `export` do lançador sozinho não comprova a correção do alarme. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/lanca.sh:4–18`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1`, `bin/tests/test_alarme_vigia_a_sessao.sh:30–35`.

**4. SELOS-LENTOS — o brief corrigido cabe no aval.** Restringe a escrita aos três selos, veda mudar qualquer teto, pular, amostrar ou fundir casos e exige a mesma lista de casos, controles e mutantes, com a mesma falha esperada. Os três selos nomeiam arquivos da JUIZ-FECHADA, o que confirma o despacho de construção para Opus. `logs/SELOS-LENTOS/brief.md:2–8` (recibos), `CLAUDE.md:284–291`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_codex_n_vagas.sh:27`, `bin/tests/test_censo_antes_da_vaga.sh:25`, `bin/tests/test_b3_solta_sozinho.sh:23`.

- **`n_vagas`:** `_roda` grava o retorno em `RC`, `_prende` grava `rc_<obra>` e `_solta_todas` busca `cap_*`. Isso explica a espera de até 300 pausas de 0,1 s pela marca errada. A guarda `#V:enc_limpa` existe e a tabela da cópia carece desse mutante. O diff anexado de `c39b68025` acrescenta caso e mutante e troca a amostra pontual de M5 pela transição preso → solto. O verde integral de `c39b68025` está **[nao verificado]**. `bin/tests/test_codex_n_vagas.sh:233–253`, `bin/tests/test_codex_n_vagas.sh:1235–1241`, `bin/codex_pergunta.sh:638`, `recibos.md` (`git show c39b68025`).
- **B3 e censo:** `_arv()` recria repositório e árvores no B3. O censo roda famílias em série e declara 168 mutantes, com arquivos temporários e escritor compartilhados na versão atual. Os ganhos de reutilizar o esqueleto ou isolar lotes estão **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:37–62`, `bin/tests/test_censo_antes_da_vaga.sh:1630–1670`, `bin/tests/test_censo_antes_da_vaga.sh:1980–1986`.
- **MAQUINA e referências:** `SO_CASOS` existe nos dois endereços citados na cópia e roda sem mutantes. B3 não tem esse seletor. Seu argumento de caminho roda a lista de casos e sai antes dos mutantes. `bin/regua.sh:138` é o laço dos selos; `:128` trata do pre-push. Os demais endereços do censo do brief batem na cópia. O diff final e os três verdes abaixo de 300 s estão **[nao verificado]**. `logs/SELOS-LENTOS/brief.md:8–22` (recibos), `bin/tests/test_codex_n_vagas.sh:1138–1142`, `bin/tests/test_censo_antes_da_vaga.sh:1624–1629`, `bin/tests/test_b3_solta_sozinho.sh:1637–1647`, `bin/regua.sh:128–144`, `bin/disjuntor.py:171,3343,3755`, `bin/hook_stop_fila1.py:612`, `bin/tests/test_codex_pergunta.sh:155`.

**5. `c22a2e0ce` — registro para decisão.** O `git show` anexado data o commit às 01:06:34 e mostra a leitura do crontab no host e sua montagem no sandbox, com os 300 s preservados. O blob da cópia coincide com o lado anterior do diff. Enquanto o aval vigorar, pousar esse diff sob o `TETO-HOST-1212-0715` contraria o literal **“Proibido: mudar bin/suite_impacto_host.sh”**. A data anterior do commit e a preservação do teto não dão autorização para esse pouso. A ancestralidade e o estado atual no Git vivo estão **[nao verificado]**. `recibos.md` (`git show c22a2e0ce`), `bin/suite_impacto_host.sh:13`, `bin/suite_impacto_host.sh:36–58`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/LEIS.md:62`.

Conferência somente leitura. Os registros de 12/12 citados vieram do recorte fornecido. A cópia não tem metadados Git para autenticar o HEAD `50a0afb5…` informado em `anexo.md:1` **[nao verificado]**.

## 12/12 08:09 · sessao 0ab7e7eedda8 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver as duas ambiguidades ao chat antes da proxima volta | onde: x_avais.txt:4

**Conferência do texto do aval**

1. **DIVERGÊNCIA — item 04, data civil.** O aval diz apenas “sem data civil”, sem dizer o que fazer quando falta o mapa do dia. Isso deixa uma decisão para o construtor e não explicita o “sem mapa = ‘não sei’” apontado na conferência anterior. A L-085 atribui a jornada ao dia de início do turno; o trecho fornecido não estabelece essa resposta para o caso sem mapa. `x_avais.txt:4` · `x_confere_0105_r.md:18` · `x_leis_vivo.md:119`

2. **DIVERGÊNCIA — leitor do devido por pausa.** O aval manda usar a lista que `intervalo_cadastrado` já lê, mas não define como obter o devido de cada pausa quando há várias pausas ou um override do dia com uma única pausa. A conferência anterior aponta que o leitor pode devolver um total e que `periodos_do_dia` o chama sem informar o dia no ramo geral. Isso deixa ambíguo qual valor aplicar por pausa. `x_avais.txt:2` · `x_confere_0105_r.md:55` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80`

**Demais itens da classe AVAL e divergências anteriores**

- **Hierarquia e itens comuns:** a hierarquia declarada é LEIS vivo > corte > dossiê/BACKLOG/brief. A sequência “bateria pela regra → verificador sem bloqueio → DIFF sombra da comp. 11 por empresa (2, 3, 4) → opus final” está explícita. Os itens comuns não acrescentam divergência textual nesta conferência. `x_avais.txt:1` · `x_avais.txt:6–7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:135` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156`

- **Resolvidos pelo aval:** 01 pela L-031 complemento; 02 pela flag adiada e L-032; 03 pela instrução de um alinhamento pelo juiz; 05 e 11 pela regra de “não sei” no período pendente e preservação do lavrado; 06 sem campo novo, C9 do juiz; 07 pelo corte 529 literal; 08 com teto de HE devolvido à base e pausa atribuída à INTERVALO; 09 com a porta do export preservada e proibição de sumir colaborador por exceção ou `continue`; 10 pela exceção de furo só de intervalo; 12 pela prevalência da L-093, com 4 minutos; 13 pela indicação de que a referência de linha será corrigida pelo construtor. `x_avais.txt:2–4` · `x_confere_0105_r.md:8–53` · `x_confere_0105_r.md:55–65` · `x_leis_vivo.md:80` · `x_leis_vivo.md:83` · `x_leis_vivo.md:113` · `x_leis_vivo.md:115`

- **Segue aberto da conferência anterior:** 04 permanece ambíguo quanto ao caso sem mapa; o achado 14 permanece ambíguo quanto ao devido individual por pausa. `x_avais.txt:2` · `x_avais.txt:4` · `x_confere_0105_r.md:18` · `x_confere_0105_r.md:55`

**Trabalho do construtor — código ainda fora da regra do aval**

- Aplicar o alinhamento único pelo juiz nas portas ainda apontadas. `x_confere_0105_r.md:16` · `x_verif_c10_r.md:14`
- Implementar o tratamento de data do turno sem mapa, conforme o texto do aval vier a esclarecer. `x_confere_0105_r.md:20` · `x_verif_c10_r.md:44`
- Separar ausência de dado de zero declarado nos caminhos de cálculo descritos. `x_confere_0105_r.md:22` · `x_verif_c10_r.md:15–16`
- Remover o efeito da pausa sobre o teto de HE na obra TOLERÂNCIA. `x_confere_0105_r.md:30` · `x_verif_c10_r.md:13`
- Ligar a garantia de pendências à porta de exportação e assegurar que exceções não omitam colaborador. `x_confere_0105_r.md:32` · `x_verif_c10_r.md:43`
- Preservar a contribuição decidida na leitura quando outro período da mesma rubrica está pendente. `x_confere_0105_r.md:36` · `x_verif_c10_r.md:11`
- Corrigir a referência de linha do diagnóstico no BACKLOG. `x_confere_0105_r.md:40` · `x_backlog_linha.txt:1`
- Definir e implementar a leitura do devido de cada pausa, inclusive com override de uma pausa. `x_confere_0105_r.md:55` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:367` · `app/ponto/juiz_batida.py:409`

A execução da composição final, do DIFF sombra e do opus final permanece **[não verificado]**. `x_avais.txt:6–7`

## 12/12 08:08 · sessao 5b016482f380 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: devolver a referencia da porta ao chat antes da proxima volta | onde: x_avais.txt:3

**Divergência da classe AVAL — referência à montagem do export.** A regra (d) chama a porta de `classificar_export/montar_linhas`. Na porta de TXT da cópia, a classificação é `classificar_export`, mas a montagem chamada pela view é `montar_linhas_export`; existe outra função `montar_linhas` em `retrato_folha.py`. O nome citado deixa incerto qual função o construtor deve considerar protegida pela ordem de não mudar a porta. `x_avais.txt:3` · `app/folha/views.py:185` · `app/folha/views.py:231` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/retrato_folha.py:1175`

**Limite da conferência:** o BACKLOG registra quatro invariantes do 2130, mas seu texto integral não está no dado fornecido; a correspondência integral dos quatro com o novo aval fica **[nao verificado]**. A identidade Git da cópia também fica **[nao verificado]**: `git rev-parse HEAD` não encontrou repositório no diretório informado. `x_backlog_linha.txt:1`

### Conferência dos achados anteriores

A tabela distingue a resposta **no texto do novo aval** da implementação ainda devida. As referências ao aval abaixo são do texto integral fornecido nesta solicitação. `x_avais.txt:1`

| Item anterior | Veredito sobre o aval | Fundamento |
|---|---|---|
| 01 | **RESOLVIDO** | Repete devido cadastrado, `devido − batido`, sem tolerância para a pausa batida a menor, como na L-031 complemento. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO** | Mantém adiada a leitura da flag e determina o desconto cadastrado, com zero indenizado no não batido. O adiamento consta do estado da L-031; a L-032 manda descontar o cadastrado. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **RESOLVIDO no aval; trabalho do construtor** | O texto determina um alinhamento pelo juiz. Os dois alinhamentos registrados na c10 são desvio de implementação, não contradição do novo texto. `x_avais.txt:5` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO no aval; trabalho do construtor** | O texto determina “sem data civil”; a L-085 atribui a jornada ao dia de início. Os conversores remanescentes são trabalho de implementação. `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no aval; trabalho do construtor** | O texto restringe o “não sei” ao período pendente e preserva o lavrado. A distinção entre ausência de resposta e zero declarado ainda precisa chegar às portas apontadas pela c10. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_leis_vivo.md:131` · `x_verif_c10_r.md:15` |
| 06 | **RESOLVIDO** | “Sem campo novo, C9 do juiz” mantém a decisão anterior sem exigir `PeriodoCalculo.c9`. A integração efetiva de C9 fica **[nao verificado]**. `x_avais.txt:5` · `x_confere_0105_r.md:13` |
| 07 | **RESOLVIDO** | O novo texto abandona a ressalva anterior e determina literalmente `diferença > 0 no DIFF = PAREI com número`, como o corte 529; a explicação pelo chat não elimina a parada. `x_avais.txt:5` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO no aval; trabalho do construtor** | O teto de HE acionado pela pausa suprimida volta à base; o intervalo pertence à obra INTERVALO. A c10 ainda registra o teto novo. `x_avais.txt:5` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO quanto à regra contra sumiço; trabalho do construtor**, com a divergência de referência da porta contada acima | O aval proíbe criar colaborador sumido por exceção ou `continue`; a c10 registra esse risco no recálculo. A identificação textual da função de montagem permanece o achado desta conferência. `x_avais.txt:3` · `x_verif_c10_r.md:43` · `app/ponto/services/fechamento.py:1529` |
| 10 | **RESOLVIDO pela lei** | O novo texto não repete a frase anterior, mas não revoga a L-033: entrada e saída batidas com furo só de intervalo continuam pagáveis, com pergunta aberta. `x_avais.txt:1` · `x_leis_vivo.md:83` |
| 11 | **RESOLVIDO no aval; trabalho do construtor** | O texto agora diz expressamente que o “não sei” vale só no período pendente e que o lavrado fica, respondendo ao caso da mesma rubrica. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO** | O aval nomeia a L-093 e dá a ela precedência sobre o dossiê: no exemplo, o teto final é 4 min, não os 8 min pedidos pelo dossiê. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:37` |
| 13 | **RESOLVIDO no aval; correção é trabalho do construtor** | O aval manda corrigir a referência da linha; a anterior apontava para `validacao.py:610`, enquanto o diagnóstico referido aparece em outros pontos. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |
| 14 | **RESOLVIDO no aval; trabalho do construtor** | A instrução agora identifica a **mesma lista** que `intervalo_cadastrado` já lê e manda julgar cada pausa do dia por ela. A função atual soma várias pausas e usa marcos padrão no caso restante; adaptar seu consumo por pausa é implementação, não uma escolha de outra autoridade pelo construtor. `x_avais.txt:3` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:162` · `app/ponto/juiz_batida.py:169` |

### Demais pontos comuns conferidos

- **Hierarquia e escopo:** o aval declara `LEIS.md vivo > corte > dossiê/BACKLOG/brief` e separa contradição do aval de código ainda fora da regra. A prevalência da L-093 sobre o resultado do dossiê aplica essa hierarquia. `x_avais.txt:1` · `x_avais.txt:2` · `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53`
- **Intervalo e SDF:** as referências às linhas 79–82 do LEIS vivo correspondem ao adiamento da flag, ao complemento da pausa curta, ao reconhecimento SDF por cadastro e à pré-assinalação. A permissão de usar nome de escala está limitada à lista de homologação; a lei exige cadastro com leitor para o cálculo. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `x_leis_vivo.md:82`
- **Par de dois minutos:** O316 trata par de até 60 segundos; o piso de 15 minutos para contar descanso é outro filtro. Para devido de 60 minutos, o exemplo do aval resulta em zero de gozo e 60 indenizados. `x_avais.txt:3` · `app/ponto/turnos.py:92` · `app/ponto/turnos.py:104` · `app/ponto/turnos.py:520` · `x_leis_vivo.md:80`
- **Dia do par e pendência de HE:** a L-085 dá à jornada o dia de início; a L-115 trata a saída posicional após pausa fechada; a L-097 mantém a decisão de HE pendente. O resultado integrado do comboio fica **[nao verificado]**. `x_avais.txt:4` · `x_leis_vivo.md:119` · `x_leis_vivo.md:135` · `x_leis_vivo.md:117`
- **Pronto em cada uma:** o aval ordena bateria pela regra, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 e opus final. A L-114 distingue certificado de impacto; a L-126 exige opus final. Os resultados dessa sequência ficam **[nao verificado]**. `x_avais.txt:8` · `x_leis_vivo.md:149` · `x_leis_vivo.md:135`

### Trabalho do construtor identificado no laudo

- Eliminar os alinhamentos adicionais e os defaults que produzem resposta sem decisão do juiz. `x_verif_c10_r.md:14` · `x_verif_c10_r.md:15`
- Retirar o teto de HE novo ligado à pausa suprimida. `x_verif_c10_r.md:13`
- Preservar o valor decidido quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- Impedir que exceção no recálculo faça colaborador desaparecer antes da classificação do TXT. `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182`
- Corrigir as referências do diagnóstico e implementar o julgamento de cada pausa pela lista indicada. `app/chamados/services/validacao.py:1240` · `app/ponto/juiz_batida.py:159`

## 12/12 08:06 · sessao 93320a279591 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 6 | proximo: devolver os seis achados ao chat antes da próxima volta de TOLERANCIA-SEM-LEITOR | onde: x_avais.txt:3

Conferência do aval 0115 em modo só leitura, entregue aqui como `r.md`. Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, íntegra do aval 2130, laudos c36 e c44, brief c27, execução em produção, DIFF sombra e opus final [nao verificado].

## Divergências do AVAL

| Nº | Cláusula | Divergência |
|---|---|---|
| 1 | INTERVALO (a), devido por pausa | **Segue aberto o 14 do 0105.** “Mesma lista que `intervalo_cadastrado` já lê” identifica `TipoEscala.pausas_do_dia`, a lista do template. Para um dia com DNA congelado, `EscalaColaborador.pausas_do_dia` lê a célula soberana. Se o override do dia difere do DNA, o texto aponta para a lista do template, enquanto a L-020 dá autoridade ao DNA. A mudança de “leitor” para “lista” esclarece como obter cada janela, mas deixa aberta a fonte que prevalece nesse caso. `x_avais.txt:3` · `x_confere_0105_r.md:29` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:298` · `app/escala/models.py:1184` |
| 2 | INTERVALO (b), zero declarado e DNA sem chave | A L-020 fixa a autoridade do DNA. O corte das 11:15 manda descontar a duração cadastrada, inclusive o padrão de 60 e a pausa sem janela fixa. Nenhuma das duas referências citadas fixa a resposta para DNA sem a chave de modo. A L-103 trata do zero declarado **do realizado sem turno**, e a cópia distingue “dna sem modo de intervalo” de “dia sem pausa no dna”. O aval deixa ao construtor decidir se o zero cobre ambos e com qual efeito. `x_avais.txt:3` · `x_leis_vivo.md:71` · `x_leis_vivo.md:131` · `app/docs/PROMPTS.md:3651` · `app/ponto/juiz_batida.py:412` |
| 3 | INTERVALO (d), referência à porta | `classificar_export` existe. A outra função citada como `montar_linhas` se chama `montar_linhas_export`, e é essa que a view importa e chama. O achado é o endereço no aval. O caminho que pode perder um colaborador está no trabalho do construtor. `x_avais.txt:3` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/views.py:187` · `app/folha/views.py:237` |
| 4 | PAR, “publicação sem veredito pela L-097” | A frase deixa em aberto o que se publica sem veredito. A L-097 prevê exibir a ponta pendente e bloquear o TXT quando a trava de HE se aplica. A regra (d) preserva a porta, mas a frase de PAR não distingue publicar a pendência da publicação do TXT. Essa diferença muda o resultado para uma ponta de HE sem decisão. `x_avais.txt:3` · `x_avais.txt:4` · `x_leis_vivo.md:117` · `app/folha/porta_export.py:894` |
| 5 | TOLERANCIA 07 e “Pronto em cada uma” | O 0115 recupera corretamente “diferença > 0 = PAREI com número”. O mesmo corte 529 pede o relato do comportamento atual e o DIFF sombra **antes de curar**. A sequência de pronto põe seu DIFF **depois** da bateria verde e do verificador. O texto não diz se exige as duas medições ou se desloca a do corte 529. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` | [nao verificado]
| 6 | FOLHA, TXT fora da guarda | “Sem TXT de reposição” tem suporte literal no corte posterior ESPELHO-ONLINE. A entrada **L-113 x DINHEIRO 2** do índice vivo ainda diz que, fora da guarda, “o TXT novo substitui e o anterior fica guardado”. Como o próprio 0115 põe o índice vivo acima do corte, sobra uma contradição textual sobre o TXT no caminho genérico. A guarda exclusiva de 09/2026 e o aviso ao DP conferem. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `app/ponto/services/fechamento.py:39` |

## Conferência item a item

| Item | Veredito e evidência |
|---|---|
| Hierarquia e 2130 | **Confere na parte verificável.** O BACKLOG vivo registra “motor livre no escopo, 4 invariantes”, `_d_a` sem fallback civil e pouso depois do comboio. O 0115 preserva o dia do juiz, a autoria da pausa pela INTERVALO e a porta de exportação. A correspondência literal dos quatro invariantes, um a um, [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_avais.txt:3` · `x_avais.txt:4` · `x_avais.txt:5` · `x_backlog_linha.txt:1` | [nao verificado]
| INTERVALO (a) e (b) | **Confere** o cálculo `cadastrado − batido`, sem tolerância, pela L-031 complemento à linha 80 do vivo. A linha 79 registra a flag adiada. A L-032 à linha 82 manda descontar o cadastrado. O corte do miolo prevê pergunta quando falta uma ponta, indenização sem resposta ou com recusa, e ressalva da pausa deslizante. A equivalência do noturno por duração com a base da volta [nao verificado]. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:82` · `app/docs/CORTES.md:424` |
| INTERVALO (c) e piso de (d) | **Confere.** A linha 81 do vivo exige cadastro com leitor para reconhecer SDF e fixa zero indenizado. O aval restringe o uso do nome à lista de homologação. O316 registra o corte de 0 ou 1 minuto, o código fixa o eco em 60 s e o piso da pausa em 15 min. `S01:00/E01:02` fica entre os dois limites, com zero de gozo e 60 min indenizados **quando o devido é 60 min e a regra SDF não se aplica**. `x_avais.txt:3` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `app/docs/PROMPTS.md:1259` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/turnos.py:482` · `app/ponto/turnos.py:527` |
| INTERVALO (d), comportamento | **Confere** preservar o critério da porta e impedir que o comboio faça alguém sumir por exceção ou `continue`. A L-033 mantém pagável o dia com E/S batidas e furo só de intervalo, com a pergunta aberta. A exceção existe no exportador da cópia. A reprodução específica da c44 [nao verificado]. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/folha/export.py:1274` · `app/folha/export.py:1299` · `app/ponto/services/fechamento.py:1529` |
| PAR, dia e escopo | **Confere** usar o dia de início do turno, inclusive para DSR, pela L-085. A L-115 trata da saída posicional após pausa fechada e remete a ponta de HE à L-097. A falta decidida tem regra própria na L-088. A ordem de devolver o intervalo à base é expressa. Os três resultados atribuídos à c36 e a leitura de D+1 na integração [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122` · `x_leis_vivo.md:155` |
| TOLERANCIA, contrato da régua | **Confere** manter a régua cadastrada de marcação e de dia para atraso e HE, com 5/10 na falta de valor e tolerância por turno em outra fatia. O “não sei” do 0115 é do período pendente. O cadastro vazio da régua tem o padrão expresso de 5/10. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635` · `app/core/regua_cct.py:45` |
| FOLHA, escopo e comando | **Confere** restringir a obra à competência não exportada e indicar o caminho genérico para a exportada fora da guarda, pela L-113. A opção `--motivo-exportada` existe e a ajuda diz “Sem ela, competencia exportada recusa”. O aval faz dessa recusa um requisito explícito. O serviço tem publicação ao DP quando detecta mudança no gravado. `x_avais.txt:6` · `x_leis_vivo.md:157` · `x_leis_vivo.md:158` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/services/fechamento.py:613` |
| ORACULO | **Conferem as referências de domínio.** L-085 rege o dia do turno, L-087 o papel da batida pela ata, L-115 a saída posicional, L-034 a precedência do regime, L-032 o desconto cadastrado e L-020 o DNA congelado. O pouso próprio do instrumento depois do produto confere com a L-105. A correspondência de cada lei aos itens numerados 3–5 [nao verificado]. `x_avais.txt:7` · `x_leis_vivo.md:71` · `x_leis_vivo.md:82` · `x_leis_vivo.md:84` · `x_leis_vivo.md:119` · `x_leis_vivo.md:121` · `x_leis_vivo.md:133` · `x_leis_vivo.md:155` | [nao verificado]
| Pronto em cada uma | **Confere quanto aos papéis.** A bateria verde pela regra certifica pela L-114. O DIFF por empresa 2, 3 e 4 mede impacto, e o opus final é exigido pela L-126, cujo ciclo inclui a suíte inteira. O verificador sem bloqueio consta do rito do aval. O conflito de ordem com o corte 529 está no achado 5. `x_avais.txt:8` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` · `x_cortes_obra.txt:529` | [nao verificado]

## Retorno dos achados do 0105

| Item | Situação no 0115 |
|---|---|
| 01 | **RESOLVIDO pelo aval.** “Devido = cadastrado, suprimido = devido - batido, sem tolerancia” aplica a L-031 complemento. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO pelo aval.** “Flag segue adiada” e “L-032 desconta o cadastrado, 0 indenizado” mantêm o adiamento e a pré-assinalação. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **RESOLVIDO no texto.** “Um alinhamento pelo juiz” fixa a autoridade. O alinhamento repetido segue aberto como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO no texto.** “Sem data civil” e o dia do par pelo juiz fecham a regra. Os conversores da cópia e da c10 seguem como trabalho do construtor. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no texto.** “‘Nao sei’ so no periodo pendente, o lavrado fica”. A perda da distinção entre ausência e zero nos caminhos da c10 segue como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16` |
| 06 | **RESOLVIDO pelo aval.** “Sem campo novo, C9 do juiz” mantém a decisão anterior sobre a fonte. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658` · `app/docs/PROMPTS.md:3667` |
| 07 | **RESOLVIDO quanto ao limiar.** “Diferenca > 0 no DIFF = PAREI com numero, o chat explica pela lei.” **SEGUE ABERTO** o momento do DIFF, achado 5. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO no texto.** “Teto de HE por pausa suprimida volta a base” e “intervalo e da INTERVALO”. O teto introduzido na c10 segue como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO no texto quanto ao sumiço.** “A porta do export [...] nao muda” e “o comboio nao pode criar colab sumido por excecao ou continue”. O salto na cópia segue como trabalho do construtor. A referência incorreta a `montar_linhas` é o achado 3. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1537` · `app/folha/views.py:237` |
| 10 | **RESOLVIDO pelo aval.** “A porta do export [...] nao muda” preserva a exceção existente da L-033 para furo só de intervalo. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/folha/export.py:1299` |
| 11 | **RESOLVIDO no texto.** “‘Nao sei’ so no periodo pendente, o lavrado fica” cobre o caso misto. A ocultação dos 30 min decididos na mesma rubrica segue como trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO pelo aval.** “L-093 vence o dossie (4 min)”. O teto do desconto é `480 − 476 = 4 min`, ante os 8 min de atraso pedidos no dossiê. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53` |
| 13 | **RESOLVIDO no aval quanto ao encaminhamento.** “Referencia de linha corrigida pelo construtor”. O endereço incorreto segue aberto no BACKLOG como trabalho do construtor. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74` |
| 14 | **SEGUE ABERTO.** A lista hoje lida por `intervalo_cadastrado` vem do template. Falta resolver no texto qual lista vale se ela divergir do DNA congelado, achado 1. `x_confere_0105_r.md:29` · `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` |

## Trabalho do construtor

- **03.** Reutilizar o alinhamento do juiz na volta da pausa do Comercial e nas portas apontadas no laudo da c10. `app/ponto/motor_calculo_v2.py:2370` · `x_verif_c10_r.md:14`
- **04.** Eliminar a data civil como substituta do dia julgado na apuração avulsa e mensal, inclusive nas consultas de previsto e intervalo apontadas pela c10. `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44`
- **05.** Conservar a causa da apuração pendente nos caminhos em que folga ou previsto ausente viram número. `app/escala/utils.py:2417` · `app/escala/utils.py:2427` · `app/escala/utils.py:2431` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16`
- **08.** Retirar da TOLERANCIA o teto novo de HE acionado pela pausa suprimida e devolver a regra de intervalo à obra que a detém. `x_avais.txt:5` · `x_verif_c10_r.md:13`
- **09.** Impedir o sumiço no recálculo que abastece o TXT. A captura por colaborador pode seguir com `continue`, e a view monta o arquivo com os objetos retornados. `app/ponto/services/fechamento.py:1529` · `app/ponto/services/fechamento.py:1537` · `app/folha/views.py:182` · `app/folha/views.py:237`
- **11.** Preservar no leitor os 30 min de HE50 já lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- **13.** Corrigir a referência do BACKLOG. A linha 610 fecha uma pergunta, a linha 1240 fala da marcação no lote, e a declaração dos dois campos está na régua CCT. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` · `app/core/regua_cct.py:75`
- **INTERVALO.** Aplicar o devido cadastrado e a supressão sem tolerância na obra dona. A cópia ainda usa `max(cadastro, piso)` e a tolerância de 10 min na indenização. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084`
- **FOLHA.** Fazer a recusa de motivo vazio valer no caminho declarado. Hoje o comando omite o argumento nesse caso e o serviço registra “sem motivo declarado”. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/management/commands/recalcular_fechamento.py:132` · `app/ponto/services/fechamento.py:733` · `app/ponto/services/fechamento.py:739`
- **ORACULO.** Os itens 3–5 estão encaminhados ao construtor pelo aval. Sua execução [nao verificado]. `x_avais.txt:7`

## 12/12 08:03 · sessao 430f0c666b8d · CODEX-UPDATE-1212-0750 · leitura · origem=Code

RESUMO: bloqueia 13 | proximo: isolar as escritas nos próprios selos, com Opus nos dois da lista fechada | onde: bin/tests/test_codex_limite.sh:9

## 1. Escritas na raiz da cópia

A lista tem **13 selos com escrita necessária ao preparo ou a um caso de teste**, mais **dois com escrita condicional de linha de base**. O runner executa os selos sem argumentos, sob `timeout --foreground -k 5 300`, e para no primeiro retorno diferente de zero. A cópia está somente leitura tanto pelo caminho original quanto pelo alias `/home/ronald/saas-hasner`. `/tmp` recebe o tmpfs e `TMPDIR=/tmp`. O total descreve os selos examinados individualmente, pois uma rodada do runner pode parar antes de chegar aos demais. `bin/suite_impacto_host.sh:7–16,26–54`

Usei esta varredura nos 136 `test_*.sh`, seguida da leitura das atribuições, do diretório corrente, das funções e dos auxiliares chamados para resolver os destinos. A busca textual captura também comentários e comandos usados como dados. Expansões, caminhos relativos, código em heredoc e escritas feitas por Python, Git ou scripts chamados exigem rastreamento adicional. O plantio via variável e `cd` do selo de arquivo vazio é um exemplo. `bin/suite_impacto_host.sh:7,13,48`; `bin/tests/test_selo_nao_nasce_vazio.sh:20–21,48–61`; `bin/tests/test_furo_encadeado_ao_cartorio.sh:55,68`

```sh
rg -n --no-heading \
  -e '\b(mkdir|mktemp|cp|rm|touch|ln)\b' \
  -e '\bsed\b.*[[:space:]]-[[:alnum:]]*i\b' \
  -e '\bgit\b.*\bworktree\b' \
  -e '(^|[^<])>>?' bin/tests/test_*.sh
```

| Selo e destino | A falha da escrita é fatal? |
|---|---|
| `bin/tests/test_codex_limite.sh:9,11–15,41–42` — cria `logs/.selo.*` e grava dentro dele. | **Sim, pelas asserções.** O `mktemp` falha sem abortar o shell e deixa `T` vazio. A contagem de sete corresponde às asserções de rc, log e ESTADO quando `HEAD` e a constante `LIMITE` passam pelas verificações iniciais. A execução que produziu sete falhas fica `[nao verificado]`. `bin/tests/test_codex_limite.sh:6–12,28–52` |
| `bin/tests/test_codex_sonda.sh:12,18–46,56–59` — cria `logs/.selo.*`, repo, dublês e artefatos dentro dele. | **Sim, pelas asserções.** A alocação falha e o shell continua com `T` vazio. O cenário perde o repo, a captura e o registro de chamadas. `bin/tests/test_codex_sonda.sh:9–19,47,71–94,276–297` |
| `bin/tests/test_esmeril_batida_censo.sh:17,63–65,80,89–93` — planta e remove dois módulos em `app/ponto/services/`. | **Sim.** Sem os plantios, os contadores de escritor por construtor e de órfão deixam de subir. `bin/tests/test_esmeril_batida_censo.sh:78–100` |
| `bin/tests/test_esmeril_celula_censo.sh:23,48,58` — planta e remove um módulo em `app/ponto/`. | **Sim.** Exige pelo menos um sítio novo sem chamador. `bin/tests/test_esmeril_celula_censo.sh:56–66` |
| `bin/tests/test_esmeril_chamado_censo.sh:22,59–60,74` — planta e remove um módulo em `app/chamados/`. | **Sim.** Exige um sítio sem chamador e dois escritores novos, por atributo e por ORM. `bin/tests/test_esmeril_chamado_censo.sh:66–90` |
| `bin/tests/test_esmeril_familias.sh:13–14,22,31,39` — planta, reescreve e remove `bin/esmeril_zz_selo_tmp_censo.py`. | **Sim.** Sem o plantio, o censo intacto aceita a primeira rodada e o selo acusa que a família inválida passou. A segunda rodada exige subida do numerador quando há família faltante. `bin/tests/test_esmeril_familias.sh:21–41` |
| `bin/tests/test_esmeril_turno_censo.sh:30–31,83,91,95` — cria, acrescenta e remove um módulo em `app/ponto/`. | **Sim.** Exige aumento nos contadores de sítio sem chamador e literal de teto. `bin/tests/test_esmeril_turno_censo.sh:92–109` |
| `bin/tests/test_esmeril_vinculo_censo.sh:38–47` — planta e remove um leitor em `app/core/`. | **Sim.** Na fase de plantio, o contador precisa superar a base. `bin/tests/test_esmeril_vinculo_censo.sh:44–51`; `bin/esmeril_vinculo_censo_de_hoje.txt:2` |
| `bin/tests/test_furo_encadeado_ao_cartorio.sh:17–22,48–56,64–76` — cria e limpa carimbos em `logs/fim/` e usa `logs/encadeado/` para ordem e alarme. O auxiliar também escreve ali pelo caminho absoluto montado. | **Sim em cópia limpa, pelas asserções de ordem e alarme.** O `mkdir` sozinho não aborta e o `wait` descarta os retornos dos filhos. Um log preexistente pode contaminar o veredito se a limpeza falhar. `bin/tests/test_furo_encadeado_ao_cartorio.sh:48–83`; `bin/encadeado.sh:37,74–99`; `.gitignore:53` |
| `bin/tests/test_rc_sem_colher_trava_vencida.sh:3–9` — cria `bin/tv1b-fixture.*` e grava árvores e mutantes lá. | **Sim, imediato**, por `set -e` no `mktemp`. `bin/tests/test_rc_sem_colher_trava_vencida.sh:3–7,141–168` |
| `bin/tests/test_selo_nao_nasce_vazio.sh:20–21,50–58` — cria e remove `app/core/tests/test_zz_morde_vazio_tmp.py` e tenta alterar o índice com `git add -N` e `git rm --cached`. | **Sim, pela asserção.** Sem um arquivo vazio presente e reconhecido pelo índice, `achou` não chega a `1`. `bin/tests/test_selo_nao_nasce_vazio.sh:50–66` |
| `bin/tests/test_suite_pista_c16.sh:3–12` — cria `bin/selo-c16.*` e monta a fixture ali. | **Sim, imediato**, por `set -e` no `mktemp`. `bin/tests/test_suite_pista_c16.sh:3–7` |
| `bin/tests/test_suite_pouso_na_pista.sh:4–12` — cria `bin/selo-pouso.*` e monta a fixture ali. | **Sim, imediato**, pelo `exit 1` do `mktemp`. `bin/tests/test_suite_pouso_na_pista.sh:4–6` |

**Escritas condicionais, sem falha fatal própria.** `test_dinheiro_nao_le_jornada_lixo.sh` tenta criar `bin/tests/dinheiro_le_jornada_lixo.txt` se faltar e sai `0` mesmo se o redirecionamento falhar. `test_juiz_novo_tem_corte.sh` faz o mesmo se faltar `bin/tests/juizes_antes_da_trava.txt`, e tenta reescrevê-lo quando autoridades saem do registro. A falha da reescrita também não entra no veredito. No material lido, as duas bases existem e a comparação de `SUMIRAM` ficou vazia. `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:21,37–42`; `bin/tests/dinheiro_le_jornada_lixo.txt:1`; `bin/tests/test_juiz_novo_tem_corte.sh:20,28–34,47–65`; `bin/tests/juizes_antes_da_trava.txt:1`

**Dois limites do recorte.** A escrita de `test_claude_md_regras_preservadas.sh` requer `--escrever-linhas`, argumento que o runner não passa. Já `test_suite_uma_vez_por_arvore.sh` chama `arvore_hash.sh` na própria candidata. O índice temporário fica em `/tmp`, mas `git add` e `git write-tree` ainda podem precisar escrever objetos. Na worktree ligada, o runner redireciona o Git comum a `/tmp/selos-git`, também somente leitura. Se a candidata tiver `.git` como diretório, a tentativa pode cair em `.git/objects` na própria raiz e é fatal se o hash deixar de sair. `bin/tests/test_claude_md_regras_preservadas.sh:131–139`; `bin/suite_impacto_host.sh:13,38–48`; `bin/tests/test_suite_uma_vez_por_arvore.sh:57–75`; `bin/arvore_hash.sh:20–28`

## 2. Por que os dois selos do Codex usam `$R/logs`

O wrapper calcula `R` a partir de `BASH_SOURCE[0]`, um nível acima de `bin/`. `_raiz_logs` exige que `<realpath de R>/logs` seja um diretório real, canônico e sem symlink. `_saidas_sob_logs` confere o `LOGD` resolvido e o diretório real, já existente, da resposta. Os sidecars usam o mesmo diretório preso da resposta, com os nomes e symlinks conferidos ali. `CODEX_LOGD` escolhe um caminho sujeito à guarda. `CODEX_VIVO` escolhe o repo do commit, e `CODEX_WS_BASE` escolhe onde materializar esse commit. A guarda de saída vale para todos os papéis e o `LOGD` é conferido novamente na criação. `bin/codex_pergunta.sh:109–110,130–139,167,223–253,568–569,759–794,853–869`

- **Limite** executa o wrapper da árvore por padrão e entrega resposta e `LOGD` dentro de `T`. **Sonda** executa o wrapper da árvore com um repo Git falso em `$T/vivo`, mas resposta e `LOGD` também ficam dentro de `T`. Por isso os dois põem `T` em `$R/logs`. O repo falso da sonda resolve o commit sem mudar a raiz de saída. `bin/tests/test_codex_limite.sh:7–9,24–25`; `bin/tests/test_codex_sonda.sh:10–12,17–19,57–59`
- **`test_codex_pergunta.sh`** cria `T` com `mktemp -d`, copia o wrapper para `$T/root/bin/`, cria `$T/root/logs/r`, prepara o repo `$T/vivo` e executa o wrapper copiado com resposta em `$T/root/logs/r/resp`. **`test_wrapper2_lista_fechada.sh`** delega os casos executáveis do wrapper ao primeiro selo via `SO_CASOS`. Seus outros casos criam raízes e repo próprios sob `$_tmp`, inclusive a cópia de `bin/` que recebe o mutante. `bin/tests/test_codex_pergunta.sh:15–19,78–86,100–110,149–160`; `bin/tests/test_wrapper2_lista_fechada.sh:14,65–83,101–117,186–206`

## 3. Cura na origem

O mesmo preparo deve rodar nos dois ambientes, com uma pasta privada sob `/tmp` e falha explícita se ela não nascer. As mudanças abaixo são nos selos. O ponto de referência para a montagem e o teto continua sendo `bin/suite_impacto_host.sh:13,38–48`.

| Selo | Mudança mínima que preserva a prova |
|---|---|
| `test_codex_limite.sh` | Copiar para a raiz temporária o **wrapper selecionado por `CODEX_PERGUNTA_ALVO`**, `recursos.sh`, `raspar_publico.py` e `nome_no_texto.py`. Criar resposta e `LOGD` em subpastas distintas de `logs/` dessa raiz. Manter o `HEAD` do repo candidato, o dublê, os três retornos e a prova do ESTADO. `bin/tests/test_codex_limite.sh:7–25,28–50`; `bin/codex_pergunta.sh:791–794,837–849,1021`; `bin/raspar_publico.py:15–16` |
| `test_codex_sonda.sh` | Usar a mesma disposição temporária para o wrapper e auxiliares, com o repo falso que o selo já cria. Preservar a inspeção do wrapper original e todos os casos de raspagem, recusa, argv e `chamadas.log`. Para o opt-in real, copiar também a prova sob `bin/tests/` da raiz temporária e apontar a cópia do commit para `/tmp`. A prova real exige duas chamadas que terminem com rc `0`. Se elas dependem de rede externa, `--unshare-net` impede tratá-las como caso equivalente dentro do runner. Execução desse opt-in sob a montagem `[nao verificado]`. `bin/tests/test_codex_sonda.sh:17–19,49–115,276–295`; `bin/tests/prova_codex_pergunta_real.sh:16–17,177–198`; `bin/suite_impacto_host.sh:47` |
| `test_esmeril_batida_censo.sh`, `test_esmeril_chamado_censo.sh`, `test_esmeril_vinculo_censo.sh` | Copiar o `app/` corrente, o censo correspondente e `esmeril_comum.py` para uma raiz temporária. Fazer a leitura limpa e as leituras com plantio na mesma cópia, com os mesmos nomes relativos e as mesmas asserções. Preservar, respectivamente, os dois plantios de batida, o plantio de atributo mais ORM e órfão, e o leitor por ordem de vínculo. `bin/tests/test_esmeril_batida_censo.sh:61–100`; `bin/tests/test_esmeril_chamado_censo.sh:58–90`; `bin/tests/test_esmeril_vinculo_censo.sh:36–51`; `bin/esmeril_comum.py:25–39` |
| `test_esmeril_celula_censo.sh`, `test_esmeril_turno_censo.sh` | Fazer o mesmo, preservando também o conteúdo de `bin/` e `scripts/` que os censos examinam para contar chamadores. Manter a porta de módulo extra, o órfão nos dois e o literal de teto no turno. `bin/tests/test_esmeril_celula_censo.sh:45–66`; `bin/tests/test_esmeril_turno_censo.sh:78–109`; `bin/esmeril_celula_censo.py:176–192`; `bin/esmeril_turno_censo.py:160–170,284–300` |
| `test_esmeril_familias.sh` | Copiar o contador, o conjunto `bin/esmeril_*_censo.py` e `app/core/contratos_estruturais.py` na mesma topologia temporária. Plantar ali a família inválida e a primeira válida faltante. Manter a checagem do consumidor no `placar_code.sh` original. `bin/tests/test_esmeril_familias.sh:16–39`; `bin/esmeril_familias.py:19,30–40` |
| `test_furo_encadeado_ao_cartorio.sh` | Executar uma cópia do `encadeado.sh` com a atribuição literal de raiz e o caminho do lock reapontados e conferidos no preparo. Dar à fixture um dublê de `cron_run.sh` que registre a invocação efetiva. A prova de ordem deve ler esse registro. Hoje a marca `furo-rodou` vem depois de qualquer retorno, e o comando de produção continua no auxiliar chamado pelo encadeado. Preservar os três carimbos, a chegada tardia, a declaração em `crons.py` e o par rc `2` mais `ALARME`. `bin/tests/test_furo_encadeado_ao_cartorio.sh:24–76`; `bin/encadeado.sh:37,74–104`; `bin/cron_run.sh:5–13,22–35` |
| `test_rc_sem_colher_trava_vencida.sh` | Mudar só a pasta da fixture para `/tmp`. A fonte e o caminho dos imports já vêm do `bin` original, e cada medição já passa `--raiz` explicitamente. Preservar o carregamento do original, `--sem-mutantes` e os três mutantes. `bin/tests/test_rc_sem_colher_trava_vencida.sh:5–9,24–28,107–109,141–176` |
| `test_selo_nao_nasce_vazio.sh` | Manter as duas leituras de arquivos rastreados na candidata. Executar o caso que morde num repo descartável em `/tmp`, com o mesmo caminho relativo, `git add -N` e o mesmo filtro de `git ls-files`. Conferir o preparo antes de julgar o resultado. `bin/tests/test_selo_nao_nasce_vazio.sh:20–45,48–66` |
| `test_suite_pista_c16.sh`, `test_suite_pouso_na_pista.sh` | Mudar só a alocação de `T` para `/tmp`. A árvore exercitada, os dublês e as mutações já derivam de `T`, enquanto `R` fornece a fonte e, nos modos históricos, os blobs do Git. `bin/tests/test_suite_pista_c16.sh:4–12,158–168,262–311`; `bin/tests/test_suite_pouso_na_pista.sh:4–12,344–360,898–906,1006–1028` |

Para os **dois selos de linha de base**, emitir a base candidata em `/tmp` e sinalizar a ausência ou a necessidade de atualização da referência versionada. Manter a comparação de leitores e, no selo de juiz, o caso do juiz sem corte. O efeito de atualizar a referência versionada exige uma operação explícita fora da bateria. Para o **caso Git** de `test_suite_uma_vez_por_arvore.sh`, a mudança local é dar às chamadas reais um diretório de objetos gravável em `/tmp`, com os objetos originais como fonte de leitura, e manter as duas observações do índice real sem atualização opcional. `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:37–64`; `bin/tests/test_juiz_novo_tem_corte.sh:31–65`; `bin/tests/test_suite_uma_vez_por_arvore.sh:57–75`; `bin/arvore_hash.sh:20–28`

**JUIZ-FECHADA.** Executei o predicado do próprio wrapper em memória sobre o texto dos selos. Entre os 13, fecham **`test_codex_limite.sh`** e **`test_codex_sonda.sh`**. No caso Git adicional, fecha também **`test_suite_uma_vez_por_arvore.sh`**, por nomear `pre-push.sh`. A regra lê o texto da candidata e o da base em uso pelo inventário. A atribuição de construção ao Opus está na cláusula pétrea. `bin/tests/test_codex_limite.sh:5,8`; `bin/tests/test_codex_sonda.sh:2,11,108`; `bin/tests/test_suite_uma_vez_por_arvore.sh:77–79`; `bin/codex_pergunta.sh:293–302,347–357`; `CLAUDE.md:284–293`

## 4. Contraexemplos

- **`$R/logs` pode passar e `/tmp` pode falhar.** Mover apenas `T` para `/tmp`, com o wrapper ainda em `$R/bin`, dá rc `2` pela guarda de `LOGD` ou de resposta. O selo do wrapper exercita as duas recusas com a pasta existente e fora da raiz permitida. `bin/codex_pergunta.sh:228–237`; `bin/tests/test_codex_pergunta.sh:525–537`
- **`/tmp` pode passar e `$R/logs` pode falhar.** Uma raiz de fixture em `/tmp` com `logs/` real satisfaz a guarda e permite a escrita sob a montagem. O mesmo preparo sob a candidata somente leitura falha ao criar a pasta. Mesmo em árvore gravável, `logs/` como symlink dá rc `2`, condição que o selo do wrapper exercita. O verde de ponta a ponta dos selos após a mudança fica `[nao verificado]`. `bin/suite_impacto_host.sh:38–48`; `bin/tests/test_codex_limite.sh:9`; `bin/tests/test_codex_pergunta.sh:78–83,544–555`; `bin/codex_pergunta.sh:228–237`

A auditoria foi só de leitura. Rodei apenas os censos de leitura, sem plantar arquivos. Eles já mostram divergências independentes da montagem no material entregue: célula **7 contra 6**, chamado **2 escritores contra 0** e turno **5 sítios sem chamador contra 3**. A execução da bateria sob `bwrap` e a correspondência do material com o hash informado ficam `[nao verificado]`. `bin/tests/test_esmeril_celula_censo.sh:24–37`; `bin/esmeril_celula_censo_de_hoje.txt:5`; `bin/tests/test_esmeril_chamado_censo.sh:23–31,44–50`; `bin/esmeril_chamado_censo_de_hoje.txt:2`; `bin/tests/test_esmeril_turno_censo.sh:32–51`; `bin/esmeril_turno_censo_de_hoje.txt:5`

## 12/12 08:03 · sessao cfbc6410e124 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver o aval ao chat e segurar esta obra antes da próxima volta | onde: x_avais.txt:3

## Divergências do aval

1. **Intervalo (a), fonte do devido por pausa — nº 14 segue aberto.** “Mesma lista que `intervalo_cadastrado` já lê” esclarece que o julgamento usa as janelas individuais. Essa lista vem de `TipoEscala.pausas_do_dia`, que lê o cadastro do tipo. Para um dia com célula, `EscalaColaborador.pausas_do_dia` lê os marcos do DNA congelado. Quando as duas listas divergem, a instrução literal aponta para o cadastro do tipo e a L-020 dá autoridade aos marcos congelados. `x_avais.txt:3` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` · `app/escala/models.py:1200`
2. **Regra (d), endereço da montagem do TXT.** `classificar_export` é o classificador chamado pela porta. O outro nome citado, `montar_linhas`, existe no retrato da folha. A porta do TXT chama `montar_linhas_export`. A referência do aval deixa impreciso qual função está protegida pela ordem de preservar a porta. `x_avais.txt:3` · `app/folha/views.py:187` · `app/folha/views.py:237` · `app/folha/export.py:795` · `app/folha/export.py:869` · `app/folha/retrato_folha.py:1175`
3. **FOLHA, TXT fora da guarda.** O aval manda seguir ESPELHO-ONLINE “sem TXT de reposição”. O corte traz essa frase, mas a linha 158 do LEIS.md vivo diz expressamente “o TXT novo substitui e o anterior fica guardado”. A hierarquia declarada no próprio 0115 põe essa linha acima do corte. A guarda exclusiva de 09/2026, o caminho genérico fora dela e o aviso ao DP conferem. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:613`
4. **“Pronto em cada uma”, momento do DIFF.** O item 07 reafirma o corte 529 literal, que põe o DIFF sombra da competência 11 “antes de curar”. O rito de pronto põe o DIFF da mesma competência depois da bateria verde e do verificador. O texto deixa em aberto se há uma medição anterior à cura e outra posterior à verificação, embora a L-114 mande rodar o DIFF de impacto uma vez antes do apply. O gatilho `diferença > 0 = PAREI com número` está explícito. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` · `x_leis_vivo.md:156` [nao verificado]

## Conferência do 0105, item por item

| Nº | Veredito no 0115 |
|---|---|
| 01 | **RESOLVIDO.** “Devido = cadastrado, suprimido = devido - batido, sem tolerância” reproduz a L-031 complemento. A fonte da lista por pausa é o achado nº 1 acima. `x_avais.txt:3` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO.** “Flag segue adiada” consta do estado da L-031. O desconto do cadastrado segue a L-032, com zero indenizado no recorte pré-assinalado do aval. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` |
| 03 | **TRABALHO DO CONSTRUTOR.** “Um alinhamento pelo juiz” confere com a autoridade única da L-002. O segundo alinhamento é desvio da implementação. `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **TRABALHO DO CONSTRUTOR.** “Sem data civil” confere com o dia de início da L-085. As conversões remanescentes são do código. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO no texto.** “‘Não sei’ só no período pendente” delimita a ausência de resposta. O zero declarado do realizado e o teto zero de pontualidade continuam nos recortes expressos da L-103 e da L-093. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` · `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16` |
| 06 | **RESOLVIDO.** “Sem campo novo, C9 do juiz” confere com o corte anterior. `PeriodoCalculo` e `MotorBase.calcular_mes` existem na cópia. `x_avais.txt:5` · `app/docs/PROMPTS.md:3667` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` |
| 07 | **RESOLVIDO quanto ao gatilho.** “Diferença > 0 no DIFF = PAREI com número” restaura o literal do corte. A ordem da medição fica no achado nº 4 acima. `x_avais.txt:5` · `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| 08 | **TRABALHO DO CONSTRUTOR.** “Teto de HE por pausa suprimida volta à base” atribui a alteração de intervalo à INTERVALO. O teto adicional está na c10. `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **TRABALHO DO CONSTRUTOR quanto à omissão.** “O comboio não pode criar colab sumido por exceção ou continue” trata o resultado exigido. O endereço da montagem no novo texto é o achado nº 2 acima. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182` · `x_verif_c10_r.md:43` |
| 10 | **RESOLVIDO.** O furo apenas de intervalo continua pagável com a pergunta aberta pela L-033. O corte do miolo sustenta indenização sem resposta ou com recusa e preserva a pausa deslizante. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/folha/export.py:1299` |
| 11 | **RESOLVIDO no texto.** “‘Não sei’ só no período pendente, o lavrado fica” preserva os 30 min decididos mesmo se a pendência estiver na mesma rubrica. A perda dos 30 min no leitor da c10 é trabalho do construtor. `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO.** “L-093 vence o dossiê (4 min)” fecha o teto do desconto em `480 − 476 = 4 min` no caso misto. `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:53` |
| 13 | **TRABALHO DO CONSTRUTOR.** “Referência de linha corrigida pelo construtor” atribui a correção. O BACKLOG ainda aponta para `fechar_por_admin`. A declaração dos dois campos fica em `regua_cct.py`. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |
| 14 | **SEGUE ABERTO.** O 0115 identifica a lista individual. A precedência entre essa lista e a célula congelada segue no achado nº 1 acima. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/escala/models.py:1184` |

## Demais cláusulas conferidas

- **Hierarquia e 2130.** A precedência `LEIS.md vivo > corte > dossiê/BACKLOG/brief` resolve o nº 12. O contrato conserva os dois campos do Sindicato, 5/10 na falta de valor e tolerância “por turno” em outra fatia. O BACKLOG registra “motor livre no escopo” e quatro invariantes. O texto integral do 2130 e a correspondência literal dos quatro invariantes [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635`
- **Dia do par e publicação.** A L-085 dá a falta e o DSR ao dia de início do turno. A L-115 dá papel posicional à última batida depois da pausa fechada. A L-097 preserva o trabalhado e o noturno da cauda, mantém a HE pendente e trava o TXT com HE pendente. Resultado integrado do c36 e passagem de D+1 pelo juiz [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:117` · `x_leis_vivo.md:119` · `x_leis_vivo.md:155`
- **Intervalo, SDF e par curto.** O corte das 11:15 manda descontar a duração cadastrada, inclusive o 60 padrão e a pausa sem janela fixa. A L-020 protege o DNA congelado. O resultado integrado para DNA legado sem chave [nao verificado]. A L-031 SDF exige cadastro com leitor no motor e o aval limita o uso do nome à lista de homologação. O par de dois minutos supera os 60 s da O316 e fica abaixo do piso de 15 min de gozo. Os 60 min indenizados correspondem ao exemplo com 60 min devidos. `x_avais.txt:3` · `app/docs/PROMPTS.md:3651` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:137` · `app/ponto/turnos.py:527`
- **Flag, oráculo e pronto.** `--motivo-exportada` existe e a ajuda diz que sem a opção a exportada recusa. A execução com vazio é trabalho do construtor. A L-034 trata do regime por empresa, com o regime vazio indo ao piso legal conforme o próprio estado da lei. Os itens 3–5 do brief do ORÁCULO e o brief c27 [nao verificado]. O instrumento tem pouso próprio pela L-105. A bateria é o certificado da L-114, e o opus final é exigido pela L-126. Bateria, verificador, DIFFs das empresas 2, 3 e 4 e opus da próxima volta [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_avais.txt:8` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `x_leis_vivo.md:84` · `x_leis_vivo.md:133` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156`

## Trabalho do construtor

- **03.** Consumir o alinhamento do juiz também na volta da pausa e na seleção com dois turnos. `app/ponto/motor_calculo_v2.py:2370` · `x_verif_c10_r.md:14`
- **04.** Remover as atribuições de dia civil nas portas apontadas. `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44`
- **05.** Preservar a causa quando folga ou previsto estão sem resposta. A c10 reproduziu 20 min de HE50 sem causa e zero de HE50 sem causa nos casos respectivos. `x_verif_c10_r.md:15` · `x_verif_c10_r.md:16`
- **08.** Retirar da TOLERÂNCIA o teto de HE acrescentado para pausa suprimida. `x_verif_c10_r.md:13`
- **09.** Corrigir o caminho que pula o colaborador e conferir a chegada da causa à porta existente. `app/ponto/services/fechamento.py:1529` · `app/folha/views.py:182` · `x_verif_c10_r.md:43`
- **11.** Preservar no leitor os 30 min de HE50 lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11`
- **13.** Atualizar a referência do BACKLOG. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74`
- **INTERVALO.** A cópia ainda usa `max(cadastro, piso)` e zera supressões de até 10 min. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084`
- **FOLHA.** O comando omite o motivo vazio ao chamar o serviço, que pode seguir com a trilha “sem motivo declarado”. A recusa exigida pelo aval ainda precisa ser aplicada. `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:733` · `app/ponto/tests/test_o80_selo_l092.py:140`

A c10 `4bd0a9327` é a revisão identificada pelo BACKLOG e pelo laudo. A identidade Git do diretório `effbd15e44a89011d33a5620407b7ad195525e00`, a integração final do comboio e o comportamento em produção [nao verificado]. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

## 12/12 07:59 · sessao fd25a93af52f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a cura e o censo em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O propositor pula a carga de células e vínculos quando faltam marcas vivas para preencher os marcos. Com marcas suficientes, usa as PKs do mesmo juiz e reaproveita a leitura das batidas. [propositor.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/propositor.py:360)

A projeção é **233 → 224 consultas** com três passagens pelo veto posicional. A frequência efetiva, o teto pós-cura e a execução dos REDs ficam **[nao verificado]**. [Censo e soma esperada](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13)

- O mutante 01 remove o retorno antecipado. O RED esperado é `assert_not_called` na leitura das células. [Mutante 01](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_19/01-julga-com-marcas-insuficientes.patch:27) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:198) [nao verificado]
- O mutante 02 restaura a leitura das batidas por PK após o julgamento. O RED esperado é `assert_called_once`, com duas leituras. [Mutante 02](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_19/02-rele-batidas-por-pk.patch:34) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:206) [nao verificado]

## 12/12 07:55 · sessao 311cfbce3f20 · CODEX-UPDATE-1212-0750 · construtor · origem=Code

RESUMO: verde | proximo: nenhum | onde: app/prova_codex_0177.txt:1

Criei [prova_codex_0177.txt](/home/ronald/wt-codex-codex-update-1212-0750-075439/app/prova_codex_0177.txt:1) e conferi as quatro linhas por comparação direta. A linha 3 registra `batidas_apuraveis` com o número 3001 (`app/ponto/turnos.py:3001`), e a linha 4 contém `FIM` (`app/prova_codex_0177.txt:4`).

## 12/12 07:55 · sessao 0eaf0ac038f3 · CODEX-UPDATE-1212-0750 · sonda · origem=Code

RESUMO: verde | proximo: encerrar a prova de leitura | onde: app/relatorios/models.py:12

Na classe `RegistroPDFAuditavel`:

- `tipo` é um `CharField` que aceita `ESPELHO_LIVRE`, cujo valor é `espelho_livre`. `app/relatorios/models.py:40`, `app/relatorios/models.py:23`, `app/relatorios/models.py:28`
- `hash_sha256` é um `CharField` de até 64 caracteres, com `null=True` e `blank=True`. `app/relatorios/models.py:32`, `app/relatorios/models.py:33`, `app/relatorios/models.py:36`, `app/relatorios/models.py:37`
- `data_inicio` é um `DateField` com `null=True` e `blank=True`. `app/relatorios/models.py:56`

A saída fornecida conta colaboradores e dias de `ESPELHO_LIVRE` sem hash. Os valores abaixo foram transcritos do pedido. A conferência em produção fica como [nao verificado].

- `10 100 3000` — competência 10/2026, com 100 colaboradores e 3000 dias. [nao verificado]
- `11 31 961` — competência 11/2026, com 31 colaboradores e 961 dias. [nao verificado]
- `10+11 131 3961 colabs_sem_empresa_atribuivel 0` — total informado para as duas competências, com 131 colaboradores, 3961 dias e 0 colaboradores sem empresa atribuível. [nao verificado]

## 12/12 07:54 · sessao 2a1f6ea1a153 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a p32 com a tabela das oito quedas, as contas pela regra e a mensagem de commit. [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:7) [nao verificado]

- **E1–E5:** os três dublês agora declaram `intervalo_indenizavel=False`, o padrão do cadastro. [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:5)
- **F1 — A:** o pareador carimba a saída posicional. O teste C6c mantém a asserção original dos 660 min e do carimbo. [turnos.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/turnos.py:1065) · [C6c](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3163) [nao verificado]
- **F2 e F3 — B:** F2 passa a esperar 180 min no primeiro par com pausa fixa e 240 min na outra ordem. F3 passa a esperar 10 h de HE100 feriado, com 9 h de HE100 noturna e 10,29 h noturnas legais. [F2](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p1.py:376) · [F3](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_feriado_um_juiz_porta.py:363)

O mutante remove o carimbo no fecho posicional e restaura o trecho da base. O RED previsto é `assertTrue(p.saida_posicional)` no C6c. Recorte p32, execução do mutante e certificação Code/Opus [nao verificado]. [Mutante](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p32/01-saida-posicional.patch:9) · [Asserção](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3172)

## 12/12 07:53 · sessao b758d63f7418 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o filtro do JV3 para `celula_id=cel.pk`, o campo inteiro declarado no modelo. O filtro inválido entrou na c81, e as asserções foram preservadas. [Teste](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:168) · [Modelo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/escala/models.py:1872) [nao verificado]

Só corrigir o filtro exporia a falha da asserção final. Por leitura, a pauta de cadastro exigia uma assinatura de TI que faltava na fixture, e a recusa revertia o carimbo. Cadastrei `sistema` no setor de TI da fixture para que o teste percorra a porta real. A cura ficou restrita ao teste, sem mutante de produção. [Fixture](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:126) · [Consumidor](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/reconciliador.py:1868) [nao verificado]

O censo lista os sítios examinados e encontrou apenas esse filtro inválido. O recorte c82 e o RED por asserção ficam para execução pelo Code [nao verificado]. [Relato e mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1) [nao verificado]

## 12/12 07:49 · sessao ad6f7c9403ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver ao chat as 5 divergencias antes da proxima volta do construtor | onde: x_avais.txt:4

# TOLERANCIA-SEM-LEITOR — CONFERE-RESPOSTAS-1112-0105

**Cinco divergências. Dos 13 achados anteriores, nove estão resolvidos pelo aval e quatro seguem abertos.** Uma divergência adicional é de referência à L-031. `x_avais.txt:1–7` · `x_confere_noite_r.md:8–13,33–37,43–44`

A conferência distingue a decisão normativa do aval da implementação na c10. A cópia está no diretório do hash informado, sem metadados Git para certificar sua identidade. A c10 é examinada pelo laudo anexado. Identidade Git, brief integral, árvore integrada, banco, logs e produção [nao verificado]. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3,52`

## 1. Divergências

### DIVERGENCIA 01 — referência ao adiamento da flag

- **Aval:** “a leitura da flag SEGUE ADIADA ate virar cadastro com trilha (LEIS.md:195, L-031 PELA-METADE)”. `x_avais.txt:2`
- **Lei citada:** “o cadastro TipoEscala.intervalo_indenizavel decidir; False = sem indenizacao”. A linha 195 registra a dívida. `x_leis_vivo.md:195`
- **Texto que efetivamente determina o adiamento:** “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`

A decisão de adiar **CONFERE** com a L-031 vigente. A referência literal `:195` não contém a determinação atribuída a ela. O comentário do motor confirma o adiamento. `app/ponto/motor_calculo_v2.py:925–930`

### DIVERGENCIA 02 — corte 529 e condição do DIFF

- **Aval:** “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. `x_avais.txt:4`
- **Corte 529:** “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `x_cortes_obra.txt:529` · `app/docs/CORTES.md:529`
- **Sequência nova:** “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. `x_avais.txt:7`

O aval mais novo distingue diferenças explicadas e inexplicadas. Pela hierarquia, essa decisão posterior prevalece. Entretanto, o corte 529 citado não contém essa distinção e exige medição **antes de curar**. O aval não esclarece se essa medição anterior permanece cumulativa com o DIFF posterior ao verificador. `x_avais.txt:1,4,7` · `app/docs/BACKLOG.md:798`

O exemplo semanal do dossiê movimenta **0 → 15 min de HE50**. A cópia aplica `10 × 5 = 50` minutos de tolerância semanal nesse cenário. `x_dossie.md:9–13` · `app/ponto/motor_calculo_v2.py:3462–3472`

### DIVERGENCIA 03 — garantia do universo mensal/TXT

- **Aval:** “dia sem julgamento nunca tira o colab do mensal nem do TXT; vira ‘nao sei’ e a porta do export barra com a lista”. `x_avais.txt:2–3`
- **Código:** `propagar_falha=False` e, diante da exceção por colaborador, `continue`. `app/ponto/services/fechamento.py:627–632,1529–1537`
- **Consumidor:** a view recebe somente `.values()` do recálculo e entrega esses mesmos objetos à classificação e à montagem do TXT. `app/folha/views.py:181–188,234–237`

O laudo da c10 confirma que a porta não consome `pendencias_apuracao`. A trava existente de HE consulta outra pendência, condicionada a cadastro e limite. O aval retirou a referência antiga à linha da view, mas a garantia continua sem correspondência no caminho examinado. `x_verif_c10_r.md:42–43` · `app/folha/porta_export.py:556,717–727,781–788`

Quantidade de colaboradores efetivamente omitidos em produção [nao verificado].

### DIVERGENCIA 04 — pendência parcial na mesma rubrica

- **Aval:** “dia sem julgamento [...] vira ‘nao sei’” e “ausencia = ‘nao sei’, nunca 0”. `x_avais.txt:2,4`
- **L-095:** “todo leitor le; ninguem recalcula”. `x_leis_vivo.md:115`
- **Laudo c10:** dois períodos no mesmo dia, **30 min de HE50 decididos**, outro período pendente, **0,5 h gravada** e `extras_50=None` no leitor. `x_verif_c10_r.md:11`

O aval trata o dia sem julgamento. Não explicita o alcance do “não sei” quando parte da mesma rubrica já foi decidida. O caso documentado continua contrariando a leitura do valor lavrado pela L-095 e a autoridade única da L-002. `x_leis_vivo.md:60,115` · `app/ponto/services/dia_pago.py:947–963`

### DIVERGENCIA 05 — endereço do diagnóstico no BACKLOG vivo

- **BACKLOG:** os dois campos não chegam ao cálculo, “declarado em `chamados/services/validacao.py:610`”. `x_backlog_linha.txt:1`
- **Código na linha citada:** `perg.fechar_por_admin(autor)`. `app/chamados/services/validacao.py:610`
- **Declaração localizada:** o comentário sobre a tolerância de marcação está em `app/chamados/services/validacao.py:1240–1242`. A declaração dos **dois campos** em `SEM_EFEITO_NO_CALCULO` está em `app/core/regua_cct.py:72–76`.

O diagnóstico da falta de leitor confere. O endereço permanece incorreto e o aval novo não o aborda. `x_avais.txt:4` · `app/docs/BACKLOG.md:1834`

## 2. Conferência dos demais itens do aval

| Item | Veredito e fundamento |
|---|---|
| Hierarquia e substituições | **CONFERE.** O 0105 substitui integralmente os três avais nomeados e preserva os quatro invariantes do 2130. A leitura do escopo é literal pela L-004. O texto integral original do 2130 [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:62` |
| Invariante (a), juiz único | **CONFERE.** O comando de um alinhamento pelo turno julgado preserva a distinção entre o juiz do turno, `_match_marcos` e `MotorBase.aplicar_tolerancia`. A segunda seleção medida na c10 continua sendo defeito de implementação. `x_avais.txt:4` · `x_leis_vivo.md:60,69,97` · `app/core/juizes.py:216–225` · `app/escala/utils.py:617–626` · `x_verif_c10_r.md:14` |
| Invariante (b), dia julgado | **CONFERE.** “sem mapa = ‘nao sei’” está de acordo com a L-085. A cópia ainda usa `_ent.date()` e `entrada_local.date()` como substitutos. A lavratura também conserva uma conversão civil na falta do mapa. `x_avais.txt:4` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1052–1054,2660–2663` · `app/ponto/services/dia_pago.py:126–132` |
| Invariante (b), ausência | **CONFERE** para ausência de julgamento. Continuam expressamente distintos o previsto zero decidido da L-093, o realizado zero declarado da L-103 e a tela sem número da L-102. A cópia ainda reúne ausência de vínculo, folga e template incompleto em zero. `x_avais.txt:4` · `x_leis_vivo.md:75,113,130–131` · `app/escala/utils.py:2417–2432` · `x_verif_c10_r.md:15–17` |
| Invariante (c), flag | **CONFERE** quanto ao mérito. A L-031 complemento determina indenização da batida a menor “qualquer que seja `TipoEscala.intervalo_indenizavel`”. A leitura da flag permanece adiada. Ressalva da divergência 01. `x_avais.txt:2,4` · `x_leis_vivo.md:79–80` |
| Invariante (c), tolerância | **CONFERE.** Os dois campos existem, com valores 5/10. O contrato preserva o piso legal quando falta valor, exclui tolerância por turno e mantém separadas as tolerâncias de classe A/B e intrajornada. `app/core/models.py:59–62` · `app/core/regua_cct.py:39–46` · `app/docs/PROMPTS.md:3635` · `x_cortes_obra.txt:529` |
| Invariante (c), C9 e escritor | **CONFERE** como direção de construção. `MotorBase.calcular_mes` existe, obtém os turnos do juiz e publica o mapa da jornada. `PeriodoCalculo` não declara `c9`, coerentemente com “sem campo novo”. A implementação específica do C9 com escritor único na integração [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/motor_calculo_v2.py:208–266,2518,2599–2602,2744,3011` |
| Invariante (d), DIFF | **DIVERGENCIA 02** quanto à atribuição ao corte 529 e à sequência de medição. O DIFF como medida de impacto confere com a L-114. `x_avais.txt:4,7` · `x_leis_vivo.md:156` · `app/docs/CORTES.md:529` |
| Célula soberana | **CONFERE.** O aval não autoriza reescrever DNA nem criar marcos. Há leitor das pausas do dia pelo DNA congelado e leitor dos overrides do cadastro. `x_avais.txt:2,4` · `x_leis_vivo.md:71,121` · `app/escala/models.py:281–308,1177–1200` |
| Escritor único de intervalo | **CONFERE.** INTERVALO recebe a autoria exclusiva. O teto de HE acionado pela pausa suprimida, introduzido na TOLERANCIA c10, permanece bloqueio documentado de implementação. `x_avais.txt:2–3` · `x_leis_vivo.md:65,82` · `x_verif_c10_r.md:13,31` |
| Regra (d), furo exclusivo de intervalo | **CONFERE.** A L-033 garante dia pagável com E/S batidas e pergunta aberta sem bloqueio. A porta exige que somente a pausa esteja faltando. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1274–1281,1295–1299` |
| Pergunta do miolo | **CONFERE** quanto à manutenção da pergunta. O corte existente prevê uma pergunta pelo sinal da célula e excepciona a pausa deslizante. A política indenizatória anterior cede à decisão posterior do 0105 no não batido. `app/docs/CORTES.md:424` · `x_avais.txt:1–2` · `x_leis_vivo.md:79,82–83` |
| Piso do par curto | **CONFERE** quanto à manutenção do filtro. O piso executável é **15 min**. O par S01:00/E01:02 não alcança esse piso. Resultado integrado de 60 min [nao verificado]. `x_avais.txt:2` · `app/ponto/turnos.py:478–482,488–493,525–529` |
| GUARDA_COMPETENCIA | **CONFERE.** A linha vigente é 09/2026. A entrada de 10 foi retirada. O laudo declara a guarda e seus guardas intactos na c10. `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53,747–779` · `x_verif_c10_r.md:50` |
| DINHEIRO e ESPELHO-ONLINE | **CONFERE.** O corte de 03/12 dispensa DIFF antecipado como trava de apply, prevê lista ao DP no ato e dispensa TXT de reposição fora da guarda. `--motivo-exportada` existe e é repassado ao serviço. A guarda conserva a exceção própria. `x_avais.txt:5` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| Pronto em cada uma | **CONFERE** como sequência de conferência, preservados o certificado pela bateria, os REDs com mutantes, a suíte verde e o opus final. O contrato da obra especifica DIFF de 8069 e HE. A sequência não declara dispensa dessas condições. `x_avais.txt:7` · `x_leis_vivo.md:138,149,156` · `app/docs/PROMPTS.md:3635` · `CLAUDE.md:154–161` |
| Parada e fila | **CONFERE.** A divergência estaciona somente a obra atingida. A fila continua. `x_avais.txt:7` · `x_leis_vivo.md:140` · `CLAUDE.md:168,174–177` |

## 3. Destino dos 13 achados da conferência anterior

| Nº | Situação | Confronto |
|---|---|---|
| 01 | **RESOLVIDO** | “flag so no nao batido”. O complemento prevalece sobre a redação anterior do 2130. `x_confere_noite_r.md:8` · `x_avais.txt:4` · `x_leis_vivo.md:80` |
| 02 | **RESOLVIDO** | “a leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. O campo nasce `False` e o juiz repassa o booleano. A identificação de defaults antigos deixa de ser condição desta obra. Ressalva da nova divergência de referência. `x_confere_noite_r.md:33` · `x_avais.txt:2` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` |
| 03 | **RESOLVIDO** | “um alinhamento so, pelo juiz do turno”. A duplicidade da c10 fica expressamente vedada. `x_confere_noite_r.md:9` · `x_avais.txt:4` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO** | “sem data civil (sem mapa = ‘nao sei’)”. Abrange a atribuição do dia nas consultas ainda apontadas pelo laudo. `x_confere_noite_r.md:10` · `x_avais.txt:4` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO** | “ausencia = ‘nao sei’, nunca 0”. Os casos de **20 min de HE50 sem causa** e **HE50 zero sem causa** ficam identificados como inconformidades da c10. `x_confere_noite_r.md:11` · `x_avais.txt:4` · `x_verif_c10_r.md:15–17` |
| 06 | **RESOLVIDO** | “sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. Sai a exigência ambígua de `PeriodoCalculo.c9`. `x_confere_noite_r.md:12` · `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:208–266,2518` |
| 07 | **SEGUE ABERTO** | O critério posterior está expresso, mas o corte citado exige parada com diferença positiva e medição anterior à cura. Divergência 02. `x_confere_noite_r.md:13` · `x_avais.txt:4,7` · `x_cortes_obra.txt:529` |
| 08 | **RESOLVIDO** | “INTERVALO (escritor unico de intervalo no comboio)”. A autoria está definida. Retirada efetiva do teto introduzido na TOLERANCIA c10 [nao verificado]. `x_confere_noite_r.md:34` · `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| 09 | **SEGUE ABERTO** | “Universo do TXT pela regra (d), sem citar linha” elimina o endereço anterior. Persiste a possibilidade de omissão pelo recálculo e falta a ligação da lista ao export. Divergência 03. `x_confere_noite_r.md:35` · `x_avais.txt:2–3` · `x_verif_c10_r.md:43` |
| 10 | **RESOLVIDO** | “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra”. A exceção está expressa. `x_confere_noite_r.md:36` · `x_avais.txt:2` · `x_leis_vivo.md:83` |
| 11 | **SEGUE ABERTO** | O aval não individualiza a pendência parcial da mesma rubrica. Permanecem os **30 min decididos** ocultados pelo leitor da c10. Divergência 04. `x_confere_noite_r.md:37` · `x_verif_c10_r.md:11` · `x_leis_vivo.md:115` |
| 12 | **RESOLVIDO** | “LEIS.md vivo > dossie/BACKLOG”. A L-093 limita os descontos do caso misto a **480 − 476 = 4 min**. A exigência de **8 min de atraso final** do dossiê cede. A L-093 não determina, isoladamente, a HE50. `x_confere_noite_r.md:43` · `x_avais.txt:1` · `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `app/ponto/motor_calculo_v2.py:1334–1344,3477–3480` |
| 13 | **SEGUE ABERTO** | Permanece a atribuição a `validacao.py:610`, onde o código fecha uma pergunta. Divergência 05. `x_confere_noite_r.md:44` · `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610,1240–1242` |

## 4. Fecho

**PAREI somente nesta obra, para devolução das cinco divergências ao chat.** O último verificador anexado registra três bloqueios da c10. A aprovação da próxima volta, a suíte com ORM, a integração, o DIFF sombra da competência 11 por empresa e o opus final permanecem [nao verificado]. `x_avais.txt:7` · `x_backlog_linha.txt:1` · `x_verif_c10_r.md:1–3,52` [nao verificado]

## 12/12 07:45 · sessao 8273b6a9c2a6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver ao chat antes da próxima volta do construtor | onde: x_avais.txt:1

**Conferência somente leitura.** A cópia local não tem metadados Git disponíveis, então sua identidade com o hash informado fica [nao verificado]. Não criei o `r.md`, conforme a regra de não criar arquivos; abaixo está o conteúdo do relatório. Referências aos anexos fornecidos apontam para o texto raspado, não para arquivos locais.

## Aval item a item

1. **CONFERE — hierarquia.** O aval declara `LEIS.md vivo > dossie/BACKLOG` e `corte mais novo > mais velho`. Isso corresponde à hierarquia informada e é compatível com a instrução de que divergências resolvidas pela hierarquia podem conferir. `x_avais.txt:1`

2. **DIVERGENCIA — pausa batida a menor e L-031.** O aval diz “devido = o cadastrado” e, em seguida, “cura o max(cadastro, piso)”. O texto vivo fornecido para L-031 complemento define o devido pelo cadastro; o aval não explica como aplicar o máximo quando cadastro e piso diferem. A relação entre essas duas instruções fica sem resolução explícita. `x_avais.txt:1` · `x_leis_vivo.md:80`

3. **CONFERE — referência L-031 em `LEIS.md:80`.** No LEIS vivo fornecido, a linha 80 existe e contém o complemento para intervalo batido a menor. O código local disponível documenta uso de `max(cadastro, piso)` em outro ponto, mas isso não comprova que a lei tenha esse texto nem substitui a referência ao LEIS vivo fornecido. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/motor_calculo_v2.py:2051–2056`

4. **CONFERE — não batido, L-031 e L-032.** O aval mantém a leitura da flag adiada até cadastro com trilha e atribui ao não batido o pré-assinalado da L-032. Isso corresponde ao estado descrito para L-031 e ao texto da L-032 no LEIS vivo fornecido. No código, o motor ainda declara que não lê `intervalo_indenizavel`; o juiz apenas repassa a flag. `x_avais.txt:1` · `x_leis_vivo.md:79–80` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/juiz_batida.py:425–430`

5. **DIVERGENCIA — item (c), SDF.** O aval autoriza a lista SDF da competência 11 a usar o nome da escala para a homologação, mas diz que o motor só age pelo cadastro. O L-031 (SDF) fornecido exige cadastro com nome e leitor, e não reconhecimento por nome de texto. O aval não distingue como a lista pode usar o nome sem introduzir esse critério no julgamento da homologação. `x_avais.txt:1` · `x_leis_vivo.md:81`

6. **CONFERE — item (d), furo só de intervalo.** O aval diz que, com E/S batidas e furo somente de intervalo, o dia é pagável e não barra. Isso corresponde ao texto de L-033 fornecido. O código local contém isenção de retenção para furo somente de pausa. `x_avais.txt:1` · `x_leis_vivo.md:83` · `app/folha/export.py:1274–1281` · `app/folha/export.py:1284–1299`

7. **DIVERGENCIA — invariante (d) e corte 529.** O aval manda seguir a regra (d) para o universo do TXT, mas não dá o critério numérico que encerra a diferença do DIFF. O corte 529 fornecido diz “diferença > 0 = PAREI com número”; a regra do aval “diferença explicada por lei escrita segue com a lista” não esclarece se essa condição do corte foi alterada ou como se comparam os resultados. `x_avais.txt:1` · `x_cortes_obra.txt:529`

8. **DIVERGENCIA — uma seleção pelo juiz do turno.** O aval pede “um alinhamento só, pelo juiz do turno”. O laudo anterior reporta duas seleções em Comercial e alinhamento por posição em `variacoes_do_turno`; o aval não identifica a função ou a rota que elimina esses casos. A declaração de intenção não confirma que o código atende ao critério. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:14,50`

9. **DIVERGENCIA — nenhuma data civil como fallback.** O aval proíbe fallback por data civil, mas o código local ainda usa `entrada_local.date()` ao preencher `data_jornada` quando o mapa do juiz não tem a entrada. A consulta avulsa também retorna `_ent.date()` sem mapa. `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:1052–1054` · `app/ponto/motor_calculo_v2.py:2660–2663`

10. **DIVERGENCIA — ausência vira “não sei”.** O aval determina “sem julgamento nunca tira o colab do mensal nem do TXT”. O código de exportação recebe os fechamentos devolvidos pelo recálculo e monta o TXT a partir dessa mesma lista; o laudo anterior relata que exceção pode retirar o colaborador dessa lista. Assim, o texto do aval não confere com o caminho de código descrito. `x_avais.txt:1` · `x_verif_c10_r.md:1` · `app/folha/views.py:181–188,231–237` · `app/ponto/services/fechamento.py:627–632`

11. **DIVERGENCIA — “não sei” e dinheiro já decidido.** O aval define o caso do dia sem julgamento, mas não diz como a leitura diária deve conservar a parcela decidida de outro período na mesma rubrica quando um período tem pendência. O achado anterior reporta 0,5 h gravada e leitura `extras_50=None`; esse caso não é resolvido pelo trecho do aval citado. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:1`

12. **DIVERGENCIA — escritor único `MotorBase.calcular_mes`.** O aval diz que C9 é lido do juiz do turno e nomeia `MotorBase.calcular_mes` como escritor único, mas não esclarece se C9 é um campo novo ou uma decisão existente. `PeriodoCalculo` não declara campo C9 no código local. Fica uma decisão de integração para o construtor. `x_avais.txt:1` · `x_confere_noite_r.md:1` · `app/ponto/motor_calculo_v2.py:208–266`

13. **DIVERGENCIA — conflito entre L-093, corte 529 e caso misto.** O dossiê pede resultado final de 8 min de atraso e 4 min de HE50 no caso misto; L-093 limita a soma dos descontos a previsto menos trabalhado, e o corte 529 estabelece a regra de 5/10 por marca e por dia. O aval não decide expressamente qual resultado prevalece para esse caso. `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_avais.txt:1`

14. **DIVERGENCIA — endereço do diagnóstico no BACKLOG.** O backlog fornecido atribui a falta de leitor a `chamados/services/validacao.py:610`; o código local e o achado anterior situam ali outro comando, enquanto a referência à tolerância está em outras linhas. O aval não corrige nem resolve esse endereço. `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240–1242`

15. **CONFERE — guarda de competência e dinheiro, quanto ao texto do aval.** O aval mantém 09 sob guarda e manda usar o caminho genérico para exportada fora da guarda, com aviso ao DP. A lei fornecida distingue a guarda de competência e o tratamento fora dela. A execução real e qualquer DIFF de produção ficam [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:1541–1549`

16. **CONFERE — instrumento do oráculo fora do pacote.** O aval classifica o oráculo como instrumento, com pouso próprio após o comboio, em linha com L-105. Se a implementação ou o pouso ocorreu fica [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:149` [nao verificado]

17. **CONFERE — “Pronto em cada uma”.** A sequência declarada é verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4, e opus final. É uma ordem explícita no aval. A execução dessas etapas fica [nao verificado]. `x_avais.txt:1`

## Achados da conferência anterior

- **Achado 01 — SEGUE ABERTO.** A regra nova limita a flag ao não batido, mas não resolve a discrepância identificada entre o invariante do 2130 (“só pela flag”) e o tratamento de pausa batida a menor; há ainda a divergência entre “devido cadastrado” e “max(cadastro, piso)”. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:80`
- **Achado 02 — RESOLVIDO pelo aval.** O aval manda adiar a leitura da flag até cadastro com trilha e descarta o “True indeniza” do 0015. A existência de trilha no estoque antigo segue [nao verificado]. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:79`
- **Achado 03 — SEGUE ABERTO.** “Um alinhamento só” é a regra escrita, mas o laudo anterior registra duas seleções no Comercial e seleção por posição. O aval não demonstra a correção dessas rotas no código. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:14,50`
- **Achado 04 — SEGUE ABERTO.** O aval proíbe data civil como fallback, mas a cópia ainda usa `entrada_local.date()` e `_ent.date()` nesses caminhos. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:1052–1054` · `app/ponto/motor_calculo_v2.py:2660–2663`
- **Achado 05 — SEGUE ABERTO.** O aval exige “não sei”, porém o código local mantém inicialização em zero para a pausa e a conversão da ausência de previsto em zero reportada no laudo anterior. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:1` · `app/ponto/motor_calculo_v2.py:1479–1507`
- **Achado 06 — SEGUE ABERTO.** O aval nomeia um escritor para C9, mas não define se C9 precisa de campo; a classe local não o declara. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/ponto/motor_calculo_v2.py:208–266`
- **Achado 07 — SEGUE ABERTO.** O aval não define como conciliar a regra do DIFF com a parada numérica do corte 529. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_cortes_obra.txt:529`
- **Achado 08 — RESOLVIDO pelo aval.** O aval devolve os casos de intervalo à base e os retira dos testes desta obra. `x_confere_noite_r.md:1` · `x_avais.txt:1` [nao verificado]
- **Achado 09 — SEGUE ABERTO no código.** O aval estabelece que o TXT segue a regra (d) e que ausência não tira o colaborador. O fluxo local ainda passa ao classificador e à montagem somente os objetos devolvidos pelo recálculo; a garantia de lista de pendências não aparece nessas chamadas. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `app/folha/views.py:181–188,231–237`
- **Achado 10 — RESOLVIDO pelo aval.** O aval explicita que, com E/S batidas e furo somente de intervalo, o dia é pagável e não barra, como L-033. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:83`
- **Achado 11 — SEGUE ABERTO.** “Não sei” no dia não define como preservar no leitor a parcela já decidida de outro período da mesma rubrica, o conflito específico relatado no laudo. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c10_r.md:1`
- **Achado 12 — SEGUE ABERTO.** O aval não arbitra o resultado misto de 8 min de atraso frente ao teto da L-093 e ao corte 529. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_dossie.md:30,37,53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529`
- **Achado 13 — SEGUE ABERTO.** O aval não corrige a referência incorreta de linha no BACKLOG. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_backlog_linha.txt:1`

**Resultado:** 7 achados anteriores seguem abertos (03, 04, 05, 06, 07, 09, 11, 12 e 13: são 9); há divergências no texto ou na compatibilidade com o código nos itens 2, 5 e 7–14. A quantidade indicada na primeira linha é **11 achados não resolvidos**: 9 anteriores em aberto e 2 divergências adicionais do item a item que não estavam resolvidas pelo aval. Os pontos sobre execução, dados de produção, identidade Git e integração final permanecem [nao verificado].

## 12/12 07:43 · sessao f02fae884623 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_cortes_obra.txt:529

**DIVERGENCIA 1 — momento do DIFF.** O corte 529 manda, para `aplicar_tolerancia`, “antes de curar” fazer DIFF na sombra da competência 11; o aval ordena “verificador sem bloqueio → DIFF sombra comp 11 por empresa → opus final”. Como o verificador examina a obra construída, a ordem do aval coloca esse DIFF depois da cura, enquanto o corte o coloca antes. A frase posterior sobre diferença explicada por lei resolve o critério de parada do DIFF, mas não diz que substitui a exigência anterior quanto ao momento. `x_cortes_obra.txt:529` · `x_avais.txt:8` · `x_avais.txt:11`

**DIVERGENCIA 2 — caso misto e L-093.** O dossiê exige resultado final de **8 min de atraso e 4 min de HE50** para previsto 480 e trabalhado 476; a L-093 limita atraso mais saída antecipada ao déficit, aqui **4 min**. O aval declara que o LEIS vivo prevalece sobre o dossiê, mas não trata desse caso nem retira expressamente o resultado de 8 do contrato; o corte 529 citado pelo dossiê estabelece 5/10 e não contém essa exceção à L-093. A hierarquia identifica qual texto prevalece, mas o RED conflitante continua no contrato entregue ao construtor. `x_dossie.md:30` · `x_dossie.md:37` · `x_dossie.md:53` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_avais.txt:1`

**DIVERGENCIA 3 — dinheiro decidido ocultado.** O aval exige “não sei” para dia sem julgamento; a L-095 exige que todo leitor leia o dinheiro lavrado. O laudo c10 registra, no mesmo dia e rubrica, **0,5 h de HE50 gravada** e `extras_50=None` no leitor, porque a pendência de outro período ocultou a parcela decidida. O aval não esclarece esse caso nem há prova de que a c10 o tenha corrigido. `x_avais.txt:4` · `x_avais.txt:8` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11`

**DIVERGENCIA 4 — endereço do diagnóstico.** O BACKLOG atribui a declaração de falta de leitor a `chamados/services/validacao.py:610`; nessa linha da cópia há `perg.fechar_por_admin(autor)`. A declaração sobre a tolerância de marcação está em `validacao.py:1240`, e a lista dos dois campos sem efeito está em `regua_cct.py:74`. O aval não corrige o endereço. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74`

## Conferência do aval

- **CONFERE — hierarquia e escopo.** O aval declara LEIS vivo acima de dossiê/BACKLOG e corte mais novo acima de mais velho. Assim, a previsão do dossiê de zero para pausa batida a menor cede à L-031 complemento: devido cadastrado menos batido, sem tolerância, qualquer que seja a flag. A leitura direta da CCT e do brief integral está [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:80`

- **CONFERE — flag, não batido e pergunta.** A L-031 diz que a leitura da flag foi adiada até cadastro com trilha; a L-032 manda descontar o intervalo cadastrado; a L-033 mantém pagável o dia com entrada e saída batidas e somente furo de intervalo, com a pergunta aberta. O aval reproduz essas decisões e retira o “True indeniza” do texto substituído. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83`

- **CONFERE — SDF e par curto.** A L-031 SDF exige reconhecimento por cadastro da escala, nunca pelo nome textual, e prevê zero de indenização para SDF reconhecido; o aval reserva o nome à lista de homologação. O piso do par curto consta do pareador da cópia. A lista real e o cadastro SDF de produção estão [nao verificado]. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:81` · `app/ponto/turnos.py:478` · `app/ponto/turnos.py:527`

- **CONFERE — invariantes de juiz e dia.** Um alinhamento pelo juiz do turno, ausência de fallback civil e “não sei” sem resposta são compatíveis com a autoridade única e o dia de início. A cópia ainda contém fallback civil; o laudo aponta duas seleções e defaults sem causa na c10. O aval define o resultado exigido, mas a correção na próxima árvore está [nao verificado]. O texto integral original do 2130, além dos trechos reproduzidos na conferência anterior, está [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:60` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:14`

- **CONFERE — C9 e escritor.** O aval esclarece que não pede campo novo: C9 vem do juiz do turno e o escritor indicado é `MotorBase.calcular_mes`. A classe `PeriodoCalculo` da cópia não declara `c9`; a existência do método indicado e a direção de ler o C9 do juiz conferem. A integração e a unicidade efetiva depois da alteração estão [nao verificado]. `x_avais.txt:8` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/docs/PROMPTS.md:3667`

- **CONFERE — regra (d), como contrato.** O aval manda conservar o colaborador no mensal e no universo do TXT, apresentar “não sei” e barrar na porta com lista; excetua o furo exclusivo de intervalo, conforme L-033. Na cópia, a view usa a lista devolvida pelo recálculo, e o tratamento de exceção pode pular colaborador; o laudo também não encontrou ligação da lista nova à porta. Portanto, a regra está esclarecida, mas sua implementação e a população efetiva de produção estão [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:83` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43`

- **CONFERE — guarda e ESPELHO-ONLINE.** A cópia declara somente 09/2026 na `GUARDA_COMPETENCIA`; ESPELHO-ONLINE estende à exportada fora da guarda a lista no ato, sem DIFF antecipado como portão e sem TXT de reposição. Isso sustenta a frase do aval, inclusive diante do texto anterior de DIFF e TXT na L-113 x DINHEIRO 2. O serviço existente aceita `motivo_exportada`; uma opção literal `--motivo-exportada` existe em comando específico, mas o comando genérico pretendido pelo aval está [nao verificado]. Estado de exportação em produção está [nao verificado]. `x_avais.txt:9` · `x_leis_vivo.md:158` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:628` · `app/ponto/management/commands/aplicar_09_corte_b.py:170`

- **CONFERE — instrumento e pronto, com a ressalva da divergência 1.** A L-105 separa pouso de instrumento e produto; o aval põe ORÁCULO em pouso próprio, depois do comboio. Verificador, DIFF por empresa 2, 3 e 4 e opus são exigências expressas do aval; seus resultados estão [nao verificado]. A L-114 também exige bateria pela regra para certificar cálculo; o aval não declara sua dispensa. `x_avais.txt:10` · `x_avais.txt:11` · `x_leis_vivo.md:135` · `x_leis_vivo.md:154` [nao verificado]

- **CONFERE — célula soberana e escritor do intervalo, no texto.** O aval não autoriza reescrever DNA da célula e atribui intervalo a um escritor; isso é compatível com a L-020 e com a regra de escritor único. A c10 ainda contém alteração de teto acionada por pausa, apontada no laudo; sua retirada na integração está [nao verificado]. `x_avais.txt:2` · `x_avais.txt:6` · `x_leis_vivo.md:65` · `x_leis_vivo.md:70` · `x_verif_c10_r.md:13`

## Cada achado anterior

“Resolvido” abaixo significa **resolvido no texto do aval**, não prova de código corrigido.

| Achado | Situação |
|---|---|
| **01 — alcance da flag** | **RESOLVIDO:** “01 flag só no não batido”; complemento prevalece sobre a formulação do 2130. `x_avais.txt:8` · `x_leis_vivo.md:80` |
| **02 — flag e default antigo** | **RESOLVIDO:** leitura segue adiada até cadastro com trilha; não batido segue pré-assinalado. `x_avais.txt:3` |
| **03 — duas seleções** | **RESOLVIDO no contrato:** “um alinhamento só, pelo juiz do turno”. Correção da c10 [nao verificado]. `x_avais.txt:8` · `x_verif_c10_r.md:14` |
| **04 — data civil** | **RESOLVIDO no contrato:** “sem data civil (sem mapa = ‘não sei’)”. Correção da cópia [nao verificado]. `x_avais.txt:8` · `app/ponto/motor_calculo_v2.py:1054` |
| **05 — ausência vira zero** | **RESOLVIDO no contrato:** “ausência = ‘não sei’, nunca 0”. Os resultados da c10 continuam registrados no laudo. `x_avais.txt:8` · `x_verif_c10_r.md:15` |
| **06 — campo e escritor C9** | **RESOLVIDO:** “sem campo novo”, leitura do juiz e escritor `MotorBase.calcular_mes`. `x_avais.txt:8` |
| **07 — critério numérico do DIFF** | **RESOLVIDO quanto ao critério:** diferença explicada por lei segue com lista; diferença sem lei para. A **divergência 1** acima permanece quanto ao momento da medição. `x_avais.txt:8` · `x_cortes_obra.txt:529` |
| **08 — escritor único da pausa** | **RESOLVIDO no contrato:** o aval nomeia INTERVALO como escritor único. A alteração da c10 apontada no laudo ainda precisa ser retirada ou conferida na integração [nao verificado]. `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| **09 — mensal e TXT** | **RESOLVIDO no contrato:** ninguém sai do mensal ou TXT por dia sem julgamento; a porta barra com lista. A ligação efetiva da c10 continua sem prova. `x_avais.txt:5` · `x_verif_c10_r.md:43` |
| **10 — quais pendências barram** | **RESOLVIDO:** furo só de intervalo com entrada e saída batidas é pagável e não barra. `x_avais.txt:5` · `x_leis_vivo.md:83` |
| **11 — pendência apaga decidido** | **SEGUE ABERTO:** o aval não responde à coexistência de valor decidido e pendência na mesma rubrica; ver divergência 3. `x_avais.txt:5` · `x_verif_c10_r.md:11` |
| **12 — resultado final misto** | **SEGUE ABERTO:** o RED de 8 min continua em conflito com o teto de 4 min da L-093; ver divergência 2. `x_dossie.md:30` · `x_leis_vivo.md:113` |
| **13 — endereço no BACKLOG** | **SEGUE ABERTO:** o aval não corrige a referência incorreta; ver divergência 4. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` |

A identidade Git da cópia não pôde ser conferida: `git rev-parse HEAD` informou que o diretório não é um repositório; a correspondência dos arquivos ao hash informado fica **[nao verificado]**. Nenhum arquivo foi criado, editado ou apagado.

## 12/12 07:42 · sessao 432693d0baaa · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver os achados ao chat antes da proxima volta de TOLERANCIA | onde: x_avais.txt:7

Conferência do aval `CONFERE-RESPOSTAS-1112-0105` para **TOLERANCIA-SEM-LEITOR** e os itens comuns. Dos 13 achados anteriores, **6 foram resolvidos pelo texto e 7 seguem abertos**. A contagem inclui **3 divergências novas**. As referências `app/...` são da cópia; os resultados da c10 vêm do laudo. A identidade Git da cópia, o brief integral, a árvore integrada e o estado de produção ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:3`

## Conferência do aval

| Item | Veredito |
|---|---|
| Hierarquia e quatro invariantes | **CONFERE** a hierarquia declarada e o pouso de TOLERANCIA depois de PAR+INTERVALO. Juiz único e escritor único têm lastro literal na L-002, “leem a MESMA autoridade”, e na L-007, “1 escritor canonico”. O dia julgado tem lastro na L-085, “A JORNADA PERTENCE AO DIA DE INICIO”. A exceção à flag está expressa no aval. Para ausência de julgamento e DIFF, ver 15 e 07. O literal integral do 2130 [nao verificado]. `x_avais.txt:1` · `x_avais.txt:4` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:119` | [nao verificado]
| INTERVALO (a), cadastro e piso | **CONFERE.** A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. Assim, 5 min suprimidos dão 5 min indenizados. A própria lei aponta os dois desvios da cópia, `max(cadastro, piso)` e o zero até 10 min. Para julgar cada pausa, existe a lista do dia em `EscalaColaborador.pausas_do_dia`, com precedência do DNA congelado conforme a L-020. `intervalo_cadastrado` retorna um total quando há várias pausas, portanto seu número agregado não distingue cada uma. O piso de reconhecimento do par é **15 min**, e o teste do par de 2 min registra **60 min indenizados** no caso de 60 devidos. `x_avais.txt:2` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/escala/models.py:1177` · `app/ponto/juiz_batida.py:153` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084` · `app/ponto/turnos.py:482` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:19` |
| INTERVALO (b), flag e pergunta | **CONFERE** o adiamento. A decisão literal “leitura da flag adiada ate virar cadastro com trilha” está na **L-031, linha 79** do vivo. A linha 195 é o índice da dívida. A flag `TipoEscala.intervalo_indenizavel` existe e nasce `False`; o juiz a repassa e o motor documenta o adiamento. A L-032 manda descontar o cadastrado. A L-033 mantém a pergunta aberta e o dia pagável. O conflito sobre indenização enquanto a pergunta está aberta ou recusada está no achado 14. `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` · `x_leis_vivo.md:195` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| INTERVALO (c), SDF | **CONFERE.** A L-031 SDF diz “0 min de intrajornada indenizada” e “reconhecido por CADASTRO da escala [...] nunca por nome de texto”. O aval permite o nome na lista de homologação e exige cadastro no motor. Cadastro implantado, lista da comp. 11 e PDF da CCT [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:81` |
| Regra (d) e PAR | **CONFERE** a exceção expressa para E/S batidas com furo só de intervalo. A L-033 diz “PAGAVEL” e “sem bloquear”, e o retentor da cópia tem essa exceção. O universo mensal tem autoridade existente em `universo_da_competencia`. A preservação do universo na montagem, o dinheiro já decidido e as demais isenções estão nos achados 09, 11 e 17. A devolução das regras de pausa à INTERVALO preserva o escritor único. Os resultados citados da c36 e a reversão efetiva na PAR [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_leis_vivo.md:83` · `app/folha/export.py:1299` · `app/ponto/services/fechamento.py:505` |
| TOLERANCIA 01, 03, 04, 05, 06 e 07 | **CONFERE** a flag só para o não batido como regra com leitura adiada, um alinhamento pelo juiz do turno, a chave do dia pelo juiz e o C9 sem campo novo. `MotorBase.calcular_mes` existe. A cópia declara `PeriodoCalculo` sem `c9`; o corte já manda ler C9 do juiz do turno. O contrato de cadastro segue dois campos do Sindicato, **5/10** se faltarem valores e tolerância por turno em outra fatia. Para os zeros previstos em lei e o DIFF, ver 15 e 07. `x_avais.txt:4` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `app/docs/PROMPTS.md:3635` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` |
| FOLHA e guarda | **CONFERE.** A linha 158 do vivo e a cópia registram **09/2026** na guarda. Fora dela, o corte mais novo ESPELHO-ONLINE diz “Medir impacto ANTES do pouso nao e portao” e manda lista ao DP no ato, “sem TXT de reposicao”; DINHEIRO explicita que vale também para exportada sem guarda. O comando genérico aceita `--motivo-exportada`, repassa o motivo ao serviço, e o serviço publica antes/depois na Pauta DP quando o gravado muda. A c27 e aplicação efetiva [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1521` |
| ORACULO e “Pronto em cada uma” | **CONFERE** o pouso próprio do instrumento após o produto. A L-105 diz “produto pousa primeiro, instrumento em pouso proprio”. O aval fixa verificador → DIFF sombra comp. 11, empresas 2/3/4 → opus final, com devolução ao chat antes de executar e parada só da obra. Ver 16 sobre o requisito da bateria. `verif_c24`, DIFF e opus realizados [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` | [nao verificado]

## Divergências e achados que seguem abertos

| Nº | Textos em conflito e efeito |
|---|---|
| **07** | **DIVERGENCIA — DIFF.** O aval diz “diferenca explicada por lei escrita segue com a lista” e atribui o critério ao corte 529. O corte manda DIFF **“antes de curar”** e **“diferenca > 0 = PAREI com numero”**. O dossiê espera **0 → 15 min HE50**. O aval muda o gatilho e põe o DIFF depois do verificador, sem dizer se ainda há a medição anterior à cura do corte citado. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` · `x_dossie.md:9` |
| **08** | **DIVERGENCIA — escritor único na c10.** O aval declara INTERVALO “escritor unico de intervalo no comboio” e manda explicitamente a **PAR** devolver seus casos à base. O laudo registra na **TOLERANCIA c10** um teto de HE acionado pela pausa suprimida, ausente da base, com **15 → 0 min HE50** no caso da pausa de 45 min. A retirada desse teto da TOLERANCIA [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| **09** | **DIVERGENCIA — universo e porta do TXT.** O aval diz “nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista”. A view monta o TXT só com os objetos devolvidos pelo recálculo, cujo `propagar_falha=False` permite pular o colaborador em caso de exceção. O laudo da c10 também registra que a porta não consome `pendencias_apuracao`. A exceção da L-033 foi esclarecida, mas a ligação da lista bloqueante com a porta segue aberta. `x_avais.txt:2` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:630` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| **11** | **DIVERGENCIA — dinheiro decidido na mesma rubrica.** O aval manda publicar “nao sei” para o dia sem julgamento. A L-095 manda que “todo leitor le” o dinheiro lavrado. Na c10, uma pendência em outro período fez o leitor diário exibir `extras_50=None` apesar de **0,5 h de HE50 gravada**. O aval não diz como preservar esse valor quando a pendência atinge a mesma rubrica. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| **12** | **DIVERGENCIA — caso misto e L-093.** O dossiê exige **8 min de atraso e 4 min de HE50 nas rubricas finais**. A L-093 diz que atraso mais saída antecipada “nunca passam de” previsto menos trabalhado. Na fixture, **480 − 476 = 4 min**, teto que a cópia aplica. O aval declara a precedência geral do vivo, mas não reconcilia o RED que o dossiê ainda chama de decidido por C. O literal de C que mudaria a L-093 [nao verificado]. `x_avais.txt:1` · `x_avais.txt:4` · `x_dossie.md:37` · `x_dossie.md:53` · `x_leis_vivo.md:113` · `app/ponto/motor_calculo_v2.py:1334` |
| **13** | **DIVERGENCIA — endereço do diagnóstico.** O BACKLOG vivo atribui a falta de leitor a `validacao.py:610`. Ali há `perg.fechar_por_admin(autor)`. A declaração sobre a tolerância de marcação está na linha 1240, e os **dois** campos aparecem juntos em `SEM_EFEITO_NO_CALCULO`. O aval não corrige a referência. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:72` |
| **14** | **DIVERGENCIA — indenização com pergunta de intervalo.** O aval diz “nao batido = pre-assinalado [...] 0 indenizado” e manda deixar a pergunta “como esta”, citando o corte do miolo. Esse corte diz “sem resposta ou recusada, segue a politica decidida [...] indeniza”. A L-032 determina o desconto do cadastrado, e a L-033 determina pagamento do dia e pergunta aberta. Nenhuma dessas duas frases decide a indenização nesse cruzamento. `x_avais.txt:2` · `app/docs/CORTES.md:424` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` |
| **15** | **DIVERGENCIA — alcance de “ausencia = ‘nao sei’, nunca 0”.** A L-093 prescreve teto zero para previsto zero, incluindo folga e ausência de escala vigente. A L-103 prescreve **zero declarado** para o realizado sem par no juiz do fechamento, enquanto a L-102 manda exibir palavra sem número na tela para o seu caso. O aval não delimita o “nunca 0” por pergunta e consumidor. Hoje o mesmo leitor de previsto devolve zero tanto para folga quanto para vínculo ou template ausentes. `x_avais.txt:2` · `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:130` · `x_leis_vivo.md:131` · `app/escala/utils.py:2422` |
| **16** | **DIVERGENCIA — condição de pronto.** A lista “verificador sem bloqueio → DIFF sombra → opus final” não diz se “sem bloqueio” exige a **bateria de cenários pela regra em banco de teste**, que a L-114 chama de “o unico criterio de PRONTO” para cálculo. O contrato específico também pede RED com mutante. Os 46 casos exercitados da família no laudo usaram dublês nas fronteiras do Django. Bateria exigida [nao verificado]. `x_avais.txt:7` · `x_leis_vivo.md:156` · `app/docs/PROMPTS.md:3635` · `x_verif_c10_r.md:49` |
| **17** | **DIVERGENCIA — alcance do bloqueio da regra (d).** “Dia sem julgamento [...] a porta do export barra com a lista” só explicita a exceção de furo de intervalo. O corte do desligado manda o retentor devolver conjunto vazio, e a porta documenta que esses dias vão ao DP como informativo. A mesma porta preserva a isenção de Art. 62. O aval não delimita se a lista bloqueante respeita essas isenções. `x_avais.txt:2` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322` · `app/folha/export.py:1332` |

## Destino dos 13 achados anteriores

| Nº | Situação |
|---|---|
| **01** | **RESOLVIDO pelo aval.** “L-031 complemento vence o ‘so pela flag’ do 2130”. A pausa batida a menor independe da flag. `x_avais.txt:4` · `x_leis_vivo.md:80` |
| **02** | **RESOLVIDO pelo aval.** “A leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. Sai a decisão baseada no booleano antigo. A indenização no corte do miolo é o achado 14. `x_avais.txt:2` · `x_leis_vivo.md:79` · `app/escala/models.py:108` |
| **03** | **RESOLVIDO pelo aval.** “Um alinhamento so, pelo juiz do turno” fecha a escolha de autoridade. O laudo ainda registra dois alinhamentos na c10. Cura posterior [nao verificado]. `x_avais.txt:4` · `x_verif_c10_r.md:14` |
| **04** | **RESOLVIDO pelo aval.** “Sem data civil (sem mapa = ‘nao sei’)” fecha a regra do fallback. Os conversores ainda existem na cópia e aparecem no laudo da c10. Cura posterior [nao verificado]. `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44` |
| **05** | **SEGUE ABERTO.** “Nunca 0” rejeita o default acidental, mas deixa indefinido o alcance diante dos zeros declarados das L-093 e L-103. Contado no 15. `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` |
| **06** | **RESOLVIDO pelo aval.** “Sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. A integração desse caminho [nao verificado]. `x_avais.txt:4` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:2518` |
| **07** | **SEGUE ABERTO.** O critério citado e o momento da medição divergem do corte 529. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` |
| **08** | **SEGUE ABERTO.** A exclusividade está escrita. O laudo ainda registra o teto de pausa introduzido pela TOLERANCIA c10. `x_avais.txt:2` · `x_verif_c10_r.md:13` |
| **09** | **SEGUE ABERTO.** O caminho pode perder o colaborador antes da montagem, e o laudo aponta a lista de pendências sem ligação à porta. `x_avais.txt:2` · `app/folha/views.py:182` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| **10** | **RESOLVIDO pelo aval.** “Dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra.” `x_avais.txt:2` · `x_leis_vivo.md:83` |
| **11** | **SEGUE ABERTO.** O aval não cobre os **30 min decididos** ocultados pela pendência de outro período na mesma rubrica. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| **12** | **SEGUE ABERTO.** O RED final do misto continua pedindo **8 min** onde a L-093 limita o desconto a **4 min**. `x_dossie.md:37` · `x_leis_vivo.md:113` · `x_avais.txt:4` |
| **13** | **SEGUE ABERTO.** A linha viva ainda aponta `validacao.py:610` para o diagnóstico dos dois campos. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` · `app/core/regua_cct.py:74` |

## 12/12 07:38 · sessao 68322192b66c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver os achados ao chat antes da proxima volta de TOLERANCIA | onde: x_avais.txt:4

Conferi o aval **CONFERE-RESPOSTAS-1112-0105** por leitura dos anexos e da cópia. Dos 13 achados anteriores, 6 foram resolvidos pelo texto do aval e 7 seguem abertos. A conferência acrescenta 3 divergências. Os resultados da c10 são os do laudo anexado. A identidade Git da cópia, o brief integral e a árvore integrada ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_noite_r.md:1` · `x_verif_c10_r.md:3`

## Achados anteriores, item por item

| Nº | Veredito | Confronto |
|---|---|---|
| 01 | **CONFERE · RESOLVIDO** | O 2130 dizia “indenizacao SO pela flag”. O novo aval diz “01 flag so no nao batido” e declara que o complemento vence a frase do 2130. O complemento manda indenizar a batida a menor “qualquer que seja” a flag. `x_confere_noite_r.md:8` · `x_avais.txt:2` · `x_avais.txt:4` · `x_leis_vivo.md:80` |
| 02 | **CONFERE · RESOLVIDO quanto à regra** | O aval diz “a leitura da flag SEGUE ADIADA” e “o ‘True indeniza’ do 0015 sai”. O estado da L-031 adia a leitura até haver “cadastro com trilha”, e a L-032 manda descontar o cadastrado. A cópia confirma o `default=False`, o repasse booleano e o adiamento no motor. A remissão literal do aval fica no achado 14. `x_confere_noite_r.md:33` · `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` · `app/ponto/motor_calculo_v2.py:925` |
| 03 | **CONFERE · RESOLVIDO pelo aval** | “Um alinhamento so, pelo juiz do turno” responde à segunda seleção. A L-002 manda ler a mesma autoridade, e o registro do juiz aponta `turnos_do_colab`. O laudo ainda registra dois alinhamentos no Comercial da c10. `x_avais.txt:4` · `x_leis_vivo.md:60` · `app/core/juizes.py:216` · `x_verif_c10_r.md:14` |
| 04 | **CONFERE · RESOLVIDO pelo aval** | “Sem data civil (sem mapa = ‘nao sei’)” fecha a escolha pelo dia julgado da L-085. A cópia usa `_ent.date()` e `entrada_local.date()` quando o mapa falha. São os caminhos que o aval manda curar. `x_avais.txt:4` · `x_leis_vivo.md:119` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `x_verif_c10_r.md:44` |
| 05 | **DIVERGENCIA 05 · SEGUE ABERTO** | O aval diz “ausencia = ‘nao sei’, nunca 0”. A L-093 escreve “Previsto **0** (folga, sem escala vigente) = teto ZERO”, e a L-103 preserva o zero **declarado** do realizado no juiz do fechamento. O texto deixa ao construtor distinguir, em cada consumidor, falta de resposta, zero decidido e falta de vínculo para o teto. A cópia devolve `0` para folga, falta de escala e template incompleto, e o laudo registra **20 min de HE50 sem causa** com folga ausente. O vazio dos campos do Sindicato segue com **5/10**, conforme o contrato. `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:131` · `app/escala/utils.py:2391` · `x_verif_c10_r.md:15` · `app/docs/PROMPTS.md:3635` |
| 06 | **CONFERE · RESOLVIDO pelo aval** | “Sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes” responde à dúvida sobre criar `PeriodoCalculo.c9`. A classe da cópia não declara esse campo, `MotorBase.calcular_mes` existe e o corte anterior manda ler o C9 do juiz em todos os consumidores. A ligação na árvore integrada fica [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/docs/PROMPTS.md:3658` · `app/docs/PROMPTS.md:3667` |
| 07 | **DIVERGENCIA 07 · SEGUE ABERTO** | O aval diz “diferenca explicada por lei escrita segue com a lista” e atribui o critério ao corte 529. O corte escreve “antes de curar” e “diferenca > 0 = PAREI com numero”. O aval mais novo autoriza seguir com diferença explicada, mas deixa sem resposta qual comparação aciona a parada e se o DIFF posterior ao verificador cumpre também a medição anterior à cura. O dossiê espera **0 → 15 min de HE50** na semana. `x_avais.txt:4` · `x_avais.txt:7` · `x_cortes_obra.txt:529` · `x_dossie.md:11` |
| 08 | **DIVERGENCIA 08 · SEGUE ABERTO** | O aval dá a INTERVALO o papel de “escritor unico de intervalo no comboio” e manda a **PAR** devolver “tudo de intervalo” à base. A devolução na **TOLERANCIA** fica sem decisão expressa. Nela, a c10 acrescentou um teto acionado pela pausa suprimida e mudou **15 → 0 min de HE50** no caso de 45 min de pausa. O contrato de TOLERANCIA escopa a mudança à régua de marcação e dia. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` · `app/docs/PROMPTS.md:3635` |
| 09 | **DIVERGENCIA 09 · SEGUE ABERTO** | “Nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista” repetem a garantia que faltava. A view entrega à classificação e à montagem somente os objetos devolvidos pelo recálculo. A captura externa pode pular um colaborador com `propagar_falha=False`, e o laudo registra que a porta da c10 não consome `pendencias_apuracao`. O aval ainda deixa sem resposta como identificar na porta quem ficou sem objeto no recálculo. `x_avais.txt:2` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/ponto/services/fechamento.py:630` · `app/ponto/services/fechamento.py:1529` · `x_verif_c10_r.md:43` |
| 10 | **CONFERE · RESOLVIDO** | O aval explicita que “dia com E/S batidas e furo SO de intervalo e pagavel [...] e nao barra”. É o literal da L-033. A porta existente consulta o juiz da batida e isenta o `FURO_PARCIAL` restrito à pausa. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1274` · `app/folha/export.py:1299` |
| 11 | **DIVERGENCIA 11 · SEGUE ABERTO** | O aval manda publicar “nao sei” no dia. A L-095 manda todo leitor ler o dinheiro lavrado. Na c10, a pendência de um período fez o leitor devolver `extras_50=None` na mesma rubrica em que outro período tinha **0,5 h gravada**. O aval deixa aberta a publicação conjunta da pendência e dos **30 min decididos**. `x_avais.txt:2` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **DIVERGENCIA 12 · SEGUE ABERTO** | O dossiê exige **8 min de atraso e 4 de HE50 nas rubricas finais**. A L-093 limita a soma dos descontos a `previsto − trabalhado`, **480 − 476 = 4 min** nessa fixture. O laudo da c10 registra atraso de **4 min** no caso misto. O corte 529 escreve **5/10** e o aval não decide o resultado final desse caso. O literal de B/C que alteraria a L-093 fica [nao verificado]. `x_dossie.md:30` · `x_dossie.md:37` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_verif_c10_r.md:38` · `app/ponto/motor_calculo_v2.py:1336` |
| 13 | **DIVERGENCIA 13 · SEGUE ABERTO** | O BACKLOG vivo remete a `chamados/services/validacao.py:610` para o diagnóstico dos campos sem leitor. Essa linha contém `perg.fechar_por_admin(autor)`. A declaração sobre marcação no lote está na linha 1240, e a dos dois campos está em `regua_cct.py:74–75`. O aval não corrige o endereço. `x_backlog_linha.txt:1` · `x_avais.txt:4` · `app/chamados/services/validacao.py:610` · `app/chamados/services/validacao.py:1240` · `app/core/regua_cct.py:74` |

## Divergências novas

- **DIVERGENCIA 14 — endereço literal do adiamento.** O aval aponta `LEIS.md:195` para “adiada ate virar cadastro com trilha”. A linha 195 registra a dívida “o cadastro TipoEscala.intervalo_indenizavel decidir”. O literal do adiamento está na coluna ESTADO da L-031, na linha 79 do vivo. `x_avais.txt:2` · `x_leis_vivo.md:195` · `x_leis_vivo.md:79`
- **DIVERGENCIA 15 — “leitor existente”, overrides e pausa individual.** O aval pede “o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada [...] sozinha”. Na cópia, `periodos_do_dia` chama `intervalo_cadastrado(tipo_escala)` sem passar o dia. Esse leitor devolve um total quando encontra múltiplas pausas e, com uma só, segue para os campos gerais do template. Há também `EscalaColaborador.pausas_do_dia`, que entrega as pausas individuais pelo DNA congelado. O aval deixa a referência ao leitor indeterminada, com efeito sobre qual cadastro chega ao cálculo. `x_avais.txt:2` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:147` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:169` · `app/ponto/juiz_batida.py:367` · `app/escala/models.py:1177`
- **DIVERGENCIA 16 — alcance da trava da regra (d).** O aval diz que “dia sem julgamento” faz a porta barrar com a lista. O corte vigente dos desligados manda que o retentor devolva “conjunto vazio, a forma do isento”, e o código explicita que o desligado não retém em **nenhum dia da competência**. O aval ressalva o furo só de pausa e deixa indefinido o alcance da nova trava diante dessa outra isenção. `x_avais.txt:2` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322` · `app/folha/export.py:1332`

## Demais itens do aval

- **CONFERE — hierarquia, juiz e escritor.** O complemento vivo da L-031 sustenta “devido = cadastro” e “suprimido = devido − batido, sem tolerancia”, inclusive **60/59 → 1 min**. A cópia confirma os dois comportamentos a curar, `max(cadastro, piso)` e o zero até 10 min. O dossiê cede à lei nesse ponto. Juiz único, célula soberana e escritor único têm lastro nas L-002, L-011, L-020 e L-007. A autorização do motor continua pelo escopo da obra, cuja ordem de pouso vem depois de PAR+INTERVALO. O literal integral do 2130 fica [nao verificado]. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:69` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084` · `x_backlog_linha.txt:1`
- **CONFERE — pergunta, SDF e par curto.** A L-033 mantém a pergunta aberta, e o corte do miolo a faz nascer da lâmpada, com exceção da pausa deslizante. A L-031 SDF exige cadastro para o motor e prevê **0 min indenizado**. A lista por nome fica como leitura de homologação no aval. Para **S01:00/E01:02**, a cópia conserva o piso de **15 min** na valoração, e o teste do caso com cadastro de 60 exige **60 min indenizados**. Lista SDF e resultado integrado [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:81` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/ponto/turnos.py:520` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87`
- **CONFERE — mão única da PAR e universo do TXT.** O texto devolve à base os casos de intervalo da PAR e mantém dia do par, falta/DSR, pendência no partido e publicação sem veredito. A regra (d) mantém o colaborador no universo mesmo quando a emissão fica bloqueada. Os três números atribuídos à c36 e a devolução efetiva à base ficam [nao verificado]. `x_avais.txt:2` · `x_avais.txt:3` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122`
- **CONFERE — GUARDA_COMPETENCIA e DINHEIRO no ponto comum com FOLHA.** A linha 158 do vivo existe e limita a guarda a **09/2026**, como a cópia. O corte posterior **ESPELHO-ONLINE** manda, para exportada fora da guarda, publicar a lista ao DP no ato, sem TXT de reposição e sem DIFF prévio como porta do apply. A cópia declara `--motivo-exportada`, repassa o motivo ao recálculo e publica a diferença pela Pauta DP. A vez efetiva da c27 e o estado de exportação da competência 11 ficam [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:613` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127`
- **CONFERE — ORACULO e “Pronto em cada uma”.** A L-105 manda o produto pousar primeiro e o instrumento ter pouso próprio. A sequência verificador → DIFF sombra da 11 por empresa **2, 3 e 4** → opus é compatível com a bateria pela regra como certificado na L-114 e com o opus final da L-126. A parada por divergência fica na obra e a fila segue, conforme a L-004 e a L-117. A execução dessa sequência, a colheita de `verif_c24` e os resultados do DIFF ficam [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `x_leis_vivo.md:62` · `x_leis_vivo.md:133` · `x_leis_vivo.md:140` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` [nao verificado]

_12590 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
