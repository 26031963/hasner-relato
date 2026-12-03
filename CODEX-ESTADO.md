# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 13:14** · publicado em **03/12/2026 13:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 13:14 · sessao 6072f7205fbc · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — Achados 2 e 5 corrigidos. Achados 1 e 4 bloqueados pela autorização de leitura da tranca na porta do Resolver. [Relato da volta](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/r.md:1)

| Achado | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 | [Selo O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360) | C5 compara as contagens antes e depois do pedido avulso trancado. Ao retirar a guarda, aparecem três escritas, um log e uma nota. [Asserção C5](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:380) | `m1` remove a recusa existente em c2. | 1 |
| 2 | [Dia do turno](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/veredito_celula.py:370) e [evento de fechamento](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/registro_batida.py:165) | C5b confirma que a saída às 05h do dia 21 pertence ao turno do dia 20. Os dois eventos de fechamento usam o dia 20. [Asserções C5b](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:428) | `m2` volta a decidir pela data civil e recusa a saída. | Base 1, mutante 1 |
| 4 | [Reconciliação do intervalo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3559) | Restaurar `min(datas)..max(datas)` em memória fez C5 registrar reconciliação no dia trancado. [Asserção C5](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:388) | `m3` remove a reconciliação do intervalo após a cura. | Contraprova 1. Mutante [nao verificado] |
| 5 | [Leitor da API](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/api/views.py:2573) | C7 injeta `validada` na fronteira do modelo e uma ação de admin na tarefa. A API publica os dois valores. [Asserções C7](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:344) | `m4` força `resolvida` pela presença do rótulo. | Base 1, mutante 1 |

O O44 admite `periodo_trancado` na view para painel e reabertura, e `dia_em_competencia_trancada` para o cron. `dias_trancados` tem a exceção de toque do C6. A troca da guarda, a retirada dos recortes de c2 e a reconciliação integral ficam pendentes. O pós-vínculo grava e apaga furos no intervalo que recebe. [Papéis do O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:362) [Juiz do C6](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1062) [Pós-vínculo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/pos_vinculo.py:79)

**Matriz C1–C7** `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_resolver_passa_na_frente` — 9 testes, rc 0. O44 estrutural — 3 testes, rc 0. O44 integral — [nao verificado], requer as fixtures de banco. [Matriz](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:110) [O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:60) [nao verificado]

Os quatro mutantes estão em [mut.json](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/mut.json:1), também incluído no [r.md](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/r.md:22).

```text
OBRA: RESOLVER-PASSA-NA-FRENTE
Usa o dia do turno no Resolver e o estado da pergunta no histórico do app

LEI-AKITA (origem=ponto/turnos.py:2971 e chamados/models.py:3503,
testemunha=ponto/tests/test_resolver_passa_na_frente.py:395 e :344,
RED=C5b/m2 e C7/m4,
quem-mais-le=ponto/services/espelho.py:470 e api/views.py:2573,
juizes novos=0, padrao=juiz unico)
```

## 03/12 13:09 · sessao fdc9f2a4755e · ESCALA-NAO-DESCREVE · leitura · origem=Code

RESUMO — A correção pontual de folga alcança o dia pela porta existente em qualquer competência, com DIFF antes de gravar. O K6 decide o efeito financeiro. Na 09/2026 guardada, a Pauta DP recebe a diferença e o gravado financeiro fica intacto. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:125,155,156` · `app/ponto/services/fechamento.py:37,1696`

**Leitura da matriz.** “Aberta” significa sem entrega pelo K6, inclusive quando a janela do dia já passou. “RED sim” indica uma divergência identificada por leitura. “RED não” indica uma contraprova ou um resultado que ainda depende de lei. Execução dos testes [nao verificado]. `app/docs/LEIS.md:136,154` · `app/docs/CORTES.md:422,657` · `app/ponto/janelas.py:60`

| Caso | Cadastro | Dia | Origem | Regra diz | Lei | Código hoje — impacto | RED sim/não |
|---|---|---|---|---|---|---|---|
| **1. K6 sem entrega** · ATRAVESSA | Escala prevê trabalho sem a folga errada. Vínculo cobre o dia. Competência anterior aberta. | Passado lavrado como folga, com batidas apuráveis de jornada. | Navegador individual | `alterar_folga` para retirar. Mostra o DIFF, aceita e re-lavra. O dia vale trabalho, o previsto vem dos marcos corrigidos e o realizado vem das batidas preservadas. | Corte da fatia, L-020, L-024, L-124. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71,75,145` | O navegador barra a célula antiga preenchida antes do POST. POST direto, com foto manual e vínculo ativo, devolve `competencia_anterior` na retirada. `app/templates/escala/plano_folgas.html:172,180` · `app/escala/views_plano_folgas.py:132,143` | **Sim** — retirar no fluxo real e conferir o dia relavrado. `app/docs/CORTES.md:657` |
| **2. K9 só holerite** · ATRAVESSA | Mesmo cadastro do caso 1, com holerite publicado do próprio colab e sem TXT vigente. Aberta pelo K6. | Passado lavrado como folga, com jornada batida. | Navegador individual | `alterar_folga` para retirar. Aceita e re-lavra com prévia, com o mesmo resultado do caso 1. Em um lançamento válido, só o holerite também deixa o K6 em “sem entrega”. | Corte da fatia e definição do K6. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:71` | A retirada antiga para antes. Isolando o K9, `alterar_folga` grava a foto antes de a re-lavra barrar a célula. No lançamento individual, `respeitar_k9=True` barra antes da foto. `app/escala/views_plano_folgas.py:140,143` · `app/escala/folgas.py:336,345,396` · `app/folha/export.py:723` · `app/ponto/portas/celula.py:284` | **Sim** — provar a retirada e o lançamento válido com holerite e sem TXT. `app/docs/CORTES.md:422,657` |
| **3. TORNEIRA** · ATRAVESSA | Escala previa trabalho, vínculo cobre o dia, competência anterior aberta. | Passado lavrado como trabalho, sem foto, batidas ou fato prevalente. | Lote | `lancar_folga` pelo ato de lote existente. DIFF antes de gravar, foto e re-lavra no mesmo ato. Vale folga, com zero minuto previsto. A célula registra a reescrita e o dia é rejulgado antes do dinheiro. | Corte da fatia, célula soberana L-020, escritor único L-007, TORNEIRA. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:65,71` · `app/escala/folgas.py:247` | O lote recusa com `competencia` antes da foto. Em datas aceitas, a re-lavra atual pode alcançar até hoje e futuras já geradas. Também pode rejulgar o mês que saiu do defeito de folga indefinida. `app/escala/folgas.py:267,283,293,298,427` · `app/ponto/portas/celula.py:305,467,490` | **Sim** — inverter a expectativa do selo de competência anterior. `app/escala/tests/test_bug136_plano_em_lote_relavra.py:75` · `app/docs/CORTES.md:657` |
| **4. C10, proposta de fase** · ATRAVESSA | 12×36 com âncora deslocada, vínculo do dia, competência anterior aberta e dono lavrado **CADASTRO**. | Passado lavrado, com plantões completos em folgas previstas e plantões previstos sem batida. | C10 | A linha oferece ação para o vínculo do dia. Quando o pedido é retirar uma `FolgaDia` errada, `alterar_folga` aceita com DIFF e re-lavra, mesmo antes do piso da proposta. Quando o ato é aceitar a proposta de fase, usa o aceite existente. A âncora aceita fornece o previsto e as batidas fornecem o realizado. | Corte da fatia, V-FASE-ACAO-DO-PASSADO, célula soberana e L-024. `app/docs/CORTES.md:657` · `app/docs/PROMPTS.md:1658,1669,1686` · `app/docs/LEIS.md:71,75` | Com `aplicavel=False`, C10 exibe “Competencia anterior: so listado”, sem ação. O censo marca `aplicavel` pelo piso. O aceite usa `aplicar_desde` por padrão e chama a correção retroativa do vínculo. `app/escala/services/cadastro_realidade.py:781,790` · `app/ponto/management/commands/censo_fase_12x36.py:235,241` · `app/escala/services/propositor.py:560,597,755,765` | **Sim** — a data antiga deixa de derrubar a ação da linha e a correção pontual alcança o dia. `app/docs/CORTES.md:657` |
| **5a. Entregue fora da guarda** · ATRAVESSA | Mesmo erro do caso 1, com TXT vigente para empresa e competência, fora da `GUARDA_COMPETENCIA`. | Passado lavrado, com mesmas batidas. | Lote | `alterar_folga` para retirar. Aceita e re-lavra após o DIFF do dia. Se a correção mudar o export, segue L-113 com trilha, TXT substituto, conteúdo e hash do anterior preservados e aviso ao DP com os dois valores. Em ato de frota, publica o DIFF de impacto antes. | Corte da fatia, K6 e L-113 com a emenda de 25/11. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:155,156` | Lote antigo devolve `competencia`. Se a data passa pelo filtro, a foto manual pode mudar antes de o K9 barrar a célula. O motor financeiro já admite recálculo fora da guarda quando acionado. `app/escala/folgas.py:427,431,437` · `app/ponto/portas/celula.py:218,284` · `app/ponto/services/fechamento.py:625,640,971` | **Sim** — provar que o pedido chega à re-lavra e que a mudança segue L-113. `app/docs/LEIS.md:155,156` · `app/docs/CORTES.md:657` |
| **5b. Entregue sob guarda** · ATRAVESSA | Mesmo erro, em **09/2026**, para empresa com TXT vigente. | Passado lavrado, com as mesmas batidas. | Lote | `alterar_folga` para retirar. Após o DIFF, a correção vale no dia e a célula é relavrada. Havendo diferença financeira, sai **Pauta DP** com pago e devido. `FechamentoMensal`, `DiaPago` e TXT vigente ficam intactos pelo ato. | Corte da fatia, L-020 e L-092 no alcance preservado pela L-113. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71,125,155,156` | O lote antigo para em `competencia`. A regeneração comum também barra a célula por K9. Quando chamados, o fechamento e o retrato de `DiaPago` barram a escrita financeira guardada. `app/escala/folgas.py:427` · `app/ponto/portas/celula.py:284` · `app/ponto/services/fechamento.py:37,975,1696` · `app/ponto/services/dia_pago.py:481,492` | **Sim** — cobrar dia corrigido, Pauta com os dois valores e gravado intacto no mesmo cenário. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:125,156` |
| **6. Caso-prova col991, 01/11** · ATRAVESSA | Escala `1425`, calendário `151`, `FolgaDia` `2405`. Vínculo, batidas, célula gravada e entrega efetiva [nao verificado]. `app/docs/BACKLOG.md:2742` | 01/11 pertence à competência 11 pela janela do fato. O anexo relata folga trabalhada. Estado lavrado em produção [nao verificado]. `app/ponto/janelas.py:24,36,60` | Navegador individual e lote, com folga de calendário | `alterar_folga` para desmentir **01/11**. DIFF à vista, correção pontual e re-lavra pelo cadastro do dia. O calendário e os outros dias ficam como estavam. Preservar as batidas. No teste, cobrir K6 sem entrega e K6 entregue fora da guarda, conforme casos 1 e 5a. Minutos e rubricas reais [nao verificado]. | Corte da fatia, L-020 e L-113. `app/docs/CORTES.md:508,657` · `app/docs/LEIS.md:71,155,156` | Com vínculo ativo e foto de origem `151`, em 03/12 o navegador barra a célula preenchida. O POST individual direto dá 409 de calendário antes do corte de data. O lote dá `competencia` primeiro. `app/templates/escala/plano_folgas.html:175` · `app/escala/views_plano_folgas.py:114,117,132` · `app/escala/folgas.py:427,432` | **Sim** — reproduzir os dois caminhos com os dados conhecidos e variar o K6 no banco de teste. `app/docs/BACKLOG.md:2742` · `app/docs/CORTES.md:657` |
| **7. Calendário volta a materializar** | Calendário vinculado ainda manda folga na data. O cadastro corrigido prevê trabalho nesse dia. Vínculo vigente, competência aberta. | Passado lavrado, com folga de calendário errada. | Calendário vinculado, correção pontual pelo Plano | `alterar_folga` aceita com DIFF e re-lavra só o dia corrigido. Se a rotina mensal rodar de novo, a folga continua desmentida e as demais datas do calendário conservam seu efeito. | Corte da fatia e GRADE-FOLGA-JUIZ. `app/docs/CORTES.md:508,657` | A alteração direta levanta `ValueError`. Se a linha simplesmente faltar quando a rotina mensal roda, o materializador a recria se o calendário ainda mandar aquela data. `app/escala/folgas.py:157,180,187,193,369` | **Sim** — corrigir e materializar novamente antes de conferir o dia e seus vizinhos. `app/docs/CORTES.md:657` |
| **8. Célula editada por pessoa** | Competência aberta, vínculo cobre o dia. O cadastro de folga diverge da edição humana. | Passado com `origem=editada`, marcando trabalho. | Navegador individual | A re-lavra de cadastro preserva o trabalho decidido pela edição humana. `lancar_folga` pede o resultado oposto. O destino da foto e a resposta do ato dependem da pergunta abaixo. | Célula soberana e edição humana. `app/docs/LEIS.md:71` · `CLAUDE.md:124,131` · `app/docs/PROMPTS.md:1901` | Num dia antigo vazio que passe pelo K9, `lancar_folga` cria a foto. A re-lavra comum só atualiza a célula existente de origem `gerada`. `app/escala/views_plano_folgas.py:135,140,152` · `app/escala/folgas.py:352,354` · `app/ponto/portas/celula.py:297` | **Não** para o ato inteiro, pendente da lei abaixo. A preservação da célula entra como contraprova. `app/docs/LEIS.md:71,136` |
| **9. Futuro já gerado** | Vínculo cobre o dia futuro, competência aberta, escala prevê trabalho. | Futuro com célula gerada de trabalho, sem foto anterior. | Lote | `lancar_folga` aceita após DIFF e atualiza a célula futura existente pela mesma porta no ato. O dia passa a prever folga. | Corte da fatia, L-020 e BUG-CADASTRO-NAO-ALCANCA-O-FUTURO. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71` · `app/docs/BACKLOG.md:3172` | O lote grava e a TORNEIRA chama a regeneração das futuras geradas já existentes, pelo vínculo que responde pelo dia. `app/escala/folgas.py:298,431,437` · `app/ponto/services/cadastro_futuro.py:21,44,51,58` | **Não** para o alcance da célula futura. Cobrar a prévia comum nas propriedades. `app/docs/BACKLOG.md:3172` · `app/docs/CORTES.md:657` |
| **10. Fato humano prevalente** | Competência aberta, vínculo cobre o dia, atestado humano já lançado. | Passado lavrado, sem foto de folga. | Navegador individual | `lancar_folga` recusa com o motivo **atestado já lançado**. A folga e a re-lavra pedidas ficam sem efeito. | A2, precedência de fatos humanos. `app/ponto/precedencia.py:24,46,430,461` | A porta levanta `VetoDePrecedencia` antes da foto. O toggle chama a porta sem capturar essa exceção nesse trecho. `app/escala/folgas.py:352,354` · `app/escala/views_plano_folgas.py:129,156` | **Sim** para receber o motivo pelo Plano. A recusa na porta é contraprova. `app/ponto/precedencia.py:26,29,463` |
| **11. Vínculo encerrado hoje, vigente no dia** | Vínculo com fim declarado posterior ou igual à data do fato. Competência anterior aberta. | Passado lavrado como folga errada. | Navegador individual ou lote | `alterar_folga` aceita com DIFF e re-lavra pelo vínculo do dia. | Corte da fatia e regra de vigência do dia. `app/docs/CORTES.md:508,657` · `app/docs/LEIS.md:72` · `app/escala/alimentacao.py:205,228` | O grid omite o vínculo. O POST individual dá `vinculo`/404, e o lote marca `vinculo` antes de chamar a porta. `app/escala/views_plano_folgas.py:60,114,193` | **Sim** — o vínculo encerrado aparece e aceita o ato para a data que cobre. `app/docs/CORTES.md:657` · `app/escala/alimentacao.py:205` |
| **12. Vínculo sem vigência declarada** | Vínculo inativo sem data de fim. Competência aberta. | Passado, com pedido de alterar uma foto ligada ao vínculo. | Navegador individual | Recusa `alterar_folga` com motivo **vínculo sem vigência declarada**. A célula fica como está e o cadastro vai à ação C6. | PRECEDENCIA-VINCULO-ENCERRADO e E4-REGENERAR-VINCULO-SEM-VIGENCIA. `app/escala/alimentacao.py:189,205` · `app/ponto/portas/celula.py:147,162` | O Plano devolve `vinculo`/404. A regeneração, quando chamada diretamente nesse vínculo, registra a recusa com motivo. `app/escala/views_plano_folgas.py:114` · `app/ponto/portas/celula.py:153,162` | **Sim** para o motivo no Plano, com contraprova de célula intacta. `app/ponto/portas/celula.py:147,162` |

