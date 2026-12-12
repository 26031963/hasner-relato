# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 23:35** · publicado em **11/12/2026 23:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 23:35 · sessao 4872e917fe51 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a A16 parcial em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O relato registra as curas no Cartório, na sonda P13 e na grade intermitente, os cortes de carga, as seis falhas da A14 e os 14 mutantes. [RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:36)

**Bloqueia 1 — chokepoint de escrita.** A sonda em memória isolou duas leituras adicionais por execução do piso do Cartório. A atribuição das 12 consultas excedentes e o retorno ao teto de 224 ficam [nao verificado]. Parei no censo e listei os sítios necessários para reaproveitar a leitura do próprio evento. [Chokepoint e censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:9)

Passaram **342 testes em memória**. O recorte Django parou no import de `django.core`. Os casos de A9 passaram em memória e a cura cabe fora do motor. Mantive `Batida=None` na assinatura privada para os três dublês fora do censo. [Execução e A9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:57) · [Compatibilidade do Cartório](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:7) [nao verificado]

## 11/12 23:34 · sessao a296bebd2383 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: provar que a tela do DP abre com vínculos divergentes e limitar o aviso ao piso de 60 min | onde: app/relatorios/views_pend.py:52

**1. Os dois bloqueios da c21.** [x_verif_c21_r.md:1]

- **Leitura paralela do intervalo — curada na origem.** O `clean()` e a lista do DP consomem `TipoEscala.violacoes_intervalo_piso_legal()`. O relatório recebe dia, minutos declarados e piso já calculados. Ele aplica o recorte de vigência e exclui os indenizáveis da lista. O juiz do cadastro continua julgando os indenizáveis pela regra da base. [app/escala/models.py:347–352] [app/escala/models.py:577–616] [app/relatorios/pendencias.py:137–174]
- **Efeito do legado fora da lista — curado na origem.** O `clean()` volta a aceitar a chave HPD `'00'` e o semanal `'0,1,'`. O leitor semanal volta a devolver `True` para vazio e a lançar `ValueError` para vírgula final. A geração de células e os demais leitores do vínculo recebem o comportamento da base. A falha de renderização abaixo fica na tela do DP. [x_diff_base_c23.patch:1] [app/escala/models.py:668–708] [app/escala/models.py:822–826] [app/escala/models.py:1368–1374] [app/escala/tests/test_hpd_art71.py:11–19] [app/escala/tests/test_intervalo_piso_art71_cadastro.py:35–55]

**2. Juiz contra a base.** Reconstituí `models.py` da base em memória. O blob bateu com `888b369b4`. A implementação e a assinatura privadas mudaram, e o `clean()` preservou o veredito e a ordem dos erros. Primeiro vêm as entradas HPD, na ordem do mapa, depois o par padrão. A jornada continua bruta, com o mesmo cálculo na virada da meia-noite e os mesmos pisos de 0, 15 e 60. Permanecem as dispensas para padrão sem turno completo, modo fixo sem par escalar completo e HPD sem pausa declarada. A trava rejeitada pelo LAÇO ficou fora. A guarda anterior continua sem isenção por indenização ou SDF e conserva o default preexistente de 60 para duração omitida. A conferência SDF é manual no aviso. [x_diff_base_c23.patch:1] [x_laco_c16_r.md:3] [app/escala/models.py:6–21] [app/escala/models.py:103–110] [app/escala/models.py:347–352] [app/escala/models.py:577–616] [app/escala/models.py:668–697] [app/escala/services/cadastro_tipo.py:240–248] [app/templates/relatorios/pendencias_cadastro.html:23–25]

**3. Escopo literal.** No diff fornecido, fábrica da célula, pautas, motor v2, exportação, `GUARDA_COMPETENCIA` e `core/juizes.py` ficam fora. Os tratamentos do relatório exibem o erro como aviso. O parser HPD preserva a conversão em `ValidationError` da base. Os caminhos novos recebem data explícita da view, que usa `timezone.localdate()`. A precedência e o comportamento sem célula vêm da porta canônica já existente. Conferi os sete blobs da candidata contra o patch. O merge-base pelo Git e a posição da regra no contrato da ABRANGÊNCIA ficam [nao verificado]. [x_diff_base_c23.patch:1] [x_aval_1615.txt:1] [app/relatorios/pendencias.py:144–174] [app/relatorios/views_pend.py:104–125] [app/escala/models.py:677–696] [app/escala/alimentacao.py:281–298]

- **Bloqueio 1 — aviso fora do recorte.** A lista publica também infrações do piso de **15 min**. Em memória, 08h–13h com 10 min de pausa saiu como `('Padrão', 10, 15)`, resultado que o teste novo exige. O recorte imediato do LAÇO é o aviso de jornada acima de 6 h com pausa inferior a 60 min. O piso de 15 continua valendo no cadastro. [app/relatorios/pendencias.py:137–141] [app/relatorios/pendencias.py:164–174] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:74–76] [app/escala/models.py:17–21] [x_aval_1615.txt:1] [x_laco_c16_r.md:20–25] [nao verificado]

**4. Vigência — a c23 delega à porta existente.** O aviso por colaborador usa `vinculos_do_dia_carregado`, que delega a `vinculo_do_dia` e respeita a geradora da célula. A lista por tipo usa `q_vinculo_cobre_a_data`, com fim inclusivo e uma linha por tipo. São as duas consultas previstas pelo LAÇO. [app/relatorios/views_pend.py:17–31] [app/escala/alimentacao.py:213–237] [app/escala/alimentacao.py:281–298] [app/escala/alimentacao.py:332–370] [app/relatorios/pendencias.py:152–162] [x_laco_c16_r.md:13]

- **Bloqueio 2 — a tela ainda pode cair antes de montar a lista.** Reproduzi em memória, com dados simulados, um colaborador sem ranking cuja célula de hoje aponta para um vínculo encerrado e legível, com fim inclusivo hoje. Há também um vínculo ativo com semanal `'0,1,'`. A porta canônica escolhe a geradora legível e o aviso retorna `{}`. Em seguida, `universo_empresa` escolhe o vínculo ativo e, ao consultar um dia anterior sem célula, propaga `ValueError`. Essa leitura vem da base e ainda impede o aviso e a lista do DP de renderizarem nesse caso. Incidência em produção [nao verificado]. [app/relatorios/views_pend.py:17–37] [app/relatorios/views_pend.py:48–55] [app/relatorios/views_pend.py:108–118] [app/escala/alimentacao.py:281–298] [app/escala/services/furos_diarios.py:289–317] [app/escala/models.py:822–826] [app/escala/models.py:1090–1099] [app/escala/models.py:1368–1374]

**5. Testes e mutante.** As mensagens integrais provam o motivo da recusa da 157 e do HPD. Os casos de 390 min brutos, override de 30 com escalar de 60 e pausa de 59 distinguem a leitura do cadastro das alternativas da c21. A integração confere a ocorrência exata da 157 e o aviso de HPD ilegível. O RED da c23 prova a escolha diante de um sucessor ativo futuro e chama diretamente o auxiliar. A falha de renderização do item 4 passa pelo caminho posterior. [app/escala/tests/test_intervalo_piso_art71_cadastro.py:13–24] [app/escala/tests/test_hpd_art71.py:28–54] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29–61] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:147–192] [nao verificado]

**Mutante sobrevivente no ensaio:** acrescentar `[:1]` à lista devolvida por `_intervalos_a_conferir`. Os 11 testes puros passaram com a candidata e com o mutante usando dublês. Com dois HPDs abaixo do piso, a candidata retornou `[('Seg', 15, 60), ('Ter', 30, 60)]` e o mutante omitiu terça. O anexo registra 125 OK, quatro mutantes mortos e 19.954 OK na inteira. A execução Django do mutante extra e as asserções específicas de m2–m4 ficam [nao verificado]. [app/relatorios/pendencias.py:137–141] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:19–76] [app/escala/tests/test_hpd_art71.py:11–19] [app/escala/tests/test_intervalo_piso_art71_cadastro.py:12–55] [x_recorte_c23.txt:1–6] [nao verificado]

