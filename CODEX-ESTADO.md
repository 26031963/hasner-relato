# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 20:52** · publicado em **16/12/2026 20:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 20:52 · sessao 115b4cfc335d · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueia 5 | fila 1 | proximo: fechar os REDs pelas portas e restringir os vetos à unidade escrita | onde: app/folha/porta_export.py:577

Os cinco vetores têm caminho no código. O dado raspado traz sondas em memória e medidas de virada. Ocorrência desses vetores em produção, corrida em PostgreSQL e impacto completo de 11/12 [nao verificado]. `x_01_laudo_v6_17b.md:5–15` · `x_medida_da_virada.txt:3–27`

1. **B1 — BLOQUEIA** se A está fora pelo cadastro e B está apto. A L-002 e o classificador mandam excluir A pelo código vazio, inclusive sem mensal. O cadastro admite código vazio, o DP vincula a escala, e cron, Gerar TXT e `regerar_txt_dominio --aplicar` alcançam o caso. A main pulava A na medição e na emissão. A PAR criou o veto ao contar o mensal ausente antes de decidir a exclusão. **Cura/RED:** aplicar o impedimento cadastral na fonte, inclusive sem mensal. Medir e passar pelas duas portas com **só B, `0150=50`, uma Pauta se a HE de A falhar**. Mutante volta a contar todo elegível sem mensal. `app/docs/LEIS.md:60` · `app/colaboradores/models.py:311` · `app/colaboradores/views.py:399` · `app/config/crons.py:1928` · `app/folha/urls.py:21` · `app/folha/export.py:986` · `app/folha/porta_export.py:574–579` · `f14150f0b/app/folha/porta_export.py:530–532`

2. **B2 — BLOQUEIA** em 11 entregue fora da guarda, com A elegível e mudança no Comercial B. A matriz aplica **V a A e L a B**, também na paga sem TXT. Valem L-113, ESPELHO-ONLINE e o aval B. O cron `lavrar_retrato_folha --apply` pega a janela anterior e a atual. A main gravava o retrato inteiro. A PAR protegeu A e criou o veto a B na entregue. **Cura/RED:** usar a mescla da paga também na entregue, sob Empresa. Exigir **uma gravação, A idêntica e B com `furo_espelho`**. Mutante repõe o `continue` da exportada. **Manda a matriz:** corrigir a expectativa de zero gravações para a empresa mista. `x_decisao_da_lei.md:5–17` · `x_aval_b_2005.txt:1` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:671` · `app/config/crons.py:1769` · `app/folha/retrato_folha.py:1381–1396` · `app/folha/management/commands/lavrar_retrato_folha.py:80–98` · `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:103–112` · `f14150f0b/app/folha/management/commands/lavrar_retrato_folha.py:77–79`

3. **B3 — BLOQUEIA** se há linha Comercial nula e furo apurado em 11 entregue fora da guarda. O backfill é manual e exige `--apply --motivo`; o retrato diário da main pode criar linha com `NULL`, pois omite o campo. A main preenchia a coluna. A PAR passou a vetar pelo vínculo de outro dia. **Cura/RED:** filtrar os dias na escrita, sob Empresa. Na mesma pessoa, exigir **uma escrita, Comercial `True`, 12x36 `NULL` com carimbo intacto**. Mutante omite `dia=`. **Manda a matriz:** o teste de veto continua correto para o dia elegível e precisa do controle Comercial. O `!` documentado do O140 foi para 09; uso em 11 [nao verificado]. `x_decisao_da_lei.md:5–17` · `app/docs/PROMPTS.md:1250` · `app/ponto/models.py:373` · `app/ponto/services/dia_pago.py:530–538,713–743` · `app/ponto/management/commands/apurar_furo_da_exportada.py:73–89,109–132` · `app/ponto/tests/test_par_pelo_turno_acervo.py:227–255` · `f14150f0b/app/ponto/services/dia_pago.py:708–712`

4. **B4 — BLOQUEIA** se A pode entrar e o selo detecta consulta sem resposta. A lista única com motivo, batidas e escala é entrega obrigatória da PAR. O clique dispara o mesmo medidor do cron e retorna pelo selo antes de coletar a evidência. A main já carecia dessa Pauta. **Cura/RED:** passar a evidência da medição aceita ao escritor existente depois da transação do selo. No clique com selo vermelho e na repetição, exigir **zero TXT, mensal e diária de 8 h intactos, uma Pauta com motivo, duas batidas e uma escala**. Mutante mantém o selo vermelho e descarta o aviso. `x_leis.txt:1` · `app/folha/views.py:150–154,198–208` · `app/folha/porta_export.py:1663–1677` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:215–220` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:62–121` · `f14150f0b/app/folha/views.py:133–140,181–187`

5. **B5 — BLOQUEIA** se a restauração puder cruzar a conferência e o registro elegível. A falta da trava Empresa é legada. A obrigação desta fatia é manter válida a conferência gravado × apurado até aprovar e registrar. `desvio_o68b --reverter` é manual, usa snapshot e aceita mês explícito. O ato documentado era 09, que a guarda recusa. A corrida **30 → 60 min** foi montada em memória. **Cura/RED:** na restauração, adquirir Empresa antes da linha mensal e reler o dono. Se a restauração vencer, **apurado 30 / gravado 60 → zero registros, mensal aberto**. Se o TXT vencer, **`0150=50`** e a restauração espera o commit. Mutante suprime a trava Empresa. `CLAUDE.md:162–174` · `app/ponto/management/commands/desvio_o68b.py:38–49,148–166,192–199` · `app/ponto/services/fechamento.py:1988–2011` · `app/folha/views.py:248–265,300–309` · `app/folha/models.py:185–196` · `f14150f0b/app/ponto/services/fechamento.py:1675–1698`

**FILA — PAR 5/5, Retrato e PDF, dono Folha.** A main contava a lista que gravava. A mescla nova imprime **0 entram / 2 bloqueados** e pode gravar **1 / 1**. Tela e PDF ordenam na leitura. Em duplicatas, o detalhe usa a primeira linha do grupo, cuja ordem interna a mescla conserva. `x_01_laudo_v6_17b.md:11` · `f14150f0b/app/folha/management/commands/lavrar_retrato_folha.py:68–79` · `app/folha/management/commands/lavrar_retrato_folha.py:68–98` · `app/folha/views_retrato.py:232,407` · `app/folha/retrato_folha.py:970–983`

**TXT.** `classificar_export` já decide quem entra. O selo parte do mensal gravado e acrescenta ausentes. O POST classifica o apurado. O regerador parte do gravado e confronta o apurado. As três portas devem ler do classificador o mesmo impedimento demonstrável antes da HE, inclusive sem mensal. A volta anterior filtrou tarde e esta só filtrou quem já tinha item. A cura do universo fecha B1. B4 exige também entregar a evidência da medição ao escritor de Pauta. `x_02_laudo_v6_16b.md:5` · `app/folha/export.py:876–903,980–995` · `app/folha/porta_export.py:574–607,1561–1580` · `app/folha/views.py:210–216` · `app/folha/management/commands/regerar_txt_dominio.py:158–182`

**Acervo.** B2 e B3 ampliam o veto para além da unidade escrita. Reusar `tem_fatia_com_he_por_jornada` com `dia=` no backfill e na ata, por pessoa no retrato, e preservar o mensal, as diárias e o ajuste juntos quando Recalcular regrava o pacote da pessoa mista. Liberar o dia Comercial no backfill cabe porque essa porta escreve por linha. `app/ponto/services/fechamento.py:1340–1372,2191–2222` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/dia_pago.py:713–743` · `x_02_laudo_v6_16b.md:15`

**Decisão — REDUZIR.** Continuar com os vetos atuais sacrifica o Comercial. Redesenhar troca autoridades que já existem. Retirar da **1/5, núcleo 12x36 atual, dono Ponto**, os vetos por empresa no retrato e por mês no backfill diário. A **5/5, dono Folha**, recebe o placar do retrato. A **4/5, dono Ponto**, fica com a evolução da grade, ata e espelho pela lavra. O núcleo conserva o mínimo do TXT, da Pauta e do acervo, com a escrita legada liberada onde a matriz dá L. MENOS-E-MAIS favorece as fontes existentes. `CLAUDE.md:162–179,212–223` · `x_decisao_da_lei.md:5–17` · `x_casos_e_itens.md:98–107`

```text
CENSO FECHADO
leitores:
- app/folha/export.py:876
- app/folha/porta_export.py:574
- app/folha/porta_export.py:1561
- app/folha/porta_export.py:1610
- app/folha/retrato_folha.py:1215
- app/folha/views.py:150
- app/folha/views.py:248
- app/folha/management/commands/regerar_txt_dominio.py:158
- app/ponto/services/fechamento.py:2191
- app/ponto/management/commands/apurar_furo_da_exportada.py:109
escritores:
- app/folha/porta_export.py:1397
- app/folha/porta_export.py:1552
- app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:118
- app/folha/views.py:264
- app/folha/models.py:178
- app/folha/management/commands/lavrar_retrato_folha.py:96
- app/ponto/services/dia_pago.py:737
- app/ponto/management/commands/desvio_o68b.py:197
- app/ponto/services/fechamento.py:2009

DECISOES
1. B1/B4. Unificar o impedimento na fonte e publicar a evidência do selo aceito.
2. B2. Aplicar a mesma mescla por pessoa à entregue e à paga sem TXT.
3. B3. Aplicar V ao dia elegível no backfill e devolver L ao dia Comercial.
4. B5. Serializar a restauração pela trava Empresa antes da linha mensal.

ARQUIVOS
- Cópia A, B1/B4 — app/folha/{export.py,porta_export.py}, comando do selo e test_par_pelo_turno_v6_volta17_txt.py.
- Cópia B, B2 — lavrar_retrato_folha.py e test_par_pelo_turno_v6_volta17_retrato.py.
- Cópia C, B3/B5 — app/ponto/services/{dia_pago.py,fechamento.py}, test_par_pelo_turno_acervo.py e test_par_pelo_turno_v6_volta15_portas.py.
- A, B e C podem editar em paralelo. Os arquivos de edição são distintos.
```

## 16/12 20:50 · sessao a5715869371b · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: reproduzir o sim com L-084 pelo POST e corrigir o crédito | onde: app/ponto/motor_calculo_v2.py:3394

### BLOQUEIA

1. **A1/A3, a Gestão aceita 540 min e a relavra paga 300.** Em 11 aberta, 12x36 `19–07`, batidas `23h–16h`, C9 `960/1.020`. A L-084 afasta a janela. O Espelho ainda publica **540 min** desde as 07h e o POST aceita o `sim`. Devido **HE50/100 120/420**. Sai **120/180**, com a pendência zerada. Reproduzi a conta em `apurar_por_fatia` com dublês. POST e lavra Django [nao verificado]. `app/docs/PROMPTS.md:3668` · `app/ponto/services/espelho.py:729` · `app/ponto/portas/he.py:219–257` · `app/ponto/motor_calculo_v2.py:1888–1897,2173–2190,3394–3410`
2. **Vínculos sobrepostos, par único recortado pela escala anterior.** Sem célula geradora, o vínculo ativo `05–09` vence o encerrado `08–12` que ainda cobre o dia. Com janela vigente e batidas `05–09`, Recalcular deve creditar **240 min**. Em memória saem **60 min**, porque a primeira fatia admite os PKs e a segunda os descarta. Gravação Django [nao verificado]. `app/escala/alimentacao.py:240–298` · `app/ponto/views.py:1263–1279` · `app/ponto/services/fechamento.py:403–452,1194–1197` · `app/ponto/motor_calculo_v2.py:2962–2980`
3. **Admissão fora da tabela 2.** `MotorBase.calcular_mes` insere a deduplicação entre fatias depois da linha **2716 da main**. A tabela libera a âncora **2707**, e a decisão da lei exige `!` se a admissão precisar de outro ponto. No vetor do bloqueio 2, essa inserção rejeita os **240 min** da fatia dona depois do crédito de **60 min**. `x_gabarito_e_limites_do_motor.md:52` · `x_decisao_da_lei.md:83–84` · `app/ponto/motor_calculo_v2.py:2974–2980`

### Fila dos mutantes