### Propriedades fixas e testes [nao verificado]

| Propriedade | Teste que mede | [nao verificado]
|---|---|
| **Idempotência** | Repetir o lançamento, a retirada e a troca para o mesmo tipo. Comparar o estado após a primeira e a segunda confirmação. Cobrar zero novas regenerações, trilhas de reescrita, Pautas ou versões de TXT para o mesmo efeito. No caso 7, repetir também a materialização. `app/docs/LEIS.md:136,154` · `app/escala/tests/test_bug136_plano_em_lote_relavra.py:84,105` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:244` |
| **Um escritor da célula** | Rodar o selo estrutural de `CelulaDia` e confirmar que ele acusa uma escrita direta fora da porta. Exercitar individual, lote, correção de calendário e entrada pelo C10 e observar que toda mudança de DNA passa pela porta da célula. Num dia passado reescrito, conferir DNA anterior, carimbo, contador e trilha de autor e motivo. `app/docs/LEIS.md:65,71` · `app/escala/tests/test_d3_guarda_da_linha_celula.py:199,215` · `app/ponto/portas/celula.py:297,305` |
| **Previsto independe do realizado** | Fixar escala, vínculo e célula num caso canônico da fatia. Variar somente as batidas de nenhuma para um turno completo. O previsto segue os mesmos marcos e o realizado muda. Em seguida, manter as batidas e corrigir a folga. Conferir o previsto pelos marcos da célula corrigida e o realizado pela apuração das mesmas batidas. `CLAUDE.md:39,42,123,133` · `app/docs/LEIS.md:75` · `app/escala/utils.py:2284,2320` · `app/ponto/turnos.py:774` |
| **Todo leitor lê o mesmo número** | Com a mesma competência e o mesmo dia corrigido, comparar previsto e realizado na ata, na grade, no espelho, no calendário e no PDF. Para folha e TXT, comparar a mesma rubrica e o mesmo período na versão correspondente. Na guardada, comparar separadamente a leitura do devido e a fotografia do pago com os valores da Pauta. `app/docs/LEIS.md:60,85,86,125,154,156` · `app/escala/services/leitor_celula.py:350` · `app/folha/export.py:795` |
| **Exportada intocada no alcance da guarda** | No caso 5b, capturar todas as linhas de `FechamentoMensal` e `DiaPago` do escopo e o identificador, conteúdo e hash do TXT vigente. Aplicar a correção e exigir igualdade desses dados, mudança na célula e Pauta com os dois valores. No caso 5a, exigir preservação do conteúdo e hash do TXT anterior e substituição do vigente quando o export mudar. `app/docs/LEIS.md:125,155,156` · `app/ponto/services/dia_pago.py:481` · `app/folha/models.py:149,174` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:99,185` |
| **DIFF antes de gravar** | Em competência aberta, entregue fora da guarda e guardada, abrir a prévia e conferir o antes e o depois do dia. Comparar foto, célula, batidas e financeiro antes e depois de abrir e cancelar. Após confirmar, o resultado do dia deve corresponder à prévia nas mesmas condições. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:155,156` |
| **As partes somam o total** | Nos casos financeiros com movimento, somar os dias da mesma versão por rubrica e conferir com o mensal correspondente, usando a precisão de cada campo. Na guardada, fazer a conferência de pago e devido com as respectivas fontes. `CLAUDE.md:39,42` · `app/docs/LEIS.md:125,154` · `app/ponto/services/dia_pago.py:473` |

### Perguntas de lei (1)

`lei: DESTINO DA FOTO QUANDO A CÉLULA EDITADA CONTRADIZ O PEDIDO` — No caso 8, o ato inteiro é recusado com motivo ou a foto pode ser corrigida com a edição humana prevalecendo no dia? O **CORTES da fatia** diz que a correção pontual alcança o dia, mas silencia sobre uma edição humana conflitante. A **L-020 / célula soberana** autoriza reescrever passado errado por cadastro, mas não decide se a foto pode ser gravada quando a célula preserva uma decisão humana. O **P13 e o aval da edição humana** identificam o ato que edita a célula. A **L-007 / escritor único** identifica a autoridade de escrita e exige trilha. **K6, L-092 e L-113** decidem entrega e consequência financeira. Nenhuma dessas regras fixa o destino da foto nesse conflito. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:65,71,125,155,156` · `CLAUDE.md:124,131` · `app/docs/PROMPTS.md:1901`

## 03/12 13:04 · sessao a420953bd72f · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

**RESUMO** O corte define `competencia_ja_paga` por empresa, mês e ano como **TXT vigente ou cadastro ativo de pagamento externo**. A cópia ainda usa holerite para o marco `paga`, uma tupla manual para a guarda da 09 e apenas entrega para parte da cobrança e do fio. A troca precisa pousar inteira, com a 09 intacta e a 10/2026 das emp2/3/4 reconhecida como paga e recalculável pela L-113. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:577` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:37,1667–1670`

## 1. Censo

Usei só a árvore fornecida e o anexo. `git rev-parse HEAD` e `git grep` retornaram `not a git repository`. As linhas abaixo são da cópia no diretório do hash pedido. A correspondência criptográfica ao commit é **[nao verificado]**. [nao verificado]

```sh
git grep -n -w -E 'competencia_ja_paga|competencia_entregue|competencia_fechada_para_celula|competencia_do_dia_entregue|marcos_da_competencia|GUARDA_COMPETENCIA|ExportacaoDominio|PeriodoFechado|FechamentoMensal|Holerite' 01ad290eb24e77a923f05377f0197125be5226fe -- app bin
rg -n -w 'competencia_ja_paga|GUARDA_COMPETENCIA|marcos_da_competencia|empresas_exportadas_no_escopo|periodo_trancado|competencia_fechada' app -g '*.py' -g '!**/tests/**' -g '!**/migrations/**'
rg -n -w 'competencia_entregue|competencia_fechada_para_celula|competencia_do_dia_entregue|so_vigentes|anotar_vigencia|ExportacaoDominio' app -g '*.py' -g '!**/tests/**' -g '!**/migrations/**'
```

Cruzei os resultados com `PYTHONDONTWRITEBYTECODE=1 python3 -B - <<'PY'`, usando `ast.parse` nos `.py` de `app`, `ast.walk` em `Import`, `ImportFrom`, `Name`, `Attribute` e `keyword`, e resolvendo `asname` pelo escopo. Isso capturou, por exemplo, `_FM`, `_exp_no_escopo`, `_periodo_trancado`, `_trancada` e `_ce8b`. `app/ponto/janelas.py:83–87` · `app/folha/porta_export.py:348–350` · `app/ponto/views.py:1157–1158` · `app/chamados/models.py:2195–2197` · `app/chamados/management/commands/auditar_invariantes_chamados.py:894,920,936`

### Sítios indicados no anexo

| Sítio na cópia | Predicado e leitor | Diferença em relação ao corte |
|---|---|---|
| `app/ponto/services/fechamento.py:37,513,640–677,971–1003,1410–1424,1688–1700` | A guarda efetiva combina `(9, 2026)` com K6 por empresa. O recálculo em lote escolhe o caminho de travas pela tupla, reconfere a empresa na escrita, devolve o mensal gravado na leitura protegida e registra os bloqueios. Evento, botão, CLI e `fechamento_lido` passam pela porta. `app/ponto/services/fechamento.py:28–34,1896–1904` | A tupla é a seleção manual que o corte manda retirar. Guarda do gravado tem alcance próprio pela L-113 × DINHEIRO 2. `app/docs/BACKLOG.md:2415` · `app/docs/LEIS.md:156` |
| `app/ponto/management/commands/recalcular_fechamento.py:99–108,117–138` | O DRY imprime linhas da guarda sem K6 em empresa ativa. O apply delega ao serviço e usa a tupla diretamente para imprimir contador e condição de saída. Leitor é o operador do comando. | O relatório pode chamar o mês de guardado pelo calendário, enquanto a porta decide por empresa. `app/ponto/services/fechamento.py:55–72,1688–1700` |
| `app/chamados/services/fio.py:1291–1295,1307–1334,1533–1543,1621,1710` | A linha 1307 abre o contador de reuso. O veto compartilhado dá `None` se algum dia é desconhecido, `True` se algum dia tem K6 e `False` nos demais casos. Reuso, migração de data, cerca de escrita e coletor leem esse resultado. | Pagamento externo sozinho passa pelo ramo de dia conhecido sem entrega. Dia desconhecido continua com resposta própria. `app/chamados/services/vigia_fio.py:833–855` · `app/docs/BACKLOG.md:2415` |
| `app/chamados/models.py:338–357,375–395` e `app/chamados/services/fio.py:809–836,913–958` | `models.py:364` hoje é comentário de SQL. `_vivas_entre` só manda ao C6 a pergunta de competência com K6 `is False`, nos gates do chamado. `fio.py:815` hoje é comentário sobre materialização, cujo POST delega em `:836`. Na costura, o ramo que pode recusar exige destino terminal, K6 `is False` e pergunta viva pelo C6. Reapontamento e reuso leem a costura. `app/chamados/models.py:237,409,3448–3449` · `app/chamados/services/fio.py:1115` | Cadastro externo sozinho continua no lado aberto desses filtros. Fechamento e costura precisam trocar juntos a leitura de pagamento. `app/docs/CORTES.md:577` · `app/docs/RELATO.md:4303` |
| `app/folha/export.py:620,647–658,661–699,702–733` | As coordenadas antigas `620/658` hoje ficam na infraestrutura da trava de entrega. O K6 lê o último TXT válido e oferece o próprio registro. O K9 compõe K6 com holerite de lote publicado do próprio colaborador. Preview, comparação do TXT e guarda de célula consomem essas respostas. `app/folha/views.py:376–390` · `app/folha/export.py:760` · `app/ponto/management/commands/gerar_celulas.py:170–214` | K6 responde entrega. No K9, pagamento externo sozinho fica de fora, e holerite isolado já protege aquela célula por corte próprio. `app/docs/CORTES.md:422–423` · `app/docs/BACKLOG.md:2415` |
| `app/folha/services/vigia_txt.py:207–224,231–259,367` | Q1 enumera a última versão por tripla, trata revogação sem substituta como `INCOMPARAVEL` e usa `txt_vigente_x_gravado` para comparar. O pacote do vigia e o cron leem Q1. `app/folha/export.py:736–783` · `app/config/crons.py:1617–1624` | A comparação exige arquivo. Cadastro externo sozinho não produz hash ou linha de Q1. A fila FURO4 muda a fonte das faltas no TXT guardado. `app/docs/PROMPTS.md:3341` · `app/folha/export.py:844–848` |
| `app/ponto/portas/celula.py:218–221,251–254,272–285,619–625,845–847` | Regenerar, editar e reverter consultam janelas de K9. A regeneração tem abertura motivada via `apesar_da_lavra`. Geração de células, folgas e instrumentos também leem a mesma família. `app/ponto/management/commands/gerar_celulas.py:135–188` · `app/escala/folgas.py:336–351` · `app/escala/services/vigencia_impossivel.py:42` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82` | Falta a metade cadastral. Hoje a enumeração parte de TXT ou holerite, portanto trocar apenas o booleano deixaria de fora as triplas que só têm cadastro. A fonte exibida também vem do K9. `app/ponto/management/commands/gerar_celulas.py:170–188,210–214` |

### Sítios fora da lista

| Sítio | Predicado, leitor e diferença |
|---|---|
| **Marco `paga`** | `marcos_da_competencia` usa holerite de lote publicado por `empresa_folha`, com fallback para a empresa do colaborador. `pre_fechamento` lê os marcos e violações, e `marco_da_competencia` seleciona o rótulo mais adiantado. Pode dar falso com TXT vigente e verdadeiro só com holerite. `app/ponto/services/fechamento.py:1648–1685` · `app/folha/management/commands/pre_fechamento.py:72–74` |
| **Restauração, HE, retrato e instrumentos da guarda** | A restauração barra pela tupla sozinha. A porta de HE a usa para precedência da trava de entrega. `aplicar_09_corte_b`, `celula_veredito_velho` e `diff_reclassificar_partido` a usam para selecionar regime de ensaio. `retratar_exportada`, `diff_calculador` e `_feriado_no_mensal` leem a guarda composta, respectivamente para DiaPago, leitura do gravado e ramo de cálculo do TXT. Todos precisam acompanhar a retirada da tupla, com a distinção entre guarda e pagamento. `app/ponto/services/fechamento.py:1507–1508` · `app/ponto/portas/he.py:151–167` · `app/ponto/management/commands/aplicar_09_corte_b.py:184–192` · `app/ponto/management/commands/celula_veredito_velho.py:60–68` · `app/ponto/management/commands/diff_reclassificar_partido.py:69–80,240–245` · `app/ponto/services/dia_pago.py:481–493` · `app/ponto/management/commands/diff_calculador.py:98` · `app/folha/export.py:392,822,897,1138–1143` |
| **Fechada para batida, F6** | Janela da empresa e `FechamentoMensal.status in ('aprovado', 'exportado')` para aquele colaborador. Alimenta registro e inversão de batida, materialização e foto de folgas. Pode recusar em competência sem TXT e sem marca externa. O corte do BUG-PAR preserva F6 como condição própria. `app/ponto/janelas.py:75–89` · `app/ponto/registro_batida.py:157–159` · `app/ponto/services/flip_batida.py:37–38` · `app/chamados/services/materializacao.py:874–876` · `app/escala/management/commands/lavrar_foto_folgas.py:92–95` · `app/docs/CORTES.md:578` |
| **Tranca viva, K4/K7 e projeção por dia** | `PeriodoFechado.reaberto_em IS NULL` já tem leituras direta, booleana e por janela. Alimenta telas de tranca/reabertura, C20 e fechamento por lastro. Uma competência trancada sem TXT e sem marca pode estar trancada e ter `paga=False`. `app/ponto/services/fechamento.py:1591–1607` · `app/ponto/views.py:1059,1157–1158,1572` · `app/chamados/juizes.py:1088,1136,2243–2261` · `app/chamados/services/competencia_trancada.py:88–95,350` |
| **Última versão, histórico e regeneração do TXT** | `e_vigente`/`so_vigentes` elegem o último registro, inclusive se revogado. Recentes, histórico e Haiku usam essa resposta. No regenerador, a seleção de `velho` usa esse último registro, mas o comparador retorna nenhum `export_id` quando ele foi revogado sem substituta. A guarda de igualdade aborta antes de registrar a nova versão. O aviso de reexportação usa qualquer histórico, por desenho. `app/folha/models.py:120–137,174–200,203–226` · `app/folha/views.py:305–314,472–479,568–572` · `app/folha/haiku_export.py:65–75,136,160` · `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129` |
| **Cobrança, tarefa e alcance do fio** | `muda_a_folha` exclui da prévia e do envio pelo K6, via `_exp_no_escopo` equivalente e janela do chamado. A tarefa do dia carrega K6 em lote e o usa para suprimir extensões da tarefa do admin. Reconciliador, fábrica, emissão, vigia e backfill E4B leem janela + K6 para alcance, balde ou destino. São consumidores do mesmo fato, com consequências distintas. Onde a pergunta é se ainda há cobrança ou destino interno de ressuscitada, o caso pago fora fica do lado errado. `app/chamados/services/cobranca_folha.py:39–72` · `app/chamados/views_cobrar.py:84–107` · `app/chamados/services/tarefa_do_dia.py:281–296,372–379,608–624,661–664` · `app/chamados/reconciliador.py:878–895` · `app/chamados/services/fabrica_da_celula.py:225–231` · `app/chamados/services/disputa_emissao.py:1955–1973` · `app/chamados/services/vigia_fio.py:821–855` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:195,335,385` · `app/docs/CORTES.md:594` |
| **Políticas que hoje leem K6** | Autorização de HE usa K6 no ramo que devolve `exportada` e gera Pauta DP, com consumidores no POST e na prévia. Passivo validado confere K6 na classificação e sob trava para decidir REGEN/Pauta. Ponta pequena usa K6 para recusar, e o cron de HE só inclui a anterior enquanto sem K6. Esses leitores distinguem aberta de entregue, mas não veem pagamento externo. O efeito de cada troca deve seguir o corte do ato, inclusive o recálculo da 10. `app/ponto/services/autorizacao_he_periodo.py:113–118,286–302` · `app/ponto/views.py:770–784` · `app/templates/ponto/gestao_he_periodo_previa.html:31` · `app/chamados/services/passivo_validado.py:121–134,405–410,479–506` · `app/ponto/services/ponta_pequena.py:58–59` · `app/ponto/portas/he.py:386–398` · `app/ponto/services/he_pendente_lavrado.py:328–344` · `app/docs/PROMPTS.md:2967` |
| **Leitores de entrega efetiva** | K6 alimenta o carimbo do ranking, o aviso com registro, a trilha de recálculo em exportada, os instrumentos BUG-PAR/par-relâmpago e pautas específicas de entregue. `porta_export._exp_no_escopo` usa K6 para o universo de comparação de DiaPago. A pauta pago × devido hoje rotula sem K6 como aberta e toma o mensal gravado como pago. Para a 10 externa, o corte já especificou outro número para a lista ao DP: o DIFF antes/depois do recálculo. `app/folha/services/ranking_he.py:80–90` · `app/folha/views.py:376–390` · `app/ponto/services/fechamento.py:621–632` · `app/chamados/services/materializacao.py:803–842` · `app/ponto/services/par_relampago_na_lista.py:190–202` · `app/folha/porta_export.py:346–352,429–435` · `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93–96` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–141` · `app/docs/RELATO.md:1008` |
| **Sonda legada e horizonte** | `bin/gate_cobranca.sh` fixa 09/2026 e conta registros brutos de TXT, holerite e FM aprovado/exportado para o placar. `cartorio.sem_adesao_no_horizonte` usa um horizonte de versão para conservar a foto até a 10. São medidas ou limites de alcance, com respostas próprias. `bin/gate_cobranca.sh:29–34,59–70` · `app/ponto/services/cartorio.py:276–313,316–340` |

## 2. Autoridade viva e fonte do juiz

- **Entrega** é K6, `app/folha/export.py:661–699`. A seleção do último registro por `(gerado_em, pk)` mora em `app/folha/models.py:120–137,192–226`. K6 exige que o eleito esteja sem invalidação e devolve o registro quando pedido. A revogação do último sem substituta derruba a entrega, sem ressuscitar o anterior. `app/docs/CORTES.md:422` · `app/folha/tests/test_k6_competencia_entregue.py:65–91`
- **Pagamento pelo corte** deve compor K6 com a marca externa efetiva da mesma tripla. `marcos_da_competencia['paga']` passa a consumir essa resposta. `['exportada']` já consome K6, `['aprovada']` lê FM, e `['trancada']` lê a tranca viva. Os estados de FM são `aberto`, `aprovado` e `exportado`. `app/docs/BACKLOG.md:2415` · `app/ponto/services/fechamento.py:1662–1674` · `app/ponto/models.py:401–413`
- **Célula e dinheiro** têm condições adicionais escritas. O K9 deve incorporar a resposta de pagamento à leitura da célula e conservar a proteção do holerite individual. A guarda monetária tem seleção própria e a L-113 prevalece fora dela. Para a 10 sem TXT, o corte posterior manda recalcular e listar a diferença para o DP. `app/docs/CORTES.md:423` · `app/docs/LEIS.md:155–156` · `app/docs/PROMPTS.md:2967` · `app/docs/RELATO.md:1008`

## 3. Cadastro de pagamento externo

A busca na cópia não encontrou model, campo, migration ou tela para marcar pagamento externo. `ExportacaoDominio`, `FechamentoMensal`, `PeriodoFechado` e `Holerite` guardam fatos diferentes. O admin de folha está vazio e o admin de ponto registra outros modelos. Existência de cadastro externo em produção **[nao verificado]**. `app/folha/models.py:75–118` · `app/ponto/models.py:401–413,923–950` · `app/holerite/models.py:103–139` · `app/folha/admin.py:1–2` · `app/ponto/admin.py:1–48`

Faltam o model em `models/`, com um estado efetivo por empresa/mês/ano, a migration de esquema e a carga inicial das competências anteriores a 09/2026 de todas as empresas. A tela do admin precisa marcar e desfazer pela mesma porta, com usuário, antes, depois e motivo. Já existe infraestrutura de auditoria para esses dados. O registro de 10/2026 das emp2/3/4 é ato pela tela no pouso, com ensaio prévio na sombra usando o cadastro real. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:577` · `app/docs/LEIS.md:64–65` · `app/core/models.py:285–307` · `app/core/auditoria.py:8–22`