**6. Quem mais lê.** Cadastro ganha `CADASTRO_ILEGIVEL` por colaborador e a tabela por escala com link quando editável. Espelho continua usando a mesma partição, com `hoje` capturado na entrada. Ranking de Furos, proposta PDF, validação de chamados e geração de células continuam chamando suas portas existentes. Admin, wizard, cópia de tipo, reclassificação e aceite de folga alcançam o `save()` com `full_clean()` e preservam as decisões de validação da base. Para a 157, o material fornecido relata 720 min e pausa zero, e a fixture prova a linha. Vínculo vigente, isenções, exibição real e entrega ao DP [nao verificado]. [app/relatorios/pendencias.py:17–20] [app/relatorios/views_pend.py:104–129] [app/templates/relatorios/pendencias_cadastro.html:23–55] [app/relatorios/views.py:1700–1705] [app/escala/proposta_pdf.py:36] [app/chamados/services/validacao.py:1359] [app/ponto/management/commands/gerar_celulas.py:321] [app/escala/admin.py:11–15] [app/escala/views_wizard.py:98–112] [app/escala/services/cadastro_tipo.py:136] [app/escala/services/cadastro_tipo.py:309] [app/escala/services/cadastro_tipo.py:376–393] [app/chamados/services/limbo_folgas.py:87–94] [app/escala/models.py:782–791] [x_laco_c16_r.md:20] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:147–162]

## 11/12 23:32 · sessao 19983a810216 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Entreguei as duas curas da c79 e os casos ORM em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1).

- **Retry por lavra.** A origem esgotada retém A com diagnóstico. B passa pelos efeitos, fábrica e ponta e baixa com zero tentativas. O diagnóstico usa um savepoint próprio para preservar a baixa de B se a gravação falhar. O mutante restaura o débito coletivo e derruba o teste em memória porque B fica pendente com uma tentativa. [Implementação](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/reconciliador.py:1809) · [Mutante](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/mutantes_c79/retry_por_lavra.patch:1) · [Asserção](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:231) [nao verificado]
- **Lastro.** O fecho e a retratação passam pela admissão existente. O mutante remove essa passagem e derruba o teste em memória porque A fica `resolvido` antes de ser admitida. [Implementação](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/services/lastro.py:434) · [Mutante](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/mutantes_c79/admissao_lastro.patch:1) · [Asserção](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:539) [nao verificado]

A conferência final focada passou em **20 testes**, incluindo a regressão da invalidação mensal que retorna zero. A projeção é de **+0 consultas síncronas** contra os tetos **254/318**. ORM, C8 medido, RED contra c42, suíte inteira e L-114 ficam **[nao verificado]**, assim como a propagação e o rollback do item 3. [Resultados e pendências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:16) [nao verificado]

## 11/12 23:31 · sessao fdadac8e2bf8 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: localizar a cópia de O54.py e identificar a obra VIVA | onde: [não verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[não verificado]	4	0	4	[não verificado]	nao-medido	SONDA-FALHOU	Não há traceback, erro ou saída vazia no dado colado; ele mostra `10+11 4 5`, mas não informa a obra do cabeçalho nem permite identificar o script. A cópia não contém `O54.py` nem `x_aval.txt` (`rg --files`: sem correspondências). [não verificado]

## 11/12 23:18 · sessao 6cb5d2bc87c4 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: p28 com censo fechado e recorte integrado | onde: app/escala/regua_defesa.py:485

**Decisão A — continuar a PAR com três pontos de migração em dois leitores vivos e corrigir as provas da p28.** Os dois bloqueios ainda seguram o pouso: a migração está por fazer e o resultado integrado está [nao verificado]. O destino dos achados é decisão técnica pela PARADA 5. `app/docs/BACKLOG.md:2150` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `x_p27_r.md:27` · `x_p27_r.md:28`

### Bloqueio 2 — os oito pontos

| Ponto | Decisão pelo código |
|---|---|
| `app/ponto/calculador/periodo.py:411` | **B — ESTRUTURA / O280, PERIODO-RELER-SEM-CHAMADOR.** Recalcula HE com teto fixo, embora já some o suprimido publicado. `reler` escreve o resultado nos períodos. A linha de fila registra zero chamadores de produção e pede novo censo no ato, com destino pela L-111. `app/ponto/calculador/periodo.py:829` · `app/ponto/calculador/periodo.py:854` · `app/docs/BACKLOG.md:1896` · `app/docs/LEIS.md:137` |
| `app/ponto/calculador/periodo.py:468` | **B — mesmo dono.** Empresta a função de pontualidade, mas omite régua do dia e L-084 publicada. A chamada cai na régua legal e o `reler` reescreve atraso e antecipada. Vincular à mesma linha da V3. `app/ponto/calculador/periodo.py:467` · `app/ponto/calculador/periodo.py:819` · `app/ponto/calculador/regras.py:118` · `app/docs/BACKLOG.md:1896` |
| `app/escala/services/leitor_celula.py:116` | **A — graduação da grade.** Chama o mesmo classificador do pintor só com o delta, usando o `REGUA_LEGAL` implícito. O pintor passa a régua do dia. A p28 deve levar essa mesma régua ao classificador. `app/escala/utils.py:301` · `app/escala/utils.py:329` · `app/escala/utils.py:812` |
| `app/escala/services/leitor_celula.py:191` | **A — chamador do ponto anterior.** Reconstrói o delta de hora e luz e deriva a classe da lâmpada. A ata guarda esses insumos e o estado de acendimento. O leitor deve usar o dia julgado e conservar o «não sei» quando faltarem os insumos. `app/escala/services/leitor_celula.py:179` · `app/escala/services/leitor_celula.py:228` · `app/escala/services/leitor_celula.py:542` · `app/ponto/services/cartorio.py:744` |
| `app/escala/regua_defesa.py:485` | **A — afeta a rubrica.** A F0 decide se a entrada cumpriu a volta da pausa. O veredito retira o marco de entrada antes do cálculo de atraso, no motor e no calculador. Consumir a tolerância por marcação da jornada julgada, preservando o papel `hfi` e a aceitação da volta adiantada. `app/escala/regua_defesa.py:462` · `app/escala/regua_defesa.py:487` · `app/ponto/motor_calculo_v2.py:2407` · `app/ponto/calculador/regras.py:273` |
| `app/chamados/rotulos.py:134` | **B — ESTRUTURA / UI-RESPOSTA-DIZ-O-QUE-E.** Calcula `desconta` para uma resposta ainda por validar e muda a promessa de folha e o botão do cartão. É um prognóstico do chamado, com dono próprio. `app/chamados/rotulos.py:154` · `app/chamados/templatetags/chamados_tags.py:208` · `app/docs/BACKLOG.md:1452` |
| `app/chamados/services/validacao.py:1252` | **B — ESTRUTURA / FILA-VALIDAR-EM-LOTE.** A constante decide a elegibilidade operacional do lote, conferida sob trava antes da escrita. O envelope tem corte próprio. `app/chamados/services/validacao.py:1175` · `app/chamados/services/validacao.py:1232` · `app/chamados/services/validacao.py:1322` · `app/docs/RELATO-CHAMADO-EM-RAIA.md:1336` |
| `app/colaboradores/services/calendario.py:73` | **B — ESTRUTURA / CALENDARIO-UM-JUIZ.** Os minutos já vêm do `DiaPago`. O teto fixo redecide quais dias contam como HE para selo e contador. É derivação na testemunha, com dono no calendário. `app/ponto/services/dia_pago.py:954` · `app/colaboradores/services/calendario.py:761` · `app/colaboradores/services/calendario.py:885` · `app/docs/TICKETS.md:1182` |

**Nenhum C.** Há derivação de rubrica, de classe ou de elegibilidade nos oito pontos. A LEI-AKITA 2 alcança a classe, e a L-099 dá destino estrutural aos B indicados na tabela. `CLAUDE.md:14` · `app/docs/LEIS.md:122`

### Aval e censo da p28

**Nenhum A exige `!` novo no recorte proposto.** O 2130 cobre a passagem da régua no chamador do motor dentro do comboio PAR, INTERVALO e TOLERÂNCIA. Nos demais sítios A vale o encaixe da autoridade existente. O 2130 exige zero juiz novo, nenhum default fora do juiz, «não sei» sem dia julgado, desconto da pausa pelo cadastro e indenização pela flag, DIFF na sombra e opus final. C9 tem um escritor, `GUARDA_COMPETENCIA` fica fora e TOLERÂNCIA espera o comboio. Alterar o envelope do lote ou o gravado de exportada cai na PARADA 2. `x_aval_2130.txt:1` · `CLAUDE.md:31` · `CLAUDE.md:170` · `app/docs/PROMPTS.md:3635` · `app/chamados/services/validacao.py:1232`

