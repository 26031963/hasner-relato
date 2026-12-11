# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 20:51** · publicado em **11/12/2026 20:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 20:51 · sessao 781c90c543c6 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir divergencias na frota e conferir exportacoes entregues | onde: CLAUDE.md:222
COL369-TRES-RESTANTES	1 triado	1 triado	1 distinto na triagem	8 datas triadas (5 na comp. 10 e 3 na comp. 11)	nao-medido	[nao verificado]	app/docs/BACKLOG.md:1307 identifica a obra. DIAS_TRIAGEM lista so col369. TOTAL deixa o numero de colabs divergentes e a divergencia [nao verificado] nas duas competencias. A saida registra SEM_VIGENTE sem_acervo e txt_pk=nenhum nas duas, com dinheiro errado ja exportado [nao verificado]. O corte exige medir o alcance e verificar a exportacao (CLAUDE.md:222).

## 11/12 20:51 · sessao 6d26c0917345 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado | bloqueia 1 | proximo: registrar corte como OBRA; script da sonda e anexo nao localizados [nao verificado] | onde: app/docs/GRADE-MESTRA.md:277
ESMERIL-SEM-BORDA	26	30	42	1112	nao-medido	OBRA	contagens da saída raspada [nao verificado]; ID: app/docs/GRADE-MESTRA.md:277

## 11/12 20:50 · sessao 3cbd1cf22ce6 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias e conferir o historico de exportacoes da emp4 em 10 e 11/2026 | onde: CLAUDE.md:222
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	ID em app/docs/GRADE-MESTRA.md:244. A saida fornecida traz SEM_VIGENTE, sem_acervo e txt_pk=nenhum nos dois meses. O codigo pode retornar sem vigente mesmo com TXT invalidado no historico (app/folha/export.py:693-698). OBRA pelo «senao» do pedido, pois os requisitos de SAIDA-SIMPLES ficaram [nao verificado] (CLAUDE.md:222-223).

## 11/12 20:50 · sessao e875ea0d18b4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir a baixa 4 -> 1 e opus verificar | onde: app/ponto/tests/test_dia_da_batida_resto35a3.py:98

As três provas passaram na a10 e falharam nas asserções esperadas no HEAD `04e402667` e nos respectivos mutantes, com zero erros de execução. Passaram **123 testes funcionais e 54 selos estruturais em memória**. [Relato e comandos do recorte](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13)

| Leitor | Resultado e mutante |
| --- | --- |
| DIFF | Com 1,00 h noturna injetada, deu `cego_horas_noturnas=1`, zero divergência no relatório e no CSV e exclusão em `--contra-gravado`. O mutante volta a percorrer só `v.minutos` e derruba as quatro asserções. [Prova](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:304) · [m_1_diff.patch](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_a10/m_1_diff.patch:7) |
| Cartório | A lavra normal registrou `PREVISTO_COM_DIA_INDEFINIDO` com `pulados=0`, seguido de `pulados=1` na repetição. O mutante restaura o filtro de previsto positivo e a primeira lavra devolve `(1, [])`. [Prova](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:356) · [m_2_cartorio.patch](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_a10/m_2_cartorio.patch:7) |
| P13 | `hora` devolveu `(True, 'slot_vinculada', 2)` tanto na leitura avulsa quanto no C6. A PK 1 isolada deixou esse ramo ausente, e `data_hora` escolheu a PK 2 pelo instante declarado. O mutante volta a escolher a primeira PK da janela civil e derruba as três asserções de `hora`. [Prova](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:379) · [m_3_p13.patch](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_a10/m_3_p13.patch:7) |

A pendência de lei é o par das PKs simultâneas da autópsia, com **300 min de diferença em 20/11**, sob MOTOR-LE-O-TURNO. As provas do leitor deram **120/120 min** e **120/0 min**, com abertura só em 21/11. [Pendência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:3) · [Prova do leitor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:181)

A árvore está pronta, com HEAD em `04e402667` e índice sem alterações, conforme a restrição de commit do brief. A prova ORM antiga recebeu a entrada que forma o par noturno. Sua execução, a suíte Django integral, o efeito em produção e a certificação pelo Code e pelo opus ficam [nao verificado]. [Entrega](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:48) · [Prova ORM](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/chamados/tests/test_selo_batida_com_origem.py:97)

```text
RESTO-35 A10 completa a leitura do DIFF, cartório e P13

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
quem-mais-le: DIFF por colaborador, CSV e mensal gravado (app/ponto/management/commands/diff_calculador.py:407), lavra do cartório (app/ponto/services/cartorio.py:1649), materialização avulsa e C6 (app/chamados/juizes.py:827)
LEI-AKITA: origem=app/ponto/management/commands/diff_calculador.py:312 + app/ponto/services/cartorio.py:1635 + app/chamados/juizes.py:280, testemunha=app/ponto/calculador/alimentacao.py:543 + app/ponto/supra_juiz.py:314 + app/ponto/turnos.py:3066, RED=app/ponto/tests/test_dia_da_batida_resto35a8.py:306 + app/ponto/tests/test_dia_da_batida_resto35a8.py:356 + app/ponto/tests/test_dia_da_batida_resto35a8.py:381, quem-mais-le=DIFF por colaborador/CSV/gravado + lavra do cartório + materialização avulsa/C6, juizes novos=0, padrao=Single Source of Truth
```

## 11/12 20:49 · sessao 6d0aaef28b6a · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar o caso ao DP | onde: app/docs/BACKLOG.md:1802
CARIMBO-QUE-A-CELULA-DESMENTE	0	1	1	1	nao	SAIDA-SIMPLES	Saída raspada, linhas 10, 13, 19 e 20 desde o banner: 1 candidato em 24/10/2026, contado na competência 11. A linha 21 indica que o carimbo não exporta, conforme app/docs/BACKLOG.md:1802. Corte em CLAUDE.md:222. Valores dos arquivos exportados e comentário da primeira linha do script [nao verificado].

## 11/12 20:49 · sessao 6f6cd51110c5 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: completar a isenção SDF, corrigir a medição das pausas e a lista do DP, e preservar o modo usado pelos leitores | onde: app/escala/models.py:590

### 1. Validação do cadastro

A guarda usa a jornada líquida prevista. Acima de 360 minutos, recusa intervalo inferior a 60. Percorre os sete dias da semana, usa o override no dia aplicável, exclui folgas e, na personalizada, julga os dias do mapa. Em 12x36 e 24x48, julga o turno mesmo quando a fase mora no vínculo. A recusa informa dias, jornada, intervalo declarado, mínimo e CLT art. 71. O wizard entrega a mensagem ao usuário. `app/escala/models.py:17`, `app/escala/models.py:596`, `app/escala/models.py:620`, `app/escala/models.py:824`, `app/escala/views_wizard.py:107`, `app/core/respostas.py:159`.

- **B1 — Falta a isenção SDF.** A única isenção consultada é `intervalo_indenizavel`. A duração vem do campo do cadastro, cujo default de 60 já existia. A guarda lê zero como zero, mas uma criação sem duração informada pode passar com os 60 do default. O teste do override sem janela depende justamente desse valor omitido. `x_aval_1615.txt:1`, `app/escala/models.py:108`, `app/escala/models.py:590`, `app/escala/services/cadastro_tipo.py:240`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116`.
- **B2 — A guarda aceita pausas que não perfazem 60 minutos dentro do turno.** Em ensaio em memória, `clean()` aceitou 08h–17h com dois pares idênticos de 12h–12h30 e aceitou um override 08h–17h com pausa 06h–07h. O primeiro caso tem 30 minutos distintos de pausa. O segundo tem zero dentro do turno. O helper soma as durações, a checagem geométrica só examina o primeiro par escalar e o override só passa por checagem de formato e presença do par. Incidência em produção [nao verificado]. `app/escala/utils.py:2395`, `app/escala/models.py:605`, `app/escala/models.py:654`, `app/escala/models.py:697`.

### 2. Lista do DP e escala 157

A lista chama o mesmo `intervalos_abaixo_do_piso()` da guarda, filtra o piso de 60 e deduplica pelo ID do tipo. A fixture da 157, PK 590, prova uma única entrada para dois vínculos. O dado raspado relata 720 minutos de jornada e pausa zero, condições que produzem a entrada pelo cadastro. A aparição na tela real do DP [nao verificado]. `app/escala/models.py:625`, `app/relatorios/pendencias.py:135`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:103`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:141`, `x_c16_r.md:14`.

- **B3 — O vínculo da célula pode furar o recorte de vigência.** A lista carrega a geradora pela PK mesmo quando ela foi excluída da consulta de vigentes. Com uma célula de hoje, uma geradora inativa e sem data de fim entra na lista se o tipo violar o piso. Com uma geradora vencida e um sucessor vigente, o leitor devolve `None` e omite o sucessor. Reproduzi os dois casos em memória com o seletor real. A fixture cobre a vencida sem célula e a precedência de uma geradora ativa sobre um vínculo sobreposto. `app/relatorios/pendencias.py:139`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:281`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:119`.
- **B4 — Um cadastro semanal legado pode derrubar a lista inteira.** Com `dias_trabalho_semana='0,1,'`, o caminho da lista propaga `ValueError` antes de renderizar. A validação de campo do `clean()` só protege a gravação. Reproduzi a exceção pela função da lista em memória. A existência desse legado em produção [nao verificado]. `app/escala/models.py:602`, `app/escala/models.py:711`, `app/escala/models.py:830`, `app/relatorios/pendencias.py:152`, `app/relatorios/views_pend.py:87`.

### 3. Escopo e leitores

O patch fornecido deixa fora fábrica, pautas, motor v2, exportação, `GUARDA_COMPETENCIA` e `core/juizes.py`. Os `except` do cadastro convertem erros de entrada em `ValidationError`. A guarda passa a percorrer o leitor preexistente de 5x2 e 6x1, que engole `ValueError` de folga malformada e assume os dias do ciclo. A atribuição exata ao commit `65f62fddb` e o censo completo contra a base ficam [nao verificado]. A cópia veio sem metadados Git. `x_diff_base_c16.patch:1`, `app/escala/models.py:602`, `app/escala/models.py:697`, `app/escala/models.py:715`, `app/escala/models.py:835`.

A extração em `utils.py` preserva o valor de `minutos_previstos_do_dia` para os mesmos marcos e pausas. A ordem de `CelulaDia.chaves_do_turno()` é usada na validação do override. O leitor usual `marcos_do_dia()` continua lendo as quatro chaves diretamente. Essas duas mudanças, por si, preservam os valores dos leitores usuais. `app/escala/utils.py:2391`, `app/escala/utils.py:2483`, `app/escala/models.py:335`, `app/escala/models.py:681`, `app/escala/models.py:1670`.

- **B5 — A mudança do modo gravado amplia o escopo e altera leitores.** Com somente o segundo par completo, a base derivava `duracao` e a c16 deriva `fixo`. Em 08h–17h, segundo par 12h–13h e duração cadastrada de 60, o DNA gerado muda `intervalo_livre` de `True` para `False`. Sem batidas ou marcos de pausa, a ata passa de 60 para zero. Se o primeiro par tem só início, o leitor usual também passa a expor esse marco parcial. Efeito em valores gravados ou exportados em produção [nao verificado]. `x_diff_base_c16.patch:1`, `app/escala/models.py:243`, `app/escala/models.py:310`, `app/escala/models.py:344`, `app/escala/models.py:706`, `app/ponto/management/commands/gerar_celulas.py:90`, `app/ponto/juiz_batida.py:177`, `app/ponto/juiz_batida.py:399`, `app/ponto/juiz_batida.py:416`.

### 4. Testes e mutante sobrevivente [nao verificado]

O recorte fornecido registra 80 testes verdes, dez mutantes mortos e 19.961 testes verdes na suíte inteira. No ensaio isolado, m1–m6 e m8–m10 chegaram a asserções de negócio. M7 morreu com exceção inesperada na primeira leitura semanal, antes da asserção, e protege compatibilidade de leitura. Os erros adicionais de m3 e m5 no recorte estão sem traceback [nao verificado]. Os dois selos AST de marcos verificam a forma do código. `x_recorte_c16.txt:1`, `x_recorte_c16.txt:12`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:91`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:149`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:50`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:68`, `app/escala/tests/test_celula_segundo_intervalo.py:209`.

**Mutante sobrevivente.** Em `app/escala/models.py:615`, trocar a condição por:

```python
if declarado < (30 if piso == 60 and modo == self.INTERVALO_DURACAO
                and self._override_do_dia(data) else piso):