## 4. Colisões por arquivo

| Arquivo | Colisão registrada |
|---|---|
| `app/chamados/services/fio.py` | **E4C-F5-82-FALTA** disputa eleição, cartão e POST; a linha da obra manda esperar F5 em voo. O registro da cópia ainda aponta bloqueio de desenho mesmo após a inteira. **FIO-DUP** precede esta obra, com sobreposição confirmada em `app/chamados/models.py` no gate e na lista de perguntas de origem/destino. Hunk direto de FIO-DUP em `fio.py` **[nao verificado]**. A ordem incorporada pela 0950 é FIO-DUP → PERGUNTA-DUPLICATA-1110 → esta obra, depois da E4C-F5-82. `app/docs/BACKLOG.md:1963–1964,2155,2189,2415` · `app/docs/RELATO.md:18,36,82,189,194` |
| `app/folha/fora_da_folha.py` | Ordem registrada **OS6 → RAIOX C4 recomposta → DESLIGADOS c5**. O ponto comum é `dias_que_seguram`, que expõe retidos, dias e o contador `desligados_retidos`. O último desenho preserva a chave e restringe a contagem ao universo com dias. A RAIOX da cópia ainda deriva a matriz por `furos_por_dia` e recorte de demissão. `app/docs/BACKLOG.md:1964` · `app/docs/RELATO.md:25,71,201,209` · `app/folha/fora_da_folha.py:124–183` · `app/folha/views.py:613–643` |
| `app/ponto/services/veredito_celula.py` e `app/ponto/janelas.py` | **RESOLVER-PASSA-NA-FRENTE** cruza a porta do ato, a escrita de ausência, a tranca e a data. O delta registrado em `veredito_celula.py` usa o recorte da tranca e a data civil da porta. `janelas.py` é a dependência de competência e F6. Hunk direto de RESOLVER em `janelas.py` **[nao verificado]**. O aviso de ausência em entregue consulta K6 pelo corte do FURO4. `app/ponto/services/veredito_celula.py:216–232,336–364` · `app/ponto/janelas.py:60–89` · `app/docs/RELATO.md:117,120` · `app/docs/BACKLOG.md:2109` · `app/docs/PROMPTS.md:3341` |

## 5. Casos RED pela regra

São cenários de teste especificados para a obra. Execução dos REDs do juiz novo **[nao verificado]**. [nao verificado]

| Cadastro e competência | O leitor deve responder |
|---|---|
| **Emp2, 09/2026**, TXT vigente, sem marca externa e sem holerite | `competencia_ja_paga=True`, `marcos['paga']=True`, K6 retorna o TXT. Com a seleção da guarda da 09 efetiva, a leitura do recálculo fornece o gravado. `app/docs/BACKLOG.md:2415` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:659–672` |
| **Emp2, 10/2026**, marca externa ativa, sem TXT | `paga=True`, `entregue=False`. A ressuscitada vai à lista textual do DP. O recálculo da 10 segue pela L-113. Desfeita a marca, com trilha e ainda sem TXT, `paga=False`. Repita para emp3/4 e use outra empresa sem marca como controle de isolamento. `app/docs/CORTES.md:577,594` · `app/docs/PROMPTS.md:2967` |
| **Emp2, 11/2026**, sem TXT e sem marca | `paga=False` e `entregue=False`. A ressuscitada fica com o admin. Em controles separados, FM aprovado aciona F6, e holerite individual publicado aciona K9, com `paga=False` nos dois. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:423,594` · `app/ponto/janelas.py:75–89` |
| **Emp2, 09/2026**, última exportação revogada, sem substituta e sem marca | `paga=False`, K6 sem registro, Q1 `INCOMPARAVEL`. Ao registrar um novo TXT válido, K6 retorna o novo, `paga=True` e a versão anterior permanece no acervo. Com marca externa ativa, `paga=True` mesmo no intervalo sem TXT. Exercitar também o regenerador, cuja guarda atual de IDs barra o caso revogado antes do registro. `app/folha/tests/test_k6_competencia_entregue.py:72–91` · `app/folha/services/vigia_txt.py:215–224` · `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129` · `app/docs/BACKLOG.md:2415` |
| **Qualquer empresa, 08/2026**, carga inicial ativa e sem TXT | `paga=True` pelo cadastro. Controle de borda em 09/2026, outra tripla sem cadastro e sem TXT, `paga=False`. `app/docs/BACKLOG.md:2415` · `app/docs/PROMPTS.md:2416` |
| **09/2026 guardada**, ausência criada ou aprovada depois da entrega | A montagem lê a falta congelada e o ato gera aviso ao DP com os dois números. A cópia hoje monta o bloco de faltas pelas datas vigentes da janela. `app/docs/PROMPTS.md:3341` · `app/folha/export.py:169–185,844–848` · `app/ponto/services/ausencia.py:262,1057,1112–1125` |

## 6. Fatias e impacto

1. **Preparar cadastro, juiz e REDs no mesmo conjunto de entrega.** Cobrir a carga histórica, o ato reversível da 10, as duas origens do `True` e o lote de leitores por empresa/competência. A classificação paga alimenta os marcos. Entrega, aprovação, tranca e proteção individual continuam disponíveis para os leitores desses fatos. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:422–423,577` · `app/ponto/services/fechamento.py:1662–1685`
2. **Trocar a espinha inteira antes do pouso.** Migrar juntos o veto/reuso do fio, o gate de `models.py`, a costura, a tarefa, a cobrança e os leitores de célula que precisam perceber o cadastro. Medir por tripla, chamado com destino e colaborador afetado, incluindo janelas cujo único fato é a marca externa. Em 10/2026 emp2/3/4, usar **1.134 chamados vivos** e **620 colaboradores** como referências do anexo e registrar a diferença observada na sombra. Quantidades atuais por leitor, por emp

[truncado em 20000 de 21797 caracteres]

## 03/12 13:03 · sessao 66b9ee72bdd8 · PISTA3-NA-ESTEIRA · construtor · origem=Code

RESUMO — Alterei apenas o texto do `OK` em `bin/tests/test_suite_rota_pista.sh:530`. O selo de pouso retornou rc 0. `bin/tests/test_suite_pouso_na_pista.sh:1207`

| Item | Sítio | rc |
|---|---|---|
| Checagem de sintaxe com `bash -n` | `bin/tests/test_suite_rota_pista.sh:1–531` | 0 |
| Emissão isolada do novo `OK` | `bin/tests/test_suite_rota_pista.sh:530–531` | 0 |
| Selo de rota completo | `bin/tests/test_suite_rota_pista.sh:145–147,427` | [nao verificado] |
| Selo de pouso completo | `bin/tests/test_suite_pouso_na_pista.sh:1002–1207` | 0 |
| `git diff --check` | `bin/tests/test_suite_rota_pista.sh:530` | 0 |

A execução integral do selo de rota cria `.gitignore` e roda `git commit` na árvore temporária, operações proibidas nesta volta. `bin/tests/test_suite_rota_pista.sh:145–147,427`

O diff preserva cabeçalho, asserções, mutantes, condição e `exit`. RED novo é n/a para a alteração de texto. `bin/tests/test_suite_rota_pista.sh:1–531`

```text
 bin/tests/test_suite_rota_pista.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```diff
diff --git a/bin/tests/test_suite_rota_pista.sh b/bin/tests/test_suite_rota_pista.sh
index 60a0122ca..2d8e3aaac 100755
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -530 +530 @@ _mutante recorte_de_pouso_vai_a_pista 'in 0:pouso*) _rota_vm' 'in 0:pousoXX*) _r [nao verificado]
-[ "$falhou" = 0 ] && echo "test_suite_rota_pista: OK -- --dir com recorte, a inteira pre-opus ou a inteira de pouso (certificada) vai a pista (pede/espera/log do mesmo id, sem trava; rc remoto 3 ou 75 vira 1), --seco nao fala com a pista nem com a trava, o resto vai a trava com ROTA VM, e no recorte e no pre-opus o aceite nao cai na VM" || echo RED [nao verificado]
+[ "$falhou" = 0 ] && echo "test_suite_rota_pista: OK -- Com --dir, o recorte sem motivo de pouso e a inteira pre-opus vao a pista, onde o rc remoto 3 ou 75 vira 1. A inteira de pouso vai a pista e so e verde pelo certificador. --seco nao fala com a pista nem com a trava. Chamada sem --dir, REGUA_DB e flag depois de -- vao a trava sem falar com a pista. A inteira com motivo invalido sai com rc 2 antes da pista e da trava." || echo RED [nao verificado]
```

```text
Corrige a mensagem de sucesso do selo de rota

OBRA: PISTA3-NA-ESTEIRA
LEI-AKITA: origem=bin/tests/test_suite_rota_pista.sh:530, testemunha=as assercoes do proprio selo, RED=n/a (texto), quem-mais-le=ninguem le a frase, juizes novos=0, padrao=n/a (instrumento).
```

## 03/12 13:02 · sessao f7e80f489cee · - · - · origem=Ronald (tmux)

O censo encontrou três decisões próprias sobre pagamento ou proteção do gravado. `GUARDA_COMPETENCIA` exige a tupla fixa `(9, 2026)` e entrega vigente, `marcos_da_competencia()['paga']` exige holerite de lote publicado por empresa, e K9 exige entrega vigente ou holerite de lote publicado do próprio colaborador. Nenhuma incorpora o cadastro externo previsto. `app/ponto/services/fechamento.py:37,1662-1674,1688-1700`; `app/folha/export.py:702-733`; `app/docs/BACKLOG.md:2415`.

- K6 é a autoridade existente para entrega. Usa a última exportação por `(gerado_em, pk)`, exige `invalidada_em` nulo e pode devolver o registro que sustenta a resposta. O juiz de paga pode compor K6 com o cadastro externo. A lei de K9 preserva o holerite como resposta sobre o papel que chegou à pessoa. `app/folha/export.py:661-699`; `app/folha/models.py:192-226`; `app/docs/CORTES.md:423,577`.
- A guarda por tupla aparece também na restauração do gravado, na ordem de travas da HE, no ramo histórico do TXT, no retrato de DiaPago e em comandos de ensaio. O enumerador de janelas de célula só visita triplas com exportação ou holerite e precisa conhecer a nova fonte, inclusive para edição, reversão e descrição da origem do bloqueio. `app/ponto/services/fechamento.py:513,1507`; `app/ponto/portas/he.py:157-163`; `app/folha/export.py:1138-1143`; `app/ponto/services/dia_pago.py:484-491`; `app/ponto/management/commands/aplicar_09_corte_b.py:187`; `app/ponto/management/commands/celula_veredito_velho.py:62`; `app/ponto/management/commands/diff_reclassificar_partido.py:75`; `app/ponto/management/commands/gerar_celulas.py:170-214`; `app/ponto/portas/celula.py:619,845`.
- A guarda F6 em `janelas.py` toma `FechamentoMensal.status` aprovado/exportado como condição para recusar ajustes de batida. Seus leitores são registro institucional, flip, testemunha da materialização e lavra da foto de folgas. O corte de folga de 03/12 especifica a mesma porta em qualquer competência e consequências de entrega pelo K6/L-113. `app/ponto/janelas.py:75-89`; `app/ponto/registro_batida.py:147-161`; `app/ponto/services/flip_batida.py:37-40`; `app/chamados/services/materializacao.py:862-879`; `app/escala/management/commands/lavrar_foto_folgas.py:92-95`; `app/docs/CORTES.md:657`.
- O comando de regeneração seleciona a linha mais recente mesmo revogada, mas confere se o K6 retornou o mesmo ID. Se a última linha estiver revogada e sem substituta, K6 devolve `None` e o comando recusa antes de registrar. O RED pode exigir que uma substituta vigente volte a contar como paga e distinguir essa resposta da limitação do comando atual. `app/folha/management/commands/regerar_txt_dominio.py:74-76,111-127`; `app/folha/export.py:693-699,760-763`; `app/folha/tests/test_k6_competencia_entregue.py:72-91`.
- FIO-DUP está confirmado em `chamados/models.py`; toque direto do FIO-DUP em `fio.py` [nao verificado]. O relato distingue a parte de FIO-DUP em `models.py` da E4C em `fio.py`. A ordem de pouso registrada para `fora_da_folha.py` é OS6, RAIOX C4 e DESLIGADOS. O relato registra mudança de RESOLVER em `veredito_celula.py`; alteração direta em `janelas.py` [nao verificado]. `app/docs/RELATO.md:63,120,189,194`; `app/docs/BACKLOG.md:1963-1964`.

Busca feita com `rg -n -w` e `python3 -B` sobre AST, restaurando aliases de `ImportFrom`, `Import`, `Assign` e `NamedExpr`. A confirmação criptográfica do SHA é [nao verificado], pois a cópia fornecida não tem metadados Git.

## 03/12 13:01 · sessao 7ec13bd71a09 · - · - · origem=Ronald (tmux)

A cópia permite localizar as decisões e colisões. A correspondência criptográfica ao SHA é [nao verificado], pois `git rev-parse HEAD` encontrou uma cópia sem `.git`.

**Colisões por arquivo**

