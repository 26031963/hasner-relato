# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 08:11** · publicado em **10/12/2026 08:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 08:11 · sessao 50cac87677ea · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: testar a cópia persistida com True, False e o mutante sem a flag | onde: app/escala/services/cadastro_tipo.py:391

## 1. Campos que `copiar_tipo` não preserva

São **32 campos concretos** contando o `id` implícito. A cópia transfere 13 valores da origem, substitui cinco e deixa 14 fora da chamada. `template_pai` é copiado, portanto a cópia fica sob o mesmo pai. `noturno` também é copiado. `TipoEscala` não declara timestamps próprios. `app/escala/models.py:24`, `app/escala/models.py:47`, `app/escala/models.py:203`, `app/escala/models.py:871`, `app/escala/migrations/0001_initial.py:19`, `app/escala/services/cadastro_tipo.py:393`, `app/escala/services/cadastro_tipo.py:402`, `app/escala/services/cadastro_tipo.py:408`.

| Campo | Classificação e resultado na cópia |
|---|---|
| `id` | Proposital. Novo registro com chave própria. `app/escala/migrations/0001_initial.py:19`, `app/escala/services/cadastro_tipo.py:393`. |
| `codigo` | Proposital. Recebe `AUTO` e o `save()` gera o código hierárquico. `app/escala/services/cadastro_tipo.py:411`, `app/escala/models.py:761`. |
| `descricao` | Proposital. Recebe `nome_novo`. `app/escala/services/cadastro_tipo.py:395`. |
| `template_nome` | Proposital. Recebe `nome_novo`. `app/escala/services/cadastro_tipo.py:394`. |
| `is_template` | Proposital. Forçado para `True`. `app/escala/services/cadastro_tipo.py:409`. |
| `editavel` | Proposital. Forçado para `True`. `app/escala/services/cadastro_tipo.py:410`. |
| `nivel` | Derivado de propósito. O `save()` recalcula pela filiação. `app/escala/models.py:155`, `app/escala/models.py:771`. |
| `intervalo_modo` | Derivado de propósito. O `save()` recalcula pelos horários fixos e por `horarios_por_dia`. A perda desse mapa pode mudar o modo na cópia. `app/escala/models.py:103`, `app/escala/models.py:790`. |
| `apelido` | Omissão nominal. Fica vazio pelo default. Intenção de limpar o apelido [nao verificado]. `app/escala/models.py:111`, `app/escala/models.py:114`. |
| `data_ancora` | Omissão de campo legado. Fica nula. A fase cíclica vem da âncora do vínculo. Intenção de omitir [nao verificado]. `app/escala/models.py:135`, `app/escala/models.py:824`. |
| `permite_hora_extra` | Omissão de configuração de alertas. Volta a `False`. `app/escala/models.py:58`, `app/escala/models.py:66`. |
| `he_extra_antes_min` | Omissão de regra de HE fixa. Volta a `0`. `app/escala/models.py:78`. |
| `he_extra_depois_min` | Omissão de regra de HE fixa. Volta a `0`. `app/escala/models.py:83`. |
| `folga_calendario_padrao` | Omissão de configuração de folga. A FK fica nula e o novo tipo perde o calendário oferecido aos novos vínculos. `app/escala/models.py:89`, `app/colaboradores/services/vinculo.py:158`. |
| `intervalo_indenizavel` | Omissão de regra de intervalo. Volta a `False` mesmo com origem `True`. `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:393`. |
| `intervalo_duracao_min` | Omissão de regra de intervalo. Volta a `60`. `app/escala/models.py:110`. |
| `ciclo_dias` | Omissão de regra de jornada. Volta a `7`. `app/escala/models.py:122`, `app/escala/models.py:125`. |
| `perfil_apuracao` | Omissão da referência de apuração. A FK fica nula. `app/escala/models.py:185`. |
| `horarios_por_dia` | Omissão de regra de jornada e intervalo. O mapa fica nulo e a cópia perde os horários específicos por dia. `app/escala/models.py:198`, `app/escala/models.py:224`. |

`blocos_ciclo` fica fora dos 32 por ser uma relação reversa. A cópia também perde esses blocos. `derivar_tipo` tem uma etapa explícita para cloná-los. O dossiê O148 já registrava as perdas do calendário padrão, dos horários por dia e da duração do intervalo. `app/escala/models.py:1524`, `app/escala/services/cadastro_tipo.py:393`, `app/escala/services/cadastro_tipo.py:441`, `app/docs/O148-COMPLEMENTO.md:22`.

## 2. Escritores fora de testes [nao verificado]

**Sim. O wizard é a outra criação ativa que deixa `False` sem perguntar**, inclusive ao criar sob pai `True`. Ele recebe horários e duração, usa ciclo e base do pai e grava o novo objeto com o default da flag. A ajuda do formulário ainda diz que deixar o horário vazio significa intrajornada indenizada. `app/escala/views_wizard.py:18`, `app/escala/views_wizard.py:108`, `app/escala/services/cadastro_tipo.py:154`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/models.py:108`, `app/templates/escala/wizard_tipo_escala.html:89`.

| Caminho | Operação e efeito na flag |
|---|---|
| View de cópia | Delega ao único `TipoEscala.objects.create` ativo encontrado. O argumento da flag está ausente. `app/escala/views.py:144`, `app/escala/services/cadastro_tipo.py:393`. |
| Wizard e chamado de folga fixa | `salvar_tipo` instancia na criação e chama `tipo.save()`. A edição pelo wizard e a aceitação da folga fixa gravam a instância existente e preservam a flag. `app/escala/views_wizard.py:102`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:309`, `app/chamados/services/limbo_folgas.py:87`, `app/chamados/services/limbo_folgas.py:92`. |
| Django admin | O `ModelAdmin` padrão expõe o booleano. O formulário permite marcar `True` e aceita a caixa desmarcada como `False`, sem exigir uma escolha explícita. O serviço salva o objeto do formulário. Renderização em execução [nao verificado]. `app/escala/admin.py:7`, `app/core/contratos_estruturais.py:344`, `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:376`. |
| Derivação automática | Carrega a origem inteira, limpa `pk` e `id`, aplica os ajustes e chama `novo.save()`. O chamador atual ajusta horários, duração ou folga e preserva a flag. `app/escala/services/cadastro_tipo.py:429`, `app/escala/services/cadastro_tipo.py:440`, `app/escala/services/escala_auto_executor.py:61`. |
| Reclassificação de base | O `save(update_fields=...)` grava apenas `tipo_base` na linha existente. `app/escala/services/cadastro_tipo.py:136`, `app/ponto/management/commands/diff_reclassificar_partido.py:255`. |
| Prévia do wizard | Segundo `TipoEscala(...)` literal encontrado. Uso em memória, sem `save()`. `app/escala/services/cadastro_tipo.py:420`, `app/escala/views_wizard.py:226`. |
| Migration | A `0018` adicionou a flag com `default=False` às linhas existentes. O levantamento estático encontrou essa alteração de esquema e nenhum `RunPython` de dados para `TipoEscala`. `app/escala/migrations/0018_escala_universal_intervalo.py:18`, `app/core/censo_escritas.py:720`. |
| Importação AEJ | O `get_or_create` legado omitia a flag. A rota atual responde HTTP 410. A sincronização externa via banco é documentada e sua escrita da flag fica [nao verificado]. `app/ponto/legacy/aej_importer.py.disabled:94`, `app/ponto/views.py:58`, `app/ponto/views.py:71`, `app/ponto/legacy/README.md:15`. |

## 3. Quem lê `INT` e quem decide a indenização

