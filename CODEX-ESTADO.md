# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 23:03** · publicado em **04/12/2026 23:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 23:03 · sessao be89860249ee · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: cobrir as saídas sem recibo, fechar o recorte final e corrigir a contagem do ESTADO | onde: bin/suite.sh:871, bin/suite.sh:339, bin/suite_impacto_estado.py:78  
leis lidas: SUITE-IMPACTO-EFEITO-0412-2235 em `app/docs/PROMPTS.md:3515`, SUITE-POR-IMPACTO-JA-0412-0720 em `app/docs/PROMPTS.md:3471`, TRES-B-0312-2400 em `app/docs/PROMPTS.md:3453`, L-074 e L-123 em `app/docs/LEIS.md:101,144`. Literal do aval fornecido no pedido. Arquivo literal na cópia [nao verificado].

### 1. Saídas e cobertura do recibo

Adotei como rodada o pedido de execução aceito pela validação de uso, incluindo falha de preparação, recusa da rota e espera sem vez. `--seco` fica fora desse conjunto porque sua saída documentada é a prévia do comando. Com `--volta`, o seco ainda pode executar os selos de host antes de imprimir a prévia. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:23–35,258–280,357–364`, `bin/suite_impacto.py:267–290`.

| Saída | Grava hoje? | Deveria? |
|---|---|---|
| `--help` rc 0, `--limpa-montagens` rc 0/1/2 | Não. `bin/suite.sh:97–104,212` | Não. São modos de ajuda e manutenção. `bin/suite.sh:49,97–104,212` |
| Uso inválido rc 2, incluindo argumentos, flags extras, combinações inválidas de `--volta`, label inválido e inteira sem motivo | Não. `bin/suite.sh:196–214,254–260,289–290,339–354` | Não. A validação rejeita o pedido antes do encaminhamento. `bin/suite.sh:293–300,357–398` |
| Falha ao ler `LABELS` rc 1, `mktemp` da decisão rc 3, seletor ou selos falham ou voltam sem label rc 1 | Não. `bin/suite.sh:224–225,261–286` | Sim, como pedido interrompido na preparação. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:224–225,261–286` |
| `--seco` rc 0 | Não. Sai antes dos dois pontos de gravação. `bin/suite.sh:357–368,864–867,989–995` | Não, pelo critério acima. A saída é uma prévia. `bin/suite.sh:29,357–363` |
| `--dir` sem `app/` rc 1, cópia recusada rc 2, pouso chamado pelo script de outra raiz rc 3 | Não. `bin/suite.sh:394–398,850–856` | Sim, como recusa de um pedido de execução. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:394–398,850–856` |
| Pista encerra a chamada com êxito, vermelho, outro rc do job, pouso sujo rc 3 ou `ERRO-INFRA` rc 71, inclusive falha na limpeza das provas | Tenta gravar o rc final. O `75` remoto que chega à normalização de recorte/pre-opus sai e é gravado como `1`. `bin/suite.sh:444–449,612–616,824–867` | Sim. A tradução deve preservar a distinção entre a situação remota e o rc devolvido ao chamador se o recibo for usado para medir execução. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:424,844–867` |
| Pista encaminha à VM, inclusive pedido sem ID com alternativa esgotada | Sem recibo intermediário. A VM grava se atingir seu final. Em pouso, a recusa de fallback cai no final da pista. `bin/suite.sh:433–443,671–690,861–877,991–995` | Um recibo final por chamada. Se o pouso abriu dois jobs em hosts diferentes, só o último fica representado no TSV, pois a nova tentativa zera job e log. `bin/suite.sh:671–687,693–712,864–867` |
| ACORDA sem execução comprovada rc 71 | Não. Pode passar pelo ramo que marca `_RP_VM` e sair antes da VM. O rc 71 de cópia suja retornado pela própria rota segue o caminho que grava. `bin/suite.sh:433–443,604–607,863–872` | Sim, nos dois casos. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:604–607,869–872` |
| Preparação da VM falha no env-file ou na montagem rc 1, ou na imagem, nas camadas ou no `mktemp` do rc rc 3 | Não. `bin/suite.sh:874–889,916–922,947–949` | Sim, sem medida de testes. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:366–385` |
| VM chega ao final, inclusive rc 0, rc diferente de zero, rc 75 da trava e rc 2/3 de `--na-vez` | Tenta gravar o rc recolhido. `--na-vez` é o filho e sai sem gravar por conta própria. `bin/trava_teste.sh:35–42`, `bin/suite.sh:162–184,926–936,984–995` | Sim, uma vez no chamador. Para `75` da trava, a medida fica ausente. `bin/trava_teste.sh:35–42`, `bin/suite.sh:380–385,989–995` |

Mesmo onde a tabela diz “tenta”, `SUITE_RAIZ_VIVA` vazia pula o append, e falha de abertura, lock ou escrita deixa o rc da chamada seguir. Logo, o rc por si só não comprova a presença do recibo. `bin/suite.sh:368–389,864–867,989–995`.

### 2. Raiz, escritor e compatibilidade

- **Raiz.** Com os recursos desta cópia, `--dir` aponta a árvore sob teste e o escritor usa `/home/ronald/saas-hasner/logs/suites.log`. Na rota pista, o chamador coleta o log por SSH e faz o append no próprio host. A unit versionada chama `relato.sh` na viva, que passa essa raiz ao gerador e ao leitor. Um leitor chamado com a raiz da candidata procura o arquivo na candidata. Se alguém chamar `suite.sh` diretamente em outro host, a configuração é um caminho absoluto local. Montagem compartilhada, permissões e publicação efetiva [nao verificado]. `bin/recursos.sh:105–106`, `bin/suite.sh:37–42,199–200,368–371,792–797,864–867`, `bin/hasner-relato.service:12–15`, `bin/relato.sh:22,49`, `bin/gerar_estado.py:323–324`, `bin/suite_impacto_estado.py:36–39,85–89`.
- **Escritor.** Na cópia, o append operacional encontrado é `_grava_recibo`; o teste escreve também um fixture isolado. O relato histórico cita `trava_teste.sh` como escritor anterior. O `trava_teste.sh` desta cópia só registra o ocupante da trava e executa o comando. As provas temporárias de pista e as capturas da VM alimentam o mesmo TSV operacional. Outros escritores em implantação [nao verificado]. `bin/suite.sh:368–389,445–449,717–719,952–955,989–993`, `bin/tests/test_suite_impacto.py:898–914`, `app/docs/RELATO.md:7500,7503`, `bin/trava_teste.sh:21–42`.
- **Compatibilidade.** O leitor novo aceita as cinco colunas do contrato anterior e completa a medida com `-`. O leitor antigo exige cinco campos e rejeita a primeira linha nova de nove. Uma linha antiga e uma nova com a mesma chave `(executor, job)` divergem, ainda que as primeiras cinco colunas coincidam. Reproduzi esse caso em memória. O formato histórico descrito no RELATO tem `início, fim, quem, escopo, rc` e não satisfaz o campo `executor` do leitor atual. O conteúdo de linhas já gravadas em produção [nao verificado]. `bin/suite_impacto_estado.py:55–79`, `delta.diff, bin/suite_impacto_estado.py:48–51 na base`, `app/docs/RELATO.md:7503`.

### 3. Escopo, `Ran` e efeito no ESTADO

- **O caso comum distingue os três.** Um `--only` parcial vira `recorte`. Um `--volta` parcial vira `selecao` com a linha `mapa=…`. Quando o seletor devolve `INTEIRA`, o recibo guarda `inteira` com `INTEIRA <- …`. Há uma exceção de registro: se a lista de impacto cobre todos os módulos, o script troca a execução pela inteira padrão, mas o motivo ainda vem de `mapa=…`. O escopo fica `inteira`; o texto omite a razão da troca. `bin/suite.sh:267–286,316–345,372–376`, `bin/tests/test_suite_impacto.py:738–745,851–885`.
- **Bloqueio da inteira final.** `--volta --motivo 'pre-opus DEMO'` força inteira, e o certificador de pouso na pista confere labels e filtros. A porta direta tem outro caminho. Em uma sonda em memória com o trecho de parsing e guarda, `--seco --motivo 'pre-opus DEMO' --only core` saiu `0` e mostrou apenas `core`. Com `-- -k alheia`, também saiu `0` e mostrou todas as labels mais o filtro, combinação que `_suite_inteira` classifica como `inteira`. Sem `--dir`, `--motivo 'pouso DEMO' --only core` também passa pela guarda e o caminho sem seco segue para a VM. Com `--dir`, o ramo de pouso fora da inteira certificável chama `_rota_vm`. Isso deixa caminho direto para substituir a inteira por recorte. `bin/suite.sh:238–260,267–275,316–363,433–443,848–872,926–936`, `bin/pista_certifica.sh:82–111`, `app/docs/PROMPTS.md:3453,3515`.
- **`Ran` vem do texto capturado.** O escritor extrai `N` e duração da última linha que casa com `Ran N test(s) in Ts`. Na pista lê o `log` do job após as checagens. Na VM concatena stdout e stderr nessa ordem, então dois resumos em canais diferentes são resolvidos pela ordem dos arquivos, que pode diferir da ordem de emissão. Se a captura cair em `/dev/null` ou a pista rejeitar a prova antes de atribuir `_RP_LOG`, pode sair `-`. `bin/suite.sh:378–385,792–825,952–955,989–991`.
- **Bloqueio da métrica.** O leitor valida `rc` e o descarta antes da agregação. Em memória, uma janela com um pouso e só um recibo `inteira`, rc `75`, sem `Ran`, publicou `1.00 (1 inteiras / 1 pousos), testes: nao sei`. O fixture atual de rc 75 é `recorte`, categoria que a métrica já ignora. Ao completar a cobertura dos recibos, o ESTADO precisa distinguir pedido sem execução de suite observada e continuar contando as vermelhas que efetivamente rodaram. `bin/suite_impacto_estado.py:15–33,65–81`, `bin/tests/test_suite_impacto.py:922–935`, `bin/trava_teste.sh:35–42`.

### 4. Concorrência e RED

- **Concorrência.** Pista e VM que abrem o mesmo arquivo pelo escritor atual não intercalam suas linhas. O `printf` roda sob `flock -x` no descritor de append, e o leitor novo usa `LOCK_SH` durante a leitura. Isso depende de ambos abrirem o mesmo inode e seguirem o lock. O comportamento no filesystem da implantação [nao verificado]. `bin/suite.sh:368–389,864–867,989–995`, `bin/suite_impacto_estado.py:55–58`.
- **RED.** O placar fornecido mostra cura `0`, base `1` e os três mutantes `1`. As edições exatas dos mutantes [nao verificado]. Os asserts cobrem VM vermelha com `Ran`, inteira por template e pista3 verde com seleção. Um mutante que só grave pista em `rc=0` e VM em `rc=0/1` preservaria esses três casos, mas perderia `71` e `75`. Outro poderia usar o numerador do mapa como `Ran` só na pista e passar no golden, pois lá ambos são `1`. Para distingui-los, o caso de pista deve apresentar, por exemplo, mapa `1/2`, `espera` com cabeçalho, imagem e `oom=0` sem linha `Ran`, e `log` com `Ran 7 tests in 0.123s`, exigindo `7` no TSV. Isso testa a origem da medida além do valor coincidente. `red_placar.txt:1–2` (anexo), `bin/tests/test_suite_impacto.py:840–885,922–935`, `bin/suite.sh:785–789,815–825`.

## 04/12 23:01 · sessao e4eb05d1cc2e · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os testes e o mutante para verificacao do opus | onde: app/core/tests/test_medida_turno_do_par.py:375  
leis lidas: LEI-AKITA (`CLAUDE.md:8`), L-117 (`app/docs/LEIS.md:138`), L-123 (`app/docs/LEIS.md:144`), L-126 (`app/docs/LEIS.md:147`), RED-CERTO (`app/docs/PROMPTS.md:3225`).

Registrei `medir_ramo_slot_celula.py::Command.handle` em `B2_menos_B1`. O `localdate(agora)` extrai o dia civil da foto avulsa, em transação somente leitura. `medir_passivo_slot_celula` lê a data gravada e fica fora desse critério. `app/core/tests/test_medida_turno_do_par.py:375`, `app/core/medida_turno_do_par.py:217`, `app/chamados/management/commands/medir_ramo_slot_celula.py:265`, `app/chamados/management/commands/medir_passivo_slot_celula.py:48`.