- `app/chamados/services/fio.py` compartilha com E4C-F5-82-FALTA a eleição do cartão e o cálculo do botão. A ordem preserva FIO-DUP → PERGUNTA-DUPLICATA-1110 → COMPETENCIA-PAGA, depois da E4C-F5-82. O registro aponta o delta FIO-DUP para o gate em `chamados/models.py` e a lista compartilhada com o reconciliador. Hunk direto de FIO-DUP em `fio.py` [nao verificado]. `app/chamados/services/fio.py:120,136,509–511`, `app/docs/BACKLOG.md:1963–1964,2155,2189,2415`, `app/docs/RELATO.md:18,82,189,191,194`.
- `app/folha/fora_da_folha.py` é compartilhado por OS6, RAIOX C4 e DESLIGADOS c5. A ordem é OS6 → RAIOX recomposta → DESLIGADOS. A RAIOX consome `dias_que_seguram`; a última decisão de DESLIGADOS preserva a chave `desligados_retidos` e restringe a contagem a desligados que têm dias em `_por_colab`. `app/folha/fora_da_folha.py:124–183`, `app/docs/BACKLOG.md:1964`, `app/docs/RELATO.md:25,71,201,209,18119`.
- `app/ponto/services/veredito_celula.py` é a porta do ato, com escrita e trilha. RESOLVER c2 recorta a tranca por `trechos_do_resolver`/`marcos_da_competencia` e usa `_so_a_data`; mantém o aviso do FURO4 por K6. Em `app/ponto/janelas.py`, F6 usa janela da empresa e `FechamentoMensal.status`; o delta direto de RESOLVER em `janelas.py` é [nao verificado]. `app/ponto/services/veredito_celula.py:216–232,351–364`, `app/ponto/janelas.py:75–89`, `app/docs/RELATO.md:117,120`, `app/docs/PROMPTS.md:3341,3406`.

**Impacto e separação dos predicados**

- Paga fora e TXT entregue têm respostas diferentes em 10/2026 emp2/3/4. O corte de 25/11 manda recalcular a 10 pela L-113, mandar o devido ao DP e preservar a proteção da 09. Implantar o cadastro com o passado anterior a 09/2026 e a 10, testar/medir o impacto 1.134 chamados e 620 colaboradores, trocar as famílias sem pouso parcial, e aplicar o cadastro pela tela com trilha. O efeito em outros universos é [nao verificado]. `app/docs/BACKLOG.md:2415`, `app/docs/CORTES.json:1879`, `app/docs/RELATO.md:4275,4303`, `app/docs/LEIS.md:155–156`, `app/docs/PROMPTS.md:2967,2970`.
- Preserve a pergunta de K9 sobre holerite publicado como proteção da célula por colaborador. Seu enumerador precisa incluir as triplas cujo único fato de pagamento seja o cadastro para que a nova entrada seja consultada. preserve o arquivo e a vigência pelo K6 onde o consumidor precisa de TXT/hash. `app/folha/export.py:661–733`, `app/ponto/management/commands/gerar_celulas.py:170–182`.
- FURO4 já tem lei: falta congelada no TXT de guardada e aviso DP com dois números ao criar/aprovar ausência em entregue. O TXT atual lê a ausência vigente e o vigia classifica a célula atual. `app/docs/PROMPTS.md:3341`, `app/docs/BACKLOG.md:2415`, `app/folha/export.py:169–185,844,1129`, `app/folha/services/vigia_txt.py:225–244`.
- Revogação sem substituto dá falsa entrega por K6, mas a propriedade `e_vigente` seleciona o mais recente mesmo revogado. As telas e Haiku expõem esse rótulo. O comando de regenerar seleciona o anterior pela propriedade e recusa quando o K6 retorna `export_id=None`. Quando um novo válido existe, K6 lê o novo e o antigo mantém a trilha e a cópia. `app/folha/export.py:693–699`, `app/folha/models.py:121–170,192–225`, `app/folha/views.py:474,569–572`, `app/folha/haiku_export.py:65–75`, `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129`.

Se a retirada da tupla eliminar a própria fonte da proteção seletiva, a pergunta residual é de onde ler o escopo dessa proteção. A L-113 x DINHEIRO 2 manda preservar a seleção, a decisão posterior exclui 10 e o BACKLOG manda retirar a tupla manual. O conjunto de competências pagas sozinho não distingue as três regras. `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:2967`, `app/docs/BACKLOG.md:2415`.

## 03/12 13:00 · sessao 7ee1c53f4b18 · - · - · origem=Ronald (tmux)

O corte de pagamento está em `app/docs/BACKLOG.md:2415`. O juiz deve consultar o K6, `competencia_entregue`, e a marca efetiva do cadastro por empresa, mês e ano. O K6 consulta a última exportação pela ordem `(gerado_em, pk)` e exige `invalidada_em IS NULL`. A revogação da última sem substituta deixa a competência sem entrega, ainda que haja versões anteriores. `app/folha/export.py:661–699` `app/folha/models.py:192–226`

- `marcos_da_competencia['paga']` hoje consulta holerite de lote publicado, por `empresa_folha` ou pela empresa do cadastro como fallback. `['exportada']` já consulta K6. `['aprovada']` consulta `FechamentoMensal.status` aprovado/exportado. O status individual tem `aberto`, `aprovado` e `exportado`; a tranca K4/K7 consulta `PeriodoFechado.reaberto_em IS NULL`. `app/ponto/services/fechamento.py:1591–1607,1648–1685` `app/ponto/models.py:401–413`
- K9 combina K6 com holerite publicado do próprio colaborador. A condição do holerite tem corte próprio, referente ao papel que chegou à pessoa, e deve continuar distinta da resposta de pagamento. `app/folha/export.py:702–733` `app/core/juizes.py:341–360`
- A guarda de dinheiro combina a tupla manual `(9, 2026)` com K6. A L-113 permite recálculo de exportadas fora da guarda e o corte de 25/11 trata 10/2026 paga fora, sem TXT, pela L-113 e lista ao DP. O precedente de ampliar a guarda a todas as exportadas foi superado. `app/ponto/services/fechamento.py:37–51,1688–1700` `app/docs/LEIS.md:155–156` `app/docs/PROMPTS.md:2967` `app/docs/RELATO.md:1079`

Não localizei model, campo ou tela de pagamento externo. Os pontos consultados de admin são `app/folha/admin.py:1–2` e `app/ponto/admin.py:1–48`. A busca lexical por `competencia_ja_paga` e pagamento externo no código retornou somente comentários sobre o fato. `app/ponto/services/fechamento.py:585` `app/ponto/services/cartorio.py:298–313` `app/ponto/management/commands/passivo_disputa_retro.py:34–38`

O corte requer cadastro por tripla, migration, tela admin que permita marcar e desfazer pela mesma porta, trilha de usuário, antes, depois e motivo. A trilha pode usar a infraestrutura existente. A carga abrange competências anteriores a 09/2026 de todas as empresas, e o pouso prevê a marcação de 10/2026 das empresas 2, 3 e 4 na tela. `app/docs/BACKLOG.md:2415` `app/docs/CORTES.md:577` `app/docs/LEIS.md:64–65` `app/core/models.py:285–307` `app/core/observ.py:94–106,137–141`

Casos pela regra, em fixtures:

| Cadastro e competência | Resultado do leitor |
|---|---|
| Emp2, 09/2026, TXT vigente, sem marca e sem holerite | Paga. `app/docs/BACKLOG.md:2415` `app/folha/tests/test_k6_competencia_entregue.py:65–70` |
| Emp2, 10/2026, marca efetiva e sem TXT | Paga; K6 responde sem entrega. Desfeita a marca, deixa de ser paga se continuar sem TXT. `app/docs/CORTES.md:577` `app/folha/export.py:693–699` |
| Emp2, 11/2026, sem marca nem TXT, FM aprovado ou holerite isolado | Paga = falso; aprovação e holerite são fatos distintos. `app/docs/BACKLOG.md:2415` `app/ponto/services/fechamento.py:1663–1670` |
| Emp2, 09/2026, último TXT revogado sem marca; depois nova exportação vigente | Paga = falso após revogar, verdadeiro com a substituta. Com marca externa efetiva, a revogação não muda o resultado de paga. `app/docs/BACKLOG.md:2415` `app/folha/tests/test_k6_competencia_entregue.py:72–91` |
| Pergunta ressuscitada cujo dia é pago fora ou entregue, comparada à de competência aberta | Primeiro caso vai à lista textual do DP; segundo fica com o admin, que pode resolver ou cobrar. `app/docs/CORTES.md:594` |

Censo adicional de consumidores que podem confundir entrega com pagamento: autorização de HE consulta K6 para disparar Pauta DP. A pauta pago × devido recusa sem K6 como aberta e usa FM gravado como pago, portanto não prova o valor externo. O passivo validado consulta K6 para decidir REGEN e Pauta DP. `app/ponto/services/autorizacao_he_periodo.py:113–118,286–296` `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–141` `app/chamados/services/passivo_validado.py:121–134,405–410,479–506`

A confirmação criptográfica do SHA ficou `[nao verificado]`: a pasta fornecida não possui metadados Git acessíveis.

## 03/12 12:58 · sessao ccc23ffe54f7 · FIO-DUP · construtor · origem=Code

**RESUMO — Retirada a única entrada pedida. O selo deu rc 1 com a linha e rc 0 após a retirada.** `app/core/tests/testes_sem_relogio.txt:90`, `app/core/tests/test_selo_teste_sem_relogio.py:72`

| item | sitio | RED | rc |
|---|---|---|---|
| Selo com a entrada | `app/core/tests/test_selo_teste_sem_relogio.py:74` | Mutante: manter a linha removida. Só `test_a_lista_so_encolhe` falhou e apontou a entrada obsoleta. | 1 |
| Selo após a retirada | `app/core/tests/test_selo_teste_sem_relogio.py:66` | Os três testes passaram. | 0 |
| `chamados.tests.test_fio_disputa_resolvido` | `app/chamados/tests/test_fio_disputa_resolvido.py:23` | Execução depende de banco. | [nao verificado] |

Os dois retornos do selo vieram das asserções originais, executadas com `unittest.TestCase` em memória porque o Django estava indisponível. O selo verifica a entrada individual e o placar também lê o arquivo para contar as entradas. `app/core/tests/test_selo_teste_sem_relogio.py:18`, `app/core/tests/test_selo_teste_sem_relogio.py:62`, `bin/placar_code.sh:458`

```text
OBRA: FIO-DUP

Retira a entrada obsoleta de test_fio_disputa_resolvido da lista de testes sem relógio. [nao verificado]

LEI-AKITA (origem=app/core/tests/testes_sem_relogio.txt:90, testemunha=core/tests/test_selo_teste_sem_relogio.py, RED=test_a_lista_so_encolhe, quem-mais-le=so o selo, juizes novos=0, padrao=n/a (instrumento))
```

## 03/12 12:57 · sessao c71b1004b153 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

RESUMO — c7 aplicada em três arquivos de teste. As 18 ocorrências de fixtures e do selo passaram localmente. O col476 publicou o Plano de Folgas na projeção em memória. Os quatro testes com banco e o `--only` completo ficam [nao verificado]. (`test_e3_degrau_dono_e_porta.py:365,636,757`, `test_retrato_por_que_por_dia.py:565–674`, `test_raiz_disputa_col476.py:119–148`) [nao verificado]

| item | sitio | antes | depois | rc |
|---|---|---|---|---|
| Fixtures C | `test_e3_degrau_dono_e_porta.py:365,636,757` | Nove `AttributeError` por falta de `_cels` | Três adições de `_cels={}`. Os seis métodos que cobrem as nove ocorrências passaram. | `1 → 0` |
| Col476 B | `test_raiz_disputa_col476.py:119–148,198–270` | `nada`, sem porta | `admin / porta_acao / plano_folgas` para 25/10, com as asserções FD preservadas. | Projeção `0`; clique e POST [nao verificado] |
| Selo AST B | `test_retrato_por_que_por_dia.py:565–674,1050–1061,1088–1095` | `motivo` caía em `FORMA NAO RESOLVIDA` | O scanner segue a atribuição e os retornos textuais do helper. A fonte real emite `sem_celula` e os sete códigos do modelo. Os 57 testes extraídos passaram. | `1 → 0` | [nao verificado]
| RED novo | `test_retrato_por_que_por_dia.py:1178–1194` | O scanner antigo rejeita a atribuição válida. | O teste exige `SEM ROTULO` para o literal novo e `FORMA NAO RESOLVIDA` para o retorno computado. O mutante que lê apenas o último `return` omite o literal e derruba o teste. | RED `1`, GREEN `0`, MUT `1` | [nao verificado]
| MORDE | `test_retrato_por_que_por_dia.py:547–552,1103–1125,1178–1363,1392–1395,1443–1447,1478–1485` | Mutações definidas pelos controles | Os 42 controles passaram. As sondas com as mutações em memória reprovaram nas asserções correspondentes. | Controles `0`, mutantes `1` |
| RED_base `90cc0adb0` | `test_os6_fio_unico_sem_banco.py:157–162,173–198` | Produção c5 com os testes da cópia c7 | Quatro falhas de asserção em três métodos, cobrindo o fio em duas datas, o bloqueio e o destino legado. | `1` em memória |

Reproduzi em memória cinco mutações da c6, todas com `rc 1` no alvo:

| item | sitio | antes | depois | rc |
|---|---|---|---|---|
| Fio único | `tarefa_do_dia.py:774–782`, `test_os6_fio_unico_sem_banco.py:159` | Publicação administrativa | Suprimir a publicação devolve `colab` e `nada` onde se espera `admin`. | `1` |
| Seletor da indefinida | `portas_retencao.py:49–52`, `test_os6_fio_unico_sem_banco.py:159` | Seletor da tela | Trocar o seletor por `True` provoca as mesmas duas falhas. | `1` |
| Escritor | `cartorio.py:1908–1911`, `test_os6_lastro_sem_banco.py:39` | Ata com `[41, 42]` | Suprimir a gravação retira `chamados_acusadores` da ata. | `1` |
| Propagador | `export.py:1410–1413`, `test_os6_lastro_sem_banco.py:62` | Dia retido com `(41, 42)` | Forçar `()` elimina os IDs da saída. | `1` |
| Legado | `portas_retencao.py:251–257`, `test_os6_fio_unico_sem_banco.py:194–198` | Link de ausência para o colaborador da linha | Esvaziar os destinos gravados faz a sonda receber “Validar no fio” em vez de “Conferir ausência”. | `1` |

A execução de `manage.py test` parou no import de `django.core`, com `rc 1`. O recorte de cópia por `suite.sh --only` usa `ssh`. O GREEN integral e a certificação pelo Code e pelo opus ficam [nao verificado]. (`manage.py:9–16`, `bin/suite.sh:320–329`)

```text
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO

Alinha as fixtures e o selo de rótulos ao fio publicado pela tarefa do dia [nao verificado]

LEI-AKITA (origem=chamados/services/tarefa_do_dia.py:774–782, testemunha=folha/tests/test_raiz_disputa_col476.py:119–148 e folha/tests/test_retrato_por_que_por_dia.py:1178–1194, RED=scanner anterior e mutante que lê apenas o último retorno rc 1 em memória e RED_base 90cc0adb0 rc 1 em memória, quem-mais-le=folha/fora_da_folha.py:70–83 e chamados/services/vigia_fio.py:391, juizes novos=0, padrao=juiz unico)
```

## 03/12 12:49 · sessao 33ae9c512174 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

RESUMO (A=0 B=13 C=9) — 22 ocorrências no GREEN, contando cada subteste caído. `placar.txt:31`, `GREEN_c6.log:32–688`.

**C.** Os nove erros vêm de três fixtures sem banco que chamam `tarefa` com um `SimpleNamespace` sem `_cels`. A carga real inicializa esse atributo, e a c6 o lê para localizar a célula do dia. A correção é acrescentar `_cels={}` às três fixtures, que simulam dias sem célula. `test_e3_degrau_dono_e_porta.py:363–369,634–639,755–760`, `tarefa_do_dia.py:565–566,774–779`, `turnos.py:3062–3073`.

**B, col476.** O dublê de `relavra` sempre publica `fio='nada'`, `rota=None` e `acao=None`. Pela c6, essa entrada dá `sem_acao_disponivel` para o dia passado. Para testar o Plano de Folgas, o dublê deve publicar a saída da tarefa para a célula indefinida 6×1: `fio='admin'`, `rota='porta_acao'`, `acao='plano_folgas'`. A asserção do balde exige `admin`, e a do botão exige `escala:plano_folgas` para o dia retido. `test_raiz_disputa_col476.py:96–102,119–147`, `fora_da_folha.py:70–91`, `retrato_folha.py:230–231,523–530`, `tarefa_do_dia.py:774–782`, `portas_retencao.py:14–30,49–52,117–121,164–167`.