- **Código da p28:** `app/escala/services/leitor_celula.py:116` e `:191`, `app/escala/regua_defesa.py:485`, `app/ponto/calculador/regras.py:273` e `app/ponto/motor_calculo_v2.py:2407`. As fontes a conferir são `app/escala/utils.py:301`, `app/core/regua_cct.py:297` e `app/ponto/calculador/alimentacao.py:638`.
- **Provas da p28:** `app/escala/tests/test_leitor_status_pela_fonte.py:20`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:209`, `app/ponto/tests/test_calculador_regras.py:27` e `app/ponto/tests/test_s5b_regra_pontualidade.py:425`. No recorte integrado, conferir também os REDs p27 da lavra, da grade e da exportação. `app/ponto/tests/test_par_pelo_turno_p27.py:46` · `app/ponto/tests/test_par_pelo_turno_p27.py:71` · `app/folha/tests/test_par_pelo_turno_p27.py:17`

### Bloqueio 3 — critério do construtor

A sonda com dublês relata **63 testes exercitados, nove `KeyError` novos**, uma falha nova no selo textual do import e duas asserções numéricas de pontualidade já vermelhas na base sob a mesma sonda. O `recorte_p27` integrado está [nao verificado]. `x_p27_r.md:28` · `app/ponto/tests/test_calculador_regras.py:90` · `app/ponto/tests/test_s5b_regra_pontualidade.py:37` · `app/ponto/tests/test_s5b_regra_pontualidade.py:219`

**Fixture de consumidor publica a parcela que o cenário exige**, inclusive zero explícito. Sem publicação, o teste cobra `nao_decide`. Se o teste prova piso, cadastro ou flag, a asserção fica no publicador com cadastro e batidas do cenário. Preservam-se as asserções independentes de HE, inclusive os 8 minutos dentro do teto, e troca-se o selo do import por uma prova de leitura da régua publicada. Se base e candidata, com insumos completos, divergirem da regra escrita por efeito da PAR, é RED para curar na origem. Os `KeyError` descritos ainda não demonstram essa regressão. `app/ponto/calculador/regras.py:742` · `app/ponto/tests/test_par_pelo_turno_p27.py:58` · `app/ponto/motor_calculo_v2.py:2081` · `app/ponto/tests/test_calculador_regras.py:78` · `app/docs/RELATO.md:1092` · `app/docs/RELATO.md:1129` · `app/docs/LEIS.md:136`

### Entrada de obra e lacuna de lei

1. **Já faz?** A fonte já resolve a régua e publica as parcelas. Os leitores A ainda divergem na entrada que usam. É complemento da PAR. `app/core/regua_cct.py:297` · `app/ponto/calculador/alimentacao.py:638` · `app/escala/services/leitor_celula.py:116` · `app/escala/regua_defesa.py:485`
2. **Quanto afeta?** Colaboradores, dias e dinheiro já exportado afetados por esse acréscimo estão [nao verificado]. Os 63 são testes da sonda. A parte nova **não passa como obra autônoma** com o dado entregue. `x_p27_r.md:28` · `x_aval_entrada_de_obra.txt:1` [nao verificado]
3. **Cabe na origem?** Sim. Usar a régua e a publicação existentes resolve o desvio de código. Validação de cadastro ou aviso ao DP não corrige um leitor que omite a régua. `app/escala/utils.py:301` · `app/ponto/calculador/alimentacao.py:644` · `x_aval_menos_e_mais.txt:1` · `app/docs/CORTES.md:628`

**Sem lacuna de lei no recorte A.** L-031 e L-032 decidem pausa e indenização, L-084 e L-085 dão o aviso e o dia da jornada, e o corte da tolerância dá a régua. LEI-AKITA 2, 4 e 9 e L-099 resolvem a migração e seu limite. A pendência é de encaixe e prova, pela PARADA 5 e sem lei nova pela L-117. A confirmação independente do SHA e o teor de `COMBOIO-ESCOPO-1112-0015`, `CODEX-DECIDE-PAR-TOL-1112-0740` e `LEI-PELO-CODEX (a)/(c)` na cópia estão [nao verificado]. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:116` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:138` · `app/docs/PROMPTS.md:3635` · `CLAUDE.md:14` · `CLAUDE.md:19` · `CLAUDE.md:31`

## 11/12 23:17 · sessao 53ec2a6ee839 · - · - · origem=Ronald (tmux)

- **B — `app/ponto/calculador/periodo.py:411`**. A releitura V3 recalcula HE com a constante, embora já receba a supressão publicada. Depois reescreve as rubricas do período. O dono é **ESTRUTURA / O280**, na linha `PERIODO-RELER-SEM-CHAMADOR`. A busca na cópia só encontrou chamadas de `reler` em testes, e o contrato da O280 prevê o módulo ao lado, sem leitor de produção até a troca. Completar a linha já existente e tratar a derivação pela L-111. `app/ponto/calculador/periodo.py:405-414,829-856` · `app/docs/BACKLOG.md:1750,1896` · `app/docs/LEIS.md:137`
- **B — `app/ponto/calculador/periodo.py:468`**. A V3 delega ao juiz existente, mas omite a régua diária e a L-084 publicada, então o juiz recebe a F0 e a releitura reescreve atraso e saída antecipada. Mesmo dono e mesma linha do BACKLOG. O import produtivo de `segmentos_do_par` não passa por essa releitura. `app/ponto/calculador/periodo.py:457-470,792-820` · `app/ponto/calculador/regras.py:118-122,184-191,210-217` · `app/ponto/calculador/alimentacao.py:55` · `app/docs/BACKLOG.md:1896`
- **A — `app/escala/services/leitor_celula.py:116`**. Usa a mesma função de graduação da grade, mas a chama só com o delta. A função aplica F0 por omissão, enquanto o builder já fornece a régua da data julgada. Migrar a alimentação da função existente. `app/escala/utils.py:301-313,327-330,1848-1851`
- **A — `app/escala/services/leitor_celula.py:191`**. É o consumidor da mesma cadeia. Reconstrói a classe `ok`/adianto/atraso a partir das horas da lâmpada. A ata guarda o fato do casamento e as horas, sem guardar a classe. Propagar a régua da grade pelo dia já julgado, preservando `missing` e “não sei” sem nova lavra ou data civil como fallback. O selo de paridade já existe. `app/escala/services/leitor_celula.py:70-116,177-194,217-234,514-554` · `app/ponto/services/cartorio.py:744-763` · `app/escala/tests/test_leitor_status_pela_fonte.py:20-39`

O aval 2130 dispensa lista de linhas para o motor dentro do escopo literal das três obras. O leitor da célula acerta a alimentação de uma autoridade existente e cabe como complemento técnico. `x_aval_2130.txt:1` · `CLAUDE.md:31-32,170-173` · `.claude/skills/paradas-e-avais/SKILL.md:40-46`

Também confirmado que o `! TOLERANCIA-PELO-CADASTRO-0712-1445` contém o antecedente escrito da troca de F0 pelo cadastro, inclui a pintura da grade e resguarda `TOLERANCIA_MINUTOS` de chamados e `TOLERANCIA_INTRA_MIN`. A validação em lote tem dono próprio, **FILA-VALIDAR-EM-LOTE**. `app/docs/PROMPTS.md:3635` · `app/docs/RELATO-CHAMADO-EM-RAIA.md:1333-1337` · `app/chamados/services/validacao.py:1232-1242,1319-1329`

Identidade do SHA via Git, literal dos avais 0015/0740, alcance em colaboradores/dias, dinheiro exportado e resultado integrado da p27 [nao verificado].

## 11/12 23:16 · sessao 00fc1829771b · - · - · origem=Ronald (tmux)

- **A — `app/escala/regua_defesa.py:485`.** A função compara o desvio de `hfi` à F0 e decide se a entrada é volta de intervalo cumprida. O veredito retira o marco de entrada usado para desconto no motor e no calculador. A p28 deve consumir a tolerância por marcação da jornada julgada nessa decisão existente e preservar a aceitação da volta adiantada. O chamador no motor cabe no `!` 2130. `app/escala/regua_defesa.py:454–490` · `app/ponto/motor_calculo_v2.py:2339–2347` · `app/ponto/motor_calculo_v2.py:2407–2412` · `app/ponto/calculador/regras.py:263–286` · `x_aval_2130.txt:1`
- **B — `app/chamados/rotulos.py:134`.** A F0 alimenta um prognóstico de desconto para a resposta ainda por validar e muda a frase e o botão do cartão. A rubrica lavrada segue seu próprio caminho. Dono ESTRUTURA, UI de resposta dos chamados. `app/chamados/rotulos.py:133–170` · `app/chamados/templatetags/chamados_tags.py:199–208` · `app/docs/BACKLOG.md:1452` · `app/docs/LEIS.md:122`
- **B — `app/chamados/services/validacao.py:1252`.** O limite fixa a elegibilidade do lote de validação, conferida inclusive sob trava antes da escrita. Dono ESTRUTURA, FILA-VALIDAR-EM-LOTE, com corte próprio para o envelope. `app/chamados/services/validacao.py:1175–1199` · `app/chamados/services/validacao.py:1232–1253` · `app/chamados/services/validacao.py:1319–1335` · `app/docs/RELATO-CHAMADO-EM-RAIA.md:1336` · `app/docs/LEIS.md:122`
- **B — `app/colaboradores/services/calendario.py:73`.** O calendário lê os minutos de HE do `DiaPago` e decide de novo quais dias contam como HE, com efeitos nos selos e na contagem. É vermelho da testemunha pelo item 2. Dono ESTRUTURA, CALENDARIO-UM-JUIZ. A-TELA menciona texto, status e botão, enquanto o selo tem contrato próprio. `app/ponto/services/dia_pago.py:954–981` · `app/colaboradores/services/calendario.py:73–74` · `app/colaboradores/services/calendario.py:747–761` · `app/colaboradores/services/calendario.py:778–782` · `app/colaboradores/services/calendario.py:885` · `app/docs/TICKETS.md:1182` · `app/docs/BACKLOG.md:2113` · `CLAUDE.md:14–16`

A tolerância por marcação e por dia vem da régua vigente. O corte anterior já distingue o pintor e o motor da classe A/B de chamados. O 2130 libera o arquivo do motor dentro das três obras e mantém os quatro invariantes, C9 com escritor único, a guarda e a precedência do comboio. `app/docs/PROMPTS.md:3635` · `app/core/regua_cct.py:297` · `x_aval_2130.txt:1` · `CLAUDE.md:170–173`

## 11/12 23:16 · sessao 48d4fe5e2f43 · - · - · origem=Ronald (tmux)

**Bloqueio 3.** O anexo p27 relata 63 testes exercitados com dublês, nove `KeyError` novos, uma nova falha no selo textual do import e duas asserções numéricas já vermelhas na base sob a mesma sonda. Os acessos à indenização ocorrem em `app/ponto/tests/test_calculador_regras.py:30,37,44,56,104,118,133,139,310` e `app/ponto/tests/test_s5b_regra_pontualidade.py:441`. Os acessos de `:133` e `:139` pertencem ao mesmo teste, que para no primeiro erro. Os cenários numéricos de pontualidade estão em `app/ponto/tests/test_s5b_regra_pontualidade.py:37-46,219-227`. Resultado integrado do `recorte_p27` [nao verificado].

- Teste de consumidor que cobra indenização deve receber a parcela publicada, inclusive quando a indenização publicada é zero. Sem a publicação, deve cobrar a causa em `nao_decide`. A tupla leva devido, suprimido, indenizado e suprimido da base comum de HE. Os caminhos comum e folga já têm RED que distingue ausência de publicação de `(60, 60, 0, 60)`. `app/ponto/calculador/alimentacao.py:638-647`, `app/ponto/calculador/regras.py:742-743,847-854,864-881`, `app/ponto/tests/test_par_pelo_turno_p27.py:58-69`.
- Quando a prova trata do piso, do cadastro ou da flag, mantenha a asserção na origem com cadastro e batidas do cenário. Uma fixture que já entrega o valor esperado só prova a leitura. Mantenha as asserções independentes de HE e do teto. `app/ponto/tests/test_calculador_regras.py:27-58,93-140,293-311`, `app/ponto/motor_calculo_v2.py:2057-2088`, `app/docs/LEIS.md:79-80`.
- Preserve a prova funcional de HE zero para 8 min e substitua a exigência textual do import pela prova de que uma régua publicada diferente muda a resposta. A p27 já exercita régua diária diferenciada e L-084 publicada. `app/ponto/tests/test_calculador_regras.py:78-91`, `app/ponto/tests/test_par_pelo_turno_p27.py:36-56`.
- Critério do construtor: compare base e candidata com os mesmos insumos completos. Entrada ausente pede correção na fixture. Uma divergência introduzida pela candidata contra regra vigente pede RED e correção na origem. O RELATO já aplica ambos os critérios. `CLAUDE.md:14-23,39-45`, `app/docs/LEIS.md:154`, `app/docs/RELATO.md:1092,1129`.

## 11/12 23:13 · sessao f0ec1148a0c8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: A — continuar no outbox existente, isolar o retry por lavra, fechar a admissão no lastro e recertificar a árvore | onde: app/chamados/reconciliador.py:1859

**DECIDIDO PELA LEI L-001 e pelo PRINCÍPIO da 7b.** A próxima volta deve corrigir a fronteira em que a fila atribui os efeitos e as falhas. O evento já carrega a identidade da lavra, mas o consumidor debita a tentativa do lote inteiro e o lastro ainda decide sobre células fora da admissão. São defeitos de entrega do outbox existente. A obra já está na ordem viva e segue como **MÃO ÚNICA**, com um único aceite para o contrato inteiro. `app/docs/LEIS.md:59` · `CLAUDE.md:153–161` · `CLAUDE.md:174–184` · `app/docs/CORTES.md:638` · `app/docs/BACKLOG.md:815` · `app/docs/BACKLOG.md:1996` · `app/chamados/reconciliador.py:1859` · `app/ponto/services/lastro.py:425` · `x_decisao_1825_r.md:29` (citado no c70)

### 1. O que mudou de c70 para c78

O **3 → 3** acionou o laço, mas a composição mudou. No c78 há **uma regressão aberta pela cura**, **uma lacuna anterior parcialmente fechada** e **um bloqueio de certificação que persiste**. As linhas da coluna c70 são as do snapshot citado naquele laudo. `x_verif_c70_r.md:1` · `x_verif_c78_r.md:1` · `app/chamados/reconciliador.py:105` · `app/chamados/reconciliador.py:1859` · `app/ponto/services/lastro.py:425` · `app/docs/LEIS.md:154`

| Bloqueio ou achado | verif_c70 | verif_c78 |
|---|---|---|
| Origem esgotada e retry | Uma origem esgotada podia fazer o evento novo baixar sem retratação. `app/chamados/reconciliador.py:92,1269,1562,1832` | A baixa indevida foi fechada naquele cenário. **Regressão:** A esgotada faz debitar também B, outra célula do mesmo colaborador. O laudo reproduziu B chegando ao teto em cinco rodadas com dublê C27. ORM **[nao verificado]**. `app/chamados/reconciliador.py:105–109,1787,1853–1862` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:137,196` |
| Admissão no legado e no lastro | A célula legada sem vínculo podia pegar carona em outro evento do colaborador. O lastro sem escopo de origem já estava pendente. `app/chamados/reconciliador.py:92,103,1261,1784` · `app/ponto/services/lastro.py:431` | A retratação direta passou a recusar A sem vínculo. **A lacuna persiste no lastro:** B acorda a varredura, que ainda pode fechar ou retratar por A com marco aceso. ORM dessa rota **[nao verificado]**. `app/chamados/reconciliador.py:82–85,1282–1287,2087` · `app/ponto/services/lastro.py:425–446` · `app/ponto/tests/test_folha_online_defasagem.py:212` |
| Certificação | O recorte trouxe 262 OK. O RED exibido era contra c68, e o RED de negócio contra c42 ficou sem prova. `x_recorte_c69.txt:2,16` · `x_decisao_1840_r.md:31` (citados no c70) | **Persiste.** O recibo de 411 OK e os 96 testes sem banco reportados pelo c78 são recortes. Inteira verde, C8 final, RED contra c42, atribuição das mortes aos selos e bateria L-114 **[nao verificado]**. `x_recorte_c77.txt:1,4` (citado no c78) · `.claude/skills/cura-e-selos/SKILL.md:38–48` · `app/docs/LEIS.md:154` |
| Falha na entrada do dreno | Catraca, releitura e validação podiam escapar antes do registro de tentativa. `app/chamados/reconciliador.py:1727,1760,1779,1809,1833` | Esses três pontos passaram ao savepoint capturado. A resolução inicial da conexão e a gravação do diagnóstico ainda podem interromper a rodada. O selo ORM citado cobre a falha após a catraca. `app/chamados/reconciliador.py:1768–1796,1853–1862` · `app/ponto/tests/test_o_outbox_celula.py:295` |
| Invalidação mensal retorna zero | O zero podia ser tratado como sucesso com carimbo vigente. `app/chamados/reconciliador.py:2003,2021` · `app/ponto/services/fechamento.py:2139` | O falso sucesso apontado foi fechado para `competencia_entregue` com carimbo vigente e sem guarda. O selo simula o retorno da invalidação. Esse caso fica como regressão a preservar. `app/chamados/reconciliador.py:2026–2051` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:423` |

### 2. MENOS-E-MAIS e ENTRADA-DE-OBRA

**MENOS-E-MAIS.** O retry por lavra, a admissão no lastro e a atribuição com propagação de falha e rollback servem à mesma classe de falha: uma escrita válida pode perder seu efeito ou receber o efeito de outra lavra. A porta já grava a foto e o evento juntos. O pedido mensal tem origem e competência e é persistido com trilha antes da baixa da etapa de célula. O ajuste mínimo é fazer o consumidor e o lastro respeitarem essa identidade nas rotas existentes. O corte de trava de cadastro e lista ao DP trata literalmente de **INTERVALO-ABAIXO-DO-MINIMO**. Seu alerta geral também veda acrescentar mecanismos para casuísmo à Folha. `x_aval_menos_e_mais.txt:1` · `CLAUDE.md:11–16,153–161` · `app/docs/CORTES.md:628,638` · `app/ponto/portas/celula.py:1183–1188,1236–1253,1325–1331` · `app/chamados/reconciliador.py:1824–1850`

| Pergunta | Resposta |
|---|---|
| **JÁ FAZ?** | **Já calcula e já tem quem grave.** `recalcular_fechamento_mes` é o escritor chamado pela fila. A entrega automática ainda falha nos casos de retry e lastro acima. A correção da apuração de feriado com célula prévia pertence ao motor, como diz o aval. `app/ponto/services/fechamento.py:674` · `app/chamados/reconciliador.py:1859,2011–2016,2087` · `app/ponto/motor_calculo_v2.py:2732` · `x_aval_0830.txt:1` |
| **QUANTO AFETA?** | Colaboradores, dias e dinheiro já exportado atribuíveis aos defeitos da c77 **[nao verificado]**. O BACKLOG registra **417/602** na relavra de controle de 24/11 na sombra. É a medida histórica da defasagem da competência 11, sem atribuição a retry ou lastro. Os cenários A/B são casos de teste. A condição de menos de 10 colaboradores e ausência de dinheiro errado já exportado **[nao verificado]**. `app/docs/BACKLOG.md:2589` · `app/docs/RELATO.md:4635` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:137,196` · `x_aval_entrada_de_obra.txt:1` |
| **CABE NA ORIGEM?** | **Sim, na origem técnica.** A admissão e o débito devem usar a mesma identidade no consumidor, e o lastro deve passar pela mesma admissão antes de escrever. Uma validação de cadastro não impede A de debitar B. Um aviso pode expor a pendência, enquanto o gravado continua sem o efeito devido. Isso sustenta a cura na obra já registrada. A abertura de outra obra pelo laço exigiria as três respostas do aval, e a medida específica segue **[nao verificado]**. `app/chamados/reconciliador.py:72–109,1787,1859,2087` · `app/ponto/services/lastro.py:425–446` · `app/chamados/management/commands/consumir_eventos_celula.py:68–74` · `app/docs/BACKLOG.md:1996` · `x_aval_entrada_de_obra.txt:1` |

