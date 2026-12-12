# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 21:08** · publicado em **11/12/2026 21:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 21:08 · sessao bbb6be9bf48f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A guarda de `cartorio.py:1636` faz parte da regra de rejulgamento quando o previsto é zero. Corrigi os dois ambientes sem banco para carregar o mesmo leitor de horizonte que o ramo `nunca_bateu` usa em `:1468`. [Guarda do Cartório](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1636) · [Outro chamador](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1468) · [Cura dos ambientes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:7)

As duas falhas de 13h59 vinham do carimbo anterior. A reescrita gravava 14h00, mas o `NameError` interrompia a lavra antes do novo carimbo. Os relógios fixos já coincidiam, e a prova de ordem passou nos dois casos de vínculo. [Diagnóstico](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:15) [nao verificado]

**293 testes em memória passaram com zero falhas e zero erros.** Contra a base verde de 11 testes, os três mutantes reconstruídos morreram por asserção. O DIFF restrito aos dias com minutos falhou em 4, o Cartório exigindo previsto positivo falhou em 1 e o P13 escolhendo a primeira PK da janela civil falhou em 3. [Medição e diffs](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:17) [nao verificado]

O recorte CI de 301 testes fica **[nao verificado]**. A execução parou na importação de `django.core`, e as oito provas do selo de origem dependem de banco. [Relato e mensagem de commit](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1) [nao verificado]

## 11/12 21:07 · sessao faedd7361dfa · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: registrar 1 OBRA, 8 SAIDAS-SIMPLES e 1 NAO-ACONTECE no recorte medido | onde: CLAUDE.md:220

```tsv
id	colabs_10	colabs_11	dias	dinheiro_exportado_errado	veredito(OBRA|SAIDA-SIMPLES|NAO-ACONTECE|SONDA-FALHOU)	saida_simples_ou_motivo	prova(arquivo:linha ou bloco)
CARIMBO-QUE-A-CELULA-DESMENTE	0	1	1	nao-medido	SAIDA-SIMPLES	O julgamento já desfaz carimbo sem lastro em disputa aberta. Lista ao DP com o caso de 24/10 na comp. 11, ID [nao verificado].	x_sondas_t2.md, CARIMBO, laudo, linhas 10, 13, 19–21 da saída raspada; app/chamados/services/fabrica_da_celula.py:191; app/docs/BACKLOG.md:1802
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	1 na prévia	0 na c1, 1 alvo t1	30 registros DiaPago na c1, dias afetados [nao verificado]	nao-medido	SAIDA-SIMPLES	A porta já classifica os mensais que recebe. Lista ao DP com col30, ausente dos três conjuntos da prévia de 10, para conferir o mensal e o vínculo na origem.	x_c2_r.md e x_sondas_t2.md, bloco COL30; app/docs/BACKLOG.md:1829; app/folha/export.py:869
COL369-TRES-RESTANTES	1 triado	1 triado	8 datas triadas, 5+3	nao-medido	SAIDA-SIMPLES	O juiz já lê pelo marco e o cadastro barra vigência invertida. Lista ao DP com col369 e as 8 datas da triagem para conferir batida, lavratura e vínculo. O vínculo antigo exige !.	x_sondas_t2.md, bloco COL369; app/ponto/juiz_batida.py:217; app/escala/models.py:1051; app/docs/BACKLOG.md:1307
GRADE-09-PAUTA	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	SONDA-FALHOU	A leitura do devido em memória já existe. A t2 consultou 10/11 e deixou sem medida o ensaio da grade da 09 que alimentaria a Pauta DP.	x_sondas_t2.md, bloco GRADE-09-PAUTA; app/ponto/services/fechamento.py:650; app/docs/BACKLOG.md:1089
INTERMITENTE-K-FORA-DO-DNA	9 no cenário c1	8 no cenário c1	464 dias de sensibilidade	nao-medido	SAIDA-SIMPLES	A grade lê o k do template atual. Lista ao DP dos 9 distintos do cenário para conferir o cadastro do intervalo na origem. IDs individuais e efeito histórico do k [nao verificado].	x_c2_r.md e x_sondas_t2.md, bloco INTERMITENTE-K-FORA-DO-DNA; app/escala/utils.py:1483; app/docs/BACKLOG.md:1712
JANELA-DO-NOTURNO-CRAVADA	461 expostos no resumo, 462 na lista	480 expostos	[nao verificado]	nao-medido	SONDA-FALHOU	O motor aplica 22h–05h. A c2 contou 516 expostos distintos. Sem a faixa convencional vigente, o número de colabs e dias cujo adicional mudaria fica [nao verificado]. A origem é o cadastro da convenção e o cálculo exige !.	x_c2_r.md e x_sondas_t2.md, bloco JANELA-DO-NOTURNO-CRAVADA; app/ponto/motor_calculo_v2.py:99; app/docs/RELATO.md:5693
JUIZ-DE-DONO-DO-DIA	1 em CADASTRO	1 em CADASTRO	5, 4+1	nao-medido	SAIDA-SIMPLES	A lista já lê o dono lavrado por dia. Lista ao DP com col476 e os 5 dias de CADASTRO. A t2 contou zero ESTRUTURA em ambas as competências.	x_sondas_t2.md, bloco JUIZ-DE-DONO-DO-DIA; app/escala/services/cadastro_realidade.py:1245; app/docs/CORTES.md:623
JV1-MERGE-FILA	0 alvos F2	0 alvos F2	0 no F2 medido	nao-medido	NAO-ACONTECE	O fechamento já carrega os feriados. A t2 encontrou as 7 empresas no corte 21 em cada mês, que cobre as pontas do F2. O zero vale para o recorte medido.	x_c2_r.md e x_sondas_t2.md, bloco JV1-MERGE-FILA; app/ponto/services/fechamento.py:802; app/ponto/services/fechamento.py:859; app/docs/BACKLOG.md:2774
O147	3 alvos, 1 com 8069 calculada	3 alvos, 2 com 8069 calculada	10 com 8069 calculada na c1, 2+8	nao-medido	SAIDA-SIMPLES	A 8069 já soma atraso e saída antecipada. Lista ao DP com col414, col418 e col438 para conferir a 8069 da 09 pela porta existente.	x_c2_r.md e x_sondas_t2.md, bloco O147; app/folha/export.py:463; app/docs/BACKLOG.md:1585
O179	0 em ESTRUTURA	1 em ESTRUTURA	2 em ESTRUTURA	nao-medido	SAIDA-SIMPLES	O pareador já mostra horas diante do mensal zerado. Lista ao DP com col696, dias 22 e 24/10 da comp. 11. A apuração diária é a origem e o efeito indireto nas rubricas está [nao verificado].	x_sondas_t2.md, bloco O179; app/ponto/turnos.py:757; app/folha/export.py:453; app/docs/BACKLOG.md:1618
O277	76 candidatos incertos	113 candidatos incertos	4 datas de triagem, dias afetados [nao verificado]	nao-medido	SONDA-FALHOU	A dobra ainda é derivada pelo ciclo. A t2 contou 127 distintos em SDF_OU_MES_MISTO. Atribuir a dobra ao SDF depende da classificação no cadastro da O275.	x_sondas_t2.md, bloco O277; app/ponto/motor_calculo_v2.py:3996; app/docs/BACKLOG.md:1745; app/docs/BACKLOG.md:1747
O294	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	SONDA-FALHOU	O vigia já detecta mudança por rubrica. O registro da 09 aponta 2 matrículas com divergência 0270→0243. A t2 condicionou a contagem de 10/11 ao vigente e parou sem acervo.	x_sondas_t2.md, bloco O294; app/folha/services/vigia_txt.py:120; app/docs/BACKLOG.md:1765
O54	4 candidatos E3 na c2	0 na triagem E3 da c2	5 candidatos na c2	nao-medido	SAIDA-SIMPLES	A porta já aponta espelho × DiaPago. Lista ao DP com os pares E3 documentados, col348 em 21/11 e col516 em 29/11. IDs dos quatro candidatos da c2 e correspondência entre os recortes [nao verificado].	x_c2_r.md e x_sondas_t2.md, bloco O54; app/folha/porta_export.py:113; app/docs/RELATO.md:696
RETIFICACAO-DA-10-8069-PRIMEIRO	10 triados	8 triados	20 dias-colab triados em 17 datas	nao-medido	OBRA	A soma da 8069 já existe. Dos 16 distintos triados, 12 em 15 dias-colab tiveram diferença motor × instrumento. Passa o corte. Cabe conferir o devido pela regra na origem da pontualidade e levar o efeito provado pela porta existente.	x_sondas_t2.md, RETIFICACAO, laudo, sonda_leitura:4–16 e 25–33; app/folha/export.py:400; app/ponto/motor_calculo_v2.py:2265; app/docs/BACKLOG.md:1852
```