**B, selo AST.** O scanner reconhece o literal e a concatenação inline. A c6 agora atribui `motivo_do_veredito_retido(c, protestos)` a `motivo` e passa essa variável a `_retem`. A correção comum é resolver essa atribuição no AST, seguir o retorno textual do helper e expandir `CelulaDia.VEREDITOS_ACUSAM`, preservando o diagnóstico para formas desconhecidas. O conjunto esperado tem oito códigos: `sem_celula` e os sete `espelho_…`. `test_retrato_por_que_por_dia.py:565–601,977–988,1015–1022`, `export.py:1355–1374,1422–1431`, `escala/models.py:1780–1781`.

| Teste | Classe | Sítio | Correção | [nao verificado]
|---|---|---|---|
| `test_M8_lote_so_sem_dono_uma_chamada_por_colab_memo_e_agora` | C | Fixture em `test_e3_degrau_dono_e_porta.py:634–639`. `AttributeError` em `GREEN_c6.log:43–49`. | Acrescentar `_cels={}` ao dublê do lote. |
| `test_tarefa_publica_o_app_pelas_pendentes_da_carga` | C | Fixture em `test_e3_degrau_dono_e_porta.py:363–369`. `AttributeError` em `GREEN_c6.log:63–69`. | Acrescentar `_cels={}` ao dublê das pendentes. |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=False`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:79–88`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=True`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:98–107`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_falha_capturada_da_folha_nao_vira_negativa_certa` | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:121–130`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_falha_real_do_contexto_e_None_e_tarefa_nao_sei` | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:144–153`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_oferta_sim_nao_e_desconhecida_sao_tres_respostas` (`oferta=True`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:163–172`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_oferta_sim_nao_e_desconhecida_sao_tres_respostas` (`oferta=False`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:182–191`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_oferta_sim_nao_e_desconhecida_sao_tres_respostas` (`oferta=None`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:201–210`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_RED_col476_admin_lanca_fd_pelo_controle_oferecido_pelo_retrato` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,223`. `GREEN_c6.log:231–246`. | Publicar `admin / porta_acao / plano_folgas` na tarefa do dublê para alcançar a verificação do controle FD. |
| `test_controle_col476_competencia_anterior_recusa_o_lote_e_conserva_a_prova` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,179,241`. `GREEN_c6.log:269–287`. | Publicar `admin / porta_acao / plano_folgas` para alcançar a asserção de recusa do lote em `test_raiz_disputa_col476.py:242–246`. |
| `test_controle_col476_lote_corrente_remove_a_causa_das_quatro_vivas` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,179,232`. `GREEN_c6.log:304–322`. | Publicar `admin / porta_acao / plano_folgas` para alcançar a asserção de gravação de FD em `test_raiz_disputa_col476.py:232–234`. |
| `test_dp_padrao_abre_o_plano_mas_nao_pode_editar_escalas` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,259`. `GREEN_c6.log:339–354`. | Publicar `admin / porta_acao / plano_folgas` para alcançar as asserções de acesso e permissão em `test_raiz_disputa_col476.py:260–266`. |
| `test_MORDE_codigo_faltante_e_NOMEADO` | B | `assertIn` em `test_retrato_por_que_por_dia.py:1031–1032`. `GREEN_c6.log:371–380`. | Resolver a emissão pelo helper. Ao tirar `espelho_cobrado` do mapa, o diagnóstico esperado é `SEM ROTULO: espelho_cobrado`. |
| `test_MORDE_rotulo_cru` | B | `assertIn` em `test_retrato_por_que_por_dia.py:1050–1052`. `GREEN_c6.log:394–403`. | Resolver `espelho_furo` como código emitido. Com o rótulo adulterado, o esperado é `ROTULO CRU OU VAZIO: espelho_furo -> 'espelho_furo'`. |
| `test_RED_todo_codigo_emitido_tem_rotulo_no_mapa_de_export` | B | `assertEqual([], _problemas(...))` em `test_retrato_por_que_por_dia.py:1003–1005`. `GREEN_c6.log:417–446`. | Resolver o helper e comparar os oito códigos emitidos com o mapa real. Esperado `[]`. |
| `test_a_varredura_real_NAO_e_vazia` | B | `assertEqual([], _nr)` em `test_retrato_por_que_por_dia.py:1018–1022`. `GREEN_c6.log:461–484`. | Resolver a chamada com `motivo`. Esperados `_nr == []` e `_cod` com os oito códigos. |
| `test_o_selo_FICA_verde_com_mapa_completo` | B | `assertEqual([], _problemas(...))` em `test_retrato_por_que_por_dia.py:1024–1028`. `GREEN_c6.log:497–519`. | Fazer `_falso()` receber os oito códigos da fonte real. Esperado `[]`. |
| `test_MORDE_dicionario_literal` | B | `assertEqual([2], ...)` em `test_retrato_por_que_por_dia.py:1302–1304`. `GREEN_c6.log:533–557`. | Repor `espelho_furo` no conjunto que alimenta a busca. Esperado `[2]` para o literal na linha 2. |
| `test_MORDE_informativo_que_fabrica_linha` | B | Controle com retorno vazio em `test_retrato_por_que_por_dia.py:1268–1272`. `GREEN_c6.log:571–599`. | Completar `_mapa()` via scanner. Esperado `[]` para o retorno vazio e `FORMA NAO RESOLVIDA` para a linha fabricada. |
| `test_MORDE_nonlocal_aninhado_religa_o_parametro_DENTRO_do_retem` | B | Controle com `lambda motivo` em `test_retrato_por_que_por_dia.py:1254–1259`. `GREEN_c6.log:613–641`. | Completar `_mapa()` via scanner. Esperado `[]` para o `lambda` e `FORMA NAO RESOLVIDA` para a religação por `nonlocal`. |
| `test_o_molde_e_VERDE_antivacuidade` | B | `assertEqual([], _problemas(_PRODUTOR_MOLDE, self._mapa()))` em `test_retrato_por_que_por_dia.py:1090–1103`. `GREEN_c6.log:655–683`. | Fazer `_mapa()` cobrir os oito códigos que o molde emite. Esperado `[]`. |

**Mutantes.** Sim, os cinco produziram falhas novas no módulo indicado por `deve_cair`. Comparando os resultados por teste e parâmetros de subteste, cada MUT também repetiu as 22 ocorrências do GREEN. O `roda.sh` imprime a anotação `deve_cair` antes do bloco do respectivo mutante, por isso a associação vem de `mut.json`. `placar.txt:31–224`, `roda.sh:9,16–20`, `mut.json:4–36`. [nao verificado]

| Mutante | Ocorrências novas | Falha no alvo de `deve_cair` |
|---|---:|---|
| `MUT_FIO_UNICO_SUPRIME` | 27 | O teste do fio único recebeu `colab` em 10/11 e `nada` em 25/10, ambos onde exigia `admin`. `mut.json:4–8`, `placar.txt:55,103–104`, `MUT_FIO_UNICO_SUPRIME.log:1599–1645`. | [nao verificado]
| `MUT_TABELA_SEM_SELETOR_INDEFINIDA` | 20 | Sem o seletor de `espelho_indefinida`, o mesmo teste recebeu `colab` em 10/11 e `nada` em 25/10, ambos onde exigia `admin`. `mut.json:11–15`, `placar.txt:106,147–148`, `MUT_TABELA_SEM_SELETOR_INDEFINIDA.log:1308–1354`. | [nao verificado]
| `MUT_ESCRITOR_SEM_ACUSADORES` | 1 | `test_cartorio_lavra_ids_dos_chamados_que_protestaram` recebeu a ata sem `chamados_acusadores: [41, 42]`. `mut.json:18–22`, `placar.txt:150,173`, `MUT_ESCRITOR_SEM_ACUSADORES.log:688–713`. |
| `MUT_PROPAGADOR_VAZIO` | 1 | `test_export_propaga_ids_da_ata_para_os_dias_retidos` recebeu `()` no dia retido, com `(41, 42)` esperado. `mut.json:25–29`, `placar.txt:175,198`, `MUT_PROPAGADOR_VAZIO.log:688–721`. |
| `MUT_LEGADO_SEM_DESTINOS` | 2 | `test_retrato_gravado_com_id_historico_filtra_pelo_colab_DA_LINHA` recebeu o modal de chamados em vez da lista de ausências filtrada pelo colaborador da linha e pelo dia. `mut.json:32–36`, `placar.txt:200,223–224`, `MUT_LEGADO_SEM_DESTINOS.log:689–729`. |

A execução com as correções propostas e o resultado dos cliques e POSTs após `plano_oferecido` ficam [nao verificado].

## 03/12 12:42 · sessao ca72eca70f0e · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

APROVA

**(a) Os itens 1–3 estão fechados.** Na verificação em memória, removi uma condição por vez. Em cada cenário, o original deixou a trilha vazia e a remoção produziu `RESERVADO` e `LANCADO`, o que reprova o `_rastro` do caso. As âncoras abaixo conferem com o laudo. [bin/tests/test_acorda.sh:90](/home/ronald/codex_ws/82d263629f215d8fb69fba08465091a8a147d891/bin/tests/test_acorda.sh:90) · `bin/acorda.py:83–91`

| Item | Caso / mutante correspondente | Âncora conferida |
|---|---|---|
| 1 | Caso 9 / M9, rejeita `estado: aberta` | `bin/acorda.py:29–30` · `bin/tests/test_acorda.sh:427` |
| 1 | Caso 10 / M10, rejeita `quem: sessao` | `bin/acorda.py:29–30` · `bin/tests/test_acorda.sh:444` |
| 1 | Caso 11 / M11, rejeita `estado` duplicado | `bin/acorda.py:26–27` · `bin/tests/test_acorda.sh:461` |
| 2 | Caso 12 / M12, roda `_passa` com a pausa presente | `bin/acorda.py:55–56` · `bin/tests/test_acorda.sh:481` |
| 3 | Caso 13 / M13, rejeita `r.rc` já presente na etapa de destino | `bin/acorda.py:38`, lado `lexists` · `bin/tests/test_acorda.sh:502` |
| 3 | Caso 14 / M14, rejeita a mesma etapa. O teste mascara só a consulta ao recibo para isolar a igualdade dos diretórios. | `bin/acorda.py:38`, lado `rc.parent == lanca.parent` · `bin/tests/test_acorda.sh:519–548` |
| 3 | Caso 15 / M15, rejeita `lanca.sh` que é symlink | `bin/acorda.py:16`, condição `p.resolve() == p` · `bin/tests/test_acorda.sh:552` |

Os sete `rc=1` e a inteira com `18716 OK` são os resultados informados. A edição exata aplicada a cada mutante do placar e os resultados dos logs ficam [nao verificado]. O selo completo cria e remove arquivos temporários, por isso a conferência foi em memória. `bin/tests/test_acorda.sh:10–11`

**(b) As ressalvas do item 5 seguem iguais.** Erro de decodificação ou trilha curta pode encerrar o vigia. A reserva sem lançamento continua impedindo nova tentativa para o mesmo `rc` ou lançador. O vigia ainda decide pelo estado declarado no `PROXIMO.md`. A volta só acrescentou testes. O destino efetivo do erro em `observador.log` fica [nao verificado]. `bin/acorda.py:19–30,38–41,62–82,103–108` · `bin/tests/test_acorda.sh:426–581`

**(c) O item 4 segue contestável e, sozinho, não reprova.** O vigia executa o `lanca.sh` de um plano aceito, e `quem: pista` é um campo desse plano. A cerca de pista fica em `suite.sh`. O diff não remove trava de merge ou deploy. `bin/acorda.py:29–41,85–89` · `bin/suite.sh:348–360,527–530` · `bin/commit_msg.sh:29–41` · `bin/deploy.sh:293–317`

**(d) O diff inteiro tem zero `except` novo.** Além de `acorda.py` e do selo, o c1 integra a pausa e a geração em `pausar.sh` e os portões de pista em `suite.sh`, dentro da fatia 2. Há também a troca de vocabulário em `PROMPTS.md:3391`. O histórico registra rascunho e RED pelo Codex, com aplicação pela sessão. Os quatro commits têm `padrao=n/a (instrumento)` na linha `LEI-AKITA`. `bin/acorda.py:1–112` · `bin/pausar.sh:33–40,51,74–79` · `bin/suite.sh:348–360,385–388,464,527–530` · `bin/tests/test_acorda.sh:1–581` · `app/docs/PROMPTS.md:3391,3402` · mensagens Git `8e3fde286:3–5,17`, `99747e9ec:3–4,9`, `f3eec50ef:8` e `82d263629:5–9`

**(e) Há dependência de tempo decorrido.** Os casos usam `SECONDS`, `sleep` e `timeout`. Hora e data ficam fora das comparações. Os casos 9–15 usam dados e gravam resultados na árvore temporária, sem rede. Os acessos externos são a leitura dos scripts sob `$R` e o uso de ferramentas do host. `bin/tests/test_acorda.sh:5–13,26–63,90–98,484–495,525–539` · `bin/pausar.sh:62,83,90`

## 03/12 12:37 · sessao 49ee2218049a · PISTA3-CHROMIUM-SAI · leitura · origem=Code

RESUMO — Li os arquivos com `git -C /home/ronald/wt-codex-pista3-chromium-sai-175520 show "64856890c:$arquivo"`. `fonte.count(antes)` retornou `1, 1, 1, 1, 1, 1, 1` na ordem do JSON. As seis variantes `.py` passaram em `compile(mutado, arquivo, 'exec')` e o JavaScript alterado passou na verificação de sintaxe em V8. Com dublês, a inspeção de `TMPDIR` detectou o mutante, mas o teste indicado passou nas duas versões. O mutante de recarga emitiu a parcial e preservou o veredito terminal simulado. As quedas na suíte real ficam [nao verificado]. Sítios na ordem do JSON: `smoke_feriado_chromium_sonda.js:171`, `test_smoke_clique_feriado_vira_trabalho.py:403`, `test_smoke_clique_feriado_vira_trabalho.py:190`, `test_smoke_clique_ausencia_efeito.py:35`, `test_smoke_feriado_chromium.py:41`, `test_smoke_feriado_chromium.py:362`, `test_smoke_feriado_chromium.py:205`. Testes na mesma ordem: `test_smoke_feriado_chromium.py:78`, `test_smoke_clique_feriado_vira_trabalho.py:620`, `test_smoke_clique_feriado_vira_trabalho.py:623`, `test_smoke_clique_ausencia_efeito.py:172`, `test_smoke_feriado_chromium.py:127`, `test_smoke_feriado_chromium.py:345`, `test_smoke_feriado_chromium.py:194`.

```json
{
  "mutantes": [
    {
      "nome": "Fechamento CDP",
      "arquivo": "app/core/tests/smoke_feriado_chromium_sonda.js",
      "antes": "      if (medicaoValida && !canal.erro && !pendentes.size && sessao !== undefined) {\n        const evento = new Promise((resolve, reject) => { desanexo = {resolve, reject}; });\n        const resposta = comando('Target.detachFromTarget', {sessionId: sessao});\n        await Promise.all([resposta, evento]).then(undefined, erro => falha(erro, 'Target.detachFromTarget'));\n        desanexo = undefined;\n      }\n      return sinalizaFilho();",
      "depois": "      return sinalizaFilho();",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_desanexo_aguarda_resposta_e_evento_da_sessao_medida"
    },
    {
      "nome": "Drawer sem espaço",
      "arquivo": "app/core/tests/test_smoke_clique_feriado_vira_trabalho.py",
      "antes": "    if (alturaCurta !== 'sem espaço') return 'O clique não abriu um painel visível';\n    registra('medição concluída');\n    return;",
      "depois": "    if (alturaCurta !== 'sem espaço') return 'O clique não abriu um painel visível';\n    return;",
      "deve_cair": "core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas"
    },
    {
      "nome": "Histórico HTMX",
      "arquivo": "app/core/tests/test_smoke_clique_feriado_vira_trabalho.py",
      "antes": "  async function restaura(direcao) {\n    const executouScript = new Promise(resolve => {\n      function carregou(evento) {\n        if (!evento.target.matches?.(seletorScript)) return;\n        document.removeEventListener('load', carregou, true);\n        resolve();\n      }\n      document.addEventListener('load', carregou, true);\n    });\n    const restaurou = pedeAcao('restauraHistorico', direcao).then(conteudo => {\n      if (typeof conteudo !== 'string') throw new Error('Histórico HTMX sem snapshot no cache');\n      return conteudo;\n    });\n    const [conteudo] = await Promise.all([restaurou, executouScript]);\n    const snapshot = document.createElement('template');\n    snapshot.innerHTML = conteudo;",
      "depois": "  async function restaura(direcao) {\n    const restaurou = new Promise(resolve => {\n      document.addEventListener('htmx:historyRestore', resolve, {once: true});\n    });\n    const executouScript = new Promise(resolve => {\n      function carregou(evento) {\n        if (!evento.target.matches?.(seletorScript)) return;\n        document.removeEventListener('load', carregou, true);\n        resolve();\n      }\n      document.addEventListener('load', carregou, true);\n    });\n    history[direcao]();\n    const [evento] = await Promise.all([restaurou, executouScript]);\n    const snapshot = document.createElement('template');\n    snapshot.innerHTML = evento.detail.item.content;",
      "deve_cair": "core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_historico_htmx_do_feriado_e_de_inverter_retratar"
    },
    {
      "nome": "Recarga de ausência",
      "arquivo": "app/core/tests/test_smoke_clique_ausencia_efeito.py",
      "antes": "  const mede = () => window.smokeRegistra(JSON.stringify({\n    pronto: true,\n    etapa: 'lista recarregada',\n    inicio: JSON.parse(sessionStorage.getItem('ausencia-smoke-inicio')),\n    url: location.pathname + location.search,\n    efeito: efeito(),\n    chips: [...document.querySelectorAll('.chip-efeito strong')].map(el => Number(el.textContent)),\n    aprovadas: Number(document.querySelector('.status-card.aprovada:not(.chip-efeito) strong').textContent),\n    chipAtivo: document.querySelector('.chip-efeito.ativo')?.textContent.trim().split(/\\s+/)[0] ?? null,\n    vazia: document.querySelector('[data-key=\"ausencias\"] tbody').textContent.includes('Nenhuma ausência encontrada.'),\n    painelAberto: painelAberto(),\n    tipoNoPainel: form()?.elements.tipo.value ?? null,\n  }));\n\n  function aguardaFormulario() {\n    if (form()) return Promise.resolve(form());\n    return new Promise(resolve => {\n      const observa = new MutationObserver(() => {\n        if (form()) { observa.disconnect(); resolve(form()); }\n      });\n      observa.observe(document.getElementById('drawer-geral-corpo'), {childList: true, subtree: true});\n    });\n  }\n\n  window.addEventListener('load', async () => {\n    if (!dados.post) {\n      if (painelAberto()) await aguardaFormulario();\n      mede();\n      return;\n    }\n\n    // O documento inicial está em /p.html no servidor virtual do smoke.\n    history.replaceState(history.state, '', dados.url);\n    const fetchReal = window.fetch;\n    window.fetch = (url, opcoes) => {\n      const rota = new URL(url, location.href).pathname;\n      if (rota === dados.painel) return Promise.resolve(new Response(dados.htmlPainel));\n      if (rota === dados.editar && opcoes?.method === 'POST') {\n        sessionStorage.setItem('ausencia-smoke-inicio', JSON.stringify({\n          efeito: efeito(), tipo: opcoes.body.get('tipo'), data: opcoes.body.get('data'),\n          hx: opcoes.headers['HX-Request'],\n        }));\n        return Promise.resolve(new Response(null, {\n          status: 204, headers: {'HX-Trigger': dados.post},\n        }));\n      }\n      return fetchReal(url, opcoes);\n    };\n    linha().click();\n    const formulario = await aguardaFormulario();\n    formulario.elements.tipo.value = 'falta';\n    formulario.querySelector('button[type=\"submit\"]').click();",
      "depois": "  const mede = () => window.smokeRegistra(JSON.stringify({\n    pronto: !dados.post,\n    etapa: dados.post ? 'aguardando o GET após o clique' : 'lista recarregada',\n    inicio: JSON.parse(sessionStorage.getItem('ausencia-smoke-inicio')),\n    url: location.pathname + location.search,\n    efeito: efeito(),\n    chips: [...document.querySelectorAll('.chip-efeito strong')].map(el => Number(el.textContent)),\n    aprovadas: Number(document.querySelector('.status-card.aprovada:not(.chip-efeito) strong').textContent),\n    chipAtivo: document.querySelector('.chip-efeito.ativo')?.textContent.trim().split(/\\s+/)[0] ?? null,\n    vazia: document.querySelector('[data-key=\"ausencias\"] tbody').textContent.includes('Nenhuma ausência encontrada.'),\n    painelAberto: painelAberto(),\n    tipoNoPainel: form()?.elements.tipo.value ?? null,\n  }));\n\n  function aguardaFormulario() {\n    if (form()) return Promise.resolve(form());\n    return new Promise(resolve => {\n      const observa = new MutationObserver(() => {\n        if (form()) { observa.disconnect(); resolve(form()); }\n      });\n      observa.observe(document.getElementById('drawer-geral-corpo'), {childList: true, subtree: true});\n    });\n  }\n\n  window.addEventListener('load', async () => {\n    if (!dados.post) {\n      if (painelAberto()) await aguardaFormulario();\n      mede();\n      return;\n    }\n\n    // O documento inicial está em /p.html no servidor virtual do smoke.\n    history.replaceState(history.state, '', dados.url);\n    const fetchReal = window.fetch;\n    window.fetch = (url, opcoes) => {\n      const rota = new URL(url, location.href).pathname;\n      if (rota === dados.painel) return Promise.resolve(new Response(dados.htmlPainel));\n      if (rota === dados.editar && opcoes?.method === 'POST') {\n        sessionStorage.setItem('ausencia-smoke-inicio', JSON.stringify({\n          efeito: efeito(), tipo: opcoes.body.get('tipo'), data: opcoes.body.get('data'),\n          hx: opcoes.headers['HX-Request'],\n        }));\n        return Promise.resolve(new Response(null, {\n          status: 204, headers: {'HX-Trigger': dados.post},\n        }));\n      }\n      return fetchReal(url, opcoes);\n    };\n    linha().click();\n    const formulario = await aguardaFormulario();\n    formulario.elements.tipo.value = 'falta';\n    formulario.querySelector('button[type=\"submit\"]').click();\n    // Guarda o estado antigo como diagnóstico do caso em que o clique não recarrega.\n    await Promise.resolve();\n    mede();",
      "deve_cair": "core.tests.test_smoke_clique_ausencia_efeito.SmokeCliqueAusenciaEfeitoTest.test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel"
    },
    {
      "nome": "Temporário do Chromium",
      "arquivo": "app/core/tests/test_smoke_feriado_chromium.py",
      "antes": "                perfil = recursos.enter_context(TemporaryDirectory(dir='/tmp'))\n            if cenario == 'normal':\n                self.assertIsNotNone(CHROMIUM, 'Chromium é obrigatório para executar o documento servido')\n                ambiente.update(SMOKE_CDP_CHROMIUM=CHROMIUM, SMOKE_CDP_PERFIL=perfil,\n                                XDG_CONFIG_HOME=perfil, XDG_CACHE_HOME=perfil, TMPDIR=perfil)",
      "depois": "                perfil = recursos.enter_context(TemporaryDirectory(dir=LANCADOR.parents[2]))\n            if cenario == 'normal':\n                self.assertIsNotNone(CHROMIUM, 'Chromium é obrigatório para executar o documento servido')\n                ambiente.update(SMOKE_CDP_CHROMIUM=CHROMIUM, SMOKE_CDP_PERFIL=perfil,\n                                XDG_CONFIG_HOME=perfil, XDG_CACHE_HOME=perfil, TMPDIR=str(LANCADOR.parents[2]))",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_normal_publica_a_medicao_do_html_atendido"
    },
    {
      "nome": "Dublê Node",
      "arquivo": "app/core/tests/test_smoke_feriado_chromium.py",
      "antes": "                            document: {addEventListener, removeEventListener, getElementById: id => id === 'calendario-container' ? null : ({",
      "depois": "                            document: {addEventListener, removeEventListener, getElementById: id => ({",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_ponte_do_feriado_abre_e_fecha_o_drawer_para_as_duas_acoes"
    },
    {
      "nome": "Saída antecipada",
      "arquivo": "app/core/tests/test_smoke_feriado_chromium.py",
      "antes": "        saidas = [evento for evento in self._eventos(processo) if evento['evento'] == 'exit']\n        self.assertEqual(len(saidas), 1, diagnostico)\n        self.assertEqual(saidas[0]['codigo'], 0, diagnostico)\n        self.assertIn('Page.navigate', [pedido['method'] for pedido in saidas[0]['pendentes']], diagnostico)",
      "depois": "        self.assertIn('Chromium encerrou (0)', processo.stderr, diagnostico)",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_saida_zero_antes_de_pronto_reprova_o_instrumento"
    }
  ]
}
```

## 03/12 12:25 · sessao 50477f881b10 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO — Apliquei as sete correções da c12. Nas provas locais com dublês, as sete curas deram rc 0 e os sete mutantes deram rc 1. Os três módulos deram rc 1 antes de carregar os testes, por falta de `django.core`. A inteira e os RED no Chromium real ficam [nao verificado]. [manage.py:11](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/manage.py:11) [nao verificado]

| Classe | Sítio | RED local | Mutante | rc cura / mutante |
|---|---|---|---|---|
| Fechamento CDP | [smoke_feriado_chromium_sonda.js:168](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:168) | O filho simulado devolve `Render process gone.` se receber SIGTERM com a sessão ainda ligada. O teste novo exige a resposta e o evento da sessão medida, nas duas ordens. [test_smoke_feriado_chromium.py:62](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:62) | Pular `Target.detachFromTarget` e sinalizar o filho imediatamente. | 0 / 1 | [nao verificado]
| Drawer sem espaço | [test_smoke_clique_feriado_vira_trabalho.py:401](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:401) | O ramo termina com `abriu=false`, medidas de fechamento e etapa concluída. O cenário que exige abertura ainda devolve o motivo de falha. | Retirar `registra('medição concluída')` antes do `return`. | 0 / 1 |
| Histórico HTMX | [smoke_feriado_chromium_sonda.js:256](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:256) | A ponte entrega a string do cache. Cache miss gera `Histórico HTMX sem snapshot no cache`. [test_smoke_clique_feriado_vira_trabalho.py:190](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:190) | Voltar a ler `evento.detail.item.content` no mundo isolado. | 0 / 1 |
| Recarga de ausência | [test_smoke_clique_ausencia_efeito.py:35](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) | O submit não emite parcial. A recarga simulada entrega `inicio` no veredito terminal. | Recolocar a medição parcial logo após o clique de submit. | 0 / 1 |
| Temporário do Chromium | [test_smoke_feriado_chromium.py:39](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:39) | A chamada direta e a controlada recebem `TMPDIR` no temporário criado em `/tmp`. A prova inspeciona os argumentos e o ambiente, com o subprocesso simulado. | Restaurar o perfil e `TMPDIR` em `app`. | 0 / 1 |
| Dublê Node | [test_smoke_feriado_chromium.py:345](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:345) | As duas ações mantêm as três chamadas da ponte e o veredito `Drawer fechado`. | Devolver um objeto para `calendario-container`, gerando `addEventListener is not a function`. | 0 / 1 |
| Saída antecipada | [test_smoke_feriado_chromium.py:194](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:194) | Com EOF primeiro, o lançador dá rc 1, sem `pronto`, com motivo e evento `exit` de código 0 com `Page.navigate` pendente. | Restaurar a exigência textual `Chromium encerrou (0)` no stderr. | 0 / 1 |

Executei 31 cenários de protocolo em V8 com pipes simulados. Os 31 passaram, incluindo os controles de erro de comando, perda de contexto, crash e saída anormal. A execução integral dos RED c4–c11 fica [nao verificado]. [smoke_feriado_chromium_controlado.js:307](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:307) [nao verificado]

**Módulos.** `core.tests.test_smoke_feriado_chromium`, `core.tests.test_smoke_clique_feriado_vira_trabalho` e `core.tests.test_smoke_clique_ausencia_efeito` deram **rc 1 cada** na tentativa individual via `manage.py test`, por `ModuleNotFoundError: No module named 'django.core'`. A tentativa direta de dois controles via `unittest` também deu rc 1, por falta de `node`. [manage.py:11](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/manage.py:11) [test_smoke_feriado_chromium.py:52](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:52)

```text
PISTA3-CHROMIUM-SAI c12: corrige sete classes do instrumento Chromium

