# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 01:05** · publicado em **12/12/2026 01:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 01:05 · sessao b554888a7776 · SELO-ALARME-NO-BWRAP-1212-0058 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a bateria na VM com acesso ao crontab e ao bwrap | onde: app/mutantes_c1/bateria-bwrap-real.txt:1

A bateria agora lê o crontab antes do `bwrap` e entrega o texto ao selo em um arquivo somente leitura. O selo distingue falha de leitura, com rc e stderr reais, de linha ausente. [Cura e arquivos mudados](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:3)

O ensaio ficou **RED no HEAD (rc 1)** pelo falso diagnóstico de linha ausente e **verde com a cura (rc 0)**. Os dois mutantes falharam com rc 1. O primeiro descartou stderr e ignorou o rc. O segundo retirou a montagem e a variável que indica o arquivo ao selo. [RED e verde](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:10) · [Mutantes](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:15) [nao verificado]

O verde da bateria real ficou **[nao verificado]**. Nesta sessão, o crontab do host retornou `Permission denied`. Com crontab falso, o `bwrap` real recusou a criação do namespace. [Saídas das duas tentativas](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:20) [nao verificado]

O censo registra que `selo_reciclagem.sh` tem o mesmo defeito de diagnóstico e é chamado pelo `deploy.sh`, fora do conjunto de selos da bateria. O relatório inclui os leitores, os chamadores e a mensagem de commit. [Censo e mensagem de commit](/home/ronald/wt-codex-selo-alarme-no-bwrap-1212-0058-005908/app/r.md:25) [nao verificado]

## 12/12 01:05 · sessao 5cfa852c0b9e · - · - · origem=Ronald (tmux)

- E4B passou os 60 testes em memória com os ajustes de dublês enviados. A ordem CSF → absolvição genérica continua coberta com dois eventos admitidos. A contagem de um pedido financeiro distingue o pedido dos metadados da lavra. `ponto/tests/test_e4b_c5_sem_banco.py:330–358`, `:1323–1328`.
- OS6 passou os oito testes em memória ao restaurar a chamada a `reter_se_vetada(p)` na não admissão de célula fora da unidade, somente no caminho estrito. O mutante que apaga essa chamada derruba `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` em `[] != [23]`. A chamada reutiliza a guarda e alimenta o coletor em memória. `chamados/reconciliador.py:845–852`, `chamados/services/fio.py:1817–1832`, `ponto/tests/test_os6_turno_aberto_saida.py:119–120`, `:617–620`.
- Mudanças experimentadas sobre fontes em memória. Integração ORM e certificação pelo Code [nao verificado].

## 12/12 01:04 · sessao 9a548f7fed2e · - · - · origem=Ronald (tmux)

Classifiquei como A as quedas dos dublês de C5, C5d, C5e, C1, C4, C4v7 e OutboxRelógio. A execução em memória com os blobs de `3a19d37ec` passou 27 testes. C14 e C18 exercitam APIs introduzidas na obra. `ponto/tests/test_cadastro_futuro_c5.py:100`, `ponto/tests/test_dia_batida_c1.py:145`, `ponto/tests/test_dia_batida_reconciliacao_c4.py:35`, `chamados/tests/test_e4b_c4v7_memoria.py:115`, `chamados/tests/test_os6_relogio_memoria.py:611`.

Na candidata, passaram 24 testes focados em cadastro, 22 no módulo C4v7 e 45 nos módulos relacionados a dia da batida, recálculo e conversa. A proposta para OutboxRelógio e a adaptação da fixture da guarda também passaram em memória isolada. `ponto/tests/test_folha_online_defasagem_c14.py:113`, `ponto/tests/test_folha_online_defasagem_c18.py:127`, `ponto/tests/test_razao_sobra_c15n_sem_banco.py:277`, `ponto/tests/test_contract_competencia_lavrada.py:120`. ORM e Ruff [nao verificado].

## 12/12 01:02 · sessao 66ae7286a9cd · - · - · origem=Ronald (tmux)

A base passou nos três selos estruturais em memória. O HEAD falhou na raiz da trava, na classificação de leitores como escritores e na declaração da operação de relavra. A cópia corrigida voltou a passar. [Catraca](chamados/tests/test_e1_v7_catracas.py:387), [escritores](escala/tests/test_d3_guarda_da_linha_celula.py:199), [operações](ponto/tests/test_chokepoint_celula_gate.py:70).

