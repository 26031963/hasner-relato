# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 18:07** · publicado em **13/12/2026 18:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 18:07 · sessao 3c98ce8e944b · - · - · origem=Ronald (tmux)

A deve filtrar `CelulaDia.trabalha=True` e `dna.marcos` nulo ou ausente, carregar todos os vínculos do colaborador, resolver o vínculo pela função real, confirmar as duas bordas e chamar `minutos_previstos_do_dia`. A seleção respeita a geradora e a vigência, inclusive quando a geradora invalida o dia. `app/escala/models.py:1208`, `app/escala/models.py:1263`, `app/escala/models.py:1820`, `app/escala/utils.py:2303`, `app/escala/utils.py:2391`, `app/escala/alimentacao.py:281`.

B e C usam `TipoEscala.pausas_do_dia(data)` para os pares fixos efetivos. Em modo duração, `intervalo_duracao_min` positivo entra no comparador e zero persistido é um marcador explícito. Pausa desconhecida fica separada, com comparador `[nao verificado]`. O delta é o previsto real menos o comparador. `app/escala/models.py:93`, `app/escala/models.py:290`, `app/escala/models.py:335`, `app/escala/tests/test_wizard_intervalo.py:38`, `app/escala/utils.py:2452`.

E deve chamar `folha.export.competencia_entregue(empresa_id, mes, ano)`, com cache por tripla. A função julga TXT vigente e é a origem do campo `exportada` dos marcos da competência. O impacto no conteúdo do TXT fica `[nao verificado]`. `app/folha/export.py:668`, `app/folha/export.py:700`, `app/ponto/services/fechamento.py:1841`.

## 13/12 18:06 · sessao f057e42e6789 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: comprovar os três selos na main | onde: x_laco_m8.md:11

