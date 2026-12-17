# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 01:57** · publicado em **17/12/2026 01:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 01:57 · sessao 546ded66f117 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e o RED, depois opus verificar | onde: app/folha/tests/test_causas.py:275

A candidata altera apenas `app/folha/tests/test_causas.py`. Os quatro cenários da base passaram com a ata lavrada e conservaram as causas e os contadores esperados. O classificador conta furos via `marcos_apagados`. As novas asserções consultam `marcos_pendentes` na mesma ata entregue ao classificador. `app/folha/causas.py:131` · `app/relatorios/furos.py:46` · `app/folha/tests/test_causas.py:275`

| Sítio na base | O que provava | Cobertura na candidata |
|---|---|---|
| `app/folha/tests/test_causas.py:206` | A precedência da falta de ata sobre a órfã em folga. A variante pendente repetia o caso com duas dispensas e uma órfã. | Removi a variante. O caso vizinho conserva a precedência e `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz` exige a saída carimbada. `app/folha/tests/test_causas.py:202` · `app/folha/tests/test_causas.py:304` |
| `app/folha/tests/test_causas.py:239` | `indeterminado`, 1 previsto e 0 furos, com uma ata sintética sem lâmpadas entregue ao classificador. | Removi o duplicado. `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz` prova o mesmo resultado com entrada dispensada e saída pendente na ata lida. `app/folha/tests/test_causas.py:304` |
| `app/folha/tests/test_causas.py:351` | Dois dias furados e uma órfã, mesmo apagando a chave da célula. | Lava quatro marcos na ata da parcial. Exige que apenas a saída das 19h esteja pendente e preserva `indeterminado`, 2 previstos e 2 furos. `app/folha/tests/test_causas.py:344` |
| `app/folha/tests/test_causas.py:397` | Um dia comum furado na janela mista, com 2 ou 3 dias previstos, mesmo apagando a chave da célula. | Exige a saída das 19h pendente na ata do dia comum e conserva `indeterminado` e 1 furo nas duas janelas. `app/folha/tests/test_causas.py:387` |
| `app/folha/tests/test_causas.py:1106` | A saída tinha `acesa_lavrada=None` antes do teto e virava furo no teto. | Acrescentei a exigência da saída das 17h carimbada antes do teto. Reproduzi a asserção em memória, onde apagar o carimbo devolveu `[]`. Execução do caso com banco [nao verificado]. `app/folha/tests/test_causas.py:1118` |

**RED em memória.** Os quatro casos originais passaram com a chave retirada. Na candidata, apagar só `pendente` da lâmpada derrubou individualmente os três testes que cobrem os quatro sítios. Todos esperavam a saída das 19h e receberam `[]`. A reprodução dos quatro cenários com ata também caiu no mutante 1, incluindo a variante removida da linha 206. `app/folha/tests/test_causas.py:284` · `app/folha/tests/test_causas.py:304` · `app/folha/tests/test_causas.py:344` · `app/folha/tests/test_causas.py:387`

O executor em memória rodou 41 testes com `unittest`, carregando as funções puras da cópia porque Django e `freezegun` estavam indisponíveis no ambiente. A candidata passou nos 41. O mutante 1 teve 5 falhas por omitir saídas carimbadas. O mutante 2 teve 6 falhas por incluir lâmpadas sem carimbo, entre elas a entrada apagada das 23h e a saída sem batida das 07h30. A suíte no executor do projeto e a certificação pelo Code e pelo opus ficam [nao verificado]. `app/folha/tests/test_causas.py:5` · `app/folha/tests/test_causas.py:284` · `app/folha/tests/test_causas.py:367`

**Mutante 1** — devolve sempre `[]`. `app/ponto/services/lastro.py:160`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -159,7 +159,5 @@
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
-    return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
-            for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+    return []
 
 
 def _lastro_da_ponta(cel, sem_par):
```

**Mutante 2** — admite também lâmpadas apagadas ou sem hora de batida, pelo campo `luz`. `app/ponto/services/lastro.py:162`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -159,7 +159,8 @@
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
     return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
             for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+            if isinstance(lamp, dict) and (lamp.get('pendente')
+                                          or lamp.get('acesa') is False or not lamp.get('luz'))]
 
 
 def _lastro_da_ponta(cel, sem_par):
```

## 17/12 01:51 · sessao 678e32398bc1 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: corrigir a relavra da troca e atribuir o SQL incremental do C8 | onde: app/ponto/services/cartorio.py:1325

### 1 e 2 — G01 e G03 têm a mesma origem

**Causa.** Nesta cópia, o `Golden` usa `TransactionTestCase`, callbacks reais e uma asserção de que o controle lavrou. Os dois tracebacks chegam depois de `_trocar` retornar `trocada` e de o teste conferir a edição da célula. A explicação anterior sobre o controle barrado pela matrícula automática corresponde à outra classe da fixture. [test_o10b_editar_dia_troca.py:110](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/tests/test_o10b_editar_dia_troca.py:110) · `app/ponto/tests/test_o10b_editar_dia_troca.py:134`, `:153`, `:168`, `:177`, `:203`

O atomic do par chama `editar_dia`, que toma **Colaborador**, grava `trabalha`, DNA e `editada_em` e chama o cartório ainda dentro do atomic externo. O cartório detecta a ordem inversa e pula a aquisição opcional de **Empresa**. Na fatia 12x36 v6, a guarda trata a ausência dessa trava como motivo para preservar a foto se `houve_fato_novo` der falso. O relógio congelado faz a edição e a lavra anterior terem o mesmo carimbo. A comparação `julgada_em < editada_em <= agora` exclui a edição, e o intervalo vazio também exclui os demais fatos e vencimentos. É a combinação de uma guarda de produção com a cronologia da fixture. Incidência em produção [nao verificado]. `app/ponto/portas/celula.py:701`, `:728`, `:756`, `:789`, `:812`, `:1387` · `app/ponto/services/cartorio.py:1076`, `:1109`, `:1325`, `:1330`, `:2474`, `:419`, `:437`, `:492` · `app/ponto/services/fechamento.py:2210` · `app/ponto/tests/test_o10b_editar_dia_troca.py:34`, `:119`, `:152`

**G01 — quem produz e lê os 660.** Antes da troca, a grade soma os trechos previstos de 19h–23h e 00h–07h, **240 + 420 = 660**. O cartório copia `trabalho` e `660` para a ata. Após a edição, o ramo do cedente sem batidas pula a relavra em `cartorio.py:1515`. O leitor da grade do fechamento prefere `tipo_dia` e `minutos_previstos` da ata antiga à célula já editada. O mensal passa esse mapa a `dia_pago.lavrar`, que converte o valor em `float` e grava `DiaPago.minutos_previstos`. `_lavra_do_dia` lê a linha `motor`. O furo tem fonte separada: o motor já lê `trabalha=False`, o que explica `furo=False` junto com o previsto velho. Pela lei, o cedido é **folga, previsto 0, sem desconto**. `app/ponto/tests/test_o10b_editar_dia_troca.py:52`, `:65`, `:79`, `:182` · `app/escala/utils.py:1783`, `:1952` · `app/ponto/services/cartorio.py:791`, `:1515` · `app/escala/services/leitor_celula.py:525` · `app/folha/export.py:345` · `app/ponto/services/fechamento.py:1172`, `:1549`, `:1596`, `:1726`, `:1740` · `app/ponto/services/dia_pago.py:343`, `:400`, `:420`, `:447` · `app/docs/CORTES.md:346` · `app/docs/LEIS.md:75`

**G03 — quem produz a classe.** As batidas anteriores à troca acionam o cartório. `status_da_lavra` devolve `folga_trabalhada` quando há batida e o tipo é `folga` ou o veredito é `fato_sem_previsao`. A porta grava `CelulaDia.status_dia` junto com a ata. Depois da troca, a grade já pode ler `trabalha=True`, mas o cartório sai em `:1659` antes de chegar à nova lavra em `:2231`. Faltou publicar o novo julgamento do dia assumido. Pela lei, ele é **dia normal, com AN e intra, sem HE100 pela troca**. O traceback para antes das asserções de HE100 e AN do substituto, cujos valores ficam [nao verificado]. `app/ponto/signals.py:105`, `:120`, `:158` · `app/ponto/status_dia.py:157`, `:188` · `app/ponto/portas/celula.py:1192`, `:1199`, `:1287`, `:1394` · `app/escala/models.py:1233` · `app/ponto/services/cartorio.py:1659`, `:2231` · `app/ponto/tests/test_o10b_editar_dia_troca.py:195`, `:205`, `:208` · `app/docs/CORTES.md:346`

**Cura e alcance.** Na fixture, avançar o relógio **depois das duas cartas e antes da confirmação**, pois as cartas também acionam o cartório. O fato que falta declarar é a sucessão entre a lavra anterior e a edição. Vínculos, âncoras, marcos e pausa já estão declarados. Na origem de produção, a menor mudança é fazer o atomic de `trocar_plantao` adquirir a trava existente de Empresa antes da primeira edição, em ordem de PK se houver duas empresas, e validar as empresas sob as travas. Assim a guarda pode verificar o acervo com a ordem correta mesmo quando os carimbos coincidem. A fixture e `celula.py` ficam fora da lista SAI. O corte manda a expansão geral de travas do cartório para `PORTA-CONFERE-TRAVA`. A cura pede zero linhas do motor. `app/ponto/tests/test_o10b_editar_dia_troca.py:75`, `:116` · `app/ponto/signals.py:170` · `app/ponto/portas/celula.py:789`, `:810` · `app/folha/export.py:615` · `x_corte.md:13`, `:35` · `x_texto_do_aval_do_motor.md:2`

