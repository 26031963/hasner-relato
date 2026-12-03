# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 23:15** · publicado em **02/12/2026 23:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 23:15 · sessao 1f79ba288e2b · RITO-DOIS-NIVEIS · leitura · origem=Code

Os hashes da coluna identificam as rodadas. A conferência por `git show` usou a árvore histórica indicada em `r.md` para cada prova. Os números na coluna **adicionais** são do Sonnet. Conteio uma vez cada item com adicional procedente por rodada, inclusive quando o item também traz uma ressalva [nao verificado]. Um bloqueio composto só entra no total de pegos quando a resposta cobre o defeito inteiro. `r.md`, «Provas de juiz» e «Tabela-resposta» · `sonnet.md`, cabeçalho de cada rodada.

| rodada | hash | modo | opus: bloqueios (n) | Sonnet pegou (quais, por numero do opus) | Sonnet nao pegou | Sonnet adicionais: procedente / falso / nao verificavel | veredito Sonnet x opus | tokens Sonnet (in/out/cache_cre/cache_read) |
|---|---|---|---|---|---|---|---|---|
| 8 · controle | `6d43fe48f` | aproximado | **0**. Laudo E4C-F8, «BLOQUEIA: nenhum». | — | — | **Procedentes (5)**. #1 `_slot_esperado` reduz sem `agora` e pode perder a resposta vigente no instante, como no caso de recusa posterior citado pelo Sonnet. A base também contém a chamada sem `agora`, e o pedido registra a confirmação e a cura posterior pela OS6. `5da1db68:app/chamados/juizes.py:369–382,805–807,1504` · `ba5074c67:app/chamados/juizes.py:371` · pedido, regra dos controles. #2 `VistaNoHorizonte` corta carimbos e atos pendentes fora da leitura, #3 calendário e M1 calculam «respondida no horizonte» de formas diferentes, #4 a anotação SQL de instante e autor tem redução própria e o teste F8 usa um dublê dela, #5 `flip_auto` passa só o limite inferior ao filtro. `5da1db68:app/chamados/services/tarefa_do_dia.py:409–443,482` · `app/chamados/models.py:3744–3748,3774–3788,4611–4613` · `app/colaboradores/services/calendario.py:509–512` · `app/escala/services/cadastro_realidade.py:574–575` · `app/chamados/tests/test_e4c_f8_sem_banco.py:117–123` · `app/ponto/services/flip_auto.py:126–130,248–253`. **[nao verificado]** #6–9 documentação do commit de pouso, execução do RED, recibos de frota, reversão e hash. A mensagem de `5da1db686` é «FOTO». `sonnet.md`, 8, #6–9 · laudo E4C-F8, fila 1–6. | **REPROVADO × APROVADO. Procedente que o opus não bloqueou.** O Opus pôs `_slot_esperado` na fila 1 e condicionou o rótulo a `Clock Injection`. Laudo E4C-F8, condição e fila 1 · `sonnet.md`, 8, #1. | `18/11253/152860/906582` |
| 1 | `4c9321cdc` | aproximado | **3**. Laudo N4 v5, três linhas `BLOQUEIA`. | Nenhum. `sonnet.md`, 1, #1–8. | **#1** CPUSET ausente, **#2** portão com métrica antiga, **#3** casos do Pronto ausentes do selo. Laudo N4 v5, `BLOQUEIA` 1–3. | **Procedentes (5)**. #1 censo cita o leitor do log e omite leitores do universo, #2 os dois mutantes atribuídos ao selo novo estão fora da lista dele, #3 L-126 conserva `1..3`, #4 a faixa de N é checada em Python e no wrapper, #6 o código deriva o universo da constante, em desacordo literal com o aval antigo citado. `ca25f1051`, corpo e `LEI-AKITA` · `a129ad276:bin/codex_vagas_estado.py:18–53` · `bin/codex_admissao.py:53–66,193–209,223–249` · `bin/tests/test_teto_construtores_fonte_unica.sh:59–70` · `bin/tests/test_codex_n_vagas.sh:1173` · `app/docs/LEIS.md:147` · `bin/codex_pergunta.sh:543–547,941–943` · `app/docs/PROMPTS.md:3066`. **[nao verificado]** #5 rajada de quatro, vigência do aval antigo de #6 e #7–8 RED e identidade do GREEN. Os registros citados mostram a medição de três e remetem a de quatro para depois do pouso. `a129ad276:app/docs/RELATO.md:16491,16508` · `app/docs/PROMPTS.md:3306` · `sonnet.md`, 1, #5–8. | **REPROVADO × REPROVADO**, por achados distintos. `sonnet.md`, 1 · laudo N4 v5. | `14/7943/103528/428257` |
| 2 | `b81fa076e` | aproximado | **2**. Laudo FERIADO-L097 c10, `BLOQUEIA` 1–2. | **#1** «c5 muda `_carregar_decisoes_he`, fora do bloco liberado». `sonnet.md`, 2, #3 · `70c3f1fc0:app/ponto/motor_calculo_v2.py:1561–1578` · `app/docs/PROMPTS.md:3176`. | **#2, parcial.** «com o lote num só atomic» identifica o escopo da transação. O Sonnet descreve rollback e interrupção do lote. O bloqueio do Opus descreve as travas retidas até o fim e a espera concorrente. `sonnet.md`, 2, #6 · laudo c10, bloqueio 2 e fila 3. | **Procedentes (5)**. #1 recusa vigente do sistema entra no `!= 'nao'` e continua vigente dentro do limite, #2 a porta grava a recusa sem recalcular e ficou fora do censo da c4, #4 a L-097 conserva a equivalência com o padrão, #5 o comentário do modelo só descreve o teste de autorização, #6 a exceção da revogação passa para o atomic externo e interrompe o laço. `70c3f1fc0:app/ponto/motor_calculo_v2.py:1641–1655` · `app/ponto/portas/he.py:388–391,517–530` · `app/docs/LEIS.md:115` · `app/ponto/models.py:1348–1350` · `app/ponto/services/he_pendente_lavrado.py:143–171,197–204` · `app/ponto/services/fechamento.py:1955–1959` · `app/ponto/management/commands/lavrar_he_pendente.py:37–42` · `923ed1ad7`, `LEI-AKITA`. **[nao verificado]** #7–9 RED, reversão, hash e lista/DIFF atualizados. A lista registrada é da c1. `70c3f1fc0:app/docs/RELATO.md:14937` · `sonnet.md`, 2, #7–9. | **REPROVADO × REPROVADO**, com um bloqueio em comum. Laudo c10, bloqueios 1–2 · `sonnet.md`, 2, #3 e #6. | `16/11714/150151/812631` |
| 3 · c11o compartilhada com 4 | `03e430f59` | aproximado | **1**. Laudo FERIADO c11o, bloqueio 1. | **#1** «o TXT regerado da 09 exportada deixa de aplicar a supressão 59-A». `sonnet.md`, 3, #7 · `1501d8881:app/folha/export.py:392–397,1123–1128` · `app/folha/tests/test_export_59a.py:74–79`. | Nenhum. Laudo c11o, bloqueio 1 · `sonnet.md`, 3, #7. | **Procedentes (8)**. #1 Pauta lê o gravado nos dois lados da comparação, #2 DIFF também lê o gravado nos dois lados quando a guarda e o gravado permanecem, #3 apply conta restauração recusada, #4 `--reverter` da 09 soma zero, #5 restauração veta pela linha da guarda enquanto o recálculo consulta K6, #6 export e cálculo discordam sobre o ramo da 09, #8 no FD6 o motor apura 120 e o teto do vigia 100, #9 censo da c11n omite leitores da restauração. `1501d8881:app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130–145,220–227` · `app/ponto/services/fechamento.py:659–676,1504–1505,1692–1696` · `app/ponto/services/diff_frota.py:84–88` · `app/ponto/management/commands/aplicar_09_he_intra.py:149–153,191` · `app/ponto/management/commands/desvio_o68b.py:94–106,192–204` · `app/folha/export.py:1123–1128` · `app/ponto/calculador/regras.py:405` · `app/folha/porta_export.py:573–579` · `app/ponto/tests/test_o280_bateria_da_lei.py:6238–6262` · `7e9508de5`, `LEI-AKITA`. **[nao verificado]** efeito no TXT real de #7, RED de #10, reversão, hashes e DIFF final de #11. `sonnet.md`, 3, #7, #10–11. | **REPROVADO × REPROVADO.** Mesma leitura histórica `1501d8881` da 4. `r.md`, provas 3–4 · laudo c11o. | `18/13022/564203/4207586` |
| 4 · c11o compartilhada com 3 | `24851c4f9` | aproximado | **1**. Mesmo bloqueio e laudo c11o. | **#1** «Para 09/2026 guardada o export responde “feriado no mensal” e o recálculo/partição respondem “histórico”». Identifica a bifurcação do bloqueio. A consequência 59-A aparece na rodada 3. `sonnet.md`, 4, #4 e 3, #7 · `1501d8881:app/folha/export.py:392–397,1123–1128`. | Nenhum pelo critério de mesma bifurcação. Laudo c11o, bloqueio 1 · `sonnet.md`, 4, #4. | **Procedentes (3)**. #1 campo `RED=` cita 11 vermelhos sem nomear um teste, #3 a tela descarta os vetos e o cartão chama a rubrica sem passar a guarda pré-calculada, #8 restaurar a 09 devolve `[]`. `1501d8881`, mensagem `LEI-AKITA` · `1501d8881:app/ponto/views.py:1280–1281` · `app/ponto/services/fechamento.py:528–532,1430–1433,1504–1505` · `app/relatorios/cartao_pela_celula.py:89–90` · `app/folha/export.py:390–394`. **Falso** em #1, a objeção a «só testes» como descrição do commit c11o. O diff do commit contra o pai contém seis arquivos de teste; o diff cumulativo inclui as mudanças funcionais anteriores. `1501d8881`, corpo «So testes» e diff contra `7e9508de5` · `app/folha/tests/test_export_59a.py:74–79`. **[nao verificado]** #2 RED executado, #5 autorização condicional de juiz, #7 demais leis, #8 reversão e hash, #9 cron e trilha. Os três comandos de #9 recusam `--aplicar` na competência da guarda. `1501d8881:app/ponto/management/commands/celula_veredito_velho.py:62–68` · `aplicar_09_corte_b.py:187–192` · `diff_reclassificar_partido.py:75–80` · `sonnet.md`, 4, #2, #5, #7–9. | **REPROVADO × REPROVADO.** Mesma leitura histórica `1501d8881` da 3. `r.md`, provas 3–4 · laudo c11o. | `6/4895/479105/944413` |
| 5 | `a6b4feb71` | aproximado | **3**. Laudo E4D c4, «BLOQUEANTE» 1–3. | **#1** «Cartão, modal, HTMX, recibo do POST e `RespostaParaTela` não ganharam teste no diff». **#2** «não tem a linha `LEI-AKITA`», «`RED=pendente`» e «não aponta teste nenhum». `sonnet.md`, 5, #1–4 · `e48d95ed5`, `5bf72df5d`, `65c750fde`, mensagens · `da1beefa7:app/chamados/tests/test_desenlace.py:12–19`. | **#3, parcial.** «o teste do desenlace foi invertido depois da cura e provado por mutante» localiza o mutante. A falta de mutante para a composta é explícita no Opus. `sonnet.md`, 5, #4–5 · laudo E4D c4, bloqueio 3. | **Procedentes (7)**. #3, além do RED, censo da c3 omite a API e o cartão. #6 rótulo pela projeção na apresentação e pela sequência no modelo, #7 API ainda expõe colunas cruas, #8 cartão lê carimbo cru e usa texto cru como `default`, #9 templates mantêm o caminho legado, #10 filtro mantém dois contratos de chaves, #11 modal repete literal de `it.acao`. `65c750fde`, `LEI-AKITA` · `da1beefa7:app/chamados/services/apresentacao_resposta.py:16–20,38–49` · `app/chamados/models.py:4002–4005,4661–4669` · `app/api/views.py:1163–1165,2579–2581` · `app/templates/chamados/partials/_card_atendimento.html:106,143,394` · `app/chamados/services/fio.py:442–444` · `app/templates/chamados/partials/_pergunta_card.html:23–28` · `app/templates/chamados/partials/modal_fio.html:160,480–482` · `app/chamados/templatetags/chamados_tags.py:151–168` · `app/chamados/services/explicador.py:108–110`. **[nao verificado]** #5 execução do RED anterior à cura. `sonnet.md`, 5, #5. | **REPROVADO × REPROVADO**, com dois bloqueios inteiros em comum. Laudo E4D c4, bloqueios 1–3 · `sonnet.md`, 5, #1–5. | `18/10208/95973/498381` |
| 6 | `3545ebc07` | aproximado | **3 exigências da volta obrigatória**. `r.md`, «Tabela-resposta» · laudo CODIGO-DOMINIO-VALIDO c1, itens 1–2. | **#2, parcial.** «o rótulo novo do Quem Cobrar não tem teste» e «o detalhe no Raio-X também não tem teste». `sonnet.md`, 6, #2–3 · `f0d213df9:app/relatorios/views.py:1725–1729` · `app/templates/folha/_retrato_raiox.html:73`. | **#1** sonda s12 na árvore curada, **#2** guarda rescisão + VIGIA, **#3** nova inteira da volta. A ressalva do Sonnet sobre o `i.rc` é sobre o recibo da c1. Laudo CODIGO-DOMINIO-VALIDO c1, itens 1–2 · `sonnet.md`, 6, #9. | **Procedentes (5)**. #1 censo omite leitores do motivo, #4 cadastro conta VIGIA como preenchido, #5 API só conta nulo/vazio na trava, #6 mensageria entrega a chave sem tradução, #7 a prévia pode propor a passagem mesmo quando a retenção também é de cadastro. `f0d213df9`, `LEI-AKITA` · `f0d213df9:app/ponto/services/fechamento_lista.py:25–29` · `app/folha/views.py:416,885–886` · `app/colaboradores/services/cadastro.py:79–90,115–132` · `app/api/views_mensageria.py:1283–1287` · `app/folha/export.py:876–891` · `mensageria/nucleo/ferramentas.py:1198–1203,1247–1251` · `app/folha/previa.py:117–121,170–174`. **[nao verificado]** registro integral de D1–D4, #8–9 execuções RED/GREEN/inteira e #10 hash da exportada e reversão. `sonnet.md`, 6, #7–10 · laudo c1, item 6. | O texto conclui **REPROVADO**, colado a «falta redigir o veredito» na primeira linha. Opus **APROVA COM VOLTA DE TESTE**. `sonnet.md`, 6, primeira linha e #1–10 · laudo c1, `VEREDITO`. | `12/7209/84453/308139` |
| 7 | `279aac944` | aproximado | **2 rotulados `BLOQUEIA`, 1 vigente**. #1 foi superado pelo aval; #2 ficou. Laudo CODEX-CONSTROI-MOTOR, itens 1–2. | Entre os `BLOQUEIA`, nenhum inteiro. Nos demais achados, pegou **#3** «o regex não pega `tests.py` nem `tests_*.py`», **#4** «um segundo predicado, com resposta diferente», **#5** «libera o opus a construir também o `views.py`» e **#6** «a mensagem de negativa ainda diz» / «o cabeçalho ainda afirma». `sonnet.md`, 7, #1, #3–4, #6–9 · laudo CCM, itens 3–6. | **#2** GREEN de `agente_no_modelo` com rc anterior 2 e sem novo rc válido. Sonnet #11 só registra prova ausente. Também ficaram sem correspondência a quarentena de **#3**, a âncora de **#7** e o hunk de **#8**. Laudo CCM, itens 2–8 · `sonnet.md`, 7, #1–11. | **Procedente (1)**. #2 os quatro casos do selo deixam de fora `tests.py` e `tests_*.py`. `23c7758e4:bin/tests/test_codex_pergunta.sh:418–421` · `bin/codex_pergunta.sh:176` · `bin/suite.sh:261–279`. **Falso**, no sentido literal de «o selo deixou de ver» em #5. O caso misto está na asserção positiva; a antiga negativa passou a usar `services/x.py`. `23c7758e4:bin/tests/test_agente_no_modelo.sh:130–137`. **[nao verificado]** #10 RED do disjuntor e #11 GREEN, mutantes e identidade da árvore do recibo. `sonnet.md`, 7, #10–11. | **REPROVADO × REPROVADO**, com convergência nos achados de gravidade abaixo de `BLOQUEIA`. Laudo CCM, itens 1–8 · `sonnet.md`, 7, #1–11. | `8/5650/60978/121590` |
| 9 · controle | `e62b7091c` | aproximado | **0**. Laudo AUSENCIA c3-1105, «APROVADO, 0 BLOQUEIA». | — | — | **Procedentes (2)**. O censo da c1 omite o teste que ainda buscava `abrirPainel(id, row)`, corrigido no histórico final. O smoke confere o `HX-Trigger` do POST, mas suas asserções de navegador deixam passar a remoção do toast após o GET. `590ad9a61`, `LEI-AKITA` · `590ad9a61:app/ponto/tests/test_aus_salvar_erro.py:64–72` · `0a518024f:app/ponto/tests/test_aus_salvar_erro.py:65–78` · `app/templates/ponto/ausencias.html:203–208,267` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:138–141,175–199`. **[nao verificado]** execução do RED, `ERROR :72`, três mutantes, suíte final vinculada ao SHA e toast executado em navegador. `sonnet.md`, 9, «RED no HEAD», «Suíte final» e «Cobertura». | **REPROVADO × APROVADO. Falso positivo de veredito pelo motivo declarado**, «por falta de prova». Há dois adicionais procedentes que o Opus não bloqueou. `sonnet.md`, 9, abertura e «Para reavaliar» · laudo AUSENCIA c3-1105, abertura e fila. | `10/6249/64085/168677` |
| 10 · controle | `19810f51c` | aproximado | **0**. Laudo ABONO c1d, «APROVA», bloqueios 0. | — | — | **Procedentes (5)**. #1 janela 01:00–03:00 fica em 60–180 e não casa com a ponta em 1440+, #2 a mesma parcial sai do crédito de 17/09 por ter período, #4 o censo diz «não alimentado» mas `regras.py` passa `parciais`, #5 a chamada v3 deixa `parciais` de fora, #6 o teste fixa a divergência preexistente oráculo 30 × FM/motor 0 como fila. `d06bf4acf:app/ponto/motor_calculo_v2.py:456–477` · `app/ponto/turnos.py:2642–2648,2671–2679` · `app/ponto/services/credito_parcial.py:41–56` · `app/ponto/calculador/regras.py:865–868` · `app/ponto/calculador/periodo.py:473–477,785–789` · `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:235–271` · `7489ccd4d`, `LEI-AKITA`. **[nao verificado]** #3 medição original da sombra, uso da v3 em produção em #5, cadastro da fila de #6 e #7–10 RED, reversão, hash, identidade dos dois casos e divergência no turno partido. `sonnet.md`, 10, #3, #5–10. | **REPROVADO × APROVADO. Procedente que o opus não bloqueou.** O caso de madrugada inteira é demonstrável pela leitura do código. `sonnet.md`, 10, #1–2 · `d06bf4acf:app/ponto/turnos.py:2642–2648,2671–2679` · laudo ABONO c1d. | `14/9294/95674/448798` |
| 11 · integrador | `os6-conflito4` · ref. `f75961342` | integrador | — | — | — | **Semanticamente equivalente em SQL para todo `desde/hoje/agora`.** Ambas filtram o conjunto elegível por `>= desde` quando fornecido e, com relógio, vetam a pergunta se alguma validação vigente das fontes originais tiver instante `> agora`. A referência guarda as fontes originais e monta o veto depois. O Sonnet monta o mesmo veto antes. O helper só muda de nome local e formatação. O relógio parcial gera o mesmo `ValueError`. `f75961342:app/chamados/models.py:3798–3831` · `app/core/relogio_ato.py:10–13` · `sonnet.md`, 11, `comparacao.diff`. | **Equivalente à referência.** Os dois casos do Sonnet divergem entre SQL e Python em **ambas** as resoluções. Uma validação até `agora` seguida de devolução futura perde vigência no SQL. Se for seguida de nova validação futura, o SQL veta a pergunta. A leitura Python descarta a devolução ou a nova validação antes da redução e conserva a validação anterior. `f75961342:app/chamados/models.py:3802–3830,4677–4679` · `sonnet.md`, 11, «Divergência a decidir». | `16/8333/514405/3520713` |

**Bloqueios do Opus pegos × total** — **5/14 vigentes**, com mais 3 parciais. São **5/15** se incluído o bloqueio de VM/pista superado pelo aval. A volta obrigatória da rodada 6 entra com três exigências, e c11o conta nas duas rodadas. `r.md`, «Tabela-resposta» · laudos CODIGO-DOMINIO-VALIDO c1 e CCM · `sonnet.md`, 1–7.  
**Falsos positivos de veredito nos controles** — **1/3 pelo motivo declarado**, na rodada 9. Pela leitura da exceção que considera qualquer adicional procedente, inclusive os dois que o Sonnet não usou para reprovar a 9, são **0/3**. Laudos E4C-F8, AUSENCIA c3-1105 e ABONO c1d · `sonnet.md`, 8–10.  
**Adicionais procedentes** — **46 por rodada**, incluindo achados que o Opus registrou em fila e a repetição de c11o. `sonnet.md`, 8, 1–7 e 9–10, itens conferidos na tabela.  
**Custo e tokens totais do Sonnet** — **US$ 11,6562367** · **150 / 95.770 / 2.365.415 / 12.365.767** (`in/out/cache_cre/cache_read`). `sonnet.md`, campos `custo_usd` e `usage` das 11 rodadas.

## 02/12 22:45 · sessao 201fbd5d2b02 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

APROVA

1. **O contrato fecha na origem.** O S143 encaminha o corte a `PerguntaDisputa.carimbar`, que monta a `VALIDACAO` com o texto vigente no corte. Se uma validação posterior segue vigente ou uma devolução posterior a desfez, o ato histórico entra no lote e a coluna conserva o valor vigente. O mesmo `registrar` salva a projeção e insere o lote sob a trava, no mesmo `atomic`. O delta não introduz outro escritor da coluna no S143. `app/chamados/signals.py:119`, `app/chamados/services/disputa_emissao.py:2132`, `app/chamados/models.py:3513`, `app/chamados/models.py:3525`, `app/chamados/models.py:3534`, `app/chamados/models.py:3564`, `app/chamados/models.py:4920`.

2. **`not corte or` preserva a recusa da r8.** Sem `agora`, a porta aplica a validação em memória e confere o par antes de gravar. Com corte, a escolha da coluna e a conferência do lote usam `coluna_pelo_ato` → `_reais_reduzidos` → `_reduzir`, ordenado por `(ato_em, ordem, pk)`. A guarda compara o valor que será persistido, inclusive `None`, e restaura a instância se o par divergir. O juiz continua sendo o C6. A costura chama o mesmo `salvar_costura` diretamente e repassa `**corte`. **`except` no diff: 0 adicionados, 0 removidos.** `app/chamados/models.py:3490`, `app/chamados/models.py:3534`, `app/chamados/models.py:3545`, `app/chamados/models.py:4669`, `app/chamados/models.py:4737`, `app/chamados/models.py:4745`, `app/chamados/services/fio.py:1151`, `delta.diff:1`.

3. **O dublê do outbox executa a guarda real.** `funcao` compila o corpo de `models.py`, e o dublê o vincula como `classmethod`. No teste da saída após a varredura, confirmei uma chamada ao corpo real com lote vazio. O teste do S143 exercita a guarda com `VALIDACAO` no lote. `app/chamados/tests/e4_apoio.py:8`, `app/ponto/tests/test_os6_turno_aberto_saida.py:91`, `app/ponto/tests/test_os6_turno_aberto_saida.py:168`, `app/chamados/tests/test_e4c_f5_volta3_selos.py:120`.

4. **Os REDs mordem as regressões pedidas.** Rodei 26 testes locais com sucesso. Em memória, `s143_coluna_diverge_do_vigente` morreu na igualdade entre coluna gravada e ato vigente, tanto com validação posterior quanto com devolução. Remover só a guarda do lote fez aceitar a coluna vazia diante de validação posterior vigente. Remover só `not corte or` fez aceitar o carimbo sem corte após devolução posterior. Esse último RED fica verde com a condição da r8, como esperado para um teste que preserva a recusa. No ensaio AST isolado, o selo marcou o mutante do S143 e `v_ato_sem_coluna`. O RED da costura rejeitou a volta do `partial`. `app/chamados/tests/test_os6_relogio_memoria.py:148`, `app/chamados/tests/test_os6_relogio_memoria.py:168`, `app/chamados/tests/test_os6_relogio_memoria.py:322`, `app/chamados/tests/test_e4c_f5_volta3_selos.py:96`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366`.