**BLOQUEIA — prova do item 5.** Índice, mapa de juízes e inventário passaram na cópia m9. Os três resultados na main e a produção ficam [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

**Delta conforme.** São exatamente os 138 IDs ausentes da base, literais e únicos, sem seta, seletor ou descrição. São 133 em ATO na ordem do JSON e os cinco previstos em “viraram lei”. Contra a base, são 138 inserções. Contra m8, só mudam as 16 entradas da obra que tinham seta. Texto, números e ordem da base foram preservados. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:533`, `app/docs/CORTES.json:1368`, `x_diff_indice_contra_base.txt:5`, `x_diff_m9.txt:5`

**Leitores.** O selo manteve o resultado ao ler o primeiro trecho entre crases. Inventário e proteção de sítio leem a tabela. A publicação repassa o texto resultante para raspagem. `bin/tests/test_leis_indice.sh:37`, `app/folha/tests/_inventario_bateria.py:139`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/relato.sh:232`

## 13/12 18:04 · sessao dc8bf7ed83d0 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 4 | proximo: medir tolerancia, previsto, TXT e abono em sombra somente leitura | onde: app/docs/CORTES.md:537, app/docs/CORTES.md:538, app/docs/CORTES.md:539, app/docs/CORTES.md:574

Os quatro bloqueios são de **prova para avançar** nos itens RC1-4, RC1-5, RC1-6 e JUSTIFICATIVA. A leitura encontrou divergências no código. Dinheiro errado efetivamente exportado por esses itens fica **[nao verificado]**. A cópia examinada está no diretório `af62b1756b2935d7f1d2c63e5f6565d85823d910`, sem metadados Git para autenticar o hash. Execução de RED, mutantes e sondas nesta leitura **[nao verificado]**. (`app/docs/CORTES.md:537–539`, `app/docs/CORTES.md:574`, `CLAUDE.md:161–167`)

## 1. RC1-1-AUSENCIA-SEM-COMPROVANTE — TEXTO/AVISO

- **Já faz.** Na solicitação do colaborador, tipo que exige documento e chega sem anexo nasce em `aguardando_documento`, com prazo de sete dias. O PWA confirma o recebimento e informa o prazo. A API confirma com ID e publica o estado no GET. O DP tem fila própria e o painel só oferece aprovação quando a peça chega e o estado passa a `aguardando_decisao`. O vencimento encaminha a decisão ao DP. O lançamento administrativo explícito passa `status='aprovada'` e é outra entrada do mesmo escritor. O corte foi cumprido no estado inicial da solicitação, mas o `help_text` ainda diz que o lançamento é recusado. A aparência no app nativo fica **[nao verificado]**. (`app/ponto/services/ausencia.py:475–489`, `:891`, `:926–944`, `:1034–1037`, `:1175–1184`, `app/ponto/views.py:2631–2638`, `:2766–2787`, `app/api/views.py:1777–1837`, `app/templates/ponto/partials/painel_ausencia.html:322`, `app/ponto/models.py:587–588`)
- **Quanto afeta.** Na sombra, use `estado_inicial(tipo, False)` para selecionar os tipos e conte lançamentos sem documento por origem, estado gravado e prazo. Expanda cada intervalo em dias e deduplique por `(colaborador, dia)`. Esse resultado mede casos do fluxo. Quantas pessoas leram o texto, quantas desistiram antes de gravar e se houve dinheiro errado exportado ficam **[nao verificado]**. O abono consulta a cobertura de folha, em fluxo distinto da descrição do campo. (`app/ponto/services/ausencia.py:947–952`, `:1128–1145`, `app/ponto/services/efeito_ausencia.py:48–61`)
- **Origem, lei e censo.** Trocar só o `help_text` por “Sem comprovante, o pedido é recebido e fica aguardando documento”. O proprietário do texto é `TipoAusencia.exige_documento`. O cadastro web exibe o rótulo e grava a flag por `salvar_tipo_ausencia` → `gravar_tipo_ausencia`. O catálogo lê a flag. Para o lançamento, `criar_ausencia` grava e `anexar_documento` entrega a decisão ao DP. O menor diff fica em `app/ponto/models.py` e no selo de texto. O fluxo de ausência é a área da LOST-UPDATE-AUSENCIA, cujo ponto de escrita está no serviço. Nenhum arquivo da PAR entra nesse diff. (`app/docs/CORTES.md:534`, `app/ponto/models.py:587–588`, `app/templates/ponto/partials/painel_tipo_ausencia.html:36`, `app/ponto/views_tipos_ausencia.py:70–94`, `app/ponto/catalogo/ausencias.py:250`, `app/ponto/services/ausencia.py:562`, `:1006–1037`, `:1759–1770`, `app/docs/BACKLOG.md:2665`)
- **RED e mutantes.** Tipo que exige documento, pedido válido sem anexo → recebido, com estado e prazo. Anexar depois → `aguardando_decisao`. O texto do campo deve dizer “aguardando documento”. Mutantes independentes: restaurar “Recusa o lançamento”, fazer o juiz recusar pela falta do anexo e deixar o estado anterior após anexar. (`app/docs/CORTES.md:534`, `app/ponto/services/ausencia.py:475–481`, `:926–944`, `:1034–1037`, `app/ponto/models.py:587–588`)

## 2. RC1-2-VENCENDO-EXCLUI-VENCIDO — FECHA SEM OBRA AGORA

- **Já faz em parte.** `status_de_periodo` dá `vencido` quando há saldo, a aquisição terminou e o limite passou. `vencendo` exige `adquirido` pelo juiz, então hoje e `+60` entram e ontem sai. O KPI do DP e as pílulas de saldo usam esse juiz. A lista “Vencendo” e `periodos_vencendo` usam `adquirido` gravado e só o limite superior. Um período defasado pode aparecer na lista embora o juiz já diga `vencido`. Na API geral, ele pode até sair em `quais_vencem` marcado `ja_vencido=true`. A ficha individual também usa a lista. O cron envia alertas de vencido em classe própria. O corte está pendente nessas listas. (`app/ferias/models.py:88–104`, `:228–230`, `:255–261`, `app/ferias/views.py:37–39`, `:64–67`, `app/ferias/services.py:256–270`, `app/api/views_mensageria.py:908–919`, `:952–961`, `:1053`, `:1103–1108`, `app/ferias/management/commands/alertar_ferias_vencendo.py:32–58`, `app/docs/CORTES.md:535`)
- **Quanto afeta.** A sonda anexada registrou **0 vencidos entre 28 períodos em três empresas**. O gatilho registrado é **10 colaboradores distintos** na mesma sonda. Para repetir, congele `hoje`, compare os IDs da lista do DP e de `periodos_vencendo` com `vencendo` e `status_de_periodo`, e publique períodos, colaboradores distintos, datas-limite e dias de atraso, por empresa. Conte também os erros de inclusão que o juiz classifica como `concedido` ou `em_curso`. Dinheiro errado exportado **[nao verificado]**. (`app/docs/BACKLOG.md:769`, `app/ferias/views.py:64–67`, `app/ferias/services.py:256–270`, `app/ferias/models.py:88–104`)
- **Origem, lei e eventual diff.** Se o gatilho abrir, faça o serviço de lista e as duas listas do DP consumirem a classificação por `vencendo` e `status_de_periodo`, preservando recortes, ordem e limite. O censo direto do filtro inclui KPI/listas, propriedade de saldo e seção do DP, API geral e individual e os avisos com cálculo próprio de `situacao.py`. O escritor de status é `sincronizar_status_periodo`, chamado também pelo cron. A cura é de leitura em `ferias/services.py`, `ferias/views.py` e nos leitores que ainda classificam por conta própria. Inclua `api/views_mensageria.py` se o payload passar a expor a classe vencida à parte. Aplicam-se o corte RC1-2 e a fonte única da L-002. Nenhum arquivo das duas obras concorrentes é necessário para esse filtro. (`app/ferias/views.py:37–39`, `:64–67`, `:840–841`, `app/ferias/models.py:155–158`, `:228–230`, `app/ferias/services.py:256–270`, `:367–400`, `app/ferias/situacao.py:193–217`, `app/api/views_mensageria.py:908`, `:1053`, `app/ferias/management/commands/alertar_ferias_vencendo.py:32`, `app/docs/LEIS.md:60`, `app/docs/CORTES.md:535`)
- **RED e mutantes para a reabertura.** Adquirido gravado com saldo e limite ontem → só “Vencidas”. Mesmo período com limite hoje, `+60` e `+61` → “Vencendo”, “Vencendo” e fora da janela, respectivamente. Saldo zero → `concedido`. Mutantes: filtrar só pelo status gravado, excluir o dia de hoje ou trocar `<= 60` por `< 60`, e ignorar o saldo. (`app/ferias/models.py:96–104`, `:255–261`, `app/docs/CORTES.md:535`)

## 3. RC1-3-FRACAO-14 — FECHA SEM OBRA

- **Já faz.** A tela de agendamento do DP diz “até 3 frações; ao menos uma com 14 dias ou mais”. O agendamento individual e em lote chega ao mesmo escritor, que consulta a validação sob trava. `AgendamentoFerias.clean` consulta `violacoes_de_fracionamento`; `[20,10]` passa, `[13,10]` viola `par1`, e `[14,5,5,6]` viola o máximo de três. `[14,2]` passa nesse juiz. A situação de férias publica avisos, inclusive pela mensageria. Aprovar uma solicitação tenta materializar o agendamento com `full_clean` e devolve aviso se a materialização falhar. A remarcação tem porta própria, com saldo e troca de janela. (`app/templates/ferias/agendar.html:10`, `app/ferias/views.py:260`, `:315–339`, `:690`, `app/ferias/services.py:321–331`, `:563–596`, `:711–747`, `:775–809`, `app/ferias/models.py:264–273`, `:354–378`, `app/ferias/situacao.py:219–231`, `app/api/views_mensageria.py:776–826`)
- **Lei, medida e origem.** O texto e o relato pedidos já estão atendidos. O corte posterior manteve a cobrança dos cinco dias na FRAC5, fora deste RC. Para dimensionar essa outra obra, agrupe agendamentos não cancelados por período e passe as frações ao juiz real. Conte períodos, colaboradores e dias de gozo das frações abaixo de cinco, distinguindo agendamento, remarcação e aprovação. A referência histórica a cinco agendamentos e zero frações curtas foi registrada como não conferida. Frota atual e dinheiro errado exportado **[nao verificado]**. Nenhum diff neste RC. O selo já cobre o texto, as fronteiras e o mutante da “menor fração”. (`app/docs/CORTES.md:536`, `:544`, `app/docs/RELATO-ARQUIVO.md:46079`, `app/docs/BACKLOG.md:798`, `app/ferias/models.py:354–378`, `app/ferias/test_frac5_texto_agendar.py:35–54`)

## 4. RC1-4-TOLERANCIA-58 — OBRA, NA TOLERANCIA-SEM-LEITOR

- **Já faz em parte.** `aplicar_tolerancia` cobra o delta integral de atraso ou saída antecipada quando a respectiva ponta passa de **10 min**. A comparação é por ponta, sem soma diária nessa função. Quando ambas as pontas estão a mais de três horas dos marcos, sai `(0,0)` e o caso entra em Cadastro × Realidade. Depois roda o teto aritmético diário da L-093. A HE tem outros consumidores de uma constante diária de 10 min. A lâmpada do espelho usa a tolerância fixa de conformidade. O resultado chega ao fechamento e à rubrica 8069, e a tela de sindicato já oferece os campos de tolerância, ainda declarados sem leitor na régua. (`app/ponto/motor_calculo_v2.py:51–61`, `:1149`, `:2204–2263`, `:2470–2484`, `:3156`, `:3436`, `:3464`, `:3706`, `app/ponto/services/fechamento.py:1232–1242`, `app/folha/export.py:401`, `app/escala/utils.py:300–309`, `app/core/regua_cct.py:72–75`, `app/templates/core/config/sindicato_form.html:62–68`)
- **Lei, medida e menor diff.** O corte de 07/12 substituiu a F0 de 11/08. Atraso e HE devem ler a mesma regra do sindicato aplicável, com 5/10 de padrão. O dia é o de início da jornada. L-084 e L-093 seguem respondendo por Cadastro × Realidade e pelo teto aritmético. O registro de 11/12 substituiu a ordem anterior do comboio. Na sombra da 11, rode `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True)` com a mesma foto e instante, antes/depois, e compare dia-colab, lâmpadas, atraso, antecipada, HE, 8069 e TXT. Publique no RELATO o corpo atual e o diff. Qualquer diferença exige `PAREI` com o número pelo RC1-4. Alcance e dinheiro errado exportado **[nao verificado]**. Cadastro sozinho é insuficiente enquanto a apuração lê constantes. (`app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636`, `:3693`, `:3728`, `app/docs/LEIS.md:113`, `:118–119`, `app/ponto/services/fechamento.py:627–647`, `app/folha/export.py:401`)
- **Censo do diff e colisão.** Fonte e escritor do cadastro em `app/core/regua_cct.py:297`, `app/core/models.py:59–84` e `app/core/views_config.py:283–284`. Consumidores diretos em `app/ponto/motor_calculo_v2.py:2259`, `:2261`, `:2470`, `:3156`, `:3368`, `:3436`, `:3464`, `:3706`; `app/ponto/calculador/regras.py:274`, `:872`; `app/ponto/calculador/periodo.py:412`; `app/escala/utils.py:307`; `app/escala/services/leitor_celula.py:116`; `app/escala/regua_defesa.py:485`; `app/chamados/rotulos.py:134`; `app/chamados/services/validacao.py:1252`; `app/colaboradores/services/calendario.py:73`. Fechamento grava os resultados em `app/ponto/services/fechamento.py:1241–1242`, `:1370`. A proposta muda a fonte e seus consumidores autorizados, com selo no mesmo pouso. Toca **motor e calculador** da PAR. `adaptador_motor.py` fornece os períodos e entra na verificação do dia da jornada. A necessidade de editar o adaptador fica **[nao verificado]**. (`app/ponto/adaptador_motor.py:36`, `app/docs/PROMPTS.md:3636`, `:3693`, `CLAUDE.md:118–120`)
- **RED e mutantes.** Com jornada de referência `08:00–17:00`, `08:05–16:55` → zero, `08:09–16:51` → 18 min de pontualidade quando o teto permite. Quatro desvios computáveis de 3 min em dois pares do mesmo dia → o teto de tolerância diário é excedido. Compare o mesmo caso sob cadastro aplicável 10/20 e sob ausência de valor. Uma saída com 15 min elegíveis à HE deve ser medida também pela porta completa: o corte posterior pede esse RED e a constante de HE, isolada, já deixa 15 passar. Mutantes: restaurar 10 por marcação, zerar o padrão quando falta cadastro, reiniciar a soma por par e agrupar a saída noturna pelo dia civil. (`app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636`, `:3693`, `app/docs/LEIS.md:113`, `:119`, `app/ponto/motor_calculo_v2.py:2259–2263`, `:3436`)

## 5. RC1-5-PREVISTO-MARCOS-NULO — OBRA CONDICIONADA À SONDA

- **Já faz no caso de uma pausa fixa.** Com célula de trabalho, `marcos=null`, template `08:00–17:00` e pausa `12:00–13:00`, o vínculo cai nos marcos do template. `pausas_do_dia` vê a célula sem marcos e devolve vazio. `minutos_previstos_do_dia` então desconta a primeira pausa pelos marcos e devolve 480. O selo desse caso existe. Com duas pausas fixas de 30 min, esse ramo desconta só a primeira e dá 510, enquanto a montagem da grade pode usar as duas e dar 480. Em modo duração, o template pode declarar 60 min e emitir nenhum marco de pausa; nesse caminho o juiz devolve 540, o mesmo número de uma pausa zero. A versão ampla do corte ainda tem esses casos de código. (`app/escala/models.py:93–109`, `:335–353`, `:1264–1272`, `:1334–1347`, `app/escala/utils.py:1755–1787`, `:2430–2481`, `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:35–43`, `app/docs/CORTES.md:538`)
- **Quanto afeta e o que aparece.** Na sombra, conte células existentes com `dna.marcos` nulo ou ausente que realmente entram no ramo de trabalho com vínculo e marcos externos válidos. Separe pausa fixa única, múltipla, duração declarada, zero explícito e cadastro sem informação suficiente. Compare `minutos_previstos_do_dia`, `intervalo_declarado_do_dia`, a grade exibida pelo espelho/PDF e a apuração da folha para os mesmos dias. Publique células, colabs distintos, dias-colab e deltas por competência. Se o universo do ramo for positivo, o corte manda `PAREI` com o número. Quantidades atuais e dinheiro errado exportado **[nao verificado]**. (`app/docs/CORTES.md:538`, `app/escala/utils.py:2358–2388`, `:2421–2481`, `app/escala/services/leitor_celula.py:530–539`, `app/ponto/services/espelho.py:1191–1195`, `app/relatorios/pdf_espelho.py:235–245`, `app/folha/porta_export.py:599–600`)
- **Origem, lei e censo.** O menor diff candidato é acertar o fallback no juiz em `app/escala/utils.py`, com a fonte de pausa declarada da escala e preservando o DNA. L-020 protege a célula e L-024 exige um previsto único. Leitores diretos de negócio estão em `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:539`, `app/escala/folgas.py:744`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191`, `:1318`, `app/ponto/motor_calculo_v2.py:1425`, `:1499`, `app/ponto/calculador/alimentacao.py:604–605`, `app/ponto/calculador/periodo.py:515–516`, `app/folha/export.py:1067` e `app/folha/porta_export.py:599–600`. A grade também calcula em `app/escala/utils.py:1782–1787`. O DNA nasce em `app/ponto/management/commands/gerar_celulas.py:73` e é gravado pela porta em `app/ponto/portas/celula.py:338`, `:711`, `:1044`, `:1053`. Motor e calculador são leitores na interface da PAR. A proposta parte do juiz da escala. Para um template de nove horas com pausa desconhecida, o resultado substituto ao 540 fica **[nao verificado]**. (`app/docs/CORTES.md:538`, `app/docs/LEIS.md:71`, `:75`, `CLAUDE.md:126–131`)
- **RED e mutantes.** `marcos=null` e turno de nove horas → pausa fixa 60 dá 480, duas pausas fixas de 30 dão 480, duração positiva de 60 dá 480 pela leitura literal do corte, zero explícito dá 540. Controle com DNA contendo pausa própria de 30 e template de 60 → 510 pelo DNA. Mutantes: transformar nulo em pausa zero, descontar somente a primeira, ignorar duração positiva e trocar o DNA pelo template. (`app/docs/CORTES.md:538`, `app/docs/LEIS.md:71`, `app/escala/models.py:1264–1272`, `app/ponto/juiz_batida.py:136–187`, `app/escala/utils.py:2452–2481`)

## 6. RC1-6-EXPORT-FILTRO-NO-JUIZ — OBRA

- **Já faz no arquivo, falta no juiz.** `classificar_export` pode dizer `entra` para um fechamento `exportado` que passe nos demais crivos. `montar_linhas_export` filtra `aberto` e `aprovado` nos dois ramos e ainda devolve um `entra_set` vindo da classificação anterior ao filtro. Prévia, raio-X e contagens do operador podem, portanto, anunciar um colaborador que não gera linha por esse motivo. O gerador classifica a foto lida, pode carimbar abertos elegíveis e registra o TXT. O histórico baixa o conteúdo guardado. A página ainda diz que o status do fechamento “não decide”. (`app/ponto/models.py:402–407`, `app/folha/export.py:799–857`, `:876–903`, `:955–969`, `app/folha/views.py:183–237`, `:263–277`, `:318–323`, `:538–551`, `:576–581`, `app/templates/folha/exportar.html:17`, `app/templates/folha/index.html:62`)
- **Lei, medida e menor diff.** RC1-6 emenda a interpretação de 31/07: `aberto` e `aprovado` são elegíveis quanto ao status e o carimbo continua no ato de gerar. Mova a elegibilidade para `classificar_export` nas duas entradas, mantenha o universo e o contrato de `travas_aprovacao` dos leitores, e faça o montador consumir a decisão da mesma foto, inclusive quando recebe `itens`. Preserve a ordem das linhas. Corrija os dois templates, a descrição da regra no juiz e o selo antigo que proíbe o filtro. Faça a sonda por empresa e competência com a classificação e montagem reais, gravado e foto injetada, comparando IDs, rótulos, eventos, datas de falta, bytes e SHA-256. Onde a rubrica só tiver total mensal, conte colaborador-competência. Para 09/10, confronte o hash do conteúdo guardado por leitura. Quantidade afetada, identidade do TXT no hash desta cópia e dinheiro errado exportado **[nao verificado]**. (`app/docs/CORTES.md:539`, `app/docs/LEIS.md:60`, `:127`, `app/folha/export.py:551–579`, `:743–786`, `:826–857`, `:913–969`, `app/folha/tests/test_classificar_export.py:234–268`)
- **Censo do contrato.** Leitores diretos de produto e geração: `app/folha/export.py:769`, `:826`; `app/folha/views.py:187`, `:237`; `app/folha/previa.py:44`; `app/folha/validacao_pdf.py:65–66`; `app/folha/fora_da_folha.py:151`, `:318`; `app/folha/porta_export.py:530`; `app/folha/services/vigia_txt.py:231–232`; `app/ponto/views.py:1320`, `:1433`, `:1530`; `app/ponto/services/fechamento_lista.py:77`; `app/ponto/services/dias_em_aberto.py:107`; `app/api/views_mensageria.py:283`; `app/relatorios/views.py:1722`; `app/relatorios/views_pend.py:59`; `app/inteligencia/calculadores.py:208`, `:269`. Instrumentos: `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/folha/management/commands/simular_folha.py:133–134`, `app/chamados/management/commands/materializar_passivo_validado.py:293`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:53`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58`, `app/ponto/management/commands/aplicar_09_corte_b.py:211`, `:303`, `e6_oraculo.py:309`, `folga_que_sumiu.py:82`, `celula_veredito_velho.py:103`, `:182`, `diff_reclassificar_partido.py:177`, `:270`, `desvio_o68b.py:191`, `:217` no mesmo diretório. Escritores do ato em `app/ponto/services/fechamento.py:1590` e `app/folha/models.py:174–185`. O diff proposto fica em folha, templates e teste. O recálculo alimenta o export, com o motor fora do diff. (`app/folha/views.py:181–187`, `:222–237`, `:263–268`)
- **RED e mutantes.** Três fechamentos com rubrica e crivos válidos, um por status → só `aberto` e `aprovado` em `entra_set` e no TXT. Repita com objetos injetados e itens pré-classificados da mesma foto. Fechamento `aberto` com trava de aprovação → leia a mesma trava e conserve a decisão de TXT aplicável. Compare os bytes de antes/depois e os hashes guardados de 09/10. Mutantes: devolver o filtro à montagem, esquecer o ramo injetado, usar uma trava de aprovação como filtro de TXT e mudar a ordem da montagem. (`app/docs/CORTES.md:539`, `app/folha/export.py:799–857`, `:896–969`, `app/folha/views.py:188–237`)

## 7. JUSTIFICATIVA-PELA-SOMA — OBRA, PELO CORTE SUBSTITUTO

- **Já faz em parte.** Na cópia, justificativa aprovada com `data_turno` entra como data justificada no fechamento e no espelho. 

[truncado em 20000 de 25387 caracteres]

## 13/12 18:03 · sessao 3d9f8d2f44ab · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 4 | proximo: medir RC1-4, RC1-5 e justificativas na sombra e conferir os bytes do TXT de RC1-6 | onde: app/docs/CORTES.md:537

Os quatro bloqueios são de entrada ou validação dessas mudanças. RC1-1 pede texto, RC1-2 fecha pelo recorte medido e RC1-3 já cumpre o aval textual. `CLAUDE.md:233–238`, `app/docs/BACKLOG.md:768–770`, `app/docs/CORTES.md:537–539,574`.

A leitura é da cópia indicada. A confirmação independente do hash e os anexos literais x2/x3 ficam [nao verificado]. Os cortes correspondentes constam de `app/docs/CORTES.md:534–539,574` e `app/docs/PROMPTS.md:2295`. Uma seleção intermediária de `app/escala/models.py:1204–1349` passou da janela pedida, embora tenha exibido apenas as primeiras 74 linhas. Os REDs e as sondas abaixo são especificações de leitura e teste. Execução e dinheiro errado já exportado ficam [nao verificado], item a item.

## RC1-1 · AUSENCIA-SEM-COMPROVANTE — TEXTO/AVISO

**Já faz?** No autorregistro, um tipo que exige documento entra sem anexo em `aguardando_documento`, com prazo de sete dias. A PWA confirma o prazo e a API de consulta devolve estado e rótulo. O DP vê o pedido no painel. Anexar muda o estado para `aguardando_decisao`, e o vencimento sem anexo também encaminha ao DP, com pauta. O lançamento manual do DP passa `aprovada` expressamente. O corte de recebimento está cumprido no autorregistro. A ajuda do modelo ainda diz que recusa, e a PWA mostra “obrigatório” pelo indicador de abono, embora aceite o envio. `app/ponto/services/ausencia.py:475–490,891,926–944,1034–1036,1177–1184`, `app/ponto/views.py:2631–2638,2766–2787`, `app/api/views.py:1777,1811–1833`, `app/ponto/models.py:587–588`, `app/templates/ponto/submeter_ausencia.html:50–53,80–85`, `app/templates/ponto/partials/painel_ausencia.html:90–102`.

**Impacto e sonda.** Contar admissões sem arquivo por canal, tipo, colaborador distinto e dia de ausência. Usar `estado_inicial` para o cadastro vigente e `dias_da_ausencia` para expandir o intervalo. Recusas anteriores exigiriam evidência da tentativa e do motivo. Volume e valor exportado [nao verificado]. `app/ponto/services/ausencia.py:926–952`, `app/ponto/turnos.py:2931`, `app/api/views.py:1858–1878`.

**Origem, censo e selo.** O menor diff é corrigir `help_text` em `app/ponto/models.py:588` e selar o metadado junto ao teste da porta. Para corrigir também o aviso visível na PWA, usar `tipos_que_exigem_documento` e dizer que o anexo pode vir depois. Escritores do cadastro e estado: `app/ponto/views_tipos_ausencia.py:70–94`, `app/ponto/services/ausencia.py:475–490,689,955,1006,1298,1759`. Leitores: `app/ponto/catalogo/ausencias.py:249,458`, `app/ponto/models.py:727–733`, `app/ponto/services/vigia_ausencia.py:114`, `app/templates/ponto/partials/painel_tipo_ausencia.html:36` e os painéis acima. REDs: atestado válido sem arquivo → recebido, prazo de sete dias e `aguardando_documento`; com PDF válido → `aguardando_decisao`; ajuda informa recebimento e anexo posterior. Mutantes: recusar só pela falta do PDF e restaurar “Recusa o lançamento”. O diff textual fica no módulo de ausências, ao lado da LOST-UPDATE-AUSENCIA. Mexer em escritores de estado cruzaria essa obra. `app/ponto/tests/test_aus_f1_documento_na_porta.py:30–38`, `app/docs/BACKLOG.md:2665`.

**Lei.** O corte manda corrigir a ajuda. Os registros posteriores de CCT tratam de prazo de apresentação, com conflitos anotados, e o recebimento continua regido pelo RC1-1. `app/docs/CORTES.md:534`, `app/docs/LEIS.md:528,594`.

## RC1-2 · VENCENDO-EXCLUI-VENCIDO — FECHA SEM OBRA

**Já faz?** `vencendo` já exige que `status_de_periodo` dê `adquirido`, com saldo e limite até o fim da janela. Já `periodos_vencendo` usa o status gravado e só impõe o limite superior de data. Um período gravado `adquirido` com limite ontem pode aparecer em “vencendo” no copiloto e na ficha individual. O chip do DP conta pelo juiz, mas o filtro clicado e o PDF de gestão repetem a consulta antiga. Vencidos já têm apresentação própria na inteligência e no alerta. O corte está cumprido no juiz e falha nesses leitores. `app/ferias/models.py:65–105,255–261`, `app/ferias/services.py:256–270`, `app/api/views_mensageria.py:908,951–960,1053,1103–1108`, `app/ferias/views.py:37–39,64–67`, `app/relatorios/services.py:315–324,349–355`, `app/inteligencia/views.py:14–22`, `app/ferias/management/commands/alertar_ferias_vencendo.py:31–56`.

**Impacto e portão.** O dado fornecido mostra **0 vencidos entre 28 períodos, em três empresas**, em 12/12. Colaboradores distintos, dias correntes e dinheiro errado já exportado [nao verificado]. Repetir a sonda no mesmo recorte com a mesma data de referência, comparar os IDs de `periodos_vencendo` com `vencendo` e `status_de_periodo`, deduplicar colaboradores e medir saldo em dias e dias de atraso. O registro manda reabrir se a mesma sonda encontrar pelo menos dez colaboradores. `app/docs/BACKLOG.md:769`, `app/ferias/services.py:256`, `app/ferias/models.py:65,255`, `CLAUDE.md:233–238`.

**Origem e lei.** Se reabrir, trocar o filtro no serviço pela decisão do juiz, preservando o `QuerySet`, e ligar a lista do DP e o PDF ao mesmo filtro. Apresentar vencidos em classe própria no JSON. O teste de contrato já usa `.values_list()`. RED: saldo 10, ciclo encerrado, status gravado `adquirido`, limite ontem → só vencido; hoje e +60 → vencendo; +61 → fora. Mutante: repor a consulta com apenas o limite superior. O recorte é de leitura em férias e relatórios. `app/docs/CORTES.md:535`, `CLAUDE.md:11–16`, `app/ferias/test_services_leitura.py:61–64`, `app/ferias/views.py:64`, `app/relatorios/services.py:318`, `app/api/views_mensageria.py:951,1103`.

## RC1-3 · FRACAO-14 — FECHA SEM OBRA

**Já faz?** A tela do DP diz “até três frações” e “ao menos uma” de 14 dias. O agendamento individual e em lote chega ao `clean`, que consulta `violacoes_de_fracionamento`. O juiz aceita `20+10` e, satisfeitas as demais condições, `14+2`. A aprovação de pedido do colaborador passa por `full_clean`. A prévia e os avisos chegam ao operador pela situação de férias. Remarcação tem porta própria, com validação de saldo. O corte posterior autorizou somente o texto e o relato sobre o piso de cinco, que ficou em FRAC5-MINIMO-5. `app/templates/ferias/agendar.html:10`, `app/ferias/views.py:246–260,289–339,639`, `app/ferias/services.py:321–333,563–594,711–750,765–809`, `app/ferias/models.py:264–273,357–388`, `app/ferias/situacao.py:220–240,341–347`, `app/api/views_mensageria.py:776,794,815`, `app/docs/CORTES.md:536,544`.

**Impacto, selo e lei.** A sonda que falta para a frota atual é agrupar as frações vigentes por período aquisitivo, passar cada conjunto ao juiz real e publicar colaboradores, dias de fração curta e violações, com o piso de cinco contado à parte. Frota atual e dinheiro exportado [nao verificado]. O selo já cobre `20+10` aceito, `13+10` recusado, quatro frações recusadas, três aceitas e `14+2` sem promessa de cinco no texto. Mutantes: trocar `max` por `min`, rejeitar três ou restaurar a frase da “menor fração”. As CCTs posteriores anotam conflitos por instrumento. O aval textual segue em `app/docs/CORTES.md:544`. Os agendamentos materializam ausências de férias, mas este item já baixa com o texto e o selo que a cópia traz. `app/ferias/situacao.py:115–122`, `app/ferias/models.py:264–273,389`, `app/ferias/services.py:724,743`, `app/ferias/test_frac5_texto_agendar.py:34–53`, `app/docs/LEIS.md:529,592`, `app/docs/BACKLOG.md:770`.

## RC1-4 · TOLERANCIA-58 — OBRA, na TOLERANCIA-SEM-LEITOR

**Já faz?** `aplicar_tolerancia` zera atraso e saída antecipada de até **10 min por ponta**. Acima disso cobra o delta inteiro. O `20` diário está declarado e a função não o aplica. Há um teto aritmético posterior de pontualidade e há ramos de HE com limiar próprio. O colaborador vê a gradação na célula ou no espelho. O DP vê atraso e saída no fechamento e a rubrica derivada no TXT. O cadastro de tolerância existe, mas os campos estão declarados sem efeito na régua. O corte de **5 por marca e 10 no dia** ainda falha nesta cópia. `app/ponto/motor_calculo_v2.py:47–61,1319–1344,2204–2263,3154–3156,3436–3464,3706`, `app/escala/utils.py:300–328`, `app/escala/services/leitor_celula.py:116`, `app/ponto/services/fechamento.py:1241–1242`, `app/folha/export.py:400–416,465–466`, `app/core/models.py:59–62`, `app/core/regua_cct.py:74–75`.

**Lei posterior e sonda.** O aval de 07/12 substituiu F0: atraso e HE devem ler o cadastro do Sindicato, com 5/10 na ausência de valor. O de 10/12 exige o dia da jornada pelo juiz, e o de 11/12 resolveu a parada preliminar tratando o delta de turnos abertos como deriva do gravado. O mesmo aval pede novo DIFF no Pronto. Falta o resultado nessa base [nao verificado]. Rodar na sombra 11 o fechamento real `somente_leitura=True, calcular_devido=True`, com o mesmo relógio, universo e janelas, antes/depois do candidato. Publicar colaboradores, dias de jornada e minutos, por atraso, saída, HE, falta, DSR e rubrica 8069, distinguindo efeito da regra e deriva do gravado. Dinheiro errado já exportado [nao verificado]. `app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636,3691,3693,3723`, `app/docs/LEIS.md:113,118,479`, `app/ponto/services/fechamento.py:627,766`, `app/ponto/services/diff_frota.py:45–106`.

**Origem e censo.** Ligar o cadastro existente ao juiz da tolerância e fazer consumidores lerem a decisão diária. Escritor do cadastro: `app/core/views_config.py:283–284`. Decisão e agregação: `app/ponto/motor_calculo_v2.py:2259–2263,2470–2482,3012,3368–3371,3480,3600,3802,3856`, `app/ponto/calculador/regras.py:274–285,872`, `app/ponto/calculador/periodo.py:412`. Leitores a conferir no diff: `app/escala/utils.py:307`, `app/escala/services/leitor_celula.py:116`, `app/escala/regua_defesa.py:479–490`, `app/chamados/rotulos.py:133–170`, `app/chamados/services/validacao.py:1250–1267`, `app/colaboradores/services/calendario.py:73–74`, além do fechamento e TXT acima. Toca diretamente `motor_calculo_v2.py` e `ponto/calculador/`, em comum com PAR-PELO-TURNO. `app/ponto/adaptador_motor.py:36–82` é entrada de pares a validar, sem diff direto neste desenho. `CLAUDE.md:118–121`, `app/docs/PROMPTS.md:3636,3693`.

**REDs e mutantes.** Numa jornada com as duas pontas pertinentes, 5 min de atraso e 5 de saída antecipada → zero; 6 min de atraso isolado → 6; três atrasos elegíveis de 4 min no mesmo dia de jornada → 12, sujeito ao teto L-093. Quinze minutos de excedente elegível pela porta de HE cruzam a tolerância diária. Mutantes: usar `>=5`, manter 10 por marca, aplicar o teto por par e trocar o dia da jornada pela data civil da batida. Incluir um caso noturno para o último mutante. `app/docs/CORTES.md:537`, `app/docs/PROMPTS.md:3636,3691,3693`, `app/docs/LEIS.md:113,117`.

## RC1-5 · PREVISTO-MARCOS-NULO — OBRA, condicionada à sonda

**Já faz?** Para jornada 08–17 com `dna.marcos` nulo e pausa fixa de 12–13, `minutos_previstos_do_dia` já dá **480** pelo fallback de marcos do template. O selo cobre esse caso. A segunda metade do corte falha: sem um par de horários o juiz pode devolver **540** sem provar pausa zero. Exemplo de código: modo por duração com 60 min cadastrados e sem marcos fixos de intervalo. O número chega à ata, ao espelho e ao previsto usado na folha. Para legado em que célula e template deixam a pausa indeterminada, o corte impede afirmar 540 e não fixa outro número. `app/escala/models.py:109,252–259,335–354,1263–1272,1328–1347`, `app/escala/utils.py:2417–2481`, `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:26–43`, `app/ponto/services/cartorio.py:763–774`, `app/ponto/services/fechamento.py:1292–1308`, `app/docs/CORTES.md:538`.

**Sonda e lei.** A linha 2300 indicada no aval hoje pertence ao carregador `_celula_do_dia`. Na sombra, contar células existentes com DNA ausente ou marcos nulos, passar cada dia a `eh_dia_trabalho` e `minutos_previstos_do_dia`, e abrir o resultado por empresa, colaborador distinto, dia, folga, pausa fixa, duração positiva, zero declarado e indefinição. Comparar juiz, ata, espelho e fechamento. O corte exige `PAREI` com o número se houver células no ramo medido. Contagens e dinheiro exportado [nao verificado]. L-024 dá a autoridade do previsto e L-032 responde pela pausa cadastrada. RC1-5 resolve, para o previsto, a colisão que o código anota com R4. `app/escala/utils.py:2292–2300,2427,2457–2465`, `app/docs/CORTES.md:538`, `app/docs/LEIS.md:75,82`, `CLAUDE.md:125–132`.

**Origem, censo e selo.** Menor diff no juiz de `app/escala/utils.py:2391`, no par `intervalo_declarado_do_dia` em `app/escala/utils.py:2358–2388` e na projeção da grade em `app/escala/utils.py:1755–1787` se ela responder diferente. A origem já distingue zero declarado no cadastro. Escritores do dado: `app/escala/services/cadastro_tipo.py:240–248`, `app/ponto/management/commands/gerar_celulas.py:73–112`, `app/ponto/portas/celula.py:319–349,711–729,940–942,1044–1053`. Escritores da projeção: `app/ponto/services/cartorio.py:763–774,2183`, `app/ponto/services/fechamento.py:1292–1308,1437–1438`, `app/ponto/services/dia_pago.py:320,428,509–515`. Leitores diretos: `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:525–551`, `app/escala/folgas.py:744`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191–1194,1318`, `app/folha/export.py:1067,1176–1181`, `app/folha/porta_export.py:599–600`. Motor e calculador em obra consomem o resultado em `app/ponto/motor_calculo_v2.py:1425,1479–1507,2911–2914`, `app/ponto/calculador/periodo.py:512–516`, `app/ponto/calculador/alimentacao.py:604–605`. O diff proposto fica na fonte da escala e no selo.

REDs de leitura: 08–17, DNA nulo e pausa fixa de 60 → 480; duração declarada 60 → 480; pausa zero explicitamente declarada → 540; folga → 0. Mutantes: cortar fallback da pausa fixa, ignorar duração declarada, forçar 480 no zero e tratar folga como jornada. O caso indeterminado deve aparecer na sonda com o motivo. `app/docs/CORTES.md:538`, `app/escala/services/cadastro_tipo.py:240–248`, `app/escala/utils.py:2427–2481`.

## RC1-6 · EXPORT-FILTRO-NO-JUIZ — OBRA

**Já faz?** O montador já emite só para `aberto` e `aprovado`, tanto no gravado quanto nos objetos em memória. `classificar_export` ainda pode marcar um fechamento `exportado` como `entra`, e `entra_set` é formado antes do filtro. O DP ou operador pode, portanto, ver a elegibilidade ou a contagem do PDF incluir alguém sem linhas no TXT. Os avisos ainda repetem a leitura antiga da lei de 31/07. `app/folha/export.py:799–857,876–903,951–969`, `app/ponto/models.py:402–414`, `app/folha/views.py:104–109,183–188,237–278`, `app/folha/validacao_pdf.py:65–66,94`, `app/templates/folha/exportar.html:13–19`, `app/templates/folha/index.html:58–64`.

**Impacto e lei.** Na mesma foto, chamar `classificar_export` e `montar_linhas_export` nos dois caminhos. Contar colaboradores com veredito divergente da emissão por causa do status, linhas e rubricas. A unidade do filtro é colaborador-competência; contar dias nas linhas de falta pelas datas emitidas. Comparar bytes na ordem real e ler conteúdo, hash e vigência do acervo 09/10. Volume e dinheiro errado já exportado [nao verificado]. A L-113 posterior distingue a 09 guardada da 10 fora da guarda. Para RC1-6, o corte específico continua exigindo bytes idênticos e preservação das duas competências. `app/folha/export.py:184,551–579,826–857`, `app/folha/services/vigia_txt.py:207,231–232,287,315`, `app/docs/LEIS.md:160–161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–43`, `app/docs/CORTES.md:539`.

**Origem e censo.** Mover o crivo para a decisão de emissão em `app/folha/export.py:876`, preservando `travas_aprovacao`, a guarda do carimbo e a ordem do montador. Corrigir a lei de 31/07 no corpo, os dois avisos e o selo antigo que exige ignorar status. Se o juiz publicar motivo próprio, os consumidores de motivo precisam reconhecê-lo em `app/folha/retrato_folha.py:241–256`, `app/folha/views.py:15–25`, `app/folha/portas_retencao.py:73–76`, `app/ponto/services/fechamento_lista.py:25–41`, `app/templates/ponto/_fech_linha.html:13–22`. O diff é de export e apresentação. `app/folha/export.py:826–843,951–969`, `app/folha/views.py:155–172,219–225`, `app/folha/tests/test_classificar_export.py:206–268`.

- Leitores diretos de classificação: `app/folha/export.py:826`, `app/folha/previa.py:44`, `app/folha/validacao_pdf.py:65`, `app/folha/fora_da_folha.py:151,318`, `app/folha/views.py:187`, `app/folha/porta_export.py:530`, `app/folha/services/vigia_txt.py:231`, `app/ponto/views.py:1320,1433,1530`, `app/ponto/services/dias_em_aberto.py:107`, `app/ponto/services/fechamento_lista.py:77`, `app/relatorios/views.py:1722`, `app/relatorios/views_pend.py:59`, `app/inteligencia/calculadores.py:208,269`, `app/api/views_mensageria.py:283`.
- Instrumentos de classificação: `app/folha/management/commands/simular_folha.py:133`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:53`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58`, `app/ponto/management/commands/aplicar_09_corte_b.py:211,303`, `app/ponto/management/commands/e6_oraculo.py:309`, `app/ponto/management/commands/folga_que_sumiu.py:82`, `app/ponto/management/commands/celula_veredito_velho.py:103,182`, `app/ponto/management/commands/diff_reclassificar_partido.py:177,270`, `app/ponto/management/commands/desvio_o68b.py:191,217`.
- Leitores da montagem: `app/folha/export.py:769`, `app/folha/views.py:237`, `app/folha/validacao_pdf.py:66`, `app/folha/services/vigia_txt.py:232`, `app/folha/management/commands/simular_folha.py:134`, `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/chamados/management/commands/materializar_passivo_validado.py:293`. Escritores das projeções e do acervo: `app/ponto/services/fechamento.py:1590–1602`, `app/folha/porta_export.py:804–816`, `app/folha/views.py:219,266`, `app/folha/models.py:143–188`, `app/folha/management/commands/lavrar_retrato_folha.py:77`. O download histórico lê o registro guardado em `app/folha/views.py:528–553`.

REDs: três fechamentos elegíveis com rubrica homologada, um por status → só `aberto` e `aprovado` no veredito de entrada e nas linhas, em ambas as origens. Inverter a ordem nominal dos objetos → mesmos bytes na ordem de montagem. Mutantes: admitir `exportado`, recolocar a decisão de status no montador e reordenar pelo juiz. O mutante redundante do montador precisa de selo de fronteira. `app/folha/tests/test_classificar_export.py:206–268`, `app/folha/tests/test_retrato_folha_quadros.py:315–329`, `app/folha/export.py:826–843,898–903`.

## JUSTIFICATIVA-PELA-SOMA — OBRA, pela regra que a substituiu

**Lei vigente.** Às 19:4x, JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO substituiu o aval das 18:08. Aprovada e elegível, a justificativa paga `max(0, previsto − todo o trabalhado do dia)`, inclusive computando um turno curto anterior. `esqueci_saida` aprovada sem hora informada segue a mesma conta. Excedente segue a porta existente de HE e a lista do admin. Motor e períodos justificados devem ler o mesmo resultado. O portão exige zero dia virando falta, zero DSR perdido a mais e exportadas intactas. O complemento das 21:4x confirma a conta e a porta existente. `app/docs/CORTES.md:489,495,512,574`, `app/docs/PROMPTS.md:2295,2302,2309–2315`, `app/docs/LEIS.md:117,122,124`.

**Já faz?** O DP aprova individualmente ou em lote, e o colaborador consulta o status no histórico. Sem saída informada, a aprovação pode ser gravada sem batida de saída. Hoje a grade põe `justificado` no dia de trabalho, limpa os furos e o cartório dispensa as lâmpadas faltantes. Espelho e fechamento alimentam o motor com as **datas** aprovadas. O motor abona o previsto inteiro quando o dia previsto está justificado e sem período trabalhado. Com período trabalhado, esse ramo não paga a diferença. O crédito parcial do espelho soma `Ausencia`, e `por_dia_da_grade` só gera o mapa de abono quando `tipo_dia == 'ausencia'`. Assim, aprovação no histórico ou lâmpada dispensada podem

[truncado em 20000 de 24239 caracteres]

## 13/12 18:01 · sessao e8fd87ff8fb3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir o índice aos 138 IDs literais | onde: app/docs/LEIS.md:520

1. **A seta é facultativa para um corte que só aplica lei existente.** A lei viva, o aval e a fila cobram a linha do ID. O selo extrai o primeiro trecho entre crases, cobra cobertura e veta o mesmo ID nos dois blocos. O inventário e o hook de sítio leem a tabela de leis. Os geradores de cortes e do mapa leem `CORTES.json` e `core/juizes.py`, respectivamente. A publicação repassa o texto para raspagem. Nesses leitores, a seta só chega como texto ao leitor humano. `app/docs/LEIS.md:3`, `x_aval.txt:1`, `app/docs/BACKLOG.md:1193`, `bin/tests/test_leis_indice.sh:37–55`, `bin/gerar_inventario.py:231`, `app/folha/tests/_inventario_bateria.py:24`, `app/folha/tests/_inventario_bateria.py:139`, `bin/pre-push.sh:16`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/gerar_cortes.py:23–32`, `bin/gerar_mapa_juizes.py:15`, `bin/relato.sh:226–232`, `bin/raspar_publico.py:28–40`

2. **Falta é fila** quando só falta um atalho para a lei aplicável. **Sobra bloqueia** quando a volta introduz uma atribuição falsa. Uma seta para lei inaplicável manda o leitor à regra errada. Mesmo uma lei aplicável pode falsear a seção. `DST-L2-1800` manda o cartório consultar um juiz existente, mas aparece como se tivesse virado L-002. `CLAUDE.md:162–170`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:522`, `app/docs/CORTES.json:1991`

3. **REDUZIR ESCOPO, opção (i).** Custa retirar as 16 setas e perde atalhos, inclusive os corretos. A opção (ii) barateia a busca, mas perde remissões comprovadas pela tabela, como `E3-V10-QUAL-MAIN`, cuja frase não traz o número. **Continuar** com (iii) custa reaplicar e conferir as sete remissões pedidas e as seis retiradas, ainda preservando aplicações de lei sob “viraram lei”, como `LU-17`. **Redesenhar** custa mudar e provar outro formato ou selo. Os dois laudos repetiram um bloqueio no mesmo arquivo, e o formato mínimo já passa pelo leitor atual. `CLAUDE.md:212–218`, `x_verif_m7.md:1`, `x_verif_m8.md:1–7`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1652`, `app/docs/LEIS.md:151`, `bin/tests/test_leis_indice.sh:37–55`

4. **Regra exata.** Cada um dos 138 acréscimos fica como ``- `<ID literal>` ``, uma vez, sem seta. Dos 16 que perdem seta, cinco ficam em **“viraram lei”** por origem ou alteração expressa da regra: `E3-V10-QUAL-MAIN`, `END-L3-1800`, `CORTE-DESACOPLA-1135-TETO-4-CONSTRUTORES`, `E3-V10-COMPLEMENTO-L129` e `E3-V10-DEGRAU-DONO-E-PORTA`. Os outros 11 passam para **ATO**, junto aos 122 que já estão lá, na ordem do `CORTES.json`. Nenhuma linha ganha seta. O selo aceita ID puro em ambos os blocos. `app/docs/LEIS.md:90`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:397–581`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1525–1533`, `app/docs/CORTES.json:2230`, `x_diff_indice_contra_main.txt:5`, `bin/tests/test_leis_indice.sh:37–55`

5. **Próxima volta.** Cobrar os 138 IDs literais e únicos, a distribuição fechada de 133 em ATO e cinco em “viraram lei”, o diff restrito a essas entradas e os três selos verdes na main. Dispensar nova busca por remissões, seletores, resumos e sucessores. O selo do índice passou na cópia atual. A execução após a redução, a main e a produção ficam [nao verificado]. `x_aval.txt:1`, `bin/tests/test_leis_indice.sh:37–55`, `bin/tests/test_leis_indice.sh:92`, `x_verif_m8.md:11`

## 13/12 18:01 · sessao 5a8802467df7 · - · - · origem=Ronald (tmux)

**RC1-4 — OBRA, na TOLERANCIA-SEM-LEITOR.** O código tolera atraso e saída antecipada até 10 min por marca, cobra o delta integral acima disso e declara 20 min/dia sem consumidor. O teto efetivo de pontualidade é o da L-093, pelo previsto menos o realizado, enquanto HE tem régua própria de 10 min/dia. As condições de CxR da L-084 também permanecem na origem. `app/ponto/motor_calculo_v2.py:47-61`, `:2241-2263`, `:1319-1344`, `:3154-3156`; `app/docs/LEIS.md:113`, `:118`.

O corte posterior manda alimentar atraso e HE pela régua do sindicato com piso 5/10 e dia da jornada. O formulário e o escritor existem, mas `get_motor_cct` ainda deixa os valores fora do motor. As obras foram retomadas após devoluções e a matriz atribui o caso 13 à TOLERANCIA. O aval da deriva anterior mandou repetir o DIFF no Pronto. `app/docs/CORTES.md:537`; `app/docs/PROMPTS.md:3636`, `:3700`, `:3723`, `:3728`, `:3756`, `:3781`; `app/templates/core/config/sindicato_form.html:63`, `:68`; `app/core/views_config.py:274-285`; `app/core/regua_cct.py:352-374`, `:458-479`.

Censo direto dos pontos de cálculo e testemunhas: motor `:2470`, `:3368-3371`, `:3012`, `:3480`, `:3802`; calculador `app/ponto/calculador/regras.py:114`, `:274-285`, `:959`, `app/ponto/calculador/periodo.py:468`, `:839`; pintor `app/escala/utils.py:300-328` e `app/escala/services/leitor_celula.py:116`; retorno de intervalo `app/escala/regua_defesa.py:479-490`; promessa de desconto `app/chamados/rotulos.py:133-170`; envelope do lote do operador `app/chamados/services/validacao.py:1250-1267`; gravado `app/ponto/services/fechamento.py:1241-1242`; export `app/folha/export.py:400-416`, `:465-466`. Toca motor e calculador, que recebem os pares da mesma cadeia. `app/ponto/adaptador_motor.py:36-82` transporta os pares e intervalos, sem mudança direta proposta.

RED com 5/10 cadastrado: 5+5 isentos, 9 min em cada ponta inelegíveis à isenção de marca, 15 min de sobra autorizada com HE. Exercitar segunda régua 10/20, soma elegível que passa de 10 num dia partido, dia da jornada após meia-noite e fallback 5/10. Mutantes correspondentes: `>=5`, manter 10, manter teto HE próprio, ignorar Sindicato, agregar por par, usar `batida.date()` e fallback 10/20. Sonda da comp. 11 pela porta `recalcular_fechamento_mes` em leitura e sombra, mesmo lote e relógio, antes/depois por rubrica, dia da jornada e colab, com rubrica 8069, HE, CxR e hash do TXT. `app/docs/PROMPTS.md:3636`, `:3700`, `:3723`; `app/ponto/services/fechamento.py:627`, `:720`; `app/ponto/services/diff_frota.py:45-98`; `app/ponto/management/commands/diff_calculador.py:414-425`. Impacto e dinheiro exportado [nao verificado].

**RC1-5 — OBRA condicionada à sonda.** Ramo 480 comprovado pelo código e selo existente. `marcos=None` cai em `TipoEscala.marcos_do_dia`, e o juiz volta a descontar `hii/hfi` do template se `pausas_do_dia` da célula estiver vazia. Ramo 540 parcial: a mesma conta devolve o bruto se não tem `hii/hfi`, inclusive em modo duração com pausa positiva. A velha linha 2300 hoje retorna o mapa de alimentação. `app/docs/CORTES.md:538`; `app/escala/models.py:252-259`, `:335-354`, `:1263-1272`, `:1328-1347`; `app/escala/utils.py:2292-2300`, `:2417-2481`; `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:26-43`.

O wizard grava duração `0` explícita e o modelo tem default 60. O leitor de cadastro atual colapsa zero e ausência na resposta, e sua leitura normal de pausa simples pode usar o par escalar mesmo havendo override. A distinção congelada de duração, modo desconhecido e fixo existe em outro leitor. Preservar o piso do cadastro e a R4 do realizado. A L-024 exige uma fonte, a L-032 protege a pausa cadastrada. A saída numérica para turno com template realmente sem informação de pausa permanece [nao verificado]. `app/escala/services/cadastro_tipo.py:240-248`; `app/escala/models.py:98-109`, `:290-317`, `:594-607`; `app/ponto/juiz_batida.py:153-188`, `:407-427`; `app/escala/utils.py:2457-2465`; `app/docs/LEIS.md:71`, `:75`, `:82`; `CLAUDE.md:125-132`.

Censo direto do previsto: `app/escala/regua_defesa.py:357`, `app/escala/services/previsto_cego.py:108`, `app/escala/services/leitor_celula.py:539`, `app/escala/folgas.py:744`, `app/ponto/calculador/periodo.py:515`, `app/ponto/calculador/alimentacao.py:604`, `app/ponto/models.py:899`, `app/ponto/services/espelho.py:1191`, `:1318`, `app/ponto/motor_calculo_v2.py:1425`, `app/folha/export.py:1067`, `app/folha/porta_export.py:599`, `app/ponto/management/commands/e6_piso_autopsia.py:113`, `app/ponto/management/commands/diff_calculador.py:480`. Par do intervalo que o previsto já descontou `app/escala/utils.py:2358-2388` e seus consumidores `app/ponto/calculador/periodo.py:516`, `app/ponto/calculador/alimentacao.py:605`, `app/ponto/services/espelho.py:1194`, `app/ponto/motor_calculo_v2.py:1479-1507`, `:2051-2056`, `app/folha/porta_export.py:600`. Ele tem de continuar coerente com o previsto nos ramos tocados.

Escritores e projeções: DNA montado em `app/ponto/management/commands/gerar_celulas.py:73-112`, gravado pelas portas regenerar `app/ponto/portas/celula.py:319`, `:322`, `:342`, `:349`, editar `:726`, `:729`, restaurar foto `:940-942`, gerar/prencher `:1044`, `:1053`. Builder da grade `app/escala/utils.py:28-63`, `:1755-1787`, `:1954`, exceção intermitente `:2219-2227`, modo rollback `:1112-1138`, `:2245-2251`. Cartório lê builder `app/ponto/services/cartorio.py:1370`, escreve número na ATA `:763-774`, invoca lavra `:2183`; leitor prioriza ATA `app/escala/services/leitor_celula.py:525-551`; mensal e diário `app/ponto/services/fechamento.py:1292-1295`, `:1329`, `:1407`, `app/ponto/services/dia_pago.py:320`, `:428`, `:509-515`; folha `app/folha/export.py:329-338`, `:1176-1181`, `:1229`; tela, app e PDF `app/ponto/views.py:162`, `app/api/views.py:1305`, `app/relatorios/pdf_espelho.py:273`.

Medir por par colab/data as células existentes com marcos nulos ou ausentes, distinguindo os casos normais de folga do ramo após `eh_dia_trabalho`, e confrontar valor e fonte da pausa, juiz, ATA, mensal, DiaPago e TXT. `app/ponto/management/commands/gerar_celulas.py:80-93`; `app/escala/utils.py:2417-2481`; `app/docs/CORTES.md:538`. Após sonda, diff mínimo em `app/escala/utils.py` e no selo, fazendo juiz e par exporem a mesma dedução e o builder projetá-la sem mudar pareamento. RED: 08–17 + pausa template 12–13 = 480, zero explícito = 540, duração 60 registrada não autoriza 540, folga = 0, preservar DNA com pausa e exceção intermitente. Mutantes: apagar fallback, fixar 480, tratar duração positiva ou indefinição como zero, deixar o par reportar dedução diferente e contar folga. Motor e calculador são consumidores, e o adaptador é insumo indireto. Dinheiro exportado e números da sonda [nao verificado].

## 13/12 18:01 · sessao bdc00286271d · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir pais legados no gate da O168 e pautas do DP sem prazo | onde: app/chamados/models.py:729

As cinco linhas, na ordem do bloco OBRAS, são **O125, O143, O168-FILA-OPUS, O178 e O181**. Usei `ABERTA` ou `aberta` como estado da linha. O125 e O143 têm esse estado no BACKLOG da cópia, embora estejam ausentes do recorte anexado. A identidade Git da cópia, a execução dos REDs, o alcance atual em produção e o conteúdo dos TXTs entregues ficam **[nao verificado]**. `app/docs/BACKLOG.md:1361`, `app/docs/BACKLOG.md:1406`, `app/docs/BACKLOG.md:1592`, `app/docs/BACKLOG.md:1616`, `app/docs/BACKLOG.md:1626`, `app/docs/BACKLOG.md:1629`

## 1. O125 — R2-A-LISTA-TEM-DE-ALCANCAR

- **Já faz?** O vigia encontra furos lavrados de competências abertas, exclui dias já cobertos e distingue cobrança possível, supervisão sem push e vetos. O passivo chama `julgar_celula` e confere se nasceu chamado vivo. Para CADASTRO, a tela e o PDF usam `cadastro_realidade.lista()`. O vigia do fio lê a mesma lista e só considera entregue à mesa o **dia** explicitamente nomeado. As duas rotas existem. A entrega dos sete casos históricos permanece **[nao verificado]**. `app/ponto/services/furos_sem_cobranca.py:38`, `app/ponto/services/furos_sem_cobranca.py:82`, `app/ponto/services/furos_sem_cobranca.py:117`, `app/escala/views.py:535`, `app/escala/services/cadastro_realidade.py:1245`, `app/chamados/services/vigia_fio.py:192`
- **Quanto afeta?** O registro histórico aponta **sete colaboradores**, dois de BATIDA e cinco de CADASTRO. Dias distintos e alcance atual **[nao verificado]**. Sonda somente leitura, com o mesmo `hoje` e `agora`: extrair `medir(hoje)['itens']`, manter as portas cobraveis e cruzar com os dias de CADASTRO classificados por `InsumosDoDono.dono(dia)` que faltam em `dias_na_lista(lista(...))`. Publicar colaboradores, datas e pares distintos por classe. Para os casos históricos, recuperar primeiro os dias dos sete, que a linha não fornece. Dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:1406`, `app/ponto/services/furos_sem_cobranca.py:108`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/escala/services/cadastro_realidade.py:1245`, `app/folha/models.py:86`
- **Origem e lei.** CADASTRO cabe na lista existente. BATIDA segue o emissor existente, inclusive quando o resultado é supervisão sem push. Um aviso por colaborador sozinho deixaria o dia sem destino. A L-099 encaminha o dado ao admin e a L-061 manda ler a lavra. O comando de passivo exige autorização própria para escrita. `app/docs/LEIS.md:97`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1406`, `app/config/crons.py:1339`
- **Veredito — CADASTRO.** O recorte histórico cabe em encaminhamento pela lista e pelo chamado que já existem. Nenhum diff sustentado pelo número disponível. A sonda pode demonstrar uma lacuna estrutural maior. `CLAUDE.md:233`, `app/docs/BACKLOG.md:1406`, `app/ponto/services/furos_sem_cobranca.py:117`

## 2. O143 — Batida real em dia sem vínculo

- **Já faz?** `vinculo_do_dia` consulta a geradora dentro da vigência. O supra já identifica dia de trabalho sem vínculo válido, e o oráculo classifica a divergência como CADASTRO. A tela tem o C3, com o motivo “nenhum vínculo cobre os dias do período”, para competência **sem dia previsto**. Isso deixa de fora, pelo C3, quem tem outros dias previstos na mesma competência. Há também Pauta DP para passado sem turno, uma por colaborador, criada sem `prazo`. A cobertura integral do dia pela lista e pela Pauta com prazo **[nao verificado]**. `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/ponto/supra_juiz.py:211`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/escala/services/previsto_cego.py:66`, `app/escala/services/cadastro_realidade.py:703`, `app/chamados/services/fabrica_da_celula.py:354`
- **Quanto afeta?** O caso registrado tem **20 batidas** depois do fim do vínculo de col882. A contagem é de batidas. Frota, datas e dinheiro errado já exportado **[nao verificado]**. Sonda: por empresa e competência, enumerar `batidas_apuraveis`, agrupar pelo `dia_das_batidas` e selecionar os pares cujo `vinculo_do_dia_carregado` retorna `None`. Cruzar com `dias_na_lista` e `pauta_cadastro_existente` e conferir o prazo da pauta encontrada. Divulgar totais distintos, inclusive a classe com outro dia previsto na competência. Para dinheiro, cruzar o par atingido com a lavra diária e as rubricas do TXT vigente. `app/docs/PROMPTS.md:600`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3036`, `app/escala/alimentacao.py:301`, `app/chamados/services/fabrica_da_celula.py:317`, `app/folha/models.py:86`
- **Origem e lei.** Cabe encaminhar para correção de cadastro com rótulo por data. Exemplo de texto: “Há batida apurável em 07/09 e nenhum vínculo cobre esse dia”. O corte já determina dono CADASTRO, lista e pauta com prazo. O prazo concreto fica **[nao verificado]**. O menor diff, se a sonda provar omissão recorrente, é alimentar a lista existente com o dia julgado e passar `prazo` pela porta da pauta. `app/docs/LEIS.md:124`, `app/docs/CORTES.md:446`, `app/docs/PROMPTS.md:602`, `app/escala/services/cadastro_realidade.py:1245`, `app/pautas/services.py:176`
- **Veredito — CADASTRO.** A causa prevista pelo corte é a falta de vínculo que cubra a data. A lacuna de entrega deve ser medida usando a autoridade do dia, inclusive em competências com cobertura parcial. `app/docs/BACKLOG.md:1592`, `app/docs/PROMPTS.md:602`, `CLAUDE.md:235`

## 3. O168-FILA-OPUS — Guarda de conversa no fechamento

- **Já faz?** `reconciliar` decide e grava no mesmo `atomic`. O gate consulta perguntas de origem e destino, mantém o pai aberto quando há resposta sem veredito e grava a nota correspondente no fio. **O item 1 permanece**: a guarda local retorna antes da consulta para pai legado com categoria diferente de `disputa_supervisao`. As demais guardas ainda podem impedir o fechamento desse pai. **O item 2 permanece como comportamento**: o CSF inclui dia trancado, e a porta da tranca encaminha respostas ao DP. **O item 3 foi superado no juiz**: texto sem instante fica fora da lista de respostas sem veredito e as portas de validar e recusar usam a mesma regra da resposta. **O item 4 ainda tem caminho**: após a retratação bem-sucedida, o Fix A chama a porta canônica que rejeita justificativas ligadas ao chamado. `app/chamados/models.py:669`, `app/chamados/models.py:714`, `app/chamados/models.py:727`, `app/chamados/models.py:756`, `app/ponto/supra_juiz.py:723`, `app/chamados/services/competencia_trancada.py:124`, `app/chamados/models.py:2048`, `app/chamados/services/validacao.py:776`, `app/chamados/services/validacao.py:989`, `app/chamados/reconciliador.py:647`
- **Restante da linha.** O contador do item 5 ainda existe e seu uso direto encontrado está no teste. A chamada indireta em produção fica **[nao verificado]**. O item 6 tem referência envelhecida no corte, enquanto o fluxo atual está explicado no serviço de desligamento. O item 7 tem registro do aval em `PROMPTS.md`, mas a incorporação do corte nominal em `CORTES.md` fica **[nao verificado]**. O item 8 já tem referência ao juiz em `JUIZES.md:118`. `app/chamados/juizes.py:2830`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:497`, `app/docs/CORTES.md:532`, `app/colaboradores/services/desligamento.py:213`, `app/docs/PROMPTS.md:2204`, `app/docs/JUIZES.md:118`
- **Quanto afeta?** O backlog registra quatro no ensaio antigo do item 2 e 345 candidatas no item 4. Colaboradores, dias afetados pelo **bypass** e rejeições efetivas pelo Fix A **[nao verificado]**. Sonda com instante fixo: para pais vivos legados ligados a disputa, cruzar `perguntas_que_seguram_csf(ch, agora=...)` com `ch.reconciliaria(agora=...)`. Contar o subconjunto com conversa pendente que passaria pelo gate e obter o dia pelo `dia_do_fato`. Para o item 2, cruzar o resultado com `dia_da_pergunta_trancado` e com a leitura de `competencia_trancada.medir`. Para o item 4, usar a decisão de `pode_executar_csf` e a seleção de justificativas da porta de rejeição, sem chamar o ato. Dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:1616`, `app/chamados/models.py:686`, `app/chamados/juizes.py:90`, `app/ponto/supra_juiz.py:754`, `app/ponto/supra_juiz.py:777`, `app/chamados/services/competencia_trancada.py:124`, `app/chamados/reconciliador.py:662`
- **Origem, lei e censo do menor diff.** Aplicar a guarda pela relação real com a disputa, inclusive para categoria legada. O corte protege pai e destino quando há resposta sem veredito. L-130 define resposta pelo par instante e texto. Os leitores diretos do predicado de aplicabilidade são o próprio gate, a materialização e a retenção da retratação. O fechamento passa por `reconciliar` → `_gravar_estado`. A recusa escreve a nota pela porta existente. Arquivos da primeira fatia: `app/chamados/models.py` e `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py`. `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/chamados/models.py:679`, `app/chamados/models.py:731`, `app/chamados/models.py:748`, `app/chamados/services/materializacao.py:1477`, `app/chamados/reconciliador.py:454`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:250`
- **RED e mutantes.** Pai legado ligado à disputa, resposta com instante e texto, nenhum veredito → permanece aberto e registra a recusa. Mutante: restaurar o filtro de categoria. Mesmo caso com resposta validada → a conversa libera o gate. Mutante: segurar qualquer resposta com texto. Texto sem instante → fora da lista de conversas que seguram. Mutante: aceitar texto isolado. Resposta válida sem veredito em dia trancado → segue protegida e aparece no encaminhamento ao DP. Mutante: remover `ignorar_tranca=True` só do CSF. Para o Fix A, o controle é retratação recusada → justificativa segue pendente. Mutante: chamar a rejeição antes de conferir `fechou`. `app/docs/CORTES.md:532`, `app/docs/LEIS.md:153`, `app/chamados/models.py:756`, `app/ponto/supra_juiz.py:728`, `app/chamados/services/competencia_trancada.py:136`, `app/chamados/reconciliador.py:651`
- **Veredito — OBRA, condicionada à sonda.** O bypass demonstrável é na porta de fechamento. Um aviso deixaria a decisão igual. Os quatro casos antigos e as 345 candidatas não comprovam o alcance do bypass nem liberam sua entrada pelo limiar vigente. `app/chamados/models.py:727`, `app/docs/BACKLOG.md:1616`, `CLAUDE.md:233`

## 4. O178 — Pauta de CADASTRO ou BATIDA sem prazo ou leitura

- **Já faz?** A rota dos discordantes agrupa os dias de CADASTRO e BATIDA e abre pauta para o departamento `dp`. A chamada a `escrever` omite `prazo`. O DP tem leitor na aba Pautas, com lista e contador de não lidas. Só o destinatário marca leitura. O contador existente de atrasadas exclui prazo nulo. O defeito demonstrável é a pauta automática sem prazo, invisível ao contador de atraso. `app/ponto/services/pautas_dos_discordantes.py:38`, `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:201`, `app/pautas/views.py:29`, `app/pautas/services.py:227`, `app/pautas/services.py:382`, `app/templates/core/_copiloto.html:360`
- **Quanto afeta?** O backlog registra **sete pautas de col882** sem leitura, conclusão ou prazo e **759 pautas abertas de 957** no total histórico. O segundo número inclui outras classes. Colaboradores, dias e dinheiro errado já exportado **[nao verificado]**. Sonda: rodar `dias_sem_fio` e `alvo_da_apuracao` por competência e cruzar as chaves com `Pauta.objects.vivas()` usando o marcador e o destino do produtor. Contar separadamente alvo sem pauta, pauta sem prazo, pauta sem leitura e pauta vencida sem leitura. Usar `datas` do alvo para contar dias. Pautas legadas sem correspondência ficam em total separado, com dias **[nao verificado]**. `app/docs/BACKLOG.md:1626`, `app/ponto/services/pautas_dos_discordantes.py:46`, `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:187`, `app/pautas/models.py:57`
- **Origem, lei e censo.** Reusar o destino DP e passar o prazo no produtor. Para o alerta pedido, contar pauta viva vencida **e** sem leitura no lavrador existente. A L-099 define o encaminhamento. A L-062 exige prazo e vigilância quando há silêncio. A duração do prazo para essa classe fica **[nao verificado]**. Produtor: comando `pautas_discordantes` → `sincronizar` → `escrever`. Escritores de leitura e conclusão: `marcar_lida`, `marcar_feita` e `marcar_feita_pelo_sistema`. Leitores: `lavrar`, `nao_lidas`, `views.aba` e o copiloto. Arquivos do recorte proposto: `app/ponto/services/pautas_dos_discordantes.py`, `app/pautas/services.py`, o teste do produtor `app/ponto/tests/test_o320_pauta_dos_discordantes.py` e o teste da aba em `app/pautas/tests/`. `app/docs/LEIS.md:98`, `app/docs/LEIS.md:124`, `app/ponto/management/commands/pautas_discordantes.py:123`, `app/pautas/services.py:176`, `app/pautas/services.py:227`, `app/pautas/services.py:256`, `app/pautas/services.py:279`, `app/pautas/services.py:382`, `app/pautas/views.py:29`, `app/templates/core/_copiloto.html:485`
- **RED e mutantes.** Dois dias de CADASTRO para o mesmo colaborador e competência, com prazo de teste explícito → uma pauta DP com os dois dias e o prazo, inclusive após repetir a entrada. Mutante: omitir `prazo`. Dono ESTRUTURA → zero pauta. Mutante: admitir ESTRUTURA. Pauta viva vencida e sem leitura → entra no alerta. Depois da leitura pelo DP → sai do alerta de leitura. Mutante: remover o filtro de não lida. Abertura pelo remetente → preserva `lido_em` vazio. Mutante: aceitar leitura pelo autor. `app/ponto/services/pautas_dos_discordantes.py:147`, `app/ponto/services/pautas_dos_discordantes.py:196`, `app/pautas/services.py:227`, `app/pautas/services.py:382`
- **Veredito — OBRA, condicionada à sonda.** O prazo é um diff no produtor. O alerta de leitura vencida exige um predicado próprio no contador existente. O estoque histórico de pautas abertas não prova que essa classe atinja dez colaboradores. `app/ponto/services/pautas_dos_discordantes.py:205`, `app/pautas/services.py:394`, `CLAUDE.md:235`

## 5. O181 — Trilha nominal do O85

- **Já faz?** O fechamento registra em `INFO` os dois acréscimos, com colaborador, competência e minutos. A configuração SaaS da cópia habilita `INFO` para `ponto` e seus descendentes e grava em arquivo rotativo. O `DiaPago` também persiste os minutos por data nas chaves `o85_dia_sem_vinculo_min` e `folga_sem_escala_min`. O fechamento inclui as horas no total de trabalhadas. A configuração em execução e a disponibilidade do log de um mês atrás ficam **[nao verificado]**. `app/ponto/services/fechamento.py:20`, `app/ponto/services/fechamento.py:1057`, `app/ponto/services/fechamento.py:1218`, `app/ponto/services/fechamento.py:1227`, `app/config/settings/saas.py:160`, `app/config/settings/saas.py:181`, `app/ponto/services/dia_pago.py:275`, `app/ponto/services/dia_pago.py:300`, `app/ponto/services/dia_pago.py:377`
- **Quanto afeta?** Colaboradores e dias atuais **[nao verificado]**. Sonda: consultar só linhas diárias do `DiaPago` da versão usada pelo fechamento, separar as duas chaves positivas de `detalhe` e contar colaboradores, datas, pares e minutos por empresa e competência. Conciliar com o fechamento mensal e com o TXT vigente quando houver rubrica correspondente. Dinheiro errado já exportado **[nao verificado]**. `app/ponto/services/fechamento.py:1429`, `app/ponto/services/dia_pago.py:377`, `app/ponto/models.py:382`, `app/folha/models.py:86`
- **Origem, lei e veredito — FECHA SEM OBRA.** O handler que a linha pede já existe na cópia, e a lavra diária já guarda o motivo em dados estruturados. A L-007 exige trilha da ação crítica. A prova disponível sustenta baixar o defeito específico de `INFO` mudo na configuração versionada. O diff é zero. `app/docs/BACKLOG.md:1629`, `app/docs/LEIS.md:65`, `app/config/settings/saas.py:160`, `app/config/settings/saas.py:181`, `app/ponto/services/dia_pago.py:377`

## Linhas puladas no caminho

Uma linha por candidata que exigiu decisão de triagem. As linhas com baixa ou pouso já declarado saem pelo próprio estado do BACKLOG. `app/docs/BACKLOG.md:1361`, `app/docs/BACKLOG.md:1371`, `app/docs/BACKLOG.md:1396`

- **PAREI-ESTACIONA-SO-A-OBRA** — regra de sessão e hook. `app/docs/BACKLOG.md:1365`
- **PAR-NAO-ADJACENTE** — tratada na p1. `app/docs/BACKLOG.md:1366`
- **O261-E-F2-FILA** — estado `registrado`; o pouso da mãe está anotado em outra linha. `app/docs/BACKLOG.md:1367`, `app/docs/BACKLOG.md:1031`
- **O261-E-F2-FILA-V2** — estado `registrado`; itens de teste e vigia no registro. `app/docs/BACKLOG.md:1368`
- **REABERTURA-RECUSADA-DEDUP** — tratada na p1 e cancelada pelo aval. `app/docs/BACKLOG.md:1369`
- **ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA** — tratada na p1 e registrada para depois dos contratos. `app/docs/BACKLOG.md:1373`
- **O236** — fechada pela conciliação. `app/docs/BACKLOG.md:1377`
- **O238** — tratada na p1. `app/docs/BACKLOG.md:1379`
- **O239** — diagnóstico fechado e ato sujeito a `!`. `app/docs/BACKLOG.md:1380`
- **O242** — fechada pela conciliação, com registro antigo de instrumento. `app/docs/BACKLOG.md:1383`
- **O227** — instrumento, tratado na p1. `app/docs/BACKLOG.md:1384`
- **O218** — saiu da grade. `app/docs/BACKLOG.md:1388`
- **BUG-8792** — complemento da O140 com encaixe no mesmo marco. `app/docs/BACKLOG.md:1399`
- **O121** — atrás da remedição e da O65. `app/docs/BACKLOG.md:1402`
- **O122** — etapa 1 baixada e etapa 2 tratada na p1. `app/docs/BACKLOG.md:1403`
- **O117** — colisão medida em zero, com corte escrito condicionado a `!`. `app/docs/BACKLOG.md:1408`
- **O105** — espera `!` sobre o TXT. `app/docs/BACKLOG.md:1420`
- **O9** — passos de verificação e DIFF registrados. `app/docs/BACKLOG.md:1436`
- **O10** — entrada de medida sobre a rubrica no TXT vigente. `app/docs/BACKLOG.md:1437`
- **GESTAO-HE-FATIA-2-LOTE-E-LIMITE** — espera a troca da S5b. `app/docs/BACKLOG.md:1443`
- **HE-OCORRENCIA-COMO-LINHA** — espera o `!` da troca da S5b. `app/docs/BACKLOG.md:1445`
- **PREVISTO-EM-DUAS-[nome]** — aguarda censo e S5b. `app/docs/BACKLOG.md:1450`
- **LOTE-1-PENDENTES** — leitura, pauta e itens sujeitos a `!`. `app/docs/BACKLOG.md:1453`
- **FOLGA-TRABALHADA-TRES-NUMEROS** — espera `!` de dinheiro. `app/docs/BACKLOG.md:1456`
- **LOTE-ATRASO-ADMITIDO** — registrado para depois da S5b. `app/docs/BACKLOG.md:1458`
- **FECHAMENTO-ZERO-COM-BATIDA** — espera `!` de vínculo. `app/docs/BACKLOG.md:1459`
- **F2** — espera o portão dos contratos estruturais. `app/docs/BACKLOG.md:1478`
- **O28** — espera `!` de dinheiro. `app/docs/BACKLOG.md:1483`
- **O30** — fases seguintes condicionadas ao aceite da fatia anterior. `app/docs/BACKLOG.md:1485`
- **O38** — tratada na p3. `app/docs/BACKLOG.md:1493`
- **O39** — tratada na p1. `app/docs/BACKLOG.md:1494`
- **O40** — premissa original refutada, tripwire no ar e fronteira residual parcialmente absorvida pela O44. `app/docs/BACKLOG.md:1495`
- **O45** — linha de remedição cartão × tela. `app/docs/BACKLOG.md:1500`
- **O50-DESLIGAR-ENCERRA-TUDO** — subvariantes da O50 registradas em sequência, com a cascata de chamados tratada na p4. `app/docs/BACKLOG.md:1506`
- **O50-CELULA-APOS-DESLIGAMENTO** — contrato retirado pelo complemento. `app/docs/BACKLOG.md:1507`
- **ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO** — medida pendente. `app/docs/BACKLOG.md:1508`
- **O50-COMPLEMENTO-LAUDO-1311** — espera a vez e `!` para efeito retroativo. `app/docs/BACKLOG.md:1509`
- **O53** — baixa B registrada e espera os quatro da fila. `app/docs/BACKLOG.md:1512`
- **O58** — espera parecer jurídico. `app/docs/BACKLOG.md:1517`
- **K6-SITIOS-FORA-DO-CARTORIO** — censo após a RAZÃO. `app/docs/BACKLOG.md:1519`
- **UI-RESCISAO-V2** — registrada como complemento da v1. `app/docs/BACKLOG.md:1521`
- **TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO** — registrada para depois da medida. `app/docs/BACKLOG.md:1522`
- **TRAVA-VENCIDA-FONTE** — instrumento. `app/docs/BACKLOG.md:1523`
- **SELOS-GRAVAM-NA-RAIZ** — instr

[truncado em 20000 de 23356 caracteres]

## 13/12 18:00 · sessao f8ba242fabcc · - · - · origem=Ronald (tmux)

### RC1-1 — TEXTO/AVISO

- O autorregistro já aceita o tipo que exige comprovante. `estado_inicial(tipo, False)` retorna `aguardando_documento`, e `criar_ausencia` grava prazo de sete dias. Na PWA, a confirmação mostra o prazo. No app, o POST devolve `ok/id` ou `ja_recebido/id`, e a consulta devolve status e rótulo. A aparência do cliente nativo fica [nao verificado]. O lançamento manual do DP é um ato explícito que passa `status='aprovada'` e prevalece sobre o estado inicial padrão. `app/ponto/services/ausencia.py:475`, `:485`, `:891`, `:926`; `app/ponto/views.py:2631`, `:2766`, `:2785`; `app/api/views.py:1777`, `:1811`, `:1832`.
- O DP pode ver e anexar no drawer. O anexo move a linha para `aguardando_decisao`, e o vencimento sem documento também encaminha ao DP com pauta. O texto do modelo ainda afirma que recusa. A PWA também mostra “obrigatório” pelo indicador de abono, embora permita enviar sem arquivo. `app/templates/ponto/partials/painel_ausencia.html:90`, `:97`; `app/ponto/models.py:587`, `:727`; `app/ponto/services/ausencia.py:1034`, `:1177`; `app/templates/ponto/submeter_ausencia.html:50`, `:83`.
- O menor diff do aval é `app/ponto/models.py:588` e selo em `app/ponto/tests/test_aus_f1_documento_na_porta.py:30` ou teste dedicado de metadado. O cadastro vive em `app/ponto/views_tipos_ausencia.py:70`, `:85`, `:94` → `app/ponto/services/ausencia.py:1759`; o catálogo lê a flag em `app/ponto/catalogo/ausencias.py:249`, `:458`. A tela própria do cadastro usa seu rótulo em `app/templates/ponto/partials/painel_tipo_ausencia.html:36`. A migração histórica guarda a frase antiga em `app/ponto/migrations/0051_tipoausencia.py:20`. Se o escopo incluir a frase visível da PWA, ler `tipos_que_exigem_documento` em `app/ponto/services/ausencia.py:947` e dizer que o documento pode ser enviado depois. O diff textual toca o módulo `models.py` de ausência; preserva os escritores de estado tratados pela LOST (`app/ponto/services/ausencia.py:989`, `:1749`; `app/docs/BACKLOG.md:2665`).
- RED: POST válido de atestado sem arquivo → sucesso, `aguardando_documento`, prazo hoje+7; com PDF válido → `aguardando_decisao`; metadado do campo descreve recebimento e envio posterior. Mutantes: restaurar “Recusa o lançamento” e recusar por falta de arquivo. `app/ponto/tests/test_aus_f1_documento_na_porta.py:30`, `:38`; `app/ponto/models.py:588`; `app/ponto/services/ausencia.py:926`.
- Sonda restante: ler as admissões sem documento por canal e tipo, consultar o juiz `estado_inicial`, expandir pela função `dias_da_ausencia` e deduplicar colaborador/dia; para recusas anteriores, seria necessária a prova da tentativa com motivo. Quantidade e dinheiro exportado [nao verificado]. `app/ponto/services/ausencia.py:926`; `app/ponto/turnos.py:2931`. `app/docs/CORTES.md:534` responde ao recebimento; `app/docs/LEIS.md:528`, `:594` registram conflitos de prazo de CCT, sem alterar esse corte de entrada.

### RC1-2 — FECHA SEM OBRA pelo portão, com divergência no código

- O juiz puro declara vencido quando o limite passou, após avaliar saldo e fim do ciclo. `vencendo` exige `adquirido` pelo juiz e limite até +60 dias. O serviço `periodos_vencendo` lê `status='adquirido'` gravado e aceita qualquer limite até +60, inclusive anterior a hoje. O copiloto agregado mistura os vencidos em “vencendo”, com `ja_vencido`; a ficha individual coloca o atraso no mesmo grupo. `app/ferias/models.py:65`, `:100`, `:255`; `app/ferias/services.py:256`; `app/api/views_mensageria.py:908`, `:951`, `:1053`, `:1103`.
- O chip DP já consulta `vencendo`, ao clicar o resultado repete o SQL antigo. O filtro do PDF de gestão também o repete; o relatório específico tela/CSV já usa o juiz. Os vencidos têm chip próprio e também lista/alerta na inteligência e no cron. A pauta separa as classes, com regra própria de data/saldo. `app/ferias/views.py:37`, `:64`; `app/templates/ferias/lista.html:17`; `app/templates/ferias/_tabela_ferias.html:29`; `app/relatorios/services.py:315`, `:349`; `app/relatorios/views.py:426`; `app/inteligencia/views.py:14`, `:90`, `:268`, `:543`; `app/ferias/management/commands/alertar_ferias_vencendo.py:31`; `app/ferias/situacao.py:192`.
- Foram observados 0 vencidos entre 28 períodos em três empresas na sonda histórica. Colabs e dias atuais, arquivo da sonda citada e dinheiro exportado [nao verificado]. Repetir a sonda no mesmo recorte e também comparar por PK o serviço atual e `vencendo/status_de_periodo` no mesmo dia, preservando empresa/colab, com distintos, saldos e atraso. O backlog só reabre com ≥10 colabs na mesma sonda. `app/docs/BACKLOG.md:769`; `app/docs/CORTES.md:535`; `CLAUDE.md:233`.
- Se reabrir, o menor diff do núcleo é filtrar os candidatos pelo `vencendo` com o mesmo relógio e preservar a interface QuerySet, mais os leitores que repetem SQL para o mesmo pedido (`app/ferias/views.py:64`, `app/relatorios/services.py:318`) e exibição separada de vencidos no JSON (`app/api/views_mensageria.py:951`, `:1103`). Nenhum escritor de período precisa mudar. RED com saldo 10 e ciclo encerrado: limite ontem/status armazenado `adquirido` → só vencido, hoje ou +60 → vencendo, +61 → fora; saldo zero → concedido; ciclo corrente → em curso; `em_curso` armazenado mas `adquirido` pelo juiz entra. Mutante: restaurar filtro SQL velho ou omitir classe de vencido. `app/ferias/models.py:65`, `:255`; `app/ferias/services.py:256`; `app/ferias/test_services_leitura.py:61`. Sem alteração em PAR ou LOST no recorte.

### RC1-3 — FECHA SEM OBRA

- Texto do DP já diz até três frações e uma ≥14. `AgendamentoFerias.clean` consulta o juiz puro, exige uma ≥14 e ≤3 frações ativas. Aceita, por exemplo, 20+10 e, se o restante da porta permite, 14+2. O piso de cinco ficou em outro corte. `app/templates/ferias/agendar.html:10`; `app/ferias/models.py:251`, `:264`, `:357`; `app/ferias/test_frac5_texto_agendar.py:34`; `app/docs/CORTES.md:536`, `:544`.
- Censo do caminho: tela individual `app/ferias/views.py:289`, `:339` e lote `:639` → escritor `app/ferias/services.py:563`, `:588` → `_validar_agendamento` em `app/ferias/views.py:246` → `checar_fracionamento` em `app/ferias/services.py:321` → `clean`. Avisos usam `app/ferias/situacao.py:220`, `:341`, com operador via `app/api/views_mensageria.py:776`, `:794`, `:815`; pedido do colab, ao ser aprovado, materializa com `full_clean` em `app/ferias/services.py:765`, `:802`. Remarcação/correção usa `_trocar_janela`, com verificação de saldo, e o histórico tem porta própria. Esses escritores materializam ausência de férias, mas o RC1-3 encerrado não pede mudanças neles. `app/ferias/services.py:511`, `:537`, `:711`, `:733`, `:743`; `app/ferias/models.py:389`.
- O registro histórico fala em cinco agendados, nenhum <5 dias. Distintos, dias, frota atual e dinheiro exportado [nao verificado]. Sonda read-only por PA, agendamentos `agendado/em_gozo/concluido`, listar as frações pela função real e usar `violacoes_de_fracionamento`; medir também os casos <5, dias desses registros e colaborador/dia, sem interpretar o piso como vigente no juiz. `app/docs/CORTES.md:544`; `app/ferias/situacao.py:115`; `app/ferias/models.py:264`.
- O selo já contém REDs de 20+10 aceito, 13+10 rejeitado, quatro frações rejeitadas, três aceitas e 14+2 sem promessa de cinco na tela. Mutantes: `max` por `min`, `>3` por `>=3`, ressuscitar a frase da menor fração, acrescentar promessa de cinco na tela. `app/ferias/test_frac5_texto_agendar.py:34`, `:43`, `:49`. As CCTs posteriores anotam divergência com a regra genérica por instrumento (PR000573 duas/10 e PR000687 três/14/demais≥5), enquanto o corte do item segue textual. `app/docs/LEIS.md:529`, `:592`; `app/docs/CORTES.md:544`.

## 13/12 17:59 · sessao 114e6cfb1959 · - · - · origem=Ronald (tmux)

**RC1-6 — OBRA.** A montagem já limita o TXT a `aberto` e `aprovado` nas duas origens, mas o juiz ainda pode declarar `entra` para um `FechamentoMensal` com status `exportado`. O PDF conta `entra_set` antes do filtro e o fechamento usa o veredito para o tique. Os dois avisos de tela ainda dizem que o status não decide. [app/folha/export.py:799–840,876–903,965–969](app/folha/export.py), [app/ponto/models.py:402–414](app/ponto/models.py), [app/folha/validacao_pdf.py:65–66,94](app/folha/validacao_pdf.py), [app/ponto/services/fechamento_lista.py:32–41,77](app/ponto/services/fechamento_lista.py), [app/templates/folha/exportar.html:13–19](app/templates/folha/exportar.html), [app/templates/folha/index.html:58–64](app/templates/folha/index.html).

Mover a decisão para `classificar_export`, preservar os itens e as `travas_aprovacao`, e consumir os IDs decididos na ordem atual da montagem. O POST ainda precisa da guarda independente do carimbo. Um motivo de exclusão por status precisa de rótulo, destino no retrato e tratamento no tique. A obra não toca os arquivos paralelos do motor nem os de ausências. [app/docs/CORTES.md:539](app/docs/CORTES.md), [app/folha/export.py:828–843,951–964,1075–1106](app/folha/export.py), [app/folha/views.py:155–172,219–225](app/folha/views.py), [app/folha/retrato_folha.py:241–256](app/folha/retrato_folha.py), [app/templates/ponto/_fech_linha.html:15–20](app/templates/ponto/_fech_linha.html).

Sonda sem escrita na mesma foto por empresa/competência, com gravado e objetos em memória usados pela produção. Medir colaboradores cujo veredito difere das matrículas emitidas, linhas e rubricas, além de dias apenas para os registros de falta. Comparar os bytes canônicos e conferir conteúdo, hash e vigência do acervo 09/10. Dinheiro errado já exportado ou importado [nao verificado]. O corte geral mais recente distinguiu a 09 guardada da 10 sem guarda, enquanto RC1-6 exige que nenhuma das duas mude neste trabalho. [app/folha/views.py:183–188,237](app/folha/views.py), [app/folha/export.py:47,184,224,551–579,851–855](app/folha/export.py), [app/folha/services/vigia_txt.py:207,231–232,287,315](app/folha/services/vigia_txt.py), [app/docs/LEIS.md:160–161](app/docs/LEIS.md), [app/docs/CORTES.md:539](app/docs/CORTES.md).

RED com três fechamentos elegíveis e rubrica homologada, um de cada status, nas duas origens. Só os dois permitidos recebem `entra` e emitem linhas. Com objetos em ordem inversa à nominal, o TXT conserva a ordem original e os bytes. O selo de fronteira acusa reintrodução do filtro no montador, mesmo redundante. O mutante de admissão de `exportado` e o de reordenação também devem cair. O selo antigo exige que o juiz ignore o status e que os três continuem contáveis, por isso muda a primeira expectativa e preserva a segunda. [app/folha/export.py:799–843,898–903](app/folha/export.py), [app/folha/tests/test_classificar_export.py:206–268](app/folha/tests/test_classificar_export.py), [app/folha/tests/test_retrato_folha_quadros.py:315–329](app/folha/tests/test_retrato_folha_quadros.py).

## 13/12 17:57 · sessao 3701598e489a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir as remissões do índice | onde: app/docs/LEIS.md:415

**BLOQUEIA — classificação das remissões.** Os 138 IDs são literais, únicos e coincidem com os ausentes da base reconstruída pelo anexo. Os 17 destinos existem. A leitura dos 138 cortes encontrou divergências nos dois sentidos. `x_diff_indice_contra_main.txt:5`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:520`

- **Faltam setas.** `E3-V10-E-A-PROXIMA`, no item substituído, → L-129. `CORTES-F2-F9-1611`, item 7, e `COMPLEMENTO-2-POUSOS-CONDICIONAIS-1611`, item 1, → L-130. `TRAVA-E-SITIO-1911`, item 1, → L-020. `VETO-EC-NONE + JUIZ-MOTIVO-DO-VETO`, na decisão sobre furo, → L-093. `LEIS-AGRUPA-87-0612-1900`, itens 4 e 7, → L-025 e L-085, respectivamente. `app/docs/CORTES.json:1497`, `app/docs/LEIS.md:151`, `app/docs/CORTES.json:1807`, `app/docs/CORTES.json:1855`, `app/docs/LEIS.md:153`, `app/docs/CORTES.json:1815`, `app/docs/LEIS.md:71`, `app/docs/CORTES.json:1757`, `app/docs/LEIS.md:113`, `app/docs/CORTES.json:2530`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:119`
- **Sobram setas.** `DST-L2-1800`, `JUIZ-TEM-GPS-NASCE`, `LU-22` e `LAUDO-3010-JUIZ-DA-ACAO-DO-ADMIN` declaram uso de autoridade comum. `FIO-E0-V4-E2 (LEI-TRANCA-E2-JUIZ)` cita L-002 e L-051 como base da forma em lote. `NOTURNO-A-JANELA-NO-DIA-DO-TURNO-2411-0210` autoriza a troca da âncora no motor. Pelo critério desta volta, ficam só com o ID. `app/docs/CORTES.json:1991`, `app/docs/CORTES.json:1792`, `app/docs/CORTES.json:1687`, `app/docs/CORTES.json:1771`, `app/docs/CORTES.json:1729`, `app/docs/CORTES.json:2446`
- **Seletores.** O m8 preservou as setas e os seletores do m7. A seta de `E3-V10-COMPLEMENTO-L129` cabe no item 2, que se declara par da lei. O histórico da substituição desse item fica dispensado pelo laço. O ADR 0002 D4 e a lei da cauda das 20:38 são decisões explícitas com fonte na cópia. Seus equivalentes `L-NNN` estão [nao verificado]. `x_diff_m8.txt:51`, `x_laco_m6.md:17`, `app/docs/LEIS.md:531`, `app/docs/LEIS.md:554`, `app/docs/CORTES.json:1525`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1778`, `app/docs/ADR/0002-celula-e-o-dia.md:21`, `app/docs/CORTES.json:2430`, `app/docs/PROMPTS.md:2857`

**Delta e leitores.** Contra a base do anexo, o diff só acrescenta entradas. Texto, números e ordem anteriores conferem. O selo lê o primeiro ID entre crases. Inventário e selo de sítio leem a tabela. Publicação e anexo repassam o texto para raspagem. Esses leitores prescindem das descrições retiradas. `x_diff_indice_contra_main.txt:5`, `bin/tests/test_leis_indice.sh:37`, `app/folha/tests/_inventario_bateria.py:139`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/relato.sh:232`, `bin/raspar_publico.py:28`, `bin/codex_pergunta.sh:880`

**Prova.** Índice, mapa de juízes e inventário passaram na cópia. Execução na main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

## 13/12 17:53 · sessao 30bcad1c2916 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e a suíte | onde: app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:260

O verde é da sonda em memória. Na base, o B22 retornou `(0, 0, 0.0)` para abertos, trabalhado e minutos em FT. O motor colocou o aberto de 03/09 em `periodos_ft`, e `leitura()` só contava `periodos`. A cura soma os abertos das duas listas, conforme o corte RAZAO-FT-0412-0840. `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/tests/test_o280_bateria_da_lei.py:175` · `app/docs/PROMPTS.md:3477` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:260`

As três marcas do B22 agora recebem PK por `_b_seg`, com os mesmos horários. O teste usa o `id` da fixture como gabarito e confere se o adaptador publicou `(03/09/2026, 3)`. O diff ficou nos dois arquivos de teste autorizados e preservou os gabaritos numéricos. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:188` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:238` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:261` · `app/ponto/adaptador_motor.py:114`

**Quem mais lê.** B27b, FN1/FN2/FD6 e os três pontos do BOB conservaram a contagem na sonda. A tabela inteira passou. Nas 244 chamadas comparadas da bateria, nenhuma mudou de contagem. Há também importações em S6 Intermitente e Feriado sem limite do suprimido, cujas chamadas alcançadas na sonda conservaram os resultados. A suíte Django integral e os caminhos dependentes de banco ficam [nao verificado]. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:250` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:403` · `app/ponto/tests/test_o280_bateria_da_lei.py:5811` · `app/ponto/tests/test_o280_bateria_da_lei.py:5835` · `app/ponto/tests/test_o280_bateria_da_lei.py:5862` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:144` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:150` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:175` · `app/ponto/tests/test_s6_intermitente_feriado.py:50` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:26`

**Mutante 1.** Volta a contar só `periodos`. Na sonda, o B22 voltou a falhar com `(0, 0, 0.0)` em vez de `(1, 0, 0)`. O diff passou em `git apply --check` na raiz da cópia. `app/ponto/tests/test_o280_bateria_da_lei.py:175` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:260`

```diff
--- a/app/ponto/tests/test_o280_bateria_da_lei.py
+++ b/app/ponto/tests/test_o280_bateria_da_lei.py
@@ -172,7 +172,7 @@
     return {
         'pares': len(ps),
         'ft': len(fts),
-        'abertos': sum(1 for p in ps + fts if getattr(p, 'turno_aberto', False)),
+        'abertos': sum(1 for p in ps if getattr(p, 'turno_aberto', False)),
         'trab': _s('minutos_trabalhados'),
         'ft_min': _s('minutos_trabalhados', fts),
         'intra_indenizada': _s('minutos_intrajornada_indenizada'),
```

**Mutante 2.** Restaura as três marcas sem PK, com os mesmos `id` e horários. Na sonda, a contagem passou e a asserção da anomalia recebeu `[]` em vez de `[(03/09/2026, 3)]`. O diff também passou em `git apply --check`. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:238` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:261`

```diff
--- a/app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py
+++ b/app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py
@@ -235,9 +235,7 @@
         """Os dois casos cuja batida depende do dia escolhido na hora."""
         d = self.dia_de(k)
         if cid == 'B22':
-            return d, [self._b_seg(d, 19, 0, 0, 'E', pk=1, com_pk=True),
-                       self._b_seg(d, 7, 0, 0, 'S', off=1, pk=2, com_pk=True),
-                       self._b_seg(d, 7, 5, 0, 'E', off=1, pk=3, com_pk=True)]
+            return d, _bats(d, (19, 0, 'E'), (7, 0, 'S', 1), (7, 5, 'E', 1))
         if cid == 'B23':
             return d, _bats(d, (19, 0, 'E'), (1, 0, 'S', 1), (2, 0, 'E', 1),
                             (7, 0, 'S', 1), (7, 30, 'E', 1))
```

## 13/12 17:50 · sessao ccb9ad0c5a14 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: corrigir a identidade da transicao e o prazo em voo | onde: bin/colher_rc.py:125

**BLOQUEIA**

1. **K1 — RED pode medir o teste errado.** A suite reconhece `test*.py`, mas a montagem do RED exclui `teste_regra.py` fora de `tests/`. Reproduzi em memória o falso `red_sem_teste`. O `--only` também segue para a pista sem vínculo com os testes enxertados. `bin/suite.sh:319`, `bin/acorda.py:46`, `bin/acorda.py:579`, `bin/acorda.py:614`
2. **K2/K5 — recibo de outra publicação ainda abre fase.** Reproduzi em `_prepara`: uma fase A nova vence sem gatilho e a colheita aceita o recibo da volta antiga com o mesmo SHA. ACORDA exige o trio SHA, publicação e mtime do gatilho. A colheita usa o último `LANCADO` da obra e compara o mtime do recibo com a publicação antiga. A recusa de SHA diferente e o caso do recibo rápido passaram em memória. `bin/colher_rc.py:125`, `bin/colher_rc.py:188`, `bin/acorda.py:337`, `bin/tests/test_acorda_cadeia_v2.sh:169`
3. **K3 — a leitura ainda diverge.** Quebra entre elos é recusada. Com espaço extra antes do primeiro elo, `--confere` saiu 2 e `_plano` aceitou o mesmo valor, pois aplica `strip()` antes do juiz. A colheita usa essa leitura. `bin/acorda.py:168`, `bin/acorda.py:234`, `bin/colher_rc.py:170`
4. **K6 — 180 s limita o GO local.** A fase A pode exceder o prazo: a volta tem registro de 1.359 s, e a espera SSH segue sem o prazo da publicação. A etapa em voo continua após o vencimento e pode terminar mesmo se a colheita trocar o plano. Reproduzi `fase_concluida` com recibo aos 200 s. A trilha pode registrar `DEVOLVIDO` por prazo e depois por conclusão. A espera única lista `OBRA PARADA` quando falta gatilho, mas pode silenciar enquanto vê job ou lease viva. `app/docs/RELATO.md:3374`, `bin/acorda.py:479`, `bin/suite.sh:716`, `bin/acorda.py:353`, `bin/acorda.py:517`, `bin/colher_rc.py:188`, `bin/rc_sem_colher.py:673`
5. **A prova deixa resíduos.** Em saída normal e erro após o `worktree add`, o `finally` remove o worktree e o contexto remove a pasta. Morte por sinal pode deixar ambos. A suite cria `refs/pista/<sha>` e a limpeza da prova não a remove. O censo de disco classifica o prefixo `wt-*` como cópia. O wrapper exige o nome exato, com seis dígitos no fim. `bin/acorda.py:608`, `bin/codex_admissao.py:139`, `bin/suite.sh:636`, `bin/disco_estado.py:121`, `bin/codex_pergunta.sh:660`
6. **K7 — infra ainda pode virar vermelho.** Executei a decisão da volta isolada: 71 e 75 passam com Ruff 0, mas Docker/Ruff 125 junto de suite 71 vira 1. Suite 2 sozinha também vira 1, e o selo exige esse resultado. `bin/volta_intermediaria.sh:35`, `bin/volta_intermediaria.sh:64`, `bin/tests/test_volta_intermediaria_rc.sh:24`

**FILA**

- A trava serializa os disparos da ACORDA, mas dois construtores da mesma obra podem publicar `construindo`. O segundo substitui o primeiro, que pode chegar ao commit antes de descobrir a troca. `bin/acorda.py:497`, `bin/codex_pergunta.sh:616`, `bin/codex_pergunta.sh:1198`
- Cauda sem quebra de linha derruba a passagem inteira e o leitor a ignora. Reproduzi ambos em memória. Se o executor morre após `LANCADO` e antes do recibo, a passagem aguarda até o prazo e não relança. `bin/acorda.py:509`, `bin/rc_sem_colher.py:308`, `bin/acorda.py:337`

**Pista e leitores.** O worktree derivado compartilha o Git comum. A suite publica a ref e pede o SHA derivado à pista. Sem ID válido em nenhuma pista, sai 71 sem VM. A chegada efetiva nesse hash está [nao verificado]. `bin/acorda.py:610`, `bin/suite.sh:564`, `bin/suite.sh:636`, `bin/suite.sh:638`, `bin/suite.sh:829`

A porta escreve os seis campos do `PROXIMO.md` e a colheita instala o candidato. `_le_plano` lê os caminhos relativos à obra e o SHA do commit. O executor escreve `rc=N`. ACORDA lê o primeiro token, a lista extrai o número por regex e a marca V6 usa `HH:MM` do mtime. ACORDA escreve a trilha com hora local, caminhos relativos à raiz, geração e detalhe. A espera usa prova no plano armado e hora inteira no legado. A colheita aplica a regra própria do item 2. `bin/codex_pergunta.sh:602`, `bin/colher_rc.py:225`, `bin/acorda.py:227`, `bin/acorda.py:248`, `bin/acorda.py:365`, `bin/acorda.py:459`, `bin/rc_sem_colher.py:223`, `bin/rc_sem_colher.py:297`, `bin/rc_sem_colher.py:411`, `bin/colher_rc.py:157`

**K4 e selos.** A porta real devolveu 2 com `CODEX_ARMADO nao` e a causa da pergunta ilegível. `JUIZ-FECHADA` e `PROIBIDOS` seguem iguais no delta fornecido. O caso dedicado a mutante 71 saiu, embora RED 71 continue coberto. `hashlib` é usado no digest do patch. Dez casos em memória passaram. Selos completos, pista real, aceite em 2 h, interface, laudo j2, relatório j3 e censo completo de órfãos [nao verificado]. `bin/codex_pergunta.sh:121`, `bin/codex_pergunta.sh:142`, `bin/codex_pergunta.sh:289`, `bin/tests/test_acorda.sh:957`, `bin/acorda.py:648`, `bin/tests/test_acorda_cadeia_v2.sh:113`

## 13/12 17:49 · sessao f4a804bcf6fb · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir as remissões a leis no índice | onde: app/docs/LEIS.md:491

**BLOQUEIA — remissões ficaram no bloco ATO.** `CORTE-DESACOPLA-1135-TETO-4-CONSTRUTORES` emenda expressamente a L-126. `LU-17` decide o motivo pela L-007. `E3-V10-DEGRAU-DONO-E-PORTA` aplica a L-129 nos itens 1 e 4. As três entradas ficaram só com o ID. `app/docs/LEIS.md:419`, `app/docs/LEIS.md:436`, `app/docs/LEIS.md:491`, `app/docs/CORTES.json:1533`, `app/docs/CORTES.json:1652`, `app/docs/CORTES.json:2230`

**Delta.** Os 138 IDs são exatamente os ausentes da base do anexo, literais e sem duplicatas. As dez setas exibidas têm lastro e destino existente. A m7 preservou essas setas e os seletores de lei anteriores. As referências a itens substituídos que saíram eram histórico dispensado pelo laço. O diff contra a base só acrescenta entradas, preservando texto, numeração e ordem anteriores. `x_diff_indice_contra_main.txt:2`, `x_laco_m6.md:14`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:537`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1525`, `app/docs/CORTES.json:1975`

**Leitores.** O selo extrai o primeiro ID entre crases. O inventário e o selo de sítio leem a tabela de leis. A publicação copia o texto para raspagem. Nenhum desses leitores depende das descrições retiradas. `bin/tests/test_leis_indice.sh:37`, `app/folha/tests/_inventario_bateria.py:139`, `bin/tests/test_lei_protege_sitio.sh:66`, `bin/relato.sh:232`, `bin/raspar_publico.py:28`

**Prova na cópia.** Índice e mapa de juízes verdes. Selo do inventário, execução na main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`

## 13/12 17:46 · sessao 412cbcb097c0 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suíte, RED e mutantes, seguido do opus verificador | onde: app/ponto/tests/test_par_pelo_turno_he_c40.py:40

- **F3b.** A releitura pulava a redistribuição no dia só de FT e deixava `480/480/True` nos campos de HE. Agora o período conserva **480 min de FT** e publica **`0/0/False`**. A decisão publicada pelo motor preserva a dobra C9 autorizada de **540 min**. Os leitores do censo são a bateria F3b e o controle C24. `app/ponto/calculador/periodo.py:826` · `app/ponto/motor_calculo_v2.py:2178` · `app/ponto/tests/test_o280_bateria_da_lei.py:4370` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:109`
- **Sombra C9.** A regra legada derivava a HE pelo previsto e ancorava o recorte noturno na base. A alimentação agora soma as faixas já publicadas pelo motor. A antecipação e a cauda com pausa chegam com **2 h de HE50 e 2 h de HE100** cada, inclusive com o desdobramento noturno publicado. Os campos existentes bastaram. A mesma porta atende o fechamento e o DIFF. `app/ponto/calculador/alimentacao.py:116` · `app/ponto/calculador/alimentacao.py:623` · `app/ponto/calculador/regras.py:886` · `app/ponto/motor_calculo_v2.py:1696` · `app/ponto/services/fechamento.py:1533` · `app/ponto/management/commands/diff_calculador.py:416`

**RED-CERTO.** Os dois testes novos falharam antes da cura e passaram depois. Apliquei e reverti os mutantes abaixo com `git apply`. O primeiro restaurou `480/480/True`. O segundo restaurou **3 h de HE100** na antecipação e **0 h de HE50** na cauda. No recorte final, **11 testes passaram** em memória, com substitutos para dependências do Django e sem banco. A suíte integral, o Ruff, as lavras com banco, o TXT e o efeito em produção ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c40.py:54` · `app/ponto/tests/test_par_pelo_turno_he_c40.py:98` · `app/ponto/tests/test_feriado_um_juiz_porta.py:970` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1026`

**Mutante F3b — remove a zeragem do dia só de FT.** `app/ponto/calculador/periodo.py:826`

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -824,14 +824,6 @@
                 if _pt.atraso_min or _pt.antecipada_min:
                     censo.dias_pontualidade += 1
         if not _trabalho:
-            for p, _ in _folga:
-                # F3b (corte de 19/09). A dobra autorizada viaja com a publicação do motor.
-                if (getattr(p, 'c9', None) and getattr(p, 'dobra_do_ciclo', False)) or any(
-                        medida.ponta.decisao == 'autorizado' for medida in getattr(p, 'medidas_das_pontas', ())):
-                    continue
-                p.minutos_extra = p.minutos_extra_50 = p.minutos_extra_100 = p.minutos_extra_100_feriado = 0.0
-                p.minutos_extra_50_noturna = p.minutos_extra_100_noturna = 0.0
-                p.hora_extra_100 = False
             continue
         censo.dias += 1
         if not float(getattr(regua, 'previsto_min', 0) or 0) and any(d.minutos_trabalhados > 0 for _, d in _trabalho):
```

**Mutante C9 — corta o transporte na chamada da regra.** `app/ponto/calculador/alimentacao.py:658`

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -655,7 +655,7 @@
             pontualidade=_pont,
             ausencia_inteira=(dias_com_ausencia_inteira or {}).get(k),
             parciais=(_parciais_com_ponta or {}).get(k), intra_publicada=_intra,
-            he_publicada=_he_publicada)
+            he_publicada=None)
         if _cxr:
             rubrica.detalhe['cadastro_x_realidade'] = _cxr
         if k in _retidos and _he_publicada is None:
```

## 13/12 17:45 · sessao 325f5a2a1509 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar mypy, selo do calendário e suíte integral | onde: app/ponto/tests/test_par_pelo_turno_he_c39.py:33

A sonda registrou 56 consultas no calendário, com teto 55. O `SELECT` de `DecisaoHE` e os dois comandos do savepoint vinham da leitura que `calcular_mes` disparava na entrada. Apliquei a D1 da he_c39 ao instante da foto, que o v5.2 descreve como o início do cálculo. Agora a primeira pergunta carrega a foto e a apuração seguinte começa com o estado limpo. Uma falha passa pelo mesmo savepoint e gera um aviso por dia consultado. O teto continua 55. [x_diagnostico.txt:5, x_contrato_v5_2.md:9, app/ponto/motor_calculo_v2.py:1630, app/ponto/motor_calculo_v2.py:1651, app/ponto/motor_calculo_v2.py:2621, app/core/tests/test_selo_performance.py:257]

**Censo.** O outro leitor em produção é `_dia_sem_previsto_fora_da_janela`, que verifica o mapa na guarda do feriado depois de perguntar pelo dia. Também há leituras diretas nos testes de feriado, herança e falha de consulta. O arquivo de mutantes contém a guarda como texto. [app/ponto/motor_calculo_v2.py:1737, app/ponto/motor_calculo_v2.py:1768, app/ponto/tests/test_feriado_um_juiz_porta.py:859, app/ponto/tests/test_ramo2_heranca_vao.py:114, app/ponto/tests/test_feriado_l097_c11.py:139, app/ponto/tests/test_feriado_l097_c11.py:185, app/ponto/tests/test_feriado_l097_c11.py:193, app/ponto/tests/feriado_um_juiz_mutantes.py:471]

**Tipagem e catracas.** `ultima_por_tipo` recebeu `dict[str, datetime.datetime]` e `marcas_julgadas` recebeu `set[tuple[str, int] | None]`. O medidor encontrou 8 pareadores e 52 derivações de dia, nos limites registrados, com A1/A2 em 5/13 e B1/B2 em 49/169. A composição ficou em 63. Entraram `copiar_batida_para_parear` e `identidade_da_batida`, saíram `folgas_do_periodo` e `_geometria_do_plantao`. Em `A2_menos_A1` entraram `segmentos_do_motor` e `reler`. [app/ponto/motor_calculo_v2.py:1071, app/ponto/adaptador_motor.py:87, app/core/tests/test_medida_turno_do_par.py:138, app/core/tests/test_medida_turno_do_par.py:140, app/core/tests/test_medida_turno_do_par.py:330]

**RED local.** Na base, os três testes novos falharam porque houve uma consulta sem pergunta, o primeiro dia recebeu 240 em vez de 270 minutos, e a consulta com falha ocorreu antes da primeira pergunta. Na cópia curada, passaram 52 testes em memória com interfaces do Django simuladas, incluindo os três novos, as catracas e as regressões do feriado. Mypy nesta cópia, contagem SQL do calendário, rollback em banco e suíte integral ficam [nao verificado]. [app/ponto/tests/test_par_pelo_turno_he_c39.py:23, app/ponto/tests/test_par_pelo_turno_he_c39.py:38, app/ponto/tests/test_par_pelo_turno_he_c39.py:55, app/ponto/tests/test_par_pelo_turno_he_c39.py:86, app/core/tests/test_medida_turno_do_par.py:49, app/ponto/tests/test_feriado_l097_c11.py:185]

**Mutantes.** Cada trecho abaixo é um patch independente para `git apply` a partir da raiz da cópia. Os três passaram em `git apply --check` e produziram, em memória, respectivamente uma consulta sem pergunta, duas consultas na mesma apuração e quatro avisos para dois dias. [app/ponto/tests/test_par_pelo_turno_he_c39.py:38, app/ponto/tests/test_par_pelo_turno_he_c39.py:54, app/ponto/tests/test_par_pelo_turno_he_c39.py:90]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2628,6 +2628,7 @@
         self._he_decisoes_lidas = False
         self._falha_decisoes_he = None
         self._dias_decisao_he_desconhecida.clear()
+        self._carregar_decisoes_he()
         # O89: a partir daqui o motor trabalha na COPIA, nunca na lista do chamador.
         batidas = batidas_apuraveis(None, batidas=self._copia_de_trabalho(batidas))
         resultado = ResultadoMes(colaborador_id=colaborador_id or 0)
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1649,7 +1649,7 @@
             colaborador_id=colaborador_id).only('data', 'estado')}
 
     def _decisao_he_no_dia(self, dia):