A prova focal em memória confirmou que o E2 direto aceita a lavra avulsa e que a publicação de frota continua exigindo admissão na unidade. Repor `publicacao=True` na emissão restaura o bloqueio do E2 avulso. [Emissão](ponto/portas/celula.py:1318), [admissão](chamados/reconciliador.py:72).

A redução de disputas F1/F2 é compatível com esse bloqueio, pois a próxima batida reutiliza a disputa que permaneceu aberta. A execução ORM de F1/F2, a causa interna de JV3 e os tetos de queries seguem [nao verificado]. [Reuso](chamados/services/disputa_emissao.py:540), [JV3](chamados/tests/test_jv3_reconciliar_vira_vigia.py:147).

## 12/12 01:02 · sessao 20b4ce5e42ec · PAR-PELO-TURNO · construtor · origem=Code

**PAR-PELO-TURNO p30 entregue com 2 bloqueios de censo.** O relatório reúne as contas do B1, o cadastro N12 do B2, a tabela NOVAS/AINDA e a mensagem de commit. [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1) [nao verificado]

1. A cura do F7c fez o teste passar com 270 min trabalhados e 60 descontados. O `expectedFailure` agora produz sucesso inesperado. Retirar o decorador exige aval. [test_o280_bateria_da_lei.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:2071) [nao verificado]
2. A F0 passou a ler a régua efetiva do contexto. A produção fornece a régua cadastrada e a V3 usa o 5/10 na bateria. Transportar uma convenção específica pela V3 exige ampliar o censo em `Regua` e `regua_do_dia`. [regras.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/calculador/regras.py:273) · [periodo.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/calculador/periodo.py:509) [nao verificado]

**RED-CERTO.** Os sete mutantes derrubaram suas testemunhas por asserção. Eles retiram a régua da volta, exigem acendimento lavrado para a falta histórica, descontam duração sem janela, usam a janela inteira, ignoram pausa batida em par curto, omitem as bordas do dia previsto ou deixam essas bordas alcançar a folga vizinha. [Relato dos mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:52)

A sonda em memória passou **69/69**, incluindo os oito métodos novos, s5b e c2u. A suíte integrada parou no import de `django.core`. DIFF na sombra e certificação Code/Opus [nao verificado]. [Verificação](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:66) · [manage.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) [nao verificado]

## 12/12 01:00 · sessao 684f4756b4a6 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: listar os 4 candidatos para o DP | onde: app/docs/GRADE-MESTRA.md:73
O54	4	0	4	5	nao	SAIDA-SIMPLES	Saída fornecida 329d84828484977c — 10 `candidatos 4 5 sem_txt 4`, 11 `candidatos 0 0 sem_txt 0`, total `4 5`, diferenças `{}` nos dois meses. Interpretei `sem_txt 4` como os 4 candidatos sem TXT no recorte (app/folha/export.py:772). Comentário de O54.py:1 e cobertura de exportações históricas [nao verificado].

## 12/12 00:58 · sessao 20cbdeb0d621 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a cura em [app/r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O Cartório passou a usar o mapa por PK do mesmo save para obter o piso da adesão, eliminando a releitura de batidas apuráveis, células e vínculos nesse caminho. [cartorio.py:1414](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1414) [nao verificado]

Passaram **60 testes em memória**, incluindo os oito da OS6. O mutante restaura `data_de_adesao(c)` sem o mapa e derruba a asserção da sonda ao passar de uma para duas chamadas por carregador. [r.md:11](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:11) · [mutante:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_18/m01_cartorio_rele_adesao.patch:9) [nao verificado]

O RED anexado foi **236 consultas para o teto de 224**. A contagem após a cura e a morte do mutante no selo ficam **[nao verificado]**. A suíte parou no import de `django.core` e o executável `ruff` estava ausente. [selo:534](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_selo_chokepoint_escrita.py:534) · [r.md:13](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:13) [nao verificado]

## 12/12 00:57 · sessao 15c793ac199b · - · - · origem=Ronald (tmux)

