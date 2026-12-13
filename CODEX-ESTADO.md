# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 21:35** · publicado em **12/12/2026 21:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 21:35 · sessao ef13397397c0 · COPIAR-TIPO-PERDE-HORARIO · sonda · origem=Code

RESUMO: achado | proximo: reproduzir a perda de horário no Duplicar com um RED e conferir o cadastro da cópia 366 | onde: app/escala/services/cadastro_tipo.py:391

### 1. O que a cópia perde

O Duplicar chama `copiar_tipo`, que usa uma lista fixa de campos. `nivel` e `intervalo_modo` ficam fora dessa lista, mas o `save()` os recalcula. A tabela usa as contagens do anexo como fornecidas, sem conferência em produção. `app/escala/views.py:144`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/models.py:761` [nao verificado]

| Campo ou filho omitido | Tipos fora do padrão no anexo [nao verificado] | Efeito e leitor |
|---|---:|---|
| `permite_hora_extra` | 171 | Volta a `False`. A triagem passa a rotular a batida como “Batida não permitida” e o processador volta a considerar alertas pós-saída. São efeitos de triagem e alerta. `app/escala/models.py:58`, `app/ponto/services/triagem_batida.py:307`, `app/ponto/management/commands/processar_alertas_turno.py:129` |
| `he_extra_antes_min`, `he_extra_depois_min` | 7 em cada | Voltam a zero. A janela perde os minutos de HE autorizada pela escala antes da entrada ou depois da saída. O gerador grava esses minutos no DNA e `janela_he` os usa para calcular a sobra fora da janela. `app/escala/models.py:78`, `app/ponto/management/commands/gerar_celulas.py:128`, `app/ponto/janela_he.py:125`, `app/ponto/janela_he.py:192` |
| `folga_calendario_padrao_id` | 19 | Perde a referência ao plano. O wizard deixa de mostrar o plano selecionado e o serviço de vínculo deixa de aplicar esse calendário automaticamente quando o vínculo ainda está sem calendário. `app/templates/escala/wizard_tipo_escala.html:120`, `app/colaboradores/services/vinculo.py:153` |
| `intervalo_modo` | 100 | É derivado dos pares declarados. Se a pausa fixa só existe em `horarios_por_dia`, perder o mapa pode mudar o modo para duração. `marcos_do_dia` passa então a omitir os marcos fixos de pausa. `app/escala/models.py:233`, `app/escala/models.py:326`, `app/escala/models.py:790` |
| `intervalo_indenizavel` | 63 | Volta a `False`. Pode mudar a indicação `INT` no rótulo e muda a flag que o juiz devolve. O motor documenta que sua política de indenização segue sem usar essa flag. `app/escala/models.py:108`, `app/escala/models.py:554`, `app/ponto/juiz_batida.py:425`, `app/ponto/motor_calculo_v2.py:925` |
| `intervalo_duracao_min` | 23 | Volta a 60. Pode mudar o intervalo declarado que o motor consulta quando o juiz chega à duração, além do valor no wizard e na validação pelo modo duração. `app/escala/models.py:110`, `app/escala/models.py:608`, `app/ponto/juiz_batida.py:169`, `app/ponto/motor_calculo_v2.py:934`, `app/templates/escala/wizard_tipo_escala.html:96` |
| `ciclo_dias` | 0 | Volta a 7. Na exibição de uma personalizada com blocos, o rótulo passa a interpretar as posições como dias da semana. O leitor atual de dias da personalizada usa `horarios_por_dia`. `app/escala/models.py:125`, `app/escala/models.py:433`, `app/escala/models.py:862` |
| `data_ancora` | 164 | Perde a data legada do tipo. A fase de 12x36 e 24x48 usa a âncora declarada no vínculo. `app/escala/models.py:135`, `app/escala/models.py:1282`, `app/ponto/motor_calculo_v2.py:2563` |
| `nivel` | 209 | É recalculado a partir do mesmo pai. Em uma origem consistente, dá o mesmo nível. A validação usa o nível do pai para impedir netos. `app/escala/services/cadastro_tipo.py:408`, `app/escala/models.py:379`, `app/escala/models.py:771` |
| `perfil_apuracao_id` | 165 | Perde a FK legada. O registro da remoção da tela informa que o motor não lê esse perfil do tipo e que a exportação resolve rubricas por `RubricaDominio`. `app/escala/models.py:185`, `app/ponto/views.py:3152` |
| `horarios_por_dia` | 103 | Perde os horários por dia, como sábado reduzido. Os marcos voltam ao horário padrão. Na personalizada, o mapa também define os dias de trabalho. O gerador usa os marcos no DNA, e o painel de cobertura e o rótulo da personalizada também leem o mapa. `app/escala/models.py:326`, `app/escala/models.py:498`, `app/escala/models.py:862`, `app/ponto/management/commands/gerar_celulas.py:85`, `app/ponto/selecao_periodo.py:218` |
| `apelido` | Fora do anexo [nao verificado] | Também está omitido e volta vazio. Some do rótulo canônico. `app/escala/services/cadastro_tipo.py:393`, `app/escala/models.py:111`, `app/escala/models.py:420` |
| `TipoEscalaBloco` | 0 tipos com blocos | O Duplicar deixa para trás os blocos legados que ainda aparecem nos rótulos das personalizadas. `derivar_tipo` já recria cada bloco para o novo tipo. `app/escala/models.py:433`, `app/escala/models.py:498`, `app/escala/models.py:1524`, `app/escala/services/cadastro_tipo.py:441` |

### 2. Produção e as três perguntas da entrada

1. **Já faz?** A escala já calcula os marcos a partir de `horarios_por_dia` quando o cadastro contém o mapa. O Duplicar deixa esse mapa para trás. A falha está na criação da cópia. `app/escala/models.py:326`, `app/escala/services/cadastro_tipo.py:391`, `CLAUDE.md:225`
2. **Quanto afeta?** O anexo informa **393 de 407 tipos** fora do padrão em pelo menos um dos 12 campos sondados e **zero tipos com blocos**. Das **11 cópias listadas**, 10 foram pareadas com uma origem, **8 divergem**, 2 coincidem nos campos comparados e a 363 ficou sem origem pareada. As divergentes somam **3 colaboradores vigentes**. A 366 tem **1** e diverge em `horarios_por_dia`. A 352 tem **2** e diverge em `data_ancora` e `perfil_apuracao_id`. A sonda mostra diferenças atuais. A origem histórica do pareamento, edições posteriores da cópia ou da origem, renomeações, dias afetados e dinheiro errado já exportado ficam [nao verificado]. Assim, o número está abaixo de 10, e a condição de exportação para fechar como correção cadastral ou lista ao DP segue [nao verificado]. `CLAUDE.md:227`
3. **Cabe na origem?** Sim. A prevenção cabe em `copiar_tipo`, reutilizando a clonagem existente. Para o passivo, a conferência de cadastro começa pela 366, a única cópia listada com vínculo vigente e divergência num campo que define os marcos do dia. `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:425`, `app/escala/models.py:326`, `CLAUDE.md:228` [nao verificado]

### 3. Menor cura e casos RED

- **Reusar `derivar_tipo` dentro de uma transação**, com `codigo='AUTO'`, `descricao=nome_novo`, `template_nome=nome_novo`, `template_pai=original.template_pai`, `is_template=True` e `editavel=True`. A irmã fica sob o mesmo pai e recebe PK e código próprios. A proposta preserva também `apelido`, passando-o explicitamente porque o helper o limpa por padrão. `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:425`, `app/escala/models.py:761`
- **Validação.** Hoje, tanto `objects.create()` quanto o `save()` usado por `derivar_tipo` passam pelo `full_clean()` do modelo, após derivar código, nível e modo. Isso inclui hierarquia, ciclo semanal, mapa de horários e guardas de intervalo. A cópia contorna as validações e normalizações específicas de `salvar_tipo`, como a exigência de folga fixa ou plano para um novo 6x1 no wizard. Uma origem legada pode ser recusada ao copiar, e a view já devolve a mensagem do erro. `app/escala/models.py:347`, `app/escala/models.py:761`, `app/escala/services/cadastro_tipo.py:142`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:440`, `app/escala/views.py:153`
- **RED de horário e campos.** Pelo Duplicar, usar uma origem com sábado reduzido, pausa declarada só no mapa e valores fora do padrão nos campos persistidos. Conferir o mapa, os marcos do sábado e do dia com pausa, o modo `fixo` e os valores copiados. Cobrir também o modo duração com minutos diferentes de 60. `app/escala/views.py:144`, `app/escala/models.py:326`, `app/escala/models.py:790`, `app/escala/services/cadastro_tipo.py:393`
- **RED de filhos, identidade e recusa.** Usar uma personalizada com dois blocos e exigir novos IDs para ambos, com os mesmos dias e horas. Conferir nome novo, mesmo pai, código distinto e cópia editável no catálogo. Com origem legada inválida ou falha forçada ao gravar um bloco, exigir que o erro apareça e que nenhuma cópia parcial reste. Casos propostos, execução [nao verificado]. `app/escala/services/cadastro_tipo.py:408`, `app/escala/services/cadastro_tipo.py:429`, `app/escala/models.py:798`, `app/escala/views.py:153`

### 4. Obra em voo

A `INTERVALO-ABAIXO-DO-MINIMO-1112-0912` tem sobreposição confirmada em `app/escala/models.py`, na validação que a cópia executa. O RELATO registra o redesenho nessa área e o relançamento da c35. A entrada também aponta `app/escala/admin.py` e `app/escala/views.py`. O diff da candidata nesses dois arquivos e o pouso ficam [nao verificado]. A cura proposta cabe no serviço e usa a mesma validação do modelo que essa obra está revendo. `app/docs/RELATO.md:3681`, `app/docs/RELATO.md:3684`, `app/escala/services/cadastro_tipo.py:440`, `app/escala/models.py:798`

## 12/12 21:31 · sessao 5bf10aa487ef · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: testar a saída da SEM episódio com identidade provada | onde: app/chamados/services/fio.py:1616

Os vereditos são de leitura da cópia. Execução dos testes e estado de produção além do anexo [nao verificado]. [nao verificado]

### PERGUNTA-DUPLICATA-1110

- A D8 pede que, provado o mesmo fato pelo juiz de batida, dia e motivo, a COM episódio prevaleça e a SEM saia com trilha. Sem prova, ambas ficam. O eleitor atual prioriza resposta e depois menor PK. O plano preserva a SEM por uma guarda geral, inclusive quando a COM é canônica e o fecho tem um único episódio. O teste exige essa preservação. `app/docs/BACKLOG.md:2673`, `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1616`, `app/chamados/tests/test_e1_v15c.py:70`, `app/chamados/tests/test_e1_v15c.py:84`.
- A porta existente carimba `duplicata`, registra a canônica na trilha e mantém a linha. Há teste de trilha e idempotência, de retratação quando ambas têm o mesmo episódio e de preservação quando a ponte une episódios distintos. `app/chamados/services/fio.py:1842`, `app/chamados/services/fio.py:1861`, `app/chamados/tests/test_porta_reapontamento_pergunta.py:396`, `app/chamados/tests/test_e1_v5_chave_familia.py:174`, `app/chamados/tests/test_e1_v10.py:159`.
- O anexo informa 0 grupos e 2 índices. O índice de BATIDA exige origem preenchida, e há teste em que a simulação dá zero apesar de haver linhas no grupo. Idade dos 486 grupos históricos e efeito dos 848 excedentes nos contadores [nao verificado]. `app/docs/BACKLOG.md:2673`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:65`, `app/chamados/tests/test_e1_v10.py:189`.

**RESTO** — Falta aplicar e testar a preferência pela COM e a saída com trilha da SEM quando o juiz comprovar o mesmo fato. `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1616`.

### RC1-3-FRACAO-14

- O corte libera o texto dizendo que, entre até três frações, ao menos uma tem 14 dias ou mais. O template usa essa regra. Os testes conferem o texto carregado, aceitam 20+10 na regra e na validação da tela, e rejeitam tanto a falta de uma fração de 14 quanto uma quarta fração. `app/docs/BACKLOG.md:769`, `app/templates/ferias/agendar.html:10`, `app/ferias/test_frac5_texto_agendar.py:24`, `app/ferias/test_frac5_texto_agendar.py:35`, `app/ferias/test_aus_f2_fracionamento_na_porta.py:28`.
- O mínimo de cinco dias nas demais fica para FRAC5. Hoje a regra aceita 14+2, e o teste exige que o texto acompanhe o que o juiz cobra nesse caso. `app/docs/BACKLOG.md:769`, `app/ferias/models.py:264`, `app/ferias/test_frac5_texto_agendar.py:49`.

**BAIXA** — O texto autorizado e a regra que ele descreve têm cobertura. `app/ferias/test_frac5_texto_agendar.py:35`.

### LANCAR-AUSENCIA-AFASTA-DESLIGADO

- A lista de ativos e afastados alimenta o dropdown e a busca do PK no POST. Um PK já desligado é recusado antes da criação da ausência. Para INSS, o fluxo também relê a situação sob trava antes de criar a ausência e gravar o afastamento. `app/docs/BACKLOG.md:809`, `app/ponto/views.py:2564`, `app/ponto/views.py:2598`, `app/ponto/views.py:2622`, `app/templates/ponto/lancar_ausencia.html:17`.
- Os testes cobrem dois POSTs pelo PK desligado, zero ausências, situação preservada, desligamento entre leitura e gravação e o caminho em que um ativo vira afastado. Censo do brief e ordem histórica em relação ao ESPELHO-VERDADE [nao verificado]. `app/colaboradores/tests/test_lote3_desligado_sem_porta.py:192`, `app/colaboradores/tests/test_lote3_desligado_sem_porta.py:207`, `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:80`, `app/docs/BACKLOG.md:809`.

**BAIXA** — A recusa pedida está coberta no POST e na corrida do INSS. `app/colaboradores/tests/test_lote3_desligado_sem_porta.py:192`, `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:80`.

### TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA

- A edição carrega `horarios_por_dia` do tipo salvo. A grade inclui 6x1 e preenche entrada e saída de domingo pela chave `"6"`. O teste estático confere a presença do ciclo, o teste de persistência usa sábado e o smoke de edição usa 5x2. Teste que confira as duas horas gravadas de domingo no DOM da edição 6x1 [nao verificado]. `app/docs/BACKLOG.md:825`, `app/escala/views_wizard.py:65`, `app/escala/views_wizard.py:88`, `app/templates/escala/wizard_tipo_escala.html:228`, `app/templates/escala/wizard_tipo_escala.html:263`, `app/templates/escala/wizard_tipo_escala.html:305`, `app/escala/tests/test_w6x1_wizard_front.py:33`, `app/escala/tests/test_w6x1_horario_por_dia.py:100`, `app/escala/tests/test_smoke_clique_wizard_preview.py:175`.
- Há uma perda concreta no caminho **Duplicar → editar**. A cópia omite `horarios_por_dia` e a rota abre a edição da cópia. Se foi o caminho de col89 [nao verificado]. `app/escala/services/cadastro_tipo.py:391`, `app/escala/views.py:144`.

**NAO SEI** — Medir o PK e a rota abertos para col89 e comparar o domingo no cadastro, no JSON do GET e nos dois campos da grade. `app/escala/views_wizard.py:88`, `app/templates/escala/wizard_tipo_escala.html:305`.

### O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL

- O predicado por pergunta exige carimbo de materialização e usa `VL_SIM` quando há veredito lavrado. Sem veredito, consulta a materialização de fato. O fio usa o predicado em `tem_pergunta_viva`. Os testes distinguem materialização com lastro, carimbo sem lastro e ausência de carimbo, inclusive com `VL_SIM` ainda gravado. `app/chamados/services/raiox.py:177`, `app/chamados/services/raiox.py:199`, `app/chamados/services/fio.py:535`, `app/chamados/tests/test_clique_morto.py:64`, `app/chamados/tests/test_clique_morto.py:94`, `app/chamados/tests/test_porta_veredito_pergunta.py:428`.
- A porta do dia segue com sua própria pergunta. Ela usa o verbo da partição do painel, que lê `creditos_perguntas`. O crédito filtra carimbo mais `VL_SIM` em SQL. O teste da porta confere paridade com os verbos do painel e o registro de C17. A autoridade do clique morto segue sem entrada própria no registro. `app/docs/BACKLOG.md:1032`, `app/chamados/juizes.py:1831`, `app/chamados/juizes.py:1931`, `app/chamados/services/verbos.py:30`, `app/chamados/services/raiox.py:150`, `app/chamados/tests/test_o261e_f5b_juiz_porta.py:158`, `app/chamados/tests/test_o261e_f5b_juiz_porta.py:354`, `app/core/juizes.py:294-319`.

**RESTO** — Falta o registro próprio do juiz do clique morto, com o corte nominal exigido pela trava. `app/core/juizes.py:294`, `bin/tests/test_juiz_novo_tem_corte.sh:37`.

### DASHBOARD-V2-ROTULO-A-MAO

- A V2 usa `projecao_do_app` para cor, contagem e rótulo. A projeção prioriza **Responder DP**, oferece **Chamados** em vermelho quando só há não lidos e devolve vazio quando ambos zeram. Nesse último caso, o template renderiza o título fixo **Chamados** sem badge. `app/docs/BACKLOG.md:1304`, `app/core/views.py:248`, `app/chamados/services/pergunta_no_app.py:133`, `app/templates/core/dashboard_colaborador_v2.html:79`.
- Os testes conferem o estado vazio, a paridade dos dois badges com os dois `/me/` e o painel, e a renderização de um rótulo, número e cor arbitrários vindos da projeção. `app/core/tests/test_dashboard_badge.py:74`, `app/core/tests/test_dashboard_badge.py:79`, `app/core/tests/test_dashboard_badge.py:116`.

**BAIXA** — O cartão lê os três valores da fonte comum, inclusive no ramo vermelho. `app/core/tests/test_dashboard_badge.py:89`, `app/core/tests/test_dashboard_badge.py:116`.

### O142

- O pareamento usa o histórico de batidas e só recorta o resultado ao fim. O dono de cada dia vem de `vinculo_do_dia`. Segmentos de dias consecutivos do mesmo dono substituem o corte pelo vínculo vizinho e o ramo `len <= 1`. O fallback exige vínculo vigente, ativo ou com fim declarado. Há testes para vínculo curto, encerrado, ausência de vínculo e linha desativada sem fim. `app/docs/BACKLOG.md:1586`, `app/ponto/turnos.py:1914`, `app/ponto/turnos.py:1930`, `app/ponto/turnos.py:3165`, `app/ponto/turnos.py:3223`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:277`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:193`, `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:112`.
- A fixture análoga a col736 compara dia, competência e mês civil, com pausa sem volta e entradas após meia-noite. A comparação fotografa data e horários de entrada e saída. Cobertura direta do intermitente posicional entre janelas e da cópia que isola `_intra_dur` [nao verificado]. O resultado em sombra para o par real 11:12→19:57 e os 33 dias-colaborador também está [nao verificado]. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:136`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:155`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:182`, `app/ponto/turnos.py:1952`, `app/docs/BACKLOG.md:1586`.

**NAO SEI** — Comparar em sombra a saída de `turnos_do_colab` para col736 em 01/09 nas janelas de um dia, 21/08–20/09 e 01/09–30/09, e repetir para os 33 casos e as fontes de invariância do aval. `app/ponto/turnos.py:3223`, `app/ponto/turno_leitura.py:89`, `app/docs/BACKLOG.md:1586`.

### O169

- A opção **(b)** foi registrada. A janela limita a abertura. Para fechar um chamado vivo, o serviço consulta a célula do dia do fato, inclusive fora da janela. Assinatura presente ou dado insuficiente conserva o chamado. Ausência de assinatura em dia medido permite o fecho, disparado pelo cartório. `app/docs/PROMPTS.md:1875`, `app/ponto/services/cluster_espurio.py:15`, `app/ponto/services/cluster_espurio.py:55`, `app/ponto/services/cluster_espurio.py:167`, `app/ponto/services/cartorio.py:1155`.
- Os testes cobrem 15 dias com e sem assinatura, célula ausente, ata sem insumos e chamado de 20 dias passando pelo cron. A reconciliação atua sobre chamados vivos. O tratamento de encerrados antigos tem porta própria e teste de reabertura com trilha. Aplicação dessa porta aos casos históricos do anexo [nao verificado]. `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:86`, `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:180`, `app/ponto/services/cluster_espurio.py:229`, `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:100`.

**BAIXA** — A regra escolhida fecha por perda de lastro medida, inclusive fora da janela, com testes dos dois resultados. `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74`.

| Linha | Veredito | Texto de estado proposto |
|---|---|---|
| PERGUNTA-DUPLICATA-1110 | RESTO | Porta e trilha existem. Falta D8 para o par COM/SEM de identidade provada. Idade e impacto nos contadores [nao verificado]. `app/chamados/services/fio.py:1616` |
| RC1-3-FRACAO-14 | BAIXA | Texto e teste confirmam ao menos uma fração ≥14 dias. O piso de 5 nas demais segue em FRAC5. `app/templates/ferias/agendar.html:10` `app/docs/BACKLOG.md:769` |
| LANCAR-AUSENCIA-AFASTA-DESLIGADO | BAIXA | POST recusa PK desligado antes de gravar ausência. Teste cobre também a corrida do INSS. `app/ponto/views.py:2598` `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:80` |
| TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA | NAO SEI | A edição direta lê domingo. Falta confirmar o PK, a rota e as horas renderizadas no caso col89. `app/escala/views_wizard.py:88` `app/templates/escala/wizard_tipo_escala.html:305` |
| O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL | RESTO | Predicado e leitores existem. Falta registrar o juiz próprio do clique morto com o corte nominal. `app/core/juizes.py:294` `bin/tests/test_juiz_novo_tem_corte.sh:37` |
| DASHBOARD-V2-ROTULO-A-MAO | BAIXA | V2 consome rótulo, cor e contagem da projeção comum. Teste cobre vermelho, laranja e paridade. `app/core/views.py:248` `app/core/tests/test_dashboard_badge.py:79` |
| O142 | NAO SEI | Pareamento antes do recorte, com contrato em três janelas. Prova em sombra para col736 e os 33 casos [nao verificado]. `app/ponto/turnos.py:3223` `app/ponto/tests/test_o142_turno_invariante_na_janela.py:182` |
| O169 | BAIXA | A idade recorta a abertura. O fecho exige perda de lastro medida no dia do fato. Testes cobrem 15 dias com e sem assinatura. `app/ponto/services/cluster_espurio.py:55` `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74` |

## 12/12 21:30 · sessao d73e1edcf6cc · - · - · origem=Ronald (tmux)

