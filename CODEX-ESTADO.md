# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 21:55** · publicado em **06/12/2026 21:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 21:55 · sessao 21a903168ad5 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Implementei as cinco correções da c11. O [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:1) traz a LEI-AKITA e os resultados antes e depois. Os nove testes novos produziram 18 falhas de asserção nos blobs c10. Na c11, passaram 33 testes focados e 184 no recorte ampliado, sem banco. [Registro da execução](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:3) [nao verificado]

**Mutantes executados em memória**

- **B1.** Colapsar as ocorrências de `S07:00` na grade, copiar a primeira luz na lavra ou aceitar a pausa como saída voltou a quebrar a prova da ponta. [Testes B1](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:202) [nao verificado]
- **B2.** Omitir a origem no nascimento, voltar a inferi-la pela FK ou descartá-la na projeção quebrou a emissão, a prova após `SET_NULL` simulado ou a rejunção. [Testes B2](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:513) [nao verificado]
- **B3.** Omitir a releitura sob trava voltou a carimbar a ata entregue. Retirar o adiamento do signal ou inverter a ordem das travas na regeneração quebrou os testes de ordem. [Teste da ata entregue](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67) · [Teste da regeneração](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_e4b_c5_sem_banco.py:1462) [nao verificado]
- **B4.** Restaurar o inventário c10 escondeu `S16:00` e devolveu 1/1 no indicador. Restaurar a worklist c10 voltou a tratar a luz indefinida como dia completo. [Testes B4](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:403) [nao verificado]
- **B5.** Exigir tipo nominal em toda leitura derrubou **419 para 359 minutos** e reteve o furo só de pausa. Remover a guarda do sem par lavrado liberou a ponta aberta. Na c11, só a pausa libera e a ponta aberta retém. O blob do motor permaneceu igual ao da base. [Testes B5](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_atela_pergunta_sem_par.py:604) · [Registro do blob](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:13) [nao verificado]

A migração atribui `nominal` às linhas anteriores e ficou sem execução. Origem histórica de perguntas sem par, ORM, concorrência PostgreSQL, tetos de consultas e efeitos em competências reais ficam [nao verificado]. A certificação cabe ao Code e ao opus. [Limites da verificação](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:19)

## 06/12 21:53 · sessao e76fbcc7c7df · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

Entreguei a c4 em [app/r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:1). O selo exige a linha inteira de `render()`, com espaçamento literal. Qualquer RAW descomentado que mencione o alarme antigo gera `chamada antiga`. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:45)

Na cópia, o selo sem mutação e `bash -n` deram `rc=0`. Os oito mutantes anteriores mantiveram `rc=1`. Os cinco novos passaram de `rc=0` indevido na base para `rc=1` na c4. [Matriz](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:9) · [Saída completa](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:36)

- Ao substituir a linha renderizada pela linha esperada antes da comparação, `! true &&` e `| cat` voltaram a `rc=0`. [Mutante da forma canônica](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:29)
- Ao remover a marcação do RAW antigo, `source`, `eval` e `.` voltaram a `rc=0`. [Mutante da chamada antiga](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:30)

O ambiente recusou `ptrace`. Auditoria por chamadas de sistema, produção e certificação pelo Code e pelo opus [nao verificado]. [Condições da execução](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:34)

## 06/12 21:51 · sessao d5bfb7365794 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: c12 em chamados/ (750) | onde: app/docs/RELATO.md:719

## P0 · PIRAMIDE-DOS-JUIZES · recorte c11

**Fechei as 434 pendências do recorte.** Sobre a base c10 publicada, o acumulado passa a **844 a, 327 b, 1.607 c e 1.566 sem classe**. Os três SHA-256 bateram. A conferência encontrou uma divergência na tabela por arquivo da c8, detalhada abaixo. As 434 decisões desta volta foram verificadas contra o manifesto nominal da c5. `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/core/medida_turno_do_par.py:231`, `app/escala/alimentacao.py:373`, `app/core/busca.py:42`

O texto desta resposta é o `r.md`, entregue em modo somente leitura. A identidade Git da cópia com o hash informado fica [nao verificado].

### Reprodução da base

Executei o predicado e os manifestos da seção 5 da c4 e da extensão da c5 em memória, com `python3 -B -` por stdin. Usei `ARVORES` para o identificador raspado `[nome]`. A execução confirmou **796 Python e 4.344 chaves únicas** `(arquivo, linha, coluna AST, símbolo qualificado)`. `p0_c5.md:15`, `p0_c5.md:17`, `app/core/medida_turno_do_par.py:231`, `app/core/juizes.py:190`

| TSV | SHA-256 calculado, igual ao publicado | [nao verificado]
|---|---|
| Contagem por arquivo | `2a4c04e97253d2c0647d0518907872b5155ed7e3b50fb574a0a6a964c1d478a9` · `p0_c5.md:15` |
| Nominal c4 | `2138622ace2222370b81619a998b740020bba4536332e604b8b93d7df2016d00` · `p0_c5.md:15` |
| Nominal c5 | `c481e567265f05adebc725dded06d89759ffe6eaa7bbac9c6be91284630250f3` · `p0_c5.md:15` |

**Divergência histórica.** A soma das 135 linhas de `ponto/` no anexo c8 dá **386 a, 8 b, 291 c e 89 pendentes**, total **774**. O manifesto c5 dá **767** pendentes nesse módulo. O delta publicado e usado no acumulado c8 é **390 a, 8 b e 280 c**, que, com os 89 pendentes, soma **767**. Em `folha/`, as 14 linhas do anexo fecham **11 a, 12 b e 9 c**, e cada total por arquivo bate com o manifesto. `p0_c5.md:23`, `p0_c5.md:24`, `app/docs/RELATO.md:684`, `app/docs/RELATO.md:719`

| Arquivo com diferença em `ponto/` | Total na linha do anexo c8 | Pendentes no nominal c5 |
|---|---:|---:|
| `app/ponto/services/efeito_ausencia.py:28` | 2 | 1 |
| `app/ponto/services/entrada_sincronizada.py:19` | 2 | 1 |
| `app/ponto/services/gestao_he.py:69` | 5 | 3 |
| `app/ponto/services/passivo_s84.py:50` | 2 | 3 |
| `app/ponto/services/pautas_dos_deslogados.py:31` | 4 | 3 |
| `app/ponto/services/vigia_de_hora.py:34` | 4 | 3 |
| `app/ponto/utils.py:9` | 7 | 5 |

Apliquei os **deltas agregados publicados** da c8 à c5 reproduzida. Para a c10, conferi as **89 coordenadas distintas** da tabela c8 contra o pendente c5 e confirmei que são exatamente as 89 decisões `19 a / 66 b / 4 c` do anexo c10. Assim, o **acumulado publicado** da c10 se recompõe por aritmética e pelas chaves dos 89. A distribuição nominal integral `a/b/c` da c8, diante da divergência acima, fica [nao verificado]. `p0_c5.md:23`, `p0_c5.md:24`, `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/ponto/calculador/periodo.py:370`, `app/ponto/views.py:1795`

### Acumulado e prova de cobertura

| Recorte | a | b | c | Sem classe | Total | Âncora |
|---|---:|---:|---:|---:|---:|---|
| c5 reproduzida | 319 | 59 | 1.167 | 2.799 | 4.344 | `app/docs/RELATO.md:684` |
| c8 com os deltas publicados | 720 | 79 | 1.456 | 2.089 | 4.344 | `app/docs/RELATO.md:719` |
| c10 com as 89 decisões conferidas | 739 | 145 | 1.460 | 2.000 | 4.344 | `app/docs/RELATO.md:748` |
| Delta `escala/` | +68 | +139 | +51 | −258 | 0 | `p0_c5.md:25`, manifesto abaixo |
| Delta `core/` | +37 | +43 | +96 | −176 | 0 | `p0_c5.md:27`, manifesto abaixo |
| **Acumulado desta volta** | **844** | **327** | **1.607** | **1.566** | **4.344** | `app/docs/RELATO.md:748`, manifesto abaixo |

O conjunto das decisões é igual ao dos pendentes nominais em `escala/` e `core/`, com uma decisão por chave em **35 + 33 arquivos**. `68 + 139 + 51 = 258`, `37 + 43 + 96 = 176` e `105 + 182 + 147 = 434`. A partição acumulada fecha **`844 + 327 + 1.607 + 1.566 = 4.344`**. `p0_c5.md:25`, `p0_c5.md:27`, `app/core/medida_turno_do_par.py:231`, `app/docs/RELATO.md:748`

| Módulo | Saldo | Fonte |
|---|---:|---|
| `chamados/` | **750** | `p0_c5.md:26`, `app/docs/RELATO.md:748` |
| `api/` | 148 | `p0_c5.md:29` |
| `colaboradores/` | 228 | `p0_c5.md:30` |
| `comunicados/` | 20 | `p0_c5.md:31` |
| `config/` | 22 | `p0_c5.md:32` |
| `ferias/` | 93 | `p0_c5.md:33` |
| `holerite/` | 100 | `p0_c5.md:34` |
| `inteligencia/` | 23 | `p0_c5.md:35` |
| `pautas/` | 55 | `p0_c5.md:36` |
| `relatorios/` | 113 | `p0_c5.md:37` |
| `tenants/` | 7 | `p0_c5.md:38` |
| `tools/` | 2 | `p0_c5.md:39` |
| Direto em `app/` | 5 | `p0_c5.md:40` |
| `escala/` | 0 | `p0_c5.md:25`, manifesto abaixo |
| `core/` | 0 | `p0_c5.md:27`, manifesto abaixo |
| `ponto/` | 0 | `app/docs/RELATO.md:748` |
| `folha/` | 0 | `p0_c5.md:24`, `app/docs/RELATO.md:719` |
| **Total** | **1.566** | `p0_c5.md:25` a `p0_c5.md:41`, `app/docs/RELATO.md:748` |

### Manifesto das 434 decisões

Usei `a` para faces e delegações de pergunta já inventariada, `b` para decisão própria com universo, resposta ou efeito distinto e `c` para carga, formato, instrumentação, consulta ou execução mecânica. Por exemplo, `feriado_vira_folga` ficou em `a` por ser insumo explícito do predicado F2, e `_num` ficou em `c` por aplicar a conversão e o padrão passado pelo chamador. A comparação com as linhas integrais de c1–c3 fica [nao verificado]. `app/docs/PROMPTS.md:3602`, `app/core/juizes.py:321`, `app/ponto/precedencia.py:369`, `app/escala/models.py:1384`, `app/core/views_config.py:275`

As três colunas abaixo são as linhas de `a`, `b` e `c`, na ordem, sob o diretório indicado. `M/` abrevia `management/commands/` e `S/` abrevia `services/`. As linhas `b` também aparecem nas fichas, com **182 faces em 108 perguntas agrupadas**. `p0_c5.md:25`, `p0_c5.md:27`, `app/escala/alimentacao.py:373`, `app/core/busca.py:63`