-        if self._he_decisoes is None and self._falha_decisoes_he is None:
+        if self._falha_decisoes_he is None:
             self._carregar_decisoes_he()
         if self._falha_decisoes_he:
             if dia not in self._dias_decisao_he_desconhecida:
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1652,7 +1652,7 @@
         if self._he_decisoes is None and self._falha_decisoes_he is None:
             self._carregar_decisoes_he()
         if self._falha_decisoes_he:
-            if dia not in self._dias_decisao_he_desconhecida:
+            if self._falha_decisoes_he is not None:
                 self._dias_decisao_he_desconhecida.add(dia)
                 cid = getattr(self, '_colab_do_calculo', None) or getattr(
                     getattr(self, '_ec', None), 'colaborador_id', None)
```

O mutante das catracas restaura os registros da base. `git diff -R HEAD -- app/core/tests/test_medida_turno_do_par.py | git apply` aplica essa reversão, que derrubou as duas catracas em memória. O mutante de tipagem restaura as duas inicializações sem anotação. O patch abaixo passou em `git apply --check`. Seu RED no mypy fica [nao verificado] nesta cópia. [app/core/tests/test_medida_turno_do_par.py:515, app/core/tests/test_medida_turno_do_par.py:639, x_diagnostico.txt:1]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1068,7 +1068,7 @@
 
         batidas.sort(key=lambda b: (localizar(b.timestamp), identidade_da_batida(b)))
         limpas = []
-        ultima_por_tipo: dict[str, datetime.datetime] = {}
+        ultima_por_tipo = {}
         ultimas_antes_do_instante = {}
         tipo_oposto = {'E': 'S', 'S': 'E'}
         instante_anterior = None
--- a/app/ponto/adaptador_motor.py
+++ b/app/ponto/adaptador_motor.py
@@ -84,7 +84,7 @@
     vistos = set()
     envelopes_registrados = set()
     envelopes_com_blocos = []
-    marcas_julgadas: set[tuple[str, int] | None] = set()
+    marcas_julgadas = set()
     avisadas = set()
 
     def registrar(par, turno, intervalo):
```