- **Dono da troca.** O C04 existente morde a retirada inteira em memória, **240/240 → 480/0** na virada. Para isolar só o veto por vínculo, a sobreposição com `20–00 / 05–09` deu **480 → 300 min**. Falta selar esse segundo vetor pelo fechamento. `app/ponto/tests/test_par_pelo_turno_fronteira.py:426–444` · `app/ponto/motor_calculo_v2.py:2903–2907,2962`
- **Células da geometria.** Corte 2, feriado em 01/10, `20–00 / 05–09`, com a meia-noite gravada como `E` e julgada como `S` pela ata da véspera. Retirar o argumento deu **0 → 240 min** na 11 em memória. Falta o RED do carregador mensal. `app/ponto/services/fechamento.py:1019–1037,1194–1197` · `app/ponto/turnos.py:1710–1734`
- **Feriado simples autorizado.** Tirar a exceção do escritor mensal deu **120/240 → 0/0**. Tirar só o retorno antecipado por par preservou **120/240**, mas consultou o previsto civil de D+1. Com falha só nessa leitura, o mutante produziu veto à lavra. Falta selar esse efeito. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:284–301` · `app/ponto/motor_calculo_v2.py:3176–3182,3498–3535` · `app/ponto/services/fechamento.py:1204–1215`

### Conferências

- **A1 original:** `20–13` deu base **660**, pendência **360→0** e HE **0/0→120/240**. `20–14` deu **120/300**. **A2:** trocar o par posterior para `13–17` ainda devolveu só as três marcas pertinentes ao veto. **A3:** `14–12` deu C9, T **1.320**, HE **0/0**. Com o mutante, **120/480**. Em **26 h** fechou com C9 e com **26 h + 1 s** separou. Tudo em memória. `app/ponto/motor_calculo_v2.py:3394–3416` · `app/ponto/services/fechamento.py:599–618` · `app/ponto/turnos.py:61–69,1513–1521`
- **Tabela 2, linhas da main.** Liberados pelo efeito: fábrica/construtor **841, 3928, 3997–4007**; veredito e foto **575, 977–988, 1569–1592, 2521, 2599–2609**; `calcular_mes` **2630–2636, 2660–2667, 2678–2691, 2707, 2742–2745, 2830–2857**, mais a publicação antes de **2859**; partição, noturno e HE **79–121, 259–266, 1100–1147, 1937–1948, 1991–2016, 3053–3063, 3081–3124**. Em **3068** a condição `_liq > 360` ganhou um nome e conservou o predicado. A inserção em **2716** é o bloqueio acima. Paridade executada com a main em 08–10 e nos demais motores [nao verificado]. `x_diff_producao.txt` [nao verificado quanto à numeração do anexo] · `x_gabarito_e_limites_do_motor.md:44–66`
- **Dia e faixas.** Na virada 11→12, com previsto 240, o vão de **5 h** levou o segundo par para D só com feriado em D, inclusive quando D+1 também era feriado. Com **6 h** ou **7 h**, saiu **240/240** em todos os calendários testados. HE/DSR zero e noturno total **120 min**. Com P120, duas jornadas comuns no mesmo dia deram **240/0** e três pares na mesma jornada de feriado autorizado deram **120/480**. A sonda 10→11 não prova crédito pelos mesmos PKs, troca de classe, nem pagamento futuro [nao verificado]. `app/ponto/motor_calculo_v2.py:2903–2945,3146–3182` · `x_medida_da_virada.txt:3–27`
- **Leitores e busca.** O juiz fornece PKs, instantes e dia julgado. O motor publica trechos, rubricas em minutos e ponta em segundos. Mensal e diária convertem para horas, e a Gestão lê a ponta pelo Espelho. Paridade integral, ata e segunda lavra [nao verificado]. O fechamento carrega células em lote, carrega marcas por pessoa e reconsulta bordas de **32 h por fatia**, rejulgando o lote acumulado. Para ao resolver as bordas ou receber uma faixa vazia. Lote inicial vazio encerra a expansão. Turno aberto pode alongá-la, e a carga não usa `agora` como limite. Custo em produção [nao verificado]. `app/ponto/turnos.py:43–82,3100–3108` · `app/ponto/motor_calculo_v2.py:2147–2171` · `app/ponto/services/dia_pago.py:247–305` · `app/ponto/services/espelho.py:729` · `app/ponto/janelas.py:22–81` · `app/ponto/services/fechamento.py:230–265,1019–1070`
- **Foto refeita.** A reentrada recarrega uma pessoa sob as travas, conserva `agora`, o formato do retorno e os coletores de furos e avisos. O pai incorpora o contador ou mapa e os vetos. Leitura pura evita esse ramo. O código não limita a profundidade se as fotos continuarem divergindo. Alternância sob as travas e execução dos contadores Django [nao verificado]. `app/ponto/services/fechamento.py:945,1341–1406,1642–1650,1874–1877`

## 16/12 20:47 · sessao 8beba2dd8eb6 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: provar o corte no executor e exigir o inventário em Docker de teste no mesmo SHA | onde: bin/suite_impacto_host.sh:55

O bloqueio é a prova do inventário **da candidata**. O selo executa os modelos, o checador e as regras da árvore montada. Rodá-lo na main mede o inventário da main. O rc observado dos quatro selos na rodada e o estado vivo atual ficam [nao verificado]. [bin/tests/test_inventario_pessoal_no_commit.sh:23] [bin/inventario_pessoal_dos_modelos.py:64] [bin/suite_impacto_host.sh:22]

## 1. Os quatro selos

| Selo | MUNDO | ÁRVORE | Hoje na jaula, se chegar ao selo | Container com código da candidata? |
|---|---|---|---|---|
| `test_cpuset_de_teste.sh` | L37–52. `docker ps` lista os containers vivos e `inspect` identifica `manage.py test` e lê o cpuset. | L20–35 e L54–60. Varre os scripts e prova o detector com dois arquivos sintéticos. | `docker ps` falha dentro da substituição de processo. O laço recebe zero nomes, publica zero invasores e pode sair 0. | Só consulta containers existentes. [bin/tests/test_cpuset_de_teste.sh:20] [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_cpuset_de_teste.sh:54] |
| `test_publicacao_sem_nome.sh` | L31 e L37–77, com o contador em L117–119. Consulta nomes via `saas_core`, enumera o checkout público com `git ls-files` e confronta os arquivos com a lista. | L35 e L79–113. Presença do juiz e casos sintéticos de detecção e máscara com o `nome_no_texto.py` da árvore. A varredura viva hoje também importa esse juiz da árvore. | Sem o JSON, sai 1 com `NAO PUDE MEDIR` antes do caso sintético. | Usa o `saas_core` existente. Na chamada direta da candidata, o Python escrito pelo selo candidato é copiado e executado lá. A comparação importa o juiz no host. [bin/tests/test_publicacao_sem_nome.sh:35] [bin/tests/test_publicacao_sem_nome.sh:37] [bin/tests/test_publicacao_sem_nome.sh:47] [bin/tests/test_publicacao_sem_nome.sh:51] [bin/tests/test_publicacao_sem_nome.sh:79] [bin/tests/test_publicacao_sem_nome.sh:117] |
| `test_prepush_testa_o_commit.sh` | L75–108. O Docker comprova a visibilidade de `staticfiles` dentro do container, com e sem o bind. | L13–73. Extrator em repo de brinquedo e inspeção do hook da árvore. L87–95 também depende da árvore, pois chama o extrator em `HEAD` e pede `--montagem`. | Sem `staticfiles` ou sem o binário, pula o caso 3 e pode sair 0. Com ambos presentes e daemon indisponível, o caso positivo falha e sai 1. | Monta o `app` extraído do `HEAD` candidato. O comando no container é um `sh` fixo que inspeciona arquivos. [bin/tests/test_prepush_testa_o_commit.sh:13] [bin/tests/test_prepush_testa_o_commit.sh:58] [bin/tests/test_prepush_testa_o_commit.sh:82] [bin/tests/test_prepush_testa_o_commit.sh:87] [bin/tests/test_prepush_testa_o_commit.sh:97] [bin/tests/test_prepush_testa_o_commit.sh:110] |
| `test_inventario_pessoal_no_commit.sh` | L20–29. Depende do daemon, da imagem, dos env-files e da rede Docker. `teste_envfile` pode recorrer ao container do banco de teste. | L31–67. Julga os modelos e regras da candidata, depois retira `DecisaoHE` de uma cópia das regras e exige a acusação. Os dois vereditos dependem de `_rodar`. | O primeiro `run` sem daemon deixa faltar `INVENTARIO_MODELOS: OK`, sai 1 e impede o caso que morde. | Sim. Monta `app`, `bin` e as regras. O Python no container carrega Django e consulta `_meta` dos modelos. [bin/tests/test_inventario_pessoal_no_commit.sh:20] [bin/tests/test_inventario_pessoal_no_commit.sh:31] [bin/tests/test_inventario_pessoal_no_commit.sh:40] [bin/tests/test_inventario_pessoal_no_commit.sh:61] [bin/recursos.sh:105] [bin/recursos.sh:119] [bin/inventario_pessoal_dos_modelos.py:33] [bin/inventario_pessoal_dos_modelos.py:64] | [nao verificado]

A jaula acima é o ramo com `bwrap`. Hoje, se a raiz viva está ausente, o executor cai na chamada direta da candidata. Esse ramo também entra na prova da cura. [bin/suite_impacto_host.sh:44] [bin/suite_impacto_host.sh:55] [bin/suite_impacto_host.sh:66]

## 2. Menor mudança

- **Um contrato nos próprios selos e um executor.** Declare no selo os modos `--mundo` e `--arvore`, preservando a chamada direta completa. O executor mantém o glob inteiro, lê a declaração como texto e pareia pelo basename com o selo da main confiável. Só a main executa `--mundo` fora da jaula, com seus próprios auxiliares. A candidata executa `--arvore` dentro. Declaração incompatível, selo confiável ausente ou jaula indisponível bloqueiam com o nome do selo. Selos comuns continuam no glob, dentro da jaula. [bin/suite_impacto_host.sh:8] [bin/suite_impacto_host.sh:34] [bin/suite_impacto_host.sh:55] [bin/suite_impacto_host.sh:66]
- **Ensaio, cpuset e publicação cabem no corte.** No ensaio, caso 1 fora e 2–4 dentro, com `_proibidos` compartilhado. No cpuset, capture o rc de `ps` e de cada `inspect` necessário. Lista vazia com `ps` bem-sucedido significa zero containers. Falha significa `NAO MEDIDO`. Na publicação, mantenha a consulta e a varredura juntas na main. Exija uma resposta nova, válida e com nomes, além de universo público medido. A candidata recebe os casos sintéticos. O executor recebe só diagnóstico raspado, inclusive para CPF, que o juiz hoje inclui literalmente no achado. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:30] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:89] [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_publicacao_sem_nome.sh:37] [bin/tests/test_publicacao_sem_nome.sh:62] [bin/tests/test_publicacao_sem_nome.sh:79] [bin/nome_no_texto.py:223]
- **Pre-push cabe com cobertura em duas portas.** Casos 1–2 na candidata e caso 3 na main. Na candidata, o selo de montagem existente já prova `staticfiles` vazio versus cheio, e a inteira usa a porta de montagem e roda os smokes. O par exato *com/sem bind no container* fica medido na main por esse corte. No caso negativo, exija que o `sh` tenha rodado e devolvido o veredito de ausência para distinguir falha de Docker. [bin/tests/test_prepush_testa_o_commit.sh:58] [bin/tests/test_prepush_testa_o_commit.sh:87] [bin/tests/test_prepush_testa_o_commit.sh:97] [bin/tests/test_montagem_vem_do_arvore_do_push.sh:113] [bin/suite.sh:848] [bin/suite.sh:890] [app/core/tests/test_smoke_clique_quadro_setores_api.py:120] [nao verificado]
- **Inventário fica fora do corte em dois modos.** Declare no próprio selo que exige container da candidata. Para fechar a prova, reutilize a chamada completa do selo no mesmo SHA por uma porta de Docker de teste isolada da produção, com os dois vereditos obrigatórios. A régua já chama o selo direto quando passa do `JA VERDE`. A sombra cobre depois o esquema do banco de ensaio e pode barrar o deploy. A integração que exige os dois vereditos no SHA candidato antes do pouso fica [nao verificado]. Até essa prova chegar, o resultado é `NAO MEDIDO` e bloqueia. [bin/tests/test_inventario_pessoal_no_commit.sh:23] [bin/tests/test_inventario_pessoal_no_commit.sh:61] [bin/regua.sh:84] [bin/regua.sh:138] [bin/sombra_selo_pessoal.py:31] [bin/sombra.sh:400] [bin/deploy.sh:144] [nao verificado]

## 3. Saída, rc e selo novo

Capture saída combinada e rc por parte, com o teto existente. Conte o selo uma vez, após todas as partes exigidas darem 0. Na falha, mantenha `SELOS HOST: <selo> vermelho` como primeira linha para `_roda_host` reconhecer rc 1. Em seguida, mostre a parte, o rc e seu diagnóstico. Medida obrigatória vazia ou falha dá 1. Timeout 124/137 vira infra 71. Se houver vermelho confirmado e infra na outra parte, proponho manter o 1, como na decisão da volta. O shell de fora conserva os resultados ao chamar `bwrap` e decide o rc final. [bin/suite_impacto_host.sh:16] [bin/suite_impacto_host.sh:25] [bin/suite_impacto_host.sh:55] [bin/volta_intermediaria.sh:15] [bin/volta_intermediaria.sh:84] [bin/suite_impacto.py:303]

Dentro da jaula, ponha um `docker` sentinela no `PATH`, controlado pelo executor. Cada invocação deixa uma marca por selo fora do stdout/stderr do teste. O executor lê essa marca mesmo se o selo usar `2>/dev/null`, esconder o rc e sair 0. O diagnóstico aponta o basename e a fase `ÁRVORE`. Um Docker falso próprio de fixture continua válido. A sentinela cobre o CLI resolvido pelo `PATH`. Para caminho absoluto ao cliente instalado, a mesma sentinela precisa cobrir o executável na montagem da jaula. [bin/suite_impacto_host.sh:10] [bin/suite_impacto_host.sh:16] [bin/suite_impacto_host.sh:55] [bin/tests/test_cpuset_de_teste.sh:43] [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_deploy_reload_gracioso.sh:76] [nao verificado]

## 4. RED e mutantes

| RED em `bin/tests/test_suite_impacto.py` | Mutantes que devem cair |
|---|---|
| Use raízes distintas para main e candidata. O `bwrap` falso marca a entrada e simula a montagem. O Docker falso externo registra os argumentos e só responde à consulta esperada. Exija exatamente uma consulta da main e os casos 2–4 da candidata dentro. Inclua um selo comum para provar o glob. [bin/tests/test_suite_impacto.py:74] [bin/tests/test_suite_impacto.py:93] [bin/tests/test_suite_impacto.py:893] | Rodar MUNDO da candidata, rodar a ÁRVORE fora, consultar duas vezes, podar o glob ou aceitar selo confiável ausente. [bin/suite_impacto_host.sh:10] [bin/suite_impacto_host.sh:55] |
| Faça o Docker falso devolver `pg_database` limpo, proibido, vazio com rc 0 e falha com saída parcial. Para cpuset, compare `ps` vazio com rc 0, `ps` falho e `inspect` falho. Para publicação, dê resposta vazia ou inválida e deixe um artefato antigo na fixture. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_publicacao_sem_nome.sh:37] | Aceitar consulta vazia ou saída de comando falho, converter falha de `ps` em zero invasores ou aceitar JSON velho. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_publicacao_sem_nome.sh:43] |
| Faça falhar MUNDO com ÁRVORE verde e depois o inverso. Confira o primeiro cabeçalho, o diagnóstico da parte e o rc na porta `--somente-host`. Cubra timeout em cada parte e verde contado uma vez. [bin/tests/test_suite_impacto.py:932] [bin/tests/test_suite_impacto.py:947] [bin/volta_intermediaria.sh:29] | Usar só o último rc, perder o diagnóstico, contar duas vezes ou converter 124/137 em vermelho comum. [bin/suite_impacto_host.sh:16] [bin/suite_impacto_host.sh:25] | [nao verificado]
| Acrescente um `test_*.sh` sem declaração que chame `docker ps >/dev/null 2>&1 \|\| true` e saia 0. Exija bloqueio com basename e fase. Para pre-push, simule positivo com bind, ausência real sem bind e falha do daemon no ramo negativo. Para inventário sem prova no SHA, exija `NAO MEDIDO`. [bin/tests/test_suite_impacto.py:108] [bin/tests/test_suite_impacto.py:947] [bin/tests/test_prepush_testa_o_commit.sh:97] [bin/tests/test_inventario_pessoal_no_commit.sh:61] | Confiar no rc final do selo novo, aceitar falha do daemon como o caso que morde ou usar inventário verde da main como prova da candidata. [bin/tests/test_cpuset_de_teste.sh:50] [bin/tests/test_prepush_testa_o_commit.sh:102] [bin/tests/test_inventario_pessoal_no_commit.sh:25] | [nao verificado]

RED e mutantes descritos, execução [nao verificado]. A lista em `arquivos` é a da fatia proposta. No inventário ela inclui a declaração da dependência, com bloqueio até haver a prova no SHA. [bin/tests/test_suite_impacto.py:893] [bin/tests/test_inventario_pessoal_no_commit.sh:23]

## CENSO FECHADO

leitores:

- bin/volta_intermediaria.sh:15
- bin/volta_intermediaria.sh:72
- bin/suite_impacto.py:301
- bin/suite.sh:269
- bin/regua.sh:138
- bin/tests/test_suite_impacto.py:893
- app/docs/INFRA.md:31

escritores:

- bin/suite_impacto_host.sh:16
- bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38
- bin/tests/test_cpuset_de_teste.sh:51
- bin/tests/test_publicacao_sem_nome.sh:77
- bin/tests/test_prepush_testa_o_commit.sh:110
- bin/tests/test_inventario_pessoal_no_commit.sh:61

arquivos:

- `bin/suite_impacto_host.sh`
- `bin/tests/test_cpuset_de_teste.sh`
- `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh`
- `bin/tests/test_inventario_pessoal_no_commit.sh`
- `bin/tests/test_prepush_testa_o_commit.sh`
- `bin/tests/test_publicacao_sem_nome.sh`
- `bin/tests/test_suite_impacto.py`

## 16/12 20:46 · sessao 01f842a87ec2 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: corrigir o selo, a Pauta do clique e as duas fronteiras de escrita | onde: app/folha/porta_export.py:577

**BLOQUEIA**

1. **B1 — o selo ainda veta pessoa fora do TXT.** A tem vínculo 12x36, está sem código Domínio e ainda está sem mensal. B está apto. Pelo cadastro, B deve sair sozinho com `0150=50`. Em memória, o comando do selo marcou A como “sem fechamento para a classificação” e as duas portas emitiram **zero TXT**. A main excluía A pelo código. `app/colaboradores/views.py:399,1410` · `app/folha/export.py:986` · `app/folha/porta_export.py:573–579,1610–1631`
2. **B2 — o cron ainda veta o Comercial em 11 entregue fora da guarda.** Com A elegível e B Comercial, a matriz preserva A e permite que B receba `furo_espelho`. O `--apply` gravou **zero retratos** em memória e B ficou com motivo vazio. A main atualizava o retrato inteiro. O teste novo exige zero escritas nessa variante, contrariando a matriz. `x_decisao_da_lei.md:5–17` · `app/config/crons.py:1769` · `app/folha/management/commands/lavrar_retrato_folha.py:82–95` · `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:104`
3. **O veto diário alcança a fatia Comercial da mesma pessoa.** Em 11 entregue fora da guarda, com troca de vínculo e um dia Comercial apurado com furo, `apurar_furo_da_exportada --apply` deveria gravar `furo_apurado=True` naquele dia. Em memória, a presença de 12x36 em outra data deixou o campo **NULL**, com **zero escritas**. A main preenchia a coluna. O mesmo veto mensal por pessoa alcança todo o `DiaPago` no botão Recalcular. `app/colaboradores/views.py:399–449` · `app/ponto/management/commands/apurar_furo_da_exportada.py:132` · `app/ponto/services/dia_pago.py:164–179,737–743` · `app/ponto/services/fechamento.py:1343–1372`
4. **B4 — o selo apura a falha e o clique deixa o DP sem aviso.** Com A apto e consulta de HE sem resposta, o selo fica vermelho. O POST deve recusar o TXT, preservar a lavra e publicar **uma Pauta** com motivo, batidas e escala. Em memória, recusou e publicou **zero pautas**. O retorno pelo selo vem antes da coleta e o comando do selo só grava o resultado da medição. A main carecia desse aviso. `x_leis.txt:1` · `app/folha/views.py:150–153,196–200` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`
5. **A restauração pode mudar o valor entre a conferência e a aprovação.** Intercalei em memória a escrita que `desvio_o68b --reverter` pode fazer sem a trava da Empresa. O POST conferiu **30 min**, aprovou um mensal com **60 min** e registrou `0150=50`. Com os lados divergentes, a emissão deveria recusar. A restauração já escapava da trava na main. `app/ponto/management/commands/desvio_o68b.py:192–199` · `app/ponto/services/fechamento.py:2000–2010` · `app/folha/views.py:248–265,300–309` · `app/folha/models.py:185–196`