Conferi a catraca e o contrato de crons por leitura. A entrada corresponde ao sítio publicado, e o comando tem casa em `FORA_DE_PIPELINE`. Execução e certificação [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:575`, `app/chamados/tests/test_contract_crons.py:220`, `app/config/crons.py:775`.

**RED e mutante.** O anexo registra a falha na igualdade de `CLASSIFICAR`. Apagar somente a entrada nova deve reproduzir a falha, pois o censo continua publicando o sítio. `falha_c9c.txt:7994`, `app/core/tests/test_medida_turno_do_par.py:375`, `app/core/medida_turno_do_par.py:432`.

Entreguei o [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1) e a [mensagem de commit com LEI-AKITA](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c9d.txt:9). [nao verificado]

## 04/12 22:54 · sessao ad4b5861d2c5 · REMEDE-FIM-DE-FESTA-0412 · leitura · origem=Code

RESUMO: achado | proximo: gravar REGRA-ALVO nos 7 PROXIMO.md | onde: app/docs/BACKLOG.md:2307
leis lidas: ALVO-0412-2250 (`alvo_0412_2250.txt:1`), REMEDE-FIM-DE-FESTA-0412-2150 (`app/docs/PROMPTS.md:3508`), L-031/L-032 (`app/docs/LEIS.md:79–80`), L-097/L-084/L-085/L-086 (`app/docs/LEIS.md:115–118`), L-088/L-089/L-099 (`app/docs/LEIS.md:120–122`), L-110 (`app/docs/LEIS.md:136`), L-114/L-113 (`app/docs/LEIS.md:154–156`).

DIA-DA-BATIDA-JUIZ-UNICO | REGRA-ALVO: — | nenhum: a obra unifica o dia e o conjunto das batidas apuráveis (`app/docs/RELATO.md:11`, `app/ponto/turnos.py:2971`); na bateria, a virada de FOL-12 tem skip pela rubrica de normais (`app/folha/tests/test_inventario_folha.py:315–329`) e a retratação de FOL-14-AVISO falha na publicação do aviso ao DP (`app/folha/tests/test_inventario_folha.py:364–370`, `app/docs/FILA.md:22`).  
RAZAO-DA-SOBRA | REGRA-ALVO: — | nenhum: a obra publica instante e razão da sobra e atualiza a contagem gravada de turnos abertos (`app/docs/BACKLOG.md:2187–2188`, `app/docs/RELATO.md:13`, `app/escala/services/leitor_celula.py:180`, `app/ponto/services/fechamento.py:1169`); o vermelho de AUS-05 é a perda do furo lavrado com pergunta aberta (`app/ponto/tests/test_inventario_ausencia.py:105–111,141–143`, `app/docs/FILA.md:25`).  
E4B-SCA-25-COBRANCA-INDEVIDA | REGRA-ALVO: — | nenhum: a obra encerra chamado que ficou vivo após absolvição pela célula (`app/docs/BACKLOG.md:2505`, `app/chamados/reconciliador.py:1103,1161`); os testes de cobrança em ausência medem zero emissão e o teste de retenção monta uma célula sem chamado (`app/ponto/tests/test_inventario_ausencia.py:202–221,263–294`, `app/folha/tests/test_inventario_competencia.py:460–472`).  
OS6-BOTAO-DO-DIA | REGRA-ALVO: — | nenhum: a obra publica na gaveta o destino por data de Validar ou Decidir (`app/docs/BACKLOG.md:2319`, `app/chamados/services/tarefa_do_dia.py:835–873`, `app/folha/retrato_folha.py:1067`); o teste de retenção mede os dias incluídos e a captura agrega os retidos, deixando o destino dos botões [nao verificado] (`app/folha/tests/test_inventario_competencia.py:460–472`, `diff_dp_comp10.md:17–78`).  
RAMO2-B-EM-TURNO-QUE-CRUZA | REGRA-ALVO: — | nenhum: a obra preserva o trabalhado e o noturno da cauda após o marco (`app/docs/PROMPTS.md:3052`, `app/ponto/motor_calculo_v2.py:1867–1916,2966–2972`); a causa registrada da 0025 é escala fixa e batida, e a da 0150 fica a confirmar, com a cauda específica [nao verificado] (`causas_diff_comp10.md:17,19,25`).  
PAR-PELO-TURNO | REGRA-ALVO: — | nenhum: a obra unifica o dia do par e retira o corte de previsto mais 4 h (`app/docs/BACKLOG.md:2109`, `app/ponto/turnos.py:1430–1457,2971–3045`); ESC-12 falha pela pausa do template na folga, e a participação do corte no delta 0150 de col155 fica [nao verificado] (`app/ponto/tests/test_inventario_escala.py:424–448`, `app/ponto/turnos.py:1229–1236,1356–1376`, `app/docs/BACKLOG.md:746,2299`, `causas_diff_comp10.md:19`).  
VAO-DA-JORNADA-JUIZ | REGRA-ALVO: — | nenhum: a obra centraliza a decisão do vão inclusivo de 6 h com impacto zero declarado (`app/docs/BACKLOG.md:2318`, `app/docs/TICKETS.md:1205–1206`, `app/ponto/motor_calculo_v2.py:2583–2614`).

| Obra pousada | Casos ou linhas que deveria ter movido | Estado na HEAD |
|---|---|---|
| FERIADO-UM-JUIZ | **Nenhum.** A cura unifica a classificação da dobra pelo ciclo, com emissão nova desde a comp. 11. CMP-03 registra outro defeito, a dobra apesar da compensação integral (`app/docs/BACKLOG.md:2274`, `app/ponto/calculador/regras.py:398–432`, `app/folha/export.py:383–397`, `app/docs/FILA.md:20`). | Sem alvo. CMP-03 segue em `skip` (`app/folha/tests/test_inventario_competencia.py:216–248`). |
| FERIADO-SEM-LIMITE | **Nenhum.** A cura retira da dobra o minuto já indenizado como intervalo suprimido. A amostra atribui 0200 à dobra do 12×36 e ao lançamento fixo, e 0243 ao método do DP (`app/docs/BACKLOG.md:2087`, `app/ponto/motor_calculo_v2.py:3531–3538`, `causas_diff_comp10.md:18,20`). | Sem alvo. Efeito no DIFF pós-pouso [nao verificado]. |
| FERIADO-L097-MOTOR | **Nenhum comprovado.** A obra libera o par em feriado elegível com escala certa. O DIFF de frota da obra registra +62,40 h de HE100 feriado em nove vínculos da emp. 2 na comp. 10. A amostra 0200 é de 12×36, ciclo excluído da liberação (`app/docs/BACKLOG.md:2275`, `app/ponto/motor_calculo_v2.py:1607–1624`, `app/docs/RELATO.md:18214`, `causas_diff_comp10.md:18`). | Conciliação TXT × DP e prova de frota após o primeiro recálculo [nao verificado] (`app/docs/RELATO.md:18227`). |
| ESCALA-NAO-DESCREVE | **Nenhum.** A obra publica propostas de correção do cadastro. O achado de pausa na folga é do pareador, e o de atestado na folga é da sobreposição de ausência (`app/docs/BACKLOG.md:2772`, `app/escala/services/cadastro_realidade.py:794–804,1053–1069`, `app/docs/FILA.md:19,24`). | Sem alvo. Os dois achados seguem em `skip` (`app/ponto/tests/test_inventario_escala.py:424`, `app/ponto/tests/test_inventario_ausencia.py:68`). |
| INTERVALO-PRE-ASSINALADO | **Nenhum comprovado.** A obra trata intervalo cadastrado sem batida, com aplicação da comp. 11 em diante. A amostra 0243 registra o método do DP; a configuração de `intervalo_indenizavel` nos dias da amostra fica [nao verificado] (`app/docs/BACKLOG.md:2799`, `causas_diff_comp10.md:20`). | Sem alvo. O BACKLOG registra o pouso e o RELATO registra que o merge não tocou o motor. Na cópia, o ramo do 12×36 calcula o suprimido pelo intervalo real (`app/docs/BACKLOG.md:2799`, `app/docs/RELATO.md:19137`, `app/ponto/motor_calculo_v2.py:2973–2985`). |
| E4C-F5-FALTA | **Nenhum.** E4C-F5-82-FALTA corrige o destino do cartão e a guarda de reabertura. AUS-05 mede a lavra do furo, e a amostra 8792 registra decisão pendente e cadastro (`app/docs/BACKLOG.md:2158`, `app/docs/RELATO.md:755`, `app/chamados/models.py:2624`, `app/ponto/tests/test_inventario_ausencia.py:105–143`, `causas_diff_comp10.md:22`). | Sem alvo. AUS-05 segue em `skip` (`app/ponto/tests/test_inventario_ausencia.py:105`). |
| RAMO2-HERANCA | **Nenhum comprovado.** A cura corrige a herança entre pares na virada. FOL-12 usa um plantão e tem skip por normais. O −0,18 h de reflexo de DSR de col297 aparece no DIFF de frota da obra; as linhas de reflexo do DIFF TXT × DP ficam sem quantidade comparável nessa unidade (`app/docs/BACKLOG.md:2293`, `app/ponto/motor_calculo_v2.py:2583–2614`, `app/folha/tests/test_inventario_folha.py:315–329`, `app/docs/RELATO.md:18901,19098`, `diff_dp_comp10.md:142–153`). | Sem alvo. Efeito na conciliação TXT × DP [nao verificado]. |

## 04/12 22:53 · sessao fe6725ac9cbd · - · - · origem=Ronald (tmux)

Nenhum alvo confirmado pelo critério estrito nas sete pousadas. Efeito pós-pouso no DIFF TXT × DP [nao verificado]. `causas_diff_comp10.md:17–25` [nao verificado]

| Obra | Casos ou linhas atribuíveis | Estado na HEAD |
|---|---|---|
| FERIADO-UM-JUIZ | Nenhum. A obra unifica a dobra em feriado de folga, fora do 12×36. A falha de compensação é outra regra e a amostra da 0200 é 12×36. `app/docs/BACKLOG.md:2274`, `app/ponto/calculador/regras.py:403–432`, `app/docs/FILA.md:20`, `causas_diff_comp10.md:18` | Sem caso atribuível. |
| FERIADO-SEM-LIMITE | Nenhum. O motor retira da dobra o suprimido já indenizado, enquanto a amostra da 0243 aponta método fixo do DP e os dois dias nomeados são da competência 11. `app/docs/BACKLOG.md:2087`, `app/ponto/motor_calculo_v2.py:3531–3538`, `causas_diff_comp10.md:20` | Sem caso atribuível. |
| FERIADO-L097-MOTOR | Nenhum confirmado. O motor libera feriado em folga com escala certa nos ciclos elegíveis. A amostra da 0200 é 12×36 e a 0150 não identifica dias de feriado elegíveis. O recálculo da obra moveu nove vínculos na competência 10, +62,40 h em HE100 feriado, sem identificação da interseção com o DIFF DP. `app/docs/BACKLOG.md:2275`, `app/ponto/motor_calculo_v2.py:1613–1624`, `app/docs/RELATO.md:18214`, `causas_diff_comp10.md:18–19` | [nao verificado] para o DIFF DP pós-pouso. |
| ESCALA-NAO-DESCREVE | Nenhum. A obra propõe correção de cadastro a partir de órfãs recorrentes. Os achados da bateria sobre folga são pausa do template consumindo a saída e atestado sobrescrevendo a folga declarada. `app/docs/BACKLOG.md:2772`, `app/escala/services/cadastro_realidade.py:794–804,1053–1058`, `app/docs/FILA.md:19,24` | Sem caso atribuível. |
| INTERVALO-PRE-ASSINALADO | Nenhum confirmado. A 0243 não identifica a combinação de intervalo cadastrado, sem batidas, e flag de não indenizar. O BACKLOG restringe a aplicação à competência 11 em diante e o RELATO registra que o merge listado não alterou o motor. `app/docs/BACKLOG.md:2799`, `app/docs/RELATO.md:19137`, `app/ponto/motor_calculo_v2.py:900–905,2973–2982`, `causas_diff_comp10.md:20` | [nao verificado] para o DIFF DP pós-pouso. |
| E4C-F5-FALTA | Nenhum. A E4C-F5-82-FALTA cura eleição da disputa, guarda da reabertura e ordenação de perguntas. O furo com pergunta aberta da bateria falha na lavra do dia. `app/docs/BACKLOG.md:2158`, `app/docs/RELATO.md:755`, `app/chamados/models.py:2593–2601`, `app/docs/FILA.md:25` | Sem caso atribuível. |
| RAMO2-HERANCA | Nenhum. A obra corrige a atribuição de dois pares pelo vão de até seis horas. O teste da virada do corte usa um par e pula por falta de normais no TXT. O reflexo DSR medido na competência 10 tem vínculo conhecido na sonda da obra, mas o DIFF DP traz reflexos sem comparável FM/TXT. `app/docs/BACKLOG.md:2293`, `app/ponto/motor_calculo_v2.py:2583–2614`, `app/folha/tests/test_inventario_folha.py:315–329`, `app/docs/RELATO.md:18901,19098`, `diff_dp_comp10.md:142–153` | [nao verificado] para o DIFF DP pós-pouso. |

## 04/12 22:53 · sessao f60882508f81 · - · - · origem=Ronald (tmux)

RAMO2-B-EM-TURNO-QUE-CRUZA | REGRA-ALVO:  | nenhum: a obra preserva o trabalhado e o noturno da cauda após o marco quando o turno cruza a meia-noite; a amostra de 0025 registra escala fixa e batidas, e a de 0150 deixa a autorização de HE a confirmar. app/docs/PROMPTS.md:3052; app/ponto/motor_calculo_v2.py:1867–1916,2957–2999; causas_diff_comp10.md:17,19,25.

PAR-PELO-TURNO | REGRA-ALVO:  | nenhum: a obra unifica o dia do par e retira o corte de previsto + 4 h; o skip da bateria é a saída absorvida pela pausa do template, e o efeito sobre a rubrica 0150 de col155 na captura está [nao verificado]. app/docs/BACKLOG.md:746,2109,2299; app/ponto/turnos.py:1219–1236,1356–1376,1430–1457,3034–3045; app/ponto/tests/test_inventario_escala.py:424–448; causas_diff_comp10.md:19,25.

VAO-DA-JORNADA-JUIZ | REGRA-ALVO:  | nenhum: a obra centraliza a regra do vão inclusivo de 6 h com impacto zero declarado. app/docs/BACKLOG.md:2318; app/docs/TICKETS.md:1205–1206; app/ponto/motor_calculo_v2.py:2583–2614.

## 04/12 22:53 · sessao 12311729d943 · - · - · origem=Ronald (tmux)

DIA-DA-BATIDA-JUIZ-UNICO | REGRA-ALVO: — | nenhum: a obra unifica o dia e o universo das batidas apuráveis; o cenário de virada pula pela rubrica de normais e o ensaio que retrata uma batida falha no aviso ao DP (`app/docs/RELATO.md:11`; `app/ponto/turnos.py:2971`; `app/folha/tests/test_inventario_folha.py:315`, `:324`, `:364`, `:373`, `:420`; `app/docs/FILA.md:22`).

RAZAO-DA-SOBRA | REGRA-ALVO: — | nenhum: a obra registra a razão e o instante da sobra e publica os turnos abertos pelo escritor único; a falha de lavratura registrada é a perda do furo de um dia previsto com pergunta aberta, e a amostra do DIFF deixa a causa estrutural [nao verificado] (`app/docs/BACKLOG.md:2187`, `:2188`; `app/docs/RELATO.md:13`; `app/ponto/services/cartorio.py:750`; `app/ponto/services/fechamento.py:1169`; `app/ponto/tests/test_inventario_ausencia.py:105`, `:143`; `app/docs/FILA.md:25`; `causas_diff_comp10.md:24–25`).

E4B-SCA-25-COBRANCA-INDEVIDA | REGRA-ALVO: — | nenhum: a obra encerra chamado ainda vivo após absolvição pela célula; os ensaios próximos verificam o furo de um chamado válido, zero emissão em ausência ou retenção de célula acusadora sem chamado (`app/docs/BACKLOG.md:2505`; `app/chamados/reconciliador.py:1103`, `:1161`; `app/ponto/tests/test_inventario_ausencia.py:117–143`, `:214–221`, `:279–292`; `app/folha/tests/test_inventario_competencia.py:460–472`).

OS6-BOTAO-DO-DIA | REGRA-ALVO: — | nenhum: a obra publica o destino de Validar ou Decidir por data na gaveta do Retrato; o teste de retenção verifica os dias incluídos e a conciliação mede retenções e rubricas, sem evidência de botão sem destino (`app/docs/BACKLOG.md:2319`; `app/chamados/services/tarefa_do_dia.py:791`, `:818–873`; `app/folha/retrato_folha.py:1067`; `app/folha/tests/test_inventario_competencia.py:460–472`; `causas_diff_comp10.md:14–25`).

## 04/12 22:52 · sessao 1d2a08999cbb · SUITE-POR-IMPACTO · construtor · origem=Code

Implementei o recibo único de nove campos em `logs/suites.log` na raiz viva. A VM e a pista usam o mesmo escritor. O motivo da volta fica na própria linha, e as inteiras de pré-opus e pouso seguem pelas rotas existentes. [bin/recursos.sh:106](/home/ronald/wt-codex-suite-por-impacto-224040/bin/recursos.sh:106) [bin/suite.sh:368](/home/ronald/wt-codex-suite-por-impacto-224040/bin/suite.sh:368) [bin/suite.sh:850](/home/ronald/wt-codex-suite-por-impacto-224040/bin/suite.sh:850)

O ESTADO lê recibos de cinco e nove campos e compara rodadas e testes de inteiras e seleções por pouso nas duas janelas de 24 horas. [bin/suite_impacto_estado.py:15](/home/ronald/wt-codex-suite-por-impacto-224040/bin/suite_impacto_estado.py:15) [nao verificado]

**Verificação local.** Os quatro casos novos falharam na base pelas asserções esperadas. Com a cura, `Ran 67 tests in 22.322s`, `OK`, rc 0. O selo adjacente `test_suite_sh.sh` também saiu com rc 0. A execução local usou dublês e remapeou os caminhos ignorados das fixtures para temporários em `bin/`. [r.md:19](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:19) [nao verificado]

Os testes falharam com cada mutante aplicado: retirar a chamada do escritor na VM, retirar a chamada na pista, esvaziar o motivo capturado da volta e contar recortes como seleções no leitor. [r.md:12](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:12) [nao verificado]

Entreguei o relato em [r.md](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:1) e a mensagem de commit em [msg_c1.txt](/home/ronald/wt-codex-suite-por-impacto-224040/app/msg_c1.txt:1). O primeiro efeito numa volta operacional segue [nao verificado]. A certificação cabe ao Code e ao opus verificador. [r.md:23](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:23) [nao verificado]

## 04/12 22:48 · sessao 7fa6eb4a2fcf · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Entreguei a cura c6 na cópia. O `_rec` voltou a fechar antes da ressuscitação, com autorização do mesmo juiz CSF e com contador e rejulgamento preservados. O consumidor voltou a entregar a folga reescrita à porta canônica, inclusive com lavra humana `trabalhou` para cobrança sem marcos nomeados. O C12 usa a identidade de S37 na BASE, o D2 passou com seis fechos e o `MAPA.md` foi regenerado pelo gerador. `app/ponto/services/cartorio.py:1623`, `app/chamados/reconciliador.py:1618`, `app/ponto/supra_juiz.py:584`, `app/chamados/tests/e4b_c12_verificar.py:144`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:457`, `app/docs/MAPA.md:184`

- **Mutante da ordem** — move o `_rec` para depois da ressuscitação. O teste falha porque o fio é religado. `app/mut_c6.json:3`, `app/ponto/tests/test_e4b_c5_sem_banco.py:302`
- **Mutante da folga** — retira a folga reescrita da consulta de células do evento. O teste falha porque a retratação esperada não ocorre. `app/mut_c6.json:10`, `app/ponto/tests/test_e4b_c5_sem_banco.py:171`

Passaram 50 testes dirigidos. Os 21 mutantes do manifesto reconstituído falharam por asserção em memória. O gerador usou os totais de portas versionados. A contagem pelo resolvedor Django, os quatro casos ORM da triagem e a suíte inteira ficam **[nao verificado]**. O comando local parou no import de `django.core`. `app/r.md:7`, `:11`, `:12`, `app/manage.py:11`

Entregáveis: [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:1), [msg_c6.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/msg_c6.txt:1) e [mut_c6.json](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/mut_c6.json:1).

## 04/12 22:45 · sessao ef7c502b2ef5 · R1-SEM-DONO-2611 · leitura · origem=Code

RESUMO: achado 65 | proximo: encaminhar os 28 complementos às obras indicadas | onde: app/docs/BACKLOG.md:836  
leis lidas: L-032 (`app/docs/LEIS.md:80`), L-084 (`app/docs/LEIS.md:116`), L-085 (`app/docs/LEIS.md:117`), L-099 (`app/docs/LEIS.md:122`), L-114 (`app/docs/LEIS.md:154`), L-115 (`app/docs/LEIS.md:153`).

**65 de 65 dias com obra responsável pelo encaminhamento.** São 30 atribuições do anexo, 7 enquadramentos adicionais em escopo existente e 28 complementos. As 65 linhas ficam no placar `ESTRUTURA`. A entrega é o conteúdo de `r.md` nesta resposta. A publicação em `logs/r1remede/` fica `[nao verificado]`. `app/docs/RELATO.md:523,1894,9018,9601` · `app/docs/BACKLOG.md:824,836` · `r1_sem_dono_ja_0412_2240.txt:1`

### O que sustenta cada classe dos 35

- **`e6_zero_esp_trabalho` — 6 dias.** O E6 atribui cada bloco à data civil da primeira batida e lê zero quando o dia não tem chave de minutos. O espelho pode ter um parcial fechado na chave do turno. Para col037 em 05/10, há registro do par pós-pausa que explica os 241 min do espelho. Para col382 em 30/09, há registro nominal da cauda e dos 364 min numa divergência entre grade e ata. A proveniência do valor lido em 04/12 e o deslocamento exato dos pares nos demais dias ficam `[nao verificado]`. `app/ponto/calculador/nucleo.py:235–246` · `app/ponto/management/commands/e6_oraculo.py:263–269,342–372` · `app/ponto/turnos.py:609–622,719–741` · `app/ponto/turnos.py:267–277` · `app/docs/RELATO.md:2291,9008` · `app/docs/RELATO-ARQUIVO.md:36283–36307`
- **`esp_zero_e6_trabalho` — 4 dias.** O E6 forma um par e encontra minutos. Do outro lado, o realizado soma os turnos daquele `data_turno` com fecho. Sem turnos, retorna `None`, e o comando tenta `pago_h`. Sem valor nas duas fontes, o dia é pulado. Portanto há um zero lido nos quatro dias, e a origem exata desse zero fica `[nao verificado]`. Col348 tem uma obra nominal de intermitente sem convocação, com nexo para 11/10 `[nao verificado]`. `app/ponto/calculador/nucleo.py:235–246` · `app/ponto/turnos.py:609–622,719–741,756–771` · `app/ponto/management/commands/e6_oraculo.py:263–269,342–372` · `app/docs/BACKLOG.md:1499,2490` · `r1_dono_20261204.txt:12,22,37,80`
- **`diverge_10_60` — 9 dias.** O E6 soma pares adjacentes. O realizado usa o fecho do turno e a pausa reconhecida pelo juiz ou a janela declarada na célula. Isso explica as assinaturas de pausa da tabela. Col369 tem registro do vão interno pago no espelho. Col864 tem a mesma assinatura em feriado, com a causa por chave `[nao verificado]`. O `−10` impresso de col114 em 08/11 preserva a classe porque o teste de tolerância precede o arredondamento. `app/ponto/calculador/nucleo.py:235–252` · `app/ponto/turnos.py:734–771,798–865` · `app/ponto/services/espelho.py:265–273` · `app/ponto/management/commands/e6_oraculo.py:362–372,400–404` · `app/docs/RELATO.md:9020,9646` · `r1_dono_20261204.txt:23,35,51`
- **`diverge_acima_60` — 16 dias.** O limite junta mecanismos diferentes. Há pareamento posicional documentado, indícios de atribuição da madrugada e um caso candidato de soma versus exibição. A tabela aponta o ramo por chave. Onde o recorte só mostra os totais, a causa de origem fica `[nao verificado]`. `app/ponto/management/commands/e6_oraculo.py:362–378` · `app/ponto/calculador/nucleo.py:214–246` · `app/ponto/services/espelho.py:624–647,734–757` · `app/docs/RELATO.md:1894,1908,5048` · `r1_dono_20261204.txt:28–36,47–81`

### Erros do `e6_oraculo`

- **Os 15 do anexo têm fundamento para a fila `ORACULO-E6-43-DEFEITOS`, pela linha `EV-NA-BRECHA-1611`.** São 13 de col252 pela assinatura de pausa pré-assinalada, nas linhas R14–21 e R58–62, e dois pelo carimbo de corte, col909 em 11/11 e col922 em 02/11. Nos 13, o E6 soma só os pares e prescinde da janela cadastrada. Nos dois cortes, o defeito verificável é que o próprio E6 deixou um bloco ímpar. O valor correto do dia fica `[nao verificado]` nos dois. Em col909, `831` fica fora de `245–374`. Em col922, `419` cabe em `282–479`. `app/docs/BACKLOG.md:824` · `app/docs/GRADE-MESTRA.md:303` · `app/docs/RELATO.md:523,4341,5047` · `app/ponto/calculador/nucleo.py:214–252` · `app/ponto/management/commands/e6_oraculo.py:393–403` · `r1_dono_20261204.txt:14–21,58–62,75,78`
- **Dos 35, mais 7 têm atribuição sustentada ao instrumento.** A sonda anterior atribuiu a divergência ao E6 em col114 15/11, col130 29/10, col220 10/11, col874 22/10 e col996 10/11. As cinco chaves permanecem no recorte de 04/12. O ramo exato por chave na rodada de 04/12 fica `[nao verificado]`. Para col478 25/09 e col854 04/10, o histórico registra pares `E/E` de 465 e 395 segundos. O pareamento posicional do E6 soma esses pares como trabalho e reproduz os pisos impressos de 8 e 7 min. `app/docs/RELATO.md:1894,9018,9601` · `app/ponto/calculador/nucleo.py:235–246` · `app/ponto/management/commands/e6_oraculo.py:401–404` · `r1_dono_20261204.txt:28,34,52–53,57,73,81`
- **O instrumento também é candidato** para col252 18–19/11 pela mesma assinatura dos 13, para col112 21–22/10 pelo dossiê de pareamento e para col746 24/09 pela sequência `E/E/S/S` registrada na fixture. O replay exato dessas cinco chaves fica `[nao verificado]`. Para col922 em 01/11, o diagnóstico anterior aponta soma versus exibição do sistema, com nexo para `1382 × 68` em 04/12 `[nao verificado]`. `app/docs/RELATO.md:1908,4877,5048,8788` · `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:319–326` · `app/ponto/calculador/nucleo.py:235–252` · `r1_dono_20261204.txt:32,47–48,63–64,77`

### Texto dos complementos

| Obra existente | Linhas ESTRUTURA do anexo de 04/12 | Complemento |
|---|---|---|
| MOTOR-LE-O-TURNO — `app/docs/BACKLOG.md:2448` | R10–11, R29–30, R66 | Incluir os cinco pares dia–colaborador em que a chave do E6 fica sem minutos e o espelho tem realizado positivo, para conferir a origem e o dia do parcial. |
| O195 — `app/docs/BACKLOG.md:1612` | R25 | Incluir o confronto dos 364 min de col382 em 30/09 entre a cauda atribuída pelo juiz, o realizado lido e a chave civil do E6. |
| O54 / E1-sem-previsão — `app/docs/BACKLOG.md:1499` · `app/core/espelho_verdade.py:60–61` | R12, R37, R80 | Incluir os três espelhos zerados com par positivo no E6, identificando a célula, o turno fechado e a fonte do zero em cada chave. |
| INTERMITENTE-SEM-CONVOCACAO — `app/docs/BACKLOG.md:2490` | R22 | Incluir col348 em 11/10 para verificar se a célula do intermitente explica o espelho zero diante do par de 665 min do E6. |
| R1-ESTRUTURA-91 — `app/docs/BACKLOG.md:1929` | R23, R26–27, R35 | Incluir as duas assinaturas de `−60` em feriado e os dois pares de `+11/+13`, com o papel das batidas e a pausa declarada por chave. |
| ORACULO-E6-43-DEFEITOS, via EV-NA-BRECHA-1611 — `app/docs/BACKLOG.md:824` | R32, R47–48, R63–64 | Incluir as cinco chaves candidatas, conferindo o pareamento posicional de col746 e col112 e a pausa pré-assinalada de col252. |
| EV-NA-BRECHA-1611 — `app/docs/BACKLOG.md:824` | R51, R74 | Incluir col114 em 08/11 e col884 em 08/11 para identificar os papéis das batidas internas e a origem dos descontos de pausa. |
| MOTOR-LE-O-TURNO-DIA-DO-PAR — `app/docs/BACKLOG.md:2077` | R56, R69 | Incluir os dois dias de oito batidas na conferência de pertencimento dos pares de madrugada entre dia civil, dia do turno e chave do E6. |
| O54 / E3-geometria — `app/docs/BACKLOG.md:1499` · `app/docs/RELATO.md:5048` | R31, R36, R67, R77, R79 | Incluir os cinco dias no confronto entre turnos somados no realizado, turnos exibidos e pares do E6, preservando a hipótese nominal de soma versus exibição de col922. |

### Tabela final dos 65 dias

`R` é a linha `ESTRUTURA` de `r1_dono_20261204.txt`, também usada como referência na coluna **Linha do anexo** de `estrutura_por_obra_20261204.md`. As datas são de 2026 e a competência é a seção da sonda. `B` = `app/docs/BACKLOG.md`, `REL` = `app/docs/RELATO.md`, `E6` = `app/ponto/management/commands/e6_oraculo.py`, `N` = `app/ponto/calculador/nucleo.py`, `T` = `app/ponto/turnos.py`, `ESP` = `app/ponto/services/espelho.py`, `M` = `app/ponto/motor_calculo_v2.py` e `JHE` = `app/ponto/janela_he.py`. `s` indica complemento nesta leitura. `r1_dono_20261204.txt:2,10–38,46–82` · `app/docs/LEIS.md:77,122,154`

| Comp | Colab | Data | Classe | Causa e linha ESTRUTURA | Obra dona | Compl. |
|---:|---|---|---|---|---|:---:|
| 10 | col037 | 10-05 | `e6_zero_esp_trabalho` | R:10 · Parcial pós-pausa de 241 no espelho, piso 0 na chave E6. Posição do par no E6 `[nao verificado]`. REL:2291,9008 · N:235–246 · T:719–741 | MOTOR-LE-O-TURNO · B:2448 | s |
| 10 | col037 | 10-09 | `e6_zero_esp_trabalho` | R:11 · Espelho 241, E6 sem minutos na chave. Par e dia de origem `[nao verificado]`. E6:350–372 · N:235–246 · T:719–741 | MOTOR-LE-O-TURNO · B:2448 | s |
| 10 | col129 | 10-12 | `esp_zero_e6_trabalho` | R:12 · Par de 779 no E6, realizado lido 0 em aberto. Fecho e fonte do zero `[nao verificado]`. N:235–246 · T:719–741 · E6:263–269 | O54 / E1-sem-previsão · B:1499 | s |
| 10 | col218 | 10-15 | `e6_zero_esp_trabalho` | R:13 · Parcial de 105 em aberto. O caso nominal é a cauda da madrugada que o filtro da ata retirava pela data civil. M:707–716,2517–2532 · E6:350–372 | R1-A-i-FILTRO-DATA-CIVIL · B:1863 | n |
| 10 | col252 | 09-23 | `diverge_10_60` | R:14 · Pausa pré-assinalada, `+46`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 09-24 | `diverge_10_60` | R:15 · Pausa pré-assinalada, `+46`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 09-25 | `diverge_10_60` | R:16 · Pausa pré-assinalada, `+48`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 09-28 | `diverge_10_60` | R:17 · Pausa pré-assinalada, `+46`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 10-01 | `diverge_10_60` | R:18 · Pausa pré-assinalada, `+45`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 10-02 | `diverge_10_60` | R:19 · Pausa pré-assinalada, `+48`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 10-06 | `diverge_10_60` | R:20 · Pausa pré-assinalada, `+46`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col252 | 10-09 | `diverge_10_60` | R:21 · Pausa pré-assinalada, `+48`. N:245–252 · T:756–764 · REL:523,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col348 | 10-11 | `esp_zero_e6_trabalho` | R:22 · Par E6 de 665, espelho 0 em folga. Convocação e fecho do turno `[nao verificado]`. N:235–246 · T:719–741 · E6:263–269 · B:2490 | INTERMITENTE-SEM-CONVOCACAO · B:2490 | s |
| 10 | col369 | 10-12 | `diverge_10_60` | R:23 · Feriado, espelho igual ao vão de 476 e E6 soma 416. Histórico registra pausa interna agregada ao trabalho e diverge sobre os tipos gravados. T:734–771,798–865 · N:245–252 · REL:9020,9646 | R1-ESTRUTURA-91 · B:1929 | s |
| 10 | col382 | 09-21 | `diverge_acima_60` | R:24 · Plantão cujo marco de início é da véspera, embora a entrada seja após meia-noite. Delta de 389 registrado. T:248–265 · M:2582–2586 · B:1525,1629 | O76 · B:1525 | n |
| 10 | col382 | 09-30 | `e6_zero_esp_trabalho` | R:25 · Cauda historicamente atribuída em chaves diferentes, com os mesmos 364 min no gravado. Fonte dos 364 no espelho de 04/12 `[nao verificado]`. T:267–277 · N:235–246 · `app/docs/RELATO-ARQUIVO.md:36290–36307` | O195 · B:1612 | s |
| 10 | col451 | 09-23 | `diverge_10_60` | R:26 · Par E6 inteiro de 718, parcial do espelho 707. Origem dos 11 min `[nao verificado]`. N:235–246 · T:734–771 | R1-ESTRUTURA-91 · B:1929 | s |
| 10 | col451 | 09-25 | `diverge_10_60` | R:27 · Par E6 inteiro de 718, parcial do espelho 705. Origem dos 13 min `[nao verificado]`. N:235–246 · T:734–771 | R1-ESTRUTURA-91 · B:1929 | s |
| 10 | col478 | 09-25 | `diverge_acima_60` | R:28 · E6 soma `E/E` de 465 s, que imprime 8 min. A borda posicional mantém a segunda `E` no vão do dia. N:235–246 · T:638–732 · REL:9018,9601 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col515 | 10-09 | `e6_zero_esp_trabalho` | R:29 · Espelho 244 com piso 0, em aberto. Par e dia de origem `[nao verificado]`. E6:350–372 · N:235–246 · T:719–741 | MOTOR-LE-O-TURNO · B:2448 | s |
| 10 | col515 | 10-11 | `e6_zero_esp_trabalho` | R:30 · Espelho 245 com piso 0, em aberto. Par e dia de origem `[nao verificado]`. E6:350–372 · N:235–246 · T:719–741 | MOTOR-LE-O-TURNO · B:2448 | s |
| 10 | col723 | 10-08 | `diverge_acima_60` | R:31 · Espelho 440 dentro do intervalo numérico 345–500. Diferença entre pares do E6 e soma dos turnos, origem dos 95 min `[nao verificado]`. N:235–252 · T:719–771 | O54 / E3-geometria · B:1499 | s |
| 10 | col746 | 09-24 | `diverge_acima_60` | R:32 · Fixture nominal `E/E/S/S`, com papéis internos definidos pela ata. O E6 soma os pares adjacentes. Replay do piso 193 `[nao verificado]`. N:245–246 · `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:319–326` | ORACULO-E6-43-DEFEITOS · B:824 | s |
| 10 | col841 | 10-20 | `diverge_acima_60` | R:33 · Caso nominal de pausa deslocada, órfã na ata, com 681 min no juiz. ESP:265–273 · T:734–771,798–865 · B:1892 | ATA-X-TURNO-PAUSA · B:1892 | n |
| 10 | col854 | 10-04 | `diverge_acima_60` | R:34 · E6 soma `E/E` de 395 s, que imprime 7 min. A borda posicional mantém a segunda `E` no vão do dia. N:235–246 · T:638–732 · REL:9018,9601 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 10 | col864 | 10-12 | `diverge_10_60` | R:35 · Feriado, espelho e teto 509, piso 449. Vão interno de 60 excluído pelo E6. Reconhecimento desse vão como pausa pela célula `[nao verificado]`. N:235–252 · T:734–771 | R1-ESTRUTURA-91 · B:1929 | s |
| 10 | col876 | 09-21 | `diverge_acima_60` | R:36 · Quatro batidas no recorte e piso 665 contra parcial 550. Pareamento e fecho que geraram a diferença `[nao verificado]`. N:235–252 · T:609–622,734–771 | O54 / E3-geometria · B:1499 | s |
| 10 | col988 | 10-10 | `esp_zero_e6_trabalho` | R:37 · Par de 180 no E6, espelho 0 em aberto. Fecho e fonte do zero `[nao verificado]`. N:235–246 · T:719–741 · E6:263–269 | O54 / E1-sem-previsão · B:1499 | s |
| 11 | col037 | 11-14 | `e6_zero_esp_trabalho` | R:46 · Espelho 241, chave E6 sem minutos. Caso nominal do complemento já registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col112 | 10-21 | `diverge_acima_60` | R:47 · Par posicional E6 de 838 contra 546 do espelho. Pareamento é a hipótese nominal, nexo `[nao verificado]`. N:235–246 · T:719–771 · REL:1908 | ORACULO-E6-43-DEFEITOS · B:824 | s |
| 11 | col112 | 10-22 | `diverge_acima_60` | R:48 · Par posicional E6 de 835 contra 541 do espelho. Pareamento é a hipótese nominal, nexo `[nao verificado]`. N:235–246 · T:719–771 · REL:1908 | ORACULO-E6-43-DEFEITOS · B:824 | s |
| 11 | col113 | 10-30 | `e6_zero_esp_trabalho` | R:49 · Espelho 242, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col113 | 11-01 | `e6_zero_esp_trabalho` | R:50 · Espelho 241, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col114 | 11-08 | `diverge_10_60` | R:51 · Em relação ao teto 499, o espelho está 60 abaixo e o piso E6 está 70 abaixo. Pausa aposta pela célula e ramo exato `[nao verificado]`. O delta impresso `−10` é arredondado. N:245–252 · T:756–764 · E6:362–372,401 · REL:1908 | EV-NA-BRECHA-1611 · B:824 | s |
| 11 | col114 | 11-15 | `diverge_10_60` | R:52 · Feriado, espelho e teto 499, piso 440. Sonda anterior atribui ao pareamento E6 frente ao realizado. Ramo de 04/12 `[nao verificado]`. N:214–246 · T:719–771 · REL:1894 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col130 | 10-29 | `diverge_acima_60` | R:53 · Parcial 335 contra o piso 672. Sonda anterior atribui ao pareamento E6 frente ao realizado. Ramo de 04/12 `[nao verificado]`. N:214–246 · T:719–771 · REL:1894 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col200 | 10-29 | `e6_zero_esp_trabalho` | R:54 · Espelho 180, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col200 | 11-02 | `e6_zero_esp_trabalho` | R:55 · Espelho 180, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col200 | 11-03 | `diverge_acima_60` | R:56 · `420 × 598`, oito batidas. Há par civil de 03/11 atribuído pelo juiz a 02/11. Vínculo desse par com os `+178` `[nao verificado]`. N:235–246 · T:1253–1274 · M:2582–2586 · REL:1908,2139 | MOTOR-LE-O-TURNO-DIA-DO-PAR · B:2077 | s |
| 11 | col220 | 11-10 | `diverge_acima_60` | R:57 · Parcial 337 contra o piso 430. Sonda anterior atribui ao pareamento E6 frente ao realizado. Ramo de 04/12 `[nao verificado]`. N:214–246 · T:719–771 · REL:1894 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col252 | 11-09 | `diverge_10_60` | R:58 · Pausa curta documentada e janela pré-assinalada, `+46`. N:245–252 · T:756–764 · REL:4341,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col252 | 11-10 | `diverge_10_60` | R:59 · Pausa curta documentada e janela pré-assinalada, `+47`. N:245–252 · T:756–764 · REL:4341,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col252 | 11-11 | `diverge_10_60` | R:60 · Pausa curta documentada e janela pré-assinalada, `+48`. N:245–252 · T:756–764 · REL:4341,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col252 | 11-13 | `diverge_10_60` | R:61 · Pausa curta documentada e janela pré-assinalada, `+46`. N:245–252 · T:756–764 · REL:4341,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col252 | 11-17 | `diverge_10_60` | R:62 · Pausa curta documentada e janela pré-assinalada, `+45`. N:245–252 · T:756–764 · REL:4341,5047 | ORACULO-E6-43-DEFEITOS · B:824 | n |
| 11 | col252 | 11-18 | `diverge_10_60` | R:63 · `550 × 596–610`: vão menos piso 14, vão menos espelho 60. Mesma assinatura de pausa, marcações e célula `[nao verificado]`. N:245–252 · T:756–764 · REL:1908 | ORACULO-E6-43-DEFEITOS · B:824 | s |
| 11 | col252 | 11-19 | `diverge_10_60` | R:64 · `554 × 599–613`: diferenças impressas de 14 e 59 frente ao teto. Mesma assinatura de pausa, marcações e célula `[nao verificado]`. N:245–252 · T:756–764 · REL:1908 | ORACULO-E6-43-DEFEITOS · B:824 | s |
| 11 | col296 | 11-02 | `e6_zero_esp_trabalho` | R:65 · Espelho 345, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col302 | 11-20 | `e6_zero_esp_trabalho` | R:66 · Espelho 296, piso 0 em aberto. Par e dia de origem `[nao verificado]`. E6:350–372 · N:235–246 · T:719–741 · REL:1908 | MOTOR-LE-O-TURNO · B:2448 | s |
| 11 | col334 | 11-17 | `diverge_acima_60` | R:67 · Parcial 300 contra piso 682. Posicionamento dos pares, fecho e papel da célula `[nao verificado]`. N:235–252 · T:609–622,719–771 | O54 / E3-geometria · B:1499 | s |
| 11 | col382 | 11-10 | `e6_zero_esp_trabalho` | R:68 · Espelho 418, chave E6 sem minutos. Parcial de madrugada nominal no registro anterior. E6:350–372 · N:235–246 · REL:2291 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col382 | 11-11 | `diverge_acima_60` | R:69 · `437 × 854`, oito batidas. Dossiê aponta madrugada. O efeito da relavra nessa chave e o par que explica `+417` ficam `[nao verificado]`. N:235–246 · T:1253–1274 · M:2582–2586 · REL:1908,1932 | MOTOR-LE-O-TURNO-DIA-DO-PAR · B:2077 | s |
| 11 | col516 | 10-23 | `e6_zero_esp_trabalho` | R:70 · Espelho 361, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col727 | 11-10 | `e6_zero_esp_trabalho` | R:71 · Espelho 307, chave E6 sem minutos. Caso nominal registrado. E6:350–372 · N:235–246 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col841 | 11-16 | `e6_zero_esp_trabalho` | R:72 · Espelho 178, piso 0. Caso nominal de mudança de chave pelo dia da jornada. N:235–246 · T:248–298 · B:2448 | MOTOR-LE-O-TURNO · B:2448 | n |
| 11 | col874 | 10-22 | `diverge_acima_60` | R:73 · Espelho 667 contra par E6 de 383. Sonda anteri

[truncado em 20000 de 22765 caracteres]

## 04/12 22:40 · sessao 4514c0adb6e4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte e o selo do diagrama com Django | onde: app/manage.py:11  
leis lidas: LEI-AKITA e selo de conduta (CLAUDE.md:8 e :58), zonas invioláveis (CLAUDE.md:118), RED-CERTO (CLAUDE.md:224), L-085 (app/docs/LEIS.md:117), L-113 (app/docs/LEIS.md:155), L-126 (app/docs/LEIS.md:147).

### Recomposição f27

- Resolvi os dois conflitos, com **zero marcadores** na varredura de `app/` e `bin/`. O fechamento conserva os dois juízos de vínculo da virada e as células de borda da main. A obra filtra os dois lotes por `batidas_apuraveis` e entrega ao motor as recusas da ata junto com o corte da virada. A disputa usa o lote efetivo antes do recorte por fatia, incluindo a geometria quando ela completa a borda. `app/ponto/services/fechamento.py:251`, `app/ponto/services/fechamento.py:370`, `app/ponto/services/fechamento.py:383`, `app/ponto/services/fechamento.py:404`.
- Conferi na main recomposta a composição de `dia_da_jornada`, os limites da carga e o `agora` da passada. O evento continua deduplicando competências pelos dias já julgados, com a revogação de HE no atomic do ato. `app/ponto/services/fechamento.py:436`, `app/ponto/services/fechamento.py:778`, `app/ponto/services/fechamento.py:796`, `app/ponto/services/fechamento.py:2014`, `app/ponto/services/fechamento.py:2029`.
- No motor, comparei os hunks dos dois deltas desde `34be83b7b` por linha. **Nenhum fica a até 30 linhas**. A menor distância na árvore resolvida é **306 linhas**, entre a linha 711 da obra e a 1017 da main. Sobreviveram o uso dos segundos da batida apurável e a recusa de atas concorrentes, assim como a atribuição da jornada na virada e a herança pelo vão. `app/ponto/motor_calculo_v2.py:610`, `app/ponto/motor_calculo_v2.py:704`, `app/ponto/motor_calculo_v2.py:711`, `app/ponto/motor_calculo_v2.py:1017`, `app/ponto/motor_calculo_v2.py:2611`.

### Medida e RED

- Rodei `core.medida_turno_do_par.censo(os.getcwd())` a partir de `app/`. A função real mediu **9 pareadores, 72 derivações, A1=6, A2=15, B1=69 e B2=187**, com 52 funções na composição e 788 arquivos lidos. Conferi com a saída os cinco registros da catraca. O selo civil acusou ocorrências herdadas da main e entradas obsoletas. Atualizei os endereços exatos e a reexecução passou. `app/core/medida_turno_do_par.py:446`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:255`, `app/core/tests/test_medida_turno_do_par.py:347`, `app/ponto/tests/test_contract_no_batida_date.py:530`.
- **RED novo.** O teste da virada passou na árvore resolvida e falhou na main e no mutante em memória. O mutante troca `batidas_apuraveis(None, batidas=batidas_da_geometria)` por `batidas_da_geometria`. A asserção falha porque a marca retratada das 00h chega aos juízos de vínculo. `app/ponto/services/fechamento.py:255`, `app/ponto/tests/test_premarcacao_sem_marcos.py:130`, `app/ponto/tests/test_premarcacao_sem_marcos.py:153`.
- **RED preservado da main.** O teste de herança em tupla passou na árvore resolvida. Na base e no mutante que troca `yield from bindings(left, right)` por `yield left, value`, o detector levantou `LookupError` por deixar de reconhecer a herança na linha 11 da fixture. `app/core/tests/test_medida_turno_do_par.py:504`, `app/core/medida_turno_do_par.py:278`, `app/core/medida_turno_do_par.py:327`.

### Execução e entrega

- A catraca completa e os selos estruturais selecionados passaram em modo host, incluindo a reexecução do registro civil. A matriz do Resolver passou nos 15 casos após alimentar, no dublê, a dependência de eleição trazida pela main. **Não rodei a suíte Django dos 47 módulos**. O `manage.py` parou ao importar `django.core`. Nos testes de eventos, 45 casos passaram e o caso que exige o `atomic` do Django ficou pendente. `app/core/tests/test_medida_turno_do_par.py:32`, `app/ponto/tests/test_contract_no_batida_date.py:530`, `app/ponto/tests/test_resolver_passa_na_frente.py:174`, `app/manage.py:11`, `app/ponto/tests/test_juiz_unico_eventos.py:453`.
- O gerador em memória reproduziu `ARQUITETURA.mmd` e o conteúdo de `MAPA.md` fora da linha 238, que depende do resolvedor Django e fica **[nao verificado]**. No ambiente da suíte, a partir de `app/`, confira com `PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py gerar_diagrama --check`. Se houver divergência, o mesmo comando sem `--check` regenera os dois arquivos. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/management/commands/gerar_diagrama.py:911`, `app/docs/MAPA.md:238`.
- Mensagem de commit entregue com o censo de leitores e o padrão **Identity Map** da f26. [app/msg_f27.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-223003/app/msg_f27.txt:12) [nao verificado]

## 04/12 22:39 · sessao 01d936a8f27c · SUITE-POR-IMPACTO · leitura · origem=Code

RESUMO: achado | proximo: gravar o recibo de cada rodada em logs/suites.log | onde: bin/suite.sh:827 e bin/suite.sh:943  
leis lidas: SUITE-IMPACTO-EFEITO-0412-2235, fatia 1 em leitura, recibo único e inteira obrigatória no pré-opus e no pouso (`suite_impacto_efeito_0412_2235.txt:1`, anexo). Aval original em `app/docs/PROMPTS.md:3471`.

**Desde 04/12 às 16:33, há 0 voltas comprovadas e 0 seleções menores que a inteira comprovadas.** A sonda retornou 0 arquivos `*.porque` e 0 lançadores correspondentes em `logs/` com mtime posterior ao corte. O total real de voltas e a ocorrência de uma seleção efetiva estão **[nao verificado]**. A chamada direta pode apagar o único arquivo com o motivo da seleção. Com o dado fornecido, **nao ha como provar pelo disco**. (`evidencia.txt:1` e `evidencia.txt:3`, anexo. [bin/suite.sh:260](/home/ronald/codex_ws/cb5725b1947dbd0aeed1b789017b3a87da156bc0/bin/suite.sh:260), [bin/suite.sh:276](/home/ronald/codex_ws/cb5725b1947dbd0aeed1b789017b3a87da156bc0/bin/suite.sh:276))

### 1. Onde a decisão deixa rastro

- `suite.sh --volta` captura a decisão em stdout e encaminha stderr para `VOLTA_PORQUE`. O seletor registra `INTEIRA <- <motivo>` ou `mapa=… testes_da_base=N/T` e um motivo por módulo selecionado. Sem `VOLTA_PORQUE`, o shell cria um temporário, copia seu conteúdo para stderr e **apaga o arquivo na linha 276**. Com a variável definida, o arquivo fica no caminho escolhido pelo chamador. [bin/suite.sh:260](/home/ronald/codex_ws/cb5725b1947dbd0aeed1b789017b3a87da156bc0/bin/suite.sh:260), [bin/vizinhos_da_volta.py:27](/home/ronald/codex_ws/cb5725b1947dbd0aeed1b789017b3a87da156bc0/bin/vizinhos_da_volta.py:27), [bin/suite_impacto.py:262](/home/ronald/codex_ws/cb5725b1947dbd0aeed1b789017b3a87da156bc0/bin/suite_impacto.py:262), [bin/suite_impacto.py:272](/home/ronald/codex_ws/cb5725b1947dbd0aeed1b789017b3a87da156bc0/bin/suite_impacto.py:272)
- O wrapper usa `<saída>.porque`, copia o conteúdo para `<saída>.log` junto do `testes_rc` e da contagem de labels, acrescenta RC e tempo total e cria `<saída>.fim`. O caminho vem do terceiro argumento. O modo final também pode escrever `INTEIRA <- motivo final` sem consultar o seletor. Além disso, `--seco` já passou pela decisão quando sai, e uma lista que cobre toda a descoberta pode virar `volta-inteira`. Para provar o efeito, falta um registro durável que ligue a decisão ao escopo executado, à obra, à rodada e ao `Ran N` comparável ao da inteira. (`bin/volta_intermediaria.sh:18`, `bin/volta_intermediaria.sh:39`, `bin/volta_intermediaria.sh:53`, `bin/volta_intermediaria.sh:68`, `bin/suite.sh:313`, `bin/suite.sh:331`, `bin/suite.sh:349`)

### 2. Quem chama

| Entrada | Chamadores encontrados na cópia |
|---|---|
| `bin/suite.sh --volta` | A única chamada operacional explícita encontrada é `bin/volta_intermediaria.sh:42`, no ramo de três argumentos. Os selos exercitam a entrada em `bin/tests/test_suite_motivo.sh:89`, `bin/tests/test_suite_motivo.sh:111`, `bin/tests/test_suite_rota_pista.sh:249` e `bin/tests/test_suite_impacto.py:722` e `:759`. |
| `bin/volta_intermediaria.sh` | As invocações explícitas encontradas são dos selos, com executores de teste, em `bin/tests/test_volta_intermediaria_rc.sh:20` e `:56` e `bin/tests/test_suite_impacto.py:666`. A skill e o contrato orientam o uso pela sessão na volta do meio. (`.claude/skills/suite-e-pistas/SKILL.md:20`, `app/docs/RELATO.md:751`) |

A busca na cópia não encontrou disparo operacional explícito da volta em hook, cron, wrapper Codex ou disjuntor. O pre-push e o vigia agendado têm caminhos próprios de teste. O wrapper executa `codex exec` e pode armar a ACORDA, que executa um `lanca.sh` declarado em `logs/<OBRA>/PROXIMO.md`. Os lançadores efetivamente armados na VM, inclusive os anteriores ao corte de mtime, estão **[nao verificado]**. (`bin/hooks.sh:70`, `bin/pre-push.sh:142`, `app/config/crons.py:296`, `bin/vigia_arvore.sh:83`, `.claude/settings.json:68`, `bin/disjuntor.py:3447`, `bin/codex_pergunta.sh:593`, `bin/codex_pergunta.sh:1074`, `bin/acorda.py:129`, `bin/acorda.py:144`)

### 3. `logs/suites.log` e o ponto de gravação

- **Nenhum escritor operacional encontrado na cópia.** A única escrita encontrada é a do fixture em `bin/tests/test_suite_impacto.py:836`. O RELATO descreve um escritor antigo em `trava_teste.sh`, mas o código atual da trava só atualiza o dono da vez e executa o comando recebido. Na pista, `suite.sh` imprime `RECIBO PISTA` e o log do job no stdout. Na VM, remove o temporário usado para recolher o RC. (`app/docs/RELATO.md:7495`, `bin/trava_teste.sh:35`, `bin/suite.sh:788`, `bin/suite.sh:937`)
- **Formato atual do leitor.** Uma linha TSV com exatamente cinco campos: `fim_epoch<TAB>executor<TAB>job<TAB>escopo<TAB>rc`. `executor` aceita `pista3`, `pista` ou `vm`. `job` é obrigatório, `escopo` aceita `inteira` ou `recorte`, e `rc` aceita `0` ou `1`. O leitor deduplica por `(executor, job)`, exige o marco das duas janelas e hoje exibe só inteiras por pouso. Motivo, obra, número de testes e duração exigem ampliar o leitor junto com o escritor, **no mesmo `logs/suites.log`**. (`bin/suite_impacto_estado.py:14`, `bin/suite_impacto_estado.py:28`, `bin/suite_impacto_estado.py:46`, `bin/suite_impacto_estado.py:59`)
- **Onde gravar na fatia 2.** Usar o mesmo escritor nos dois pontos de saída de `suite.sh`: na pista, com os dados do job coletados em `_rp_executa`, antes da saída da rota na linha 827. Na VM, depois de recolher o RC real e antes da saída na linha 943. Gravar na raiz que o ESTADO lê, inclusive se o `suite.sh` de pouso vier de outra cópia. Registrar o escopo efetivo, a origem e o motivo da decisão, a obra e o número e a duração dos testes da linha `Ran N tests in …`. Isso permite distinguir recorte de impacto, `--only` explícito e inteira decidida na volta, preservando a inteira de pré-opus e de pouso. (`bin/suite.sh:266`, `bin/suite.sh:331`, `bin/suite.sh:659`, `bin/suite.sh:779`, `bin/suite.sh:817`, `bin/suite.sh:827`, `bin/suite.sh:937`, `bin/pista_certifica.sh:108`, `bin/relato.sh:49`, `bin/gerar_estado.py:323`, `suite_impacto_efeito_0412_2235.txt:1`, anexo)

## 04/12 22:35 · sessao eec4b8da90cc · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

O teste da c16 cobre duas empresas na mesma competência e no mesmo memo. Em ambas as ordens de consulta, a guardada recebe `True` e a livre recebe `False`. [Teste existente](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:38) [nao verificado]

- **RED local, `rc=1`.** O mutante `memo_sem_empresa` trocou em memória `chave = (empresa_id, *competencia)` por `chave = competencia`. A segunda consulta herdou a resposta da primeira e a asserção falhou nas duas ordens. [Saída RED](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:17) [nao verificado]
- **GREEN local, `rc=0`.** Os três testes do arquivo passaram com a chave de produção intacta. [Saída GREEN](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:91) [nao verificado]

A mensagem de commit está em [msg_c16.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c16.txt:1). Certificação pelo Code e pelo opus verificador pendente [nao verificado]. [nao verificado]

## 04/12 22:35 · sessao f1e8e75be390 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 11 | proximo: volta c6 (A=11 B=0 C=0) | onde: app/ponto/services/cartorio.py:1623  
leis lidas: LEI-AKITA (`CLAUDE.md:8–28`), L-007, L-020, L-061 e L-073 (`app/docs/LEIS.md:65`, `:71`, `:95`, `:100`), E4B-DESENHO-0412-2120 (`app/docs/CORTES.md:522`) e suite antes do opus (`.claude/skills/cura-e-selos/SKILL.md:44`).

| Falha do anexo | Classe | Prova |
|---|---|---|
| `test_RED_um_subTest_por_sitio` | A | Chega ao `IndexError` na busca de S37. `app/chamados/tests/test_e4b_c12_selo.py:25`, `app/chamados/tests/e4b_c12_verificar.py:92` |
| `test_RED_base_acusa_cada_sitio_S_pelo_id` | A | A sobreposição chega ao mesmo `IndexError`. A busca usa a árvore atual antes de trocar a identidade pela da base. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:40`, `app/chamados/tests/e4b_c12_verificar.py:144–152` |
| `test_base_nao_acusa_como_escritor_novo_o_arquivo_de_onde_um_sitio_saiu` | A | A mesma busca interrompe o teste antes da checagem de `outros`. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:49–50`, `app/chamados/tests/e4b_c12_verificar.py:92` |
| `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | A | A busca também dá `IndexError` sem sobreposição. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:55`, `app/chamados/tests/e4b_c12_verificar.py:92` |
| `test_D2_so_fech_e_porm_chamam` | A | O AST conta cinco fechos na obra e seis na base e na `main`. O fecho retirado é `_rec`. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:424–459`, `f1c850b97:app/ponto/services/cartorio.py:1627`, `app/ponto/services/cartorio.py:1623` |
| `test_MORDE_a_ORDEM_…` | A | O anexo registra zero reconciliados e um fio ressuscitado. O diff põe a retratação depois da ressuscitação. `app/ponto/tests/test_o261_cobrado_le_o_fio.py:416–420`, `app/ponto/services/cartorio.py:1720`, `:1929–1949` |
| `test_RED6_P4_dia_rejulgado_no_B53b_conta_uma_vez` | A | Usa a mesma fixture e para em zero reconciliados, antes das asserções de rejulgamento e contagem. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:238–253` |
| `test_red_2_editar_dia_entrega_a_folga` | A | O evento existe, mas o chamado segue `('em_analise', '')`. A edição mantém a lavra humana `trabalhou`, que fica fora do filtro novo. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:275–284`, `:320–328`, `app/chamados/reconciliador.py:1616–1619` |
| `test_red_2_intervalo_frota_sem_recalculo` | A | O evento chega com a folga reescrita e o chamado fica vivo. O consumidor perdeu o ramo que recolhia a folga pelos carimbos de reescrita. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:275–284`, `:295–308`, `37819248d:app/chamados/reconciliador.py:1619–1622`, `app/chamados/reconciliador.py:1616–1619` |
| `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | A | O `--check` compara os dois artefatos e o anexo aponta divergência no `MAPA.md`. `app/core/tests/test_selo_diagrama_do_codigo.py:44–47`, `app/core/management/commands/gerar_diagrama.py:919–927`, `app/docs/MAPA.md:184` |
| `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | A | O teste restaura o `.mmd` na linha 96 e a checagem da linha 98 ainda encontra a divergência no `MAPA.md`. `app/core/tests/test_selo_diagrama_do_codigo.py:85–98`, `app/docs/MAPA.md:184` |

**S37 e B5.3b.** S37 é o quarto sítio de texto idêntico no corpo do cartório. O diff removeu `_rec`, deixando três candidatos para o índice `3`. O mesmo `_rec` executava antes do bloco que religa o fio. Na obra, o bloco ainda pula chamados já encerrados, mas a retratação de CSF só é chamada depois da lavra, abaixo da ressuscitação. O anexo prova a regressão de ordem. A recusa específica da tentativa tardia fica **[nao verificado]**. `app/chamados/tests/e4b_c12_sitios.json:269–307`, `app/chamados/tests/e4b_c12_verificar.py:84–92`, `f1c850b97:app/ponto/services/cartorio.py:1627`, `app/ponto/services/cartorio.py:1689–1694`, `:1720`, `:1929–1949`.

**Aresta do diagrama.** A aresta nova é `a cobranca sem furo pode ser executada pelo sistema?` → `ponto/supra_juiz.py::pode_executar_csf`. O commit da obra `ea1da446f` muda a chave em `JUIZES['chamado']`, e `mapa_cobertura()` publica essa relação. O `MAPA.md` ainda tem a pergunta anterior, sobre resposta sem veredito. A comparação em memória confirmou o `.mmd` idêntico e essa troca no `MAPA.md`. A contagem de portas Django ficou fora da comparação local **[nao verificado]**. `app/core/juizes.py:316`, `app/core/management/commands/gerar_diagrama.py:781`, `:799–804`, `:849–851`, `app/docs/MAPA.md:184`.

**Volta c6.** Recompor sozinho preserva as mudanças que causam as falhas. A base `f1c850b97` e a `main` `e02cebaa3` têm `_rec` e a catraca de seis fechos. A `main` também conserva a chave antiga de `pode_executar_csf`. Nenhum commit ausente da `main` explica os 11 casos. Os pontos do traceback estão identificados na tabela, e uma causa de ambiente ou intermitência fica **[nao verificado]**. `f1c850b97:app/ponto/services/cartorio.py:1627`, `e02cebaa3:app/ponto/services/cartorio.py:1627`, `e02cebaa3:app/core/juizes.py:316`.

1. Corrigir a ordem no cartório para que o fecho autorizado pela lavra preceda a ressuscitação do mesmo chamado. Preservar o contador, o rejulgamento e as guardas do juiz CSF. `app/ponto/services/cartorio.py:1689–1694`, `:1929–1951`, `app/docs/CORTES.md:522`.
2. Voltar a consumir a **folga reescrita** entregue pelo evento, inclusive com lavra humana preservada. Usar a porta canônica de retratação e manter as guardas próprias do CSF. `37819248d:app/chamados/reconciliador.py:1619–1651`, `app/chamados/reconciliador.py:1616–1631`, `:555–569`.
3. Alinhar C12 e D2 ao fecho que a C6 deixar. Preservar a identidade histórica de S37 no teste de base e a prova dos dois fechos locais de D2. Regenerar o `MAPA.md` pelo gerador. `app/chamados/tests/e4b_c12_verificar.py:144–155`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:418–420`, `:457–464`, `app/core/management/commands/gerar_diagrama.py:920–934`.

Depois da C6, recompor sobre `e02cebaa3` e rodar a inteira pre-opus no hash resultante. O verde da suíte e qualquer efeito em produção ficam **[nao verificado]**. `.claude/skills/suite-e-pistas/SKILL.md:15–22`, `.claude/skills/cura-e-selos/SKILL.md:44–45`.

## 04/12 22:33 · sessao 68952ea82a16 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar o par na mesma sombra e comparar DiaPago (resultado [nao verificado]) | onde: logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2  
leis lidas: LEI-AKITA 2 e 8 (`CLAUDE.md:14`, `CLAUDE.md:29`), banco sombra (`CLAUDE.md:150`), L-095 (`app/docs/LEIS.md:113`), L-110 (`app/docs/LEIS.md:136`)

```python
# diff_ramo2b_diapago_frota.py
# Entrada de --rodar em logs/sombra/: bin/sombra.sh:615-625.
# O wrapper repõe a lavra antes da sessão da sonda (bin/sombra.sh:621-624).
import json
import sys
from datetime import timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from core.feriados import feriados_do_colab
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento


ANO = 2026
MESES = (10, 11, 12)
UM_DIA = timedelta(days=1)
CAMPOS_HORAS = tuple(
    campo for campo in dia_pago.CAMPOS_DIA if campo.startswith("horas_")
)
CAMPOS_DIA = (*CAMPOS_HORAS, "horas_extras", "horas_reflexo_dsr")
CAMPOS_AJUSTE = dia_pago.CAMPOS_AJUSTE
CAMPOS_MES = sorted(
    campo.name
    for campo in FechamentoMensal._meta.fields
    if campo.get_internal_type() in {
        "FloatField", "DecimalField", "IntegerField",
        "PositiveIntegerField", "SmallIntegerField", "PositiveSmallIntegerField",
    }
    and campo.name not in {"id", "mes", "ano"}
)


class ErroSonda(RuntimeError):
    pass


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    captura = {}

    def colher(objeto, retornar_objeto):
        # A apuração corrente entrega o objeto local em app/ponto/services/fechamento.py:1280.
        # A leitura do gravado entrega outro objeto em app/ponto/services/fechamento.py:714-715.
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals
            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
                    janela_feriados=(dados["_fer_ini"], dados["_fer_fim"]),
                    feriados=set(dados["feriados"]),
                    # Ligação do escritor motor em app/ponto/services/fechamento.py:1344-1370.
                    insumos=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                    ),
                )
        return forma_original(objeto, retornar_objeto)

    with patch.object(fechamento, "_forma_da_leitura", new=colher):
        leitura = recalcular(
            mes, ANO, colaborador_ids=[cid], somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente no retorno")
    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("fechamento sem captura da apuração corrente")

    return leitura[cid], captura


def montar_diario(mes, captura):
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **_filtros: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )
    colab = captura["colab"]
    # Os dois métodos interceptados estão em app/ponto/services/dia_pago.py:394-395.
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(colab, mes, ANO, versao="motor", **captura["insumos"])

    por_data = {linha.data: linha for linha in linhas if linha.tipo == DiaPago.TIPO_DIA}
    ajustes = [linha for linha in linhas if linha.tipo == DiaPago.TIPO_AJUSTE]
    if len(ajustes) != 1 or len(por_data) + 1 != total or total != len(linhas):
        raise ErroSonda("materialização do DiaPago incompleta ou duplicada")

    ini, fim = captura["janela"]
    datas = sorted(set(por_data) | {ini + i * UM_DIA for i in range((fim - ini).days + 1)})
    fer_ini, fer_fim = captura["janela_feriados"]
    feriados = captura["feriados"]
    vizinhos = {vizinho for dia in datas for vizinho in (dia - UM_DIA, dia + UM_DIA)}
    for dia in sorted(vizinhos):
        if not fer_ini <= dia <= fer_fim:
            feriados.update(feriados_do_colab(colab, dia, dia))

    diario = {}
    for dia in datas:
        linha = por_data.get(dia)
        horas = {
            campo: float(getattr(linha, campo, 0.0))
            for campo in CAMPOS_HORAS
        }
        horas["horas_extras"] = dia_pago.rubricas_do_dia(linha)["minutos_extra"] / 60
        horas["horas_reflexo_dsr"] = None
        diario[dia.isoformat()] = {
            "borda_feriado": dia - UM_DIA in feriados or dia + UM_DIA in feriados,
            "rubricas": horas,
        }
    return diario, ajustes[0]


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise ErroSonda("use uma sessão autocommit configurada para sombra_db")

    erros = 0
    ok = 0
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo sombra/juliani")

        # Universo definido em app/ponto/services/fechamento.py:487-548.
        # recalcular_fechamento_mes usa esse queryset em app/ponto/services/fechamento.py:658-663.
        frota = {
            mes: tuple(
                fechamento.universo_da_competencia(mes, ANO)
                .order_by("pk")
                .values_list("pk", flat=True)
            )
            for mes in MESES
        }
        esperados_por_mes = {mes: len(ids) for mes, ids in frota.items()}
        emitir(
            tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO,
            esperados_por_mes=esperados_por_mes, campos_dia=CAMPOS_DIA,
            campos_ajuste=CAMPOS_AJUSTE, campos_mes=CAMPOS_MES,
        )

        for mes, ids in frota.items():
            for cid in ids:
                etapa = "fechamento"
                try:
                    with transaction.atomic():
                        objeto, captura = apurar(mes, cid)
                        etapa = "diario"
                        dias, ajuste = montar_diario(mes, captura)
                        mensal = {}
                        for campo in CAMPOS_MES:
                            valor = getattr(objeto, campo)
                            mensal[campo] = None if valor is None else float(valor)
                        ajuste_json = {
                            campo: float(getattr(ajuste, campo)) for campo in CAMPOS_AJUSTE
                        }
                        mensal["horas_reflexo_dsr"] = ajuste_json["horas_reflexo_dsr"]
                        janela = [dia.isoformat() for dia in captura["janela"]]
                        if transaction.get_rollback():
                            raise ErroSonda("transação do colaborador marcada para rollback")
                    etapa = "JSON"
                    emitir(
                        tipo="colab", mes=mes, colab=cid, janela=janela,
                        mensal=mensal, dias=dias, ajuste=ajuste_json,
                    )
                except Exception as exc:
                    erros += 1
                    detalhe = (
                        str(exc) if isinstance(exc, ErroSonda)
                        else type(exc.__cause__ or exc).__name__
                    )
                    emitir(tipo="erro", mes=mes, colab=cid, etapa=etapa, erro=detalhe)
                else:
                    ok += 1

        transaction.set_rollback(True)

    emitir(tipo="resumo", esperados=sum(esperados_por_mes.values()), ok=ok, erros=erros)