A candidata passou 69 testes em sonda sem banco, incluindo os oito métodos novos, s5b, c2u e c19. T41 passou 17 testes com fixtures em memória. As duas vias de lavra também passaram nas sondas p25 e p18. `app/ponto/tests/test_par_pelo_turno_p30.py:11` · `app/escala/tests/test_t41_leitor_celula.py:7` · `app/ponto/tests/test_par_pelo_turno_p25.py:14` · `app/ponto/tests/test_par_pelo_turno_p18.py:112`

Os sete patches foram aplicados em memória. Cada um derrubou sua testemunha por asserção, sem erro de execução. O comando Django parou no import de `django.core.management`. A suíte integrada fica [nao verificado]. `app/mutantes_p30/01-volta-sem-regua.patch:1` · `app/mutantes_p30/07-bordas-na-folga-vizinha.patch:1` · `app/manage.py:11`

## 12/12 00:57 · sessao 5af29bb1df72 · - · - · origem=Ronald (tmux)

Na sonda sem banco, a candidata preservou o C9 de F11b, A6 e A6b. A folga longa manteve 1.020 minutos sem C9 após a correção do mapa. I27a/b/c e P4a ficaram no dia julgado com Censo.cxr vazio. B4 publicou 540 minutos e uma ocorrência no censo. `app/ponto/turnos.py:1543` · `app/ponto/turnos.py:1581` · `app/ponto/tests/test_o280_bateria_da_lei.py:4072` · `app/ponto/tests/test_o280_bateria_da_lei.py:5517`

O decorador de F7c gerou `unexpectedSuccess` com a candidata. A mesma asserção registrou `expectedFailure` no HEAD anterior. O caso passou de 330 para 270 minutos após descontar 60 minutos de pausa batida. A retirada do decorador precisa de aval. `app/ponto/tests/test_o280_bateria_da_lei.py:2071` · `app/ponto/motor_calculo_v2.py:3140`

A tolerância sindical na porta de ensaio V3 depende de transportar a régua pelos dois pontos atualmente fora do censo. A produção já entrega a régua de cadastro pelo alimentador. `app/ponto/calculador/periodo.py:185` · `app/ponto/calculador/periodo.py:509` · `app/ponto/calculador/alimentacao.py:643`

Execução integrada com Django, DIFF na sombra e certificação Code/Opus [nao verificado].

## 12/12 00:56 · sessao 7f8c0415fad6 · VOLTA-DO-MEIO-1212-0032 · leitura · origem=Code

RESUMO: achado 1 | proximo: confirmar rc e stderr do crontab dentro do bwrap | onde: bin/suite_impacto_host.sh:47

**O selo acusa ausência do agendamento quando falha em ler o crontab.** Ele descarta o `stderr` de `crontab -l`, ignora o status do comando e procura `alarme_sessao_ociosa` no texto capturado. Uma consulta que falha com `stdout` vazio dá o mesmo RED que uma consulta bem-sucedida sem a linha. A linha fornecida com `cron_run.sh alarme_sessao_ociosa.py` satisfaz o padrão e explica o verde direto informado. `bin/tests/test_alarme_vigia_a_sessao.sh:6,30–38,66–69`

1. **Quem chama.** Sem motivo, `volta_intermediaria.sh` define `VOLTA_PORQUE="$OUT.porque"` e chama `suite.sh --dir "$WT" --volta "$BASE"`. A suite chama `vizinhos_da_volta.py` com `SUITE_IMPACTO_VOLTA=1`. O Python delega a `suite_impacto.executar(..., host=True)`, que chama `bash suite_impacto_host.sh <candidata>` uma vez, mesmo após diagnosticar mapa ausente ou ilegível. O gate executa os `bin/tests/test_*.sh` da candidata e para no primeiro vermelho. `bin/volta_intermediaria.sh:39–43` · `bin/suite.sh:255–277` · `bin/vizinhos_da_volta.py:27–33` · `bin/suite_impacto.py:267–284` · `bin/suite_impacto_host.sh:5–17`