```

A candidata recusa sábado 08h–17h sem janela, com duração explícita de 30, por jornada líquida de 8h30. O mutante aceita. Os 22 testes isolados passaram nos dois, com Django e ORM simulados em memória. O teste de integração da tela e a suíte inteira com esse mutante [nao verificado]. `app/escala/models.py:605`, `app/escala/models.py:615`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:156`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:50`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:83`.

### 5. Chamadores e risco operacional

- **Wizard, admin e ações sobre o tipo.** `save()` chama `full_clean()` mesmo com `update_fields`. O selo da 157 recusa renomear e aceita corrigir. A base já recusava o molde 07h–19h com duração zero. Uma recusa nova demonstrável é o override longo sem janela em tipo de modo fixo com padrão válido. A ação de aceitar folga de um chamado LIMBO também grava o tipo e pode recusar antes de reconciliar os chamados. `app/escala/models.py:798`, `app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:79`, `app/chamados/services/limbo_folgas.py:90`, `x_diff_base_c16.patch:1`.
- **Importação, fixtures e lotes.** Fixtures que chamam `save()` passam pela guarda. Os testes simulam o legado com `QuerySet.update()`. O importador encontrado está em `.disabled` e usa `get_or_create`, que busca pelo código antes de criar. O comando manual `diff_reclassificar_partido` grava `tipo_base` com `update_fields` dentro de transação e pode abortar ao encontrar um tipo recusado. Uso real do importador ou incidência no lote [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55`, `app/ponto/legacy/aej_importer.py.disabled:94`, `app/escala/services/cadastro_tipo.py:135`, `app/ponto/management/commands/diff_reclassificar_partido.py:234`, `app/config/crons.py:1134`.
- **Cron e produção.** O cron diário `gerar_celulas` lê o tipo e grava `CelulaDia`, portanto a nova validação de `save()` do tipo fica fora desse caminho. Ele consome os marcos, as pausas e o modo, por isso pode refletir o efeito do B5 após uma edição. Há caminhos demonstráveis de recusa de edição, aborto de lote e falha na tela do DP. Parada operacional em produção [nao verificado]. `app/config/crons.py:425`, `app/ponto/portas/celula.py:1008`, `app/ponto/portas/celula.py:1033`, `app/ponto/management/commands/gerar_celulas.py:85`, `app/relatorios/views_pend.py:87`.

## 11/12 20:49 · sessao 74fe2ef260b2 · - · - · origem=Ronald (tmux)

- **A edição de cadastro legado passa pela trava.** Admin e wizard chegam a `TipoEscala.save()`, que chama `full_clean()` antes de gravar, inclusive com `update_fields`. O wizard devolve o motivo. O teste da 157 prova recusa ao renomear e aceitação depois de corrigir. A base do diff também recusava o molde 07–19 com duração explícita zero. O caso comprovadamente novo é o override longo sem janela, em tipo cujo turno padrão tem janela válida. `app/escala/admin.py:7–15`, `app/escala/views_wizard.py:107–112`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:376–383`, `app/escala/models.py:798–799`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55–89`, `x_diff_base_c16.patch:1` (anexo, hunks de guarda e `save`).
- **Há outros atos atingidos.** Aceitar folga pelo chamado grava o tipo e devolve a recusa antes da reconciliação. O comando manual de reclassificação grava `tipo_base` com `update_fields` dentro de uma transação, de modo que um tipo recusado aborta o lote. O `--apply` manual de ajuste automático também pode falhar ao gravar um derivado que conserve a infração. Ocorrência desses casos em produção [nao verificado]. `app/chamados/services/limbo_folgas.py:90–102`, `app/chamados/views.py:431–436`, `app/escala/services/cadastro_tipo.py:135–136`, `app/ponto/management/commands/diff_reclassificar_partido.py:234–255`, `app/ponto/management/commands/diff_reclassificar_partido.py:290`, `app/config/crons.py:1134–1141`, `app/escala/management/commands/ajustar_escalas_auto.py:44–48`, `app/escala/management/commands/ajustar_escalas_auto.py:93–96`, `app/escala/services/cadastro_tipo.py:425–440`.
- **O cron diário de geração segue outro caminho.** Carrega vínculos, lê marcos e pausas e grava `CelulaDia`. O importador AEJ encontrado está em `.disabled` e faz `get_or_create` por código. Fixtures ORM que chamam `save()` passam pela guarda e o teste do legado usa `QuerySet.update()` para preparar o dado anterior. Importação executada em produção e paralisação operacional geral [nao verificado]. `app/config/crons.py:426`, `app/ponto/portas/celula.py:1008–1014`, `app/ponto/portas/celula.py:1033–1054`, `app/ponto/management/commands/gerar_celulas.py:85–111`, `app/ponto/legacy/aej_importer.py.disabled:83–105`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55–72`.
- **A lista pode apresentar tipo sem vigência declarada e omitir sucessor vigente.** Ensaio em memória com as funções reais e apenas as consultas simuladas confirmou que a geradora inativa sem fim entra pelo `mais` e ganha do vínculo vigente. Quando se dá à geradora data de fim passada, a lista fica vazia apesar do sucessor vigente. O GET também pode propagar `ValueError` ao julgar diretamente um semanal legado com `0,1,`. Presença em produção [nao verificado]. `app/relatorios/pendencias.py:139–153`, `app/escala/alimentacao.py:150–161`, `app/escala/alimentacao.py:197–204`, `app/escala/alimentacao.py:222–224`, `app/escala/alimentacao.py:281–298`, `app/escala/models.py:833`, `app/relatorios/views_pend.py:87–90`.
- **Dois falsos verdes da guarda, confirmados em memória.** Um turno personalizado de 08h a 17h com a pausa de 23h a 00h é aceito, assim como um turno de 08h a 17h com dois pares idênticos de 12h a 12h30. O auxiliar soma comprimentos, e a validação geométrica cobre somente o primeiro par escalar. `app/escala/utils.py:2395–2408`, `app/escala/models.py:605–615`, `app/escala/models.py:654–672`, `app/escala/models.py:697–704`.
- **Há efeito indireto nos leitores.** Em turno de 08h a 17h com apenas o segundo par de 12h a 13h e duração 60, a candidata grava modo fixo. As chamadas convencionais ainda retornam marcos sem pausa, mas um DNA novo passa a registrar `intervalo_livre=False`. Sem batidas de pausa, o juiz muda de 60 min pela duração para 0 min pelo DNA fixo sem pausa. O classificador de marcos também passa a reconhecer o segundo par no ramo que lê os escalares cadastrados. `app/escala/models.py:243–256`, `app/escala/models.py:310–317`, `app/escala/models.py:344–354`, `app/escala/models.py:706`, `app/ponto/management/commands/gerar_celulas.py:90–111`, `app/ponto/juiz_batida.py:177–180`, `app/ponto/juiz_batida.py:399–419`, `app/ponto/marcos.py:104–113`.
- **Mutante por inspeção.** Fatiar a lista retornada com `[:1]` preserva os sete dias da 157 no mesmo grupo e as testemunhas com um único grupo infrator. Perde o segundo resultado para uma personalizada com segunda de pausa 30 e terça de pausa 45. Execução do mutante na suíte inteira [nao verificado]. `app/escala/models.py:615–618`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:79–89`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:50–66`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:141–146`.

## 11/12 20:48 · sessao f32f8b81a9e0 · - · - · origem=Ronald (tmux)

O recorte de `minutos_previstos_do_dia` preserva o resultado para os mesmos marcos e pausas. A extração conserva a virada de 24 horas, os descontos em sequência e o uso dos marcos do primeiro par quando a coleção está vazia. A ordem de `CelulaDia.chaves_do_turno()` entra na validação da forma do override. O leitor cotidiano continua extraindo `hi`, `hf`, `hii` e `hfi` diretamente. `x_diff_base_c16.patch:1`, `app/escala/utils.py:2391`, `app/escala/utils.py:2469`, `app/escala/utils.py:2483`, `app/escala/models.py:335`, `app/escala/models.py:681`.

A derivação e gravação do modo ampliam o escopo. Confirmei em memória que um turno 08h–17h com somente o segundo par 12h–13h passa pelo `clean()` e muda de duração para fixo. Para o dia gerado sem batidas, isso muda `intervalo_livre` no DNA e a leitura da ata de 60 para 0 quando a duração registrada é 60. Com o primeiro par incompleto e segundo completo, confirmei também que a tupla cotidiana passa a expor o marco isolado do primeiro par. `x_diff_base_c16.patch:1`, `app/escala/models.py:243`, `app/escala/models.py:310`, `app/escala/models.py:344`, `app/escala/models.py:655`, `app/escala/models.py:706`, `app/ponto/management/commands/gerar_celulas.py:90`, `app/ponto/management/commands/gerar_celulas.py:111`, `app/ponto/juiz_batida.py:177`, `app/ponto/juiz_batida.py:399`, `app/ponto/juiz_batida.py:416`.

O patch fornecido enumera sete caminhos. Fábrica, pauta, motor, guarda de competência e `core/juizes.py` estão fora desses sete caminhos. O relato menciona 14 caminhos e a cópia é desprovida de metadados Git. A atribuição ao commit e o censo dos 14 [nao verificado]. As duas capturas alteradas convertem horários e dias inválidos em `ValidationError`. A nova guarda também chama o leitor que já engole `ValueError` em folga malformada de 6x1 e 5x2. `x_diff_base_c16.patch:1`, `x_c16_r.md:1`, `app/escala/models.py:602`, `app/escala/models.py:697`, `app/escala/models.py:711`, `app/escala/models.py:835`.

A lista ainda pode trazer um cadastro sem vínculo vigente. Uma célula que aponta para vínculo desativado sem fim faz a segunda carga recuperar o vínculo excluído pela query inicial, e o ramo da geradora o aceita apenas pela faixa de datas. A mesma lista pode abortar a página inteira com o semanal legado `0,1,`, pois chama diretamente o veredito e o leitor converte cada segmento com `int`. Ocorrências desses casos em produção [nao verificado]. `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:281`, `app/relatorios/pendencias.py:139`, `app/relatorios/pendencias.py:152`, `app/escala/models.py:596`, `app/escala/models.py:830`, `app/relatorios/views_pend.py:87`.

## 11/12 20:48 · sessao c6cf688d8ddb · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 14 | proximo: conferir o acervo de 10 e 11 e medir os residuos com origem comprovada | onde: CLAUDE.md:222

### CARIMBO-QUE-A-CELULA-DESMENTE

```python
# CARIMBO-QUE-A-CELULA-DESMENTE
# bin/sonda_leitura.sh:237-240 — Django e tenant juliani entram pelo executor.
# app/folha/models.py:75-102,192-226; app/folha/export.py:661-699
# app/folha/services/vigia_txt.py:287-321; app/docs/BACKLOG.md:1802
# app/chamados/services/relavra_via.py:171-184; app/chamados/services/fabrica_da_celula.py:191-209
# app/ponto/services/fechamento.py:46-52 registra a 10 paga a mão e sem TXT
# em 25/11. Estado atual e valores pagos [nao verificado].
# Linhas da cópia fornecida. Identidade git e execução das sondas [nao verificado].
# O Python só lê. O executor cria temporário e trilha (bin/sonda_leitura.sh:216-218,248-250).
import logging

from django.db.models import BooleanField, ExpressionWrapper, F, Q
from django.utils import timezone

from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa
from chamados.services.relavra_via import q_carimbo_desfazivel
from colaboradores.models import Empresa
from escala.models import CelulaDia
from folha.export import competencia_entregue, hash_do_txt, janela_competencia
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

logging.disable(logging.CRITICAL)
agora = timezone.now()
provas = {p["export_id"]: p for p in q2_conteudo_x_prova()["linhas"]}
todos = set()
for mes in (10, 11):
    residuo = set()
    for emp in Empresa.objects.order_by("pk"):
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"],
                  prova["motivo"], hash_do_txt(txt.conteudo or ""))
        perguntas = PerguntaDisputa.objects.filter(
            Q(celula__veredito_em__isnull=True) | Q(celula__veredito_em__lt=F("materializada_em")),
            colaborador__empresa=emp, data_evento__range=janela_competencia(emp, mes, 2026),
            via_resolucao=PerguntaDisputa.VIA_CELULA_ABSOLVEU,
            materializada_em__isnull=False, celula__veredito__in=CelulaDia.VEREDITOS_ACUSAM,
        ).select_related("colaborador__empresa", "celula", "disputa", "chamado_destino").annotate(
            pela_porta=ExpressionWrapper(q_carimbo_desfazivel(so_disputa_aberta=True),
                                        output_field=BooleanField()))
        for p in perguntas.iterator():
            viva = pergunta_viva(p, agora=agora)
            destino = ("admin" if p.disputa.fechada_em else
                       "julgamento_ja_cobre" if viva and p.pela_porta else "conferir_estrutura")
            ordem = "veredito_nulo" if p.celula.veredito_em is None else "veredito_anterior"
            print("CARIMBO", emp.pk, mes, p.colaborador_id, p.data_evento, ordem, destino)
            if destino == "conferir_estrutura":
                residuo.add((p.colaborador_id, p.data_evento))
    print("CANDIDATOS_ESTRUTURA", mes, len({pk for pk, _ in residuo}), len(residuo))
    todos.update(pk for pk, _ in residuo)