### 3. Escopo literal do aval 0830

O **FOLHA-SEM-MOTOR-1112-0830** manda seguir a fila com a decisão 0820, usar a base **c42 `69f2c2380`**, deixar **c43 e c44** fora da candidata e encaminhar o defeito de feriado de hoje ou passado com célula prévia ao dono nomeado no laudo, aproveitando obra existente se houver. O sítio confere na cópia: o motor consulta `eh_dia_trabalho`, que devolve `cel.trabalha` quando já existe célula. O texto integral da decisão 0820 e o nome exato do dono **[nao verificado]**. `x_aval_0830.txt:1` · `CLAUDE.md:31–32,170–173` · `app/docs/LEIS.md:62` · `app/ponto/motor_calculo_v2.py:2729–2733` · `app/escala/models.py:1080–1107`

A candidata foi além do **texto expresso do 0830**: passou a publicar a identidade da foto, atribuir pedidos e trilha à origem por competência, condicionar a baixa aos efeitos da unidade e conferir o estado do carimbo no retry mensal. Os laudos tratam atribuição, propagação, rollback e isolamento como contrato das decisões posteriores 1825/1840. É esse contrato que a próxima volta deve fechar. O 0830 veda mudança no motor nesta obra. A entrega dos eventos do calendário às portas existentes é verificável separadamente na cópia. `x_aval_0830.txt:1` · `x_decisao_1825_r.md:27–29` · `x_decisao_1840_r.md:31–32` (citados nos laudos) · `app/ponto/portas/celula.py:1183–1188,1236–1253` · `app/chamados/reconciliador.py:1824–1862,2026–2051` · `app/core/signals.py:33–66` · `app/ponto/services/fechamento.py:2569–2583`