**FILA 1.** O `--apply` imprimiu **0 entram / 2 bloqueados** e gravou **1 entra / 1 bloqueado** em memória. O placar antecede a mescla. Tela e PDF reordenam por suas próprias chaves. O detalhe por pessoa usa a primeira linha em caso de duplicidade, e a mescla preserva a ordem interna desse grupo. `app/folha/management/commands/lavrar_retrato_folha.py:68–98` · `app/folha/views_retrato.py:232,407` · `app/folha/retrato_folha.py:970–983`

**Conferências.** Os seis testes em memória passaram, com relógio fixo e `0150=50` explícito. B3 gera ensaio válido sem registrar. No apply, `NOVO` e seu anúncio vêm após o commit. Em memória, uma falha de disco após o commit deixou o registro sem arquivo e a empresa seguinte emitiu. O comando prevê recuperação na repetição. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:122,376–489` · `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:87` · `app/folha/management/commands/regerar_txt_dominio.py:62–79,168–195,225–234`

O POST mantém leitura, conferência, aprovação e registro dentro do `atomic`. A recusa tardia marca rollback, e a Pauta já coletada sai depois. A publicação do holerite toma Empresa antes de Colaborador e Lote. A comparação confronta presença e linhas de rubrica das matrículas elegíveis. O registro reconfere selo, versão, lista de ausências e layout. Os testes de catálogo, presença em um só lado e rollback real foram lidos. Execução com banco, corrida em PostgreSQL, impacto em produção e histórico das duas expectativas alteradas [nao verificado]. `app/folha/views.py:127–143,245–309` · `app/folha/porta_export.py:1539–1558,1587–1638` · `app/holerite/management/commands/processar_lote_holerite.py:139–157` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136–196` · `app/folha/tests/test_porta_do_export.py:1037`

## 16/12 20:45 · sessao f062b700132e · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: vermelho 1 | proximo: Code executar RED-CERTO e suite | onde: app/r.md:22

A permuta exige quatro cartas aprovadas e com documento no registro `CartaPermuta`. A porta valida grupo, papel, colaborador, contraparte e data antes da primeira edição. Ausência viva em qualquer das quatro células barra o ato com colaborador, dia, tipo e status no aviso. A troca simples segue usando `Ausencia`. [ponto/portas/celula.py:834](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/ponto/portas/celula.py:834) [ponto/portas/celula.py:1009](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/ponto/portas/celula.py:1009) [ponto/portas/celula.py:1103](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/ponto/portas/celula.py:1103)

Os quatro mutantes pedidos aceitam carta em espera, olham só o dia assumido, ignoram `aguardando_documento` ou removem a trilha da decisão. As asserções correspondentes estão no [r.md](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/r.md:7). Corrigi o mutante de feriado no caminho presente na base, em [colaboradores/tests/test_feriado_matriz_p1.py:70](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/colaboradores/tests/test_feriado_matriz_p1.py:70).

Os 12 arquivos Python compilaram em memória, `git diff --check` passou e seis testes do censo e do gate de escala passaram com `unittest`. Suite com banco, isolamento entre schemas, migração, Ruff e certificação RED-CERTO seguem [nao verificado]. [r.md:22](/home/ronald/wt-codex-o10-d-permuta-reciproca-203017/app/r.md:22) [nao verificado]

## 16/12 20:44 · sessao 5c38df5f58b4 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: achado | proximo: Code roda suíte, RED e mutantes, depois opus verifica | onde: app/r.md:11

O Resolver avulso exibe o aviso de abono em dia trabalhado após o fecho do chamado e a gravação da auditoria. O Haiku acrescenta o mesmo aviso à confirmação e mantém o motivo `escrita_aplicada`. `app/ponto/services/veredito_celula.py:524`, `app/core/views_ia.py:1003`

O vigia usa a mesma consulta na semana ISO anterior. A pauta mostra o total e um exemplo com datas e registrador. O retorno traz todas as ocorrências. O custo previsto é uma leitura de aprovadas com o registrador e uma chamada ao juiz de batidas por dia elegível. `app/ponto/services/vigia_ausencia.py:50`, `app/r.md:9`

Os mutantes descritos trocam o dia do turno por `timestamp__date`, antecipam o aviso para antes do fecho, ignoram o efeito vigente e duplicam a consulta no vigia. [Relatório RED-CERTO](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-203458/app/r.md:11)

Sintaxe, `git diff --check` e ensaio em memória conferidos. Suíte com banco, RED na base, mutantes e ponta a ponta [nao verificado]. `app/r.md:25`

## 16/12 20:36 · sessao c255e02b9de4 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: verde | proximo: seguir com o RED e o verde da fatia 1 | onde: x_aval_v2.txt:3 [nao verificado]

1. **Resolver avulso.** A fatia 1 põe o aviso em **Resolver dia → Justificado** e deixa **Justificados em lote** para a fatia 2. A view usa `acoes` na mensagem de uma data e resume os sucessos por contagem quando recebe várias. Monte a nova lista depois do fecho e da auditoria, como prevê o aval. Para manter o recorte mesmo com um único dia marcado no lote, use o campo `data` do formulário avulso como critério. O lote envia `datas`. `x_aval_v2.txt:3`, `x_aval_v2.txt:4`, `app/ponto/views.py:3610`, `app/ponto/views.py:3657`, `app/ponto/views.py:3670`, `app/ponto/views.py:3679`, `app/ponto/services/veredito_celula.py:524`, `app/ponto/services/veredito_celula.py:532`, `app/templates/ponto/partials/_veredito_dia.html:45`, `app/templates/colaboradores/partials/_calendario_grade.html:152`

2. **Quatro linhas medidas.** O anexo do BACKLOG vivo traz as quatro medições e a nota do RELATO. Na cópia, as linhas ainda aparecem em `FILA`. O registro sem commit cabe na L-106. Nas linhas vivas, atualize a coluna `FILA: medir` para refletir as saídas abaixo. `x_backlog_vivo.txt:1`, `x_backlog_vivo.txt:5`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3322`, `app/docs/LEIS.md:134`, `CLAUDE.md:238`

   - **Rejeita com irmã aprovada** fecha no recorte medido. São 0 intervalos, 0 colaboradores e 0 dias em aprovada + aberta e em aprovada + rejeitada. Tentativas históricas [nao verificado]. `x_backlog_vivo.txt:1`, `x_leitura_dos_4_itens.md:7`
   - **Peça na raiz** vai à lista do DP. Hoje são 0 intervalos, 0 colaboradores e 0 dias. Em qualquer estado são 2 intervalos, 2 colaboradores e 4 dias. `x_backlog_vivo.txt:2`, `x_leitura_dos_4_itens.md:11`
   - **Reenvio de anexo** vai à lista do DP. São 53 anexos em 40 colaboradores, com edição próxima em 3, 5, 6 e 9 IDs nas janelas de 1, 10, 60 e 1.440 minutos. Edição entre os dois passos [nao verificado]. `x_backlog_vivo.txt:3`, `x_leitura_dos_4_itens.md:15`
   - **Abandono** vai à lista do DP. São 152 linhas, 9 colaboradores e 52 datas de criação. Os 21,7 s são da leitura do laço, com 543 colaboradores varridos e 259 candidatos. Duração do `--apply` e espera do TXT [nao verificado]. `x_backlog_vivo.txt:4`, `x_leitura_dos_4_itens.md:17`, `x_leitura_dos_4_itens.md:19`

## 16/12 20:34 · sessao 8bd8aa242329 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: vermelho | proximo: explicitar o Resolver avulso e registrar as quatro linhas medidas | onde: app/docs/BACKLOG.md:3319

**1. Disputa de arquivos.** Cruzei os sete arquivos do censo, testes inclusive, com os 60 caminhos da PAR e os caminhos nomeados da O10-D. A interseção é zero nas duas comparações, contando `app/ponto/models.py` e `app/core/portas.py` entre os acréscimos da j3. A lista nominal dos testes adicionais da j3 está [nao verificado]. Pela regra de raias, consultar `views.py`, `models.py` ou `portas/celula.py` é compatível com a construção em paralelo. O critério é o arquivo que a fatia vai alterar. `x_arquivos_das_vizinhas.txt:28`, `x_arquivos_das_vizinhas.txt:89`, `.claude/skills/raias-e-pouso/SKILL.md:36`

**2. Aviso ao admin.** As duas portas comportam o aviso sem editar `app/ponto/views.py` se a fatia 1 disser **Resolver dia → Justificado, avulso**, mais **confirmação do Haiku**. Na cópia, os dois retornos ainda trazem apenas a confirmação atual. RED, verde e exibição executada estão [nao verificado]. `app/ponto/services/veredito_celula.py:535`, `app/core/views_ia.py:1005`

- **Resolver avulso.** A view junta `r['acoes']` em `oks[0]`, incorpora o texto à mensagem de sucesso e o entrega a `resposta_acao`. O lote **Justificados** usa `len(oks)` e só acrescenta detalhes das recusas. Com duas ou mais datas, anexar o aviso a `acoes` deixa o aviso invisível ao admin. O encaixe é levar **Justificados em lote** à fatia 2 junto das demais mudanças em `views.py`. `app/templates/ponto/partials/_veredito_dia.html:52`, `app/templates/ponto/partials/_veredito_lote_barra.html:13`, `app/ponto/views.py:3657`, `app/ponto/views.py:3670`, `app/ponto/views.py:3679`, `app/core/respostas.py:159`
- **Chamado e trilha.** O fecho usa `acoes` para montar o texto gravado no chamado. A auditoria usa a lista na descrição e em `valor_depois`. Para o `Justificado` bem-sucedido, monte uma **nova lista para o retorno** depois do fecho e da chamada de auditoria, com o aviso calculado sobre a ausência devolvida pelo ato. `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:243`, `app/ponto/services/veredito_celula.py:524`, `app/ponto/services/veredito_celula.py:532`, `app/ponto/services/veredito_celula.py:535`
- **Haiku e vigia.** O Haiku recebe a ausência já aprovada. Acrescente o aviso só ao JSON `resposta`, que a tela exibe. A trilha do intake lê `motivo`, que continua `escrita_aplicada`. A consulta comum lê o efeito vigente `ABONA` e usa `dias_da_ausencia` e `batidas_do_dia_turno`. O vigia usa as mesmas datas nas aprovadas, por período e `registrado_por`, na pauta semanal do DP. A frase deve preservar a regra do cálculo: as horas trabalhadas contam e o abono cobre só o previsto descoberto. `app/ponto/services/checar_ausencia.py:43`, `app/core/views_ia.py:889`, `app/core/views_ia.py:997`, `app/core/views_ia.py:1003`, `app/templates/core/_copiloto.html:187`, `app/ponto/models.py:854`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425`, `app/ponto/services/vigia_ausencia.py:238`, `app/ponto/services/dia_pago.py:410`