- **PERGUNTA-DUPLICATA-1110.** O fecho admite a linha com episódio e a linha de acervo sem episódio no mesmo universo, consultando o juiz do dia da batida. A eleição ainda prioriza resposta e menor PK. O plano veta a retratação se qualquer lado for BATIDA sem episódio. Os testes demonstram o par no fecho, a SEM intocada, a migração recusada e a contagem seca em zero apesar do par. [fio.py](/home/ronald/codex_ws/4aeabbf5dfd642ec037c24c7265d81af8682225f/app/chamados/services/fio.py:1553), [fio.py](/home/ronald/codex_ws/4aeabbf5dfd642ec037c24c7265d81af8682225f/app/chamados/services/fio.py:1616), [fio.py](/home/ronald/codex_ws/4aeabbf5dfd642ec037c24c7265d81af8682225f/app/chamados/services/fio.py:1989), `app/chamados/tests/test_e1_v15c.py:70-88`, `app/chamados/tests/test_e1_v10.py:102-115,189-199`.
  - A porta comum carimba `VIA_DUPLICATA`, preserva a linha e referencia a canônica. O backfill grava evento por retratação. Os testes protegem o carimbo e a trilha, preservam episódios distintos e checam os dois índices parciais. O índice BATIDA só cobre origem preenchida. `app/chamados/services/fio.py:1842-1865`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:363-377`, `app/chamados/tests/test_porta_reapontamento_pergunta.py:396-424`, `app/chamados/tests/test_e1_v5_chave_familia.py:75-85,119-136`, `app/chamados/tests/test_e1_v5_indice.py:62-102`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:55-66`.
  - Idade e efeito dos pares mistos nos contadores em produção [nao verificado]. A idade da disputa está no relatório de abertas. Os leitores de perguntas vivas e de validação servem à comparação. `app/chamados/relatorios_disputa.py:47-59`, `app/chamados/juizes.py:1719-1722,1988-1993`.
  - Falta aplicar e testar em `app/chamados/services/fio.py:1553-1564,1616-1629` a precedência da COM e a saída da SEM com trilha quando houver identidade provada. **RESTO**

- **RC1-3-FRACAO-14.** A tela diz até três frações e ao menos uma de 14 dias. O juiz aplica máximo de três e exige que a maior alcance 14, e a porta de agendamento chama esse juiz. Os testes leem o template efetivo, verificam a frase e os limites, e confirmam 20+10 no modelo e na porta. `app/templates/ferias/agendar.html:10`, `app/ferias/models.py:251-273,357-386`, `app/ferias/views.py:255-260`, `app/ferias/services.py:321-334`, `app/ferias/test_frac5_texto_agendar.py:24-47`, `app/ferias/test_aus_f2_fracionamento_na_porta.py:28-36`.
  - `[14,2]` passa pelo juiz atual. O selo exige que a tela acompanhe esse comportamento. O aval pede conferir e relatar a regra vigente e guarda a cura de cinco dias em `FRAC5-MINIMO-5`. O relato registra a conferência. `app/ferias/models.py:264-273`, `app/ferias/test_frac5_texto_agendar.py:49-54`, `app/docs/CORTES.md:528,536`, `app/docs/BACKLOG.md:797`, `app/docs/RELATO-ARQUIVO.md:46079`. **BAIXA**

## 12/12 21:30 · sessao a5f2a75d211f · - · - · origem=Ronald (tmux)

**O142 — NAO SEI.** `turnos_do_colab` julga o histórico e recorta os turnos depois. O mesmo pareador recebe segmentos definidos por `vinculo_do_dia`, o que elimina o corte pelo vínculo vizinho e a bifurcação pelo número de escalas. O fallback exige vigência e rejeita vínculo inativo sem fim. [app/ponto/turnos.py:1864] [app/ponto/turnos.py:1930] [app/ponto/turnos.py:1965] [app/ponto/turnos.py:3194] [app/ponto/turnos.py:3233] [app/escala/alimentacao.py:197] [app/escala/alimentacao.py:281]

O teste compara entrada e saída em `[d,d]`, competência e mês civil, cobre vínculo curto, encerrado e dia sem vínculo. O RED da vigência cobre o inativo sem fim e preserva o encerrado com fim. A fixture do col736 recria a mecânica com datas válidas porque o banco impede criar o invertido legado. [app/ponto/tests/test_o142_turno_invariante_na_janela.py:91] [app/ponto/tests/test_o142_turno_invariante_na_janela.py:155] [app/ponto/tests/test_o142_turno_invariante_na_janela.py:182] [app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:112] [nao verificado]

A pausa sem volta usa a última batida do histórico, e o teste das três janelas inclui pausa com batida em d+2 e duas entradas após meia-noite. O intermitente posicional tem teste no motor e a ata posicional tem teste numa janela fixa. A produção copia batidas por segmento para isolar `_intra_dur`. O selo que compara o pareamento posicional em três janelas e o selo que detecta remoção da cópia ficaram [nao verificado]. [app/ponto/turnos.py:1141] [app/ponto/turnos.py:1952] [app/ponto/tests/test_o142_turno_invariante_na_janela.py:136] [app/ponto/tests/test_premarcacao_sem_marcos.py:414] [app/ponto/tests/test_premarcacao_sem_marcos.py:504] [nao verificado]

Falta comprovar em sombra as fontes extras e o par `11:12→19:57` em 01/09 para col736 nas duas janelas do anexo, além do conjunto dos 33 dia-colab. O leitor existente compara a janela larga ao dia isolado. [app/ponto/turno_leitura.py:89] [nao verificado]

**O169 — BAIXA.** O código executa a opção (b). A abertura usa uma janela. O fecho consulta a célula do próprio dia de cada chamado vivo, de qualquer idade. Premissa cai com perda medida da assinatura ou dia sem trabalho. Ata sem insumos, célula ausente ou chamado sem dia forte são conservados. [app/ponto/services/cluster_espurio.py:15] [app/ponto/services/cluster_espurio.py:42] [app/ponto/services/cluster_espurio.py:55] [app/chamados/catalogo/premissa.py:127]

O evento do cartório chama a reconciliação quando lavra uma célula. A reconciliação alcança os chamados vivos de colaborador ativo com escala ativa sem fim, e o cron `--alarme` apenas vigia. Testes cobrem 15 dias com e sem assinatura, ausência de medida, perda medida dentro da janela, dia sem trabalho e o chamado de 20 dias no comando. [app/ponto/services/cartorio.py:1155] [app/ponto/services/cluster_espurio.py:178] [app/config/crons.py:648] [app/ponto/management/commands/detectar_cluster_espurio.py:65] [app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74] [app/ponto/tests/test_o169_legado_encerrado_por_idade.py:180] [nao verificado]

A reconciliação de vivos deixa os encerrados históricos fora do seu universo. O tratamento de legado é um comando separado e condicionado. O resultado atual em produção e qualquer saneamento dos casos do anexo permanecem [nao verificado]. [app/ponto/services/cluster_espurio.py:68] [app/ponto/management/commands/detectar_cluster_espurio.py:46]

## 12/12 21:30 · sessao 727f5bfd9753 · - · - · origem=Ronald (tmux)

**LANCAR-AUSENCIA-AFASTA-DESLIGADO.** O POST busca o PK no mesmo conjunto de colaboradores ativos e afastados usado pelo dropdown. Quem já está desligado recebe recusa antes da criação da ausência. Para INSS, uma segunda guarda consulta a situação gravada sob trava antes de criar a ausência. A escrita de afastado para ativo elegível continua na mesma transação. O teste HTTP posta duas vezes para desligado e exige zero ausências, situação intacta e zero novas efetivações. Outro teste força o desligamento entre seleção e escrita e exige recusa sem ausência. O censo do brief e a sequência administrativa seguem [nao verificado]. `app/docs/BACKLOG.md:809`, `app/ponto/views.py:2564–2566,2598–2604,2622–2648,2690–2693`, `app/templates/ponto/lancar_ausencia.html:17–21`, `app/colaboradores/services/colaborador.py:55–69,84–102`, `app/colaboradores/tests/test_lote3_desligado_sem_porta.py:174–177,192–212`, `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:80–88`. **BAIXA**

**TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA.** Raiz editável e variante abrem o mesmo wizard. O GET lê o JSON do tipo aberto. O JS inclui `6x1`, enumera Dom e preenche a linha pelos valores da chave `"6"`. Folgas ficam em controles próprios e a pintura da grade de horários independe delas. O selo do front procura trechos de texto. Os demais testes guardam a persistência de sábado e a abertura do lápis, com smoke de edição numa variante 5x2. O horário de domingo visível no DOM do 6x1 e a causa do caso col89 seguem [nao verificado]. `app/docs/BACKLOG.md:825`, `app/templates/escala/tipos_lista.html:58,85`, `app/escala/views_wizard.py:65–80,88–92`, `app/templates/escala/wizard_tipo_escala.html:228–234,263–279,305–325,349–366`, `app/escala/tests/test_w6x1_wizard_front.py:28–43`, `app/escala/tests/test_w6x1_horario_por_dia.py:100–110`, `app/escala/tests/test_smoke_clique_wizard_preview.py:119–126,175–183`. Medir o PK vinculado e o aberto, a rota, a chave/valor de domingo no cadastro e no JSON do GET, e os dois campos de horário no DOM da etapa Horários. A edição de uma cópia é uma hipótese concreta, pois a cópia omite `horarios_por_dia`. O chooser do vínculo também omite o detalhe de domingo, pois usa horário padrão e rótulo canônico do tipo. O trajeto do caso segue [nao verificado]. `app/colaboradores/views.py:269–279`, `app/escala/services/cadastro_tipo.py:391–412`, `app/templates/colaboradores/partials/painel_vinculo.html:136–155`, `app/escala/models.py:479–486,520–536`. **NAO SEI**

## 12/12 21:29 · sessao dc9aebf38f12 · AUSENCIA-EFEITO-POS-SALVAR-FILA · construtor · origem=Code

Adicionei os casos HTTP 422 e HTTP 200 com `tipo: erro` ao smoke. Ambos verificam o aviso no formulário, o painel aberto e a ausência de recarga. O caso 200 também verifica a marcação do campo `data`. [Teste](</home/ronald/wt-codex-ausencia-efeito-pos-salvar-fila-212500/app/core/tests/test_smoke_clique_ausencia_efeito.py:210>) [nao verificado]

- O mutante que remove `!r.ok` deixou vazio o aviso do 422 na simulação JavaScript. A asserção exige `Nao salvou (erro 422). Nada foi alterado.`. [Patch](</home/ronald/wt-codex-ausencia-efeito-pos-salvar-fila-212500/app/mutantes_c1/sem-status-http.patch:8>)
- O mutante que remove `t.tipo === 'erro'` deixou vazio o aviso do 200 na simulação. A asserção exige `Data fora do recorte.`. [Patch](</home/ronald/wt-codex-ausencia-efeito-pos-salvar-fila-212500/app/mutantes_c1/sem-tipo-erro.patch:8>)

**Bloqueia 1.** A execução no Chromium, incluindo a regressão do 204 e os dois REDs, fica para o Code. [nao verificado] O relato inclui a mensagem de commit. [r.md](</home/ronald/wt-codex-ausencia-efeito-pos-salvar-fila-212500/app/r.md:1>) [nao verificado]

## 12/12 21:26 · sessao 749b4b280066 · HJ-091-FILA-2 · leitura · origem=Code

RESUMO: achado | proximo: fechar sem obra | onde: app/docs/BACKLOG.md:756

**As quatro ocorrências repetem os valores, mas nenhuma faz a pergunta de `STATUS_QUE_ESPELHAM`.** O espelho, o contador e a checagem por marca do backfill já leem a mesma definição em `app/ferias/services.py:132`. A checagem por janela das rejeitadas segue as datas e exclui `cancelado`. `app/ponto/services/ausencia.py:1359`, `app/ferias/services.py:150`, `app/ferias/services.py:158`, `app/ponto/services/ausencia.py:1523`, `app/ponto/services/ausencia.py:1582`

| Sítio | Pergunta | Se passasse a ler a constante do espelho |
|---|---|---|
| `app/ferias/situacao.py:119` | Quais frações já registradas entram no **aviso** do período? `app/ferias/situacao.py:220` | Ganhar `cancelado` contaria fração desfeita. Perder `concluido` omitiria gozo consumado. Ambos podem mudar o aviso de máximo de três frações ou de mínimo de 14 dias em uma delas. `app/ferias/models.py:264` |
| `app/ferias/models.py:364` | Quais **outras** frações do período entram na **validação**, junto com o intervalo proposto? `app/ferias/models.py:357` | Ganhar `cancelado` poderia barrar uma proposta pela contagem ou satisfazer indevidamente o mínimo de 14 dias. Perder `concluido` poderia liberar uma quarta fração ou barrar uma proposta que dependia dos dias já gozados. `app/ferias/models.py:364`, `app/ferias/models.py:374` |
| `app/ferias/services.py:872` | Há agendamento que **protege o período contra exclusão**, sob trava? `app/ferias/services.py:864` | Ganhar `cancelado` bloquearia a limpeza de um período só com cancelados. Perder `concluido` permitiria apagar um período só com concluídos, seus agendamentos e as respectivas ausências espelhadas. `app/ferias/services.py:870`, `app/ferias/models.py:451` |
| `app/ferias/management/commands/sincronizar_status_ferias.py:34` | Quais agendamentos o cron deve **rejulgar pelas datas**? `app/ferias/management/commands/sincronizar_status_ferias.py:30` | Ganhar `cancelado` incluiria a linha na varredura e no relato, com recusa pelo escritor no `--apply`. Perder `concluido` deixaria sem correção um concluído com datas vigentes ou futuras. `app/ferias/management/commands/sincronizar_status_ferias.py:38`, `app/ferias/management/commands/sincronizar_status_ferias.py:48`, `app/ferias/services.py:953` |

**As quatro ficam independentes do espelho.** Alterar só `STATUS_QUE_ESPELHAM` muda a elegibilidade para materializar ou apagar ausências, o universo do contador e a checagem por marca. Os quatro filtros da tabela continuariam com seus próprios valores. `app/ponto/services/ausencia.py:1360`, `app/ponto/services/ausencia.py:1369`, `app/ferias/services.py:150`, `app/ferias/services.py:158`, `app/ponto/services/ausencia.py:1582`, `app/docs/BACKLOG.md:756`

**Outras ocorrências.** A busca textual encontrou cinco literais com o trio em Python, contando a definição e os quatro sítios da tabela. O catálogo e a migração incluem também `cancelado`. A API e os templates usam os valores para exibir rótulos. Há uma segunda formulação da regra de exclusão em `PeriodoAquisitivo.pode_excluir`, usado pelo botão. A propriedade exclui apenas `cancelado`, enquanto a porta enumera os três estados. Elas coincidem para o catálogo atual. `app/ferias/services.py:132`, `app/docs/BACKLOG.md:756`, `app/ferias/models.py:296`, `app/ferias/migrations/0001_initial.py:68`, `app/api/views.py:2195`, `app/templates/ferias/_tabela_ferias.html:42`, `app/templates/ferias/_secao_colab.html:100`, `app/templates/ferias/_secao_colab.html:120`, `app/templates/ferias/saldo.html:63`, `app/ferias/models.py:245`, `app/ferias/services.py:872`  
A busca textual não encontrou cópia em SQL no material disponível. SQL fora desse material e a correspondência do snapshot com o hash informado ficam [nao verificado].

**Equivalência útil.** Aviso e validação selecionam o mesmo universo de frações existentes. Se essa seleção for consolidada numa manutenção futura, a constante própria do fracionamento cabe em `app/ferias/models.py`, junto de `violacoes_de_fracionamento`. `situacao.py` já importa desse módulo. Importar de `services.py` no topo percorreria `services → situacao → models`. O recorte tocaria `app/ferias/models.py`, `app/ferias/situacao.py` e `app/ponto/tests/test_aus_espelho_1.py`. O RED proposto estenderia o teste existente para exigir que os dois filtros leiam a mesma definição de elegibilidade. Falharia por inspeção nos dois literais atuais. Execução do RED [nao verificado]. `app/ferias/models.py:264`, `app/ferias/models.py:364`, `app/ferias/situacao.py:57`, `app/ferias/situacao.py:119`, `app/ferias/services.py:43`, `app/ponto/tests/test_aus_espelho_1.py:37`

**ENTRADA-DE-OBRA** `CLAUDE.md:225`

1. **Já faz?** Sim. O espelho já tem fonte única para sua pergunta. Aviso e validação também já compartilham o cálculo do fracionamento, com duplicação apenas na seleção das frações. `app/ferias/services.py:132`, `app/ponto/services/ausencia.py:1359`, `app/ponto/services/ausencia.py:1549`, `app/ferias/situacao.py:227`, `app/ferias/models.py:366`
2. **Quanto afeta?** Unificar só a seleção das frações, preservando os valores e a exclusão do próprio registro na validação, dá **zero diferença por construção**. Colaboradores, dias e dinheiro exportado em produção [nao verificado]. `app/ferias/situacao.py:115`, `app/ferias/models.py:362`
3. **Cabe na origem?** Sim, no modelo que já tem a regra do fracionamento. **Não vale abrir a HJ-091-FILA-2 como obra.** A fonte única do espelho já existe, e a consolidação possível no fracionamento preserva o resultado atual. `app/ferias/models.py:264`, `app/ferias/services.py:132`, `CLAUDE.md:225`

## 12/12 21:25 · sessao ba3b33e784bc · RC1-2-VENCENDO-EXCLUI-VENCIDO · sonda · origem=Code

RESUMO: achado | proximo: manter na fila e especificar o RED de paridade | onde: app/ferias/services.py:256

### 1. Medida de 12/12/2026, janela de 60 dias

| Empresa | Colaboradores com período vencido na lista | Períodos vencidos na lista | Períodos retornados | Fonte |
|---|---:|---:|---:|---|
| 2 | 0 | 0 | 19 | `DADO RASPADO:4–6` |
| 3 | 0 | 0 | 7 | `DADO RASPADO:7–8` |
| 4 | 0 | 0 | 2 | `DADO RASPADO:9` |
| Total | **0** | **0** | **28** | `DADO RASPADO:4–10` |

As linhas do anexo são contadas a partir de `sonda_leitura`. Os 28 períodos retornados foram julgados `adquirido` e tinham limite futuro. O total de vencidos fora dessa lista e o impacto em outras datas ficam [nao verificado]. `DADO RASPADO:3–10`

### 2. Quem lê e o que aparece a mais

- **Copiloto do admin, no agregado de férias.** A API soma cada vencido indevido ao contador `periodos_vencendo_em_ate_60_dias`. Como a consulta ordena pelo limite, um vencido pode ocupar uma das oito posições da amostra `quais_vencem`, onde aparece com `JA VENCIDO` e `ja_vencido=true`. O copiloto recebe o contador e a amostra. [app/ferias/services.py:270] [app/api/views_mensageria.py:908] [app/api/views_mensageria.py:914] [app/api/views_mensageria.py:952] [mensageria/nucleo/ferramentas.py:1108]
- **API individual `/api/mensageria/pessoa/`.** O JSON soma o vencido ao contador da pessoa e inclui prazo, saldo e `JA VENCIDO` em `quais_vencem`. A ferramenta de pendências do copiloto omite o bloco `ferias` ao montar seu contexto. O que apareceu em conversas reais fica [nao verificado]. [app/api/urls.py:26] [app/api/views_mensageria.py:1053] [app/api/views_mensageria.py:1055] [app/api/views_mensageria.py:1103] [mensageria/nucleo/ferramentas.py:698]

### 3. ENTRADA-DE-OBRA

- **Já faz? Em parte.** `status_de_periodo` já julga pelo saldo e pelas datas. A propriedade `vencendo_em_breve` já usa `vencendo`, que exige `adquirido` pelo juiz. O serviço ainda usa `adquirido` gravado e só impõe o teto da janela, portanto admite um vencido com status desatualizado. [app/ferias/models.py:98] [app/ferias/models.py:228] [app/ferias/models.py:255] [app/ferias/services.py:256]
- **Quanto afeta?** Zero colaboradores e zero períodos nesse dia observado, abaixo do limiar de dez colaboradores. Dias afetados em outras datas e dinheiro errado já exportado ficam [nao verificado]. A medida sustenta manter o item registrado na fila. `DADO RASPADO:3–10` [CLAUDE.md:225] [app/docs/BACKLOG.md:768]
- **Cabe na origem? Sim.** A seleção incorreta nasce em `periodos_vencendo`. O serviço já é compartilhado pelos dois leitores e o predicado correto existe no modelo. [app/ferias/services.py:256] [app/ferias/models.py:255] [app/api/views_mensageria.py:908] [app/api/views_mensageria.py:1053]

### 4. Menor cura e teste de paridade [nao verificado]

Em `periodos_vencendo`, usar `vencendo(p, dias, hoje)` para selecionar os períodos, preservando o `QuerySet`, os filtros por empresa e pessoa e a ordem por limite. Nos dois retornos existentes, apresentar em contador e lista próprios os períodos que `status_de_periodo(p, hoje)` julgar `vencido`, no mesmo recorte, inclusive os já gravados como `vencido`. O serviço e os retornos existentes bastam para cumprir o corte. [app/ferias/services.py:256] [app/ferias/models.py:98] [app/ferias/models.py:255] [app/api/views_mensageria.py:952] [app/api/views_mensageria.py:1103] [app/docs/CORTES.md:527]

O RED deve comparar os **IDs** do serviço com os da propriedade no mesmo dia fixo. O caso decisivo é um período com saldo, limite ontem e status gravado `adquirido`: deve sair de `vencendo` e aparecer na classe `vencido`. Cobrir também período elegível com status gravado divergente, limite hoje, `+60` e `+61`, saldo zerado, ciclo em curso e recortes por empresa e pessoa. Nos dois retornos, conferir que contadores e listas refletem as classes sem sobreposição, com o teto de oito na amostra agregada. O teste atual já compara IDs, mas seus limites são `+30` e `+180`. [app/ferias/test_services_leitura.py:32] [app/ferias/test_services_leitura.py:61] [app/ferias/models.py:98] [app/ferias/models.py:255] [app/ferias/services.py:266] [app/api/views_mensageria.py:872] [app/api/views_mensageria.py:952] [app/api/views_mensageria.py:1103] [nao verificado]

Hash da cópia e execução dos testes [nao verificado]. [nao verificado]

## 12/12 21:20 · sessao 0709af7011ff · CADEIA-DO-CONTRATO-20 · censo · origem=Code

RESUMO: achado | proximo: conferir o aceite da ACORDA-FATIA2-0612 | onde: app/docs/BACKLOG.md:2381

**Cinco candidatas, na ordem.** A primeira vem da ORDEM VIVA. As demais seguem a ordem do bloco OBRAS. A lista usa os cruzamentos de arquivo identificados na cópia e no dado fornecido. O cruzamento integral dos diffs das worktrees fica [nao verificado]. `app/docs/BACKLOG.md:8–9`, `app/docs/BACKLOG.md:2001`, `app/docs/BACKLOG.md:2016`