main()
```

```python
# compara_diapago.py
# Uso: python3 compara_diapago.py main.wrapper obra.wrapper
import argparse
import json
import sys
from decimal import Decimal
from pathlib import Path


ANO = 2026
MESES = (10, 11, 12)
PREFIXO = "JSONDUMP "


def ler_wrapper(caminho):
    registros = {mes: {} for mes in MESES}
    inicio = resumo = None
    problemas = []

    if not caminho.is_file():
        return {}, registros, [f"{caminho} wrapper ausente ou inacessível [nao verificado]"]

    with caminho.open(encoding="utf-8", errors="replace") as wrapper:
        for numero, linha in enumerate(wrapper, 1):
            if not linha.startswith(PREFIXO):
                continue
            registro = json.loads(linha[len(PREFIXO):], parse_float=Decimal)
            tipo = registro["tipo"]
            local = f"{caminho}:{numero}"
            if tipo == "inicio" and inicio is None:
                inicio = registro
            elif tipo == "resumo" and resumo is None:
                resumo = registro
            elif tipo in ("colab", "erro") and registro["mes"] in registros:
                mes, cid = registro["mes"], registro["colab"]
                if tipo == "erro":
                    problemas.append(
                        f"{local} {mes:02d}/{ANO} col{cid} "
                        f"{registro['etapa']} {registro['erro']}"
                    )
                if cid in registros[mes]:
                    problemas.append(f"{local} registro duplicado de {mes:02d}/{ANO} col{cid}")
                registros[mes][cid] = registro
            else:
                problemas.append(f"{local} registro inesperado ({tipo})")

    inicio = inicio or {}
    esperados = inicio.get("esperados_por_mes", {})
    if inicio.get("ano") != ANO:
        problemas.append(f"{caminho} ano {ANO} [nao verificado]")
    for mes, por_colab in registros.items():
        esperado = esperados.get(str(mes))
        if esperado is None:
            problemas.append(f"{caminho} competência {mes:02d}/{ANO} [nao verificado]")
        elif esperado != len(por_colab):
            problemas.append(
                f"{caminho} {mes:02d}/{ANO} esperados={esperado} recebidos={len(por_colab)}"
            )

    ok = sum(r["tipo"] == "colab" for mes in registros.values() for r in mes.values())
    erros = sum(r["tipo"] == "erro" for mes in registros.values() for r in mes.values())
    if resumo is None:
        problemas.append(f"{caminho} resumo [nao verificado]")
    elif (resumo["esperados"], resumo["ok"], resumo["erros"]) != (sum(esperados.values()), ok, erros):
        problemas.append(f"{caminho} resumo divergente dos registros")

    return inicio, registros, problemas