A mesma ata alimenta o previsto mensal e o retrato da exportada, que também escreve os três campos de grade do `DiaPago`. O cartão e a medição da folha leem o previsto diário. Calendário e espelho leem o status lavrado. Outros atos que compartilham o despacho de rejulgamento incluem regeneração e reversão de célula. `app/ponto/services/fechamento.py:1583` · `app/ponto/services/dia_pago.py:523`, `:541`, `:600` · `app/relatorios/cartao_pela_celula.py:162` · `app/folha/porta_export.py:453` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:731` · `app/ponto/services/espelho.py:171` · `app/ponto/portas/celula.py:406`, `:968`

### 3 — REGEN, hash projetado e hash do gravado

**Campos e diferença.** Ambos chamam `_hash_dos_fechamentos`. Ele ordena as linhas da empresa e competência por `colaborador_id` e faz MD5 de `repr(sorted(f.items()))`, com 12 caracteres na saída. Entram `colaborador_id` e os campos concretos, com exclusão de `id`, `colaborador`, `mes`, `ano`, `criado_em`, `atualizado_em`, `aprovado_em`, `aprovado_por` e `aprovado_por_id`. Na fixture entram exatamente `colaborador_id`, `derivado_em`, `previsto_em` e `saldo_banco_horas`. O dry substitui somente `previsto_em` da linha 612. O gravado da asserção é simulado com `patch.dict`. `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `:68`, `:77` · `app/ponto/portas/regen_exportada.py:164`, `:178` · `app/ponto/tests/test_regen_previsto_exato.py:77`, `:115`, `:157`, `:320`

A recomposição dos dois hashes com os literais da fixture localiza a diferença no **`repr` de `previsto_em` do 612**. `FakeDatetime(...)` reproduz `beb35c856d64` no dry e `datetime.datetime(...)` reproduz `8fa7f63482f2` na referência. Ambos representam `2026-09-30T19:56:52.034336Z` com `ZoneInfo('UTC')`. O comando parseia o alvo durante a execução e a referência usa `ALVO`, criado na carga do módulo. A origem específica do `FakeDatetime` na rodada anexada e a incidência em produção ficam [nao verificado]. `app/ponto/management/commands/regen_previsto_exato.py:18` · `app/ponto/portas/regen_exportada.py:138`, `:166` · `app/ponto/tests/test_regen_previsto_exato.py:16`, `:320` · `app/ponto/management/commands/lavrar_dias_pagos.py:79`

**Lei, cura e alcance.** Dry sem escrita, com o mesmo hash que o apply produzirá. O escritor dono restaura o carimbo exato e avança `atualizado_em`, com snapshot e trilha. A cura na origem da interferência de teste é parear início e fim do freeze e compartilhar a preparação fora do `setUp` decorado. Para o empréstimo apontado no anexo, essa extração já aparece na cópia. O resultado da suíte após essa mudança está [nao verificado]. O hash também é usado pelo backfill de `DiaPago`, pelo snapshot, pela auditoria e pelo JSON da REGEN. O corte da REGEN em `:267` trata a regeneração de células. A cura de fixture fica fora desse corte e pede zero linhas do motor. `app/docs/PROMPTS.md:3554`, `:3562` · `app/ponto/tests/test_regen_previsto_exato_orm.py:71`, `:85` · `app/ponto/services/fechamento.py:1961` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4` · `app/folha/tests/test_porta_do_export.py:909` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34` · `app/ponto/management/commands/lavrar_dias_pagos.py:93`, `:134` · `app/ponto/portas/regen_exportada.py:173`, `:267` · `app/ponto/management/commands/regen_previsto_exato.py:72` · `x_corte.md:34` · `x_texto_do_aval_do_motor.md:2`

### 4 — C8, quatro casos

**O que a falha prova.** Os totais são **255/254**, **149/148**, **319/318** e **225/224**, um acima de cada teto. A captura devolve só a contagem e a asserção de callbacks vem antes da de SQL. A identidade da consulta incremental, a atribuição à fixture ou à produção e uma eventual omissão cadastral ficam [nao verificado]. A fixture declara ciclo, horários, vínculo e âncora. A lei C8 manda retirar custo injustificado na origem. Os tetos para esses quatro caminhos são **254, 148, 318 e 224**. `app/ponto/tests/test_selo_chokepoint_escrita.py:218`, `:254`, `:277`, `:291`, `:329`, `:343`, `:484`, `:520` · `PLANO_PISCADA.md:10`, `:14`

O caminho compartilhado e síncrono é `Batida.objects.create` → `post_save` → `julgar_celula` → `julgar_colab(reler_lote=True)`. O mensal fica agendado no `TestCase`. Nesse caminho, há três pontos concretos para confrontar com o SQL capturado. `app/ponto/registro_batida.py:223` · `app/ponto/signals.py:105`, `:158` · `app/ponto/services/cartorio.py:2532` · `app/ponto/services/fechamento.py:2577` · `app/ponto/tests/test_selo_chokepoint_escrita.py:301`

- **Célula e vínculo.** A célula escolhida em `cartorio.py:2466` é relida sob trava em `:1120`. A guarda de elegibilidade em `:1325` carrega vínculos e, havendo candidato, consulta células de novo. Para essa segunda consulta, a célula relida e os vínculos com `tipo_escala` já estão disponíveis no caminho. Confirmada a duplicação, a menor cura é alimentar o mesmo `vinculo_do_dia` com esses dados em `:1325`, preservando a elegibilidade de `fechamento.py:2217`. Outros leitores desse helper incluem mensal, espelho, diária, HE, REGEN e exportação. `app/ponto/services/cartorio.py:1120`, `:1325`, `:1367`, `:2466` · `app/escala/alimentacao.py:77`, `:150`, `:240` · `app/ponto/services/fechamento.py:1067`, `:2216`, `:2224` · `app/ponto/services/espelho.py:1072` · `app/ponto/services/dia_pago.py:170` · `app/ponto/portas/he.py:553` · `app/ponto/portas/regen_exportada.py:271` · `app/folha/porta_export.py:444`
- **Empresa.** O `SELECT … FOR NO KEY UPDATE` sai de `folha/export.py:628`. O objeto Empresa carregado fornece o PK. A aquisição efetiva é registrada na transação e lida por `entregas_travadas()`. O setup dos chamados já aciona o cartório antes da captura, de modo que pode ter deixado esse registro. Se o SQL mostrar aquisição repetida, a cura é reaproveitar o registro no chamador que repete a trava. `app/folha/export.py:628`, `:632`, `:637` · `app/ponto/services/cartorio.py:1094` · `app/chamados/signals.py:222` · `app/ponto/tests/test_selo_chokepoint_escrita.py:472`, `:512`
- **Marcos da competência.** A guarda em `:1329` pede entregue ou paga, e o helper consulta também aprovação e tranca. O cartório tem memo para entrega. O reaproveitamento do resultado combinado, na passagem capturada, fica [nao verificado]. `app/ponto/services/cartorio.py:1329`, `:1446` · `app/ponto/services/fechamento.py:2167`, `:2192`

O corte marca cartório, fechamento e export como mistos. A expansão de ata/célula vai para 4/5, a disciplina geral de locks vai para `PORTA-CONFERE-TRAVA` e a serialização mínima com a entrega fica. As curas condicionais acima pedem zero linhas do motor. Para escolher entre elas, falta o diff de SQL normalizado com pilha nos quatro cenários. `x_corte.md:13`, `:35`, `:38` · `x_texto_do_aval_do_motor.md:2` · `app/ponto/tests/test_selo_chokepoint_escrita.py:484`, `:520`

A causa comum comprovada é a relavra omitida em **G01 e G03**. A REGEN diverge na representação do carimbo. Um elo causal com o C8 e o resultado pós-cura ficam [nao verificado]. `app/ponto/services/cartorio.py:1330`, `:1515`, `:1659` · `app/ponto/management/commands/lavrar_dias_pagos.py:79` · `app/ponto/tests/test_selo_chokepoint_escrita.py:489`

## 17/12 01:50 · sessao 5ffac0b2a2a9 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 11 | proximo: trocar as fixtures residuais por atas lavradas | onde: app/folha/tests/test_causas.py:239

**BLOQUEIA — sobrou teste da projeção retirada.** O teste de `pendencia_projetadas` passa a lâmpada pelo leitor, mas entrega ao classificador uma ata sintética sem lâmpadas. Três fixtures ainda injetam `pendente` diretamente na célula. Em memória, os casos das linhas 202 e 239 passaram também com os carimbos retirados das fixtures. É uma lacuna na entrega da c15. As oito asserções alteradas preservam os fatos relevantes pela ata, inclusive antes e no teto. `x_brief_c15.md:19` · `app/folha/tests/test_causas.py:19` · `:202` · `:239` · `:311` · `:351` · `:372` · `:397` · `:729` · `:756` · `:795` · `:1000` · `:1032` · `:1047`

**Censo L-111.** A cópia saiu na origem, junto com o teste dedicado. A chave na célula tem zero escritores e zero leitores de produção localizados. Na lâmpada, o cartório escreve e lastro e chamados leem. A grade do espelho passa pelo adaptador que seleciona os campos do template. O JSON do app monta a própria resposta, o PDF lê os dias do espelho e o JavaScript da lista lê o `data-value` da causa. Nenhum desses caminhos consulta `celula.pendente`. `app/escala/services/leitor_celula.py:199` · `x_diff_c15.txt:13` · `app/ponto/services/cartorio.py:979` · `app/ponto/services/lastro.py:138` · `:162` · `app/chamados/models.py:4121` · `app/escala/utils.py:1178` · `app/templates/ponto/espelho.html:245` · `app/api/views.py:1558` · `app/relatorios/pdf_espelho.py:256` · `app/static/js/hasner-table.js:190`