| Obra | Estado na cópia e o que falta | Arquivos e próximo passo |
|---|---|---|
| **ACORDA-FATIA2-0612** — `app/docs/BACKLOG.md:2381` | A colheita já prepara o `PROXIMO.md` e a marca do `RELATO`, e a ACORDA já consulta o juiz antes de disparar. O pouso está registrado. Falta comprovar o aceite da própria linha. Colabs e dias de folha não se aplicam ao instrumento. `bin/colher_rc.py:86`, `bin/colher_rc.py:137`, `bin/acorda.py:227`, `app/docs/RELATO.md:1155` | **Leitura de aceite**, sem mudança de código. Pergunta exata para os recibos operacionais de 07/12: «Quantos `RC SEM PROXIMA` sobraram fora de lei, `!` e B3, e quantos disparos `LANCADO` vieram de uma colheita que armou o `PROXIMO.md`?» O resultado desse recorte está [nao verificado]. `app/docs/BACKLOG.md:2381`, `bin/rc_sem_colher.py:911` |
| **HJ-091-FILA-2** — `app/docs/BACKLOG.md:756` | A constante existe, mas os quatro leitores da linha ainda repetem os três estados. A origem é a declaração em `ferias/services.py`. São quatro sítios de código. Colabs e dias afetados estão [nao verificado]. `app/ferias/services.py:132`, `app/ferias/services.py:872`, `app/ferias/situacao.py:119`, `app/ferias/models.py:364`, `app/ferias/management/commands/sincronizar_status_ferias.py:34` | **Dossiê curto** nos quatro arquivos citados. Conferir se cada uso responde à mesma pergunta que `STATUS_QUE_ESPELHAM`, especialmente a exclusão de período e a contagem de frações. Fechar o desenho da substituição na origem só para os usos equivalentes. A linha traz aval nominal para esse recorte. `app/docs/BACKLOG.md:756`, `app/ferias/services.py:864`, `app/ferias/situacao.py:115` |
| **JANELA-VIRA-SMOKE**, fatia 2 — `app/docs/BACKLOG.md:766` | A retirada da janela por horário pousou. O deploy atual prova três rotas por GET. Login e batida autenticados ainda são a fatia 2. A unidade de aceite é o deploy com conta de teste. Colabs e dias atingidos por falha estão [nao verificado]. `app/docs/RELATO.md:3246`, `bin/deploy.sh:129`, `bin/deploy.sh:394`, `app/docs/PROMPTS.md:3564` | **Dossiê**, com `bin/deploy.sh` como origem. Mapear onde encaixar o smoke, qual resposta de login e batida prova sucesso e qual caminho de reversão recebe a falha. A linha traz o aval do instrumento. `app/docs/BACKLOG.md:766`, `bin/deploy.sh:386`, `bin/deploy.sh:408` |
| **RC1-2-VENCENDO-EXCLUI-VENCIDO** — `app/docs/BACKLOG.md:768` | O juiz individual já exige `adquirido`. A consulta em lote usa o status gravado e só limita a extremidade superior da janela, então um período vencido com status atrasado ainda pode entrar. A diferença em colabs e dias está [nao verificado]. `app/ferias/models.py:255`, `app/ferias/services.py:256` | **Sonda de prod só leitura**, pelo mesmo dia de referência: «Quantos colaboradores distintos e quantos pares colaborador-dia aparecem em `periodos_vencendo` com `status_de_periodo(..., hoje) == 'vencido'`, por empresa e data-limite?» A correção cabe na consulta de `app/ferias/services.py` e no teste de paridade com o juiz em `app/ferias/test_a3_situacao_de_ferias.py`. `app/ferias/services.py:262`, `app/ferias/test_a3_situacao_de_ferias.py:168`, `app/docs/CORTES.md:527` |
| **AUSENCIA-EFEITO-POS-SALVAR-FILA** — `app/docs/BACKLOG.md:855` | A tela já trata a recusa com `!r.ok` ou `tipo == 'erro'`. O teste da tela é textual, e o teste de navegador usa a resposta 204. Falta provar o comportamento de recusa. Colabs e dias em prod estão [nao verificado]. `app/templates/ponto/ausencias.html:265`, `app/ponto/tests/test_aus_salvar_erro.py:64`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:78` | **Construtor de teste** em `app/core/tests/test_smoke_clique_ausencia_efeito.py`. Exercitar resposta HTTP de erro sem `tipo: erro`, conferir que o aviso aparece e que o drawer segue aberto, e provar que tirar `!r.ok` faz o caso cair. A origem da lacuna é a cobertura do navegador. `app/docs/BACKLOG.md:855`, `app/templates/ponto/ausencias.html:265` |

**Fora da seleção**

- **Já em voo:** PAR, FOLHA, SAÍDA, INTERVALO abaixo do mínimo, DIA, HOOK, EMENDA e EV. **LASTRO** tem dossiê pronto e espera PAR por `cartorio`, `espelho` e `calendario`. **INTERVALO-PRE-ASSINALADO**, **MOTOR-LE-O-TURNO**, **VÃO** e **EC141** seguem a série do comboio ou cruzam o motor. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2243`, `app/docs/BACKLOG.md:2885`, `app/docs/BACKLOG.md:2930`, `app/docs/BACKLOG.md:2939`, `app/docs/RELATO.md:2288`, `app/docs/RELATO.md:3330`, `app/docs/BACKLOG.md:2002`. O diff integral da EMENDA está [nao verificado].
- **CADEIA** aparece na ordem, mas saiu da grade na linha própria. O próximo passo depende de LASTRO e dos pousos de DIA, SAÍDA e comboio no `PROXIMO` fornecido. **COMPETÊNCIA-PAGA**, **PREVISTO-ZERADO**, **BECO fatia 3** e **RETRATO-DOIS-RELÓGIOS** ficam em série com FOLHA. Para o RETRATO, a diferença continua no código: um ramo recebe `hoje` e o outro chama `classificar_export` sem ele, passando por `folha/export.py`, arquivo em voo. `app/docs/BACKLOG.md:2106`, `app/docs/RELATO.md:2436`, `app/docs/RELATO.md:3633`, `app/docs/RELATO.md:3874`, `app/folha/fora_da_folha.py:141`, `app/folha/fora_da_folha.py:305`, `app/folha/export.py:1084`
- **CUSTO-DE-COORDENAÇÃO-TURNOS** segue aberto, com `bin/disjuntor.py` em comum com HOOK. **AVAL-CONFERIDO** pousou e aguarda a primeira negativa real no recorte do aval. **PIRÂMIDE** fechou P0 e espera corte para P1. **ESMERIL-V2** e **O243** estão em PAREI. `app/docs/BACKLOG.md:2935`, `app/docs/RELATO.md:2962`, `app/docs/RELATO.md:1969`, `app/docs/RELATO.md:2261`, `app/docs/RELATO.md:166`, `app/docs/BACKLOG.md:9`
- **HJ-091-REJEITADA-SOBREVIVE-A-JANELA** espera lei. **DESLIGAR-LIQUIDA-TUDO** e **NAO-REABRE** foram absorvidas por **DESLIGADO-PORTA-DO-CHAMADO**, com B3 pendente no RELATO. **PAR-CONFIRMADO** foi substituída pela PAR. **FRAC5-MÍNIMO-5** espera novo corte de pouso. `app/docs/BACKLOG.md:742`, `app/docs/BACKLOG.md:2338`, `app/docs/RELATO.md:5012`, `app/docs/BACKLOG.md:752`, `app/docs/BACKLOG.md:797`
- **RAIOX-DIAS-DERIVA** tem C4 estacionada atrás da OS6 `c1_balde`. O pouso dessa fatia específica está [nao verificado]. **DESLIGADOS-RETIDOS-UNIVERSO** tem candidata aprovada, em série atrás de RAIOX e OS6. Na cópia, o contador ainda parte da lista cujo motivo é `furo_espelho`. `app/docs/PROMPTS.md:3407`, `app/docs/RELATO.md:5630`, `app/docs/RELATO.md:5805`, `app/folha/fora_da_folha.py:160`, `app/folha/fora_da_folha.py:176`
- **ORÁCULO-E6-43**, **ATELA** e **REMEDE-R1-0612** têm baixa ou entrega registrada. **NASCE-EM-ENTREGUE** fechou por impacto: 0 elegíveis em 1.701 chamados da janela. **[nome]-NA-IMPRESSÃO** ficou em lista ao DP: 2 colabs, 2 dias, 0 exportados. `app/docs/BACKLOG.md:2886`, `app/docs/BACKLOG.md:2263`, `app/docs/RELATO.md:821`, `app/docs/RELATO.md:3669`, `app/docs/RELATO.md:3961`
- **RC1-1** cabe em saída simples: a porta já recebe em `aguardando_documento`, e só o texto do campo ainda promete recusa. **API-RETIDOS-RÓTULO** também está marcada como saída simples: a origem do rótulo é a resposta da API, que soma todo `fora`, inclusive rescisão. O número de colabs e dias afetados está [nao verificado]. `app/docs/BACKLOG.md:767`, `app/ponto/services/ausencia.py:942`, `app/ponto/models.py:586`, `app/docs/BACKLOG.md:808`, `app/api/views_mensageria.py:301`, `app/folha/export.py:973`, `CLAUDE.md:225`

**Linhas abertas ou com descrição antiga cuja entrega aparece no código**

| Linha | Prova na cópia |
|---|---|
| **PERGUNTA-DUPLICATA-1110** — `app/docs/BACKLOG.md:2673` | A mesma linha ainda diz `ABERTA` e registra a baixa de 12/12. A cópia tem os dois índices únicos parciais. A sonda encontrou 0 grupos e 0 excedentes no universo medido e contou 637 linhas de batida sem origem fora do índice. `app/chamados/models.py:4261`, `app/chamados/models.py:4267`, `app/docs/RELATO.md:3670` |
| **RC1-3-FRAÇÃO-14** — `app/docs/BACKLOG.md:769` | O texto já diz «ao menos uma com 14 dias ou mais», que é a fatia autorizada. O mínimo das demais frações tem linha própria. `app/templates/ferias/agendar.html:10`, `app/docs/BACKLOG.md:797` |
| **LANÇAR-AUSÊNCIA-AFASTA-DESLIGADO** — `app/docs/BACKLOG.md:809` | O POST busca o ID na própria lista de ativos e afastados e recusa antes do lançamento se o ID estiver fora dela. `app/ponto/views.py:2564`, `app/ponto/views.py:2601` |
| **TELA-6X1-NÃO-MOSTRA-HORÁRIOS-POR-DIA** — `app/docs/BACKLOG.md:825` | O wizard recebe os horários gravados, mostra a grade para 6x1 e preenche o horário de cada dia. O caso nominal de domingo está [nao verificado]. `app/escala/views_wizard.py:80`, `app/templates/escala/wizard_tipo_escala.html:263`, `app/templates/escala/wizard_tipo_escala.html:306` |
| **O261-E-F5C-PERGUNTA-SEM-AÇÃO-POSSÍVEL** — `app/docs/BACKLOG.md:1032` | O predicado por pergunta já consulta o veredito lavrado, com consulta ao juiz quando falta lavra. `app/chamados/services/raiox.py:177`, `app/chamados/services/raiox.py:199`, `app/chamados/services/raiox.py:208` |
| **DASHBOARD-V2-RÓTULO-A-MÃO** — `app/docs/BACKLOG.md:1304` | A view lê `projecao_do_app` e o template mostra o rótulo recebido. O RELATO confirma o pouso e deixa o smoke pendente. `app/core/views.py:248`, `app/templates/core/dashboard_colaborador_v2.html:80`, `app/docs/RELATO.md:4194` |
| **O142** e **O169** — `app/docs/BACKLOG.md:1586`, `app/docs/BACKLOG.md:1612` | A O142 já obtém o vínculo por dia para segmentar o turno. A O169 já consulta o lastro do próprio dia do chamado, independentemente da idade. `app/ponto/turnos.py:1924`, `app/ponto/services/cluster_espurio.py:55`, `app/ponto/services/cluster_espurio.py:75` |

`x_relato_topo.txt` e `x_worktrees.txt` ficaram [nao verificado]. Os passos de sonda são perguntas pendentes. A regra de entrada exige a contagem de colabs e dias antes de promover uma lacuna de produto a obra. `CLAUDE.md:225`

## 12/12 21:20 · sessao cfcc55429f0d · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e Opus verificar | onde: app/ponto/tests/test_par_pelo_turno_he_c10.py:26

A PAR voltou à conta de intervalo da main sobre os pares e o dia julgados. Nas sondas em memória, passaram os 12 testes novos, as nove travas e os casos 7, 10 e 14. As 1.008 comparações avulsas deram os mesmos valores de trabalhado, desconto, indenização, limite e HE nas duas árvores. [app/r.md:81] [nao verificado]

- **Motor.** Voltaram o devido pelo perfil ou pelo maior valor entre cadastro e piso, o déficit acima de 10 e os gatilhos de 360 e 240 minutos. Saíram a leitura financeira da flag, os descontos sintéticos e o agregado do Partido. O Partido apura cada vão elegível e escreve no sucessor. [app/ponto/motor_calculo_v2.py:2117] [app/ponto/motor_calculo_v2.py:3182] [app/ponto/motor_calculo_v2.py:3414] [app/ponto/motor_calculo_v2.py:3660]
- **Leitores.** A indenização publicada alimenta o limite de HE, a releitura e a conferência do export. A dobra desconta o indenizado. A quarta posição de `intra_publicada` leva a indenização dos pares comuns. [app/ponto/motor_calculo_v2.py:2095] [app/ponto/calculador/alimentacao.py:621] [app/ponto/calculador/periodo.py:835] [app/folha/porta_export.py:361] [nao verificado]
- **Diferenças da main.** A PAR mantém o dia e as pontas julgados, o escritor único do C9, o recorte da pausa real, a cauda da L-097 e a HE por jornada do 12×36 a partir da competência 11/2026. Os valores intermediários de intervalo continuam publicados para os leitores. [app/ponto/motor_calculo_v2.py:1644] [app/ponto/motor_calculo_v2.py:2130] [app/ponto/motor_calculo_v2.py:2863] [app/ponto/motor_calculo_v2.py:3292] [app/ponto/services/cartorio.py:165] [nao verificado]

| Destino | Testes | [nao verificado]
|---|---|
| Voltou à main | Duração sem previsão, selo de ausência de leitura da flag, RED7, dobra noturna da fatia 6×1 e gabaritos contínuos de RAMO2-B. [app/r.md:17] |
| Gabarito da tabela | Pausa curta nas duas flags, janela e duração sem batida, `tipo_escala=None`, C9, virada, noturno, dobra e lavras. Os três selos de D9 passaram em memória. [app/r.md:17] [app/r.md:87] |
| Foi para a INTERVALO | Os corpos históricos seguem com arquivo e nome, incluindo falha na releitura da janela, teto com supressão sem indenização e destinatário da L-131. [app/para_a_intervalo.md:1] |

Em `b601dba4`, ficaram vermelhos a pausa curta com flag falsa, o desconto no par curto, a janela e a duração sem pausa fechada, `tipo_escala=None`, o limite com supressão sem indenização, a testemunha de leitura da flag e a prova das duas lavras. [app/r.md:89]

Os dez patches passaram em `git apply --check` e cada teste indicado falhou por asserção na sonda mutada. **Q1** condiciona a pausa batida à flag. **Q2/Q3** fabricam desconto por janela ou duração. **Q4** tira o limiar de 10. **Q5** troca o devido legado pelo cadastro. **Q6** aumenta o limite com supressão sem indenização. **Q7** conta o vão entre turnos como gozo. **Q8** retira a pausa real do recorte C9. **Q9** corta a cauda da L-097. **Q10** aplica v6 à competência 10. [app/r.md:100] [nao verificado]

Django completo, persistência, suíte, bateria L-114, DINHEIRO 1, DIFF de sombra por empresa, impacto em produção e Opus final [nao verificado]. [app/r.md:115] [nao verificado]

```text
PAR restaura a apuração legada de intervalo

Apura o intervalo da main sobre os pares e o dia julgados pela PAR.
Usa a indenização publicada no limite de HE, na releitura e na dobra. [nao verificado]
Preserva o recorte do C9, a cauda da L-097 e a vigência da HE por jornada.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/docs/LEIS.md:79 e app/ponto/motor_calculo_v2.py:2117, testemunha=app/ponto/tests/test_par_pelo_turno_he_c10.py:141, RED=app/r.md:81, quem-mais-le=app/ponto/calculador/alimentacao.py:621 e app/ponto/calculador/periodo.py:835 e app/folha/porta_export.py:361, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 21:10 · sessao 6726cf7ee2d4 · LASTRO-FAIXA-SEM-DEFAULT · leitura · origem=Code

RESUMO: achado 0 | proximo: fechar o RED 5356 e provar a recusa na porta, no dia e no lote | onde: app/docs/BACKLOG.md:2243

## A. Decisão pela lei escrita

A ordem da A2 é `ferias > afastamento > atestado > feriado > folga > trabalho`. Na cópia, os 17 ativos fora do mapa recebem `atestado` pelo default. A tabela soma as incidências da sonda por competência de agosto a dezembro de 2026. A unidade é dia-colab por código, empresa e competência. Um dia pode aparecer em mais de um código. A sonda conta **1.392 incidências**. O número de vencedores alterados exige comparar as duas respostas do juiz no mesmo dia. `app/ponto/precedencia.py:45–79,273–279,379–416` · `x_sonda.txt:3–921`

| Código ativo | Faixa e fundamento | Dias-colab 08/09/10/11/12 = total | Efeito na resposta do dia |
|---|---|---:|---|
| `abon_hr` | `atestado`. A2 nomeia o fato e o corte o liga a `abono`. `app/ponto/precedencia.py:48–51` · `app/docs/TICKETS.md:354` | 1/0/2/0/0 = **3**. `x_sonda.txt:134,186` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `abono` | `atestado`. Fato humano nomeado na A2. `app/ponto/precedencia.py:48–51` | 75/114/35/50/26 = **300**. `x_sonda.txt:135–506` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `atraso` | `atestado`. Fato humano parcial no catálogo. `app/ponto/precedencia.py:48–51` · `app/ponto/catalogo/ausencias.py:86–91` | **0**. `x_sonda.txt:4–920` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `aviso_home_office` | `atestado`. Registro de ausência abonada no catálogo, sob a regra geral A2. `app/ponto/catalogo/ausencias.py:104` · `app/ponto/precedencia.py:48–51` | 43/17/0/13/0 = **73**. `x_sonda.txt:140,166,218,351` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `declaracao` | `atestado`. Comparecimento, com cobertura parcial conforme o lançamento. `app/ponto/catalogo/ausencias.py:96` · `app/ponto/precedencia.py:48–51` · `app/ponto/turnos.py:2682–2699` | 29/40/17/19/4 = **109**. `x_sonda.txt:141–486` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `declaracao_acompanhante_sem_ab` | `atestado`. Declaração de comparecimento na classificação escrita do c3. O efeito `desconta` vem do cadastro da sonda. `app/docs/RELATO-ARQUIVO.md:46702` · `x_sonda.txt:12` | **0**. `x_sonda.txt:4–920` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `declaracao_de_acompanhante` | `atestado`. Comparecimento na classificação c3 e tipo médico no caso O124. `app/docs/RELATO-ARQUIVO.md:46702` · `app/docs/BACKLOG.md:1402` · `app/ponto/migrations/0070_alter_ausencia_tipo.py:1–7` | 0/0/2/0/5 = **7**. `x_sonda.txt:195,247` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `desligamento` | `atestado` para o lançamento em `Ausencia`, pela classificação c3. O estado do vínculo segue a decisão de `esta_desligado`. `app/docs/RELATO-ARQUIVO.md:46702` · `app/docs/CORTES.md:525` | 0/0/0/3/0 = **3**. `x_sonda.txt:222` | Mesma resposta para o lançamento. `app/ponto/precedencia.py:379–408` |
| `falta` | `atestado` em jornada. A2 nomeia o fato e L-089 limita o efeito à jornada prevista. `app/ponto/precedencia.py:48–51,519–543` · `app/docs/LEIS.md:123` | 148/161/125/145/48 = **627**. `x_sonda.txt:67–516` | Declarar a faixa conserva a resposta. Aplicar L-089 no juiz fez `falta/atestado → folga/folga` nos **14 dias** do ensaio anterior com previsão `False`. `app/ponto/precedencia.py:379–408` · `x_decide_b.md:5–14` |
| `folga` | `folga`. A2 define a natureza da folga lançada. Caso 5356. `app/ponto/precedencia.py:60–63` · `app/docs/BACKLOG.md:2104,2243` | 0/3/41/28/7 = **79**. `x_sonda.txt:174,200,226,252,333,359` | No ensaio anterior, **77** respostas mudaram. Em 68, conservou o código e mudou a faixa. Em 5, passou à faixa `folga`, com código final [nao verificado]. Em 3, venceu o feriado efetivo. Em 1, venceu outra ausência em `atestado`. `x_decide_b.md:5–14` |
| `folga_abonada` | `folga`. A2 e c3 identificam a folga lançada. `abona` rege o efeito de folha. `app/ponto/precedencia.py:60–63` · `app/docs/RELATO-ARQUIVO.md:46691,46702` | 0/4/5/3/9 = **21**. `x_sonda.txt:175,201,227,253,386` | Se vencer, passa a `folga` na faixa e no rótulo, conservando seu código. Feriado efetivo ou uma ausência de faixa superior pode passar à frente. Quantos dos 21 mudam [nao verificado]. `app/ponto/precedencia.py:45–46,369–408` |
| `licenca_luto` | `afastamento`, pela classificação escrita e contestável do c3 para essa licença. `app/docs/RELATO-ARQUIVO.md:46702–46703` · `app/ponto/precedencia.py:54–59` | 0/3/0/1/0 = **4**. `x_sonda.txt:177,496` | Ganha prioridade sobre `atestado`. Onde já vencia, muda a faixa e o rótulo. O D4 ao vivo continua na classe `ausencia` se vencer o mesmo código abonado. Quantos dos quatro mudam [nao verificado]. `app/ponto/precedencia.py:45–46,379–408` · `app/ponto/status_dia.py:308–313` |
| `reciclagem` | `atestado` para a ausência abonada que o c3 identificou. `app/docs/RELATO-ARQUIVO.md:46702` | 5/0/0/24/0 = **29**. `x_sonda.txt:287,365` | Mesma resposta para esses registros de ausência. Trabalho efetivamente prestado nos dias da sonda [nao verificado]. `app/ponto/precedencia.py:379–408` · `x_sonda.txt:287,365` |
| `reducao_de_7_dias_do_aviso` | `atestado` para o lançamento de ausência, pela classificação c3. `app/docs/RELATO-ARQUIVO.md:46702` | **0**. `x_sonda.txt:4–920` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `saida_antecipada` | `atestado`. Fato humano parcial no catálogo. `app/ponto/precedencia.py:48–51` · `app/ponto/catalogo/ausencias.py:86–91` | 8/8/2/2/1 = **21**. `x_sonda.txt:156–449` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `treinamento` | `atestado` para a ausência abonada do catálogo. `app/ponto/catalogo/ausencias.py:103` · `app/ponto/precedencia.py:48–51` | 1/37/0/0/0 = **38**. `x_sonda.txt:158,184,317` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `troca_de_plantao` | `folga` para o **cedido confirmado**. O assumido é `trabalho` pelo override. A linha de ausência registra o pedido. `app/docs/TICKETS.md:526` · `app/docs/CORTES.md:338` · `app/docs/BACKLOG.md:1434` | 0/10/20/19/29 = **78**. `x_sonda.txt:185–530` | O pedido sozinho sai da disputa e o juiz devolve o fato efetivo do dia. Com o par confirmado, lê o override de cada lado. Datas, lados, confirmações e total de respostas alteradas [nao verificado]. `app/ponto/portas/celula.py:790–828` · `app/ponto/precedencia.py:347–408` |

**Históricos reconhecidos.** `atestado_medico → atestado` pelo alias do corte, `outros → atestado` pela entrada reconhecida no A0 e pela classificação c3, `obito` bruto `→ atestado` pela A2 que o nomeia. `atestado_acompanhante → atestado` segue a natureza de `declaracao`, que é o destino do alias na API. A API também traduz `obito → licenca_luto` em entrada nova. O c3 documenta quatro linhas brutas de `atestado_medico`, uma de `obito` e uma de `outros`. São linhas históricas. A sonda atual tem zero incidências reportadas desses quatro códigos. Existência de `atestado_acompanhante` bruto [nao verificado]. Explicitar essas faixas conserva a resposta A2 das linhas brutas. `app/docs/TICKETS.md:354,526,630–649` · `app/docs/RELATO-ARQUIVO.md:46702` · `app/api/views.py:1723–1728` · `app/ponto/precedencia.py:48–51,76–79` · `x_sonda.txt:4–920`

**As três perguntas do dossiê.**

1. **Luto e óbito.** A regra geral A2 sustenta `atestado` para `obito` bruto. Para `licenca_luto`, o c3 já escreveu `afastamento`, por analogia às licenças que a A2 distingue. É uma decisão documentada como contestável. O alias da API regula a entrada, o catálogo regula abono e duração, a L-089 regula o alcance em jornada, e a cláusula de auxílio funeral trata do falecimento do empregado. Cada uma responde a outra pergunta. No caso histórico de **31/08**, entre os dois lançamentos documentados, o luto começa antes e vence nas duas hipóteses pela ordenação da A2, com faixa e rótulo diferentes. O teste existente fixa a **cobertura**, em que vence o atestado mais recente. O cruzamento desse caso com os quatro dias da sonda atual [nao verificado]. `app/docs/TICKETS.md:651–660` · `app/ponto/tests/test_selo_b5s_desempate_ausencia.py:53–69` · `app/ponto/precedencia.py:273–279,379–405` · `app/docs/RELATO-ARQUIVO.md:46702` · `app/api/views.py:1723–1728` · `app/ponto/catalogo/ausencias.py:97–99` · `app/docs/LEIS.md:123,464`
2. **Troca.** O corte A0 manda a linha para o caminho de troca de escala. O corte posterior exige confirmação do par. A porta grava duas cartas, os dois papéis e a trilha. A reprovação c3 registra precisamente o erro de dar `folga` incondicional ao código. A disputa atual da A2 admite linhas pendentes e aprovadas. Qual dessas 78 incidências corresponde a um pedido solo, a um cedido ou a um assumido [nao verificado]. `app/docs/TICKETS.md:326,526` · `app/docs/CORTES.md:338` · `app/docs/BACKLOG.md:1434` · `app/ponto/portas/celula.py:790–828` · `app/ponto/precedencia.py:273–279` · `app/docs/RELATO-ARQUIVO.md:46693`
3. **Personalizados.** O c3 classifica os cinco slugs de ausência como `atestado`. As cláusulas de acompanhamento decidem direito, prova e abono. As de reciclagem tratam de curso, jornada e custeio. As de rescisão tratam de verbas e aviso. O corte de desligamento julga o estado do vínculo. Nenhuma dessas fontes atribui outra faixa A2 a esses lançamentos. Nos **39** dias-colab com incidência dos personalizados, a sonda traz código e efeito. Uma resposta diferente para outra faixa, em dia identificado da sonda, está [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46702` · `app/docs/LEIS.md:467,473,514,517,527,572,589` · `app/docs/CORTES.md:525` · `x_sonda.txt:195,222,247,287,365`