**3. Item 2.** A leitura anexada sustenta **um fechamento no recorte medido e três encaminhamentos ao DP**. O pronto do aval literal exige uma linha por item no BACKLOG. As quatro linhas da cópia ainda estão em `FILA`, sem os números da sonda. A regra também pede registrar a saída simples no RELATO. Dinheiro errado já exportado está [nao verificado] nos quatro itens. `x_aval.txt:1`, `x_aval_v2.txt:6`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3320`, `app/docs/BACKLOG.md:3321`, `app/docs/BACKLOG.md:3322`, `CLAUDE.md:235`, `CLAUDE.md:238`

| Item | Linha para registro |
|---|---|
| AUSENCIA-REJEITA-COM-IRMA-APROVADA | **Fecha no recorte medido.** 0 intervalos, 0 colaboradores e 0 dias nos dois cruzamentos, aprovada + aberta e aprovada + rejeitada. A porta rejeita só as abertas. Tentativas históricas [nao verificado]. `x_leitura_dos_4_itens.md:7`, `app/ponto/views.py:2947`, `app/ponto/services/ausencia.py:1030` |
| AUSENCIA-PECA-NA-RAIZ | **Lista ao DP.** Fila atual: 0 intervalos, 0 colaboradores e 0 dias. Em qualquer estado: 2 intervalos, 2 colaboradores e 4 dias. Cobrança indevida no histórico [nao verificado]. `x_leitura_dos_4_itens.md:11`, `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:1358` |
| AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO | **Lista ao DP.** 53 anexos em 40 colaboradores. Edição próxima em 3, 5, 6 e 9 IDs nas janelas de 1, 10, 60 e 1.440 minutos, respectivamente. Edição entre os dois passos do mesmo reenvio, anexo indevido e colaboradores e dias afetados [nao verificado]. `x_leitura_dos_4_itens.md:15`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:1159` |
| ABANDONO-FRONTEIRA-DO-APPLY | **Lista ao DP.** 152 linhas em 9 colaboradores e 52 datas de criação. Leitura do laço em 21,7 s, com 543 varridos e 259 candidatos. Duração do `--apply`, espera efetiva do TXT e dias afetados [nao verificado]. `x_leitura_dos_4_itens.md:19`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/folha/export.py:599` |

## CENSO FECHADO

O censo fixa o recorte proposto, com o teste do Resolver na entrada HTTP, o da confirmação no Haiku e o da pauta no vigia. O diff do construtor está [nao verificado]. `app/ponto/tests/test_veredito_view.py:44`, `app/core/tests/test_haiku_cirurgico.py:93`, `app/ponto/tests/test_a6_vigia_familia_ausencia.py:178`

leitores:

- app/ponto/services/veredito_celula.py:535
- app/ponto/views.py:3657
- app/core/respostas.py:159
- app/core/views_ia.py:1005
- app/templates/core/_copiloto.html:187
- app/ponto/models.py:815
- app/ponto/models.py:854
- app/ponto/catalogo/ausencias.py:293
- app/ponto/turnos.py:2931
- app/ponto/turnos.py:3001
- app/ponto/turnos.py:3425
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/services/vigia_ausencia.py:238
- app/ponto/management/commands/vigiar_familia_ausencia.py:24
- app/api/views_mensageria.py:1422
- app/api/views_mensageria.py:2219

escritores:

- app/ponto/services/veredito_celula.py:505
- app/ponto/services/veredito_celula.py:524
- app/ponto/services/veredito_celula.py:532
- app/ponto/services/checar_ausencia.py:46
- app/core/views_ia.py:1003
- app/ponto/models.py:882
- app/ponto/services/ausencia.py:666
- app/ponto/services/ausencia.py:776
- app/ponto/services/ausencia.py:1132
- app/ponto/services/ausencia.py:1940
- app/ponto/services/ausencia.py:1946
- app/ponto/registro_batida.py:223
- app/ponto/registro_batida.py:365
- app/ponto/registro_batida.py:402
- app/ponto/registro_batida.py:409
- app/chamados/services/nota.py:103
- app/ponto/portas/celula.py:1203
- app/core/observ.py:152
- app/pautas/semanal.py:276
- app/pautas/services.py:203

arquivos:

- app/ponto/services/ausencia.py:320
- app/ponto/services/veredito_celula.py:535
- app/core/views_ia.py:1005
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/tests/test_veredito_view.py:44
- app/core/tests/test_haiku_cirurgico.py:93
- app/ponto/tests/test_a6_vigia_familia_ausencia.py:178

## 16/12 20:29 · sessao b3e70c12c652 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: vermelho | proximo: recortar o aviso fora de views.py e registrar o item 2 como medição pendente | onde: .claude/skills/raias-e-pouso/SKILL.md:36

## 1. Construção em paralelo

**O dossiê inteiro disputa arquivo com a PAR.** O diff fornecido mexe em `aprovar_colaborador`, e o aviso mexeria em outras funções de `app/ponto/views.py`. RAIAS 1 usa **arquivo em comum** como critério para construção simultânea. A L-107 rege o merge e o deploy. Deixar o pouso para depois da PAR resolve a ordem de publicação. Para construir agora, o diff precisa sair de `views.py`. `x_aval.txt:1`, `app/ponto/views.py:1539`, `app/ponto/views.py:2638`, `.claude/skills/raias-e-pouso/SKILL.md:36`, `app/docs/LEIS.md:135`

**Menor recorte com aviso visível ao DP já na cópia:** uma consulta informativa em `services/ausencia.py` e uma saída na confirmação de lançamento já existente no Haiku. Essa porta usa a mesma criação aprovada da tela e aceita um intervalo. É uma escolha de recorte para o brief. O botão **Lançar ausência** e as demais saídas de `views.py` entram depois da PAR. O trabalho de triagem automática do Haiku tem linha própria de só registro. `app/core/views_ia.py:983`, `app/core/views_ia.py:997`, `app/ponto/services/checar_ausencia.py:43`, `app/ponto/views.py:2694`, `app/docs/BACKLOG.md:2890`

O recorte abaixo fica fora dos arquivos fornecidos para PAR e O10-D j2. O RELATO localiza a junção da O10-D em `portas/celula.py` e registra a pendência de ordem de trava. A lista final de arquivos da j3 está [nao verificado]. `app/docs/RELATO.md:5809`, `app/docs/RELATO.md:5814`

## 2. Trava e vez de pouso [nao verificado]

**A trava da LOST caiu.** O anexo registra `1b3b1f618` em 14/12 às 23:17:06 com retorno `0`. O RELATO identifica esse merge como LOST-UPDATE-AUSENCIA e registra `health 200` e zero migrations pendentes. O merge `d0c687aea` é o da DP-LOTE. A espera que ficou escrita no BACKLOG do aviso está vencida. `app/docs/RELATO.md:5759`, `app/docs/RELATO.md:5761`, `app/docs/BACKLOG.md:2891`

**A vez “depois do pouso da ACORDA fatia 2” também já passou.** O RELATO identifica a queda dessa trava no pouso das 14:56, merge `01987fb8b`. A obra posterior `ACORDA-FATIA2-0612` também consta como pousada, em `4f68724a8`. Pode-se atualizar o brief e retirar as duas esperas vencidas, respeitada a prioridade da PAR. `app/docs/RELATO.md:7486`, `app/docs/RELATO.md:7509`, `app/docs/RELATO.md:1232`, `app/docs/RELATO.md:8`

## 3. Dossiê de 13/12 na cópia atual

**A regra do aviso confere.** A frase antiga ainda aparece na própria linha do BACKLOG, ao lado da correção. A opção simples é trocar o literal antigo pelo texto aprovado para o brief: “Atenção: há batidas de ponto apuráveis no período ({datas}). As horas trabalhadas continuam no cálculo. O abono cobre apenas a parte da jornada prevista que essas horas não cobrem.” A instrução de avisar sem travar está na linha da obra. O efeito no cálculo vem do B-B21. `app/docs/BACKLOG.md:2891`, `app/docs/PROMPTS.md:1370`, `app/ponto/services/dia_pago.py:410`, `app/ponto/services/dia_pago.py:428`

O RELATO registra **14 colaboradores, 14 dias e 21 lançamentos** para o aviso. Distribuição por porta, autor ou estado e efeito financeiro exportado estão [nao verificado]. O hash informado da cópia está [nao verificado] porque o diretório não expõe metadados Git. `app/docs/RELATO.md:4118`

| Sítio da seção 5 | Âncora atual |
|---|---|
| Efeito, férias, dias da ausência e batidas do turno | `app/ponto/catalogo/ausencias.py:95`, `app/ponto/catalogo/ausencias.py:293`, `app/ponto/models.py:854`, `app/ponto/services/ausencia.py:383`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425` |
| Origem da criação, reabertura e edição de tipo ou faixa | `app/ponto/services/ausencia.py:320`, `app/ponto/services/ausencia.py:454`, `app/ponto/services/ausencia.py:666`, `app/ponto/services/ausencia.py:727`, `app/ponto/services/ausencia.py:776`, `app/ponto/services/ausencia.py:1454`, `app/ponto/services/ausencia.py:1484`, `app/ponto/services/ausencia.py:1515` |
| Origem da aprovação e da edição de período | `app/ponto/services/ausencia.py:1083`, `app/ponto/services/ausencia.py:1091`, `app/ponto/services/ausencia.py:1195`, `app/ponto/services/ausencia.py:1263`, `app/ponto/services/ausencia.py:1287` |
| Tela DP e respostas de criação, lote, aprovação individual, reabertura e edições | `app/ponto/views.py:2638`, `app/ponto/views.py:2694`, `app/ponto/views.py:2471`, `app/ponto/views.py:2485`, `app/templates/ponto/ausencias.html:316`, `app/ponto/views.py:2877`, `app/ponto/views.py:2902`, `app/ponto/views.py:2822`, `app/ponto/views.py:2831`, `app/ponto/views.py:2921`, `app/ponto/views.py:2924`, `app/ponto/views.py:3054`, `app/ponto/views.py:3076`, `app/core/respostas.py:143` |
| Resolver dia, PWA, API e Haiku | `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:535`, `app/ponto/views.py:3672`, `app/ponto/views.py:3679`, `app/ponto/views.py:2773`, `app/ponto/views.py:2794`, `app/api/views.py:1777`, `app/api/views.py:1809`, `app/api/views.py:1810`, `app/api/views.py:1814`, `app/core/views_ia.py:997`, `app/core/views_ia.py:1005` |
| Commands de correção e disputa | `app/ponto/services/ausencia.py:1929`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:50`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:67`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:277`, `app/chamados/services/materializacao.py:1082`, `app/chamados/services/materializacao.py:1105` |
| Vigia, autor e pauta semanal | `app/ponto/models.py:815`, `app/ponto/services/vigia_ausencia.py:50`, `app/ponto/services/vigia_ausencia.py:227`, `app/ponto/services/vigia_ausencia.py:238`, `app/config/crons.py:790`, `app/docs/BACKLOG.md:2890`, `app/docs/BACKLOG.md:2891` |
| Cruzamentos anotados no dossiê | LOST `app/docs/BACKLOG.md:2665`, LOTE7 `app/docs/BACKLOG.md:906`, RECUSA `app/docs/BACKLOG.md:825`, HAIKU `app/docs/BACKLOG.md:2890` |

**O que a LOST mudou no desenho.** A criação normal toma as travas dos donos antes de procurar o mesmo fato e escrever. Edição e decisão relêem a linha sob trava e gravam os campos do ato. Na aprovação individual, o intervalo passa por um único `atomic`, e a resposta de sucesso vem após a saída dele. O aviso deve ler a **linha devolvida pelo ato bem-sucedido**, com o tipo e o intervalo efetivos. Na aprovação em grupo, deve juntar só as datas das linhas efetivamente aprovadas quando essa porta entrar. O reenvio idempotente da API conserva `ja_recebido` e o mesmo ID. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:480`, `app/ponto/services/ausencia.py:776`, `app/ponto/services/ausencia.py:1132`, `app/ponto/services/ausencia.py:1207`, `app/ponto/views.py:2858`, `app/ponto/views.py:2877`, `app/ponto/views.py:2902`, `app/api/views.py:1805`

**Primeira fatia proposta:** confirmação do lançamento aprovado no Haiku e leitura do **mesmo resultado** pelo vigia semanal, só para aprovadas, por período e `registrado_por`. O sentinela entra porque o quinto caso, como escrito, exige igualdade entre as datas do aviso e as do vigia. Se o pronto for reduzido ao aviso no retorno, a opção mais simples é levar a asserção do vigia inteira para a fatia seguinte. Para os cinco casos literais, basta o canal semanal existente. `app/core/views_ia.py:997`, `app/ponto/models.py:815`, `app/ponto/services/vigia_ausencia.py:238`, `app/docs/BACKLOG.md:2891`, `x_dossie.md: seção 6`

RED e verde na mesma porta, com efeito vigente `ABONA`, `dias_da_ausencia` e `batidas_do_dia_turno`. O lançamento tem sucesso nos cinco casos. `app/ponto/models.py:854`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425`, `app/docs/BACKLOG.md:2891`

1. Uma batida apurável, inclusive pendente de validação → aviso com a data do turno. `app/ponto/turnos.py:3004`, `app/ponto/turnos.py:3444`
2. Dia sem batida → sucesso sem aviso. `app/ponto/turnos.py:3444`
3. Só retratadas → sucesso sem aviso. Uma marca apurável remanescente acende o aviso. `app/ponto/turnos.py:3023`, `app/ponto/tests/test_selo_f4_universo_do_dia.py:68`
4. Entrada às 19h em D e saída às 7h em D+1 → aviso só para D. `app/ponto/tests/test_selo_f4_universo_do_dia.py:77`
5. D a D+2, com marcas em D e D+2 → um aviso com essas duas datas, e o vigia encontra as mesmas datas na aprovada. `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3444`, `app/ponto/services/vigia_ausencia.py:238`, `app/docs/BACKLOG.md:2891`

## 4. ENTRADA-DE-OBRA

**Uma leitura única para quatro itens cabe.** Cada item precisa de três respostas próprias: **já faz?**, **quantos colaboradores e dias são afetados, com dinheiro errado já exportado?**, **cabe aviso ou cadastro na origem?** Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. A saída simples vai ao **RELATO e ao BACKLOG**. Se passar nas três, o laudo pode indicar **candidata a obra**. A abertura fica para outro aval, pois este proíbe obra nova. `CLAUDE.md:233`, `CLAUDE.md:235`, `CLAUDE.md:237`, `x_aval.txt:1`

| Item | O que a cópia permite conferir | Medida que falta |
|---|---|---|
| Rejeita com irmã aprovada | A rejeição percorre as irmãs abertas. A aprovada fica fora do conjunto. `app/ponto/views.py:2947`, `app/ponto/views.py:2950` | Intervalos, colaboradores, dias e dinheiro errado já exportado [nao verificado]. `app/docs/BACKLOG.md:3319` |
| Peça na raiz | A tela serve a peça da raiz. O rejulgador e a reabertura consultam o documento da própria linha, e a fila consulta status e prazo da linha. `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:804`, `app/ponto/services/ausencia.py:1358`, `app/ponto/services/ausencia.py:1499` | Irmãs aguardando com peça na raiz, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3320` |
| Reenvio no fato certo | Há identificação do mesmo fato na criação. O anexo posterior passa pela instância e confere a abertura sob trava, sem comparar o tipo e a data originais do envio. `app/ponto/services/ausencia.py:478`, `app/ponto/services/ausencia.py:1159`, `app/api/views.py:3096` | Reenvios com edição entre as etapas, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3321` |
| Fronteira do apply de abandono | A transação envolve o `handle` inteiro e o laço de colaboradores. Mudar a unidade de rollback foi deixado para decisão explícita. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:43`, `app/docs/BACKLOG.md:3322` | Duração, espera do TXT, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3322` |

**Correção mais simples para o item 2:** nesta rodada, entregar a leitura estática e marcar as quatro medições como `[nao verificado]`. Os números fornecidos medem o aviso de abono. O pronto com quatro números exige as quatro sondas de leitura e seus resultados raspados. A existência dos `PROXIMO.md` dos quatro itens está [nao verificado]. `app/docs/RELATO.md:4118`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3322`, `CLAUDE.md:234`