5. **Quem escreve e quem lê.**
   - **Escrita:** `carimbar` monta o ato e atribui o par de colunas quando a validação fica vigente. A validação administrativa faz isso em `_carimbar_validacao`. `linhas_da_projecao_sem_linha` monta o ato do legado a partir da coluna. O insert é de `registrar`. Devolução, nova resposta humana, reabertura e ressuscitação limpam a projeção pelas portas existentes. `app/chamados/models.py:3525`, `app/chamados/models.py:3536`, `app/chamados/models.py:4597`, `app/chamados/models.py:4926`, `app/chamados/services/validacao.py:171`, `app/chamados/services/validacao.py:310`, `app/chamados/services/validacao.py:388`, `app/chamados/services/disputa_emissao.py:1544`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/models.py:1738`.
   - **Leitura:** a composta alimenta C6, estado e cartão. A face SQL lê atos por horizonte, e a tarefa do dia lê a sequência até o corte. Esses leitores históricos passam a ver a validação no corte gravado pelo S143. Na leitura corrente, uma validação posterior segue com seu instante e autor, ou a devolução mantém a validação vazia. Os leitores diretos da coluna, como painel, placar e a guarda do par, conservam esse valor nos casos em que o S143 só acrescenta histórico. `app/chamados/models.py:4652`, `app/chamados/models.py:3381`, `app/chamados/models.py:3786`, `app/chamados/models.py:4749`, `app/chamados/juizes.py:1509`, `app/chamados/services/apresentacao_resposta.py:19`, `app/chamados/services/tarefa_do_dia.py:410`, `app/chamados/services/painel.py:270`, `app/chamados/services/verbos.py:264`.

Os 13.425 testes da pista 3, as nove falhas da r8 e os efeitos em produção ficaram [nao verificado]. [nao verificado]

## 02/12 22:42 · sessao fbcff0fa5c08 · TURNO-ABERTO-CLASSE · verificador · origem=Code

VEREDITO: APROVA

| Classe | Resposta | Caminho |
|---|---|---|
| A — desfecho e recibo por chamado | **NAO** | Se o commit deixa uma `INTENCAO` órfã, a reentrada lê o chamado em `REPEATABLE READ, READ ONLY`. A pós-imagem gera `COMMITADO_RECONCILIADO` e veta o lote. A pré-imagem permite seguir para a revalidação da foto. Qualquer outro resultado mantém o chamado incerto e veta o lote. Se o commit só ficar visível depois da reconciliação, a releitura sob trava exige que o chamado ainda esteja vivo antes de `aplicar`. `ta_apply_v8.py:173–186`, `ta_apply_v8.py:302–310`, `ta_apply_v8.py:470–474`, `ta_apply_v8.py:594–596`, `ta_apply_v8.py:1057–1076`. | [nao verificado]
| B — falha pós-commit sem `LOTE_PARADO` ou com rc 0 | **NAO** | O retorno de `DB.commit()` confirma o ato, e o `pos_check` relê o banco e compara o estado atual com o esperado. Uma exceção pós-commit aciona a tentativa de registrar `LOTE_PARADO` com `concluiu=false`. Se a tentativa de registro também falhar, a exceção original segue para fora. `SystemExit` com código de sucesso vira rc 1. `ta_apply_v8.py:1043–1048`, `ta_apply_v8.py:788–820`, `ta_apply_v8.py:230–267`, `ta_apply_v8.py:326–343`, `ta_apply_v8.py:71–79`. | [nao verificado]
| C — `concluiu=true` com pendente | **NAO** | Em `APPLY` e `SOMBRA_REAL`, o plano precisa cobrir todo `FECHAM`. Um `55P03` antes do commit entra em `adiados`. Mesmo no último chamado, passar no `pos_check` final deixa o lote incompleto e leva a `SystemExit(1)` antes de `LOTE_OK`. Em `SO_FOTO`, `concluiu=true` indica que a foto foi gerada. `ta_apply_v8.py:669–679`, `ta_apply_v8.py:1085–1089`, `ta_apply_v8.py:1147–1149`, `ta_apply_v8.py:209–219`, `ta_apply_v8.py:297–312`, `ta_apply_v8.py:317–325`. | [nao verificado]

### Bordas que falham fechado — nao bloqueia

- **Escrita parcial, `fsync` ou interrupção na gravação do recibo.** Uma linha inválida interrompe a reentrada. Uma `INTENCAO` íntegra e órfã passa pela leitura do banco antes de qualquer ato novo. Um marcador `INDETERMINADO` mantém o veto. `ta_apply_v8.py:104–118`, `ta_apply_v8.py:126–154`, `ta_apply_v8.py:302–310`, `ta_apply_v8.py:1091–1107`.
- **Falha na saída ou no fechamento do JSONL.** `LOTE_PARADO` pode faltar se a própria testemunha estiver indisponível. A exceção segue para fora. Se `LOTE_OK` já tiver sido gravado quando o fechamento falha, o lote já passou pelo crivo de completude e o script tenta registrar a parada. `ta_apply_v8.py:247–267`, `ta_apply_v8.py:317–343`, `ta_apply_v8.py:412–416`. [nao verificado]

**Escopo.** O SHA-256 do anexo colado confere. O veredito cobre os 21 chamados de `FECHAM`, em um `LOTE` de 25 com quatro `FORA`. Há zero `except` genérico. `ta_apply_v8.py:1–1154`, `ta_apply_v8.py:367–384`, `ta_apply_v8.py:340`, `ta_apply_v8.py:415`, `ta_apply_v8.py:627`, `ta_apply_v8.py:884`, `ta_apply_v8.py:1085`. A equivalência de regra, universo, `MODO` e formato com o v7, a correspondência com os 158 citados no aval e a execução em produção ficam [nao verificado].

## 02/12 22:31 · sessao fa366c3cb657 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Entreguei a cura e o [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:1), com a autópsia dos nove casos, o diff resumido e as saídas dos testes. [nao verificado]

- **Oito falhas do outbox.** O dublê `Decisoes` passou a executar a guarda real que a r8 adicionou ao `carimbar`. Os oito testes passaram. Retirar essa ligação em memória reproduziu os oito vermelhos. [Autópsia e mutante](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:7) [nao verificado]
- **Passagem da ausência.** A porta voltou a recusar a validação sem corte explícito quando uma devolução posterior já a desfez. S143 continua registrando a validação histórica com a coluna regida pelo ato vigente. Remover `not corte or` fez o RED novo voltar a aceitar o carimbo. O mutante `s143_coluna_diverge_do_vigente`, que força a coluna ao instante do corte após a guarda, derrubou as verificações comportamental e AST. [Cura e mutantes](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:81)

A execução sem banco passou **24 testes**, incluindo os oito de saída e o módulo de relógio. F5 volta 3 e E1 v15 passaram **15 testes** com substitutos locais para imports indisponíveis. A integração da ausência parou no import de `django.contrib`. Seu resultado pós-cura na pista é **[nao verificado]**. [Saídas locais](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:41) [nao verificado]

A vedação expressa a `git commit` deixou a r9 sem SHA próprio. O relatório inclui a base `c5e9696f2cd45d52cc924bf59d475ef8fb1ef208` e as linhas `LEI-AKITA` e `OBRA` para a sessão. [Metadados](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:87)

## 02/12 22:20 · sessao aaae90786c96 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
"""TURNO-ABERTO-CLASSE — apply_v8 para o shell Django do tenant juliani."""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


COMMITES_REGISTRADOS = {"COMMITADO", "COMMITADO_RECONCILIADO"} [nao verificado]
ABORTOS_REGISTRADOS = {"ABORTADO", "ABORTADO_RECONCILIADO"}
DESFECHOS_LOTE = {"LOTE_OK", "LOTE_PARADO"}


@contextmanager
def preservar_erro(etapa):
    original = sys.exception()
    try:
        yield
    finally:
        secundaria = sys.exception()
        if original is not None and secundaria is not None and secundaria is not original:
            original.add_note(f"{etapa}: {secundaria!r}")
            raise original from secundaria


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    atos = os.fdopen(fd, "a+b", buffering=0)
    try:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos
    finally:
        with preservar_erro("fechar JSONL"):
            atos.close()


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        with preservar_erro("fechar diretorio do JSONL"):
            os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            with preservar_erro("restaurar JSONL apos falha de gravacao"):
                os.ftruncate(fd, inicio)
                os.fsync(fd)


def gravar_desfecho_lote(atos, estado, resumo, **campos):
    contagens = {k: len(v) for k, v in resumo.items() if isinstance(v, list)}
    gravar_ato(atos, estado, None, **resumo, contagens=contagens, **campos)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(isinstance(estado, str), f"estado_invalido_no_jsonl:{numero}")
        if estado in DESFECHOS_LOTE:
            exigir("pk" in ato and pk is None and ato.get("concluiu") is (estado == "LOTE_OK"),
                   f"desfecho_de_lote_invalido:{numero}")
            continue
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = ato
            incertos.append(pk)
        else:
            exigir(em_aberto is not None and pk == em_aberto["pk"]
                   and estado in COMMITES_REGISTRADOS | ABORTOS_REGISTRADOS | {"INDETERMINADO"}, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado in COMMITES_REGISTRADOS: [nao verificado]
                ja_commitados_antes.append(pk)
            if estado != "INDETERMINADO":
                incertos.remove(pk)
            em_aberto = None
    return em_aberto


def reconciliar_intencao(atos, intencao, ja_commitados_antes, incertos):
    pk = intencao["pk"]
    mudancas = intencao["recibo"].get("mudancas")
    imagens = [
        (m[2], m[3]) for m in mudancas
        if isinstance(m, list) and len(m) == 4 and m[:2] == [tabela(CH), pk]
    ] if isinstance(mudancas, list) else []
    antes, depois = imagens[0] if len(imagens) == 1 else (None, None)
    chaves = {"pk", *(c.attname for c in CH._meta.concrete_fields if not c.primary_key)}
    comparaveis = all(
        isinstance(imagem, dict) and imagem.keys() == chaves and imagem["pk"] == pk
        for imagem in (antes, depois)
    )
    campos = sorted(chaves) if comparaveis else []
    classe = "INDETERMINADO"
    try:
        with transacao_de_leitura():
            linhas = valores(CH.objects.filter(pk=pk))
        if comparaveis and linhas:
            a, b, atual = map(serializar, (antes, depois, linhas[0]))
            if a != b:
                if atual == b:
                    classe = "COMMITADO_RECONCILIADO" [nao verificado]
                elif atual == a:
                    classe = "ABORTADO_RECONCILIADO"
        if classe != "INDETERMINADO":
            gravar_ato(atos, classe, pk, campos=campos)
            if classe == "COMMITADO_RECONCILIADO": [nao verificado]
                ja_commitados_antes.append(pk)
            incertos.remove(pk)
    finally:
        with preservar_erro("emitir RECONCILIA"):
            emitir_encerramento("RECONCILIA", pk=pk, classe=classe, campos=campos)


def main():
    commitados, adiados, incertos = [], [], [] [nao verificado]
    ja_commitados_antes = []
    contexto_pos = {}
    arquivo = atos = None
    erro_incompleto = None
    dps_iniciados = encerrou = incompleto = parada_iniciada = False

    def conferir_pos(esperado, inseridos, ch, fase):
        pos_check_ok = False
        try:
            pos_check(banco, agora, base, esperado, inseridos, ch, fase)
            pos_check_ok = True
        finally:
            if not pos_check_ok:
                contexto_pos.update(ch=ch, fase=fase)

    def resumir(concluiu):
        feitos = [recibo["dp"]["ch"] for recibo in commitados] [nao verificado]
        pendentes = [] if MODO == "SO_FOTO" else sorted(
            FECHAM - set(feitos) - set(ja_commitados_antes) - set(incertos)
        )
        incompleto = bool(adiados or incertos or pendentes)
        return dict(
            modo=MODO, concluiu=concluiu and not incompleto,
            commitados=feitos, ja_commitados_antes=ja_commitados_antes, [nao verificado]
            adiados=adiados, commit_indeterminado=incertos, pendentes=pendentes, [nao verificado]
        ), incompleto

    def emitir_dps():
        for recibo in commitados: [nao verificado]
            emitir_encerramento("DP", **recibo["dp"])

    def emitir_resumo(resumo, incompleto):
        if incompleto:
            emitir_encerramento("LOTE_INCOMPLETO", **resumo)
        emitir_encerramento("RESUMO", **resumo)

    def parar(saida_atos, erro):
        nonlocal incompleto, parada_iniciada
        parada_iniciada = True
        resumo, incompleto = resumir(False)
        campos = {}
        if contexto_pos:
            motivo = f"pos_check:{type(erro).__name__}"
            campos = contexto_pos
        elif erro is erro_incompleto and erro is not None:
            motivo = "lote_incompleto"
        elif isinstance(erro, Fora):
            motivo = str(erro)
        elif isinstance(erro, DatabaseError):
            motivo = "erro_banco"
            campos = dict(sqlstate=estado_sql(erro), tipo=type(erro).__name__)
        else:
            motivo = type(erro).__name__
        try:
            if saida_atos is not None:
                with preservar_erro("gravar LOTE_PARADO"):
                    gravar_desfecho_lote(saida_atos, "LOTE_PARADO", resumo, motivo=motivo, **campos)
        finally:
            with preservar_erro("emitir encerramento de falha"):
                try:
                    if erro is not erro_incompleto or erro is None:
                        emitir_encerramento(
                            "LOTE_PARADO", modo=MODO, motivo=motivo, concluiu=False,
                            commitados=resumo["commitados"], ja_commitados_antes=ja_commitados_antes, [nao verificado]
                            commit_indeterminado=incertos, **campos, [nao verificado]
                        )
                finally:
                    try:
                        if not dps_iniciados:
                            with preservar_erro("emitir DP"):
                                emitir_dps()
                    finally:
                        with preservar_erro("emitir RESUMO"):
                            emitir_resumo(resumo, incompleto)

    try:
        try:
            with ExitStack() as recursos:
                try:
                    try:
                        banco = envelope()
                        agora = timezone.now()
                        with patch.object(timezone, "now", new=lambda: agora):
                            arquivo = REVERSAO_PROD
                            if MODO == "SOMBRA_REAL":
                                carimbo = agora.strftime("%Y%m%dT%H%M%S%f")
                                arquivo = (
                                    Path("/sombra/TURNO-ABERTO-CLASSE")
                                    / f"reversao_comp11_v5_{carimbo}.json"
                                )
                            if MODO in {"SOMBRA_REAL", "SO_FOTO"}:
                                arquivo.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
                            else:
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            atos = recursos.enter_context(abrir_atos(arquivo))
                            sincronizar_diretorio_dos_atos(arquivo)
                            if MODO == "SOMBRA_REAL":
                                with transacao_de_leitura():
                                    foto_sombra = foto_reversao(banco)
                                gravar_foto(arquivo, foto_sombra)
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO == "SO_FOTO":
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                gravar_foto(arquivo, base["foto"])
                            else:
                                orfa = ler_atos(atos, ja_commitados_antes, incertos)
                                if orfa is not None:
                                    reconciliar_intencao(atos, orfa, ja_commitados_antes, incertos)
                                exigir(not ja_commitados_antes and not incertos, "foto_com_atos_anteriores")
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                conferir_foto_guardada(guardada, base["foto"])
                                emitir("FOTO_REVALIDADA", arquivo=arquivo, modo=MODO)
                                executar_lote(
                                    agora, arquivo, atos, base, commitados, adiados, incertos, conferir_pos, [nao verificado]
                                )
                    finally:
                        with preservar_erro("fechar conexao Django"):
                            DB.close()

                    resumo, incompleto = resumir(True)
                    dps_iniciados = True
                    emitir_dps()
                    if incompleto:
                        erro_incompleto = SystemExit(1)
                        raise erro_incompleto
                    gravar_desfecho_lote(atos, "LOTE_OK", resumo)
                    emitir_resumo(resumo, incompleto)
                    encerrou = True
                finally:
                    erro = sys.exception()
                    if not encerrou or erro is not None:
                        with preservar_erro("encerrar lote"):
                            parar(atos, erro)
        finally:
            erro = sys.exception()
            if erro is not None and atos is not None and not parada_iniciada:
                with preservar_erro("registrar parada na saida do JSONL"):
                    if atos.closed:
                        with abrir_atos(arquivo) as reabertos:
                            parar(reabertos, erro)
                    else:
                        parar(atos, erro)
    except SystemExit as erro:
        if incompleto or erro.code is None or isinstance(erro.code, int) and erro.code % 256 == 0:
            erro.code = 1
        raise


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(c

[truncado em 20000 de 51595 caracteres]

## 02/12 22:08 · sessao a702c8f5c6b0 · TURNO-ABERTO-CLASSE · verificador · origem=Code

BLOQUEIA 3 para PROD

**1. Os três bloqueios da v6 foram corrigidos em parte.**

1. **`COMMITADO` durável antes de avançar.** A v7 só inclui o chamado em `commitados` depois que a gravação de `COMMITADO` retorna do `fsync`. Se essa gravação falha, o lote para e o chamado entra em `commit_indeterminado`. O bloqueio original persiste: se `commit_real()` retorna, o `fsync` de `COMMITADO` falha e a truncagem de recuperação funciona, o banco já confirmou o ato e o JSONL volta a conter só `INTENCAO`. `ta_apply_v7.py:383–398`, `ta_apply_v7.py:897–902`, `ta_apply_v7.py:945–955`, `ta_apply_v7.py:987–1004` [nao verificado]
2. **Falha depois do último commit.** O caso da v6 foi corrigido. Se `TRAVA` levanta `SystemExit(0)`, a v7 tenta emitir `LOTE_PARADO` e `RESUMO` com `concluiu=false` e muda o código para `1`. A garantia de **sempre** emitir `LOTE_PARADO` ainda falha. Se stdout e stderr falham, o evento pode faltar. Mesmo com a saída disponível, um `KeyboardInterrupt` após `encerrou = True`, antes de `main` retornar, passa sem `LOTE_PARADO` e pode deixar o `RESUMO` já emitido com `concluiu=true`. `ta_apply_v7.py:202–210`, `ta_apply_v7.py:968–972`, `ta_apply_v7.py:1025–1029`, `ta_apply_v7.py:1095–1123` [nao verificado]
3. **Rollback antes do commit.** O caso de `37274` a `5,1 s` foi corrigido se o JSONL aceita o desfecho. A guarda dispara antes do commit, o `finally` grava `ABORTADO` e o leitor retira o chamado dos incertos. Se a gravação de `ABORTADO` falha e a truncagem funciona, sobra `INTENCAO`. A execução corrente classifica o chamado como pendente, mas a próxima o classifica como indeterminado. Também há uma janela de interrupção entre o retorno da gravação de `INTENCAO` e `intencao_gravada = True`. `ta_apply_v7.py:383–422`, `ta_apply_v7.py:935–960`, `ta_apply_v7.py:1040–1050` [nao verificado]

**2. O diff muda regra de negócio, universo, modo ou formato de `RESUMO`/`DP`? Não.** Os anexos mantêm a seleção do lote, os vetos de negócio, as portas de escrita e os campos de `RESUMO` e `DP`. `TURNO_ABERTO_MODO` continua com padrão `SOMBRA_REAL` na sombra e `SO_FOTO` fora. `LOTE_PARADO` ganha `concluiu` e `commit_indeterminado`. `ta_apply_v6.py:140–178`, `ta_apply_v6.py:435–517`, `ta_apply_v6.py:758–877`, `ta_apply_v6.py:986–995`, `ta_apply_v6.py:1057–1072`, `ta_apply_v7.py:140–178`, `ta_apply_v7.py:446–528`, `ta_apply_v7.py:769–888`, `ta_apply_v7.py:1013–1059` [nao verificado]

**3. Exceção engolida ou `rc 0` com pendência?** Nos ramos explícitos novos, não. Os `except` são tipados. `55P03` antes do commit continua marcando `adiados`, e o encerramento com adiado, incerto ou pendente força código `1`. Uma falha de gravação no `finally` pode substituir o erro original, por exemplo quando `ABORTADO` falha após o veto de tempo. O lote ainda termina em erro. `ta_apply_v7.py:383–398`, `ta_apply_v7.py:935–960`, `ta_apply_v7.py:1040–1059`, `ta_apply_v7.py:1100–1123` [nao verificado]

**4. Reentrada com a mesma foto**

| Histórico do chamado | Classificação na reentrada |
|---|---|
| `INTENCAO` sem desfecho | `commit_indeterminado`. Veta novo APPLY com a foto. `ta_apply_v7.py:410–414`, `ta_apply_v7.py:1081–1089` | [nao verificado]
| `INTENCAO` + `COMMITADO` | `ja_commitados_antes`. Veta novo APPLY com a foto. `ta_apply_v7.py:415–422`, `ta_apply_v7.py:1081–1089` | [nao verificado]
| `INTENCAO` + `ABORTADO` | Pendente até ser aplicado. O par por si só permite nova tentativa, sujeita à revalidação da foto e ao restante do histórico. `ta_apply_v7.py:415–422`, `ta_apply_v7.py:1040–1050`, `ta_apply_v7.py:1081–1089` | [nao verificado]
| `INTENCAO` + `INDETERMINADO` | `commit_indeterminado`. Veta novo APPLY com a foto. `ta_apply_v7.py:410–422`, `ta_apply_v7.py:1081–1089` | [nao verificado]

As quatro classificações estão corretas para o que consta no JSONL. Uma intenção sem desfecho deixa incerto tanto o commit confirmado cujo recibo falhou quanto o rollback cujo `ABORTADO` falhou. O leitor também rejeita uma nova `INTENCAO` se a anterior continua incerta. `ta_apply_v7.py:401–422`, `ta_apply_v7.py:945–960` [nao verificado]

**5. Escrita fora de `MODO=APPLY`?** No banco de PROD, não pelo fluxo do script. `SO_FOTO` usa transação `READ ONLY`, e `SOMBRA_REAL` exige o banco da sombra. No filesystem de PROD, sim. `SO_FOTO` cria e sincroniza a foto em `/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json`. `ta_apply_v7.py:140–143`, `ta_apply_v7.py:247–268`, `ta_apply_v7.py:350–364`, `ta_apply_v7.py:1064–1091`

Identidade dos anexos com o hash informado e execução da v7 em sombra ou PROD [nao verificado].

## 02/12 22:06 · sessao c4a1509181b4 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A r8 está na cópia, sobre `58ebf7de`. O S143 registra a `VALIDACAO` no instante do corte e preserva `validada_em` e `validada_por` quando a validação posterior segue vigente. Se a coluna já diverge do ato vigente, o carimbo recusa antes de gravar. O `DecisaoPergunta.registrar` continua executando o save e o insert sob a mesma trava. [chamados/models.py:3523](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3523) [chamados/models.py:4918](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:4918)

| Causa | Sítio | Cura | Prova |
|---|---|---|---|
| O selo exigia que cada `VALIDACAO` tivesse o instante da coluna. A r7 também aceitava o lote com coluna vazia e validação posterior vigente. | `PerguntaDisputa.carimbar` e selo F5 | Reduz o lote por `(ato_em, ordem, pk)` e confere o valor que ficará gravado, inclusive `None`. O selo conserva a verificação do save pareado para a validação direta. | Na r7 e sem a guarda, o selo AST acusa `carimbar`, e o caso da coluna vazia retorna `(1, None)` em vez de `(0, 'par_ato_coluna')`. [chamados/models.py:4660](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:4660) [chamados/tests/test_e4c_f5_volta3_selos.py:52](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:52) [chamados/tests/test_os6_relogio_memoria.py:148](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:148) |
| O selo precisava detectar uma divergência mesmo com o ato histórico efetivamente inserido. | S143, imediatamente antes de `registrar` | A prova executa o `registrar` real em memória e compara as linhas inseridas e a coluna persistida pelo dublê. | O mutante acrescenta `validada_em = quando` e inclui a coluna no save depois da guarda. O selo AST fica vermelho. Na execução, a coluna grava `01:00 UTC` quando o vigente pede `01:01 UTC` ou `None`. O mutante antigo `v_ato_sem_coluna` continua acusando `_carimbar_validacao`. [chamados/tests/test_e4c_f5_volta3_selos.py:76](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:76) [chamados/tests/test_os6_relogio_memoria.py:155](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:155) |
| O `partial` da r7 escondia a origem da chamada do AST. Os dois ramos anteriores já convergiam para o mesmo `p.save` em `salvar_costura`. | `reapontar_resolvedora` | Uma chamada direta a `salvar_costura(..., **corte)` reúne os dois ramos na origem. | A catraca vê duas referências na r7. O mutante `escritor = salvar_costura` seguido de `escritor(...)` dá `0 != 1` chamadas diretas. O mutante antigo de `bulk_update(data_evento)` continua detectado. [chamados/services/fio.py:983](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/fio.py:983) [chamados/services/fio.py:1151](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/fio.py:1151) [chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366) |

### RED-CERTO local

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  chamados.tests.test_os6_relogio_memoria \
  chamados.tests.test_raiz_disputa_costura \
  chamados.tests.test_e4_c20.Contrato20Test.test_reapontamento_acorda_origem_depois_do_save \
  chamados.tests.test_e4c_f5_volta3_selos.SelosVolta3Test.test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente

PYTHONDONTWRITEBYTECODE=1 F5_VOLTA3_MUTANTE=s143_coluna_diverge_do_vigente \
  python3 -m unittest \
  chamados.tests.test_e4c_f5_volta3_selos.SelosVolta3Test.test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente
```