## B. Falta lavrada com previsto zero

**Lista ao DP.** A entrada da obra exige dez colaboradores ou evidência de dinheiro errado já exportado para superar esse corte quando a solução simples é conferência ou cadastro. Aqui são **seis dias, quatro colaboradores, 55 h em `DiaPago`**. A L-089 veda o efeito da falta sem jornada. O O198 já barra o novo lançamento com previsão `False`. Para estas linhas, a sonda mostra previsto gravado zero, previsão atual `False` e rateio atual coincidente com o valor lavrado. Jornada atribuível ao ato, lançamentos que compuseram a lavra e desconto efetivo entregue [nao verificado]. O caso de `col474` já tem registro nominal de célula que virou folga depois do lançamento e foi para a lista de cadastro. `CLAUDE.md:225–230` · `app/docs/LEIS.md:123,124` · `app/docs/TICKETS.md:175` · `app/docs/BACKLOG.md:2188` · `app/docs/RELATO.md:7015` · `x_sonda.txt:264–266,398–400`

| Empresa e competência | Dias e falta lavrada | Exportação |
|---|---|---|
| 3 · 09/2026 | `col502` 25/08 **12 h**. `col515` 29/08 e 31/08 **11 h cada**. `x_sonda.txt:398–400` | **Já exportada e guardada** no registro da cópia. Conteúdo vigente e presença desses valores no TXT recebido [nao verificado]. `app/docs/RELATO.md:6058` · `app/ponto/services/fechamento.py:39–53,1866–1878` |
| 2 · 11/2026 | `col474` 01/11 **7 h**. `x_sonda.txt:264` | Aberta na medição registrada. Entrega vigente na foto atual [nao verificado]. `app/docs/RELATO.md:6058` · `app/folha/export.py:661–683` |
| 2 · 12/2026 | `col1052` 07/12 e 11/12 **7 h cada**. `x_sonda.txt:265–266` | Fora da guarda. Entrega vigente na foto atual [nao verificado]. `app/ponto/services/fechamento.py:39–53` · `app/folha/export.py:661–683` |

`col137` em 15/11 é o controle com **720 min previstos**, fora dos seis. Para os três da competência 09, conferir a jornada do ato, o rateio e o TXT anterior. Se houver diferença comprovada, a L-092 manda Pauta DP com os dois números, pago/exportado e devido. A competência guardada só muda por `!` e pela porta `REGEN-EM-EXPORTADA`, com DIFF, trilha, reversão e preservação do TXT anterior. Para eventual entrega em 11 ou 12, vale a L-113 fora da guarda e o corte de folha on-line, com a lista do que mudou entregue ao DP. `x_sonda.txt:397–400` · `app/docs/LEIS.md:127,144,160–161,188` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–43`

## C. Dossiê do construtor

**Já faz.** A2 já arbitra código, faixa, rótulo e suprimidos. O cartório já passa a precedência à porta da célula. O vigia já publica contadores para o DP. Na cópia, o mapa tem nove entradas e o default ainda responde `atestado`. `tipos_ativos_sem_faixa` é entrega da fatia. O relato que o dá por conferido descreve a candidata c11. O verde de chamado já consta na matriz por aval posterior. `app/ponto/precedencia.py:45–79,379–416` · `app/ponto/services/cartorio.py:2372–2394` · `app/ponto/portas/celula.py:1398–1410` · `app/ponto/services/vigia_ausencia.py:142–242` · `app/docs/RELATO-ARQUIVO.md:46643` · `app/core/contratos_estruturais.py:265–275`

**Quanto se usa.** São **17 tipos ativos** fora do mapa e **1.392 incidências** na janela observada. O ensaio anterior encontrou **91 respostas diferentes em 41 colaboradores**, somando **77** da faixa de `folga` e **14** da aplicação de L-089. A sonda anterior encontrou zero candidatos pelo cruzamento da 8792. Valor entregue em folha [nao verificado]. `x_sonda.txt:3–921` · `x_decide_b.md:5–22`

**Contrato de entrada.** Para o contador, a fonte é `TipoAusencia.ativo` no esquema e o mapa explícito da A2. A unidade é **um código ativo distinto fora do mapa**, inclusive com zero lançamentos. O universo é o catálogo ativo do esquema inteiro. Excluem-se inativos, códigos já mapeados, repetições por empresa e contagens de uso. Para o juiz, a fonte é `Ausencia.tipo` salvo, no dia coberto pelo lançamento não rejeitado, com intervalo e tipos em aberto conforme a consulta existente. Inclui legado com código conhecido. Tipo desconhecido recebe `Tipo sem faixa: <codigo>`. A célula ou vínculo fornece a previsão. Feriado só no pagamento fica fora da disputa. A sonda observa as competências 08–12. O vigia lê o cadastro atual sem janela de competência. `app/ponto/models.py:565–617` · `app/ponto/precedencia.py:52–79,242–279,345–408` · `app/ponto/services/vigia_ausencia.py:142–154` · `app/docs/BACKLOG.md:2243` · `x_sonda.txt:3–921`

**Censo da faixa, das bordas de exceção e da publicação.** As indicações de captura e propagação descrevem o caminho que a exceção seguiria se `faixa_de` passasse a levantá-la na cópia. `app/ponto/precedencia.py:76–103,379–381,496–518`

leitores:

- `app/ponto/precedencia.py::faixa_de` — lê o mapa. `app/ponto/precedencia.py:76–79`
- `app/ponto/precedencia.py::_nome_do_tipo` — captura falha do rótulo, a consulta de faixa no último recurso propaga. `app/ponto/precedencia.py:96–103`
- `app/ponto/precedencia.py::fatos_do_periodo` — propaga a partir do candidato. `app/ponto/precedencia.py:379–405`
- `app/ponto/precedencia.py::fatos_do_dia` — propaga da janela unitária. `app/ponto/precedencia.py:242–256`
- `app/ponto/precedencia.py::veto_de_lancamento` — propaga da consulta de faixa. `app/ponto/precedencia.py:496–518`
- `app/ponto/precedencia.py::folga_humana_ou_feriado` — lê a faixa já julgada. `app/ponto/precedencia.py:178–191`
- `app/ponto/precedencia.py::texto_da_supressao` — lê a faixa já julgada. `app/ponto/precedencia.py:419–427`
- `app/ponto/services/ausencia.py::criar_ausencia` — traduz só `VetoDePrecedencia`, no modo `veto`. A checagem de faixa precisa cobrir também os outros modos, como o reenvio da API. `app/ponto/services/ausencia.py:326,521–527,602–610` · `app/api/views.py:1777–1804`
- `app/ponto/services/ausencia.py::editar_ausencia_registro` — hoje valida catálogo e pode gravar um novo tipo. É a outra entrada da mesma checagem. `app/ponto/services/ausencia.py:614–625,646–659`
- `app/ponto/services/declarar_dia.py::_recusa_do_dia` — traduz veto, propaga outra exceção na prévia. `app/ponto/services/declarar_dia.py:98–148`
- `app/escala/folgas.py::lancar_folga` — propaga do veto. `app/escala/folgas.py:318–354`
- `app/escala/folgas.py::_foto_do_dia` — propaga do veto. `app/escala/folgas.py:364–374`
- `app/ferias/views.py::_validar_agendamento` — traduz só veto. `app/ferias/views.py:246,271–276`
- `app/ferias/models.py::AgendamentoFerias.clean` — traduz só veto. `app/ferias/models.py:422–437`
- `app/ferias/situacao.py::_dia_de_descanso` — captura e devolve `False`. `app/ferias/situacao.py:92–99`
- `app/ponto/status_dia.py::fatos_do_status` — propaga no ramo `indefinida`. `app/ponto/status_dia.py:166–181`
- `app/ponto/status_dia.py::status_do_dia_lavrado` — propaga da chamada unitária ao D4. `app/ponto/status_dia.py:201–218`
- `app/ponto/status_dia.py::status_dos_dias_lavrados` — propaga no ramo de natureza ao vivo, inclusive da consulta por janela. `app/ponto/status_dia.py:274–319`
- `app/ponto/services/dia_do_colab.py::dia_do_colab` — propaga à ficha e à API de consulta. `app/ponto/services/dia_do_colab.py:6–17` · `app/colaboradores/services/ficha.py:275–283` · `app/api/views_mensageria.py:1936–1980`
- `app/ponto/services/dia_do_colab.py::_veredito_do_dia` — lê a faixa na explicação. `app/ponto/services/dia_do_colab.py:116–142`
- `app/ponto/services/espelho.py::montar_dias` — captura e registra, deixando a palavra A2 indisponível na janela. `app/ponto/services/espelho.py:644–655,884`
- `app/ponto/services/espelho.py::montar_semanas` — pode propagar novamente pelo D4. `app/ponto/services/espelho.py:157–176`
- `app/relatorios/pdf_espelho.py::_coletar_dados_espelho` — projeta a linha do espelho. `app/relatorios/pdf_espelho.py:174–180,237–257,635`
- `app/colaboradores/services/calendario.py::contexto_calendario` — registra e relança na consulta A2, também consome D4. `app/colaboradores/services/calendario.py:646–666,726–732`
- `app/colaboradores/services/calendario.py::_ofertas_da_competencia_corrente` — propaga de D4. `app/colaboradores/services/calendario.py:185–212`
- `app/api/views.py::api_espelho_v2` — propaga na chamada D4. A serialização dos futuros precisa transportar a recusa do dia. `app/api/views.py:1453–1460,1560–1585` · `app/docs/BACKLOG.md:2814`
- `app/core/services/painel_op.py::_d4_em_lote` — propaga da consulta em lote. `app/core/services/painel_op.py:285–308`
- `app/relatorios/furos.py::dataset_furos` — propaga da consulta em lote. `app/relatorios/furos.py:123–148`
- `app/escala/services/semana_do_posto.py::_fato_do_dia` — captura e devolve `trabalho`. `app/escala/services/semana_do_posto.py:168–179`
- `app/escala/services/semana_do_posto.py::grade_do_posto` — consome o resultado. Trocar apenas `trabalho` pela mensagem faria o buraco aparecer como explicado. `app/escala/services/semana_do_posto.py:141–159` · `app/docs/RELATO-ARQUIVO.md:46642`
- `app/ponto/services/abriu_nao_bateu.py::com_nomes` — lê `trabalho` e propaga no filtro de previsão. `app/ponto/services/abriu_nao_bateu.py:94–123`
- `app/ponto/services/faltas_de_hoje.py::faltas_de_hoje_sem_cobranca` — lê o código e propaga. `app/ponto/services/faltas_de_hoje.py:13–25,61–70`
- `app/ponto/services/deslogados.py::apurar` — lê o código e propaga. `app/ponto/services/deslogados.py:125–138,155–195`
- `app/folha/services/sem_furo.py::dias_com_furo` — lê o código e propaga para a lista. `app/folha/services/sem_furo.py:16–32,50–59`
- `app/ponto/management/commands/detectar_ausencias.py::Command._abrir_chamado` — lê faixa `feriado` e propaga ao comando. `app/ponto/management/commands/detectar_ausencias.py:442,574,616–623`
- `app/chamados/services/feriado_reavaliar.py::espurios` — lê `feriado`/`folga` e propaga. O lote avalia a lista antes dos fechos. `app/chamados/services/feriado_reavaliar.py:24–41,69–90`
- `app/ponto/management/commands/reavaliar_ausencias_feriado.py::Command.handle` — propaga do filtro. `app/ponto/management/commands/reavaliar_ausencias_feriado.py:35–46`
- `app/chamados/signals.py::_feriado_post_save._reavaliar` — captura e registra. `app/chamados/signals.py:343–353`
- `app/ponto/portas/celula.py::_o_chao_do_dia_mudou._reavaliar_o_dia` — captura e registra. `app/ponto/portas/celula.py:597–611`
- `app/ponto/management/commands/reconciliar_grade.py::Command.handle` — captura falha do montador como `GRADE_FAIL` e segue, caminho que a candidata c11 expôs. `app/ponto/management/commands/reconciliar_grad

[truncado em 20000 de 29523 caracteres]

## 12/12 21:09 · sessao 64eaa7a0488d · EV-NA-BRECHA-1611 · leitura · origem=Code

RESUMO: achado 3 | proximo: rodar a sonda e conferir primeiro col922 em 01/11 e 04/11 | onde: app/docs/BACKLOG.md:831

**Envelope.** `bin/sonda_leitura.sh <arquivo.py>` recebe um único arquivo regular do chamador, sem argumentos para o Python. Em produção, abre `saas_hasner` no schema `juliani`, com a role `leitor`. Recusa opção ou argumento extra, arquivo ausente, descritor de outro dono e árvore sem `manage.py`. O padrão é `2g`, quatro CPUs no conjunto `4-7`. A chamada Docker da sonda não declara timeout. O executor atualiza a credencial, os privilégios e a trilha próprios. A restrição de leitura do bloco abaixo vale para o payload e os dados de negócio. `bin/sonda_leitura.sh:38–97,125–193,216–250` · `bin/recursos.sh:39–41,58–82`

- **Soma × desenho.** A unidade é empresa–colab–dia, com contagem adicional de colabs distintos e de minutos líquidos dos pares envolvidos. O universo são os registros de colaboradores das empresas 2, 3 e 4 nas janelas reais das comps. 10 e 11, inclusive colaboradores hoje inativos. O denominador informa quantos colabs e dias foram examinados. A sonda observa a contribuição líquida no ponto em que a função real a soma, inclusive no fecho posicional. Conta cada contribuição uma vez por classe. Pontas sem contribuição positiva, marcos `missing` e dias com erro ficam fora da contagem confirmada. O desenho é o da **linha do mesmo dia**. Uma ponta com PK visível está identificada. Uma marca sem PK com hora compatível, ou sem hora legível, deixa o casamento indeterminado. A classe `ausente` exige pelo menos uma ponta cuja ausência seja demonstrável. A classe `sem_identidade` reúne pares sem omissão demonstrável e com pelo menos uma ponta indeterminada. Um dia pode entrar nas duas classes por pares diferentes. `app/ponto/janelas.py:22–33,48–75` · `app/ponto/turnos.py:702–754` · `app/ponto/services/espelho.py:683–701,777–808,856` · `app/templates/ponto/espelho.html:244–266` · `app/escala/services/leitor_celula.py:278–312`
- **Chaves.** Uma linha por colab–dia, na competência que contém a data pelo corte da empresa. Para col868, o recorte adotado é **1º de outubro a 30 de novembro civil**. Cada linha traz as batidas apuráveis do dia civil ou atribuídas à data pelo juiz, a hora local, o papel publicado pela ata quando houver, os fechos usados no realizado, as pausas reconhecidas e as efetivamente descontadas, a janela descontada e a fonte dos minutos da tela. A marca retratada fica fora. A ausência de fonte permanece `null`. `app/ponto/janelas.py:72–75` · `app/ponto/turnos.py:690–778,1562–1577,3001–3059,3114–3123` · `app/ponto/services/espelho.py:466–475,808–837,1368–1370` · `app/ponto/management/commands/e6_oraculo.py:242–269`
- **E4.** A unidade é `TipoEscala.pk` distinto por competência e na união das duas. O universo é o schema `juliani`, com uso definido por pelo menos um dia em que `vinculo_do_dia` aponta para o tipo na janela da empresa. Dia sem vínculo ou sem tipo fica fora dos tipos em uso e aparece no denominador. A sonda conta a diferença textual entre o rótulo e cada valor que o wizard imprime, além da contradição de geometria **partido/contínuo** que o código permite testar. A diferença textual inclui diferenças de vocabulário e de formato. Os colabs ligados são contados uma vez por recorte e listados por ID. A linha 61 é renderizada em memória para a comparação, inclusive para tipo de sistema, cujo GET de edição recusa a abertura. `app/escala/alimentacao.py:147–162,240–298` · `app/escala/servico_jornada.py:159–205` · `app/templates/escala/wizard_tipo_escala.html:53–61` · `app/escala/views_wizard.py:65–92`

**Caminho de leitura.** `espelho_do_colab` lê a autoridade e monta a resposta. A consulta mensal que ele alcança por `folha_manda` passa por `fechamento_lido`, que chama o recálculo com `somente_leitura=True` e deixa `lavrar_dias_pagos=False`. O resultado mensal fica em memória e o ramo de lavra depende de `grava`. Os leitores de célula e escala fazem consultas, o vínculo é decidido em memória, o juiz recebe o histórico apurável e o realizado e o leitor de minutos devolvem valores em memória. O wizard é lido pelos dois nós de variável do template. Durante o payload, os registros de erro são interceptados em memória, inclusive os do caminho que normalmente tem handler de arquivo. `app/ponto/services/espelho.py:1272–1305,1342–1371` · `app/relatorios/cartao_pela_celula.py:48–70,350–356` · `app/ponto/services/fechamento.py:627–630,718–720,1355–1369,1416–1425,2104–2111` · `app/escala/alimentacao.py:54–79,147–189,282–298` · `app/ponto/turnos.py:485–529,690–778,1864–1878,3001–3034,3149–3242` · `app/ponto/management/commands/e6_oraculo.py:263–269` · `app/config/settings/saas.py:117–182`

A linha `soma_detalhe` é transmitida em uma linha JSON por empresa e competência, sem acumular a frota. Se precisar fatiar a execução, deixe um único par em `PARTES_SOMA` e mantenha `RODAR_CHAVES` e `RODAR_E4` ligados só na primeira rodada. O tempo efetivo e o pico de memória em produção ficam [nao verificado]. `bin/sonda_leitura.sh:235–251` · `bin/recursos.sh:62–82`