## 13/12 17:44 · sessao 118a4c629a28 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: retirar as descrições manuais dos 138 IDs | onde: app/docs/LEIS.md:469

**1. Regra.** Basta o ID literal no bloco cabível, com a seta quando houver remissão a lei. A lei viva e o aval dispensam resumo do corte e histórico de alterações. Na parte anterior às inclusões, a cópia mostra ID puro (`RESPOSTAS-1711-1005`), descrição e substituição (`SIMPLIFICA-V3-2211-1726`), seta simples (`AUTORIZACAO-PREVIA` → L-008) e seta por item (`PLANO-PADROES`, i e ii). `app/docs/LEIS.md:54`, `app/docs/LEIS.md:215`, `app/docs/LEIS.md:225`, `app/docs/LEIS.md:539`, `app/docs/LEIS.md:554`, `app/docs/CORTES.md:3`, `x_aval.txt:1`

**2. Pelo 7b, um bloqueio e três itens de fila.** O bloqueio é a informação incorreta introduzida nesta volta. As três omissões dizem respeito ao histórico de remissões. `CLAUDE.md:162`, `x_verif_m6.md:5`

- **TRAVA-E-SITIO — fila.** A linha aponta para o texto original. A troca da ordem da trava e a revogação da reserva de cota estão registradas. `app/docs/LEIS.md:456`, `app/docs/BACKLOG.md:887`
- **POUSOS-CONDICIONAIS e complemento 1 — fila.** As linhas remetem ao que os cortes registraram. A correção da condição 3 e a exigência de suíte própria do LOTE7 na VM constam do complemento 2. `app/docs/LEIS.md:459`, `app/docs/LEIS.md:460`, `app/docs/CORTES.json:1855`
- **O10-D — bloqueio.** A m6 afirma que o aval de pouso está no corte. O corte autoriza construir e exige um `!` posterior de escala para pousar. `app/docs/LEIS.md:469`, `app/docs/CORTES.json:1921`
- **E3-V10-QUAL-MAIN — fila.** A seta para L-129 continua correta. A linha remete às condições originais. A releitura da condição 1 e a retirada da trava da condição 4 constam dos cortes seguintes. `app/docs/LEIS.md:151`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1533`

**3. REDUZIR ESCOPO.** O mesmo arquivo passou de dois bloqueios para quatro no laudo. Continuar custa revisar resumos e sucessores corte a corte. Reduzir custa uma conferência das 138 entradas e perde atalhos de leitura. Redesenhar custa alterar e provar outro formato ou selo. A redução cabe no aval e usa formatos existentes. `CLAUDE.md:212`, `x_verif_m5.md:1`, `x_verif_m6.md:1`, `x_aval.txt:1`, `app/docs/LEIS.md:225`

**4. Forma exata.** Use `` - `<ID literal>` `` para cada ID do `CORTES.json` ausente dos dois blocos do índice na base `96ad814d3`. As setas desses IDs entram na regra. Preserve a seta, o destino e o seletor de item, quando houver. Retire só a descrição manual. A composição exata do conjunto na base Git está [nao verificado]. `app/docs/RELATO.md:3`, `bin/tests/test_leis_indice.sh:37`, `app/docs/LEIS.md:537`, `x_aval.txt:1`

**5. Próxima verificação.** Cobrar os 138 IDs no bloco correto, setas e itens fiéis, diff restrito a essas entradas e os três selos verdes na main. Dispensar resumos, atalhos de implementação e menção a cortes posteriores. O selo do índice passou na cópia. Main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:44`, `bin/tests/test_leis_indice.sh:92`, `x_aval.txt:1`