print("CANDIDATOS_DISTINTOS_10_11", len(todos))
print("NAO-EXPORTA via_resolucao e materializada_em são campos da pergunta (app/docs/BACKLOG.md:1802)")
```

### COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA

```python
# COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA
# bin/sonda_leitura.sh:237-240; app/docs/BACKLOG.md:1829
# app/folha/models.py:75-102,203-226,315-318,343-368; app/folha/views.py:255-269
# app/folha/export.py:34-45,661-699,795-850,869-896; app/folha/services/vigia_txt.py:120-192,287-321
# app/ponto/services/fechamento.py:627-655
import logging
from collections import defaultdict
from decimal import Decimal

from colaboradores.models import Colaborador
from folha.export import (
    _rubricas_map, classificar_export, competencia_entregue, conteudo_do_txt,
    hash_do_txt, montar_linhas_export, validar_layout_dominio,
)
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import diff_de_linhas, q2_conteudo_x_prova
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
ID = "COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA"
NV = "[nao verificado]"
c = Colaborador.objects.select_related("empresa").get(pk=30)
emp = c.empresa
provas = {p["export_id"]: p for p in q2_conteudo_x_prova([emp.pk])["linhas"]}
mat = (c.codigo_dominio or "").strip().zfill(10)
codigos = Colaborador.objects.filter(empresa=emp).values_list("codigo_dominio", flat=True)
univoca = (mat.isascii() and mat.isdecimal() and len(mat) == 10 and int(mat) != 0
           and sum((cod or "").strip().zfill(10) == mat for cod in codigos) == 1)
tipos = defaultdict(set)
for r in _rubricas_map(emp).values():
    tipos[r.codigo_fopag.zfill(4)].add(r.tipo)
totais = []
for mes in (10, 11):
    regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
        empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
    for r in regs:
        print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
              r.hash_sha256, r.invalidada_em, r.substituida_por_id)
    txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
    pk_txt = txt.pk if txt else "nenhum"
    n, total = NV, NV
    if txt is None:
        print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
    else:
        prova = provas[txt.pk]
        print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
              hash_do_txt(txt.conteudo or ""))
        if not txt.conteudo and txt.total_linhas:
            print("SEM_CONTEUDO", txt.pk, NV)
        elif not univoca:
            print("CHAVE_INDETERMINADA", c.pk, NV)
        else:
            fs = recalcular_fechamento_mes(
                mes, 2026, empresa_id=emp.pk, colaborador_ids=[c.pk],
                somente_leitura=True, calcular_devido=True, retornar_objeto=True, propagar_falha=True)
            itens = classificar_export(emp, mes, 2026, fechamentos=list(fs.values()))
            item = next((i for i in itens if i["colaborador_id"] == c.pk), None)
            print("PORTA_ATUAL", c.pk, mes, (item["status"], item["motivo"]) if item else "sem_mensal")
            novas, _ = montar_linhas_export(emp, mes, 2026, itens=itens, fechamentos=list(fs.values()))
            antigas = (txt.conteudo or "").splitlines()
            if validar_layout_dominio(antigas) or validar_layout_dominio(novas):
                raise ValueError(f"layout inválido txt_pk={txt.pk} mes={mes}")
            d = diff_de_linhas(conteudo_do_txt(antigas), novas)
            if d["desconhecidas"] or d["datas_sem_dono"]:
                raise ValueError(f"linhas sem chave txt_pk={txt.pk}")
            tem_antes = any(l.startswith("10" + mat) for l in antigas)
            tem_depois = any(l.startswith("10" + mat) for l in novas)
            print("PRESENCA", c.pk, mes, "txt", int(tem_antes), "porta_atual", int(tem_depois))
            if tem_antes and tem_depois:
                horas_cent = 0
                unidade_pendente = False
                houve_delta = False
                for linha in d["valor_moveu"]:
                    if linha["matricula"] != mat:
                        continue
                    rub = linha["rubrica"]
                    delta = linha["valor_hoje"] - linha["valor_vigente"]
                    print("DELTA_LAYOUT", c.pk, mes, rub, delta)
                    houve_delta = True
                    if tipos[rub] == {"horas"}:
                        horas_cent += abs(delta)
                    else:
                        unidade_pendente = True
                for linha in d["datas_por_chave"]:
                    if linha["matricula"] == mat:
                        houve_delta = True
                        unidade_pendente = True
                        print("DATAS", c.pk, mes, linha["rubrica"],
                              linha["so_no_vigente"], linha["so_em_hoje"])
                print("COTEJO_ATUAL", c.pk, mes, int(houve_delta),
                      f"{Decimal(horas_cent) * Decimal('0.6'):.2f}min")
                if prova["estado"] == "BATE" and not unidade_pendente:
                    n, total = int(houve_delta), f"{Decimal(horas_cent) * Decimal('0.6'):.2f}min"
            else:
                print("OBRIGACAO_HISTORICA_INCLUSAO", c.pk, mes, NV)
    totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={n} divergencia={total} txt_pk={pk_txt}")
print(*totais, sep="\n")
```

### COL369-TRES-RESTANTES

```python
# COL369-TRES-RESTANTES
# bin/sonda_leitura.sh:237-240; app/docs/BACKLOG.md:1307,1459; app/docs/PROMPTS.md:324
# app/folha/models.py:75-102,203-226; app/folha/export.py:233-254,462,661-699,795-850
# app/folha/services/vigia_txt.py:287-321; app/ponto/models.py:328-354
# app/ponto/juiz_batida.py:217; app/ponto/services/espelho.py:347-353,1008
import logging

from django.db.models import F

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from folha.export import (
    _rubricas_map, agregar_export_dominio, competencia_entregue, hash_do_txt,
    janela_competencia, validar_layout_dominio,
)
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova
from ponto.juiz_batida import periodos_do_dia
from ponto.models import DiaPago
from ponto.services.espelho import _periodos_por_data, autoridade_do_periodo

logging.disable(logging.CRITICAL)
ID = "COL369-TRES-RESTANTES"
NV = "[nao verificado]"
c = Colaborador.objects.select_related("empresa").get(pk=369)
emp = c.empresa
provas = {p["export_id"]: p for p in q2_conteudo_x_prova([emp.pk])["linhas"]}
rub = _rubricas_map(emp).get("intrajornada_diurna")
mat = (c.codigo_dominio or "").strip().zfill(10)
univoca = (mat.isascii() and mat.isdecimal() and len(mat) == 10 and int(mat) != 0 and
           sum((cod or "").strip().zfill(10) == mat for cod in Colaborador.objects.filter(
               empresa=emp).values_list("codigo_dominio", flat=True)) == 1)
totais = []
for mes in (10, 11):
    regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
        empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
    for r in regs:
        print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
              r.hash_sha256, r.invalidada_em, r.substituida_por_id)
    txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
    if txt is None:
        print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
    else:
        prova = provas[txt.pk]
        print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
              hash_do_txt(txt.conteudo or ""))
        if not txt.conteudo and txt.total_linhas:
            print("SEM_CONTEUDO", txt.pk, NV)
        elif not univoca:
            print("CHAVE_INDETERMINADA", c.pk, NV)
        else:
            linhas = (txt.conteudo or "").splitlines()
            if validar_layout_dominio(linhas):
                raise ValueError(f"layout inválido txt_pk={txt.pk}")
            impresso = agregar_export_dominio(linhas).get(mat, {})
            print("0243_MENSAL_LAYOUT", c.pk, mes, impresso.get("0243", "ausente"))
    ini, fim = janela_competencia(emp, mes, 2026)
    celulas = CelulaDia.objects.filter(colaborador=c, data__range=(ini, fim))
    tipos = set()
    for cel in celulas.filter(escala_geradora__tipo_escala__isnull=False).select_related(
            "escala_geradora__tipo_escala"):
        r = periodos_do_dia(cel, cel.escala_geradora.tipo_escala, conferir_tipo_nominal=True)
        if any(p.get("tipo_divergente") for p in r.get("papeis", ())):
            tipos.add(cel.data)
    pagos = DiaPago.objects.filter(
        colaborador=c, ano=2026, mes=mes, versao="motor", tipo=DiaPago.TIPO_DIA)
    zeros = set(pagos.filter(horas_trabalhadas__gt=0, minutos_realizados=0).values_list("data", flat=True))
    invertidos = set(celulas.filter(escala_geradora__data_fim__lt=F(
        "escala_geradora__data_inicio")).values_list("data", flat=True))
    print("DIAS_TRIAGEM", c.pk, mes, sorted(tipos), sorted(zeros), sorted(invertidos))
    if tipos or zeros:
        por_dia = _periodos_por_data(autoridade_do_periodo(c, ini, fim, competencia=(2026, mes)).resultado)
        for dia in sorted(tipos | zeros):
            minutos = sum(p.minutos_intrajornada_indenizada for p in por_dia.get(dia, ()))
            print("INTRA_MOTOR_MIN", c.pk, mes, dia, round(minutos, 2))
    print("ATRIBUICAO_DAS_RUBRICAS_MENSAIS_AOS_DIAS", c.pk, mes, NV)
    pk_txt = txt.pk if txt else "nenhum"
    totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={NV} divergencia={NV} txt_pk={pk_txt}")
if rub is None or rub.codigo_fopag.zfill(4) != "0243":
    print("NAO-EXPORTA intrajornada sem mapeamento atual para 0243 (app/folha/export.py:462,1100)")
else:
    print(*totais, sep="\n")
```

### GRADE-09-PAUTA

```python
# GRADE-09-PAUTA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:661-699; app/folha/services/vigia_txt.py:287-321
# app/docs/BACKLOG.md:1089; app/ponto/services/cartorio.py:228-250,1006-1028
# app/ponto/management/commands/celula_veredito_velho.py:155-190
# app/pautas/management/commands/pauta_pago_x_devido_exportada.py:54-58,98-139
from colaboradores.models import Empresa
from folha.export import competencia_entregue, hash_do_txt
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

ID = "GRADE-09-PAUTA"
NV = "[nao verificado]"
provas = {p["export_id"]: p for p in q2_conteudo_x_prova()["linhas"]}
totais = []
for mes in (10, 11):
    for emp in Empresa.objects.order_by("pk"):
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
                  hash_do_txt(txt.conteudo or ""))
        print("BLOQUEIO", emp.pk, mes, "ensaio da 09 e efeito da relavra nas rubricas", NV)
        pk_txt = txt.pk if txt else "nenhum"
        totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={NV} divergencia={NV} txt_pk={pk_txt}")