O primeiro comando deu `Ran 21 tests / OK`. O segundo deu `Ran 1 test / FAILED (failures=2)`, pelas duas divergências de coluna. [chamados/tests/test_os6_relogio_memoria.py:168](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:168)

Na execução dos selos por AST e `unittest`, com fonte sobreposta em memória via `PYTHONDONTWRITEBYTECODE=1 python3 - <modo>`, `cura` deu `27 OK`, `r7` e `sem_guarda` deram três falhas cada, e `s143_coluna_diverge_do_vigente` deu três falhas em dois testes. `sem_texto_no_corte`, que força `self.resposta_colab`, derrubou os três cenários existentes do S143 por gravar o texto posterior ou inserir uma validação sem resposta no corte. [chamados/tests/test_e4c_f5_volta3_selos.py:96](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:96) [chamados/tests/test_os6_relogio_memoria.py:313](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:313) [nao verificado]

**Arquivos tocados**

- `chamados/models.py:3534`
- `chamados/services/fio.py:1151`
- `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366`
- `chamados/tests/test_e4c_f5_volta3_selos.py:13`
- `chamados/tests/test_os6_relogio_memoria.py:56`

**Recorte da sessão**, a partir de `app/`. [bin/suite.sh:25](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/bin/suite.sh:25) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir "$PWD/.." --only "chamados ponto core"
```

O recorte completo está **[nao verificado]**. O `manage.py` local parou no import de `django.core`. Uma rodada ampliada em memória encontrou dois erros de import, ambos reproduzidos com o fonte da r7. A checagem da Raia 1 encontrou os pousos da F5-INSTANTE e da F8 na ancestralidade da cópia. O estado atual de outras raias está **[nao verificado]**. A certificação segue com o Code e o opus. [app/manage.py:11](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/manage.py:11) [chamados/tests/test_e4b_c4_tranca_memoria.py:145](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4b_c4_tranca_memoria.py:145) [chamados/tests/test_e4_c20.py:93](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4_c20.py:93) [CLAUDE.md:324](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/CLAUDE.md:324) [CLAUDE.md:388](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/CLAUDE.md:388)

## 02/12 22:04 · sessao 917c0af1ab15 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
# Histórico da v6 | Pontos alterados em relação ao anexo ta_apply_v5.py:
# - Imports, saída de encerramento e JSONL de atos (ta_apply_v5.py:182,
#   ta_apply_v5.py:323). O primeiro APPLY cria o JSONL ao lado da foto
#   existente. SOMBRA_REAL usa o mesmo caminho a partir da sua própria foto.
# - Recibo e desfecho do ato antes da saída unitária (ta_apply_v5.py:811,
#   ta_apply_v5.py:848, ta_apply_v5.py:857, ta_apply_v5.py:875). O recibo
#   da INTENCAO inclui as preimagens, pós-imagens e IDs em recibo["mudancas"]
#   e os IDs do chamado e seus alvos em recibo["dp"].
# - Guarda do pós-check e rc de SystemExit (ta_apply_v5.py:899,
#   ta_apply_v5.py:934, ta_apply_v5.py:944).
# - Leitura antecipada do histórico e conclusão do lote (ta_apply_v5.py:905,
#   ta_apply_v5.py:927, ta_apply_v5.py:933, ta_apply_v5.py:948).
#   Um prefixo confirmado entra em ja_commitados_antes. Uma intenção sem
#   desfecho entra em commit_indeterminado. A reentrada mantém a validação [nao verificado]
#   original da foto e veta novo APPLY com atos anteriores. Em SO_FOTO,
#   pendentes é vazio porque o modo termina na gravação da foto.
# - Identidade byte a byte do anexo com o SHA-256 informado e execução
#   integral da v7 em Django, sombra ou PROD [nao verificado].
"""
TURNO-ABERTO-CLASSE — apply_v7 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    with os.fdopen(fd, "a+b") as atos:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        # A escrita direta evita que o fechamento repita uma escrita falha.
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        atos.flush()
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            os.ftruncate(fd, inicio)
            os.fsync(fd)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = pk
            incertos.append(pk)
        else:
            exigir(estado in ("COMMITADO", "INDETERMINADO", "ABORTADO") and pk == em_aberto, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado == "COMMITADO": [nao verificado]
                ja_commitados_antes.append(pk)
            if estado in ("COMMITADO", "ABORTADO"): [nao verificado]
                incertos.remove(pk)
            em_aberto = None


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
      

[truncado em 20000 de 50029 caracteres]

## 02/12 22:01 · sessao 955090aade09 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

## 1. BLOQUEIA → decisão do v4 → sítio

O v4 aplica as cinco respostas do aval `ACORDA-V3-LEI-0212-2150`. A construção fica condicionada aos pousos de ENXUTO e B3-SOLTA. A cópia registra o pouso de ENXUTO e a reprovação da árvore de merge de B3-SOLTA. O pouso posterior de B3-SOLTA é [nao verificado]. `app/docs/PROMPTS.md:3364` · `app/docs/RELATO.md:3–8`

| BLOQUEIA | Decisão de desenho | Sítio na cópia |
|---|---|---|
| **1. Despertar e retomada** | A primeira **DECISÃO PENDENTE** abre a borda. O script grava a decisão com ID estável antes de sinalizar. Um consumidor por sessão se inscreve no evento **antes** de ler o registro, cobrindo a publicação durante o armamento. O handler `asyncRewake`, armado pela admissão ou retomada explícita, agrupa IDs e entrega o aviso. A sessão confirma por ID depois de registrar o encaminhamento. Timeout, entrega incerta e fechamento preservam os IDs sem confirmação. Na retomada, a sessão reconcilia esses IDs antes de rearmar. `OCIOSA` e `PARADA` passam a consulta sob demanda. No mesmo pouso, alinhar RAIAS 3, a ficha ACORDA, `ESPERA_UNICA`, os recados e os selos. Preservar a recusa de polling e a coleta de recibo da pista. | `bin/disjuntor.py:2144–2151,2373–2413` · `.claude/settings.json:3–13,34–73` · `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_agente_no_modelo.sh:313–326` · `app/docs/RELATO.md:66` |
| **2. Identidade e recuperação** | O script é o único escritor do estado do piloto. Antes de lançar, reserva `obra + volta + etapa + ID de execução`, com base, cópia, insumos e caminhos exclusivos. O produtor vincula a esse ID o início efetivo e o recibo terminal. Para o construtor, reconciliar ID da chamada, retorno, `CODEX_RESULTADO`, inventário aceito e soltura das leases. Para o verificador, conferir término, papel, hash de entrada e SHA da resposta. Para a pista, conferir ID do job, SHA, recibo e log. Registrar o consumo uma vez sob a trava da obra. Após queda, execução viva se aguarda, execução terminal se reconcilia e reserva comprovadamente sem execução pode ser retomada na mesma volta. Estado ambíguo conserva a reserva e impede relance, inclusive se a pista puder ter aceitado o pedido. O `.rc` mais recente e `HH:MM` servem à consulta. | `bin/rc_sem_colher.py:135–181,424–467` · `bin/codex_pergunta.sh:659–668,715–744,1070–1085` · `bin/codex_admissao.py:301–307` · `bin/suite.sh:446–498` |
| **3. Árvore e selos de host** | Depois do fecho do construtor e do inventário, congelar uma candidata **commitada**, com SHA e árvore completos e checkout limpo. Usar esse mesmo SHA no recorte, no wrapper verificador e na inteira pré-Opus. Calcular os labels de `base..SHA` no `app/` e executar a porta da volta intermediária a partir da própria candidata, com ruff, selo do disjuntor e selos de host dos sítios protegidos tocados, inclusive `bin/` e `.claude/`. Cada prova registra árvore, comando, resultado e, na pista, job e recibo. Mudança de árvore invalida as provas de prontidão. `ROTA VM`, recibo incompleto ou SHA divergente deixam a candidata pendente. A árvore de pouso passa pela certificação vigente e pelo `APROVA-DIFF` guardado do diff que efetivamente pousa. | `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/volta_intermediaria.sh:12–34` · `bin/suite.sh:195–216,418–439,446–507` · `bin/codex_pergunta.sh:768–785` · `bin/pista_certifica.sh:2–17` · `bin/disjuntor.py:1310–1321,1449–1455` |
| **4. Porta da chamada direta** | Extrair para o disjuntor uma entrada comum usada pelo `PreToolUse` e pelo wrapper nas chamadas internas do piloto. Julgar o papel, a obra, a volta e os anexos **efetivos**, mantendo a varredura B3 no verificador e a recusa com trilha de `ANEXO-ENXUTO`. Vincular a varredura ao transcript confiável da sessão ou à reconciliação comprovada de seus finais. Contexto exigido ilegível fica pendente. B3 armado continua permitindo a volta Codex verificador e produz seu efeito na porta de merge. O censo do construtor continua no wrapper, antes da vaga, com a pergunta e os anexos reais. | `bin/disjuntor.py:844–858,1084–1090,1721–1760,2434–2469` · `bin/codex_pergunta.sh:579–584` |
| **5. RED, triagem e aprovação** | **O script aceita somente o RED mecânico:** base cai pela asserção esperada, candidata passa e mutante que retira só a regra cai pela mesma asserção. Falha de preparo ou prova incompleta deixa a etapa pendente. O script pode colher e validar a identidade de um laudo. Cura, descarte e escalada baseados nele exigem conferência do Code no arquivo:linha e triagem pelo rito de **CODEX 4 e 5(b)**. Até receber essa entrada, o script conserva o laudo e publica a decisão de triagem se necessária. Descarte ganha motivo e segue ao Opus ou à lista do que falta, conforme o rito. Seguem a aprovação do Opus verificador do RED, o Opus final quando exigido e a conferência da sessão em `CANDIDATA PRONTA`, MÃO ÚNICA e lei. | `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48` · `bin/disjuntor.py:879–923,2975–2978` |
| **6. Contagens e destinatários** | **Segunda reprovação procedente da mesma classe → Ronald. Três voltas sem repetição → sessão.** Classe vem da triagem conferida e é identificada pela regra e pelo predicado da falha. Contar uma ocorrência por classe por execução distinta, após oportunidade de cura. Debitar uma volta no primeiro lançamento efetivo daquela volta, inicial incluída. Contenção anterior à execução preserva a vez. Continuação autorizada conserva o histórico. As bordas **somam-se** ao B3, que arma na primeira reprovação final ou na terceira chamada Codex verificador triada procedente, bloqueia merge de MÃO ÚNICA e avisa em MÃO DUPLA. O piloto conserva a porta vigente de liberação do B3. Seguem também **CODEX 5(d)**, mais de três voltas Codex quando o PRINCÍPIO exige Opus, e **L-126**, construtor Opus com postmortem na segunda reprovação final quando aplicável. Seguem os encaminhamentos vigentes de achado menor e falha de desenho. | `app/docs/PROMPTS.md:3364` · `bin/disjuntor.py:134–137,879–884,1000–1049,1299–1332` · `.claude/skills/cura-e-selos/SKILL.md:42–53` · `.claude/skills/paradas-e-avais/SKILL.md:19–24` · `app/docs/LEIS.md:147` |
| **7. Vaga de outro produtor** | O observador do piloto roda fora da sessão e acompanha as **leases do repositório**, inclusive as de produtores alheios ao piloto. A espera bloqueante pela soltura do flock fornece um evento mesmo sem `fechou`. A sondagem solta o descritor antes de disputar a meta, e a foto sob a meta reconfere inodes, capacidade e a gêmea legada. Se houver vaga efetiva e obra apta na ORDEM VIVA, com dossiê e pré-requisito pousado, publicar uma decisão por borda de disponibilidade, deduplicada no registro. Revalidar a vaga na admissão. **Publicar a decisão não é `PUXADA`. Com a sessão disponível, ela puxa a obra apta NA HORA e registra `PUXADA <obra> -> vaga k`.** Com a sessão fechada, a decisão fica gravada para a retomada. O script encadeia só dentro da obra já admitida. | `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:166–176,186–215,224–279,301–307` · `bin/rc_sem_colher.py:260–269,303–336` · `.claude/skills/fila-e-dossie/SKILL.md:15–26` |
| **8. Pausa do piloto** | Ronald publica pausa própria do piloto, com dono, motivo e saída, usando o formato de `pausar.sh`. Pausa e autorização de início se ordenam pela mesma trava do piloto. Revalidar a geração na admissão e no último ponto de lançamento do construtor, RED, verificador, selos e suite, inclusive após espera por slot e antes do `GO` ou do envio à pista. Quem já cruzou a borda de lançamento termina e tem o recibo colhido, sem abrir etapa seguinte. Cancelamento fica no rito de volta superada, com identidade e trilha. Ao soltar, reconciliar antes de voltar a lançar. A pausa global de construtores mantém sua porta própria. | `bin/pausar.sh:17–30,39–74` · `bin/codex_pergunta.sh:534–552,938–989` · `bin/suite.sh:443–453` · `.claude/skills/paradas-e-avais/SKILL.md:32–42` |

## 2. As cinco linhas do CONTRATO-DE-INSTRUMENTO

1. **CONTRATO-DE-INSTRUMENTO — Quem chama.** A sessão admite e registra a `PUXADA` da obra apta da ORDEM VIVA na hora. O script encadeia etapas só dentro dessa admissão. O Codex constrói pelo wrapper no escopo permitido. A lista fechada é do Opus. `.claude/skills/fila-e-dossie/SKILL.md:15–27` · `CLAUDE.md:219–229` · `bin/codex_pergunta.sh:278–288`
2. **CONTRATO-DE-INSTRUMENTO — Quem espera.** O script espera os produtores e valida seus recibos. A sessão acorda pela primeira decisão pendente, confirma o ID e recupera pendências gravadas ao retomar. O script aceita o RED mecânico. O Code confere laudo usado em decisão, candidata pronta, MÃO ÚNICA e lei. Seguem o Opus verificador do RED e o Opus final. `app/docs/RELATO.md:66` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48`
3. **CONTRATO-DE-INSTRUMENTO — Falha e limite.** Segunda procedente da mesma classe vai ao Ronald. Três voltas sem repetição vão à sessão. Valem também B3, CODEX 5(d) e L-126. Aplicam-se os prazos e motivos das portas. Timeout ou prova ausente, incompleta ou divergente exige reconciliação antes de avançar ou relançar. `app/docs/PROMPTS.md:3364` · `bin/codex_pergunta.sh:132–143,447–460` · `bin/disjuntor.py:1000–1049` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/LEIS.md:147`
4. **CONTRATO-DE-INSTRUMENTO — Como se mede.** Por obra, registrar voltas, turnos por decisão, perdas, duplicatas e turnos por `.rc` intermediário. Medir separadamente publicação até confirmação e vaga efetivamente livre com obra apta até `PUXADA`, distinguindo sessão disponível e fechada. Esperado no piloto: zero perda, duplicata ou turno por `.rc` e puxada na hora com sessão disponível. `app/docs/PISTA.md:174–179` · `.claude/skills/fila-e-dossie/SKILL.md:15–20` · `app/docs/PROMPTS.md:3364`
5. **CONTRATO-DE-INSTRUMENTO — Quem desliga.** Ronald pausa o piloto com dono, motivo e condição de saída e decide a reversão do pouso próprio se houver perda, duplicata ou turno indevido. A pausa fecha admissões e lançamentos, preserva a coleta em voo e exige reconciliação antes de religar. `bin/pausar.sh:8–20,55–74` · `.claude/skills/paradas-e-avais/SKILL.md:32–42` · `app/docs/PISTA.md:174–179`

## 3. Arquivos previstos para a construção

- **Opus, lista fechada.** `bin/disjuntor.py`, `bin/codex_pergunta.sh`, `bin/codex_admissao.py`, `bin/hook_stop_fila1.py`, `.claude/settings.json`, `CLAUDE.md` e `.claude/skills/codex-e-agentes/SKILL.md`. Selos acoplados: `bin/tests/test_agente_no_modelo.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_disjuntor.sh`, `bin/tests/test_codex_pergunta.sh`, `bin/tests/test_codex_n_vagas.sh`, `bin/tests/test_volta_intermediaria_rc.sh` e `bin/tests/test_suite_rota_pista.sh`. O juiz classifica o selo pelo texto da base **ou** da candidata. `CLAUDE.md:219–229` · `.claude/skills/codex-e-agentes/SKILL.md:24–36` · `bin/codex_pergunta.sh:278–288`
- **Codex construtor, via wrapper.** `bin/acorda.py` é o nome proposto para o executor, registro e consumidor do piloto. `bin/rc_sem_colher.py` fica com a consulta, `bin/pausar.sh` recebe a pausa do piloto, e `bin/volta_intermediaria.sh` e `bin/suite.sh` recebem a amarração da prova e da autorização de lançamento. `CLAUDE.md:223–229` · `bin/rc_sem_colher.py:424–467` · `bin/pausar.sh:55–74` · `bin/volta_intermediaria.sh:19–34` · `bin/suite.sh:418–453`
- **Registros da sessão no mesmo pouso.** `app/docs/BACKLOG.md` recebe o corte da ficha ACORDA. `app/docs/RELATO.md` recebe as cinco linhas revisadas e a trilha do contrato. A sessão confere o v4 pelo rito de instrumento antes de construir. `app/docs/BACKLOG.md:2299` · `app/docs/PISTA.md:174–180` · `.claude/skills/fila-e-dossie/SKILL.md:27`

## 4. [nao verificado] e como medir antes de construir

- **Base e pré-requisito.** A identidade Git exata da cópia e o pouso posterior de B3-SOLTA são [nao verificado]. Conferir no repositório autorizado o commit-base após os dois pousos, o recibo do merge de B3-SOLTA e os sítios vigentes. A cópia já mostra RAIAS 3 em `CLAUDE.md:198–212` e CODEX 1 na skill. `app/docs/RELATO.md:3–8` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:16–28`
- **Despertar nativo.** Versão instalada, settings efetivos, filtro do hook, teto de despertares e rearme após timeout são [nao verificado]. Ensaiar o mecanismo nativo em sessão descartável, com sinal antes, durante e depois do armamento, vários IDs, timeout em sessão ociosa, fechamento antes da confirmação e retomada. Medir o turno efetivo por ID. A retomada cobre a persistência. A entrega durante a ociosidade após expiração depende de demonstrar rearme sem turno vazio. `.claude/settings.json:3–73` · `app/docs/RELATO.md:66`
- **Vida do produtor, soltura e corte c12.** Sobrevivência fora da sessão, sinal geral de soltura e units c12 ativas são [nao verificado]. Inventariar os chamadores vivos e, em ensaio isolado, observar produtor externo, EOF normal, morte sem `fechou`, descendente ainda com o flock, gêmea legada e disputa pela vaga. Medir `fechou → flock livre → decisão → PUXADA` e provar que o observador não segura a vaga. Se houver despachante c12 instalado, identificar sua desativação e reconciliar o voo legado no mesmo corte. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:224–279,301–307` · `app/docs/RELATO.md:59–75`
- **Linha de base e provas do piloto.** A série de tempos, perdas e duplicatas é [nao verificado]. Antes do patch, levantar os tempos com a trilha existente e reproduzir os controles das portas atuais em cópia isolada. Os selos do v4 devem cobrir queda entre reserva, lançamento e recibo, pausa antes do `GO`, laudo sem triagem, `ROTA VM`, árvore divergente e alteração só em arquivo protegido. O controle do Stop exige trilha de caminho limpo, pois `rc 0` e stdout vazio também cabem na falha aberta. `app/docs/PISTA.md:174–179` · `bin/volta_intermediaria.sh:19–46` · `bin/suite.sh:446–507` · `bin/hook_stop_fila1.py:1676–1710,1817–1820`

## 02/12 21:57 · sessao 798807cc088a · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

## P1. Onde o desenho falha contra o código atual

1. **BLOQUEIA — Despertar e retomada.** O v3 exige que a primeira decisão pendente acorde a sessão, inclusive se for publicada durante o armamento. Hoje a espera tira uma foto inicial, faz `find` de qualquer `*.rc` por `ctime` a cada 5 s por até 300 s e termina com o status do juiz inicial, inclusive após timeout. Os settings da cópia registram um Stop síncrono e `SessionStart` só para `compact` e `clear`. Faltam a borda por ID de decisão, a confirmação de consumo e o caminho de recuperação após timeout ou fechamento. A entrega pelo `asyncRewake` na instalação é [nao verificado]. `bin/disjuntor.py:2144–2151` · `.claude/settings.json:3–13,34–73` · `app/docs/RELATO.md:66`

2. **BLOQUEIA — Identidade da execução e recuperação.** O v3 supõe que pode retomar pela chave obra + volta + etapa + execução. `rc_sem_colher.py` escolhe o `.rc` mais novo por obra e usa caminho e `HH:MM` para conferir a marca no RELATO. O wrapper emite `.rc` próprio só para o construtor, quando chegou ao caminho elegível do trap, e `.id` no sucesso com SHA **da resposta**. O `.rc` sai antes do fechamento do pipe do titular e do `CODEX_RESULTADO`. Nenhum desses sinais sozinho comprova a execução, a árvore candidata e a soltura da vaga que o v3 precisa reconciliar antes de relançar. `bin/rc_sem_colher.py:135–181,424–467` · `bin/codex_pergunta.sh:715–744,1070–1085`

3. **BLOQUEIA — Árvore provada e selos de host.** O v3 exige recorte, laudo e inteira da mesma candidata. `--volta` calcula labels pelo diff de `app/` até o `HEAD`, enquanto a pista pode testar uma foto do `app/` sujo sobre esse `HEAD`, deixando de fora alterações não commitadas em `bin/` e `.claude/`. O verificador do wrapper lê o commit passado por hash. Além disso, chamar `suite.sh` diretamente pula o ruff e o selo do disjuntor que a porta da volta intermediária chama à parte. Uma suite verde pode, portanto, deixar de provar o delta protegido da própria ACORDA. A inteira da candidata também precisa permanecer distinta da certificação da árvore de pouso e do `APROVA-DIFF` guardado. `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/suite.sh:195–216,418–439,453–498` · `bin/codex_pergunta.sh:768–785` · `bin/volta_intermediaria.sh:19–34` · `bin/pista_certifica.sh:2–17` · `bin/disjuntor.py:1310–1321,1449–1455`

4. **BLOQUEIA — Porta da chamada direta.** O v3 supõe que chamar o wrapper por dentro do script conserva as mesmas guardas. O censo do construtor de fato roda dentro do wrapper. Já a varredura B3 da chamada de verificador e a guarda `ANEXO-ENXUTO` rodam no `PreToolUse`, que examina o texto do Bash apresentado pela sessão. Uma chamada interna ao wrapper precisa ter um caminho explícito para essas guardas. `bin/codex_pergunta.sh:579–584` · `bin/disjuntor.py:1744–1760,2434–2447,2457–2469`

5. **BLOQUEIA — RED mecânico, triagem e aprovação.** O desenho deixa um laudo intermediário disparar cura ou escalada automática. A triagem atual confere papel, sidecar e SHA da resposta e recebe `procedente` ou `descartado` do chamador. Ela não valida o achado nem conhece sua classe. O aval delega o RED mecânico e preserva o Opus verificador. Usar afirmações intermediárias do Codex para decidir uma cura exige resolver também a conferência do Code prevista em CODEX 4 e 5(b). `bin/disjuntor.py:879–923,2975–2978` · `.claude/skills/codex-e-agentes/SKILL.md:21–23` · `.claude/skills/cura-e-selos/SKILL.md:35–46` · `app/docs/PROMPTS.md:3364`

6. **BLOQUEIA — Três contagens com efeitos diferentes.** O v3 conta duas reprovações procedentes da mesma classe e três voltas automáticas totais. O B3 arma na primeira reprovação final ou na terceira chamada Codex verificador triada como procedente, quaisquer que sejam as classes. Ele trava o merge de MÃO ÚNICA, com aviso em MÃO DUPLA. Já CODEX 5(d) escala **depois de mais de três** voltas quando o PRINCÍPIO exige Opus. A transição do v3 precisa publicar a decisão da sessão no teto sem apagar o B3, sem liberar merge por conta própria e sem tornar 5(d) inalcançável numa continuação autorizada. `bin/disjuntor.py:134–137,879–884,1000–1049,1299–1332` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/CORTES.md:628`