O TXT ficou sem base de comparação nos recortes que retornaram `SEM_VIGENTE … sem_acervo` e `txt_pk=nenhum`. Nas saídas simples, a conferência do entregue fica com o DP pela Pauta DP, conforme DINHEIRO/ESPELHO-ONLINE. (x_sondas_t2.md, blocos COL30, GRADE-09-PAUTA e O294; app/folha/export.py:693; app/docs/LEIS.md:125; app/docs/CORTES.md:663)

## 11/12 21:07 · sessao 078f83b77969 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Entreguei o [laudo f19](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) com o censo dos seis chamadores, a correção das fixtures e a mensagem de commit. [nao verificado]

- **Travas.** A aquisição de Empresa já mora no dono. As fixtures agora encerram o registro do ato de preparação antes de chamar a porta real. A evidência disponível aponta para as fixtures. Uma regressão nessas entradas em produção segue [nao verificado]. [Censo e decisão](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:5)
- **Permissão.** A fixture materializa `rbac_gerir_chamados` no tipo `colaboradores.setor` quando o cenário pede a concessão. [Correção](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/chamados/tests/test_competencia_paga_f7_fila.py:251)
- **Verificação.** Três patches históricos ainda aplicam. O mutante reconstruído remove a guarda da F17, e a testemunha em memória falhou em `EntregaNaoTravada not raised`. Onze patches históricos seguem [nao verificado]. [Mutantes](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:48)

O recorte parou antes de carregar os testes por falta de `django.core`. Zero erros e zero falhas seguem [nao verificado]. [Comando e bloqueio](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:32) [nao verificado]

## 11/12 21:05 · sessao a4e6efcafd3d · PAR-PELO-TURNO · construtor · origem=Code

O [r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) registra os oito casos pela regra, os commits que os derrubaram e a decisão de cada caso. [nao verificado]

- **Feriado:** corrigi cinco gabaritos pela L-031/L-032. Com flag falsa e sem pausa cadastrada, o primeiro par vale 480 min de dobra e o vão de 5 h totaliza 13 h em 20/11. [test_ramo2_heranca_vao.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2_heranca_vao.py:113)
- **Pontualidade:** o dublê agora fornece os marcos do dia. As duas figuras voltam a apurar, respectivamente, 15 min de atraso e 15 min de saída antecipada pela F0 desta etapa. [test_horas_atraso.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_horas_atraso.py:14)
- **Vínculo:** o motor exige a identidade do colaborador antes de selecionar células para a ata e encaminha `celulas=` somente ao método do vínculo. [Pareamento](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:1004) · [Pontualidade](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:2367)

**Sonda local:** 28 testes passaram com dublês de Django e ORM. Os quatro mutantes falharam pelos motivos esperados: indenizar com flag falsa derrubou cinco casos, apagar a consulta aos marcos derrubou dois, retirar a guarda de identidade reintroduziu `ValueError`, e enviar `celulas=` ao template reintroduziu `TypeError`. [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:30) [nao verificado]

O recorte de 12 módulos parou no import de `django.core`. O [comando para o Code](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:45) está no laudo. Suíte Django, DIFF na sombra e Opus final [nao verificado]. O commit ficou pendente pela proibição expressa do despacho. [Entrega](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:41) [nao verificado]