```text
app/escala/                              a | b | c
alimentacao.py                           -|373|-
detector_proposta.py                     -|58,115,156|151
folgas.py                                238,387,422,444,578|6,18,43,59,83,94,179,251,263,318,364,491,520,611,620,654,694,714,777|124,145
M/ajustar_escalas_auto.py                -|31|-
M/corrigir_vinculo_vigencia.py            -|45|-
M/desfazer_corroboracao_regua.py          20|-|-
M/fechar_avisos_regua_na_lista.py         -|24|-
M/lavrar_foto_folgas.py                   90|59,101,144|-
M/propostas_de_escala.py                  -|27|-
models.py                                224,326,578,816,1146,1263,1384|233,243,262,281,347,667,707,806,905,1177,1252,1635|417,724,931
orfa_classe.py                            19,53|-|48
proposta_pdf.py                           27|-|-
regua_defesa.py                          36,329,348,445,557|16,118,246,291,398,462,501,506,591,602,623,637,644,650,680,700,733|113,425
S/agenda.py                              -|11|-
S/cadastro_realidade.py                  205,354,611,813,1180,1245,1270|139,269,500,643,736,886,907,1234|185,247,329,830,931
S/cadastro_tipo.py                       376|63,74,118,143,334,362|425
S/escala_auto.py                         -|61,72,76,163|47,51
S/escala_auto_executor.py                -|24,61,87,118,155|39,43,52
S/escala_certa.py                        49|19|-
S/fase_12x36.py                          113,245|27,54,117,151|-
S/fase_na_tela.py                        40,216|28,50,98,125,168|-
S/furos_diarios.py                       12,123,167|25,60,247|-
S/impacto_troca.py                       16|22|-
S/leitor_celula.py                       71|85|14,63,114,160
S/meio_periodo.py                        44|-|60,67,120
S/pausa.py                               52|29|20
S/propositor.py                          106,264,597,617|121,136,145,162,200,211,235,246,280,288,308,382,656,668,693,705,730|158,285,378,638,723
S/regua_na_lista.py                       -|-|22
S/semana_do_posto.py                      59,90,168|126,182|51,82,219
S/vinculos_inconsistentes.py              -|-|16
servico_jornada.py                       69,97,495,558|220,513|117,167,263
signals.py                               186|35,87,156|19
utils.py                                 27,111,216,502,511,552,932,1044,1212,1696,2225|173,437,477,694,851,1258,1389,1441,1709,2234,2338,2464|257,954,1024,1131,1490
views.py                                 259,471,479|159,379|14,144,319
views_plano_folgas.py                     -|134,181|115

app/core/                                a | b | c
busca.py                                 -|63,93,116|42,48,59,86,152,159,172,180,190,207
canal.py                                 -|19|33
cell.py                                  -|-|7
context_processors.py                    59,131|-|5,102,116,194
credenciais.py                           -|126|84,100,150,196
erros.py                                 -|-|33,58
ia_acoes.py                              -|66|-
intake.py                                -|191,219,280,315,327,359,389,411,451,475|213,348,365,376
intake_conversa.py                       -|29|34,55,62,70,90
live_cell.py                             -|-|18
M/alarme_arvore.py                        -|-|27
M/alarme_esteira.py                       -|-|26
M/cron_quebrado.py                        -|-|21
M/lavrar_badge_navbar.py                  -|-|23
M/lavrar_placar_situacional.py            -|-|41,63
M/replay_credenciais.py                   -|-|46
M/semear_aplicacao_convencao.py           48|-|-
media_protegida.py                       -|-|7
middleware.py                            -|-|24,76,111,131,165,207,253,291
models.py                                -|76|-
placar_leitura.py                        -|-|28,37
respostas.py                             51|-|38,73,115,173
S/crons_quebrados.py                      -|-|24,51,57,76
S/painel_op.py                           27,38,142,313|-|-
signals.py                               29|-|15,47,73
templatetags/hasner_filters.py            -|-|164,181
utils.py                                 -|-|45,67
validacao.py                             -|-|36,46,62
views.py                                 42,118,277,339,476,625,753,1046,1077,1106,1123,1153,1264|-|79,89,447,532,537,564,593,690,903,932,958,972,1222
views_config.py                          156,390|41,127,261|185,275
views_ia.py                              154,172,598,680,721,766,801,846,936,957,983,1009|97,103,124,231,250,270,287,308,342,433,497,528,574,652,871|32,45,64,191,226,382,399,419
views_quadro.py                          -|-|13
views_usuarios.py                        309|44,70,191,239,262,324,356|93,139,148,217
```

### Fichas das novas `b`

Os caminhos começam em `app/`. Nas fichas `ES`, `S/` e `M/` partem de `escala/`. `J` é `core/juizes.py`. Na coluna **JUIZES?**, `—` indica ausência de entrada própria pelo destino exato. A referência ao lado indica juiz ou pergunta vizinha. `NV` significa **[nao verificado]**. O tamanho conta sítios confirmados ou indica rotas, comandos e sinais quando esse é o despacho. As cadeias nas fichas com dinheiro **Sim** são os leitores confirmados no recorte estático. `app/core/juizes.py:190`, `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:79`