def valores_do_dia(dia):
    if dia is None:
        return {}
    return {"borda_feriado": dia["borda_feriado"], **dia["rubricas"]}


def acumular(antes, depois, campos, totais, prefixo=""):
    mudancas = {}
    for campo in campos:
        a, b = antes.get(campo), depois.get(campo)
        if a == b:
            continue
        delta = (0 if b is None else b) - (0 if a is None else a)
        total = totais[prefixo + campo]
        total["soma_delta"] += delta
        total["contagem"] += 1
        mudancas[campo] = {"main": a, "obra": b, "delta": delta}
    return mudancas


def comparar_mes(mes, main, obra, campos_dia, campos_ajuste):
    totais = {
        campo: {"soma_delta": Decimal(0), "contagem": 0}
        for campo in (*campos_dia, *(f"ajuste.{c}" for c in campos_ajuste))
    }
    colabs_dia = set()
    colabs_ajuste = []
    primeiros = []

    # Deltas da obra menos main nos colabs presentes nos dois lados.
    # Para um dia ausente, a soma usa zero e a lista registra a presença por lado.
    for cid in sorted(main.keys() & obra.keys()):
        a, b = main[cid], obra[cid]
        if acumular(a["ajuste"], b["ajuste"], campos_ajuste, totais, "ajuste."):
            colabs_ajuste.append(cid)
        for data in sorted(a["dias"].keys() | b["dias"].keys()):
            antes, depois = a["dias"].get(data), b["dias"].get(data)
            if antes == depois:
                continue
            colabs_dia.add(cid)
            campos = acumular(valores_do_dia(antes), valores_do_dia(depois), campos_dia, totais)
            if len(primeiros) < 20:
                primeiros.append({
                    "colab": cid, "dia": data,
                    "presente_main": antes is not None, "presente_obra": depois is not None,
                    "campos": campos,
                })

    return {
        "competencia": f"{mes:02d}/{ANO}",
        "so_main": sorted(main.keys() - obra.keys()),
        "so_obra": sorted(obra.keys() - main.keys()),
        "colabs_com_dia_diferente": sorted(colabs_dia),
        "colabs_com_ajuste_diferente": colabs_ajuste,
        "por_campo": totais,
        "primeiros_20_colab_dia": primeiros,
    }


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("main_wrapper", type=Path)
    parser.add_argument("obra_wrapper", type=Path)
    args = parser.parse_args()

    inicio_main, main, erros_main = ler_wrapper(args.main_wrapper)
    inicio_obra, obra, erros_obra = ler_wrapper(args.obra_wrapper)
    if erros_main or erros_obra:
        for erro in (*erros_main, *erros_obra):
            print(erro, file=sys.stderr)
        return 2

    campos_dia = sorted({"borda_feriado", *inicio_main["campos_dia"], *inicio_obra["campos_dia"]})
    campos_ajuste = sorted(set(inicio_main["campos_ajuste"]) | set(inicio_obra["campos_ajuste"]))
    for mes in MESES:
        resultado = comparar_mes(mes, main[mes], obra[mes], campos_dia, campos_ajuste)
        print(json.dumps(resultado, ensure_ascii=False, default=str))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