```python
# EV-NA-BRECHA-1611 — payload para bin/sonda_leitura.sh <arquivo.py>.
ANO = 2026
PARTES_SOMA = ((2, 11), (2, 10), (3, 10), (3, 11), (4, 10), (4, 11))
RODAR_CHAVES = True
RODAR_E4 = True
EMPRESAS_E4 = None  # None = todas no schema
LOTE = 25

import inspect
import json
import linecache
import logging
import re
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, timedelta
from time import monotonic
from unittest.mock import patch

from django.db import connection, transaction
from django.template import Context, Engine
from django.template.base import VariableNode
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.models import TipoEscala
from escala.servico_jornada import eh_turno_partido_do_tipo, rotulo_do_desenho
from ponto import turnos
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.e6_oraculo import minutos_do_espelho
from ponto.services import espelho

SAIDA = sys.stdout
ERROS = Counter()
FASE = "inicio"
HHMM = re.compile(r"[0-9]{2}:[0-9]{2}")
DIA = timedelta(days=1)
QS = Colaborador.objects.select_related("empresa")
CLASSES = ("ausente", "sem_identidade")


class LeituraIncompleta(Exception):
    pass


class SemLinhaNoEspelho(Exception):
    pass


class CopiaIncompativel(Exception):
    pass


def json_linha(valor):
    return json.dumps(valor, default=str, ensure_ascii=True, separators=(",", ":"))


def emitir(tipo, **campos):
    print(json_linha({"tipo": tipo, **campos}), file=SAIDA, flush=True)


def erro(local, tipo):
    ERROS[f"{FASE}/{local}/{tipo}"] += 1


def log_em_memoria(_logger, registro):
    if registro.exc_info or registro.levelno >= logging.ERROR:
        classe = registro.exc_info[0] if registro.exc_info else None
        erro(registro.name, classe.__name__ if classe else "ErroRegistrado")


def sql_observado(executar, sql, params, many, contexto):
    try:
        return executar(sql, params, many, contexto)
    except Exception as exc:
        erro("sql", type(exc).__name__)
        raise


class SaidaInterna:
    def write(self, texto):
        if texto.strip():
            erro("stdout_stderr", "SaidaInterna")
        return len(texto)

    def flush(self):
        pass


def tentar(funcao, *args):
    antes = ERROS.total()
    try:
        with transaction.atomic():
            resultado = funcao(*args)
            if ERROS.total() != antes:
                raise LeituraIncompleta
            return resultado
    except LeituraIncompleta:
        return None
    except Exception as exc:
        erro(funcao.__name__, type(exc).__name__)
        return None


def datas(ini, fim):
    for deslocamento in range((fim - ini).days + 1):
        yield ini + deslocamento * DIA


def lotes(qs):
    ultimo = 0
    while True:
        lote = list(qs.filter(pk__gt=ultimo).order_by("pk")[:LOTE])
        if not lote:
            return
        yield from lote
        ultimo = lote[-1].pk


def local(instante):
    return timezone.localtime(instante)


def relogio(instante):
    return local(instante).isoformat(timespec="seconds")


def conferir_copia():
    # Estas âncoras são observações da cópia, não regras de apuração.
    for funcao, linhas in (
        (turnos.realizado_dos_turnos, {
            715: "return RealizadoDoDia", 721: "if fim is None",
            753: "total += liquido",
        }),
        (espelho.montar_dias, {
            455: "_dp_por_dia = {}", 781: "_real_grade = [", 785: "dias.append",
        }),
        (turnos.papel_por_minuto_da_ata, {1647: "continue"}),
    ):
        arquivo = inspect.getsourcefile(funcao)
        if any(texto not in linecache.getline(arquivo, n) for n, texto in linhas.items()):
            raise CopiaIncompativel


def vem_de(frame, *funcoes):
    for funcao in funcoes:
        frame = frame.f_back
        if frame is None or frame.f_code is not funcao.__code__:
            return False
    return True


def ler_espelho(colab, ini, fim, agora, detalhar=False):
    realizados, projecoes = {}, {}
    substituidas, papeis = set(), {}
    dia_por_pk = {}

    def monitor(frame, evento, valor):
        codigo = frame.f_code
        if codigo is espelho.montar_dias.__code__:
            return montar
        if codigo is turnos.papel_por_minuto_da_ata.__code__:
            return ata
        if codigo is turnos.realizado_dos_turnos.__code__ and vem_de(
            frame, turnos.realizado_do_dia, espelho._realizado_do_dia_tela,
        ):
            return realizado
        return None

    def montar(frame, evento, valor):
        if evento != "line":
            return montar
        linha = frame.f_lineno
        if linha == 455:
            classe = sys.exc_info()[0]
            erro("DiaPago", classe.__name__ if classe else "FallbackComErro")
        elif linha == 781:
            substituidas.add(frame.f_locals["data"])
        elif linha == 785:
            dados = frame.f_locals
            dia = dados["data"]
            if detalhar and not dia_por_pk:
                dia_por_pk.update(dados["_dia_por_pk"])
            if ini <= dia <= fim:
                identificadas, anonimas = set(), []
                grade = dados["_real_grade"]
                if not grade or dia in substituidas:
                    identificadas.update(b.pk for b in dados["batidas_dia"] if not b.orfa)
                else:
                    anonimas.extend(m.get("hora") for m in grade if not m.get("missing"))
                for sobra, batida in dados["sobras_da_linha"]:
                    pk = batida.pk if batida is not None else sobra.get("batida_id")
                    if pk is None:
                        anonimas.append(espelho_hora_sobra(sobra))
                    else:
                        identificadas.add(pk)
                projecoes[dia] = (identificadas, set(anonimas))
        return montar

    def ata(frame, evento, valor):
        if evento == "line" and frame.f_lineno == 1647:
            classe = sys.exc_info()[0]
            erro("papel_da_ata", classe.__name__ if classe else "FallbackComErro")
        if detalhar and evento == "return" and valor is not None and vem_de(
            frame, turnos._turnos_do_colab_puro, turnos._carregar_dias_das_batidas,
            turnos.turnos_do_colab, espelho.montar_dias,
        ):
            papeis.update(valor)
        return ata

    def realizado(frame, evento, valor):
        if evento == "line" and frame.f_lineno in (715, 721, 753):
            dados = frame.f_locals
            dia = dados["data"]
            if ini <= dia <= fim:
                registro = realizados.setdefault(dia, {"fechos": [], "pares": []})
                if frame.f_lineno == 715:
                    entrada, saida = dados["_t0"].entrada, dados["_ult"]
                    a, z = dados["_a"], dados["_z"]
                    registro["fechos"].append((entrada, saida))
                    registro["posicional"] = (entrada, saida, a, z, dados["_pausa"])
                elif frame.f_lineno == 721:
                    if dados["fim"] is not None:
                        registro["fechos"].append((dados["t"].entrada, dados["fim"]))
                else:
                    entrada, saida = dados["t"].entrada, dados["fim"]
                    reconhecidas = dados["_itv_t"]
                    usadas = [(a, z) for a, z in reconhecidas if z <= saida.timestamp]
                    registro["pares"].append((
                        entrada, saida, dados["liquido"], reconhecidas,
                        usadas, dados["pausas"] if reconhecidas else 0,
                    ))
        elif evento == "return" and valor is not None:
            dia = frame.f_locals["data"]
            if ini <= dia <= fim:
                registro = realizados.setdefault(dia, {"fechos": [], "pares": []})
                registro["real"] = valor
                posicional = registro.pop("posicional", None)
                if posicional is not None:
                    e, s, a, z, minutos = posicional
                    pausa = [(a.timestamp, z.timestamp)]
                    registro["pares"].append((e, s, valor.minutos, pausa, pausa, minutos))
        return realizado

    anterior = sys.gettrace()
    try:
        sys.settrace(monitor)
        tela = espelho.espelho_do_colab(
            colab, local(agora).date(), ini, fim,
            ano=ANO, modo_gestor=True, agora=agora,
        )
    finally:
        sys.settrace(anterior)

    linhas = {linha["data"]: linha for linha in tela["dias"] if ini <= linha["data"] <= fim}
    for dia, linha in linhas.items():
        registro = realizados.get(dia, {})
        if ("real" not in registro or dia not in projecoes
                or registro["real"].minutos != linha["minutos_realizados"]
                or registro["real"].janela_descontada != linha["realizado_janela_descontada"]):
            raise CopiaIncompativel
    return linhas, realizados, projecoes, tela["batidas"], dia_por_pk, papeis


def classe_ponta(batida, projecao):
    identificadas, anonimas = projecao
    if batida.pk is not None and batida.pk in identificadas:
        return "presente"
    if (batida.pk is None or local(batida.timestamp).strftime("%H:%M") in anonimas
            or any(not HHMM.fullmatch(h or "") for h in anonimas)):
        return "sem_identidade"
    return "ausente"


def ocorrencias(registro, projecao):
    resultado = Counter()
    for entrada, saida, liquido, *_ in registro["pares"]:
        if liquido <= 0:
            continue
        pontas = {classe_ponta(b, projecao) for b in (entrada, saida)}
        for classe in CLASSES:
            if classe in pontas:
                resultado[classe] += liquido
                break
    return dict(resultado)


def mostrar_chave(colab, dia, janela, lido):
    linhas, realizados, projecoes, batidas, dia_por_pk, papeis = lido
    if dia not in linhas:
        raise SemLinhaNoEspelho
    linha = linhas[dia]
    registro = realizados[dia]
    rel = registro["real"]
    minutos, fonte = minutos_do_espelho(linha)
    marcas = []
    for batida in batidas:
        civil = local(batida.timestamp)
        atribuido = dia_por_pk.get(batida.pk)
        if civil.date() != dia and atribuido != dia:
            continue
        minuto = civil.replace(tzinfo=None, second=0, microsecond=0)
        marcas.append({
            "local": relogio(batida.timestamp), "dia": atribuido,
            "tipo_gravado": batida.tipo if batida.tipo in ("E", "S") else None,
            "papel_ata": papeis.get(minuto),
        })
    return {
        "empresa": colab.empresa_id, "colab": colab.pk, "dia": dia,
        "janela": janela, "batidas": marcas,
        "fechos_E_S": [[relogio(e.timestamp), relogio(s.timestamp)]
                       for e, s in registro["fechos"]],
        "pares": [{
            "E": relogio(e.timestamp), "S": relogio(s.timestamp), "liquido": liquido,
            "visibilidade_E_S": [classe_ponta(b, projecoes[dia]) for b in (e, s)],
            "pausas_reconhecidas": [[relogio(a), relogio(z)] for a, z in reconhecidas],
            "pausas_descontadas": [[relogio(a), relogio(z)] for a, z in usadas],
            "pausa_batida_min": pausa_min,
        } for e, s, liquido, reconhecidas, usadas, pausa_min in registro["pares"]],
        "fecho_posicional": rel.borda_posicional,
        "janela_descontada_min": rel.janela_descontada,
        "tela_min": minutos, "fonte_tela": fonte,
        "ocorrencias_min": ocorrencias(registro, projecoes[dia]),
    }


def chaves(agora):
    nominais = (
        (922, (date(ANO, 11, 1), date(ANO, 11, 4))),
        (114, (date(ANO, 11, 8),)), (884, (date(ANO, 11, 8),)),
        (746, (date(ANO, 9, 24),)),
        (112, (date(ANO, 10, 21), date(ANO, 10, 22))),
        (252, (date(ANO, 11, 18), date(ANO, 11, 19))),
        (516, (date(ANO, 10, 23),)), (130, (date(ANO, 10, 29),)),
        (220, (date(ANO, 11, 10),)),
        (868, tuple(datas(date(ANO, 10, 1), date(ANO, 11, 30)))),
    )
    solicitadas = examinadas = 0
    for pk, dias in nominais:
        solicitadas += len(dias)
        colab = tentar(QS.get, pk) if False else tentar(lambda: QS.get(pk=pk))
        janelas = defaultdict(list)
        for dia in dias:
            janela = tentar(janela_atual, dia, colab.empresa) if colab is not None else None
            janelas[janela].append(dia)
        for janela, grupo in janelas.items():
            lido = tentar(ler_espelho, colab, *janela, agora, True) if janela else None
            for dia in grupo:
                detalhe = tentar(mostrar_chave, colab, dia, janela, lido) if lido else None
                if detalhe is None:
                    emitir("chave", colab=pk, dia=dia, resultado="[nao verificado]")
                else:
                    examinadas += 1
                    emitir("chave", **detalhe)
    emitir("universo_chaves", solicitadas=solicitadas, examinadas=examinadas)


def soma(empresa_id, mes, agora):
    empresa = Empresa.objects.get(pk=empresa_id)
    ini, fim = janela_fechamento(mes, ANO, empresa)
    elegiveis = tuple(datas(ini, min(fim, local(agora).date())))
    qs = QS.filter(empresa_id=empresa_id)
    total = qs.count()
    contagem = {classe: Counter(colab_dias=0, colabs=0, minutos=0) for classe in CLASSES}
    colabs_lidos = dias_lidos = 0
    separador = ""
    SAIDA.write(
        '{"tipo":"soma_detalhe","empresa":%d,"comp":%d,"colabs":[' % (empresa_id, mes)
    )
    SAIDA.flush()
    try:
        for colab in lotes(qs):
            lido = tentar(ler_espelho, colab, ini, fim, agora)
            if lido is None:
                continue
            colabs_lidos += 1
            linhas, realizados, projecoes, *_ = lido
            encontrados, classes_do_colab = {}, set()
            for dia in elegiveis:
                if dia not in linhas:
                    erro("soma", "SemLinhaNoEspelho")
                    continue
                dias_lidos += 1
                por_classe = ocorrencias(realizados[dia], projecoes[dia])
                for classe, minutos in por_classe.items():
                    contagem[classe]["colab_dias"] += 1
                    contagem[classe]["minutos"] += minutos
                    classes_do_colab.add(classe)
                if por_classe:
                    encontrados[dia.isoformat()] = por_classe
            for classe in classes_do_colab:
                contagem[classe]["colabs"] += 1
            if encontrados:
                SAIDA.write(separador + json_linha({"colab": colab.pk, "dias": encontrados}))
                separador = ","
    finally:
        print("]}", file=SAIDA, flush=True)
    dias_alvo = total * len(elegiveis)
    emitir(
        "soma", empresa=empresa_id, comp=mes, janela=[ini, fim],
        colabs_alvo=total,

[truncado em 20000 de 27186 caracteres]

## 12/12 21:08 · sessao c714114139d9 · - · - · origem=Ronald (tmux)

O cadastro do tipo continua retornando sucesso. O cadastro acende o novo contador na próxima leitura e a recusa nomeada aparece no lançamento humano. A guarda no cadastro está em outra obra. A API usa `devolver_mesmo_fato`, portanto uma validação restrita ao ramo `veto` deixa a API passar. A edição também pode introduzir o código e precisa da mesma guarda. `app/ponto/views_tipos_ausencia.py:57–97` · `app/ponto/services/ausencia.py:325–327,521–527,614–659,1761–1774` · `app/api/views.py:1777–1802` · `app/docs/BACKLOG.md:2812,3370`

O contrato escrito manda isolar o colaborador no cartório e publicar `Tipo sem faixa: <codigo>` no dia afetado do espelho/PDF. O lote atual só captura `UniversoMudouSobATrava`, o carimbo unitário engole com trilha, o calendário repropaga, o espelho engole na carga mensal mas o D4 pode relançar, a semana torna o dia `trabalho` e férias respondem `False` para descanso. Enviei ao agente principal o censo por função e os demais caminhos de propagação. `app/docs/PROMPTS.md:2136` · `app/docs/RELATO-ARQUIVO.md:46595,46642–46662` · `app/ponto/management/commands/processar_cartorio.py:60–78` · `app/ponto/services/cartorio.py:2481–2499` · `app/colaboradores/services/calendario.py:646–666` · `app/ponto/services/espelho.py:166–176,648–655` · `app/ponto/status_dia.py:296–319` · `app/escala/services/semana_do_posto.py:151–179` · `app/ferias/situacao.py:92–99`

A sonda contém 1.392 incidências de código por dia-colab, distribuídas em 310/397/249/307/129 de agosto a dezembro. O relato documenta a competência 09 como entregue na empresa 3, correspondente a três dos seis dias. A vigência atual do TXT em 11 e 12/2026 permanece [nao verificado]. `x_sonda.txt:3–921` · `app/docs/RELATO.md:6058` · `app/folha/export.py:661–683`

## 12/12 21:07 · sessao 669c03455214 · - · - · origem=Ronald (tmux)

**B. Lista nominal ao DP.** São seis dias em quatro colaboradores, com 55 h gravadas em `DiaPago` e previsão de zero na foto atual. A sonda deixa sem prova a oferta de jornada na lavra, quais lançamentos formaram o gravado e se houve desconto entregue. A regra de entrada encaminha abaixo de dez colaboradores para cadastro ou lista ao DP quando dinheiro errado já exportado segue sem prova. A O198 já recusa a criação de falta em dia explicitamente sem jornada, preservando a ausência aprovada como ato administrativo. `x_sonda.txt:264–266,398–400` · `CLAUDE.md:225–230` · `app/docs/TICKETS.md:175` · `app/docs/BACKLOG.md:2188` · `app/docs/LEIS.md:123–124`

- **Comp. 09/2026, empresa 3, exportação documentada e sob guarda:** `col502` 25/08, 12 h, e `col515` 29/08 e 31/08, 11 h cada. A competência vem da janela da empresa. Há documentação do TXT vigente e da recusa de regeneração pela guarda para o próprio `col515`. A presença ou valor dessas faltas no TXT recebido é [nao verificado]. `x_sonda.txt:398–400` · `app/docs/LEIS.md:125` · `app/docs/RELATO-ARQUIVO.md:2679–2686,56665` · `app/ponto/services/fechamento.py:30–49,1866–1878`
- **Comp. 11 e 12/2026, empresa 2:** `col474` 01/11, 7 h, e `col1052` 07/12 e 11/12, 7 h cada. K6 vigente no instante da sonda [nao verificado]. A cópia documenta foto anterior da 11 sem entrega e foto anterior da 11/12 sem exportação. O caso exato de `col474` consta como lançamento anterior à regeneração da célula para folga, dono CADASTRO, encaminhado à lista do admin. `x_sonda.txt:264–266` · `app/docs/RELATO.md:4333,4986,7015` · `app/folha/export.py:661–699`
- **Ação em 09 guardada:** preservar o gravado pelo caminho genérico, confrontar o valor efetivamente exportado com o devido e encaminhar Pauta DP com ambos quando comprovada diferença. Escrita excepcional exige `!` e a porta `REGEN-EM-EXPORTADA`, com trilha, DIFF e reversão. O comando nominal existente usa o gravado como lado “pago”, então esse número ainda precisa ser confrontado com o TXT e o Domínio. A L-113 aplica o genérico com aviso ao DP fora da guarda. `app/docs/LEIS.md:127,160–161,188` · `CLAUDE.md:181–189` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–44` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–131`
- **Controle:** `col137` 15/11 tem previsão de 720 min atual e gravada. Ele está fora dos seis e a composição histórica segue [nao verificado]. `x_sonda.txt:397`

**C. Publicação do contador.** O vigia monta `linhas`, a revisão semanal transmite a lista ao DP, o endpoint expõe a lista e o comando imprime chave e valor. O cadastro ativo novo entra na próxima leitura mesmo sem lançamento se o contador consultar `TipoAusencia.ativo`. A declaração do rótulo em `pautas/semanal.py` integra a fatia, pois o selo exige rótulo para a chave nova. O mesmo selo já pegou essa falta na c8. `app/ponto/models.py:580–611` · `app/ponto/services/vigia_ausencia.py:154–211,227–242` · `app/api/views_mensageria.py:1408–1430` · `app/ponto/management/commands/vigiar_familia_ausencia.py:22–30` · `app/config/crons.py:791` · `app/pautas/semanal.py:38–73` · `app/pautas/tests/test_contract_rotulo_declarado.py:74–79` · `app/docs/RELATO-ARQUIVO.md:46663`

## 12/12 21:06 · sessao 4d6f98aea4bb · - · - · origem=Ronald (tmux)

A leitura sustenta **zero perguntas de lei demonstradas pela sonda atual**. O c3 registrou, como aplicação contestável da A2, `licenca_luto → afastamento`, `obito → atestado` e os cinco personalizados em `atestado`. A sonda conta quatro incidências de luto, sete de `declaracao_de_acompanhante`, três de `desligamento`, 29 de `reciclagem` e zero dos outros dois, sem identificar os rivais desses dias. O caso histórico luto × atestado de 31/08 fixa o desempate da cobertura, uma pergunta distinta da faixa A2. `app/docs/RELATO-ARQUIVO.md:46702–46703` · `app/ponto/precedencia.py:45–63,273–279,379–405` · `app/ponto/tests/test_selo_b5s_desempate_ausencia.py:53–68` · `x_sonda.txt:177,195,222,247,287,365,496`

O corte de `troca_de_plantao` resolve a semântica. Pedido sozinho fica fora da disputa como fato efetivo da troca. O par com duas cartas e confirmação do admin faz o cedido virar folga e o assumido virar jornada normal, por override com trilha. O c3 foi reprovado ao mapear o pedido incondicionalmente em `folga`. A sonda tem 78 incidências. Par, lado, concorrentes e diferenças reais por dia [nao verificado]. `app/docs/TICKETS.md:526` · `app/docs/CORTES.md:338` · `app/docs/BACKLOG.md:1434` · `app/ponto/portas/celula.py:790–828` · `app/docs/RELATO-ARQUIVO.md:46693` · `x_sonda.txt:185,211,237,263,344,370,396,478,504,530`

A sonda totaliza 1.392 incidências por código, empresa e competência. Destacam-se `folga → folga`, 79 incidências, e `folga_abonada → folga`, 21. Compõem o total `abon_hr` 3, `abono` 300, `atraso` 0, `aviso_home_office` 73, `declaracao` 109, `falta` 627, `saida_antecipada` 21, `treinamento` 38, e os personalizados, luto e troca já enunciados. A mudança de faixa conserva o efeito cadastral e pode mudar faixa, rótulo, suprimidos e vencedor A2. O ensaio anterior demonstrou 77 respostas de `folga` alteradas. A contagem atual de incidências não mede o número atual de respostas alteradas. `x_sonda.txt:3–921` · `x_decide_b.md:5–14` · `app/ponto/precedencia.py:48–63,379–413` · `app/ponto/catalogo/ausencias.py:1–16`

Os três dias da empresa 3 na competência 09 estão em competência historicamente registrada como entregue e guardada. São 25/08 de `col502` e 29/08 e 31/08 de `col515`. Pauta DP com gravado/exportado e devido demonstrado, com preservação do TXT e da guarda. Para `col474` em 11 e `col1052` em 12, entrega vigente [nao verificado]. A sonda traz 55 horas lavradas nos seis dias, com previsto atual e gravado zero. Jornada da lavra, composição histórica e desconto entregue [nao verificado]. A decisão imediata é lista DP pelo corte de quatro colaboradores e pela ausência de dinheiro exportado errado demonstrado. O caso de `col474` já foi documentado como folga posterior ao lançamento, classificado como cadastro. `x_sonda.txt:264–266,398–400` · `app/docs/RELATO.md:6058,7015` · `CLAUDE.md:225–231` · `app/docs/LEIS.md:123,127,144,160–161` · `app/ponto/services/fechamento.py:33–53,1826–1852`

## 12/12 21:04 · sessao fdb835b13397 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: entregar os 20 patches reaplicáveis na cópia | onde: x_brief_c38.md:34

Os blobs dos três arquivos do delta c37→c38, de `models.py` e de `materializacao.py` batem com os índices dos diffs fornecidos. A cópia está sem `.git`. O vínculo com o commit completo e a árvore da base `f02977b2` ficam [nao verificado]. `x_diff_c37_c38.patch:1` · `x_diff_base_c38.patch:1`

## 1. Laudo da c37

| Bloqueio da c37 | Estado na c38 |
|---|---|
| **1. Conversa encaminhada ao DP** | **Fechado no código.** `medir` consulta o juiz antes das duas listas. Conversa com dia civil no recorte entra em `fora_conversa` e fica fora de `perguntas_com_resposta_sem_veredito` e `decidir_pelo_dp`. Os REDs cobrem conversa sozinha pelo ato e pelo `--apply`, e cenário misto com só o PK da datada na Pauta. A mistura já existia na base pelo diff fornecido. A c37 abriu a escrita falsa também com zero encerramentos. As portas reais são pedido de âncora, resposta e tranca. O efeito direto daquele defeito era Pauta e trilha com informação falsa, sem lançamento de batida, dinheiro ou exportada pelo ramo. `app/chamados/services/competencia_trancada.py:121` · `app/chamados/services/competencia_trancada.py:134` · `app/chamados/services/competencia_trancada.py:246` · `app/chamados/tests/test_a27_recusa_com_dono.py:785` · `app/chamados/tests/test_a27_recusa_com_dono.py:827` · `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/services/disputa_emissao.py:1563` · `app/ponto/services/fechamento.py:1732` |
| **2. Mutantes ausentes** | **Aberto.** `app/mutantes_38/` está ausente na cópia. O anexo registra falhas para os 20 mutantes, mas o requisito é entregar os arquivos reaplicáveis. A lacuna de entrega vem da c37 e persiste na c38. É um bloqueio de entrega, sem produtor em runtime e sem efeito direto em dinheiro, exportada ou dado de produção. `x_brief_c38.md:34` · `x_red_c38.txt:2` |

**A conversa continua com dono.** A resposta sem validação continua viva no Fio e na mesa da supervisão. Gestores com acesso veem o chamado, o colaborador vê o próprio atendimento e a ação cabe à supervisão e ao gestor geral, conforme a regra do departamento. Para a âncora, o catálogo classifica o limbo como cadastro, atendido pela supervisão. A lista `respostas_sem_veredito` continua incluindo a conversa e segurando o fecho. `app/chamados/utils.py:24` · `app/chamados/utils.py:68` · `app/chamados/catalogo/modulos.py:131` · `app/templates/chamados/partials/modal_fio.html:125` · `app/chamados/models.py:2073` · `app/chamados/tests/test_a27_recusa_com_dono.py:823`

## 2. Guarda da tranca

Com colisão reconhecida, **uma irmã pronta** e os demais requisitos do fecho satisfeitos, vale a matriz abaixo. O inventário exige validação, ausência de materialização e uma das faces de resposta. `app/chamados/services/materializacao.py:2383` · `app/chamados/services/materializacao.py:2393` · `app/chamados/services/materializacao.py:2410` · `app/chamados/models.py:2273`

| `conversa` | `data_evento` nula | Dentro da janela | Fora da janela |
|---|---|---|---|
| Sim | Fica | Fica | Fica |
| Não | Fica | Fecha | Fica |

A regra da tabela é o `exclude(conversa=False, data_evento__range=...)`. Com **zero** prontas elegíveis, a guarda libera. Com **duas ou mais**, basta sobrar uma pela matriz. Sem colisão reconhecida, libera. Se há **uma única colisão**, exclui o PK da própria recusada. Se há **duas ou mais colisões**, essa exclusão deixa de operar e uma recusada ainda pronta pode segurar a outra. No fecho automático comum, a guarda recebe a chamada sem janela e qualquer pronta remanescente segura a disputa. `app/chamados/services/materializacao.py:2413` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:2277`