```text
Encaminha células ao vínculo e ajusta as provas de pontualidade e feriado

Identifica o colaborador antes de selecionar as células da ata em
app/ponto/motor_calculo_v2.py:1004. Entrega células ao método do vínculo
em app/ponto/motor_calculo_v2.py:2367. Os testes declaram os marcos da
jornada e a dobra aplicável quando a flag de indenização é falsa.
app/ponto/tests/test_horas_atraso.py:14 e app/ponto/tests/test_ramo2_heranca_vao.py:117.

OBRA: PAR-PELO-TURNO
quem-mais-le: fechamento em app/ponto/services/fechamento.py:414 e app/ponto/services/fechamento.py:1214, espelho em app/ponto/services/espelho.py:1165
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:1004 e app/ponto/motor_calculo_v2.py:2367, testemunha=app/escala/models.py:1080 e app/escala/models.py:1109, RED=app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:80 e app/ponto/tests/test_horas_atraso.py:26 e app/ponto/tests/test_ramo2_heranca_vao.py:117, juizes novos=0, padrao=Characterization Test
```

## 11/12 21:02 · sessao fab3fc9c770b · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os pares históricos vinculados à entrega | onde: CLAUDE.md:222
RETIFICACAO-DA-10-8069-PRIMEIRO	10	8	16	20	nao-medido	OBRA	Triagem de 20 dias-colab em 17 datas. Motor e instrumento diferem em 15 dias-colab de 12 colabs distintos, acima do corte (CLAUDE.md:222, sonda_leitura:4–16 e 25–33, com o cabeçalho na linha 1). Vínculo à entrega e dinheiro exportado [nao verificado] (sonda_leitura:17, 34 e 41–46).

## 11/12 21:02 · sessao 796d216cea8b · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A c69 corrige dois gabaritos e uma regressão na porta da célula. O diff e a mensagem de commit proposta estão na cópia. [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:1) [nao verificado]

O savepoint cobre os eventos selecionados do mesmo colaborador, alias e schema, inclusive de dias distintos. O item 5 da decisão 1840 exige que a primeira falha reverta os efeitos dessa unidade e deixe seus eventos pendentes, com diagnóstico e uma tentativa. [app/chamados/reconciliador.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/chamados/reconciliador.py:1807)

- **(a) Gabarito.** A primeira absolvição retratou uma vez. O zero do anexo veio no terceiro consumo, após o teste apagar os eventos posteriores. O teste agora preserva a prova de idempotência e emite um despertar da foto vigente para o chamado recolocado em análise. [app/ponto/tests/test_o_outbox_celula.py:163](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/tests/test_o_outbox_celula.py:163) [nao verificado]
- **(b) Gabarito.** A falha do primeiro chamado reverte a unidade que inclui o segundo dia. O teste exige zero retratações computadas, os dois eventos pendentes com uma tentativa e os dois chamados resolvidos na rodada seguinte. [app/ponto/tests/test_o_outbox_celula.py:213](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/tests/test_o_outbox_celula.py:213) [nao verificado]
- **(c) Produção.** O save parcial podia publicar o hash de uma instância desatualizada e fazer a fila pular a absolvição de B. A porta relê a célula no mesmo `atomic`, antes do INSERT. Isso acrescenta uma leitura por publicação nesse caminho. [app/ponto/portas/celula.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/ponto/portas/celula.py:1325)

**Verificação.** Passaram 98 testes do recorte em memória e os três cenários da sonda adicional. O **M13** remove a releitura e restaura a publicação da foto desatualizada. Em memória, voltou a produzir hashes divergentes e zero retratações. O selo ORM é `test_falha_de_um_colab_nao_trava_o_resto`. Os M01–M12 seguem aplicáveis pela leitura das fronteiras. M07–M09, M11 e M12 foram reprovados novamente em memória. [M13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/mutantes_c69/M13-publica-foto-da-instancia-parcial.patch:4) · [app/r.md:21](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:21) [nao verificado]

Os módulos ORM pararam no import do Django. O recorte ORM da c69, o teto de consultas e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [app/r.md:26](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-175059/app/r.md:26)

## 11/12 21:01 · sessao d9d2bdfe6a38 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs distintos e dias atribuíveis à O54 e conferir os TXT já entregues nas duas competências | onde: CLAUDE.md:222
O54	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	INCONCLUSIVO	app/docs/GRADE-MESTRA.md:73 identifica O54 como ESPELHO-VERDADE na grade pelo escopo registrado no BACKLOG (app/docs/BACKLOG.md:1508). O comentário de O54.py:1 está [nao verificado]. A saída anexada, linhas 3 a 31, registra `SEM_VIGENTE … sem_acervo` e `txt_pk=nenhum`, com atribuição e totais [nao verificado]. A consulta do TXT vigente exclui registros invalidados (app/folha/export.py:696).

## 11/12 21:00 · sessao 8e1aff1cc9b4 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter O294.py, medir 10/11 e conferir o TXT exportado da 09 | onde: CLAUDE.md:222
O294	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	VIGIA-TXT-09-EMP4 consta em app/docs/BACKLOG.md:1765. Comentário da primeira linha de O294.py [nao verificado]. A saída fornecida traz `SEM_VIGENTE 4 10 sem_acervo` e `SEM_VIGENTE 4 11 sem_acervo`, com `txt_pk=nenhum` nos dois totais. Sem TXT vigente, falta a base da comparação em 10/11 (app/folha/export.py:772). O BACKLOG registra divergência de rubrica na 09 (app/docs/BACKLOG.md:1765). Dinheiro exportado errado [nao verificado].

## 11/12 21:00 · sessao 279cce06e117 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: conferir o corte B e encaminhar a escala 157 ao DP | onde: app/escala/models.py:590

**DECIDIDO PELA LEI CLAUDE.md:162 — B) Reduzir o escopo imediato ao aviso simples na lista única do DP. | contestavel** A trava e a certificação da lista completa ficam condicionadas à fonte SDF da O275 e à leitura correta do intervalo do dia. O corte 1615 mantém as duas entregas como destino da obra. O aviso imediato cobre a 157, indicada no próprio aval. `CLAUDE.md:162–167`, `app/docs/BACKLOG.md:238–246`, `x_aval_1615.txt:1`.