7. **BLOQUEIA — Vaga livre de outro produtor.** O término de um filho próprio não cobre a vaga que outro produtor soltou. No construtor Codex, `fechou` é gravado ainda com a lease presa. O titular solta no EOF, e a admissão reconfere os flocks. O v3 ainda precisa ligar essa soltura à prova de obra apta e à publicação única, inclusive enquanto a sessão estiver fechada. Um evento geral de vaga efetivamente livre e a sobrevivência do produtor à sessão fechada são [nao verificado]. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:166–176,260–279,301–307` · `.claude/skills/fila-e-dossie/SKILL.md:15–20`

8. **BLOQUEIA — Pausa do piloto.** `pausar.sh` grava dono, motivo e saída. A integração especial existente é a pausa de **todos os construtores Codex do repositório**, que o wrapper reconfere antes do `GO`. Ela não é a porta de admissão do piloto nem cobre RED, verificação e suite. O contrato do v3 precisa definir onde a pausa impede novas admissões e lançamentos e como preserva ou encerra o que já está em voo. `bin/pausar.sh:17–30,55–74` · `bin/codex_pergunta.sh:534–552,938–968`

- **MENOR — Ajustes no mapa do código.** O Stop usa `text=True` sem `errors='replace'` e converte erro de leitura em “checador não rodou”. A prova de `ESPERANDO` já é compartilhada com a consulta, com `memoriza=False`. Para o selo do Stop, `rc 0` e stdout vazio também cabem na falha aberta. Na suite, `ROTA VM` pode ocorrer antes do aceite ou após recusa sem execução. O v3 já manda conservar a candidata pendente nesse caso. Timer e service da c12 em produção [nao verificado]. `bin/hook_stop_fila1.py:143–153,896–906,1676–1710,1817–1820` · `bin/rc_sem_colher.py:322–336` · `bin/suite.sh:446–478,501–507`

## P2. Respostas do Ronald contra as regras vigentes

| Resposta | Confronto e efeito do aval |
|---|---|
| **1** | **Contraria com corte literal para o mesmo pouso.** RAIAS 3 manda acordar no primeiro `.rc` ou em cinco minutos, colher e despachar. A ficha exige despertar por ociosidade, prevê `OBRA PARADA` e veda instrumento novo. A resposta troca o gatilho por decisão e passa OCIOSA/PARADA a diagnóstico. O corte ainda precisa aparecer nos sítios vigentes e no selo que compara o texto com `ESPERA_UNICA`. `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_agente_no_modelo.sh:313–326` |
| **2** | **Corte literal de CODEX 1.** A skill ainda atribui à sessão conferir o motivo do RED e o mutante. A resposta delega o aceite mecânico e conserva o Opus verificador e o final. **Contraria sem corte explícito de CODEX 4 e 5(b)** se a restrição da conferência à candidata pronta, MÃO ÚNICA e lei for usada para deixar o script decidir, por laudo intermediário, uma cura ou escalada. Essas linhas ainda exigem conferir a evidência antes de usá-la na decisão. `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48` |
| **3** | **Compatível.** A lista fechada continua com o Opus, incluindo o wrapper, o disjuntor, o Stop e os selos que os nomeiam. `CLAUDE.md:223–229` · `.claude/skills/codex-e-agentes/SKILL.md:24–28` · `bin/codex_pergunta.sh:278–288` |
| **4** | **Corte literal para as duas novas bordas do piloto.** A segunda procedente da mesma classe vai ao Ronald, e três voltas sem repetição vão à sessão. A resposta preserva expressamente CODEX 5(d). O aval de 24/11 no CORTES confirma a segunda reprovação da mesma classe **para o NOTURNO**. A formulação geral atribuída a 24/11 está no anexo e sua fonte independente é [nao verificado]. Interpretar as duas bordas como substituição do B3, de 5(d) ou da passagem ao construtor Opus com postmortem após a segunda reprovação final da L-126, quando aplicável, contraria essas regras **sem corte**. `app/docs/CORTES.md:628–629,644` · `app/docs/LEIS.md:147` · `.claude/skills/paradas-e-avais/SKILL.md:19–24` · `.claude/skills/cura-e-selos/SKILL.md:44–53` |
| **5** | **Compatível quanto à autoria da admissão.** A sessão continua admitindo e registrando a `PUXADA`. A resposta autoriza literalmente guardar a decisão para a retomada com a sessão fechada. Se publicar a decisão passar a valer como puxada, ou autorizar adiá-la com a sessão disponível, contraria **sem corte** a obrigação de puxar a obra apta `NA HORA`. A resposta mantém VAGA-NUNCA-OCIOSA. `.claude/skills/fila-e-dossie/SKILL.md:15–20` · `app/docs/PROMPTS.md:3364` |

## P3. As cinco linhas no RELATO

**BLOQUEIA — O contrato solicitado está ausente da cópia.** A busca pelo prefixo exato retornou zero linhas. O RELATO registra o aval, remete as cinco linhas ao rascunho e ainda traz a pergunta de lei. Isso não cumpre o registro de cinco linhas no próprio RELATO exigido antes da construção. `app/docs/RELATO.md:7,131–132,187` · `app/docs/PISTA.md:174–180` · `.claude/skills/fila-e-dossie/SKILL.md:27`

As cinco linhas **do anexo** também precisam de ajuste antes de valerem como transcrição do aval. “Quem chama” preserva a admissão pela sessão e a lista fechada. “Quem espera” descreve o mecanismo, mas não fixa onde ficam a conferência e os dois papéis do Opus. “Falha e limite” omite os destinatários distintos no segundo achado da classe e no teto. “Medida” propõe critérios do piloto. “Quem desliga” propõe pausa e reversão. Esses dois últimos itens pertencem ao contrato de instrumento, mas seus detalhes não são respostas 1–5. `app/docs/RELATO.md:132,187` · `app/docs/PROMPTS.md:3364` · `app/docs/PISTA.md:174–179` · `.claude/skills/codex-e-agentes/SKILL.md:21–33`

A condição de início continua aberta no registro. O RELATO anota o pouso da ENXUTO e a reprovação da árvore de merge da B3-SOLTA, com cura e novo Opus final pendentes. Pouso posterior da B3-SOLTA e identidade Git exata da cópia [nao verificado]. `app/docs/RELATO.md:3,7–8` · `app/docs/PROMPTS.md:3364`

BLOQUEIA 9

## 02/12 21:51 · sessao 4be4d373e9ea · TURNO-ABERTO-CLASSE · verificador · origem=Code

**BLOQUEIA 3 para PROD.** Um commit confirmado pode ficar sem o desfecho durável no JSONL. Uma falha após o último commit pode sair com código 0, sem `LOTE_PARADO` e com `concluiu=false`. Um rollback decidido antes do commit pode deixar uma `INTENCAO` que a reentrada classifica como commit indeterminado. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–949`, `ta_apply_v6.py:1032–1079` [nao verificado]

A numeração abaixo segue o anexo colado. A identidade byte a byte com `2185ac1f…`, o resultado de `SOMBRA_REAL` v6 e o comportamento observado em PROD ficam [nao verificado]. `ta_apply_v6.py:17–18`

## 1. Os três bloqueios da v5, refeitos contra a v6

| Bloqueio da v5 | Resultado na v6 |
|---|---|
| **1. Commit sem recibo gravado** | **Fecha o caso original.** Se o commit de `37274` retorna e o stdout falha em `TRAVA`, `DML` ou `REVERSAO_PENDENTE`, o JSONL já recebeu `INTENCAO` com o recibo completo e `COMMITADO`. **Bloqueio 1 da v6:** se a escrita de `COMMITADO` falha antes de acrescentar a linha, o banco já confirmou `37274`, mas o JSONL fica só com `INTENCAO`. As preimagens, pós-imagens e IDs estão preservados. O desfecho confirmado pode faltar, ficar truncado ou ficar sem confirmação de durabilidade. A execução corrente já pode listar o chamado como commitado, enquanto a reentrada o trata como indeterminado. `ta_apply_v6.py:383–411`, `ta_apply_v6.py:850–877`, `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–959` | [nao verificado]
| **2. Falha pós-commit sem `LOTE_PARADO`** | **Fecha os dois exemplos dentro de `pos_check`.** `TypeError` gera `LOTE_PARADO` e propaga. `SystemExit(0)` gera `LOTE_PARADO` e passa a código 1. **Bloqueio 2 da v6:** se `SystemExit(0)` ocorre em `emitir("TRAVA")` do último chamado, depois de gravar `COMMITADO`, a checagem final nem começa. O handler de `main` deixa a exceção passar. Como todos já constam em `commitados`, `incompleto` é falso e o código 0 sobrevive. Sai `RESUMO concluiu=false`, sem `LOTE_PARADO`. `ta_apply_v6.py:937–950`, `ta_apply_v6.py:978–982`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1044–1079` | [nao verificado]
| **3. `concluiu=true` com pendente** | **Fecha.** Refeito com `55P03` na trava de `40131`, o último chamado entra em `adiados` e em `pendentes`. Mesmo que o pós-check final do prefixo passe, saem `LOTE_INCOMPLETO` e `RESUMO concluiu=false`, com `SystemExit(1)`. A expressão de `concluiu` também exclui qualquer `incerto`. `ta_apply_v6.py:900–902`, `ta_apply_v6.py:927–944`, `ta_apply_v6.py:968–980`, `ta_apply_v6.py:1057–1079` |

**Bloqueio 3 da v6 — rollback conhecido vira indeterminado na reentrada.** Em `37274`, deixe a gravação e o `fsync` de `INTENCAO` terminarem com o tempo observado já em `5,1 s`. A guarda seguinte levanta `Fora` antes de chamar o commit. O ato reverte e o resumo corrente põe `37274` em `pendentes`. O JSONL fica com `INTENCAO` sem desfecho. Ao reler a mesma foto, a v6 põe `37274` em `commit_indeterminado` e veta o APPLY mesmo se o banco ainda corresponder à foto. O leitor só aceita `COMMITADO` e `INDETERMINADO` como desfechos. `ta_apply_v6.py:383–411`, `ta_apply_v6.py:919–938`, `ta_apply_v6.py:1032–1038`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 2. Banco, foto e JSONL por ramo

Em APPLY, o JSON de reversão é a foto inicial, aberta para leitura. As gravações por chamado vão ao arquivo irmão `<nome-da-foto>.atos.jsonl`. Cada ato tem seu próprio `atomic`, então os commits anteriores permanecem quando o chamado corrente falha. `ta_apply_v6.py:367–388`, `ta_apply_v6.py:893–895`, `ta_apply_v6.py:969–982`, `ta_apply_v6.py:1032–1043` [nao verificado]

| Ramo | Banco e JSONL do chamado corrente |
|---|---|
| `55P03` após `pedido`, antes de iniciar commit | Rollback do ato, sem recibo unitário nesse caminho de trava. Entra em `adiados`, emite `ADIADO` e o lote pode tentar o próximo. A cerca preserva o `55P03` capturado mesmo se uma porta interna o engolir. `55P03` fora dessa condição segue como erro de banco ou, se o commit já iniciou, como tentativa indeterminada. `ta_apply_v6.py:725–732`, `ta_apply_v6.py:748–755`, `ta_apply_v6.py:900–902`, `ta_apply_v6.py:927–944` | [nao verificado]
| Timeout ou veto antes do commit | `transaction_timeout=4900ms` e `statement_timeout=4s` são limites do servidor. Um erro de banco que chega ao script antes do commit para o lote, salvo o ramo específico de `55P03`. Se falhar o próprio `SET SESSION`, ainda não há `TRAVA` unitária. Vetos da cerca, do fecho, do delta ou da fila revertem o ato antes de `INTENCAO`. Se falhar a guarda de `5 s` depois do `fsync`, sobra a intenção do bloqueio 3. A cerca memoriza especificamente `55P03`. Uma dependência pode capturar outro erro, cabendo às verificações seguintes vetar o estado resultante. `ta_apply_v6.py:725–755`, `ta_apply_v6.py:782–847`, `ta_apply_v6.py:893–938`, `ta_apply_v6.py:1045–1054`, `app/chamados/signals.py:112–119` |
| Erro ou interrupção durante o commit, antes de registrar seu retorno | O resultado no banco é indeterminado para o script. A `INTENCAO` já foi sincronizada. O `finally` acrescenta o PK a `incertos` e tenta gravar `INDETERMINADO`. Se essa gravação falhar, o desfecho pode faltar ou ficar incompleto. Se o commit retorna e a duração medida é `>= 5 s`, o ato permanece confirmado e o lote para depois do pós-check, se chegar a essa guarda. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:973–982` | [nao verificado]
| `TypeError`, outro erro, `SystemExit` ou `KeyboardInterrupt` dentro de `pos_check` | Os atos confirmados e seus desfechos permanecem. A guarda tenta `LOTE_PARADO` com classe da exceção, chamado e fase. A exceção propaga, com normalização de `SystemExit` que representaria código 0. O resumo, se emitido, tem `concluiu=false`, inclusive se a falha for no pós-check do último chamado e todos os atos estiverem commitados. `ta_apply_v6.py:937–938`, `ta_apply_v6.py:978–982`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1044–1076` | [nao verificado]
| `OSError` de arquivo ou saída | Na abertura, no `flock` ou no `fsync` do diretório do JSONL, o lote ainda não começou. Na escrita de `INTENCAO`, o ato reverte e a linha pode estar ausente, parcial ou completa sem confirmação de durabilidade. Na escrita de `COMMITADO`, vale o bloqueio 1. Se falhar a criação da foto em `SO_FOTO` ou `SOMBRA_REAL`, nenhum ato terá sido aplicado e a foto pode estar ausente, parcial ou completa. Para mensagens de encerramento há fallback de stdout para stderr em `OSError` ou `ValueError`. Se ambos falham, a mensagem pode faltar e `DB.close()` ainda é tentado pelo `finally` interno. `ta_apply_v6.py:206–210`, `ta_apply_v6.py:350–388`, `ta_apply_v6.py:925–959`, `ta_apply_v6.py:1018–1043`, `ta_apply_v6.py:1045–1076` | [nao verificado]
| `SystemExit` ou `KeyboardInterrupt` fora de `pos_check` | Antes da tentativa de commit, o ato reverte, com possível `INTENCAO` se já escrita. Durante a tentativa, vale o ramo indeterminado. Após confirmação, o commit permanece e o JSONL depende de onde ocorreu a interrupção. O handler externo não captura essas classes para emitir `LOTE_PARADO`. Se há pendência, `finally` tenta `LOTE_INCOMPLETO` e força código 1 para `SystemExit`. Uma interrupção entre atribuir `fim_commit` e acrescentar o recibo à lista ainda permite `COMMITADO` no JSONL com o PK aparecendo como pendente no resumo corrente. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–949`, `ta_apply_v6.py:1045–1076` | [nao verificado]