- **Tela.** `_estado_intervalo_canonico()` alimenta `nome_canonico_dropdown()` e o helper das tags `rotulo_escala` e `rotulo_escala_texto`. O helper aceita o retorno preenchido do model e reaplica a regra quando recebe `''` ou quando o objeto não tem o método. O HTML mostra o tooltip na lista de tipos, wizard e prévia, Minha Escala, ficha, agenda, vínculo e coluna Escala da tela de fechamento. Busca e seleção também leem o texto do dropdown. `app/escala/models.py:537`, `app/core/templatetags/hasner_filters.py:118`, `app/core/templatetags/hasner_filters.py:181`, `app/core/templatetags/hasner_filters.py:222`, `app/templates/escala/tipos_lista.html:49`, `app/templates/escala/wizard_tipo_escala.html:55`, `app/templates/escala/_wizard_preview.html:4`, `app/templates/escala/minha_escala.html:24`, `app/templates/colaboradores/partials/painel_colaborador.html:73`, `app/templates/colaboradores/partials/agenda_modal.html:25`, `app/templates/colaboradores/partials/painel_vinculo.html:44`, `app/templates/colaboradores/partials/_opcoes_escala.html:3`, `app/templates/ponto/_fech_linha.html:36`, `app/escala/views.py:231`.
- **Motor, PDF e folha.** O motor desta árvore calcula o suprimido pelo mínimo, pela pausa gozada e pela tolerância, sem consultar `INT` nem a flag. Plantão chama o cálculo do 12x36. `periodos_do_dia` repassa a flag como dado. O PDF lê o resumo do espelho e os valores de `INTRAJ` das rubricas diárias. O fechamento grava o total do motor e o TXT emite `intrajornada_diurna` a partir desse total. O oráculo tem conta própria em sombra. `app/ponto/motor_calculo_v2.py:925`, `app/ponto/motor_calculo_v2.py:3074`, `app/ponto/motor_calculo_v2.py:3286`, `app/ponto/motor_calculo_v2.py:3540`, `app/ponto/motor_calculo_v2.py:3831`, `app/ponto/juiz_batida.py:410`, `app/relatorios/pdf_espelho.py:237`, `app/relatorios/pdf_espelho.py:523`, `app/ponto/services/fechamento.py:1243`, `app/folha/export.py:462`, `app/folha/export.py:836`, `app/ponto/calculador/regras.py:862`, `app/ponto/services/fechamento.py:1467`.
- **Confronto com a c16.** Sim, o rótulo contradiz a c16 documentada. Um tipo `False`, das 07h às 19h e sem par fixo válido, recebe `INT` por passar de 240 minutos. A tela afirma “Intrajornada indenizada (turno direto)”, enquanto a c16 registrada no `RELATO` dá zero de indenização com `False` no ramo antigo. O inverso também mostra a diferença de critérios. Um primeiro par fixo válido produz `PAUSA` antes de consultar a flag, inclusive com `True`. O `RELATO` registra os três REDs da c18. Código da worktree c16 e laudo integral da `sonda_frota_c18` [nao verificado]. `app/escala/models.py:560`, `app/escala/models.py:574`, `app/core/templatetags/hasner_filters.py:120`, `app/docs/RELATO.md:1147`, `app/docs/RELATO.md:1149`, `app/docs/RELATO.md:1156`.
- **Juiz único.** Para **“este tipo indeniza o intervalo não batido?”**, a L-031 dá a decisão a `TipoEscala.intervalo_indenizavel`. `True` habilita apenas o suprimido e `False` significa pré-assinalado, sem indenização. Para **“quanto vale este par?”**, a autoridade registrada é `MotorBase.calcular_periodo`. Nesta árvore, a decisão da L-031 ainda carece de leitor financeiro. No confronto com a c16, há dois critérios que dão respostas diferentes ao usuário, o cadastro na apuração e a heurística na tela. A heurística tem efeito de apresentação. `app/docs/LEIS.md:79`, `app/core/juizes.py:1221`, `app/ponto/motor_calculo_v2.py:925`, `app/docs/RELATO.md:1149`, `app/core/templatetags/hasner_filters.py:118`.

## 4. REDs da cópia

Use dois originais persistidos com a mesma jornada válida, por exemplo 12x36 das 07h às 19h, duração de 60 minutos e sem par fixo. Declare a flag explicitamente em cada origem. Chame `copiar_tipo`, confirme que nasceu outro `id` e recarregue a cópia do banco para ler o booleano. O teste atual da rota verifica a criação e a filiação, sem verificar o booleano. `app/escala/tests/test_cadastro_tipo_service.py:31`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/tests/test_ui_editar_raiz.py:124`.

| Caso | Base atual | Com a cura | Mutante que remove só a passagem da flag |
|---|---|---|---|
| Origem `True`, cópia deve persistir `True`. | **RED**, persiste `False`. | Verde. | **RED**, volta a persistir `False`. `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:393`. |
| Origem `False`, cópia deve persistir `False`. | Verde. | Verde. | Verde. Este controle derruba a implementação que fixa `True`. `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:393`. |

Resultados esperados por leitura estática. Execução dos REDs e do mutante [nao verificado].

## 10/12 08:10 · sessao d25aa3ea726d · - · - · origem=Ronald (tmux)

O censo encontrou 32 campos concretos, contando o `id` implícito. `copiar_tipo` transfere 13 valores da origem, substitui cinco e deixa 14 fora da chamada. [app/escala/models.py:24,47–211] [app/escala/migrations/0001_initial.py:19] [app/escala/services/cadastro_tipo.py:391–412]

| Campo | Classificação |
|---|---|
| `id` | Identidade nova, atribuída ao inserir. `id` é `BigAutoField`. [app/escala/migrations/0001_initial.py:19] [app/escala/services/cadastro_tipo.py:393] |
| `template_nome`, `descricao` | Renomeação explícita. Ambos recebem `nome_novo`. [app/escala/models.py:48,130] [app/escala/services/cadastro_tipo.py:394–395] |
| `codigo` | Identidade nova por desenho. Recebe `AUTO` e o modelo gera o código hierárquico. [app/escala/models.py:47,761–770] [app/escala/services/cadastro_tipo.py:411] |
| `is_template`, `editavel` | Metadados definidos explicitamente como `True`. [app/escala/models.py:126,177] [app/escala/services/cadastro_tipo.py:409–410] |
| `nivel` | Metadado hierárquico recalculado com base no pai. [app/escala/models.py:155,771–775] |
| `apelido` | Rótulo nominal, fica vazio. Intenção da omissão [nao verificado]. [app/escala/models.py:111–114] [app/escala/services/cadastro_tipo.py:393–412] |
| `data_ancora` | Campo legado omitido, fica nulo. A fase do ciclo vem do vínculo. Intenção da omissão [nao verificado]. [app/escala/models.py:135–139,824–829] [app/ponto/motor_calculo_v2.py:2563–2574] |
| `intervalo_modo` | Derivação deliberada dos horários escalares e `horarios_por_dia`. Pode mudar na cópia se a pausa só existia em `horarios_por_dia`. [app/escala/models.py:103,233–241,776–794] [app/escala/services/cadastro_tipo.py:393–412] |
| `permite_hora_extra` | Omissão de configuração. Cai para `False`, reativando a sinalização de batida tardia quando a origem a dispensava. [app/escala/models.py:58–66] [app/ponto/management/commands/processar_alertas_turno.py:135] [app/escala/services/cadastro_tipo.py:393–412] |
| `he_extra_antes_min`, `he_extra_depois_min` | Omissões de jornada. Cada autorização de extra fixa volta a zero. [app/escala/models.py:78–86,324] [app/escala/services/cadastro_tipo.py:393–412] |
| `folga_calendario_padrao` | Omissão de folga. A FK fica nula e deixa de fornecer o calendário padrão para novos vínculos. [app/escala/models.py:87–93] [app/colaboradores/services/vinculo.py:152–163] [app/docs/O148-COMPLEMENTO.md:22–24] |
| `intervalo_indenizavel` | Omissão de intervalo. A autorização `True` cai para `False`. [app/escala/models.py:106–108] [app/escala/services/cadastro_tipo.py:393–412] |
| `intervalo_duracao_min` | Omissão de intervalo. A duração volta a 60. [app/escala/models.py:109–110] [app/docs/O148-COMPLEMENTO.md:22–24] |
| `ciclo_dias` | Omissão de configuração do ciclo personalizado. O tamanho volta a sete. [app/escala/models.py:122–125,503,515–519] [app/escala/services/cadastro_tipo.py:393–412] |
| `perfil_apuracao` | Omissão de configuração de apuração. A FK volta a nulo, que indica o perfil padrão no cadastro. [app/escala/models.py:185–192] [app/escala/services/cadastro_tipo.py:393–412] |
| `horarios_por_dia` | Omissão de jornada. A cópia perde os horários e pausas específicos e, na personalizada, também perde a definição dos dias de trabalho. [app/escala/models.py:198–211,326–345,862–867] [app/docs/O148-COMPLEMENTO.md:22–24] |

`template_pai` e `noturno` passam da origem para a cópia. A classe termina em `app/escala/models.py:868` e seus campos não incluem timestamps ou M2M. `blocos_ciclo` pertence à relação reversa de `TipoEscalaBloco`. `copiar_tipo` deixa esses registros na origem, enquanto `derivar_tipo` os duplica. [app/escala/services/cadastro_tipo.py:402,408,425–448] [app/escala/models.py:24,47–211,868,1515–1526]

Para o RED, usar dois tipos 12x36 válidos e persistidos com 07h–19h e flag explicitamente `True` em um e `False` no outro. Em cada caso, chamar `copiar_tipo`, recarregar a nova linha e conferir sua PK distinta e sua flag persistida. A base e o mutante que remove a passagem do campo falham somente no `True`; a cura passa nos dois casos; o controle `False` também detecta uma cura que fixe `True`. A leitura da flag evita que `INT` mascare o defeito. O teste de rota existente cobre duplicação e redirecionamento. [app/escala/models.py:108,574,608–618] [app/escala/services/cadastro_tipo.py:391–412] [app/escala/views.py:144–152] [app/escala/tests/test_ui_editar_raiz.py:124–132] [nao verificado]

O checkout lido ainda calcula indenização sem consumir a flag, no v2 e na releitura v3. Os registros da c16 descrevem a mudança no ramo antigo e a regra `False` sem indenização. O modelo e o rótulo HTML, inclusive no fechamento visual do ponto, seguem emitindo `INT` com `False` e turno direto acima de quatro horas. O PDF e a exportação consomem a rubrica calculada. [app/ponto/motor_calculo_v2.py:925–930,3068–3092,3831–3834] [app/ponto/calculador/periodo.py:307–331,768–771] [app/docs/RELATO.md:1149,1156] [app/docs/LEIS.md:79] [app/escala/models.py:554–576] [app/core/templatetags/hasner_filters.py:118–124,181–205] [app/templates/ponto/_fech_linha.html:36] [app/relatorios/pdf_espelho.py:453,533] [app/folha/porta_export.py:351] [app/folha/export.py:462]

## 10/12 08:09 · sessao 60389c659c2d · - · - · origem=Ronald (tmux)

**Outro nascimento silencioso ativo:** o wizard cria `TipoEscala` com `intervalo_indenizavel=False`, inclusive sob um pai `True`. O formulário pede horários e duração, o payload omite a flag e a porta só usa ciclo/base do pai no construtor. Na edição, a instância existente conserva a flag. O texto do wizard ainda promete “intrajornada indenizada” ao deixar o horário vazio. `app/templates/escala/wizard_tipo_escala.html:88-99`, `app/escala/views_wizard.py:18-60`, `app/escala/views_wizard.py:98-109`, `app/escala/services/cadastro_tipo.py:143-180`, `app/escala/services/cadastro_tipo.py:231-269`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/models.py:108`.