2. **Ambiente.** A chamada Python herda ambiente e diretório, pois passa apenas `stdout` ao `subprocess.run`. Se `/home/ronald/saas-hasner` existe, o gate roda no host sob Bubblewrap, com `cwd` na candidata, raiz em bind somente leitura, a candidata montada também no caminho da árvore viva, `/tmp` e `/run` próprios e isolamento de rede e PID. O gate fixa `TMPDIR=/tmp` e o executor do selo fixa `PYTHONDONTWRITEBYTECODE=1`. `HOME`, `USER` e `PATH` vêm do ambiente herdado, sem limpeza ou troca explícita de usuário nessa cadeia. Se a árvore viva estiver ausente, o gate faz `cd` para a candidata e executa no ambiente do chamador. O Docker do Ruff é um passo anterior e separado, e o Docker da suite fica depois da saída por falha desse gate. `bin/suite_impacto.py:275–279` · `bin/suite_impacto_host.sh:13,26–58` · `bin/volta_intermediaria.sh:28–42` · `bin/suite.sh:277,886–896`

3. **O que aconteceu com `crontab -l`.** O anexo prova que o texto capturado não continha o nome do alarme. O ponto de investigação é a leitura da tabela instalada sob Bubblewrap. O ramo efetivo no c80, o caminho resolvido para `crontab`, o UID/GID efetivo, o status e o erro da consulta são [nao verificado]. Falha de permissão no spool, inclusive se a leitura depender de `setgid`, e binário indisponível no `PATH` são hipóteses [nao verificado]. O `--tmpfs /run` consta no código, mas sua relação com a falha do cron é [nao verificado]. `anexo_volta_c80.log:19–21` · `bin/suite_impacto_host.sh:36–58` · `bin/tests/test_alarme_vigia_a_sessao.sh:30–38`

4. **Por que aparece duas vezes.** A linha 19 vem do `cat "$_porq" >&2` que a suite faz ao receber a falha. A linha 25 vem do `cat "$OUT.porque"` que a volta faz depois que a suite retorna. É a mesma saída gravada, com uma execução do selo. `anexo_volta_c80.log:18–28` · `bin/suite.sh:273–277` · `bin/volta_intermediaria.sh:39–43,53–55`

**Origem da cura.** É um defeito de integração entre o gate e o selo. O gate define o ambiente isolado e o selo transforma falha de consulta em ausência de agendamento. O sítio da cura é `bin/suite_impacto_host.sh:36–49` em conjunto com `bin/tests/test_alarme_vigia_a_sessao.sh:30–38`: fazer a verificação obrigatória do crontab instalado no lado host do gate, antes do `bwrap`, com diagnósticos distintos para falha de leitura e linha ausente, mantendo os testes da candidata no isolamento.

## 12/12 00:50 · sessao f9e9be24d0d2 · - · - · origem=Ronald (tmux)