#### Escala · modelos, grade e atos

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho |
|---|---|---|---|---|---|---|---|---|---|---|
| ES01 | Quais dias previstos entram no motor do espelho? | Escala | C2 | `escala/alimentacao.py:373` | — · `J:192,1341` | C0–2, união das fatias com piso e exclusão de suprimidos `:400–411` | `ponto/services/espelho.py:1106,1152` → `ponto/motor_calculo_v2.py:2891,3771` | `ponto/services/fechamento.py:940,951` | Sim, conferência `ponto/services/espelho.py:1234` | 1 operacional e 3 no diff |
| ES02 | Quando o cadastro declara pausa fixa ou suprime seus marcos? | Escala | C1 | `escala/models.py:233,243` | — · `J:223` | C0, par completo e supressão pelo modo duração `:236–250` | `escala/models.py:306,335,791`, `ponto/management/commands/gerar_celulas.py:111` | Rótulo `escala/models.py:554`, leituras `escala/utils.py:284,1485,1766,2185` | Sim, DNA e regeneração `S/cadastro_tipo.py:325,353` | 1 e ≥6 por face |
| ES03 | Quais pares de pausa o template e o dia declaram? | Escala | C2 | `escala/models.py:262,281,1177` | — · `J:223` | C0/C1, par completo, override e prioridade do DNA `:275–279,304–308,1200–1219` | `escala/utils.py:271,736,1738,2432`, `ponto/services/cartorio.py:2105`, `ponto/juiz_batida.py:132` | Primeira pausa `escala/models.py:1174` → `ponto/turnos.py:777`; HTML `templates/escala/wizard_tipo_escala.html:104,105` | Sim, previsto líquido `escala/utils.py:2446–2461` | ≥8 sítios |
| ES04 | Quais combinações de hierarquia, ciclo e base são válidas? | Escala | C2 | `escala/models.py:347` | — · `J:226,230` | C0/C1, coerência entre base, cruzamento e pai `:358–384` | `escala/models.py:798` → `S/cadastro_tipo.py:309,325,353` | Seleção do motor `ponto/motor_calculo_v2.py:3928` | Sim, guarda de alteração do template | 1 despacho `full_clean`, 1 entrada wizard |
| ES05 | Qual mapa de horários por dia da semana pode ser gravado? | Escala | C1 | `escala/models.py:667` | — · `J:223` | C0, chave de 0 a 6, entrada/saída, par de intervalo e piso `:674–705` | `escala/models.py:351,798`, `S/cadastro_tipo.py:309,325,353` | Formulário `templates/escala/wizard_tipo_escala.html:20,481` | Sim, guarda da escrita com regeneração | 1 chamada e 1 HTML |
| ES06 | Quando a falta da lista de dias invalida o ciclo semanal? | Escala | C1 | `escala/models.py:707` | — · `J:192` | C0, ciclo semanal exige dias `:712` | `escala/models.py:350,798` → `S/cadastro_tipo.py:309,325,353` | Fallback de leitura `escala/models.py:816`, campo `templates/escala/wizard_tipo_escala.html:21` | Sim, guarda da escrita | 1 chamada e 1 HTML |
| ES07 | De qual nível se herda o valor efetivo de um campo? | Escala | C1 | `escala/models.py:806` | — | C0, vazio, zero ou `None` sobem ao pai `:811–814` | Autorreferência `escala/models.py:814` | NV | NV | 1 autorreferência, externo NV |
| ES08 | Com que flag de trabalho em feriado nasce o vínculo? | Feriado | C1 | `escala/models.py:905` | — · `J:196,322` | C0/C1, cargo administrativo, posto explícito e padrão comercial `:919–928` | `colaboradores/services/vinculo.py:298`, `colaboradores/services/feriado_do_posto.py:203`, `colaboradores/management/commands/sincronizar_feriado_admin.py:62` | Leitura do dia `escala/models.py:1380` | Sim, regime da rubrica `ponto/calculador/regras.py:430` | 3/3 diretos |
| ES09 | Quando a folga 6×1 está indefinida no mês? | Folga | C1 | `escala/models.py:1252` | — · `J:192,212` | C0, 6×1 sem folga fixa nem foto `:1257–1261` | `escala/folgas.py:248,257`, `ponto/supra_juiz.py:214`, `ponto/management/commands/detectar_ausencias.py:145,188,659,750`, `chamados/services/limbo_folgas.py:200,322` | Diagnóstico `escala/regua_defesa.py:145,176` | Sim, julgamento/relavra e retenção `ponto/portas/celula.py:396`, `folha/export.py:1424` | ≥9 sítios |
| ES10 | Qual veredito vence entre os códigos da célula? | Célula | C2 | `escala/models.py:1635` | — · `J:207` | C1/C2, precedência de vocabulário, vazio concorde `:1637–1643` | `ponto/portas/celula.py:1147`, `ponto/services/cartorio.py:1384` | Veredito explícito no ramo `ponto/portas/celula.py:1147` | Sim, lavra → retenção `ponto/portas/celula.py:1258`, `folha/export.py:1424` | 2/2 |
| ES11 | Quando turno noturno completo afasta furo no dia civil? | Turno | C2 | `escala/servico_jornada.py:220` | — · `J:200,216,226,251` | C0/C1, previsão cruzada, fechamento e dia inicial ou seguinte `:236–260` | `escala/servico_jornada.py:364,566` → `ponto/services/triagem_batida.py:669,741–748` | `api/views.py:389`, `api/views_core.py:373` | Sim, indireto pelo crivo da disputa e retenção `chamados/services/disputa_emissao.py:288,820`, `chamados/signals.py:228`, `folha/export.py:1424` | 1/1 direto |
| ES12 | Que procedência o saldo E/S e a escala dão à disputa? | Chamado | C2 | `escala/servico_jornada.py:513` | — · `J:192,216` | C0/C1, saldo do tipo gravado e fallback trabalho/folga/ambiguidade `:531–555` | Ensaio `M/hub_smoke.py:130` | Furo `escala/servico_jornada.py:280` | Uso financeiro NV | 0 nominal produtivo localizado |
| ES13 | Quando uma entrada é abertura no diagnóstico de fantasma? | Turno | C2 | `escala/utils.py:173` | — · `J:219,223` | C0/C1, compara distância circular à entrada e volta `:179–204` | `ponto/management/commands/reconciliar_fantasmas.py:108,205` | A decisão de fechar usa núcleo e catálogo `:245–258` | Não no diagnóstico localizado | 1/1 |
| ES14 | Quando os papéis de turno são explícitos ou inferidos? | Turno | C2 | `escala/utils.py:437,477,1709` | — · `J:216,222,224` | C0–2, fechamento único ou sequência E/S alternada na janela `:445–474,484–499,1714–1717` | `escala/utils.py:615,617,632,1823` → `ponto/services/cartorio.py:1275,1283` | Alinhamento posicional `escala/utils.py:647–655` | Sim, grade → retenção `folha/export.py:1424` | ≥3 sítios diretos |
| ES15 | Quais marcas repetidas saem antes do alinhamento? | Batida | C2 | `escala/utils.py:694,1441` | — · `J:222` | C0/C1, última aceita do mesmo tipo e distância <10 min `:709–717,1445–1451` | `escala/utils.py:1095,1453,1602` → `ponto/services/cartorio.py:1275` | Dedup na gravação com outra janela `ponto/services/triagem_batida.py:664` | Sim, insumo da retenção `folha/export.py:1424` | 1 e 2 sítios |
| ES16 | Que marcos e status a grade publica para o isento? | Isenção | C2 | `escala/utils.py:851` | — · NT1, `J:207,223` | C1/C2, neutraliza falta/pontualidade e exige trabalho com célula conhecida para isenção de dia `:884–929` | `escala/utils.py:949`, `S/leitor_celula.py:299`, `ponto/status_dia.py:182`, `ponto/services/espelho.py:865` | Isenção direta do TXT `folha/export.py:435,1328`, HTML `templates/ponto/espelho.html:157,201,233` | Sim, grade avaliada no cartório e na retenção `ponto/services/cartorio.py:1275`, `folha/export.py:1424` | 2/2 diretos |
| ES17 | Como ausência ou justificativa aprovada muda o protesto da grade? | Ausência | C2 | `escala/utils.py:1258` | — · `J:194,198,264,276,279` | C0–2, falta preserva folga, parcial dispensa marcos internos, justificada pode limpar furo `:1294–1371` | `escala/utils.py:839,1087,1976` → `ponto/services/cartorio.py:1336,1346` | Recomposição da ata `S/leitor_celula.py:512` | Sim, insumos de retenção `folha/export.py:1424` | 3/1 diretos |
| ES18 | Que linha da grade recebe turno e ocorrências? | Escala | C2 | `escala/utils.py:1389` | — · `J:192,216,222,1341` | C0–2, vigência, consumo compartilhado e pré-busca do intermitente `:1425–1454,1592–1629,1719–1830` | `escala/utils.py:2228`, `ponto/management/commands/detectar_par_relampago.py:89`, `ponto/services/cartorio.py:1275` | Via anterior `escala/utils.py:1044` | Sim, lavra/retém `folha/export.py:1424` | 2/2 diretos, mais despacho |
| ES19 | Quando uma troca ou reaproveitamento invalida a âncora antiga? | Escala | C2 | `escala/utils.py:2234` | — · NE2, `J:1341` | C0/C1, preserva explícita e invalida anterior incoerente `:2244–2264` | `colaboradores/services/vinculo.py:312,331,341,997–1005` | Teto futuro de NE2 `escala/models.py:949` | Sim, regenera grade e mensal `ponto/portas/celula.py:553` | 1/1 direto |
| ES20 | Quanto de pausa prevista o teto e a supressão recebem de volta? | HE | C2 | `escala/utils.py:2338` | — · `J:192,193,223` | C0–2, primeiro par válido `:2349–2368` | `ponto/motor_calculo_v2.py:1499`, `ponto/calculador/periodo.py:516`, `ponto/calculador/alimentacao.py:605`, `ponto/services/espelho.py:1194`, `folha/porta_export.py:600` | O previsto desconta também pausas adicionais válidas `escala/utils.py:2446–2461` | Sim, teto/conferência `ponto/calculador/regras.py:869`, `folha/porta_export.py:600` | 5/5 |
| ES21 | Que janela recorta a grade viva para tela, PDF e folha? | Escala/folha | C3 | `escala/utils.p

[truncado em 20000 de 57176 caracteres]

## 06/12 21:49 · sessao bca632e297f4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Cura entregue na cópia. O agendamento consulta `competencia_entregue` sob as travas Empresa → Colaborador, antes da invalidação e da lavra. O RED c1, o escritor único e `GUARDA_COMPETENCIA` foram conferidos contra o HEAD. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:3)

**168 testes sem banco passaram.** Compilei 23 arquivos Python em memória. Seis mutantes falharam por asserção ao retirar o disparo do desfazer, do wizard, do cadastro ou da exclusão de feriado, a consulta à entrega ou a proteção herdada pela cascata. [Resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:25) [nao verificado]

Para regime, régua e aplicação, usei todas as competências já materializadas nas empresas candidatas, inclusive quando a aplicação é por praça. O relatório descreve esse recorte, os demais mutantes por sítio e os testes esperados para cada um. [Recorte e matriz](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:23) [nao verificado]

A suíte Django e os mutantes de persistência seguem **[nao verificado]: sessão roda**. As labels estão na entrega para certificação pelo Code e verificação pelo Opus. [Labels](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:60) [nao verificado]

## 06/12 21:47 · sessao f3c5e58cb4dc · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Bloqueia 2.** O texto operacional da L-114 está pronto para o Opus, e a bateria Django parou antes da coleta por falta de `django.core`. Em memória, os nove testes focais deram dez falhas de assertiva na base `f80e61790`, contando as duas portas do motor. Com a correção, passaram os 55 testes dos três módulos focais. [Relato da obra](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:1)

1. **L-032.** `565/0 → 505/60`. Grade e ata mostram 505 min. No vizinho de 450 min com 510 previstos, o mapa produz 60 min de abono e passa ao Fechamento e ao DiaPago. O mutante que procura só janelas pendentes volta a `565/0`. [Prova por leitor](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:7)
2. **L-084.** Histórico e duas portas do motor dão 0 min, com separação `780 > 732`. Descartar o DNA no teto de duas pausas devolve 780 min nas portas do motor. [Prova do teto](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:21)
3. **Corte do ato.** Espelho, dono e C9 usam os vínculos da mesma carga. A grade com `GRADE_POR_TURNO=False` usa as mesmas batidas. Os mutantes restauram as releituras avulsas ou a chamada da lista como função. [Provas do corte](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:27)
4. **L-114.** A linha exata está no relato. A substituição passou em memória, e restaurar a descrição antiga reproduziu o RED. [Texto para o Opus](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:35) [nao verificado]
5. **Lei 1.** A rodada `0/0` preserva o ponto `5/10` e sua data. O CSV vazio carimba a versão no cabeçalho. Aceitar a rodada vazia, gravar seu ponto ou omitir o carimbo derruba as respectivas assertivas. [Provas da série](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:46)
6. **Dono propagado.** Pelo caminho do espelho, col922 deu `577 × 402`, **BATIDA**, origem 28/10. Col1010 deu `982 × 687`, **BATIDA**, origem 04/11. Omitir o sinal da origem, suprimir a propagação no juiz ou retirar a projeção do turno próprio derruba as provas correspondentes. [Provas dos dois casos](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:52)

O relato registra o comando Django com os **594 rótulos** selecionados e o resultado `rc 1`. Certificação e impacto em produção [nao verificado]. [Comando e resultado](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:65)

## 06/12 21:43 · sessao 8c709ece7b66 · PAR-PELO-TURNO · construtor · origem=Code

A falha estava na **fixture da classe 19**. O `bulk_create` inseria as batidas sem acionar o Cartório. Sem a ata, o espelho recebia uma grade vazia e descartava o relato de 300 minutos antes de entregá-lo à Gestão. [Fixture:473](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/tests/test_par_pelo_turno_matriz.py:473) · [Leitor da ata:460](/home/ronald/wt-codex-par-pelo-turno-191435/app/escala/services/leitor_celula.py:460) · [Janela de HE:372](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/janela_he.py:372)

A fixture agora chama a porta real `julgar_celula` antes de `apurar`. A alteração ficou restrita à preparação do teste. As asserções originais foram preservadas. [Matriz:692](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/tests/test_par_pelo_turno_matriz.py:692) · [Laudo:9](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:9) [nao verificado]

No recorte em memória, a ata produziu `sem_decisao=300` e `nao=300`. O **mutante** remove a chamada `julgar_celula`. Sem a ata, o recorte voltou às duas listas vazias. A suíte da c6 e o mutante com banco ficam **[nao verificado]**, a cargo do Code e do opus verificador. [r.md:13](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:13) [nao verificado]

## 06/12 21:43 · sessao 8b53e79644e1 · - · - · origem=Ronald (tmux)

Decidi 187 candidatos de `escala/` em 29 arquivos, com **43 a, 108 b e 36 c**. O manifesto e as fichas cobrem as 108 b por coordenada única. O recorte nominal coincide com o saldo c5 reconstruído pelo agente principal. `p0_c5.md:25`, `app/escala/folgas.py:6`, `app/escala/services/propositor.py:730`, `app/escala/signals.py:186`

A cobertura dos leitores financeiros é estática e parcial. A busca literal de campos selecionados percorreu 284 HTML e 15 JS. Despacho adicional, ramo tomado e impacto em produção ficam [nao verificado]. `app/docs/MAPA.md:79`, `app/docs/MAPA.md:80`, `app/templates/escala/plano_folgas.html:173`, `app/templates/chamados/partials/modal_fio.html:52`

O piso efetivo da sugestão de âncora é **seis dias** e a documentação da função informa **oito**. `app/escala/services/fase_12x36.py:23`, `app/escala/services/fase_12x36.py:40`, `app/escala/services/fase_12x36.py:49`

## 06/12 21:42 · sessao 20b589a28b9f · - · - · origem=Ronald (tmux)

`core/` fechado em **37 a, 43 b, 96 c e zero sem classe**. A conferência encontrou **176 coordenadas distintas em 33 arquivos**, com uma definição AST por coordenada. O manifesto enviado ao agente principal abrange as 176 decisões. `app/core/busca.py:42`, `app/core/views_usuarios.py:356`, `p0_c5.md:27`

As **43 funções b** correspondem a **28 perguntas**. Em **24** há caminho estático para escrita, guarda ou conferência financeira. Os demais casos são sugestões de nomes, disponibilidade de push, seleção de período de férias sem chamador nominal e a ficha de credenciais administrativas. As fichas enviadas trazem as colunas da c2 e as coordenadas de leitores confirmados. `app/core/busca.py:93`, `app/core/canal.py:19`, `app/core/views_ia.py:270`, `app/core/views_usuarios.py:324`, `app/core/models.py:76`, `app/folha/views.py:106`

A cobertura dos leitores é estática e parcial. O recorte web contém 284 HTML e 15 JS. Despachos externos, equivalência integral com as perguntas de c1–c3 e efeitos em produção ficam [nao verificado]. `app/docs/MAPA.md:75`, `app/docs/MAPA.md:79`, `app/core/views_ia.py:920`

## 06/12 21:41 · sessao 3d29034fe5cb · - · - · origem=Ronald (tmux)

Classifiquei as 71 coordenadas do recorte nominal de `escala/` em **25 a, 31 b e 15 c**. Validei por AST uma decisão por coordenada. As 31 faces `b` correspondem a 24 perguntas, com colunas da c2 e leitores financeiros encaminhados à consolidação. `app/escala/alimentacao.py:373`, `app/escala/models.py:224`, `app/escala/servico_jornada.py:69`, `app/escala/utils.py:27`, `app/escala/views.py:14`, `app/escala/views_plano_folgas.py:115`

`feriado_vira_folga` ficou em **a**. O juiz de F2 usa a função como predicado explícito. `app/escala/models.py:1384`, `app/core/juizes.py:171`, `app/core/juizes.py:321`, `app/ponto/precedencia.py:369`

A leitura estática mostrou dois recortes para as pausas. O teto recebe a duração do primeiro par e o previsto líquido pode descontar todos os pares. Ocorrência, frequência e efeito financeiro em produção ficam [nao verificado]. `app/escala/utils.py:2359`, `app/escala/utils.py:2446`, `app/ponto/calculador/regras.py:869`, `app/folha/porta_export.py:600`

## 06/12 21:38 · sessao feecc101ca41 · - · - · origem=Ronald (tmux)

Reproduzi as perdas em B1 e B5 sem banco, usando as funções da cópia. A grade c10 repetiu o estado da saída na pausa e na ponta. Com a ponta apagada, ambas ficaram apagadas. Com a ponta às 07:14, ambas receberam 07:14. A testemunha precisa conferir as duas luzes, incluindo a pausa às 07:00. [app/escala/utils.py:810, app/ponto/services/cartorio.py:672]

Na sonda de dinheiro, a c10 deu **359 min**, reteve o furo só de pausa e reteve a ponta aberta. Remover em memória a rejeição geral por tipo nominal devolveu **419 min**, liberou a pausa e manteve `espelho_furo` para a ponta aberta. A conferência estrita continua cabendo à prova de sem par. [app/ponto/juiz_batida.py:287, app/ponto/services/lastro.py:162, app/ponto/motor_calculo_v2.py:664, app/folha/export.py:1272]

O cartório ainda tem um consumidor que agrega a luz da pausa à da ponta por tipo e hora ao calcular `tem_saida`. A existência de atas com essa colisão em produção fica [nao verificado]. [app/ponto/services/cartorio.py:877, app/ponto/services/cartorio.py:2151]

## 06/12 21:37 · sessao a7dcb00840fd · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir `!` em pipelines e `source` na leitura do RAW, depois repetir a matriz | onde: bin/tests/test_alarme_vigia_a_sessao.sh:189

A c3 cura **os dois bloqueios exatos da c2** no hash `432c41ab20fa3e37de9f17274cde364cfb8a703d`. Repeti os casos na cópia e reverti cada regra isoladamente em memória. Dois outros mutantes ainda dão verde indevido. [fixture_alarme_crons.py:28](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:28) [test_alarme_vigia_a_sessao.sh:181](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:181)

| Bloqueio da c2 | Testemunha na c3 | Mutante que morde |
|---|---|---|
| `exit 0;` antes do alarme | `saida_antes` passou de `rc=0` na c2 para `rc=1`, **alarme ausente**. | Removi o corte da rota que executou `exit`. `saida_antes` voltou a `rc=0` e `antiga_env` continuou em `rc=1`. [Fixture:28](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:28) [Selo:200](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:200) | [nao verificado]
| Script velho via `env bash -e` | `antiga_env` passou de `rc=0` na c2 para `rc=1`, **chamada antiga**. | Removi o laço que abre o comando encapsulado por `env`. `antiga_env` voltou a `rc=0` e `saida_antes` continuou em `rc=1`. [Fixture:29](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:29) [Selo:165](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:165) | [nao verificado]

**Vermelhos preservados.** Declaração removida, comentário Python, horário `#*/20` e `false &&` deram `rc=1` por alarme ausente. `bash -n` e `bash -o noexec` antes do alarme deram o mesmo diagnóstico. O script velho via `bash` ou `bash -e` deu `rc=1` por chamada antiga. [Fixture:21](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:21) [Selo:61](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:61) [Selo:214](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:214) [Selo:235](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:235)

**Contraexemplos confirmados em memória**

1. `! true && …/bin/alarme_sessao_ociosa.py --push` como única entrada da sessão deu **`rc=0` indevido**. No `bash -c`, o teste com marcador inofensivo deu `rc=1` e saída vazia. O leitor trata `!` como nome de comando de resultado desconhecido, então aceita a rota à direita de `&&`. [cron_run.sh:11](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/cron_run.sh:11) [Selo:144](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:144) [Selo:189](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:189) [nao verificado]
2. Manter a sessão e acrescentar `source …/bin/alarme_sem_fatia.sh` deu **`rc=0` indevido**. No `bash -c`, `source` executou o marcador inofensivo fornecido por `/dev/stdin`. O leitor registra `source` e perde o caminho do script que ele carrega. [cron_run.sh:11](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/cron_run.sh:11) [Selo:163](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:163) [Selo:237](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:237)