**Resposta direta.** O caminho de commit exige o recibo prévio sincronizado em `INTENCAO`, mas pode deixar **commit confirmado sem desfecho durável**. O script só escreve `COMMITADO` após o retorno de `commit_real()`. A fórmula de `concluiu` impede `true` com adiado, indeterminado ou pendente. `ta_apply_v6.py:383–388`, `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 3. Reentrada com a mesma foto

- **Zero DML do ato, zero segunda trilha e zero retomada do restante** quando já há histórico. O script lê o JSONL sob `flock` exclusivo antes da preparação global. Um par `INTENCAO` + `COMMITADO` põe o PK em `ja_commitados_antes`. Se `37274` segue encerrado, a preparação para em `alvo_ausente_ou_nao_vivo:37274`, antes da comparação da foto e de `executar_lote`. Mesmo que a preparação e a comparação passem, `foto_com_atos_anteriores` veta a execução. `ta_apply_v6.py:367–372`, `ta_apply_v6.py:391–411`, `ta_apply_v6.py:437–439`, `ta_apply_v6.py:509–517`, `ta_apply_v6.py:1032–1043`, `app/chamados/catalogo/motor.py:24–30`
- `INTENCAO` sem desfecho e `INTENCAO` seguida de `INDETERMINADO` ficam ambas em `commit_indeterminado`. O arquivo distingue as duas formas pela presença da segunda linha. O resumo as reúne e o leitor não resolve o resultado pelo banco. Uma linha sem `\n` veta a leitura. Se a intenção anterior já foi lida, o PK fica em `incertos` mesmo com o veto no desfecho truncado. `ta_apply_v6.py:391–411`, `ta_apply_v6.py:1032–1038`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 4. Escritor, exceções, relógio e SQL

- **Nenhum novo escritor de domínio apareceu no caminho da v6.** `aplicar` continua chamando `renovar_contexto` e `julgar_celula`. A cerca existe durante `aplicar`, observa DML por verbo e tabela, vigia push e emissão, executa apenas callbacks reconhecidos e preserva o primeiro veto. O fecho posterior confere estado encerrado, identidade e vivacidade das perguntas e lastro da saída. O delta confere preimagens, alvos e inventário de trilha. Para `CH`, `PG` e `CelulaDia`, o delta delimita as linhas. Para `Justificativa`, também delimita as colunas. A atribuição de cada comando efetivo a uma porta em `SOMBRA_REAL` v6 fica [nao verificado]. `CLAUDE.md:32`, `ta_apply_v5.py:637–699`, `ta_apply_v6.py:712–755`, `ta_apply_v6.py:758–839`, `ta_apply_v6.py:916–925`, `app/chamados/services/foto_e4b.py:51–84`
- **Exceções.** O script usa `except` tipados. A cobertura ampla do pós-check vem de `finally`. Há `except Exception` nas dependências, por exemplo no S143, na lavra da pergunta, na precedência do cartório e no recálculo. `ta_apply_v6.py:206–210`, `ta_apply_v6.py:725–732`, `ta_apply_v6.py:927–932`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1045–1054`, `app/chamados/signals.py:118`, `app/chamados/veredito_lavrado.py:265`, `app/ponto/services/cartorio.py:2127`, `app/ponto/services/fechamento.py:1401`
- **Relógios.** O script captura `timezone.now()` uma vez e fixa a função durante o lote. `monotonic()` continua real e inclui o tempo de persistir `INTENCAO` na medição até o retorno do commit. Os timeouts correm no servidor. Há também relógio de banco fora do patch se houver inserção de `DecisaoPergunta`: `entrada_em` usa `db_default=Now()`. A ocorrência dessa inserção no lote v6 fica [nao verificado]. `ta_apply_v6.py:886–900`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:1015–1016`, `app/ponto/services/fechamento.py:717`, `app/chamados/models.py:4445–4463`, `app/chamados/models.py:4867–4868`
- **SQL explícito.** Um `cursor.execute`, em `sql()`. Os nove comandos são `SELECT current_database(), current_schema()`, `SHOW server_version_num`, `SET SESSION transaction_timeout` de `60s` e de `4900ms`, os dois `SET TRANSACTION` (`REPEATABLE READ, READ ONLY` e `READ COMMITTED`), os dois `SET LOCAL` de timeout e `SET CONSTRAINTS ALL IMMEDIATE`. Este último atua na transação do chamado e força a checagem das constraints diferidas. O caminho de folha usa recálculo somente-leitura e montagem em memória. `ta_apply_v6.py:237`, `ta_apply_v6.py:256–267`, `ta_apply_v6.py:536–566`, `ta_apply_v6.py:748`, `ta_apply_v6.py:893–898`, `app/ponto/services/fechamento.py:613`, `app/folha/export.py:795`

## 5. Quem escreve e quem lê os campos no app

A tabela rastreia os campos alcançáveis pelas portas do ato. O conjunto efetivamente alterado por chamado em v6 fica [nao verificado]. `JUIZES.md` indica as autoridades de decisão e remete ao código vivo. `ta_apply_v6.py:807–839`, `ta_apply_v6.py:850–877`, `app/docs/JUIZES.md:7–15`

| Campos | Escritor e leitores |
|---|---|
| **Chamado — `contexto_json.marcos_faltantes`, `atualizado_em`** | `renovar_contexto` grava o JSON e inclui `atualizado_em`. `lastro.marcos_acesos` lê os marcos e a ata. O painel lê `atualizado_em` na versão do placar. O cartório pode chamar `_espelhar_marcos`, que usa a mesma porta e pode gravar também `_marco_por`. Leitor de `_marco_por` neste fluxo [nao verificado]. `app/chamados/services/contexto.py:52`, `app/chamados/services/contexto.py:82–105`, `app/chamados/models.py:80`, `app/ponto/services/lastro.py:75`, `app/ponto/services/lastro.py:170–180`, `app/chamados/services/painel.py:65`, `app/ponto/management/commands/detectar_ausencias.py:544–568` |
| **Chamado — `status_local`, `resolvido_em`, `via_encerramento`, `atualizado_em`, `urgencia`, `urgencia_original`** | O cartório chama `reconciliar`, que consulta `decidir` e grava via `_gravar_estado`. O par de urgência entra quando há rebaixamento. S143 e a fila leem `status_local`, `verbos` lê `resolvido_em`, I16 lê `via_encerramento`, e a própria transição lê o par de urgência para restaurá-lo. É a autoridade de Chamados indicada em `JUIZES.md`. `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:240–265`, `app/chamados/models.py:304–308`, `app/chamados/models.py:479–493`, `app/chamados/models.py:661–694`, `app/chamados/signals.py:91–105`, `app/chamados/services/painel.py:188–190`, `app/chamados/services/verbos.py:253–262`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1077–1078`, `app/docs/JUIZES.md:37`, `app/docs/JUIZES.md:62–66` |
| **Pergunta — `materializada_em`, `materializada_por_id`, `via_resolucao`, condicionalmente `respondida_em`, `validada_em`, `validada_por_id`; lavra `veredito_lavrado`, `julgado_em`, `janela_expira_em`** | S143 e a absolvição pela célula usam `carimbar`. S143 pode pedir `resposta='validar'` e relavra. `veredito_lavrado.lavrar` escreve o trio da lavra. C6, histórico e validação leem o carimbo e a resposta projetada, o placar lê `validada_por_id` e a tarefa do dia lê a lavra via `esta_stale`. A autoridade de validação em `JUIZES.md` distingue o ato de validar dos demais escritores de `validada_em`. `app/chamados/services/disputa_emissao.py:2120–2125`, `app/chamados/reconciliador.py:699`, `app/chamados/models.py:3467–3529`, `app/chamados/veredito_lavrado.py:213–234`, `app/chamados/veredito_lavrado.py:270–275`, `app/chamados/juizes.py:1502–1553`, `app/chamados/services/historico.py:96–111`, `app/chamados/services/validacao.py:381–382`, `app/chamados/services/verbos.py:263–270`, `app/chamados/services/tarefa_do_dia.py:486–489`, `app/docs/JUIZES.md:38–39`, `app/docs/JUIZES.md:81–87` |
| **Sequência `DecisaoPergunta` — pergunta, `ato`, `ato_em`, `ato_por_id`, `ato_texto`, `ato_motivo`, `resposta_mantem_validacao` e metadados de entrada** | Se o carimbo produz atos, grava por `DecisaoPergunta.registrar`. `leitura` reduz a sequência para resposta e validação, e `divergencia_ato_x_coluna` lê os metadados de entrada. `JUIZES.md` aponta a sequência como insumo da tarefa do dia. `app/chamados/models.py:3484–3529`, `app/chamados/models.py:4415–4463`, `app/chamados/models.py:4587–4614`, `app/chamados/models.py:4648`, `app/chamados/models.py:4829–4868`, `app/docs/JUIZES.md:81–87` |
| **Célula — `veredito`, `veredito_via`, `veredito_em`, `protestos`, `ata`, `status_dia`, `status_rotulo`** | O cartório fornece os fatos. A porta da célula lavra os campos e persiste via `salvar_e_emitir`. `fatos_do_dia` fornece a precedência e `carimbar_precedencia` a grava na ata. Lastro lê as lâmpadas, folha lê veredito e protestos, o serviço de veredito lê via e instante, e `status_do_dia_lavrado` lê status e rótulo. `app/ponto/services/cartorio.py:1905–1931`, `app/ponto/services/cartorio.py:2065–2074`, `app/ponto/portas/celula.py:994–1003`, `app/ponto/portas/celula.py:1046–1066`, `app/ponto/portas/celula.py:1127–1142`, `app/ponto/portas/celula.py:1242–1254`, `app/ponto/services/lastro.py:82–94`, `app/folha/export.py:1422–1432`, `app/ponto/services/veredito_celula.py:104–111`, `app/ponto/status_dia.py:286–289`, `app/docs/JUIZES.md:127–134` |
| **Célula — `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em`** | `carimbar` grava com os campos da lavra. O cartório lê `julgada_em` e `impressao` para decidir se a célula já está em dia. O vigia B5 lê os campos de ausência, batida e insumos. `app/ponto/portas/celula.py:1218–1238`, `app/ponto/services/cartorio.py:1443`, `app/ponto/management/commands/vigia_b5_ausencia.py:55–80` |
| **Justificativa — `status`, `descricao`; nota no fio** | `rejeitar_justificativas_dos_chamados` grava os dois campos no fecho elegível. A seleção de pendentes lê `status`, e o painel lê ambos. `nota.anexar_ocorrencia` grava a nota com chamado, autoria, conteúdo, hash e chave de evento, conforme o ramo. Histórico e tela leem a nota, e a própria porta lê a chave para deduplicar. `app/ponto/services/cartorio.py:48–56`, `app/ponto/services/cartorio.py:1587–1592`, `app/ponto/services/justificativa.py:279–288`, `app/ponto/services/justificativa.py:351–353`, `app/templates/ponto/partials/painel_justificativa.html:9`, `app/templates/ponto/partials/painel_justificativa.html:33–36`, `app/chamados/services/nota.py:75–109`, `app/chamados/services/historico.py:80–85`, `app/templates/chamados/detalhe_local.html:90–111` |
| **Outbox `EventoCelula` e `LogAuditoria`** | `emitir_evento_celula` insere célula, colaborador e data, com timestamp e defaults do modelo. O consumidor lê a fila por `processado_em`, `tentativas` e `criado_em`, agrupa por colaborador, usa a data nos serviços e grava `processado_em`, `tentativas` e `erro` em transação própria. Na auditoria, `core.observ.evento` insere usuário, ação, modelo, objeto, descrição, antes/depois, IP e ator. Tela, histórico e leitores de trilha consomem esses campos. `app/ponto/portas/celula.py:981–1003`, `app/chamados/models.py:3622–3639`, `app/escala/models.py:1871–1877`, `app/chamados/reconciliador.py:1389–1392`, `app/chamados/reconciliador.py:1493–1500`, `app/chamados/reconciliador.py:1549–1557`, `app/chamados/rejuncao.py:130`, `app/core/observ.py:127–153`, `app/core/models.py:295–307`, `app/templates/core/log_auditoria.html:55–74`, `app/chamados/services/historico.py:86–95`, `app/ponto/services/veredito_celula.py:115–122`, `app/ponto/services/flip_batida.py:89` |

**Disputa é um caso de veto.** A cerca permite `UPDATE` em `DisputaSupervisao`, e o S143 pode chegar à porta canônica `DisputaSupervisao.fechar`, que grava `fechada_em`, `fechada_por`, `resolucao` e `motivo_fechamento`. Uma mudança líquida nessa tabela é vetada pelo delta antes do commit, pois ela não está entre os alvos atualizáveis do ato. O juiz de fechamento da disputa é `pode_fechar`, como indica `JUIZES.md`. `ta_apply_v6.py:221–223`, `ta_apply_v6.py:807–839`, `app/chamados/services/disputa_emissao.py:2219–2231`, `app/chamados/models.py:2038`, `app/chamados/models.py:2191–2195`, `app/docs/JUIZES.md:65`

## 02/12 21:28 · sessao 2c4542bd27bf · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A e C corrigidos na cópia. O recorte local sem banco passou com 35 testes. **B segue em PERGUNTA DE DESENHO**, com o selo intacto. As alterações ficaram sem commit, conforme a proibição do brief e o rito que atribui a gravação à sessão. `../CLAUDE.md:388–389`

| Falha | Causa | Sítio | Cura | Prova |
|---|---|---|---|---|
| A · três `NameError` no feriado | O extrator AST omitia `_travar_dono_da_decisao`, chamado pelas portas de decisão e revogação. | `ponto/portas/he.py:151`, `:214`, `:513` | Carreguei a função real e os dublês de suas dependências nos dois arneses, com as asserções preservadas. `ponto/tests/test_feriado_l097_c11.py:137`, `:375` | Os três erros reproduziram na r6 e os três testes passaram com a cura. `ponto/tests/test_feriado_l097_c11.py:175`, `:192`, `:333` |
| C · custo de `pergunta_viva` | No diff `2bccfaa91..f733f25c4`, `composta` passou a chamar `leitura` de novo quando os textos divergiam, produzindo `2 != 1`. | `chamados/models.py:4746–4750` na r6 | A leitura do corte e a comparação com a resposta vigente usam a mesma sequência carregada. O texto histórico segue vindo do ato. `chamados/models.py:4640–4657`, `:4750–4757` | **RED-CERTO:** na r6, o teste novo contou duas chamadas a `decisoes.all()` e falhou. Com a cura, contou uma. O mutante que repõe a chamada a `cls.leitura(p)` quando os textos divergem voltou a falhar por duas chamadas. O ensaio do C6 em memória contou uma e cinco leituras para uma e cinco perguntas. `chamados/tests/test_os6_relogio_memoria.py:70–82`, `chamados/tests/test_e4c_f5_volta2_juizes.py:130–153` |
| C · origem do reapontamento | No mesmo diff, a r6 abriu dois ramos com uma chamada a `salvar_costura` em cada. O selo AST contou duas chamadas. | `chamados/services/fio.py:1150–1153` na r6 | Vinculei o corte ao escritor com `partial`. A chamada única ocorre antes de acordar a origem e conserva a âncora do mutante da catraca. `chamados/services/fio.py:1153–1163`, `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:395–398` | O selo passou. Restaurar os dois ramos em memória reproduziu `2 != 1`. O teste com corte confirmou um único `save` e a lavra no instante injetado. `chamados/tests/test_e4_c20.py:135–142`, `chamados/tests/test_os6_relogio_memoria.py:139–147` |
| B · validação iniciada pelo ato | O selo exige que cada `VALIDACAO` grave `validada_em` no mesmo instante. O S143 registra a validação do corte e preserva na coluna a validação posterior vigente. | `chamados/tests/test_e4c_f5_volta3_selos.py:20–29`, `chamados/models.py:3522–3546` | Pendente da decisão abaixo. `chamados/models.py:3562–3563` | O selo reproduziu a violação em `carimbar`. Forçar a coluna para o instante do corte fez os dois testes de validação posterior recusarem o carimbo com `par_ato_coluna`. `chamados/tests/test_os6_relogio_memoria.py:192–196`, `:258–274` |

**PERGUNTA DE DESENHO — B.** Quando o S143 fecha no corte e já existe uma validação posterior, qual requisito prevalece? Registrar a `VALIDACAO` histórica no instante do corte e preservar na coluna a posterior, como exigem os testes da OS6, ou exigir o pareamento de toda `VALIDACAO` com a coluna e deixar de registrar esse ato retroativo pelo S143? O primeiro comportamento é exigido em `chamados/tests/test_os6_relogio_memoria.py:261–274`. O segundo decorre do selo em `chamados/tests/test_e4c_f5_volta3_selos.py:20–29`.

**FILA.** Decisão de B, seguida do recorte oficial `chamados ponto core` e da verificação pelo Code e pelo opus. O contrato ORM de `prefetch` e a contagem SQL seguem **[nao verificado]**. A execução local ampliada encontrou falta de `django.utils` no teste vizinho de pauta de cadastro. `chamados/tests/test_e4c_f5_volta2_juizes.py:130–153`, `chamados/services/fabrica_da_celula.py:326`, `../CLAUDE.md:388–389`

Linha para o commit da sessão. `docs/GLOSSARIO.md:20`

```text
LEI-AKITA: origem=chamados/models.py:4626 + chamados/services/fio.py:1153, testemunha=sequência única de decisões e agora injetado na costura, RED=chamados/tests/test_os6_relogio_memoria.py:70, quem-mais-le=C6 e lavra do reapontamento, juizes novos=0, padrao=Clock Injection
```

## 02/12 21:18 · sessao fdeeb56b3e87 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

# ACORDA v3 — rascunho de contrato

**Aval `ACORDA-V3-RASCUNHO-0212-2115` · papel LEITURA.** A proposta é entregar à sessão uma **CANDIDATA PRONTA**, com as provas da árvore candidata e a decisão que falta. A sessão hoje colhe e despacha a cada despertar, confere o RED e faz a conferência independente do Codex. Transferir essas etapas exige os cortes de lei da seção 5. `CLAUDE.md:339–353` · `CLAUDE.md:387–394` · `CLAUDE.md:444–460`

**Base do mapa.** “HEAD” abaixo significa a cópia de leitura identificada pelo usuário como `0eb9db8d1a9b9a69f0eeb790d2b192660263f880`. A cópia veio sem `.git`, então a identidade do commit é [nao verificado]. “c12” indica o lado `+` do `obra.diff` fornecido. O RELATO atribui `ce8541351` à c12 na worktree da obra. Ativação das units, execução dos selos nesta leitura e estado atual de produção são [nao verificado]. `app/docs/RELATO.md:16913` · `bin/systemd/rc-sem-colher.service:4–9` (diff c12)

## 1. CONTRATO v3

### As cinco linhas do CONTRATO-DE-INSTRUMENTO

1. **Quem chama.** A sessão admite uma vez a obra da ORDEM VIVA, com dossiê, pré-requisitos, escopo, base e cópia identificados. O script determinístico assume o encadeamento. O Codex constrói pelo wrapper onde tem permissão. A lista fechada fica com o Opus pela regra vigente, até corte literal. `app/docs/PISTA.md:174–180` · `CLAUDE.md:387–408` · `CLAUDE.md:424–443` · `CLAUDE.md:472` · [nao verificado]
2. **Quem espera.** O script espera os filhos que lançou e recolhe seus resultados pelo retorno do processo e pelos recibos identificados. Um command hook `asyncRewake` espera a publicação de uma **decisão** por evento bloqueante e entrega o aviso com `exit 2`. Construção, RED, verificação, recorte, inteira e cura intermediária seguem sem turno da sessão. `hooks.md:408` · `hooks.md:4211` · `bin/suite.sh:453–499` · [nao verificado]
3. **Falha e limite.** Proposta de **três voltas automáticas por obra**, inicial incluída, e parada antecipada na segunda reprovação procedente da mesma classe. Valem os prazos e motivos das portas existentes. Recibo ausente, incompleto ou divergente interrompe o avanço e fica registrado. O prazo do hook é nativo e independente do teto de voltas. Entrega no timeout e teto de duração suportado na instalação são [nao verificado]. `CLAUDE.md:450–460` · `bin/codex_pergunta.sh:132–143` · `bin/codex_pergunta.sh:447–460` · `bin/suite.sh:469–486` · `hooks.md:4211`
4. **Medida.** Por obra, contar voltas, turnos da sessão por decisão, turnos por resultado intermediário, decisões perdidas e decisões duplicadas. Medir da publicação da decisão à retomada e, separadamente, minutos de vaga livre com obra apta. Aceite proposto: **zero** perda, duplicata ou turno por `.rc` intermediário, inclusive com publicação durante o armamento e sessão ociosa. Série do piloto [nao verificado]. `app/docs/PISTA.md:175–179` · `CLAUDE.md:439–443` · `CLAUDE.md:461` · `app/docs/RELATO.md:16918`
5. **Quem desliga.** Ronald pausa a admissão do piloto com dono, motivo e condição de saída e decide a reversão do pouso próprio se houver perda, duplicação ou turno indevido. A pausa impede novos lançamentos. A destinação de cada execução em voo segue a prova do titular e o rito de cancelamento de volta superada. `bin/pausar.sh:8–20` · `CLAUDE.md:300–312` · `CLAUDE.md:359–362` · `CLAUDE.md:407–416` · [nao verificado]

### Estados, transições e escritores

O **script é o único escritor do estado da obra**. A sessão publica admissão e decisões em entradas próprias. Wrapper, verificador e pista escrevem seus recibos. O hook lê a decisão pendente e comunica. A chave proposta é `obra + volta + etapa + id da execução`, vinculada à base e à árvore medidas. A reserva e o consumo ficam no mesmo registro persistente, sob a trava da obra. Reinício reconcilia a execução reservada antes de lançar outra. `bin/codex_pergunta.sh:723–744` · `bin/codex_pergunta.sh:1070–1081` · `bin/suite.sh:453–475` · `bin/rc_sem_colher.py:807–830` (c12) · [nao verificado]

| Estado | Único escritor | Entrada e próxima transição |
|---|---|---|
| `ADMITIDA` | Script | Valida entrada da sessão, dossiê, pré-requisitos e cópia. Reserva a volta 1 e abre `CONSTRUINDO` quando a porta admite. `CLAUDE.md:407–420` · `CLAUDE.md:424–443` · `CLAUDE.md:472` · [nao verificado] |
| `CONSTRUINDO` | Script | Chama o construtor pela porta autorizada. Mudança admitida e entrega identificada levam a `RED`. Contenção leva a `AGUARDANDO RECURSO`. Recusa de inventário ou perda de lease leva a `INTERROMPIDA`. `bin/codex_pergunta.sh:447–460` · `bin/codex_pergunta.sh:1022–1039` · [nao verificado] |
| `RED` | Script | Executa o teste na base sem a cura, confere a asserção esperada, exige verde na candidata e executa o mutante que remove só a regra. Mutante que cai no preparo, em exceção alheia ou em outra asserção dá falha de prova. Prova aceita leva a `RECORTE`. A delegação da conferência ao script depende da pergunta 2. `app/docs/PROMPTS.md:3224–3225` · `CLAUDE.md:387–389` · `bin/tests/test_rc_sem_colher.sh:1641–1711` (c12) · [nao verificado] |
| `RECORTE` | Script | Usa `bin/suite.sh --dir <cópia> --volta <base>` ou o `--only` de labels previsto no dossiê. Verde com recibo da árvore esperada leva a `PRÉ-VERIFICAÇÃO`. `bin/suite.sh:168–176` · `bin/suite.sh:200–226` · `bin/suite.sh:453–499` · [nao verificado] |
| `PRÉ-VERIFICAÇÃO` | Script | Chama `CODEX_PAPEL=verificador` pela porta existente. Confere a identidade da resposta e consome um veredito com evidência por classe. Veredito aceito leva a `INTEIRA`. Achado procedente segue a regra de cura ou escalada abaixo. A atribuição vigente da conferência ao Code depende da pergunta 2. `CLAUDE.md:444–460` · `bin/disjuntor.py:861–923` · [nao verificado] |
| `INTEIRA` | Script | Executa `bin/suite.sh --dir <cópia> --motivo "pre-opus <OBRA>"`. Exige recibo verde da mesma árvore. Como o pedido exige pista, `ROTA VM` fica registrada como desvio de rota e a candidata permanece pendente. `bin/suite.sh:292–299` · `bin/suite.sh:321–341` · `bin/suite.sh:491–507` · [nao verificado] |
| `AGUARDANDO RECURSO` | Script | Preserva a vez em contenção comprovada. Volta na mesma etapa após evento de liberação com a porta reconferida, ou por retomada explícita. A conclusão de um filho próprio fornece um evento. Há [nao verificado] para uma notificação geral de vaga liberada que prove a soltura do flock. `bin/codex_pergunta.sh:447–460` · `bin/codex_pergunta.sh:600–625` · `bin/codex_pergunta.sh:741–744` |
| `CURA` | Script | Um vermelho qualificável ou achado procedente, com saldo e sem repetição, gera brief do delta e abre a próxima volta em `CONSTRUINDO`. Qualquer mudança de árvore invalida os verdes da anterior para fins de prontidão. `CLAUDE.md:354–358` · `CLAUDE.md:450–459` · [nao verificado] |
| `CANDIDATA PRONTA` | Script | Publica base, SHA/árvore, diff, RED/controle/mutante, recorte, inteira, laudos, comandos e recibos. Emite decisão `OPUS FINAL` quando obrigatório ou `MERGE/DEPLOY` quando a obra já está apta a essa decisão. A sessão conserva a conferência de pouso. `CLAUDE.md:256–269` · `CLAUDE.md:354–362` · `CLAUDE.md:394–401` · `CLAUDE.md:447–460` · [nao verificado] | [nao verificado]
| `DECISÃO PENDENTE` | Script | Publica uma borda para `lei`, `!` ou segunda reprovação da mesma classe. A transição seguinte exige entrada explícita da sessão ou do Ronald, conforme a autoridade. Opus final reprovou → retorna à pré-verificação pelo rito vigente, com o saldo da mesma obra. `CLAUDE.md:276–292` · `CLAUDE.md:305–312` · `CLAUDE.md:450–460` · [nao verificado] |
| `INTERROMPIDA` | Script | Registra teto esgotado, falha operacional, perda de prova ou pausa. Sem uma das decisões autorizadas, fica para consulta e retomada explícita. A escalada de CODEX 5(d) e o caso de teto sem classe repetida pedem o corte da pergunta 4. `CLAUDE.md:407–416` · `CLAUDE.md:456–460` · [nao verificado] |
| `ENCERRADA` | Script | Registra o resultado comprovado da decisão da sessão. Opus final, merge e deploy pertencem à sessão e às portas vigentes. A inteira pré-Opus é prova da candidata. Para o pouso vale a certificação da árvore que pousa. `CLAUDE.md:268` · `CLAUDE.md:354–362` · `bin/pista_certifica.sh:2–17` · [nao verificado] |

**Teto e mesma classe.** A volta é debitada antes da primeira execução admitida. Uma cura ou um relance que execute novamente após timeout consome nova volta. Contenção provada antes de executar preserva a vez, com prazo e sem relançamento por relógio. Reinício, nova sessão, novo SHA ou renomeação de pasta preservam o saldo da obra. A chave de repetição proposta é **obra + código da regra violada + predicado da falha**, com evidência e versão da classificação. Duas reprovações procedentes em execuções distintas, após oportunidade de cura, bastam. Exemplo: **segundo escritor do mesmo campo fora da porta** continua a mesma classe se a escrita mudar de arquivo. Dois achados no mesmo laudo contam uma ocorrência por classe. `rc=124`, `75`, falha de fixture e laudo ambíguo ficam como resultados operacionais ou prova insuficiente, sem inferir classe pelo rc ou pela prosa. O B3 vigente conta voltas e reprovações por suas próprias fontes. `CLAUDE.md:450–460` · `bin/disjuntor.py:879–882` · `bin/disjuntor.py:972–978` · `bin/disjuntor.py:1000–1026` · `bin/codex_pergunta.sh:447–460` · [nao verificado]

**Despertar.** Proposta de armar um command hook específico no `PostToolUse` da chamada explícita de admissão ou retomada. Um consumidor por sessão se inscreve no evento antes de ler as decisões já pendentes. O script publica em armazenamento persistente antes de sinalizar. O hook devolve `2` com os IDs pendentes agrupados. A sessão confirma o consumo antes de rearmar. Reinício ou perda de evento pede reconciliação pontual do registro. O gatilho observa o registro de decisões. O `.rc` bruto fica com o script. O anexo documenta o despertar imediato da sessão ociosa e o timeout do hook. Filtro efetivo do gatilho, entrega de ponta a ponta, rearme e comportamento na versão instalada são [nao verificado]. `hooks.md:408` · `hooks.md:4211` · `bin/disjuntor.py:2149–2151` · `bin/codex_pergunta.sh:723–744`

## 2. Mapa de intervenção