print(*totais, sep="\n")
```

### INTERMITENTE-K-FORA-DO-DNA

```python
# INTERMITENTE-K-FORA-DO-DNA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:453-475,661-699,831-849; app/folha/services/vigia_txt.py:287-321
# app/escala/utils.py:1483-1494,1525; app/escala/models.py:1715-1740; app/docs/BACKLOG.md:1712
from colaboradores.models import Empresa
from folha.export import competencia_entregue, hash_do_txt
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

provas = {p["export_id"]: p for p in q2_conteudo_x_prova()["linhas"]}
for mes in (10, 11):
    for emp in Empresa.objects.order_by("pk"):
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
                  hash_do_txt(txt.conteudo or ""))
print("K_HISTORICO_E_EFEITO_INDIRETO_NA_APURACAO [nao verificado]")
print("NAO-EXPORTA largura posicional da grade (app/folha/export.py:831-849)")
```

### JANELA-DO-NOTURNO-CRAVADA

```python
# JANELA-DO-NOTURNO-CRAVADA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:461,661-699,1100-1107; app/folha/services/vigia_txt.py:287-321
# app/core/regua_cct.py:231-258; app/ponto/motor_calculo_v2.py:44-45,82-118
# app/docs/BACKLOG.md:1832; app/docs/RELATO.md:5693-5699
from colaboradores.models import Empresa
from folha.export import _rubricas_map, competencia_entregue, hash_do_txt
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova

ID = "JANELA-DO-NOTURNO-CRAVADA"
NV = "[nao verificado]"
empresas = list(Empresa.objects.filter(regime_trabalhista="cct").order_by("pk"))
provas = {p["export_id"]: p for p in q2_conteudo_x_prova([e.pk for e in empresas])["linhas"]}
totais = []
for mes in (10, 11):
    for emp in empresas:
        regs = anotar_vigencia(list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes).order_by("gerado_em", "pk")))
        for r in regs:
            print("VERSAO", emp.pk, mes, r.pk, r.gerado_em.isoformat(),
                  r.hash_sha256, r.invalidada_em, r.substituida_por_id)
        txt = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
        if txt is None:
            print("SEM_VIGENTE", emp.pk, mes, "acervo_listado" if regs else "sem_acervo")
        else:
            prova = provas[txt.pk]
            print("TXT_SELECIONADO", emp.pk, mes, txt.pk, prova["estado"], prova["motivo"],
                  hash_do_txt(txt.conteudo or ""))
        rub = _rubricas_map(emp).get("adicional_noturno")
        if rub is None:
            print("NAO-EXPORTA adicional_noturno sem rubrica ativa", emp.pk, mes)
            continue
        print("FAIXA_CONVENCIONAL_HISTORICA", emp.pk, mes, rub.codigo_fopag.zfill(4), NV)
        pk_txt = txt.pk if txt else "nenhum"
        totais.append(f"TOTAL {ID} mes={mes} colabs_divergentes={NV} divergencia={NV} txt_pk={pk_txt}")
if totais:
    print(*totais, sep="\n")
elif not empresas:
    print("ESCOPO_CCT_VAZIO", NV)
```

### JUIZ-DE-DONO-DO-DIA

```python
# JUIZ-DE-DONO-DO-DIA
# bin/sonda_leitura.sh:237-240; app/folha/models.py:75-102,203-226
# app/folha/export.py:661-699,831-849; app/folha/services/vigia_txt.py:287-321
# app/docs/CORTES.md:478,623; app/docs/RELATO.md:5728; app/chamados/juizes.py:971-1012
# app/escala/services/cadastro_realidade.py:931,1245-1278; app/ponto/management/commands/e6_oraculo.py:113-195
import logging

from django.utils import timezone

from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa
from colaboradores.models import Empresa
from escala.services.cadastro_realidade import dias_da_pauta_dp, dias_na_lista, lista
from folha.export import competencia_entregue, hash_do_txt, janela_competencia
from folha.models import ExportacaoDominio, anotar_vigencia
from folha.services.vigia_txt import q2_conteudo_x_prova
from ponto.management.commands.e6_oraculo import InsumosDoDono

logging.disable(logging.CRITICAL)
agora = timezone.now()
hoje = timezone.localdate(agora)
dados = lista(agora=agora, falha_da_c5_sobe=True)
donos = dias_na_lista(dados)
pautados = dias_da_pauta_dp(dados)
pr

[truncado em 20000 de 51572 caracteres]

## 11/12 20:45 · sessao 732bffe24416 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte e Opus verificar | onde: app/ponto/tests/test_intervalo_universal.py:77

O motor publica a supressão acima da tolerância e só indeniza quando a escala existe e `intervalo_indenizavel is True`. A leitura direta continua propagando `AttributeError` se a escala existe e omite a flag, comportamento confirmado na sonda. O gabarito de duração com flag falsa agora exige `0.0` h pela L-031. `app/ponto/motor_calculo_v2.py:2123` · `app/ponto/tests/test_intervalo_universal.py:60` · `app/docs/LEIS.md:79`

### RED-CERTO

| Execução | Resultado observado |
|---|---|
| Base `931443fb9`, antes da cura | O teste novo chamou `calcular_mes` com motor e `tipo_escala` sem escala. Caiu com `AttributeError` na leitura da flag. `app/ponto/tests/test_intervalo_universal.py:82` · `app/ponto/motor_calculo_v2.py:2126` |
| Candidata | O mesmo teste passou com **60 min suprimidos e 0,0 h indenizada**. `app/ponto/tests/test_intervalo_universal.py:85` |
| Mutante 1 | Substituí a condição da escala e da flag por `True`, tornando a indenização incondicional acima da tolerância. Caíram o caso com flag falsa e o caso sem escala, ambos com `1.0` h em vez de `0.0`. `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/tests/test_intervalo_universal.py:65` · `app/ponto/tests/test_intervalo_universal.py:86` |
| Mutante 2 | Retirei só a guarda de `None`, preservando `intervalo_indenizavel is True`. Só o caso sem escala caiu, com o mesmo `AttributeError` da base. `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/tests/test_intervalo_universal.py:82` |

### Censo e verificação

- Os dublês declaram `False` nas figuras de pareamento, jornada, banco e plantão sem previsão. A partição do plantão de 26 h e o caso de dobra com rubrica própria declaram `True`. A colisão da p3 usa o cadastro compartilhado da p1. `app/ponto/tests/test_par_pelo_turno_p1.py:31` · `app/ponto/tests/test_par_pelo_turno_p3.py:110` · `app/ponto/tests/test_banco_horas_art59.py:26` · `app/ponto/tests/test_motor.py:33` · `app/ponto/tests/test_ramo2b_c2t_motor.py:21` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:21` · `app/ponto/tests/test_feriado_um_juiz.py:893` · `app/ponto/tests/test_ramo2_heranca_vao.py:44` · `app/ponto/tests/test_ramo2_heranca_vao.py:167`
- Nove chamadas legadas sem escala chegaram às asserções após a cura e falharam porque suas figuras já esperavam indenização positiva ou a dobra líquida dela. Declarei `True` nesses casos e preservei os valores esperados. `app/ponto/tests/test_motor.py:208` · `app/ponto/tests/test_motor.py:287` · `app/ponto/tests/test_motor.py:553` · `app/ponto/tests/test_motor.py:1051` · `app/ponto/tests/test_horas_trabalhadas.py:32` · `app/ponto/tests/test_horas_trabalhadas.py:43` · `app/ponto/tests/test_intra_suprimida_art71.py:36` · `app/ponto/tests/test_intra_suprimida_art71.py:46` · `app/ponto/tests/test_intra_suprimida_art71.py:59`
- Os três casos de pontualidade da `EscalaFake` passaram com as asserções originais. Sem `marcos_do_dia`, o julgador retornava antes de apurar atraso e saída antecipada. A fixture agora devolve os horários da própria figura. `app/ponto/tests/test_motor.py:35` · `app/ponto/tests/test_motor.py:883` · `app/ponto/tests/test_motor.py:892` · `app/ponto/tests/test_motor.py:994` · `app/ponto/motor_calculo_v2.py:2362`
- **71 casos passaram** na sonda `unittest` com o motor real e dublês de Django. A asserção estrutural de leitura única do E3 também passou isoladamente. Na busca ampliada, 209 casos alcançaram o publicador e nenhum dublê chegou à leitura sem a flag após os ajustes. Censo integral, suíte Django, sombra e produção [nao verificado]. `app/ponto/tests/test_intervalo_universal.py:77` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:168` · `app/ponto/motor_calculo_v2.py:2120` · `app/manage.py:11`
- A sonda reproduziu na própria base dois vermelhos de pontualidade em `test_horas_atraso` e um erro de formato das chaves de células em `test_motor_folga_pergunta_ao_vinculo`. Esses casos ficam fora do censo da p23. `app/ponto/tests/test_horas_atraso.py:47` · `app/ponto/tests/test_horas_atraso.py:69` · `app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:83` · `app/ponto/motor_calculo_v2.py:1004`

A certificação fica com o Code e o Opus. O commit ficou pendente pela proibição expressa do despacho e pelo diretório Git da worktree estar fora das raízes graváveis, conforme `git rev-parse --absolute-git-dir`. `app/docs/LEIS.md:147`

Comando de recorte para o Code. `bin/suite.sh:26`

```bash
wt=/home/ronald/wt-codex-par-pelo-turno-075322
PYTHONDONTWRITEBYTECODE=1 bash "$wt/bin/suite.sh" --dir "$wt" --only \ [nao verificado]
  'ponto.tests.test_intervalo_universal ponto.tests.test_motor ponto.tests.test_banco_horas_art59 ponto.tests.test_feriado_um_juiz ponto.tests.test_horas_trabalhadas ponto.tests.test_intra_suprimida_art71 ponto.tests.test_par_pelo_turno_p1 ponto.tests.test_ramo2_heranca_vao ponto.tests.test_ramo2b_c2l_red_motor ponto.tests.test_ramo2b_c2t_motor'
```

```text
Exige escala cadastrada para indenizar o intervalo suprimido

Publica a supressão sem indenização quando o cálculo não tem escala
em app/ponto/motor_calculo_v2.py:2126. O RED exercita o cálculo mensal
em app/ponto/tests/test_intervalo_universal.py:77.

OBRA: PAR-PELO-TURNO
quem-mais-le: fechamento em app/ponto/services/fechamento.py:1051 e espelho em app/ponto/services/espelho.py:1145 e app/ponto/services/espelho.py:1216
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2126, testemunha=app/docs/LEIS.md:79, RED=app/ponto/tests/test_intervalo_universal.py:77, juizes novos=0, padrao=Characterization Test
```

## 11/12 20:44 · sessao b7becc9612fc · - · - · origem=Ronald (tmux)

- **GRADE-09-PAUTA**. O recorte original é 09/2026. O ensaio que mede a lavra executa `apply_=True` dentro de transação e reverte, enquanto o dry-run puro não disponibiliza a ata final nem sua projeção no TXT. O efeito causal em 10/11 fica [nao verificado]. `app/docs/BACKLOG.md:1089`, `app/ponto/management/commands/celula_veredito_velho.py:155`, `app/ponto/services/cartorio.py:1216`.
- **INTERMITENTE-K-FORA-DO-DNA**. A largura usa as pausas do template vivo, o DNA não guarda `k` e a largura não integra o layout do TXT. Efeito indireto em apuração [nao verificado]. `app/escala/utils.py:1483`, `app/ponto/management/commands/gerar_celulas.py:104`, `app/folha/export.py:831`.
- **JANELA-DO-NOTURNO-CRAVADA**. O motor fixa 22h–05h. O cadastro possui a opção de prorrogação após as 05h e a cláusula registrada do SINEEPRES discute prorrogação e duração da hora. Uma faixa convencional alternativa aplicável em 10/11 fica [nao verificado]. `app/ponto/motor_calculo_v2.py:99`, `app/core/models.py:72`, `app/docs/PROMPTS.md:1290`.
- **JV1-MERGE-FILA**. F1 pede teste da janela, F3 pede contador e F4 trata do custo das consultas. F2 é a fatia financeira já sondada. Hoje PDF lê o espelho e o leitor de feriados carrega as células quando não vêm por parâmetro. `app/docs/RELATO-ARQUIVO.md:47838`, `app/docs/BACKLOG.md:2774`, `app/relatorios/pdf_espelho.py:237`, `app/core/feriados.py:151`.
- **O277**. O HEAD já exclui a dobra do intermitente pela injeção de conjunto vazio. Para procurar dobra antiga, selecione intermitentes com trabalho em feriados efetivos, inclusive quando o `DiaPago` atual já tem zero na rubrica. SDF depende do cadastro retido da O275, incluindo o ciclo `semanal` entre os candidatos incertos. `app/ponto/motor_calculo_v2.py:1076`, `app/ponto/motor_calculo_v2.py:3879`, `app/docs/BACKLOG.md:1745`, `app/docs/BACKLOG.md:1747`, `app/escala/models.py:26`.