### 4. Contrato mínimo da próxima volta

| Item e arquivos | RED esperado e aceite |
|---|---|
| **Retry por lavra** em `app/chamados/reconciliador.py:72–109,1757–1867`. Manter a ordem de travas e registrar a falha no escopo da lavra que a causou. | ORM com A e B, células distintas do mesmo colaborador, no mesmo lote. Com origem de A esgotada, A fica pendente com diagnóstico, B passa pelos seus efeitos, fábrica e ponta e baixa sem débito herdado. Uma segunda passada não duplica escritos. A publicação da mesma foto continua impedida de baixar sem o efeito. `app/ponto/tests/test_folha_online_defasagem.py:189` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:196` · `app/ponto/tests/test_o_outbox_celula.py:163,295` |
| **Admissão e atribuição** em `app/ponto/services/lastro.py:425–446`, `app/chamados/reconciliador.py:833–866,1282–1287,2083–2088` e `app/chamados/signals.py:400–423`. Usar a foto e a admissão existentes antes do fecho ou da retratação, inclusive nos efeitos compartilhados. | ORM com A legada sem vínculo e marco aceso e B válida. B processa a sua origem. A fica sem fecho, retratação, nota ou pedido atribuídos a B. Contraprova com A admitida fecha pelo juiz existente e grava a nota uma vez. Fecho entre passadas, Defesa 1 e pai agregador preservam as origens que sustentam o efeito. `app/ponto/tests/test_folha_online_defasagem.py:212,275,313` · `x_decisao_1825_r.md:27` (citado nos laudos) |
| **Propagação, rollback e isolamento** nas rotas pendentes da 1840 e nas portas que elas chamam. `app/chamados/rejuncao.py:90` · `app/chamados/signals.py:189` · `app/chamados/models.py:306,2337` · `app/ponto/portas/celula.py:1242–1253` · `app/escala/services/regeneracao.py:53,101` | Injetar falha no efeito real, no pedido e na trilha. Exigir rollback das escritas ligadas à lavra, pendência com causa e retry sem duplicata. Provar alias e schemas reais com PKs homônimos, identidade antes da baixa e rollback do calendário com trilha. Selar as quatro edições mistas e o ato só futuro com consumo real. `app/ponto/tests/test_folha_online_defasagem.py:483,551,641` · `app/ponto/tests/test_folha_online_defasagem_c13.py:186–205` · `x_decisao_1825_r.md:28` · `x_decisao_1840_r.md:32` (citados nos laudos) |
| **Certificação da mesma árvore.** `CLAUDE.md:22–23,58–64,153–161` · `.claude/skills/cura-e-selos/SKILL.md:38–48` · `app/docs/LEIS.md:154` | RED de negócio por asserção contra **c42** e reprodução dos contraexemplos novos na **c77**, com verde na árvore corrigida. Atribuir cada mutante ao selo que o mata. Medir C8 nos tetos **254/318** da batida. Fechar inteira, bateria L-114, censo, conferência Code e opus final após a inteira. Para o pouso, conferir B3, DIFF da 11 nas empresas 2/3/4 por rubrica e dono, reversão que preserve pendências e hashes do gravado e do TXT da 09. Essas provas finais **[nao verificado]**. `app/ponto/tests/test_selo_chokepoint_escrita.py:218,254` · `app/docs/RELATO.md:47` · `x_decisao_1746_r.md:28–29` · `x_decisao_1825_r.md:29` (citados nos laudos) |

A volta proposta fica restrita às portas existentes e à competência aberta. A proibição de tocar exportada vale também para o caminho indireto do pedido `relavra`: a leitura da guarda da 09 é visível, e a preservação do gravado e do TXT em produção **[nao verificado]**. Qualquer `!` exige corte literal. O c78 atesta o hash c77, cuja confirmação independente por Git nesta cópia ficou **[nao verificado]**. `CLAUDE.md:170–184` · `app/docs/LEIS.md:138,155–156` · `app/ponto/services/fechamento.py:39–44,795–814` · `app/chamados/reconciliador.py:1973–2016` · `x_verif_c78_r.md:1`

## 11/12 23:12 · sessao 3fd208c4e7ab · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado|bloqueia 0 | proximo: tratar como OBRA pelo corte de impacto (app/docs/BACKLOG.md:1747) | onde: app/docs/BACKLOG.md:1747
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
O277	63	113	125	281	nao-medido	OBRA	contagens e dias: dado raspado [nao verificado]; código identifica O277 como SDF-FERIADO-SEM-DOBRA (app/docs/BACKLOG.md:1747); corte: abaixo de 10 e sem dinheiro errado exportado vira saída simples [nao verificado]

## 11/12 23:11 · sessao 38de84eebf10 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado bloqueia 1 | proximo: identificar a VIVA no script | onde: O10.py:1 [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	16	18	33	[nao verificado]	nao-medido	OBRA	sonda_leitura: O10.py [de415cb907ef83bb], linhas 10, 11 e 10+11 [nao verificado]; corte: anexo x_aval.txt [nao verificado]

## 11/12 23:10 · sessao 54584f394611 · CANARIO-MODELO · sonda · origem=Code

RESUMO: verde|achado|bloqueia 0 | proximo: SAIDA-SIMPLES (cadastro ou lista ao DP) | onde: app/docs/GRADE-MESTRA.md:114
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
JV1-MERGE-FILA	0	0	0	0	nao-medido	SAIDA-SIMPLES	sonda_leitura fornecida [nao verificado]; corte em x_aval.txt [nao verificado]

## 11/12 23:10 · sessao 8abd9f5bcc3a · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a candidata p27 e o [r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1). A fixture comum agora cadastra **07:00–11:00, 240 min, sem pausa**. O juiz do cadastro aceitou essa duração na sonda em memória. As asserções da porta foram preservadas. [Fixture](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_feriado_um_juiz_porta.py:29) · [Piso do cadastro](/home/ronald/wt-codex-par-pelo-turno-075322/app/escala/models.py:6)

Os **cinco testes novos** passaram em memória com Django e ORM dublados. Todos falharam por asserção na base `7ed5fd888` e com o mutante correspondente. [Registro dos REDs](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:10)

- O mutante **01** volta a pular dias com indenização zero e a usar a indenização no teto comum. A HE de 60 min deixa de ser acusada. [Mutante 01](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p27/01-export-supressao.patch:1)
- O **02** retira a régua diária da lavra. Reaparecem 9 min de atraso e 15 min de HE. [Mutante 02](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p27/02-tolerancia-do-dia.patch:1)
- O **03** retira a L-084 publicada. A lavra perde o aviso e cobra 20 min de atraso. [Mutante 03](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p27/03-l084-publicada.patch:1) [nao verificado]
- O **04** volta a indenizar a supressão na chamada avulsa sem publicação. Dia comum e folga passam a afirmar 1 h de indenização. [Mutante 04](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p27/04-intra-avulsa.patch:1)
- O **05** retira a régua cadastrada da grade. O delta de 11 min volta a aparecer como `atraso`. [Mutante 05](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p27/05-tolerancia-na-grade.patch:1)

**PAREI.** O runner integrado parou no import de `django.core`. A sonda de testes antigos revelou nove erros novos em chamadas avulsas que exigem indenização sem publicação e uma falha no selo que exige a constante de HE. O `r.md` reúne esses pontos e os leitores fora do censo. Recorte integrado, mutantes p26 na candidata, DIFF na sombra e certificação Code/Opus [nao verificado]. [Runner](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) · [Pontos pendentes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:24) [nao verificado]

## 11/12 23:10 · sessao 41f80fe5411d · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: medir se houve dinheiro errado exportado | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA do topo da sonda	1	1	1	5	nao-medido	[nao verificado]	sonda: competência 10 = 1 colab/4 dias; 11 = 1/1; total = 1/5; dinheiro não consta [nao verificado]

## 11/12 23:08 · sessao bf444c456d83 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**PAREI pelo censo fechado.** Entreguei o [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1) com os quatro sítios que precisam de autorização, a análise das seis falhas da inteira A14 e as asserções e mutantes propostos. A cura e os REDs ficaram pendentes. [Censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:5) · [Falhas da inteira](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:14) · [RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:25)

A cura proposta preserva a lei A9 e cabe nos leitores, sem alteração do motor. A neutralidade após a cura e a causa da falha de chokepoint ficam [nao verificado]. [A9 e motor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:41) · [Chokepoint](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:20)

O recorte Django parou na importação de `django.core`. Na execução em memória da A14, 69 de 72 testes passaram. Os outros três pararam por imports Django ausentes. [Execução](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:45) [nao verificado]

## 11/12 23:07 · sessao fc71be97b9a1 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

C26 entregue em [app/r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1). Os 124 testes sem banco passaram. Os quatro testes novos falharam por asserção tanto na base `3692c0657` quanto sob seus mutantes. [Execução local](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:21) · [REDs](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:12)

- **M1** retira a reconfirmação da colisão sob a trava. A saída volta a ser plantada antes da validação da âncora. [m1.patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/mutantes_c26/m1.patch:4)
- **M2** retira o veto do `fechar` canônico. A chamada direta grava `fechada_em` com a irmã ainda pronta. [m2.patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/mutantes_c26/m2.patch:4)
- **M3** repõe o `atomic` externo do lote web. A falha após gravar a ocorrência da âncora volta a apagar a saída anterior. [m3.patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/mutantes_c26/m3.patch:4)
- **M4** troca a leitura do turno apurado por `return bool(opostas)`. A saída do próprio dia passa a contar como D2 à mesma distância de S148. [m4.patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/mutantes_c26/m4.patch:4)

O teste do lote executou o corpo do POST com transações em memória e dublês de autorização e classe A. O A27 parou no import de `django.contrib`. Suíte Django, efeitos em produção e certificação pelo Code e pelo Opus [nao verificado]. [Limites da execução](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:23) [nao verificado]

## 11/12 23:06 · sessao be7752b301cb · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: isolar o retry por lavra, fechar a admissão no lastro e certificar a árvore corrigida | onde: app/chamados/reconciliador.py:1859

Conferi o HEAD `58eb3cc5ed588a02343f551499ed0fac429c5f94` no worktree indicado e comparei os arquivos do diff com a cópia. O laudo fica nesta resposta, em somente leitura. `diff_c70_c77.patch:1` · `CLAUDE.md:148`

## 1. Bloqueios do c70 e da c75

| Bloqueio | Veredito no hash |
|---|---|
| **c70 · Origem esgotada permite baixa sem retratação** | **Curado no cenário do c70.** A publicação esgotada continua vinculada à foto, a admissão levanta erro e o evento novo fica pendente com diagnóstico. **A correção abre outro bloqueio:** se A e B, células distintas do mesmo colaborador, entram juntas no lote e só A tem uma origem esgotada, o tratamento debita tentativa das duas. Reproduzi com a fonte do consumidor e o dublê C27. Em cinco rodadas B chegou ao teto sem ser retratada, entregue à fábrica ou baixada. ORM desse contraexemplo **[nao verificado]**. `app/chamados/reconciliador.py:86` · `app/chamados/reconciliador.py:105` · `app/chamados/reconciliador.py:1787` · `app/chamados/reconciliador.py:1859` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:137` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:196` |
| **c70 · Falha na entrada interrompe o dreno** | **Curado para catraca, releitura e validação.** As três operações passaram para dentro do savepoint capturado. O selo ORM injeta `DatabaseError` após a catraca, exige rollback e confere a baixa de outro colaborador. A resolução inicial da conexão e uma falha ao persistir o diagnóstico ainda podem interromper a rodada. `app/chamados/reconciliador.py:1768` · `app/chamados/reconciliador.py:1775` · `app/chamados/reconciliador.py:1796` · `app/chamados/reconciliador.py:1853` · `app/ponto/tests/test_o_outbox_celula.py:295` |
| **c70 · Invalidação retorna zero e o mensal pode baixar com carimbo vigente** | **Curado para o falso sucesso apontado.** Com veto `competencia_entregue`, zero, carimbo vigente e ausência de guarda, o pedido falha antes de `recalculado_em`. O selo cobre também zero com guarda, zero sem carimbo e retry. O teste usa retorno simulado da invalidação. `app/chamados/reconciliador.py:2026` · `app/chamados/reconciliador.py:2049` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:423` |
| **c75 · Um chamado, 255 contra teto 254** | **Curado no código; medida final [nao verificado].** Q122 carrega a foto nas duas buscas, Q129 compartilha a lista com o pré-fecho e Q116 traz o corte na consulta do dono. O teto continua 254. `app/chamados/models.py:3886` · `app/chamados/services/disputa_emissao.py:2279` · `app/chamados/services/fio.py:1708` · `app/ponto/tests/test_selo_chokepoint_escrita.py:218` |
| **c75 · Três chamados, 320 contra teto 318** | **Curado no código; medida final [nao verificado].** As mesmas três economias se aplicam. Q205 continua possível, pois o despertar ainda invalida o memo inteiro da conversa. O teto continua 318. O recibo registra 411 OK e `rc=1` para os três reversores, sem contagem SQL, lista de testes ou asserções das mortes. `app/chamados/models.py:3881` · `app/ponto/supra_juiz.py:712` · `app/ponto/supra_juiz.py:735` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` · `x_recorte_c77.txt:1` · `x_recorte_c77.txt:4` |

**O achado adicional do c70 sobre o legado ficou parcialmente curado.** A retratação direta recusa a célula A sem vínculo quando B acorda a unidade, e o selo usa chamados de turno. O lastro continua varrendo todos os furos do colaborador, lê a célula A e pode fechar ou retratar por ela sem consultar a admissão. Uma A com o marco cobrado aceso ainda pode pegar carona no evento válido de B. Reprodução ORM dessa rota **[nao verificado]**. O seletor do teste c42 agora distingue pedido financeiro de JSON de publicação. `app/chamados/reconciliador.py:82` · `app/chamados/reconciliador.py:1282` · `app/chamados/reconciliador.py:2087` · `app/ponto/services/lastro.py:425` · `app/ponto/services/lastro.py:444` · `app/ponto/tests/test_folha_online_defasagem.py:148` · `app/ponto/tests/test_folha_online_defasagem.py:212` · `app/ponto/tests/test_e4b_c42_recalculo_regen.py:82`

## 2. Capturas, fallback e padrão

**Nenhum `except` novo de produção.** A captura ampliada registra a falha e a tentativa após rollback, com relançamento se a identidade da conexão divergir. A origem da ambiguidade do zero permanece em `invalidar_fechamento`, que registra e converte exceção em `0`. A fila agora comprova o estado antes da baixa no ramo atingido. Na cerca, `empresas.get(emp, emp)` usa o caminho por ID quando o corte ainda precisa ser lido. O default de corte continua no juiz da janela. `diff_c70_c77.patch:1` · `app/chamados/reconciliador.py:1853` · `app/chamados/reconciliador.py:2026` · `app/ponto/services/fechamento.py:2139` · `app/chamados/services/fio.py:1740` · `app/ponto/janelas.py:48`

## 3. Motor, exportada, guarda, juízes e migration

**Zero hunks** no motor, no exportador, em `fechamento.py` ou em `core/juizes.py`. **Zero juiz novo e zero migration.** Há efeito indireto na exportada: a cerca continua consultando K6, e o retry mensal ganha uma leitura da guarda e pode recusar a baixa. A guarda da 09/2026 continua na tabela existente. Hashes do gravado e do TXT em produção **[nao verificado]**. `diff_c70_c77.patch:1` · `x_aval_0830.txt:1` · `app/core/juizes.py:351` · `app/chamados/services/vigia_fio.py:855` · `app/chamados/reconciliador.py:2032` · `app/ponto/services/fechamento.py:39` · `app/docs/LEIS.md:156`

## 4. Quem mais lê

| Sítio | Leitores e efeito |
|---|---|
| **Fila e admissão** | Cron e comando leem o placar, fábrica e ponta recebem o lote admitido. E2, retratação de turno, órfãs e CSF herdam a recusa por célula. A batida chama a reconciliação sem a unidade da fila. A regressão reproduzida é o débito de B no mesmo lote de A. `app/config/crons.py:394` · `app/chamados/management/commands/consumir_eventos_celula.py:68` · `app/chamados/reconciliador.py:833` · `app/chamados/reconciliador.py:1453` · `app/chamados/reconciliador.py:1840` · `app/chamados/reconciliador.py:2202` · `app/ponto/signals.py:242` |
| **Despertar e S128** | O signal de pergunta, o registro de decisão, a reabertura e a validação chegam ao emissor da foto. S143, becos, reconciliador e comando de fantasmas chegam ao S128. O pré-fecho recebe a lista da guarda e a porta retém a releitura própria. Há selos focados da foto e da passagem ao fecho, com dublês. `app/chamados/signals.py:295` · `app/chamados/models.py:5175` · `app/chamados/services/disputa_emissao.py:1717` · `app/chamados/services/validacao.py:496` · `app/chamados/services/disputa_emissao.py:2004` · `app/chamados/models.py:2202` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:47` · `app/chamados/tests/test_e4b_classe_e_memoria.py:390` |
| **Cerca e mensal** | `save` e descarimbo em lote passam pela cerca. O coletor de retidas ainda lê pelo ID. O selo muda o corte entre duas chamadas da cerca. Edição concorrente do corte durante uma chamada **[nao verificado]**. O consumidor mensal ganha a exceção de invalidação sem prova, coberta com dublê. `app/chamados/models.py:3930` · `app/chamados/models.py:4167` · `app/chamados/services/fio.py:1828` · `app/chamados/tests/test_e4c_b2b_f0_espinha.py:218` · `app/colaboradores/views.py:546` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:423` |

**Sobreposição.** `turnos.py` é dependência da ponta e aparece em PAR-PELO-TURNO e DIA-DA-BATIDA-JUIZ-UNICO. `fechamento.py` é dependência direta da fila e é o arquivo de PREVISTO-ZERADO-SEM-GUARDA, que trata `invalidar_previsto`. Ambos estão fora dos hunks. O aval de INTERVALO-ABAIXO-DO-MINIMO delimita a obra ao cadastro e à lista para o DP. Os diffs atuais das outras obras **[nao verificado]**. `app/ponto/services/ponta_pequena.py:47` · `app/docs/RELATO.md:4235` · `app/docs/RELATO.md:8224` · `app/docs/BACKLOG.md:1521` · `app/chamados/reconciliador.py:2023` · `diff_c70_c77.patch:1` · `x_aval_menos_e_mais.txt:1`

## 5. MENOS-E-MAIS

**Não identifiquei mecanismo novo de casuísmo.** O diff reaproveita três cargas, altera a admissão e o retry do outbox e consulta a guarda existente. A invalidação de Q205 continua no sítio anterior. A consulta adicional ao carimbo resolve a ambiguidade do retorno da porta, com a ressalva de origem do item 2. `x_aval_menos_e_mais.txt:1` · `app/chamados/models.py:3886` · `app/chamados/services/disputa_emissao.py:2279` · `app/chamados/services/fio.py:1708` · `app/ponto/supra_juiz.py:712` · `app/chamados/reconciliador.py:2032` · `CLAUDE.md:11`

## 6. Opus final e pouso [nao verificado]

**Não para ambos neste hash.** Há três bloqueios para liberar a árvore. `CLAUDE.md:22` · `CLAUDE.md:154` · `app/docs/CORTES.md:638`

1. Impedir que a origem esgotada de A consuma as tentativas de B e selar duas células do mesmo colaborador no mesmo lote. `app/chamados/reconciliador.py:105` · `app/chamados/reconciliador.py:1859`
2. Fechar a admissão no lastro e provar o contrato de atribuição, propagação e rollback nas rotas restantes. O c70 registra também fecho entre passadas, Defesa 1, pai agregador e isolamento real como pendentes. `app/ponto/services/lastro.py:425` · `app/chamados/reconciliador.py:849` · `app/chamados/signals.py:407` · `x_decisao_1825_r.md:27` · `x_decisao_1840_r.md:32`
3. Certificar a mesma árvore como **MÃO ÚNICA**. Faltam no material a inteira verde, a medida C8, o RED de negócio contra c42, a atribuição das mortes aos selos, a bateria L-114 e a conferência Code. Opus final vem após a inteira verde. Para pouso, também ficam **[nao verificado]** o estado do B3, o DIFF da 11 por rubrica e dono, a reversão preservando pendências e os hashes da 09. Os 96 testes que executei na cópia, sem banco, passaram. `CLAUDE.md:158` · `.claude/skills/cura-e-selos/SKILL.md:38` · `app/docs/LEIS.md:154` · `app/docs/LEIS.md:156` · `app/docs/RELATO.md:47` · `x_decisao_1825_r.md:29` · `x_decisao_1746_r.md:28` · `x_recorte_c77.txt:1` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:105` · `app/chamados/tests/test_e4b_classe_e_memoria.py:217` · `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:35` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:55`

## 7. Mensagem proposta para o pouso [nao verificado]

O padrão se aplica à entrega durável e à baixa depois do efeito. `app/docs/GLOSSARIO.md:17` · `app/docs/PLANO-PADROES.md:10` · `CLAUDE.md:58` · `app/chamados/reconciliador.py:1850`

```text
Retém a entrega da lavra até comprovar seus efeitos

OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
LEI-AKITA: origem=app/chamados/reconciliador.py:1757, testemunha=app/ponto/portas/celula.py:1183 e app/ponto/services/fechamento.py:2125, RED=app/ponto/tests/test_folha_online_defasagem.py:189 e app/ponto/tests/test_o_outbox_celula.py:295 e app/ponto/tests/test_folha_online_defasagem_c27_fila.py:423, quem-mais-le=app/chamados/management/commands/consumir_eventos_celula.py:68 e app/ponto/services/lastro.py:391 e app/ponto/signals.py:242, juizes novos=0, padrao=Transactional Outbox
```

## 8. Mutantes candidatos a sobreviver

Cada um passou pelos nove testes de `TestConsumidorC27` com mutação em memória. Sobrevivência no recorte de 411 **[nao verificado]**. `app/chamados/tests/e4_catracas.py:5` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:105` · `x_recorte_c77.txt:1`

| Arquivo e linha | De → para | Caso que discrimina |
|---|---|---|
| `app/chamados/reconciliador.py:1820` | `if relavra.exists():` → `if True:` | Foto superada sem sucessora baixada. `app/ponto/tests/test_o_outbox_celula.py:181` |
| `app/chamados/reconciliador.py:1845` | `if identidade_da_conexao(using) != banco:` → `if False:` | Troca de schema após o efeito, antes da baixa. `app/ponto/tests/test_folha_online_defasagem.py:641` |
| `app/chamados/reconciliador.py:1855` | `if identidade_da_conexao(using) != banco:` → `if False:` | Troca de schema ao sair do savepoint com falha, antes de debitar a tentativa. `app/ponto/tests/test_o_outbox_celula.py:308` |
| `app/chamados/reconciliador.py:1882` | `politica.get('celula')` → `evento.celula_id` | Adulteração só da célula no JSON, com FK e demais campos intactos. `app/ponto/tests/test_folha_online_defasagem.py:644` |
| `app/chamados/reconciliador.py:2033` | Remover `mes=mes, ano=ano` do filtro de carimbo vigente | Zero legítimo no mês alvo com carimbo vigente em outro mês. `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:423` |