## 04/12 22:30 · sessao ed86803193e4 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c29 está na cópia. O selo voltou ao perímetro Chromium/vigia, o `intake` e os 83 caminhos fora do perímetro voltaram à base, e o prompt passou a usar a mesma unidade que o vigia encerra. O inventário tem 46 arquivos de perímetro. [Relato e inventário](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:5) · [Mensagem da c29](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c29.txt:1) [nao verificado]

Os mutantes foram rejeitados por asserção:

- **Selo.** Ampliar a seleção para toda fonte ou voltar a acusar imports ordinários gerou acusações indevidas. Suprimir reexportações fez o selo perder um lançamento indireto. [RED do selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:16)
- **Restaurações.** Repor a lista de módulos da c28 fez o `intake` rejeitar um destino novo declarado em `INTENCOES`. Repor cada arquivo c28 restaurado, inclusive o `exec` do OS6, quebrou a comparação com a base. [RED das restaurações](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:17)
- **Prompt e moldes.** Repor `setsid nohup` quebrou a prova da unidade compartilhada. Reintroduzir `exec 8<` em cada molde fez o respectivo teste detectar o descritor aberto. [REDs de host](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:18) [nao verificado]
- **Vigia.** Apagar o relato da falha em `cgroup.kill` fez o teste detectar o silêncio na abertura e na escrita. Apagar o relato de cada ramo da passada, um por vez, fez falhar o caso correspondente. [REDs do vigia](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:20) [nao verificado]

