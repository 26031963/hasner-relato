# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 17:32** · publicado em **11/12/2026 17:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 17:32 · sessao 53900f77fdad · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o duble do Fio e preservar a ordem do lote, depois rodar a inteira | onde: app/chamados/tests/test_fio_le_o_juiz.py:251

Conferi os 12 blobs alterados contra os índices do patch. O recorte fornecido registra **213 testes verdes** em `93f1df479`. Rodei 49 testes locais de carimbo D2 e Resolver, todos verdes. A identidade Git integral da cópia fica [nao verificado]. `diff_c14.patch:1` · `diff_c14_so.patch:1` · `x_red_c15.txt:1` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:29` · `app/ponto/tests/test_resolver_f1a.py:1`

### 1. Bloqueio do c13

**Resolvido.** Limitei a quitação avulsa a `1` em memória. A saída avulsa passou. O par confirmou as duas batidas e os dois carimbos, então falhou exatamente na asserção nova: uma chamada a `fechar` com total `1`, quando o teste exige `2`. O teste do par chama a validação com `somente_pergunta=True`, o ramo usado pelo Resolver. `app/chamados/services/validacao.py:886–900` · `app/ponto/tests/test_resolver_f1a.py:231–235,283–292,359–375`

### 2. Controles do c10–c12 e contrato D2

- Os controles registrados pelo c13 seguem presentes. Validam os totais de hora, âncora e par, a exclusão de materialização anterior por terceiro, a devolução antes do beco em autocommit e a quitação do Resolver com `0` quando outra pergunta segue pronta. O dublê de `ValidarDizOSeu` encaminha `**opcoes`. Os laudos originais c10–c12 ficam [nao verificado]. `x_verif_c13_r.md:5` · `app/chamados/tests/test_a27_recusa_com_dono.py:250–325,356–429,480–508` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:799–828` · `app/chamados/tests/test_validar_diz_o_seu.py:42–49`
- O item 1 está coberto no ato do carimbo. O escritor exige lâmpada `is True`, recusa a via de identidade e respeita o retorno de `carimbar`. Os selos conferem autor, ocorrência única na repetição, `False` e `None` com resposta e batida alheia preservadas, recusa do escritor e falha de lavra com exceção, restauração da instância e rollback. O positivo A8 usa ata real e injeta o motivo. A combinação de `True` com colisão produzida pelo registrador real fica [nao verificado]. `app/chamados/models.py:3683–3697,3810` · `app/chamados/services/materializacao.py:1915–1948` · `app/chamados/tests/test_selo_a8_autor.py:59–79,105–132` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–121,405–414` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:179–191`

### 3. Escopo e bloqueios

1. **Regressão no selo do Fio.** O dublê de recusa atualiza o motivo e devolve `None`. A validação executa `int(materializou)` antes da devolução. Reproduzi o `TypeError` em memória com esse retorno. O teste Django precisa devolver `0`, conforme o contrato da unidade, para alcançar as asserções de devolução e trilha. A execução desse teste em Django fica [nao verificado]. `app/chamados/tests/test_fio_le_o_juiz.py:245–260` · `app/chamados/services/validacao.py:882–895` · `app/chamados/services/materializacao.py:2139–2144,2262,2289`
2. **A validação direta muda a precedência do plantio antes de saber se há colisão.** Reproduzi em memória uma pergunta de hora pronta de ID `11` e uma âncora de ID `12`. A candidata planta `12 → 11`. Ao recolocar a âncora no lote ordenado por ID, planta `11 → 12`. Essa inversão pode mudar qual marcação fica quando as duas disputam a janela S148. O teste existente cria a âncora primeiro. O efeito no espelho em Django fica [nao verificado]. `app/chamados/models.py:4258–4261` · `app/chamados/services/validacao.py:875–885,909` · `app/chamados/services/materializacao.py:2394–2402,2496–2520` · `app/ponto/registro_batida.py:185–220` · `app/chamados/tests/test_a27_recusa_com_dono.py:291–320`

O delta fornecido reutiliza a lâmpada, C6 e C7. A falha da colisão é relançada. O tratamento genérico da unidade e os fallbacks de resolução e lavra já existiam. As listas históricas de identidade e de dispensa de testemunha continuam incluindo `fato_ocupado`. D1, leitores D2, D3 e Vigia ficam fora do patch fornecido. O delta isolado só altera o teste do Resolver. A escrita acumulada em `app/docs` fica [nao verificado], pois o anexo exclui esse diretório. `app/chamados/models.py:3031,3692–3697,4533` · `app/chamados/services/materializacao.py:2263–2272,2319–2324` · `app/chamados/veredito_lavrado.py:263–282` · `diff_c14.patch:1` · `diff_c14_so.patch:1`

### 4. Mutantes

| Mutante | O que o recorte acusa |
|---|---|
| M1 | Resolução de S128 ou do beco em vez da quitação granular com `0`. `app/chamados/tests/test_a27_recusa_com_dono.py:429` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:752` |
| M2 | `TypeError` na assinatura antiga do dublê, antes das quatro asserções de recibo. É falha de preparo. `app/chamados/tests/test_validar_diz_o_seu.py:42–49` · `app/chamados/services/validacao.py:883,909` |
| M3 | Falha nas resoluções da saída avulsa e do par. `app/ponto/tests/test_resolver_f1a.py:290–292,373–375` |
| M4 | Total `1` no lugar de `2` na validação direta do par e falha na resolução do Resolver. `app/chamados/tests/test_bug_par_projetado.py:150` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:762–767` · `app/ponto/tests/test_resolver_f1a.py:373–375` |
| M5 | Só falha a asserção nova do par. A reprodução isolada recebeu `1` após confirmar as duas batidas. `app/chamados/services/validacao.py:900` · `app/ponto/tests/test_resolver_f1a.py:368–375` |

Dois mutantes adicionais sobreviveram localmente. O primeiro omite a persistência de `veredito_lavrado` na colisão e mantém os outros campos. O segundo restringe o rollback a perguntas com destino. A sonda com irmã sem destino e falha após salvar o motivo derruba o segundo, pois a exceção deixa de subir. A sobrevivência de ambos no recorte Django fica [nao verificado]. `app/chamados/models.py:3768–3774,4139–4144` · `app/chamados/services/materializacao.py:1915–1932,2263–2272` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:164–177,256–261,317–325`

### 5. Menos é mais

O c14 isolado cabe na asserção existente. O acumulado ainda amplia o `atomic` da lavra para vias comuns, inclui `celula` na releitura de toda recusa embora só a colisão leia a lâmpada e reconverte para inteiro um retorno que já é inteiro. O efeito em banco da mudança de fronteira da lavra genérica fica [nao verificado]. `app/ponto/tests/test_resolver_f1a.py:373–375` · `app/chamados/models.py:3692–3697,3768–3774` · `app/chamados/services/materializacao.py:1934–1938,2262,2289` · `app/chamados/services/validacao.py:882–883`

### 6. Inteira, Opus final e pouso [nao verificado]

Corrigir os dois bloqueios e repetir o recorte com o Fio e com uma pergunta pronta de ID anterior ao da âncora. Depois, inteira verde na árvore candidata e Opus final antes do pouso. Inteira, Opus final, concorrência entre conexões, contador do Vigia e aceite de `#51467` e `#56641` em produção ficam [nao verificado]. `app/chamados/tests/test_fio_le_o_juiz.py:251–260` · `app/chamados/tests/test_a27_recusa_com_dono.py:291–320` · `CLAUDE.md:154–161` · `app/docs/BACKLOG.md:2581`

## 11/12 17:32 · sessao f87bd880874a · - · - · origem=Ronald (tmux)

O limite de `1` morre na nova asserção. Em memória, a saída avulsa passou e o par chegou à linha 373 com as duas batidas confirmadas. A chamada a `fechar` recebeu `1` e o teste exigiu `2`. `app/chamados/services/validacao.py:900` · `app/ponto/tests/test_resolver_f1a.py:283–292,359–375`

Há uma regressão no dublê do Fio. `recusa()` atualiza o motivo e retorna `None` implicitamente. A validação chama `int(materializou)` antes de chegar à devolução. Reproduzi o `TypeError` com o mesmo retorno em memória. O teste Django desse caso fica [nao verificado]. `app/chamados/tests/test_fio_le_o_juiz.py:245–259` · `app/chamados/services/validacao.py:882–895`

Um mutante adicional sobreviveu aos 34 selos D2 sem banco. Ele força `veredito_lavrado='nao'` depois da lavra do carimbo com lastro. Os controles conferem o relógio, a via, o autor, o motivo e a ocorrência, mas não o valor persistido da lavra. A execução desse mutante na inteira e no recorte Django fica [nao verificado]. `app/chamados/models.py:3769–3774` · `app/chamados/juizes.py:774–787` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:164–177` · `app/chamados/tests/test_selo_a8_autor.py:59–79`

MENOS-E-MAIS tem sobras concretas. A unidade já retorna inteiro, `RECUSA_SEM_LASTRO` só é atribuído, e a releitura de `celula` ocorre para toda recusa embora só `COLISAO` consulte a lâmpada. A retenção por ID, por sua vez, preserva os commits por pergunta e evita que o beco se antecipe à contagem. `app/chamados/services/validacao.py:720–742,882–883` · `app/chamados/models.py:3642,3695–3697` · `app/chamados/services/materializacao.py:1934–1938,2142,2262,2495–2527`

O lote em dia trancado merece o controle combinado de âncora sem lâmpada, oposta dentro da janela do registrador e E entre 1 e 20 minutos do instante declarado. Pela leitura, o S144 pode aplicar `juiz_aprovou` após a devolução se C7 fechar e o outro lastro provar a âncora. A composição em banco fica [nao verificado]. `app/ponto/registro_batida.py:185–220` · `app/chamados/services/materializacao.py:1824–1843,2521–2527,2573–2586` · `app/chamados/juizes.py:246–258,405–418,918–922` · `app/chamados/signals.py:153–171`

Os 12 blobs conferem com o patch acumulado. O diff isolado toca só a asserção. Identidade Git integral, delta acumulado de `app/docs` e inteira [nao verificado]. Passaram 90 testes sem banco da colisão, do Resolver e do backfill. `diff_c14.patch:1` · `diff_c14_so.patch:1` · `app/ponto/tests/test_resolver_f1a.py:373`

## 11/12 17:31 · sessao 6b4092ac2fdd · - · - · origem=Ronald (tmux)

O bloqueio c13 foi resolvido. Reproduzi a candidata e a mutação em memória. Limitar o total a `1` em `app/chamados/services/validacao.py:900` mantém verde a saída avulsa e derruba exatamente `app/ponto/tests/test_resolver_f1a.py:373`, depois de o par confirmar as duas batidas e os dois carimbos em `app/ponto/tests/test_resolver_f1a.py:368–372`.

O contrato reduzido tem cobertura do escritor canônico com `True`, autor e repetição sem duplicação, `False` e `None` com batida alheia preservada, recusa do escritor e rollback da lavra com restauração da instância. A8 injeta o texto de colisão e usa a lâmpada real. No Resolver, o caso terminal usa dublês do plantio e da lâmpada. A combinação de colisão real do registrador com lâmpada `True` fica [nao verificado]. `app/chamados/tests/test_selo_a8_autor.py:59–79,104–132` · `app/chamados/tests/test_a27_recusa_com_dono.py:58–121,405–414` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:179–191` · `app/chamados/tests/test_bug_par_projetado.py:1087–1114`

Um mutante que omite somente a persistência de `veredito_lavrado` no carimbo da colisão sobreviveu a 49 testes locais dos módulos de carimbo D2 e Resolver. O controle de sucesso com relógio confere `julgado_em` e `janela_expira_em`. A8 confere a chamada da lavra, autor, via e ocorrência após releitura. A sobrevivência no recorte Django inteiro fica [nao verificado]. `app/chamados/models.py:3772–3774` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:164–177` · `app/chamados/tests/test_selo_a8_autor.py:59–79`

O acumulado altera a precedência do plantio ao antepor toda âncora `data_hora` à fila ordenada por ID. Uma irmã `hora` já validada e com ID anterior deixa de ter a precedência que tinha na base. Se as duas disputarem o mesmo instante ou a janela S148, o registrador pode conservar outra batida. O cenário completo fica [nao verificado]. O teste âncora com irmã cria a âncora primeiro. `app/chamados/services/validacao.py:875–885,909` · `app/chamados/models.py:4258–4261` · `app/chamados/services/materializacao.py:2394–2402` · `app/ponto/registro_batida.py:185–220` · `app/chamados/tests/test_a27_recusa_com_dono.py:297–319`

Também há alcance excedente no `atomic` da lavra das vias comuns e na invalidação de cache da célula em recusas comuns. O total do par é descartado e reconstruído como `2` literal na validação. A identidade e o atalho de testemunha históricos continuam no lastro. O novo escritor rejeita a identidade e exige `is True` antes de gravar. `app/chamados/models.py:3031,3684–3697,3768–3774,3810,4528–4534` · `app/chamados/services/materializacao.py:1790,1915–1938,2262` · `app/chamados/services/validacao.py:697,887` · `app/chamados/juizes.py:774–787`

## 11/12 17:31 · sessao cb0c24746d16 · - · - · origem=Ronald (tmux)

O bloqueio c13 foi fechado. Limitei em memória `n_mat` a `1`. A saída avulsa passou e o par falhou na asserção nova, com `1` recebido em vez de `2` após as duas batidas e os carimbos. `app/chamados/services/validacao.py:898–900` · `app/ponto/tests/test_resolver_f1a.py:283–292,359–375`

M1 falha pela resolução `0`. M3 falha nos totais do Resolver. M4 falha no `2` do par, inclusive na validação direta. M5 falha apenas na asserção nova. M2 interrompe os quatro testes no dublê antigo antes da regra. `app/chamados/tests/test_a27_recusa_com_dono.py:429` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:752,762–767` · `app/chamados/tests/test_bug_par_projetado.py:150` · `app/ponto/tests/test_resolver_f1a.py:290–292,373–375` · `app/chamados/tests/test_validar_diz_o_seu.py:42–49`

Há uma lacuna de prova no rollback da irmã sem chamado-destino. A candidata e o mutante que restringe a proteção à presença de destino passaram os mesmos 64 testes locais. A sonda em memória que remove o destino da irmã e injeta falha após salvar o motivo passa na candidata e acusa `RuntimeError not raised` no mutante. O destino é opcional e a exceção sem marca cai no tratamento genérico. Sobrevivência no recorte Django [nao verificado]. `app/chamados/models.py:4139–4144` · `app/chamados/services/materializacao.py:1915–1942,2263–2272` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:256–261,317–325`

Os 12 blobs alterados coincidem com os índices do diff fornecido. Identidade Git integral, alteração acumulada em `app/docs`, inteira, concorrência entre conexões e produção [nao verificado]. O rito exige a inteira verde e opus final. `diff_c14.patch:1` · `diff_c14_so.patch:1` · `CLAUDE.md:154–160` [nao verificado]

## 11/12 17:30 · sessao 2bef796161fe · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver ao chat as divergencias e confirmar quem quita os 14 sitios do motor | onde: app/ponto/tests/test_contract_no_batida_date.py:334

### 1. Aval 1725 × BACKLOG e LEIS vivos

1. **Estado da obra-mãe.** O BACKLOG vivo ainda diz `SAIU DA GRADE ... POUSADA -> 1bed50241`. A GRADE traz o registro de saída e uma entrada `REGISTRADA`. O 1725 manda voltar como `VIVA` e chama o pouso de `POUSADA PARCIAL`. É a correção expressa do 1700. `x_backlog_1913_1916.md:2` (BACKLOG:1913), `x_grade_vivo.json:11–12`, `x_grade_vivo.json:18–20`, `x_aval_1700.txt:1`, `x_aval_1725.txt:1`.
2. **Vínculo e abertura da C1.** O BACKLOG:1916 traz a C1 em linha própria, `ABERTA` desde 06/12 e com despacho de construtor. O 1725 a manda registrar como fatia da mãe e veda abrir antes do comboio. O corte citado pela linha 1916 já vinculava as sete perguntas à mãe na cópia. O texto do 1725 deixa em aberto o que fazer com o despacho já registrado. `x_backlog_1913_1916.md:3` (BACKLOG:1916), `x_aval_1725.txt:1`, `app/docs/CORTES.json:2529–2534`.
3. **Meta zero com o motor fora do escopo.** Das 49 chaves, **14** estão em `app/ponto/motor_calculo_v2.py`. O 1725 exige `DIVIDA_DIA_DA_BATIDA = 0` e proíbe tocar o arquivo. Se os 14 continuarem com classe `J`, quitar os outros 35 mantém a célula vermelha. Qual obra quitará esses 14, inclusive se o comboio já os cobre, está **[nao verificado]**. `x_aval_1725.txt:1`, `app/ponto/tests/test_contract_no_batida_date.py:330–346`, `app/ponto/tests/test_contract_no_batida_date.py:445–446`, `app/core/contratos_estruturais.py:225–231`.

Os nomes coincidem. `C.1 = 0` é a meta da fatia e `DIVIDA = 0` é a meta da mãe. `20/20` coincide com a L-100. O BACKLOG:1913 também preserva as batidas do caso de prova, e o BACKLOG:1916 veda tocar competência exportada na C1. O 1725 cita expressamente a 09/2026 guardada e mantém o escopo imediato em registro. `x_backlog_1913_1916.md:2–3`, `x_aval_1725.txt:1`, `x_LEIS_vivo.md:128`, `x_LEIS_vivo.md:156`.

### 2. As 49 entradas

**49 confirmadas na cópia do hash informado.** Executei em memória `_registro()` e o detector AST da própria catraca. As 189 ocorrências reconhecidas coincidiram com as 189 chaves do `ALLOWLIST`, com zero novas e zero obsoletas. O filtro de classe `J` retornou as 49 abaixo. A medição em `saas_core` às 17:23 consta do aval. A confirmação independente em produção fica **[nao verificado]**. `bin/codex_pergunta.sh:853–865`, `app/ponto/tests/test_contract_no_batida_date.py:110–130`, `app/ponto/tests/test_contract_no_batida_date.py:427–446`, `app/ponto/tests/test_contract_no_batida_date.py:467–473`, `x_aval_1725.txt:1`.

```text
 1  app/api/views.py:631
 2  app/api/views_core.py:620
 3  app/chamados/juizes.py:174
 4  app/chamados/juizes.py:283
 5  app/chamados/services/desvio_escala.py:65
 6  app/chamados/services/disputa_emissao.py:730
 7  app/chamados/services/disputa_emissao.py:731
 8  app/chamados/services/limbo_folgas.py:36
 9  app/chamados/services/limbo_folgas.py:158  timestamp__date__gte=ini