## 11/12 23:06 · sessao 76646a8ebb32 · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

Implementei a cura na cópia e entreguei o [r.md](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/r.md:1). Os dois invalidantes consultam a `GUARDA_COMPETENCIA` pelo par `(mes, ano)`. Competências exportadas sem linha na guarda continuam elegíveis à invalidação. A REGEN chama o recálculo e tem caminho próprio para restaurar o previsto. [fechamento.py:1953](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/ponto/services/fechamento.py:1953) · [fechamento.py:1997](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/ponto/services/fechamento.py:1997) · [r.md:8](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/r.md:8)

Na verificação em memória, os dois RED falharam por asserção na base, os três casos passaram na candidata e o controle de outubro passou em todas as variantes. Também passaram 155 testes existentes sem banco. [r.md:14](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/r.md:14) [nao verificado]

- O **m1** remove a exclusão dos pares guardados em `invalidar_previsto` e derruba a asserção do `post_save`. [m1.patch:8](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/mutantes_c2/m1.patch:8)
- O **m2** remove o salto dos pares guardados em `invalidar_fechamento` e derruba a asserção de preservação de `derivado_em` e `atualizado_em`. [m2.patch:8](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/mutantes_c2/m2.patch:8)

A execução com ORM ficou **[nao verificado]** porque o Python local não importou `django.core`. O RED-CERTO com ORM fica com o Code, seguido da revisão final pelo opus. [r.md:25](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/r.md:25)