| Sítio | Operação e efeito na flag |
|---|---|
| Cópia da lista | Único `TipoEscala.objects.create` ativo encontrado. A view fornece origem e novo nome. A lista de argumentos omite a flag, o que aplica `False`. `app/escala/views.py:144-151`, `app/escala/services/cadastro_tipo.py:391-412`, `app/escala/models.py:108`. |
| Wizard | Único construtor ativo encontrado com gravação pelo próprio serviço. Usa `TipoEscala(...)` na criação e `tipo.save()` na criação/edição. `app/escala/services/cadastro_tipo.py:177-180`, `app/escala/services/cadastro_tipo.py:308-309`. |
| Django admin | `TipoEscalaAdmin` é `ModelAdmin` padrão, sem restrição da lista de campos. O booleano fica disponível no ModelForm como checkbox com valor inicial `False`, e a porta salva o objeto do formulário. Portanto permite `True`, mas aceita desmarcado sem escolha afirmativa. Renderização/POST em execução [nao verificado]. `app/escala/admin.py:7-15`, `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:376-379`. |
| Derivação automática | Carrega uma linha existente, limpa `pk`/`id`, aplica ajustes, grava e copia blocos. O chamador passa ajustes A7/A4/folga, preservando a flag. `app/escala/services/cadastro_tipo.py:425-449`, `app/escala/services/escala_auto_executor.py:61-84`, `app/escala/services/escala_auto_executor.py:101-103`. |
| Reclassificação | `save(update_fields=['tipo_base'])` na linha existente. O comando pode simular com rollback ou aplicar com commit. `app/escala/services/cadastro_tipo.py:118-139`, `app/ponto/management/commands/diff_reclassificar_partido.py:253-255`, `app/ponto/management/commands/diff_reclassificar_partido.py:274-294`. |
| Chamado de folga fixa | A view do chamado leva a `salvar_tipo` com uma instância carregada e payload da folga. Mantém a flag. `app/chamados/views.py:432`, `app/chamados/services/limbo_folgas.py:87-95`, `app/escala/services/cadastro_tipo.py:309`. |
| Prévia do wizard | Segundo construtor literal encontrado, `TipoEscala(**campos)` em memória. A view retorna o fragmento sem gravação. `app/escala/services/cadastro_tipo.py:420-422`, `app/escala/views_wizard.py:226-266`. |
| Importação AEJ | O `get_or_create` histórico omite a flag. O arquivo está desativado e a rota responde 410. Dump/psql externo é mencionado, comportamento externo [nao verificado]. `app/ponto/legacy/aej_importer.py.disabled:83-103`, `app/ponto/urls.py:9`, `app/ponto/views.py:55-72`, `app/ponto/legacy/README.md:13-17`. |
| Migration | `0018` adiciona o booleano com `default=False`, preenchendo as linhas anteriores durante a alteração de esquema. Nenhum `RunPython` de `TipoEscala`, fixture ou escritor ativo de import encontrado no recorte local. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`, `app/core/portas.py:467-478`, `app/core/censo_escritas.py:720-743`. |

O scanner AST da árvore produtiva apontou `cadastro_tipo.py:136,177,393,422,440`. A conferência manual acrescentou os `save()` de wizard e admin em `:309` e `:379`, que o scanner não atribuiu ao modelo. `app/core/censo_escritas.py:720-743`, `app/escala/services/cadastro_tipo.py:136`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:379`, `app/escala/services/cadastro_tipo.py:393`, `app/escala/services/cadastro_tipo.py:422`, `app/escala/services/cadastro_tipo.py:440`.

O teste existente da cópia pela rota verifica redirect, mesma filiação e incremento de registros. A flag fica sem asserção. `app/escala/tests/test_ui_editar_raiz.py:124-132`.

## 10/12 08:09 · sessao 52be2bcbdd60 · - · - · origem=Ronald (tmux)

**O estado `INT` é um rótulo de tela e pode afirmar indenização para um tipo `False`.** Um primeiro par de pausa válido retorna `PAUSA` antes da leitura da flag. Sem esse par, a duração bruta superior a 240 minutos basta para retornar `INT`, inclusive com `intervalo_indenizavel=False`. A tag HTML traduz `INT` no tooltip “Intrajornada indenizada (turno direto)”. Isso diverge da c16 nos casos de intervalo não batido em que `False` implica zero indenização. O RELATO registra a decisão e a alteração na worktree da c16. [`app/escala/models.py:554`]( /home/ronald/codex_ws/010f4dc4bf61c7c1df3f7ed953d62af00eacf614/app/escala/models.py:554), `app/core/templatetags/hasner_filters.py:118`, `app/docs/RELATO.md:1149`, `app/docs/RELATO.md:1156`.

- **Tela:** o estado chega às tags `rotulo_escala` e `rotulo_escala_texto` e ao texto de busca e seleção de escala. O helper da tag aceita o resultado do model quando é preenchido e reaplica a fórmula quando ele é vazio ou quando o objeto não tem o método. São consumidores a lista de tipos, wizard e prévia, Minha Escala, ficha, agenda, vínculo e a coluna Escala da tela de fechamento. `app/core/templatetags/hasner_filters.py:98`, `app/core/templatetags/hasner_filters.py:181`, `app/core/templatetags/hasner_filters.py:222`, `app/escala/models.py:537`, `app/escala/views.py:231`, `app/templates/escala/tipos_lista.html:49`, `app/templates/escala/wizard_tipo_escala.html:55`, `app/templates/escala/_wizard_preview.html:4`, `app/templates/escala/_wizard_preview.html:12`, `app/templates/escala/minha_escala.html:24`, `app/templates/colaboradores/partials/vinculo_row.html:28`, `app/templates/colaboradores/partials/agenda_modal.html:25`, `app/templates/colaboradores/partials/painel_colaborador.html:73`, `app/templates/colaboradores/partials/painel_vinculo.html:44`, `app/templates/colaboradores/partials/_opcoes_escala.html:3`, `app/templates/ponto/_fech_linha.html:36`.
- **PDF e folha:** o cartão usa o resumo do espelho e os valores das rubricas diárias para a coluna `INTRAJ`. A folha mapeia `FechamentoMensal.horas_intra_indenizada` para `intrajornada_diurna` e emite o TXT a partir desse evento. A coluna Escala no fechamento usa o rótulo visual e as rubricas usam o valor apurado. `app/relatorios/pdf_espelho.py:237`, `app/relatorios/pdf_espelho.py:453`, `app/relatorios/pdf_espelho.py:523`, `app/ponto/services/espelho.py:1342`, `app/folha/export.py:462`, `app/folha/export.py:836`, `app/ponto/services/fechamento.py:1243`, `app/templates/ponto/_fech_linha.html:34`.
- **Juiz:** a L-031 dá ao campo `TipoEscala.intervalo_indenizavel` a autoridade sobre a elegibilidade por tipo quando falta a batida. `periodos_do_dia` apenas repassa a flag. A autoridade declarada do valor é `MotorBase.calcular_periodo`. Nesta árvore o motor calcula o suprimido sem consultar a flag. A c16, registrada em outra worktree, aplica `False` como zero nos ramos citados pelo pedido, com os três REDs da c18 apontados no RELATO. Há dois critérios expostos, o rótulo visual e a elegibilidade da c16, e um juiz oficial do valor. O oráculo também calcula a rubrica, em lavratura separada da usada para pagamento. `app/docs/LEIS.md:79`, `app/ponto/juiz_batida.py:374`, `app/ponto/juiz_batida.py:410`, `app/core/juizes.py:1212`, `app/core/juizes.py:1221`, `app/ponto/motor_calculo_v2.py:925`, `app/ponto/motor_calculo_v2.py:3074`, `app/docs/RELATO.md:1147`, `app/docs/RELATO.md:1149`, `app/docs/RELATO.md:1156`, `app/ponto/calculador/regras.py:856`, `app/ponto/services/fechamento.py:1467`.

## 10/12 08:03 · sessao 4095fc02d183 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado 2 | proximo: medir a c16 na sombra por competência e conferir a origem dos False | onde: app/escala/models.py:574, app/escala/services/cadastro_tipo.py:393

As contagens vêm do raspado fornecido. A reexecução de `sonda_frota_c18.py` está [nao verificado]. Na cópia, `motor_calculo_v2.py:2124–2132` comenta o recorte de intervalos à janela efetiva. A leitura da flag pela c16 foi analisada conforme a descrição da tarefa. [app/ponto/motor_calculo_v2.py:2124](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/ponto/motor_calculo_v2.py:2124)