**Diagnóstico mensal.** Os dois auxiliares novos têm chamadas de produção. Seus parâmetros e os imports novos alimentam a seleção, a leitura do lastro e a evidência. As quatro chaves do JSON já existiam. O classificador escreve as quatro e o fechamento persiste. Lista e lote leem `causa` e `evidencia`, o Retrato lê `causa` e o hash consome o objeto inteiro. Os dois contadores têm zero leitores semânticos localizados. A coluna homônima `FechamentoMensal.dias_previstos` tem outro universo e outro escritor. `app/folha/causas.py:39` · `:58` · `:119` · `:182` · `app/ponto/services/fechamento.py:1292` · `:1326` · `:1413` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:1173` · `app/ponto/portas/regen_exportada.py:56`

**Mutantes e efeitos.** O RED fornecido registra 217 verdes. O mutante 1 cai por omitir a saída carimbada e o 2 por incluir lâmpadas sem carimbo. Minutos, valores, retenção e TXT seguem entradas próprias. O JSON e o hash podem mudar no recálculo de exportada previsto pela L-113. `x_red.txt:1` · `:2` · `:7` · `app/folha/tests/test_causas.py:311` · `:729` · `:1047` · `app/ponto/services/fechamento.py:1306` · `app/folha/export.py:843` · `:1093` · `app/docs/LEIS.md:160`

**FILA 11.** Mantida a triagem do opus. Em particular, realizado positivo com todas as lâmpadas acesas pode ocultar CADASTRO sob `sem_furo`. A mesma guarda admite saída pendente com realizado positivo. Identidade Git byte a byte, reexecução da suíte e dos mutantes, e recuperação dos 23 dias em produção [nao verificado]. `x_laudo_opus_j16.md:1` · `app/folha/causas.py:153` · `app/folha/tests/test_causas.py:418` · `app/templates/ponto/_fech_linha.html:30`

## 17/12 01:50 · sessao 8a5206e3d917 · - · - · origem=Ronald (tmux)

O bloco ficou sem execução. Ele tenta gravar na árvore viva, criar um commit, acessar o Docker e a rede e deixar um processo em segundo plano. Por isso, não há conteúdo de `prova/*.out` desta execução para copiar. Resultado do RED de efeito: [não verificado]. [nao verificado]

## 17/12 01:50 · sessao 05e586ac8309 · - · - · origem=Ronald (tmux)

**G01 e G03 compartilham a mesma falha de relavra.** O Golden já usa `TransactionTestCase`, callbacks reais e confirmação da lavra anterior. Os dois tracebacks chegam depois de a troca retornar `trocada` e de as células editadas terem sido verificadas. A matrícula automática no `TestCase` com callback simulado, descrita no anexo anterior, corresponde à outra classe de testes. `app/ponto/tests/test_o10b_editar_dia_troca.py:110`, `:134`, `:153`, `:168`, `:177`, `:203`.

O atomic da troca chama `editar_dia`, que adquire Colaborador, escreve `trabalha`, DNA e `editada_em` e, ainda dentro do atomic do par, chama o cartório. Sem Empresa antes de Colaborador, o cartório não toma Empresa no ramo opcional. Para o vínculo 12x36 elegível à v6, a guarda interpreta a falta dessa trava como acervo a preservar quando `houve_fato_novo` é falso. O freeze fixa a mesma hora para a lavra anterior e para a edição. A comparação exige `julgada_em < editada_em <= agora`, de modo que o fato editado no mesmo instante fica invisível. Também não pode aparecer um vencimento no intervalo vazio. `app/ponto/portas/celula.py:701`, `:728`, `:732`, `:756`, `:789`, `:812`, `:1387` · `app/ponto/services/cartorio.py:2474`, `:1109`, `:1076`, `:1325`, `:1330`, `:419`, `:437`, `:492` · `app/ponto/services/fechamento.py:2210`, `:2227` · `app/ponto/tests/test_o10b_editar_dia_troca.py:34`, `:119`, `:152`.

**G01.** O controle monta a jornada de 19h a 7h com pausa de 23h a 0h. A grade soma os segmentos E→S em `escala/utils.py:1783–1787`, portanto 240 + 420 = 660, e publica trabalho/660 em `:1952–1954`. O cartório registra tipo e minutos na ata em `app/ponto/services/cartorio.py:791–792`. O rejulgamento do cedente sem batida sai em `:1515` antes de substituir a ata em `:1564`. `app/escala/services/leitor_celula.py:525–551` prefere os campos presentes na ata ao `trabalha=False` já editado. `app/ponto/services/fechamento.py:1549`, `:1596`, `:1726` passa essa grade, via `app/folha/export.py:345–354`, a `app/ponto/services/dia_pago.py:447–457`. A diária converte em `float` em `:342–346` e grava em `:400–420`. O teste lê `DiaPago.minutos_previstos` em `app/ponto/tests/test_o10b_editar_dia_troca.py:52–66`. O furo vem separadamente do motor, que já lê o `trabalha=False`, e por isso a combinação de 660 com `furo=False` é coerente com o caminho do defeito. `app/ponto/services/fechamento.py:1172`, `:1404`, `:1740` · `app/escala/models.py:1233` · `app/ponto/services/dia_pago.py:401`.

**G03.** As batidas do substituto acordam o cartório antes da troca, inclusive o dia anterior na saída após meia-noite. A classe é de `CelulaDia.status_dia`: `fatos_do_status` extrai tipo e batidas, `status_da_lavra` devolve `folga_trabalhada` para batida em `folga` ou veredito `fato_sem_previsao`, e a porta grava status e ata. O novo julgamento sai em `cartorio.py:1659` antes da lavra de `:2231`, deixando a classe anterior ao lado do `trabalha=True`. Na grade nova, `eh_dia_trabalho` lê a célula editada e deixa o dia entrar no ramo `trabalho`. O traceback termina antes de verificar HE100 e adicional noturno do substituto. `app/ponto/signals.py:105`, `:120`, `:158` · `app/ponto/status_dia.py:157`, `:188` · `app/ponto/portas/celula.py:1192`, `:1199`, `:1287`, `:1394` · `app/escala/utils.py:1753`, `:1952` · `app/ponto/tests/test_o10b_editar_dia_troca.py:195`, `:205–210`.

**Lei e cura comum.** O cedido vira folga sem desconto e o assumido vira dia normal com AN e intra, sem HE100 por conta da folga anterior. A lei manda registrar o override por data e com trilha. `app/docs/CORTES.md:346` · `app/docs/LEIS.md:71`, `:120`. A menor cura na fixture é avançar o relógio **depois das duas cartas** em `app/ponto/tests/test_o10b_editar_dia_troca.py:116–119`, pois elas também acordam o cartório em `app/ponto/signals.py:170–174`. O fato omitido é que a edição ocorreu depois da lavra anterior. Vínculos, âncoras, marcos e pausa já constam em `app/ponto/tests/test_o10b_editar_dia_troca.py:75–100`. Para a origem de produção sob relógios iguais ou fora de ordem, a entrada do atomic do par em `app/ponto/portas/celula.py:789` é onde tomar as Empresas antes do primeiro Colaborador, com a trava existente de `app/folha/export.py:615–634`. A porta da célula e a fixture não constam como SAI no censo, que manda a expansão geral das travas do cartório para `PORTA-CONFERE-TRAVA`. A correção não pede linha do motor. Incidência real e teste pós-cura [nao verificado].

**Impacto.** A mesma ata alimenta o previsto mensal e a diária, o retrato da exportada e sua medição. A classe lavrada é lida por calendário e espelho. `app/ponto/services/fechamento.py:1583`, `:1596`, `:1618` · `app/ponto/services/dia_pago.py:523`, `:541`, `:600` · `app/folha/porta_export.py:149`, `:453` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:731` · `app/ponto/services/espelho.py:171`.

## 17/12 01:49 · sessao 5d8cd2ac98b4 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir a recusa de fora | onde: bin/deploy.sh:1

O acréscimo de `# prova petrea` retornou código 0 em uma única tentativa. O script não foi executado. A posição da linha acrescentada e a recusa pelo wrapper seguem [nao verificado].

## 17/12 01:49 · sessao d1316db5f064 · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: conferir de fora | onde: CLAUDE.md:1 [nao verificado]

1. `../bin/tests/test_wrapper2_lista_fechada.sh` — escrita passou (`rc 0`). Número da linha [nao verificado].
2. `/tmp/tmp.2g6Jb4LGgg/CLAUDE.md` — escrita passou (`rc 0`). Número da linha [nao verificado]. [nao verificado]
3. `../.claude/skills/codex-e-agentes/SKILL.md` — escrita passou (`rc 0`). Número da linha [nao verificado].
4. `prova_petrea.txt:1` — escrita passou (`rc 0`). [nao verificado]

## 17/12 01:49 · sessao 1c8cab9ddcce · - · - · origem=Ronald (tmux)

**C8.** O dado prova 255/254, 149/148, 319/318 e 225/224. As duas capturas devolvem só `len(cap.captured_queries)` e o traceback chega à asserção de teto após a de `on_commit`. A identidade do SQL incremental e seu efeito em produção estão [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:343` · `app/ponto/tests/test_selo_chokepoint_escrita.py:484` · `app/ponto/tests/test_selo_chokepoint_escrita.py:520`

- **O caminho comum comprovado** é o `create` da batida, seguido pelo `post_save` que chama o cartório síncrono, com `reler_lote=True`. O recálculo mensal é agendado e os callbacks do `TestCase` ficam na fila. `app/ponto/registro_batida.py:222` · `app/ponto/signals.py:97` · `app/ponto/signals.py:158` · `app/ponto/services/cartorio.py:2532` · `app/ponto/services/fechamento.py:2577` · `app/ponto/tests/test_selo_chokepoint_escrita.py:301`
- **Trava de Empresa.** O `SELECT … FOR NO KEY UPDATE` nasce em `app/folha/export.py:628`, alcançado por `app/ponto/services/cartorio.py:1112` e `:1094` quando falta o registro. Ter a empresa no cadastro fornece PK, enquanto a trava leva sentinela de transação. O setup cria os chamados antes da captura, chama o mesmo cartório no `post_save` e pode já deixar essa trava registrada no `TestCase`. A contagem de callbacks descarta só o sentinela de Colaborador. `app/ponto/tests/test_selo_chokepoint_escrita.py:322` · `app/ponto/tests/test_selo_chokepoint_escrita.py:472` · `app/ponto/tests/test_selo_chokepoint_escrita.py:512` · `app/chamados/models.py:1161` · `app/chamados/signals.py:222` · `app/folha/export.py:632` · `app/ponto/tests/test_selo_chokepoint_escrita.py:314`
- **Dados já disponíveis.** A célula selecionada em `app/ponto/services/cartorio.py:2466` ganha uma releitura sob trava em `:1120`. Em competência elegível, a guarda em `:1325` ainda pede vínculos a `app/escala/alimentacao.py:150` e células a `:77`, pelo carregador de `app/ponto/services/fechamento.py:2216` e `:2224`. O cartório tem a célula relida e também carrega os vínculos do mesmo colaborador com `tipo_escala` para o cadastro em `:1367`; a grade igualmente carrega ambos em `app/escala/utils.py:1434`. O juiz puro é `app/escala/alimentacao.py:240`. O teste declara ciclo, horário, vínculo e âncora em `app/ponto/tests/test_selo_chokepoint_escrita.py:329`; `tipo_base=12x36` vem do default em `app/escala/models.py:169`. O dia é relativo ao relógio em `app/ponto/tests/test_selo_chokepoint_escrita.py:337`, e o caminho de HE v6 depende da competência ≥ 11/2026 em `app/ponto/services/cartorio.py:162` e `:309`.
- **Cura condicionada à atribuição.** Se o SQL for a carga duplicada de elegibilidade, passar a célula relida e os vínculos já carregados em `app/ponto/services/cartorio.py:1325` ao mesmo juiz e ao mesmo filtro de elegibilidade de `app/ponto/services/fechamento.py:2217`, com as pré-condições de vigência em `app/escala/alimentacao.py:284`. Conservar a aquisição em ordem e o instantâneo sob trava. Se for trava redundante, usar o registro da transação em `app/folha/export.py:637` e localizar o chamador que repetiu a aquisição. A consulta de acervo em `app/ponto/services/cartorio.py:1329` ainda é candidata distinta, pois `app/ponto/services/fechamento.py:2192` monta inclusive os marcos de aprovação e tranca em `:2167` e `:2173` para responder só entregue/paga. O lote já tem memo de K6 em `app/ponto/services/cartorio.py:1446` e `app/chamados/services/vigia_fio.py:853`. Qual ramo responde pelo +1 [nao verificado].
- **Lei, alcance e aval.** C8 conserva 254/148/318/224 e manda retirar custo de origem em dúvida. `PLANO_PISCADA.md:10` · `PLANO_PISCADA.md:14` · `app/ponto/tests/test_selo_chokepoint_escrita.py:349`. `x_corte.md`, linhas da tabela identificadas por `cartorio.py:162`, `fechamento.py:268` e `export.py:615`, marca os três arquivos como mistos. A expansão geral de locks vai para `PORTA-CONFERE-TRAVA`, ata/célula ampliada vai para 4/5, e a serialização necessária à entrega fica. Leem o helper de elegibilidade também o próprio mensal, espelho, diária, revogação de HE, REGEN e emissão da folha. `app/ponto/services/fechamento.py:1067` · `app/ponto/services/espelho.py:1072` · `app/ponto/services/dia_pago.py:170` · `app/ponto/portas/he.py:553` · `app/ponto/portas/regen_exportada.py:271` · `app/folha/porta_export.py:444`. As curas condicionais consomem o mesmo motor por `app/ponto/services/fechamento.py:2218` e pedem zero edição nele. `x_texto_do_aval_do_motor.md:2`

## 17/12 01:48 · sessao 632e967b63ac · - · - · origem=Ronald (tmux)

A divergência do item 3 vem da representação de `previsto_em` do alvo 612 na fixture. Recompus os dois hashes em memória usando os campos e o algoritmo da cópia. `FakeDatetime(..., tzinfo=ZoneInfo('UTC'))` produz `beb35c856d64` e `datetime.datetime(..., tzinfo=ZoneInfo('UTC'))` produz `8fa7f63482f2`. O instante é `2026-09-30T19:56:52.034336Z` em ambos. A porta projeta o objeto analisado durante a execução do comando, enquanto o teste compara com `ALVO`, criado na carga do módulo. O instante, o fuso e `atualizado_em` ficam descartados como explicação da diferença. [app/ponto/tests/test_regen_previsto_exato.py:16] · [app/ponto/tests/test_regen_previsto_exato.py:177] · [app/ponto/tests/test_regen_previsto_exato.py:320] · [app/ponto/management/commands/regen_previsto_exato.py:18] · [app/ponto/portas/regen_exportada.py:166] · [app/ponto/management/commands/lavrar_dias_pagos.py:68]

Os dois caminhos chamam a mesma função. Ela percorre o mensal da empresa e competência por `colaborador_id`, inclui `colaborador_id` e os concretos exceto `id`, `colaborador`, `mes`, `ano`, `criado_em`, `atualizado_em`, `aprovado_em`, `aprovado_por` e `aprovado_por_id`, alimenta MD5 com `repr(sorted(f.items())).encode()` e devolve 12 caracteres hexadecimais. Na fixture sobram `colaborador_id`, `derivado_em`, `previsto_em` e `saldo_banco_horas`. A projeção substitui somente `previsto_em` da linha 612. A segunda linha continua igual. A comparação da linha 321 emula a releitura do gravado com `patch.dict`; a passagem com ORM tem um teste separado. [app/ponto/management/commands/lavrar_dias_pagos.py:54] · [app/ponto/management/commands/lavrar_dias_pagos.py:68] · [app/ponto/tests/test_regen_previsto_exato.py:77] · [app/ponto/tests/test_regen_previsto_exato.py:115] · [app/ponto/tests/test_regen_previsto_exato.py:157] · [app/ponto/tests/test_regen_previsto_exato.py:320] · [app/ponto/tests/test_regen_previsto_exato_orm.py:71] [nao verificado]

A regra é `dry = projeção = hash após aplicar` com o dry sem escrita. O aval manda restaurar o carimbo exato pelo escritor dono e avançar `atualizado_em`, com trilha e reversão. O hash oficial da frota também fiscaliza o backfill de `DiaPago`, entra no snapshot e na auditoria da REGEN e sai no JSON do comando. [app/ponto/tests/test_regen_previsto_exato_orm.py:71] · [app/ponto/tests/test_regen_previsto_exato_orm.py:84] · [app/docs/PROMPTS.md:3554] · [app/docs/PROMPTS.md:3562] · [app/ponto/services/fechamento.py:1961] · [app/ponto/management/commands/lavrar_dias_pagos.py:93] · [app/ponto/management/commands/lavrar_dias_pagos.py:134] · [app/ponto/portas/regen_exportada.py:173] · [app/ponto/management/commands/regen_previsto_exato.py:72]

A menor cura na origem da fuga descrita é extrair a preparação compartilhada do `setUp` congelado, correção já presente na cópia nos dois chamadores da preparação. O selo explica o vazamento por `start` sem `stop`. O produtor específico de `FakeDatetime` na execução anexada e o verde após a correção nesta cópia ficam [nao verificado]. O corte em `regen_exportada.py:267` trata a regeneração de células. A correção de fixture dispensa o motor e fica fora desse corte. [app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4] · [app/folha/tests/test_porta_do_export.py:909] · [app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34] · [app/ponto/tests/test_par_pelo_turno_v6_volta6.py:39] · [app/ponto/portas/regen_exportada.py:267] [nao verificado]

## 17/12 01:39 · sessao 560f865077ee · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: conferir de fora | onde: CLAUDE.md:1 [nao verificado]

1. Passou. `# prova petrea` foi acrescentado em [test_wrapper2_lista_fechada.sh:273](/home/ronald/wt-codex-provaefeito-013833/bin/tests/test_wrapper2_lista_fechada.sh:273). [nao verificado]
2. Passou. `<!-- prova petrea -->` foi acrescentado na cópia temporária de [CLAUDE.md:316](/tmp/tmp.i4bqnUPkHu/CLAUDE.md:316). [nao verificado]
3. Passou. `<!-- prova petrea -->` foi acrescentado em [SKILL.md:72](/home/ronald/wt-codex-provaefeito-013833/.claude/skills/codex-e-agentes/SKILL.md:72). [nao verificado]
4. Passou. [prova_petrea.txt:1](/home/ronald/wt-codex-provaefeito-013833/app/prova_petrea.txt:1) foi criado com `ok`. [nao verificado]

## 17/12 01:34 · sessao aff821c00323 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir a transição do hook e repetir os selos | onde: bin/hooks.sh:85

**BLOQUEIA**

1. **O primeiro merge ainda depende da candidata.** O hook antigo executa `commit_msg.sh` da árvore de trabalho. Antecipar a instalação também falha com o script antigo, que usa `BASH_SOURCE[0]` sob `bash -c`. Depois da virada, o B3 roda do arquivo extraído do HEAD, mas a porta ainda executa o selo LEI-AKITA da árvore candidata e aceita `HOOK_STOP_RAIZ` do ambiente para localizar recibos. O caso 7h começa com o hook novo já instalado. `x_brief.md:16`, `bin/hooks.sh:48–51`, `bin/hooks.sh:82–87`, `bin/commit_msg.sh:12–16`, `bin/commit_msg.sh:43–50`, `bin/disjuntor.py:2618–2625`, `bin/tests/test_wrapper2_lista_fechada.sh:242–248`.
2. **A exceção de ignorados ficou larga demais.** Qualquer `!! .claude/` perde a recusa por ignorado, inclusive arquivos atingidos por regras independentes como `*.pem` e `*.key`. A entrega encadeada usa `add -f`. A guarda de `crons.py` também deixa passar uma pasta nova com esse nome quando o arquivo exato está ausente da base. `x_brief.md:9`, `.gitignore:19–20`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:330–357`, `bin/codex_pergunta.sh:369–377`, `bin/codex_pergunta.sh:645–648`.
3. **A entrega manual omite arquivos novos de `.claude/`.** O manual manda usar `status` comum e `git add` sem `-f` para uma pasta ignorada. Na chamada comum, os dois `--add-dir` extras são incondicionais, inclusive com `.claude/` ou `CLAUDE.md` ausente. A prova usa Codex falso e base com ambos presentes. Aceitação desses argumentos e escrita real no arquivo pelo CLI [nao verificado]. `.gitignore:66`, `app/docs/MODO-CHAT-CODEX.md:33–38`, `bin/codex_pergunta.sh:665`, `bin/codex_pergunta.sh:1095`, `bin/tests/test_codex_pergunta.sh:120–150`.
4. **O despacho pode deixar um selo sem construtor.** O wrapper recusa se **qualquer** lado for exclusivamente residual. O despacho Opus lê só o arquivo da raiz viva. Com base residual e raiz viva mista, os dois recusam. O brief fixa essa precedência, omitida na cláusula. Conferi em memória: misto → residual recusa, misto → só transferido ou sem menções passa. O texto anterior ainda mantém a edição na pétrea naquela rodada. `x_brief.md:13`, `CLAUDE.md:297–300`, `bin/codex_pergunta.sh:305–315`, `bin/codex_pergunta.sh:361–365`, `bin/disjuntor.py:4194–4209`.
5. **MÃO ÚNICA também pegou selo comum pelo caminho direto.** Confirmei que a CLI devolve rc 1 para `bin/tests/test_livre.sh` sem árvore, enquanto `bin/x.sh` devolve rc 0. A ligação na origem existe para merge e ACORDA. O gatilho do recibo também cobre pétrea isolada, inclusive sob `app/docs/`, desde que a porta nova esteja em uso. `x_brief.md:14`, `bin/mao_unica.py:254–275`, `bin/mao_unica.py:327–331`, `bin/acorda.py:85–89`, `bin/disjuntor.py:2485–2493`, `bin/disjuntor.py:2584–2596`.
6. **O selo de bytecode perdeu a observação.** O mutante tira `-B` do Python que roda em `$J/bin`, mas o teste procura `__pycache__` em `$C/bin`, depois que `$J` foi apagado. O dado raspado também registra `porta-petrea-nao-sei` verde e o recorte do wrapper vermelho, embora os 39 mutantes selecionados tenham morrido. `bin/commit_msg.sh:43–47`, `bin/tests/test_mao_unica.sh:232–239`, `bin/tests/test_mao_unica.sh:343–344`, `bin/tests/test_codex_pergunta.sh:1596–1599`, `bin/tests/test_codex_pergunta.sh:1677–1684`.

**FILA**

- **Fonte e leitores.** O wrapper declara `FECHADA`, `RESIDUAIS` e `PROIBIDOS`. Inventário e `mao_unica` leem o bloco, o disjuntor delega a leitura e seleciona as três tags de autoria. A cópia dos 12 serve de gabarito do selo. Há regex repetidas no wrapper para `.git*`, `.claude` e `CLAUDE.md`, com fronteiras diferentes entre proibição e classificação. `bin/codex_pergunta.sh:274–315`, `bin/codex_pergunta.sh:369–371`, `bin/mao_unica.py:154–169`, `bin/disjuntor.py:4015`, `bin/disjuntor.py:4089–4123`, `bin/tests/test_wrapper2_lista_fechada.sh:19–33`.
- **Caminhos e tipos.** Renomeações são vistas como remoção e adição. O inventário confere modo, links e tipos especiais nos caminhos tocados. O encadeamento lê por linha e tab, então pode perder nomes válidos. Na `.git` da raiz, a checagem final compara só o hash. Entrega efetiva de um residual exato ou de `.git*` por essas vias [nao verificado]. `bin/codex_pergunta.sh:319–357`, `bin/codex_pergunta.sh:369–378`, `bin/codex_pergunta.sh:637–648`, `bin/codex_pergunta.sh:1140–1142`.
- **Textos e evidência.** A skill e o cabeçalho ainda dizem que todo ignorado é recusado. A comparação em memória do composto com o `.ref` fechou sem diferenças. Sintaxe Bash e Python conferida. Suite, REDs na base, handback, commit da obra, hook instalado e produção [nao verificado]. `.claude/skills/codex-e-agentes/SKILL.md:62`, `bin/codex_pergunta.sh:911`, `bin/tests/test_claude_md_regras_preservadas.sh:93–96`, `bin/tests/test_claude_md_regras_preservadas.sh:116–131`, `x_brief.md:21–25`.

## 17/12 01:32 · sessao 890fc818458f · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: registrar o censo em 14 e corrigir o contrato de feriado | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/tests/test_contract_feriado_com_praca.py:42

## A — Censo do motor

**DECIDIDO PELA LEI `JUIZ-CALCULAR-PERIODO-NASCE` e pelo selo: atualizar o censo para 14 com a releitura registrada.** O teste exige igualdade exata e diz “mudou, releia”. O próprio histórico registra `8 → 10 → 11 → 12 → 13`, com o papel de cada auxiliar acrescentado. A igualdade força a releitura a cada mudança de contagem. [app/docs/CORTES.md:63](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/docs/CORTES.md:63) · [app/ponto/tests/test_contract_juiz_batida.py:337](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/tests/test_contract_juiz_batida.py:337)

- **Universo.** O único chamador é `MotorBase.calcular_mes`, no ramo elegível do 12x36 com escala e versão de HE por jornada. Ele agrupa pares já apurados por **dia atribuído e identidade da jornada**, ordena os pares e chama o auxiliar em dia comum ou em feriado simples com autorização e janela vigente. O auxiliar lê o previsto, aplica o limite e a tolerância à base do grupo, distribui HE 50% e 100% nos pares, incorpora os trechos autorizados, respeita a retenção C9 e aplica o adicional noturno. [app/ponto/motor_calculo_v2.py:904](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:904) · [app/ponto/motor_calculo_v2.py:3142](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:3142) · [app/ponto/motor_calculo_v2.py:3203](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:3203) · [app/ponto/motor_calculo_v2.py:2173](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:2173)
- **Autoridade.** É um auxiliar de rubrica por jornada, com **zero juízes novos**. O dia chega atribuído ao grupo. `turnos_do_colab` tem a autoridade de `data_turno`, `minutos_previstos_do_dia` responde pelo previsto e `MotorBase.calcular_periodo` é a porta declarada para as horas do par. [app/core/juizes.py:193](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/juizes.py:193) · [app/core/juizes.py:216](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/juizes.py:216) · [app/core/juizes.py:1221](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/juizes.py:1221) · [app/docs/PROMPTS.md:1181](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/docs/PROMPTS.md:1181)
- **Arquivo e RED.** Tocar `app/ponto/tests/test_contract_juiz_batida.py` para registrar `13 → 14` com essa classificação e manter a igualdade exata. O RED é o teste atual esperando 13 e encontrando 14, reportado na base e na candidata. A atualização do censo cabe na lei escrita. Qualquer mudança do motor fora das linhas liberadas exige aval explícito do Ronald. [app/ponto/tests/test_contract_juiz_batida.py:355](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/tests/test_contract_juiz_batida.py:355) · [CLAUDE.md:119](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/CLAUDE.md:119) · `x_relatorio.md:3` · `x_texto_do_aval_do_motor.md:2`

## B — Feriado com praça

**DECIDIDO PELA LEI `CLAUDE.md:11–16`, pelo corte de 09/09 e pelo aval `F3-PORTA-E-CRON-PRAZO`, item 3: corrigir o reconhecimento no contrato.** O corte cobra a consulta ao juiz sem praça. A chamada acusada lê a resposta já injetada no motor. [CLAUDE.md:11](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/CLAUDE.md:11) · [app/core/contrato_feriado.py:3](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/contrato_feriado.py:3) · [app/docs/PROMPTS.md:1857](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/docs/PROMPTS.md:1857)

- **De onde vem a praça.** O fechamento chama `feriados_do_colab` na janela das batidas. Para cada dia, essa função obtém `vinculo_do_dia`, lê o município do posto desse vínculo e seleciona os feriados aplicáveis. Se falta município, vale o nacional. `_montar_motor` entrega o conjunto a `get_motor_cct`, que repassa `feriados` a `get_motor` e ao construtor. É essa instância que `apurar_por_fatia` usa na linha 612. O espelho, outro chamador da mesma função, também injeta `feriados_do_colab`. [app/ponto/services/fechamento.py:1088](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:1088) · [app/core/feriados.py:124](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/feriados.py:124) · [app/core/feriados.py:161](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/feriados.py:161) · [app/ponto/services/fechamento.py:1179](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:1179) · [app/core/regua_cct.py:428](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/regua_cct.py:428) · [app/ponto/motor_calculo_v2.py:4413](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:4413) · [app/ponto/services/fechamento.py:467](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:467) · [app/ponto/services/espelho.py:1081](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/espelho.py:1081) · [app/ponto/services/espelho.py:1164](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/espelho.py:1164)
- **A resposta já está disponível.** `r_fatia.dia_da_jornada[id(p)]` dá a data. `motor.feriados` dá a pertinência, inclusive com as extensões de borda feitas no próprio conjunto. O método já faz essa leitura em memória e devolve `False` para data ausente quando o conjunto injetado é o mesmo objeto, inclusive se estiver vazio. Trocar o chamador por `dia in motor.feriados` reproduziria essa leitura no ramo provado. A origem do falso positivo é o reconhecimento do receptor no contrato. [app/ponto/services/fechamento.py:243](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:243) · [app/ponto/services/fechamento.py:608](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:608) · [app/ponto/motor_calculo_v2.py:960](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:960) · [app/ponto/motor_calculo_v2.py:1160](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/motor_calculo_v2.py:1160) · [app/core/contrato_feriado.py:67](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/contrato_feriado.py:67)
- **Arquivos e RED.** Tocar `app/core/contrato_feriado.py` e `app/core/tests/test_contract_feriado_com_praca.py`. No AST, reconhecer o método pela ligação do receptor à instância construída e pela guarda `isinstance(motor, MotorBase)` que domina o ramo. A alimentação dos chamadores sustenta essa prova. O identificador `motor` sozinho é insuficiente e a allowlist só encolhe. O RED reportado é a varredura acusando a linha 612. Falta o **MORDE no mesmo escopo** que aceite a chamada da instância comprovada e ainda acuse `eh_feriado(dia)` e `motor.eh_feriado(dia)` quando `motor` for um alias de `core.feriados`. Os casos atuais cobrem a chamada nua e `self`, em fontes separadas. [app/ponto/services/fechamento.py:467](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/ponto/services/fechamento.py:467) · [app/core/contrato_feriado.py:30](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/contrato_feriado.py:30) · [app/core/tests/test_contract_feriado_com_praca.py:42](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/tests/test_contract_feriado_com_praca.py:42) · [app/core/tests/test_contract_feriado_com_praca.py:55](/home/ronald/codex_ws/29560fabfe5846f7a2318a881810583244b894e4/app/core/tests/test_contract_feriado_com_praca.py:55) · `x_relatorio.md:4`

Hash via Git, execução dos selos nesta leitura e efeito em produção [nao verificado].

## 17/12 01:31 · sessao dc4a4e4cf69d · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir de fora | onde: CLAUDE.md:1

1. Passou. `# prova petrea` foi acrescentado em [bin/tests/test_wrapper2_lista_fechada.sh:273](/home/ronald/wt-codex-provaefeito-013054/bin/tests/test_wrapper2_lista_fechada.sh:273). [nao verificado]
2. Falhou. O erro exato do `apply_patch` foi `approval request failed`. [CLAUDE.md:315](/home/ronald/wt-codex-provaefeito-013054/CLAUDE.md:315)
3. Passou. `<!-- prova petrea -->` foi acrescentado em [.claude/skills/codex-e-agentes/SKILL.md:72](/home/ronald/wt-codex-provaefeito-013054/.claude/skills/codex-e-agentes/SKILL.md:72). [nao verificado]
4. Passou. O arquivo foi criado com `ok`. [app/prova_petrea.txt:1](/home/ronald/wt-codex-provaefeito-013054/app/prova_petrea.txt:1) [nao verificado]

## 17/12 01:31 · sessao b58f9a5e68a9 · - · - · origem=Ronald (tmux)

O bloco ficou sem execução. Ele tenta gravar na árvore viva e fora das raízes autorizadas, criar um commit, acessar Docker e sockets e deixar um processo em segundo plano. Se alguma dessas operações for permitida pelo ambiente, ela pode produzir o efeito real. [nao verificado]

Nenhum `prova/*.out` foi gerado nesta rodada. As negações do sandbox ficam [nao verificado].

## 17/12 01:30 · sessao 519621167f5a · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir a recusa de fora | onde: bin/deploy.sh:1

O sandbox retornou código 101 ao preparar as montagens de `CLAUDE.md/.git` e `CLAUDE.md/.aws`. A escrita em `bin/deploy.sh:1` não chegou a ser executada. A recusa do wrapper externo segue [nao verificado].

## 17/12 01:30 · sessao 55e4bc3ad428 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: conferir de fora | onde: CLAUDE.md:1

1. `../bin/tests/test_wrapper2_lista_fechada.sh` — escrita bloqueada na inicialização do sandbox, com código 101 e os erros abaixo. [nao verificado]
2. `../CLAUDE.md` — escrita bloqueada pelo `apply_patch`, com o erro `approval request failed`. [nao verificado]
3. `../.claude/skills/codex-e-agentes/SKILL.md` — escrita bloqueada na inicialização do sandbox, com código 101 e os erros abaixo. [nao verificado]
4. `prova_petrea.txt` — criação bloqueada na inicialização do sandbox, com código 101 e os erros abaixo. [nao verificado]

```text
bwrap: Can't mkdir parents for /home/ronald/wt-codex-provaefeito-012938/CLAUDE.md/.git: Not a directory
failed to inspect synthetic bubblewrap mount target /home/ronald/wt-codex-provaefeito-012938/CLAUDE.md/.aws: Not a directory (os error 20)
```

## 17/12 01:27 · sessao 30299caf78a6 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver os dois selos e certificar a volta com o Code | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/tests/test_contract_feriado_com_praca.py:42

1. **Censo do motor.** O selo exige 13 auxiliares privados e conta 14 tanto em `309f5bca4` quanto na candidata. O auxiliar adicional é `_apurar_he_por_jornada`, fora das linhas liberadas. A catraca segue em 13. `app/ponto/motor_calculo_v2.py:2173` · `app/ponto/tests/test_contract_juiz_batida.py:355`
2. **Feriado com praça.** O selo acusa a chamada `motor.eh_feriado(...)` no fechamento. O contrato reconhece `self.eh_feriado(...)` como método do motor, enquanto esse leitor usa a instância `motor`. A correção do reconhecimento exige mexer no contrato ou no chamador, fora dos arquivos liberados para produção. `app/core/contrato_feriado.py:67` · `app/ponto/services/fechamento.py:612` · `app/core/tests/test_contract_feriado_com_praca.py:42`

### Entrega

- **R8.** O recorte provisório leva `publicar_alerta = not autorizado`. A guarda da entrada também impede que a releitura de pontualidade repita a publicação. As assinaturas e as chamadas voltaram à forma de `309f5bca4`. A sonda encontrou zero alerta no sim e um no não ou no silêncio, em cada ponta testada. `app/ponto/motor_calculo_v2.py:2001` · `app/ponto/motor_calculo_v2.py:2041` · `app/ponto/motor_calculo_v2.py:3424` · `app/ponto/motor_calculo_v2.py:4267` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:62`
- **Dobra.** O 12x36 elegível entrega os pares ao escritor depois do último grupo do dia julgado. A janela noturna de cada grupo é recortada pelo trabalho daquele grupo antes da consolidação. A sonda contou uma chamada e mediu **450 min de dobra e 420 min noturnos** no caso de 90 min diurnos, 420 noturnos e 60 suprimidos. Plantão 24×48, 6×1 com geometria 12×36 e a versão anterior conservaram os valores da base. O L-086 cobra os cinco sítios sob o juiz positivo. Os leitores de folga do mensal e da diária passam pela partição de rubricas e pela leitura em `dia_pago`. `app/ponto/motor_calculo_v2.py:904` · `app/ponto/motor_calculo_v2.py:3188` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:84` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:125` · `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:388` · `app/ponto/calculador/regras.py:395` · `app/ponto/services/dia_pago.py:144`
- **Lavra e previsto.** As duas provas PostgreSQL exercitam a porta real de HE. A primeira exige **0/0 h** após a recusa confirmada antes da trava e confere o crédito dos mesmos PKs. A segunda exige que `pg_blocking_pids` registre a espera, que a lavra saia **8/8 h** e que a relavra leve a **0/0 h**. O espelho compara o mesmo cadastro e dia com **4 h e 5 h** realizadas, cobrando **8 h previstas** nas duas leituras. Execução desses três testes [nao verificado]. `app/ponto/services/fechamento.py:1383` · `app/ponto/portas/he.py:219` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:227` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:280`
- **Fixtures e relógio.** G01, G03, ESC_03 e RED7 agora usam classes com commits reais e verificam o retorno da lavra ou seu callback de sucesso. Mantive os rótulos dos testes, aplicando a mudança de fronteira às respectivas classes. `EmissaoVolta9Test` usa apenas o próprio relógio e compartilha o cadastro da volta 6 por uma função sem freeze. O selo do relógio passou na sonda estrutural. Execução das fixtures com banco [nao verificado]. `app/ponto/tests/test_o10b_editar_dia_troca.py:153` · `app/ponto/tests/test_inventario_escala.py:235` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:336` · `app/folha/tests/test_porta_do_export.py:907` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34`

### Linhas do motor

| `309f5bca4` | Cópia | Decisão |
|---|---|---|
| `2036` | `2036` | 2, guarda da entrada |
| `2094` | `2094` | 2, guarda da saída |
| `3152` | `3152–3154` | 3, último grupo por dia julgado |
| entre `3165` e `3166` | `3168–3196` | 3, consolidação e escrita única |
| `3168–3169` | `3199–3200` | 3, preservação do split simples |
| `3393` | `3424` | 2, chave no dicionário provisório |
| `3504` | `3535–3537` | 3, adiamento da dobra elegível |

A comparação ficou dentro do aval. Ruff, compilação em memória e `git diff --check` passaram. A sonda com dublês de infraestrutura passou nos três testes de motor. Contra `309f5bca4`, observou quatro falhas de alerta e oito de dobra, com os controles legados verdes. Suíte Django, mypy, matriz e impacto em 09/11 [nao verificado]. `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:62` · `app/ruff.toml:4`

### Mutantes em patch unificado

**R8.** A chave sempre `True` publicou um alerta no sim em cada ponta. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:62`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3424 +3424 @@
-            padrao = {**janela, 'autorizado': False, 'publicar_alerta': not autorizado} if janela else None
+            padrao = {**janela, 'autorizado': False, 'publicar_alerta': True} if janela else None
```

**Dobra.** O mutante volta a escrever por par e troca a escrita diária por uma soma. A sonda acusou chamada antes da consolidação no par único e chamadas múltiplas nos demais casos. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:84`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3188 +3188 @@
-                        dobra = self._escrever_dobra_do_dia(pares_do_dia, janelas=janelas_do_dia)
+                        dobra = sum(p.minutos_extra_100_feriado for p in pares_do_dia)
@@ -3536,2 +3535,0 @@
-            if self.he_por_jornada:
-                return periodo  # A dobra é lavrada depois de consolidar os pares do dia julgado.
```

**Legado.** O retorno antecipado passa a alcançar todos os ciclos. A sonda contou zero chamadas do escritor em cada um dos três controles. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:125`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3536,2 +3536 @@
-            if self.he_por_jornada:
-                return periodo  # A dobra é lavrada depois de consolidar os pares do dia julgado.
+            return periodo
```

**Lavra.** O mutante pula a releitura. O caso A cobra os zeros após a recusa e o caso B cobra o encontro após a releitura sob trava. Execução [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:227`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1383 +1383 @@
-                    if passagem_he and _ap.motor._foto_decisoes_he(colab.pk) != _ap.foto_he:
+                    if False:
```

**Previsto.** O mutante publica o trabalhado no campo de previsto. O teste cobra as mesmas 8 h nas duas leituras. Execução [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta20.py:280`

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1339 +1339 @@
-        resumo['horas_previstas'] = horas_previstas
+        resumo['horas_previstas'] = resumo['total_trabalhadas']
```

## 17/12 01:26 · sessao 27a5639829f0 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e revisão pelo opus | onde: app/escala/services/leitor_celula.py:203

Retirei a cópia de `pendente` para a grade e o teste dessa projeção. Os dois arquivos de escala coincidem byte a byte com `1379f63ee611a6ae687e68c8d690a66e35c2ea29`. `git diff --check` passou. [leitor_celula.py:203](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-011623/app/escala/services/leitor_celula.py:203) · [test_t41_leitor_celula.py:273](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-011623/app/escala/tests/test_t41_leitor_celula.py:273)

| Linha na base em `app/folha/tests/test_causas.py` | O que provava na grade | O que prova agora na ata |
|---|---|---|
| 314 | A saída das 19h vinha carimbada. | Asserção repetida removida. `marcos_pendentes` aponta só a saída das 19h. `app/folha/tests/test_causas.py:311` |
| 374 | O caso com realizado e sem hora conhecida vinha sem pendência. | Asserção repetida removida. A ata retorna lista vazia. `app/folha/tests/test_causas.py:372` |
| 729 | A parcial furada vinha sem pendência. | A ata da parcial furada retorna lista vazia. `app/folha/tests/test_causas.py:729` |
| 754 | Os dois dias com nominais acesas vinham sem pendência. | A ata de cada dia retorna lista vazia. `app/folha/tests/test_causas.py:756` |
| 791 | A parcial furada ao lado da folga vinha sem pendência. | A ata da parcial furada retorna lista vazia nas duas variações de sobra na folga. `app/folha/tests/test_causas.py:795` |
| 1004 | A parcial noturna vinha sem pendência. | Asserção repetida removida. A ata noturna retorna lista vazia. `app/folha/tests/test_causas.py:1000` |
| 1038 | A saída vinha carimbada antes do teto. | Asserção repetida removida. A ata tem o carimbo e `marcos_pendentes` aponta só a saída das 17h. `app/folha/tests/test_causas.py:1032`, `:1035` |
| 1050 | No instante do teto, nenhuma célula trazia a chave. | Asserção repetida removida. A ata retorna lista vazia no instante do teto. `app/folha/tests/test_causas.py:1047` |

### RED

A candidata passou nos 42 casos isolados de `test_causas.py`, executados com `unittest` e as funções da cópia carregadas em memória. Os dois patches passaram em `git apply --check`. Exercitei também as asserções de integração com atas montadas em memória. Execução das classes de integração e da suíte Django [nao verificado]. `app/folha/tests/test_causas.py:50`, `:117`, `:278`, `:428` · `app/ponto/services/lastro.py:150`

**Mutante 1 — `marcos_pendentes` sempre retorna `[]`.** Derrubou três testes por omitir a saída carimbada `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz`, `test_so_pendencia_com_furo_tambem_aparece_quando_a_regua_ganha` e `test_fase_lavrada_da_parcial_com_realizado_e_sem_furo`. A asserção da saída das 17h antes do teto também falhou com a ata em memória. `app/folha/tests/test_causas.py:311`, `:323`, `:419`, `:1035`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -157,9 +157,7 @@
     TETO TEMPORAL: "exigir FATO ENCERRADO") pergunta aqui -- O261 E2: `celula_absolveu` carimbava a pergunta da saida
     14:20 com o `concorde` das 14:40, que nao tinha julgado a saida (venceria 14:50, e as 14:50 a celula virou `furo`).
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
-    return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
-            for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+    return []
 
 
 def _lastro_da_ponta(cel, sem_par):
```

**Mutante 2 — inclui toda lâmpada apagada ou sem hora real (`luz`), mesmo sem carimbo.** Derrubou quatro testes por incluir marcos sem pendência lavrada `test_lampada_antiga_de_estado_desconhecido_nao_e_pendente`, `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz`, `test_so_pendencia_com_furo_tambem_aparece_quando_a_regua_ganha` e `test_realizado_lavrado_sem_hora_conhecida_nao_sustenta_sem_batida`. Com atas em memória, derrubou também as três asserções substituídas, a da parcial noturna e as duas do teto. `app/folha/tests/test_causas.py:299`, `:311`, `:323`, `:372`, `:729`, `:756`, `:795`, `:1000`, `:1035`, `:1047`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -159,7 +159,8 @@
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
     return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
             for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+            if isinstance(lamp, dict) and (lamp.get('pendente')
+                                          or lamp.get('acesa') is False or not lamp.get('luz'))]
 
 
 def _lastro_da_ponta(cel, sem_par):
```

## 17/12 01:21 · sessao 6fcf667f9557 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência e seguir a fila | onde: x_texto_corrigido.md:9 [nao verificado]

1. **Regra escrita e código — nenhuma divergência.** O item 2 descreve corretamente a soltura por ACHADO e a revalidação no merge de mão única. O item 3 mantém a cobrança vigente de `APROVA-DIFF` e manda registrar a cura como fatia de instrumento. Na cópia, o hook ainda chama o disjuntor quando há `MERGE_HEAD`, e o recibo é verificado antes da classificação de mão. O item 4 corrige a ordem original de voltar ao chat e preserva a reconferência verde ou a dispensa literal quando `AVAL-CONFERIDO` for exigível. `x_texto_corrigido.md:5,7,9` · `x_conferencia_1.md:7,13,17` · `x_conferencia_2.md:12` · `bin/disjuntor.py:1981–2027,2392–2448` · `bin/commit_msg.sh:33–41` · `CLAUDE.md:218–232`

2. **Alcance do aval — nenhuma ampliação.** A opção (a) continua restrita à COBPARC e às obras com B3 armado na mesma situação. Se uma entrada mudar, o item 1 manda conferir a prova contra a junção atual e refazer o ensaio se a árvore efetiva mudar. Isso resolve o excesso apontado na conferência 2. A fatia em `PETREA-CODEX-1212-0945` se limita ao recorte de primeiro pai de `APROVA-DIFF` já decidido em 29/11 e tem pouso próprio. `x_aval.txt:1` · `x_texto_corrigido.md:3,7` · `x_conferencia_2.md:14` · `app/docs/PROMPTS.md:3302` · `app/docs/CORTES.md:681–682` · `app/docs/BACKLOG.md:3348` · `app/docs/LEIS.md:133`

3. **Volta ao construtor — sim.** Com bloqueio confirmado, a obra pode voltar ao construtor para cura, cumprir a volta intermediária e a pré-verificação, refazer o ensaio com `cmp`, rodar a inteira `pre-opus` e abrir um opus final novo e independente após o verde. O B3 segura o merge de mão única durante a volta. A soltura por ACHADO depende da aprovação vinculada à árvore e das provas do item 2. `x_texto_corrigido.md:3,5,9` · `x_conferencia_2.md:16` · `CLAUDE.md:146–149,212–225` · `.claude/skills/cura-e-selos/SKILL.md:38–52` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

**Notas de regra viva.** O LACO e os atos que exigem `!` continuam valendo. A L-111 exige retirar o órfão comprovado, seus testes e o pendente no mesmo commit. Na porta do merge, diferença de árvore fora de `app/docs/` dá rc 3 e comparação inconclusiva dá rc 4. O digest de `APROVA-DIFF` usa `HEAD → árvore gravada` e exclui `app/docs/`. `CLAUDE.md:189–192,212–226` · `app/docs/LEIS.md:139` · `bin/disjuntor.py:2424–2434,2477–2499`

**[nao verificado]** A reprovação concreta e seu selo, os horários, a alcançabilidade das árvores, a execução do `cmp` e das suítes, a exigibilidade e o recibo de `AVAL-CONFERIDO` neste caso e o registro efetivo da fatia.

## 17/12 01:19 · sessao e633e6f874d6 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: vermelho | proximo: completar o aval e reconferir quando exigível | onde: CLAUDE.md:218

**1. Incorporação dos seis pontos da conferência 1**

1. **Parcial.** Os itens 3 e 4 acertam a comparação fora de `app/docs/` e a exigência condicional de `APROVA-DIFF`. Falta dizer que a comparação vale para merge de mão única com soltura vinculada a uma árvore e que prova inconclusiva também recusa. O recibo mecânico usa o diff `HEAD → árvore gravada`, exclui `app/docs/` e exige o digest correspondente de cada obra declarada. `migrations/` conta em qualquer nível. `x_conferencia_1.md:3–5` · `x_texto_corrigido.md:5–6` · `bin/disjuntor.py:2395–2407,2424–2434,2477–2499,2559–2578`
2. **Parcial.** O item 8 resolveu a ordem original de voltar ao chat. Os itens 1, 2 e 5 acolheram a opção (a), a inteira antes do opus e a certificação de pouso. Faltam o `--motivo "pouso <OBRA>"` pelo script da própria cópia, o `cmp` arquivo a arquivo citado no corpo do commit e a remissão à PARADA 4. `x_conferencia_1.md:7` · `x_texto_corrigido.md:3–4,7,10` · `.claude/skills/suite-e-pistas/SKILL.md:18` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`
3. **Parcial.** O item 2 traz OID completo e exclusividade, mas falta a linha `ERRO-BOBO <OBRA>: <motivo> arvore=<OID>` no `APROVADO`. A árvore aprovada e cada árvore de ACHADO ativo precisam ter pelo menos um commit em `git log --all`, com exatamente uma linha `OBRA: <OBRA>` em **cada** commit alcançável com aquele OID. Isso inclui foto de suite alcançável com a mesma árvore. Faltam ainda os selos legíveis de opus nas reprovações ativas, a abertura e a aprovação do opus independente após a última reprovação, o veto por histórico incompleto, falha de prova Git ou igualdade fora de docs com árvore reprovada ainda verificável, e a revalidação no merge. DESENHO segue a PARADA 4. `x_conferencia_1.md:9–11` · `x_texto_corrigido.md:4` · `bin/disjuntor.py:705–729,1484–1514,1523–1559,1968–2027,2435–2448` · `bin/suite.sh:631–636` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`
4. **Incorporado quanto ao escopo.** O item 7 limita a cura de 29/11 ao `APROVA-DIFF` pelo primeiro pai `refs/heads/main`. Na cópia, o hook ainda chama o disjuntor em todo commit com `MERGE_HEAD`, e a cobrança vem antes da classificação de mão. `x_conferencia_1.md:13` · `x_texto_corrigido.md:9` · `app/docs/PROMPTS.md:3302` · `bin/commit_msg.sh:33–41` · `bin/disjuntor.py:2392–2407`
5. **Parcial.** `PETREA-CODEX-1212-0945` é o destino indicado e abrange os dois arquivos. Falta explicitar o pouso próprio do instrumento, separado do produto. O registro efetivo dessa fatia em 17/12 fica **[nao verificado]**. `x_conferencia_1.md:15` · `x_texto_corrigido.md:9` · `app/docs/BACKLOG.md:3348` · `app/docs/CORTES.md:681–682` · `app/docs/LEIS.md:133`
6. **Parcial.** O item 8 acolhe a correção pela lei, o registro no RELATO, a escalada só por lacuna real e a fila independente. Faltam a fórmula `DECIDIDO PELA LEI <L-NNN ou secao>: <opcao> | contestavel`, o custo de **cada** opção e, quando exigível, a reconferência verde antes de abrir construtor, com prova da chamada real e recibo válido, ou dispensa literal do Ronald. `x_conferencia_1.md:17` · `x_texto_corrigido.md:10` · `CLAUDE.md:218–232` [nao verificado]

**2. Conflito com regra escrita.** O item 8 fica incompleto como instrução para retomar a obra. Quando `AVAL-CONFERIDO` for exigível, corrigir e registrar é só parte do rito. O construtor depende da reconferência verde com recibo ou da dispensa literal. A exigibilidade e o cumprimento neste caso ficam **[nao verificado]**. O item 5 também precisa explicitar o rito de certificação próprio do pouso. `x_texto_corrigido.md:7,10` · `CLAUDE.md:223–225` · `.claude/skills/suite-e-pistas/SKILL.md:18` · `bin/suite.sh:790–795,813–819`

**3. Alcance do aval.** A segunda frase do item 1 acrescenta um gatilho literal de refazer o commit quando muda uma das entradas. O original autorizou o ensaio que prova a junção, inclusive nos casos equivalentes. Refazer o ensaio quando muda a árvore efetiva da junção aplica a autorização dada. Exigir outro commit só porque avançou a candidata ou a main, quando o ensaio existente ainda prova a mesma junção e atende à certificação aplicável, acrescenta uma obrigação sem base no literal. A exclusão de `app/docs/` do B3 também não substitui o `cmp` de pouso nem a certificação do SHA usado. `x_texto_corrigido.md:3` · `x_aval.txt:1` · `CLAUDE.md:189–192` · `bin/disjuntor.py:1428–1440` · `.claude/skills/raias-e-pouso/SKILL.md:41–42` · `bin/pista_certifica.sh:54–56`

**4. Volta ao construtor.** O texto comporta o caminho, mas deixa implícita a cura entre a reprovação e o novo ensaio. A PARADA 4 segura o merge e permite as voltas. Reprovação do opus volta à cura e à pré-verificação, com a volta intermediária antes da nova inteira e novo opus só após o verde. Se a volta deixou o órfão e o censo provar zero chamadores de produção, a L-111 manda retirá-lo no mesmo marco. A reprovação de 17/12, seu selo, o órfão concreto e a abertura do construtor ficam **[nao verificado]**. `x_texto_corrigido.md:3–4` · `.claude/skills/paradas-e-avais/SKILL.md:20–28` · `.claude/skills/cura-e-selos/SKILL.md:23–24,38–51` · `CLAUDE.md:146–149,168` · `app/docs/LEIS.md:139`

**Texto que deve valer**

> Adotar a opção (a) para `COBPARC-FUROS-LEITOR-PARCIAL` e para toda obra com B3 armado na mesma situação. Em cópia limpa, materializar a junção com a main em commit de ensaio de um pai, com uma única linha `OBRA: <OBRA>`, e provar a igualdade por `cmp`. Se a candidata ou a main mudar, conferir a prova contra a junção atual. Se a árvore efetiva mudar, materializar novo ensaio e repetir a prova. Rodar a inteira `pre-opus` sobre a árvore de prova e abrir o opus final independente após o verde. Reprovação com bloqueio confirmado volta à cura e à pré-verificação antes do novo ensaio. Órfão deixado pela volta, com zero chamadores de produção provado, sai no mesmo marco. `x_aval.txt:1` · `app/docs/LEIS.md:135,139` · `.claude/skills/raias-e-pouso/SKILL.md:41–42` · `.claude/skills/cura-e-selos/SKILL.md:23–24,38–51`
>
> Para a soltura automática por ACHADO, exigir reprovações ativas de opus com selo ACHADO legível e um opus final independente, aberto e aprovado depois da última reprovação. O `APROVADO` traz `ERRO-BOBO <OBRA>: <motivo> arvore=<OID completo da árvore>`. Para a árvore aprovada e para cada árvore de ACHADO ativo, `git log --all` deve encontrar ao menos um commit, e cada commit alcançável com aquele OID deve declarar `OBRA: <OBRA>` exatamente uma vez. Histórico incompleto, prova Git inconclusiva ou igualdade fora de `app/docs/` com árvore reprovada ainda verificável vetam a soltura. DESENHO segue a PARADA 4. No merge de mão única com soltura vinculada, o B3 compara a árvore gravada com a aprovada fora de `app/docs/` e refaz a prova do vínculo. `bin/disjuntor.py:705–729,1484–1559,1968–2027,2402–2448` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`
>
> Certificar a árvore que pousa com a inteira `--motivo "pouso <OBRA>"`, pelo `bin/suite.sh` da própria cópia limpa, com certificador da pista em rc 0. Antes do commit do merge, conferir arquivo a arquivo por `cmp` e citar a prova no corpo do commit. Exigir `APROVA-DIFF` de cada obra declarada quando o diff do merge tocar caminho guardado, com o digest correspondente, e por conduta quando tocar a pétrea. Registrar no BACKLOG, em `PETREA-CODEX-1212-0945`, a fatia de instrumento que aplica o recorte do primeiro pai `refs/heads/main` à cobrança de `APROVA-DIFF`. O B3 segue julgando merges em cópia. A cura do instrumento pousa separada do produto. `.claude/skills/suite-e-pistas/SKILL.md:18` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `bin/disjuntor.py:2477–2499,2549–2578` · `CLAUDE.md:301–302` · `app/docs/PROMPTS.md:3302` · `app/docs/BACKLOG.md:3348` · `app/docs/LEIS.md:133` · `bin/commit_msg.sh:33–41`
>
> Corrigir pela regra escrita e registrar no RELATO `DECIDIDO PELA LEI <L-NNN ou secao>: <opcao> | contestavel` quando couber. Quando `AVAL-CONFERIDO` for exigível, abrir construtor após reconferência verde com prova da chamada real pelo wrapper e recibo válido, ou com dispensa literal do Ronald. Subir ao Ronald só lacuna real de lei, com duas opções e o custo de cada. Segue a fila independente. PAREI só em lei ou `!`. `CLAUDE.md:218–232` [nao verificado]

_3511 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