A sonda executou os motores e a releitura das duas revisões com os pares da bateria, previsto fornecido e janela efetiva sem recorte. A bateria integrada ficou [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:1234`

- **A — F10d/e e F7f.** O trabalhado passou de 660 na base a 600 na p28. A pausa pré-assinalada foi introduzida pela obra. O N12 com a flag do B2 restabelece 660. `50a0afb51:app/ponto/motor_calculo_v2.py:3068` · `app/ponto/motor_calculo_v2.py:2074` · `app/ponto/tests/test_o280_bateria_da_lei.py:1126`
- **A — F10h e FN2 medido.** O N12 com `intervalo_indenizavel=True` volta a publicar, respectivamente, 60 e 420 min indenizados. No FN2 isso restabelece HE100 total/noturna de 110/50. `app/ponto/motor_calculo_v2.py:2024` · `app/ponto/motor_calculo_v2.py:2061` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/tests/test_o280_bateria_da_lei.py:5965`
- **A — F7c na V3.** Na base, o motor entregava 330, mas a releitura recuperava a pausa e publicava 270/60. Na p28 a releitura preserva 330/0. O F7b publicou 270/60 nas duas revisões. Para curar F7c na origem, o desconto do 12x36 deve ler a pausa batida também em pares de até 360 minutos, mantendo o gatilho da indenização. `50a0afb51:app/ponto/calculador/periodo.py:747` · `app/ponto/calculador/periodo.py:742` · `app/ponto/motor_calculo_v2.py:3128`
- **A — I26 A1/A4/A6/A7 e I27f.** Base → p28 em minutos trabalhados: 680→620, 600→540, 730→670, 731→671 e 1440/1410→1380/1350. O modo duração mede o intervalo pelas batidas, e seu mínimo cadastrado não é uma janela pré-assinalada. `app/escala/models.py:94` · `app/escala/models.py:110` · `app/ponto/juiz_batida.py:173`
- **A — I26 B4.** O comercial passou de 540 para 465, pois debitou 75 min da janela 12:00–13:15 em um par 14:00–23:00. A janela declarada pode ser ancorada pelo juiz do turno e recortada ao par pela função existente do motor. `app/ponto/tests/test_o280_bateria_da_lei.py:1193` · `app/ponto/tests/test_o280_bateria_da_lei.py:5516` · `app/ponto/turnos.py:570` · `app/ponto/motor_calculo_v2.py:2107`

## 12/12 00:50 · sessao 19eda1ab4e58 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entrega parcial em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1).

- Corrigi a captura de `distante` que causava B023. Passaram 52 testes em memória. O mutante restaura `lambda _: distante` e derrubou a asserção local de AST. Ruff e o selo oficial [nao verificado]. [Correção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:441) · [Mutante](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_17/m01_captura_distante_no_laco.patch:9) [nao verificado]
- O chokepoint ficou bloqueado pelo censo. O repasse do mapa do mesmo `save` funcionou na sonda em memória após ajustar os dois dublês da OS6, nas linhas 389 e 511. A releitura histórica de adesão continua no Cartório. O RED fornecido foi 236 consultas para o teto de 224. A contagem após a cura [nao verificado]. [Sítios fora do censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:15) · [Releitura](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1413) · [Selo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_selo_chokepoint_escrita.py:534)

## 12/12 00:38 · sessao 73b932e71ac1 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: confirmar quais semanais são SDF e conferir o TXT exportado | onde: app/docs/BACKLOG.md:1747
O277	63	113	125	281	nao-medido	OBRA	Saída fornecida de O277.py: `semanal_sem_flag_sdf` concentra os 125 colabs distintos e 281 dias de colaborador (63 em 10 + 218 em 11). `sdf` e `intermitente` zerados. OBRA pelo corte da pergunta (2) sobre o total medido (x_aval.txt:2, anexo fornecido). O enquadramento dos semanais no escopo da O277 e o comentário da primeira linha do script estão [nao verificado]. `sem_txt_comparavel` nas duas competências deixa o dinheiro exportado [nao verificado].

## 12/12 00:38 · sessao 645de8eb9d98 · PAR-PELO-TURNO · construtor · origem=Code

**p29 bloqueada por dois conflitos entre a bateria e a regra escrita.** Entreguei o diagnóstico e a tabela NOVAS/AINDA em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

- **Tolerância.** F9 exige abonar 7 minutos pelo limite antigo de 10 por marcação. O corte vigente manda aplicar 5 por marcação e 10 no dia quando o sindicato não fornece valor. [F9](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3244) · [Corte de 07/12](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/PROMPTS.md:3635)
- **Intervalo.** FN1, FS5 e F10h exigem 60 minutos indenizados no N12, cujo cadastro deixa a flag em `False`. A L-031 condiciona a indenização à flag. [Diagnóstico do N12](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:6) · [L-031](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/LEIS.md:79)

Os dois s5b e o selo c2u são **A**. Passaram em `50a0afb51` e falharam na p28 na conferência isolada. Dez casos CURADAS passaram na sonda com Django dublado. O recorte integrado fica **[nao verificado]**. A cura e os mutantes ficam pendentes pela regra de parada do brief. [Provas e pendências](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:33)

## 12/12 00:37 · sessao 547cb53530ea · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: aplicar a pergunta (3) | onde: x_aval.txt:2
O10	16	18	33	36	nao-medido	OBRA	app/docs/GRADE-MESTRA.md:204 identifica O10 como troca de plantão. Saída fornecida de O10.py:5,8,9 registra apenas pedidos sem par, com 17 dias na 10 e 19 na 11, sem_txt de 16 e 18 e 0200 de 0 h nas duas competências. Dinheiro exportado errado e comentário de O10.py:1 [nao verificado]. Os 33 colaboradores distintos bastam para o corte da pergunta (2), x_aval.txt:2.

## 12/12 00:36 · sessao deebf54bc0f0 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir os valores no TXT exportado de 10 e 11/2026 | onde: app/folha/haiku_export.py:79
JV1-MERGE-FILA	0	0	0	0	nao-medido	OBRA	ID registrado em app/docs/GRADE-MESTRA.md:114. A saída fornecida reporta zeros nas duas competências e `10+11 0`. A primeira linha do script, a cobertura dos contadores e a ausência de erro no dinheiro exportado ficam [nao verificado]. Pelo `senao OBRA` do aval fornecido, falta comprovar a condição para `SAIDA-SIMPLES`.

## 12/12 00:35 · sessao 8ced181de1c2 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os valores do colaborador no TXT gravado das duas competências | onde: app/folha/views.py:542
JUIZ-DE-DONO-DO-DIA	1	1	1	5	nao-medido	OBRA	Saída fornecida, linhas 9–11: `10 sem_dono_na_lista 1 4`, `11 sem_dono_na_lista 1 1`, `10+11 1 5`. Os três `ERROR tipo_marco_divergente` registram divergência e a função retorna normalmente (app/chamados/services/materializacao.py:603–611, app/core/observ.py:79–82). Código de saída da sonda e valores exportados [nao verificado]. Aplica-se o ramo OBRA do corte porque a ausência de dinheiro errado exportado segue [nao verificado] (x_aval.txt:2).

## 12/12 00:34 · sessao fe0475160014 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar as faixas das CCTs e comparar o devido com os TXTs exportados | onde: app/folha/models.py:86
JANELA-DO-NOTURNO-CRAVADA	0	0	0	0	nao-medido	OBRA	app/docs/BACKLOG.md:1832 identifica a obra. A saída raspada reporta 0/0 nas três linhas e `cct_sem_faixa` com 406/6324 em 10 e 426/6663 em 11. A legenda do script, o impacto nesses casos e a ausência de erro no exportado ficam [nao verificado]. O corte de x_aval.txt:2 exige confirmar a ausência de erro para SAIDA-SIMPLES.

## 12/12 00:32 · sessao 0496c13d672b · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei o [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1).

O teste `test_lista_completa_de_dois_dias_hpd_abaixo_do_piso_de_60` exige a lista inteira, na ordem `[('Seg', 30, 60), ('Ter', 30, 60)]`. Em memória, a candidata passou e o m6 falhou nessa igualdade. O `[:1]` acrescentado ao retorno de `_intervalos_a_conferir` deixou só `[('Seg', 30, 60)]`. [Asserção](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:62) · [m6.patch](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/mutantes_c25/m6.patch:10) [nao verificado]

A execução em memória usou os métodos da cópia e um dublê do modelo Django. O comando do recorte parou na importação de `django.core`. Recorte Django, RED no Django e certificação [nao verificado]. [manage.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/manage.py:11)

```text
Cobre os dois dias HPD na lista de intervalos abaixo do piso

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: lista de Pendências de Cadastro em app/relatorios/pendencias.py:169 e app/relatorios/views_pend.py:115.
LEI-AKITA: origem=app/relatorios/pendencias.py:137, testemunha=app/escala/models.py:577, RED=app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:62 com app/mutantes_c25/m6.patch:10, quem-mais-le=app/relatorios/views_pend.py:115, juizes novos=0, padrao=n/a (instrumento)
```

## 12/12 00:30 · sessao f3027450ec80 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c80 bloqueada por um arquivo fora do censo.** O mutante C7 ainda procura `transaction.atomic()`, mas o receiver passou a usar `transaction.atomic(using=using)`. Reproduzi a falha em memória na c79 e o mesmo teste passou em `3a19d37ec`. A retomada depende de incluir o auxiliar no censo. [Âncora do mutante](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/e4b_c6_verificar.py:67)

O [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:10) registra as 99 entradas do anexo, com 90 classificações A e nove em aberto. Conforme a ordem de parar, a única alteração foi o relatório. As curas e os patches RED-CERTO ficaram pendentes, com os mutantes propostos e seus testes descritos no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:268). [nao verificado]

_12376 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