## 13/12 17:43 · sessao ab713d3ab77c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: contar abertos nas duas listas e dar PK à fixture B22 | onde: app/ponto/tests/test_o280_bateria_da_lei.py:175

### 1. Batidas, escala e resposta do juiz

A fixture usa a N12, escala 12×36 noturna, com marcos de **19:00–07:00**, intervalo previsto de **01:00–02:00** e **660 min previstos**. A âncora é 01/08/2026. A busca começa em 01/09 e, pela fase do vínculo sem foto de folga, encontra **D = 02/09/2026**, dia de trabalho, e **D+1 = 03/09/2026**, folga. `app/ponto/tests/test_o280_bateria_da_lei.py:1119–1123` · `app/ponto/tests/test_o280_bateria_da_lei.py:1213–1225` · `app/escala/models.py:1291–1303`

| Marca da fixture | Resposta do juiz |
|---|---|
| `id=1`, **E 19:00 em D** | Entrada do turno de D, pareada com a marca 2. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:231–235` · `app/ponto/turnos.py:1441–1458` |
| `id=2`, **S 07:00 em D+1** | Saída do mesmo turno, atribuído a D. Fecha **720 min**, sem pausa julgada. O motor indeniza **60 min** de intervalo. `app/ponto/turnos.py:297–320` · `app/ponto/turnos.py:1502–1505` · `app/ponto/motor_calculo_v2.py:3233–3240` |
| `id=3`, **E 07:05 em D+1** | Entrada de outro turno, **aberto em D+1**, sem saída. O adaptador publica a pergunta “Entrada sem saída em 03/09 07:05.” em `anomalias`. `app/ponto/turnos.py:1508–1509` · `app/ponto/adaptador_motor.py:99–115` |

### 2. Listas antes e depois da releitura

- **Janela de D.** O par 1–2 entra em `periodos`, com 720 min trabalhados e 60 indenizados. O aberto 3 fica fora da janela pela guarda do fim. `periodos_ft` fica vazia. `app/ponto/motor_calculo_v2.py:2852–2876` · `app/ponto/motor_calculo_v2.py:2913–2939`
- **Janela de D+1.** O par 1–2 fica fora pela guarda do início. O aberto 3 conserva o dia do juiz porque a herança exige que o candidato tenha saída. O 12×36 publica `turno_aberto=True` e zero minutos. O vínculo responde folga, então o ramo de `:2913` marca `folga_trabalhada=True` e o `append` de `:2937` põe o aberto em `periodos_ft`. `periodos` fica vazia. A pergunta já está em `anomalias`, lista própria. `app/ponto/motor_calculo_v2.py:2717` · `app/ponto/motor_calculo_v2.py:2782–2788` · `app/ponto/motor_calculo_v2.py:2852–2871` · `app/ponto/motor_calculo_v2.py:2913–2939` · `app/ponto/motor_calculo_v2.py:3214–3221`
- **Depois de `reler`.** As listas conservam os mesmos períodos. A releitura percorre ambas e, ao encontrar o aberto de D+1, soma **1** em `censo.abertos` e segue adiante. `leitura()` conta abertos só em `periodos` e devolve **`(0, 0, 0.0)`**, contra **`(1, 0, 0)`** na asserção. `app/ponto/tests/test_o280_bateria_da_lei.py:4471–4478` · `app/ponto/calculador/periodo.py:615–622` · `app/ponto/calculador/periodo.py:653–655` · `app/ponto/calculador/periodo.py:847` · `app/ponto/tests/test_o280_bateria_da_lei.py:165–177` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:251–257`