Aguarda o desanexo confirmado da sessão CDP e corrige os vereditos
do drawer, do histórico, da recarga e da saída antecipada. Move
perfil e TMPDIR para /tmp e ajusta o dublê do drawer fechado.

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium_sonda.js:168, testemunha=veredito JSON e eventos CDP, RED=app/core/tests/test_smoke_feriado_chromium.py:78, quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:620 e app/core/tests/test_smoke_clique_ausencia_efeito.py:172, juizes novos=0, padrao=n/a (instrumento)
```

**FILA** — Code roda a suite, confere o motivo de cada RED e aplica os mutantes. Opus verifica a volta c12. [nao verificado] [nao verificado]

## 03/12 12:22 · sessao 7fef3cce1408 · SITUACAO-LEITOR-CRU · construtor · origem=Code

**RESUMO — C7 ajustada nos dois testes. Ambos passaram na cópia e falharam com seus mutantes em memória.** `app/chamados/tests/test_e3_r3_c17_sem_banco.py:193` · `app/chamados/tests/test_selo_f3_celula_soberana.py:86`

| Item | Sítio | RED na c6 | Mutante | rc c6 / c7 / mutante |
|---|---|---|---|---|
| 1 | `test_07_dataset_exige_instante_e_transporta_identico_ao_D4_e_calendario` · `app/chamados/tests/test_e3_r3_c17_sem_banco.py:193` | `NameError` por falta do juiz no namespace. Injetar só o juiz expôs o `TypeError` do dublê que recusava a condição posicional. `6c5cf99ec:app/chamados/tests/test_e3_r3_c17_sem_banco.py:39` e `:216` | Trocar `Colaborador.objects.filter(~esta_desligado(filtro=True))` por `Colaborador.objects.all()` fez o próprio `test_07` falhar na nova asserção da condição negada. `app/relatorios/furos.py:123` · `app/chamados/tests/test_e3_r3_c17_sem_banco.py:227` | **1 / 0 / 1** |
| 2 | `test_so_o_DESLIGADO_sai_do_fio_mudo` · `app/chamados/tests/test_selo_f3_celula_soberana.py:86` | `AssertionError` porque o selo procurava a comparação antiga. `6c5cf99ec:app/chamados/tests/test_selo_f3_celula_soberana.py:93` | Restaurar `if getattr(_colab, 'situacao', '') != 'ativo':` no F1p fez o selo falhar pela ausência de `if esta_desligado(_colab):`. `app/chamados/management/commands/auditar_invariantes_chamados.py:1689` · `app/chamados/tests/test_selo_f3_celula_soberana.py:93` | **1 / 0 / 1** |

Os nove testes do módulo C17 passaram. Além do ajuste do anexo, acrescentei ao `test_07` a verificação da chamada ao juiz e da condição passada ao filtro. O selo F1 usou a fonte real do auditor com dublês locais do Django. Inteira oficial [nao verificado]. `app/chamados/tests/test_e3_r3_c17_sem_banco.py:96` e `:227` · `app/chamados/tests/test_selo_f3_celula_soberana.py:29` e `:82` · `bin/suite.sh:564`

```text
SITUACAO-LEITOR-CRU c7: alinhar os testes de dataset_furos e F1p a esta_desligado [nao verificado]

OBRA: SITUACAO-LEITOR-CRU
LEI-AKITA: origem=app/chamados/tests/test_e3_r3_c17_sem_banco.py:193 + app/chamados/tests/test_selo_f3_celula_soberana.py:86, testemunha=esta_desligado, RED=app/chamados/tests/test_e3_r3_c17_sem_banco.py:193 + app/chamados/tests/test_selo_f3_celula_soberana.py:86, quem-mais-le=app/relatorios/services.py:111 + app/inteligencia/calculadores.py:39 + app/colaboradores/services/vinculo.py:92, juizes novos=0, padrao=juiz unico
```

## 03/12 12:20 · sessao 9878f19e8c47 · SITUACAO-LEITOR-CRU · leitura · origem=Code

**RESUMO — A=2, B=0, C=0, D=0. Volta nova com os dois ajustes de teste abaixo. Rodar a inteira antes do Opus.** `app/chamados/tests/test_e3_r3_c17_sem_banco.py:216` · `app/chamados/tests/test_selo_f3_celula_soberana.py:93`

| Falha | Classe | Evidência arquivo:linha |
|---|---|---|
| `test_07_dataset_exige_instante_e_transporta_identico_ao_D4_e_calendario` | **A** | `NameError: name 'esta_desligado' is not defined` na chamada da linha 216, antes da asserção da linha 217. Na base `dc4b9867d`, o filtro recebia `situacao__in` por palavra-chave. A c6 passou `~esta_desligado(filtro=True)` como argumento posicional. O helper AST compila só a função, então o import do módulo fica fora e o teste injeta apenas `datetime`. Ao injetar o juiz em memória, apareceu o segundo erro: `Consulta.filter` aceita apenas palavras-chave. `dc4b9867d:app/relatorios/furos.py:121` · `app/relatorios/furos.py:14,123` · `app/chamados/tests/e4_apoio.py:8–16` · `app/chamados/tests/test_e3_r3_c17_sem_banco.py:39,198,216–217` |
| `test_so_o_DESLIGADO_sai_do_fio_mudo` | **A** | `AssertionError: "getattr(_colab, 'situacao', '') != 'ativo'" not found in …` na asserção da linha 93. A base continha esse literal. A c6 trocou a guarda por `if esta_desligado(_colab):`, e o juiz identifica apenas a situação `desligado`. O selo faz duas verificações diretas no bloco, sem entradas de allowlist. A cura é exigir a nova guarda na asserção positiva. `dc4b9867d:app/chamados/management/commands/auditar_invariantes_chamados.py:1688` · `app/chamados/management/commands/auditar_invariantes_chamados.py:1688–1691` · `app/colaboradores/services/desligamento.py:34–39` · `app/chamados/tests/test_selo_f3_celula_soberana.py:82–96` |

**Diff mínimo proposto**

```diff
--- a/app/chamados/tests/test_e3_r3_c17_sem_banco.py
+++ b/app/chamados/tests/test_e3_r3_c17_sem_banco.py
@@ -12,3 +12,3 @@
 import unittest