## CENSO FECHADO

leitores:

- app/core/views_ia.py:1005
- app/ponto/models.py:854
- app/ponto/catalogo/ausencias.py:293
- app/ponto/turnos.py:2931
- app/ponto/turnos.py:3001
- app/ponto/turnos.py:3425
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/services/vigia_ausencia.py:238
- app/ponto/management/commands/vigiar_familia_ausencia.py:24
- app/api/views_mensageria.py:1422
- app/api/views_mensageria.py:2219

escritores:

- app/ponto/services/checar_ausencia.py:46
- app/ponto/services/ausencia.py:666
- app/ponto/services/ausencia.py:776
- app/ponto/services/ausencia.py:1132
- app/ponto/services/ausencia.py:1940
- app/ponto/services/ausencia.py:1946
- app/ponto/registro_batida.py:171
- app/ponto/registro_batida.py:365
- app/ponto/registro_batida.py:383
- app/ponto/registro_batida.py:402
- app/ponto/registro_batida.py:477
- app/pautas/semanal.py:276
- app/pautas/services.py:203

arquivos:

- app/ponto/services/ausencia.py:454
- app/core/views_ia.py:1005
- app/ponto/services/vigia_ausencia.py:50
- app/core/tests/test_haiku_cirurgico.py:93
- app/ponto/tests/test_a6_vigia_familia_ausencia.py:124

## 16/12 20:27 · sessao 72555908f616 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: vermelho | proximo: puxar a cura do executor em fatia da SELOS-DE-HOST-VERMELHOS-NO-MAIN | onde: bin/suite_impacto_host.sh:55

**Dono.** A LEI-AKITA 6 manda tratar o bloqueio agora. A origem é a bateria de host, e o desenho já registrado para a **SELOS-DE-HOST-VERMELHOS-NO-MAIN** manda provar máquina viva na raiz viva e árvore candidata na jaula, com um executor. Recomendo reabrir essa obra em fatia própria. A ACORDA depende da cura e seu recorte excluiu mexer no executor. O aval geral venceu em 15/12 às 07:15. O 0612-2210 cobre dois testes nominais e o aval do B3 cobria uma árvore específica. [CLAUDE.md:24] [app/docs/RELATO.md:17] [app/docs/RELATO.md:5552] [app/docs/BACKLOG.md:3323] [app/docs/PROMPTS.md:3613] [app/docs/PROMPTS.md:3614] [app/docs/PROMPTS.md:3905] [nao verificado]

**Cura mínima.** Recomendo **(c)**. No próprio `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh`, explicitar os modos mundo e árvore, mantendo o juiz `_proibidos` compartilhado com o caso 4 e a execução direta completa. Em `bin/suite_impacto_host.sh`, o portão roda o caso 1 da **main confiável** fora da jaula, roda os casos 2–4 da candidata dentro e fecha com os dois resultados. Consulta falha ou vazia segue `NAO MEDIDO` e bloqueia. O portão conserva o rc fora da jaula, o glob continua inteiro e a candidata fica sem Docker. **(a)** preserva a medição, mas transportar o dado é dispensável. **(b)** exige ligar o selo às portas que o devem rodar, pois o pre-push atual só chama selos nominais. A cura proposta fica **fora da pétrea**. Incluir a medida no `bin/pre-push.sh` entraria na pétrea. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:30] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:89] [bin/suite_impacto_host.sh:10] [bin/suite_impacto_host.sh:55] [bin/pre-push.sh:12] [bin/codex_pergunta.sh:293] [CLAUDE.md:293]

**Outros selos com dependência viva na cópia**

| Selo | Quando a jaula tira o recurso |
|---|---|
| `test_inventario_pessoal_no_commit.sh` | Docker e rede do container. Sem o `run`, falta o `OK` e sai 1. Sem guarda de disponibilidade. [bin/tests/test_inventario_pessoal_no_commit.sh:20] [bin/tests/test_inventario_pessoal_no_commit.sh:31] |
| `test_publicacao_sem_nome.sh` | Docker e banco vivo. Sem a lista, sai 1 com `NAO PUDE MEDIR`. [bin/tests/test_publicacao_sem_nome.sh:43] |
| `test_prepush_testa_o_commit.sh` | Cai se `staticfiles` existir e o binário Docker estiver no PATH sem daemon. Só pula o caso 3 se faltar o diretório ou o binário. [bin/tests/test_prepush_testa_o_commit.sh:82] [bin/tests/test_prepush_testa_o_commit.sh:97] |
| `test_cpuset_de_teste.sh` | `docker ps` sem resposta deixa zero invasores. Pode sair verde com a parte viva sem medida. [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_cpuset_de_teste.sh:50] | [nao verificado]
| `test_fabricante_seco.sh` | `crontab -l` ilegível dá aviso por padrão e vermelho no modo estrito. [bin/tests/test_fabricante_seco.sh:237] |
| `test_codex_estado_evento.sh` | Pula o evento real se `systemctl --user` estiver indisponível. [bin/tests/test_codex_estado_evento.sh:99] |
| `test_handoff_sessao.sh` | Chama handoff com `git fetch`, cujo erro é ignorado pelo script. O teste do disco usa uma raiz de fixture. [bin/tests/test_handoff_sessao.sh:173] [bin/handoff_sessao.sh:37] [bin/tests/test_disco_estado.sh:571] | [nao verificado]

O anexo mostra a primeira falha. O executor para ali. O rc dos selos seguintes nessa rodada fica **[nao verificado]**. [x_volta.log:5] [bin/suite_impacto_host.sh:22]

**Cobertura hoje.** Fora da jaula, a régua roda a pasta quando passa do atalho `JA VERDE`. O RELATO também registra rodadas avulsas na raiz viva. Com a cura, o caso 1 roda em cada pouso pela porta de volta e em cada volta intermediária que aciona host. Push avulso e chamada direta da suite apenas com `--motivo` seguem sem essa garantia. [bin/regua.sh:84] [bin/regua.sh:138] [app/docs/RELATO.md:4418] [bin/volta_intermediaria.sh:72] [bin/suite_impacto.py:296] [bin/suite.sh:255] [bin/pre-push.sh:16] [nao verificado]

## CENSO FECHADO

- **ESCRITORES** — `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh` emite a medida e `bin/suite_impacto_host.sh` fecha o rc. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/suite_impacto_host.sh:16]
- **LEITORES** — `bin/volta_intermediaria.sh` consome saída e rc, `bin/suite_impacto.py` propaga o resultado, `bin/regua.sh` chama o selo direto e `INFRA.md` documenta o contrato. [bin/volta_intermediaria.sh:15] [bin/suite_impacto.py:301] [bin/regua.sh:138] [app/docs/INFRA.md:31]
- **PORTAS** — `--somente-host` e inteira de pre-opus/pouso convergem em `_roda_host`. A primeira prova da cura precisa exercitar o executor novo, pois a chamada usa o da raiz. [bin/volta_intermediaria.sh:17] [bin/volta_intermediaria.sh:29] [bin/volta_intermediaria.sh:72] [nao verificado]
- **TESTES** — Estender `bin/tests/test_suite_impacto.py`. RED com Docker falso disponível só fora, uma consulta da main e casos 2–4 da candidata na jaula. Mutante que aceita consulta vazia tem de cair. Execução da cura **[nao verificado]**. [bin/tests/test_suite_impacto.py:893] [bin/tests/test_suite_impacto.py:947] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38]

## 16/12 20:27 · sessao 3c3f6aa8f69d · ENTRADA-AUSENCIA-4-1612 · leitura · origem=Code

RESUMO: achado 3 | proximo: registrar 1 fechamento e 3 listas ao DP | onde: app/docs/BACKLOG.md:3319

Avaliei o código da cópia e os números da sonda fornecida. Correspondência com a `main`, linhas de `sonda.py` e dinheiro errado já exportado [nao verificado]. Corte de entrada em `CLAUDE.md:233`.

**AUSENCIA-REJEITA-COM-IRMA-APROVADA.** Já preserva a irmã aprovada e rejeita as abertas do intervalo sem travar o grupo. Cabe aviso simples de rejeição parcial se o caso aparecer. A sonda mede a coexistência de estados. Tentativas históricas de rejeição [nao verificado]. `app/ponto/views.py:2947`, `app/ponto/services/ausencia.py:1030`.

`| AUSENCIA-REJEITA-COM-IRMA-APROVADA | FECHA | 0 intervalos, 0 colabs, 0 dias tanto no recorte aprovada+aberta quanto em aprovada+rejeitada |` `app/docs/BACKLOG.md:3319`

**AUSENCIA-PECA-NA-RAIZ.** A tela serve a peça da raiz. A cobrança usa estado e prazo da irmã. Rejulgamento e reabertura olham o anexo local. Cabe conferência dos dois históricos pelo DP. A sonda mede diretamente a fila atual. Cobrança indevida no histórico [nao verificado]. `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:1358`, `app/ponto/services/ausencia.py:804`, `app/ponto/services/ausencia.py:1499`.

`| AUSENCIA-PECA-NA-RAIZ | LISTA AO DP | Hoje 0 intervalos, 0 colabs, 0 dias. Qualquer estado: 2 intervalos, 2 colabs, 4 dias |` `app/docs/BACKLOG.md:3320`

**AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO.** A API encontra o mesmo fato por colab, tipo e início. Depois, o anexo relê a linha sob trava e confere se falta documento, sem revalidar tipo e início. Validação de cadastro não cobre a corrida. Cabe conferir os IDs no DP. A sonda mede proximidade temporal. Edição entre os dois passos do mesmo reenvio, anexo indevido e colabs/dias dos candidatos [nao verificado]. `app/ponto/services/ausencia.py:478`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:1159`.

`| AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO | LISTA AO DP | 53 anexos em 40 colabs. Edição próxima em 3/5/6/9 IDs a 1/10/60/1440 min |` `app/docs/BACKLOG.md:3321`

**ABANDONO-FRONTEIRA-DO-APPLY.** O comando inteiro roda em uma transação. O TXT pode esperar até o fim se pedir a mesma trava de empresa enquanto o comando a detém. A execução declarada é ação de RH sob ordem, fora do cron. Cabe aviso ao RH para evitar rodar durante a geração do TXT. Executor real, duração do `--apply`, espera efetiva do TXT e dias afetados [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/ausencia.py:442`, `app/folha/export.py:599`, `app/folha/views.py:135`, `app/config/crons.py:1515`.

`| ABANDONO-FRONTEIRA-DO-APPLY | LISTA AO DP | 152 linhas em 9 colabs, 52 datas de criação. Leitura do laço: 21,7 s, 543 varridos, 259 candidatos. Conferir o passivo e avisar o RH |` `app/docs/BACKLOG.md:3322`

## 16/12 20:27 · sessao 56ae04ff98e7 · O10D-CARTA-PROPRIA-1612-2024 · verificador · origem=Code

RESUMO: verde | proximo: abrir a j3 pelo CENSO do V2 | onde: x_aval.txt:1 [nao verificado]

1. **Lei viva.** O registro comprova o ato de permuta aprovado exigido em 09/11. A `CelulaDia` continua soberana sobre trabalho e folga, e a L-089 rege o abono e o desconto em dia previsto. A LEI-AKITA 7 pede um escritor do estado documental, com trilha e selo. A 12 trata de regra variável por cliente, praça ou empresa. A aprovação da carta é decisão sobre um documento. O V2 se cumpre lendo as quatro cartas aprovadas no registro próprio. (x_aval.txt:1, x_aval_v2.txt:3, app/docs/PROMPTS.md:2013,2015, app/docs/LEIS.md:71,123, CLAUDE.md:26,37)

2. **Menor encaixe.** Proponho `CartaPermuta` em `app/ponto/models.py` e uma `0081_cartapermuta` após a `0080`. Uma carta por dono e dia dentro do mesmo identificador de permuta, com contraparte, papel de ceder ou assumir, documento, estado, decisor e instante da decisão. Uma porta documental em `app/ponto/portas/carta_permuta.py` registra e decide sob trava, com `LogAuditoria` no mesmo `atomic` e selo contra escrita por fora. Nesta fatia, um comando por tenant chama essa porta para registrar o anexo e aprovar por ato explícito do DP, com autor, permissão e motivo. A tela fica na fatia 2 do BACKLOG. (app/ponto/models.py:1320, app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:4, app/core/observ.py:156, app/ponto/views.py:2159, app/ponto/management/commands/rederivar_minutos_h06_comp11.py:31, app/docs/BACKLOG.md:2780, x_aval_v2.txt:4)

3. **Leitores.** `permutar_plantoes` relê as quatro cartas sob trava e exige o mesmo par, os quatro papéis, documento e aprovação antes da primeira edição. `trocar_plantao` também relê a carta: na O10-D, usa o registro próprio, inclusive na trilha e na chave de idempotência. A troca isolada O10-B segue lendo `Ausencia`. A guarda da permuta consulta ausências nos quatro dias-colaborador e informa colaborador, dia, tipo e estado, sem excluir PKs de cartas documentais. Migram fábrica, recusas, trilha e teste de ordem das travas da O10-D. Nenhum leitor de jornada, folha ou dinheiro precisa mudar. (app/ponto/portas/celula.py:838,875,1015,1103,1130,1147,1161, app/ponto/turnos.py:2950, app/ponto/tests/test_o10d_permuta_reciproca.py:75,140,295,354, x_aval.txt:1, x_confere_efeito.md:5)

4. **Selos.** Declarar modelo e porta em `FAMILIA_DE` e `PORTAS`, com teste que acusa escrita externa. Acrescentar a carta à prova de isolamento entre dois schemas, pois `ponto` já é app de tenant. Inventariar `documento` em `MARCADOR` da sombra. A `0081` entra nas guardas de migration por schema e de Mão Única. Hash Git, execução dos testes e comportamento em produção [nao verificado]. (app/core/portas.py:40,98, app/core/tests/test_censo_escritas.py:312,354, app/config/settings/saas.py:34, app/tenants/test_isolamento.py:22, bin/sombra_regras_pessoais.py:60,161, bin/inventario_pessoal_dos_modelos.py:65, bin/deploy.sh:166, bin/mao_unica.py:23)

## CENSO FECHADO

leitores:

- app/ponto/portas/celula.py:838
- app/ponto/portas/celula.py:1015
- app/ponto/portas/celula.py:1104
- app/ponto/portas/celula.py:1147
- app/ponto/tests/test_o10d_permuta_reciproca.py:140
- app/ponto/tests/test_o10d_permuta_reciproca.py:354

escritores:

- app/ponto/tests/test_o10b_editar_dia_troca.py:107
- app/ponto/tests/test_o10d_permuta_reciproca.py:299
- app/ponto/portas/celula.py:867
- app/ponto/portas/celula.py:878
- app/ponto/portas/celula.py:1168

## 16/12 20:25 · sessao 5824d77ef7fc · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência no RELATO e seguir com o contrato e o mapa em leitura | onde: CLAUDE.md:222 [nao verificado]