**Para nulo, o SQL esperado e o Python concordam.** O teste Django exige a forma `NOT (NOT conversa AND data_evento BETWEEN ini AND fim AND data_evento IS NOT NULL)`. O `IS NOT NULL` conserva a linha nula, como faz o dublê. O teste Django verifica a forma do SQL num cenário com dia preenchido. O caso de linha nula roda em memória. SQL efetivamente emitido nesta verificação [nao verificado]. `app/chamados/models.py:2955` · `app/chamados/tests/test_a27_recusa_com_dono.py:727` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:21` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157`

## 3–4. Fecho posterior, repetição e chamadores

- **O evento que libera é a saída da última irmã elegível do inventário.** O POST `Regularizar` chama o lote real. Se a irmã é materializada, a cauda volta a tentar o fecho. Um `save` da pergunta também pode enfileirar o beco após o commit. O teste de 26/11 exige disputa aberta até o POST, entrada no instante declarado e disputa fechada depois. Se uma irmã continuar pronta e o plantio continuar barrado, a espera pode ser indefinida. Decisão explícita do admin e desligamento têm portas próprias. Caso permanentemente preso em produção [nao verificado]. `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:2530` · `app/chamados/signals.py:242` · `app/chamados/models.py:2277` · `app/chamados/models.py:2364` · `app/ponto/janelas.py:100` · `app/chamados/tests/test_a27_recusa_com_dono.py:740`
- **Na segunda passada estável, a Pauta viva conserva o PK.** Se a Pauta sair de `vivas()` enquanto a resposta datada segue pendente, outro `--apply` pode criar nova Pauta. A busca pela viva já existia na base, e a c37 passou a alcançá-la com zero encerramentos. O gancho da tranca só é chamado ao trancar ou retrancar. O beco pode repetir a leitura sob trava, mas retorna antes do ato enquanto a irmã segura. A recusa só volta a anotar ocorrência se o motivo mudar ou se o carimbo passar a ser aceito. `app/chamados/services/competencia_trancada.py:257` · `app/chamados/tests/test_a27_recusa_com_dono.py:914` · `app/ponto/services/fechamento.py:1716` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:1937`
- **Mesma guarda, fórmula de janela e empresa autorizada.** `medir` usa `janela_fechamento` da empresa pedida e omite a disputa barrada. `encerrar` mede de novo, entrega `(empresa_id, mes, ano)` à porta e soma `aplicadas` só quando o fecho retorna verdadeiro. `fechar` relê o dono sob trava, confere empresa e tranca, recalcula a janela e devolve `False` com `RECUSA_IRMA_PRONTA` antes da escrita. Uma edição do corte entre as leituras pode mudar os limites. O CLI publica o recibo, o gancho dimensiona o processo por `acoes` e `medir_frota` consome a mesma medição. `app/chamados/services/competencia_trancada.py:101` · `app/chamados/services/competencia_trancada.py:186` · `app/chamados/services/competencia_trancada.py:237` · `app/chamados/services/competencia_trancada.py:315` · `app/chamados/services/competencia_trancada.py:360` · `app/chamados/models.py:2191` · `app/chamados/models.py:2261` · `app/chamados/models.py:2283` · `app/colaboradores/views.py:549` · `app/chamados/management/commands/encerrar_por_competencia_trancada.py:41`
- **Demais portas.** Beco classifica como `AGUARDA_REGULARIZACAO` e reconfere sob trava. A cauda granular, o S128 e o comando de fato contam apenas fecho efetivo. O upload só grava a ocorrência de auto-fecho quando a porta fecha. Os dois recibos herdados que ignoram essa distinção estão na fila abaixo. `app/chamados/services/becos.py:37` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:2318` · `app/chamados/services/disputa_emissao.py:2312` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/api/foto_recebida.py:126`

## 5. Campos, escritores e leitores

| Campos | Significado, escritor e leitor |
|---|---|
| `conversa`, `data_evento`, `contexto_json.data_turno`, `data_conferida_em/por` | `abrir` grava **dia do turno**, `abrir_conversa` grava **dia civil do pedido**, e `gravar_dia_do_fato` faz a atribuição. O juiz retorna `None` para conversa e `medir` usa a coluna bruta para o recorte e o juiz para a classificação. `data_do_fato_de` compara o dia datado com o do chamado. A validação humana grava **instante e autor** da conferência, que a guarda `DATA_EM_DISPUTA` lê. `app/chamados/models.py:3323` · `app/chamados/models.py:3341` · `app/chamados/services/fio.py:85` · `app/chamados/services/fio.py:1067` · `app/chamados/juizes.py:351` · `app/chamados/services/competencia_trancada.py:121` · `app/chamados/services/validacao.py:1111` · `app/chamados/services/materializacao.py:174` |
| `pergunta`, `motivo`, `origem_marco`, `tipo_resposta`, `celula`, DNA e ata | A emissão dá a identidade e o texto. O nascimento ajusta o texto ao **dia civil da ponta prevista**. API e Fio exibem o texto gravado. O leitor usa geometria do DNA para datar a ponta e a ata para provar lastro. A origem `batida_sem_par` conserva a leitura de lastro própria. `app/chamados/services/disputa_emissao.py:892` · `app/chamados/models.py:3558` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:1203` · `app/chamados/juizes.py:1062` · `app/chamados/juizes.py:1110` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` |
| `timestamp`, `tipo`, `data_turno`, `pergunta_origem` | O plantador de hora passa **instante** e **dia do turno** separadamente. O registrador persiste batida e vínculo de origem, encaminha o dia ao evento, e T1 lê a pertença. Para âncora, o registrador recebe o **instante declarado** na resposta. `app/chamados/services/materializacao.py:1702` · `app/chamados/services/materializacao.py:1757` · `app/chamados/services/materializacao.py:1818` · `app/ponto/registro_batida.py:221` · `app/ponto/turnos.py:3079` |
| Resposta, validação, materialização, via, recusa e lavra | O núcleo grava texto e **instante** da resposta. Validação e materialização gravam instantes, autores e atos. `_carimbar_recusa` grava `recusa_motivo` e ocorrência no destino. A lavra grava veredito, `julgado_em` como **instante** e `janela_expira_em` como **dia**. A guarda lê PK, via, motivo e prontidão. C6, o POST de reabertura e o Vigia leem as projeções. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:3783` · `app/chamados/services/materializacao.py:1942` · `app/chamados/services/materializacao.py:2410` · `app/chamados/veredito_lavrado.py:283` · `app/chamados/juizes.py:1615` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/vigia_fio.py:871` |
| Empresa, corte, tranca, fecho e Pauta | Cadastro grava o corte. `trancar_periodo` identifica a tranca por empresa, mês e ano. `fechar` grava instante, autor, motivo e resolução. O Fio lê `fechada_em` para achar a aberta. `recusa_do_fechamento` fica em memória. `medir` produz listas e `acoes`, `encerrar` conta `aplicadas` e `pautas.services.escrever` grava âncora, destinatário, autor, texto e trilha. `app/colaboradores/views.py:549` · `app/ponto/services/fechamento.py:1713` · `app/chamados/models.py:2285` · `app/chamados/models.py:2334` · `app/chamados/services/fio.py:137` · `app/chamados/services/competencia_trancada.py:189` · `app/chamados/services/competencia_trancada.py:245` · `app/pautas/services.py:203` |

## 6–8. Escopo, folha e provas

- **Escopo.** O delta de produção c38 move a chamada direta ao juiz e reaproveita seu retorno. Zero `except` novo, fallback novo, segundo juiz ou derivação paralela do dia nesse delta. No acumulado, a geometria do texto reutiliza `papel_da_ponta`, o D2 reutiliza a lâmpada, e o savepoint da recusa com restauração em memória sustenta o rollback. A lavra estrita propaga pelo `except` existente. O novo `getattr` de `batida_id` trata dois retornos reais do registrador, a recusa textual de competência e o objeto de colisão. `app/chamados/services/competencia_trancada.py:134` · `app/chamados/services/competencia_trancada.py:157` · `app/chamados/juizes.py:1110` · `app/chamados/services/materializacao.py:1746` · `app/chamados/services/materializacao.py:1916` · `app/chamados/veredito_lavrado.py:276` · `app/ponto/registro_batida.py:158` · `app/ponto/registro_batida.py:205`
- **Folha.** A mudança c38 afeta o censo e o conteúdo de novas Pautas `[TRANCA]`. No acumulado existe caminho para mudar números: irmã preservada → `Regularizar` → batida → recálculo da competência do fato → `FechamentoMensal` → próxima geração do TXT. O fecho também pode retomar regularizações externas. O mensal pode recalcular uma exportada quando autorizado pela guarda vigente, com trilha e preservação do TXT anterior. No passivo, a regeneração em exportada depende de plantio efetivo. Número, rubrica, TXT ou exportada concretamente alterados, zero do Vigia e desfechos de col999 e #56641 em produção [nao verificado]. `app/chamados/services/competencia_trancada.py:246` · `app/chamados/services/fio.py:941` · `app/ponto/registro_batida.py:228` · `app/ponto/services/fechamento.py:2188` · `app/ponto/services/fechamento.py:1385` · `app/folha/export.py:825` · `app/chamados/signals.py:127` · `app/ponto/services/fechamento.py:673` · `app/chamados/services/passivo_validado.py:528` · `app/docs/PROMPTS.md:2161`
- **Mutantes.** Rodei **25 testes em memória**, todos verdes. Recriei em memória as regras descritas para M17–M20. Cada uma causou duas falhas de asserção. M17, M19 e M20 caem em `test_RED_conversa_respondida_fica_fora_do_encaminhamento`. M18 cai em `test_RED_conversa_pronta_com_dia_civil_posterior_segue_segurando_a_disputa`. O anexo registra 744 testes verdes e os 20 mutantes falhando. A reaplicação dos arquivos exatos e a execução Django nesta cópia ficam [nao verificado]. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:251` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` · `x_red_c38.txt:1`
- **Sobrevivente adicional.** Trocar `len(colisoes) == 1` por `if colisoes`, excluindo sempre todos os PKs recusados, passa os **sete testes em memória da tranca**. Com duas recusadas prontas sem terminal, uma dentro e outra fora da janela, o original deu `([], False)` em `medir`/`fechar`. O mutante deu `([21], True)`. O dublê fixa uma única colisão nos testes existentes. A lacuna vem da base da volta c38. O lote e o passivo são produtores de recusa sem terminal com validação preservada. O mutante retiraria a disputa do Regularizar pelo fecho, sem escrita financeira direta pela guarda. Cobertura dessa combinação na suíte Django [nao verificado]. `app/chamados/services/materializacao.py:2413` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:65` · `app/chamados/tests/test_a27_recusa_com_dono.py:423` · `app/chamados/services/fio.py:121`
- **Prova da base e dublês.** No acumulado, BUG-PAR conserva a colisão e o rollback da irmã, mas injeta `True` na lâmpada. Assim, deixou de provar o terminal pela leitura real naquele cenário. A Central semeia o terminal via `update` e prova a leitura do legado. O A27 cobre separadamente a lâmpada real com `False`, `None` e `True`. O R3 usa a validação real, simula o primeiro adiamento do plantio e usa o POST real no plantio final. R1 prova vitalidade e resposta pendente pelo modelo, e a autorização da mesa é conferida pelo código. `app/chamados/tests/test_bug_par_projetado.py:297` · `app/chamados/tests/test_bug_par_projetado.py:954` · `app/chamados/tests/test_a27_recusa_com_dono.py:355` · `app/chamados/tests/test_a27_recusa_com_dono.py:709` · `app/chamados/tests/test_a27_recusa_com_dono.py:746` · `app/chamados/tests/test_a27_recusa_com_dono.py:823`

## FILA