-from unittest.mock import Mock, patch
+from unittest.mock import MagicMock, Mock, patch
 
@@ -38,3 +38,3 @@
 
-    def filter(self, **kw):
+    def filter(self, *_condicoes, **kw):
         if 'empresa_id__in' in kw:
@@ -197,3 +197,3 @@
         self.assertTrue(_sem_default(no, 'agora'))
-        f = funcao(FU, 'dataset_furos', dict(datetime=dt))
+        f = funcao(FU, 'dataset_furos', dict(datetime=dt, esta_desligado=MagicMock()))
         colab = N(pk=7, telefone='', telefone2='')
--- a/app/chamados/tests/test_selo_f3_celula_soberana.py
+++ b/app/chamados/tests/test_selo_f3_celula_soberana.py
@@ -92,3 +92,3 @@
         bloco = self._fonte_do_f1()
-        self.assertIn("getattr(_colab, 'situacao', '') != 'ativo'", bloco)
+        self.assertIn("if esta_desligado(_colab):", bloco)
         self.assertNotIn('_exportada(', bloco,
```

Na checagem isolada em memória, os dois casos passaram com a base, reproduziram as falhas na c6 e passaram com o diff proposto. `app/chamados/tests/test_e3_r3_c17_sem_banco.py:193–223` · `app/chamados/tests/test_selo_f3_celula_soberana.py:72–96`. Resultado da próxima inteira [nao verificado].

## 03/12 12:19 · sessao 18cfe8425422 · FIO-DUP · leitura · origem=Code

**RESUMO — A=1, B=0, C=0, D=0. Volta nova: retirar a entrada obsoleta e rodar a inteira antes do Opus.** `app/core/tests/testes_sem_relogio.txt:90`, `app/core/tests/test_selo_teste_sem_relogio.py:72–74`

| Falha | Classe | Evidência arquivo:linha |
|---|---|---|
| `TesteSemRelogioTest.test_a_lista_so_encolhe` | **A — causada pelo diff da obra** | A asserção em `app/core/tests/test_selo_teste_sem_relogio.py:74` falhou com `curado (ou sumiu): tire de core/tests/testes_sem_relogio.txt:` seguido de `chamados/tests/test_fio_disputa_resolvido.py`. A entrada ficou em `app/core/tests/testes_sem_relogio.txt:90`. |

Na base da obra na `main` (`c4b20682b`), o selo detectava três chamadas `timezone.now()` em `c4b20682b:app/chamados/tests/test_fio_disputa_resolvido.py:70,85,103`. O diff de `f7d1610ca` adicionou o import e o decorador `freeze_time` em `app/chamados/tests/test_fio_disputa_resolvido.py:4,132`. Ao encontrar esse marcador, o varredor retorna zero para o arquivo inteiro. A obra deixou de retirar a entrada que já existia na base, então ela passou a sobrar em `lista() - soltos()`. `app/core/tests/test_selo_teste_sem_relogio.py:28–35,58–74`, `c4b20682b:app/core/tests/testes_sem_relogio.txt:90`

**Diff mínimo proposto, sem `except`** (`app/core/tests/testes_sem_relogio.txt:90`)

```diff
diff --git a/app/core/tests/testes_sem_relogio.txt b/app/core/tests/testes_sem_relogio.txt
--- a/app/core/tests/testes_sem_relogio.txt
+++ b/app/core/tests/testes_sem_relogio.txt
@@ -87,7 +87,6 @@
 chamados/tests/test_fila_por_causa.py
 chamados/tests/test_fio_aberto_servidor.py
 chamados/tests/test_fio_ancora.py
-chamados/tests/test_fio_disputa_resolvido.py
 chamados/tests/test_fio_intervalo.py
 chamados/tests/test_form_catalogo.py
 chamados/tests/test_geofence_validar_e_recusar.py
```

Com a remoção simulada em memória, os três testes do selo passaram. `app/core/tests/test_selo_teste_sem_relogio.py:66–84`  
Resultado da inteira após a correção: [nao verificado].

## 03/12 12:15 · sessao 65eb22df22b4 · PISTA3-CHROMIUM-SAI · leitura · origem=Code

**RESUMO — A=15, B=0, C=0, D=0. Volta c12 para corrigir o instrumento de smoke e, depois, roda a inteira de pouso na VM.** [Lançador CDP][fim] · [Asserção do clique][clique] · [Asserção de ausência][ausencia] · [Rota do pouso][rota] [nao verificado]

O diff de `c8fe9d364` até `c6ba4e466` toca cinco arquivos dos smokes. `bin/suite.sh` e `app/Dockerfile` têm os mesmos blobs nos dois commits. A inteira `--motivo "pouso …"` segue pela VM, que usa o ID inspecionado de `saas-hasner-core:latest` e monta a cópia em `/app`. A instalação de Chromium na imagem já existia. [bin/suite.sh:501][rota] · [bin/suite.sh:552][imagem] · [bin/suite.sh:564][montagem] · [app/Dockerfile:30][docker]

O `Permission denied` dos dois testes com Chromium real entra em **A** porque a própria obra passou `TMPDIR=/app` aos subprocessos. O anexo mostra falha de memória compartilhada nesse caminho. O ID efetivo da imagem, OOM e falha de recurso independente do diff ficam **[nao verificado]**. Também fica **[nao verificado]** o mesmo `FAIL` na `main` em `logs/*/inteira*/suite.log` ou uma alternância passa/falha em execução repetida. O relato versionado cita `test_MORDE_gatilho_ausente`, um caso diferente dos 15 abaixo. [test_smoke_feriado_chromium.py:41][tmp] · [app/docs/RELATO.md:15349][relato] [nao verificado]

| Falha | Classe | Evidência arquivo:linha e mensagem |
|---|---|---|
| `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas` — `base.html`, página | A | `1 != 0` · `Render process gone.` em `Inspector.detached`, depois de `finally: pronto`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] |
| Mesmo teste — `base.html`, drawer normal | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`; o stdout já tinha `fechamentoDrawer.fechado=true`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] | [nao verificado]
| Mesmo teste — `base.html`, drawer lateral | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] | [nao verificado]
| Mesmo teste — `base.html`, drawer sem espaço | A | `1 != 0` · `Chromium sem medição concluída na etapa "abrindo o formulário"`. `abriu=false` é o esperado desse cenário. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:722][esperado] | [nao verificado]
| Mesmo teste — `base_app.html`, drawer sem espaço | A | `1 != 0` · `Chromium sem medição concluída na etapa "abrindo o formulário"`. A sonda termina nesse ramo sem registrar a etapa final. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:401][semespaco] | [nao verificado]
| `test_historico_htmx_do_feriado_e_de_inverter_retratar` — `feriado` | A | `1 != 0` · `Exceção na sonda: Cannot read properties of null (reading 'item')`, depois de `paginou=true`. A leitura que falha é `evento.detail.item` na sonda agora isolada. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:205][historico] · [smoke_feriado_chromium.js:299][isolado] |
| Mesmo teste — `batida` | A | `1 != 0` · `Exceção na sonda: Cannot read properties of null (reading 'item')`, no mesmo passo de voltar pelo histórico. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:205][historico] | [nao verificado]
| `test_MORDE_painel_recortado_na_ficha_real` | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`; o stdout já tinha a divergência esperada `painelSemRecorte=false`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:628][recortado] |
| `test_MORDE_painel_sobre_o_gatilho` | A | `1 != 0` · `Render process gone.` depois de `finally: pronto`; o stdout já tinha `distancia=0` e `painelEncostado=false`. [test_smoke_clique_feriado_vira_trabalho.py:614][clique] · [test_smoke_clique_feriado_vira_trabalho.py:655][sobre] |
| `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | A | `1 != 0` · `Runtime.evaluate: uniqueContextId not found`. O erro vem do lançador compartilhado alterado pela obra; a chamada específica a `Runtime.evaluate` fica **[nao verificado]**. [test_smoke_clique_ausencia_efeito.py:165][ausencia] · [smoke_feriado_chromium.js:226][avalia] |
| `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona` | A | `1 != 0` · `Runtime.evaluate: uniqueContextId not found`, na mesma asserção do subprocesso. [test_smoke_clique_ausencia_efeito.py:165][ausencia] · [test_smoke_clique_ausencia_efeito.py:185][filtro] |
| `test_binding_da_pagina_nao_emite_veredito_imediato_nem_no_load` — `direto=False`, script imediato | A | Esperava `documento atendido sem executar a sonda`; recebeu `DevTools: Fetch.fulfillRequest: Render process gone.`. O stderr registra `Permission denied (13)` ao criar memória compartilhada em `/app`. [test_smoke_feriado_chromium.py:142][binding] · [test_smoke_feriado_chromium.py:45][tmp] |
| `test_normal_publica_a_medicao_do_html_atendido` — `direto=True` | A | `1 != 0` · `sessão CDP da página encerrou` em `Inspector.targetCrashed`, com o mesmo `Permission denied (13)` em `/app`. [test_smoke_feriado_chromium.py:86][normal] · [test_smoke_feriado_chromium.py:45][tmp] |
| `test_ponte_do_feriado_abre_e_fecha_o_drawer_para_as_duas_acoes` | A | `1 != 0` · `TypeError: containerFicha.addEventListener is not a function`. O dublê Node devolve objeto até para `calendario-container`, e a sonda tenta instalar um listener nele. [test_smoke_feriado_chromium.py:335][ponte] · [test_smoke_feriado_chromium.py:310][stub] · [test_smoke_clique_feriado_vira_trabalho.py:148][container] |
| `test_saida_zero_antes_de_pronto_reprova_o_instrumento` | A | Esperava `Chromium encerrou (0)` no stderr. O filho controlado saiu com `codigo=0` e `Page.navigate` pendente; o fd 4 fechou primeiro e já acionou a limpeza. O lançador devolveu `rc=1`, sem `pronto`. [test_smoke_feriado_chromium.py:156][saizero] · [smoke_feriado_chromium_controlado.js:451][filhozero] · [smoke_feriado_chromium_sonda.js:118][pipe] |

**Diff mínimo proposto para c12, sem `except`**

| Trecho | Mudança proposta |
|---|---|
| Fechamento CDP, 5 falhas | No caminho com medição válida e zero comandos pendentes, pedir `Target.detachFromTarget` para a sessão medida e aguardar a confirmação antes de sinalizar o filho. Correlacionar o evento de detach ao pedido. Manter a invalidação por crash, erro de comando, pipe ou saída anormal. O c11 hoje sinaliza o filho com a sessão ainda conectada e rebaixa a medição se chega `Render process gone.` durante essa limpeza. [smoke_feriado_chromium_sonda.js:104][detach] · [smoke_feriado_chromium_sonda.js:153][encerra] · [smoke_feriado_chromium.js:329][fim] |
| Drawer sem espaço, 2 falhas | No ramo `!medidas.abriu`, manter a falha quando o cenário exige abertura. Para `alturaCurta === 'sem espaço'`, registrar `medição concluída` antes do `return`, preservando `abriu=false` e as medidas de fechamento. [test_smoke_clique_feriado_vira_trabalho.py:401][semespaco] · [test_smoke_clique_feriado_vira_trabalho.py:516][terminal] |
| Histórico HTMX, 2 falhas | Na ponte existente, ouvir `htmx:historyRestore` e ler `detail.item.content` no mundo principal. Devolver a string do snapshot à sonda isolada, que continua esperando o `load` e contando os painéis órfãos. Um cache miss deve continuar falhando explicitamente. [smoke_feriado_chromium_sonda.js:228][acoes] · [test_smoke_clique_feriado_vira_trabalho.py:190][historico] · [app/core/tests/vendor/htmx-1.9.10.min.js:1][htmx] |
| Recarga de ausência, 2 falhas | Retirar da sonda de ausência o envio da parcial logo após o clique de submit. Essa é uma origem plausível do `evaluate` no documento substituído **[nao verificado]**. O próprio POST simulado já grava `inicio` em `sessionStorage`; a página recarregada entrega esse dado no veredito terminal. Confirmar os dois casos com a recarga real e manter fatal o erro de CDP nos controles existentes. [test_smoke_clique_ausencia_efeito.py:35][ausdados] · [test_smoke_clique_ausencia_efeito.py:72][auspost] · [test_smoke_clique_ausencia_efeito.py:83][ausclick] · [app/templates/ponto/ausencias.html:268][reload] · [test_smoke_feriado_chromium.py:396][contextoteste] |
| Temporário do Chromium, 2 falhas | Criar `perfil` em diretório temporário gravável fora de `/app` e trocar `TMPDIR=str(LANCADOR.parents[2])` por `TMPDIR=perfil`. Isso cobre a chamada direta e o Chromium real aberto pelo filho controlado. [test_smoke_feriado_chromium.py:39][tmp] · [smoke_feriado_chromium_controlado.js:194][spawnreal] |
| Dublê Node, 1 falha | Fazer `getElementById('calendario-container')` devolver `null` no cenário `drawer-fechado`. Preservar as três chamadas esperadas da ponte para cada ação. [test_smoke_feriado_chromium.py:310][stub] · [test_smoke_feriado_chromium.py:336][ponte] |
| Saída antecipada, 1 falha | Trocar a última asserção textual pelo evento estruturado `exit` com `codigo=0` e `Page.navigate` pendente. Manter as asserções de `rc=1`, ausência de `pronto` e motivo de falha. Assim a prova independe da ordem entre EOF do pipe e `close` do filho. [test_smoke_feriado_chromium.py:145][saizero] · [smoke_feriado_chromium.js:61][saida] · [smoke_feriado_chromium_sonda.js:118][pipe] |

A validação proposta é rodar os três módulos corrigidos e então a inteira de `pouso` pela VM. A execução de c12 e seu resultado ficam **[nao verificado]**. [bin/suite.sh:273][motivo] · [bin/suite.sh:501][rota] [nao verificado]

[rota]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:501 [nao verificado]
[imagem]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:552 [nao verificado]
[montagem]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:564 [nao verificado]
[motivo]: /home/ronald/wt-codex-pista3-chromium-sai-175520/bin/suite.sh:273 [nao verificado]
[docker]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/Dockerfile:30
[relato]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/docs/RELATO.md:15349
[fim]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:329
[saida]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:61
[avalia]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:226
[isolado]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:299
[detach]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:104
[pipe]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:118
[encerra]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:153
[acoes]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:228
[spawnreal]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:194
[filhozero]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:451
[clique]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:614
[esperado]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:722
[semespaco]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:401
[historico]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:205
[recortado]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:628
[sobre]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:655
[container]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:148
[terminal]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:516
[htmx]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/vendor/htmx-1.9.10.min.js:1
[ausencia]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:165
[filtro]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:185
[ausdados]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35
[auspost]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:72
[ausclick]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:83
[reload]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/templates/ponto/ausencias.html:268
[tmp]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:45
[binding]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:142
[normal]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:86
[ponte]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:335
[stub]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:310
[saizero]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:156
[contextoteste]: /home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:396

## 03/12 12:05 · sessao 7d591589f3e3 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**RESUMO — L-031 aplicada na cópia. Com `False`, a pausa sem batidas deduz 60 min e gera 0 de intra e de HE pela pausa. Com `True`, indeniza os 60 min suprimidos.** `app/ponto/motor_calculo_v2.py:2056` · `app/ponto/tests/test_he_intra_dobrada.py:95`