10  app/chamados/services/limbo_folgas.py:158  timestamp__date__lte=data
11  app/chamados/services/materializacao.py:454
12  app/escala/utils.py:188
13  app/escala/utils.py:1965
14  app/folha/export.py:518
15  app/ponto/calculador/nucleo.py:141
16  app/ponto/calculador/nucleo.py:241
17  app/ponto/janelas.py:96
18  app/ponto/management/commands/detectar_par_relampago.py:181
19  app/ponto/management/commands/diff_calculador.py:244
20  app/ponto/management/commands/e6_piso_autopsia.py:91
21  app/ponto/management/commands/emitir_furo_retroativo.py:71
22  app/ponto/management/commands/marcar_abandono_provisorio.py:56
23  app/ponto/management/commands/reconciliar_grade.py:90
24  app/ponto/management/commands/supra_juiz.py:121
25  app/ponto/motor_calculo_v2.py:626
26  app/ponto/motor_calculo_v2.py:734
27  app/ponto/motor_calculo_v2.py:735
28  app/ponto/motor_calculo_v2.py:1054
29  app/ponto/motor_calculo_v2.py:1399
30  app/ponto/motor_calculo_v2.py:1485
31  app/ponto/motor_calculo_v2.py:2306
32  app/ponto/motor_calculo_v2.py:2346
33  app/ponto/motor_calculo_v2.py:2371
34  app/ponto/motor_calculo_v2.py:2451
35  app/ponto/motor_calculo_v2.py:2453
36  app/ponto/motor_calculo_v2.py:2463
37  app/ponto/motor_calculo_v2.py:2663
38  app/ponto/motor_calculo_v2.py:2691
39  app/ponto/propositor.py:364
40  app/ponto/services/cartorio.py:1419
41  app/ponto/services/credito_parcial.py:77
42  app/ponto/services/dia_pago.py:132
43  app/ponto/services/esmeril_espelho.py:181
44  app/ponto/services/esmeril_espelho.py:188
45  app/ponto/services/fechamento.py:253
46  app/ponto/services/fechamento.py:1005
47  app/ponto/services/fechamento.py:1051
48  app/ponto/services/fechamento.py:1892  timezone.localtime(quando).date()
49  app/ponto/services/fechamento.py:1892  quando.date()
```

### 3. Placar

**Sim. `turno/marcos × um juiz por pergunta` é a única célula vermelha da cópia, com placar 19/20.** A matriz inclui a `DIVIDA_DIA_DA_BATIDA` em `excecoes`, declara `verde=False` e atribui o vermelho aos juízos paralelos. O teste específico exige `verde=False` enquanto houver dívida. Zerar a lista permite a troca de `verde=False` para `verde=True` no mesmo commit. `app/core/contratos_estruturais.py:40–42`, `app/core/contratos_estruturais.py:225–232`, `app/core/contratos_estruturais.py:1043–1069`, `app/ponto/tests/test_contract_no_batida_date.py:572–578`.

### 4. Proibidos

| Proibido no 1725 | Confronto |
|---|---|
| Juiz novo | Compatível com o juiz existente exigido na C1 e com a trava da L-011 para registrar nova autoridade. `x_backlog_1913_1916.md:3`, `x_LEIS_vivo.md:69`. |
| Obra com nome novo | Compatível com manter os dois IDs e registrar a C1 sob a mãe. `x_aval_1725.txt:1`, `x_backlog_1913_1916.md:2–3`. |
| Tocar `motor_calculo_v2` | Repete a vedação da C1. A L-126 emendada permite que o construtor toque o motor dentro do rito, e o aval restringe esta obra. O efeito sobre a meta zero é o achado 3. `x_backlog_1913_1916.md:3`, `x_LEIS_vivo.md:149`, `app/ponto/tests/test_contract_no_batida_date.py:330–346`. |
| Tocar a 09/2026 guardada | Compatível com a ressalva da L-113 × DINHEIRO 2 e com o cadastro da guarda na cópia. A C1 tem vedação mais ampla a exportada. `x_LEIS_vivo.md:158`, `app/ponto/services/fechamento.py:37–45`, `x_backlog_1913_1916.md:3`. |
| Abrir antes do comboio | O prazo é compatível com o `Depois de PAR-PELO-TURNO` da linha 1913 e com a regra geral da L-105. A C1 já consta como `ABERTA`, conforme o achado 2. O pouso dos quatro componentes está **[nao verificado]**. `x_aval_1725.txt:1`, `x_backlog_1913_1916.md:2–3`, `x_LEIS_vivo.md:133`. | [nao verificado]

### 5. Lei viva que já decide o destino

**Nenhuma L-NNN do anexo fixa um destino para a C1-14 ou para a `DIVIDA_DIA_DA_BATIDA` que o 1725 contrarie.** A L-002 e a L-085 fixam a autoridade e o dia da jornada. A L-100 fixa a meta de 20/20. A L-111 trata da baixa de um juiz paralelo e a L-118 disciplina pendentes de `core/juizes.py`. A L-119 exige interrupção por bug P7.1 para retorno automático, enquanto o BACKLOG registra saída por conciliação. O destino específico da C1 vem do corte citado na linha 1916. `x_LEIS_vivo.md:60`, `x_LEIS_vivo.md:119`, `x_LEIS_vivo.md:128`, `x_LEIS_vivo.md:139–142`, `x_backlog_1913_1916.md:2–3`, `app/docs/CORTES.json:2529–2534`.

A lista exata de chaves que a `SAIDA-NOTURNA-NO-DIA-CERTO` quita está **[nao verificado]**. Esta é a devolução ao chat em modo leitura, conforme o aval e o rito. `x_aval_1725.txt:1`, `CLAUDE.md:185–207`, `bin/codex_pergunta.sh:40–41`.

## 11/12 17:28 · sessao 1fecf64b59cb · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir os dias e as pausas julgados no cadastro e usar o mesmo modo efetivo na lista do DP | onde: app/escala/models.py:588

## 1. Guarda no cadastro

`save()` chama `full_clean()`, que passa por `clean()` e chega à guarda. A recusa informa jornada em `h+min`, pausa declarada, piso e `CLT, art. 71`. O veredito retorna vazio para `intervalo_indenizavel=True`. `app/escala/models.py:347`, `app/escala/models.py:577`, `app/escala/models.py:609`, `app/escala/models.py:697`, `app/escala/models.py:777`.

| Caso | Resultado na candidata |
|---|---|
| `6h00` líquidas | Com 15 min, passa. Com 10 min, recusa pelo piso de 15. Portanto, a leitura literal de «igual a 360 salva» falha. O teste existente cobra o piso de 15 em jornada curta. `app/escala/models.py:17`, `app/escala/models.py:598`, `app/escala/tests/test_intervalo_piso_legal.py:32`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:33`. |
| `6h01` líquidas, pausa de 59 min | Recusa e exibe `6h01`, `59 min`, `60 min` e `CLT, art. 71`. `app/escala/models.py:614`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:38`. |
| Duas pausas de `30 + 30` | Passa com os dois pares completos no padrão. **Só o segundo par** fica invisível. Um turno `08:00–17:00` com apenas o segundo par de 30 min deriva modo duração, usa o default de 60 e passa. `app/escala/models.py:110`, `app/escala/models.py:304`, `app/escala/models.py:699`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:46`. |
| Override longo sem pausa, padrão com janela válida | Em modo fixo, recusa com zero. Se o cadastro inteiro estiver em modo duração, o override usa a duração global, inclusive o default de 60. Uma personalizada com apenas sábado `08:00–16:00`, sem janelas e com esse default, passa. `app/escala/models.py:110`, `app/escala/models.py:335`, `app/escala/models.py:595`, `app/escala/models.py:699`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:78`. |
| Override em dia de folga | Um domingo de folga em 6×1 é pulado, mesmo com horário no JSON. Na personalizada com mapa, só as datas com override são julgadas. Assim, um padrão `08:00–16:30` com pausa de 30 min e um único override de 4h passa sem julgar o padrão. `app/escala/models.py:588`, `app/escala/models.py:814`. |
| Tipo sem horário | Sem entrada ou saída, a guarda recebe `(0, 0)`. Os dois campos são obrigatórios no modelo, então um tipo sem ambos pode passar pela guarda isolada e ainda falhar no `full_clean()` do `save()`. `app/escala/utils.py:2391`, `app/escala/models.py:50`, `app/escala/models.py:777`. |

Há outra borda na jornada líquida. Em modo duração, `08:00–14:30` com 30 min declarados é julgado como `6h30`, pois a duração entra depois da escolha do piso. Isso conserva o número do leitor do motor, que também trabalha sem os marcos da pausa flexível. Se a jornada líquida literal deve descontar essa duração declarada, o exemplo deveria cair em `6h00`. Também confirmei em memória que a chave `"05"` passa na validação do JSON, mas é ignorada na leitura, que procura `"5"` ou `5`. `app/escala/models.py:224`, `app/escala/models.py:595`, `app/escala/models.py:676`, `app/escala/utils.py:2411`.

## 2. Número do motor

**Para a mesma entrada, o previsto fica idêntico.** A seleção do vínculo e a precedência da geradora continuam antes da conta. Permanecem os zeros por vínculo ausente, dia sem trabalho e marco incompleto. Com pausas, o núcleo repete os descontos na mesma ordem, inclusive a condição `0 < intr < span`. Sem pausas, usa o mesmo par `hii/hfi`, inclusive quando contém `None`. Comparei em memória a aritmética anterior do diff com a extração em 20.000 entradas, sem divergência. A alteração no conjunto de cadastros que pode ser salvo é um efeito separado da equivalência numérica. `x_diff_base_c12.patch:1`, `app/escala/alimentacao.py:281`, `app/escala/utils.py:2303`, `app/escala/utils.py:2391`, `app/escala/utils.py:2437`, `app/escala/utils.py:2469`, `app/escala/utils.py:2483`.

O núcleo tem dois chamadores diretos, `TipoEscala.intervalos_abaixo_do_piso()` e `minutos_previstos_do_dia()`. Além do motor, o previsto é chamado pela régua de defesa, pelo previsto cego, pelo leitor de célula, por folgas, pelo calculador, pelo espelho, pelo modelo de ponto, pelas duas portas de folha e por comandos de diagnóstico. `app/escala/models.py:597`, `app/escala/utils.py:2483`, `app/ponto/motor_calculo_v2.py:1425`, `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:539`, `app/escala/folgas.py:745`, `app/ponto/calculador/periodo.py:515`, `app/ponto/calculador/alimentacao.py:604`, `app/ponto/services/espelho.py:1191`, `app/ponto/services/espelho.py:1318`, `app/ponto/models.py:898`, `app/folha/export.py:1058`, `app/folha/porta_export.py:599`, `app/ponto/management/commands/diff_calculador.py:480`, `app/ponto/management/commands/e6_piso_autopsia.py:113`.

## 3. Escritas, lotes e cron

| Caminho | Efeito se a infração persistir |
|---|---|
| Wizard e admin | O wizard devolve a mensagem de `ValidationError`. O admin valida no formulário e revalida no `save()`. A recusa ocorre antes das propagações. `app/escala/views_wizard.py:107`, `app/escala/admin.py:7`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:376`. |
| `copiar_tipo` | Uma janela curta copiada pode barrar a cópia, com mensagem na tela. A cópia omite duração, overrides e indenização. Para o molde de duração zero sem janelas, a cópia recebe 60 de default e pode salvar. `app/escala/views.py:144`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/models.py:108`. |
| `derivar_tipo` / `ajustar_escalas_auto` | A derivação valida antes de copiar blocos, trocar vínculo, gerar células ou gravar histórico. A4 pode corrigir a pausa. No lote `--apply`, a exceção sobe e interrompe o comando. Os vínculos anteriores podem já ter sido confirmados, pois a transação é por vínculo. A configuração declara que nenhum cron chama o comando. `app/escala/services/cadastro_tipo.py:425`, `app/escala/services/escala_auto_executor.py:73`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/management/commands/ajustar_escalas_auto.py:93`, `app/config/crons.py:1227`. |
| `limbo_folgas` | Aceitar a sugestão devolve a mensagem antes da auditoria e do fechamento dos chamados. O cron `detectar_ausencias` chama a outra ação, que grava texto e contexto do chamado. `app/chamados/services/limbo_folgas.py:58`, `app/chamados/services/limbo_folgas.py:90`, `app/chamados/views.py:433`, `app/ponto/management/commands/detectar_ausencias.py:235`, `app/config/crons.py:364`. |
| `diff_reclassificar_partido` | É outro escritor em lote. Até o ensaio chama `save(update_fields=['tipo_base'])`. Se um tipo for recusado, a exceção aborta a transação, reverte as reclassificações anteriores e impede o recálculo seguinte. Com `--aplicar`, o arquivo de snapshot é escrito antes da transação. A configuração o lista como comando fora do cron. `app/escala/services/cadastro_tipo.py:135`, `app/ponto/management/commands/diff_reclassificar_partido.py:182`, `app/ponto/management/commands/diff_reclassificar_partido.py:235`, `app/ponto/management/commands/diff_reclassificar_partido.py:253`, `app/ponto/management/commands/diff_reclassificar_partido.py:290`, `app/config/crons.py:1134`. |

Confirmei um caminho sem mensagem de cadastro para dado malformado. Uma semanal com `dias_trabalho_semana='0,1,'` passa pela checagem de preenchimento, mas a nova chamada a `eh_dia_trabalho()` lança `ValueError`, que escapa do tratamento de `ValidationError` no wizard. A lista também chama essa rotina e pode falhar inteira. Ocorrência em produção [nao verificado]. Para a 157, o anexo dá o molde `pk=590`, `720 min`, pausa zero. Modo, janelas, flags, editabilidade, vínculos, colaboradores, dias e valores exportados reais [nao verificado]. `app/escala/models.py:591`, `app/escala/models.py:705`, `app/escala/models.py:809`, `app/escala/views_wizard.py:107`, `app/relatorios/pendencias.py:152`, `x_c12_r.md:8`.

## 4. Lista do DP

- **Mesma função, veredito potencialmente diferente.** A lista chama `intervalos_abaixo_do_piso()` e retém `devido == 60`, sem recalcular nem filtrar SQL por minutos. O `clean()` deriva `intervalo_modo` antes da chamada, enquanto a lista lê o modo gravado. Confirmei em memória as duas direções: uma janela de 30 min com modo legado `duracao` e duração 60 some da lista e é recusada no `clean()`. Um tipo em modo legado `fixo`, sem janela e com duração 60, aparece na lista e passa no `clean()`. `app/escala/models.py:243`, `app/escala/models.py:595`, `app/escala/models.py:697`, `app/relatorios/pendencias.py:148`.
- **Uma linha por PK selecionado.** A seção usa a data local, escolhe um vínculo por colaborador com precedência da geradora dentro da vigência e deduplica por `tipo_escala_id`. Exibe os dias do cadastro, os minutos e o link para tipos editáveis. O acesso ao wizard exige `editar_escalas`. `app/relatorios/views_pend.py:76`, `app/escala/alimentacao.py:281`, `app/relatorios/pendencias.py:139`, `app/templates/relatorios/pendencias_cadastro.html:29`, `app/escala/views_wizard.py:63`.
- **Lote e isolamento.** A seção nova faz até três consultas de carga, com o tipo em `select_related`. A tela inteira já tem consultas por colaborador no ranking e no universo. Em SaaS, o ORM opera no schema do tenant. Dentro do schema, a empresa vem de um PK do GET com acesso de `staff`, e uma geradora inconsistente de outro colaborador pode ampliar o recorte, pois `mais` carrega por PK e a lista percorre também os baldes acrescentados. Isolamento exercitado em produção [nao verificado]. `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:150`, `app/relatorios/pendencias.py:139`, `app/escala/services/furos_diarios.py:212`, `app/escala/services/furos_diarios.py:294`, `app/config/settings/saas.py:34`, `app/config/settings/saas.py:68`, `app/relatorios/views_pend.py:16`, `app/relatorios/views_pend.py:76`.