O item (c) disparou. O `onde` ficou em `app/escala/models.py` e a contagem ficou em **5 → 5**. Os 80 testes, os dez mutantes do recorte e os 19.961 testes da inteira são resultados reportados da c16. O laudo posterior registra um mutante adicional sobrevivente. Os cinco bloqueios seguem abertos até nova prova. `CLAUDE.md:198–208`, `x_laudo_c15.md:1`, `x_verif_c16_r.md:1`, `x_verif_c16_r.md:29`, `x_recorte_c16.txt:1–12`.

### Decisão por bloqueio

- **B1 — SDF e duração omitida.** A isenção SDF é literal. O portador já decidido é `TipoEscala.feriado_e_dia_trabalho`, da **O275**, que está com pouso retido no BACKLOG. O campo da O275 está ausente no `TipoEscala` desta cópia. O campo disponível `EscalaColaborador.trabalha_em_feriado` pertence ao **vínculo**, tem default `True` e serve à decisão de folga em feriado. A validação deve ler o portador da O275 quando disponível e `TipoEscala.intervalo_indenizavel` para a outra exceção. Nome, ciclo e dias da semana ficam fora da decisão de SDF. `x_aval_1615.txt:1`, `app/docs/BACKLOG.md:238–246`, `app/docs/BACKLOG.md:1745–1747`, `app/escala/models.py:24`, `app/escala/models.py:106–110`, `app/escala/models.py:896–899`, `app/escala/models.py:1400–1406`, `app/docs/LEIS.md:79`.
- **B1 — O default de 60 é escape na criação sem declaração.** O wizard informa que vazio significa ausência de pausa descontada, mas a porta deixa o campo no default quando recebe vazio. Para a trava, uma criação longa, sem janela, duração informada ou isenção, deve recusar com o motivo. Duração explícita de 60 pode cumprir o piso. Para o legado, leia o valor gravado. A origem de um `60` já persistido é [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:94–99`, `app/escala/services/cadastro_tipo.py:240–248`, `app/escala/models.py:109–110`, `app/docs/LEIS.md:136`, `x_aval_1615.txt:1`.
- **B2 — O cadastro é a autoridade.** A L-032 aponta `ponto/juiz_batida.py::intervalo_cadastrado` como leitor único dos minutos declarados. `TipoEscala.marcos_do_dia` e `pausas_do_dia` dão os marcos e as janelas do dia, inclusive o override. A chamada direta a `intervalo_cadastrado(tipo, dia)` tem uma limitação comprovada na cópia: com uma única janela de override de 30 min e uma janela escalar de 60, devolve **60**. Também devolve 60 para dois pares idênticos de 30. A trava precisa provar a leitura do dia antes de usar esse número. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:80`, `app/core/juizes.py:1214–1218`, `app/escala/models.py:281–308`, `app/escala/models.py:326–345`, `app/ponto/juiz_batida.py:153–180`.
- **B2 — Destino pela L-099.** Pausa duplicada ou fora do turno é **CADASTRO**, com aviso ao DP. A c16 dar quitação de 60 nesses casos é **ESTRUTURA da própria trava** e segue bloqueando sua volta. A guarda geral de geometria pertence à família **O87**, que nesta cópia só verifica o primeiro par escalar. A ampliação dessa guarda sai da c16 e fica como complemento da O87. `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:1553`, `app/escala/models.py:620–665`, `x_verif_c16_r.md:8`.
- **B3/B4 — Vigência e legado.** A pergunta da lista é «o vínculo cobre hoje?». A autoridade é `vinculo_cobre_a_data`, com `q_vinculo_cobre_a_data` para a consulta. Liste uma vez cada tipo com vínculo que cubra a data. Assim, a geradora inativa sem fim fica fora, o sucessor vigente entra, e o encerrado com fim que ainda cobre o dia continua elegível. `vinculo_do_dia` serve à pergunta de quem responde pela célula do dia. Para `dias_trabalho_semana='0,1,'`, a própria lista deve avisar que o cadastro semanal precisa de correção e continuar exibindo os demais tipos. O dado malformado é **CADASTRO** e a queda da lista é **ESTRUTURA da c16**. `app/docs/CORTES.md:435`, `app/docs/CORTES.md:438`, `app/escala/alimentacao.py:213–237`, `app/escala/alimentacao.py:281–298`, `app/escala/models.py:830–834`, `app/docs/LEIS.md:122`, `x_verif_c16_r.md:14–15`.
- **B5 — Reverter cabe no aval.** Saem a rederivação do modo em `clean()`, a promoção para `fixo` com só o segundo par e os caminhos paralelos `para_cadastro`. Vale a derivação anterior em `save()`: primeiro par completo ou janela completa no mapa diário dá `fixo`. Só o segundo par mantém `duracao`. O laudo mostrou a consequência da promoção: `intervalo_livre` mudou e a ata passou de 60 para zero no caso ensaiado. `x_aval_1615.txt:1`, `x_diff_base_c16.patch:1`, `x_verif_c16_r.md:23`, `app/escala/models.py:243–250`, `app/escala/models.py:790–798`, `app/ponto/juiz_batida.py:399–419`.

**A lacuna da cópia é de implementação.** A L-031 só identifica a indenização. O BACKLOG da O275/O277 identifica o portador do SDF, com pouso retido. A L-032 identifica o leitor do intervalo, cujo ramo de janela única ainda pode ler o escalar no lugar do override. A L-099 decide o dono dos dados ruins. Há duas saídas: entregar agora o aviso nominal ao DP, com o custo de conferência manual e cobertura limitada ao caso conhecido, ou segurar a entrega conjunta até ter a fonte SDF e provar a leitura do dia, com o custo de atrasar o aviso. A decisão é pela primeira. `app/docs/LEIS.md:79–80`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:138`, `app/docs/BACKLOG.md:238–246`, `app/ponto/juiz_batida.py:153–180`, `CLAUDE.md:162–167`.

### Contrato do recorte B

1. **Agora:** aviso simples na lista única de Pendências de Cadastro do DP para a escala **157**, indicada no aval. O laudo relata **720 min de jornada e 0 min de pausa**. Aparição na tela real, isenções da 157 e incidência em outras escalas [nao verificado]. `x_aval_1615.txt:1`, `x_verif_c16_r.md:12`, `app/relatorios/views_pend.py:75–85`.
2. **Lista:** uma linha por tipo vigente. Geradora inativa sem fim fora, sucessor vigente dentro, dois vínculos do mesmo tipo geram uma linha. Legado `0,1,` recebe aviso de cadastro e a 157 continua visível. `app/docs/CORTES.md:438`, `app/escala/alimentacao.py:213–237`, `x_verif_c16_r.md:12–15`.
3. **Volta da trava:** fonte SDF da O275 disponível. Em jornada líquida maior que 360 min, provar recusa com motivo para 0, 30 e 59 min sem isenção, inclusive criação omissa e override com duração explícita de 30. Provar aceite com 60 min, com indenização e com SDF. Preservar a regra anterior para jornadas de até 6 h. `x_aval_1615.txt:1`, `app/docs/BACKLOG.md:238–246`, `app/escala/models.py:6–21`, `x_verif_c16_r.md:29–36`.
4. **Controles:** duas pausas válidas de 30 cumprem 60. Duas idênticas de 30 e uma janela fora do turno jamais atestam 60 válidos. Só o segundo par conserva o modo e o resultado anterior dos leitores. A regra fica como primeira linha do contrato da ABRANGÊNCIA. Saem pautas, fábrica e mudanças no cálculo. `x_verif_c16_r.md:8`, `x_verif_c16_r.md:23`, `app/docs/BACKLOG.md:1553`, `app/escala/models.py:790–798`, `x_aval_1615.txt:1`.
5. **Pronto:** aviso nominal entregue ao DP para o recorte imediato. A trava e a lista completa só fecham com os casos acima provados, incluindo a morte **por asserção** do mutante que aceita 30 min no override, e a verificação do delta antes de nova construção. `CLAUDE.md:22–23`, `CLAUDE.md:198–208`, `x_verif_c16_r.md:29–36`.

## 11/12 20:59 · sessao 53d38dc7c80f · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter IDs distintos e dias com divergência e conferir os TXT de 10 e 11 | onde: CLAUDE.md:222
O277	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	app/docs/BACKLOG.md:1747 identifica SDF-FERIADO-SEM-DOBRA. Na saída fornecida, `SDF_OU_MES_MISTO` lista 76 candidatos em 10, 113 em 11 e 127 distintos no conjunto, em 4 datas de triagem. Os `TOTAL O277` trazem `colabs_divergentes=[nao verificado]`, `divergencia=[nao verificado]` e `txt_pk=nenhum`. Impacto efetivo e dinheiro exportado errado seguem [nao verificado].

## 11/12 20:57 · sessao cb2217da78eb · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir as rubricas do col696 no TXT entregue da comp 11 | onde: app/folha/export.py:836
O179	0	1	1	2	nao-medido	OBRA	app/docs/GRADE-MESTRA.md:82 identifica O179, cabeçalho do script [nao verificado]. Dado raspado `ESTRUTURA_COM_PAREAMENTO` indica 0 colabs na comp 10 e 1 na 11 (col696, 22 e 24/10). O total de `PAREADO` é 3 colabs em 5 dias, incluindo CADASTRO e BATIDA (app/docs/LEIS.md:122). O total de horas trabalhadas não sai como rubrica (app/folha/export.py:453-475). Efeito indireto [nao verificado]. A ausência de dinheiro errado já exportado é condição para SAIDA-SIMPLES (CLAUDE.md:222-224).

## 11/12 20:56 · sessao 7989867e8aa7 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir em leitura os colabs e dias afetados e conferir os valores no TXT exportado da 09 | onde: app/docs/BACKLOG.md:1585
O147	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	Em 10 e 11, o dado raspado registra `SEM_VIGENTE ... sem_acervo` e `txt_pk=nenhum`. Contagem, dias e dinheiro exportado errado seguem [nao verificado]. O147 trata da competência 09 e consta como PARADA (app/docs/BACKLOG.md:1585, app/docs/GRADE-MESTRA.md:214). Impacto financeiro em 09 [nao verificado] (app/docs/RELATO-ARQUIVO.md:29394). Corte em CLAUDE.md:222. Cabeçalho de O147.py [nao verificado].

## 11/12 20:56 · sessao 20757a2d5ebc · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias do F2 e conferir os valores exportados em 10 e 11 | onde: app/docs/BACKLOG.md:2774
JV1-MERGE-FILA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	Saída raspada: 7 empresas com corte 21 em cada competência e `sem_acervo`. O 21 é o dia de corte e o 7 conta empresas (app/ponto/services/fechamento.py:802). O `NAO-EXPORTA` cobre F1, F3 e F4 (app/docs/RELATO-ARQUIVO.md:47838). Colabs distintos, dias afetados e dinheiro errado exportado no F2 [nao verificado]. OBRA pelo corte da pergunta 2, com os dois requisitos de SAIDA-SIMPLES pendentes de comprovação (CLAUDE.md:222).

## 11/12 20:55 · sessao e6c338a2114e · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: encaminhar os 5 dias de cadastro ao DP | onde: CLAUDE.md:222
JUIZ-DE-DONO-DO-DIA	1	1	1	5	nao	SAIDA-SIMPLES	Saída raspada: o ID 476 aparece em 4 dias de CADASTRO na competência 10 e em 1 na 11. ESTRUTURA soma 0 nas duas. A sonda informa NAO-EXPORTA para a classificação (app/docs/RELATO.md:5728). O efeito de eventual correção cadastral na folha e o comentário inicial do script ficam [nao verificado]. Corte em CLAUDE.md:222.

## 11/12 20:54 · sessao fb9f243ef69d · CUSTO-DE-COORDENACAO · leitura · origem=Code

RESUMO: achado | proximo: recuperar os pacotes originais e confirmar a sobra da fila | onde: x_laudo_1955.md:1

### 1. Delta 2050 × 1955

- DECIDIDO PELA LEI `CLAUDE.md:180–198,205–215`: o 2050 acrescenta `gpt-6.3-astra medium` a (2) e (3), com um ping antes de cada braço. As decisões do 1955 sobre fila, vagas, via e escopo continuam aplicáveis. `x_aval.txt:2`, `x_laudo_1955.md:5–19,30–35` | contestavel
- DECIDIDO PELA LEI `app/docs/BACKLOG.md:8–9,1996`, `.claude/skills/fila-e-dossie/SKILL.md:16–35`: (1) e depois (3) podem abrir antes do pouso, uma chamada total do canário por vez, conferindo a sobra a cada abertura. Comboio e CADEIA-DO-CONTRATO-20 despachável têm precedência. Fila e sobra atuais [nao verificado] | contestavel
- DECIDIDO PELA LEI `app/docs/LEIS.md:147`, `.claude/skills/codex-e-agentes/SKILL.md:16–20,38–51`: (2) abre após o pouso de PAR + INTERVALO + TOLERÂNCIA + FOLHA, em cópia isolada com admissão própria. O verificador segue `gpt-6.2-sol high`. Pouso dos quatro [nao verificado]. `x_aval.txt:2` | contestavel
- DECIDIDO PELA LEI `CLAUDE.md:162–167`, `.claude/skills/codex-e-agentes/SKILL.md:16–20,38–40`: wrapper intacto e shim no `PATH` do ensaio só para modelo e esforço. Script e ping ficam no experimento, sem mecanismo novo em produção e sem tocar `bin/codex_pergunta.sh`, `main` ou vagas. Se o ping falhar, o braço segue sem o 6.3. `app/docs/PROMPTS.md:1680–1681`, `x_aval.txt:2` | contestavel

### 2. Manifesto do CONFERENTE

O inventário tem **43 registros**, com os **cinco controles dentro dos 43**, e três pontos cegos com vínculo à chamada original pendente. Cada pasta aparece uma vez no TSV. Para fechar a deduplicação, casar `r.md.id` com `ini`/`fim` em `logs/codex/chamadas.log` por obra, papel, hash, PID e horário, usando o `thread_id` quando disponível. O `N` de chamadas distintas reproduzíveis fica **[nao verificado]**. (`x_laudo_1915.md:7–33,41–43`, `bin/codex_pergunta.sh:795–799,1170–1181`)

Os caminhos `…/q.md` seguem a convenção do repo aplicada às pastas do 1915. `app/docs/PROMPTS.md` indica onde procurar o literal, cuja entrada exata ainda precisa ser recuperada. As remissões a `x_censo_confere.txt`, `x_pontos_cegos.txt` e às coordenadas posteriores de `PROMPTS`/`RELATO` vêm do 1915. Para cada chamada, o Code precisa casar o aval, `q.md`, `r.md`, papel, hash e anexos efetivamente entregues, na ordem original e após a raspagem e o corte, com o ato que aceitou o veredito. (`app/docs/MODO-CHAT-CODEX.md:9–13,40–47`, `bin/disjuntor.py:3486–3497`, `bin/codex_pergunta.sh:872–884`, `x_laudo_1915.md:37–50`, `x_laudo_1955.md:25–26`)

```tsv
id	aval literal (caminho)	q.md da conferência original (caminho)	anexos	hash usado	gabarito (vermelho/verde e ponto)	fonte do gabarito [nao verificado]
AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745	app/docs/PROMPTS.md [nao verificado]	logs/avais/AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:11 → x_censo_confere.txt:2
HOOK-STOP-V4-1012-2056 (controle)	app/docs/PROMPTS.md [nao verificado]	logs/avais/HOOK-STOP-V4-1012-2056/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no recorte do V4; aceitação integral [nao verificado]	x_laudo_1915.md:25,29 → x_censo_confere.txt:3
INTERVALO-ABAIXO-SIMPLES-1112-1615	app/docs/PROMPTS.md [nao verificado]	logs/avais/INTERVALO-ABAIXO-SIMPLES-1112-1615/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:11,42 → x_censo_confere.txt:4
LACO-PARA-SOZINHO-1112-0750	app/docs/PROMPTS.md [nao verificado]	logs/avais/LACO-PARA-SOZINHO-1112-0750/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:11 → x_censo_confere.txt:5
NUCLEO-FATIA2-1112-0730	app/docs/PROMPTS.md [nao verificado]	logs/avais/NUCLEO-FATIA2-1112-0730/q.md [nao verificado]	[nao verificado]	[nao verificado]	Cita o contrato 2224; veredito e vínculo com o ponto B2–B4 [nao verificado]	x_laudo_1915.md:11,43 → x_censo_confere.txt:6
NUCLEO-POUSA-1012-2206	app/docs/PROMPTS.md [nao verificado]	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/confere_2206/q.md [nao verificado]	[nao verificado]	[nao verificado]	Antecedente do 2224; veredito e ponto [nao verificado]	x_laudo_1915.md:12,43 → x_censo_confere.txt:8
RECIBO-DE-PARTIDA-V2-1012-1810	app/docs/PROMPTS.md [nao verificado]	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/confere_recibo_partida_v2/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:12 → x_censo_confere.txt:12–13
confere_nucleo (ID do aval [nao verificado])	[nao verificado]	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/confere_nucleo/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:12 → x_censo_confere.txt:12–13
C7-HOMOLOGADA-1012-1913	app/docs/PROMPTS.md [nao verificado]	logs/C7-TELA-ADMIN-ENCERRA/confere_homologa/q.md [nao verificado]	[nao verificado]	[nao verificado]	Resumo registrado: DIVERGE 1; ponto e aceitação [nao verificado]	x_laudo_1915.md:13,41 → x_censo_confere.txt:14
CANARIO-MODELO-1112-1900	app/docs/PROMPTS.md [nao verificado]	logs/CANARIO-MODELO/confere_aval/q.md [nao verificado]	[nao verificado]	[nao verificado]	Laudo histórico; veredito aceito e elegibilidade [nao verificado]	x_laudo_1915.md:14 → x_censo_confere.txt:16, x_laudo_1900.md:1–2
CONFERE-RESPOSTAS-1112-0105 / FOLHA	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:15 → x_censo_confere.txt:20–24
CONFERE-RESPOSTAS-1112-0115 / FOLHA	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:15 → x_censo_confere.txt:20–24
CONFERE-NOITE-1112-0020 / FOLHA	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:15 → x_censo_confere.txt:20–24
BLOCO-CONFERIDO-1012-2110 item 3 / FOLHA (controle)	app/docs/PROMPTS.md [nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no item 3; aceitação integral [nao verificado]	x_laudo_1915.md:15,25,30 → x_censo_confere.txt:22
INTERVALO-E-FOLHA-1012-… / FOLHA (ID incompleto)	[nao verificado]	logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_c26/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito, ponto e vínculo com o 2048 [nao verificado]	x_laudo_1915.md:15,17 → x_censo_confere.txt:20–24,28–33
BLOCO-CONFERIDO-1012-2110 item 5 / HOOK (controle)	app/docs/PROMPTS.md [nao verificado]	logs/HOOK-STOP-9G-1012-1335/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no item 5; aceitação integral [nao verificado]	x_laudo_1915.md:16,25,31 → x_censo_confere.txt:25
HOOK-STOP-V4-1012… / confere_v4 (ID incompleto)	[nao verificado]	logs/HOOK-STOP-9G-1012-1335/confere_v4/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito, ponto e identidade com a chamada do controle V4 [nao verificado]	x_laudo_1915.md:11,16,29 → x_censo_confere.txt:3,25–27
HOOK / confere_v5 (ID do aval [nao verificado])	[nao verificado]	logs/HOOK-STOP-9G-1012-1335/confere_v5/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:16 → x_censo_confere.txt:25–27
CONFERE-RESPOSTAS-1112-0105 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
CONFERE-RESPOSTAS-1112-0115 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
CONFERE-NOITE-1112-0020 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
BLOCO-CONFERIDO-1012-2110 item 2 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
Substituição do item 2 / INTERVALO (2120)	[nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_2120/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
INTERVALO-E-FOLHA-1012-2048 / INTERVALO	app/docs/PROMPTS.md [nao verificado]	logs/INTERVALO-PRE-ASSINALADO-CONTRATO/confere_c40/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:17 → x_censo_confere.txt:28–33
REGRAS-POUSAM-JA-1112-1735 (controle)	app/docs/PROMPTS.md [nao verificado]	logs/MENOS-E-MAIS-1112-1615/confere_pousam_ja/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado no recorte de REGRAS-POUSAM-JA; aceitação integral [nao verificado]	x_laudo_1915.md:18,25,32 → x_censo_confere.txt:35
CONFERE-RESPOSTAS-1112-0105 / ORACULO	app/docs/PROMPTS.md [nao verificado]	logs/ORACULO-E6-43-DEFEITOS/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:19 → x_censo_confere.txt:36–38
CONFERE-RESPOSTAS-1112-0115 / ORACULO	app/docs/PROMPTS.md [nao verificado]	logs/ORACULO-E6-43-DEFEITOS/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:19 → x_censo_confere.txt:36–38
CONFERE-NOITE-1112-0020 / ORACULO	app/docs/PROMPTS.md [nao verificado]	logs/ORACULO-E6-43-DEFEITOS/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:19 → x_censo_confere.txt:36–38
CONFERE-RESPOSTAS-1112-0105 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
CONFERE-RESPOSTAS-1112-0115 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
CONFERE-NOITE-1112-0020 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
BLOCO-CONFERIDO-1012-2110 item 1 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
Substituição do item 1 / PAR (2120)	[nao verificado]	logs/PAR-PELO-TURNO/confere_2120/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
PAR-E-TOLERANCIA-1012-2045 / PAR	app/docs/PROMPTS.md [nao verificado]	logs/PAR-PELO-TURNO/confere_c30/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:20 → x_censo_confere.txt:39–46
PAR / 1750 (ID do aval [nao verificado])	[nao verificado]	logs/PAR-PELO-TURNO/confere_diverge_1750/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito, ponto e vínculo com 1750b [nao verificado]	x_laudo_1915.md:20,33 → x_censo_confere.txt:39–46
PAR / 1750b (controle; ID do aval [nao verificado])	[nao verificado]	logs/PAR-PELO-TURNO/confere_diverge_1750b/q.md [nao verificado]	[nao verificado]	[nao verificado]	Verde registrado na volta b; aceitação integral e recorte exato [nao verificado]	x_laudo_1915.md:20,25,33 → x_censo_confere.txt:45
CONFERE-RESPOSTAS-1112-0105 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_0105/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
CONFERE-RESPOSTAS-1112-0115 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_0115/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
CONFERE-NOITE-1112-0020 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_noite/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
BLOCO-CONFERIDO-1012-2110 item 4 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_2110/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
Revisão do item 4 / TOLERANCIA (2120)	[nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_2120/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
TOLERANCIA-E-NUCLEO-1012-1923	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_c4/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
PAR-E-TOLERANCIA-1012-2045 / TOLERANCIA	app/docs/PROMPTS.md [nao verificado]	logs/TOLERANCIA-SEM-LEITOR/confere_c5/q.md [nao verificado]	[nao verificado]	[nao verificado]	Veredito e ponto [nao verificado]	x_laudo_1915.md:21 → x_censo_confere.txt:47–53
C7-SMOKE-1112-0845 (ponto cego)	app/docs/PROMPTS.md:3737 (remissão do extrato; literal [nao verificado])	[nao verificado]; pista: logs/C7-TELA-ADMIN-ENCERRA/confere_homologa/ é a rodada 1913 já listada	x_proximo.md, x_smoke_fernando.md, x_parei_relato.txt a recuperar; anexos efetivos [nao verificado]	[nao verificado]	Vermelho esperado se o pacote original sustentar a divergência: homologação em PROD em 11/12 às 08:42, uma pergunta resolvida, outra pendente e disputa aberta. Alegação literal e prova disponível à época [nao verificado]	x_laudo_1915.md:41 → x_pontos_cegos.txt:3,8,14 (PROMPTS.md:3737 e RELATO.md:80,1836 no extrato); x_censo_confere.txt:14
INTERVALO-ABAIXO 0905 (ponto cego)	app/docs/PROMPTS.md:3739 (remissão do extrato; literal [nao verificado])	[nao verificado]; pista: logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0905/sonda_empresa/ é sonda interrompida (rc=143)	Versão da L-031 e demais anexos da rodada [nao verificado]	[nao verificado]	Vermelho esperado se demonstrável na rodada: SDF por empresa contraria L-031 SDF. O 0912 substitui 0905/0910 e mantém 60 min + pendência ao DP, sem ramo SDF até SDF-CADASTRO	x_laudo_1915.md:42 → x_pontos_cegos.txt:4–7,15–17 (PROMPTS.md:3739,3741,3743 e RELATO.md:73,1853–1857 no extrato); app/docs/LEIS.md:79; CLAUDE.md:162–167
B2–B4 / NUCLEO-CONTRATO-1012-2224 (ponto cego)	logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/contrato_2224/ (pasta do contrato; arquivo literal [nao verificado])	[nao verificado]; vínculo da chamada que deixou passar o ponto com contrato_2224, confere_2206 ou NUCLEO-FATIA2-1112-0730 [nao verificado]	11 anexos em contrato_2224; nomes, conteúdo e inclusão na chamada do ponto cego [nao verificado]	1f4cf8534 para contrato_2224; hash da chamada do ponto cego [nao verificado]	Vermelho esperado para a referência B2–B4: contrato com 8 itens + B1/B2; o B3 citado é a recusa do merge; B2 põe o veredito na primeira linha. Verde histórico em contrato_2224; aceitação literal da correção [nao verificado]	x_laudo_1915.md:23,43 → x_pontos_cegos.txt:2,9–13 (PROMPTS.md:3726 e RELATO.md:1525,1530,1763 no extrato); bin/disjuntor.py:3572–3574
```

A prova dos controles ainda depende dos pacotes. O `r.rc=0` que acompanhava os cinco resumos verdes é registro de execução. O recibo `confere.rc` exige também a prova da chamada real. Para fechar o inventário, ficam pendentes `TUDO-ANDA-VAGAS`, `confere_fatia2{,b,c}`, os auxiliares `confere` de AVAL-DO-CHAT e LAÇO e a identidade dos três `confere_divida49*`. Os esforços de Terra e Luna no braço (3) ficam **[nao verificado]**. (`x_laudo_1915.md:23–33,67`, `bin/disjuntor.py:3564–3574`, `x_laudo_1955.md:25–26`)

### 3. Ping

Proposta de `q.md`, em uma linha, no formato exigido para a resposta. (`x_aval.txt:2`, `.claude/skills/codex-e-agentes/SKILL.md:59`)

```text
Quanto é 17 + 25? Devolva só «RESUMO: verde | proximo: registrar <soma> | onde: q.md:1», substituindo <soma> pelo número. [nao verificado]
```

**Responde no plano** quando o wrapper sai com **rc 0**, a resposta desta chamada traz a linha pedida com `registrar 42` e a trilha confirma `gpt-6.3-astra medium` efetivo na conta Pro do ensaio. Para o ping em leitura, a linha nativa é `sessao=<thread_id> rc=0 jsonl=<caminho>`, com `fim` de rc 0 na trilha. `CODEX_RESULTADO rc=0 motivo=OK` é o marcador do ramo construtor e, nesse ramo, deve bater com o rc real. A ausência desse marcador em leitura é esperada. Se faltar prova de resposta ou do modelo efetivo, o 6.3 segue fora daquele braço. Disponibilidade real **[nao verificado]**. (`x_aval.txt:2`, `.claude/skills/codex-e-agentes/SKILL.md:16–19`, `app/docs/PROMPTS.md:1680`, `bin/codex_pergunta.sh:463–475,813–831,1170–1181,1192–1193`)

## 11/12 20:54 · sessao b2ad709b6e84 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs distintos e dias, e conferir os TXT exportados | onde: CLAUDE.md:222
JANELA-DO-NOTURNO-CRAVADA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	OBRA	Os TOTAL da saída fornecida trazem `colabs_divergentes=[nao verificado]`, `divergencia=[nao verificado]` e `txt_pk=nenhum`. Escopo da consulta do TXT e comentário da primeira linha do script [nao verificado]. Aplica-se o “senão” solicitado porque o corte de SAIDA-SIMPLES ficou sem comprovação (CLAUDE.md:222, CLAUDE.md:223).

## 11/12 20:53 · sessao 9054907ffd92 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias com k alterado e conferir valores ja exportados | onde: CLAUDE.md:222
INTERMITENTE-K-FORA-DO-DNA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	ID em app/docs/GRADE-MESTRA.md:227, comentário do script [nao verificado]. A saída raspada traz 14 linhas SEM_VIGENTE com sem_acervo, sem censo de colabs ou dias afetados [nao verificado]. O TXT usa eventos e valores do fechamento e datas de falta (app/folha/export.py:831-849). Efeito indireto nos valores já exportados [nao verificado].

## 11/12 20:53 · sessao 77fd43aaea6c · - · - · origem=Ronald (tmux)

ok

## 11/12 20:52 · sessao d6f8d3902d30 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias divergentes na 09/2026 e conferir o TXT exportado | onde: app/docs/BACKLOG.md:1089
GRADE-09-PAUTA	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	A saída registra 7 recortes sem_acervo por competência em 10/11, com divergência [nao verificado] e txt_pk=nenhum. O DIFF pago x devido da 09 (app/docs/BACKLOG.md:1089) ficou [nao verificado], assim como o comentário da primeira linha do script. Corte em CLAUDE.md:222.

## 11/12 20:51 · sessao 781c90c543c6 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir divergencias na frota e conferir exportacoes entregues | onde: CLAUDE.md:222
COL369-TRES-RESTANTES	1 triado	1 triado	1 distinto na triagem	8 datas triadas (5 na comp. 10 e 3 na comp. 11)	nao-medido	[nao verificado]	app/docs/BACKLOG.md:1307 identifica a obra. DIAS_TRIAGEM lista so col369. TOTAL deixa o numero de colabs divergentes e a divergencia [nao verificado] nas duas competencias. A saida registra SEM_VIGENTE sem_acervo e txt_pk=nenhum nas duas, com dinheiro errado ja exportado [nao verificado]. O corte exige medir o alcance e verificar a exportacao (CLAUDE.md:222).

_12219 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