| Item | Origem, porta de produção e efeito direto |
|---|---|
| **Pauta viva antiga** | A reutilização sem atualizar o texto vem da base. Se a c37 chegou a gravar uma Pauta com conversa, a c38 pode reutilizá-la quando houver datada pendente, e o texto antigo continua visível ao DP. Ato e `--apply` alcançam o escritor. O efeito é texto de Pauta desatualizado, sem escrita direta em dinheiro ou exportada. Existência desse estoque [nao verificado]. `app/chamados/services/competencia_trancada.py:246` · `app/chamados/services/competencia_trancada.py:257` · `app/chamados/services/competencia_trancada.py:315` |
| **Recibos de foto e `remover_motivo`** | A base já contava foto tratada como `disputas_fechadas` e ignorava o booleano no `remover_motivo`. A guarda do acumulado torna outra recusa alcançável. Há dois endpoints de foto e signals de escala e colaboradores. Efeito direto: o recibo pode dizer fechada com a disputa aberta. `remover_motivo` já gravou motivos e contexto nesse ponto. Dinheiro errado, exportada alterada ou corrupção silenciosa por esses recibos [nao verificado]. `app/api/foto_recebida.py:119` · `app/api/views.py:853` · `app/api/views_core.py:832` · `app/chamados/models.py:2509` · `app/chamados/models.py:2518` · `app/escala/signals.py:174` · `app/colaboradores/signals.py:77` |
| **Duas recusadas sem terminal** | O estado nasce no acumulado anterior à c38 e já estava na fila contratual da volta. Lote e passivo podem manter ambas prontas. Enquanto ambas continuarem recusando, a guarda pode manter a disputa aberta a cada tentativa. A guarda só lê. Dinheiro errado, exportada alterada e corrupção silenciosa nesse caso [nao verificado]. `app/chamados/services/materializacao.py:2417` · `app/chamados/services/passivo_validado.py:617` · `app/chamados/tests/test_a27_recusa_com_dono.py:423` · `x_laudo_c37.md:58` |
| **Coluna bruta e acervo** | Os leitores herdados incluem validação, fecho do chamado, lavra, passivo, reabertura histórica da tranca e o contador antigo por dono. A validação pode agendar recálculo pelo **dia do pedido**, enquanto o plantio usa o **instante declarado**. O Vigia novo mede o terminal legado sem lastro, e o POST corrige com trilha a parte elegível. A existência de conversa com carimbo histórico de tranca, o efeito financeiro e o saneamento do acervo fechado ou trancado ficam [nao verificado]. `app/chamados/services/validacao.py:829` · `app/chamados/models.py:391` · `app/chamados/models.py:417` · `app/chamados/veredito_lavrado.py:286` · `app/chamados/services/passivo_validado.py:620` · `app/chamados/services/competencia_trancada.py:290` · `app/chamados/services/vigia_fio.py:833` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/juizes.py:1997` · `app/chamados/services/disputa_emissao.py:1730` |

## 12/12 21:02 · sessao 9f039839c357 · EMENDA-V3-1212-2015 · verificador · origem=Code

RESUMO: verde | proximo: colher as provas do rito pétreo e da próxima volta das seis obras | onde: CLAUDE.md:301 [nao verificado]

**0. Os três bloqueios da e1 estão fechados pelo texto gravado.** [x_laudo_e1.md:1]

| Bloqueio da e1 | Cura gravada |
|---|---|
| Achado fora do escopo podia sumir | A sessão confere **todo** achado recebido, inclusive fora de 5(e), e registra classe, motivo, destino e evidência. O saldo fora do marco segue ao ESMERIL. `.claude/skills/cura-e-selos/SKILL.md:42–46` · `CLAUDE.md:168` |
| Fila podia inflar o B3 | A sessão registra um veredito por **chamada**. `procedente` exige `N > 0` confirmado. Só fila ou improcedência dá `descartado`. O código valida o identificador e o hash da resposta e conta as chamadas cujo último veredito é `procedente`. `.claude/skills/cura-e-selos/SKILL.md:47–48` · `bin/disjuntor.py:1563–1566` · `bin/disjuntor.py:1586–1594` · `bin/disjuntor.py:1694–1696` |
| Pré-verificação limpa com inteira pendente ficava sem saída | Com `N=M=0` e nenhum portão reprovado, a saída é `verde \| fila 0`. A inteira pendente vai em `proximo:` e continua exigida antes do opus final e do pouso. `.claude/skills/codex-e-agentes/SKILL.md:61–67` · `.claude/skills/suite-e-pistas/SKILL.md:20–25` · `.claude/skills/cura-e-selos/SKILL.md:50–51` · `CLAUDE.md:172` |

**1. Gravado contra o texto conferido.** Os sete arquivos da cópia batem com os hashes de destino de `x_diff.patch`. O texto de e2 incorpora literalmente T1, T2 e T3. `x_diff.patch` · `x_texto_e2.md:3–14`

| Item | Comparação |
|---|---|
| (a) PRINCÍPIO 7b | Igual ao conferido. `CLAUDE.md:158–170` |
| (b) CODEX 5(b) | T1 amplia a triagem a todo achado e exige destino. T2 acrescenta o registro por chamada. O restante do bloco confere. `.claude/skills/cura-e-selos/SKILL.md:42–50` |
| (c) Verificador | As duas substituições conferem. Dinheiro remete aos itens 1 e 2, e a triagem fica no corpo do handback. `.claude/agents/verificador.md:17–26` |
| (d) RESUMO | T3 troca a condição do verde e manda nomear o portão pendente em `proximo:`. Os outros formatos e a colheita conferem. `.claude/skills/codex-e-agentes/SKILL.md:61–71` |
| (e) Lápide e selo | O item (1) histórico e o literal retirado da 7b estão na Lápide 73. O ID entrou no `.ref`. Em memória, os 879 hashes bateram com o composto de `CLAUDE.md` e das 16 skills. Retirar `Duvida bloqueia.` deixou um hash sem par. `app/docs/LAPIDES.md:817–824` · `bin/tests/claude_md_regras.ref:59` · `bin/tests/claude_md_linhas.ref:769` · `bin/tests/test_claude_md_regras_preservadas.sh:93–97` · `bin/tests/test_claude_md_regras_preservadas.sh:116–128` |

**2. Corte, PROIBIDOS e PRONTO.** O texto cumpre o corte e preserva DINHEIRO 1, exportada, inteira verde e B3. O diff deixa `bin/mao_unica.py` e `bin/disjuntor.py` intactos. O juiz devolveu mão dupla por caminho para os sete arquivos. O rito pétreo exige opus final e `APROVA-DIFF` de todo modo, e os `.ref` em `bin/` acionam a cobrança do recibo antes da decisão do B3 por caminho. `x_corte.txt:1` · `CLAUDE.md:158–174` · `CLAUDE.md:301` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `bin/mao_unica.py:220–237` · `bin/disjuntor.py:2378–2390` · `bin/disjuntor.py:2460`

O **PRONTO textual** está na cópia. A conferência anterior à construção pelo wrapper, a autoria pelo opus, o vínculo com o hash informado, a execução do selo de host, o opus final independente, o recibo, o pouso próprio e a aplicação em INTERVALO, DIA, SAÍDA, FOLHA, PAR e HOOK-STOP-9G estão **[nao verificado]**. O texto conferido situa a aplicação na primeira volta nova após o pouso da emenda. A cópia registra que a HOOK v13 já tinha sido colhida e disparado o LAÇO. `x_corte.txt:1` · `CLAUDE.md:297–305` · `app/docs/RELATO.md:3688` · `.claude/skills/raias-e-pouso/SKILL.md:46–49`

**3. Compatibilidade e leitores.** Zero contradições bloqueantes no conjunto das skills e no `CLAUDE.md`. A prova por porta de produção ou dado real vale para a triagem da LEI-AKITA 6. RED, bateria obrigatória, vermelho de contrato em 20/20, PARADA 2–4 e LAÇO conservam seus gatilhos. A autoria pelo opus nesta obra vem do corte específico. `x_corte.txt:1` · `CLAUDE.md:22–25` · `CLAUDE.md:162–172` · `CLAUDE.md:189–218` · `.claude/skills/estrutural/SKILL.md:13` · `.claude/skills/cura-e-selos/SKILL.md:49–57` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

Os leitores continuam compatíveis. A colheita em um Bash usa o rc e a primeira linha, mantém `onde:` para o LAÇO e abre o corpo nas condições escritas. A conferência de aval conserva `verde|vermelho`, e o escritor exige a chamada real para gravar verde. O B3 lê `APROVADO` ou `REPROVADO` na primeira linha do handback e busca o selo no corpo. `.claude/skills/codex-e-agentes/SKILL.md:61–71` · `.claude/skills/relato-e-pendentes/SKILL.md:28–38` · `CLAUDE.md:212–218` · `bin/disjuntor.py:3595–3606` · `bin/disjuntor.py:688–712` · `bin/disjuntor.py:772–788`

**4. Regras vivas perdidas.** Nenhuma encontrada no diff. A regra substituída está na Lápide 73. Permanecem o motivo do improcedente, a lista quando não há opus, o reexame da fila pelo opus e a saída restrita aos itens com problema. `app/docs/LAPIDES.md:817–824` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `.claude/agents/verificador.md:19–23`

**5. Decisão de um achado.** Sim. Primeiro se verificam os bloqueios. Dinheiro errado, competência exportada, corrupção ou mistura silenciosa, falta de volta, regressão criada pela volta, bug provado no caminho, entrega obrigatória ou PRONTO faltante e dúvida bloqueiam. Reprodução só em memória com ausência de produtor demonstrada segue para o saldo se nenhum outro critério bloquear. Órfão deixado pela volta sai no mesmo commit. Fora do marco vai ao ESMERIL. CADASTRO e BATIDA vão ao admin. Só saldo elegível de ESTRUTURA vira fatia da mesma obra, com `fatia k/N` fora da identidade. `CLAUDE.md:162–170` · `.claude/agents/verificador.md:19–20` · `.claude/skills/cura-e-selos/SKILL.md:23–25` · `.claude/skills/cura-e-selos/SKILL.md:42–50`

## 12/12 21:01 · sessao 7d573c4c7fa2 · LASTRO-FAIXA-SEM-DEFAULT · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: rodar a sonda e fechar as faixas pendentes | onde: app/ponto/precedencia.py:79

## 1. O que já faz

- **A2 já julga e publica.** `fatos_do_dia` delega ao juiz do período, que escolhe a faixa e o código. O cartório traduz a resposta para a ata e `carimbar_precedencia` grava pela porta da célula. Na cópia, o mapa tem nove códigos, `faixa_de` ainda devolve `atestado` por default e o vigia tem contadores de tipo fora do catálogo e de divergência de efeito ou bloqueio. Falta o contador específico `tipos_ativos_sem_faixa`. O relato que o dá por conferido refere-se à candidata c11. `app/ponto/precedencia.py:52–79,242–256,379–416` · `app/ponto/services/cartorio.py:2372–2394` · `app/ponto/portas/celula.py:1398–1410` · `app/ponto/services/vigia_ausencia.py:142–223` · `app/docs/RELATO-ARQUIVO.md:46643`
- **Mapa, recusa e contador podem ser construídos sem o acessor da ata.** A faixa vem de `Ausencia.tipo`, a previsão atual vem de `CelulaDia.trabalha` ou do vínculo do dia, e o contador pode comparar `TipoAusencia.ativo` com o mapa. A dependência escrita cabe na parte que muda a leitura e a escrita de órfãs. Na cópia, `ata_do_dia` ainda grava strings em `orfas`, o cartório ainda tem leituras cruas e `sobras_da_ata` ainda aceita a hora legada. O backlog registra TIPO-NA-FONTE como pousada em `4533b5ae6`. A presença desse commit na ancestralidade do hash fornecido é **[nao verificado]**, pois a cópia não tem metadados Git. `app/ponto/precedencia.py:273–279,345–381` · `app/ponto/models.py:580–611` · `app/ponto/services/cartorio.py:763–780,1227,1665` · `app/escala/services/leitor_celula.py:242–269` · `app/docs/PROMPTS.md:2183` · `app/docs/BACKLOG.md:2105,2243`
- **O verde de chamado já está declarado na cópia.** O aval de 07/12 levantou a condição antiga de LASTRO para essa célula porque as duas listas do contrato estavam vazias. O vermelho restante é `turno/marcos × um juiz por pergunta`. Nenhum dos dois estados comprova a entrega do mapa. `app/core/contratos_estruturais.py:225–232,265–275` · `app/docs/PROMPTS.md:3627` · `app/ponto/precedencia.py:76–79`
- **A medida é de resposta do dia.** São 91 dias de 41 colaboradores. Em 77, o ensaio muda a resposta de `folga` lançada como ausência. Em 14, retira `falta` da disputa onde a previsão é `False`. O cruzamento da 8792 deu zero candidatos pelo critério da sonda. Desconto efetivo, demais rubricas e efeitos de retenção **[nao verificado]**. `x_medida_b.txt:137–157` · `x_decide_b.md:5–22`

## 2. Catálogo e faixa

O seed cria **17 códigos** ativos na ausência de registro anterior. As migrations de fim e de atestado por horas mudam duração e entrada de minutos. O cadastro é comum ao esquema, com código único, efeito e flag de ativo. A UI pode criar outros códigos. A sonda repete o catálogo por empresa e mede a incidência de cada código nos seus colaboradores. Ativação atual e identidade dos aliases `tipo18`, `tipo19`, `tipo21`, `tipo22`, `tipo23` e `tipo26` **[nao verificado]**. `app/ponto/migrations/0052_seed_tipoausencia.py:8–37` · `app/ponto/migrations/0062_fim_dos_17_tipos.py:23–58` · `app/ponto/migrations/0063_atestado_aceita_horas.py:18–24` · `app/ponto/models.py:565–617` · `app/ponto/views_tipos_ausencia.py:57–95` · `x_medida_b.txt:18–26,39–57,77–79,113–115`

| Códigos do seed | Faixa e fundamento |
|---|---|
| `ferias` | `ferias`, explícita no mapa. `app/ponto/precedencia.py:45–54` |
| `afastamento_inss`, `suspensao`, `licenca_maternidade`, `licenca_paternidade` | `afastamento`, explícita para os quatro. `app/ponto/precedencia.py:54–57` |
| `atestado`, `atestado_inss` | `atestado`, explícita para os dois. `app/ponto/precedencia.py:58–59` |
| `folga_compensatoria`, `feriado_folga` | `folga`, explícita. O comentário trata o lançamento como a própria folga. `app/ponto/precedencia.py:60–63` |
| `falta`, `abono`, `atraso`, `saida_antecipada`, `declaracao`, `treinamento`, `aviso_home_office` | `atestado` explícita a construir pela regra A2 dos fatos humanos sem faixa própria. `falta` e `abono` estão nomeados no comentário. Para os demais, o seed identifica o fato humano, e a cobertura parcial continua decidida pelo intervalo e pelos minutos. `app/ponto/precedencia.py:48–51` · `app/ponto/catalogo/ausencias.py:86–104` · `app/ponto/turnos.py:2682–2699` |
| `licenca_luto` | Candidatas `atestado`, pela regra geral de A2 e pelo comportamento atual, e `afastamento`, por analogia com as licenças já mapeadas e pela proposta c3. O seed decide abono e duração. A proposta c3 registra a classificação como contestável. Faixa aprovada **[nao verificado]**. `app/ponto/precedencia.py:48–59,76–79` · `app/ponto/catalogo/ausencias.py:97–99` · `app/docs/RELATO-ARQUIVO.md:46702` |

| Códigos adicionais encontrados | Faixa e fundamento |
|---|---|
| `folga`, `folga_abonada` | `folga`. Para `folga`, valem a semântica escrita de folga lançada, o caso 5356 e o ensaio B. Para `folga_abonada`, o censo c3 identifica a mesma natureza. O abono continua sendo efeito de folha. Ativação atual **[nao verificado]**. `app/ponto/precedencia.py:60–63` · `app/docs/BACKLOG.md:2104,2243` · `app/docs/RELATO-ARQUIVO.md:46691,46702` · `x_decide_b.md:5–14` |
| `abon_hr`, `atestado_medico`, `atestado_acompanhante` | `atestado` para o legado reconhecido. A2 nomeia `abon_hr`, e o corte o liga a `abono` e `atestado_medico` a `atestado`. A API traduz `atestado_acompanhante` para `declaracao` na entrada. A existência de linhas históricas com esse último código bruto **[nao verificado]**. `app/ponto/precedencia.py:48–51` · `app/docs/TICKETS.md:354` · `app/api/views.py:1723–1728` |
| `obito`, `outros` | `atestado` pela regra de fato humano, com `obito` nomeado no comentário e `outros` incluído na leitura c3. O corte A0 registra ambos como entradas de catálogo. Para novas entradas `obito`, a API traduz para `licenca_luto`. Se o luto mudar de faixa, falta decidir a equivalência com o histórico bruto. `app/ponto/precedencia.py:48–51` · `app/docs/TICKETS.md:354,526` · `app/api/views.py:1723–1728` · `app/docs/RELATO-ARQUIVO.md:46702` |
| `troca_de_plantao` | Candidata `folga` para o dia **cedido e confirmado**. O corte distingue o lado assumido, que é jornada normal, e define a linha de ausência como pedido. O c3 sugere `folga` para o código. A2 hoje admite todo status não rejeitado na disputa, então o código sozinho não responde se houve confirmação nem qual foi o lado. `app/docs/CORTES.md:338` · `app/docs/TICKETS.md:526` · `app/docs/RELATO-ARQUIVO.md:46702` · `app/ponto/portas/celula.py:790–828` · `app/ponto/precedencia.py:273–279` |
| `declaracao_de_acompanhante`, `declaracao_acompanhante_sem_ab`, `reciclagem`, `desligamento`, `reducao_de_7_dias_do_aviso` | Candidata `atestado` no c3. A migration 0070 menciona o primeiro código por causa da largura. O campo `medico`, o efeito financeiro e o nome do cadastro não decidem o que vence na A2. Para códigos personalizados, a regra geral só resolve depois de identificar o fato que o código representa. A lista ativa e a confirmação dessa semântica **[nao verificado]**. `app/ponto/migrations/0070_alter_ausencia_tipo.py:1–7` · `app/ponto/models.py:574–611` · `app/ponto/precedencia.py:48–63` · `app/docs/RELATO-ARQUIVO.md:46702` |
| Eventuais códigos adicionais da sonda | Faixa **[nao verificado]**. `tipoNN` no anexo é apelido de PK. O efeito, os concorrentes e a vitória sob o default dão pistas, sem decidir a faixa. `app/ponto/models.py:580–611` · `app/ponto/precedencia.py:76–79` · `x_medida_b.txt:22–26,39–48,77–79,113–115` |

## 3. `falta` quando a previsão é `False`

**Para a resposta do dia, o dono é `app/ponto/precedencia.py::fatos_do_periodo`.** Depois de apurar `previsto`, retire `falta` dos candidatos efetivos daquele dia quando `previsto is False`, antes de ordenar `presentes`. Em `True`, a falta continua concorrendo. Em `None`, conserva-se a resposta atual de previsão desconhecida. A linha aprovada permanece como decisão administrativa, e `veto_de_lancamento` já recusa o novo lançamento humano no `False` explícito. A grade já conserva a folga nesse caso. `app/docs/LEIS.md:123` · `app/docs/TICKETS.md:175` · `app/ponto/precedencia.py:345–408,519–545` · `app/escala/utils.py:1327–1340`

**Para minutos de folha, a origem é `app/folha/export.py::minutos_de_falta_por_dia`.** Hoje ela usa ausências aprovadas e o rateio da linha sem ler jornada. O fechamento usa o mesmo mapa para `horas_falta` e `DiaPago`. Uma correção financeira da L-089 deve entrar nessa origem consumindo a previsão existente, com prova própria do rateio, do mensal e do TXT. Férias têm outro leitor de saldo. A sonda atual mostra seis positivos em dia hoje sem jornada. A jornada desses seis na lavra e a causa do sétimo **[nao verificado]**. `app/folha/export.py:71–143,169–185` · `app/ponto/services/fechamento.py:1132–1138,1424–1437` · `app/ponto/services/dia_pago.py:305–323` · `app/ferias/models.py:144–150` · `app/docs/LEIS.md:185` · `x_decide_b.md:24–32`

## 4. Censo da faixa

O censo abaixo inclui acessos diretos de produção ao mapa, à função e à faixa vencedora, além da passagem da faixa pela ata. A função `fatos_do_dia` é a fachada de um dia. Férias, calendário, espelho, `faltas_de_hoje`, `deslogados` e `sem_furo` recebem o resultado por outros campos ou derivados. `app/ponto/precedencia.py:242–256` · `app/ferias/situacao.py:92–99` · `app/colaboradores/services/calendario.py:648–654,839–845` · `app/ponto/services/espelho.py:305–322,650–651` · `app/ponto/services/faltas_de_hoje.py:61` · `app/ponto/services/deslogados.py:166` · `app/folha/services/sem_furo.py:28–32`

leitores:

- `app/ponto/precedencia.py::faixa_de` — lê o mapa. `app/ponto/precedencia.py:76–79`
- `app/ponto/precedencia.py::_nome_do_tipo` — chama `faixa_de` no último recurso da mensagem. `app/ponto/precedencia.py:96–103`
- `app/ponto/precedencia.py::fatos_do_periodo` — chama `faixa_de` por ausência e usa a faixa para ordenar. `app/ponto/precedencia.py:379–405`
- `app/ponto/precedencia.py::veto_de_lancamento` — chama `faixa_de` na travessia da folga e no texto da recusa. `app/ponto/precedencia.py:496–518`
- `app/ponto/precedencia.py::folga_humana_ou_feriado` — lê a faixa para o status de lavra. `app/ponto/precedencia.py:178–191` · `app/ponto/status_dia.py:166–181`
- `app/ponto/precedencia.py::texto_da_supressao` — lê a faixa para o texto. `app/ponto/precedencia.py:419–427`
- `app/ponto/status_dia.py::status_dos_dias_lavrados` — lê a faixa no ramo da natureza atual. `app/ponto/status_dia.py:296–319`
- `app/ponto/services/dia_do_colab.py::_veredito_do_dia` — lê a faixa para a explicação da divergência com a célula. `app/ponto/services/dia_do_colab.py:116–142`
- `app/ponto/services/abriu_nao_bateu.py::com_nomes` — exige `trabalho` quando filtra por previsão. `app/ponto/services/abriu_nao_bateu.py:94–123`
- `app/ponto/management/commands/detectar_ausencias.py::Command._abrir_chamado` — usa `feriado` como veto específico de abertura. `app/ponto/management/commands/detectar_ausencias.py:574,616–623`
- `app/chamados/services/feriado_reavaliar.py::espurios` — lê `feriado` ou `folga`, depois de exigir previsão conhecida. `app/chamados/services/feriado_reavaliar.py:24–40`
- `app/escala/services/semana_do_posto.py::_fato_do_dia` — lê a faixa e hoje converte exceção em `trabalho`. `app/escala/services/semana_do_posto.py:168–179`
- `app/ponto/services/cartorio.py::aplicar_precedencia_na_celula` — lê a resposta e a entrega à porta. `app/ponto/services/cartorio.py:2384–2394`
- `app/ponto/portas/celula.py::carimbar_precedencia` — lê o objeto publicado inteiro para idempotência. `app/ponto/portas/celula.py:1398–1406`
- `app/ponto/portas/celula.py::lavrar_veredito` — lê o objeto publicado inteiro para preservá-lo no repasse da ata. `app/ponto/portas/celula.py:109,1203,1227–1235`

escritores:

- `app/ponto/precedencia.py::<módulo>` — declara `_FAIXA_DE_TIPO`. `app/ponto/precedencia.py:52–64`
- `app/ponto/precedencia.py::fatos_do_periodo` — publica `faixa` na resposta do juiz. `app/ponto/precedencia.py:379–416`
- `app/ponto/services/cartorio.py::aplicar_precedencia_na_celula` — monta o objeto a publicar. `app/ponto/services/cartorio.py:2384–2393`
- `app/ponto/portas/celula.py::carimbar_precedencia` — grava `ata['precedencia']`. `app/ponto/portas/celula.py:1398–1410`
- `app/ponto/portas/celula.py::lavrar_veredito` — preserva o objeto existente na escrita da ata. `app/ponto/portas/celula.py:1203,1227–1235`

**Cruzamento de arquivos.** O manifesto de **FIO-E0-V4-E4B c12** nomeia os dois sítios: `app/ponto/services/ausencia.py::fechar_chamado_da_ausencia` (S32) e `app/chamados/services/feriado_reavaliar.py::encerrar` (S10). Na cópia, ambos usam `transicionar_com_pauta`. Para LASTRO, os pontos de integração são `criar_ausencia`, na tradução da recusa da A2, e `espurios`, no consumo da faixa. O relato posterior registra o pouso de **E4B-SCA-25-COBRANCA-INDEVIDA**. O diff de uma raia ainda em voo contra este hash **[nao verificado]**. `app/docs/FIO-E0-V4-E4B-c12.txt:64,86` · `app/ponto/services/ausencia.py:521–527,832–848` · `app/chamados/services/feriado_reavaliar.py:24–60` · `app/docs/RELATO.md:688`

## 5. REDs e mutantes

| A regra vem primeiro | RED e mutante que tem de morrer |
|---|---|
| **5356.** A ausência `folga` contra jornada prevista publica código **e** faixa `folga`. Se concorrer feriado efetivo, publica `feriado`. | Fixar os dois campos na A2 e na ata. Fixar a admissão pelo filtro `espurios` com chamado elegível, previsão conhecida e premissa morta. Matar a volta de `folga → atestado`, a cura que troca só o rótulo e o leitor que troca o juiz atual pela ata antiga. O relato documenta o caso; o estado atual da linha **[nao verificado]**. `app/docs/BACKLOG.md:2104,2243` · `app/docs/RELATO-ARQUIVO.md:55213` · `app/ponto/precedencia.py:45–63,379–408` · `app/ponto/services/cartorio.py:2384–2393` · `app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:91–109` |
| **Fantasma.** Código fora do mapa recebe `Tipo sem faixa: <codigo>`. Um tipo ativo fora do mapa acrescenta uma unidade ao contador, mesmo com zero lançamentos. | Exercitar código ativo desconhecido e código bruto legado sem cadastro; verificar diagnóstico na borda e que a próxima pessoa ou dia elegível segue. Matar default, recusa sem código, contador por lançamentos e captura que transforma recusa em `trabalho`. O `test_05` cria o tipo e a ausência diretamente pelo ORM. O corte MANHA-1211 pede prova pela porta, além do caso separado de legado já gravado. `app/docs/PROMPTS.md:2126,2136` · `app/docs/RELATO-ARQUIVO.md:46642,46650,46662` · `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–64` · `app/escala/services/semana_do_posto.py:168–179` |
| **Feriado só no pagamento.** Em plantão previsto, sozinho conserva `trabalho`; com `folga` lançada, a folga vence. Com feriado efetivo, o feriado entra na disputa. | Fixar `feriado_so_no_pagamento`, código, faixa e decisão do filtro no controle de trabalho. Matar a inclusão de todo feriado em `presentes` e a regra baseada só na flag `trabalha_em_feriado`. `app/ponto/precedencia.py:369–387` · `app/ponto/tests/test_a2_precedencia.py:304–326` · `x_decide_b.md:10–14` |
| **Falta em folga e em jornada.** Com `False`, a falta perde efeito naquele dia. Em jornada, a falta válida segue como `falta` na faixa `atestado`. `None` conserva o tratamento vigente. | Usar o mesmo lançamento aprovado em dias `False` e `True`, mais controle `None`. Fixar a resposta publicada, o D4 ao vivo e o filtro de revisão. Matar `if not previsto`, a exclusão global de `falta` e a cura só no veto de criação. `app/docs/LEIS.md:123` · `app/ponto/precedencia.py:357–408,529–543` · `app/ponto/status_dia.py:308–319` · `app/ponto/tests/test_o198_falta_em_dia_sem_jornada.py:100–150,218–226` |
| **Cobertura parcial.** A faixa do dia pode ser `atestado`, com cobrança nos marcos que sobram fora do intervalo. | Usar, por exemplo, cobertura de 19h30 a 23h e marco faltante na madrugada. Fixar intervalo, previsão e cobrança do restante. Matar a dispensa integral por faixa, o uso de `parcial=True` como cobertura automática e a troca do tipo da grade para `trabalho` para recuperar a cobrança. `app/ponto/turnos.py:2682–2699` · `app/escala/utils.py:1346–1363` · `app/ponto/tests/test_cobparc_v4_procedentes.py:102–131,234–240,263–292` |

## 6. Sonda de leitura

O censo conta **dia-colaborador distinto por código, empresa e competência**, com lançamentos não rejeitados. Ele também mostra incidência de passivos inativos ou sem cadastro. Para B, o script reinspeciona as competências indicadas no anexo, repete o contrafactual pelo juiz real e acusa divergência se a foto atual já não reproduzir os sete. `app/ponto/precedencia.py:273–279,379–416` · `app/folha/export.py:47–70` · `x_medida_b.txt:133–156`

A lavra grava os minutos de falta, os minutos previstos, os carimbos de versão e o evento de origem. O zero de previsto pode vir da inicialização da linha sem entrada no mapa de previsto. Um `retrato` pode substituir essa coluna, e a apuração de furo pode avançar `lavrado_em`. A linha também não guarda os PKs que entraram no rateio. Por isso a saída traz o **previsto gravado**, o **previsto atual** e os **PKs que entram no rateio reexecutado hoje**, com as datas de criação, aprovação e atualização. A composição e a previsão histórica que não puderem ser provadas ficam **[nao verificado]**, mesmo quando o total atual coincide. `app/ponto/models.py:346–383,823–827` · `app/ponto/services/dia_pago.py:189–195,305–323,497–529,702–712` · `app/ponto/services/fechamento.py:1132–1138,1424–1461`

Para executar, passe o bloco pela entrada padrão de `python -B manage.py shell`, já no contexto do tenant leitor `juliani`. A transação exige PostgreSQL, usa uma única foto somente leitura e reporta erros de SQL mesmo quando um leitor os captura. Execução contra produção **[nao verificado]**. `app/manage.py:6–13` · `app/ponto/catalogo/ausencias.py:240–282` · `app/ponto/precedencia.py:365–368`

```python
import json
import logging
import os
import signal
import sys
from collections import defaultdict
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import Q