## 5. RED e mutantes

O recorte informa 52 testes verdes na candidata, 5 falhas e 3 erros na base e os dez mutantes mortos. As causas abaixo são compatíveis com o código dos testes. O recorte traz totais. A atribuição de **cada** falha ou erro do runner [nao verificado]. `x_recorte_c12.txt:1`, `x_recorte_c12.txt:2`, `x_recorte_c12.txt:3`. [nao verificado]

| Mutantes | Comportamento que os testes cobram | [nao verificado]
|---|---|
| mx1, mx2 | A ausência de recusa em 8h/30 e a perda da dispensa do indenizável. A lista também cobra a exclusão do indenizável. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:20`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:27`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:72`. |
| mx3, mx4, mx5 | O bruto recusa o caso de 6h líquidas, o arredondamento apaga `6h01` e medir um só par recusa `30 + 30`. Os erros em testes de aceitação são compatíveis com `ValidationError` no `save()`. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:33`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:38`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:46`. |
| mx6, mx7 | Tratar duração zero como 60 deixa passar o molde 157. Dispensar o dia sem janela deixa passar o override longo. Ambos também removem uma linha esperada da lista. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:54`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:78`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:72`. |
| mx8, mx9, mx10 | A lista detecta a duplicação da 157 e a troca da geradora pela escala sobreposta. O teste do previsto cobra 550 min com as duas pausas de 85 min. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:49`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:72`, `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:58`. |

**Mutante sobrevivente.** Os sete testes novos do cadastro passaram em memória, com persistência simulada, tanto na candidata quanto neste mutante. Ele ainda soma as duas pausas declaradas, mas desconta só a primeira da jornada. `08:00–14:30` com duas pausas de 15 min passa na candidata com `6h00` e é recusado no mutante com `6h15`. O teste de `30 + 30` continua verde porque o total declarado já satisfaz o piso. O patch passou em `git apply --check`. Sobrevivência no runner Django [nao verificado]. `app/escala/models.py:595`, `app/escala/utils.py:2399`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:20`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:46`.

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -594,7 +594,8 @@
 
             hi, hf, _, _ = self.marcos_do_dia(data)
             pausas = self.pausas_do_dia(data)
-            jornada, declarado = minutos_dos_marcos_previstos(hi, hf, pausas)
+            jornada, _ = minutos_dos_marcos_previstos(hi, hf, pausas[:1])
+            _, declarado = minutos_dos_marcos_previstos(hi, hf, pausas)
             piso = piso_intervalo_art71(jornada)
             if self._intervalo_livre():
                 declarado = self.intervalo_duracao_min or 0
```

## 6. Escopo

O diff fornecido se limita ao modelo, à extração em `utils.py`, à tela do DP e aos testes. Zero alterações na fábrica, em `motor_calculo_v2.py`, fechamento, pautas, reconciliador, `core/juizes.py`, exportação ou `GUARDA_COMPETENCIA`. Zero tratamento novo que engula erro, fallback novo de cálculo ou código sobre SDF. A edição aceita ainda passa pelas portas de regeneração existentes. O efeito em competências reais [nao verificado]. A cópia veio sem metadados Git, então o hash e a completude do diff foram tomados do material fornecido. `x_diff_base_c12.patch:1`, `app/escala/utils.py:2483`, `app/escala/services/cadastro_tipo.py:309`, `app/ponto/portas/celula.py:247`.

## 11/12 17:22 · sessao 8f9f83572c22 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda o recorte PostgreSQL e os mutantes e encaminha ao opus | onde: app/manage.py:11

**MENOS.** Retirei de `views_disputa_admin.py` a consulta de perguntas cobráveis, o ramo POST de cobrança e a chamada que montava sua devolutiva. O POST de encerramento delega a decisão a `admin_encerra`. O selo C7 conserva suas asserções. `app/chamados/views_disputa_admin.py:43` · `app/chamados/views_disputa_admin.py:63` · `app/chamados/tests/test_c7_tela_admin_encerra.py:786`

**MAIS.** Acrescentei um POST próprio em `views_cobrar.py`, reaproveitando a guarda `_exigir_admin`, o renderizador e o formulário. A view valida os dois PKs, confere o vínculo entre pergunta, disputa e colaborador e chama a porta existente. O botão usa `formaction`, e uma tag consulta a mesma lista que a porta relê sob trava. Esse desenho reaproveita os módulos existentes e concentra o efeito no escritor que a f11 já usava. `app/chamados/urls.py:25` · `app/chamados/views_cobrar.py:26` · `app/templates/chamados/disputa_admin.html:31` · `app/chamados/templatetags/chamados_tags.py:17` · `app/chamados/services/cobranca.py:181`

O selo C7, executado isoladamente, reproduziu na f11 a falha pelas três chamadas e passou na f12. A bateria auxiliar passou com **44 testes**. Na tentativa com o módulo inteiro de volta ao contexto, sete casos pararam por falta de Django. O mesmo bloqueio impediu o recorte HTTP local. `app/chamados/tests/test_c7_tela_admin_encerra.py:802` · `app/r.md:9` · `app/manage.py:11`

Nos testes de efeito da f11, alterei somente a rota. O teste novo exige que o botão publique a rota própria e que o POST de um usuário sem acesso devolva 403, sem toque nem nova reabertura. O RED esperado na f11 é a falta de `formaction`. A execução do RED HTTP, o verde PostgreSQL e a queda dos mutantes [nao verificado]. `app/chamados/tests/test_competencia_paga_f7_fila.py:251` · `app/chamados/tests/test_competencia_paga_f7_fila.py:297` · `app/chamados/tests/test_competencia_paga_f7_fila.py:303`

### Labels do recorte

Conferi os labels abaixo na cópia. A composição exata dos 223 da f11 [nao verificado]. [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:11)

```sh
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  chamados.tests.test_c7_tela_admin_encerra.C7TelaAdminEncerraTest \
  chamados.tests.test_competencia_paga_f7_fila.CompetenciaPagaFilaTest \
  chamados.tests.test_f2_ressuscitar_tarefa_igual \
  chamados.tests.test_e4c_f8_fila_pos_pouso \
  chamados.tests.test_e1_v15d \
  chamados.tests.test_o261_julgamento_desfaz_carimbo \
  folha.tests.test_competencia_ja_paga.CompetenciaJaPagaTest \
  folha.tests.test_l113_a0b_vigia_do_txt \
  ponto.tests.test_contract_competencia_lavrada \
  ponto.tests.test_contract_juiz_fechamento.JuizFechamentoContratoTest \
  ponto.tests.test_bob_b2_abono_feriado_guarda \
  ponto.tests.test_guarda_10_b \
  ponto.tests.test_marco_da_competencia
```

### Mutantes

Os dois diffs são independentes e passaram em `git apply --check` a partir da raiz da cópia com a cura f12 aplicada. `app/r.md:34`

**mx43.** Recoloca a cobrança no POST de encerramento. O selo deve apontar as chamadas `cobrar_colaborador` e `frase_da_cobranca`. `app/chamados/tests/test_c7_tela_admin_encerra.py:802`

```diff
--- a/app/chamados/views_disputa_admin.py
+++ b/app/chamados/views_disputa_admin.py
@@ -71,6 +71,20 @@
         pk=disputa_pk,
         colaborador_id=colaborador_id,
     )
+    cobrar_pk = request.POST.get('cobrar_pergunta')
+    if cobrar_pk is not None:
+        from chamados.services.cobranca import cobrar_colaborador, frase_da_cobranca
+
+        if not re.fullmatch(r'[0-9]{1,19}', cobrar_pk):
+            raise Http404
+        pergunta = get_object_or_404(disputa.perguntas, pk=cobrar_pk)
+        resultado = cobrar_colaborador(
+            colaborador=disputa.colaborador, autor=request.user, request=request, pergunta_id=pergunta.pk,
+        )
+        return _renderizar_disputas(
+            request, disputa.colaborador, mensagem=frase_da_cobranca(resultado, disputa.colaborador.nome),
+            tipo_mensagem='success' if resultado['ok'] else 'error',
+        )
     motivo = request.POST.get('motivo')
     # A2 (laudo c1): so a RECUSA DE NEGOCIO que a porta tipa vira mensagem; erro de dentro do atomic propaga.
     try:
```

**mx44.** Retira `_exigir_admin` da view de cobrança. O POST com uma pergunta cobrável deve chegar à porta e derrubar a asserção que exige 403. `app/chamados/tests/test_competencia_paga_f7_fila.py:317`

```diff
--- a/app/chamados/views_cobrar.py
+++ b/app/chamados/views_cobrar.py
@@ -30,7 +30,6 @@
     from chamados.services.cobranca import cobrar_colaborador, frase_da_cobranca
     from chamados.views_disputa_admin import _exigir_admin, _renderizar_disputas

-    _exigir_admin(request.user)
     disputa_pk = request.POST.get('disputa_pk')
     pergunta_pk = request.POST.get('cobrar_pergunta')
     if (disputa_pk is None or not re.fullmatch(r'[0-9]{1,19}', disputa_pk)
```

### Mensagem de commit [nao verificado]

```text
F12 separa a cobrança individual do encerramento de disputas

OBRA: COMPETENCIA-PAGA-UM-JUIZ
quem-mais-le: app/templates/chamados/disputa_admin.html:29, app/chamados/services/cobranca.py:187, app/core/views_ia.py:862
LEI-AKITA: origem=app/chamados/services/cobranca.py:51 e app/chamados/services/cobranca.py:152, testemunha=app/chamados/templatetags/chamados_tags.py:17 e app/chamados/views_cobrar.py:28, RED=app/chamados/tests/test_c7_tela_admin_encerra.py:802 e app/chamados/tests/test_competencia_paga_f7_fila.py:303, quem-mais-le=app/templates/chamados/disputa_admin.html:29 e app/core/views_ia.py:862, juizes novos=0, padrao=Single Writer Principle
```

## 11/12 17:21 · sessao 3139473de22a · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: rodar as sondas de leitura das linhas MEDIR | onde: bin/sonda_leitura.sh:59

OBRA 10 | SAIDA-SIMPLES 21 | MEDIR 25 | total 56. Hash da cópia [nao verificado].