Passaram 90 testes locais de selo e vigia e 2 testes de host. A verificação local usou `unittest.TestCase` no lugar de `SimpleTestCase` apenas no processo de teste, pois `django.test` estava indisponível. Suite inteira, Chromium/Node, systemd real e aprovação do opus final seguem **[nao verificado]**. [Verificação e pendências](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:23) [nao verificado]

## 04/12 22:24 · sessao 6f5c49aad454 · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: executar a suite com Django e medir os DIFFs de frota e DiaPago | onde: app/core/tests/test_medida_turno_do_par.py:115  
leis lidas: LEI-AKITA (CLAUDE.md:11, CLAUDE.md:22, CLAUDE.md:29, CLAUDE.md:59), zonas invioláveis (CLAUDE.md:118), L-097 (app/docs/LEIS.md:115), L-085 (app/docs/LEIS.md:117), L-126 (app/docs/LEIS.md:147), RED-CERTO (app/docs/PROMPTS.md:3258, app/docs/PROMPTS.md:3265), escopo do Partido (app/docs/PROMPTS.md:3087).

### Recomposição

Resolvi os cinco blocos do conflito por união. A varredura de `app/` encontrou zero marcadores. A mensagem de commit está em [app/msg_c4.txt](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/msg_c4.txt:1). Nenhum commit foi feito. [app/core/tests/test_medida_turno_do_par.py:115, app/msg_c4.txt:3]

| Bloco | Resultado da união |
|---|---|
| Contadores | A queda de B1 já medida na main foi preservada, e a porta de exportação retirou mais um item. `app/core/tests/test_medida_turno_do_par.py:18` e `:115` |
| Portas do motor e API | As duas portas e a herança ficaram nas linhas medidas da cópia. As duas ocorrências da API ficaram nas linhas trazidas pela main. `app/core/tests/test_medida_turno_do_par.py:252` |
| Exportação, oráculo e competência | `folha/porta_export.py::medir` saiu de B1 e entrou em `B2_menos_B1`. O oráculo ficou nas linhas do delta, e `competencia_fechada` ficou na linha da main. `app/core/tests/test_medida_turno_do_par.py:286` e `:423` |
| Motor | O registro mantém as saídas de B1 trazidas pela HERANCA no Comercial e no Partido, e atualiza as ocorrências da pontualidade e da atribuição mensal. `app/core/tests/test_medida_turno_do_par.py:300` |
| Relatórios e ocorrências nomeadas | A main prevaleceu nas identidades de relatórios. As três ocorrências nomeadas foram medidas novamente no motor recomposto. `app/core/tests/test_medida_turno_do_par.py:340` |

Executei `core.medida_turno_do_par.censo('.')` a partir de `app/`, a mesma função usada pelo selo. Em 787 arquivos, a c4 mediu **9 pareadores, 74 derivações de dia, A1=6, A2=15, B1=71 e B2=190**, com **3 ocorrências nomeadas**, **47 funções na composição** e zero ilegíveis. O censo da main `aa0fc4cf2`, executado sobre os fontes do hash lidos em memória, deu 75 derivações e B1=72. Os seis registros do selo conferiram com o censo final. [app/core/medida_turno_do_par.py:334, app/core/medida_turno_do_par.py:446, app/core/tests/test_medida_turno_do_par.py:115]

### HERANCA no motor

Comparei os trechos de `bf674e931..aa0fc4cf2` com os da obra aplicada sobre `aa0fc4cf2`, usando hunks sem contexto e remapeando as linhas para a cópia recomposta. As linhas adicionadas ou alteradas nos 36 hunks da main conferem com a cópia. O vão `0 <= _gap_h <= 6` está na linha 2590 da main e na 2667 da c4, com a mesma expressão. O dia resolvido pela HERANCA segue para o cálculo mensal e para o mapa publicado. [app/ponto/motor_calculo_v2.py:2667, app/ponto/motor_calculo_v2.py:2743, app/ponto/motor_calculo_v2.py:3011]

As duas intenções sobreviveram em todos os pares de trechos a até 30 linhas listados abaixo. As linhas são de `app/ponto/motor_calculo_v2.py` na c4.

| HERANCA | Delta da obra | Intenções preservadas |
|---|---|---|
| `:313` | `:281–287` | Campo do dia da jornada e leitura da base de HE. |
| `:1647–1651` | `:1657–1660` | Feriado consulta o dia resolvido. O bloqueio limpa também a base de HE. |
| `:2872` | `:2841–2843`, `:2849–2854` | DSR lê o dia da jornada. O crédito do turno aberto carrega a base dos pares fechados. |
| `:3044`, `:3105–3107` | `:3053–3058`, `:3063`, `:3065–3068`, `:3073–3082`, `:3093–3094` | No 12x36, o feriado usa o dia recebido do mensal e o cálculo separa o trecho até o marco do trabalhado integral. |
| `:3500`, `:3559` | `:3509–3514`, `:3527–3530`, `:3534–3536`, `:3539–3540`, `:3550–3551` | No Comercial, a rubrica usa o dia resolvido e a base separa a pausa até o marco da pausa do par integral. |
| `:3619` | `:3621–3625` | O Comercial agrupa pelo mapa da jornada e acumula o banco pela base da HE. |
| `:3784`, `:3788–3789`, `:3831–3834` | `:3807–3809` | O DSR usa o dia da jornada. O Plantão encaminha `dia_jornada` ao 12x36 e mantém a cauda desativada. |
| `:3845–3846` | `:3875–3877` | O 12x36 com escala encaminha o dia da jornada. O Intermitente mantém a cauda desativada. |

Atualizei o hash do selo de escopo após medir o texto das classes na main `aa0fc4cf2` e na cópia. Os corpos do Partido e do Partido Noturno coincidiram com a main. Também corrigi a referência da docstring da exportação para `MotorBase.calcular_mes`, o ponto que publica o mapa. [app/ponto/tests/test_ramo2b_c2u_escopo.py:72, app/ponto/motor_calculo_v2.py:3011, app/folha/porta_export.py:327]

### Testes e RED [nao verificado]

- **Catraca:** 36 testes passaram pelo procedimento sem Django do próprio selo. Em `942343568`, os marcadores impedem a leitura do módulo. Para obter o RED por asserção, rodei o registro da main contra a árvore recomposta. O teste dos números caiu em **74 contra 75**, e o de linhas caiu nas ocorrências divergentes. O mutante restaurou em memória a porta de exportação da main, recolocou `medir` em B1 e fez falhar os testes de números, linhas e classificação. [app/core/tests/test_medida_turno_do_par.py:32, app/core/tests/test_medida_turno_do_par.py:557, app/core/tests/test_medida_turno_do_par.py:573, app/core/tests/test_medida_turno_do_par.py:579]
- **Partido:** a execução isolada da asserção de escopo falhou com o hash de `942343568` e passou com o hash medido. O mutante substituiu em memória o corpo do `MotorTurnoPartido` pelo de `bf674e931`, retirando a HERANCA da classe. A asserção caiu novamente na comparação do hash. [app/ponto/tests/test_ramo2b_c2u_escopo.py:72, app/ponto/motor_calculo_v2.py:3171]
- **Feriado L-097:** os 9 testes de `test_feriado_l097_c11.py` passaram. O mutante retirou a chamada que limpa a base de HE quando a janela bloqueia o período. A asserção recebeu os 180 minutos e a saída anteriores onde esperava `(None, None)`. [app/ponto/tests/test_feriado_l097_c11.py:126, app/ponto/motor_calculo_v2.py:1658]
- **Suíte restante:** não rodei os 12 módulos `test_ramo2b_*.py` nem `test_porta_do_export.py` como suíte. A carga parou em `django.test` ou `django.db` ausentes. `test_feriado_um_juiz.py` iniciou 60 testes e registrou 61 erros de dependência. A execução isolada do selo de escopo está registrada acima. [app/requirements.txt:13, app/ponto/tests/test_ramo2b_c2h_saida.py:8, app/folha/tests/test_porta_do_export.py:18, app/ponto/tests/test_feriado_um_juiz.py:14]

**DIFFs do laudo c3:** impacto de frota e impacto em `DiaPago` seguem **[nao verificado]**. O dado raspado não contém os registros comparáveis, e o brief veda acesso ao banco. A pendência está registrada na cópia e alcança a lavratura das rubricas do oráculo. A certificação da suíte e dos REDs cabe ao Code e ao Opus verificador. [app/docs/RELATO.md:103, app/docs/PROMPTS.md:3240, app/ponto/services/fechamento.py:1395, CLAUDE.md:224]

## 04/12 22:23 · sessao 7bd7addfcbd7 · VAO-DA-JORNADA-JUIZ · censo · origem=Code

RESUMO: achado | proximo: extrair `vao_da_jornada` com bordas iguais e conferir o RED 480+480 | onde: app/ponto/motor_calculo_v2.py:2589  
leis lidas: LEI-AKITA e zona do motor `CLAUDE.md:8-38,70-72,118-140,152-184` · L-001 a L-007, L-020, L-025, L-061, L-073, L-084 a L-087, L-097, L-099, L-113, L-114, L-117, L-123 `app/docs/LEIS.md:59-65,76,95,100,115-119,122,138,144,154-156,271` · RAMO2-LEI-A `app/docs/CORTES.md:657` · ACHADO e borda `app/docs/TICKETS.md:1205-1206` · avais `app/docs/PROMPTS.md:3494,3497-3498,3500` · registro `app/core/juizes.py:1-14,215-228`

## 1. Mapa

| Onde | Achado |
|---|---|
| `app/ponto/motor_calculo_v2.py:2441,2583-2614` | **1 sítio executável de produção para o predicado exato.** `MotorBase.calcular_mes` mede `(entrada_local - _prev_fim).total_seconds() / 3600`, testa `0 <= _gap_h <= 6` e, quando cabível, atribui `_prev_dj`. A atribuição está na linha 2614. O antigo sítio do Partido é histórico, com borda inferior estrita registrada no ticket. `app/ponto/motor_calculo_v2.py:3126-3139` · `app/docs/TICKETS.md:1205` |
| `app/ponto/turnos.py` | **0 sítios desse predicado.** As menções às 6 h descrevem a distinção com a O93 e o envelope retirado do PDF. A guarda atual é `_vespera`, dentro de `parear_turnos`. Ela verifica se um turno já atribuído a ontem está aberto ou saiu ontem e, conforme o resultado, oferece os marcos da véspera a `_data_do_turno`. Esse julgador usa os marcos e o envelope da saída. `app/ponto/turnos.py:216-231,248-309,1253-1302,2981` |
| `app/escala/` e `app/ponto/juiz_batida.py` | **0 sítios desse predicado.** Em escala, `eh_turno_partido` compara o vão circular **previsto** com 120 min, e os 360 min de `meio_periodo` são duração da jornada. `periodos_do_dia` lê ata, DNA e cadastro para devolver períodos e intervalo daquele dia. `app/escala/servico_jornada.py:114,130-156` · `app/escala/services/meio_periodo.py:105-108,180-185` · `app/ponto/juiz_batida.py:1-18,153,311-341` |
| Testes e censo AST | `21600` e `21601` são expectativas executáveis em dois testes de borda da RAMO2. Há também um trecho sintético com o literal `6` para testar o detector AST. O censo reconhece a escrita sob o `if` com `_gap_h` e congela a ocorrência na linha 2614. A extração exige atualizar essa catraca no mesmo commit. `app/ponto/tests/test_ramo2_heranca_vao.py:366-384,847-857` · `app/core/medida_turno_do_par.py:53-62,314-324,412-425` · `app/core/tests/test_medida_turno_do_par.py:256,491-500,568-573,623-643` |

## 2. Censo fechado de escritores e leitores

| Classe | Escritor ou leitor | Efeito |
|---|---|---|
| **Mesmo predicado** | `MotorBase.calcular_mes` | Único cálculo de `_gap_h` e única escrita de `data_jornada = _prev_dj`. A data inicial vem do mapa de `data_turno`, com a data civil local para chave ausente. Dentro da faixa, a virada confirmada por ambos os juízos tem prioridade, seguida da cobertura do Partido confirmada pelas pontas. Nos demais casos dentro da faixa, vale `_prev_dj`. `app/ponto/motor_calculo_v2.py:2552-2565,2583-2617` |
| **Mesmo resultado, leitura direta** | Competência, folga trabalhada e apuração por dia | O motor atualiza o par anterior antes do `continue` e recorta `data_ini` e `data_fim` pelo dia resolvido. Consulta `EscalaColaborador.eh_dia_trabalho(data_jornada)` ou a folga semanal aplicável, alimenta `_folga_do_par`, passa `dia_jornada` a `calcular_periodo` e separa `periodos_ft`. O mapa também agrupa abertos, datas de trabalho, DSR e pontualidade. `app/ponto/motor_calculo_v2.py:2615-2639,2652-2701,2723,2785,2845-2850,2924-2925` · `app/escala/models.py:1080` |
| **Mesmo resultado, leitura por classe** | 12x36, Comercial, Partido e derivados | O 12x36 herda o laço e recebe o dia resolvido na apuração de feriado. A decisão de feriado simples do ciclo 12x36 tem regra própria. Comercial e Partido chamam o `super()` e agrupam pelo mapa publicado. No Partido, esse mapa também alimenta o cálculo de HE por dia. `app/ponto/motor_calculo_v2.py:2937,3003-3019,3117-3118,3139-3157,3270-3281,3447-3453,3490-3510,3690-3755,3804,3875` |
| **Mesmo resultado, leitura a jusante** | Fechamento por fatia, dinheiro e testemunhas | O fechamento fornece os dois juízos da virada e compõe `dia_da_jornada` por identidade do período. Leem o mapa a partição de FT, `DiaPago`, os segmentos, marcos, pontualidade e rubricas do calculador, o espelho, a API, o recorte de abertos do PDF, a conferência de exportação e o DIFF do calculador. `app/ponto/services/fechamento.py:123,345-399,416-421,1128,1360,1417` · `app/ponto/calculador/regras.py:398-406` · `app/ponto/services/dia_pago.py:109-125,151,198,250-276` · `app/ponto/calculador/alimentacao.py:73,193,239,360,529` · `app/ponto/calculador/periodo.py:592` · `app/ponto/services/espelho.py:84,418` · `app/api/views.py:1459` · `app/relatorios/pdf_espelho.py:282` · `app/folha/porta_export.py:106-108` · `app/ponto/management/commands/diff_calculador.py:214-227` |
| **Parecido, borda diferente** | RAMO2-LEI-A | O corte de feriado usa **`< 6 h`**, com o exemplo `240+300` atribuído a 20/11, e limita a RAMO2 ao item (c). Na cópia, a guarda do feriado em `:1621` recebe o dia já resolvido. A comparação inclusiva continua no laço mensal. `app/docs/CORTES.md:657` · `app/docs/PROMPTS.md:3481` · `app/ponto/motor_calculo_v2.py:1613-1624,2589-2590` |
| **Outro predicado** | Pareamento, janela de HE e guarda atual da véspera | O teto de pausa decide se um S→E é intervalo, com 3 h na Base, 0 no Partido e 8 h no Plantão. `gap_min` do Partido mede pausa reconhecida para apurar suprimido. A janela de HE lê a folga memorizada e o dia geométrico do turno. A véspera atual lê fechamento, marcos, distância ao início e envelope. `app/ponto/turnos.py:55,216-231,285-309,377-385,1295-1302,1470-1476` · `app/ponto/motor_calculo_v2.py:806,1014-1029,1680-1687,3070,3162-3186,3691` |

O leitor previsto da DIA f12 deve consultar o mesmo predicado com a última S e a próxima E. O `RELATO` registra que a f12 parou pela falta de autoridade nomeada. O conteúdo de `logs/DIA-DA-BATIDA-JUIZ-UNICO/f12/r.md` e o delta atual dessa guarda são [nao verificado]. `app/docs/RELATO.md:25,35` · `app/docs/PROMPTS.md:3494,3497`

## 3. Leis herdadas e selo

- **Valor igual.** O item (3) do QUATRO-B-0412-1335 vale pelo desempate QUATRO-C-0412-1340. Ele autoriza extrair o predicado e ligar os dois leitores. O `0 <=` e o `<= 6` ficam. `ACHADO-MOTORBASE-VAO-6H-EXATAS` está registrada **sem vez** para a questão de borda. `app/docs/PROMPTS.md:3497-3498` · `app/docs/TICKETS.md:1205-1206`
- **Dia, instante e universo.** L-085 atribui a jornada ao dia de início. L-073 exige instante ou fato encerrado. L-025 e a seção 4 definem `batidas_apuraveis`. L-020 e L-087 preservam o DNA e o papel julgado da batida. L-086 e L-097 governam feriado e HE depois da atribuição do dia. O motor exige o `!` literal e a obra segue em mão única. `app/docs/LEIS.md:76,100,115-119,271` · `CLAUDE.md:118-140,152-157` · `app/docs/PROMPTS.md:3497`
- **Selo do juiz novo.** Registrar `corte Ronald: juiz vao_da_jornada nasce` no campo `frase` da fonte **`app/docs/CORTES.json`** e regenerar **`app/docs/CORTES.md`**. O shell extrai as autoridades de `core/juizes.py`, compara com `juizes_antes_da_trava.txt` e procura a frase literal **no Markdown**. A entrada em `JUIZES['turno/marcos']` também requer regenerar `MAPA-JUIZES.md` para o selo do mapa. `app/core/juizes.py:7-14,215-228` · `app/docs/CORTES.md:3-6` · `app/docs/CORTES.json:2473-2478` · `bin/gerar_cortes.py:22-25,97-109` · `bin/tests/test_juiz_novo_tem_corte.sh:20,27-45` · `bin/tests/test_mapa_juizes.sh:2-10,42-47`
- **Portão.** O aval cobra impacto zero em toda competência aberta e rito completo de mão única. A bateria pela regra certifica o cálculo. O ticket registra uma sonda anterior com **0 vãos de 21.600 s em 44.935 pares**, de 640 colaboradores, e **1** entre 21.540 s inclusive e 21.600 s exclusive. A sonda original, a execução dos selos e o impacto desta extração são [nao verificado]. `app/docs/BACKLOG.md:2318` · `app/docs/LEIS.md:154-156` · `app/docs/TICKETS.md:1206`