### 3. Regra e primeiro desvio

A **L-088** manda tratar o furo como pergunta em aberto. A **L-115** só dá papel de saída à última batida pela posição quando há **pausa fechada antes dela**. Aqui o intervalo é previsto no cadastro e não foi batido. A E de 07:05 segue aberta. Pelo **R3**, o dia conserva a soma dos pares fechados: **720 em D** e **zero em D+1**, com um aberto em D+1. O corte **RAZAO-FT-0412-0840** manda expressamente contar abertos em `periodos` **e** `periodos_ft`. O primeiro desvio que produz o vermelho é a contagem da bateria em `:175`, que já dá zero antes da releitura. `app/docs/LEIS.md:122` · `app/docs/LEIS.md:158` · `app/docs/PROMPTS.md:376–377` · `app/docs/PROMPTS.md:3477` · `app/ponto/tests/test_o280_bateria_da_lei.py:175`

Há um segundo defeito encoberto pela primeira asserção. `_B` fornece `.id`, enquanto a asserção seguinte lê `b[-1].pk` e o adaptador preenche `batida_id` pelo `pk`. Na fixture atual, acessar `.pk` levanta `AttributeError` e a pergunta sai com `batida_id=None`. Com `pk=id` na fixture B22, a pergunta sai com **`(03/09/2026, 3)`**. `app/ponto/tests/test_o280_bateria_da_lei.py:105–123` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256–257` · `app/ponto/adaptador_motor.py:108–115`

### 4. Onde cabe a cura e o que compartilha o caminho

A cura mínima cabe em **`test_o280_bateria_da_lei.py:175`**, contando abertos nas duas listas, e em **`test_o287_leg2_absurdos_do_esmeril.py:234–235`**, dando PK às marcas do B22. O mesmo leitor atende B19, B23, B32, B-O271b e B-O276. A propriedade `ResultadoMes.turnos_abertos` repete a contagem incompleta. O escritor mensal e o espelho já entregam as duas listas ao juiz do dia aberto, e a prova de tela/PDF injeta um aberto em FT e cobra **1**. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:204–228` · `app/ponto/tests/test_o280_bateria_da_lei.py:2700` · `app/ponto/tests/test_o280_bateria_da_lei.py:2715` · `app/ponto/motor_calculo_v2.py:427–429` · `app/ponto/services/fechamento.py:1282–1288` · `app/ponto/services/espelho.py:357–369` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:333–356`

O ramo de classificação também recebe **FT fechada**, como B32 e C26. Mover abertos para `periodos` mudaria quem entra no crédito de trechos fechados do dia aberto e no laço de DSR. **F3b** passa pela mesma releitura com uma FT **fechada** e cobra outra coisa: zerar campos residuais de HE. Já **C24** exige preservar **540 min de dobra autorizada** em FT. A correção da contagem do B22 preserva esses caminhos. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222–228` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:119–137` · `app/ponto/motor_calculo_v2.py:2961–2965` · `app/ponto/motor_calculo_v2.py:3018–3020` · `app/ponto/tests/test_o280_bateria_da_lei.py:4355–4376` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:109–129`