Confirmo o verde da v3. As quatro divergências da v1 e os dois pontos pendentes da v2 foram resolvidos. A correção respeita o escopo literal do aval. `x_aval.txt:1`, `x_aval_v3.txt:1–7`, `CLAUDE.md:218–225`, `app/docs/LEIS.md:62`

1. **Divergência do Codex.** O item 1 manda corrigir pela lei escrita e registrar a decisão no RELATO. Só a lacuna real de lei sobe ao Ronald, e a fila independente segue. Quando exigível, a abertura do construtor depende de reconferência verde pelo wrapper com recibo válido ou de dispensa literal. `x_aval_v3.txt:2`, `CLAUDE.md:193–203`, `CLAUDE.md:218–225` [nao verificado]
2. **Quando a sessão acorda.** O item 2 limita a automação aos passos mecânicos já armados e preserva laço, aceite do RED, triagem do laudo, opus final, pouso e devoluções da espera única. O juiz atual já conta como colhido o rc zero consumido ou a consumir pela ACORDA dentro do prazo. A F2, que gravaria `colhido` no RELATO, segue congelada. `x_aval_v3.txt:3`, `CLAUDE.md:212–218`, `CLAUDE.md:250–260`, `bin/rc_sem_colher.py:399–410`, `app/docs/PROMPTS.md:3493`, `app/docs/BACKLOG.md:2539`
3. **Percentual, pendente na v2.** As cinco janelas `COLHE-AUTO` anteriores à abertura das 19:48 somam **276 turnos e 1,208 ponto percentual de cota estimada**. São **72,8%** dos 1,659 pontos do recorte. O `veraval` soma todo o trabalho de cada janela. O custo isolado da colheita fica [nao verificado]. `x_aval_v3.txt:4`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–45`, `app/docs/LEIS.md:61`
4. **Critério de pronto.** O item 4 exige a medida depois, em janela comparável, e um `LANCADO` de volta real da 3b, com arquivo e hora no RELATO. Isso atende à exigência de primeiro efeito real em produção. A ocorrência desse efeito fica [nao verificado]. `x_aval_v3.txt:5`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`
5. **Registro do corte, pendente na v2.** O wrapper corta o conjunto já raspado em **300.000 bytes**, sem aviso nem rc próprio de truncamento. O item 5 autoriza apenas o registro como fatia da mesma obra no BACKLOG, sem construtor e sem data, conforme o aval vigente. `x_aval_v3.txt:6`, `bin/codex_pergunta.sh:873–884`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`

**Escopo e ordem.** Na comparação com a lei, o código e os números fornecidos, nenhuma divergência nova. A 3b usa o `--encadeia` existente, `bin/acorda.py`, `bin/rc_sem_colher.py` e seus selos. O contrato de sete etapas fica congelado, o construtor espera o pouso da ACORDA-NA-PORTA-USO e a PAR-PELO-TURNO tem prioridade. Se o diff tocar selo que nomeia item da lista fechada, vale o rito da pétrea, com mão única, opus final e `APROVA-DIFF` antes do merge. `x_aval.txt:1`, `x_aval_v3.txt:6–7`, `bin/acorda.py:4–14`, `bin/codex_pergunta.sh:293–302`, `app/docs/BACKLOG.md:2006`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`

## 16/12 20:22 · sessao 1ece9b3e0fa5 · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência no RELATO e seguir com o contrato e o mapa em leitura | onde: CLAUDE.md:222 [nao verificado]

**As quatro divergências da v1 e os dois pontos da v2 ficaram resolvidos. O texto corrigido está dentro do aval do Ronald.** `x_aval.txt:1`, `x_aval_v3.txt:1–7`, `app/docs/LEIS.md:62`.

1. **Divergência do Codex.** A lei escrita resolve o que já está previsto, a decisão fica no RELATO e só lacuna real de lei sobe ao Ronald. A fila independente segue. Quando exigível, a abertura do construtor continua condicionada à reconferência verde pelo wrapper com recibo válido ou à dispensa literal. `x_aval_v3.txt:2`, `CLAUDE.md:193–203`, `CLAUDE.md:218–225`, `app/docs/LEIS.md:140`.
2. **Quando a sessão acorda.** A automação fica nos passos mecânicos já armados. A sessão mantém o laço, o aceite do RED, a triagem do laudo, o opus final, o pouso e as devoluções da espera única. O juiz já conta como colhido o rc zero consumido pela ACORDA ou pendente dentro do teto de 180 s. A gravação automática de `colhido` no RELATO pertence à F2, que segue congelada. `x_aval_v3.txt:3`, `CLAUDE.md:212–218`, `CLAUDE.md:250–260`, `bin/rc_sem_colher.py:399–410`, `app/docs/PROMPTS.md:3493`, `app/docs/PROMPTS.md:3502`, `app/docs/BACKLOG.md:2539`.
3. **Medida antes, também pendente na v2.** As cinco janelas `COLHE-AUTO` anteriores à abertura das 19:48 somam **276 turnos e 1,208 ponto percentual de cota estimada**. O total das nove janelas é 1,659 ponto percentual, então `1,208 ÷ 1,659` dá **72,8%**. A fonte agrega o uso da sessão por janela. O custo isolado da colheita fica [nao verificado]. `x_aval_v3.txt:4`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`.
4. **Critério de pronto.** A v3 exige a medida depois em janela comparável e um `LANCADO` de volta real na trilha da ACORDA, com arquivo e hora no RELATO. Isso atende à exigência de primeiro efeito real em produção. A ocorrência desse efeito para a 3b fica [nao verificado]. `x_aval_v3.txt:5`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`.

**Registro do corte, o outro ponto da v2.** Os 300.000 bytes batem com o `head -c` aplicado depois da raspagem, sem aviso nem rc próprio de truncamento. O item 5 limita o achado a registro como fatia da mesma obra, sem construtor e sem data, conforme o aval que substituiu a autorização anterior. `x_aval_v3.txt:6`, `bin/codex_pergunta.sh:873–884`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`.

**Escopo e ordem.** A 3b fica em `bin/acorda.py`, `bin/rc_sem_colher.py` e seus selos, pela entrada `--encadeia` existente e com o contrato de sete etapas congelado. Os selos que nomeiam itens da lista fechada seguem o rito da pétrea, com mão única, opus final e `APROVA-DIFF` antes do merge. O construtor da 3b espera o pouso da ACORDA-NA-PORTA-USO e a PAR-PELO-TURNO mantém a prioridade. `x_aval.txt:1`, `x_aval_v3.txt:6–7`, `bin/codex_pergunta.sh:145–146`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `app/docs/BACKLOG.md:2006`.

## 16/12 20:20 · sessao b8dd99a8246d · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o percentual de cota, explicitar o registro do corte e reconferir | onde: x_aval_v2.txt:4

1. **Divergência volta ao chat — resolvida.** O item 1 manda corrigir pela lei escrita e registrar no RELATO. Só a lacuna real de lei sobe ao Ronald, e a fila independente segue. Quando exigível, a abertura do construtor depende de reconferência verde pelo wrapper e recibo válido, ou de dispensa literal. `x_aval_v2.txt:2`, `CLAUDE.md:193–203,218–225`, `app/docs/LEIS.md:140`
2. **Quando a sessão acorda — resolvida.** O item 2 automatiza os passos mecânicos já armados e preserva o laço, as devoluções da espera única, o aceite do RED, a triagem, o opus final e o pouso. O juiz atual já trata como colhido o rc zero consumido ou a consumir no prazo. A escrita automática de `colhido` no RELATO continua congelada na F2. `x_aval_v2.txt:3`, `CLAUDE.md:212–218,250–260`, `bin/rc_sem_colher.py:399–410`, `app/docs/PROMPTS.md:3493,3502`, `app/docs/BACKLOG.md:2539`
3. **Medida antes — ainda divergente.** Das 18:09 até a fronteira de 19:48, `COLHE-AUTO` soma **276 turnos e 1,208 ponto percentual de cota estimada**. Isso dá **72,8% da cota estimada** do recorte (`1,208 ÷ 1,659`). São **5 de 9 linhas** (55,6%). A décima linha abre às 19:48. O `veraval` atribui à janela todo o trabalho feito nela. O custo isolado da colheita fica [nao verificado]. `x_aval_v2.txt:4`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`
4. **Critério de pronto — resolvido.** O item 4 exige a medida depois em janela comparável e um `LANCADO` de volta real com arquivo e hora no RELATO. O primeiro efeito da 3b em produção fica [nao verificado]. `x_aval_v2.txt:5`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`

**Escopo.** Os dois arquivos da 3b e o `--encadeia` já compõem o fluxo existente. A ordem preserva a prioridade da PAR e a dependência do pouso da ACORDA. Se o diff tocar selos que nomeiam itens da lista fechada, esses selos também seguem o rito da pétrea. `x_aval_v2.txt:6–7`, `bin/acorda.py:4–14,215–245`, `app/docs/BACKLOG.md:2006,2539`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:59–61`, `bin/tests/test_rc_sem_colher.sh:2–3`, `CLAUDE.md:297–305`