## 4. Contrato de entrada

**Proposta de interface:** `vao_da_jornada(fim_do_par_anterior, entrada_nova, dia_anterior) -> date | None`. Devolve o `date` anterior como candidato quando os dois instantes existem, o dia anterior está resolvido e o vão é inclusivo. `None` indica ausência de candidato. A escolha final, com cobertura e virada, fica com o chamador. A assinatura é decisão técnica do dossiê. `app/ponto/motor_calculo_v2.py:2583-2617` · `.claude/skills/paradas-e-avais/SKILL.md:35-39`

- **Unidade e fuso.** Usar os dois `datetime` completos no fuso local do projeto, `America/Sao_Paulo`, com a normalização atual de `localizar` no motor. A subtração usa segundos totais, inclusive frações. Hoje a comparação é em horas após dividir por 3.600. Preservar essa semântica sem arredondar para minutos, tomar valor absoluto ou extrair apenas `time()`. No pareador, a data local já vem de `timezone.localtime`. `app/config/settings/base.py:94` · `app/ponto/motor_calculo_v2.py:73-79,2583-2590,2630` · `app/ponto/turnos.py:45-48`
- **Universo.** O motor pergunta entre períodos consecutivos efetivamente montados na mesma apuração, inclusive o contexto anterior ao recorte final. A porta de apuração fornece batidas ordenadas e exclui retratadas. O motor filtra os tipos e as duplicatas técnicas na entrada. A guarda f12 tem como insumos a última S e a próxima E dessa mesma natureza, por instante. `app/ponto/turnos.py:2941-2968` · `app/ponto/motor_calculo_v2.py:975-990,2526-2532,2615-2639` · `app/docs/PROMPTS.md:3494`
- **Exclusões.** Primeiro período, anterior sem dia resolvido e anterior aberto ficam sem candidato. Um período novo pode estar aberto e ainda receber o dia, pois a porta só exige sua entrada. Um vão negativo fica fora. Marcação crua de exibição, escolha de turno pelo DNA, cálculo de pausa, HE, folga e rubrica permanecem nas suas autoridades. `app/ponto/motor_calculo_v2.py:2563-2565,2583-2590,2630-2668` · `app/ponto/tests/test_ramo2_heranca_vao.py:877-887` · `CLAUDE.md:125-140`

## 5. Matriz de transições — REDs descritos

Nos REDs de borda, `D` é o dia do par anterior e `D+1` é o dia inicial do novo par pelo juízo. Cobertura e virada entram em casos próprios. Conferi em memória o bloco de produção para `−1`, `0`, `21.540`, `21.600`, `21.601` e `21.660` segundos com as duas exceções desligadas. A prova de integração é distinta dessa execução do bloco. `app/ponto/motor_calculo_v2.py:2583-2614` · `app/ponto/tests/test_ramo2_heranca_vao.py:355-384`

| RED a escrever ou reaproveitar | Resposta de hoje |
|---|---|
| **Negativo.** Entrada 1 s antes do fim anterior. | Preserva o dia inicial do novo par. Pega a remoção da borda inferior. `app/ponto/motor_calculo_v2.py:2586-2590` |
| **Zero.** Entrada exatamente na saída anterior. | Herda `D`. Pega a troca de `0 <=` por `<`. `app/ponto/motor_calculo_v2.py:2590,2613-2614` · `app/ponto/tests/test_ramo2_heranca_vao.py:370-376` |
| **5h59.** Vão de 21.540 s. | Herda `D`. `app/ponto/motor_calculo_v2.py:2589-2590,2613-2614` |
| **6h00 exatas.** Vão de 21.600 s. | Herda `D`. Pega a troca de `<= 6` por `< 6`. `app/ponto/tests/test_ramo2_heranca_vao.py:370-384,847-857` · `app/docs/TICKETS.md:1206` |
| **6h01 e 6h00m01s.** Vãos de 21.660 s e 21.601 s. | Preserva `D+1` nos dois. O caso de 1 s pega truncamento de minuto. `app/ponto/motor_calculo_v2.py:2586-2590` · `app/ponto/tests/test_ramo2_heranca_vao.py:370-376` |
| **Meia-noite e competência.** Saída 23h30 em `D`, nova entrada 05h00 em `D+1`. | Vão de 5h30. A cauda é de `D` e entra uma vez na competência que contém `D`. `app/ponto/motor_calculo_v2.py:2589-2590,2613-2614,2630-2639` · `app/ponto/tests/test_o280_bateria_da_lei.py:1700` · `app/ponto/tests/test_ramo2_heranca_vao.py:327-337` |
| **12x36.** Dois blocos entregues ao laço, com saída anterior às 04h30 e volta às 05h30. | Ambos ficam em `D`. Se o pareador entregar o plantão como período único, o bloco já vem com `D`. Conferir o dia e os minutos pelo laço mensal. `app/ponto/motor_calculo_v2.py:2583-2590,2613-2614,2937` · `app/ponto/tests/test_ramo2_heranca_vao.py:340-353` |
| **Partido.** Cauda admissível, cobertura fechada independente e pausa declarada de 7 h. | A cauda admissível herda `D`. A cobertura com fim anterior em `D` e novo par reconhecido pelas duas pontas conserva `D+1`. A pausa de 7 h pode continuar em `D` pelo `data_turno` já dado pelos marcos. `app/ponto/motor_calculo_v2.py:2552-2561,2586-2598,2611-2614` · `app/ponto/tests/test_ramo2_heranca_vao.py:455-466` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:98-108,140-158` |
| **Virada de vínculo e anterior aberto.** Repetir com os dois juízos confirmando as pontas, com um juízo divergente e com saída anterior ausente. | Os dois juízos concordando dão o dia novo. Divergência preserva a herança dentro da faixa se não houver cobertura. Anterior aberto deixa o novo par com seu dia inicial. `app/ponto/motor_calculo_v2.py:2601-2614,2630` · `app/ponto/tests/test_ramo2_heranca_vao.py:859-887` |

**RED de integração da DIA.** O `RELATO` registra `S22h/S06h/E08h/S16h`, com `960+0` onde a prova pede `480+480`. O vão descrito entre 06h e 08h é de 2 h, dentro da faixa. Reproduzir pela porta de apuração e comparar os dois períodos, seus donos e minutos antes/depois. A extração mantém o predicado verdadeiro nesse vão. O resultado integrado na cópia e as entradas completas do laudo são [nao verificado]. Em separado, a RAMO2-LEI-A tem a prova de feriado `240+300` no dia 20/11. `app/docs/RELATO.md:11,19786,19840` · `app/docs/PROMPTS.md:3500` · `app/docs/CORTES.md:657` · `app/ponto/motor_calculo_v2.py:2589-2614`

## 6. Padrão nomeado

**`padrao=juiz unico`**, alias de **Single Writer Principle** no glossário. Uma função responde pelo vão. Motor e guarda da véspera consultam essa função, e os leitores de dinheiro e apresentação consomem o dia publicado. `app/docs/GLOSSARIO.md:12` · `app/docs/LEIS.md:60,144` · `app/core/juizes.py:1-14` · `app/docs/PROMPTS.md:3497`

## 7. Arquivos tocados × obras em voo

**Escopo de construção identificado.** `app/core/juizes.py` para a autoridade e sua declaração, `app/ponto/motor_calculo_v2.py` para substituir a comparação inline e `app/ponto/turnos.py` na integração da guarda com a DIA. Acompanha a fatia o registro em `CORTES.json`, a geração de `CORTES.md` e `MAPA-JUIZES.md`, e a atualização do detector e da catraca em `app/core/medida_turno_do_par.py` e `app/core/tests/test_medida_turno_do_par.py`. Os REDs de comportamento têm recortes existentes em `app/ponto/tests/test_ramo2_heranca_vao.py` e `app/ponto/tests/test_motor_partido_dia_do_turno.py`. A extração proposta é uma comparação pura, sem `try/except` novo. `app/docs/PROMPTS.md:3497` · `app/core/juizes.py:215-228` · `app/ponto/motor_calculo_v2.py:2583-2614` · `app/ponto/turnos.py:1253-1302` · `bin/gerar_cortes.py:22-24` · `bin/tests/test_mapa_juizes.sh:42-47` · `app/core/medida_turno_do_par.py:53-62` · `app/core/tests/test_medida_turno_do_par.py:568-573` · `app/ponto/tests/test_ramo2_heranca_vao.py:355-384` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:98-108`

| Obra | Cruzamento e encaixe |
|---|---|
| **RAMO2-B-EM-TURNO-QUE-CRUZA** | **Mesmo arquivo, trechos distintos no delta lido.** Comparei a cópia com `/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542`. O bloco da herança é idêntico por AST, `app/ponto/motor_calculo_v2.py:2588-2614` na cópia e `:2665-2691` na wt. A RAMO2-B muda janela de saída, base de HE e crédito de pares fechados do dia aberto. No `calcular_mes`, seu delta aparece depois do laço de atribuição. Dá para recompor os trechos e conferir na árvore integrada. O `RELATO` aponta como pendências de `final_c3` o DIFF de frota, `DiaPago` em sombra e a linha LEI-AKITA. `wt/app/ponto/motor_calculo_v2.py:1900-2013,2833-2854,3053-3094` · `app/docs/RELATO.md:103,1087` |
| **DIA-DA-BATIDA-JUIZ-UNICO** | **Cruzamento direto na guarda** `app/ponto/turnos.py:1253-1302`, onde o novo leitor se integra. No motor, CINCO-RESPOSTAS deu à DIA os sítios históricos `623/715`, na montagem pela ata, e reservou o sítio histórico `2608` à obra do vão. A prova `480+480` cruza as duas. O encaixe é disponibilizar a autoridade uma vez e coordenar a chamada da guarda com a DIA. O hunk final da DIA é [nao verificado]. `app/ponto/motor_calculo_v2.py:621-637,707-715,2589-2614` · `app/docs/RELATO.md:11,25,35` · `app/docs/PROMPTS.md:3500` |
| **PAR-PELO-TURNO** | **Cruzamento semântico confirmado.** O teto que a PAR altera em `turnos.py:66-82,1430-1454` também alimenta o envelope da véspera pelo caminho `:216-231`. O `RELATO` registra que ampliar a carga acionou a herança mensal e levou o par de 21/10 de **8 h a 0 h** na volta antiga. Conferir esse RED na recomposição e evitar duas mudanças independentes na guarda. O hunk atual da c7 no motor é [nao verificado]. `app/docs/BACKLOG.md:2109` · `app/docs/RELATO.md:155,16265,16851,1907` · `app/ponto/motor_calculo_v2.py:2588-2639` |

O pré-requisito RAMO2-HERANCA-VAO consta como pousado às 20:25 no `RELATO`. O anexo PUXA-POS-RAMO2-0412-2215 manda puxar esta obra e a RAMO2-B, com PAR c7 depois da RAMO2-B. A ordem está no anexo fornecido. O `deploy.stamp` é [nao verificado]. `app/docs/RELATO.md:20022` · `app/docs/BACKLOG.md:2318` · `.claude/skills/paradas-e-avais/SKILL.md:35-39`

## 8. Perguntas de lei

**0 = abre.** O QUATRO-0412-1310 já respondeu a pergunta da guarda sobre evidência de fim. QUATRO-B e QUATRO-C já fixaram autoridade, escopo e inclusão das bordas. A L-085, sozinha, **não responde porque** atribui ao início uma jornada já identificada. A L-073, sozinha, **não responde porque** exige julgamento por instante ou fato encerrado e deixa em aberto o tamanho do vão. A RAMO2-LEI-A, sozinha, **não responde porque** seu `< 6 h` pertence ao recorte de feriado. Célula soberana e lâmpada, sozinhas, **não respondem porque** entregam os marcos e o papel da batida. O corte específico resolve o predicado desta fatia. O `480+480` fica como prova de integração, e a medição de impacto zero fica pendente. `app/docs/RELATO.md:11,25,35` · `app/docs/PROMPTS.md:3494,3497-3498,3500` · `app/docs/LEIS.md:95,100,117,119,138,271` · `app/docs/CORTES.md:657` · `CLAUDE.md:174-184`

## 04/12 22:22 · sessao 2c369e3e725e · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a inteira pre-opus e conferir o RED-CERTO | onde: app/relatorios/pdf_espelho.py:228  
leis lidas: LEI-AKITA 1, 2, 5 e 8 (CLAUDE.md:11, CLAUDE.md:14, CLAUDE.md:22, CLAUDE.md:29), L-070 (app/docs/LEIS.md:97), L-074 (app/docs/LEIS.md:101), L-124 (app/docs/LEIS.md:145), L-126 (app/docs/LEIS.md:147), RED-CERTO (.claude/skills/codex-e-agentes/SKILL.md:22), esmeril (app/ruff.toml:5).

Resolvi os 15 conflitos. A varredura encontrou zero marcadores em `app/`, e `git diff --check` passou. O HEAD segue em `f4093fb51`. A mensagem de commit está em [app/msg_c22.txt](/home/ronald/wt-codex-razao-da-sobra-220856/app/msg_c22.txt:1).

### União

| Trecho | Como as duas intenções ficaram na árvore |
|---|---|
| App | As marcações seguem a geometria e as horas seguem o dia da jornada e a lavratura. Cards com e sem batida leem as entradas abertas publicadas pelo espelho. `app/api/views.py:1433`, `app/api/views.py:1462`, `app/api/views.py:1574` |
| Calendário, dublê e template | A oferta de pergunta aberta mantém a consulta de vigência com o instante da borda. O calendário recebe os abertos do espelho, o dublê carrega os dois auxiliares e o template mantém `envelope_volta` junto ao rótulo da sobra. `app/colaboradores/services/calendario.py:544`, `app/colaboradores/services/calendario.py:622`, `app/chamados/tests/e3_lu3_apoio.py:74`, `app/templates/colaboradores/partials/_calendario_grade.html:136` |
| Adaptador e cartório | A anomalia leva o dia do turno e o PK da batida. A ata recebe as razões conforme a versão e preserva os chamados acusadores na cobrança indevida. `app/ponto/adaptador_motor.py:13`, `app/ponto/services/cartorio.py:1961` |
| Porta e fechamento | `apos_julgar` mantém a condução da lavra pelo Plano de Folgas. As demais reescritas agendam o mensal da competência aberta. A busca e o efeito da batida compartilham a margem da apuração. `app/ponto/portas/celula.py:490`, `app/ponto/portas/celula.py:898`, `app/ponto/services/fechamento.py:805`, `app/ponto/janelas.py:9` |
| Espelho, folha, PDF e selo | O espelho agrupa pelo dia da jornada e publica os abertos por identidade do período. A folha recebe o instante da borda e publica a contagem gravada. O PDF consome essa publicação e filtra anomalias pelo dia do turno e pelo PK da sobra. O selo prende a chamada única ao espelho e a âncora do registro aponta para a soma efetiva. `app/ponto/services/espelho.py:345`, `app/ponto/services/espelho.py:1311`, `app/relatorios/cartao_pela_celula.py:55`, `app/relatorios/pdf_espelho.py:228`, `app/relatorios/pdf_espelho.py:281`, `app/relatorios/tests/test_falta_um_significado.py:163`, `app/core/juizes.py:914` |

Na sobreposição do PDF, preservei o recorte exato da main até o último dia encerrado para linhas e apuração de período livre. A competência completa continua sendo passada à folha e a contagem gravada prevalece. Na prova com uma entrada aberta ontem e outra hoje, o espelho navegável conta **2** e o PDF de período livre conta **1**. `app/ponto/services/espelho.py:1265`, `app/ponto/services/espelho.py:1311`, `app/relatorios/pdf_espelho.py:228`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:254`

### Triagem e provas

- **Feriado.** O MORDE seleciona `EfeitoMensalDeUmDia` pelo tipo e pelo ID, executa o callback e exige a chamada de dezembro/2026. A prova de zero callbacks após desfazer o savepoint foi preservada. Em memória, o filtro de `f4093fb51` reteve zero callbacks. O filtro da c22 passou e voltou a falhar quando substituí o efeito tipado pela função `_rodar`. Savepoint real [nao verificado]. `app/colaboradores/tests/test_feriado_previa_da_marca.py:190`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:195`, `app/ponto/services/fechamento.py:2063`
- **E4B e Ruff.** Cada caso chama `verificar` com seus parâmetros e cria `gravar`, `preparar` e `efeito` nesse escopo. Os cinco asserts foram preservados. O mutante que agenda `_rodar` diretamente produziu `bang:efeito_pos_commit` no caso que exige `resolvido`. As 11 ocorrências B023 da base vêm da triagem anexa. Resultado do Ruff na c22 [nao verificado]. `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/chamados/services/foto_e4b.py:75`, `app/core/tests/test_contract_esmeril.py:22`
- **Selo AST.** Executei `_contar_asserts` sobre os arquivos resolvidos. Mediu **71** no E4B e **138** no degrau. Restaurar a expectativa antiga produziu `71 != 66`. Apagar o assert que verifica a fila após o efeito mensal produziu `70 != 71`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:21`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:30`, `app/chamados/tests/test_e4b_c4v7_memoria.py:230`
- **Catraca.** Executei `core.medida_turno_do_par.censo(app)` na árvore resolvida e atualizei os endereços de `LINHAS_REGISTRADAS` a partir dos itens retornados. Mediu **9 pareadores**, **75 derivações**, **A1=6, A2=15, B1=72, B2=191**, em **789 arquivos**, com **0 ilegíveis**. Os 36 testes da catraca passaram. `app/core/tests/test_medida_turno_do_par.py:111`, `app/core/tests/test_medida_turno_do_par.py:248`, `app/core/tests/test_medida_turno_do_par.py:535`