A decisão é única para 12x36 e comercial. O motor consulta `escala_vigente`, que usa `vinculo_do_dia`, e lê a pausa do DNA pelo vínculo. A cura exige um turno fechado com apenas as duas batidas de borda. `_intra_minima` continua calculando o mínimo e `_limite_com_suprimido` continua limitando a HE pela intra apurada. A pergunta segue pela fábrica chamada pelo cartório. `app/ponto/motor_calculo_v2.py:1960` · `app/ponto/motor_calculo_v2.py:2000` · `app/ponto/motor_calculo_v2.py:2028` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/motor_calculo_v2.py:3489` · `app/escala/servico_jornada.py:62` · `app/ponto/services/cartorio.py:1073`

| Item | Sítio | RED na base `edf254f7d` | Mutante | rc |
|---|---|---|---|---|
| A · `False`, pausa ausente | `app/ponto/tests/test_he_intra_dobrada.py:95` | Intra de 60 min, esperados 0, nos dois motores | Trocar a leitura da flag por `True` na condição. Volta a indenizar 60 min com `False`. | Base 1 · cura 0 · mutante 1 |
| B · `True`, pausa ausente | `app/ponto/tests/test_he_intra_dobrada.py:95` | Controle verde na base. 720 min trabalhados, 60 de intra e 0 de HE. | Acrescentar `and False` à leitura da flag. A pausa passa a ser pré-assinalada também com `True` e a intra cai para 0. | Cura 0 · mutante 1 |
| C · Pausa completa e fronteira da curta | `app/ponto/tests/test_he_intra_dobrada.py:97` | Controles verdes na base com as duas flags. Completa deduz 60 min. Curta de 30 min deduz 30 e indeniza 30. | Remover a exigência de duas batidas. A pausa de 5 min passa indevidamente a pré-assinalada com `False`. | Cura 0 · mutante 1 |
| Selo invertido | `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152` | Encontrou 0 leituras da flag, esperada 1. | Trocar a leitura por `True` remove a única leitura e derruba o selo. | Base 1 · cura 0 · mutante 1 |
| Partes, previsto e idempotência | `app/ponto/tests/test_he_intra_dobrada.py:103` | Conferidos na mesma matriz. Previsto de 660 min para todos os casos. | Cobertos pela matriz acima. | Cura 0 |

Os três módulos vizinhos passaram no ensaio isolado com persistência em memória, **18 testes, rc 0**. A suíte Django encerrou com **rc 1** no import de `django.core`, antes de executar os testes. A certificação pelo Code e pelo opus fica **[nao verificado]**. `app/manage.py:11` · `app/ponto/tests/test_he_intra_dobrada.py:78` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152` · `app/ponto/tests/test_intervalo_ausente.py:22`

**Leitores.** `DiaPago` soma o valor do motor para lavrar a rubrica. O espelho exibe a rubrica lavrada e agrega o resultado do motor no resumo. `porta_export` lê o lavrado na conferência e usa o valor apurado no vigia de rubricas. O TXT lê `FechamentoMensal.horas_intra_indenizada`. Também há leituras no PDF, no calculador e no DIFF. `app/ponto/services/dia_pago.py:210` · `app/ponto/services/dia_pago.py:958` · `app/ponto/services/espelho.py:104` · `app/ponto/services/espelho.py:836` · `app/folha/porta_export.py:550` · `app/folha/porta_export.py:603` · `app/folha/export.py:462` · `app/relatorios/pdf_espelho.py:850` · `app/ponto/calculador/regras.py:417` · `app/ponto/management/commands/diff_calculador.py:254`

**DIFF 10/11/12 na sessão da sombra [nao verificado].** O comando usa o fechamento em leitura e desliga a cura em memória para medir a coluna `HOJE`. `app/config/settings/sombra.py:47` · `app/ponto/services/diff_frota.py:45` · `app/ponto/motor_calculo_v2.py:2028`

```bash
PYTHONDONTWRITEBYTECODE=1 DJANGO_SETTINGS_MODULE=config.settings.sombra \
python3 manage.py tenant_command shell --schema=juliani --command "$(cat <<'PY'
import json
from unittest.mock import patch

from django.db import connection
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import diff_frota

with connection.cursor() as cursor:
    cursor.execute('SELECT current_database()')
    if cursor.fetchone()[0] != 'sombra':
        raise SystemExit('Banco diferente de sombra')

campos = tuple(c for c in CAMPOS if c not in ('mes', 'ano'))
regra = MotorBase._intervalo_pre_assinalado

def ligar(*_):
    MotorBase._intervalo_pre_assinalado = regra

for mes in (10, 11, 12):
    empresas = list(FechamentoMensal.objects.filter(mes=mes, ano=2026)
                    .order_by().values_list('colaborador__empresa_id', flat=True).distinct())
    for empresa in sorted(set(empresas) - {None}):
        with patch.object(MotorBase, '_intervalo_pre_assinalado', lambda *_: (None, ())):
            dados = diff_frota.medir(mes, 2026, [empresa], ligar, campos=campos,
                                     motivo_exportada='DIFF L-031 em sombra')
        soma, _, por_colab = diff_frota.somar(*dados, campos)
        print(json.dumps(dict(mes=mes, empresa=empresa, comparados=diff_frota.comparados(*dados),
                              soma=soma, por_colab=por_colab)))
PY
)"
```

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO

Aplicar L-031 à pausa sem batidas pelo cadastro do vínculo do dia.

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2058, testemunha=TipoEscala.intervalo_indenizavel pelo DNA do dia, RED=test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia + test_ESTRUTURAL_o_motor_LE_intervalo_indenizavel, quem-mais-le=total mensal/limite de HE/dobra do motor + DiaPago + porta_export + espelho/PDF + calculador + DIFF, juizes novos=0, padrao=celula soberana / fonte unica
```

## 03/12 12:03 · sessao b22b24b8ef29 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

RESUMO — Patch com os casos 9–15 do selo ACORDA e sete mutantes independentes. [bin/tests/test_acorda.sh:426](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/tests/test_acorda.sh:426)

~~~diff
diff --git a/bin/tests/test_acorda.sh b/bin/tests/test_acorda.sh
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -424,7 +424,150 @@
 )
 
+# bin/acorda.py:29-30.
+caso_9() (
+  set -e
+  _arvore 9
+  _publica red 0
+  _plano red inteira
+  sed 's/^- estado: armada$/- estado: aberta/' "$O/PROXIMO.md" > "$O/PROXIMO.md.novo"
+  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
+  _passa
+  _rastro
+  _quieto 0
+  _plano red inteira
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:29-30.
+caso_10() (
+  set -e
+  _arvore 10
+  _publica red 0
+  _plano red inteira
+  sed 's/^- quem: pista$/- quem: sessao/' "$O/PROXIMO.md" > "$O/PROXIMO.md.novo"
+  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
+  _passa
+  _rastro
+  _quieto 0
+  _plano red inteira
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:25-28.
+caso_11() (
+  set -e
+  _arvore 11
+  _publica red 0
+  _plano red inteira
+  {
+    cat "$O/PROXIMO.md"
+    printf '%s\n' '- estado: armada'
+  } > "$O/PROXIMO.md.novo"
+  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
+  _passa
+  _rastro
+  _quieto 0
+  _plano red inteira
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:53-58; bin/pausar.sh:34-40,49-63,74-91.
+caso_12() (
+  set -e
+  _arvore 12
+  mkdir -p "$A/bin"
+  cp "$R/bin/pausar.sh" "$A/bin/"
+  _publica red 0
+  _plano red inteira
+  pausa="$A/logs/acorda/pausada"
+  timeout -k 1 10 bash "$A/bin/pausar.sh" "$pausa" selo pulso soltar >/dev/null
+  [[ -f "$pausa" ]]
+  _passa
+  _rastro
+  _quieto 0
+  timeout -k 1 10 bash "$A/bin/pausar.sh" --soltar "$pausa" selo >/dev/null
+  [[ ! -e "$pausa" && ! -L "$pausa" ]]
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira 1)"
+)
+
+# bin/acorda.py:38-39.
+caso_13() (
+  set -e
+  _arvore 13
+  _publica red 0
+  _plano red inteira
+  _publica inteira 0
+  _passa
+  _rastro
+  _quieto 0
+  rm -- "$O/inteira/r.rc"
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:35-41. O r.rc de entrada da mesma etapa tambem e o recibo
+# do lancador. Isole a consulta ao recibo para exercitar o portao de diretorio.
+caso_14() (
+  set -e
+  _arvore 14
+  _lancador red
+  _publica red 0
+  _plano red red
+  passa_sem_marcador() {
+    SELO_CONTADOR="$C" timeout -k 1 10 python3 -B - "$R/bin/acorda.py" "$A" "$O/$1/r.rc" <<'PY'
+import os
+import runpy
+import sys
+
+script, raiz, recibo = sys.argv[1:]
+lexists_real = os.path.lexists
+
+def lexists(caminho):
+    return os.fspath(caminho) != recibo and lexists_real(caminho)
+
+os.path.lexists = lexists
+sys.argv = [script, '--raiz', raiz, '--uma-vez']
+runpy.run_path(script, run_name='__main__')
+PY
+  }
+  passa_sem_marcador red
+  _rastro
+  _quieto 0
+  _plano red inteira
+  passa_sem_marcador inteira
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
+# bin/acorda.py:15-16,40.
+caso_15() (
+  set -e
+  _arvore 15
+  _publica red 0
+  _plano red inteira
+  mv -T -- "$O/inteira/lanca.sh" "$O/inteira/lanca.real"
+  ln -s -- lanca.real "$O/inteira/lanca.sh"
+  _passa
+  _rastro
+  _quieto 0
+  rm -- "$O/inteira/lanca.sh"
+  mv -T -- "$O/inteira/lanca.real" "$O/inteira/lanca.sh"
+  _passa
+  _espera_contador 1
+  _rastro "$(_par red inteira)"
+)
+
 falhou=0
-for n in {1..8}; do
+for n in {1..15}; do
   "caso_$n"
   rc=$?
   if (( rc == 0 )); then
~~~

| Mutante | Patch | Caso que morre |
|---|---|---|
| Remove a exigência de `estado: armada` | `mutante 9` | 9, plano com `estado: aberta`. [bin/acorda.py:29](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:29) |
| Remove a exigência de `quem: pista` | `mutante 10` | 10, plano com `quem: sessao`. [bin/acorda.py:29](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:29) |
| Remove a rejeição de campo duplicado | `mutante 11` | 11, duas linhas idênticas de `estado`. [bin/acorda.py:26](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:26) |
| Remove o retorno quando `pausada` existe | `mutante 12` | 12, `_passa` durante a pausa. [bin/acorda.py:55](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:55) |
| Remove a consulta ao `r.rc` do lançador | `mutante 13` | 13, `inteira/r.rc` já presente. [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38) |
| Remove a exigência de diretórios distintos | `mutante 14` | 14, `red/r.rc` e `red/lanca.sh` na mesma etapa. [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38) |
| Remove a comparação com o caminho resolvido | `mutante 15` | 15, `lanca.sh` é um symlink para um arquivo regular. [bin/acorda.py:16](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:16) |

Cada chamada de `mutante` emite um diff independente para stdout e exige que o trecho original apareça uma única vez. [bin/acorda.py:15](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:15) [bin/acorda.py:26](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:26) [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38) [bin/acorda.py:55](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:55)

```bash
mutante() {
  python3 -B - "$1" <<'PY'
import difflib
import sys
from pathlib import Path

arquivo = 'bin/acorda.py'
portao = "    if (campos.get('- estado'), campos.get('- quem')) != ('armada', 'pista'):\n"
recibo = "os.path.lexists(lanca.with_name('r.rc'))"
etapa = 'rc.parent == lanca.parent'
linha = f'    if {etapa} or {recibo}:\n'
mutantes = {
    '9': (portao, "    if campos.get('- quem') != 'pista':\n"),
    '10': (portao, "    if campos.get('- estado') != 'armada':\n"),
    '11': ('            if chave in campos:\n                return None\n', ''),
    '12': ("        if os.path.lexists(registro / 'pausada'):\n            return\n", ''),
    '13': (linha, f'    if {etapa}:\n'),
    '14': (linha, f'    if {recibo}:\n'),
    '15': ('    return p.is_file() and p.resolve() == p\n', '    return p.is_file()\n'),
}
antes, depois = mutantes[sys.argv[1]]
fonte = Path(arquivo).read_text()
count = fonte.count(antes)
assert count == 1, (sys.argv[1], count)
mudado = fonte.replace(antes, depois, 1)
sys.stdout.writelines(difflib.unified_diff(
    fonte.splitlines(keepends=True), mudado.splitlines(keepends=True),
    fromfile='a/' + arquivo, tofile='b/' + arquivo,
))
PY
}
```

No caso 14, o `r.rc` de entrada também é o `r.rc` consultado para o lançador. O teste substitui `lexists` apenas para esse caminho. Com a consulta real, M14 ainda barra o lançamento pelo `r.rc` existente. [bin/acorda.py:35](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:35) [bin/acorda.py:38](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:38)

Os oito diffs passaram em `git apply --check` na cópia local, e o selo proposto passou em `bash -n`. Na simulação em memória de `_passagem`, cada negativo barrou no original, lançou com seu mutante e lançou no controle positivo com o original. [bin/tests/test_acorda.sh:426](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/tests/test_acorda.sh:426) [bin/acorda.py:52](/home/ronald/codex_ws/f3eec50ef54c6265f20c17cbd6aa5c97bb14582d/bin/acorda.py:52)

Execução integral do selo com `mktemp`, vínculo da cópia ao hash informado e cotejo com `fatia2/r.md` [nao verificado].

## 03/12 12:01 · sessao fb9db13640ca · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

RESUMO — A tarefa do dia publica o fio único da retenção. A Folha e os vigias leem a mesma porta. [tarefa_do_dia.py:773](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/services/tarefa_do_dia.py:773) · [portas_retencao.py:93](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/portas_retencao.py:93) · [vigia_fio.py:636](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/services/vigia_fio.py:636)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 e 3 · Fio único | `chamados/services/tarefa_do_dia.py:773` | Em 10/11 a base publica `colab/porta_app` na tarefa. Em 25/10 publica `nada`. O Retrato publica `admin/porta_acao` nos dois. `folha/tests/test_os6_fio_unico_sem_banco.py:103` | Suprimir a publicação da ação do DP. Em ensaio separado, retirar o seletor de `espelho_indefinida` da tabela. | Base **1** / cura **0** / ambos **1** |
| 1 · Tabela única | `folha/portas_retencao.py:42`, `chamados/services/tarefa_do_dia.py:890` | Retirar a tela de férias da tabela ainda deixa o bloqueio antigo publicar o botão. `folha/tests/test_os6_fio_unico_sem_banco.py:173` | Repor a tabela local `alvos` em `publicacao_do_bloqueio`. | Base **1** / cura **0** / mutante **1** |
| 2 · Escritor | `ponto/services/cartorio.py:1910` | A ata entregue à lavra perde os IDs `[41, 42]`. `ponto/tests/test_os6_lastro_sem_banco.py:17` | Apagar a atribuição de `ata['chamados_acusadores']`. | Base **0** / cura **0** / sem a regra **1** |
| 2 · Propagador | `folha/export.py:1410` | O dia retido devolve `()` onde a ata fornece `(41, 42)`. `ponto/tests/test_os6_lastro_sem_banco.py:42` | Fazer `_retem` devolver `()` no campo `chamados_acusadores`. | Base **0** / cura **0** / sem a regra **1** |
| 4 · Legado e L-129 | `folha/portas_retencao.py:251`, `folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:16` | O Retrato antigo com fio lavrado perde o endereço da ausência. O teste restaurado exige o filtro pelo colaborador da linha. `folha/tests/test_retrato_porta_pelo_motivo.py:510` | Esvaziar a leitura de `destinos_retencao` no legado. | Base **1** / cura **0** / mutante **1** |
| 5 · Ata exportada | [`r.md`](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/r.md:3) | Leitura da guarda em `ponto/portas/celula.py:1095`. | — | — |

O smoke em memória passou com balde **Admin** e os botões de 01/11 **Conferir chamado**, 10/11 **Conferir ausência**, 25/10 **Plano de Folgas** e 31/10 **Validar no fio**. Para os dois dias com tela do DP, os testes fornecem a mesma célula aos leitores e verificam a porta consumida por cada um. [Casos do smoke](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_os6_fio_unico_sem_banco.py:103) · [Paridade dos leitores](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_os6_fio_unico_sem_banco.py:162) [nao verificado]

**Execução local:** 108 testes sem banco passaram, além de 22 verificações com dublês de Django, incluindo o selo L-129. A suíte Django completa e o smoke em produção ficam [nao verificado]. [Selos dos leitores](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/tests/test_e3_r3_c6_sem_banco.py:218) · [L-129](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78) [nao verificado]

Se a célula é relavrada entre leituras, o botão segue a porta publicada pela tarefa sobre a célula carregada. O `censo_alcance` também conta a rota publicada para `c5`. [Teste de relavra](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/folha/tests/test_retrato_porta_pelo_motivo.py:472) · [Contagem do vigia](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-080355/app/chamados/services/vigia_fio.py:636) [nao verificado]

```text
Publica o fio do dia retido pela tarefa do dia

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA (origem=chamados/services/tarefa_do_dia.py:773 via porta_da_tarefa,
testemunha=folha/fora_da_folha.py:222 e folha/portas_retencao.py:93,
RED=test_os6_fio_unico_sem_banco.py:103/173/188 e test_os6_lastro_sem_banco.py:17/42,
quem-mais-le=vigia_fio.censo/censo_alcance + pautas_dos_discordantes + furo_sem_canal + cadastro_realidade,
juizes novos=0, padrao=Single Source of Truth)
```

_9912 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