from colaboradores.models import Colaborador, Empresa
from escala.utils import minutos_previstos_do_dia
from folha import export
from ponto import precedencia as p
from ponto.catalogo import ausencias as cat
from ponto.models import Ausencia, DiaPago, FechamentoMensal, TipoAusencia

ANO = 2026
MESES = (8, 9, 10, 11, 12)
NV = "[nao verificado]"
# x_medida_b.txt:133–154. Controles por empresa: 3 e 4 dias.
B = {2: {474: 11, 1052: 12}, 3: {137: 11, 502: 9, 515: 9}}
ESPERADOS = {2: 3, 3: 4}
falhas = []


class FalhaDaSonda(Exception):
    pass


def emitir(registro, **dados):
    print(json.dumps({"registro": registro, **dados}, ensure_ascii=False, default=str),
          flush=True)


def prazo(*_):
    emitir("fim", completa=0, falha="prazo")
    raise SystemExit(124)


def falha(etapa, exc=None, **chave):
    falhas.append(etapa)
    emitir("falha", etapa=etapa, erro=type(exc).__name__ if exc else None, **chave)


def consultar(etapa, fn, **chave):
    erros_sql = []

    def vigiar_sql(execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except Exception as exc:
            erros_sql.append(exc)
            raise

    try:
        with connection.execute_wrapper(vigiar_sql), transaction.atomic():
            dado = fn()
            if erros_sql:
                raise erros_sql[0]
            return dado
    except Exception as exc:
        falha(etapa, erros_sql[0] if erros_sql else exc, **chave)
        return None


def catalogo():
    # app/ponto/models.py:580–611; app/ponto/catalogo/ausencias.py:240–282.
    cadastro = dict((codigo, (ativo, efeito)) for codigo, ativo, efeito in
                    TipoAusencia.objects.values_list("codigo", "ativo", "efeito"))
    if not any(ativo for ativo, _ in c

[truncado em 20000 de 30279 caracteres]

## 12/12 20:59 · sessao 732d85c6df6e · EV-NA-BRECHA-1611 · leitura · origem=Code

RESUMO: achado | proximo: medir soma x desenho na frota e encaminhar os casos aos donos vigentes | onde: app/docs/BACKLOG.md:831

A **EV-NA-BRECHA-1611** segue na ordem de trabalho. A entrada de obra ainda pede duas provas para o resíduo de produto: alcance por colaborador e eventual erro no TXT já exportado. O corte de 11/12 já dá destino ao resíduo do instrumento: a **ORACULO-E6-43-DEFEITOS** foi encerrada, e a retirada do E6 e do R1 ficou com **APOSENTA-ORACULO-1112-1645**. O código antigo continua presente na cópia. `CLAUDE.md:225–230` · `app/docs/BACKLOG.md:831,2001,2886–2887` · `app/docs/PROMPTS.md:3765` · `app/core/placar_estrutural.py:126`

### Já faz? Quanto afeta? Cabe na origem? Destino

| Item | Leitura da cópia e dos anexos | Origem e destino |
|---|---|---|
| **SISTEMA 2 · col922** | **Soma:** `montar_dias` chama `_realizado_do_dia_tela`, que usa `turnos_do_colab` e `realizado_do_dia` com o vínculo e o intervalo do dia. **Desenho:** `montar_dias` alimenta `montar_realizado_grade` com a grade da célula ou do builder, e o template imprime `realizado_grade`. Os caminhos continuam distintos. O laudo antigo registra **1 colab, 2 dias**, 01/11 (`1382 × 481`) e 04/11 (`676 × 458`), e uma varredura incompleta de **38/7.990** dias na comp. 10 e **39/6.858** na 11, com três erros de correspondência. Em 06/12, R77 confirma `1382 × 68` em 01/11, sendo **68 o piso E6**. O desenho atual, 04/11 e o número de colabs afetados na frota ficam [nao verificado]. `app/ponto/services/espelho.py:253–280,494–504,530–538,615–619,681–699,808` · `app/escala/utils.py:1178` · `app/templates/ponto/espelho.html:244` · `app/docs/RELATO-ARQUIVO.md:45318` · `c11_s.r:53` | **Complemento de MOTOR-LE-O-TURNO**, encaminhamento posterior ao de **O54/E3-geometria** do R77. Se a sonda localizar a perda exclusivamente na projeção da grade ou da ata, O54/E3 recebe esse ponto de leitura. Validação de cadastro só cabe se o vínculo do dia estiver errado. Um aviso pode esclarecer qual valor se vê, mas o caso de um par válido omitido pede correção na origem da omissão. `app/docs/RELATO.md:876,6518` · `app/docs/BACKLOG.md:1510,2525` · `app/docs/LEIS.md:60,124` · `r1_dono_20261204.txt:77` |
| **12 SEM NOME** | São **12 dias do V0**. O registro antigo cita seis vãos internos, quatro casos de batida fora do turno, col868 como candidata a CADASTRO, col516 23/10 e col884 08/11. O envelope de i2 falhou para col130, col220, col868, col516 e col884. Em 04/12, **R1-SEM-DONO-2611** deu encaminhamento aos **65/65** dias daquele recorte. Há destinos recuperáveis por chave: **col516 23/10 → MOTOR-LE-O-TURNO**, **col884 08/11 → O73**, **col130 29/10 e col220 10/11 → investigação histórica do E6**. A chave de col868, o cruzamento integral dos 12 com os 65, a contagem de colabs dos 12 e a cura por chave ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45318,45487–45489` · `app/docs/BACKLOG.md:843` · `app/docs/RELATO.md:876,4613` · `r1_dono_20261204.txt:53,57,70,74` | **Fechar o encaminhamento das chaves já atribuídas** e usar os destinos abaixo para o E6 aposentado. Para as chaves restantes, o juiz L-099 decide: CADASTRO confirmado vai à origem do vínculo e à lista do DP, BATIDA confirmada vai à lista, ESTRUTURA reproduzida vai à obra dona. O rótulo histórico de col868 fica como hipótese. `app/docs/LEIS.md:124` · `app/ponto/management/commands/e6_oraculo.py:182–195` · `app/docs/PROMPTS.md:3765` |
| **Placar R1** | **O achado continua no código.** O número e a prova são de **24/11**. `_medido_em` usa a maior data do nome dos arquivos, e `veredito` usa essa data para a cadência de sete dias. Com o arquivo de 04/12, a regra dá verde em 06/12, embora a tabela ainda publique o número de 24/11. A saída efetivamente publicada fica [nao verificado]. A medida de 06/12 registrou **355 dias-colab divergentes na comp. 11**, dos quais 37 ESTRUTURA, e **150 na 12 parcial**, dos quais 17 ESTRUTURA. São números da medição, não uma contagem de pessoas afetadas pelo rótulo. `app/core/placar_estrutural.py:126–135,661–698` · `bin/gerar_estado.py:32–58,106–121` · `c11_s.r:9–19` · `c12_s.r:11–21` | **Complemento de APOSENTA-ORACULO-1112-1645**. REMEDE-R1-0612 já entregou a medida e o diagnóstico. A retirada do R1 resolve o problema no publicador. Cadastro de escala não incide aqui. `app/docs/BACKLOG.md:2365,2887` · `app/docs/RELATO.md:3027–3029` · `app/docs/PROMPTS.md:3765` |
| **E4 · rótulo** | **A pílula da lista já lê o desenho**, via `desenho_do_turno` → `rotulo_do_desenho`, com RED em O74. No wizard, a pílula usa o nome canônico e as linhas 56 e 61 ainda mostram `tipo_base` como base canônica. Existe, portanto, um resíduo de apresentação fora da lista. Os **37/37 templates** citados são a medição histórica do rótulo gravado. Colabs, dias e alcance atual do wizard ficam [nao verificado]. `app/templates/escala/tipos_lista.html:55` · `app/core/templatetags/hasner_filters.py:60–89` · `app/templates/escala/wizard_tipo_escala.html:55–61` · `app/escala/servico_jornada.py:167–182` · `app/escala/tests/test_o74_pilula_le_desenho.py:59` | **Fechar a pílula da lista como O74**. Para o wizard, **aviso simples** na própria prévia, com o desenho vindo de `rotulo_do_desenho` e a base identificada como campo de cadastro. O caso de aceite é o plantão contínuo que cruza a meia-noite com base gravada `turno_partido`. A prévia deve mostrar a geometria contínua. `app/docs/BACKLOG.md:1549` · `app/escala/servico_jornada.py:167–197` · `app/escala/tests/test_o74_pilula_le_desenho.py:37,59` |
| **R51 · col114, 08/11** | **1 colab, 1 dia**, comp. 11. Espelho **439**, piso **429**, teto **499**. Os descontos implícitos frente ao teto são **60** e **70 min**. O `−10` impresso é arredondado depois da classificação. A cópia soma pausas reconhecidas pelo turno ou, no outro ramo, desconta a janela fixa declarada. Qual ramo produziu os 439 fica [nao verificado]. `c11_s.r:27` · `r1_dono_20261204.txt:51` · `app/ponto/turnos.py:739–754` · `app/ponto/management/commands/e6_oraculo.py:362–372,401` | **Complemento de O73 / R1-RESIDUO-DO-INTERVALO**, conforme DONO-DOS-6. Validar cadastro só resolve se a janela do vínculo estiver errada. Se o cadastro estiver certo, o ponto a conferir é o papel das marcas e a origem do desconto. `app/docs/RELATO.md:876` · `app/docs/PROMPTS.md:1110` · `app/ponto/services/espelho.py:272–280` |
| **R74 · col884, 08/11** | **1 colab, 1 dia**, comp. 11. Espelho **679**, piso **699**, teto **739**, dia `rejeitado`. Os descontos implícitos são **60** e **40 min**. A marca fora do turno é hipótese histórica. O papel das quatro marcas, o desconto aplicado e eventual impacto em rubrica ficam [nao verificado]. `c11_s.r:50` · `r1_dono_20261204.txt:74` · `app/ponto/turnos.py:739–754` | **Complemento de O73 / R1-RESIDUO-DO-INTERVALO**. Lista ao DP se a leitura do dia confirmar CADASTRO ou BATIDA. O estado `rejeitado`, por si, não identifica a origem dos minutos. `app/docs/RELATO.md:876` · `app/docs/LEIS.md:124` · `app/ponto/management/commands/e6_oraculo.py:401–404` |
| **R32 · col746, 24/09** | **1 colab, 1 dia**, comp. 10. A solução da **O65** existe no pareador de produto: o papel vem da ata quando ela responde. A fixture `E/E/S/S` registra os papéis internos e sela a estabilidade da relavra. O E6 legado ainda soma marcas consecutivas pela posição. O replay do piso **193** e o valor atual desse dia ficam [nao verificado]. `r1_dono_20261204.txt:32` · `app/ponto/turnos.py:1384–1393,1910–1912` · `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:319–344` · `app/ponto/calculador/nucleo.py:240–251` | **Fechar a correção do pareamento no E6** pelo corte de aposentadoria. A fixture da O65 já dá o ponto de partida para um caso do motor real, com o resultado escrito pela L-087. A repetição dos tipos gravados não pede trava de cadastro. `app/docs/PROMPTS.md:3765` · `app/docs/LEIS.md:121` |
| **R47–48 · col112, 21–22/10** | **1 colab, 2 dias**, comp. 11. Espelho/piso **546/838** e **541/835** em 06/12. O pareamento posicional continua no E6. O nexo das duas chaves com esse ramo e os minutos corretos pela regra ficam [nao verificado]. `r1_dono_20261204.txt:47–48` · `c11_s.r:23–24` · `app/ponto/calculador/nucleo.py:240–251` | **Complemento do censo de APOSENTA-ORACULO** como casos candidatos. Se a sonda provar erro no par ou no dia do produto, encaminhar à **PAR-PELO-TURNO / MOTOR-LE-O-TURNO**, conforme o sítio. Os totais disponíveis não sustentam validação de cadastro. `app/docs/PROMPTS.md:3765` · `app/docs/BACKLOG.md:2001,2525` · `app/docs/LEIS.md:119,121,124` |
| **R63–64 · col252, 18–19/11** | **1 colab, 2 dias**, comp. 11. Espelho/piso/teto **550/596/610** e **554/599/613**. A família medida de col252 tem **23 dias distintos** nos anexos: 8 na comp. 10, 7 na 11, incluindo R63–64, e 8 na 12 parcial. O produto tem ramo para a janela fixa e piso de 15 min para pausa reconhecida no realizado. O E6 soma os pares adjacentes. Marcas, janela e ramo exato dessas duas chaves ficam [nao verificado]. `r1_dono_20261204.txt:14–21,58–64` · `c11_s.r:34–40` · `c12_s.r:28–35` · `app/ponto/turnos.py:482,739–754` · `app/ponto/calculador/nucleo.py:240–251` | **Fechar a correção no E6**. Se houver erro de produto comprovado na dedução ou na indenização, **complemento de INTERVALO-PRE-ASSINALADO-CONTRATO**. Se a sonda provar cadastro vigente abaixo do mínimo, cabe a validação de `TipoEscala` e a lista única ao DP já previstas em **INTERVALO-ABAIXO-DO-MINIMO-1112-0912**. A assinatura numérica sozinha não prova esse cadastro. `app/docs/PROMPTS.md:3757,3765` · `app/docs/BACKLOG.md:2885,2930` · `app/docs/LEIS.md:80,82,124` |

O **65/65 de 04/12** mede encaminhamentos. O **54 de 06/12** mede dias ESTRUTURA das comps. 11 e 12 parcial. Dos sete que o segundo anexo deixa sem dona na comp. 11, o primeiro permite recuperar os encaminhamentos históricos de R47–48, R52–53, R57, R73 e R81. Os oito da comp. 12 continuam com dona nominal [nao verificado]. Nenhuma dessas contagens identifica por si o conjunto original dos 12. `app/docs/RELATO.md:3027–3029,4613` · `r1_dono_20261204.txt:47–48,52–53,57,73,81` · `c12_s.r:24–26,36–40` · `app/docs/RELATO-ARQUIVO.md:45489`

### Sondas de produção, somente leitura

- **Soma × desenho e efeito no TXT.** Por empresa e comp. 10/11, usar `janela_fechamento` e chamar `espelho_do_colab` com a mesma janela e o mesmo instante do pedido. Começar por col922 em 01 e 04/11 e varrer a frota. Confrontar as pontas dos turnos de `turnos_do_colab` que entram em `realizado_do_dia` com as marcas e sobras que `montar_dias` entrega à tela. Contar chaves empresa–colab–dia e colabs distintos com par fechado contribuinte ausente do desenho. Separar os casos sem identidade suficiente para casar as marcas. Para efeito financeiro, usar `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, calcular_devido=True)` e `montar_linhas_export` com os objetos em memória. Confrontar por colab e rubrica com o `conteudo` da exportação vigente obtida por `competencia_entregue(..., registro=True)`. Contagem atual e dinheiro errado já exportado [nao verificado]. `app/ponto/janelas.py:66` · `app/ponto/services/espelho.py:683–699,777–808,1237,1368–1370` · `app/ponto/turnos.py:690–754,1864` · `app/ponto/services/fechamento.py:627–650` · `app/folha/export.py:661,795–809` · `app/folha/models.py:86`
- **12 SEM NOME, R51, R74, R32, R47–48 e R63–64.** Reunir as chaves nominais recuperáveis e rodar `batidas_apuraveis`, `papel_por_minuto_da_ata`, `turnos_do_colab`, `vinculo_do_dia`, `intervalos_do_turno` e `realizado_do_dia` na mesma janela. Por chave, devolver papel e dia de cada marca, par fechado, minutos de pausa reconhecida, `janela_descontada` e fonte dos minutos de tela por `minutos_do_espelho`. Para reproduzir a classificação histórica enquanto o comando existir, chamar `InsumosDoDono.dono(data)` com o espelho da mesma janela e guardar o carimbo de corte de `minutos_do_oraculo`. Contar colabs e dias distintos por causa confirmada. Onde faltar a chave V0 ou a foto de origem, manter [nao verificado]. `app/ponto/turnos.py:485,690–778,1562,1864,3001` · `app/escala/alimentacao.py:240` · `app/ponto/management/commands/e6_oraculo.py:128–154,182–195,242–269` · `app/ponto/calculador/nucleo.py:219–251`
- **R1 e E4.** Para o R1, renderizar em memória `bin/gerar_estado.py::_placar_estrutural` com a fonte disponível no publicador e confrontar `numero`, `prova`, `medido em` e `veredito` na mesma linha. A unidade é a publicação. Para E4, ler os tipos usados por `vinculo_do_dia`, chamar `rotulo_do_desenho` e renderizar os dois ramos do wizard para os mesmos tipos. Contar templates divergentes e colabs/dias ligados a eles nas comps. 10/11. A quantidade de pessoas que viu o wizard fica [nao verificado]. `bin/gerar_estado.py:32–61,106–121` · `app/core/placar_estrutural.py:683–698` · `app/escala/alimentacao.py:240` · `app/escala/servico_jornada.py:167` · `app/templates/escala/wizard_tipo_escala.html:53–61`

### Menor fatia, se a medição confirmar resíduo estrutural

**Soma × desenho:** usar a obra dona já registrada. Escrever antes do código um dia com vínculo válido, entrada **08:00**, pausa fechada **12:00–13:00** e saída **17:00**. Pela regra, são **480 minutos realizados**, e o desenho mostra as quatro pontas com os papéis julgados. O RED de integração chama `espelho_do_colab` e falha se os 480 aparecerem com uma ponta contribuinte omitida. Um controle mantém uma órfã visível sem somá-la. O replay nominal de col922 exige as batidas, a ata e o vínculo do dia [nao verificado]. Se o par sair errado do juiz, o sítio é `turnos_do_colab`/`parear_turnos`. Se sair certo e se perder na projeção, o sítio é `grade_da_celula`/`montar_dias`, com o template lendo a resposta. `CLAUDE.md:14–16,22–23,39–45` · `app/docs/LEIS.md:82,121,138,159` · `app/ponto/turnos.py:690–754,1177,1864` · `app/escala/services/leitor_celula.py:487` · `app/ponto/services/espelho.py:530–538,683–699`

O **PREPARA** consta como fechado no arquivo histórico e houve despacho explícito para seguir sem esperá-lo. O pré-requisito de pouso é **PAR-PELO-TURNO**, seguido de **INTERVALO-PRE-ASSINALADO-CONTRATO** para a fatia de pausa. Para liquidar E6/R1 vale a dependência própria de **PAR + INTERVALO + TOLERÂNCIA**. A ordem de 12/12 ainda põe o pouso da PAR no topo. Com o alcance atual e o TXT por verificar, a entrada fica em **medida e complementos**, sem abertura de obra autônoma. `app/docs/RELATO-ARQUIVO.md:45370` · `app/docs/BACKLOG.md:1996,2001,2885,2887` · `app/docs/RELATO.md:2184,3682` · `CLAUDE.md:225–230`

**Lei:** nenhuma lacuna ficou demonstrada. L-087 decide o papel quando a ata responde, e a ata das chaves em dúvida falta no recorte. L-032 trata da pausa declarada e do envelope, L-031 complemento trata da supressão de pausa reconhecida, e L-115 exige uma pausa fechada antes da última marca. Os totais de R51/R74/R63–64 não mostram essas premissas. L-084 classifica incompatibilidade com os marcos, L-085 atribui o dia de início, e L-099 dá destino depois de identificada a causa. Nenhuma delas identifica, a partir dos totais, qual marca foi pausa, órfã ou ponta do turno. `app/docs/LEIS.md:80,82,118–121,124,158–159` · `c11_s.r:27,39–40,50` · `CLAUDE.md:191–195`

A leitura foi feita na pasta indicada pelo hash. A cópia veio sem metadados Git, de modo que a identidade do commit por `git rev-parse`, o deploy e o replay de produção ficam [nao verificado]. [nao verificado]

## 12/12 20:56 · sessao 8d1416f90faf · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: autorizar a atualização dos selos afetados | onde: app/ponto/tests/test_ramo2b_c2u_escopo.py:73

Parei na cerca de arquivos do brief. A única alteração foi o registro em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-205123/app/r.md:3).

| Bloqueio | O que a cura exige |
|---|---|
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–83` | O selo fixa o SHA da classe inteira `MotorTurnoPartido`. Retirei só a valoração especial do C9 em memória. O SHA mudou e a comparação falhou. A cura exige essa retirada e a volta da apuração por vão elegível. `app/ponto/motor_calculo_v2.py:3417–3426,3494–3521` |
| `app/ponto/tests/test_par_pelo_turno_p6.py:31–55` | O teste exige **60 indenizados com `True` e 0 com `False`** para o mesmo par de 510 min sem pausa. Pela conta legada sobre esse par, o piso é 60, o gozo é zero e a indenização é **60 nas duas flags**. O controle de exclusão do C9 da HE comum pode ser preservado. `4aeabbf5:app/ponto/motor_calculo_v2.py:2077–2084,3068–3092` |

A troca do quarto valor de `intra_publicada` para somar os minutos indenizados também exige atualizar o selo estrutural de S5b. `app/ponto/calculador/alimentacao.py:628–633` · `app/ponto/tests/test_s5b_porta_unica.py:205–217`

Cura, tabela de migração dos testes, REDs D6 e patches Q1–Q10 ficaram pendentes pela cerca de escopo. Lavras em banco, bateria, DIFF de sombra e Opus final [nao verificado]. `app/r.md:16–18`

Mensagem proposta para a entrega após a cura e os REDs. `app/r.md:16–18`

```text
Restaura a apuração de intervalo da main na PAR

Aplica os gatilhos e o mínimo legados sobre os pares e o dia julgados.
Usa os minutos indenizados no limite de HE e na conferência da dobra.
Mantém a pausa real no recorte do C9 e a vigência da HE v6 em 2026-11.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=LEIS.md:79-83 e main 4aeabbf5, testemunha=pares e dia julgados e duas lavras, RED=D6 e Q1-Q10 pendentes nesta volta, quem-mais-le=calculador e porta_export, juizes novos=0, padrao=Single Source of Truth
```

_2585 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