### 5. Main `07659dc8a`

**O B22 antigo passa na sonda com o gabarito antigo. A exigência atual de um aberto em D+1 falha na main por outro caminho.** O juiz também dá a E de 07:05 a D+1. O motor antigo, porém, aplica a herança de **5 min** mesmo ao candidato sem saída e muda o dia do aberto para D. Na janela de D, os dois períodos caem em `periodos`, com **1 aberto, 720 trabalhados e 60 indenizados**, exatamente o que o teste antigo cobrava. Na janela isolada de D+1, a guarda descarta os dois períodos por estarem atribuídos a D. A pergunta do adaptador ainda traz D+1. A releitura mantém as listas. `07659dc8a:app/ponto/motor_calculo_v2.py:2660–2691` · `07659dc8a:app/ponto/motor_calculo_v2.py:2713–2716` · `07659dc8a:app/ponto/motor_calculo_v2.py:2776–2778` · `07659dc8a:app/ponto/adaptador_motor.py:72–80` · `07659dc8a:app/ponto/calculador/periodo.py:609–615` · `07659dc8a:app/ponto/calculador/periodo.py:647–649` · `07659dc8a:app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209–214` · `07659dc8a:app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245–250`

Executei em Python `-B`, em memória e sem gravar arquivos, o juiz, o motor, `reler` e `leitura` nas duas cópias, com cadastro equivalente e consultas substituídas por entradas em memória. Na cópia atual, repeti a sonda contando as duas listas e dando `pk=id` às marcas. As asserções de D, D+1 e do ID 3 passaram nessa sonda. Suíte integral, reprodução por porta de produção e efeito em dinheiro gravado ficam [nao verificado]. O B22 segue como vermelho da bateria, na fila indicada pela triagem. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245–257` · `x_triagem_he_c35.md:17` · `x_emenda_v3.txt:1`

## 13/12 17:42 · sessao c07f2ea53d58 · - · - · origem=Ronald (tmux)

O contador da bateria perde o aberto em `leitura`, que só conta `periodos`. A releitura passa pelas duas listas e conta o aberto no censo, sem trocar o recipiente. A gravação mensal e o espelho também leem as duas listas pelo juiz do dia aberto. [app/ponto/tests/test_o280_bateria_da_lei.py:165]( /home/ronald/codex_ws/70f0081206ec0b7128ebf13abe25af6c282c8dd1/app/ponto/tests/test_o280_bateria_da_lei.py:165) · `app/ponto/calculador/periodo.py:615`, `app/ponto/calculador/periodo.py:653`, `app/ponto/services/fechamento.py:1282`, `app/ponto/services/espelho.py:357`

A correção mínima da contagem cabe em `app/ponto/tests/test_o280_bateria_da_lei.py:175`. A fixture do B22 também precisa expor `pk=id` localmente para que a asserção seguinte receba a identidade 3. `_B` só oferece `id`, a asserção acessa `.pk` e o adaptador preenche `batida_id` pelo `pk`. Trocar a asserção isoladamente para `.id` perde a anomalia no filtro. `app/ponto/tests/test_o280_bateria_da_lei.py:105`, `app/ponto/tests/test_o280_bateria_da_lei.py:117`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:234`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256`, `app/ponto/adaptador_motor.py:112`

A classificação do motor atende também aos pares fechados em folga de B32, E6 e C26. Mover os abertos de FT para `periodos` também muda os candidatos ao crédito parcial e ao DSR. F3b percorre a mesma releitura como FT fechada e trata de campos monetários residuais. A prova C24 da c35 exige que os 540 de HE autorizada sobrevivam em FT. `app/ponto/motor_calculo_v2.py:2913`, `app/ponto/motor_calculo_v2.py:2962`, `app/ponto/motor_calculo_v2.py:3019`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222`, `app/ponto/tests/test_par_pelo_turno_he_c28.py:145`, `app/ponto/tests/test_par_pelo_turno_he_c26.py:119`, `app/ponto/calculador/periodo.py:784`, `app/ponto/calculador/periodo.py:826`, `app/ponto/tests/test_o280_bateria_da_lei.py:4355`, `app/ponto/tests/test_par_pelo_turno_he_c35.py:109`