**Corte de 300.000 bytes.** O literal autoriza registrar o achado como fatia da mesma obra. A expressão **“a última”** só cabe como posição no registro. Se for usada para enfileirar a execução ou liberar edição do wrapper, amplia o aval: o corte vigente deixa o achado só registrado, sem construtor e sem data. Mão única, opus final e `APROVA-DIFF` são requisitos para um eventual diff autorizado. `x_aval.txt:1`, `x_aval_v2.txt:6`, `bin/codex_pergunta.sh:883–884`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`, `app/docs/LEIS.md:62`, `app/docs/CORTES.md:681–682`

## 16/12 20:17 · sessao 04f4699a44d5 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado 4 | proximo: colher volta_vp2 e, se verde, abrir verif_vp2 | onde: x_acorda_proximo.md:1 [nao verificado]

**Ponto de partida.** O aval libera mapa e contrato em leitura. A construção da 3b espera o pouso da ACORDA-NA-PORTA-USO, com prioridade total da PAR-PELO-TURNO. O último registro fornecido espera a volta pela porta da candidata, depois `verif_vp2` e pouso próprio. A identidade Git da cópia e os resultados posteriores ficam [nao verificado]. (`x_aval.txt:1`, `x_acorda_proximo.md:1–4`) [nao verificado]

## 1. Mapa da volta hoje

| Passo | Quem lança e quem colhe | O que acorda a sessão |
|---|---|---|
| **Construtor** | A sessão despacha Codex pelo wrapper ou abre o agente Opus conforme o rito. `rito.py abertura` valida e imprime o comando, sem opção `--encadeia`. No caminho destacado, o lançador grava `r.rc`. A sessão colhe a entrega sem próximo mecânico utilizável. | Entrega do agente, falha ou recibo que a ACORDA deixa para a sessão. (`bin/rito.py:50–83,115–125`, `bin/codex_pergunta.sh:95–106`, `CLAUDE.md:241–264`, `x_acorda_proximo.md:19–24`) |
| **Conferência e commit** | O dado mostra entrega → conferência/ruff → commit pela sessão. Com `--encadeia`, a porta grava `construindo` no GO, confere inventário e resposta nova, commita por caminho com hooks e arma o SHA em `PROXIMO.md`. A ACORDA colhe o `r.rc` verde do lançador. | Conferência manual, falha de commit ou `NAO armou`, que hoje pode sair com rc 0. A armação pode falhar depois de o commit já existir. (`x_acorda_proximo.md:24–26`, `bin/codex_pergunta.sh:587–638,1054–1066,1185–1194`, `bin/acorda.py:81–105`) |
| **Recorte, RED e mutantes** | A sessão prepara os lançadores. No plano armado, `acorda.py` lança RED e os elos mecânicos a partir dos recibos anteriores. O lançador publica o resultado e a prova da volta. O dado também mostra recorte destacado que abriu sozinho o verificador. | A sessão ainda confere o motivo real do RED e a mordida do mutante. Recibo vermelho, elo vencido ou devolução da cadeia também chegam à sessão. (`bin/acorda.py:81–105,215–245`, `bin/volta_intermediaria.sh:7–12,84–106`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `app/docs/RELATO.md:5735`) |
| **Verificador Codex** | Lançador do recorte pode abri-lo após verde, como na j18. Pelo plano ACORDA, o elo tipado `verificador` exige mão dupla. Mão única ou classificação incerta devolve o despacho à sessão. O wrapper publica laudo e `.id` após sucesso. A sessão confere achados e faz a triagem. | Laudo que exige triagem, falha da chamada ou decisão de LAÇO. `rc=0` pode trazer `bloqueia N`. (`bin/acorda.py:85–105`, `app/docs/BACKLOG.md:2539`, `bin/codex_pergunta.sh:1171–1183`, `app/docs/RELATO.md:5735–5740`) |
| **Inteira** | A sessão pode armar o lançador ou despachá-lo. A ACORDA admite `inteira` mecânica, e o contrato da base prevê inteira de pré-Opus após aceite do verificador. O lançador entrega a prova da suíte e o rc. | Fila ou falha devolvida, ou inteira verde no ponto em que cabe à sessão abrir o final. Execução desse caminho no vp3 [nao verificado]. (`bin/acorda.py:85–105`, `app/docs/BACKLOG.md:2539`, `bin/volta_intermediaria.sh:66–106`, `x_acorda_proximo.md:1–3`) |
| **Opus final** | Quando exigido, a sessão abre e colhe o agente após a inteira verde. O Opus final assina `APROVA-DIFF` do diff que pousará. Reprovação volta à pré-verificação. | O ponto de abrir o Opus e a entrega `APROVADO` ou `REPROVADO`. (`.claude/skills/cura-e-selos/SKILL.md:48–57`, `.claude/skills/codex-e-agentes/SKILL.md:28–36,68`, `bin/codex_pergunta.sh:579–582`) |
| **Pouso** | A sessão confere a árvore e os portões, abre um `lanca.sh` destacado para merge e deploy e colhe o rc com o motivo. O lançador executa o revert e o deploy do revert se o deploy falhar. Instrumento fecha com o primeiro efeito real medido. | Decisão de pousar, resultado do pouso e comprovação do efeito. (`.claude/skills/raias-e-pouso/SKILL.md:57–72`, `bin/disjuntor.py:2549–2589`) |

## 2. Buracos

1. **A sessão ainda monta o próximo passo e julga a entrega.** `rito.py colheita` devolve `executar-proximo`. `colher_rc.py` recebe o plano e a marca V6 prontos, grava `PROXIMO.md` e depois a marca no RELATO. A sessão ainda reúne rc, RESUMO, cauda, próximo e hora, confere o RED e tria todo achado. (`bin/rito.py:41–47`, `bin/colher_rc.py:86–168`, `.claude/skills/relato-e-pendentes/SKILL.md:28–39`, `.claude/skills/cura-e-selos/SKILL.md:42–50`)
2. **O relógio do plano pode vencer enquanto o elo trabalha.** `vai_consumir()` conta 180 s desde a publicação do plano inteiro e a própria ACORDA exige esse predicado para lançar. Um recibo que chega após o teto pode deixar o próximo elo sem lançamento. O dado registra selos de 270 e 348 s e uma medição de 704 s. (`bin/rc_sem_colher.py:351–369,399–411`, `bin/acorda.py:233–245`, `x_acorda_proximo.md:6–9`)
3. **Acordar e lançar são atos de portas diferentes.** A espera consulta `rc_sem_colher.py`: rc 3 lista pendências, rc 1 indica defeito e o teto de 300 s encerra a espera. O Stop confere `ESPERANDO` e avisa por mudança da fila. `COLHE-AUTO` chega como aval para colher, despachar pela ORDEM VIVA e rearmar a espera. `RETOMA-VAGA` é atribuído ao despertador e aparece abrindo construtor. A configuração lista o `acorda_code.sh` externo a cada cinco minutos e `acorda.py` a cada minuto. O emissor literal de `COLHE-AUTO` e os predicados vivos do host ficam [nao verificado]. Se o produtor morre sem rc, o ramo de `OBRA PARADA` que exige o arquivo também pode deixá-la pendurada. (`bin/disjuntor.py:3918–3932`, `bin/hook_stop_fila1.py:1903–1971`, `app/docs/PROMPTS.md:3795,3899,3907`, `app/config/crons.py:345–347`, `bin/rc_sem_colher.py:630–675`, `app/docs/BACKLOG.md:1526`)
4. **O wrapper corta o envelope raspado e segue para o CLI.** O consumidor pode receber um laudo ou anexo incompleto com o rodapé normal de fim do dado. (`bin/codex_pergunta.sh:873–884,909–912`)

## 3. Contrato proposto para a 3b

**Núcleo mínimo.** Estender `bin/acorda.py` para reconciliar, colher e despachar os passos já autorizados, e `bin/rc_sem_colher.py` para devolver somente as exceções dessas voltas. Usar `PROXIMO.md`, recibos das etapas e `disparos.tsv` sob a trava atual. A rotina grava em `logs/`. `rito.py` e `colher_rc.py` continuam como portas da sessão nos pontos de decisão. O `--encadeia`, os lançadores e os crons existentes dão a entrada. O comando concreto dos lançadores de produção fica [nao verificado]. (`x_aval.txt:1`, `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:287–310,383–411`, `bin/rito.py:41–47,94–101`, `bin/colher_rc.py:137–168`)

| Evento | Quem age, o que grava e quando acorda |
|---|---|
| **rc verde** | Lançador publica `r.rc` atômico com etapa e identidade. ACORDA cruza obra, volta, SHA, recibo e papel do lançador, registra a colheita na trilha e abre o elo permitido. A janela de 180 s do despacho começa no recibo elegível, com reserva preservada. Sessão dorme com o próximo comprovado. `NAO armou`, SHA trocado, aceite ausente ou rc final divergente acordam para conferência. (`bin/acorda.py:81–113,215–245`, `bin/rc_sem_colher.py:351–411`, `bin/codex_pergunta.sh:800–829,1185–1194`) |
| **Candidata vermelha ou mutante vivo** | Lançador grava caso, motivo, SHA e prova. ACORDA segura verificador e inteira, registra a devolução e abre só uma tentativa de correção já autorizada para aquele caso. Sessão dorme nessa rota. Motivo novo, ausência de prova ou correção fora do combinado acordam como divergência. No construtor, a lease vem só da porta do wrapper. (`CLAUDE.md:146–150`, `bin/volta_intermediaria.sh:84–106`, `bin/acorda.py:147–208`, `bin/codex_pergunta.sh:695–710,897`) |
| **Verificador verde, bloqueia ou fila** | ACORDA aceita verde com laudo da chamada, `.id` e recibo vinculados e portões anteriores satisfeitos. Registra e abre inteira. Fila já triada segue com destino registrado. Bloqueio já confirmado só abre cura autorizada depois do LAÇO. Achado ou fila inéditos acordam para a sessão conferir e gravar pela triagem existente. LAÇO confirmado acorda e segura o construtor. (`bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:42–53`, `.claude/skills/codex-e-agentes/SKILL.md:61–70`, `CLAUDE.md:212–218`) |
| **75 `LIMITE`** | Wrapper registra `limite.log` e o lançador preserva rc, papel e evidência. ACORDA encaminha só se já houver rota Sonnet autorizada para leitura, censo ou sonda, com o DESPACHO exigido pelo rito. Sessão dorme nesse caso. Construtor, verificador ou ausência dessa rota acordam como divergência. A chamada Codex fica encerrada. (`bin/codex_pergunta.sh:1143–1167`, `CLAUDE.md:284–287`, `bin/disjuntor.py:4051–4084`) |
| **`SEM_VAGA` ou suíte sem vez** | ACORDA preserva a posição e guarda motivo e tentativa na trilha. Reconsidera pela ORDEM VIVA, nas portas atuais de vaga ou pista, sem promover a etapa. Sessão dorme. Motivo ilegível ou recibos contraditórios acordam como divergência. (`bin/codex_pergunta.sh:683–710`, `bin/acorda.py:147–189`, `bin/volta_intermediaria.sh:89–93`, `app/docs/PROMPTS.md:3906–3907`) |
| **rc 3 ou timeout** | Lançador guarda rc, origem e diagnóstico. Inventário, lease perdida ou trilha quebrada acordam como divergência e barram uso da WT. Lease perdida exige preservá-la. Suíte rc 3 significa que ela ficou sem executar. `124` do executor e `71` de infra da volta pedem diagnóstico. Só uma retomada previamente autorizada e com estado anterior comprovado segue em silêncio. O rc 3 do juiz é o aviso de pendência. (`bin/codex_pergunta.sh:800–829,1123–1167`, `bin/volta_intermediaria.sh:84–101`, `bin/disjuntor.py:3918–3932`) |
| **Morte sem rc** | ACORDA reconcilia identidade do processo, lease e recibo antes de decidir. Terminada a execução sem recibo, publica uma vez um `.rc` de supervisão com origem e motivo, preservando o `r.rc` do lançador. O juiz expõe a divergência, e a sessão acorda. Prova incerta segura novo GO. O leitor do titular hoje descarta o valor recebido. (`bin/acorda.py:195–209,233–245`, `bin/rc_sem_colher.py:465–484,630–650,735–763`, `bin/disjuntor.py:3923–3932`) |

**Limite do contrato.** RED-CERTO exige que a sessão confira o motivo observado e o mutante. Reusar somente aceite já conferido e ligado à prova da mesma volta. Se o RED novo exigir aceite antes do verificador, haverá passagem pela sessão nesse ponto. Eliminar também essa passagem exige decisão de rito. Para o objetivo valer no host, o despertador precisa respeitar o veredito da mesma porta. Esse vínculo fica [nao verificado]. (`.claude/skills/codex-e-agentes/SKILL.md:21–23`, `app/docs/BACKLOG.md:2539`, `app/config/crons.py:345–347`, `x_aval.txt:1`)

## 4. Invariantes e pétrea

- **Um DISPARO por rc.** Preservar `lanca.lock`, par gatilho/lançador, SHA, geração, `RESERVADO` antes de GO e `LANCADO` com PID depois. Após reserva vencida, só repetir com prova de que o GO anterior ficou sem execução. (`bin/acorda.py:109–113,215–245`, `bin/rc_sem_colher.py:287–310,351–397`)
- **Um run por banco, inclusive push.** Usar `suite.sh`, a trava e os recibos da pista. Preservar N configurado, meta, pausa, `CONFERE` e lease. A preparação do despacho do construtor não toma uma segunda vaga antes do wrapper. (`CLAUDE.md:142–150`, `bin/suite.sh:417–429,856–888`, `bin/codex_pergunta.sh:683–710`, `bin/acorda.py:147–189`)
- **Opus final e pouso ficam com a sessão.** O esquema da porta veda esses elos. Vincular também os lançadores ao papel previsto, pois o primeiro `- lanca` do plano legado passa sem teste de tipo. B3 continua no merge, com uma reprovação final ou três voltas Codex procedentes. LAÇO compara mesmo arquivo em `onde:` e bloqueios sem queda, ou mesmos testes na inteira de duas voltas. Com prova, segura construtor até a sessão conferir e aplicar a decisão do Codex leitura. (`bin/codex_pergunta.sh:578–582`, `bin/acorda.py:85–105`, `bin/disjuntor.py:151–154,1854–1875,2419–2459`, `CLAUDE.md:212–218`)
- **Pétrea.** `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py` e selos que nomeiam itens fechados na base ou na candidata passam pelo `JUIZ-FECHADA`. Isso alcança `test_acorda.sh`, `test_rc_sem_colher.sh` e `test_codex_sonda.sh`. Todo diff pétreo é mão única, com Opus final completo e `APROVA-DIFF` da árvore do pouso. Para obra nova pós-0950, o Codex constrói a parte que lhe cabe após pousar a mudança própria do wrapper, disjuntor e selo. A guarda da cópia ainda recusa essa parte. (`bin/codex_pergunta.sh:293–303,347–357`, `bin/tests/test_acorda.sh:59–69`, `bin/tests/test_rc_sem_colher.sh:3–14`, `bin/tests/test_codex_sonda.sh:2–6`, `CLAUDE.md:293–307`)

## 5. Medida antes/depois

Comparar janelas fechadas de 99 min com o mesmo fuso, régua de `%COTA`, conjunto de sessões e carga de voltas comparável. Somar `TURNOS` e `%COTA` de `COLHE-AUTO`, registrar quantidade de acordadas e conferir também `RETOMA-VAGA` e o total da janela. Cada linha soma **todo** uso de assistente até o aval seguinte ou 60 min, inclusive `SUB`, despacho, rearme e trabalho intercalado. A fonte varre todos os projetos do Code. (`x_veraval_fonte.txt:6–11,18–47`, `app/docs/PROMPTS.md:3907`)

Em `[18:09, 19:48)`, as cinco linhas `COLHE-AUTO` somam **276 turnos**, dos quais **18 SUB**, e **1,208 pontos de `%COTA`**. O total das linhas da janela é **333 turnos e 1,659 pontos**, dando **72,8%** de cota. A linha iniciada às 19:48 segue por mais 19 min. O denominador dos **62%** citados no aval e a medição depois ficam [nao verificado]. (`x_veraval_antes.txt:1–11`, `x_aval.txt:1`)

## 6. Fatias de construção, em ordem

1. **Recibo, relógio e disparo** — `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/tests/test_acorda.sh`. RED: recorte termina após 180 s e o próximo abre uma vez, inclusive com duas passagens concorrentes. Mutantes: relógio pelo mtime original do plano e deduplicação sem o gatilho. (`bin/acorda.py:215–245`, `bin/rc_sem_colher.py:351–411`)
2. **Vez, falha e morte** — mesmos dois módulos e `bin/tests/test_rc_sem_colher.sh`. RED: `SEM_VAGA` preserva posição, `LIMITE` segue só na rota autorizada, morte sem rc aparece uma vez e lease viva segura o novo GO. Mutantes: tratar todo 75 como limite e exigir `r.rc` para reconhecer morte. (`bin/codex_pergunta.sh:463–476,697–710`, `bin/rc_sem_colher.py:630–650,735–763`)
3. **RED e laudo antes da inteira** — mesmos módulos e `bin/tests/test_acorda.sh`. RED: aceite com motivo divergente, laudo de outra chamada ou `rc=0` com bloqueio seguram a inteira. Controle verde avança, fila confirmada preserva destino, LAÇO segura construtor e finais voltam à sessão. Mutante: promover pelo zero sem conferir a prova. (`bin/acorda.py:81–105`, `bin/disjuntor.py:1580–1628`, `CLAUDE.md:212–218`, `app/docs/BACKLOG.md:2539`)
4. **Corte do envelope** — `bin/codex_pergunta.sh` e `bin/tests/test_codex_sonda.sh`, pelo rito pétreo acima. (`bin/codex_pergunta.sh:293–303,873–884`, `bin/tests/test_codex_sonda.sh:105–123`)

## 7. Fatia do corte

O `head -c 300000` fica **depois** de juntar sonda e anexos e raspar `SESSAO.md`, **antes** de montar o prompt. Afeta qualquer chamada com `--anexo` ou `--sonda` cujo envelope raspado exceda o teto, inclusive um verificador que receba laudo como anexo. Um corte pode partir UTF-8 e omitir a evidência no fim. Ocorrência concreta em produção [nao verificado]. (`bin/codex_pergunta.sh:873–884,904–912`)

**Cura mínima proposta:** conferir leitura e tamanho do envelope raspado. Até 300.000 bytes, entregar todos os bytes. Acima do teto, sair com rc 4 antes do CLI, informar tamanho total e identificar os insumos por nome e tamanho, preservando a raspagem. **RED:** executor falso recebe a sentinela final com 299.999 e 300.000 bytes e fica sem chamada com 300.001, inclusive com UTF-8 na borda. **Mutante:** restaurar o `head` silencioso. A ficha proposta para o BACKLOG é **ESMERIL-DA-FABRICA — corte silencioso do envelope, `bin/codex_pergunta.sh:884`**. O registro anterior de espera era só registro e conduta de dividir anexos. (`bin/codex_pergunta.sh:873–884`, `bin/tests/test_codex_sonda.sh:105–123`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`)

Leitura apenas. Uma contagem percorreu 134 linhas de `bin/rc_sem_colher.py:279–412` antes da leitura em duas janelas, e uma janela auxiliar de `bin/disjuntor.py:3991–4120` passou dez linhas do alvo.

## 16/12 20:16 · sessao f54cbeb46742 · - · - · origem=Ronald (tmux)

- A porta arma a volta, faz o commit por caminho com hooks e publica o SHA em `PROXIMO.md`. O lançador publica `r.rc`. A ACORDA verifica `r.rc`, admite pelo titular, registra `SHA_PLANO` e `RESERVADO` antes de GO e `LANCADO` depois de receber PID. O juiz cala somente o verde com consumo demonstrado ou pendência fresca. (`bin/codex_pergunta.sh:95–106,570–638,1054–1066,1185–1194`, `bin/acorda.py:81–113,148–212,215–245`, `bin/rc_sem_colher.py:351–410`)
- A janela de 180 s começa no `mtime` do plano inteiro. Se o antecessor demora mais, a mesma guarda que deixa o rc acordar a sessão impede a ACORDA de lançar o elo tardio. O contrato deve renovar a pendência por elo sob a trava e preservar identidade, consumo e reserva por rc. O RED põe o rc verde após 180 s do plano. O mutante volta a usar a publicação inicial. (`bin/rc_sem_colher.py:351–369,399–410`, `bin/acorda.py:233–245`)
- O leitor destacado hoje descarta o RC do titular. Morte sem `r.rc` exige reconciliação fora do produtor com identidade da execução, lease e prova de pista quando houver. GO ambíguo vira divergência e conserva a reserva. Uma recusa de vaga comprovadamente anterior ao GO aguarda nova passagem. (`bin/acorda.py:195–212,239–245`, `bin/codex_admissao.py:24–31,295–306`, `bin/rc_sem_colher.py:365–368`)
- A ACORDA só encadeia verificador de mão dupla. A ponta documenta outro caminho com `lanca.sh` que abre o verificador após o recorte. Conservar a distinção e preservar `RED-CERTO` com sessão conferindo o motivo e o mutante. B3 de fato recusa merge, com uma reprovação final ou três verificações Codex procedentes. LACO exige mesmo arquivo com bloqueios sem queda ou mesmos testes vermelhos na inteira em duas voltas. (`bin/acorda.py:85–105`, `x_acorda_proximo.md:36`, `.claude/skills/codex-e-agentes/SKILL.md:22–24`, `bin/disjuntor.py:151–152,1864–1870,4255–4277`, `CLAUDE.md:212–217`)
- Uma resposta Codex com execução rc 0 pode trazer bloqueios ou fila. Usar a primeira linha estruturada e provar `.id`, SHA e chamada. Preservar conferência dos achados e triagem pelo disjuntor. Itens só de fila podem seguir até o próximo limite humano previsto, com os itens preservados para conferência antes de aprovar o pouso. (`.claude/skills/codex-e-agentes/SKILL.md:61–70`, `.claude/skills/cura-e-selos/SKILL.md:42–57`, `bin/disjuntor.py:1580–1632`)
- O cron da ACORDA é de minuto. O despertador do host roda a cada cinco minutos e a cópia atribui a ele `RETOMA-VAGA`. `COLHE-AUTO` inclui colher, despachar pela ordem e rearmar a espera. A emissão e os predicados exatos do script externo ficam [nao verificado]. (`app/config/crons.py:341–347`, `app/docs/PROMPTS.md:3795,3896,3899,3907`)