## 11/12 20:43 · sessao 2b79bc489df4 · - · - · origem=Ronald (tmux)

- **COL30** — A porta atual e a linha do TXT são consultáveis separadamente. `RetratoFolha` guarda uma foto substituível por empresa e competência. A exportação grava o conteúdo e os totais agregados. A obrigação de inclusão na entrega histórica segue [nao verificado]. `app/folha/export.py:819`, `app/folha/models.py:315`, `app/folha/models.py:343`, `app/folha/views.py:255`.
- **COL369** — O corte vigente mantém o vínculo 1313 e deixa o 1296 inativo. A inconsistência entre trabalhadas e realizadas é verificável por dia, mas esses campos não viram rubrica direta. A 0243 é mensal no TXT. A atribuição de seu delta a dias específicos requer trilha de produção [nao verificado]. `app/docs/PROMPTS.md:324`, `app/ponto/models.py:328`, `app/folha/export.py:233`, `app/folha/export.py:453`.
- **O147** — O cotejo direto usa os três PKs do BACKLOG, o devido em memória e a linha 8069 montada pela porta. A 8069 é desconto de atraso mais antecipada. A diferença `exportado - devido` positiva indica desconto excedente em quantidade. `app/docs/BACKLOG.md:1585`, `app/ponto/services/fechamento.py:647`, `app/folha/export.py:400`, `app/folha/export.py:463`, `app/folha/export.py:795`.
- **O294** — A emp4 e as rubricas 0270/0243 são o escopo. O leitor existente identifica delta de valor e mudança de porta. A unidade da rubrica no arquivo depende de cadastro externo à linha. A autoria do movimento da 09 segue [nao verificado]. `app/docs/BACKLOG.md:1765`, `app/folha/services/vigia_txt.py:130`, `app/folha/export.py:241`.
- **RETIFICAÇÃO** — O juiz `InsumosDoDono.dono(data)` classifica o dia. O cotejo diário de `DiaPago` motor/oráculo dá a triagem, sujeita à cobertura das duas lavras. Transportar um delta mensal da 8069 para os oito dias históricos exige a lista e a prova de composição da entrega [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:182`, `app/ponto/models.py:306`, `app/docs/RELATO-ARQUIVO.md:51524`, `app/docs/RELATO-ARQUIVO.md:51539`.
- A cópia registra a 10 paga à mão, com zero `ExportacaoDominio` em 25/11. Estado em 11/12 e eventual divergência no pagamento manual seguem [nao verificado]. `app/ponto/services/fechamento.py:46`.

## 11/12 20:43 · sessao a1ecf380168b · - · - · origem=Ronald (tmux)

- CARIMBO. O recorte de ESTRUTURA usa `veredito_em` anterior ou nulo. O juiz de vitalidade e o filtro da porta de desfazer distinguem os casos que o julgamento já cobre. A disputa fechada segue para o admin. O campo do carimbo não tem rubrica. `app/docs/BACKLOG.md:1802`, `app/chamados/services/relavra_via.py:171`, `app/chamados/services/fabrica_da_celula.py:191`.
- JUIZ-DE-DONO-DO-DIA. O resíduo são os dias com pergunta viva e sem dono na lista. Para a classificação, use `InsumosDoDono.dono`; o corte atribui ao sistema só ESTRUTURA. A classificação não tem rubrica. `app/escala/services/cadastro_realidade.py:1245`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/docs/CORTES.md:623`, `app/docs/RELATO.md:5728`.
- O179. O pareador fornece minutos por dia e o juiz fornece dono. `pago_do_dia` inclui folga trabalhada e folga-feriado. O total de horas trabalhadas não é uma rubrica direta. Nexo com diferença mensal exportada [nao verificado]. `app/docs/BACKLOG.md:1618`, `app/ponto/turnos.py:757`, `app/ponto/services/dia_pago.py:913`, `app/folha/export.py:453`.
- O54. A triagem da porta e o juiz de dono permitem localizar candidatos. O RELATO identifica explicitamente dois pares de E3 em novembro. A identidade causal dos candidatos t1 [nao verificado]. O leiaute só fornece datas por rubrica no bloco de falta, o que limita a atribuição dos deltas mensais. `app/folha/porta_export.py:26`, `app/docs/BACKLOG.md:1508`, `app/docs/RELATO.md:696`, `app/folha/services/vigia_txt.py:53`.
- A seleção real é `competencia_entregue(..., registro=True, exportacoes=anotar_vigencia(regs))` e o motivo de integridade vem de `q2_conteudo_x_prova`. Se K6 não aponta um TXT entregue, a versão revogada pode ser listada como evidência histórica. `app/folha/export.py:685`, `app/folha/services/vigia_txt.py:207`, `app/folha/services/vigia_txt.py:287`.

## 11/12 20:40 · sessao 3d2cad928447 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Implementei a c21 na cópia. A antecipação compartilha as guardas de dedup e `DATA_EM_DISPUTA` com os escritores, a cauda mantém a disputa aberta enquanto houver pergunta pronta, o beco relê a colisão sob trava e o O317 devolve a validação pelo escritor existente. [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2409) · [becos.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/becos.py:67) · [passivo_validado.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/passivo_validado.py:626)

**119 testes em memória passaram.** Os 28 mutantes falharam nas asserções dirigidas e seus patches passaram em `git apply --check`. Um ensaio adicional do E4B reproduziu um erro de fixture já presente na c19, em arquivo fora do censo. [RED-CERTO](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:11) · [Mutantes](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:57) [nao verificado]

O recorte Django, a suíte inteira e o Opus ficam **[nao verificado]**. O commit ficou pendente porque os metadados Git estão fora das raízes graváveis. O comando CI e a mensagem de commit estão no relato. [Recorte CI](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:34) · [Mensagem de commit](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:629) [nao verificado]

## 11/12 20:37 · sessao 58b73f0583c9 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Implementei a f18 e registrei o laudo em [app/r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1). Na cobrança individual, a falha de leitura de `TemplatePush` sobe na origem antes de chamar o FCM. Sininho comum, lote, prévia e console mantêm o tratamento legado. [Código e censo de chamadores](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:5)

A candidata passou nas provas isoladas. Os três mutantes foram aplicados e revertidos individualmente. [Resultados e tracebacks](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:37) [nao verificado]

- **Leitura individual** volta a engolir a exceção. O teste exige a mesma instância de erro no POST e zero chamadas ao FCM. [Prova](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:68) [nao verificado]
- **mx23** antecipa a trava do Colaborador. A asserção falha porque a Empresa ainda está ausente do registro. [Prova](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:95)
- **mx25** repõe o botão `cobrar_inexistente` sem `formaction`. A asserção falha na chave enviada pelo botão. [Prova](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:123)

O recorte Django/PostgreSQL está **[nao verificado]**. O commit ficou pendente porque os metadados Git estão fora das raízes graváveis. [Comando do Code e mensagem de commit](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:49) [nao verificado]

## 11/12 20:36 · sessao b8f57f4f33b2 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 14 | proximo: recuperar as versoes do TXT com prova e medir apenas os residuos que ainda mudam o corte | onde: CLAUDE.md:220

```tsv
id	colabs_10	colabs_11	dias	dinheiro_exportado_errado	veredito(OBRA|SAIDA-SIMPLES|NAO-ACONTECE|SONDA-FALHOU|MEDIR-TXT)	saida_simples_ou_motivo	prova(arquivo:linha ou bloco)
AUDITORIA-0911	164 no cotejo	188 no cotejo	[nao verificado]	nao-medido	SAIDA-SIMPLES	A auditoria já usa o juiz de pergunta viva. Entregar o censo por causa e dono. O universo do cotejo inclui col39 por seleção direta e a união dos erros de ESTRUTURA está [nao verificado]. A guarda do TXT agrupou ausência de vigente e hash divergente.	x_sondas_t1.md, bloco AUDITORIA-0911; app/chamados/juizes.py:971; app/docs/BACKLOG.md:2733
CARIMBO-QUE-A-CELULA-DESMENTE	17	60	120	nao-medido	MEDIR-TXT	71 distintos no achado. O julgamento já desfaz carimbo sem lastro em disputa aberta. Em fechada, cabe a lista do admin. Falta contar o resíduo de ESTRUTURA pela ordem veredito–carimbo. O TXT caiu na guarda de vigente/hash e o cotejo mensal não identifica o efeito do carimbo.	x_sondas_t1.md, bloco CARIMBO-QUE-A-CELULA-DESMENTE; app/chamados/services/fabrica_da_celula.py:191; app/docs/BACKLOG.md:1802
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	5 JSP	5 JSP	126 na c1	nao-medido	SAIDA-SIMPLES	6 JSP distintos. A régua CLT já prorroga o noturno fora do 12x36. Entregar a lista ao DP e Jurídico. A sonda imprimiu o devido do motor sem o vigente quando a guarda de vigente/hash falhou. Cláusulas de bombeiros e RS [nao verificado].	x_sondas_t1.md e x_c1_r.md, blocos CENSO-PRATICA-DECLARADA-X-LEI-E-CCT; app/core/regua_cct.py:212; app/docs/BACKLOG.md:1843
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	1	0 na prévia c1; 1 alvo t1	30 registros DiaPago na c1; dias afetados [nao verificado]	nao-medido	MEDIR-TXT	A porta já classifica os mensais que recebe. A ausência na prévia é de 10. As 48 h noturnas de 11 são calculadas. O vigente faltou no cotejo pela guarda de vigente/hash. Confirmar a obrigação histórica de inclusão antes de atribuir omissão à folha.	x_sondas_t1.md e x_c1_r.md, blocos COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA; app/folha/export.py:869; app/folha/export.py:890
COL369-TRES-RESTANTES	1	1	8 datas sinalizadas, 5+3	nao-medido	MEDIR-TXT	Um distinto. O juiz já usa o marco e o cadastro já barra vigência invertida. O vigente ficou indisponível pela guarda de vigente/hash. Cotejar a 0243 e os eventos atribuíveis, com vínculo antigo no DP sob o corte registrado.	x_sondas_t1.md e x_c1_r.md, blocos COL369-TRES-RESTANTES; app/ponto/juiz_batida.py:217; app/escala/models.py:1052; app/docs/BACKLOG.md:1307
ESMERIL-SEM-BORDA	0	0	0	nao	NAO-ACONTECE	Zero na divergência dos dois leitores testados, portanto zero atribuível a esse recorte. As bordas diferem no código. O painel já usa sobreposição. O alcance dos outros leitores da obra está [nao verificado].	x_sondas_t1.md e x_c1_r.md, blocos ESMERIL-SEM-BORDA; app/ponto/services/dia_do_colab.py:58; app/ponto/services/abriu_nao_bateu.py:174; app/ponto/views.py:2289; app/docs/BACKLOG.md:2269
GRADE-09-PAUTA	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Sete recortes por mês pararam na guarda de vigente/hash, com zero comparados. A leitura em memória já existe. A origem é o ensaio da grade e a lista pago × devido ao DP. O efeito do ensaio da 09 segue [nao verificado].	x_sondas_t1.md, bloco GRADE-09-PAUTA; app/docs/BACKLOG.md:1089; app/ponto/services/fechamento.py:647
INTERMITENTE-K-FORA-DO-DNA	9 no cenário c1	8 no cenário c1	464 de sensibilidade na c1	nao-medido	MEDIR-TXT	Nove distintos no cenário. A grade ainda lê o template vivo e a largura fica fora do layout do TXT. A grade também alimenta o cartório e a leitura de sobras do fechamento. O t1 só imprimiu NAO-EXPORTA. Recuperar o k histórico e medir o efeito na origem.	x_sondas_t1.md e x_c1_r.md, blocos INTERMITENTE-K-FORA-DO-DNA; app/escala/utils.py:1483; app/ponto/services/cartorio.py:1370; app/ponto/services/fechamento.py:1245; app/folha/export.py:831
JANELA-DO-NOTURNO-CRAVADA	461 expostos no resumo; 462 na lista	480 expostos	[nao verificado]	nao-medido	MEDIR-TXT	A janela é fixa no motor e a origem exige aval próprio. As listas dão 516 expostos distintos. O alcance da faixa convencional segue [nao verificado]. Os TXT pararam na guarda de vigente/hash e o t1 usou o motor atual como referência.	x_sondas_t1.md, bloco JANELA-DO-NOTURNO-CRAVADA; app/ponto/motor_calculo_v2.py:82; app/core/regua_cct.py:231; app/docs/BACKLOG.md:1832
JUIZ-DE-DONO-DO-DIA	1	1	5 na c1	nao-medido	MEDIR-TXT	Um distinto na c1. A lista já publica dono quando a assinatura nomeia o dia. Classificar os cinco pelo fluxo existente. O TXT caiu na guarda de vigente/hash. A classificação de ESTRUTURA é a única que pode seguir para o sistema, com aval próprio.	x_sondas_t1.md e x_c1_r.md, blocos JUIZ-DE-DONO-DO-DIA; app/escala/services/cadastro_realidade.py:1245; app/docs/CORTES.md:623
JV1-MERGE-FILA	0 alvos F2; demais [nao verificado]	0 alvos F2; demais [nao verificado]	0 no F2 sondado	nao-medido	MEDIR-TXT	O fechamento já carrega feriados. O t1 chegou a zero alvos após restringir aos cortes 2/28 e às rubricas mapeadas. F1, F3 e F4 seguem [nao verificado]. Medir somente as fatias restantes nos leitores existentes.	x_sondas_t1.md, bloco JV1-MERGE-FILA; app/ponto/services/fechamento.py:799; app/ponto/services/fechamento.py:859; app/docs/BACKLOG.md:2774
LOTE-1-PENDENTES	27	30	330 subtotal, 157+173	nao-medido	SAIDA-SIMPLES	51 distintos no cotejo. O primeiro censo já foi publicado. Usar a porta existente para a prévia do regime e as listas de ausência, admissão e fase, com os avais registrados. O total de dias do lote está [nao verificado]. Os TXT caíram na guarda de vigente/hash.	x_sondas_t1.md, bloco LOTE-1-PENDENTES; app/docs/BACKLOG.md:1448; app/ponto/turnos.py:2931
O147	3 alvos; 1 com 8069 calculada	3 alvos; 2 com 8069 calculada	10 com 8069 na c1, 2+8	nao-medido	MEDIR-TXT	Três distintos. A 8069 já soma atraso e saída antecipada. A guarda de vigente/hash devolveu só o número do motor. A 09 é o caso original. Cabe primeiro o cotejo por matrícula pela porta existente.	x_sondas_t1.md e x_c1_r.md, blocos O147; app/folha/export.py:463; app/docs/BACKLOG.md:1585
O179	2 com horas pareadas	1 com horas pareadas	[nao verificado]	nao-medido	MEDIR-TXT	Três distintos. O pareador já encontra horas diante de mensais zerados. Os três TXT pararam na guarda de vigente/hash. Decidir BATIDA ou ESTRUTURA por dia antes de escolher lista ao DP ou correção na apuração.	x_sondas_t1.md, bloco O179; app/ponto/turnos.py:1864; app/docs/BACKLOG.md:1618
O277	0 identificados; 63 incertos	0 identificados; 113 incertos	0 identificados; 281 candidatos semanais na c1	nao-medido	MEDIR-TXT	125 incertos distintos. Com zero identificados, o t1 não chamou o cotejo do TXT. O semanal sem marca continua incerto. Classificar pelo cadastro da O275 e só então medir a dobra no leitor existente.	x_sondas_t1.md e x_c1_r.md, blocos O277; app/folha/export.py:457; app/docs/BACKLOG.md:1745; app/docs/BACKLOG.md:1747
O294	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	O 4 do diagnóstico é a empresa. O vigia já detecta mudança por rubrica. Os dois recortes pararam na guarda de vigente/hash antes da contagem. Cotejar 0270 e 0243. A autoria da mudança histórica da 09 segue [nao verificado].	x_sondas_t1.md, bloco O294; app/folha/services/vigia_txt.py:120; app/docs/BACKLOG.md:1765
O54	4 candidatos E3	0 na triagem E3	5 candidatos na c1	nao-medido	MEDIR-TXT	A porta e a triagem E3 já apontam os candidatos de ESTRUTURA. Os quatro TXT de 10 caíram na guarda de vigente/hash. Falta atribuir os cinco dias à O54 e cotejar as rubricas desses dias.	x_sondas_t1.md e x_c1_r.md, blocos O54; app/folha/porta_export.py:113; app/docs/BACKLOG.md:1508
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Os seis recortes pararam na guarda de vigente/hash. A 8069 já soma as duas pontas e a retificação tem porta. O caso da regra reduziu o candidato de ESTRUTURA a até 8 dia-colab em 10. Cotejar esse resíduo, com o sinal de desconto e o devido por dia. A 0243 segue o corte próprio.	x_sondas_t1.md, bloco RETIFICACAO-DA-10-8069-PRIMEIRO; app/folha/export.py:463; app/docs/RELATO-ARQUIVO.md:51524; app/docs/RELATO-ARQUIVO.md:51539; app/docs/BACKLOG.md:1852
```

```python
# CARIMBO-QUE-A-CELULA-DESMENTE — no laço da t1, após formar grupos.
# O corte de origem discrimina as classes pela ordem e pelo estado.
# app/docs/BACKLOG.md:1802; app/chamados/services/fabrica_da_celula.py:191
estrutural_por_mes = {}
for mes in (10, 11):
    # grupos_por_mes[mes] recebe os grupos que a t1 já monta nesse mês.
    grupos = grupos_por_mes[mes]
    estrutural = set()
    for (estado, ordem, viva, plantou), pares in sorted(grupos.items()):
        print(mes, estado, ordem, viva, plantou,
              len({pk for pk, _ in pares}), len(pares))
        if ordem in ("anterior", "[nao verificado]"):
            estrutural.update(pares)
    estrutural_por_mes[mes] = estrutural
    print(mes, "candidatos_estrutura", len({pk for pk, _ in estrutural}),
          len(estrutural))
print("distintos_candidatos", len({pk for pares in estrutural_por_mes.values()
                                  for pk, _ in pares}))
# Ordem nula pode refletir falta de trilha. Confirmar o dono desses casos.
```

```python
# COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA — e cotejo de acervo usado abaixo.
# Sessão de leitura já aberta. Execução em prod [nao verificado].
# app/folha/models.py:75,86,96,143; app/folha/export.py:568,661; app/folha/services/vigia_txt.py:120
from collections import Counter

from colaboradores.models import Colaborador, Empresa
from folha.export import competencia_entregue, hash_do_txt, validar_layout_dominio
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import _desmontar, diff_de_linhas


def cotejar(emp, mes, devido, ids=None, rubricas=()):
    # devido[pk_export] = linhas esperadas pela regra e pelo cadastro da entrega,
    # inclusive a obrigação de inclusão. [] = vazio verificado. Chave ausente = pendente.
    regs = list(ExportacaoDomino.objects.filter(
        empresa=emp, ano=2026, mes=mes
    ).order_by("gerado_em", "pk"))
    escopo = (emp.pk, mes)
    if not regs:
        print(*escopo, "sem_registro_no_acervo", "[nao verificado]")
        return
    vigente = competencia_entregue(emp.pk, mes, 2026, registro=True, exportacoes=regs)
    if vigente is None:
        print(*escopo, "sem_vigente", "ultimo_revogado", regs[-1].invalidada_em is not None)

    mats = {pk: str(cod or "").strip().zfill(10) for pk, cod in
            Colaborador.objects.filter(empresa=emp).values_list("pk", "codigo_dominio")}
    freq = Counter(mats.values())
    por_mat = {m: pk for pk, m in mats.items()
               if len(m) == 10 and m.isascii() and m.isdecimal()
               and m != "0" * 10 and freq[m] == 1}
    alvos = set(por_mat) if ids is None else {m for m, pk in por_mat.items() if pk in ids}
    if ids is not None and len(alvos) != len(ids):
        print(*escopo, "alvos_sem_matricula_univoca", len(ids) - len(alvos),
              "[nao verificado]")

    for reg in regs:
        chave = (*escopo, reg.pk, "vigente" if vigente and reg.pk == vigente.pk else "historico")
        antigo = reg.conteudo or ""
        if not antigo and reg.total_linhas:
            print(*chave, "sem_conteudo", "[nao verificado]")
            continue
        if not reg.hash_sha256 or hash_do_txt(antigo) != reg.hash_sha256:
            print(*chave, "prova_ausente_ou_hash_divergente", "[nao verificado]")
            continue
        novo = devido.get(reg.pk)
        if novo is None:
            print(*chave, "sem_devido_historico_validado", "[nao verificado]")
            continue
        linhas = antigo.splitlines()
        if validar_layout_dominio(linhas) or validar_layout_dominio(novo):
            print(*chave, "layout_invalido", "[nao verificado]")
            continue
        av, ad, desconhecidas_a, orfas_a = _desmontar(linhas)
        nv, nd, desconhecidas_n, orfas_n = _desmontar(novo)
        if desconhecidas_a or desconhecidas_n or orfas_a or orfas_n:
            print(*chave, "linhas_sem_chave", "[nao verificado]")
            continue
        usados = {m for m, r in av.keys() | nv.keys() if not rubricas or r in rubricas}
        if ids is None and usados - alvos:
            print(*chave, "matriculas_sem_pk_univoco", len(usados - alvos),
                  "[nao verificado]")
        dif = diff_de_linhas("\r\n".join(linhas), novo)
        deltas = [(por_mat[d["matricula"]], d["rubrica"], d["valor_vigente"], d["valor_hoje"])
                  for d in dif["por_chave"]
                  if d["matricula"] in alvos and (not rubricas or d["rubrica"] in rubricas)]
        datas = {(por_mat[m], dia) for m, rub in ad.keys() | nd.keys()
                 if m in alvos and (not rubricas or rub in rubricas)
                 for dia in (Counter(ad.get((m, rub), ())) -
                             Counter(nd.get((m, rub), ()))).keys()}
        datas.update((por_mat[m], dia) for m, rub in ad.keys() | nd.keys()
                     if m in alvos and (not rubricas or rub in rubricas)
                     for dia in (Counter(nd.get((m, rub), ())) -
                                 Counter(ad.get((m, rub), ()))).keys())
        afetados = {pk for pk, _, _, _ in deltas} | {pk for pk, _ in datas}
        print(*chave, "colabs_com_delta", len(afetados), "dias_identificados_no_txt",
              len(datas), "rubricas_vigente_devido", deltas)


# Corrige a seleção de versões da t1. Validar a inclusão para cada entrega
# pela porta e pelas rubricas devidas antes de preencher `devido_col30`.
# app/folha/export.py:819,869; app/folha/services/vigia_txt.py:136
def sonda_col30(devido_col30):
    col = Colaborador.objects.select_related("empresa").get(pk=30)
    for mes in (10, 11):
        cotejar(col.empresa, mes, devido_col30, ids={col.pk})
```

```python
# COL369-TRES-RESTANTES — usar as oito datas do diagnóstico t1.
# O devido usa o marco e o vínculo histórico conferido. app/ponto/juiz_batida.py:217; app/docs/BACKLOG.md:1307
def sonda_col369(devido_col369):
    col = Colaborador.objects.select_related("empresa").get(pk=369)
    for mes in (10, 11):
        cotejar(col.empresa, mes, devido_col369, ids={col.pk})
```

```python
# GRADE-09-PAUTA — usar o resultado do ensaio da grade em leitura.
# pares_ensaio[(empresa, mes)] = pares (colab, dia) que movem ata ou minutos.
# app/docs/BACKLOG.md:1089; app/ponto/services/fechamento.py:627,647
def sonda_grade(devido_ensaio, pares_ensaio, meses=(9, 10, 11)):
    for mes in meses:
        for emp in Empresa.objects.all():
            pares = pares_ensaio.get((emp.pk, mes))
            if pares is None:
                print(emp.pk, mes, "sem_ensaio_da_grade", "[nao verificado]")
                continue
            ids = {pk for pk, _ in pares}
            print(emp.pk, mes, "grade", len(ids), len(pares))
            if ids:
                cotejar(emp, mes, devido_ensaio, ids=ids)
```

```python
# INTERMITENTE-K-FORA-DO-DNA — aplicar aos pares do cenário c1.
# larguras[(empresa, mes)] = {(colab, dia): (largura_viva, largura_historica_confirmada)}.
# O devido é o resultado para os dias em que o k histórico muda a ata ou a porta.
# app/escala/utils.py:1483,1698; app/ponto/services/fechamento.py:1245; app/docs/BACKLOG.md:1712
def sonda_intermitente(candidatos, larguras, devido_intermitente):
    for (empresa, mes), pares in candidatos.items():
        medidas = larguras.get((empresa, mes), {})
        afetados = {par for par in pares & medidas.keys() if medidas[par][0] != medidas[par][1]}
        faltam = pares - medidas.keys()
        ids = {pk for pk, _ in afetados}
        print(empresa, mes, len(ids), len(afetados), "dias_sem_k_historico", len(faltam))
        if ids:
            cotejar(Empresa.objects.get(pk=empresa), mes, devido_intermitente, ids=ids)
```

```python
# JANELA-DO-NOTURNO-CRAVADA — dias[(empresa, mes)] contém só os pares
# cujo adicional muda entre a faixa fixa e a cláusula vigente conferida.
# Chave ausente sinaliza faixa ou cobertura pendente. app/docs/BACKLOG.md:1832
# app/core/regua_cct.py:231; app/ponto/motor_calculo_v2.py:82; app/folha/export.py:461
from folha.export import _rubricas_map


def sonda_janela(dias, devido_faixa):
    empresas = list(Empresa.objects.filter(regime_trabalhista="cct"))
    todos = set()
    completos = True
    for mes in (10, 11):
        pares_mes = set()
        for emp in empresas:
            pares = dias.get((emp.pk, mes))
            if pares is None:
                completos = False
                print(emp.pk, mes, "sem_medida_pela_faixa_vigente", "[nao verificado]")
                continue
            pares_mes.update(pares)
        ids = {pk for pk, _ in pares_mes}
        todos.update(ids)
        print(mes, "colabs", len(ids), "dias", len(pares_mes))
    print("distintos_medidos", len(todos), "cobertura", completos)
    if len(todos) < 10:
        for mes in (10, 11):
            for emp in empresas:
                ids = {pk for pk, _ in dias.get((emp.pk, mes), ())}
                rubrica = _rubricas_map(emp).get("adicional_noturno")
                if ids and rubrica:
                    cotejar(emp, mes, devido_faixa, ids=ids,
                            rubricas=(rubrica.codigo_fopag.zfill(4),))
                elif ids:
                    print(emp.pk, mes, "sem_mapeamento_atual", "[nao verificado]")
```

```python
# JUIZ-DE-DONO-DO-DIA — dentro do laço empresa/mês, com os `pares` da t1.
# app/escala/services/cadastro_realidade.py:1245; app/docs/CORTES.md:623
if pares:
    print(emp.pk, mes, "sem_dono_na_lista", len({pk for pk, _ in pares}), len(pares))
    cotejar(emp, mes, devido_apos_conferir_os_dias, ids={pk for pk, _ in pares})
```

```python
# JV1-MERGE-FILA — só F1, F3 e F4. Os pares vêm do antes/depois
# dos leitores existentes no mesmo recorte. app/docs/BACKLOG.md:2774
# app/ponto/services/fechamento.py:799,859; app/ponto/services/espelho.py:1065
def sonda_jv1(pares_por_fatia, devido_feriado, empresas_da_frota):
    for emp in empresas_da_frota:
        rubricas = tuple(r.codigo_fopag.zfill(4) for evento, r in _rubricas_map(emp).items()
                         if evento in {"hora_extra_feriado_diurna", "hora_extra_100_diurna"})
        for mes in (10, 11):
            pares_medidos = set()
            for fatia in ("F1", "F3", "F4"):
                pares = pares_por_fatia.get((emp.pk, mes, fatia))
                if pares is None:
                    print(emp.pk, mes, fatia, "[nao verificado]")
                    continue
                pares_medidos.update(pares)
                print(emp.pk, mes, fatia, len({pk for pk, _ in pares}), len(pares))
            if pares_medidos and rubricas:
                cotejar(emp, mes, devido_feriado, ids={pk for pk, _ in pares_medidos},
                        rubricas=rubricas)
```

```python
# O147 — 09 é o caso original. 10/11 são o recorte análogo da t1.
# app/docs/BACKLOG.md:1585; app/folha/export.py:400,463
def sonda_o147(devido_8069_tres):
    empresas = {}
    for pk, empresa in Colaborador.objects.filter(pk__in=(414, 418, 438)).values_list(
        "pk", "empresa_id"
    ):
        empresas.setdefault(empresa, set()).add(pk)
    for empresa, ids in empresas.items():
        for mes in (9, 10, 11):
            cotejar(Empresa.objects.get(pk=empresa), mes, devido_8069_tres,
                    ids=ids, rubricas=("8069",))
```

```python
# O179 — no laço por colaborador da t1, após montar `datas_pareadas` e `turnos`.
# Acumular pares_com_horas uma vez por empresa/mês. app/ponto/turnos.py:1864; app/docs/BACKLOG.md:1618
pares_com_horas.update(
    (c.pk, dia) for dia in datas_pareadas
    if (realizado_do_dia(c, dia, turnos=turnos).minutos or 0) > 0
)
# Ao fim do laço da empresa, com os dias julgados pela origem:
if pares_com_horas:
    ids = {pk for pk, _ in pares_c

[truncado em 20000 de 22557 caracteres]

## 11/12 20:36 · sessao f216aa64c16e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: Code conferir e despachar a10 para os tres leitores e registrar a lacuna da autopsia | onde: app/ponto/management/commands/diff_calculador.py:312

**lei: lacuna no pareamento da autópsia A9.** Qual entrada de 20/11 fecha com a saída de 00:00 de 21/11? Os dois resultados em exame são **60/360 min** no gabarito anterior e **360/360 min** no juiz atual. A diferença é de **300 min em 20/11**, com **0 min de diferença em 21/11**. Incidência e efeito financeiro em produção [nao verificado]. `app/ponto/tests/test_dia_da_batida_resto35a3.py:98` · `x_a9_r.md:9` · `CLAUDE.md:180–190`

**DECIDIDO PELA LEI L-025, L-085, L-099, L-110 e CLAUDE.md §7b: (i) CONTINUAR com o mesmo escopo | contestável.** O segundo LAÇO disparou pelo mesmo arquivo no `onde`, de `:310` para `:312`, com **4 → 4**. Há **convergência estrutural parcial**. A9 mostrou a cura dos quatro cenários originais. O DIFF revelou perda de uma resposta que a porta já dava. O cartório revelou outro ramo da mesma impressão. O novo gabarito surgiu da troca de pareador. O P13 já constava no inventário de A6 e no escopo do RESTO-35, embora tenha ficado fora dos bloqueios nomeados no primeiro LAÇO. São três correções delimitadas nos leitores e uma pendência de certificação. O Code confere e registra a decisão antes de abrir a10. `x_verif_a6_r.md:1` · `x_verif_a9_r.md:9–18` · `x_verif_a9_r.md:28` · `x_laco_a6_r.md:1` · `x_aval_1750.txt:1` · `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:136` · `CLAUDE.md:191–208`

**Donos e integração.** O sítio P13 em `_plantio_na_hora_do_slot` pertence ao **RESTO-35**. O BUG-PLANTIO-NOTURNO-MAIS-1 do `D+2` foi absorvido na E1, e SAIDA-NOTURNA-NO-DIA-CERTO tem o recorte da lâmpada do espelho. O veto literal a **meia migração** em `BACKLOG.md:2504` pertence à COMPETENCIA-PAGA-UM-JUIZ. Para a DIA, cada `J` vivo mantém a célula vermelha. O aceite da mãe exige `DIVIDA_DIA_DA_BATIDA = 0` e célula verde no mesmo commit de integração. A autópsia fica nesta fatia como leitora. A decisão na origem do par cabe à fatia PAR de **MOTOR-LE-O-TURNO**. Os sítios do motor `:2663` e `:2691` têm, respectivamente, os donos nº 37 e nº 38, **MOTOR-LE-O-TURNO** e **VAO-DA-JORNADA-JUIZ**, para escrita depois do comboio. A retirada do oráculo tem pouso próprio pelo aval APOSENTA-ORACULO. `x_aval_1750.txt:1` · `app/docs/BACKLOG.md:1913` · `app/docs/BACKLOG.md:2262` · `app/docs/BACKLOG.md:2379` · `app/docs/BACKLOG.md:2504` · `app/docs/BACKLOG.md:2510` · `app/docs/BACKLOG.md:2581` · `app/core/contratos_estruturais.py:224–231` · `x_aval_motor_2663.txt:2` · `x_aval_aposenta.txt:1`

## PARADA 3 — candidatas lidas

- **L-025, L-085 e L-087.** A primeira define quais marcas entram na apuração. A segunda atribui o dia depois de identificado o turno. A terceira tira o papel da ata contra o DNA congelado. A amostra A9 foi alimentada sem vínculo, DNA ou ata que resolvessem qual entrada fecha com a saída de meia-noite. `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:119` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:98` · `app/ponto/tests/dia_batida_c1_apoio.py:115–145`
- **CLT, CCT e cortes de pareamento.** O art. 66, no corte PAR-PELO-TURNO V3, trata do vão entre jornadas. Os arts. 71 e 74 §2 tratam de intervalo e registro. A L-115 trata da última marca depois de pausa fechada, condição ausente na amostra. O corte C.1 sobre a primeira marca não consumida é para intermitente sem âncora. O corte JUIZ-DO-PAR-DUAS-ENTRADAS trata da unificação da autoridade e de casos próprios. O teste B28 exige determinismo com PKs no mesmo segundo, sem fixar o par desta amostra. CCT aplicável com cláusula para o caso [nao verificado]. `app/docs/PROMPTS.md:2829` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:153` · `app/ponto/turnos.py:690–700` · `app/ponto/turnos.py:3050` · `app/docs/CORTES.md:469` · `app/docs/CORTES.md:665` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:478–497`
- **Custo das duas respostas.** Certificar **60/360** exige fundamento independente para o resultado do agrupador retirado. Certificar **360/360** exige fundamento para deixar 17:00 aberta e fechar 18:00–00:00. A LEI-AKITA 2 sustenta a leitura do juiz pela autópsia. A L-110 exige a regra que sustenta o número, e a L-117 reserva eventual lei nova ao corte literal. A pendência do número fica aberta enquanto os três leitores seguem. `x_brief_a9.md:5` · `x_a9_r.md:9` · `CLAUDE.md:14–16` · `CLAUDE.md:180–190` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:138`

## MENOS-E-MAIS e ENTRADA-DE-OBRA

Os quatro itens são da obra em curso. A ENTRADA-DE-OBRA exige medir colaboradores e dias e verificar dinheiro errado já exportado para abrir **obra nova**, inclusive a partir de LAÇO. Para cada item abaixo, essas três medidas em produção ficam [nao verificado]. `CLAUDE.md:162–167` · `CLAUDE.md:220–225` · `x_verif_a9_r.md:9–28`

| Bloqueio | Já faz, quanto afeta na sonda e onde cabe a cura |
|---|---|
| **1. DIFF** | A porta já devolve o dia colapsado e declara a noturna em `nao_decide`. O comando perdeu a resposta de **1 dia**, com **1,00 h injetada** no lado motor e falso delta de **−1,00 h**. Consumir a resposta completa na origem do relatório. Trava de cadastro não recupera a resposta descartada. `x_verif_a9_r.md:14` · `app/ponto/calculador/alimentacao.py:533–545` · `app/ponto/management/commands/diff_calculador.py:312` |
| **2. Cartório** | O classificador já decide com o piso. A impressão omite o insumo em **1 célula com zero previsto**, que fica `concorde`, `pulados=1`. Registrar na impressão o efeito da adoção que a classificação lê, no horizonte vigente, retirando o filtro parcial. Uma trava de cadastro não invalida o carimbo. `x_verif_a9_r.md:11` · `app/ponto/services/cartorio.py:317` · `app/ponto/services/cartorio.py:1635` · `app/ponto/supra_juiz.py:314` · `app/ponto/supra_juiz.py:505` |
| **3. P13** | O juiz já responde pela PK. Em **1 pergunta e 2 candidatas**, a janela civil elege a PK 1 de 19/11 para o turno de 20/11. Usar o dia julgado para a escolha, com a janela apenas para carregar candidatas. Validação de cadastro não resolve a escolha entre as duas marcas. `x_verif_a9_r.md:18` · `app/chamados/juizes.py:279–292` · `app/chamados/juizes.py:850–852` · `app/ponto/turnos.py:3036–3041` |
| **4. Autópsia** | O comando já lê o juiz. A dúvida abrange **1 amostra, 2 dias e 300 min** de diferença no primeiro dia. Manter o leitor simples e levar a pergunta à origem do pareamento. A sonda não dá base para trava de cadastro. `x_verif_a9_r.md:28` · `app/ponto/management/commands/e6_piso_autopsia.py:67` · `app/docs/BACKLOG.md:2510` |

## Delta do contrato a10

1. **DIFF** — Em `diff_calculador.py`, consumir todos os dias de `rubricas_por_dia`, inclusive o dia colapsado ausente de `v.minutos`. Com **1,00 h** noturna injetada, exigir `cego_horas_noturnas=1`, zero divergência noturna na saída e no CSV, e exclusão da rubrica em `--contra-gravado`. Mutante que volta a percorrer só `v.minutos` cai nessas asserções. `app/ponto/management/commands/diff_calculador.py:312` · `app/ponto/management/commands/diff_calculador.py:518–543` · `app/ponto/management/commands/diff_calculador.py:573–586` · `x_verif_a9_r.md:14`
2. **Cartório** — Em `cartorio.py`, provar pela lavra normal, sem `forcar`: primeira viva **S 06:00 de 21/11**, piso julgado **20/11**, célula de trabalho sem vínculo válido e **0 previsto**. Exigir `PREVISTO_COM_DIA_INDEFINIDO` e `pulados=0` na primeira passagem, `pulados=1` na repetição. Mutante que restaura o filtro de previsto positivo cai na asserção da primeira lavra. `app/ponto/services/cartorio.py:1635` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:169` · `app/ponto/supra_juiz.py:505` · `x_verif_a9_r.md:11`
3. **P13** — Em `chamados/juizes.py`, provar pelo retorno de materialização que `hora` do turno **20/11**, slot **21/11 06:00**, retorna `(True, 'slot_vinculada', 2)` com PKs julgadas em **19/11 e 20/11**. Com só a PK 1, exigir ausência de `slot_vinculada`. Em `data_hora`, manter a PK 2 pelo instante declarado. Mutante que escolhe pela janela civil e PK cai na asserção do retorno. `app/chamados/juizes.py:279–292` · `app/chamados/juizes.py:841–852` · `x_verif_a9_r.md:18`
4. **Autópsia** — Em `test_dia_da_batida_resto35a3.py` e na prova A8, manter a verificação do leitor com **120/120** e **120/0 min, aberto só em 21/11**. O mutante do agrupador local cai na asserção do detalhe. Para baixar o quarto item, exigir fonte escrita que escolha o par das PKs simultâneas e RED pela asserção do par e dos minutos dessa regra. `app/ponto/tests/test_dia_da_batida_resto35a3.py:92–107` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:161–166` · `app/docs/LEIS.md:136`
5. **Baixa e guarda** — **4 → 1** após as três provas pela entrada normal, cada uma com RED no HEAD e mutante com falha na asserção esperada, sem erro anterior. **1 → 0** só após a prova do par pela regra. Preservar os controles A8, `motor_calculo_v2.py` e o registro de juízes intocados, **09/2026 com zero escrita**, `GUARDA_COMPETENCIA` intacta e rito de mão única antes do pouso. O texto específico de EC141-PA9-PA10 fica [nao verificado]. `app/docs/PROMPTS.md:3225` · `CLAUDE.md:153–161` · `CLAUDE.md:176–179` · `app/ponto/services/fechamento.py:37–44` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:252` · `x_aval_motor_2663.txt:2`

Os **236 OK e 7/7 mutantes** são do recibo A9. Nos três arquivos conferidos por hash, a cópia local tem os blobs de partida do patch. Por isso, as linhas e os resultados específicos de A9 acima vêm dos anexos. Identidade Git independente da candidata, suíte integral e execução em produção [nao verificado]. `x_red_a9.txt:1–8` · `x_diff_codigo.patch:1` · `x_verif_a9_r.md:3` [nao verificado]

## 11/12 20:36 · sessao 2b64d27f8da4 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code decidir o contrato de calcular_mes sem tipo de escala | onde: app/ponto/services/fechamento.py:1051

**Dois chamadores de produção passam `tipo_escala=None`.** Isso aciona a parada do item 3.

- **Fechamento mensal.** `recalcular_fechamento_mes` passa `None` explicitamente na segunda apuração, para dias com batidas que ficaram fora da cobertura das fatias de vínculo. `app/ponto/services/fechamento.py:1015` · `app/ponto/services/fechamento.py:1050` · `app/ponto/services/fechamento.py:1051`
- **Espelho.** `autoridade_do_periodo` usa `None` quando falta vínculo e chama `calcular_mes` no ramo sem escalas na janela. Nesse ramo, também monta o motor sem tipo de escala. `app/ponto/services/espelho.py:1099` · `app/ponto/services/espelho.py:1100` · `app/ponto/services/espelho.py:1145` · `app/ponto/services/espelho.py:1204` · `app/ponto/services/espelho.py:1216`

Dois comandos de diagnóstico também podem passar `None`. `diff_extrato_parcial` usa esse valor na ausência de escala ativa. `diff_espelho_alimentacao` o encaminha quando há vínculo no período e falta escala ativa. `app/relatorios/management/commands/diff_extrato_parcial.py:39` · `app/relatorios/management/commands/diff_extrato_parcial.py:68` · `app/ponto/management/commands/diff_espelho_alimentacao.py:58` · `app/ponto/management/commands/diff_espelho_alimentacao.py:97` · `app/ponto/management/commands/diff_espelho_alimentacao.py:102`

Quando o motor também foi criado sem escala, `calcular_mes` grava `None` em `_escala_do_calculo`. Se a supressão exceder a tolerância e o fluxo chegar ao publicador, a leitura direta da flag levanta `AttributeError`. Ocorrência e impacto em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:916` · `app/ponto/motor_calculo_v2.py:2547` · `app/ponto/motor_calculo_v2.py:2586` · `app/ponto/motor_calculo_v2.py:2123` · `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/motor_calculo_v2.py:4047`

**Pontualidade.** Os três casos de `test_motor.py` usam `EscalaFake`, que tem os horários da jornada e carece de `marcos_do_dia`. O julgador devolve o período antes de apurar atraso e saída antecipada quando esse método falta. A sonda da p21 registrou que declarar os marcos da própria figura fez os três casos passarem com as asserções originais. `app/ponto/tests/test_motor.py:23` · `app/ponto/tests/test_motor.py:876` · `app/ponto/tests/test_motor.py:885` · `app/ponto/tests/test_motor.py:987` · `app/ponto/motor_calculo_v2.py:2359` · `app/ponto/motor_calculo_v2.py:2363` · `x_p21_r.md:31`

**Entrega da volta.** O recorte `git diff --name-only HEAD -- ponto/tests folha/tests`, executado em `app/`, saiu vazio. A parada veio antes da edição do gabarito e dos dublês. A cópia segue no hash do brief, sem commit. A suíte, o RED e o mutante [nao verificado]. `app/ponto/tests/test_intervalo_universal.py:65` · `app/ponto/tests/test_par_pelo_turno_p1.py:24`

**Mutante proposto para a retomada.** Retirar a condição `intervalo_indenizavel is True` e executar incondicionalmente o corpo após a guarda de tolerância. O caso de duração com flag falsa passaria a publicar 60 minutos indenizados e deveria cair na asserção de `0.0` da L-031. Execução do mutante [nao verificado]. `app/ponto/motor_calculo_v2.py:2123` · `app/ponto/motor_calculo_v2.py:2126` · `app/ponto/tests/test_intervalo_universal.py:60` · `app/docs/LEIS.md:79`

Mensagem de commit proposta para quando o censo estiver concluído. [nao verificado]

```text
Alinha os testes de intervalo ao cadastro da escala [nao verificado]

OBRA: PAR-PELO-TURNO
quem-mais-le: 12x36 em app/ponto/motor_calculo_v2.py:3145, Partido em app/ponto/motor_calculo_v2.py:3357 e Comercial em app/ponto/motor_calculo_v2.py:3599
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2126, testemunha=app/docs/LEIS.md:79, RED proposto=app/ponto/tests/test_intervalo_universal.py:60, padrao=Characterization Test
```

## 11/12 20:34 · sessao 1db05a154c04 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Deixei a candidata c68 na cópia, com as curas, os REDs, 12 patches de mutantes e a mensagem de commit proposta. [Laudo e correções do brief](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1) [nao verificado]

- **Produção.** A identidade da lavra passou a representar os carimbos em UTC antes do hash. A função real preservou o hash da foto que já estava em UTC. A absolvição passou a relançar o primeiro erro ao savepoint da unidade. [Identidade](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/celula.py:1153) · [Absolvição](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1282) [nao verificado]
- **Testes.** O recorte em memória passou com **98/98**, incluindo **47/47** de cadastro futuro. Os dois novos selos falharam sobre a c66 e rejeitaram M11, que restaura o offset local no hash, e M12, que volta a acumular o erro e continuar. M07–M09 também foram rejeitados em memória. Os dez mutantes da c66 continuam aplicáveis. [Execução e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:36) [nao verificado]
- **Pendente de Code e opus.** Os módulos ORM pararam no import do Django. O verde dos quatro REDs e do C20, a corrida e o consumo financeiro real ficam **[nao verificado]**. O laudo registra também um selo fora do censo que espera o segundo chamado resolvido após a falha do primeiro, em divergência com o rollback da unidade. [Pendências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:39) [nao verificado]

## 11/12 20:31 · sessao cf04600480e7 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o gabarito da duracao com flag falsa e retomar o censo de fixtures | onde: app/ponto/tests/test_intervalo_universal.py:65

O teste declara `intervalo_indenizavel=False` e exige **60 min indenizados**. A sonda retornou **0 min**, conforme a L-031 e o aval 2130 (c). Apliquei a condição de parada. O único arquivo escrito foi o [laudo x_p21_r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/x_p21_r.md:1), com os dublês encontrados e a mensagem de commit. `app/ponto/tests/test_intervalo_universal.py:60` · `app/docs/LEIS.md:79` · `x_aval_2130.txt:1`

Em memória, o C9 da p1 e a colisão da p3 passaram com `False` na fixture compartilhada. O mutante retirou a declaração da flag e reproduziu `AttributeError` nos dois. `app/ponto/tests/test_par_pelo_turno_p1.py:24` · `app/ponto/tests/test_par_pelo_turno_p1.py:133` · `app/ponto/tests/test_par_pelo_turno_p3.py:114`

O Django parou antes da coleta por falta de `django.core`. Censo completo, suíte e certificação por Code e Opus [nao verificado]. `app/manage.py:11`

_12200 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