O recorte funcional sem banco passou **90 testes**. Na prova adicional do crédito do Art. 62, retirar o ramo que publica os créditos fez o PDF devolver `[]` em vez de `['08:00']`. Suíte inteira, renderização Django e certificação pelo Code e pelo opus [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:98`, `app/relatorios/tests/test_ramo2_c15_pdf.py:74`, `.claude/skills/suite-e-pistas/SKILL.md:11`

## 04/12 22:10 · sessao 744fc1610414 · REMEDE-FIM-DE-FESTA-0412 · leitura · origem=Code

RESUMO: achado 65 | proximo: encaminhar a lista por obra dona pela L-099 | onde: r1_dono_20261204.txt:10  
leis lidas: L-032 (`app/docs/LEIS.md:80`), L-085 (`app/docs/LEIS.md:117`), L-099 (`app/docs/LEIS.md:122`), L-114 (`app/docs/LEIS.md:154`).

O `e6_oraculo` calcula `dif = piso − esp`, aplica a tolerância de 10 min e classifica pelos zeros ou pelo limite de 60 min, antes do arredondamento do CSV. O dono `ESTRUTURA` vem do juiz R1 em um campo separado. `CORTE_do_oraculo` marca a paridade, e `/faixa` e `/FORA` indicam a posição do espelho em relação a piso e teto com tolerância de 10 min. `app/ponto/management/commands/e6_oraculo.py:98–110, :182–195, :359–403`

A coluna **Linha do anexo** conta a partir do cabeçalho `R1 REMEDE…` como linha 1. A competência segue a seção do anexo, inclusive para dias do mês anterior. A atribuição é pelo escopo registrado da obra. A causa na rodada de 04/12, quando exige batidas, cadastro ou trilha ausentes do recorte, fica `[nao verificado]`. `r1_dono_20261204.txt:1–2, :38` · `app/docs/BACKLOG.md:714, :835, :2818` · `app/docs/LEIS.md:154`

### ORACULO-E6-43-DEFEITOS, na linha EV-NA-BRECHA-1611 — 8 na comp. 10, 7 na comp. 11

`app/docs/BACKLOG.md:824` aponta para a obra de instrumento que cobre pausa abaixo do piso e corte por vão. Para col252, usei a assinatura de pausa curta registrada para os oito dias da comp. 10 e os cinco dias de novembro identificados no mapa e no relato. Para col909 e col922, usei o carimbo explícito `CORTE_do_oraculo`. Em col922, `/faixa` deixa o mérito do valor indecidível com o recorte. `app/docs/GRADE-MESTRA.md:303` · `app/docs/RELATO.md:1866, :4295, :5001, :9601–9607` · `app/ponto/calculador/nucleo.py:214–222, :235–252` · `app/ponto/management/commands/e6_oraculo.py:395–403`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 14 | `ESTRUTURA 2\|252\|2026-09-23\|ESTRUTURA\|548\|594\|608\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 15 | `ESTRUTURA 2\|252\|2026-09-24\|ESTRUTURA\|552\|598\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 16 | `ESTRUTURA 2\|252\|2026-09-25\|ESTRUTURA\|556\|604\|616\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 17 | `ESTRUTURA 2\|252\|2026-09-28\|ESTRUTURA\|535\|581\|595\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 18 | `ESTRUTURA 2\|252\|2026-10-01\|ESTRUTURA\|545\|590\|605\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 19 | `ESTRUTURA 2\|252\|2026-10-02\|ESTRUTURA\|545\|593\|606\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 20 | `ESTRUTURA 2\|252\|2026-10-06\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 21 | `ESTRUTURA 2\|252\|2026-10-09\|ESTRUTURA\|544\|592\|604\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 58 | `ESTRUTURA 2\|252\|2026-11-09\|ESTRUTURA\|551\|597\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 59 | `ESTRUTURA 2\|252\|2026-11-10\|ESTRUTURA\|551\|598\|611\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 60 | `ESTRUTURA 2\|252\|2026-11-11\|ESTRUTURA\|550\|598\|611\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 61 | `ESTRUTURA 2\|252\|2026-11-13\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 62 | `ESTRUTURA 2\|252\|2026-11-17\|ESTRUTURA\|553\|598\|612\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 75 | `ESTRUTURA 3\|909\|2026-11-11\|ESTRUTURA\|831\|245\|374\|-586\|diverge_acima_60/FORA\|IMPAR\|CORTE_do_oraculo\|em_aberto \|n_batidas=4` |
| 11 | 78 | `ESTRUTURA 2\|922\|2026-11-02\|ESTRUTURA\|419\|282\|479\|-137\|diverge_acima_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |

### MOTOR-LE-O-TURNO — 0 na comp. 10, 10 na comp. 11

O complemento da obra enumera as dez chaves abaixo, incluindo col841 em 16/11. Todas vieram como `e6_zero_esp_trabalho`. `app/docs/BACKLOG.md:2447` · `app/ponto/management/commands/e6_oraculo.py:370–372`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 11 | 46 | `ESTRUTURA 4\|37\|2026-11-14\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 49 | `ESTRUTURA 3\|113\|2026-10-30\|ESTRUTURA\|242\|0\|0\|-242\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 50 | `ESTRUTURA 3\|113\|2026-11-01\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 54 | `ESTRUTURA 2\|200\|2026-10-29\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 11 | 55 | `ESTRUTURA 2\|200\|2026-11-02\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 65 | `ESTRUTURA 2\|296\|2026-11-02\|ESTRUTURA\|345\|0\|0\|-345\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 11 | 68 | `ESTRUTURA 2\|382\|2026-11-10\|ESTRUTURA\|418\|0\|0\|-418\|e6_zero_esp_trabalho\|par\|3\|trabalhou \|n_batidas=0` |
| 11 | 70 | `ESTRUTURA 2\|516\|2026-10-23\|ESTRUTURA\|361\|0\|0\|-361\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |
| 11 | 71 | `ESTRUTURA 2\|727\|2026-11-10\|ESTRUTURA\|307\|0\|0\|-307\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 72 | `ESTRUTURA 2\|841\|2026-11-16\|ESTRUTURA\|178\|0\|0\|-178\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |

### R1-A-i-FILTRO-DATA-CIVIL — 1 na comp. 10, 0 na comp. 11

O registro nomeia col218 em 15/10 com parcial de 105 min e estado em aberto. `app/docs/BACKLOG.md:1862`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 13 | `ESTRUTURA 2\|218\|2026-10-15\|ESTRUTURA\|105\|0\|0\|-105\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |

### O76 — 1 na comp. 10, 0 na comp. 11

O76 nomeia o plantão de col382 deslocado para 21/09. O215 registra os mesmos 389 min na pauta do caso. `app/docs/BACKLOG.md:1524, :1628` · `app/docs/RELATO.md:1886`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 24 | `ESTRUTURA 2\|382\|2026-09-21\|ESTRUTURA\|403\|792\|956\|389\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |

### ATA-X-TURNO-PAUSA — 1 na comp. 10, 0 na comp. 11

O registro nomeia col841 em 20/10, com 681 min e divergência da ata na pausa. `app/docs/BACKLOG.md:1891`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 33 | `ESTRUTURA 2\|841\|2026-10-20\|ESTRUTURA\|681\|522\|701\|-159\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |

### R1-NOTURNO-DOIS-CASOS — 0 na comp. 10, 2 na comp. 11

O registro da remedição associa o aparecimento das duas linhas ao pouso da NOTURNO-A. Usei `R1-NOTURNO-DOIS-CASOS` porque a entrada específica registra as duas chaves e o tratamento do dono no R1. O dono impresso no anexo é `ESTRUTURA` nas duas linhas. `app/docs/BACKLOG.md:833, :2257` · `app/docs/RELATO.md:1775` · `r1_dono_20261204.txt:76, :82`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 11 | 76 | `ESTRUTURA 2\|922\|2026-10-29\|ESTRUTURA\|577\|402\|478\|-175\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |
| 11 | 82 | `ESTRUTURA 2\|1010\|2026-11-05\|ESTRUTURA\|982\|687\|747\|-295\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |

### SEM DONO — 17 na comp. 10, 18 na comp. 11

Obra dona por linha `[nao verificado]`. `R1-SEM-DONO-2611` é o registro de investigação. As indicações para col112 em 21–22/10, col200 em 03/11, col382 em 11/11, as pausas de col114, col252 e col884, e col922 em 01/11 seguem como candidaturas quando o registro deixa o nexo em aberto. `app/docs/BACKLOG.md:835` · `app/docs/RELATO.md:1848, :1858, :1862, :1866`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 10 | `ESTRUTURA 4\|37\|2026-10-05\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 11 | `ESTRUTURA 4\|37\|2026-10-09\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 12 | `ESTRUTURA 3\|129\|2026-10-12\|ESTRUTURA\|0\|779\|779\|779\|esp_zero_e6_trabalho\|par\|2\|em_aberto \|n_batidas=2` |
| 10 | 22 | `ESTRUTURA 2\|348\|2026-10-11\|ESTRUTURA\|0\|665\|665\|665\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |
| 10 | 23 | `ESTRUTURA 2\|369\|2026-10-12\|ESTRUTURA\|476\|416\|476\|-60\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 10 | 25 | `ESTRUTURA 2\|382\|2026-09-30\|ESTRUTURA\|364\|0\|0\|-364\|e6_zero_esp_trabalho\|par\|2\|trabalhou \|n_batidas=0` |
| 10 | 26 | `ESTRUTURA 2\|451\|2026-09-23\|ESTRUTURA\|707\|718\|718\|11\|diverge_10_60\|par\|2\|em_aberto \|n_batidas=2` |
| 10 | 27 | `ESTRUTURA 2\|451\|2026-09-25\|ESTRUTURA\|705\|718\|718\|13\|diverge_10_60\|par\|2\|em_aberto \|n_batidas=2` |
| 10 | 28 | `ESTRUTURA 2\|478\|2026-09-25\|ESTRUTURA\|719\|8\|8\|-711\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 10 | 29 | `ESTRUTURA 3\|515\|2026-10-09\|ESTRUTURA\|244\|0\|0\|-244\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 30 | `ESTRUTURA 3\|515\|2026-10-11\|ESTRUTURA\|245\|0\|0\|-245\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 31 | `ESTRUTURA 2\|723\|2026-10-08\|ESTRUTURA\|440\|345\|500\|-95\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 32 | `ESTRUTURA 3\|746\|2026-09-24\|ESTRUTURA\|289\|193\|350\|-96\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 34 | `ESTRUTURA 2\|854\|2026-10-04\|ESTRUTURA\|718\|7\|7\|-711\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 10 | 35 | `ESTRUTURA 2\|864\|2026-10-12\|ESTRUTURA\|509\|449\|509\|-60\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 10 | 36 | `ESTRUTURA 3\|876\|2026-09-21\|ESTRUTURA\|550\|665\|722\|115\|diverge_acima_60\|par\|1\|em_aberto \|n_batidas=4` |
| 10 | 37 | `ESTRUTURA 2\|988\|2026-10-10\|ESTRUTURA\|0\|180\|180\|180\|esp_zero_e6_trabalho\|par\|2\|em_aberto \|n_batidas=2` |
| 11 | 47 | `ESTRUTURA 3\|112\|2026-10-21\|ESTRUTURA\|546\|838\|838\|292\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | 48 | `ESTRUTURA 3\|112\|2026-10-22\|ESTRUTURA\|541\|835\|835\|294\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | 51 | `ESTRUTURA 3\|114\|2026-11-08\|ESTRUTURA\|439\|429\|499\|-10\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 52 | `ESTRUTURA 3\|114\|2026-11-15\|ESTRUTURA\|499\|440\|499\|-59\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 11 | 53 | `ESTRUTURA 3\|130\|2026-10-29\|ESTRUTURA\|335\|672\|730\|337\|diverge_acima_60\|par\|1\|em_aberto \|n_batidas=4` |
| 11 | 56 | `ESTRUTURA 2\|200\|2026-11-03\|ESTRUTURA\|420\|598\|720\|178\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | 57 | `ESTRUTURA 2\|220\|2026-11-10\|ESTRUTURA\|337\|430\|486\|93\|diverge_acima_60\|par\|1\|em_aberto \|n_batidas=4` |
| 11 | 63 | `ESTRUTURA 2\|252\|2026-11-18\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 64 | `ESTRUTURA 2\|252\|2026-11-19\|ESTRUTURA\|554\|599\|613\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 66 | `ESTRUTURA 2\|302\|2026-11-20\|ESTRUTURA\|296\|0\|0\|-296\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 67 | `ESTRUTURA 2\|334\|2026-11-17\|ESTRUTURA\|300\|682\|805\|382\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |
| 11 | 69 | `ESTRUTURA 2\|382\|2026-11-11\|ESTRUTURA\|437\|854\|949\|417\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | 73 | `ESTRUTURA 2\|874\|2026-10-22\|ESTRUTURA\|667\|383\|383\|-284\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=2` |
| 11 | 74 | `ESTRUTURA 2\|884\|2026-11-08\|ESTRUTURA\|679\|699\|739\|20\|diverge_10_60\|par\|4\|rejeitado \|n_batidas=4` |
| 11 | 77 | `ESTRUTURA 2\|922\|2026-11-01\|ESTRUTURA\|1382\|68\|68\|-1314\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=2` |
| 11 | 79 | `ESTRUTURA 2\|935\|2026-11-18\|ESTRUTURA\|720\|160\|160\|-560\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | 80 | `ESTRUTURA 3\|996\|2026-10-28\|ESTRUTURA\|0\|580\|580\|580\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |
| 11 | 81 | `ESTRUTURA 3\|996\|2026-11-10\|ESTRUTURA\|443\|1026\|1116\|583\|diverge_acima_60\|par\|5\|em_aberto \|n_batidas=6` |

**Soma na ordem das tabelas**

- Comp. 10: `8 + 0 + 1 + 1 + 1 + 0 + 17 = 28`. `r1_dono_20261204.txt:4, :10–37`
- Comp. 11: `7 + 10 + 0 + 0 + 0 + 2 + 18 = 37`. `r1_dono_20261204.txt:40, :46–82`
- **Total: `28 + 37 = 65`**, com `30` atribuídas a obras e `35` em SEM DONO. `r1_dono_20261204.txt:10–37, :46–82`

## 04/12 22:08 · sessao 3967011c9f92 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: volta c22 (A=3 B=0 C=0) | onde: app/colaboradores/tests/test_feriado_previa_da_marca.py:202  
leis lidas: LEI-AKITA 1 e 5 (CLAUDE.md:11, CLAUDE.md:22), L-070 e L-074 (app/docs/LEIS.md:97, app/docs/LEIS.md:101), esmeril (app/ruff.toml:5).

1. **A — `test_PROVA_a_MORDE_a_porta_sem_savepoint_agenda_on_commit`.** O traceback mostra `recalculos == []` no assert da linha 202. O diff da obra passa `somente_aberta=True` ao agendar o mensal e registra um `EfeitoMensalDeUmDia`. O filtro do teste ainda procura a função `_rodar` pelo módulo e pelo `__qualname__`. Em memória, com o agendamento simulado, o filtro reteve 1 callback na base `0d867ae71`, 0 na wt e 1 na main `54f9b267e`. O callback da wt executou quando chamado diretamente. Reaplicar o diff mantém a incompatibilidade. `app/ponto/portas/celula.py:889`, `app/ponto/services/fechamento.py:2024`, `app/ponto/services/efeito_mensal.py:11`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:200`, `54f9b267e:app/ponto/services/fechamento.py:2028`.

2. **A — `test_contagem_dos_asserts_igual_ao_main`.** O traceback acusa `71 != 66` nas linhas 83 e 52. O diff `7d64701b2` acrescentou cinco asserts contados pelo selo, nas linhas **231, 235, 237, 238 e 245**. Conferi com o contador AST do próprio selo: base e main têm **66/66** (contados/esperados), e a wt tem **71/66**. Reaplicar o diff sobre `54f9b267e` mantém o desvio. `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:31`, `54f9b267e:app/chamados/tests/test_e4c_f5_duble_conforme.py:24`.

3. **A — `test_ruff_zero`.** O traceback na linha 24 registra retorno `1` e 11 ocorrências de **B023**: funções definidas no laço capturam variáveis da iteração. Todas foram introduzidas pelo teste novo de `7d64701b2`, em `app/chamados/tests/test_e4b_c4v7_memoria.py` nas posições **203:24, 209:21, 210:21, 211:21, 214:83, 216:66, 218:61, 222:21, 227:21, 227:53 e 228:21**. A main tem o mesmo arquivo da base. Reaplicar o diff traz as 11 ocorrências. `app/core/tests/test_contract_esmeril.py:24`, `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/ruff.toml:5`.

**Volta c22 antes da nova inteira.** A lista de mudanças é toda em testes. [nao verificado]

- Fazer o MORDE reconhecer `EfeitoMensalDeUmDia` pelo tipo e pelo ID do colaborador, executar o callback capturado e manter a prova da chamada de dezembro/2026. Manter também a prova de zero callbacks após desfazer o savepoint. `app/ponto/services/efeito_mensal.py:6`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:190`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:206`.
- Dar a cada caso do teste E4B um escopo próprio para `gravar`, `preparar` e `efeito`, preservando os cinco asserts. Registrar **71** no selo de `test_e4b_c4v7_memoria` e preservar o **138** que a main já registra para `test_e3_degrau_dono_e_porta`. Zero `try/except` novo. `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `54f9b267e:app/chamados/tests/test_e4c_f5_duble_conforme.py:21`.

Com a c22 recomposta sobre `54f9b267e`, o próximo run é a inteira pre-opus. Resultado pós-c22 [nao verificado]. `.claude/skills/suite-e-pistas/SKILL.md:11`.

_10485 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