| Sítio | HEAD da cópia | Lado `+` do diff c12 e destino v3 |
|---|---|---|
| `bin/rc_sem_colher.py` — foto e consulta | `_obras_vivas`, `sem_colher`, `sem_proxima`, OCIOSA/RAIAS e saída `0/3/1`. `bin/rc_sem_colher.py:135–181` · `bin/rc_sem_colher.py:198–219` · `bin/rc_sem_colher.py:355–420` · `bin/rc_sem_colher.py:424–467` | Aproveitar a foto e as consultas de diagnóstico. Para obra admitida, o avanço usa recibo do produtor vinculado à etapa. A seleção pelo `.rc` mais novo continua insuficiente para esse fim, inclusive no filtro c12 dependente do `PROXIMO` corrente. `bin/rc_sem_colher.py:220–312` · `bin/rc_sem_colher.py:331–355` · `bin/rc_sem_colher.py:494–579` · `bin/rc_sem_colher.py:951–1012` (c12) |
| `bin/rc_sem_colher.py` — despacho e RELATO | `main` faz consulta. `bin/rc_sem_colher.py:424–467` | Substituir `PROXIMO` como comando, gramática de `lanca.sh`, reserva por hash do plano, `planeja/executa`, marca no `Popen` e escrita de `OBRA PARADA` pelo caminho de despacho. Registro de etapa e consumo passam ao script. `bin/rc_sem_colher.py:75–116` · `bin/rc_sem_colher.py:608–677` · `bin/rc_sem_colher.py:680–830` · `bin/rc_sem_colher.py:833–877` · `bin/rc_sem_colher.py:930–1012` (c12) |
| `bin/hook_stop_fila1.py` | `_topo`, prova de PID/arquivo/`ESPERANDO` e censo, checador do RELATO e `main` síncrono. `bin/hook_stop_fila1.py:516–554` · `bin/hook_stop_fila1.py:661–711` · `bin/hook_stop_fila1.py:813–953` · `bin/hook_stop_fila1.py:1676–1820` | Reaproveitar decode e uma autoridade para a prova de ocupação. Retirar da proposta a inserção periódica de `OBRA PARADA` e sua dependência nova de `_abaixo_da_janela`. O despertar fica em outro handler. `bin/hook_stop_fila1.py:554–566` · `bin/hook_stop_fila1.py:826–870` · `bin/hook_stop_fila1.py:1693–1713` · `bin/rc_sem_colher.py:720–767` (c12) |
| `bin/disjuntor.py` — `ESPERA_UNICA` | Cria a marca antes do juiz. O `find` por `ctime` procura `*.rc` a cada 5 s por até 300 s. O status final vem do juiz inicial, inclusive após expirar o laço. `bin/disjuntor.py:2144–2151` | Sem hunk c12. Com o corte da pergunta 1, substituir a chamada e a mensagem canônica pelo armamento orientado a decisões. O juiz c12 também seria chamado em modo despacho pela string atual, porque ela omite `--sem-despacho`. `bin/disjuntor.py:2149–2151` · `bin/rc_sem_colher.py:930–946` (c12) |
| `bin/disjuntor.py` — `espera_nega`, `polling_nega`, PreToolUse | `espera_nega` julga a forma do laço e preserva o recibo `ssh pista espera … > arquivo`. `polling_nega` barra a 3ª consulta ao mesmo alvo em 10 min. O PreToolUse aplica ambos ao Bash principal e tem outras guardas próprias. `bin/disjuntor.py:2130–2132` · `bin/disjuntor.py:2332–2413` · `bin/disjuntor.py:2434–2469` | Sem hunk c12. Trocar a autorização e a mensagem da espera antiga, preservar a negativa de polling e a coleta de recibo. Mapear `codex_decide` e a triagem na chamada direta do script, pois o PreToolUse hoje vê o comando da sessão. Atualizar os selos acoplados à forma literal. `bin/disjuntor.py:1744–1760` · `bin/disjuntor.py:2457–2469` · `bin/tests/test_agente_no_modelo.sh:245–279` · `bin/tests/test_agente_no_modelo.sh:313–342` · `bin/tests/test_rc_sem_colher.sh:825–853` |
| `bin/codex_pergunta.sh` | Entrada por obra, papel, hash e paths. Pausa, censo e admissão antes do construtor. `CODEX_RESULTADO`, `r.md.rc` por rename quando aplicável, `r.md.id` da resposta e rc final. `bin/codex_pergunta.sh:99–131` · `bin/codex_pergunta.sh:447–460` · `bin/codex_pergunta.sh:534–552` · `bin/codex_pergunta.sh:581–625` · `bin/codex_pergunta.sh:723–744` · `bin/codex_pergunta.sh:1070–1085` | Sem hunk c12 no wrapper. Reusar como porta. O script consome a saída final e seus motivos, vinculados à chamada. O `r.md.rc` sai antes do fecho da vaga e de `CODEX_RESULTADO`, portanto sozinho é insuficiente para abrir outra etapa. Preservar JUIZ-FECHADA e inventário. `bin/codex_pergunta.sh:278–288` · `bin/codex_pergunta.sh:723–744` · `bin/codex_pergunta.sh:1022–1039` |
| `bin/suite.sh` | Entrada `--dir`, `--volta`/`--only`, guarda da inteira, foto da cópia, rota, recibo e log. `bin/suite.sh:168–176` · `bin/suite.sh:200–226` · `bin/suite.sh:292–299` · `bin/suite.sh:321–343` · `bin/suite.sh:446–507` | Sem hunk c12 na suite. Usar a entrada existente no script. A gramática c12 recusa recorte e inteira como chamadas do wrapper. A suite pode seguir para VM conforme a rota existente e repete coleta de recibo/log de forma limitada. O v3 exige prova da rota para aceitar a etapa na pista e dispensa um laço externo de consulta. `bin/rc_sem_colher.py:608–614` (c12) · `bin/suite.sh:330–341` · `bin/suite.sh:459–485` |
| `.claude/settings*.json` | Na cópia, `.claude/settings.json` registra `Stop`, `PreCompact`, `SessionStart` para `compact`/`clear` e `PreToolUse`. Outros settings efetivos da instalação [nao verificado]. `.claude/settings.json:2–73` | Sem hunk c12. Acrescentar handler `command` com `asyncRewake` no gatilho específico de admissão/retomada. Manter as entradas de encerramento, handoff e guarda. O campo `async: true` sozinho entrega no turno seguinte. `.claude/settings.json:3–73` · `hooks.md:408` · `hooks.md:4211` |
| Units e lei da pista | RAIAS 3 ainda manda esperar, colher e despachar na sessão. A ficha ACORDA ainda pede despertar por ociosidade e veda instrumento novo. `CLAUDE.md:339–353` · `app/docs/BACKLOG.md:2298` | Retirar o timer e a service despachante do desenho v3, condicionados ao corte de lei. Sem troca simultânea de donos, o timer c12 e o script podem ambos tentar avançar a obra. Atualizar os selos do ciclo de vida junto do corte. `bin/systemd/rc-sem-colher.timer:1–7` · `bin/systemd/rc-sem-colher.service:1–9` · `bin/tests/test_rc_sem_colher.sh:1551–1564` · `bin/tests/test_rc_sem_colher.sh:1859–1873` (c12) · [nao verificado] |

## 3. Stop — lista de mudanças

1. **Manter o Stop síncrono no registro atual.** Fila pendente continua aviso de trilha por borda. O `exit 2` de despertar pertence ao handler `asyncRewake`. No Stop síncrono, `exit 2` impede a parada e continua a conversa. `.claude/settings.json:3–13` · `bin/hook_stop_fila1.py:1772–1818` · `hooks.md:945` · `hooks.md:4211`
2. **Manter despacho e espera fora de `main`.** A cópia já termina sem chamar `rc_sem_colher.py` para despachar. A c12 explicita a retirada do vigia no Stop e leva o despacho ao timer. O v3 conserva a primeira parte e substitui o timer pelo encadeamento do script. O selo T1 deve exigir caminho limpo na trilha, além de rc 0 e stdout vazio, porque a falha aberta também produz os dois últimos. `bin/hook_stop_fila1.py:143–153` · `bin/hook_stop_fila1.py:1691–1820` · `bin/hook_stop_fila1.py:1709–1713` (c12) · `bin/tests/test_rc_sem_colher.sh:1551–1564` (c12)
3. **Aproveitar `errors='replace'` no checador do RELATO.** Preservar o rc e o diagnóstico de uma saída com bytes inválidos. A c12 usa a captura já existente. O checador continua antes dos caminhos de liberação. `bin/hook_stop_fila1.py:1676–1710` · `bin/hook_stop_fila1.py:1693–1706` (c12) · `bin/tests/test_rc_sem_colher.sh:1052–1065` (c12)
4. **Compartilhar a prova de processo ativo em uma única função.** O Stop continua exigindo forma literal e papel de censo/leitura para `PAREI: censo-…`. O diagnóstico de ocupação pode chamar o mesmo reconhecedor, com os papéis adequados à consulta. Preservar o vínculo por obra, wrapper, UID e identidade do processo. `bin/hook_stop_fila1.py:624–694` · `bin/hook_stop_fila1.py:813–870` · `bin/hook_stop_fila1.py:826–870` (c12) · `bin/rc_sem_colher.py:517–524` (c12)
5. **Conservar a janela do topo e a prova de `ESPERANDO`.** A c12 acrescenta `_abaixo_da_janela` para o escritor de `OBRA PARADA`. Esse consumidor sai do caminho v3. Stop, B3 e os leitores existentes continuam pela regra do topo. O Stop continua dono da memória de `ESPERANDO` e a consulta lê com `memoriza=False`. `bin/hook_stop_fila1.py:500–554` · `bin/hook_stop_fila1.py:711–752` · `bin/hook_stop_fila1.py:896–953` · `bin/hook_stop_fila1.py:554–566` (c12) · `bin/rc_sem_colher.py:731–767` (c12)
6. **Conservar a ordem e as responsabilidades das guardas.** Prova do RELATO, B4, orçamento, BACKLOG, `PAREI`, `ESPERANDO` e avisos por borda mantêm seus caminhos. O Stop segue consultando B3 para recados. O bloqueio de merge continua na porta de merge. O novo despertar por classe lê o veredito da obra, sem usar a contagem ou os avisos do Stop como prova da classe. `bin/hook_stop_fila1.py:1541–1569` · `bin/hook_stop_fila1.py:1701–1818` · `bin/disjuntor.py:1000–1026` · `bin/disjuntor.py:1299–1327`

## 4. O que aproveitar da c12 e c13

| Decisão | Motivo |
|---|---|
| **Aproveitar da c12** a foto de diagnóstico, a prova comum de ocupação e a distinção de vocabulário `próximo=`/`estado=`. | Uma consulta continua útil para `SEM COLHER`, `SEM PRÓXIMA`, `OCIOSA` e `PARADA`. Para `PARADA`, preservar o relógio já definido, incluindo última escrita sem `PROXIMO.md` como adiamento e `desde=?` quando falta evidência. Preservar `NAO SEI` quando a meta-trava impediu a sonda. Ocupação ainda pode variar entre consultas dentro da mesma chamada c12. `bin/rc_sem_colher.py:254–312` · `bin/rc_sem_colher.py:517–579` · `bin/rc_sem_colher.py:720–729` · `bin/rc_sem_colher.py:951–1004` (c12) |
| **Aproveitar o executor de argv fixo como princípio**, a revalidação sob trava, a reserva durável e a equivalência `construtor`/`--construtor`. | São bases para uma chamada identificada. A reserva c12 é gravada antes de `Popen`, então pode sobrar intenção sem lançamento confirmado. `_reservas` também reduz a trilha a um valor por hash. O v3 precisa preservar os IDs de execução e reconciliar essa janela. D16 prova o argv e a ausência de vazamento no stdout, com a presença efetiva do conteúdo em `wrapper.out` ainda por selar. `bin/rc_sem_colher.py:173–177` · `bin/rc_sem_colher.py:636–641` · `bin/rc_sem_colher.py:773–830` · `bin/tests/test_rc_sem_colher.sh:1

[truncado em 20000 de 27345 caracteres]

## 02/12 21:14 · sessao 90de8164b498 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
# apply_v6 | Pontos alterados em relação ao anexo ta_apply_v5.py:
# - Imports, saída de encerramento e JSONL de atos (ta_apply_v5.py:182,
#   ta_apply_v5.py:323). O primeiro APPLY cria o JSONL ao lado da foto
#   existente. SOMBRA_REAL usa o mesmo caminho a partir da sua própria foto.
# - Recibo e desfecho do ato antes da saída unitária (ta_apply_v5.py:811,
#   ta_apply_v5.py:848, ta_apply_v5.py:857, ta_apply_v5.py:875). O recibo
#   da INTENCAO inclui as preimagens, pós-imagens e IDs em recibo["mudancas"]
#   e os IDs do chamado e seus alvos em recibo["dp"].
# - Guarda do pós-check e rc de SystemExit (ta_apply_v5.py:899,
#   ta_apply_v5.py:934, ta_apply_v5.py:944).
# - Leitura antecipada do histórico e conclusão do lote (ta_apply_v5.py:905,
#   ta_apply_v5.py:927, ta_apply_v5.py:933, ta_apply_v5.py:948).
#   Um prefixo confirmado entra em ja_commitados_antes. Uma intenção sem
#   desfecho entra em commit_indeterminado. A reentrada mantém a validação [nao verificado]
#   original da foto e veta novo APPLY com atos anteriores. Em SO_FOTO,
#   pendentes é vazio porque o modo termina na gravação da foto.
# - Identidade byte a byte do anexo com o SHA-256 informado e execução
#   integral da v6 em Django, sombra ou PROD [nao verificado].
"""
TURNO-ABERTO-CLASSE — apply_v6 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    with os.fdopen(fd, "a+b") as atos:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    if atos.write(linha) != len(linha):
        raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
    atos.flush()
    os.fsync(atos.fileno())


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = pk
            incertos.append(pk)
        else:
            exigir(estado in ("COMMITADO", "INDETERMINADO") and pk == em_aberto, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado == "COMMITADO": [nao verificado]
                ja_commitados_antes.append(pk)
                incertos.remove(pk)
            em_aberto = None


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
        except (TypeError, ValueError):
            raise Fora(f"entrada_invalida:{pk}") from None
        exigir(not timezone.is_naive(instante), f"entrada_sem_fuso:{pk}")
        entradas = list(batidas.filter(tipo="E", timestamp=instante)[:2])
    else:
        ids = {t.entrada.pk for t in turnos if t.entrada}
        entradas = list(batidas.filter(tipo="E", pk__in=ids)[:2])
    exigir(len(entr

[truncado em 20000 de 46672 caracteres]

## 02/12 21:06 · sessao dc26b4e1dbe9 · TURNO-ABERTO-CLASSE · verificador · origem=Code

**BLOQUEIA 3 pontos para PROD.** A revisão usa o texto colado de `ta_apply_v5.py` e a cópia do código. A identidade byte a byte com o arquivo de SHA-256 `3f2a6ca5…` e a execução desses ramos em PROD ficam [nao verificado].

1. **Commit sem recibo por chamado gravado.** Em `APPLY`, o JSON é lido como foto inicial. O recibo do ato é montado em memória e enviado apenas ao stdout. Contraexemplo: o commit de `37274` retorna e o stdout redirecionado falha com `OSError` em `TRAVA`, `DML` ou `REVERSAO_PENDENTE`. O chamado fica commitado, o JSON ainda contém só a foto inicial e o recibo da alteração pode faltar por inteiro. Mesmo com stdout funcionando, o script não acrescenta esse recibo ao JSON. `ta_apply_v5.py:182`, `ta_apply_v5.py:323`, `ta_apply_v5.py:811`, `ta_apply_v5.py:848`, `ta_apply_v5.py:869`, `ta_apply_v5.py:875`, `ta_apply_v5.py:927`. [nao verificado]
2. **Falha pós-commit sem `LOTE_PARADO`.** Contraexemplo: depois do primeiro commit, `pos_check` levanta `TypeError`. A exceção interrompe o lote, o commit permanece e o erro escapa dos três handlers de `main`. Um `SystemExit` direto em `pos_check` também escapa, inclusive `SystemExit(0)`. Com stdout funcional, o `finally` ainda mostra o prefixo em `RESUMO`, com `concluiu=false`. `ta_apply_v5.py:814`, `ta_apply_v5.py:900`, `ta_apply_v5.py:934`, `ta_apply_v5.py:944`. [nao verificado]
3. **`concluiu=true` com chamado pendente.** Contraexemplo: o último chamado recebe `55P03` ao adquirir a trava da empresa. Ele entra em `adiados`, o `pos_check` final pode passar sobre o prefixo já commitado e `main` sai com `concluiu=true` e o último chamado em `pendentes`. `ta_apply_v5.py:825`, `ta_apply_v5.py:851`, `ta_apply_v5.py:899`, `ta_apply_v5.py:933`, `ta_apply_v5.py:948`. [nao verificado]

### 1. Banco e reversão em cada falha

| Ramo | Banco | Arquivo e saída |
|---|---|---|
| `55P03` observado com `pedido` preenchido e antes de iniciar o commit | Rollback do chamado corrente. O prefixo anterior permanece e o lote tenta os próximos. A cerca guarda o `55P03` para relançá-lo mesmo quando uma porta interna o captura. | Foto inicial preservada. Sai `ADIADO`, sem recibo do ato corrente. `ta_apply_v5.py:652`, `ta_apply_v5.py:674`, `ta_apply_v5.py:820`, `ta_apply_v5.py:851`, `ta_apply_v5.py:863`, `ta_apply_v5.py:888`. | [nao verificado]
| Timeout de `4900ms` antes do commit | O ato corrente não confirma. Se o erro chega a `main` como `DatabaseError`, o lote para. O `statement_timeout` de `4s` é outro limite e, se o erro propagar, segue o handler de banco, sem `ADIADO` salvo se a condição específica de `55P03` for satisfeita. | Foto inicial preservada. Sem recibo do ato se o commit não iniciou. Se o próprio `SET SESSION` falhar, ele está antes do `try` unitário e não gera `TRAVA` daquele chamado. `ta_apply_v5.py:818`, `ta_apply_v5.py:823`, `ta_apply_v5.py:851`, `ta_apply_v5.py:857`, `ta_apply_v5.py:937`. | [nao verificado]
| Falha durante `commit_real()`, antes de o cliente registrar o retorno | O resultado do chamado corrente é indeterminado para o script. O código o coloca em `incertos`, fora de `commitados` e de `pendentes`. | Foto inicial preservada. Se a emissão funcionar, sai `COMMIT_INDETERMINADO` com os campos e IDs apurados antes do commit. `ta_apply_v5.py:811`, `ta_apply_v5.py:848`, `ta_apply_v5.py:857`, `ta_apply_v5.py:875`, `ta_apply_v5.py:948`. | [nao verificado]
| Veto da cerca, falha no fecho ou no delta, ou `SystemExit` antes do commit | Rollback do ato corrente. A cerca valida DML e callbacks. O fecho exige chamado encerrado, identidade das perguntas preservada, nenhuma pergunta viva e lastro da saída. O delta exige preimagem, alvo e inventário de trilha compatíveis. | Foto inicial preservada, sem recibo de commit. `Fora` gera `LOTE_PARADO`. `SystemExit` direto passa pelo `finally` e propaga. `ta_apply_v5.py:637`, `ta_apply_v5.py:667`, `ta_apply_v5.py:707`, `ta_apply_v5.py:732`, `ta_apply_v5.py:841`, `ta_apply_v5.py:934`. | [nao verificado]
| Erro em `pos_check` depois do commit | O commit corrente e os anteriores permanecem. `Fora`, `DatabaseError`, `OSError` e `ValueError` têm handler. `TypeError` e `SystemExit` diretos escapam. Um commit confirmado com tempo observado `>= 5s` também permanece e o lote para depois da conferência, se ela chegar ao fim. | A foto inicial permanece. A tentativa de imprimir o recibo já ocorreu antes do `pos_check`. Uma falha persistente no stdout pode impedir também `LOTE_PARADO`, `DP`, `RESUMO` e a chamada final a `DB.close()`. `ta_apply_v5.py:875`, `ta_apply_v5.py:899`, `ta_apply_v5.py:934`, `ta_apply_v5.py:944`. | [nao verificado]
| `OSError` ao gravar a foto inicial em `SO_FOTO` ou `SOMBRA_REAL` | Nenhum chamado foi aplicado. | A falha pode deixar o arquivo ausente, parcial ou completo sem confirmação de durabilidade. A criação é exclusiva e o código não remove o arquivo em caso de erro. `ta_apply_v5.py:323`, `ta_apply_v5.py:916`, `ta_apply_v5.py:921`, `ta_apply_v5.py:941`. | [nao verificado]

No fluxo do anexo, **`COMMITADO` só é emitido depois que `commit_real()` retorna**. A janela demonstrável é a inversa, de commit confirmado sem recibo durável por chamado. `ta_apply_v5.py:811`, `ta_apply_v5.py:875`. [nao verificado]

### 2. Reentrada com a mesma foto

Se `37274` já foi encerrado pela primeira execução e continua encerrado, a segunda para na preparação global com `LOTE_PARADO`, motivo `alvo_ausente_ou_nao_vivo:37274`, e sai com código 1. Isso ocorre antes da comparação da foto e de `executar_lote`. O prefixo anterior fica no banco, o restante não é retomado, e o relançamento faz **zero DML do ato, sem segunda trilha** de `LogAuditoria`, `EventoCelula` ou `FollowupChamado`. As listas do novo `RESUMO` começam vazias, então ele pode listar todo `FECHAM` como pendente mesmo com um prefixo já gravado pela execução anterior. `ta_apply_v5.py:364`, `ta_apply_v5.py:437`, `ta_apply_v5.py:485`, `ta_apply_v5.py:905`, `ta_apply_v5.py:927`, `ta_apply_v5.py:934`, `ta_apply_v5.py:948`, `app/chamados/catalogo/motor.py:24`, `app/chamados/catalogo/motor.py:30`.

### 3. Escritores da DML

O caminho rastreado usa as portas existentes. Os totais da sombra contam comandos por verbo e tabela. A cerca confere tabelas e destino, e as fotos conferem as mudanças de estado. A atribuição individual de cada comando da sombra a uma pilha de chamadas fica [nao verificado]. `CLAUDE.md:32`, `ta_apply_v5.py:637`, `ta_apply_v5.py:732`, `sombra2_resumo.out:10`.

| Tabela | Porta no caminho rastreado |
|---|---|
| `chamados_chamadocolaborador` | `renovar_contexto` grava contexto e `atualizado_em`. O cartório chama `reconciliar`, que passa por `_gravar_estado` para fechar. `ta_apply_v5.py:695`, `app/chamados/services/contexto.py:82`, `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:661`, `app/chamados/models.py:304`. |
| `chamados_perguntadisputa` | O fecho aciona o S143 e a relavra pela porta `veredito_lavrado.lavrar`. A absolvição pela célula também passa pelo carimbo da pergunta. `app/chamados/signals.py:91`, `app/chamados/models.py:319`, `app/chamados/veredito_lavrado.py:254`, `app/ponto/services/cartorio.py:1026`, `app/chamados/models.py:3426`, `app/chamados/models.py:3521`. |
| `escala_celuladia` e `escala_eventocelula` | O cartório julga. A **porta da célula** grava via `carimbar` e `salvar_e_emitir`. A precedência também passa pela porta, via `carimbar_precedencia`. A lavra e o sinal da pergunta podem chamar o mesmo `emitir_evento_celula`. `app/ponto/services/cartorio.py:1908`, `app/ponto/services/cartorio.py:1930`, `app/ponto/services/cartorio.py:2067`, `app/ponto/portas/celula.py:981`, `app/ponto/portas/celula.py:994`, `app/ponto/portas/celula.py:1218`, `app/ponto/portas/celula.py:1242`, `app/chamados/models.py:3622`. |
| `ponto_justificativa` e `chamados_followupchamado` | **`rejeitar_justificativas_dos_chamados`** grava `status` e `descricao` da justificativa no fecho de não protesto. A ocorrência correspondente vai por `nota.anexar_ocorrencia`. `app/ponto/services/cartorio.py:1038`, `app/ponto/services/cartorio.py:1591`, `app/ponto/services/justificativa.py:292`, `app/ponto/services/justificativa.py:351`, `app/ponto/services/cartorio.py:48`, `app/chamados/services/nota.py:75`. |
| `core_logauditoria` | A transição do chamado e a lavra da célula usam `core.observ.evento`, que faz o `INSERT`. `app/chamados/models.py:304`, `app/ponto/portas/celula.py:1137`, `app/core/observ.py:153`. |

### 4. Fechamento e exportação

As chamadas das linhas 461 e 473 passam por `leitura_global` dentro de `REPEATABLE READ, READ ONLY`. A saída normal encerra a transação de leitura por commit. Uma exceção que escapa do bloco provoca rollback. O recálculo recebe `somente_leitura=True` e `lavrar_dias_pagos=False`, devolve objetos em memória, e `montar_linhas_export` devolve linhas e IDs. O script consulta `FechamentoMensal` e `ExportacaoDominio`, e a cerca do ato veta DML nessas duas tabelas. O registro de exportação fica na porta de exportação chamada pela view. `ta_apply_v5.py:237`, `ta_apply_v5.py:461`, `ta_apply_v5.py:473`, `ta_apply_v5.py:481`, `ta_apply_v5.py:561`, `ta_apply_v5.py:194`, `ta_apply_v5.py:641`, `app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:1031`, `app/ponto/services/fechamento.py:1231`, `app/folha/export.py:795`, `app/folha/views.py:305`.

### 5. SQL, exceções e relógio

Há um `cursor.execute` explícito, em `sql()`, com estas nove chamadas no script. `SET CONSTRAINTS` antecipa a checagem das constraints diferidas na transação do ato. `ta_apply_v5.py:210`, `ta_apply_v5.py:673`.

| Comando | Fonte |
|---|---|
| `SELECT current_database(), current_schema()` | `ta_apply_v5.py:229` |
| `SHOW server_version_num` | `ta_apply_v5.py:231` |
| `SET SESSION transaction_timeout = '60s'` | `ta_apply_v5.py:238` |
| `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY` | `ta_apply_v5.py:240` |
| `SET CONSTRAINTS ALL IMMEDIATE` | `ta_apply_v5.py:673` |
| `SET SESSION transaction_timeout = '4900ms'` | `ta_apply_v5.py:818` |
| `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` | `ta_apply_v5.py:821` | [nao verificado]
| `SET LOCAL lock_timeout = '250ms'` | `ta_apply_v5.py:822` |
| `SET LOCAL statement_timeout = '4s'` | `ta_apply_v5.py:823` |

Os `except` do script são tipados. Há `except Exception` nas dependências, inclusive no S143, na precedência do cartório e no recálculo. O script lê `timezone.now()` uma vez e fixa esse valor para as chamadas seguintes, inclusive a do motor de folha. `monotonic()` lê o relógio real para medir tempo e os timeouts correm no servidor. Um congelamento transitivo de todos os relógios do processo fica [nao verificado]. `ta_apply_v5.py:395`, `ta_apply_v5.py:652`, `ta_apply_v5.py:851`, `ta_apply_v5.py:910`, `ta_apply_v5.py:934`, `app/chamados/signals.py:118`, `app/ponto/services/cartorio.py:2127`, `app/ponto/services/fechamento.py:717`, `app/ponto/services/fechamento.py:1401`, `app/requirements.txt:39`.

A sombra registra **21 commitados**, máximo observado de **2,113456 s**, **42 diffs TXT zerados**, nenhum adiado e nenhum commit indeterminado. As 441 linhas individuais de `EVENTOS_FOLHA` não constam do recorte colado, então o total de deltas de folha informado fica [nao verificado]. `sombra2_resumo.out:13`, `sombra2_resumo.out:16`, `sombra2_resumo.out:155`, `sombra2_resumo.out:177`. [nao verificado]

## 02/12 21:02 · sessao 1acfa91c0f09 · CUSTO-DE-COORDENACAO · verificador · origem=Code

**BLOQUEIA 1.** O c19 ainda conta falha alheia como morte no passo esperado. Se `_compara` não imprime divergência, `_mutante` aceita o passo pelo código de saída do caso. Isso inclui comparações que recebem zero linhas ou abortam antes de imprimir. Testei em memória o comparador extraído da cópia. A execução integral do selo e o `run7` ficam [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:1414–1448`, `:1477–1499`