## 11/12 23:02 · sessao 310b0fbd7ba3 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a c23 e o relato em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1). O aviso de cadastro ilegível agora consulta em lote o vínculo que responde por `hoje`, com os mesmos filtros de colaboradores e a mesma mensagem. [app/relatorios/views_pend.py:17](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/relatorios/views_pend.py:17)

Com acesso a dados simulado em memória, a c22 falhou por asserção ao retornar `{}` no lugar do aviso. A c23 passou. O mutante `m1` restaurou a subconsulta `ativa=True` ordenada pelo início mais recente e reproduziu a mesma falha. Os sete testes do selo estrutural passaram via `unittest`. [RED](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:176) · [m1.patch](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/mutantes_c23/m1.patch:27) · [selo](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:352) [nao verificado]

O recorte Django ficou bloqueado pela ausência de `django.core`. O recorte e a suíte inteira seguem pendentes de certificação pelo Code e de verificação pelo Opus. [app/r.md:8](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:8) [nao verificado]

```text
Consulta o vínculo do dia no aviso de cadastro ilegível

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: Pendências de Cadastro em app/relatorios/views_pend.py:104, proposta PDF em app/escala/proposta_pdf.py:36, validação de chamados em app/chamados/services/validacao.py:1359 e geração de células em app/ponto/management/commands/gerar_celulas.py:321.
LEI-AKITA: origem=app/relatorios/views_pend.py:17, testemunha=app/escala/alimentacao.py:240 e app/escala/alimentacao.py:332, RED=app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:176, quem-mais-le=app/relatorios/views_pend.py:104 e app/escala/proposta_pdf.py:36, juizes novos=0, padrao=Single Source of Truth
```

Comando do recorte a partir de `app/`. [app/r.md:20](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:20)

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test --settings=config.settings.ci \
  escala.tests.test_semselo5_ativo_nao_responde_por_dia \
  relatorios.tests.test_intervalo_piso_art71_cadastro
```

## 11/12 22:59 · sessao 1ecbfe96f922 · CANARIO-MODELO · sonda · origem=Code

RESUMO: verde | proximo: corrigir cadastro ou enviar lista ao DP | onde: [nao verificado] [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA-[nao verificado]	0	0	0	832	nao	SAIDA-SIMPLES	sonda raspada: 10=0 colabs/406 dias/{}; 11=0 colabs/426 dias/{}; corte do aval [nao verificado]; codigo da sonda nao localizado na copia [nao verificado]

_12322 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