Executei em memória `_B`, `_bats`, `leitura` e `dia_aberto_descontada_a_sobra`, carregados por AST em Python 3 `-B`, com um aberto sintético de zero minutos em FT. A bateria devolveu `(0, 0, 0.0)`, o juiz devolveu um aberto e acessar `.pk` levantou `AttributeError`. O efeito na execução integral e em produção permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:105`, `app/ponto/tests/test_o280_bateria_da_lei.py:117`, `app/ponto/tests/test_o280_bateria_da_lei.py:165`, `app/ponto/juiz_dia_aberto.py:12`

## 13/12 17:41 · sessao 9116e53eb365 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir as remissões de pouso e trava | onde: app/docs/LEIS.md:456

**BLOQUEIA**

- `TRAVA-E-SITIO-1911` remete às ordens antigas de trava e cota. O corte seguinte substitui o item 2 e revoga a reserva do item 3. `app/docs/LEIS.md:456`, `app/docs/CORTES.json:1823`, `app/docs/BACKLOG.md:887`
- `POUSOS-CONDICIONAIS` e seu primeiro complemento remetem às condições originais. O segundo complemento corrige a condição 3 e exige suíte própria na VM para o LOTE7. `app/docs/LEIS.md:459`, `app/docs/LEIS.md:460`, `app/docs/CORTES.json:1855`
- `O10-D-CONSTROI-NA-VAGA` diz que o aval de pouso está no corte. O corte libera a construção e exige um `!` posterior para pousar. `app/docs/LEIS.md:469`, `app/docs/CORTES.json:1921`
- `E3-V10-QUAL-MAIN` remete às condições originais como regra de pouso. O complemento relê a condição 1, e o aval seguinte retira o bloqueio da condição 4. `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1533`

**FILA**

- `EXCECAO-NOMINAL-7` pode identificar o estado da cura como histórico e citar o substituto do item 2. `app/docs/LEIS.md:464`, `app/docs/CORTES.json:1884`, `app/docs/CORTES.json:1914`
- `APPLY-DXG-PASSIVO-11` perdeu a menção explícita ao aval na descrição. O BACKLOG registra o aval recebido e a parada na porta. `app/docs/LEIS.md:507`, `app/docs/BACKLOG.md:2606`
- Saíram atalhos do índice, inclusive o da skill de vagas Codex e o de `_portas_da_tarefa` em `LU-01`. A separação dos tetos segue documentada na skill, e a decisão do residual segue no corte. `x_diff_m6.txt:2`, `app/docs/LEIS.md:491`, `.claude/skills/codex-e-agentes/SKILL.md:47`, `app/docs/LEIS.md:420`, `app/docs/CORTES.json:1540`

Conferi **71/71**. As 14 redações literais batem, inclusive os dois bloqueios anteriores. Reconstruí o blob anterior com o diff e conferi os dois blobs. IDs, ordem, números e texto das 101 leis foram preservados. `x_diff_m6.txt:2`, `x_laco_m5.md:10`, `x_laco_m5.md:27`, `app/docs/LEIS.md:404`

O selo lê os IDs do índice. `relato` publica o arquivo inteiro. PROTEGE e inventário leem a tabela. O disjuntor usa o nome do anexo. `bin/tests/test_leis_indice.sh:37`, `bin/relato.sh:232`, `bin/tests/test_lei_protege_sitio.sh:49`, `app/folha/tests/_inventario_bateria.py:139`, `bin/disjuntor.py:2995`

Os três selos passaram na cópia. Commit indicado, main, produção, avais disponíveis só por caminho e RED do construtor [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`

## 13/12 17:37 · sessao c4da3947250f · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o sítio da decisão no DESENHO | onde: app/chamados/models.py:3712

1. `app/chamados/models.py:3700` identifica a colisão. A linha `3701` encaminha as vias de identidade sem colisão para outra porta. A decisão citada no aval está em `3712–3714`, que recusa o carimbo com `RECUSA_SEM_LASTRO` se a lâmpada do próprio marco não retornar `True`. A âncora fica fora dessa guarda (`app/chamados/models.py:3708–3709`, `x_aval.txt:1–2`).
2. A **4a** manda a pergunta ler a lâmpada da célula por marco. O aval D2 já exige `fato_do_marco_no_espelho`, e o código mantém a pergunta viva diante de colisão sem essa prova. A regra do DESENHO confere (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`, `app/docs/LEIS.md:97`, `app/docs/PROMPTS.md:2161`, `app/chamados/models.py:3712–3714`).
3. Fora a referência errada, o aval é compatível com a lei lida e preserva a fila vigente. A soltura vale só para `e10c9ea563dce40e300bdd19aff9404bf7ac2dde`, junção da c58 sobre a TELA `9782c400f`. Se a junção mudar, o roteiro recusa o pouso. A nova árvore precisa de novo opus final e inteira verde antes do merge e do deploy (`x_aval.txt:1`, `app/docs/BACKLOG.md:2006`, `x_fatos.txt:2–3`, `x_laudo_c58b.md:3–6`, `x_laudo_c58b.md:14–15`).

**Outros achados**

- A soltura pelo `DESENHO` direto não grava vínculo de árvore no B3. A comparação do índice é a trava descrita no roteiro. Registro efetivo da soltura e inteira verde da junção em produção: [nao verificado] (`bin/disjuntor.py:1903–1918`, `x_fatos.txt:3`, `x_laudo_c58b.md:15–16`).
- Dois textos ainda descrevem colisão como terminal sem a ressalva da lâmpada (`app/chamados/services/validacao.py:260`, `app/chamados/catalogo/recusa.py:28`).

_3076 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