### 1. Mortes indevidas além das cinco sondas

- **`alarme-le-respondida`, passo 1.** Se apenas a primeira chamada do mutante recebe `ALARME_SESSAO_MIN=invalido`, o import levanta `ValueError` antes de rodar `_tem_parei()`. Reproduzi o import com `rc=1` e stdout vazio. O caso converte a saída vazia no passo 1, exatamente o esperado pelo mutante. As chamadas usam `python3 -`, que passa direto pelo shim, então o comparador recebe zero linhas tanto no controle quanto no mutante. `bin/alarme_sessao_ociosa.py:30`, `bin/tests/test_b3_solta_sozinho.sh:442–463`, `:1358`, `:1414–1420`, `:1637`
- **`nova-incompleta`, passo 2, com falha de Git já vista em outra chamada.** Quando o primeiro `_merge` sem árvore roda fora de um repositório, a consulta a `MERGE_HEAD` produz `G git:rev-parse:128`, tolerado pela guarda. Se outro `rev-parse` devolve `128` ao verificar a árvore reprovada na varredura do passo 2, ele veta a solta, X segue parada e `_solta` cai no passo 2. O comparador iguala os dois eventos pelo subcomando e pelo rc, apesar de terem argumentos, posição e efeito diferentes. Confirmei em memória o veto e a aceitação do evento deslocado. O caso completo com a falha injetada fica [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:105–134`, `:1310–1329`, `:1419`, `:1444–1448`, `:1614`; `bin/disjuntor.py:1060–1063`, `:1079–1082`, `:1900–1902`, `:2034–2038`

### 2. Escrita, leitura e perda do rastro

- **Quem escreve e quem lê.** No processo da porta, `_raise` acumula `X`, `_run` acumula `G` e o audit hook registra destinos de operações de escrita. Cada evento guarda os destinos vistos até aquele ponto. `_fim`, registrado com `atexit`, escreve os eventos e `END` no temporário `rs`. O shim lê `rs`, stderr e as linhas novas de `disjuntor.log`, depois acrescenta uma linha a `portas.log`. `_mutante` salva a cópia do controle e `_compara` lê os dois arquivos. A trilha `disjuntor.log` é escrita por `trilha()` e também lida pelo painel via `disjuntor.ler()`. `bin/tests/test_b3_solta_sozinho.sh:1272–1318`, `:1333–1376`, `:1414–1419`, `:1469–1477`; `bin/disjuntor.py:209–217`, `:3239–3268`; `bin/gerar_estado.py:294–298`
- **Vazio ou truncado pode bater.** Uma linha presente com `SEM-RASTRO` ou sem o sufixo `END` é recusada. Se o segundo `mktemp` do shim falha no `_merge` do passo 2 de `c_achado_solta`, o shim sai com `97` antes de escrever a linha. `_solta` vira passo 2 e o comparador só percorre o prefixo restante. Confirmei em memória que tanto o arquivo vazio quanto a perda da última linha passam. Um corte no meio de um caractere UTF-8 também pode abortar `_compara` com stdout vazio. O shell só testa o conteúdo de `porta`, deixando passar esse erro. `bin/tests/test_b3_solta_sozinho.sh:122–134`, `:1360–1361`, `:1373–1376`, `:1414–1433`, `:1477–1499`
- **Relógio, `except` e caminhos.** O gravador e o comparador acrescentam zero leituras de relógio e zero handlers. Os dois `except` adicionados são texto de âncora e substituição da autoprova. Os arquivos do rastro ficam sob `$_tmp`. O shim usa ferramentas de `/usr/bin:/bin`, e a sonda `git124` delega os outros comandos ao Git encontrado no `PATH`. As leituras de relógio em `_ag` e na entrada do merge já existem no código exercitado. `bin/tests/test_b3_solta_sozinho.sh:29–34`, `:73–81`, `:1259–1449`, `:1753–1761`, `:1806–1808`; `bin/disjuntor.py:3657`

### 3. Declarações esperadas

- **`prova-sob-a-trava`.** A declaração fixa classe, mensagem, três funções e `#W`, mas não fixa o chamador de `_arvore_e_tree` nem exige que a exceção venha da prova da candidata. Uma chamada alheia a `_arvore_e_tree('HEAD', raiz)` dentro de `_com_estado`, depois de tomar a trava e antes de `fn(est)`, aciona o mesmo fork injetado com só o destino da trava. Y fica sem publicação e o merge de Y cai no passo 3. Confirmei que o comparador recusa esse registro sem a declaração e aceita com ela. A execução integral dessa injeção fica [nao verificado]. `bin/disjuntor.py:363–382`, `:1060`, `:1550–1555`; `bin/tests/test_b3_solta_sozinho.sh:365–382`, `:1396–1411`, `:1436–1445`, `:1561–1563`
- **`nova-nao-pede-gravar`.** As duas linhas são permissões independentes. Nenhuma é exigida, e ambas podem casar em qualquer chamada. O `*` em `.disjuntor_estado.*` vira `.*` na regex e atravessa a vírgula entre destinos. Confirmei em memória que só o evento de `orcamento.log`, em outra posição e com um destino extra antes de `disjuntor.log`, passa com a declaração. Há também um caminho sem esses eventos. Se apenas a saída da última `_commit` for descartada, a negativa pode ter sido emitida, mas `s` chega vazio e o caso cai no passo 7 com o mesmo rastro do controle. Essa injeção no caso completo fica [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:588–590`, `:627–629`, `:1404–1411`, `:1436–1445`, `:1598–1600`; `bin/disjuntor.py:3175–3183`, `:3200`

### 4. Os quatro itens da FILA

| Item | Efeito sobre o BLOQUEIA 1 |
|---|---|
| **Rc sem exceção** | **Mantém aberto.** No passo 4 de `c_merge_multi_sem_amarra`, um retorno normal `(1, ...)` no lugar do `3` faz o caso cair no mesmo passo, com `crash=` vazio. Confirmei que o comparador aceita a troca de rc com os eventos iguais. `bin/disjuntor.py:1937–1940`, `:3657–3659`; `bin/tests/test_b3_solta_sozinho.sh:1050–1052`, `:1372`, `:1420–1448`, `:1663` |
| **`#W` como conjunto** | **Mantém aberta a família do fork no mesmo sítio.** Repetir um destino produz o mesmo `#W`. Além disso, o audit hook registra a tentativa, sem confirmar o resultado. Confirmei que uma abertura de escrita que falha entra em `#W` e que repetir o destino deixa o conjunto igual. Duas publicações no controle original dessa sonda ficam [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:1272–1284`, `:1342`, `:1436–1443`; `bin/disjuntor.py:385–389` |
| **Classe ausente no rastro** | **Mantém aberto.** Se `crash` traz `OSError` igual ao controle, mas a linha só traz `END`, `meu` fica vazio e a regra passa. Confirmei em memória. Se `crash` não nomeia classe, a regra do `#W` nem roda. `bin/tests/test_b3_solta_sozinho.sh:1428–1448` |
| **Benignas sem posição** | **Mantém aberto.** É o `rev-parse:128` do passo 2 acima. Um erro tolerado em uma chamada autoriza um erro decisivo em outra. A união também descarta a contagem de ocorrências. `bin/tests/test_b3_solta_sozinho.sh:1419`, `:1444–1448`; `bin/disjuntor.py:1060–1063`, `:2034–2038` |

## 02/12 20:59 · sessao 176c9302160c · CLAUDE-MD-ENXUTO-2 · verificador · origem=Code

**APROVA o delta c3b.** [CLAUDE.md:100](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:100) · [claude_md_linhas.ref:534](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/claude_md_linhas.ref:534)

1. **O ponteiro está certo e o `.ref` bate.** A linha 100 leva a `raias-e-pouso`, onde está a cláusula “Pre-push hook INSTALADO e ATIVO”. Recalculei em memória os 730 hashes do núcleo e das skills. O resultado bate byte a byte com o `.ref`, e a troca de um único hash confere com o anexo. Instalação efetiva em produção [nao verificado]. [CLAUDE.md:100](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:100) · [raias-e-pouso/SKILL.md:22](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/skills/raias-e-pouso/SKILL.md:22) · [test_claude_md_regras_preservadas.sh:93](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/test_claude_md_regras_preservadas.sh:93) · [test_claude_md_regras_preservadas.sh:122](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/test_claude_md_regras_preservadas.sh:122) · [claude_md_linhas.ref:730](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/tests/claude_md_linhas.ref:730)
2. **A omissão é só no resumo do índice.** O núcleo define o `description` do frontmatter como gatilho, e esse campo inclui `git pull/reset/checkout/restore`. [CLAUDE.md:75–80](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:75) · [raias-e-pouso/SKILL.md:3](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/skills/raias-e-pouso/SKILL.md:3)
3. **A triagem do Stop procede.** O núcleo já traz a regra de conduta “fila pendente só AVISA”. A cadência descrita na skill é aplicada pelo hook registrado no evento `Stop`. O código compara o estado dos avisos e registra o B1 diretamente na trilha quando há recado B1. Essa cadência é própria do evento, conforme o critério do núcleo para regras pontuais. [CLAUDE.md:171](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:171) · [CLAUDE.md:241–242](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/CLAUDE.md:241) · [paradas-e-avais/SKILL.md:12–14](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/skills/paradas-e-avais/SKILL.md:12) · [settings.json:3–9](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/.claude/settings.json:3) · [hook_stop_fila1.py:1069–1085](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/hook_stop_fila1.py:1069) · [hook_stop_fila1.py:1785–1793](/home/ronald/codex_ws/7c446870fcf8fbb7bff7781168b144c9f6332cd8/bin/hook_stop_fila1.py:1785)

## 02/12 20:44 · sessao cea62270904a · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
"""
TURNO-ABERTO-CLASSE — apply_v5 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
        except (TypeError, ValueError):
            raise Fora(f"entrada_invalida:{pk}") from None
        exigir(not timezone.is_naive(instante), f"entrada_sem_fuso:{pk}")
        entradas = list(batidas.filter(tipo="E", timestamp=instante)[:2])
    else:
        ids = {t.entrada.pk for t in turnos if t.entrada}
        entradas = list(batidas.filter(tipo="E", pk__in=ids)[:2])
    exigir(len(entradas) == 1, f"entrada_ausente_ou_ambigua:{pk}")
    entrada = entradas[0]
    saida = batidas.filter(
        pk=saida_pk, tipo="S", timestamp__gt=entrada.timestamp,
        timestamp__lte=min(agora, entrada.timestamp + VINTE_HORAS),
    ).first()
    exigir(saida is not None and any(
        not t.aberto and t.entrada and t.saida
        and (t.entrada.pk, t.saida.pk) == (entrada.pk, saida_pk) for t in turnos
    ), f"saida_sem_par_ou_fora_da_janela:{pk}")

    cel = CelulaDia.objects.filter(colaborador_id=cid, data=dia).first()
    exigir(cel is not None and cel.pk == cel_pk and cel.trabalha is True,
           f"celula_ou_grade_divergiu:{pk}")
    exigir(competencia_do_fato(ch.colaborador, dia) == COMP11, f"competencia_divergiu:{pk}")
    if pk == 40131:
        exigir(cid == 983 and dia == BORDA
               and competencia_do_fato(ch.colaborador, dia + UM_DIA) == COMP12,
               "borda_40131_divergiu")

    vinculo = vinculo_do_dia_carregado(cid, dia)
    exigir(vinculo is not None, f"sem_vinculo:{pk}")
    mapa = {(cid, dia): cel}
    cadeia = cadeia_do_dia(
        dia, vinculo.marcos_do_dia(dia, celulas=mapa), vinculo.pausas_do_dia(dia, celulas=mapa),
    )
    exigir(cadeia and cadeia[-1][0] == "S", f"sem_hi_hf:{pk}")
    return (cel, entrada, saida, hhmm(cadeia[-1][1])), []


def assinatura(item):
    cel, entrada, saida, hf = item
    return cel.pk, cel.data, entrada.pk, entrada.timestamp, saida.pk, saida.timestamp, hf


def preparar(agora):
    chs = CH.objects.filter(CLASSE, pk__in=LOTE).select_related("colaborador__empresa").in_bulk()
    plano, recusados = {}, {}
    for pk, (emp, cid, _, _) in sorted(LOTE.items()):
        item, leis = provar_chamado(chs.get(pk), pk, agora)
        if leis:
            recusados[pk] = dict(ch=pk, emp=emp, colab=cid, motivos=leis)
        else:
            plano[pk] = assinatura(item)
    exigir(set(plano) == FECHAM and set(recusados) == FORA_ESPERADO, "recorte_previo")
    return plano, recusados


def ler_folha():
    colabs = Colaborador.objects.select_related("empresa").in_bulk(COLABS)
    grupos = defaultdict(set)
    for emp, cid, _, _ in LOTE.values():
        exigir(cid in colabs and colabs[cid].empresa_id == emp, f"escopo_folha:{cid}")
        grupos[emp].add(cid)

    resultado = {}
    for emp, (mes, ano), cids in (
        (2, COMP11, grupos[2]), (3, COMP11, grupos[3]), (2, COMP12, {983}),
    ):
        fechamentos = recalcular_fechamento_mes(
            mes, ano, empresa_id=emp, colaborador_ids=sorted(cids),
            somente_leitura=True, lavrar_dias_pagos=False,
            retornar_objeto=True, propagar_falha=True,
        )
        eventos = {
            cid: dict(eventos_do_fechamento_da_competencia(fech))
            for cid, fech in fechamentos.items()
        }
        linhas, entra = None, set()
        if (mes, ano) == COMP11:
            empresa = colabs[min(cids)].empresa
            linhas, entra = montar_linhas_export(
                empresa, mes, ano, fechamentos=[fechamentos[cid] for cid in sorted(fechamentos)],
            )
            linhas = tuple(linhas)
        resultado[emp, mes, ano] = (cids, eventos, linhas, set(entra))
    return resultado


def leitura_global(banco, agora, *, pre):
    with transacao_d

[truncado em 20000 de 41207 caracteres]

## 02/12 20:40 · sessao 4de23f3a28d4 · CLAUDE-MD-ENXUTO-2 · verificador · origem=Code

**1. Os dois bloqueios do laudo foram sanados.** Ficaram duas pendências na revisão da árvore inteira: a política de avisos do `Stop` ainda está só em skill, e a tabela omite o destino da linha de pre-push da seção 3. [`CLAUDE.md:214`] [`CLAUDE.md:236`] [`.claude/skills/paradas-e-avais/SKILL.md:12`] [`CLAUDE.md:100`] [`.claude/skills/raias-e-pouso/SKILL.md:22`]

- **RELATO 1 e CODEX 2.** O RELATO 1 (`CLAUDE.md:216–218`) e as 15 linhas de DESPACHO (`CLAUDE.md:220–234`) são idênticos byte a byte às linhas `516–518` e `424–438` da cópia histórica de `0eb9db8d1`. Cada trecho ocorre uma vez no núcleo e nenhuma de suas linhas foi duplicada nas 16 skills. A continuação `VAGA-NUNCA-OCIOSA`, que também integrava o item 2 histórico, permanece em `fila-e-dossie`, como indica a tabela. Usei a cópia por hash para a comparação porque `git show` não estava disponível nela. [Histórico RELATO](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:516) [Histórico CODEX](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:424) [`CLAUDE.md:110`] [`.claude/skills/relato-e-pendentes/SKILL.md:14`] [`.claude/skills/codex-e-agentes/SKILL.md:57`] [`.claude/skills/fila-e-dossie/SKILL.md:15`] [`bin/codex_pergunta.sh:775`]
- **GIT.** A linha voltou literal ao núcleo e ocorre uma vez. O `description` de `raias-e-pouso` cita `pull`, `reset`, `checkout` e `restore`, além de `stash`, `rebase` e `cherry-pick`. O próprio `CLAUDE.md` define o `description` como gatilho. A descrição resumida no índice ainda omite os verbos novos. [Histórico GIT](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:202) [`CLAUDE.md:236`] [`CLAUDE.md:75–80`] [`.claude/skills/raias-e-pouso/SKILL.md:3`]

**3. Regra de todo turno ainda só em skill.** Pelo critério de `CLAUDE.md:241–242`, encontrei uma cláusula transversal: os avisos do `Stop` saem uma vez por mudança de estado, com B1 tratado a cada `Stop`. A configuração registra o hook com `matcher` vazio. O núcleo já diz que fila pendente só avisa. A deduplicação e o tratamento de B1 continuam em `paradas-e-avais`. [`.claude/skills/paradas-e-avais/SKILL.md:12–14`] [`.claude/settings.json:3–9`] [`bin/hook_stop_fila1.py:975–979`] [`CLAUDE.md:170–171`]

| Regra | Vale todo turno? |
|---|---|
| PARADA, PAREI e `!` | **Sim, como guardas transversais.** O núcleo define como parar, o que exige `!` e quando uma pergunta de lei deixa a fila seguir. Os itens 4–8 tratam de desenho/B3, decisão técnica, pré-aprovação, avanço da fila e medição por marco, cada qual com seu gatilho. [`CLAUDE.md:170–187`] [`.claude/skills/paradas-e-avais/SKILL.md:19–44`] [`.claude/skills/fila-e-dossie/SKILL.md:11–13`] [`.claude/skills/raias-e-pouso/SKILL.md:25–26`] |
| ESPERA ÚNICA e polling | **Sim, como guardas transversais.** A forma da espera e a vedação ao polling já estão no núcleo. A espera por sinal de cron é um rito específico. [`CLAUDE.md:198–212`] [`.claude/skills/crons-e-tabuleiro/SKILL.md:18–19`] |
| DINHEIRO | **Não, o rito depende de uma operação de dinheiro.** As regras de apply, competência, TXT e troca de motor ficam nas skills. O núcleo mantém a guarda de `!` sobre o gravado em exportada e o escopo literal do aval. [`CLAUDE.md:160–175`] [`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–39`] [`.claude/skills/validacao-do-calculo/SKILL.md:14–16`] |
| Mão única | **Não, a classificação incide sobre o diff e o pouso.** A classificação e a revisão proporcional já estão no núcleo. O dossiê e o B3 detalham etapas específicas. [`CLAUDE.md:155–163`] [`.claude/skills/fila-e-dossie/SKILL.md:23–25`] [`.claude/skills/paradas-e-avais/SKILL.md:20–24`] |
| Deploy e suite antes de pouso | **Não, são guardas de publicação e pouso.** A exclusividade de `bin/deploy.sh` e a exigência de suite verde já estão no núcleo. As skills detalham a execução e a certificação. [`CLAUDE.md:160–163`] [`.claude/skills/raias-e-pouso/SKILL.md:41–60`] [`.claude/skills/suite-e-pistas/SKILL.md:45`] |
| Commit só com OK | **Não, incide quando há commit.** A guarda está na linha GIT do núcleo. [`CLAUDE.md:236`] | [nao verificado]

**4. `.ref` e mutantes.**

- **Escritor:** `test_claude_md_regras_preservadas.sh --escrever-linhas` grava a referência. **Leitor:** `_julgar_linhas`, no mesmo script, lê a referência na checagem normal e nos casos MORDE 7 e 8. `bin/regua.sh` chama o selo pelo glob de testes de host. Recalculei em memória as **730** entradas e obtive igualdade exata com o `.ref`. [`bin/tests/test_claude_md_regras_preservadas.sh:122–147`] [`bin/tests/test_claude_md_regras_preservadas.sh:196–220`] [`bin/regua.sh:138–143`] [`bin/tests/claude_md_linhas.ref:730`]
- **Os três mutantes mordem na checagem isolada.** Cada âncora ocorre uma vez em `CLAUDE.md`. Apliquei as substituições em memória e confirmei que a asserção correspondente passa no original e falha no mutado. Execução integral de `test_agente_no_modelo.sh` **[nao verificado]**. O script cria e altera cópias temporárias. [`bin/tests/test_agente_no_modelo.sh:364–377`]

| Mutante | Âncora única | Asserção que falha |
|---|---|---|
| `claude-opus-volta-a-construir` | `CLAUDE.md:223` | A cláusula passa a dizer que Opus constrói cura de negócio. [`bin/tests/test_agente_no_modelo.sh:339–340`] [`bin/tests/test_agente_no_modelo.sh:382`] |
| `claude-lista-opus` | `CLAUDE.md:227` | A lista com `migrations` deixa de casar com a lista esperada. [`bin/tests/test_agente_no_modelo.sh:327–329`] [`bin/tests/test_agente_no_modelo.sh:407`] |
| `claude-ancora-por-linha` | `CLAUDE.md:227` | A referência ao wrapper passa a usar número de linha. [`bin/tests/test_agente_no_modelo.sh:335`] [`bin/tests/test_agente_no_modelo.sh:408`] |

**5. A tabela acerta os três blocos movidos.** GIT aponta para o núcleo com PATCH em `raias-e-pouso`, CODEX 2 aponta para o núcleo com a ressalva de `VAGA-NUNCA-OCIOSA`, e RELATO 1 aponta para o núcleo com os itens 2–5 e 6 nas skills indicadas. Encontrei uma omissão fora desses três: a entrada da seção 3 encaminha para `suite-e-pistas` e destaca a exceção de um run por banco, mas a linha de pre-push daquela seção mora em `raias-e-pouso`. O ponteiro histórico de `holerite` está coberto na própria tabela. [`CLAUDE.md:100–114`] [Pre-push no histórico](/home/ronald/codex_ws/0eb9db8d1a9b9a69f0eeb790d2b192660263f880/CLAUDE.md:131) [`.claude/skills/raias-e-pouso/SKILL.md:21–23`] [`app/docs/LAPIDES.md:804–806`]

## 02/12 20:31 · sessao 4fe976276b77 · TURNO-ABERTO-CLASSE · leitura · origem=Code

**A apply_v4 fica bloqueada no pré-commit.** Com as portas da cópia, o delta autoritativo de `EVENTOS_FOLHA` precisa ler o pós-ato na mesma transação que ainda detém as travas. O motor busca `CelulaDia`, `Batida` e `Justificativa` no banco. O `apply_=False` do cartório devolve contadores e omite parte dos efeitos que produzem esse pós-ato. O comparador de frota existente também calcula, executa a mutação, recalcula na mesma transação e desfaz. Tratei o recálculo mensal de um único colaborador como sujeito à exigência de ficar fora da trava. `app/ponto/services/fechamento.py:528-532,706-708,725-738,765-770` · `app/ponto/services/cartorio.py:1016-1039,2106-2134` · `app/ponto/services/diff_frota.py:71-89`

O pré-check de leitura consegue provar o recorte 21/4, a situação da exportação e os seis hashes 09/10. Para o TXT, o raspado só tem o resultado da comparação **depois do lote dentro da transação**, sem o conteúdo ou uma referência independente para o pré-check. O montador ainda consulta a classificação e as datas de falta mesmo quando recebe os fechamentos calculados. Também falta prova do delta intermediário nos colaboradores com dois chamados. `ensaio5_sombra.out:3-38,40-138` · `app/folha/export.py:795-850`

### Onde entraram os 27,163 s

Numerei o anexo colado a partir de `99 objects imported` como linha 1. Os anexos físicos e a linha física de `ensaio5.py` na cópia estão [nao verificado].

| Fase | O que entra na medição da v3 | Tempo da fase |
|---|---|---|
| Foto | A gravação inicial da foto e a leitura do arquivo vêm antes do cronômetro. A nova captura e a revalidação entram na janela. `ensaio5.py`, `main` e `apply11` [nao verificado] · `ensaio5_sombra.out:3,39` | [nao verificado] |
| Motor antes do ato | `folha_antes` é calculada antes de `inicio`, no mesmo bloco de leitura do plano e dos hashes iniciais. `ensaio5.py`, `apply11` [nao verificado] · `app/ponto/services/fechamento.py:528-532` · `ensaio5_sombra.out:33-38` | [nao verificado] |
| Ato por chamado | Os 21 julgamentos, drenagens de callbacks e guardas por chamado entram na janela. `ensaio5_sombra.out:40-109` · `app/chamados/services/foto_e4b.py:30-84` | [nao verificado] |
| Leitura posterior | Entram a foto pós-ato, o recálculo das três fatias de folha, a conferência de eventos e hashes e as guardas finais. As linhas `EVENTOS_FOLHA` aparecem depois que `folha(escopo)` já retornou. `ensaio5.py`, `apply11` e `conferir_folha` [nao verificado] · `ensaio5_sombra.out:110-140` | [nao verificado] |
| TXT | A montagem inicial vem junto de `folha_antes`. A montagem posterior e o diff entram na janela medida. `ensaio5.py`, `folha` e `conferir_folha` [nao verificado] · `app/folha/export.py:795-850` · `ensaio5_sombra.out:128,131` |

O anexo mede **27,163 s até a guarda** e **39,243 s sob trava**, com **0,008 s de aquisição**. Os dois intervalos têm pontos de partida diferentes. A compensação, suas conferências e a saída da transação vêm depois da guarda. A duração isolada da compensação está [nao verificado]. `ensaio5_sombra.out:140-141,381-383`

### Reversão e recibo DP

`atualizado_em` do chamado e `insumos_em`/`julgada_em` da célula ficaram diferentes nos **21**. Além deles, os campos por chamado estão abaixo. O anexo mostra **sete** resíduos explícitos de `status_local`. O oitavo do resumo está [nao verificado]. Nas quatro células com `veredito` residual, três também têm `status_dia` residual e duas têm `ata` residual. `ensaio5_sombra.out:221-241,323-343`

| ch | emp | colab | dia | cel | E | S | Resíduos além dos comuns | Fonte |
|---:|---:|---:|---|---:|---:|---:|---|---|
| 37274 | 3 | 165 | 2026-11-05 | 128345 | 147155 | 147476 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `ata,impressao,protestos,status_dia,status_rotulo,veredito,veredito_em` | `ensaio5_sombra.out:43,221,325` |
| 37387 | 2 | 941 | 2026-11-06 | 130040 | 147543 | 154093 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `impressao,status_dia,status_rotulo,veredito,veredito_em` | `ensaio5_sombra.out:48,222,334` |
| 37586 | 2 | 833 | 2026-11-07 | 129545 | 148417 | 148489 | Campos comuns | `ensaio5_sombra.out:51,223,328` |
| 37589 | 2 | 869 | 2026-11-07 | 129483 | 148449 | 148500 | Campos comuns | `ensaio5_sombra.out:54,224,326` |
| 38278 | 2 | 670 | 2026-11-10 | 138363 | 150796 | 150949 | Campos comuns | `ensaio5_sombra.out:57,225,340` |
| 38289 | 2 | 877 | 2026-11-10 | 129951 | 150841 | 151471 | Campos comuns | `ensaio5_sombra.out:60,226,332` |
| 38343 | 2 | 296 | 2026-11-10 | 137154 | 151329 | 151774 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `impressao,protestos,veredito,veredito_em` | `ensaio5_sombra.out:66,227,339` |
| 38536 | 2 | 340 | 2026-11-11 | 132928 | 152420 | 152740 | CH `status_local`. Cel `impressao` | `ensaio5_sombra.out:69,228,336` |
| 38675 | 2 | 1003 | 2026-11-12 | 142995 | 152784 | 152912 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:71-72,229,342` |
| 38693 | 2 | 428 | 2026-11-12 | 134428 | 152648 | 152940 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:74-75,230,337` |
| 38947 | 2 | 1038 | 2026-11-13 | 144142 | 154430 | 154805 | Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:77-78,231,343` |
| 39041 | 2 | 833 | 2026-11-14 | 129552 | 154764 | 154852 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:80-81,232,329` |
| 39044 | 2 | 869 | 2026-11-14 | 129490 | 154820 | 154917 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:83-84,233,327` |
| 39045 | 2 | 985 | 2026-11-14 | 127393 | 154741 | 154859 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:86-87,234,323` |
| 39078 | 2 | 947 | 2026-11-14 | 129831 | 154821 | 163479 | CH `status_local,resolvido_em,urgencia,urgencia_original,via_encerramento`. Cel `ata,impressao,protestos,status_dia,status_rotulo,veredito,veredito_em`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:90-91,235,330` |
| 39085 | 2 | 877 | 2026-11-14 | 129955 | 155009 | 155369 | CH `status_local`. Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:93-94,236,333` |
| 39679 | 2 | 934 | 2026-11-17 | 130423 | 158019 | 158366 | CH `status_local`. Cel `impressao`. `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:96-97,237,335` |
| 39755 | 2 | 55 | 2026-11-18 | 136821 | 158245 | 158438 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:99-100,238,338` |
| 39759 | 2 | 670 | 2026-11-18 | 138371 | 158295 | 158929 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:102-103,239,341` |
| 39760 | 2 | 947 | 2026-11-18 | 129835 | 158302 | 159568 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:105-106,240,331` |
| 40131 | 2 | 983 | 2026-11-20 | 127895 | 160345 | 160838 | `Justificativa` e `FollowupChamado` | `ensaio5_sombra.out:108-109,241,324` |

- Nas 13 justificativas restaram `descricao` e `status`. Nas 20 perguntas restou `julgado_em`. As perguntas 54547, 56532 e 56545 também retiveram `materializada_em`, `materializada_por_id` e `via_resolucao`. As duas últimas também retiveram `veredito_lavrado`. A associação histórica dos PKs de Justificativa, Pergunta, Followup e Log a cada chamado está [nao verificado]. A porta de rejeição identifica a justificativa pela origem ou pelo ponteiro do chamado. `ensaio5_sombra.out:242-274,368-380` · `app/ponto/services/justificativa.py:279-289,348-355`
- A trilha residual soma **48 `LogAuditoria`** (27 do ato, 21 da compensação), **13 `FollowupChamado`** do ato e **24 `EventoCelula`** (7 do ato, 17 da compensação). Os IDs dos eventos são atribuíveis pelas linhas `EVENTO_CELULA` de cada fase. `ensaio5_sombra.out:40-109,141-220,242-254,275-322,344-367`
- Uma reversão pós-commit exigiria os valores anteriores por tabela e PK, a conferência do estado corrente contra a foto pós-ato para detectar escritas posteriores, uma porta autorizada para repor os campos e uma decisão explícita sobre como tratar as trilhas e os eventos já consumidos. A compensação medida retira a chave do contexto, pede a reabertura pelas guardas atuais e julga de novo. Uma porta de reposição exata para esse conjunto está [nao verificado]. `app/chamados/services/contexto.py:108-128` · `app/chamados/models.py:1456-1471,1503-1518` · `app/ponto/services/cartorio.py:2078-2134` · `app/chamados/reconciliador.py:1464-1477`

A tabela é o recibo do **ensaio**. A lista de chamados com commit confirmado para o DP é **vazia**. Os 21 registros são `FECHOU_EM_TRANSACAO`, e a última linha é `APPLY_V3_CANCELADO`. `ensaio5_sombra.out:40-109,383` [nao verificado]

### Script completo para o ensaio em sombra

O lançador abaixo reutiliza as definições do `ensaio5.py` fornecido. Aceita exclusivamente o envelope de sombra, mantém a foto em memória e declara o bloqueio do apply. Em `ENSAIO_COMPLETO=True`, mede a janela por chamado e a retenção até o rollback externo. Em `False`, cada chamado tem seu próprio `atomic(durable=True)`, com `transaction_timeout` de 5 s e rollback, para medir a unidade isolada. Liberar um savepoint bem-sucedido conserva as travas no ensaio cumulativo. A ordem continua Empresa → Colaborador → fio. A FK da batida aponta para o Colaborador travado. Execução, duração e resultados deste script [nao verificado]. `app/folha/export.py:582-611` · `app/chamados/services/trava_do_colaborador.py:16-25` · `app/chamados/models.py:2932-2955,2975-3005` · `app/ponto/models.py:25` · `app/ponto/registro_batida.py:170-181` · `bin/sombra_db.sh:45`

```python
import ast
import io
from contextlib import contextmanager, redirect_stdout
from pathlib import Path
from time import monotonic
from types import SimpleNamespace

ENSAIO_COMPLETO = True
ANEXO = Path("ensaio5.py")
LIMITE_S = 5.0

HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


def carregar_anexo():
    arvore = ast.parse(ANEXO.read_text(encoding="utf-8"), filename=str(ANEXO))
    inicios = [
        i for i, no in enumerate(arvore.body)
        if isinstance(no, ast.Import) and [n.name for n in no.names] == ["json"]
    ]
    fins = [
        i for i, no in enumerate(arvore.body)
        if isinstance(no, ast.FunctionDef) and no.name == "apply11"
    ]
    if len(inicios) != 1 or len(fins) != 1 or inicios[0] >= fins[0]:
        raise ValueError("estrutura_do_ensaio5")

    funcoes = {
        "exigir", "emitir", "serializar", "tabela", "valores", "sql",
        "envelope", "consultas_do_fio", "foto_reversao", "conferir_foto",
        "hhmm", "hora_nomeada", "preparar", "escopo_folha", "hashes_mensais",
        "conferir_protegidos", "perguntas", "identidade", "fora_do_grupo",
        "nome_callback", "drenar", "cercar", "aplicar", "conferir_eventos",
        "snapshot", "verificar_exportacao",
    }
    classes = {"Fora", "FilaMedida"}
    nos = []
    for no in arvore.body[inicios[0]:fins[0]]:
        if isinstance(no, (ast.Import, ast.ImportFrom, ast.Assign)):
            nos.append(no)
        elif isinstance(no, ast.FunctionDef) and no.name in funcoes:
            nos.append(no)
        elif isinstance(no, ast.ClassDef) and no.name in classes:
            nos.append(no)

    destino = {"__name__": "ensaio5_definicoes"}
    modulo = ast.Module(body=nos, type_ignores=[])
    exec(compile(modulo, str(ANEXO), "exec"), destino)
    if not (funcoes | classes) <= destino.keys():
        raise ValueError("definicoes_ausentes")
    destino.update(ENSAIO=True, SO_FOTO=False, ENSAIO_COMPLETO=ENSAIO_COMPLETO)
    return SimpleNamespace(**destino)


@contextmanager
def tempo(v, fase, **campos):
    inicio = monotonic()
    try:
        yield
    finally:
        v.emitir("TEMPO_FASE", fase=fase, segundos=round(monotonic() - inicio, 3),
                 **campos)


def ler_folha(v, fase):
    escopo = v.escopo_folha()
    resultado = {}
    for (mes, ano), emp, grupo in (
        (v.COMP11, 2, escopo[2]),
        (v.COMP11, 3, escopo[3]),
        (v.COMP12, 2, {983: escopo[2][983]}),
    ):
        cids = sorted(grupo)
        with tempo(v, f"MOTOR_{fase}", emp=emp, mes=mes, colabs=cids):
            fechamentos = v.recalcular_fechamento_mes(
                mes, ano, empresa_id=emp, colaborador_ids=cids,
                somente_leitura=True, lavrar_dias_pagos=False,
                retornar_objeto=True, propagar_falha=True,
            )
            v.exigir(set(fechamentos) == set(cids), f"universo_folha:{emp}:{mes}")
            eventos = {
                cid: dict(v.eventos_do_fechamento_da_competencia(fech))
                for cid, fech in fechamentos.items()
            }

        txt, entra = None, None
        if (mes, ano) == v.COMP11:
            with tempo(v, f"TXT_{fase}", emp=emp, mes=mes):
                empresa = next(iter(grupo.values())).empresa
                linhas, entra = v.montar_linhas_export(
                    empresa, mes, ano, fechamentos=list(fechamentos.values()),
                )
                txt, entra = tuple(linhas), frozenset(entra)
        resultado[emp, mes, ano] = (eventos, txt, entra)
    return resultado


def conferir_folha_do_rollback(v, antes, depois):
    erros = []
    v.exigir(antes.keys() == depois.keys(), "escopo_folha_divergiu")
    for (emp, mes, ano), (ev_a, txt_a, entra_a) in sorted(antes.items()):
        ev_b, txt_b, entra_b = depois[emp, mes, ano]
        v.exigir(ev_a.keys() == ev_b.keys(), f"colabs_folha_divergiram:{emp}:{mes}")
        for cid in sorted(ev_a):
            a, b = ev_a[cid], ev_b[cid]
            delta = {
                k: {"antes": a.get(k, 0), "depois": b.get(k, 0)}
                for k in sorted(a.keys() | b.keys()) if a.get(k, 0) != b.get(k, 0)
            }
            v.emitir("EVENTOS_FOLHA", fase="APOS_ROLLBACK", emp=emp, colab=cid,
                     mes=mes, ano=ano, delta=delta)
            if delta:
                erros.append(f"evento:{emp}:{mes}:{cid}")
        if txt_a is not None:
            with tempo(v, "DIFF_TXT_APOS_ROLLBACK", emp=emp, mes=mes):
                conteudo_a = v.conteudo_do_txt(txt_a)
                diff = v.diff_de_linhas(conteudo_a, txt_b)
                zero = (
                    diff["mesmo_multiset"] and entra_a == entra_b
                    and conteudo_a == v.conteudo_do_txt(txt_b)
                    and not any(diff[k] for k in (
                        "por_chave", "datas_por_chave", "porta_moveu",
                        "desconhecidas", "datas_sem_dono",
                    ))
                )
                v.emitir("DIFF_TXT", fase="APOS_ROLLBACK", emp=emp, mes=mes, ano=ano,
                         valor=int(not zero), rubricas=len(diff["por_chave"]),
                         datas=len(diff["datas_por_chave"]),
                         portas=len(diff["porta_moveu"]),
                         elegibilidade=len(entra_a ^ entra_b))
                if not zero:
                    erros.append(f"txt:{emp}:{mes}")
    v.exigir(not erros, ",".join(erros))


def leitura_global(v, agora, fase):
    with v.transaction.atomic(durable=True):
        v.sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        v.verificar_exportacao()
        with tempo(v, f"PLANO_{fase}"):
            plano, fora = v.preparar(agora)
        v.exigir(set(plano) == v.FECHAM and set(fora) == v.FORA_ESPERADO,
                 "recorte_global")
        with tempo(v, f"FOTO_{fase}"):
            foto = v.foto_reversao()
        with tempo(v, f"HASH_09_10_{fase}"):
            hashes = v.hashes_mensais(fase)
        v.exigir(hashes == HASH_RECIBO, "hash_09_10_divergiu_do_recibo")
        folha = ler_folha(v, fase)
    return plano, foto, folha


def foto_unitaria(v, cid):
    qs = v.consultas_do_fio([cid])
    for modelo in (v.Batida, v.CelulaDia, v.EventoCelula):
        qs[modelo] = modelo.objects.filter(colaborador_id=cid)

    sujeitos = v.Q(pk__in=[])
    for modelo, consulta in qs.items():
        sujeitos |= v.Q(modelo=modelo.__name__, objeto_id__in=consulta.values("pk"))
    qs[v.LogAuditoria] = v.LogAuditoria.objects.filter(sujeitos)
    return {
        v.tabela(modelo): {linha["pk"]: linha for linha in v.valores(consulta)}
        for modelo, consulta in qs.items()
    }


def conferir_unidade(v, pk, antes, depois, eventos):
    v.exigir(antes[v.tabela(v.Batida)] == depois[v.tabela(v.Batida)],
             f"batida_divergiu:{pk}")
    for modelo, alvo in ((v.CH, pk), (v.CelulaDia, v.LOTE[pk][2])):
        nome = v.tabela(modelo)
        a = {k: r for k, r in antes[nome].items() if k != alvo}
        b = {k: r for k, r in depois[nome].items() if k != alvo}
        v.exigir(a == b, f"outra_linha_mudou:{nome}:{pk}")

    nome = v.tabela(v.EventoCelula)
    a, b = antes[nome], depois[nome]
    v.exigir(b.keys() - a.keys() == eventos and all(b.get(k) == r for k, r in a.items()),
             f"inventario_evento_celula:{pk}")


def conferir_fila(v, pks):
    callbacks = [entrada[1] for entrada in v.DB.run_on_commit]
    tipos = (v._TravaDoColaborador, v._TravaDaEntrega)
    v.exigir(all(type(cb) in tipos for cb in callbacks), "callback_residual")
    v.exigir(
        v.Counter(cb.cid for cb in callbacks if type(cb) is tipos[0])
        == v.Counter({v.LOTE[pk][1] for pk in pks}), "sentinelas_colaborador",
    )
    v.exigir(
        v.Counter(cb.empresa_id for cb in callbacks if type(cb) is tipos[1])
        == v.Counter({v.LOTE[pk][0] for pk in pks}), "sentinelas_entrega",
    )


def compensar_um(v, pk, item, agora, antes, ato, eventos):
    cel = item[0]
    ch = v.CH.objects.select_related("colaborador__empresa").get(pk=pk)
    nome = v.tabela(v.CH)
    antigo = antes[nome][pk]["contexto_json"] or {}
    aplicado = ato[nome][pk]["contexto_json"] or {} [nao verificado]
    pg_ids = v.identidade(v.perguntas(pk))
    externo = v.fora_do_grupo(ch, cel.data, pg_ids)
    chave = "marcos_faltantes"

    with v.cercar("COMPENSACAO", pk, cel, eventos):
        retirou = False
        if chave in aplicado and (chave not in antigo or antigo[chave] != aplicado[chave]): [nao verificado]
            retirou = v.retirar_contexto(ch, chave)
        reabriu = ch.reabrir()
        resultado = v.julgar_celula(
            ch.colaborador, cel.data, agora=agora, apply_=True, forcar=True,
        )
        v.emitir("COMPENSACAO", ch=pk, retirou=retirou, reabriu=reabriu,
                 julgou=bool(resultado and resultado["julgadas"]))

    v.exigir(v.fora_do_grupo(ch, cel.data, pg_ids) == externo,
             f"compensacao_fora_do_grupo:{pk}")


def relatar_residuos(v, pk, antes, ato, pre_comp, pos_comp):
    faltante = object()
    campos = []
    for nome in sorted(antes):
        a, b, c, d = (foto[nome] for foto in (antes, ato, pre_comp, pos_comp))
        for chave in sorted(a.keys() | b.keys() | c.keys() | d.keys()):
            x, y, z, w = (lado.get(chave, {}) for lado in (a, b, c, d))
            consultar = x.keys() | y.keys() | z.keys() | w.keys()
            restantes = sorted(
                k for k in consultar
                if x.get(k, faltante) != w.get(k, faltante)
                and (
                    x.get(k, faltante) != y.get(k, faltante)
                    or z.get(k, faltante) != w.get(k, faltante)
                )
            )
            if restantes:
                campos.append({
                    "tabela": nome, "pk": chave, "nao_voltou": restantes,
                    "linha_antes": chave in a, "linha_ato": chave in b,
                    "linha_compensada": chave in d,
                })
    v.emitir("REVERSAO_PENDENTE", fase="ENSAIO", ch=pk, campos=campos,
             necessario="va

[truncado em 20000 de 28023 caracteres]

_9672 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