**Verde sem crontab real.** Com ambiente limpo, `TMPDIR=/dev/null` e uma função `crontab` que retorna `125`, a base `c7f51db7a` deu `rc=1` e a c3 sem mutação deu `rc=0`. A c3 lê `app/config/crons.py` da cópia e chama seu `render()` sobre o recorte RAW dos dois alarmes. O `render()` integral da cópia deu `CronNaoCabe` para `sombra.sh`, com início calculado em `03:56` e piso `04:05`. Execução da bateria dentro do `bwrap`, crontab instalado e produção [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:31` em `c7f51db7a`. [Selo:223](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:223) [crons.py:271](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/config/crons.py:271) [suite_impacto_host.sh:47](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/suite_impacto_host.sh:47)

**Quem mais lê.** A suíte de impacto e a régua executam o selo pelo glob `test_*.sh`. O atalho de carimbo da régua pode sair antes do glob. O pre-push chama outros selos explicitamente e consulta o carimbo para decidir se roda o arsenal. A busca literal nos selos versionados encontrou os nomes dos dois arquivos da obra apenas no próprio selo e na docstring da fixture, que fica fora do glob. [suite_impacto_host.sh:7](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/suite_impacto_host.sh:7) [regua.sh:84](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/regua.sh:84) [regua.sh:138](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/regua.sh:138) [pre-push.sh:14](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/pre-push.sh:14) [pre-push.sh:65](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/pre-push.sh:65) [Fixture:1](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/fixture_alarme_crons.py:1) [nao verificado]

**Pétrea.** Apliquei o juiz do wrapper aos caminhos e aos textos da base e da cópia. O selo e a fixture ficam fora da lista fechada. O diff da c3 e a simulação de merge da obra contêm só esses dois arquivos, fora de `crons.py`, `.claude/` e `.git*`. As 12 exclusões de `RELATO.md` no diff direto vêm dos commits do lado de `c7f51db7a`. Outros selos nomeiam `RELATO.md`, como `test_acorda.sh`. `app/docs/RELATO.md:724` em `c7f51db7a`. [codex_pergunta.sh:283](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/codex_pergunta.sh:283) [codex_pergunta.sh:297](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/codex_pergunta.sh:297) [codex_pergunta.sh:347](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/codex_pergunta.sh:347) [test_acorda.sh:279](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_acorda.sh:279)

## 06/12 21:37 · sessao 4e670b426792 · - · - · origem=Ronald (tmux)

A proteção de B3 já relê o lote sob a trava da Empresa. As portas unitária e de vínculo não pedem essa releitura, e a unitária usa a instância antiga também no teto do dia corrente. [app/ponto/services/cartorio.py:1048, app/ponto/services/cartorio.py:1061, app/ponto/services/cartorio.py:2361, app/ponto/services/cartorio.py:2380, app/escala/regua_defesa.py:690]

O harness existente permite reproduzir o defeito com ata entregue, cópia antiga, spy da entrega e trilha de escrita. A execução em memória da suíte de lote antes do novo RED deu 5 verdes. [app/ponto/tests/test_atela_pergunta_sem_par_lote.py:66, app/ponto/tests/test_e4b_c5_sem_banco.py:1234]

O `post_save` do chamado pode entrar no unitário com a trava do Colaborador já adquirida. A ordem da trava precisa ser considerada ao ampliar a releitura protegida. Concorrência com PostgreSQL [nao verificado]. [app/chamados/models.py:294, app/chamados/signals.py:222, app/folha/export.py:599]

## 06/12 21:37 · sessao 91c33d4332e5 · - · - · origem=Ronald (tmux)

B2 deve gravar a origem na emissão a partir do marco validado na ata. A porta existente já encaminha campos ao `save(force_insert=True)`. O leitor e a projeção da rejunção podem usar o dado gravado após `SET_NULL`. [app/chamados/services/disputa_emissao.py:1115, app/chamados/services/disputa_emissao.py:1205, app/chamados/models.py:3542, app/chamados/juizes.py:1052, app/chamados/rejuncao.py:146]

A sonda sem banco executou o repasse e o helper reais na c10. A chamada a `PerguntaDisputa.abrir` recebeu motivo, destino e dia, e a asserção pela origem do marco falhou. Os quatro testes existentes de `MarcoProjetadoTest` passaram na c10. [app/chamados/services/disputa_emissao.py:840, app/chamados/services/disputa_emissao.py:1044, app/ponto/tests/test_atela_pergunta_sem_par.py:331]

A procedência de perguntas antigas cujo destino já foi apagado ou reapontado fica [nao verificado]. [app/chamados/models.py:3497, app/chamados/models.py:4125]

## 06/12 21:32 · sessao 752af569ca28 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter a seção 5 da c4 e a extensão nominal da c5 | onde: app/docs/RELATO.md:672

## P0 c11 · PIRAMIDE-DOS-JUIZES

Reproduzi o acumulado da c10 em **739 a, 145 b, 1.460 c e 2.000 sem classe**, com **4.344** no total. A c11 registrou **zero decisões novas**. A lista nominal necessária para identificar as 434 pendências de `escala/` e `core/` ficou [nao verificado]. Este é o conteúdo de `r.md`, entregue na resposta pela regra de somente leitura. `p0_c10.md:7`, `p0_c10.md:27`, `p0_c10.md:29`, `app/docs/RELATO.md:672`

### Reprodução da c10

Conferi em memória as tabelas dos anexos. As **89 coordenadas** de `ponto/` da c8 correspondem a **89 definições AST únicas em 45 arquivos** da cópia. Cada coordenada aparece uma vez nas decisões da c10, com **19 a, 66 b e 4 c**. A conferência foi de identidade e contagem, preservando as classes publicadas. `p0_c10.md:5`, `p0_c10.md:26`, `app/ponto/calculador/periodo.py:370`, `app/ponto/views.py:1795`

| Etapa | a | b | c | Sem classe | Total | Fonte |
|---|---:|---:|---:|---:|---:|---|
| c8 | 720 | 79 | 1.456 | 2.089 | 4.344 | `app/docs/RELATO.md:719`, `p0_c8.md:22` |
| Delta c10 | +19 | +66 | +4 | −89 | 0 | `p0_c10.md:26` |
| **Acumulado confirmado** | **739** | **145** | **1.460** | **2.000** | **4.344** | `p0_c10.md:27` |

| TSV | SHA-256 publicado no anexo da c8 | Recálculo na cópia | [nao verificado]
|---|---|---|
| Contagem por arquivo | `2a4c04e97253d2c0647d0518907872b5155ed7e3b50fb574a0a6a964c1d478a9` · `p0_c8.md:13` | [nao verificado] |
| Nominal c4 | `2138622ace2222370b81619a998b740020bba4536332e604b8b93d7df2016d00` · `p0_c8.md:14` | [nao verificado] |
| Nominal c5 | `c481e567265f05adebc725dded06d89759ffe6eaa7bbac9c6be91284630250f3` · `p0_c8.md:15` | [nao verificado] |

A c8 registra que os três hashes bateram. Na c11, a busca na cópia e nos anexos fornecidos deixou indisponíveis a seção 5 da c4, a extensão da c5 e os bytes dos TSVs. O `RELATO.md` aponta o laudo original da c4 e registra a mesma dependência na c6. `p0_c8.md:5`, `p0_c8.md:9`, `p0_c10.md:19`, `app/docs/RELATO.md:672`, `app/docs/RELATO.md:692`

### Cobertura da c11

A varredura AST com o filtro de fontes de produção do repositório encontrou **506 definições em `escala/`** e **773 em `core/`**. Os anexos dão os saldos de **258** e **176**, mas a correspondência dessas contagens com as chaves ainda sem classe da c5 ficou [nao verificado]. Assim, a cobertura da c11 é **aritmética, com 0 de 434 decisões nominais**. A identificação de novas `b`, o preenchimento das colunas da c2 e o rastreio das `b` com `dinheiro=sim` ficam bloqueados pela mesma lista nominal. Leitores dessas novas `b` ficam [nao verificado]. `app/core/management/commands/gerar_diagrama.py:435`, `app/docs/RELATO.md:644`, `p0_c8.md:30`, `p0_c8.md:32`

**Prova atual:** `739 + 145 + 1.460 + 2.000 = 4.344`. **Prova condicional após os 434:** `2.344 + 434 + 1.566 = 4.344`. O fechamento elevaria o total classificado a **2.778** e reduziria o saldo a **1.566**. A divisão desse delta entre `a`, `b` e `c` fica [nao verificado]. `p0_c10.md:27`, `p0_c10.md:29`, `p0_c8.md:41`

### Saldo por módulo

| Módulo | Saldo atual | Saldo se os 434 fecharem | Fonte |
|---|---:|---:|---|
| `escala/` | 258 | 0 | `p0_c5.md:25`, citado em `p0_c8.md:30` |
| `core/` | 176 | 0 | `p0_c5.md:27`, citado em `p0_c8.md:32` |
| `chamados/` | 750 | 750 | `p0_c5.md:26`, citado em `p0_c8.md:31` |
| `ponto/` | 0 | 0 | `p0_c10.md:29` |
| `folha/` | 0 | 0 | `p0_c8.md:29` |
| `api/` | 148 | 148 | `p0_c5.md:29`, citado no anexo c8 |
| `colaboradores/` | 228 | 228 | `p0_c5.md:30`, citado no anexo c8 |
| `comunicados/` | 20 | 20 | `p0_c5.md:31`, citado no anexo c8 |
| `config/` | 22 | 22 | `p0_c5.md:32`, citado no anexo c8 |
| `ferias/` | 93 | 93 | `p0_c5.md:33`, citado no anexo c8 |
| `holerite/` | 100 | 100 | `p0_c5.md:34`, citado no anexo c8 |
| `inteligencia/` | 23 | 23 | `p0_c5.md:35`, citado no anexo c8 |
| `pautas/` | 55 | 55 | `p0_c5.md:36`, citado no anexo c8 |
| `relatorios/` | 113 | 113 | `p0_c5.md:37`, citado no anexo c8 |
| `tenants/` | 7 | 7 | `p0_c5.md:38`, citado no anexo c8 |
| `tools/` | 2 | 2 | `p0_c5.md:39`, citado no anexo c8 |
| Direto em `app/` | 5 | 5 | `p0_c5.md:40`, citado no anexo c8 |
| **Total** | **2.000** | **1.566** | `p0_c10.md:29` |

## 06/12 21:31 · sessao 7241dfc28ef4 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

**Verde na cópia.** O selo deu `rc=0`, os oito mutantes deram `rc=1` com o diagnóstico esperado, e `bash -n` passou. A saída completa e a LEI-AKITA estão no [r.md](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:1). [nao verificado]

- `saida_antes` passou indevidamente em `593960487` e agora dá RED por alarme ausente. Retirar em memória o corte da rota após a saída restaura o verde indevido. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:200) · [Evidência](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:79)
- `antiga_env` passou indevidamente na mesma base e agora dá RED por chamada antiga. Retirar em memória o avanço pelo prefixo `env` restaura o verde indevido. [Selo](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/bin/tests/test_alarme_vigia_a_sessao.sh:165) · [Evidência](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:80) [nao verificado]

Usei `python3 -c` para dispensar o temporário do heredoc. O ambiente bloqueou o `strace`, então o rastreio de syscalls ficou [nao verificado]. A certificação cabe ao Code e ao opus. [Registro](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-210036/app/r.md:9)

## 06/12 21:30 · sessao c775686b8304 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: resolver o alcance da exportada, corrigir fase e reconciliação, fechar S148 e certificar a catraca | onde: app/chamados/services/passivo_validado.py:104

### Revisão dos seis itens do verif_c3

1. **Plantio sem dia forte — curado na origem nos casos ensaiados.** Em `data_hora` sem âncora, a base chega à porta e devolve `OUTRO`. O C.4 devolve `DATA_EM_DISPUTA` antes da porta. Na primeira entrada, a base recusa a resposta de 21/11 por usar o início do vínculo em 20/11. O C.4 usa a data declarada na resposta. O controle com pedido em **22/11** também planta a entrada declarada de **21/11 às 08:07**. A base recusa esse controle por comparar o dia do pedido ao início do vínculo. `app/chamados/services/materializacao.py:641`, `app/chamados/services/materializacao.py:1819`, `app/chamados/services/fio.py:88`, `app/chamados/tests/test_dia_batida_c1.py:142`, `app/chamados/tests/test_dia_batida_c1.py:187`

2. **Competência — F6 corrigida no escritor e na testemunha para o caso datado. Novo alcance na exportada — PAREI !** Para saída de **21/11 às 02:00**, com `data_evento=20/11` e corte 21, a base chegava a `create` com novembro exportado e dezembro aberto. O C.4 barra novembro e conserva o veto quando só dezembro fecha. A testemunha passa de `aplicavel` a `bloqueada_competencia`. O teste de faixa restaura **21/11 a 21/11**, ante **20/11 a 20/11** na base, para o caso sem `data_evento` no corte 25. Meu contraexemplo foi a **pergunta sintética #13, col07**, conversa pedida em 20/11, vínculo iniciado em 20/11 e entrada confirmada em 21/11 às 08:07. No corte **25**, a base recusa e o C.4 admite **1** item, com o plantio dublado, e chama REGEN de **11/2026 para 20/11 a 20/11**. No corte **21**, ambos recusam. Preservar a faixa de um caso antigo deixou passar um caso novo, e a faixa usa o dia do pedido. O aval proíbe mexer em exportada nesta fatia. `app/ponto/janelas.py:87`, `app/ponto/tests/test_dia_batida_leitores_c4.py:18`, `app/chamados/tests/test_dia_batida_c1.py:215`, `app/chamados/tests/test_dia_batida_c1.py:235`, `app/chamados/services/passivo_validado.py:104`, `app/chamados/services/passivo_validado.py:510`, `app/docs/PROMPTS.md:3608`

3. **Grade — a troca de vínculo do golden foi curada, a fase continua vulnerável a marca já reservada.** Na grade inteira, com e sem carga, a base publica `E 02:00 / S 19:00`. O C.4 publica `E 19:00 / S 02:00`, como manda o dia do turno. Medi **420 min previstos e 420 realizados dos dois lados** nesse caso. No contraexemplo, um turno fixo de **22/09 19:00 a 23/09 02:00** antecede a sequência intermitente de 19h às 02h. Na grade de **21/11**, acrescentar só esse turno fixo muda `sem_ancora` de `False` para `True`, com o mesmo par e os mesmos 420 minutos. A busca do silêncio roda antes de excluir `_fixas`. O cartório leva o protesto à ata e a folha o lê na classificação de causas. O corte manda abrir pela primeira marca apurável não consumida. `app/escala/tests/test_dia_batida_c1.py:154`, `app/escala/utils.py:1639`, `app/escala/utils.py:1665`, `app/ponto/services/cartorio.py:756`, `app/folha/causas.py:96`, `app/docs/CORTES.md:665`, `app/docs/LEIS.md:117`

4. **Reconciliação — dia estruturado curado na origem, comando herda uma comparação incorreta de instantes.** No teste, a base retrata **1** chamado só com texto e carimbo fraco. O C.4 preserva o chamado e, com `batida_id`, consulta a célula de **20/11** indicada pelo T1. O comando também corrige o caso em que só a véspera está aberta, de `fantasmas=0 legitimos=1` para `fantasmas=1 legitimos=0`. Fora do golden, com dois turnos abertos no mesmo dia, o seletor encontra a entrada **21:00−03:00** usando esse carimbo e devolve `None` para **00:00Z**, o mesmo instante. O recorte `[:19]` descarta o fuso. O comando recém-migrado pode classificar esse chamado estruturado como fantasma. Ocorrência no acervo [nao verificado]. `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:25`, `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:62`, `app/chamados/reconciliador.py:147`, `app/chamados/reconciliador.py:1220`, `app/ponto/management/commands/reconciliar_fantasmas.py:231`

5. **Colisão — resposta curada na origem, bloqueio de chão ainda reproduzível.** Nas três cascas, a base perde ID e tipo após a retratação entre recusa e resposta. O C.4 preserva a foto capturada pelo escritor. No par, a base confunde irmã mais batida alheia com `PARIDADE_METADES`. O C.4 devolve `COLISAO` a partir dos IDs da própria recusa. Contraexemplo no escritor: escala só na véspera, **19h–07h**, E às **06:48** e tentativa S às **06:50**, `fato_de_chao=True`. Com **60 s** grava. Com **300 s** recusa. S às **06:55**, no limite do marco próprio, grava. A ampliação já estava na base e mantém aberto o bloqueio do verif_c3. A L-030 registra S148 como barreira remanescente e mantém a regra da batida de chão. Volume real [nao verificado]. O volume sintético da pauta e a única retratada no histórico passam na base e no C.4. `app/ponto/tests/test_dia_batida_leitores_c4.py:41`, `app/ponto/tests/test_dia_batida_leitores_c4.py:60`, `app/ponto/registro_batida.py:51`, `app/ponto/registro_batida.py:209`, `app/ponto/tests/test_dia_batida_c1.py:210`, `app/escala/tests/test_dia_batida_c1.py:67`, `app/docs/LEIS.md:78`, `CLAUDE.md:120`

6. **Impressão de tela — cura já presente na base.** Os sete testes do selo passam nas duas cópias. Trocar em memória `fisicas.values` por `apuraveis.values` na impressão dá uma falha por expressão ausente. A retratada única continua no histórico e fora do movimento apurável. Geração integral de `MAPA.md` e `ARQUITETURA.mmd` [nao verificado]. `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/juizes.py:811`, `app/escala/services/furos_diarios.py:264`, `app/core/management/commands/gerar_diagrama.py:587`

### Quinto bloqueio, leitores e dinheiro

- **Catraca estrutural vermelha.** O pacote de selos em memória deu **60 testes, 6 falhas**, todas na catraca de turno. O total medido é **65** nas duas cópias, ante **66** registrados. O C.4 ainda troca duas ocorrências B1 das APIs por duas no plantio e no lote, e muda `CLASSIFICAR`, cuja asserção passava na base. O selo de datas mais estreito passou. `app/core/tests/test_medida_turno_do_par.py:513`, `app/core/tests/test_medida_turno_do_par.py:546`, `app/core/tests/test_medida_turno_do_par.py:576`, `app/core/tests/test_medida_turno_do_par.py:644`, `app/ponto/tests/test_contract_no_batida_date.py:504`
- **Outros leitores.** O flip continua consultando só a competência do instante. No ensaio, F6 com o dia do turno barra a saída de **21/11 às 02h** por novembro exportado, enquanto o flip consulta dezembro e chega a `anotar(tipo='E')`. O fio muda também o modal e a conferência para conversas. O vigia e o backfill continuam lendo o slot. O novo teste de sync e PWA prova a busca da cobrança no retorno do intervalo. As novas asserções do detector e do carimbo leve reproduzem o dia errado na base, com o detector dublado no teste das APIs. `app/ponto/services/flip_batida.py:39`, `app/ponto/services/flip_batida.py:47`, `app/templates/chamados/partials/modal_fio.html:165`, `app/chamados/services/validacao.py:1099`, `app/chamados/services/vigia_carimbo.py:65`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:235`, `app/ponto/tests/test_dia_batida_leitores_c4.py:76`, `app/ponto/tests/test_dia_batida_leitores_c4.py:97`
- **Fechamento, DiaPago e TXT.** O caso #13 muda a admissão à REGEN. A porta chama o escritor do fechamento e `retratar_exportada`. O TXT corrente lê o fechamento gravado e o juiz de divergência compara o hash com o vigente. Para a grade, o efeito medido foi nas marcas e no protesto, com **420 → 420 min** no golden. Delta gravado de fechamento, DiaPago, rubricas ou TXT, e volumes reais dos itens 2 e 6 [nao verificado]. `app/ponto/portas/regen_exportada.py:269`, `app/ponto/portas/regen_exportada.py:283`, `app/folha/export.py:759`, `app/folha/export.py:823`, `app/escala/tests/test_dia_batida_c1.py:191`, `app/docs/PROMPTS.md:3608`

### Proibidos e LEI-AKITA

O diff estende T1, C5 e F6 e mantém `registrar_batida` como escritor. A classe de colisão transporta o resultado julgado. O helper do lote introduz uma decisão própria de admissão e faixa pelo dia cru do pedido ou pelo instante. O detector acrescenta a busca por timestamp e a tentativa quando falta PK. O seletor legado da grade e os `except Exception` examinados já existiam. `motor_calculo_v2.py` ficou fora do diff. Nenhum teste excluído ou marcado no diff. O selo estreito passa a classificar como `P` o dia civil que decide o recorte do lote. `diff_construtor_c4.patch:1`, `app/ponto/turnos.py:2985`, `app/ponto/registro_batida.py:150`, `app/chamados/services/passivo_validado.py:104`, `app/chamados/detector_anomalias.py:140`, `app/escala/utils.py:2246`, `app/ponto/services/entrada_sincronizada.py:68`, `app/ponto/tests/test_contract_no_batida_date.py:205`

**Single Writer Principle** bate com a captura da colisão no escritor e com o reuso de T1 e C5. A fatia inteira ainda diverge do padrão pelo recorte decisório próprio do lote e pela fase calculada antes da reserva de marcas fixas. `git log -1` retornou `not a git repository` na cópia. A linha do commit e sua identidade Git ficam [nao verificado]. `app/docs/GLOSSARIO.md:12`, `CLAUDE.md:58`, `app/ponto/registro_batida.py:217`, `app/chamados/services/passivo_validado.py:109`, `app/escala/utils.py:1639`

**Execução.** A bateria focada do C.4 passou com **75 testes**. Os **18 testes da volta** rodados com os corpos de produção da base deram **22 falhas de asserção**, contando subtestes, e zero erros. Usei os testes e dublês do C.4 para comparar os corpos das duas cópias. A suíte Django inteira, os tetos ORM e o HTTP real ficam [nao verificado], pois `django.test` está indisponível no ambiente. `app/chamados/tests/e4_catracas.py:5`, `app/ponto/tests/dia_batida_c1_apoio.py:115`, `app/ponto/tests/test_dedup_retratada_c2.py:22`, `app/core/tests/test_contract_juiz_tela.py:12`, `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `app/api/tests/test_api_bater_sse_sem_dia.py:9`

## 06/12 21:30 · sessao f48d3776d512 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir B1–B4 na origem e provar o efeito em dinheiro antes do pouso | onde: app/ponto/services/cartorio.py:672, app/chamados/juizes.py:1056, app/ponto/services/cartorio.py:2361, app/relatorios/furos.py:46, app/ponto/juiz_batida.py:287

**ATELA-PERGUNTA-PROPRIA-SEM-PAR, construtor_c10.** Rodei 116 testes sem banco na cópia, todos verdes. Para os REDs, reverti os trechos em memória e conferi os hashes dos blobs da c9 de `lastro`, `juizes`, `processar_cartorio`, `worklist` e `supra_juiz` contra o patch fornecido. A cópia veio sem metadados Git. A execução da árvore integral `7ef930496f457b489eb454e08e9054ef5f83d3af`, o vínculo da cópia ao commit `2ac20307368b7d11f0ce39aa92fbc75a95fa294c`, o `git log -1`, a suíte com ORM e a concorrência PostgreSQL ficam [nao verificado]. [app/ponto/tests/test_atela_pergunta_sem_par.py:140, app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67, app/ponto/tests/test_e4b_c5_sem_banco.py:1021]

### Bloqueios da c9

| Item | RED contra a c9 e resultado da c10 | Contraexemplo |
|---|---|---|
| **B1 · ponta · bloqueia** | Com o blob c9 de `lastro`, o teste da colisão deu `True` com a ponta apagada, truncada ou de tipo divergente. O inventário deu `[]` e a nota saiu sem hora. Na c10, os leitores acertam o papel na ata montada pelo teste. [app/ponto/tests/test_atela_pergunta_sem_par.py:140, app/ponto/tests/test_atela_pergunta_sem_par.py:189] | Chamei o **produtor real** `lampadas_do_dia` com `E19–S07–E08–S07`. A última coluna veio primeiro apagada, depois com luz `07:14`. Nas duas entradas o produtor lavrou `hf=True`, luz `07:00`, copiando a pausa. O lastro c10 devolveu `True` em ambas. A grade e a lavra ainda indexam por `(tipo, HH:MM)`, perdendo a identidade antes de o leitor poder distingui-la. [app/escala/utils.py:810, app/ponto/services/cartorio.py:672, app/ponto/services/cartorio.py:682, app/ponto/services/lastro.py:172] |
| **B2 · origem da pergunta · bloqueia** | O blob c9 de `juizes` falhou nos dois motivos. Depois da retirada do destino, devolveu `hf` ou `hi` com instante. A c10 conserva `None` nos dois modos de prova do sem par, com e sem destino. [app/ponto/tests/test_atela_pergunta_sem_par.py:369, app/chamados/juizes.py:1055] | Fiz o mesmo `SET_NULL` com uma pergunta **nominal** de saída, que o teste só exercita ancorada. Sua prova passou de `hf 16:00` a `None` na c10. A origem segue inferida pelo leitor a partir da falta da FK. O consumidor usa esse instante para provar plantio quando o slot é indeterminável. [app/ponto/tests/test_atela_pergunta_sem_par.py:386, app/chamados/models.py:4125, app/chamados/juizes.py:1056, app/chamados/juizes.py:850] |
| **B3 · exportada · bloqueia** | O command c9 reconstrutído fez o RED falhar com **1 carimbada onde se esperava 0**. O command c10 relê sob a trava e passa. [app/ponto/tests/test_atela_pergunta_sem_par_lote.py:67, app/ponto/management/commands/processar_cartorio.py:68, app/ponto/services/cartorio.py:1066] | Reusei a mesma foto entregue e fiz a leitura inicial da porta **`julgar_celula`** devolver a instância velha. Na c10 houve **0 consultas à entrega, 1 carimbada e 1 chamada de precedência**. A ata perdeu `batida_sem_par`. O unitário mantém a leitura anterior à trava e o default `reler_lote=False`. O rejulgamento por vínculo também usa esse default. [app/ponto/tests/test_e4b_c5_sem_banco.py:1234, app/ponto/services/cartorio.py:1594, app/ponto/services/cartorio.py:2361, app/ponto/services/cartorio.py:2380, app/escala/regua_defesa.py:695] |
| **B4 · leitores da ata · bloqueia** | O blob c9 da worklist fez o RED devolver `(False, '')` em vez de acusar `S sem par`. Na c10 passaram os casos de worklist, Raio-X, prévia, placar, indicador e reemissão. [app/ponto/tests/test_atela_pergunta_sem_par.py:235, app/ponto/tests/test_atela_pergunta_sem_par.py:285, app/ponto/tests/test_atela_pergunta_sem_par.py:303] | Uma **ata legada**, com `S16:00`, `luz=None` e chave `acesa` ausente, ainda vira `missing=True` no leitor oficial. Na sonda c10 ela sumiu da worklist e do Raio-X, e o indicador contou **1 de 1 dia preenchido**. Com `acesa=None` explícito, a worklist também devolveu o estado que documenta como “todas acesas”. As fixtures alteradas geram `acesa` a partir de `missing` e deixam passar a regressão legada. [app/escala/services/leitor_celula.py:114, app/ponto/services/lastro.py:138, app/ponto/worklist.py:13, app/ponto/worklist.py:31, app/relatorios/furos.py:46, app/inteligencia/calculadores.py:60, app/inteligencia/tests/test_metrica_preenchimento.py:19] |
| **B5 · cobertura · cura na origem para lavra nova** | Com o supra c9 e o veto c9 à lavra em ausência aprovada, o RED falhou com `None` em vez de `FURO_PARCIAL`. Na c10, o supra decide e o cartório grava o resultado. Com `realizado=0`, confirmei `FURO_PARCIAL` fora do período e `FATO_EM_AUSENCIA` dentro. [app/ponto/tests/test_atela_pergunta_sem_par.py:200, app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53, app/ponto/supra_juiz.py:428, app/ponto/supra_juiz.py:479, app/ponto/services/cartorio.py:824] | Na sonda com **marcador já lavrado**, parcial aprovada `sem_periodo` e chamado vivo, a c10 suprimiu `COBRANCA_EM_DIA_COBERTO` em relação à c9. O marcador basta para `_resto_cobrado`, mesmo quando o ramo de classificação emite `PARCIAL_SEM_PERIODO`. Alcance desse estado no estoque [nao verificado]. [app/ponto/supra_juiz.py:420, app/ponto/supra_juiz.py:502, app/ponto/supra_juiz.py:590] |

### Dinheiro · quinto bloqueio

- **Caso sintético 1, retenção do TXT.** Com ambas as pontas acesas, só as pausas apagadas e `tipo` nominal divergente em `hf`, o blob c9 do juiz dava isenção de retenção. A c10 devolveu `espelho_furo`. Esse motivo põe o colaborador fora do TXT se o restante da classificação permitir a entrada. A L-033 manda liberar o furo só de pausa quando as pontas estão provadas. A regra que autoriza reter essa ata legada divergente por esta obra fica [nao verificado]. [app/ponto/juiz_batida.py:287, app/folha/export.py:1272, app/folha/export.py:1364, app/folha/export.py:1084, app/docs/LEIS.md:81]
- **Caso sintético 2, motor.** Com o mesmo tipo nominal divergente e as quatro luzes acesas, `_periodos_pelo_marco` passou de **419 min líquidos para 359 min** na sonda, delta de **−60 min**. O motor deixou de substituir os períodos de geometria pelos da ata. O resultado do motor alimenta o fechamento e a lavratura de `DiaPago`. O corte da ATELA autoriza a pergunta e a lavra do furo de ponta. Autorização para esse delta em jornada [nao verificado]. [app/ponto/motor_calculo_v2.py:664, app/ponto/motor_calculo_v2.py:680, app/ponto/motor_calculo_v2.py:724, app/ponto/services/fechamento.py:1219, app/ponto/services/fechamento.py:1424, app/ponto/services/dia_pago.py:197, app/docs/CORTES.md:650]
- **Controle sintético 3.** A lavra de `FURO_PARCIAL` por falta de saída fora da cobertura parcial também produziu `espelho_furo`. Aqui há uma ponta em aberto e a isenção da L-033 é exclusiva da pausa. Quantidade de casos de produção, valores finais de fechamento e `DiaPago`, rubricas, bytes do TXT e hash das exportadas [nao verificado]. [app/ponto/supra_juiz.py:428, app/folha/export.py:1272, app/folha/export.py:1364, app/docs/LEIS.md:81, app/docs/LEIS.md:120]

### Leitores e LEI-AKITA

- **Papéis, lastro e pergunta.** Além dos testes do lastro, a mudança chega à reivindicação do pareador, ao diagnóstico de cadastro, ao vigia de pausas da folha, ao sinal de chamado, à reabertura, ao fecho por evento e à entrada sincronizada. A leitura da pergunta também chega ao C6, à rejunção, ao materializador, ao reconciliador e ao encerramento em lote. Os REDs c10 de papel exercitam o lastro e o cotejo. Cobertura específica da rejeição nova por `tipo` nos leitores de dinheiro, no pareador e no diagnóstico [nao verificado]. [app/ponto/turnos.py:1643, app/escala/services/cadastro_realidade.py:300, app/folha/services/vigia_pausa.py:62, app/chamados/signals.py:220, app/chamados/models.py:1355, app/ponto/services/lastro.py:482, app/ponto/services/entrada_sincronizada.py:31, app/chamados/juizes.py:1646, app/chamados/rejuncao.py:147, app/chamados/services/materializacao.py:279, app/chamados/reconciliador.py:1287, app/chamados/management/commands/encerrar_perguntas_com_fato.py:44]
- **Ata.** Também leem o repasse, o comando de diagnóstico do supra, o retroativo, a tela e o comando de DP, o relatório da frota, o relatório de quem cobrar e a API da métrica. `FuroDiario` e `preenchimento_marcos` continuam contando colunas nominais. O CSV e o HTML da prévia ganharam a linha sem hora. Teste de renderização dessa linha [nao verificado]. [app/chamados/services/disputa_emissao.py:1118, app/ponto/management/commands/supra_juiz.py:197, app/ponto/management/commands/emitir_furo_retroativo.py:101, app/colaboradores/views.py:3129, app/ponto/management/commands/worklist_dp.py:13, app/relatorios/dia_da_frota.py:25, app/relatorios/views.py:1604, app/api/views_mensageria.py:600, app/escala/services/furos_diarios.py:17, app/inteligencia/calculadores.py:158, app/folha/views.py:724, app/folha/views.py:767]
- **Juiz, escritor e fallback.** No diff fornecido, zero novo escritor de estado, zero `except` genérico acrescentado, zero edição direta em `motor_calculo_v2.py` e zero testes apagados ou marcados. A alteração do juiz compartilhado amplia o uso do caminho preexistente de geometria. A inferência preexistente de sem par por FK nula passou a vetar também a prova nominal. Os testes de relógio mantêm as asserções com fixtures de DNA e ata completos. [app/ponto/services/cartorio.py:2131, app/ponto/services/cartorio.py:2160, app/chamados/reconciliador.py:897, app/ponto/motor_calculo_v2.py:680, app/chamados/juizes.py:1056, app/chamados/tests/test_os6_relogio_memoria.py:223, app/ponto/tests/test_os6_turno_aberto_saida.py:270]
- **Padrão.** `juiz unico`, nomeado no relato fornecido, é termo aceito. O diff realiza o padrão na decisão de publicar **um novo furo de ponta**. A obra inteira ainda falha em L-002/L-061, porque a origem do papel se perde na produção e a origem da pergunta é inferida na leitura. A linha LEI-AKITA do próprio commit fica [nao verificado]. [app/docs/GLOSSARIO.md:12, app/docs/LEIS.md:60, app/docs/LEIS.md:95, app/docs/LEIS.md:144, app/ponto/services/cartorio.py:672, app/ponto/services/cartorio.py:824, app/chamados/juizes.py:1056]

## 06/12 21:26 · sessao af1ac34aaa58 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a cura e o laudo em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:1). O diff do motor ficou restrito às linhas 1935–1947. [Motor](/home/ronald/wt-codex-par-pelo-turno-191435/app/ponto/motor_calculo_v2.py:1935)

No replay em memória, a classe 19 ficou com **1.080 min trabalhados, 180 min noturnos, 300 min na Gestão e 0 HE automática**. Os três subtestes falharam no HEAD e passaram com a cura. Os quatro casos do selo e o controle passaram, incluindo 20h–00h10 com **250 min trabalhados e 130 min noturnos**. [Resultados](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:27)

Os mutantes confirmaram o RED. **m1** restaurou a guarda e trouxe de volta as 5 h de HE e as listas vazias. **m2** devolveu a batida como fim da base e reintroduziu as 5 h de HE. **m3** publicou zero minutos e apagou as pendências. **m4** retirou a exceção do feriado e reduziu a dobra de 250 para 210 min. Todos saíram com `rc=1`. [Mutantes](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:37)

**Bloqueia 1.** A suíte Django segue [nao verificado]. A porta autorizada nesta cópia foi `suite.sh --seco`, e a tentativa local parou no import de `django.core`, `rc=1`. [Execução](/home/ronald/wt-codex-par-pelo-turno-191435/app/r.md:46) [nao verificado]

## 06/12 21:25 · sessao 4f4b5b74bce3 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | proximo: c11 em escala, chamados e core | onde: app/docs/RELATO.md:717

## P0 c10 · PIRAMIDE-DOS-JUIZES

**Classifiquei as 89 coordenadas de `ponto/`: 19 a, 66 b e 4 c.** O acumulado fica em **739 a, 145 b, 1.460 c e 2.000 sem classe**. A conferência em memória encontrou uma definição AST por coordenada, 89 chaves distintas em 45 arquivos e uma decisão por chave. A conferência das 4.344 chaves nominais completas fica [nao verificado]. `app/docs/RELATO.md:670`, `app/docs/RELATO.md:717`, `app/ponto/calculador/periodo.py:370`, `app/ponto/views.py:1795`

O conteúdo de `r.md` está nesta resposta, conforme a restrição de somente leitura. A identidade Git da cópia e os bytes do `r.md` da c9 ficam [nao verificado].

### Reprodução da c8

Somei novamente as linhas por arquivo do anexo. `ponto/` dá **390 a, 8 b, 280 c e 89 pendentes**. `folha/` dá **11 a, 12 b, 9 c e zero pendentes**. Aplicados ao saldo da c5, os deltas dão `319 + 390 + 11 = 720 a`, `59 + 8 + 12 = 79 b`, `1.167 + 280 + 9 = 1.456 c` e `2.799 − 678 − 32 = 2.089 sem classe`. `app/docs/RELATO.md:682`, `app/docs/RELATO.md:717`, `p0_c5.md:23`, `p0_c5.md:24` conforme o anexo

| TSV | SHA-256 publicado pela c8 | Recálculo na cópia | [nao verificado]
|---|---|---|
| Contagem por arquivo | `2a4c04e97253d2c0647d0518907872b5155ed7e3b50fb574a0a6a964c1d478a9` | [nao verificado] |
| Nominal c4 | `2138622ace2222370b81619a998b740020bba4536332e604b8b93d7df2016d00` | [nao verificado] |
| Nominal c5 | `c481e567265f05adebc725dded06d89759ffe6eaa7bbac9c6be91284630250f3` | [nao verificado] |

Os três valores vêm do anexo, que atribui os hashes a `p0_c5.md:15`. A seção 5 da c4, a extensão da c5 e os três TSVs de referência ficaram indisponíveis no material da c10. O relato da cópia registra a dependência da seção 5 e a falta dela na c6. `app/docs/RELATO.md:670`, `app/docs/RELATO.md:690`, `app/docs/RELATO.md:706`

### Cobertura depois dos 89

| Recorte | a | b | c | Sem classe | Total |
|---|---:|---:|---:|---:|---:|
| Acumulado c8, `app/docs/RELATO.md:717` | 720 | 79 | 1.456 | 2.089 | 4.344 |
| Delta c10, coordenadas das tabelas abaixo | 19 | 66 | 4 | −89 | 0 |
| **Acumulado c10** | **739** | **145** | **1.460** | **2.000** | **4.344** |

**Prova de cobertura:** `19 + 66 + 4 = 89` e `739 + 145 + 1.460 + 2.000 = 4.344`. São **2.344 classificados**. Dos **2.000** ainda sem classe, restam para a c11 **258 em `escala/`**, **750 em `chamados/`** e **176 em `core/`**. Esses três somam **1.184**. O saldo dos demais módulos soma **816**. O saldo de `ponto/` é **0**. `app/docs/RELATO.md:670`, `app/docs/RELATO.md:717`, `p0_c5.md:25`, `p0_c5.md:26`, `p0_c5.md:27`, `p0_c5.md:41` conforme o anexo

### Critério aplicado e decisões a/c [nao verificado]

Adotei **a** para pergunta já ancorada ou função que encaminha a decisão existente, **b** para predicado, cálculo ou guarda de negócio que a função decide, e **c** para instrumentação ou mecânica de um ato cujo critério já vem decidido. A c8 fornece exemplos de **b** em cálculo, escrita, seleção e conferência. A redação integral das regras c5/c8 e a novidade de cada pergunta frente ao inventário integral c1–c5 ficam [nao verificado]. As camadas seguem o aval: C0 fato cru, C1 juiz de fato, C2 composição e C3 consumidor. `app/docs/PROMPTS.md:3602`, `app/docs/RELATO.md:670`, `app/docs/RELATO.md:682`, `app/ponto/models.py:1282`, `app/folha/porta_export.py:439`

Nas tabelas, os caminhos começam em `app/`. `Cmd/` abrevia `ponto/management/commands/`.

| Classe | Coordenadas c8 | Motivo e âncora |
|---|---|---|
| a | `ponto/calculador/regras.py:610` | Consulta a tabela de classes por identidade. `ponto/calculador/regras.py:595`, `ponto/calculador/regras.py:624` |
| a | `ponto/portas/celula.py:115`, `ponto/portas/celula.py:463` | Agrupa pela competência do fato, consulta a guarda e encadeia julgamento e mensal. `ponto/portas/celula.py:125`, `ponto/portas/celula.py:129`, `ponto/portas/celula.py:514`, `ponto/portas/celula.py:553` |
| a | `Cmd/curar_residuo_bug115.py:66`, `Cmd/desvio_o68b.py:142` | Despacha a classe apurada e reutiliza a restauração do mensal. `Cmd/curar_residuo_bug115.py:85`, `Cmd/curar_residuo_bug115.py:95`, `Cmd/desvio_o68b.py:159`, `Cmd/desvio_o68b.py:197` |
| a | `Cmd/detectar_par_relampago.py:107`, `Cmd/detectar_par_relampago.py:130`, `Cmd/detectar_par_relampago.py:141` | Faces da pergunta registrada em `SEM_JUIZ` para o detector, com a decisão de par completo ancorada em `JUIZES`. `core/juizes.py:249`, `core/juizes.py:251`, `core/juizes.py:1241`, `Cmd/detectar_par_relampago.py:115`, `Cmd/detectar_par_relampago.py:132`, `Cmd/detectar_par_relampago.py:145` |
| a | `Cmd/escalonar_chamados_supervisao.py:24` | Sítio F9 já nomeado para a janela comercial. `core/juizes.py:372`, `core/juizes.py:514` |
| a | `Cmd/flip_automatico.py:21`, `Cmd/passivo_disputa_retro.py:67` | Encadeiam veredito, seleção e ato de serviços de domínio. `Cmd/flip_automatico.py:38`, `Cmd/flip_automatico.py:55`, `Cmd/passivo_disputa_retro.py:70`, `Cmd/passivo_disputa_retro.py:124` |
| a | `Cmd/reconciliar_fantasmas.py:152`, `Cmd/reconciliar_vinculo.py:25` | Leem núcleo, catálogo, vínculo e premissa e passam pela porta de reconciliação. `Cmd/reconciliar_fantasmas.py:245`, `Cmd/reconciliar_fantasmas.py:284`, `Cmd/reconciliar_vinculo.py:42`, `Cmd/reconciliar_vinculo.py:67` |
| a | `ponto/services/cartorio.py:989`, `ponto/services/cartorio.py:1203`, `ponto/services/declarar_dia.py:153` | Organizam passadas, alimentam classificadores ou despacham as escritas dos itens aceitos. `ponto/services/cartorio.py:1041`, `ponto/services/cartorio.py:1081`, `ponto/services/cartorio.py:1279`, `ponto/services/cartorio.py:2014`, `ponto/services/declarar_dia.py:160`, `ponto/services/declarar_dia.py:167`, `ponto/services/declarar_dia.py:215` |
| a | `ponto/services/par_relampago_na_lista.py:461`, `ponto/services/par_relampago_na_lista.py:482`, `ponto/services/par_relampago_na_lista.py:511` | Os três atos reconsultam sinal e verbo e executam a trilha ou a restauração. `ponto/services/par_relampago_na_lista.py:467`, `ponto/services/par_relampago_na_lista.py:491`, `ponto/services/par_relampago_na_lista.py:517` |
| c | `Cmd/aplicar_col900.py:141`, `Cmd/aplicar_janela_he_total.py:60`, `Cmd/curar_residuo_bug115.py:112`, `ponto/services/cluster_espurio.py:227` | Execução delimitada e foto/diff, aplicação de configuração, idempotência da cura e reparo do estoque fixado por contador, respectivamente. `Cmd/aplicar_col900.py:172`, `Cmd/aplicar_col900.py:188`, `Cmd/aplicar_janela_he_total.py:119`, `Cmd/aplicar_janela_he_total.py:145`, `Cmd/curar_residuo_bug115.py:121`, `ponto/services/cluster_espurio.py:250`, `ponto/services/cluster_espurio.py:264` |

### Novas b e leitores com dinheiro

`D` conta chamadas diretas confirmadas no recorte e `M` conta sítios confirmados por receptor ou ramo. Em **Tamanho**, `s/a` significa sítios/arquivos. `—` em **JUIZES?** indica chave própria não localizada na cópia. Uma chave citada é autoridade de uma entrada ou de uma pergunta vizinha. As linhas com dinheiro **Sim** incluem escrita, guarda ou conferência financeira, conforme indicado em cada linha. A cobertura é estática e parcial. A busca literal de campos selecionados alcançou **284 HTML em `app/templates` e 15 JS em `app/static`**, incluindo os trechos inline ancorados abaixo. Total dinâmico de leitores, invocações externas, ramos efetivamente tomados e efeito em produção ficam [nao verificado]. `app/docs/MAPA.md:75`, `app/docs/MAPA.md:78`, `app/docs/MAPA.md:79`, `app/docs/MAPA.md:80`

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho |
|---|---|---|---:|---|---|---|---|---|---|---|
| B01 | Como repartir a HE excedente entre 50% e 100%? | HE | 2 | `ponto/calculador/periodo.py:370` | — | C1/C2. Degrau de 120 min e piso zero. `ponto/calculador/periodo.py:169`, `ponto/calculador/periodo.py:377` | Releitura V3. `ponto/calculador/periodo.py:414` | A rubrica do oráculo faz a divisão em sua própria regra. `ponto/calculador/regras.py:903`, `ponto/calculador/regras.py:918` | Não no percurso operacional localizado para esta função. `ponto/tests/test_o280_bateria_da_lei.py:657` | D 1/1 |
| B02 | Quanto do dia excede o previsto? | HE | 2 | `ponto/calculador/periodo.py:385` | — | C1/C2. Previsto mais o menor entre suprimido e declarado, tolerância diária e estado sem previsto. `ponto/calculador/periodo.py:406`, `ponto/calculador/periodo.py:412` | Releitura V3. `ponto/calculador/periodo.py:851` | Fórmula no oráculo. `ponto/calculador/regras.py:869` | Não no percurso operacional localizado para esta função. `ponto/tests/test_o280_bateria_da_lei.py:657` | D 1/1 local |
| B03 | Quais rubricas o oráculo afirma para o dia e quais deixa sem entrada? | Rubricas | 2 | `ponto/calculador/regras.py:680` | F3 e juízes de turno como entradas. `core/juizes.py:225`, `core/juizes.py:322` | C1/C2. Base da HE e pausa, suficiência de insumos, dobra antes do excedente e faixas. `ponto/calculador/regras.py:719`, `ponto/calculador/regras.py:732`, `ponto/calculador/regras.py:869`, `ponto/calculador/regras.py:886` | `ponto/calculador/alimentacao.py:600` → `ponto/services/fechamento.py:1480`, `ponto/services/fechamento.py:1488`, `ponto/services/fechamento.py:1499`, `ponto/services/fechamento.py:1505` | Comparação por rubrica. `Cmd/diff_calculador.py:310`, `Cmd/diff_calculador.py:553` | Sim, lavra `DiaPago` versão oráculo. `ponto/services/fechamento.py:1505` | D 1/1 mais as duas entradas do cálculo citadas |
| B04 | Qual posto vale para uma batida? | Batida | 1 | `ponto/models.py:101` | — | C0. Prefere posto efetivo, cai no cadastro. `ponto/models.py:103` | Geofence e posto no turno. `ponto/services/geofence.py:222`, `ponto/services/geofence.py:258` | — | Sem caminho financeiro confirmado [nao verificado]. | M 5/4, incluindo `ponto/views.py:3146`, `api/views.py:2347`, `api/views_core.py:921` |
| B05 | Quando `save()` veda editar o mensal aprovado? | Folha | 3 | `ponto/models.py:495` | K4 responde a trava da competência. `core/juizes.py:341` | C0/C3. Compara o estado persistido com o proposto. `ponto/models.py:499`, `ponto/models.py:501` | Escrita, aprovação individual e reabertura. `ponto/services/fechamento.py:1369`, `ponto/services/fechamento.py:1606`, `ponto/services/fechamento.py:1620` | O escritor canônico pode atualizar campos calculados via queryset. `ponto/services/fechamento.py:1374`, `ponto/services/fechamento.py:1390` | Sim, guarda de escrita do mensal lido pelo TXT. `folha/export.py:437`, `folha/export.py:455` | M 3/1 no serviço |
| B06 | Em que instante uma ordem está ativa? | Cobertura | 1 | `ponto/models.py:1157` | — | C0. Dois estados ativos e intervalo inclusivo. `ponto/models.py:1158`, `ponto/models.py:1160` | [nao verificado] | Consulta irmã com limites inclusivos. `ponto/models.py:1163`, `ponto/models.py:1168`, `ponto/models.py:1169` | Caminho da função [nao verificado]. | 0 na busca por chamada nominal |
| B07 | Quando um par herda o dia anterior na apuração mensal? | Turno/folha | 2 | `ponto/motor_calculo_v2.py:2518` | Dia do turno. `core/juizes.py:216` | C0/C1/C2. Lê o dia do juiz e pode sobrescrevê-lo pela condição do vão de até 6 h, cobertura e virada. `ponto/motor_calculo_v2.py:2663`, `ponto/motor_calculo_v2.py:2667`, `ponto/motor_calculo_v2.py:2688`, `ponto/motor_calculo_v2.py:2691` | Mensal por fatia e espelho. `ponto/services/fechamento.py:413`, `ponto/services/fechamento.py:1188`, `ponto/services/espelho.py:1219` | Dois `super()` e o próprio juiz de turno. `ponto/motor_calculo_v2.py:3220`, `ponto/motor_calculo_v2.py:3608`, `core/juizes.py:216` | Sim, atribuição de períodos que alimentam as rubricas. `ponto/services/fechamento.py:1189`, `folha/export.py:455` | M 2/1 de `super()`, despacho por classe na interface |
| B08 | Como o motor partido apura HE diária ou semanal? | HE | 2 | `ponto/motor_calculo_v2.py:3211` | F3 e turno. `core/juizes.py:216`, `core/juizes.py:322` | C1/C2. Reagrupa por dia de jornada, dobra antes do excedente e escolhe régua diária ou semanal. `ponto/motor_calculo_v2.py:3233`, `ponto/motor_calculo_v2.py:3383`, `ponto/motor_calculo_v2.py:3405`, `ponto/motor_calculo_v2.py:3439`, `ponto/motor_calculo_v2.py:3446` | Interface do mensal. `ponto/services/fechamento.py:413`, `ponto/services/fechamento.py:1189` | Motor comercial e conferência do espelho. `ponto/motor_calculo_v2.py:3706`, `ponto/services/esmeril_espelho.py:174`, `ponto/services/esmeril_espelho.py:185` | Sim, rubricas do mensal e TXT. `folha/export.py:437`, `folha/export.py:455` | M interface, classe selecionada em `ponto/motor_calculo_v2.py:3994` |
| B09 | Como o comercial reparte a HE e calcula o banco semanal? | HE/banco | 2 | `ponto/motor_calculo_v2.py:3602` | F3 e previsto do vínculo. `core/juizes.py:192`, `core/juizes.py:322` | C1/C2. Dobra, tolerância, faixas e saldo semanal sem minutos já pagos. `ponto/motor_calculo_v2.py:3646`, `ponto/motor_calculo_v2.py:3706`, `ponto/motor_calculo_v2.py:3738`, `ponto/motor_calculo_v2.py:3749` | Mensal e lavra. `ponto/services/fechamento.py:413`, `ponto/services/fechamento.py:1189`, `ponto/services/fechamento.py:1495` | Partido e oráculo apuram faixas em outros sítios. `ponto/motor_calculo_v2.py:3439`, `ponto/calculador/regras.py:903` | Sim. `folha/export.py:437`, `folha/export.py:455` | M interface, classe selecionada em `ponto/motor_calculo_v2.py:3989`, `ponto/motor_calculo_v2.py:3994` |
| B10 | Que motor a geometria e o ciclo selecionam? | Escala/folha | 2 | `ponto/motor_calculo_v2.py:3928` | F3, cruzamento e turno partido. `core/juizes.py:226`, `core/juizes.py:230`, `core/juizes.py:322` | C0/C1. Base, geometria e ciclo selecionam classe e dobra, com override explícito. `ponto/motor_calculo_v2.py:3949`, `ponto/motor_calculo_v2.py:3961`, `ponto/motor_calculo_v2.py:3995` | CCT → mensal e espelho. `core/regua_cct.py:457`, `core/regua_cct.py:479`, `ponto/services/fechamento.py:947`, `ponto/services/espelho.py:1148` | Seleção de período e vigia chamam a fábrica diretamente. `ponto/selecao_periodo.py:37`, `Cmd/vigiar_motor_autoridade.py:57` | Sim, a classe executa a apuração mensal. `ponto/services/fechamento.py:413`, `ponto/services/fechamento.py:1188` | D 4/3 nos sítios citados |
| B11 | Quando uma regeneração de dia pode ser revertida? | Célula/folha | 3 | `ponto/portas/celula.py:874` | K9 fornece a guarda de entrega. `core/juizes.py:362` | C0/C2/C3. Origem gerada, DNA anterior, guarda de lavra e atualização condicionada à versão lida. `ponto/portas/celula.py:913`, `ponto/portas/celula.py:915`, `ponto/portas/celula.py:935` | `Cmd/aplicar_col900.py:188` → `ponto/portas/celula.py:964`, `ponto/portas/celula.py:553` | A ida e a edição dividem o mesmo despacho. `ponto/portas/celula.py:448`, `ponto/portas/celula.py:752` | Sim, restaura a base do dia e encaminha o mensal. `ponto/portas/celula.py:936`, `ponto/portas/celula.py:964` | D 1/1 |
| B12 | Quem pode retificar e qual motivo é aceito? | Folha | 2 | `ponto/portas/regen_exportada.py:93` | K6 relacionado. `core/juizes.py:352` | C0/C1. Um colaborador, staff e motivo com ao menos dez caracteres após aparar. `ponto/portas/regen_exportada.py:96`, `ponto/portas/regen_exportada.py:102` | Guardas de reposição exata e regeneração. `ponto/portas/regen_exportada.py:131`, `ponto/portas/regen_exportada.py:207` | O escritor da reposição verifica a identidade da porta. `ponto/services/fechamento.py:1638` | Sim, guarda das duas escritas. `ponto/services/fechamento.py:1640`, `ponto/portas/regen_exportada.py:274` | D 2/1 |
| B13 | Quais dias e vínculos entram na regeneração de exportada? | Folha | 3 | `ponto/portas/regen_exportada.py:186` | K6 e vínculo. `core/juizes.py:352`, `core/juizes.py:1341` | C0/C1/C3. Vínculo único, geradora órfã como fallback, ambiguidade explícita e escrita atômica. `ponto/portas/regen_exportada.py:242`, `ponto/portas/regen_exportada.py:246`, `ponto/portas/regen_exportada.py:250`, `ponto/portas/regen_exportada.py:264` | Passivo lê `mudou` e encaminha pauta. `chamados/services/passivo_validado.py:509`, `chamados/services/passivo_validado.py:513`, `chamados/services/passivo_validado.py:203` | Recalcula mensal e retrata lavra. `ponto/portas/regen_exportada.py:274`, `ponto/portas/regen_exportada.py:283` | Sim, mensal e `DiaPago`. `ponto/portas/regen_exportada.py:274`, `ponto/portas/regen_exportada.py:283` | D 1/1 |
| B14 | Quando um dia é degenerado ou não avaliável? | Batida/grade | 2 | `ponto/propositor.py:34` | Cluster vizinho em `SEM_JUIZ`. `core/juizes.py:1239` | C1/C2. Disponibilidade de horas, cluster, órfãs, incoerência e delta. `ponto/propositor.py:52`, `ponto/propositor.py:57`, `ponto/propositor.py:67`, `ponto/propositor.py:71` | Seleção de propostas. `Cmd/propor_reorganizacao.py:71`, `Cmd/propor_reorganizacao.py:83` | — | Não no trajeto da proposta examinado. `Cmd/propor_reorganizacao.py:83` | D 1/1 |
| B15 | Quando o deslocamento da régua sugere erro de cadastro? | Escala | 2 | `ponto/propositor.py:217` | — | C1/C2. Dias de trabalho com marcas casadas e mediana do delta. `ponto/propositor.py:226`, `ponto/propositor.py:233`, `ponto/propositor.py:237` | Proposta e diagnóstico. `Cmd/propor_reorganizacao.py:67`, `inteligencia/calculadores.py:334` | — | Não no diagnóstico examinado. `Cmd/propor_reorganizacao.py:83`, `inteligencia/calculadores.py:334` | D 2/2 |
| B16 | Quando o plantio preenche um furo sem deslocar marcas existentes? | Batida | 2 | `ponto/propositor.py:254` | Marco do turno. `core/juizes.py:222` | C1/C2. Compara as atribuições, veta ambiguidade e exige que o slot novo fosse furo. `ponto/propositor.py:265`, `ponto/propositor.py:267`, `ponto/propositor.py:270`, `ponto/propositor.py:274` | Guarda em `chamados/services/materializacao.py:478`, prévia em `chamados/services/materializacao.py:958` e escrita em `chamados/services/materializacao.py:1533`, `chamados/services/materializacao.py:1630` | A prévia e o escritor consultam a mesma guarda com finalidades distintas. `chamados/services/materializacao.py:958`, `chamados/services/materializacao.py:1533` | Sim, autoriza passagem para registro e recálculo. `ponto/registro_batida.py:212`, `ponto/registro_batida.py:216` | D 1/1 direto, M 3/1 até a guarda, incluindo `chamados/services/materializacao.py:236` |
| B17 | Quem fica fora da aplicação do corte B de setembro? | Folha | 2/3 | `Cmd/aplicar_09_corte_b.py:92`, `Cmd/aplicar_09_corte_b.py:174` | K1/K2 e K6. `core/juizes.py:338`, `core/juizes.py:352` | C0–C3. Escopo de campos, perda acima de 0,01 h com saída real, recorte por vínculo e restauração da pessoa toda. `Cmd/aplicar_09_corte_b.py:146`, `Cmd/aplicar_09_corte_b.py:263`, `Cmd/aplicar_09_corte_b.py:274`, `Cmd/aplicar_09_corte_b.py:286` | Auxiliar, escritor e relatório. `Cmd/aplicar_09_corte_b.py:277`, `Cmd/aplicar_09_corte_b.py:296`, `Cmd/aplicar_09_corte_b.py:332`, `ponto/services/fechamento.py:1695` | Restauração pelo mesmo tipo de foto. `Cmd/desvio_o68b.py:197` | Sim, pode restaurar o mensal lido na exportação. `folha/export.py:836` | D 1/1 do auxiliar, entrada CLI em `config/crons.py:1117` |
| B18 | Que viradas de fase 12×36 entram na cura? | Escala/folha | 3 | `Cmd/censo_fase_12x36.py:339` | Vínculo. `core/juizes.py:192` | C0/C1/C2. Aplica segmentos por ordem, vigência, âncora e limite por pessoa. `Cmd/censo_fase_12x36.py:372`, `Cmd/censo_fase_12x36.py:402`, `Cmd/censo_fase_12x36.py:426` | `Cmd/censo_fase_12x36.py:268` → `colaboradores/services/vinculo.py:331`, `colaboradores/services/vinculo.py:341` | Regeneração chama o despacho comum. `ponto/portas/celula.py:448` | Sim, caminho condicional ao aplicar. `ponto/portas/celula.py:553` | D 1/1 |
| B19 | Que classe determina o destino do chamado sem marco? | Chamado | 2 | `Cmd/curar_residuo_bug115.py:39` | C16/K2. `core/juizes.py:310`, `core/juizes.py:339` | C0/C1/C2. Dia, célula, ata e candidatas selecionam a classe. `Cmd/curar_residuo_bug115.py:41`, `Cmd/curar_residuo_bug115.py:57` | `Cmd/curar_residuo_bug115.py:85`, `

[truncado em 20000 de 48806 caracteres]

## 06/12 21:23 · sessao 422cfb7fc5a8 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir a saída antes do alarme e a chamada antiga via env, depois repetir os mutantes | onde: bin/tests/test_alarme_vigia_a_sessao.sh:77

**1. Os casos exatos da c1 foram curados.** Reexecutei os três na c1 e na c2. A c1 deu `rc=0` nos três. A c2 deu `rc=1` com o diagnóstico esperado. `bin/tests/fixture_alarme_crons.py:25`, `bin/tests/test_alarme_vigia_a_sessao.sh:134`, `bin/tests/test_alarme_vigia_a_sessao.sh:174`.

| Caso | Resultado na c2 |
|---|---|
| Horário `#*/20` | Vermelho por alarme ausente. O render preserva o `#` e o selo descarta a linha comentada. `app/config/crons.py:1934`, `bin/tests/test_alarme_vigia_a_sessao.sh:113` |
| `false &&` antes do alarme | Vermelho por alarme ausente. O selo reconhece `false` e pula o ramo à direita de `&&`. `bin/tests/test_alarme_vigia_a_sessao.sh:87`, `bin/tests/test_alarme_vigia_a_sessao.sh:94`, `bin/tests/test_alarme_vigia_a_sessao.sh:100` |
| `bash -e …/bin/alarme_sem_fatia.sh` | Vermelho por chamada antiga. O leitor passa por `-e` e identifica o caminho do script. `bin/tests/test_alarme_vigia_a_sessao.sh:44`, `bin/tests/test_alarme_vigia_a_sessao.sh:74`, `bin/tests/test_alarme_vigia_a_sessao.sh:136` |

**2. Os três casos originais continuam vermelhos, com duas escapadas fora da matriz.** Remover a declaração ou deixá-la só em comentário Python deu `rc=1` por alarme ausente. Acrescentar `bash …/bin/alarme_sem_fatia.sh` deu `rc=1` por chamada antiga. A ausência do arquivo do alarme também tem uma guarda explícita. `bin/tests/fixture_alarme_crons.py:22`, `bin/tests/test_alarme_vigia_a_sessao.sh:12`, `bin/tests/test_alarme_vigia_a_sessao.sh:134`.

1. **Alarme inalcançável passa verde.** Prefixei a única entrada da sessão com `exit 0;`. O selo deu `rc=0`, embora o Bash encerre antes de chegar ao alarme. O leitor volta a considerar ativo o trecho após `;`. Confirmei a execução do Bash com um marcador inofensivo. `bin/cron_run.sh:11`, `bin/tests/test_alarme_vigia_a_sessao.sh:84`, `bin/tests/test_alarme_vigia_a_sessao.sh:100`.
2. **Chamada antiga via `env` passa verde.** Mantive a sessão e acrescentei `env bash -e …/bin/alarme_sem_fatia.sh`. O selo deu `rc=0`. O leitor registra `env` como comando e deixa de examinar o Bash que ele inicia. Confirmei a execução com um script inofensivo fornecido pela entrada padrão. `bin/cron_run.sh:11`, `bin/tests/test_alarme_vigia_a_sessao.sh:96`, `bin/tests/test_alarme_vigia_a_sessao.sh:108`, `bin/tests/test_alarme_vigia_a_sessao.sh:136`.

**3. Verde local sem crontab real.** Com `crontab` substituído por uma função que retorna `125` e `TMPDIR` inexistente, a base deu `rc=1`, a c2 sem mutação deu `rc=0` e os seis mutantes deram `rc=1`. A c2 lê `crons.py` da cópia e renderiza o recorte dos dois alarmes. O render integral da cópia ainda deu `CronNaoCabe` para `sombra.sh` (03:56, antes do piso de 04:05). `bin/crons.sh check` permanece responsável pela comparação com o crontab instalado. O bwrap recusou a criação do namespace. Execução dentro do bwrap, crontab instalado e produção [nao verificado]. `bin/tests/test_alarme_vigia_a_sessao.sh:32`, `bin/tests/test_alarme_vigia_a_sessao.sh:122`, `app/config/crons.py:270`, `app/config/crons.py:350`, `bin/crons.sh:27`, `bin/suite_impacto_host.sh:47`.

**4. Quem mais lê.** A suíte de impacto e a régua executam o selo pelo glob `test_*.sh`. O atalho de carimbo da régua fica antes do glob. O pre-push usa chamadas explícitas para outros selos e consulta o carimbo da régua para decidir sobre o arsenal. A busca pelo nome exato do selo encontrou apenas o próprio arquivo entre os selos versionados. A fixture o cita na docstring e fica fora do glob. `bin/suite_impacto_host.sh:7`, `bin/regua.sh:84`, `bin/regua.sh:138`, `bin/pre-push.sh:14`, `bin/pre-push.sh:38`, `bin/pre-push.sh:65`, `bin/tests/test_alarme_vigia_a_sessao.sh:175`, `bin/tests/fixture_alarme_crons.py:1`.

**5. A c2 está fora da pétrea.** Apliquei as regras do wrapper aos caminhos e aos textos da base e da cópia. O selo e a fixture ficam fora da lista fechada. `app/config/crons.py`, `.claude/` e `.git*` ficam fora da mudança. O diff direto contra `c7f51db7a` mostra também 12 exclusões no `RELATO.md`. Elas vêm de dois commits que ficaram no lado do main. A simulação de merge pela base comum trouxe apenas o selo e a fixture. `bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:297`, `bin/codex_pergunta.sh:347`, `app/docs/RELATO.md:724` em `c7f51db7a`.

_11097 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