### (a) Vínculos vivos em `False`

| Empresa | Vínculos | Fonte |
|---|---:|---|
| 1 | 2 | Raspado (2) [nao verificado] |
| 2 | 324 | Raspado (2) [nao verificado] |
| 3 | 62 | Raspado (2) [nao verificado] |
| 4 | 17 | Raspado (2) [nao verificado] |
| **Total** | **405** | Soma do raspado (2) [nao verificado] |

O raspado (2b) informa **405 colaboradores só `False`** e **0 com ambas as flags** [nao verificado].

### (b) Teto de intrajornada indenizada gravada para colaboradores só `False`

| Recorte | Dias | Colaboradores | Horas | Fonte |
|---|---:|---:|---:|---|
| 10/2026 | [nao verificado] | 158 | 582,30 | `FechamentoMensal`, raspado (4) [nao verificado] |
| 11/2026 | [nao verificado] | 191 | 702,22 | `FechamentoMensal`, raspado (4) [nao verificado] |
| 12/2026 | [nao verificado] | 165 | 438,66 | `FechamentoMensal`, raspado (4) [nao verificado] |
| Janela de 60 dias | 3.100 | 251 | 2.612,97 | `DiaPago`, raspado (3) [nao verificado] |

As três competências somam **1.723,18 h**. Os dias por competência, o total de colaboradores distintos no trimestre, a quitação em folha e a parcela que a c16 efetivamente zeraria estão [nao verificado].

### (c) Outro leitor da flag

**Sim.** Sem pausa fixa válida, `_estado_intervalo_canonico()` pode devolver `INT` com `False` se a jornada passar de 240 minutos. O filtro de interface repete a condição e exibe “Intrajornada indenizada (turno direto)”. Com a c16 descrita, o rótulo pode indicar indenização para uma escala cujo `False` zera a indenização nos ramos afetados. A incidência em produção está [nao verificado]. [app/escala/models.py:554](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/models.py:554), [app/core/templatetags/hasner_filters.py:203](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/core/templatetags/hasner_filters.py:203), [app/core/templatetags/hasner_filters.py:120](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/core/templatetags/hasner_filters.py:120)

### (d) Indício de `False` por default

**Sim.** A migração adiciona a flag com default `False`, e `copiar_tipo()` cria a cópia sem passar a flag da origem. Assim, até uma cópia de um tipo `True` nasce `False` por esse caminho. Quantos vínculos vivos receberam o valor assim está [nao verificado]. [app/escala/migrations/0018_escala_universal_intervalo.py:18](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/migrations/0018_escala_universal_intervalo.py:18), [app/escala/models.py:108](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/models.py:108), [app/escala/services/cadastro_tipo.py:391](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/services/cadastro_tipo.py:391)

O raspado (1) traz **344 `False` e 63 `True`**. O ciclo `12x36` tem **103 `False` e 35 `True`**, `24x48` tem **2 e 2**, e `intermitente` tem **11 e 0** [nao verificado]. O recorte por `tipo_base='plantao'`, o cruzamento por ciclo com vínculos vivos e a origem de cada `False` em uso estão [nao verificado]. [app/escala/models.py:159](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/models.py:159)

## 10/12 07:55 · sessao cfd78d220183 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar o RED-CERTO e a suíte, depois encaminhar ao opus verificador | onde: ponto/tests/test_feriado_sem_limite_do_suprimido.py:327

A cura declara `intervalo_indenizavel=True` no `TipoEscala` real de cada cenário pedido. F7e e F10h também recebem `True` nas fixtures compartilhadas com os pinos. Os docstrings dos medidos pressupõem um cadastro que indeniza a supressão. Os pinos continuam cobrando o reconhecimento da pausa gozada, com os `expectedFailure` preservados. `docs/LEIS.md:79`, `ponto/tests/test_o280_bateria_da_lei.py:1632`, `:1652`, `:1673`, `:1687`, `:3868`, `:3883`, `:3895`.

### Fixtures e controles com `False`

| Caso | Fixture mudada | Controle com `False` |
|---|---|---|
| C8 comp. 10 e 11, dois pares | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:529` | Folga-feriado em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` e dois turnos em `ponto/tests/test_he_intra_dobrada.py:464` |
| C8 comp. 10 e 11, par de 7 h | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:537` | Folga-feriado com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| C8 comp. 10 e 11, par de 18 h | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:544` | Folga-feriado com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| PR1 | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:311` | Mesmas batidas na via LIMBO, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327`, e via regular com declarado zero, `:342` |
| PR2 | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:316` | Mesmas batidas e mesma via LIMBO, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| PR3 | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:323` | Folga-feriado em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` e dois turnos em `ponto/tests/test_he_intra_dobrada.py:464` |
| B-O272 e B-O272b | `D12`, `ponto/tests/test_o280_bateria_da_lei.py:2631`, `:2679` | Veto geométrico e dois turnos, `ponto/tests/test_he_intra_dobrada.py:464` |
| B-SOBRA | `D12`, `ponto/tests/test_o280_bateria_da_lei.py:2860` | Par 12x36 sem pausa, `ponto/tests/test_he_intra_dobrada.py:78` |
| F11c | `COM`, `ponto/tests/test_o280_bateria_da_lei.py:1815` | Folga-feriado promovida com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| F7e e F10h | `COM` e `N12`, `ponto/tests/test_o280_bateria_da_lei.py:3870`, `:1634` | Dois turnos em Comercial e 12x36, `ponto/tests/test_he_intra_dobrada.py:464` |
| Noturno da primeira fatia 6x1 | Tipo da fatia 6x1, `ponto/tests/test_feriado_um_juiz_porta.py:359` | Folga-feriado promovida com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| Plantões de 26 h, inclusive C4 | Tipo 24x48, `ponto/tests/test_feriado_um_juiz_porta.py:1100`, `:1109`, `:1115` | Plantão de 26 h com as batidas do C4, `ponto/tests/test_feriado_um_juiz_porta.py:1122` |
| BUG100 sem gozo | `B100-12x36`, `ponto/tests/test_bug100_intra_da_autoridade.py:132` | Pausa por duração sem batida, `ponto/tests/test_he_intra_dobrada.py:139`, e par noturno 19h–07h, `ponto/tests/test_noturno_desconta_intervalo.py:66` |
| RAMO2-B `piso_sem_previsto` | `SEM_PREVISTO_3605`, `ponto/tests/test_ramo2b_c2_base_da_he.py:351` | Mesma célula com `trabalha=None`, mesmas batidas e base de 360,5 min, `ponto/tests/test_ramo2b_c2_base_da_he.py:364` |

### RED-CERTO

Mutante para os três testes novos: em `ponto/motor_calculo_v2.py:2128`, substituir a atribuição por `sem_desconto = apurar_suprimido`. A saída de `:2132` volta a abrir a apuração do suprimido para esses cadastros `False`. A sonda em memória, com as entradas dos três casos e dependências substituídas, devolveu `(0, (), 0)` na c16 e `(None, (), 0)` no mutante. `ponto/motor_calculo_v2.py:2083`, `:2124`, `:2128`, `:2132`.

| RED novo | Motivo esperado da falha com o mutante |
|---|---|
| Folga-feriado LIMBO | O par de 540 min volta a gerar intra na apuração comercial. A asserção cobra zero no mensal e no DiaPago. `ponto/motor_calculo_v2.py:3627`, `:3640`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:333` |
| Plantão de 26 h | O plantão volta a apurar a intra do par pelo motor 12x36. A primeira rubrica cobrada é intra zero. `ponto/motor_calculo_v2.py:3162`, `:3186`, `:3933`, `ponto/tests/test_feriado_um_juiz_porta.py:1125` |
| Previsto indeterminado | A base de 360,5 min volta a abrir a apuração. O teste cobra intra zero no par e no oráculo. `ponto/motor_calculo_v2.py:3169`, `:3186`, `ponto/calculador/regras.py:858`, `ponto/tests/test_ramo2b_c2_base_da_he.py:375` |

A checagem estática compilou os cinco módulos e comparou as asserções, os docstrings e os decoradores existentes com a base. A execução integrada dos testes e do mutante pelo Django está [nao verificado]. A certificação fica com o Code e o opus verificador. `docs/PROMPTS.md:3225`, `docs/LEIS.md:147`.

LEI-AKITA: origem=ponto/motor_calculo_v2.py:2083 e :2128, testemunha=escala/servico_jornada.py:15 e escala/alimentacao.py:240 selecionam o vínculo cujo TipoEscala.intervalo_indenizavel está em escala/models.py:108, RED=ponto/tests/test_feriado_sem_limite_do_suprimido.py:327; ponto/tests/test_feriado_um_juiz_porta.py:1122; ponto/tests/test_ramo2b_c2_base_da_he.py:364; ponto/tests/test_he_intra_dobrada.py:464, quem-mais-le=ponto/motor_calculo_v2.py:3146 e :3618; ponto/calculador/alimentacao.py:173 e :522; ponto/calculador/regras.py:714 e :858; ponto/services/dia_pago.py:154; ponto/services/fechamento.py:1243; folha/porta_export.py:353, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (docs/GLOSSARIO.md:11)

### Arquivos mudados e labels exatos

**`ponto/tests/test_feriado_sem_limite_do_suprimido.py`**

- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp10Test.test_C8_RED_dois_pares_S60_os_diurnos_do_outro_par_saem_e_a_noturna_cheia_fica` (`:526`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp10Test.test_C8_RED_um_par_S60_o_insumo_e_a_noturna_cheia` (`:533`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp10Test.test_C8_RED_par_longo_com_prorrogacao_S60` (`:540`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp11Test.test_C8_RED_dois_pares_S60_os_diurnos_do_outro_par_saem_e_a_noturna_cheia_fica` (`:526`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp11Test.test_C8_RED_um_par_S60_o_insumo_e_a_noturna_cheia` (`:533`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp11Test.test_C8_RED_par_longo_com_prorrogacao_S60` (`:540`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_PR1_escala_certa_folga_feriado_sem_o_suprimido` (`:309`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_PR2_escala_errada_LIMBO_promovida_sem_o_suprimido` (`:315`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_PR3_noturna_os_diurnos_de_outro_par_saem_primeiro` (`:320`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_RED_L031_folga_feriado_LIMBO_com_flag_false_nao_indeniza` (`:327`)

**`ponto/tests/test_o280_bateria_da_lei.py`**

- `ponto.tests.test_o280_bateria_da_lei.BugsTest.test_B_O272_intervalo_fora_da_janela_nao_desconta_duas_vezes` (`:2597`)
- `ponto.tests.test_o280_bateria_da_lei.BugsTest.test_B_O272b_com_a_janela_LIGADA_o_recorte_nao_desconta_duas_vezes` (`:2638`)
- `ponto.tests.test_o280_bateria_da_lei.BugsTest.test_B_SOBRA_batida_no_raio_da_ponta_nao_vira_marco_de_intervalo` (`:2848`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F11c_promocao_ft_feriado_leva_a_parte_noturna_para_a_folha` (`:1790`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F10h_GEMEO_MEDIDO_a_cauda_do_feriado_conta_sozinha_hoje` (`:1642`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` (`:1674`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` (`:1688`)
- `ponto.tests.test_o280_bateria_da_lei.V3Familia2Test.test_v3_F7e_GEMEO_MEDIDO_a_pausa_na_borda_vira_DOIS_turnos` (`:3874`)
- `ponto.tests.test_o280_bateria_da_lei.V3Familia2Test.test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` (`:3896`)

**`ponto/tests/test_feriado_um_juiz_porta.py`**

- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_noturno_legal_da_fatia_6x1_e_lido_nas_duas_lavras` (`:355`)
- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_split_do_plantao_de_26h_e_subconjunto` (`:1109`)
- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_c4_plantao_de_21h_a_23h_tem_25h_noturnas_no_mensal_e_nas_lavras` (`:1115`)
- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_L031_plantao_na_folga_feriado_com_flag_false_nao_indeniza` (`:1122`)

**`ponto/tests/test_bug100_intra_da_autoridade.py`**

- `ponto.tests.test_bug100_intra_da_autoridade.ConservacaoTest.test_MORDE_quem_nao_gozou_intervalo_NENHUM_segue_indenizado` (`:128`)

**`ponto/tests/test_ramo2b_c2_base_da_he.py`**

- `ponto.tests.test_ramo2b_c2_base_da_he.Ramo2bC2BaseDaHeTest.test_RED_piso_sem_previsto_le_a_base_bruta_da_he` (`:343`)
- `ponto.tests.test_ramo2b_c2_base_da_he.Ramo2bC2BaseDaHeTest.test_RED_L031_previsto_indeterminado_com_flag_false_nao_indeniza` (`:364`)

## 10/12 07:48 · sessao 576d2b5b6a5a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code confere suite, RED e mutantes e encaminha ao opus | onde: app/api/views.py:1927

LEI-AKITA: origem=app/api/views.py:1927, app/ponto/views.py:1666, app/chamados/services/passivo_validado.py:118 e :386, testemunha=dia_do_fato app/chamados/juizes.py:90, _k6_que_barra app/chamados/services/materializacao.py:895, dia_do_turno_da_batida app/ponto/turnos.py:2985, RED=app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106 e app/chamados/tests/test_dia_batida_c1.py:146 e :164, quem-mais-le=censo abaixo, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

**RED-CERTO.** Os três testes novos passaram na cópia. Na base `ca8c1116b813ba7f51a029ef8f667b0f933adbb4`, deram quatro `FAIL`, dois deles no teste da PWA. Cada mutante foi aplicado isoladamente em memória e reproduziu as falhas do seu item.

| Item | `FAIL` na base e no mutante | Trecho restaurado pelo mutante |
|---|---|---|
| 1 | A PWA vinculou o chamado avulso `#3` em vez da cobrança `#1` e respondeu `200` quando havia duas cobranças, com `400` esperado. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106` | Busca por `contexto_json__data_turno` ou `criado_em__date`, módulos fixos e `.first()`. `app/api/views.py:1927` |
| 2 | `erros` veio vazio para a metade de intervalo sem `data_evento`. O juiz devolveu `bloqueada_sem_dia_do_fato` e o motivo da recusa. `app/chamados/tests/test_dia_batida_c1.py:146` | Guarda `exportada and p.data_evento is not None and k6_consulta_a_pergunta(p)`. `app/chamados/services/passivo_validado.py:386` |
| 4 | O lote agrupou a saída da madrugada em `21/11`. O juiz atribuiu a saída ao turno de `20/11`. `app/chamados/tests/test_dia_batida_c1.py:164` | `timezone.localdate(ts)` no ramo sem batida de origem. `app/chamados/services/passivo_validado.py:118` |

A PWA usa o serviço extraído do web e aceita uma cobrança única sem célula quando `dia_do_fato` responde. O formulário web sem PK exige célula. No passivo, o lote reapresenta o instante e o tipo vindos do classificador. Se o juiz devolver `None`, a pergunta recebe `DATA_EM_DISPUTA`. `app/ponto/services/justificativa.py:16`, `app/ponto/views.py:1666`, `app/chamados/services/vigia_carimbo.py:65`, `app/chamados/services/passivo_validado.py:105`

**Censo quem-mais-le**

- `processar_alertas_turno` usa a chave de data no cria-ou-pega e entrega o chamado à justificativa automática. O mesmo comando busca por data para resolver chamados de turno. São o emissor e o fechamento automático, fora dos POSTs. `app/ponto/management/commands/processar_alertas_turno.py:153`, `:316`, `:335`, `:392`
- `_cascata_do_turno` consulta `data_turno` e `criado_em__date` para fechar chamados na materialização retroativa do DP. `processar_alertas_avancados` e `emitir_turno_aberto_retroativo` também buscam chamados por data para escalonamento ou emissão. Esses atos ficaram fora da cura. `app/ponto/services/justificativa.py:71`, `:547`, `app/ponto/management/commands/processar_alertas_avancados.py:100`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:120`
- A busca `cobranca_viva_do_dia` já lê `dia_do_fato` para o ciclo do chamado. A validação e a materialização já chamam `_k6_que_barra`. Os leitores de BUG-PAR-103 e de estoque leem `competencia_do_fato` para a devolução, o veto de estoque ou a listagem. A montagem paralela da guarda de plantio encontrada foi a de `reparar`. `app/chamados/juizes.py:2445`, `app/chamados/services/validacao.py:235`, `:377`, `:440`, `app/chamados/services/materializacao.py:351`, `:938`, `app/chamados/management/commands/bug_par_103.py:59`, `:76`, `:122`, `app/chamados/management/commands/estoque_ato_x_coluna.py:37`, `app/chamados/models.py:5272`

**Arquivos mudados.** `app/api/views.py:1927`, `app/ponto/views.py:1666`, `app/ponto/services/justificativa.py:16`, `app/chamados/services/passivo_validado.py:105`, `app/chamados/services/vigia_carimbo.py:65`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106`, `app/chamados/tests/test_dia_batida_c1.py:44`, `app/ponto/tests/test_cadastro_futuro_c5e.py:213`, `app/ponto/tests/test_dia_batida_leitores_c10.py:49`, `app/ponto/tests/test_justificativa_celula_c14.py:27`, `app/ponto/tests/test_justificativa_entrada_c13.py:102`.

**Execução local.** 77 testes nos módulos tocados e 29 regressões adicionais passaram sem banco. Suite inteira, integração com banco e incidência em produção `[nao verificado]`. A certificação segue com Code e opus. `app/docs/LEIS.md:147`

## 10/12 07:48 · sessao 5016e3c51173 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: decidir o destino dos gemeos medidos F7e e F10h | onde: ponto/tests/test_o280_bateria_da_lei.py:3885

- **F7e** exige 60 min de indenização apesar de 30 min de descanso gozado. A regra do caso pede 30 min de indenização. [Asserção F7e](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_o280_bateria_da_lei.py:3885) · [L-031](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/LEIS.md:79)
- **F10h** exige 60 min de indenização e 600 min em dobra apesar de 60 min de descanso gozado. A regra pede zero de intra e 660 min em dobra. O `expectedFailure` permanece porque o sucesso inesperado veio do `False` da fixture, enquanto o reconhecimento da pausa segue em obra própria. [Asserção F10h](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_o280_bateria_da_lei.py:1662) · [Corte da obra](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/BACKLOG.md:2116)

O **mutante isolado** troca o valor de `sem_desconto` por `apurar_suprimido`. Em memória, a troca fez os três cenários com `False` voltarem ao retorno da c15. O RED integrado e o resultado dos seis módulos estão **[nao verificado]**. O runner parou no import de `django.core`. [Mutante](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2128) · [Ponto de falha do runner](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/manage.py:11)

Apliquei a parada do brief antes de alterar código, fixtures ou asserções. O único arquivo criado foi o [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/intervalo-pre-assinalado-contrato/r.md:1), com a tabela por falha e a linha LEI-AKITA. [nao verificado]

## 10/12 07:22 · sessao e20d14700ba8 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei os itens 1 e 4. O 12x36 e o Comercial leem `TipoEscala.intervalo_indenizavel` no vínculo do dia, no mesmo ponto. Com `False`, o par longo sem pausa batida recebe zero de indenização mesmo sob veto da L-084 ou com dois turnos no dia. O calculador lê esse zero no carimbo. Removi o `except AttributeError` e deixei a flag explícita no dublê. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2124) · [Leitor do carimbo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/calculador/alimentacao.py:172) · [Dublê](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:511)

No ensaio isolado com dublês do Django, os quatro subcasos `False` falharam antes da cura com `60 != 0`. Após a cura, passaram os oito subcasos, com 60 minutos nos controles `True`. O mutante em memória substituiu `vinculo.tipo_escala.intervalo_indenizavel is not False` por `True` e reproduziu as quatro falhas. O mutante inverso fez os quatro controles falharem com `0 != 60`. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:464) · [Relato](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1) [nao verificado]

As suítes `ponto.tests.test_he_intra_dobrada` e `ponto.tests.test_o280_bateria_da_lei` pararam antes da coleta por falta de `django.core`. C9, DIFF da competência 11, reversão e certificação pelo Code e pelo opus seguem [nao verificado]. [Entrada do runner](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/manage.py:11)

LEI-AKITA: origem=app/escala/models.py:108, testemunha=app/ponto/tests/test_he_intra_dobrada.py:464, RED=app/ponto/tests/test_he_intra_dobrada.py:492, quem-mais-le=app/ponto/motor_calculo_v2.py:3146 e app/ponto/motor_calculo_v2.py:3618 + app/ponto/juiz_batida.py:419 + app/escala/models.py:574 + carimbo em app/ponto/calculador/alimentacao.py:172, juizes novos=0, padrao=fonte unica

## 10/12 07:09 · sessao ff4eab9cec3d · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

Corrigi a corrida no harness CDP compartilhado. Na base, a pausa do GET da recarga fazia o driver parar de registrar o loader do documento antigo. Um favicon pausado nessa janela, sem `networkId`, ficava sem loader. Quando o Chromium rejeitava o `fulfill` com `Invalid InterceptionId.`, o harness mantinha a rejeição até o prazo e a publicava como falha. A correção registra o loader para esse favicon e exige a troca confirmada do documento para descartar a rejeição. A ordem exata dos eventos na inteira está [nao verificado]. [Driver CDP](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/core/tests/smoke_feriado_chromium.js:192)

- **RED do favicon.** Em V8 com APIs do Node simuladas, o HEAD falhou com `loaderId=?` e a cura devolveu a medição nova. O mutante que restaura `!recarga && noDocumentoPrincipal` falhou no mesmo assert. [Teste do favicon](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/core/tests/test_smoke_chromium_interceptacao.py:195) [nao verificado]
- **Erro no GET principal.** O teste passou na base e na cura, exigindo `pronto: false` e o motivo exato do GET. O mutante que marca o GET rejeitado como aceito publicou `pronto: true` e falhou no assert. [Teste do GET](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/core/tests/test_smoke_chromium_interceptacao.py:198) [nao verificado]

Passaram 84 testes Python da porta de processos e do selo. A execução nativa dos testes CDP e dos smokes de clique ficou [nao verificado] pela falta de Node, Chromium e `django.contrib`. O commit ficou pendente pela proibição de `git commit` nas regras da volta. A linha `LEI-AKITA` fecha o relatório. [r.md](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/r.md:1) [nao verificado]

## 10/12 07:01 · sessao 4ee3b2e3503e · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

C22 entregue na wt com os itens 2, 3 e 4 do `final_c4`. O resumo e a linha `LEI-AKITA` estão no [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:1).

- **Item 2.** O comando aceita `--vinculo` repetido, registra e conta `UniversoMudouSobATrava` e segue para o próximo vínculo. O RED falhou na base e passou com a cura. Os mutantes que deixam a recusa escapar, capturam `RuntimeError` ou zeram o incremento falharam. [Comando](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/escala/management/commands/desfazer_corroboracao_regua.py:39) · [RED](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/escala/tests/test_desfazer_corroboracao_regua_sem_banco.py:15) [nao verificado]
- **Item 3.** Os dois testes ORM cobrem cada pulo `_em_dia` e seu caso vizinho. Os mutantes removem cada guarda e, no segundo pulo, retiram também a comparação do marco para testar a fronteira. A execução parou no import de `django.test`. RED, mutantes e verde ORM [nao verificado]. [Testes ORM](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:82) · [Mutantes no r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:12) [nao verificado]
- **Item 4.** Ata legada sem `acesa` volta a entregar `acesa_lavrada=None`, e `tarefa_do_dia` responde `lampada_nao_sabe`. O teste passou com a cura e com o leitor da main. O mutante que volta a atribuir `_a` a `acesa_lavrada` falhou. [Leitor](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/escala/services/leitor_celula.py:193) · [RED](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_c19_pergunta_propria.py:64) [nao verificado]

**Veredito local:** `Ran 189 tests` · `OK (skipped=4)` · rc 0. A reexecução focada terminou com `Ran 22 tests` · `OK` · rc 0. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:18)

O commit ficou pendente. O brief proíbe `git commit`, e o diretório Git efetivo da wt fica na árvore viva, fora das raízes graváveis. Os dois arquivos novos de teste estão na cópia para inclusão pelo Code. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:20) [nao verificado]

## 10/12 06:48 · sessao 87d728ad0d7d · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**(a) O F2 da v3 era o único caso da classe que ainda precisava migrar para `_dia_sem_pausa`.** De 21:00 a 03:00 são 360 minutos, na faixa em que o Art. 71 §1 exige 15 minutos de intervalo. Os 300 minutos do anexo vêm dos 60 minutos de pausa cadastrada no template B6. A L-032 aplica esse desconto e a v3 preserva o valor carimbado pelo motor. [Piso legal](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/escala/models.py:6) · [Desconto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3137) · [Releitura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/calculador/periodo.py:746)

A fixture agora declara só as bordas do turno, e a asserção continua exigindo **360 minutos em um par fechado**. A varredura dos 15 módulos de teste da obra está no relatório. Os dois F2b afirmam indenização, e o B-O276 com `PL` afirma um turno aberto. [Correção](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_o280_bateria_da_lei.py:3684) · [Varredura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9) [nao verificado]

**Verificação local.** Ruff 0.17.4 passou. Na sonda sem banco, com dublês, a base deu 300 e a cura deu 360. O mutante desativa a guarda que respeita `intervalo_livre=False` no DNA, fazendo o cálculo voltar à duração do template e falhar em 300 contra 360. Suite Django e certificação pelo Code e pelo opus [nao verificado]. [Guarda mutada](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/juiz_batida.py:134) · [Verificação](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:16) [nao verificado]

O commit ficou pendente pela proibição expressa no brief. A mensagem com `OBRA` e `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:21). [nao verificado]

## 10/12 06:23 · sessao 9930c90c7f45 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code medir base, cura e mutantes na pista e registrar o commit na cópia | onde: app/manage.py:11

**C10 aplicada.** Seis classes gravam as fixtures com o relógio em 06/12/2026 às 12h. As consultas históricas avançam para 20/12 às 12h. Os vetos ficam no instante da tentativa de lançamento, e as duas passadas do lote usam o instante já declarado de 13/12 às 06:28 UTC. `git diff --check` passou. A comparação da AST com a c8 confirmou que o diff contém apenas congelamentos e docstrings de classe, com as asserções originais. [app/ponto/tests/test_a2_precedencia.py:112](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/ponto/tests/test_a2_precedencia.py:112) [nao verificado]

**RED e mutantes.** Os imports de `django.core` e `freezegun` falharam antes do setup. Para cada linha, o mutante remove apenas o decorador de classe de 06/12, deixando o relógio externo governar a fixture. As datas abaixo são pontos de reprodução para o Code. O vermelho e a morte dos mutantes seguem **[nao verificado]**. (`app/manage.py:11`, `app/ponto/tests/test_a2_precedencia.py:41`, `app/core/runner_quarentena.py:98`)

| Classe e decorador a retirar | Relógio externo para a medição | Caminho a conferir |
| --- | --- | --- |
| `FatosDoDiaTest` (`app/ponto/tests/test_a2_precedencia.py:112`) | 10/12/2026 às 12h | Gravação de férias e atestado no próprio feriado. `app/ponto/tests/test_a2_precedencia.py:141`, `app/ponto/signals.py:170` |
| `FeriadoNaPrecedenciaTest` (`app/ponto/tests/test_a2_precedencia.py:176`) | 13/12/2026 às 12h | O feriado de Maringá de 11/12 já passou quando roda o sinal de regeneração. `app/ponto/tests/test_a2_precedencia.py:187`, `app/ponto/services/cadastro_futuro.py:63` |
| `FeriadoTrabalhadoPelaEscalaTest` (`app/ponto/tests/test_a2_precedencia.py:291`) | 13/12/2026 às 12h | As férias no feriado trabalhado de 10/12 acionam o sinal de ausência. `app/ponto/tests/test_a2_precedencia.py:351`, `app/ponto/signals.py:170` |
| `MatrizDeSobreposicaoTest` (`app/ponto/tests/test_a2_precedencia.py:442`) | 10/12/2026 às 12h | O afastamento usado no veto é gravado depois do dia em disputa, 09/12. `app/ponto/tests/test_a2_precedencia.py:81`, `app/ponto/tests/test_a2_precedencia.py:474` |
| `FolgaDeTemplateSuprimidaTest` (`app/ponto/tests/test_a2_precedencia.py:499`) | 13/12 e 21/12/2026 às 12h | As férias e a célula de 12/12 são preparadas depois do dia testado. O lote ainda recebe 13/12. `app/ponto/tests/test_a2_precedencia.py:551`, `app/ponto/tests/test_a2_precedencia.py:560` |
| `MaterializadorDeFeriasTest` (`app/ponto/tests/test_a2_precedencia.py:610`) | 10/12/2026 às 12h | O afastamento de 09/12 é gravado antes de tentar o agendamento que deve ser recusado. `app/ponto/tests/test_a2_precedencia.py:622` |

`Bug86FolgaNaoPintaDeOkTest` já congela a fixture e as leituras. `ContratoUmJuizSoTest` inspeciona código e atributos do modelo. `FolgaCompensatoria12x36Test` usa setembro e `Bug118FeriasSobreFolgaTest` usa novembro. `_Base` continua compartilhada, com o congelamento aplicado às classes concretas. (`app/ponto/tests/test_a2_precedencia.py:44`, `:213`, `:430`, `:648`, `:785`)

**Commit pendente.** O diretório Git da worktree fica em `/home/ronald/saas-hasner/.git/worktrees/`, fora das raízes graváveis. O relato está nesta resposta, conforme a restrição de manter `r.md` fora de `app/`. [nao verificado] quanto ao registro pelo Code. [nao verificado]

```text
VERMELHO-DE-BASE c10: congela as fixtures de dezembro da A2

OBRA: VERMELHO-DE-BASE-0612-2210
LEI-AKITA: origem=app/ponto/tests/test_a2_precedencia.py:112, testemunha=app/core/signals.py:28 e app/ponto/signals.py:170, RED=matriz c10 [nao verificado], quem-mais-le=seis classes A2, juizes novos=0, padrao=n/a (instrumento)
```

## 10/12 06:18 · sessao bfc5a29b6f21 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 10 | proximo: Code rodar a suíte Django e certificar | onde: app/ponto/tests/test_he_intra_dobrada.py:442 e app/ponto/tests/test_he_intra_dobrada.py:535

O diff contém apenas `test_he_intra_dobrada.py`. A matriz agora cobra **240 min trabalhados e 0 de desconto** com cadastro `07:00–19:00`, e **180 min trabalhados e 60 de desconto** com saída cadastrada às `17:30`, a exatamente 180 min da batida. O dublê da releitura usa os marcos `19:00–07:00` e preserva os asserts de 75 min por duração, zero de intra indenizada e base de HE sem a cauda. [Matriz](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:442) · [Dublê](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:535) · [Asserts da releitura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:551)

A execução local em `unittest`, com dependências do Django simuladas em memória, reproduziu os **4 erros e 2 falhas** da c13 e passou os **10 testes** da classe após a correção. Suíte Django, bateria O280 e certificação [nao verificado]. [Classe testada](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:211) [nao verificado]

**Mutantes rodados em memória**

- **Veto L-084 removido.** Removi o `if` que retorna `apurar_suprimido` quando ambas as pontas excedem o limite. O controle **240/0** falhou nos dois motores, com **180/60** observado. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2144) · [Controle](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:443)
- **Resultado do recorte omitido.** Troquei `self._intervalos_na_janela(e, s, declaradas)` por `()`. O controle **180/60** falhou nos dois motores, com **240/0** observado. Em outro mutante, usar `declaradas` inteiras derrubou o caso parcial nos dois motores, com **180/60** em vez de **210/30**. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2156) · [Matriz](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:439)
- **Desconto por duração zerado.** Troquei o retorno final por `(0, (), 0)`. Os quatro subcasos de 75 min falharam no assert da releitura. Nos casos com cauda, a base de HE subiu de **645** para **720** min. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2164) · [Assert](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:553)

O commit ficou pendente porque a regra do construtor veda `git commit`. O corpo solicitado segue abaixo. [Regra do wrapper](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/bin/codex_pergunta.sh:894) · [Formato LEI-AKITA](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/CLAUDE.md:59) [nao verificado]

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=app/ponto/tests/test_he_intra_dobrada.py:442 e :535, testemunha=L-084 e F9c em app/ponto/tests/test_o280_bateria_da_lei.py:3448, RED=controles 240/0 e 180/60 e releitura de 75 min, quem-mais-le=Motor12x36 e MotorComercial, juizes novos=0, padrao=n/a (instrumento)
```

## 10/12 06:13 · sessao f787f4f8e4b5 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: completar o dublê da releitura e alinhar o caso de janela fixa à L-084 | onde: app/ponto/tests/test_he_intra_dobrada.py:527 e app/ponto/tests/test_he_intra_dobrada.py:442

Os **seis subcasos são efeito do diff da c13** `c6aff0b9d` sobre o pai c12 `b4128159c`. A inteira da c12 teve dois vermelhos no **F9c da O280**, outra classe de teste. Os seis de `PausaPreAssinaladaComCaudaTest` aparecem na inteira da c13. `a61f86afb:app/docs/RELATO.md:1147`, `a61f86afb:app/docs/RELATO.md:1161`, `a61f86afb:app/docs/RELATO.md:1166`.

**4 ERROR — dublê incompleto.** Em `test_RED_releitura_preserva_a_pre_assinalacao_sem_janela`, os quatro subcasos são `Motor12x36` e `MotorComercial`, cada um com bruto 720 e 800 e desconto 75. Na c12, só a janela fixa chamava `marcos_do_dia`. A c13 passou a chamar o método também para duração positiva. O `SimpleNamespace` omite esse atributo, que faz parte da interface do vínculo real. A exceção acontece antes de `reler`. Os subcasos de desconto zero retornam antes da nova chamada. `b4128159c:app/ponto/motor_calculo_v2.py:2131–2151`, `app/ponto/motor_calculo_v2.py:2131–2148`, `app/ponto/tests/test_he_intra_dobrada.py:519–546`, `app/escala/models.py:1109–1114`.

Cura proposta em `app/ponto/tests/test_he_intra_dobrada.py:527`. Acrescentar ao dublê `marcos_do_dia=lambda *_a, **_kw: (entrada.time(), marco_he.time(), None, None)`. Assim, o marco cadastrado segue às 07:00 inclusive quando a saída real é às 08:20. O teste continua cobrando 75 min por duração, zero de intra indenizada e a base de HE sem a cauda. `app/ponto/tests/test_he_intra_dobrada.py:519–555`, `app/docs/LEIS.md:79–80`.

**2 FAIL — expectativa da janela fixa fora do dia descrito pelo cadastro.** Nos dois motores, o par 10:30–14:30 tem 240 min. Contra os marcos 07:00–19:00, os desvios são 210 e 270 min. A c12 recortava a janela 12:00–13:00 e descontava 60 min, chegando aos 180 esperados pelo teste. A c13 aplica antes o veto da L-084, que exige as duas pontas estritamente acima de 180 min. O resultado é 240 min trabalhados, zero desconto, zero indenização, zero fora da janela e nenhuma pausa no carimbo. `b4128159c:app/ponto/motor_calculo_v2.py:2134–2146`, `app/ponto/motor_calculo_v2.py:2139–2159`, `app/ponto/motor_calculo_v2.py:2263–2282`, `app/ponto/motor_calculo_v2.py:3139–3159`, `app/ponto/motor_calculo_v2.py:3611–3629`, `app/ponto/tests/test_he_intra_dobrada.py:434–460`.

Pela **LEI-AKITA 13**, a referência é a regra aplicada ao cadastro e às batidas. A L-032 manda descontar a pausa cadastrada. Para a geometria em que a L-084 recusa os dois marcos, o **F9c da O280** explicita a aplicação: mesmos marcos 07:00–19:00, mesma pausa 12:00–13:00 integralmente contida, par 10:30–15:30 e **300 min trabalhados, zero desconto**, em v2 e v3. A c13 segue essa leitura. O item (a) do RELATO trata de **pontualidade T8 com uma ponta longe e duração sem janela**. O item (b) trata de **saída futura e dono do dia em aberto**. O item (c), do v3 F2, trata do **default de 60 min sem janela**. São cenários distintos dos dois FAIL. `CLAUDE.md:39–45`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448–3477`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108–4125`, `a61f86afb:app/docs/RELATO.md:5`.

Cura proposta em `app/ponto/tests/test_he_intra_dobrada.py:442–460`. Manter o caso de duas pontas longe como controle de 240 min e zero pausa. Acrescentar na mesma matriz o controle de recorte com saída cadastrada às **17:30**. Os desvios ficam em 210 e exatamente 180 min, a janela 12:00–13:00 cabe no par e o resultado fica em **180 trabalhados e 60 descontados**. O mesmo `assertEqual` cobre as duas linhas e os asserts da O280 ficam intactos. `app/ponto/motor_calculo_v2.py:2144–2159`, `app/ponto/motor_calculo_v2.py:2279–2282`, `app/ponto/tests/test_he_intra_dobrada.py:442–460`, `app/ponto/tests/test_o280_bateria_da_lei.py:3473–3477`.

O replay em memória do helper confirmou o erro com o dublê original, o retorno dos 75 min com o dublê completo e o desconto de 60 min no controle de 180. Classe completa e inteira pós-cura [nao verificado]. `app/ponto/motor_calculo_v2.py:2131–2164`.

## 10/12 06:12 · sessao 49a3b7f81985 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

**Bloqueia 1.** As três tentativas pararam antes do setup. Faltou Django na execução com relógio real e `freezegun` nas medições de 13/12 e 21/12. O resultado das sete classes segue [nao verificado]. [r.md](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/ponto/tests/r.md:9)

O único arquivo criado foi o `r.md`, com a linha LEI-AKITA, a matriz e o mutante proposto: retirar o freeze da fixture e repetir a data que reproduzir o RED. A cura ficou pendente da medição pelo Code. O commit ficou pendente pela proibição expressa no brief. [r.md](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/ponto/tests/r.md:23) [nao verificado]

## 10/12 06:11 · sessao 5d2e5533ae0d · - · - · origem=Ronald (tmux)

Os dois FAILs foram introduzidos pela c13. No pai `b4128159c`, a janela fixa era recortada sem passar pelo veto da L-084, de modo que os 60 min dentro do par eram deduzidos. Na c13, os deltas de 210 e 270 min acionam o veto antes do recorte nos dois motores. O teste manteve a expectativa da c12. `b4128159c:app/ponto/motor_calculo_v2.py:2134-2146`, `app/ponto/motor_calculo_v2.py:2137-2159`, `app/ponto/motor_calculo_v2.py:2263-2282`, `app/ponto/tests/test_he_intra_dobrada.py:434-460`.

O F9c da O280 afirma zero desconto para a mesma janela 12h–13h dentro de um par de duas pontas longe, contra os mesmos marcos 07h–19h. O código c13 concorda com essa aplicação da L-084. A c10 já esperava zero para a mesma geometria, e a c12 passou a esperar 60. O histórico localiza a mudança, enquanto a referência vem da lei e do caso F9c. `app/docs/LEIS.md:80`, `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448-3477`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108-4126`, `8dfb0d5d9:app/ponto/tests/test_he_intra_dobrada.py:400`, `b4128159c:app/ponto/tests/test_he_intra_dobrada.py:419-420`, `CLAUDE.md:39-45`.

Cura proposta na matriz local. Manter um caso de duas pontas longe com a expectativa da L-084 e usar uma linha com `hf=17:30` para provar os 60 min da janela fixa quando um delta é exatamente 180, preservando o `assertEqual` e a O280. `app/ponto/tests/test_he_intra_dobrada.py:442-460`, `app/ponto/motor_calculo_v2.py:2279-2282`, `app/ponto/tests/test_o280_bateria_da_lei.py:3473-3477`.

## 10/12 06:11 · sessao 6077a8c6ea0b · - · - · origem=Ronald (tmux)

**4 ERROR da c13.** O pai c12 `b4128159c` já continha o teste e o mesmo `SimpleNamespace`, mas `marcos_do_dia` era chamado somente no ramo de janela fixa. A c13 passou a chamá-lo também para duração positiva. Nos quatro subcasos com 75 min, o dublê quebra antes de `reler`. Com zero, o motor retorna antes da chamada. (`b4128159c:app/ponto/motor_calculo_v2.py:2131–2151`, `b4128159c:app/ponto/tests/test_he_intra_dobrada.py:486–533`, `app/ponto/motor_calculo_v2.py:2131–2148`, `app/ponto/tests/test_he_intra_dobrada.py:519–546`.)

**Cura proposta.** Acrescentar ao vínculo de teste `marcos_do_dia=lambda *_a, **_kw: (entrada.time(), marco_he.time(), None, None)`. Os marcos ficam 19h e 7h nos dois brutos, com 0/0 ou 0/80 min de distância. O vínculo real fornece a tupla e o helper da classe já modela essa interface. Preservar os asserts. (`app/ponto/tests/test_he_intra_dobrada.py:212–222`, `app/ponto/tests/test_he_intra_dobrada.py:519–555`, `app/escala/models.py:1109–1114`, `app/ponto/motor_calculo_v2.py:2263–2282`.)

**2 FAIL da c13.** A expectativa do cenário de janela fixa conflita com F9c no O280. F9c usa os mesmos marcos e pausa e um par de 300 min com deltas de 210/210. A regra preserva os 300 sem desconto e sem indenização. Os deltas de 210/270 do par curto preservam os 240 brutos pelo mesmo critério. Para manter o teste de recorte e os asserts, mudar apenas o marco de entrada do caso de 07h para 07h30 e nomeá-lo pela borda de três horas. O caso preserva o mesmo par e a mesma expectativa de 180 min líquidos. (`app/docs/LEIS.md:80`, `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448–3479`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108–4126`, `app/ponto/tests/test_he_intra_dobrada.py:434–460`, `app/ponto/motor_calculo_v2.py:2139–2159`, `app/ponto/motor_calculo_v2.py:2263–2282`, `CLAUDE.md:39–45`.)

## 10/12 06:11 · sessao 9cd3c2aa653e · - · - · origem=Ronald (tmux)

**Dois FAIL de regra em disputa.** Nos dois motores, 10:30–14:30 dá 240 min. Contra 07:00–19:00, os desvios são 210 e 270 min. A guarda L-084 veta a pré-assinalação antes de o mesmo método poder recortar a pausa fixa 12:00–13:00. O teste espera 180 min trabalhados e 60 de pausa. O resultado de 240/0 acompanha esse caminho. `app/ponto/tests/test_he_intra_dobrada.py:434–460`, `app/ponto/motor_calculo_v2.py:2139–2159`, `app/ponto/motor_calculo_v2.py:2263–2282`.

A L-032 manda descontar a pausa cadastrada. A L-084 recusa os marcos de pontualidade quando ambas as pontas excedem 180 min e preserva as horas trabalhadas. A O280 F9c fixa 300/0 com os mesmos marcos e pausa integralmente contida, para 10:30–15:30, tanto em v2 quanto em v3. A flag desse cadastro vem do default `False`. Liberar toda pausa fixa antes da guarda coloca o assert F9c em conflito. A decisão de precedência ou de um critério que separe os casos precisa vir da regra. `app/docs/LEIS.md:79–80`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:136`, `CLAUDE.md:39–45`, `app/escala/models.py:108`, `app/ponto/tests/test_o280_bateria_da_lei.py:1152–1155`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448–3479`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108–4125`. A cura condicionada fica na aplicação do veto à pré-assinalação, `app/ponto/motor_calculo_v2.py:2139–2159`. O texto do corte pendente (a)/(b) e a classificação histórica pai→c13 estão [nao verificado].

**Quatro ERROR de fixture.** O dublê do vínculo omite `marcos_do_dia`. O atributo pertence ao contrato real. O desconto zero retorna antes da chamada, enquanto 75 min chegam ao atributo ausente. Completar o dublê com `marcos_do_dia(data, celulas=...)` retornando `(19:00, 07:00, None, None)` para as duas saídas. O caso de 800 min continua com marco 07:00 e saída real 08:20. Os asserts ficam nos pontos atuais. `app/ponto/tests/test_he_intra_dobrada.py:517–555`, `app/ponto/motor_calculo_v2.py:2131–2140`, `app/escala/models.py:1109–1144`. Pai/base e sucesso pós-cura [nao verificado].

## 10/12 06:08 · sessao ab98dc4f6bb0 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

**RESUMO: verde nos testes locais.** Resolvi os 13 blocos da c20 × BECO. O cartório consulta `_fora` para vínculo e dispensa, e a ATELA consulta `estado_da_lampada` para interpretar a lâmpada. O grep em `app/` e `bin/` retornou zero marcadores. [Resolução dos 13 blocos](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:7) · [Veredito](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:23) [nao verificado]

**Testes:** 176 passaram sem banco, incluindo os cinco alvos pedidos e o O66 em memória. Outros 34 passaram com a base de testes Django substituída em memória. Os testes com banco e a inteira ficam **[nao verificado]**. [Resultados](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:24) [nao verificado]

- **Mutante K9:** retirar a guarda da precedência fez o novo teste falhar ao detectar uma gravação na célula bloqueada. [RED K9](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:33) [nao verificado]
- **Mutante OS6:** remontar a ata na lavra fez o teste falhar ao contar duas chamadas à dispensa. [RED OS6](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:34) [nao verificado]

O commit ficou pendente pela proibição explícita de `git commit` nas regras do brief. O assunto proposto e a linha `LEI-AKITA` com `padrao=juiz unico` estão no relatório. [Mensagem proposta](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:38) [nao verificado]

_11300 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