```tsv
id	ja_faz	afeta	origem	veredito	prova
C6-TETO-MARCO-PENDENTE	PARCIAL: preserva o provisório, mas o veredito acusatório devolve viva antes de checar o marco.	COLAB [medir]: contar colabs/dias com cobrança antes do teto do marco. Exportado errado: nao consta.	NAO: a decisão depende do estado do marco no instante da cobrança.	MEDIR	app/chamados/juizes.py:1670,1681 | app/docs/BACKLOG.md:951
BACKFILL-UNICO	PARCIAL: há backfill de decisões e pauta pago × devido. Falta a porta comum de triagem e destino.	DINHEIRO [medir]: contar colabs/dias de cada fila e somar deltas por destino. Exportado errado: nao consta.	NAO: a lista é a saída. Antes, é preciso distinguir fato novo de mudança de regra e atribuir dono.	MEDIR	app/chamados/management/commands/backfill_decisoes_pergunta.py:47 app/pautas/management/commands/pauta_pago_x_devido_exportada.py:167 app/docs/BACKLOG.md:1096
L111-ORFAOS-DO-MOTOR	NAO: as duas defs seguem. A de feriado tem leitores atuais. Para HE100, achei só a definição em produção.	INSTRUMENTO [medir]: censar se a HE100 órfã já causa divergência de leitura. Efeito atual [nao verificado]. Exportado errado: nao consta.	NAO: é remoção de código após o censo. Preservar a função de feriado enquanto houver leitores.	MEDIR	app/ponto/calculador/regras.py:313,425,787 | app/ponto/motor_calculo_v2.py:355 | app/docs/BACKLOG.md:1332
O117	NAO: na célula com marcos nulos, previsto ainda desconta a pausa do template. Os dois cortes continuam em conflito.	COLAB: 0 casos na frota medida. As 75,12 h/27 colabs são da R4. Exportado errado: nao consta.	lista DP de exceções na grade, se aparecerem. A decisão entre 480 e 540 depende de corte.	SAIDA-SIMPLES	app/escala/utils.py:2457,2475 | app/docs/BACKLOG.md:1403
O105	NAO: a geração atual usa o fechamento lido e deriva o bloco de falta à parte.	DINHEIRO: 1 colab/1 dia, 1 → 0,5 falta na regeneração. Exportado errado: nao consta.	lista DP para conferir a linha divergente do TXT. Estabilidade geral exigiria uma fonte persistida.	SAIDA-SIMPLES	app/folha/views.py:237 | app/folha/export.py:844 | app/docs/BACKLOG.md:1415
O92	PARCIAL: o espelho usa carga da janela. A aprovação de falta ainda consulta previsto dia a dia.	INSTRUMENTO: 932 queries/27 colabs no caminho antigo e 69→48 na tela. Resta consulta por dia. Exportado errado: nao consta.	NAO: alimentar o juiz existente em lote na chamada residual.	OBRA	app/folha/porta_export.py:77 | app/ponto/models.py:895,898 | app/escala/utils.py:2391 | app/docs/BACKLOG.md:1559
O136	PARCIAL: o despacho veta rótulo partido sem vão. Falta reconhecer o partido rotulado comercial.	DINHEIRO: 2 colabs/2 vínculos ativos no sentido faltante, valor [medir]. Exportado errado: nao consta.	cadastro/lista DP dos 2 tipos para conferir jornada e rótulo. O despacho bidirecional exigiria o juiz.	SAIDA-SIMPLES	app/ponto/motor_calculo_v2.py:3961,3994 | app/docs/BACKLOG.md:1573
O178	PARCIAL: Pauta tem destinatário e permite prazo vazio. Falta usar os dois na fila.	COLAB: 1 colab/7 pautas sem prazo nem leitura na amostra, 759/957 abertas no total. Exportado errado: nao consta.	lista DP na aba Pautas. Preencher destinatário e prazo pelos campos existentes.	SAIDA-SIMPLES	app/pautas/models.py:76,90 | app/pautas/views.py:29,81 | app/docs/BACKLOG.md:1617
O229	PARCIAL: a janela lê marco e batida. O resumo ainda seleciona só chegada quando o motor publica saída também.	COLAB: 34 dias-colab na sombra, 9+9 nos dois grupos. [medir] união de colabs e deltas por ramo. Exportado errado: nao consta.	NAO: é preciso alinhar o marco usado pelo motor e o lido pelo espelho.	MEDIR	app/ponto/janela_he.py:390 | app/ponto/motor_calculo_v2.py:1943 | app/ponto/services/espelho.py:1297 | app/docs/BACKLOG.md:1650
FERIADO-DIA-CHAVE	PARCIAL: o fechamento já usa o dia da jornada. A alimentação ainda exige k no conjunto de feriados e os predicados diferem.	DINHEIRO [medir]: contar colabs/dias que divergem entre os predicados e somar rubricas. Exportado errado: nao consta.	NAO: os dois caminhos precisam julgar o mesmo dia pelo mesmo predicado.	MEDIR	app/ponto/calculador/regras.py:406,425 | app/ponto/calculador/alimentacao.py:611 | app/docs/BACKLOG.md:1717
FIO-E0-V4-E4-ESCRITORES	PARCIAL: há decisões e backfill E4b. A validação ainda projeta validada_em na pergunta.	COLAB [medir]: contar colabs/dias em que ato e projeção divergem. O censo inicial tem 16 portas. Exportado errado: nao consta.	NAO: a migração precisa manter leitores e atos coerentes durante a transição.	MEDIR	app/chamados/models.py:4642 | app/chamados/services/validacao.py:171 | app/chamados/management/commands/backfill_fio_morto_e4b.py:355 | app/docs/BACKLOG.md:2555
RETRATO-POR-EVENTO	PARCIAL: lavrador e frescor existem. O gatilho encontrado é o cron encadeado.	COLAB: 1 colab/dia na sombra. [medir] colabs/dias com retrato atrasado após ato. Exportado errado: nao consta.	NAO: a foto precisa ser lavrada após os atos de apuração, por empresa e competência.	MEDIR	app/config/crons.py:1687 | app/folha/retrato_folha.py:1405 | app/docs/BACKLOG.md:2752 (linha 2758 no anexo)
PILHA-DA-BATIDA-RECALCULO-INLINE	NAO: o evento de batida agenda recálculo mensal no on_commit, executado na pilha síncrona.	COLAB: 234–258 queries e ~250–320 ms/batida no ensaio. [medir] colabs/dias e p95 em prod. Exportado errado: nao consta.	NAO: o efeito mensal precisa sair da requisição para reduzir a latência da batida.	MEDIR	app/ponto/registro_batida.py:261 | app/ponto/services/fechamento.py:2194,2215 | app/docs/BACKLOG.md:816
IA-DOMINIO-POR-FERRAMENTA	PARCIAL: há mapa de ferramentas. A porta só verifica se existe alguma ação da união.	COLAB [medir]: censar ferramentas e empresas fora do escopo por perfil e colabs alcançados. Exportado errado: nao consta.	NAO: a autorização precisa ser aplicada por ferramenta e empresa a cada resposta.	MEDIR	app/core/ia_acoes.py:53,66 | app/core/views_ia.py:875 | app/docs/BACKLOG.md:822
DEGRAU-HE-100-CADASTRO	NAO: a separação de HE50 e HE100 usa 120 min fixos no motor.	DINHEIRO [medir]: contar colabs/dias com CCT de degrau diferente e somar delta por rubrica. Exportado errado: nao consta.	NAO: cadastrar na CCT requer que o motor leia o degrau.	MEDIR	app/ponto/motor_calculo_v2.py:3160,3439,3582 | app/core/regua_cct.py:297 | app/docs/BACKLOG.md:1038
ISENTO-FLAG-ATEMPORAL	NAO: o juiz lê a flag atual, sem vigência por dia ou competência.	COLAB [medir]: cruzar mudanças de isenção com dias antigos cujo veredito mudaria. Exportado errado: nao consta.	NAO: é preciso definir e ler a vigência histórica da isenção.	MEDIR	app/colaboradores/models.py:294 | app/core/constants.py:13,18 | app/ponto/services/espelho.py:605 | app/docs/BACKLOG.md:1105
GRADE-FOLGA-GERADOR	PARCIAL: gera a célula com a folga do vínculo corrente. O juiz de folga pessoal entre vínculos já existe.	COLAB [medir]: contar colabs/dias futuros gerados como trabalho com folga manual no vínculo anterior. Exportado errado: nao consta.	NAO: o gerador precisa ler a folga pessoal pelo juiz existente, mesmo depois da troca de vínculo.	MEDIR	app/ponto/portas/celula.py:1038 | app/escala/models.py:1321 | app/ponto/precedencia.py:212 | app/docs/BACKLOG.md:1120
P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO	PARCIAL: detecta implausibilidade e bloqueia sem confirmação. Com o booleano, segue sem motivo escrito.	COLAB [medir]: contar colabs/dias confirmados sem justificativa registrada. Exportado errado: nao consta.	validacao na porta validar_pergunta para exigir motivo e usar a trilha do ato.	SAIDA-SIMPLES	app/chamados/services/validacao.py:711,796 | app/chamados/services/acoes_disputa.py:23 | app/docs/BACKLOG.md:1134
AVISO-ATIVO-SEM-VINCULO-NO-DIA	PARCIAL: há alerta de ativo sem escala cadastrada. O detector pula a data sem vínculo vigente.	COLAB [medir]: contar ativos e dias sem vínculo vigente na janela de ponto. Exportado errado: nao consta.	aviso no alerta sem_escala com lista por dia e vínculo ausente para o DP.	SAIDA-SIMPLES	app/inteligencia/management/commands/gerar_alertas.py:113 | app/ponto/management/commands/detectar_ausencias.py:140 | app/docs/BACKLOG.md:1161
POSICAO-FALTAS-E-AUSENCIAS	PARCIAL: há leitores para cobertura, ausências e faltas em janela. Falta uma lista tipada para o DP.	COLAB [medir]: contar colabs/dias com falta ou ausência decidida na mesma janela. Exportado errado: nao consta.	lista DP no espelho, com tipo e decisão lidos das fontes existentes.	SAIDA-SIMPLES	app/ponto/services/espelho.py:585 | app/ponto/turnos.py:2620 | app/folha/export.py:169 | app/docs/BACKLOG.md:1200
O121	PARCIAL: a porta regenera com trilha. Há guarda de entrega e o wizard ainda fixa o ciclo na edição e assume 12x36 na criação.	COLAB: caso medido de 1 colab/31 dias. [medir] demais recuos vetados e vínculos de tipos afetados. Exportado errado: nao consta.	NAO: recuar vigência requer regeneração e trilha. A escolha obrigatória do ciclo cabe no wizard.	MEDIR	app/colaboradores/services/vinculo.py:330,352 | app/ponto/portas/celula.py:247 | app/escala/services/cadastro_tipo.py:14,156 | app/docs/BACKLOG.md:1397
HE-OCORRENCIA-COMO-LINHA	PARCIAL: a janela calcula pontas e há DecisaoHE. Falta a linha histórica por ocorrência produzida pela janela.	COLAB [medir]: contar colabs, dias e pontas fora do marco desde 09, conforme recorte. Exportado errado: nao consta.	NAO: consulta com histórico requer persistir as ocorrências produzidas pela janela.	MEDIR	app/ponto/janela_he.py:234,313 | app/ponto/models.py:1289 | app/docs/BACKLOG.md:1440
LOTE-ATRASO-ADMITIDO	PARCIAL: há delta da resposta e lote classe A. Falta lote específico de atraso admitido com teto e DIFF.	DINHEIRO [medir]: contar colabs/dias elegíveis e somar desconto sob o teto. Exportado errado: nao consta.	NAO: validar em lote exige aplicar a decisão a cada pessoa com trilha e prévia.	MEDIR	app/chamados/juizes.py:2155,2189 | app/chamados/services/validacao.py:1135,1299 | app/docs/BACKLOG.md:1453
O38	PARCIAL: o toast já distingue validação de ponto gravado e explica a recusa. Fio e agregação pedidos [nao verificado].	COLAB: 1 colab/1 pergunta no BO. Exportado errado: nao consta.	aviso no fio usando o motivo que a validação já devolve.	SAIDA-SIMPLES	app/chamados/services/acoes_disputa.py:42,50 | app/chamados/services/validacao.py:892 | app/docs/BACKLOG.md:1488
O43	PARCIAL: há trilha de login e reset pelo serviço. Falta a trilha de perda de sessão e a série JSON por requisição admin.	INSTRUMENTO: 1 perda de sessão em 19 logins, sem logout ou troca de senha registrados. Exportado errado: nao consta.	NAO: a requisição precisa registrar perda de sessão mesmo sem usuário autenticado.	OBRA	app/core/views.py:68 | app/core/credenciais.py:58 | app/core/middleware.py:85 | app/docs/BACKLOG.md:1493 | app/docs/PROMPTS.md:140
O96	NAO: o teto de pausa é constante de classe, com três valores.	COLAB [medir]: contar colabs/dias cuja classificação mudaria com o teto cadastrado. Exportado errado: nao consta.	NAO: campo em TipoEscala só resolve se o leitor de apuração consumir o valor.	MEDIR	app/ponto/motor_calculo_v2.py:550,826,3172,3806 | app/docs/BACKLOG.md:1556
O157	PARCIAL: aplica a tabela do art. 130, mas a contagem só lê falta aprovada.	COLAB: 7/1.046 períodos com projeção acima da tabela, 0 adquiridos/concedidos. Exportado errado: nao consta.	lista DP dos períodos em curso para conferir falta e suspensão. Corrigir a projeção exige ler ambos os tipos.	SAIDA-SIMPLES	app/ferias/services.py:405 | app/ferias/models.py:144,148 | app/docs/BACKLOG.md:1594
O269	PARCIAL: já há PDF do TXT pago e comando de pauta pago × devido. Relavra de 09 e publicação dos quatro deltas [nao verificado].	DINHEIRO [medir]: comparar O211, O263, HE-INTRA-DOBRADA e total com o TXT pago. Exportado errado: nao consta.	NAO: lista DP entrega diferenças. Ainda é preciso relavrar DiaPago e conservar o TXT com prova e reversão.	MEDIR	app/folha/pdf_export.py:3 | app/ponto/services/dia_pago.py:440 | app/pautas/management/commands/pauta_pago_x_devido_exportada.py:167 | app/docs/BACKLOG.md:1739
O270	PARCIAL: há piso mínimo de pausa. A indenização nos dois motores segue condicionada a duração >360 min.	DINHEIRO: 4 colabs/15 dias, valor [medir]. Exportado errado: nao consta.	lista DP dos 4 colabs e confirmação da pausa do tipo 471. A indenização automática exigiria cálculo.	SAIDA-SIMPLES	app/ponto/motor_calculo_v2.py:2084,3075,3538 | app/docs/BACKLOG.md:1740
O281	PARCIAL: anotar/retratar já agenda recálculo. A régua legais ainda só é usada no partido. Censo das 4 classes [nao verificado].	DINHEIRO [medir]: contar colabs/dias e delta por cada uma das 4 suspeitas. Exportado errado: nao consta.	NAO: primeiro provar os deltas. As classes cruzam CCT, motor e propagação de fatos.	MEDIR	app/ponto/registro_batida.py:371,383 | app/ponto/motor_calculo_v2.py:3417 | app/ponto/services/ausencia.py:195 | app/docs/BACKLOG.md:1752
O282	PARCIAL: há reversão de batida. Recálculo conserva aprovação e geofence ainda grava tipo.	COLAB [medir]: contar colabs/dias com aprovação ou alerta divergente após mudança de fato. Exportado errado: nao consta.	NAO: o estado derivado precisa ser invalidado ou revisto pelo ato que muda o fato.	MEDIR	app/ponto/registro_batida.py:402 | app/ponto/services/fechamento.py:1376 | app/ponto/services/geofence.py:313,320 | app/docs/BACKLOG.md:1753
ESCREVER-CORTA-PAUTA-EM-SILENCIO	PARCIAL: há divisor de pautas. A porta de escrita geral segue cortando em 500 caracteres.	INSTRUMENTO: 22 chamadores e texto medido de 561 caracteres. Exportado errado: nao consta.	validacao na porta de escrita para devolver erro com o tamanho ou chamar o divisor existente.	SAIDA-SIMPLES	app/pautas/services.py:126,208 | app/docs/BACKLOG.md:1821
PERCENTUAL-DO-NOTURNO-SEM-LEITOR	NAO: o percentual existe no cadastro e consta explicitamente sem efeito no cálculo.	DINHEIRO [medir]: contar colabs/dias noturnos com alíquota diferente de 20% e somar delta. Exportado errado: nao consta.	NAO: a alíquota já pode ser cadastrada. Falta leitor no caminho que calcula o valor.	MEDIR	app/core/models.py:45 | app/core/regua_cct.py:72,73 | app/docs/BACKLOG.md:1831
RUBRICA-DE-PRONTIDAO-INEXISTENTE	PARCIAL: existe catálogo de rubricas. Falta regra cadastrável de prontidão de intervalo com suas condições.	DINHEIRO [medir]: contar dias em postos elegíveis, excluir dispensas e somar valor da rubrica. Exportado errado: nao consta.	NAO: cadastrar percentual e condições só resolve com apuração por dia e leitura na folha.	MEDIR	app/folha/models.py:46,261 | app/colaboradores/models.py:261 | app/docs/BACKLOG.md:1837
FURO-APURADO-FALSE-EM-VEZ-DE-NONE	PARCIAL: NULL existe para a chamada inteira. Com lista filtrada, o dia ainda em voo sai False.	COLAB [medir]: contar colabs/dias lavrados False antes do teto da jornada. Exportado errado: nao consta.	NAO: a porta precisa receber e gravar o estado de apuração por dia.	MEDIR	app/ponto/services/fechamento.py:1117,1450 | app/ponto/services/dia_pago.py:378 | app/docs/BACKLOG.md:1838
ORIGEM-DISPUTA-S84-RETRO	PARCIAL: procedência reconhece a origem por exceção. O escritor a usa e ela segue fora das choices.	COLAB: 618 batidas na amostra. [medir] colabs/dias distintos. Exportado errado: nao consta.	validacao no vocabulário de Batida.origem. Declarar a origem do escritor e remover o rótulo paralelo.	SAIDA-SIMPLES	app/ponto/models.py:16 | app/ponto/services/procedencia_batida.py:35,46 | app/chamados/services/materializacao.py:1704 | app/docs/BACKLOG.md:1856
FALTA-EM-FOLGA-VIRA-NUNCA-BATEU	SIM: a falta aprovada de dia inteiro impede que o cartório force nunca_bateu.	COLAB: 1 caso citado. As 2.525 folgas/40 colabs são da classe ampla. Exportado errado: nao consta.	fecha: ja faz app/ponto/services/cartorio.py:1459,1513	SAIDA-SIMPLES	app/ponto/services/cartorio.py:1459,1513 | app/docs/BACKLOG.md:1861
ESMERIL-EXIGE-MEMOS-NO-TRY	NAO: a conferência exige memos dentro do try que suprime a assinatura na exceção.	INSTRUMENTO: o ramo de exceção suprime assinatura. Incidência [nao verificado]. Exportado errado: nao consta.	aviso explícito de memo ausente no próprio esmeril, junto da chamada de exige_memos.	SAIDA-SIMPLES	app/ponto/services/esmeril_espelho.py:173,178 | app/docs/BACKLOG.md:1899
SOMBRA-NAO-CABE-ANTES-DO-VIZINHO	PARCIAL: 72 min cabem com vizinho às 05:25. Com o teto medido de 5.188 s, a janela de 78 min volta a falhar.	INSTRUMENTO: 87 min orçados para 78 min de janela, 15 selos de cron afetados. Exportado errado: nao consta.	NAO: a duração e a janela precisam caber juntas. Seguir pelo ID CRON-NAO-CABE-SOMBRA-87-MIN.	OBRA	app/config/crons.py:219,266,270 | app/config/crons_duracao.json:78 | app/docs/BACKLOG.md:874,875
SUITE-DO-NUCLEO-ENTRA-NA-REGUA	NAO: suite monta app/. O pre-push confere rotas da mensageria. A suite de núcleo citada na raia falta na cópia.	INSTRUMENTO: 515 testes do núcleo fora da verificação obrigatória. Exportado errado: nao consta.	NAO: a régua e o pre-push precisam chamar a suite. Reaproveitar a porta já certificada na raia.	OBRA	bin/suite.sh:853 | bin/pre-push.sh:24 | bin/regua_rotas_mensageria.sh:21 | app/docs/BACKLOG.md:1331
O75	PARCIAL: recálculo usa a lista canônica. O DIFF para reclassificar partido ainda usa uma lista de 10 campos.	INSTRUMENTO: DIFF de 10 campos ocultou alterações em HE e DSR, 20 colabs revertidos. Exportado errado: nao consta.	NAO: usar o universo canônico nos comparadores e declarar eventual seleção reduzida.	OBRA	app/ponto/management/commands/recalcular_fechamento.py:54 | app/ponto/management/commands/diff_reclassificar_partido.py:90 | app/docs/BACKLOG.md:1546
O79	PARCIAL: há contratos e testes de casos. O selo geral de vocabulário permanece parcial segundo a L-088.	INSTRUMENTO [medir]: censar leitores que ainda usam furo como falta ou vice-versa. Exportado errado: nao consta.	NAO: para prevenir regressão entre leitores, o vocabulário precisa de uma verificação transversal.	MEDIR	app/docs/LEIS.md:120 | app/docs/BACKLOG.md:1550 | app/ponto/services/dia_pago.py:378
O196	PARCIAL: o DIFF da porta fotografa só FechamentoMensal. Há snapshot separado das duas tabelas para reversão da 10.	INSTRUMENTO: linhas motor 10.720→10.759, oráculo 7.703→9.221 na medida fora da porta. Exportado errado: nao consta.	NAO: a prova do DIFF precisa incluir as lavras DiaPago. Reusar a fotografia que já existe.	OBRA	app/ponto/management/commands/recalcular_fechamento.py:57 | bin/snapshot_relavratura_10_2026.py:26,34 | app/docs/BACKLOG.md:1635
PORTAO-FATURAMENTO-RESTO	PARCIAL: pré-fechamento conta bloqueios e marcos. A porta TXT mede alguns cruzamentos. Cobertura dos 14 [nao verificado].	COLAB [medir]: contar colabs/dias reprovados em cada condição ainda sem prova. Exportado errado: nao consta.	NAO: comparar os totais exige os leitores existentes. O DP pode conferir B2/B3 por lista.	MEDIR	app/folha/management/commands/pre_fechamento.py:46,61 | app/folha/porta_export.py:827 | app/docs/BACKLOG.md:1723 | app/docs/LEIS.md:141
O285	PARCIAL: o comando Python tem --lido. O wrapper de duas árvores só passa --recalcular.	INSTRUMENTO: a comparação pela porta sobrescreveu o gravado de referência na sombra. Exportado errado: nao consta.	NAO: a porta de comparação deve repassar a opção de leitura que o comando já oferece.	OBRA	bin/simular_folha.sh:73 | app/folha/management/commands/simular_folha.py:124,130 | app/docs/BACKLOG.md:1756
O293	PARCIAL: medir separa empresa e competência. O snapshot guarda a soma e cartao_x_txt, sem a parcela própria explícita.	INSTRUMENTO: a série não preserva separadamente os dois valores que a medição retorna. Exportado errado: nao consta.	NAO: guardar os dois valores já calculados no detalhe do snapshot existente.	OBRA	app/folha/porta_export.py:798,817,823 | app/docs/BACKLOG.md:1764
REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO	PARCIAL: snapshot e restauração cobrem os campos da lista CAMPOS, sem os 4 carimbos alterados.	INSTRUMENTO: 26/37 campos na foto e 4 campos escritos fora dela. Exportado errado: nao cons

[truncado em 20000 de 25685 caracteres]

## 11/12 17:19 · sessao 13855eca4b2f · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 20 | proximo: conferir as sondas com envelope somente leitura | onde: bin/sonda_leitura.sh:140

NAO-ACONTECE 4 · SAIDA-SIMPLES 2 · OBRA 0 · PENDENTE-SONDA 20 · total 26

```tsv
id	acontece	numero	veredito	prova
E1-PERGUNTA-AO-DP-CONTADOR	ACONTECE: casos escritos; confirmação do DP pendente	3 casos; alcance e export [nao verificado]	SAIDA-SIMPLES	JÁ: C17 HE 0/intra 60; ORIGEM: resposta escrita do DP/contador. app/docs/RELATO-ARQUIVO.md:48352 app/docs/BACKLOG.md:1032
O179	[nao verificado]	3 colabs históricos; 9.900 min previstos por colab	PENDENTE-SONDA	app/docs/BACKLOG.md:1618 app/ponto/turnos.py:1864
O180	[nao verificado]	102 colabs / 2.986 células históricos	PENDENTE-SONDA	app/docs/BACKLOG.md:1619 app/escala/alimentacao.py:213. A origem documentada é cadastro.
O216	[nao verificado]	15 e 73 são os grupos antigos; recontagem [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1652 app/ponto/turnos.py:1864. Falta a foto nominal dos grupos.
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	8069: candidato histórico ≤10,67 h / 8 dias	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:51539 e :51551. 8069 é desconto. TXT e causa atuais [nao verificado].
LOTE-VAZA-ENTRE-COLABS	[nao verificado]	1 colab-dia histórico; 0 x 7,86 h	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:49892 app/ponto/services/fechamento.py:627
GRADE-09-PAUTA	[nao verificado]	ensaio histórico: 11 células; entrega da pauta [nao verificado]	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:54805 app/docs/BACKLOG.md:1089. Sonda análoga em 10/11.
COL309-SETEMBRO	NAO-ACONTECE: regeneração aplicada e classe medida	1 colab / 27 células regeneradas	NAO-ACONTECE	app/docs/RELATO-ARQUIVO.md:48814, :48815 e :48818. Recálculo saiu em ato próprio.
CHAMADO-NASCE-EM-EXPORTADA	[nao verificado]	1 chamado histórico; alcance atual [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1288 app/chamados/juizes.py:2668 app/chamados/models.py:1276
COL369-TRES-RESTANTES	[nao verificado]	1 colab histórico; 3 achados	PENDENTE-SONDA	app/docs/BACKLOG.md:1307 app/ponto/tests/test_e3_completa_o_marco_manda.py:87. O selo cobre o papel do marco.
LOTE-1-PENDENTES	[nao verificado]	item 1 entregue: 42 colab-mês históricos; itens 2–5 [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1448 app/escala/services/fase_12x36.py:197
O147	[nao verificado]	3 colabs históricos; diferença em minutos [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1585 app/folha/export.py:400. Sonda análoga em 10/11.
REGEN-EXPORTADA-SEM-EFEITO	NAO-ACONTECE: a classe pré-aprovada expirou	janela até 25/10/2026 08:00	NAO-ACONTECE	app/docs/PROMPTS.md:1436 app/docs/BACKLOG.md:1697. O180 mede o estoque de células fora do vínculo.
O314	[nao verificado]	28 linhas no recorte histórico; dobra [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1785 app/folha/export.py:125 app/ponto/services/fechamento.py:887
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	[nao verificado]	1 colab faltava nas duas prévias históricas	PENDENTE-SONDA	app/docs/BACKLOG.md:1829 app/folha/management/commands/simular_folha.py:129
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF	ACONTECE: conferência documental dos quatro segue sem prova na cópia	4 instrumentos; colabs/dias atuais e export [nao verificado]	SAIDA-SIMPLES	JÁ: a régua lê cadastro; ORIGEM: anexar fontes e conferir enquadramento com DP. app/core/regua_cct.py:366 app/docs/BACKLOG.md:1830
H12H06-SEPARA-E-CRONTAB	NAO-ACONTECE: etapa A e cron feitos; etapa B aplicada	22 colabs no pré/pós; 28 ausências aplicadas; repetição 0	NAO-ACONTECE	app/docs/BACKLOG.md:2091 e :2094 app/docs/RELATO-ARQUIVO.md:48638 e :48642
GATE-EXPORT-10	[nao verificado]	58 colabs / 184 dias / 124,45 h históricos	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:49569 e :46300. Fecho manual registrado; TXT vigente atual [nao verificado].
O294	[nao verificado]	2 matrículas históricas; autoria [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1765 app/folha/services/vigia_txt.py:120. Sonda análoga em 10/11.
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	[nao verificado]	contagem histórica da aplicação: 1 → 0	PENDENTE-SONDA	app/docs/BACKLOG.md:1828 app/core/regua_cct.py:353. Com regime fora de CCT, a régua usa o piso.
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	[nao verificado]	colabs, dias e horas por rubrica [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1843 app/core/regua_cct.py:153. JSP é mensurável; faltam fontes para as hipóteses CCT.
HJ-INGESTAO-0511	NAO-ACONTECE: ingestão e classificação publicadas	80 unidades; 50 casadas; 30 sem pessoa/dia	NAO-ACONTECE	app/docs/RELATO-ARQUIVO.md:55377 a :55393. Os encaminhamentos por unidade seguem separados.
ESPURIA-E-O-QUE-E	[nao verificado]	477 dias prod; 466 sombra; 72 casos de estrutura na sombra	PENDENTE-SONDA	app/docs/RELATO-ARQUIVO.md:47608 a :47614 app/ponto/motor_calculo_v2.py:717
AUDITORIA-0911	[nao verificado]	universos históricos 1.177 / 4.323 / 7.716; resíduos atuais [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:2733 app/docs/RELATO-ARQUIVO.md:47137 app/chamados/services/materializacao.py:603
BUG-APP-SESSAO-401	[nao verificado]	1 caso histórico / 3 plantões; alcance atual [nao verificado]	PENDENTE-SONDA	app/api/credencial.py:216 app/docs/RELATO-ARQUIVO.md:19745. API distingue o 401; aviso ao usuário depende de smoke.
CARIMBO-QUE-A-CELULA-DESMENTE	[nao verificado]	colabs, dias e efeito em folha [nao verificado]	PENDENTE-SONDA	app/docs/BACKLOG.md:1802 app/chamados/reconciliador.py:753 app/ponto/tests/test_o261e_f1c4_ressuscita_pergunta_ao_c6.py:156
```

A cópia segue o formato de `git archive` do wrapper. A identidade do hash e a execução das sondas em PROD ficam [nao verificado]. O envelope padrão escreve arquivos de apoio e altera a role e os grants. Os blocos abaixo são para um envelope já provisionado que só lê. Outubro e novembro seguem o corte de cada empresa, inclusive quando outubro recebe dias civis de setembro. O recorte análogo deixa os fatos específicos da competência 09 pendentes. `bin/codex_pergunta.sh:860` `bin/codex_pergunta.sh:877` `bin/sonda_leitura.sh:121` `bin/sonda_leitura.sh:140` `bin/sonda_leitura.sh:157` `app/ponto/janelas.py:22`

```python
# O179
from collections import defaultdict
from django.utils import timezone
from folha.export import janela_competencia
from ponto.models import FechamentoMensal
from ponto.turnos import batidas_apuraveis, realizado_do_dia, turnos_do_colab

for mes in (10, 11):
    grupos = defaultdict(list)
    for f in FechamentoMensal.objects.filter(
        ano=2026, mes=mes, minutos_previstos__gt=0, horas_trabalhadas=0
    ).select_related("colaborador__empresa").iterator():
        c = f.colaborador
        ini, fim = janela_competencia(c.empresa, mes, 2026)
        ts = turnos_do_colab(c, ini, fim)
        pares = {t.data_turno for t in ts}
        dias = pares | set(batidas_apuraveis(c).filter(
            timestamp__date__range=(ini, fim)).dates("timestamp", "day"))
        if dias:
            minutos = sum(realizado_do_dia(c, d, turnos=ts).minutos or 0 for d in pares)
            grupos["par_com_horas" if minutos else "sem_horas_pareadas"].append(
                (c.pk, len(dias), f.minutos_previstos, minutos))
    for classe, rows in grupos.items():
        print(mes, classe, len({r[0] for r in rows}),
              sum(r[1] for r in rows), sum(r[2] for r in rows), sum(r[3] for r in rows))
    if not grupos:
        print(mes, "candidatos", 0, 0, 0, 0)
```

```python
# O180
from collections import defaultdict
from django.db.models import F
from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, janela_competencia

for mes in (10, 11):
    grupos = defaultdict(set)
    for emp in Empresa.objects.all():
        ini, fim = janela_competencia(emp, mes, 2026)
        qs = CelulaDia.objects.filter(colaborador__empresa=emp, data__range=(ini, fim),
                                     data__gt=F("escala_geradora__data_fim"))
        for cid, dia in qs.values_list("colaborador_id", "data").iterator():
            grupo = tuple(competencia_fechada_para_celula(emp.pk, mes, 2026, cid, fontes=True))
            grupos[grupo].add((cid, dia))
    for grupo, pares in grupos.items():
        print(mes, grupo or "aberta", len({c for c, _ in pares}), len(pares))
    if not grupos:
        print(mes, "candidatas", 0, 0)
```

```python
# O216
# Reconta a foto disponível. A composição dos grupos originais fica [nao verificado].
from collections import Counter, defaultdict
from colaboradores.models import Empresa
from folha.export import janela_competencia
from ponto.models import DiaPago, TurnoMaterializado
from ponto.turnos import realizado_do_dia, turnos_do_colab

for mes in (10, 11):
    grupos = defaultdict(dict)
    for emp in Empresa.objects.all():
        ini, fim = janela_competencia(emp, mes, 2026)
        pagos = DiaPago.objects.filter(colaborador__empresa=emp, ano=2026, mes=mes,
                                       tipo="dia", versao="motor").select_related("colaborador")
        for c in {p.colaborador_id: p.colaborador for p in pagos}.values():
            velho = Counter(TurnoMaterializado.objects.filter(colaborador=c, data_turno__range=(ini, fim))
                            .values_list("data_turno", "entrada_id", "saida_id"))
            ts = turnos_do_colab(c, ini, fim)
            novo = Counter((t.data_turno, getattr(t.entrada, "pk", None),
                            getattr(t.saida, "pk", None)) for t in ts)
            for d in {k[0] for k in (velho - novo) + (novo - velho)}:
                grupos["pareamento_diverge"][c.pk, d] = realizado_do_dia(c, d, turnos=ts).minutos or 0
            for p in pagos.filter(colaborador=c, minutos_realizados=0):
                r = realizado_do_dia(c, p.data, turnos=ts)
                chave = "zero_sem_turno" if r.sem_turno else "zero_com_turno"
                grupos[chave][c.pk, p.data] = r.minutos or 0
    for chave in ("pareamento_diverge", "zero_sem_turno", "zero_com_turno"):
        pares = grupos[chave]
        print(mes, chave, len({c for c, _ in pares}), len(pares), sum(pares.values()))
```

```python
# RETIFICACAO-DA-10-8069-PRIMEIRO
# Vigente x cálculo em memória. Diferença é candidata; a atribuição de causa fica [nao verificado].
import logging
from colaboradores.models import Empresa
from folha.export import (agregar_export_dominio, competencia_entregue, eventos_do_fechamento_da_competencia,
                          rubrica_atraso_parcial)
from ponto.models import DiaPago
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
for mes in (10, 11):
    for emp in Empresa.objects.filter(pk__in=(2, 3, 4)):
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True)
        if txt is None or not txt.conteudo:
            print(mes, emp.pk, "TXT_comparavel", 0)
            continue
        pago = agregar_export_dominio(txt.conteudo.splitlines())
        devido = recalcular_fechamento_mes(mes, 2026, empresa_id=emp.pk, somente_leitura=True,
                                            calcular_devido=True, retornar_objeto=True, propagar_falha=True)
        for rub, evento in (("8069", "atraso_diurno"), ("0243", "intrajornada_diurna")):
            dif = {}
            for cid, f in devido.items():
                mat = (f.colaborador.codigo_dominio or "").strip().zfill(10)
                if mat in pago:
                    esperado = dict(eventos_do_fechamento_da_competencia(f)).get(evento, 0)
                    delta = round(esperado * 100) - pago[mat].get(rub, 0)
                    if delta:
                        dif[cid] = delta / 100
            dias = DiaPago.objects.filter(ano=2026, mes=mes, tipo="dia", versao="motor",
                                          colaborador_id__in=dif)
            n = sum(bool(rubrica_atraso_parcial(d.horas_atraso, d.horas_saida_antecipada)
                         if rub == "8069" else d.horas_intra_indenizada) for d in dias)
            print(mes, emp.pk, rub, len(dif), n,
                  round(sum(v for v in dif.values() if v > 0), 2),
                  round(sum(v for v in dif.values() if v < 0), 2))
```

```python
# LOTE-VAZA-ENTRE-COLABS
# Compara os períodos do motor em memória, antes da escrita de DiaPago.
import logging
from collections import Counter
from unittest.mock import patch
from django.utils import timezone
from colaboradores.models import Empresa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.services import fechamento as f
from ponto.services.dia_pago import _dia_de

logging.disable(logging.CRITICAL)
original = f.apurar_por_fatia
agora = timezone.now()

def apurar(mes, emp, ids=None):
    vistos = {}

    def observar(colab, *args, **kwargs):
        ap = original(colab, *args, **kwargs)
        vistos[colab.pk] = ap.resultado
        return ap

    with patch.object(f, "apurar_por_fatia", observar):
        mensais = f.recalcular_fechamento_mes(
            mes, 2026, empresa_id=emp.pk, colaborador_ids=ids, somente_leitura=True,
            calcular_devido=True, agora=agora, propagar_falha=True)
    dias = Counter()
    for cid, r in vistos.items():
        for p in periodos_do_resultado(r):
            dias[cid, _dia_de(p, r.dia_da_jornada)] += p.minutos_trabalhados
    return mensais, dias

for mes in (10, 11):
    distintos, pares, delta = set(), set(), 0
    for emp in Empresa.objects.filter(ativa=True):
        lote, dias_lote = apurar(mes, emp)
        for cid in lote:
            _, solo = apurar(mes, emp, [cid])
            dias = {k for k in dias_lote if k[0] == cid} | set(solo)
            for k in dias:
                d = solo[k] - dias_lote[k]
                if abs(d) > 0.01:
                    distintos.add(cid)
                    pares.add(k)
                    delta += abs(d)
    print(mes, "trabalhadas_min_delta_absoluto", len(distintos), len(pares), round(delta, 2))
```

```python
# GRADE-09-PAUTA
# Recorte análogo. Mostra gravado x devido em 10/11; entrega histórica [nao verificado].
import logging
from collections import defaultdict
from colaboradores.models import Empresa
from folha.export import competencia_entregue, eventos_do_fechamento_da_competencia
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
for mes in (10, 11):
    grupos = defaultdict(dict)
    for emp in Empresa.objects.all():
        if not competencia_entregue(emp.pk, mes, 2026):
            continue
        antes = FechamentoMensal.objects.filter(ano=2026, mes=mes, colaborador__empresa=emp)
        depois = recalcular_fechamento_mes(mes, 2026, empresa_id=emp.pk, somente_leitura=True,
                                            calcular_devido=True, retornar_objeto=True, propagar_falha=True)
        for f in antes.select_related("colaborador"):
            d = depois.get(f.colaborador_id)
            if d is None:
                continue
            pago = dict(eventos_do_fechamento_da_competencia(f))
            devido = dict(eventos_do_fechamento_da_competencia(d))
            for rub in pago.keys() | devido.keys():
                delta = round(devido.get(rub, 0) - pago.get(rub, 0), 2)
                if delta:
                    grupos[rub][f.colaborador_id] = delta
    for rub, dif in grupos.items():
        dias = DiaPago.objects.filter(ano=2026, mes=mes, tipo="dia", versao="motor",
                                      colaborador_id__in=dif).count()
        print(mes, rub, len(dif), dias, round(sum(dif.values()), 2))
    if not grupos:
        print(mes, "rubricas_com_delta_mensal", 0)
```

```python
# CHAMADO-NASCE-EM-EXPORTADA
from collections import defaultdict
from datetime import date
from django.db.models import Q
from chamados.juizes import competencia_do_chamado
from chamados.models import ChamadoColaborador
from folha.models import ExportacaoDominio

emissores = {"batida_ausente", "turno_aberto", "disputa_supervisao", "disputa_supervisao_manual",
             "sem_previsao_escala", "ausencia_colab", "justificativa", "justificativa_colab",
             "app_colaborador", "batida_fora_horario", "regularizacao_externa"}
grupos = defaultdict(set)
exports = ExportacaoDominio.objects.filter(ano=2026, mes__in=(10, 11))
for ch in ChamadoColaborador.objects.filter(criado_em__date__gte=date(2026, 9, 2)).select_related(
    "colaborador__empresa", "celula"
).iterator():
    cc = competencia_do_chamado(ch)
    if not cc or cc.ano != 2026 or cc.mes not in (10, 11):
        continue
    vigente_no_ato = exports.filter(empresa_id=ch.colaborador.empresa_id, mes=cc.mes,
                                     gerado_em__lte=ch.criado_em).filter(
        Q(invalidada_em=None) | Q(invalidada_em__gt=ch.criado_em)).exists()
    if vigente_no_ato:
        origem = ch.modulo_origem if ch.modulo_origem in emissores else "outros"
        grupos[cc.mes, origem].add((ch.colaborador_id, cc.dia))
for mes in (10, 11):
    linhas = [(origem, pares) for (m, origem), pares in grupos.items() if m == mes]
    for origem, pares in linhas or [("total", set())]:
        print(mes, origem, len({c for c, _ in pares}), len(pares))
```

```python
# COL369-TRES-RESTANTES
from django.db.models import F
from colaboradores.models import Colaborador
from escala.models import CelulaDia, EscalaColaborador
from folha.export import janela_competencia
from ponto.juiz_batida import periodos_do_dia
from ponto.models import DiaPago

for c in Colaborador.objects.filter(pk=369).select_related("empresa"):
    for mes in (10, 11):
        ini, fim = janela_competencia(c.empresa, mes, 2026)
        celulas = CelulaDia.objects.filter(colaborador=c, data__range=(ini, fim))
        dias_tipo = set()
        for cel in celulas.filter(escala_geradora__isnull=False).select_related("escala_geradora__tipo_escala"):
            r = periodos_do_dia(cel, cel.escala_geradora.tipo_escala, conferir_tipo_nominal=True)
            if any(p.get("tipo_divergente") for p in r.get("papeis", ())):
                dias_tipo.add(cel.data)
        pagos = DiaPago.objects.filter(colaborador=c, ano=2026, mes=mes, versao="motor", tipo="dia")
        zero = list(pagos.filter(horas_trabalhadas__gt=0, minutos_realizados=0))
        intra = list(pagos.filter(data__in=dias_tipo))
        dias_vig = celulas.filter(escala_geradora__data_fim__lt=F("escala_geradora__data_inicio")).count()
        inv = EscalaColaborador.objects.filter(colaborador=c, data_inicio__range=(ini, fim),
                                                data_fim__lt=F("data_inicio")).exists()
        print(mes, "0243_tipo_divergente", int(bool(dias_tipo)), len(dias_tipo),
              round(sum(d.horas_intra_indenizada for d in intra), 2))
        print(mes, "trabalhadas_realizado_zero", int(bool(zero)), len(zero),
              round(sum(d.horas_trabalhadas for d in zero), 2))
        print(mes, "vinculo_invertido_na_janela_ou_na_celula", int(inv or dias_vig > 0), dias_vig)
```

```python
# LOTE-1-PENDENTES
# (2) Contrafactual usa o cadastro atual. Datas, pautas e autorizações fora do recorte ficam [nao verificado].
import logging
from collections import defaultdict
from unittest.mock import patch
from core import regua_cct
from colaboradores.models import Empresa
from escala.services.fase_12x36 import dias_de_fase_as_of
from folha.export import eventos_do_fechamento_da_competencia, janela_competencia
from ponto.models import Ausencia, DiaPago, FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.turnos import batidas_apuraveis, datas_da_ausencia

logging.disable(logging.CRITICAL)
original = regua_cct.regua_para

def forcar_clt(c, *args, **kwargs):
    empresa = c.empresa
    anterior = empresa.regime_trabalhista
    empresa.regime_trabalhista = "clt"
    try:
        return original(c, *args, **kwargs)
    finally:
        empresa.regime_trabalhista = anterior

for mes in (10, 11):
    grupos = defaultdict(set)
    fase = set()
    fora_admissao = set()
    f

[truncado em 20000 de 40943 caracteres]

## 11/12 17:14 · sessao ccf455bc9ea7 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter TXT comparavel de SDF e intermitente nas competencias 10 e 11 | onde: app/docs/BACKLOG.md:1747
O277	0	0	0	0	nao-medido	OBRA	app/docs/BACKLOG.md:1747 define o recorte SDF e intermitente. Na sonda, ambos zeram em 10, 11 e 10+11. Os 125 colabs e 281 dias são de semanal_sem_flag_sdf. Com sem_txt_comparavel, a condição de ausência de dinheiro errado exportado fica [nao verificado]. Aplica-se o «senao OBRA» do corte em x_aval.txt:2. Comentário de O277.py:1 [nao verificado].

## 11/12 17:13 · sessao 0ef81f25f8c0 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar se cabe na origem | onde: x_aval.txt:2
O10	16	18	33	36	nao-medido	OBRA	`pedido_sem_par` na saída raspada: 16 colabs e 17 dias em 10, 18 colabs e 19 dias em 11, 33 distintos e 36 dias no total. O total supera o corte de x_aval.txt:2. A saída registra `sem_txt` 16/18 e 0200 mensal zerado. Erro em TXT já entregue [nao verificado] (app/folha/models.py:86). O10 consta em app/docs/GRADE-MESTRA.md:204. Comentário inicial de O10.py [nao verificado].

## 11/12 17:13 · sessao 669753a9e715 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A c61 está na cópia, com o diff, os mutantes e a mensagem de commit em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1). [nao verificado]

- As ausências passaram a usar o usuário da fixture do próprio alias. O FAIL do feriado também era de fixture. O vínculo precisava declarar folga no feriado. [Ausências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/ponto/tests/test_folha_online_defasagem.py:163) · [Feriado](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/ponto/tests/test_folha_online_defasagem.py:680)
- O reconciliador agora propaga a falha já identificada no pai, preservando sua origem nos dois eventos pendentes. [Reconciliação](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/chamados/reconciliador.py:1220)
- `TipoEscala.save()` valida a unicidade no banco da gravação. Zero modelos herdam esse save. O novo RED grava o mesmo PK e código em dois aliases. O mutante restaura a consulta pelo manager padrão e faz o segundo save falhar. [Validação](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/escala/models.py:807) · [RED](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/ponto/tests/test_folha_online_defasagem.py:130)

Passaram 74 testes sem banco, a compilação em memória e `git diff --check`. As 290 asserções existentes foram preservadas. O recorte PostgreSQL e a reaplicação dos cinco mutantes na pista ficam com o Code [nao verificado]. [Conferência](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:29) [nao verificado]

## 11/12 17:12 · sessao f74f2dd5bbb2 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir os valores nos TXT entregues de 10 e 11/2026 | onde: app/folha/models.py:86
JV1-MERGE-FILA	0	0	0	0	nao-medido	OBRA	ID em app/docs/BACKLOG.md:2774. Raspado traz 0/0 em cada competência e 0 na união. Script da sonda [nao verificado]. Dinheiro exportado [nao verificado], então o requisito de SAIDA-SIMPLES do x_aval.txt:2 fica pendente.

## 11/12 17:11 · sessao fb7592f015f4 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os valores exportados dos 5 dias | onde: app/docs/GRADE-MESTRA.md:60
JUIZ-DE-DONO-DO-DIA	1	1	1	5	nao-medido	OBRA	Saída fornecida: `10 sem_dono_na_lista 1 4`, `11 sem_dono_na_lista 1 1`, `10+11 1 5`. Os `ERROR` registram divergência e o cálculo segue até o retorno (app/chamados/services/materializacao.py:606, app/chamados/services/materializacao.py:611, app/core/observ.py:79). Ausência de dinheiro errado exportado [nao verificado]. Aplica-se o «senão» do corte (x_aval.txt:2). Comentário da primeira linha do script [nao verificado].

## 11/12 17:10 · sessao 259c57b56841 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir o adicional noturno exportado nas CCTs sem faixa | onde: app/folha/export.py:461
JANELA-DO-NOTURNO-CRAVADA	0	0	0	0	nao-medido	OBRA	Saída raspada de 10 e 11 com `0 0` em cada mês e `10+11 0 0` no total. Dinheiro exportado errado [nao verificado]. Pelo corte de x_aval.txt:2, falta comprovar a condição financeira para SAIDA-SIMPLES.

## 11/12 17:06 · sessao 286947b9d124 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar a pergunta (3) do aval | onde: app/docs/BACKLOG.md:1688
INTERVALO-DECLARADO	70	82	82–152	340	nao-medido	OBRA	saída fornecida:3 e saída fornecida:5 registram 157 + 183 dias com saída ausente e retorno batido, recorte de app/docs/BACKLOG.md:1688. O mínimo de 82 colabs já supera o corte de x_aval.txt:2. Total distinto exato, comentário da primeira linha do script e dinheiro errado efetivamente exportado [nao verificado].

## 11/12 17:06 · sessao 9c4f12755c00 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: devolver ACONTECE a VIVA para as 3 perguntas do ENTRADA-DE-OBRA e sondar MEDIR | onde: app/ponto/services/cartorio.py:1513

NAO-ACONTECE=32 | ACONTECE=20 | MEDIR=10 | total=62. Linhas conferidas na cópia. Hash Git [nao verificado]. bin/codex_pergunta.sh:34

```tsv
id	veredito	prova	sonda_se_medir
FALTA-EM-FOLGA-VIRA-NUNCA-BATEU	ACONTECE	app/escala/utils.py:1332 mantém folga com falta aprovada. app/ponto/services/cartorio.py:1472 e :1513 ainda forçam nunca_bateu nesse ramo antes do horizonte 11/2026 (:306).	-
HE100-SEM-PREVISTO-SOZINHA	NAO-ACONTECE	app/ponto/motor_calculo_v2.py:1655 zera a HE no caso da janela. A exceção de feriado elegível está em :1651. app/ponto/services/espelho.py:753 publica a pendência.	-
ESMERIL-EXIGE-MEMOS-NO-TRY	ACONTECE	app/ponto/services/esmeril_espelho.py:174 exige memos dentro do try. :178 engole a exceção e omite A1/A6.	-
H12H06-SEPARA-E-CRONTAB	MEDIR	app/ponto/management/commands/rederivar_minutos_h06_comp11.py:196 entrega o comando B. Execução na base [nao verificado].	11/2026: ler ponto_ausencia.minutos e identidade por PK da LISTA. Igual ao alvo limpa o registro, valor antigo comprova passivo, identidade alterada exige revisão.
SOMBRA-NAO-CABE-ANTES-DO-VIZINHO	ACONTECE	app/config/crons_duracao.json:78 traz 5.188 s. app/config/crons.py:219 e :266 dão 87 min para 78 min de janela. bin/crons.sh:27 recusa no check.	-
ODOMETRO-DE-REGRAS	NAO-ACONTECE	app/docs/BACKLOG.md:962. Dinheiro é predicado textual do controle de tamanho e duplicidade das instruções internas.	-
ADR-0003-CELULA-TRES-NATUREZAS	NAO-ACONTECE	app/docs/ADR/0003-celula-tres-naturezas.md:20 e :31 documentam fato, referência viva e fotografia do exportado. O selo é obra futura em :125.	-
CONTENCAO-QUE-MORDE-V2	NAO-ACONTECE	app/docs/BACKLOG.md:1023. TXT é o contrato de execução e revisão dos agentes.	-
CODS-ORFAO14H-SEM-GATILHO	NAO-ACONTECE	app/config/crons.py:367 aciona o vigia e app/ponto/services/vigia_de_hora.py:173 e :183 reavaliam marcos vencidos. A renomeação pendente é de teste.	-
CODEX-LICOES	NAO-ACONTECE	app/docs/BACKLOG.md:1113. Tokens são da leitura do Codex e TXT é o contrato de lições.	-
CODEX-RETORNO-0511	NAO-ACONTECE	app/docs/BACKLOG.md:1204. Tokens medem o uso semanal da leitura automática.	-
GATE-EXPORT-10	MEDIR	app/folha/views.py:136 exige a porta. app/folha/porta_export.py:723 inclui HE quando a trava está ligada. Situação da 10 [nao verificado].	10/2026 emp2–4: TXT vigente e último MetricaSnapshot. Vigente encerra o gate. Sem TXT, detalhe.he_pendente_trava=true com dias confirma trava, zero afasta HE, sem carimbo é inconclusivo.
FILA-FORA-DO-BLOCO-QUE-O-HOOK-LE	NAO-ACONTECE	bin/gerar_backlog.py:119 e app/docs/BACKLOG.md:1247. Export está no ID usado como exemplo de linha de fila. Falta é a guarda do gerador.	-
~~PROVA-DOMINIO~~	NAO-ACONTECE	app/docs/BACKLOG.md:1268 registra o cancelamento do comparativo com recibos antigos. Domínio identifica a fonte do comparativo.	-
SUITE-DO-NUCLEO-ENTRA-NA-REGUA	ACONTECE	bin/regua.sh:167 e bin/pre-push.sh:186 chamam a suíte do core. O teste de autenticação em mensageria/nucleo/tests/test_api_perguntar.py:50 segue fora das duas portas.	-
O237	NAO-ACONTECE	bin/r5_idempotencia_frota.sh:16 e app/docs/BACKLOG.md:1373. Folha é objeto de simulação. Falta é o selo que exige a porta única da sombra.	-
O242	NAO-ACONTECE	bin/tests/test_furo_encadeado_ao_cartorio.sh:18 e app/docs/BACKLOG.md:1378. Domínio aparece no nome de um elo. Dinheiro é a nota de escopo do selo da corrente.	-
O212	NAO-ACONTECE	bin/sombra_incremental.sh:33 e :68. A FK ausente quebra a réplica de ensaio. Senha remete ao contexto de conexão da cópia.	-
O42	NAO-ACONTECE	bin/fabricante_alvo.py:105, :135 e :259 aplicam seleção e ordem. bin/pre-push.sh:186 passa a credencial por arquivo de ambiente.	-
O64	NAO-ACONTECE	app/docs/BACKLOG.md:1530 e app/folha/export.py:1439. O achado é a paridade do contador de inconsistências. Dinheiro aparece no contexto do apply.	-
O75	ACONTECE	app/ponto/management/commands/diff_reclassificar_partido.py:90 fixa 10 campos. HE100 noturna e DSR ficam de fora do DIFF.	-
O79	ACONTECE	app/ponto/services/espelho.py:369 e :1326 usam a mesma lista para furo apurado e falta no recorte sem lavratura parcial. app/docs/LEIS.md:120 registra cobertura parcial.	-
O132	NAO-ACONTECE	bin/crons_duracao.py:43 e :75 tratam amostras de cron. Dinheiro aparece na nota de escopo em app/docs/BACKLOG.md:1569.	-
O165	NAO-ACONTECE	app/docs/PROMPTS.md:860 registra o censo da separação de auth. TXT é a lista de sítios usada no censo em app/docs/BACKLOG.md:1603.	-
O187	NAO-ACONTECE	bin/gerar_mapa_juizes.py:38 e app/docs/BACKLOG.md:1626. Fechamento nomeia os campos inventariados no mapa de leitores.	-
O196	ACONTECE	app/ponto/management/commands/recalcular_fechamento.py:57 fotografa só FechamentoMensal. app/ponto/services/fechamento.py:1425 também grava DiaPago.	-
PORTAO-FATURAMENTO-RESTO	ACONTECE	bin/gerar_estado.py:420 publica os placares existentes. bin/placar_code.sh:187 ainda deixa foto × vivo à parte, sem o quadro N/15 de app/docs/LEIS.md:141.	-
O285	ACONTECE	bin/simular_folha.sh:73 força --recalcular na sombra. app/folha/management/commands/simular_folha.py:123 grava e :130 oferece leitura.	-
O293	ACONTECE	app/folha/porta_export.py:798 separa as falhas. :817 grava a soma e :819 monta o detalhe sem as duas parcelas.	-
O294	MEDIR	app/folha/models.py:86 e app/folha/services/vigia_txt.py:253 permitem comparar. Reincidência e autoria do episódio original [nao verificado].	11/2026 emp4: ExportacaoDominio.conteudo vigente × TXT do FechamentoMensal. 0270→0243 reproduz a classe, igual limpa só o recorte, sem TXT é inconclusivo.
O299	NAO-ACONTECE	bin/gerar_backlog_topo.py:31 rotula obras. Dinheiro está no contexto da nota de escopo em app/docs/BACKLOG.md:1770.	-
O301	NAO-ACONTECE	app/ponto/tests/test_o280_bateria_da_lei.py:1114 confere o catálogo de testes. Dinheiro está na nota de escopo em app/docs/BACKLOG.md:1772.	-
O302	NAO-ACONTECE	bin/suite.sh:895 executa testes. Dinheiro está na nota de escopo da identificação dos containers de teste em app/docs/BACKLOG.md:1773.	-
O303	NAO-ACONTECE	app/ponto/motor_calculo_v2.py:3062, :3204 e :3526 carimbam períodos fechados. Segurança nomeia o invariante do teste em app/docs/BACKLOG.md:1774.	-
CITACAO-POR-LINHA-DERIVA	NAO-ACONTECE	app/core/configuracao_efeito.py:88 e app/docs/BACKLOG.md:1793. Fechamento exemplifica trecho localizado por citação de código.	-
TRAVA-FILA1-STRING-E-TRUTHY	NAO-ACONTECE	bin/gerar_avais.py:60 ordena avais. Export é parte do ID de exemplo e falta é a guarda de tipo em app/docs/BACKLOG.md:1811.	-
CELULA-DE-ESTADO-TEM-FORMA	NAO-ACONTECE	bin/hook_stop_fila1.py:427 lê o backlog. Fechamento é estado da obra e falta refere-se ao selo de formato em app/docs/BACKLOG.md:1812.	-
REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO	ACONTECE	bin/snapshot_relavratura_10_2026.py:31 e bin/restore_relavratura_10_2026.py:81 omitem os quatro carimbos gravados em app/ponto/services/fechamento.py:1411.	-
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	MEDIR	app/core/services/aplicacao_convencao.py:120 admite gravar ativo. app/core/regua_cct.py:354 e :363 ignoram a aplicação fora de CCT. Cadastro vigente [nao verificado].	11/2026: core_aplicacaoconvencao.ativo com empresa.regime_trabalhista≠cct e sindicato vigente. >0 confirma cadastro ativo ignorado, 0 limpa o recorte.
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	MEDIR	app/core/regua_cct.py:182 e app/ponto/models.py:416 mostram a régua e as horas apuradas. Comparação com prática e pagamento [nao verificado].	10/2026: por grupo, CelulaDia.ata e FechamentoMensal.horas_noturnas × horas pagas e devidas pela régua confirmada. Devido maior confirma diferença, igualdade afasta, sem pago é inconclusivo.
BREAKER-COSMETICO-DISPARA-SEM-CONTADOR	NAO-ACONTECE	app/core/service_class.py:70 limita rotas cosméticas com 503. HE era o contexto da investigação, e falta é a contagem desses disparos.	-
CODEX-BANCO-DIRETO	ACONTECE	bin/codex_pergunta.sh:877 usa envelope e :883 raspa o resultado. bin/sonda_leitura.sh:42 usa papel leitor comum. Falta a via direta com papel dedicado.	-
HJ-INGESTAO-0511	MEDIR	app/chamados/services/tarefa_do_dia.py:1226 fornece o estado. Unidades e conferência dos 56 relatos [nao verificado].	11/2026: cruzar pessoa/dia dos HJ raspados com Colaborador.id e CelulaDia.data e ler tarefa_do_dia. Vínculo único com estado fecha a unidade, ausência ou ambiguidade mantém pendente.
ESPURIA-E-O-QUE-E	MEDIR	app/ponto/services/cartorio.py:813 registra razões de órfãs. Resíduo e decisões de produção [nao verificado].	11/2026: contar CelulaDia.ata.n_orfas>0 por razoes_orfas e cruzar DecisaoHE vigente por pessoa/dia. Positivo sem decisão mantém a classe aberta, zero encerra o recorte.
DEPLOY-RESPAWN-SEM-PORTAO	ACONTECE	app/gunicorn.conf.py:21 mantém timeout e :36 desliga só reciclagem por contagem. bin/deploy.sh:308 confirma que worker novo importa a árvore viva.	-
AUDITORIA-TRAVAS-POS-RESET-PADRAO-NA	NAO-ACONTECE	bin/tests/test_lei_akita.sh:152 e :350 classificam caminhos de commits. TXT é a extensão do aval para auditar mudanças de comentário.	-
ACHADO-POR-CASA-TOKEN-EM-PROSA	NAO-ACONTECE	bin/achado_por.py:30 e :66 tratam o token literal no texto do commit e o trailer de atribuição.	-
AUDITORIA-0911	MEDIR	app/chamados/models.py:2944 e app/chamados/services/materializacao.py:603 permitem recortar o passivo. Contagens e dossiês atuais [nao verificado].	10/11 de 2026: por classe, ler PerguntaDisputa.data_evento,motivo,via_resolucao, CelulaDia.ata e Ausencia.status, incluindo col39/94/50. Resíduo mantém aberto, zero encerra.
CAL-RODAPE-E-PDF-SEM-CERTIDAO	ACONTECE	app/colaboradores/services/calendario.py:928 conta dias sem certidão. app/relatorios/furos_pdf.py:11 e :56 ainda deixam sem_certidao na cor genérica.	-
AVISO-ENTRADA-ANTECIPADA	NAO-ACONTECE	app/docs/BACKLOG.md:1273 e app/api/views.py:802. Faltam significa minutos até a entrada. A obra pede só uma frase no aviso.	-
AVISO-ESPURIA-JANELA (desenho)	NAO-ACONTECE	app/docs/BACKLOG.md:1274. Folha identifica quem aprova o desenho. A proposta trata da classificação e da mensagem do aviso no app.	-
BUG-APP-SESSAO-401	MEDIR	app/api/credencial.py:251 inclui motivo no 401. app/ponto/services/deslogados.py:73 só permite refutar pelo login. Aviso nas cascas [nao verificado].	11/2026: cruzar 401/200 de /api/me/ com FuroDiario.data e conferir aviso por casca. 401 terminal sem aviso confirma, aviso ou retomada refuta a classe, sem telemetria é inconclusivo.
AVISO-DO-DONO	NAO-ACONTECE	app/docs/BACKLOG.md:1315 e app/holerite/views.py:1746. Holerite identifica o serviço de push a reutilizar para avisos sobre a fila de obras.	-
F2	ACONTECE	app/templates/ferias/_secao_colab.html:52 mostra a contagem. app/ferias/models.py:147 restringe ao literal falta e a ficha segue sem a relação de ausências decididas.	-
O39	ACONTECE	app/templates/ponto/_fech_linha.html:55 esconde Reabrir com período fechado. app/ponto/views.py:1463 e :1477 usam editar_folha e registram o ato sem motivo informado.	-
O74	NAO-ACONTECE	app/templates/escala/tipos_lista.html:55 usa o desenho. app/escala/servico_jornada.py:193 e :194 classificam vão e cruzamento da meia-noite.	-
O235	ACONTECE	app/templates/escala/wizard_tipo_escala.html:99 equipara zero e vazio. app/escala/services/cadastro_tipo.py:246 conserva o valor no vazio e :300 pode usar 60 min.	-
O251	NAO-ACONTECE	app/templates/chamados/partials/_js_cobranca.html:42 renderiza a prévia do servidor em texto. app/templates/core/config/sindicato_form.html:98 e app/core/views_config.py:300 entregam o parâmetro.	-
O308	ACONTECE	app/colaboradores/views_fase.py:83 e :93 substituem a data pela mudança sugerida. app/templates/colaboradores/partials/_fase_12x36.html:41 repõe esse valor no campo de apuração.	-
HOLERITE-SHARE-WEBVIEW	ACONTECE	app/templates/holerite/ver.html:270 retorna quando canShare(files) é falso. :208 e :229 oferecem link do servidor para abrir no navegador.	-
ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA	ACONTECE	app/colaboradores/admin.py:8 e :19 deixam os campos de HE editáveis pelo admin, fora do escritor em app/colaboradores/services/estrutura.py:18.	-
CARIMBO-QUE-A-CELULA-DESMENTE	MEDIR	app/chamados/reconciliador.py:814 veta veredito vazio ou acusatório no carimbo novo. Resíduo legado ou posterior ao rejulgamento [nao verificado].	11/2026: PerguntaDisputa via celula_absolveu com CelulaDia.veredito acusatório. veredito_em>materializada_em indica rejulgamento, anterior/nulo aponta estrutura, zero limpa.
```

- **FALTA-EM-FOLGA-VIRA-NUNCA-BATEU** ainda acusa no ramo anterior à 11 (app/ponto/services/cartorio.py:1513) · **ESMERIL-EXIGE-MEMOS-NO-TRY** perde A1/A6 quando falta memo (app/ponto/services/esmeril_espelho.py:178).
- **SOMBRA-NAO-CABE-ANTES-DO-VIZINHO** segue maior que a janela (app/config/crons_duracao.json:78, app/config/crons.py:266) · **SUITE-DO-NUCLEO-ENTRA-NA-REGUA** deixa os testes de autenticação do núcleo fora das verificações obrigatórias (bin/regua.sh:167, bin/pre-push.sh:186).
- **O75** omite rubricas no DIFF (app/ponto/management/commands/diff_reclassificar_partido.py:90) · **O79** ainda reutiliza a mesma lista para furo e falta no resumo (app/ponto/services/espelho.py:369, :1326).
- **O196** comprova só a mudança mensal (app/ponto/management/commands/recalcular_fechamento.py:57) · **PORTAO-FATURAMENTO-RESTO** segue sem o quadro N/15 (bin/gerar_estado.py:420, app/docs/LEIS.md:141).
- **O285** sobrescreve a referência da sombra ao fotografar (bin/simular_folha.sh:73) · **O293** grava as falhas da empresa e da competência em uma soma (app/folha/porta_export.py:817).
- **REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO** deixa quatro carimbos de fora (bin/snapshot_relavratura_10_2026.py:31, app/ponto/services/fechamento.py:1411) · **CODEX-BANCO-DIRETO** segue pelo envelope com papel leitor comum (bin/codex_pergunta.sh:877, bin/sonda_leitura.sh:42).
- **DEPLOY-RESPAWN-SEM-PORTAO** permite que o worker substituto importe o disco (app/gunicorn.conf.py:21, bin/deploy.sh:308) · **CAL-RODAPE-E-PDF-SEM-CERTIDAO** ainda usa a cor genérica no PDF (app/relatorios/furos_pdf.py:11, :56).
- **F2** mostra só a contagem de faltas do literal cadastrado (app/templates/ferias/_secao_colab.html:52, app/ferias/models.py:147) · **O39** esconde a ação em período fechado e aceita reabertura sem motivo informado (app/templates/ponto/_fech_linha.html:55, app/ponto/views.py:1477).
- **O235** promete o mesmo efeito para zero e vazio (app/templates/escala/wizard_tipo_escala.html:99, app/escala/services/cadastro_tipo.py:246) · **O308** reabre o assistente com data sugerida no campo de apuração (app/colaboradores/views_fase.py:83, :93).
- **HOLERITE-SHARE-WEBVIEW** cai no link para abrir no navegador quando a partilha de arquivo falha (app/templates/holerite/ver.html:208, :270) · **ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** mantém a edição de HE pelo admin fora do escritor da estrutura (app/colaboradores/admin.py:19, app/colaboradores/services/estrutura.py:18).

## 11/12 17:06 · sessao 54fb3e94f3d4 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: devolver ACONTECE a VIVA para as 3 perguntas do ENTRADA-DE-OBRA e sondar MEDIR | onde: app/chamados/juizes.py:1670
NAO-ACONTECE = 11 | ACONTECE = 36 | MEDIR = 16 | total = 63

```tsv
id	veredito	prova	sonda_se_medir
C6-TETO-MARCO-PENDENTE	ACONTECE	app/chamados/juizes.py:1670 da a pergunta por viva pelo veredito do dia com marco pendente. app/chamados/services/relavra_via.py:246 pode desfazer o carimbo.	-
PASSIVO-VALIDADO-K6	NAO-ACONTECE	app/chamados/services/passivo_validado.py:144 chama K6. app/folha/export.py:696 exclui o TXT revogado.	-
E1-PERGUNTA-AO-DP-CONTADOR	MEDIR	app/pautas/models.py:99 guarda respostas em pauta. As respostas do DP/contador estao [nao verificado].	11/2026: Pauta.texto/pai_id por C17, C16 e C06. Tres respostas escritas fecham. Faltantes seguem pendentes. Resposta externa fica [nao verificado].
BACKFILL-UNICO	ACONTECE	app/ponto/services/cartorio.py:574 deixa o passado a espera do backfill. app/ponto/portas/regen_exportada.py:186 trata retificacao individual.	-
O-DIA-PAGO	NAO-ACONTECE	app/ponto/services/fechamento.py:1425 lavra DiaPago junto do mensal. app/ponto/services/espelho.py:829 e app/colaboradores/services/calendario.py:423 leem o lavrado.	-
L111-ORFAOS-DO-MOTOR	ACONTECE	app/ponto/motor_calculo_v2.py:355 conserva o calculo orfao de HE100 normal. app/ponto/calculador/regras.py:425 ja usa o de feriado.	-
O129	NAO-ACONTECE	app/docs/BACKLOG.md:1389 usa 'dinheiro' em 'nao e fatia de dinheiro'. A obra declara efeitos do wizard no contrato de app/core/configuracao_efeito.py:240.	-
O117	ACONTECE	app/escala/utils.py:2475 desconta a pausa do template quando a celula tem marcos nulos. app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:43 fixa 480.	-
O105	ACONTECE	app/folha/export.py:844 rederiva faltas ao montar o TXT. Os outros eventos leem o mensal em app/folha/export.py:836.	-
O92	ACONTECE	app/ponto/calculador/alimentacao.py:604 e app/folha/porta_export.py:599 omitem escalas=. app/escala/utils.py:2340 busca vinculo por dia sem carga.	-
O136	ACONTECE	app/ponto/motor_calculo_v2.py:3961 consulta o juiz so para vetar rotulo partido. app/ponto/motor_calculo_v2.py:3994 usa o rotulo nos demais.	-
DOSSIES-DAS-CELULAS	NAO-ACONTECE	app/core/juizes.py:405,442,489,729,1301,1383 deixa vazias as listas de pendentes de celula, turno, ausencia, folha, batida e escala.	-
O177	NAO-ACONTECE	app/ponto/juiz_batida.py:162 soma pausas cadastradas. app/ponto/juiz_batida.py:385 soma as pausas batidas.	-
O178	ACONTECE	app/ponto/services/pautas_dos_discordantes.py:205 destina a pauta ao DP sem prazo nem responsavel nominal. app/pautas/services.py:177 aceita prazo nulo.	-
O179	MEDIR	app/ponto/models.py:415,435 guarda trabalhadas e previsto. Ocorrencia e causa atuais [nao verificado].	10/2026: FechamentoMensal previsto>0 e trabalhadas=0, col366/948/30, com Batida apuravel. Turno fechado perdido=estrutura, sem par=batida, zero fecha no recorte.
O180	MEDIR	app/ponto/portas/celula.py:303 corrige a celula vencida sob condicoes. Estoque e entrega ao DP [nao verificado].	10/11-2026: CelulaDia.data>escala_geradora.data_fim e trabalha=True, cruzada com Pauta.ancora_id por dia/colab. Sem pauta=pendente de entrega, zero pendencias fecha.
O229	ACONTECE	app/ponto/services/espelho.py:1299 inclui so chegada no resumo acima do teto. Incidencia dos outros baldes [nao verificado].	-
O216	MEDIR	app/ponto/turnos.py:1864 fornece o pareador atual. Republicacao dos numeros [nao verificado].	10/11-2026: Batida.timestamp/tipo e CelulaDia.ata recontados por turnos_do_colab, com TXT vigente. Delta confirma analogo, zero exclui no recorte. Historico [nao verificado].
ESPELHO-VERDADE-REMEDIDO	NAO-ACONTECE	app/core/espelho_verdade.py:116,140,182,186 registra as quatro provas. app/core/espelho_verdade.py:188 registra a remedicao posterior.	-
FERIADO-DIA-CHAVE	ACONTECE	app/ponto/calculador/alimentacao.py:611 ainda exige calendario do motor na 10. app/ponto/calculador/regras.py:414 usa feriado_vira_folga no dia da jornada.	-
RETIFICACAO-DA-10-8069-PRIMEIRO	MEDIR	app/folha/models.py:86 guarda o TXT entregue. app/folha/export.py:462,465 compoe as rubricas. Retificacao dos casos [nao verificado].	10/2026: ExportacaoDominio.conteudo vigente, 8069 e depois 0243, por colab contra a regra aprovada. Delta mantem o item. Igualdade fecha. Sem lastro, inconclusivo.
LOTE-VAZA-ENTRE-COLABS	MEDIR	app/ponto/services/fechamento.py:1425 lavra por colab. A diferenca lote x solo no recorte atual [nao verificado].	10/2026: DiaPago versao=motor do col922 na borda inicial. Reapure a empresa e o colab em memoria com a mesma entrada. Delta confirma. Igualdade exclui no recorte.
FIO-E0-V4-E4-ESCRITORES	ACONTECE	app/chamados/models.py:5157 ainda grava a projecao junto dos atos. app/chamados/models.py:4874 ainda consulta o passivo da projecao.	-
RETRATO-POR-EVENTO	ACONTECE	app/config/crons.py:1687 encadeia o lavrador no cron. app/folha/models.py:293 identifica o comando como escritor unico. Falta o consumo por evento.	-
PILHA-DA-BATIDA-RECALCULO-INLINE	ACONTECE	app/ponto/registro_batida.py:261 agenda e app/ponto/services/fechamento.py:2194,2215 recalcula no on_commit. Latencia atual [nao verificado].	-
IA-DOMINIO-POR-FERRAMENTA	ACONTECE	app/core/ia_acoes.py:63,69 usa a uniao das acoes. app/core/views_ia.py:920 encaminha sem escopo de permissao por ferramenta e empresa.	-
FECHAR3-SOBREVIVENTE-NO-RECONCILIAR	NAO-ACONTECE	app/chamados/models.py:816 poupa o sobrevivente do dedup. app/chamados/models.py:679 protege com atomic. app/chamados/models.py:711 decide a premissa antes da trilha.	-
V-FASE-AS-OF-CUSTO	NAO-ACONTECE	app/escala/services/fase_12x36.py:132 usa 'falta' para dias ainda sem cobertura da lavra. A obra mede custo de leitura.	-
DEGRAU-HE-100-CADASTRO	ACONTECE	app/ponto/calculador/periodo.py:169 fixa 120 min. app/ponto/calculador/periodo.py:380 aplica a constante.	-
GRADE-09-PAUTA	MEDIR	app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197 tem a porta geral. Entrega da pauta historica [nao verificado].	11/2026 entregue: Pauta.ancora_id/texto com pago x devido, contra DiaPago e TXT vigente. Delta sem pauta confirma lacuna analoga. Pauta correta comprova entrega no recorte.
ISENTO-FLAG-ATEMPORAL	ACONTECE	app/colaboradores/models.py:294 guarda flag sem vigencia. app/ponto/services/cartorio.py:1391,576 usa a flag atual na impressao dos dias a partir do horizonte.	-
GRADE-FOLGA-GERADOR	ACONTECE	app/ponto/portas/celula.py:1038 chama o calculo que le FolgaDia do proprio vinculo em app/escala/models.py:1297,1321. A folga manual no anterior pode sumir.	-
P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO	ACONTECE	app/chamados/services/validacao.py:796,811 aceita a confirmacao sem motivo escrito. app/chamados/views.py:483 exige gestor.	-
BO-[nome]-DESTRAVA	NAO-ACONTECE	app/folha/portas_retencao.py:50 resolve o destino de cadastro. app/folha/tests/test_retrato_porta_pelo_motivo.py:245 cobre plano, vinculo e agenda para o admin.	-
AVISO-ATIVO-SEM-VINCULO-NO-DIA	ACONTECE	app/ponto/management/commands/detectar_ausencias.py:140 pula dia sem vinculo. app/inteligencia/management/commands/gerar_alertas.py:113 alerta so a ausencia de qualquer escala.	-
COL309-SETEMBRO	MEDIR	app/ponto/portas/celula.py:431 registra regeneracao. Recalculo e TXT do caso historico [nao verificado].	10/11-2026: CelulaDia de col309, escala_geradora/regenerada_em, com DiaPago e TXT. Geradora vencida ou delta confirma analogo. Zero exclui no recorte. Historico [nao verificado].
POSICAO-FALTAS-E-AUSENCIAS	ACONTECE	app/ponto/services/espelho.py:369 tira furos da apuracao. app/ponto/services/espelho.py:588,594 consulta ausencias em separado.	-
CHAMADO-NASCE-EM-EXPORTADA	MEDIR	app/chamados/models.py:59,80 guarda emissor e criacao. Incidencia em competencia ja entregue [nao verificado].	10/11-2026: ChamadoColaborador.criado_em/modulo_origem e dia_do_fato x ExportacaoDominio vigente na criacao. Positivo confirma e nomeia emissor. Zero exclui no recorte.
COL369-TRES-RESTANTES	MEDIR	app/ponto/models.py:329,354 guarda horas e minutos. A repeticao dos tres casos de col369 [nao verificado].	10/2026 col369: Batida.tipo/timestamp, DiaPago horas/intra/realizado, Ausencia e vigencia do vinculo. Reapure em memoria. Cada divergencia reabre. Zero exclui no recorte.
O236	NAO-ACONTECE	app/folha/export.py:1299,1373 isenta o furo so de pausa da retencao. app/folha/export.py:1084 usa o portao na classificacao. Populacao e hash atuais [nao verificado].	-
O121	ACONTECE	app/colaboradores/services/vinculo.py:73 mantem o piso e app/ponto/portas/celula.py:247 a guarda. app/escala/services/cadastro_tipo.py:156 assume 12x36 sem escolha.	-
HE-OCORRENCIA-COMO-LINHA	ACONTECE	app/ponto/services/he_pendente_lavrado.py:241 guarda o bloco em MetricaSnapshot. app/ponto/models.py:1289 guarda decisao por dia. Falta linha por ocorrencia/ponta.	-
LOTE-1-PENDENTES	MEDIR	O anexo registra o censo do item 1. Entregas dos outros itens [nao verificado]. app/colaboradores/models.py:150 e app/pautas/models.py:83 guardam insumos.	10/2026: DiaPago x regra CLT emp3, Pauta.ancora_id/texto col650/935, EscalaColaborador 12x36 x MetricaSnapshot.detalhe. Entrega comprovada fecha o item, pendencia reabre.
LOTE-ATRASO-ADMITIDO	ACONTECE	app/chamados/services/validacao.py:1196 restringe o lote a classe A. O atraso admitido segue sem lote proprio com teto cadastrado e DIFF.	-
O38	ACONTECE	app/chamados/services/validacao.py:914 diz 'ponto gravado' apos escolha bem-sucedida que resolve sem Batida em app/chamados/services/materializacao.py:1888.	-
O43	ACONTECE	app/core/signals.py:46 reage ao login bem-sucedido de staff. app/core/middleware.py:151 trata o anonimo sem lavrar perda de sessao.	-
O96	ACONTECE	app/ponto/motor_calculo_v2.py:550 usa AUT_INTRA_MAX_S, fixado em app/ponto/motor_calculo_v2.py:826,3172,3806.	-
O144	NAO-ACONTECE	app/relatorios/views.py:211,298 usa dias_da_ausencia com teto em hoje nas duas telas. app/relatorios/views.py:308 soma dias_empresa pelo catalogo.	-
O147	MEDIR	app/folha/export.py:465 gera a 8069. app/colaboradores/models.py:488 guarda salario vigente. O valor historico dos tres casos [nao verificado].	11/2026 col418/414/438: 8069 do TXT vigente x devido, valorado pela base de HistoricoSalario e divisor aplicavel. Delta confirma analogo, zero exclui no recorte. Sem base, inconclusivo.
O157	ACONTECE	app/ferias/models.py:148 conta so tipo=falta. app/ferias/services.py:408 usa a contagem e deixa suspensao de fora da projecao.	-
REGEN-EXPORTADA-SEM-EFEITO	MEDIR	app/ponto/portas/celula.py:244 abre a guarda por motivo. O aval do anexo tinha prazo. Efeito atual por lote [nao verificado].	11/2026 entregue: CelulaDia fora da geradora com outro vinculo. Simule em memoria. FM, DiaPago, TXT e contagens de chamados/perguntas iguais, so alvos mudam=sem efeito. Delta exclui.
O269	ACONTECE	app/ponto/services/dia_pago.py:440 mantem retratar_exportada. app/ponto/management/commands/lavrar_dias_pagos.py:125 ainda a chama.	-
O270	ACONTECE	app/ponto/calculador/regras.py:862 e app/ponto/motor_calculo_v2.py:3538 ainda exigem mais de 360 min para indenizar.	-
O281	ACONTECE	app/ponto/motor_calculo_v2.py:3262 pula turno partido de um bloco. app/ponto/services/ausencia.py:1123 e app/ponto/services/fechamento.py:2006 invalidam sem relavrar.	-
O282	ACONTECE	app/ponto/services/fechamento.py:1385 preserva aprovacao. app/ponto/services/geofence.py:258 e app/ponto/models.py:268 usam postos diferentes.	-
O314	MEDIR	app/ponto/services/fechamento.py:1137,1291 mostra os dois caminhos. A coincidencia de desconto nos dias do recorte [nao verificado].	10/2026: FechamentoMensal.horas_falta>0, Ausencia aprovada e CelulaDia.ata. Mesmo dia com previsto reduzido e falta em rubrica=dupla incidencia. Zero fecha o censo.
ESCREVER-CORTA-PAUTA-EM-SILENCIO	ACONTECE	app/pautas/services.py:208 grava texto[:500] e retorna a pauta sem indicar a perda.	-
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	MEDIR	app/folha/export.py:890 parte de FechamentoMensal. Presenca de col30 na foto atual [nao verificado].	10/2026 emp4, col30: FechamentoMensal e EscalaColaborador na janela. Compare TXT/retidos/fora nas previas em memoria. Elegivel ausente dos tres reabre. Presente fecha.
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF	MEDIR	app/core/models.py:43,150 guarda registro e praca aplicavel. Abrangencia nos quatro PDFs [nao verificado].	10/11-2026: Sindicato.cct_registro_mte/vigencia x AplicacaoConvencao.praca/ativo dos quatro. Falta ou divergencia mantem aberto. Concordancia com os PDFs fecha.
PERCENTUAL-DO-NOTURNO-SEM-LEITOR	ACONTECE	app/core/regua_cct.py:73 marca adicional_noturno_pct sem efeito. app/ponto/motor_calculo_v2.py:3928 nao recebe o percentual.	-
RUBRICA-DE-PRONTIDAO-INEXISTENTE	ACONTECE	app/core/models.py:45,63,74 cadastra adicional e intervalo sem regra de prontidao. app/folha/models.py:13 lista eventos sem prontidao de intervalo.	-
FURO-APURADO-FALSE-EM-VEZ-DE-NONE	ACONTECE	app/ponto/services/fechamento.py:1450 manda a lista filtrada. app/ponto/services/dia_pago.py:378 grava False para dia fora dela, inclusive em voo.	-
ORIGEM-DISPUTA-S84-RETRO	ACONTECE	app/chamados/services/materializacao.py:1704 grava disputa_s84_retro, ausente das opcoes em app/ponto/models.py:16.	-
```

- **C6-TETO-MARCO-PENDENTE** pode descarimbar antes do teto (`app/chamados/juizes.py:1670`, `app/chamados/services/relavra_via.py:246`) · **BACKFILL-UNICO** ainda tem passado esperando a porta comum (`app/ponto/services/cartorio.py:574`) · **L111-ORFAOS-DO-MOTOR** conserva um cálculo órfão de HE100 (`app/ponto/motor_calculo_v2.py:355`) · **O117** desconta pausa do template na célula sem marcos (`app/escala/utils.py:2475`).
- **O105** rederiva a falta ao gerar o TXT (`app/folha/export.py:844`) · **O92** consulta vínculo por dia sem carga em lote (`app/escala/utils.py:2340`) · **O136** só consulta o juiz para vetar o rótulo partido (`app/ponto/motor_calculo_v2.py:3961`) · **O178** envia pauta ao DP sem prazo nem pessoa designada (`app/ponto/services/pautas_dos_discordantes.py:205`).
- **O229** omite saídas no resumo acima do teto (`app/ponto/services/espelho.py:1299`) · **FERIADO-DIA-CHAVE** conserva o predicado separado na 10 (`app/ponto/calculador/alimentacao.py:611`) · **FIO-E0-V4-E4-ESCRITORES** ainda grava ato e projeção (`app/chamados/models.py:5157`) · **RETRATO-POR-EVENTO** segue na cadeia do cron (`app/config/crons.py:1687`).
- **PILHA-DA-BATIDA-RECALCULO-INLINE** recalcula no callback do commit (`app/ponto/services/fechamento.py:2194,2215`) · **IA-DOMINIO-POR-FERRAMENTA** carece de autorização por ferramenta e empresa (`app/core/views_ia.py:920`) · **DEGRAU-HE-100-CADASTRO** usa 120 min fixos (`app/ponto/calculador/periodo.py:169`) · **ISENTO-FLAG-ATEMPORAL** relê a flag atual para dias históricos dentro do horizonte (`app/ponto/services/cartorio.py:576,1391`).
- **GRADE-FOLGA-GERADOR** só lê folgas do vínculo gerador (`app/escala/models.py:1297`) · **P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO** aceita a confirmação sem justificativa (`app/chamados/services/validacao.py:796`) · **AVISO-ATIVO-SEM-VINCULO-NO-DIA** pula lacunas de vigência no dia (`app/ponto/management/commands/detectar_ausencias.py:140`) · **POSICAO-FALTAS-E-AUSENCIAS** lê furos e ausências em separado (`app/ponto/services/espelho.py:369,588`).
- **O121** conserva piso e guarda de lavra (`app/colaboradores/services/vinculo.py:73`, `app/ponto/portas/celula.py:247`) · **HE-OCORRENCIA-COMO-LINHA** grava o bloco de HE (`app/ponto/services/he_pendente_lavrado.py:241`) · **LOTE-ATRASO-ADMITIDO** carece de lote próprio (`app/chamados/services/validacao.py:1196`) · **O38** informa batida gravada após decisão sem batida (`app/chamados/services/validacao.py:914`, `app/chamados/services/materializacao.py:1888`).
- **O43** deixa perda de sessão sem trilha (`app/core/middleware.py:151`) · **O96** fixa teto de pausa em código (`app/ponto/motor_calculo_v2.py:826,3172,3806`) · **O157** exclui suspensão da projeção de férias (`app/ferias/models.py:148`) · **O269** mantém a porta de retrato da exportada (`app/ponto/services/dia_pago.py:440`).
- **O270** exclui da indenização a faixa até 360 min (`app/ponto/calculador/regras.py:862`) · **O281** pula turno partido de bloco único (`app/ponto/motor_calculo_v2.py:3262`) · **O282** preserva aprovação após recálculo (`app/ponto/services/fechamento.py:1385`) · **ESCREVER-CORTA-PAUTA-EM-SILENCIO** corta o corpo em 500 caracteres (`app/pautas/services.py:208`).
- **PERCENTUAL-DO-NOTURNO-SEM-LEITOR** deixa o percentual sem efeito (`app/core/regua_cct.py:73`) · **RUBRICA-DE-PRONTIDAO-INEXISTENTE** carece de regra cadastrável (`app/core/models.py:45,63,74`) · **FURO-APURADO-FALSE-EM-VEZ-DE-NONE** grava `False` em dia em voo (`app/ponto/services/dia_pago.py:378`) · **ORIGEM-DISPUTA-S84-RETRO** grava origem fora do catálogo (`app/chamados/services/materializacao.py:1704`, `app/ponto/models.py:16`).

## 11/12 17:05 · sessao 1d500d6c04e8 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir o TXT ja exportado contra o devido dos 9 colabs nas competencias 10 e 11/2026 | onde: app/folha/export.py:836
INTERMITENTE-K-FORA-DO-DNA	9	8	9	464	nao-medido	OBRA	Saida fornecida, linhas 3 a 5: 233 dias em 10 e 231 em 11, com 9 colabs distintos no total. ID em app/docs/BACKLOG.md:1712. O corte de x_aval.txt:2 exige ausencia de erro no exportado para SAIDA-SIMPLES [nao verificado].

## 11/12 17:05 · sessao 82917d9fdff8 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c14 acrescenta uma asserção ao teste existente do par. Depois de confirmar as duas batidas e os carimbos, o teste exige uma única chamada a `fechar` com o texto de quitação granular de total `2`. A alteração de código ficou no teste. [app/ponto/tests/test_resolver_f1a.py:373](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/ponto/tests/test_resolver_f1a.py:373) [nao verificado]

O mutante **m1** limita a `1` o total enviado pelo Resolver à quitação. Ele passou no teste da c13 e falhou na nova asserção, com as duas batidas ainda confirmadas. O diff passou em `git apply --check`. [app/r.md:7](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:7) [nao verificado]

Passaram **72 testes locais sem banco**. O relato contém o comando Django para o Code e a mensagem de commit. Recorte Django, suíte inteira e produção [nao verificado]. [app/r.md:24](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:24) [nao verificado]

_12036 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