## 16/12 20:15 · sessao fb60c3cedcfd · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a medida e o rito no aval, reconferir e seguir a fila | onde: CLAUDE.md:221

### Divergências

1. **“Divergência volta ao chat.”** Pela PARADA 3, divergência respondida pela lei escrita se corrige e se registra no RELATO. O chat recebe lacuna real de lei, com candidatas lidas, duas opções e seus custos. Pela PARADA 1, `lei:` e `PAREI: !` estacionam a obra, e a fila independente segue. **Opção simples:** aplicar a lei escrita e, quando exigível, reconferir o aval corrigido pelo wrapper e gravar o recibo existente. `x_aval.txt:1`, `CLAUDE.md:187–188`, `CLAUDE.md:193–225`, `app/docs/LEIS.md:140`

2. **“A sessão só acorda em lei, laço, divergência ou pouso.”** A lista literal deixa de fora devoluções da espera única, como `RC SEM PRÓXIMA` e `OBRA OCIOSA`, e decisões previstas no contrato v2, como o aceite de RED-CERTO, a triagem do laudo e a passagem ao opus final. O laço também tem gatilho escrito e exige que o Code confira a decisão antes de novo construtor. **Opção simples:** automatizar o avanço dos passos mecânicos já armados e manter as devoluções do juiz atual e os aceites da sessão. A gravação automática de `colhido` no RELATO é a F2, que segue congelada. `x_aval.txt:1`, `CLAUDE.md:212–221`, `CLAUDE.md:248–267`, `app/docs/BACKLOG.md:2539`, `app/docs/PROMPTS.md:3493,3546`

3. **“A colheita é 62% do gasto.”** De 18:09 até a fronteira de 19:48, as linhas `COLHE-AUTO` somam **1,208 ponto percentual de cota estimada**, de **1,659** no intervalo, ou **72,8%**. Incluir a linha que começa às 19:48 soma trabalho posterior à fronteira e dá **60,8%** (`1,208 ÷ 1,986`). A fonte atribui todo o trabalho da janela à mensagem que a abriu. **Opção simples:** escrever “276 turnos e 1,208 p.p. nas janelas abertas por `COLHE-AUTO`”. O custo isolado da colheita fica [nao verificado]. `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`

4. **O `Pronto` fica só no antes/depois do veraval.** A skill exige o primeiro efeito real em produção, com arquivo e hora no RELATO. **Opção simples:** manter `TURNOS/%COTA` como medida de custo e exigir também um `LANCADO` de volta real na trilha da ACORDA. `x_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`

### O que cabe na porta atual

- **`--encadeia` arma a volta.** Só aceita construtor com `--construtor`. Exige RED primeiro, aceita depois `mutantes`, `inteira` e `verificador`, e confere lançadores e ausência de `r.rc` antigo. No GO escreve `PROXIMO.md` como `construindo`. Com rc 0, resposta nova e inventário aceito, a porta faz o commit por caminho e arma o plano com o SHA. Se o commit ou a armação falhar, emite `NAO armou`. `bin/codex_pergunta.sh:145–146,570–638,1054–1066,1123–1139,1185–1194`
- **A ACORDA dispara a etapa armada.** Lê `PROXIMO.md` e o `r.rc` do lançador. Para avançar depois da primeira etapa, exige zero, lançamento anterior na trilha e tipo mecânico. Para `verificador`, consulta o juiz de mão única existente. Usa o titular e o portão de admissão atuais e registra `RESERVADO` e `LANCADO`. O juiz da espera já trata como colhido o zero consumido ou pendente dentro do teto de 180 s. Cabe orquestrar essa parte com o protocolo existente. O despacho geral de construtor por vaga e ordem é uma frente já registrada, com pré-requisitos próprios. `bin/acorda.py:44–105,116–131,147–180,215–245`, `bin/rc_sem_colher.py:351–369,386–410`, `app/docs/BACKLOG.md:2008,2539`
- **Estender `bin/codex_pergunta.sh` é tocar a pétrea.** A lei dá essa classificação e o rito. A expressão “trocar o wrapper” do aval fica sem definição na lei lida. Para obra de pétrea aberta depois do corte das 09:50, o Codex constrói a parte que lhe foi entregue após o pouso da mudança habilitadora do wrapper/disjuntor. Nesta cópia, o inventário ainda recusa o próprio wrapper. Todo diff pétreo é mão única, com opus final completo e `APROVA-DIFF` antes do merge. O pouso da ACORDA é a dependência da 3b, e a habilitação da pétrea é a dependência de um eventual construtor Codex para esse diff. `x_aval.txt:1`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `bin/codex_pergunta.sh:293–302,355–357,1123–1139`, `.claude/skills/codex-e-agentes/SKILL.md:25–38`

O mapa e o contrato em leitura, a prioridade da PAR, o limite de escopo e a construção depois do pouso da ACORDA são compatíveis com a fila. MENOS-E-MAIS pede conferir antes de construir o que a porta já resolve. Para abrir construtor, mão única exige o dossiê completo. Se houver mudança no wrapper, o contrato de instrumento tem cinco linhas no RELATO e vai uma vez ao Codex pelo wrapper. O pouso do instrumento é próprio, com merge e deploy no mesmo ato. `x_aval.txt:1`, `CLAUDE.md:175–180,233–238`, `app/docs/BACKLOG.md:2006,2539`, `.claude/skills/codex-e-agentes/SKILL.md:16–21`, `.claude/skills/fila-e-dossie/SKILL.md:16–36`, `app/docs/PISTA.md:173–179`, `app/docs/CORTES.md:397`, `app/docs/LEIS.md:133–135`

### Conta e corte dos anexos

As cinco linhas `COLHE-AUTO`, em **turnos / %COTA**, são **18:09** `1 / 0,006`, **18:20** `4 / 0,023`, **18:35** `97 / 0,424`, **19:00** `17 / 0,096` e **19:01** `157 / 0,659`. São 276 de 333 turnos no recorte, com 18 marcados `SUB`. A fonte deduplica mensagens de assistente com `usage`, conta subagentes na mesma janela e soma tokens ponderados, dividindo por 4,1 milhões por padrão. A janela começa no aval e termina antes do seguinte, com teto de 60 minutos. A economia “zero” da troca congelada e a economia futura da 3b ficam [nao verificado]. `x_aval.txt:1`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:6–11,17–47`

O corte fica em **`bin/codex_pergunta.sh:884`**. `head -c 300000` limita o conjunto da sonda e dos anexos **depois da raspagem**, sem aviso de truncamento nem rc próprio. O `rc 4` da linha anterior é da falha de raspagem. O prompt recebe o arquivo já cortado. O BACKLOG já tem `ANEXO-CORTADO`, só registrado, sem construtor nem data. Cabe referenciá-lo na linha da ESMERIL, mantendo a conduta de somar e dividir os anexos. Na cópia, o nome ESMERIL-DA-FABRICA aparece na linha de outra fatia. O `grep` das 20:10 e a identidade Git da cópia ficam [nao verificado]. `bin/codex_pergunta.sh:873–884,909–911`, `app/docs/BACKLOG.md:3332,3351`, `app/docs/PROMPTS.md:3914–3915`

## 16/12 20:15 · sessao c6b79dd72713 · - · - · origem=Ronald (tmux)

- `rito.py` valida e imprime o comando de abertura, delega a colheita ao escritor existente e manda a sessão executar o próximo. Sua espera roda a `ESPERA_UNICA` e devolve a ação à sessão. `bin/rito.py:41-47,50-83,94-101,115-125`
- A sessão confere os achados do verificador, registra classe, motivo e destino. B3 recebe só procedimento confirmado por chamada, com `.id`, SHA e trava compartilhada. O limiar é uma reprovação final ou três voltas Codex procedentes. Fila e improcedência entram como `descartado`. `.claude/skills/cura-e-selos/SKILL.md:35-57`, `bin/disjuntor.py:151-154,1580-1628,1854-1875`
- LACO compara arquivo de `onde:` e contagem em dois verificadores, ou os mesmos testes vermelhos na inteira de duas voltas. Sem prova não dispara. Quando dispara, segura o construtor até a sessão conferir e aplicar a decisão do Codex leitura. `CLAUDE.md:212-225` [nao verificado]
- RED-CERTO exige conferência do motivo e do mutante pela sessão. Toda alteração pétrea exige mão única, opus final completo e `APROVA-DIFF` no diff do pouso. Para obra pós-0950, a guarda da cópia ainda depende de pousar a mudança do wrapper/disjuntor/selo antes de aceitar o diff no Codex. `.claude/skills/codex-e-agentes/SKILL.md:21-36`, `CLAUDE.md:293-307`, `bin/disjuntor.py:2464-2475,2549-2578`
- Um run por banco continua pelas portas existentes. A volta intermediária devolve `1` para vermelho, `75` para sem vez, `3` quando a suíte não rodou, e escreve `.log`, `.porque`, `.fim`. A inteira de pouso roda pela própria cópia e a prova vincula job e SHA. `CLAUDE.md:171-174`, `bin/volta_intermediaria.sh:63-106`, `bin/suite.sh:863-896`, `.claude/skills/suite-e-pistas/SKILL.md:15-25,46`
- `COLHE-AUTO` pede colher, despachar vagas na ordem e rearmar espera. `RETOMA-VAGA` aparece oferecendo vaga e acionando despacho; o despertador externo aparece no registro, a implementação viva fica [nao verificado]. `app/docs/PROMPTS.md:3795,3896,3899,3907`, `app/docs/BACKLOG.md:2169,2465`
- Para o corte, o `rc 4` e a listagem de nomes/tamanhos são proposta mínima fundamentada na tentativa anterior, substituída por só registrar e dividir. O aval enviado reinscreve o achado na ESMERIL. `bin/codex_pergunta.sh:873-884`, `app/docs/PROMPTS.md:3914-3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`
- As cinco linhas `COLHE-AUTO` visíveis antes de 19:48 somam 276 turnos, dos quais 18 sub, e 1.208 pontos de `%COTA`; a janela visível semiaberta soma 333 turnos e 1.659 pontos. O denominador dos 62% do aval fica [nao verificado]. `x_veraval_antes.txt:2-10`, `x_veraval_fonte.txt:38-47`
- Uma janela auxiliar de `disjuntor.py:3991-4120` passou do alvo por dez linhas. Leitura apenas. [nao verificado]

## 16/12 20:15 · sessao 5e241ff054df · - · - · origem=Ronald (tmux)

- A sessão colhe com `rito.py colheita`, que usa `colher_rc.colher`, lê o rc do produtor e devolve `proximo=executar-proximo`. O escritor valida a marca V6 por obra, caminho e mtime, toma `lanca.lock` e publica `PROXIMO.md` antes da marca no RELATO. A abertura do rito só imprime o comando. A espera só grava a prova e devolve `proximo=colher`. (`bin/rito.py:41-83`, `bin/rito.py:94-101`, `bin/colher_rc.py:86-134`, `bin/colher_rc.py:137-168`)
- A espera pergunta ao juiz no começo e volta a perguntar a cada 5 s quando há `.rc` recente. Juiz 3 significa pendência. Juiz 1 é defeito. O teto de 300 s encerra a espera com sucesso de transporte. O rc verde consumido ou com plano fresco elegível fica fora. Falta de `r.rc` pode deixar a trava pendurada, pois o ramo exige arquivo existente. OCIOSA só protege a cabeça da raia elegível após 600 s. (`bin/disjuntor.py:3918-3932`, `bin/rc_sem_colher.py:383-411`, `bin/rc_sem_colher.py:630-675`, `bin/rc_sem_colher.py:799-825`, `bin/rc_sem_colher.py:892-926`, `app/docs/BACKLOG.md:1526`)
- Stop valida prova no RELATO e `ESPERANDO`, aplica B4/orçamento, respeita estacionadas e só avisa por borda da fila. B3 bloqueia o merge. (`bin/hook_stop_fila1.py:1842-1928`, `bin/hook_stop_fila1.py:1931-1971`)
- COLHE-AUTO é recebido como aval de colher tudo, despachar pela ORDEM VIVA e rearmar a espera. RETOMA-VAGA vem documentado como despertador e deu despacho de construtor. O cron histórico do host aponta para `/home/ronald/despertador/acorda_code.sh`, fora da cópia. Código literal de emissão e condições exatas [nao verificado]. (`app/docs/PROMPTS.md:3795`, `app/docs/PROMPTS.md:3896`, `app/docs/PROMPTS.md:3899`, `app/docs/PROMPTS.md:3907`, `app/docs/RELATO.md:2493`, `app/docs/RELATO.md:9129`)
- A sessão continua dona do motivo certo do RED, da confirmação de todo achado, da triagem B3 e da aplicação da decisão de LAÇO. A 3b pode consumir aceite já conferido e vinculado ao resultado. Sem prova, devolve divergência. O LAÇO requer mesmo arquivo `onde:` e contagem sem queda ou os mesmos testes vermelhos na inteira por duas voltas. Sem prova, fica suspenso e nenhum construtor abre durante o LAÇO confirmado. (`app/docs/BACKLOG.md:2539`, `.claude/skills/cura-e-selos/SKILL.md:41-50`, `CLAUDE.md:211-220`)
- As cinco linhas COLHE-AUTO anteriores à linha 19:48 somam 276 TURNOS, 18 SUB e 1,208 %COTA. Frente a 1,659 %COTA da janela semiaberta, são 72,8%. A linha iniciada às 19:48 acrescenta 0,327 e avança 19 minutos, o que dá 60,8% se incluída. Os 62% do aval ficam [nao verificado] com o recorte fornecido. A fonte agrega todo uso de assistente, inclusive SUB, até o próximo aval ou o teto de 60 min. (`x_veraval_antes.txt:1-11`, `x_veraval_fonte.txt:18-43`, `x_aval.txt:1`)

_3387 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
