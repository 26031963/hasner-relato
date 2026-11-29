# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 17:52** · publicado em **29/11/2026 17:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 17:52 · sessao 7effbb66522a · - · - · origem=Ronald (tmux)

O lançador recebe duas informações independentes. `Chromium encerrou (0)` vem do argumento `codigo` do evento `exit` do filho e o `1` é o retorno do Node observado pelo Python. Um sinal que chegue como segundo argumento seria impresso pelo nome. O traceback identifica a saída do filho, mas o Python exibe só stderr nesse ponto, então os recortes não revelam se o Node já havia escrito um veredito. `app/core/tests/smoke_feriado_chromium.js:34–42,128–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–577` · `trechos_fim.txt`, `trechos.txt` fornecidos.

O código permite uma corrida concreta. `falha` rejeita todos os CDPs pendentes. A promessa retornada por `responde()` só recebe `.catch()` quando há `urlRecarga`. Os dois `MORDE` selecionam `base.html`/página e fornecem respostas HTMX, ativando Fetch, mas omitem `urlRecarga`. Se ficar pendente um `Fetch.fulfillRequest` ou `Fetch.failRequest`, o erro criado no `exit` pode escapar como rejeição não tratada, inclusive durante o próprio `kill()` depois de `pronto` ou da escrita do JSON. A existência do pendente e a ordem real dos eventos nos incidentes ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34–42,54–75,78–97,128–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–577,606–607,619–620,720–742`. O smoke vizinho de ausência passa uma URL, tem diretório `smoke-ausencia-*` e já entra na proteção condicional. `app/core/tests/test_smoke_clique_ausencia_efeito.py:152–173`.

O único pedido explícito de término na cópia é o `kill()` no `finally`, após resultado ou erro. Este teardown também pode ocorrer antes de uma medição da página por erro CDP, erro de navegação ou expiração de 30 s. O relógio de 30 s só é armado após o setup CDP e seu resultado ainda depende do `await` separado de `Page.navigate`. O timeout externo de 120 s atua na execução do Node. Perda de pai/pipe, retorno 0 em resposta a sinal, encerramento interno do navegador ou saída 0 de um wrapper permanecem [nao verificado]. Erro de spawn e erro de escrita no pipe já entram por callbacks distintos do `exit`. `app/core/tests/smoke_feriado_chromium.js:18–24,34–42,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–574`.

O perfil é exclusivo por chamada segundo o `TemporaryDirectory` e o `--user-data-dir` passado ao filho. DevTools usa FDs 3/4 e a origem `http://smoke.invalid` recebe respostas do Fetch pelo pipe. O modo alternativo lê `file://`. A colisão de perfil exigiria reaproveitamento, alias ou substituição do caminho efetivo. O argv não configura porta TCP DevTools e inclui `--disable-dev-shm-usage`. Estado efetivo do temporário, `/dev/shm`, permissões, recursos, encerramento por pressão e flags extras do executável ficam [nao verificado]. O Python busca `chromium` e depois `chromium-browser` por `shutil.which`, e Python/Node deixam ambiente e cwd implícitos. `app/core/tests/test_smoke_chromium.py:76–77,93–101` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–573` · `app/core/tests/smoke_feriado_chromium.js:10–24,70–97,108–124`.

O RED proposto usa um filho CDP controlado que emite `pronto`, mantém Fetch pendente e sai com 0 durante o teardown. O comportamento esperado é um único JSON intacto e rc 0 do Node. O irmão de controle sai 0 antes de `pronto` e exige diagnóstico de falha do instrumento, sem satisfações falsas dos `MORDE`. A cura local é observar toda promessa lançada por `responde`, marcar encerramento para ambos os consumidores antes de chamar `kill`, e registrar decisão de resultado, ack de navegação, métodos pendentes e `(codigo,sinal)` em eventos separados. O mutante que reinstala `.catch()` apenas no ramo com URL deve morrer no primeiro teste. O mutante que aceita saída antes de `pronto` deve morrer no segundo. A execução desses REDs e a relação causal com os incidentes ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:34–75,100–134` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:579–586,764–769`.

## 29/11 17:52 · sessao cd059d856f45 · FERIADO-L097-MOTOR · verificador · origem=Code

**BLOQUEIA a c14.** O retrato reutiliza o mapa do motor, mas aplica o estado a qualquer feriado com dia inteiro bloqueado. Reproduzi em memória um 12x36 em que o motor dá **0 min pagos e 240 min fora da janela** com ou sem a recusa revogada. Só o retrato muda de `sem_decisao` para `nao`, e seu contador cai de 1 para 0. A guarda do `!` exclui esse ciclo. [ponto/motor_calculo_v2.py:1645] [ponto/services/espelho.py:1249] [ponto/services/he_pendente_lavrado.py:102] [leis_do_fim_da_tarde_2911_1630.txt:1]

Conferi o delta pelo anexo e as linhas pelo código da cópia. A confirmação de `e861bcd5e..HEAD` por Git, o `NOWAIT` em PostgreSQL, a suíte de banco, o DIFF das frotas 10/11 e a incidência em produção ficam **[nao verificado]**. [diff.patch:1]

## (a) Nove falhas da c13

**A** é o item 2 de 14:50, “so a recusa do ADMIN segura/solta o dia; a do sistema envelhece sem pagar”. **B** é o item 1 de 16:30, “`:1646 self._he_decisoes is not None`; loader poe a recusa de origem sistema revogada como 'nao'”. B nomeia o **loader**. O helper do teste também exige `nao` no estado público da foto e zero pendentes, o que vai além dessa frase. [leis_da_tarde_2911_1450.txt:1] [leis_do_fim_da_tarde_2911_1630.txt:1] [ponto/tests/test_feriado_um_juiz_porta.py:882] [nao verificado]

| Falha | Veredito sobre a troca |
|---|---|
| O273 `MORDE_todo_leitor` | **SEM ACHADO.** B cobre a exceção exata, uma consulta de origem sistema e estado `NAO` no loader de `MotorBase`. O selo exige uma ocorrência e rejeita a mesma consulta fora dali. [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:518] [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549] |
| O273 serialização | **SEM ACHADO.** O teste conservou a exigência de `55P03` tanto antes de medir quanto antes de escrever. A cura está no código de publicação. [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:413] [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:422] [ponto/services/he_pendente_lavrado.py:222] | [nao verificado]
| C4 recusa do dia julgado | **SEM ACHADO.** A+B cobrem 4 h → 0 h e a permanência dos 240 min bloqueados. Continuam as asserções da recusa do vizinho e do `NAO` do ADMIN no próprio dia. [ponto/tests/test_feriado_um_juiz_porta.py:727] [ponto/tests/test_feriado_um_juiz_porta.py:735] [ponto/tests/test_feriado_um_juiz_porta.py:739] |
| C5 foto do lote | **BLOQUEIA pelo contrato de estado.** B sustenta conservar a linha de 240 min. O teste passou a exigir também `estado='nao'` e `pendentes=0` na foto. Essa extensão endurece a asserção. [ponto/tests/test_feriado_um_juiz_porta.py:882] [ponto/tests/test_feriado_um_juiz_porta.py:935] | [nao verificado]
| C5 relavra pela porta | **SEM ACHADO no pagamento.** A cobre 4 h → 0 h, e o teste passa a cobrar 4 h após o ato do ADMIN. **BLOQUEIA na mesma extensão da foto.** O teste exige zero pendentes nela e um pendente na Gestão para a mesma linha. [ponto/tests/test_feriado_um_juiz_porta.py:908] [ponto/tests/test_feriado_um_juiz_porta.py:920] | [nao verificado]
| C6 falha em `DiaPago` | **SEM ACHADO no retry e no rollback.** A cobre 4 h → 0 h. O teste ficou mais forte com a exceção exata e os carimbos intactos após a falha. **BLOQUEIA na asserção de estado da foto** reutilizada no retry. [ponto/tests/test_feriado_um_juiz_porta.py:948] [ponto/tests/test_feriado_um_juiz_porta.py:959] [ponto/tests/test_feriado_um_juiz_porta.py:973] [ponto/tests/test_feriado_um_juiz_porta.py:979] | [nao verificado]
| C6 falha no retrato | **SEM ACHADO no retry e no rollback.** A cobre 4 h → 0 h. A falha é injetada na relavra do retrato e o teste exige que também se desfaçam as lavras da folha. **BLOQUEIA na mesma asserção de estado da foto** no retry. [ponto/tests/test_feriado_um_juiz_porta.py:963] [ponto/tests/test_feriado_um_juiz_porta.py:975] [ponto/tests/test_feriado_um_juiz_porta.py:983] | [nao verificado]
| C6 dry-run | **SEM ACHADO na paridade e na ausência de escrita.** B sustenta os 240 min nos dois caminhos. Permanecem a recusa vigente, a foto gravada intacta e a igualdade seco/apply. **BLOQUEIA na extensão de estado e contador** exigida pelo helper. [ponto/tests/test_feriado_um_juiz_porta.py:1006] [ponto/tests/test_feriado_um_juiz_porta.py:1014] [ponto/tests/test_feriado_um_juiz_porta.py:882] |
| C6 relavra parcial | **SEM ACHADO nos carimbos.** B sustenta manter os 240 min. O teste exige `relavrado_em` posterior, `calculado_em` preservado e recusa de agir com a foto completa velha. **BLOQUEIA na mesma extensão de estado e contador.** [ponto/tests/test_feriado_um_juiz_porta.py:1034] [ponto/tests/test_feriado_um_juiz_porta.py:882] | [nao verificado]

## (b) Trava, ADMIN e rollback

- **SEM ACHADO — serialização.** O `atomic` final toma a trava antes da leitura de decisões e de `apurar`, confere `(pk, origem, estado)` e publica sob a mesma trava. Se a conferência diverge, o lote tenta de novo. A foto existente usa `SELECT FOR UPDATE`. A primeira foto usa trava transacional por chave. A revisão dos candidatos corre antes do `atomic` final e cada revogação passa pela porta atômica. [ponto/services/he_pendente_lavrado.py:199] [ponto/services/he_pendente_lavrado.py:222] [ponto/services/he_pendente_lavrado.py:266] [chamados/models.py:2959] [ponto/portas/he.py:439]
- **SEM ACHADO — mordida da ordem.** Os sete testes sem banco passaram. Executei em memória o mutante que move `travar_retrato` para depois de `apurar`, mantendo o `atomic`. Caiu em `AssertionError` porque o primeiro evento virou `medir`. A prova com a segunda conexão real fica **[nao verificado]**. [ponto/tests/test_feriado_l097_c11.py:101] [ponto/tests/test_feriado_l097_c11.py:312] [ponto/tests/test_feriado_l097_c11.py:347] [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:415] [nao verificado]
- **SEM ACHADO — porta do ADMIN e rollback no código.** O ADMIN pode reaproveitar a linha revogada, trocar origem e estado e limpar a marca. O teste sem banco passou pela troca para `NAO` e depois para `autorizado`, com 240 min liberados. Na revogação, a marca, a folha e a relavra do retrato ficam no mesmo ato e a falha sobe. **FILA de prova.** Os dois rollbacks integrados ficam **[nao verificado]**. Na falha, o teste compara os dois carimbos com os anteriores. No retry, o `assertNotEqual` da tupla prova que pelo menos um mudou. [ponto/portas/he.py:75] [ponto/portas/he.py:195] [ponto/portas/he.py:520] [ponto/services/fechamento.py:1952] [ponto/tests/test_feriado_l097_c11.py:188] [ponto/tests/test_feriado_um_juiz_porta.py:963] [ponto/tests/test_feriado_um_juiz_porta.py:974] [nao verificado]

## (c) Origem e leitores

**BLOQUEIA — derivação paralela do alcance.** Os minutos vêm da lista que o motor publicou. A c14 lê `_he_decisoes` das instâncias já calculadas, mas reconstitui o estado por data, chama `eh_feriado` novamente e usa qualquer `he_fora_da_janela` daquele dia para anexá-lo. O resultado composto concatena as pontas. A projeção usa a lista composta só como guarda de entrada e perde a identidade da ponta na junção por data. O RED cobre uma fatia anterior e uma folga comum em outra data. Múltiplas fatias publicando o mesmo dia em produção ficam **[nao verificado]**. [ponto/services/fechamento.py:344] [ponto/services/fechamento.py:354] [ponto/services/espelho.py:757] [ponto/services/espelho.py:1240] [ponto/tests/test_feriado_l097_c11.py:211]

| Leitor | Para o caso de 240 min |
|---|---|
| Retrato | 240 min, `nao`, 0 pendentes. [ponto/tests/test_feriado_um_juiz_porta.py:882] |
| Gestão e PDF da Gestão | A Gestão conserva os 240 min e sobrepõe `sem_decisao` pela decisão vigente. O caso exige 1 pendente. O PDF imprime a visão enriquecida. [ponto/services/gestao_he.py:302] [ponto/tests/test_feriado_um_juiz_porta.py:911] [ponto/views.py:865] |
| Central | Conta 1 pendente se essa linha estiver no retrato da competência consultada, pela falta de decisão vigente. [ponto/services/gestao_he.py:490] [ponto/services/gestao_he.py:502] |
| Rótulo do espelho e PDF do cartão | Leem os 240 min da ponta e o rótulo `sem decisão` da consulta de vigentes. [ponto/services/espelho.py:760] [ponto/services/espelho.py:939] [ponto/services/gestao_he.py:42] [ponto/services/gestao_he.py:107] [relatorios/pdf_espelho.py:935] |
| TXT e seu portão | A rubrica lê 0 h de HE feriado do mensal no cenário do teste. O portão lê os 240 min fora, conta o dia entre os que travam se estiver acima do limite e sem vigente, e aplica o veto conforme o cadastro. [ponto/tests/test_feriado_um_juiz_porta.py:908] [folha/export.py:437] [folha/porta_export.py:197] [folha/porta_export.py:231] [folha/porta_export.py:696] | [nao verificado]

A divergência demonstrada é no **estado e no contador de pendência**. Os 240 min fora e as 0 h pagas são medidas distintas. [ponto/tests/test_feriado_um_juiz_porta.py:882] [ponto/tests/test_feriado_um_juiz_porta.py:908] [ponto/tests/test_feriado_um_juiz_porta.py:912]

## (d) Escopo do `!` e (e) exceções e relógio

- **(d) SEM ACHADO no arquivo do motor.** `motor_calculo_v2.py` não aparece no delta anexado. A cópia tem o loader e a guarda nos locais do aval. **BLOQUEIA fora do escopo literal.** O efeito adicional está no espelho/retrato, inclusive no 12x36, e o `!` fornecido só nomeia o loader e `:1646`. O RED de `:601` e o zero fora do alvo nas frotas 10/11 ficam **[nao verificado]**. [diff.patch:1] [leis_do_fim_da_tarde_2911_1630.txt:1] [ponto/motor_calculo_v2.py:1577] [ponto/motor_calculo_v2.py:1646] [ponto/services/espelho.py:1251] [ponto/tests/test_feriado_um_juiz_porta.py:601]
- **(e) SEM ACHADO — 0 `except` novos e 0 novas leituras diretas do relógio no delta.** `apurar` já captura um instante por chamada e o passa ao espelho. A relavra individual usa seu próprio instante após a trava. **FILA na borda entre fases.** Revisão, medição final e repetição podem capturar instantes diferentes porque chamam `apurar` separadamente. Efeito numa virada de borda **[nao verificado]**. [diff.patch:1] [ponto/services/he_pendente_lavrado.py:135] [ponto/services/he_pendente_lavrado.py:145] [ponto/services/he_pendente_lavrado.py:207] [ponto/services/he_pendente_lavrado.py:226] [ponto/services/he_pendente_lavrado.py:292]

## (f) Escritores e leitores

| Campo | Quem escreve → quem lê |
|---|---|
| `DecisaoHE.colaborador_id/data`, `pk`, `origem`, `estado`, `revogada_em` | `_gravar` cria a chave, grava origem/estado e limpa a marca. O banco atribui a identidade e o modelo exige unicidade por pessoa/dia. `_marcar_revogada` grava a marca, motivo e minutos da revogação. `vigentes()` lê a marca. O loader lê origem, estado, data e pessoa. O lote lê os IDs para projeção, origem para candidatos e `(pk, origem, estado)` para conferência. [ponto/portas/he.py:65] [ponto/portas/he.py:75] [ponto/portas/he.py:420] [ponto/models.py:1282] [ponto/models.py:1375] [ponto/motor_calculo_v2.py:1577] [ponto/services/he_pendente_lavrado.py:167] [ponto/services/he_pendente_lavrado.py:204] [ponto/services/he_pendente_lavrado.py:229] |
| `_he_decisoes`, `_sem_previsto_fora`, `dias_sem_previsto_fora_da_janela` | O motor carrega o mapa, publica `dia/minutos/hora` e entrega a lista ao resultado. A guarda e o clipe leem o mapa. O fechamento concatena as listas. O espelho lê a lista composta para as pontas e as instâncias para o estado. O calculador também lê a lista publicada. [ponto/motor_calculo_v2.py:1561] [ponto/motor_calculo_v2.py:1646] [ponto/motor_calculo_v2.py:1665] [ponto/motor_calculo_v2.py:1828] [ponto/motor_calculo_v2.py:2920] [ponto/services/fechamento.py:119] [ponto/services/espelho.py:760] [ponto/services/espelho.py:1248] [ponto/calculador/alimentacao.py:521] | [nao verificado]
| `Autoridade.resultado`, `motor`, `contexto_por_dia`, `contexto_por_periodo_ft` | `apurar_por_fatia` preenche os contextos e devolve o último motor. `autoridade_do_periodo` repassa os campos ou monta a autoridade de motor único. A c14 lê os três caminhos para reunir as instâncias. [ponto/services/fechamento.py:337] [ponto/services/fechamento.py:351] [ponto/services/fechamento.py:377] [ponto/services/espelho.py:1202] [ponto/services/espelho.py:1219] [ponto/services/espelho.py:1234] [ponto/services/espelho.py:1242] |
| `data`, `he_fora_da_janela`, `he_estado_calculo`, `he_estado`, `he_decisao_rotulo` | `montar_dias` grava data e pontas (`hora`, `marco`, `minutos`, `sentido`) e carimba estado vigente e rótulo. `_estados_de_he_do_calculo` grava a nova chave em memória. `_linha_do_colaborador` a lê no lote e na relavra. Retrato, ponta pequena e portão compartilham a soma das pontas. Tela e PDF leem o rótulo vigente. [ponto/services/espelho.py:760] [ponto/services/espelho.py:778] [ponto/services/espelho.py:947] [ponto/services/espelho.py:1255] [ponto/services/he_pendente_lavrado.py:71] [ponto/services/he_pendente_lavrado.py:102] [ponto/services/he_pendente_lavrado.py:298] [ponto/services/ponta_pequena.py:72] [folha/porta_export.py:181] [templates/ponto/espelho.html:189] [relatorios/pdf_espelho.py:945] |
| `colaboradores_ids`, `empresa`, `situacao`, `pk`, `nome`, `limite_decisao_he_min` | O lote produz o recorte de IDs a partir das vigentes de origem sistema. `apurar` filtra o cadastro ativo da empresa e ordena por nome. A linha da foto usa o ID e nome do cadastro. O lote lê o limite cadastrado e o passa à porta. [ponto/services/he_pendente_lavrado.py:111] [ponto/services/he_pendente_lavrado.py:154] [ponto/services/he_pendente_lavrado.py:190] [ponto/services/he_pendente_lavrado.py:204] [colaboradores/models.py:82] [colaboradores/models.py:323] |
| `colabs`, `dias`, `dias_trabalhados`, `estado`, `minutos`, `pontas`, `sem_decisao`, `pendentes`, `erros`, `recusas_revogadas`, `competencia`, `data_ini`, `data_ref` | `_linha_do_colaborador` escreve a linha. `_totais_do_retrato` escreve os agregados. `apurar` monta a foto e conta erros e revogações. A publicação final repassa o total da revisão. A relavra substitui a linha e refaz os agregados. Comando, Gestão, Central e vigia consomem os campos que lhes cabem. [ponto/services/he_pendente_lavrado.py:96] [ponto/services/he_pendente_lavrado.py:118] [ponto/services/he_pendente_lavrado.py:145] [ponto/services/he_pendente_lavrado.py:180] [ponto/services/he_pendente_lavrado.py:232] [ponto/services/he_pendente_lavrado.py:300] [ponto/management/commands/lavrar_he_pendente.py:38] [ponto/services/gestao_he.py:302] [ponto/services/gestao_he.py:497] [ponto/management/commands/recusar_ponta_pequena.py:79] |
| `detalhe`, `numerador`, `denominador`, `valor`, `calculado_em`, `relavrado_em` | `lavrar` persiste a foto `he_pendente` e os agregados. O ORM carimba o lote completo. A relavra mantém esse carimbo e grava `relavrado_em` no JSON, agora também quando a linha existe e seus valores coincidem. `ler` devolve detalhe e carimbo do lote. Gestão e PDF exibem os dois horários. O vigia de ponta pequena usa o do lote para recusar foto velha. [ponto/services/he_pendente_lavrado.py:236] [inteligencia/models.py:96] [ponto/services/he_pendente_lavrado.py:306] [ponto/services/he_pendente_lavrado.py:311] [ponto/views.py:846] [ponto/views.py:984] [ponto/management/commands/recusar_ponta_pequena.py:66] |

- **BLOQUEIA — campo com dois significados.** `detalhe.colabs[].dias[].estado` significa estado observado no cálculo quando a nova chave existe e estado da decisão vigente nos demais dias. `sem_decisao`, `pendentes` e o numerador herdam essa mistura. [ponto/services/he_pendente_lavrado.py:102] [ponto/services/he_pendente_lavrado.py:114] [ponto/services/he_pendente_lavrado.py:118] [ponto/services/he_pendente_lavrado.py:241]
- **SEM ACHADO — segundo juiz registrado ou segundo escritor persistente criado pelo delta.** A consulta de feriado chama o juiz existente. A decisão continua na porta e lote e relavra usam o mesmo `lavrar`. O achado é a derivação do alcance no espelho e seu efeito no estado publicado. [app/docs/JUIZES.md:29] [ponto/services/espelho.py:1251] [ponto/portas/he.py:75] [ponto/services/he_pendente_lavrado.py:233] [ponto/services/he_pendente_lavrado.py:308] [nao verificado]
- **FILA — cobertura do selo.** O MORDE passou na cópia e derrubou em memória um acesso cru por alias de importação. Um alias por atribuição passou. O RED da fatia prova a leitura da instância anterior, mas seu controle negativo é uma folga comum, sem controle para feriado 12x36. [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:533] [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:556] [ponto/tests/test_feriado_l097_c11.py:211] [nao verificado]

## 29/11 17:50 · sessao 7e24f57e6cc6 · N-PELA-MEDIDA · leitura · origem=Code

## 1. Hunks de 26/11 contra a cópia atual

**N4 ainda não está pronto para subir.** A cópia está em N=3, o wrapper atual recusa `vagas_codex=4` tanto na abertura quanto no CONFERE, e o varredor da régua ainda aponta dez ocorrências fora dos arquivos deste diff. O verde ponta a ponta em N=4 e a medida que autoriza a subida estão [nao verificado]. `bin/codex_vagas.conf:1`, `bin/codex_pergunta.sh:539–543`, `bin/codex_pergunta.sh:933–938`, `bin/tests/test_rm_com_guarda.sh:64–72`, `bin/regua.sh:134–145`, `app/docs/BACKLOG.md:2203`, `app/docs/BACKLOG.md:2223`.

A cópia é plana, sem `.git`. Comparei os arquivos dos snapshots locais `e216`, `f69a1cebf` e `c8fe9d3646`. `git log` e a identidade atual de `refs/heads/main` estão [nao verificado]. O RELATO registra o pouso de `f69a1cebf` com teto e conf em 3 e o selo convertido para três posses e quarta chamada recusada. A comparação mostra que `codex_admissao.py` e `codex_vagas.conf` continuam com o conteúdo de `f69a1cebf`. O RELATO também registra a fase 1 do WRAPPER em `c833c0c83` e o pouso do WRAPPER-2 com a árvore `78846bab0`, depois do verde W2 de 55 casos e 84 mutantes. `app/docs/RELATO.md:235`, `app/docs/RELATO.md:288`, `app/docs/RELATO.md:15903`, `app/docs/RELATO.md:16268`, `app/docs/RELATO.md:16293`, `app/docs/RELATO.md:16324`, `bin/codex_admissao.py:50–70`, `bin/codex_vagas.conf:1`, `bin/tests/test_codex_n_vagas.sh:291–303`.

| Arquivo e hunk antigo | Situação na cópia atual |
|---|---|
| `CLAUDE.md` `-297` | **Aplica.** PARADA 6(c) ainda diz `teto 2 construtores`. O rascunho novo aponta para CODEX item 1. `CLAUDE.md:305–309` |
| `CLAUDE.md` `-365` | **Rebase.** O pouso de N=3 reescreveu a frase do teto. A troca por referência à fonte continua cabendo no item 1. `CLAUDE.md:406–418`, `app/docs/RELATO.md:288` |
| `bin/codex_admissao.py` `-1`, `-34` | **Aplicam.** O cabeçalho e a descrição do provisionamento ainda dizem `1..3`. `bin/codex_admissao.py:4`, `bin/codex_admissao.py:37–39` |
| `bin/codex_admissao.py` `-14`, `-47`, `-62` | **Rebase.** O teto virou 3, o universo ficou fixo e `n_fora` ainda tem dois limites. Quando o universo deriva do teto, o teste separado do teto fica redundante. `bin/codex_admissao.py:17`, `bin/codex_admissao.py:50–70` |
| `bin/codex_admissao.py` `-312` | **Aplica.** `--universo` continua ausente. No novo diff a consulta retorna antes de instalar tratadores e fechar FDs. `bin/codex_admissao.py:312–323` |
| `bin/codex_pergunta.sh` `-50`, `-426` | **Aplicam com deslocamento.** O cabeçalho e o pré-check ainda pressupõem três vagas. `bin/codex_pergunta.sh:59–64`, `bin/codex_pergunta.sh:539–544` |
| `bin/codex_pergunta.sh` `-486`, `-499` | **Aplicam com deslocamento.** A pré-checagem dos inodes ainda usa `vaga.{1..3}` e o comentário do coproc ainda diz `1..3`. `bin/codex_pergunta.sh:589–609` |
| `bin/codex_pergunta.sh` `-513`, `-755` | **Aplicam com deslocamento.** O parser de `VAGA` e a leitura do N em M6 ainda limitam a três. `bin/codex_pergunta.sh:613–624`, `bin/codex_pergunta.sh:933–938` |
| `bin/codex_vagas.conf` `-1` | **Rebase.** A transição agora é `3 → 4`. `bin/codex_vagas.conf:1` |
| `bin/tests/test_codex_n_vagas.sh` `-1`, `-83`, `-241` | **Aplicam com deslocamento.** Cabeçalho antigo, fixture com três inodes e coleta de vagas livres com três nomes. `bin/tests/test_codex_n_vagas.sh:3–7`, `bin/tests/test_codex_n_vagas.sh:87–91`, `bin/tests/test_codex_n_vagas.sh:248–254` |
| `bin/tests/test_codex_n_vagas.sh` `-269` | **Aplica como comentário.** O novo caso põe o lock de drenagem na vaga 4 para provar que ela conta mesmo sob N=2. `bin/tests/test_codex_n_vagas.sh:279–289` |
| `bin/tests/test_codex_n_vagas.sh` `-281` | **Cai a remoção antiga, permanece a intenção de testar N=4.** `f69a1cebf` já substituiu a recusa de N=3 pelo caso de três posses com a quarta em `SEM_VAGA`. O novo diff preserva a prova de saturação em N=4 e testa N=5 inválido também em M6. `bin/tests/test_codex_n_vagas.sh:291–303`, `app/docs/RELATO.md:288` |
| `bin/tests/test_codex_n_vagas.sh` `-317`, `-1025` | **Aplicam com deslocamento.** O inválido ainda é 4 e o dublê de titular morto ainda substitui o módulo inteiro. Com `--universo`, esse dublê precisa preservar a consulta para alcançar o coproc. `bin/tests/test_codex_n_vagas.sh:319–329`, `bin/tests/test_codex_n_vagas.sh:1023–1042` |
| `bin/tests/test_codex_n_vagas.sh` `-1139` | **Rebase.** Os dois mutantes antigos do teto foram substituídos pelo `3 → 2`. O novo caso troca esse mutante por `4 → 3` e acrescenta uma mordida para o pré-check de M6. `bin/tests/test_codex_n_vagas.sh:1150–1154`, `bin/tests/test_codex_n_vagas.sh:1178–1207` |

## 2. Diff e ordem de pouso [nao verificado]

**Teto e conf sobem para 4 no mesmo commit de instrumento, depois da medida que autoriza subir de N=3.** É o que combinam as duas linhas do BACKLOG e o molde de `f69a1cebf`. A primeira rajada real com quatro leases simultâneas fecha a aceitação com load e `/health/` no RELATO. Interpretei os avais fornecidos dessa forma porque uma rajada real em N=4 já exige que a abertura e o CONFERE aceitem 4. A rajada limpa em N=3 e os números da primeira em N=4 estão [nao verificado]. `app/docs/BACKLOG.md:2203`, `app/docs/BACKLOG.md:2223`, `app/docs/RELATO.md:288`, `bin/codex_pergunta.sh:539–543`, `bin/codex_pergunta.sh:933–938`.

O dado fornecido registra `vaga.4` em 26/11 às 15:27, inode `13545004`. O RELATO confirma o registro da vaga, e a identidade e a regularidade atuais do inode estão [nao verificado]. O diff depende desse provisionamento. Para reverter a 3, primeiro é preciso drenar a lease da vaga 4 antes de trocar para um universo que deixa de sondá-la. Uma raiz antiga do wrapper também continua recusando o blob novo, pois o wrapper lê o titular da própria raiz e o N da `main` viva. `app/docs/RELATO.md:362`, `bin/codex_pergunta.sh:95–96`, `bin/codex_pergunta.sh:539–543`, `bin/codex_pergunta.sh:589–609`, `bin/codex_admissao.py:12–13`, `bin/codex_admissao.py:203–218`, `bin/codex_admissao.py:226–252`.

Leitores e dependências:

- **Titular e wrapper.** `TETO_ANTES_DA_MEDIDA` é lido por `n_fora`. O titular usa `UNIVERSO` para abrir os inodes, contar todas as leases e escolher a menor vaga livre até N. O wrapper lê `vagas_codex` do blob na abertura e em M6, valida a provisão e interpreta o protocolo do titular. O diff deriva o universo do teto e mantém `n_fora` nos dois pontos do titular. `bin/codex_admissao.py:50–70`, `bin/codex_admissao.py:196–218`, `bin/codex_admissao.py:226–271`, `bin/codex_pergunta.sh:539–543`, `bin/codex_pergunta.sh:589–624`, `bin/codex_pergunta.sh:933–938`.
- **ESTADO.** `bin/codex_vagas_estado.py` lê a trilha, agrupa por `(pid, k)` e conta por `k` sem faixa fixa. `bin/gerar_estado.py` chama esse leitor. Ambos já aceitam a chave `"4"`. `bin/codex_vagas_estado.py:18–19`, `bin/codex_vagas_estado.py:30–59`, `bin/gerar_estado.py:280–287`.
- **Disjuntor e hooks.** O PreToolUse liga o disjuntor, cuja via de vagas no wrapper é a validação do CENSO, além da leitura da lista fechada por nome. O Stop lê a ordem do BACKLOG e prova a chamada de censo. Os hooks Git versionados delegam a `pre-push.sh` e `commit_msg.sh`. Esses pontos não exigem mudança de capacidade. A régua já executa `bin/tests/test_*.sh` e pega o novo selo pelo nome. `.claude/settings.json:3–9`, `.claude/settings.json:62–68`, `bin/disjuntor.py:2222–2234`, `bin/disjuntor.py:2457–2465`, `bin/disjuntor.py:2900–2909`, `bin/hook_stop_fila1.py:241`, `bin/hook_stop_fila1.py:775–819`, `bin/hooks.sh:10–15`, `bin/hooks.sh:67–81`, `bin/regua.sh:134–145`.
- **Outra fixture obrigatória.** Incluí `test_codex_pergunta.sh` porque ele provisiona só três inodes mesmo sob N=1. O selo WRAPPER-2 também chama essa fixture. Mantive a correção das expansões de `rm` dentro de `test_codex_n_vagas.sh`, conforme o achado registrado para a obra. `bin/tests/test_codex_pergunta.sh:113–118`, `bin/tests/test_wrapper2_lista_fechada.sh:65–70`, `app/docs/RELATO.md:300`, `bin/tests/test_rm_com_guarda.sh:41–72`.

O diff abaixo passou em `git apply --check --verbose` contra a cópia. Em memória, passaram `bash -n`, a compilação do Python, a consulta `--universo`, as entradas de `n_fora` e os oito mutantes do selo estrutural. O selo funcional completo cria repos, worktrees e arquivos temporários. Seu resultado com o diff está [nao verificado]. `bin/codex_admissao.py:64–70`, `bin/codex_admissao.py:312–323`, `bin/tests/test_codex_n_vagas.sh:27–32`, `bin/tests/test_codex_n_vagas.sh:57–91`, `bin/tests/test_codex_n_vagas.sh:190–193`.

```diff
diff --git a/CLAUDE.md b/CLAUDE.md
--- a/CLAUDE.md
+++ b/CLAUDE.md
@@ -307,3 +307,3 @@
      com `RESPONDIDA por <aval/hora>`, e nunca duas linhas da mesma obra dizendo coisas opostas; (c) ordem das vagas: fila 1
-     (contrato 20 e itens do placar L-099), depois negocio, depois instrumento, teto 2 construtores conferido ANTES de abrir;
+     (contrato 20 e itens do placar L-099), depois negocio, depois instrumento, teto = vagas_codex do wrapper (medido, ver CODEX item 1) conferido ANTES de abrir;
      (d) agente esperando job proprio so para se o job estiver destacado (trava/setsid) E uma obra de fila 1 precisar da vaga;
@@ -410,3 +410,3 @@
      nada se usa e a wt NAO se remove, outra chamada pode estar nela. O wrapper guarda ate N Codex construtores por repositorio, N = `vagas_codex` do blob
-     `bin/codex_vagas.conf` de `refs/heads/main` (universo das vagas 1..3; o codigo RECUSA vagas_codex acima do teto `bin/codex_admissao.py::TETO_ANTES_DA_MEDIDA` (3 pelo corte CODEX-3-JA-E-4-DEPOIS-2611; era 2 pelo WRAPPER-N-VAGAS-ENTRA-V2), na abertura e no CONFERE; 4 = obra N4, universo 1..N; o ambiente nao conta). LEASE (M-LEASE): a vaga k e o flock do kernel em
+     `bin/codex_vagas.conf` de `refs/heads/main` (universo das vagas derivado de `bin/codex_admissao.py::TETO_CONSTRUTORES`, o teto medido; o codigo RECUSA vagas_codex acima do teto na abertura e no CONFERE; o ambiente nao conta). LEASE (M-LEASE): a vaga k e o flock do kernel em
      `logs/vagas/vaga.k` (inodes registrados UMA vez pelo Code no ato do pouso, com trilha -- aval WRAPPER-N-VAGAS-ENTRA-V2; o wrapper nunca os cria), segurado pelo
diff --git a/bin/codex_admissao.py b/bin/codex_admissao.py
--- a/bin/codex_admissao.py
+++ b/bin/codex_admissao.py
@@ -3,3 +3,3 @@
 
-A AUTORIDADE de "vaga k ocupada" e o flock do kernel em <repo vivo>/logs/vagas/vaga.k (k=1..3), segurado por TODO
+A AUTORIDADE de "vaga k ocupada" e o flock do kernel em <repo vivo>/logs/vagas/vaga.k (k em UNIVERSO), segurado por TODO
 escritor da chamada: este processo e o executor (codex e descendentes, que recebem o fd por pass_fds). O registro
@@ -16,3 +16,4 @@
     codex_admissao.py <vdir> <N> <legado> <wt>
-  N: formato 1..3 (o universo), e acima de TETO_ANTES_DA_MEDIDA (3) RECUSA, na abertura e no CONFERE (juiz n_fora).
+  N: um digito de 1 ate TETO_CONSTRUTORES. Fora do universo RECUSA na abertura e no CONFERE (juiz n_fora).
+  `codex_admissao.py --universo` lista as vagas para o wrapper, sem abrir leases.
   responde 1 linha: `VAGA k=<k> vivas=<n> ocupadas=<k,k|-> legado=<0|1>` | `SEM_VAGA vivas=<n> ocupadas=<...>` |
@@ -36,3 +37,3 @@
   que estiver la e de outro dono e o portao nao pode ler arquivos por ele (V2 verif_v2: "nao sei").
-  O PROVISIONAMENTO de <vdir> (vaga.1..3 + meta.lock, arquivos regulares unicos) e o exame dos registros vaga.k.json
+  O PROVISIONAMENTO de <vdir> (vaga.k para cada k em UNIVERSO + meta.lock, arquivos regulares unicos) e o exame dos registros vaga.k.json
   sao ATO DO CODE NO POUSO, uma vez, com trilha (aval WRAPPER-N-VAGAS-ENTRA: o --provisiona reprovou no verificador v5 e [nao verificado]
@@ -49,8 +50,6 @@
 
-UNIVERSO = (1, 2, 3)
-# TETO DE N (aval WRAPPER-N-VAGAS-ENTRA-V2 fixou 2 antes da medida; o corte CODEX-3-JA-E-4-DEPOIS-2611, 26/11 14:30, o
-#   sobe a 3 com a medida do selo test_codex_n_vagas.sh: 3 posses juntas + a 4a espera). O universo segue 1..3 (as 3
-#   vagas provisionadas contam ocupacao); o VALOR de N acima do teto RECUSA, nunca vira menor calado. Subir o teto e
-#   mudar ESTA linha + vagas_codex do bin/codex_vagas.conf; reversao = 2 nas duas. N=4 e a obra N4 (universo 1..N).
-TETO_ANTES_DA_MEDIDA = 3  #V:teto
+# Teto medido, piso 3 (FAXINA-E-N4). Mudar junto com vagas_codex em bin/codex_vagas.conf
+# e registrar a medida da rajada no RELATO. Todas as vagas provisionadas do universo contam na drenagem.
+TETO_CONSTRUTORES = 4  #V:teto
+UNIVERSO = tuple(range(1, TETO_CONSTRUTORES + 1))
 ID_CHAMADA = re.compile(r"[A-Za-z0-9][A-Za-z0-9._-]*_[0-9]{8}_[0-9]{6}_[0-9]+")
@@ -65,6 +64,4 @@
     """FONTE UNICA de "N (vagas_codex do blob de main) e admissivel": motivo da recusa, ou None. Lido na abertura (titular) e na M6 (_confere)."""
-    if not (n.isdigit() and len(n) == 1 and 1 <= int(n) <= len(UNIVERSO)):
+    if len(n) != 1 or n not in "123456789" or int(n) > len(UNIVERSO):
         return "vagas_codex '%s' fora de 1..%d" % (n, len(UNIVERSO))
-    if int(n) > TETO_ANTES_DA_MEDIDA:
-        return "vagas_codex=%s acima do teto %d (corte CODEX-3-JA-E-4-DEPOIS-2611)" % (n, TETO_ANTES_DA_MEDIDA)
     return None
@@ -312,2 +309,5 @@
 def main():
+    if sys.argv[1:] == ["--universo"]:
+        print(" ".join(str(k) for k in UNIVERSO))
+        return 0
     for s in (signal.SIGTERM, signal.SIGINT, signal.SIGHUP):   # nao SIG_IGN: o tratador volta ao default no exec do executor
diff --git a/bin/codex_pergunta.sh b/bin/codex_pergunta.sh
--- a/bin/codex_pergunta.sh
+++ b/bin/codex_pergunta.sh
@@ -60,3 +60,3 @@
 #       2 PRE_CHECK; o ambiente nao conta). A AUTORIDADE de "vaga k ocupada" e o flock do kernel em `logs/vagas/vaga.k`
-#       (k=1..3, inodes PROVISIONADOS pelo Code no pouso, a mao, com trilha: ausente, symlink, hardlink ou nao regular = [nao verificado]
+#       (k no universo de codex_admissao.py, inodes PROVISIONADOS pelo Code no pouso, a mao, com trilha: ausente, symlink, hardlink ou nao regular = [nao verificado]
 #       2, nunca recriado). O titular (`bin/codex_admissao.py`, coproc) toma o menor k <= N livre (k=1 junto com a gemea
@@ -542,3 +542,7 @@
   VAGAS_N="$(sed -n 's/^vagas_codex=//p' <<<"$_CONF")"; META_S="$(sed -n 's/^meta_timeout_s=//p' <<<"$_CONF")"
-  [[ "$VAGAS_N" =~ ^[1-3]$ ]] || _recusa2 "vagas_codex='$VAGAS_N' fora de 1..3 (conf de main)"     #V:vagas_n
+  _UNI="$(python3 -I "$R/bin/codex_admissao.py" --universo)" \
+    && [[ "$_UNI" =~ ^[1-9](\ [1-9])*$ ]] || _recusa2 "universo das vagas ilegivel de codex_admissao.py --universo"
+  read -r -a _VAGAS_UNIVERSO <<<"$_UNI"
+  _UMAX="${_UNI##* }"
+  { [[ "$VAGAS_N" =~ ^[1-9]$ ]] && [ "$VAGAS_N" -le "$_UMAX" ]; } || _recusa2 "vagas_codex='$VAGAS_N' fora de 1..$_UMAX (conf de main)"     #V:vagas_n
   [[ "$META_S" =~ ^[1-9][0-9]{0,2}$ ]] || _recusa2 "meta_timeout_s='$META_S' fora de 1..999 (conf de main)"   #V:meta_s
@@ -592,3 +596,5 @@
   { [ -d "$VV" ] && [ ! -L "$VV" ]; } || _recusa2 "logs/vagas nao provisionada em $VDIR (ato do Code no pouso)"   #V:provisao
-  for _l in "$META" "$VV"/vaga.{1..3}; do
+  _VL=("$META")
+  for _k in "${_VAGAS_UNIVERSO[@]}"; do _VL+=("$VV/vaga.$_k"); done
+  for _l in "${_VL[@]}"; do
     { [ -f "$_l" ] && [ ! -L "$_l" ] && [ "$(stat -c %h "$_l" 2>/dev/null)" = 1 ]; } || _recusa2 "$_l nao provisionada (ausente, symlink, hardlink ou nao regular)"   #V:provisao
@@ -605,3 +611,3 @@
   _SEQ0="$(_seq)"; [[ "$_SEQ0" =~ ^[0-9]+$ ]] || _recusa2 "geracao de pausa $VV/pausa.seq ilegivel ('$_SEQ0')"
-  # (M2/M-LEASE) o TITULAR da lease (bin/codex_admissao.py, coproc) conta os locks ocupados no universo 1..3, toma o menor
+  # (M2/M-LEASE) o TITULAR da lease (bin/codex_admissao.py, coproc) conta os locks ocupados em todo o universo, toma o menor
   #   k <= N livre (k=1 com a gemea legada logs/construtor.vaga) e segura o fd; o executor o recebe por pass_fds e mais
@@ -619,7 +625,8 @@
   esac
-  _MEU="$(sed -n 's/.*k=\([1-3]\).*/\1/p' <<<"$_ADM_RESTO")"; _VIVAS="$(sed -n 's/.*vivas=\([0-3]\).*/\1/p' <<<"$_ADM_RESTO")"
+  _MEU="$(sed -n 's/^k=\([1-9]\) .*/\1/p' <<<"$_ADM_RESTO")"; _VIVAS="$(sed -n 's/.* vivas=\([0-9]\) .*/\1/p' <<<"$_ADM_RESTO")"
   _OC="$(sed -n 's/.*ocupadas=\([-0-9,]*\).*/\1/p' <<<"$_ADM_RESTO")"; _LEG="$(sed -n 's/.* legado=\([01]\)$/\1/p' <<<"$_ADM_RESTO")"
-  { [[ "$_MEU" =~ ^[1-3]$ ]] && [[ "$_VIVAS" =~ ^[0-3]$ ]] && [[ "$_LEG" =~ ^[01]$ ]]; } || _recusa2 "resposta do titular ilegivel: $_ADM_RESTO"
+  { [[ "$_MEU" =~ ^[1-9]$ && "$_VIVAS" =~ ^[0-9]$ && "$_LEG" =~ ^[01]$ ]] \
+    && [ "$_MEU" -le "$_UMAX" ] && [ "$_VIVAS" -le "$_UMAX" ]; } || _recusa2 "resposta do titular ilegivel: $_ADM_RESTO"
   _VF="$VV/vaga.$_MEU.json"
-  [ $((_VIVAS+1)) -le "$VAGAS_N" ] || _recusa75 SEM_VAGA "N+1: $_VIVAS vaga(s) viva(s) no universo 1..3 + esta > vagas_codex=$VAGAS_N"   #V:n_mais_1
+  [ $((_VIVAS+1)) -le "$VAGAS_N" ] || _recusa75 SEM_VAGA "N+1: $_VIVAS vaga(s) viva(s) no universo 1..$_UMAX + esta > vagas_codex=$VAGAS_N"   #V:n_mais_1
   _recusa_portao() { MOTIVO=PORTAO; _recusa2 "vaga $_MEU fechada pelo portao ($_VIVAS outra(s) viva(s)): $*"; }
@@ -934,3 +941,3 @@
   _N6="$(git -C "$VIVO" cat-file blob refs/heads/main:bin/codex_vagas.conf 2>/dev/null | sed -n 's/^vagas_codex=//p')"
-  [[ "$_N6" =~ ^[1-3]$ ]] || { MOTIVO=REVALIDACAO; _recusa2 "vagas_codex='$_N6' de main fora de 1..3 na autorizacao"; }
+  { [[ "$_N6" =~ ^[1-9]$ ]] && [ "$_N6" -le "$_UMAX" ]; } || { MOTIVO=REVALIDACAO; _recusa2 "vagas_codex='$_N6' de main fora de 1..$_UMAX na autorizacao"; }   #V:vagas_n_m6
   echo "CONFERE $_N6" >&"$_AIN" || { MOTIVO=REVALIDACAO; _recusa2 "o titular da lease morreu antes da autorizacao (CONFERE nao entregue)"; }   #V:confere_echo
diff --git a/bin/codex_vagas.conf b/bin/codex_vagas.conf
--- a/bin/codex_vagas.conf
+++ b/bin/codex_vagas.conf
@@ -1,2 +1,2 @@
-vagas_codex=3
+vagas_codex=4
 meta_timeout_s=30
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -3,3 +3,3 @@
 # `bin/codex_pergunta.sh --construtor` com N = `vagas_codex` do blob bin/codex_vagas.conf de refs/heads/main do repo VIVO
-#   (o ambiente nao conta; formato 1..3, TETO 2 antes da medida em bin/codex_admissao.py::TETO_ANTES_DA_MEDIDA): vaga k = <viva>/logs/vagas/vaga.<k> (inode provisionado pelo
+#   (o ambiente nao conta; um digito de 1 ate TETO_CONSTRUTORES em bin/codex_admissao.py): vaga k = <viva>/logs/vagas/vaga.<k> (inode provisionado pelo
 #   Code no pouso, a mao, nunca recriado), k=1 junto com a gemea legada logs/construtor.vaga; quem toma a vaga e o
@@ -88,4 +88,5 @@
 _n 2
-# provisionamento a mao (como o Code no pouso): 3 inodes + meta, nunca recriados pelo wrapper [nao verificado]
-_prov() { mkdir -p "$VV"; local k; for k in 1 2 3; do [ -f "$VV/vaga.$k" ] || : > "$VV/vaga.$k"; done; [ -f "$VV/meta.lock" ] || : > "$VV/meta.lock"; }
+# Provisiona o universo da base antes dos mutantes. O wrapper apenas abre esses inodes.
+UNI="$(python3 -I "$T/orig_adm.py" --universo)" || exit 1
+_prov() { mkdir -p "$VV"; local k; for k in $UNI; do [ -f "$VV/vaga.$k" ] || : > "$VV/vaga.$k"; done; [ -f "$VV/meta.lock" ] || : > "$VV/meta.lock"; }
 _prov
@@ -247,6 +248,6 @@
 }
-_livres() {  # espera (ate 10 s) as 3 vagas e a legada sem dono
-  local i=0 k
+_livres() {  # espera o universo inteiro e a vaga legada, ate 100 sondagens
+  local i=0 k f
   while [ $i -lt 100 ]; do
-    k=0; for f in "$VV"/vaga.1 "$VV"/vaga.2 "$VV"/vaga.3 "$VD/construtor.vaga"; do [ -e "$f" ] && _presa "$f" && k=1; done
+    k=0; for f in "$VV"/vaga.[1-9] "$VD/construtor.vaga"; do [ -e "$f" ] && _presa "$f" && k=1; done
     [ "$k" -eq 0 ] && return 0; /usr/bin/sleep 0.1; i=$((i+1))
@@ -257,3 +258,3 @@
   _solta_todas; _livres || echo "  (cenario) vaga ainda presa depois de soltar tudo"
-  rm -rf "$VD"/construtor.vaga* "$VD"/construtor.vagas.lock "$VD/pausas" "$VLOG"; rm -f "$VV"/*.json; rm -rf "$VV/historico"
+  rm -rf "${VD:?}"/construtor.vaga* "${VD:?}"/construtor.vagas.lock "${VD:?}/pausas" "${VLOG:?}"; rm -f "$VV"/*.json; rm -rf "${VV:?}/historico"
   rm -f "$T"/

[truncado em 20000 de 42806 caracteres]

## 29/11 17:50 · sessao 98f6d757014b · RAZAO-DA-SOBRA · construtor · origem=Code

A c10 ancora o selo E1 na **v4 de `REGRA_VERSOES`**, consultada pelo número da versão. As asserções continuam exigindo que o início da competência `2026-10`, o modelo e a migration 0053 coincidam em **21/09/2026**, com a mesma data nas duas constraints. A edição ficou no selo e no comentário do modelo. [Selo E1](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e1_v6_horizonte.py:36) · [Comentário do modelo](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/models.py:2698)

### Diff do selo

```diff
--- a/app/chamados/tests/test_e1_v6_horizonte.py
+++ b/app/chamados/tests/test_e1_v6_horizonte.py
@@ -2,5 +2,5 @@
 
   (H) o indice e o backfill valem SO do horizonte L-124 para frente (`PerguntaDisputa.HORIZONTE_DO_FATO`, o 1o dia da
-      competencia do maior horizonte de `ponto/services/cartorio.py::REGRA_VERSOES`); abaixo dele o acervo e historia
+      competencia do horizonte da v4 de `ponto/services/cartorio.py::REGRA_VERSOES`); abaixo dele o acervo e historia
       congelada -- o banco nao o indexa, o agrupamento/backfill nao o medem, e a PORTA continua a ve-lo (`do_fato` nao
       recorta: sem isso a emissao nasceria a irma ao lado da linha velha);
@@ -34,8 +34,8 @@
 
 class HorizonteDeclaradoTest(TestCase):
 
-    def test_horizonte_e_o_inicio_da_competencia_do_maior_horizonte_declarado(self):
+    def test_horizonte_e_o_inicio_da_competencia_da_versao_que_introduziu_o_indice(self):
         from ponto.janelas import janela_atual
         from ponto.services.cartorio import REGRA_VERSOES
-        a, m = (int(x) for x in max(h for _v, h in REGRA_VERSOES).split('-'))
+        a, m = (int(x) for x in dict(REGRA_VERSOES)[4].split('-'))
         ini, fim = janela_atual(datetime.date(a, m, 1))
         if (fim.year, fim.month) != (a, m):
```

### Quem escreve, quem lê e o que a v5 move

| Símbolo | Escrita e leitura |
|---|---|
| `HORIZONTE_DO_FATO` | O módulo declara `21/09/2026` e `PerguntaDisputa` reexporta o valor. As constraints de marco e episódio leem a constante do módulo. A 0053 declara sua própria cópia, usada pelo guarda e pelas condições dos índices. `chamados/models.py:2706`, `:2818`, `:3964`, `:3970` · `chamados/migrations/0053_pergunta_unica_por_familia.py:28`, `:33`, `:39`, `:61`, `:66` |
| Leitores de runtime de `HORIZONTE_DO_FATO` | `q_do_horizonte` lê o atributo da classe. `_no_fato`, o agrupamento, os contadores, o dedup e o backfill passam por esse predicado. O backfill também lê a data diretamente na conferência por empresa e nas mensagens. `chamados/services/fio.py:1746`, `:1753`, `:1770`, `:2303`, `:2356`, `:2379` · `chamados/management/commands/dedup_perguntas_fato.py:79` · `chamados/management/commands/backfill_decisoes_pergunta.py:60`, `:132`, `:189`, `:307`, `:329`, `:428`, `:545`, `:611`, `:637` |
| `REGRA_VERSOES` | O cartório declara a tupla, valida as entradas no import e escolhe em `versao_para` a maior **versão aplicável** pelo corte da empresa. O corpo usa a versão na impressão e na seleção da razão na ata. O placar e o PDF sem ata também consultam a versão. `ponto/services/cartorio.py:162`, `:273`, `:284`, `:302`, `:1160`, `:1267`, `:1496`, `:1962` · `relatorios/pdf_espelho.py:567` |
| Leitores em testes | Para a data do índice, E1, lotes F5 e reapontamento leem o atributo. Para a tupla, E1 lê a v4, O219 exige a tupla completa, Isento compara o recorte até `2026-10`, Grade v5 usa as três primeiras entradas nas simulações e os três casos da c9 extraem a declaração viva. `chamados/tests/test_e1_v6_horizonte.py:39`, `:44`, `:49` · `chamados/tests/test_e4c_f5_voltaA_lotes.py:69` · `chamados/tests/test_porta_reapontamento_pergunta.py:435` · `ponto/tests/test_o219_versao_da_regra.py:79`, `:252` · `ponto/tests/test_e3_isento_na_impressao.py:105` · `ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:51`, `:143` · `ponto/tests/test_c7_razao_sobra_sem_banco.py:58` |

Comparei com **as duas bases**. A AST de `chamados/models.py` é idêntica. A 0053, `fio.py`, o backfill e o dedup são idênticos byte a byte. Em memória, `_no_fato` continuou produzindo `data_evento__gte=21/09/2026` para marco e episódio. O backfill continuou retornando 21/09 sem divergência para corte 21 e 28/09 com divergência para corte 28. **Nenhum leitor de runtime do índice recebe outra data com a v5.** `chamados/models.py:2706`, `:2818`, `:3964`, `:3970` · `chamados/migrations/0053_pergunta_unica_por_familia.py:28` · `chamados/services/fio.py:1746`, `:1770` · `chamados/management/commands/backfill_decisoes_pergunta.py:185`

O `git grep` encontrou um só cálculo executável do **maior horizonte da tupla** como data do índice, no E1 da c9. O comentário congelado da 0053 registra a formulação da época. Os outros resultados próximos são o máximo **da versão aplicável** e seu selo O219, o piso próprio de emissão O44, a declaração própria de X1, a foto histórica C12 e duas menções no relato, uma sobre instante e outra sobre versão aplicável. `1c5d1ddd1:app/chamados/tests/test_e1_v6_horizonte.py:39` · `chamados/migrations/0053_pergunta_unica_por_familia.py:9` · `ponto/services/cartorio.py:293`, `:303`, `:306`, `:324` · `ponto/tests/test_o219_versao_da_regra.py:129` · `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:440` · `chamados/tests/e4b_c12_base.json:24` · `docs/RELATO.md:1393`, `:2323`

Com corte 21, confirmei em memória que o maior rótulo vai de `2026-10` para `2026-11`. `versao_para` conserva **1** em 20/09 e **4** em 21/09 e 20/10. Em 21/10 e 21/11, passa de **4 para 5**. O219 já cobra a entrada v5 desde a c9. As simulações de Isento e Grade v5 preservam seus recortes. `ponto/janelas.py:10`, `:24` · `ponto/services/cartorio.py:162`, `:299` · `ponto/tests/test_o219_versao_da_regra.py:79`, `:92` · `ponto/tests/test_e3_isento_na_impressao.py:105` · `ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:51`

### Testes sem banco e RED-CERTO [nao verificado]

**100 testes passaram**, em três execuções. Foram 6 diretamente com `unittest` para os três casos da c9, o render e os dois selos da porta. Outros 92 passaram com dublês de importação para O219 (22), dispensa (8), `out` (17), `nunca_bateu` em memória (24), E3 pós-suíte (7), Isento (8), B5-u (4), pausa L-032 (1) e o selo de fonte do cartão (1). Os 2 métodos do E1 rodaram por extração AST com dublês de `Q` e constraints. No caso de relógio do O219, usei um relógio dublado em memória. A execução com Django e `freezegun` reais fica **[nao verificado]**. `ponto/tests/test_c7_razao_sobra_sem_banco.py:25`, `:140` · `ponto/tests/test_razao_sobra_porta_pdf.py:174` · `ponto/tests/test_o219_versao_da_regra.py:192` · `ponto/tests/test_ausencia_ata_dispensa.py:21` · `ponto/tests/test_out_do_lote.py:188` · `ponto/tests/test_e3_nb_impressao_memoria.py:190` · `chamados/tests/test_e3_pos_suite_sem_banco.py:19` · `ponto/tests/test_e3_isento_na_impressao.py:43` · `ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:34` · `escala/tests/test_razao_sobra_fonte.py:163` · `relatorios/tests/test_falta_um_significado.py:144` · `chamados/tests/test_e1_v6_horizonte.py:34`

| Caso | RED observado | Mutante executado em memória |
|---|---|---|
| E1 | Na c9, a comparação recebeu `21/09/2026 != 21/10/2026`. | Apagar a seleção da v4 e restaurar `max(h for _v, h in REGRA_VERSOES)` reproduziu a falha. Mover somente a entrada da v4 para `2026-11` também derrubou a mesma asserção. `chamados/tests/test_e1_v6_horizonte.py:39`, `:44` |
| Foto anterior, impressão vencida, sem fato novo | Na c7, a ata e a impressão foram regravadas. | Apagar toda a guarda que conserva a foto reproduziu a falha. `ponto/tests/test_c7_razao_sobra_sem_banco.py:144` · `ponto/services/cartorio.py:1501` |
| Primeiro dia da competência 11 | Na c7, houve zero carimbos, com um esperado. | Apagar a entrada v5 da tupla reproduziu a falha. `ponto/tests/test_c7_razao_sobra_sem_banco.py:152` · `ponto/services/cartorio.py:162` |
| Fato novo antes da competência 11 | Na c7, a nova lavra da v4 trazia `razoes_orfas`. | Forçar `incluir_razoes=True` na ata persistida reproduziu a falha. Apagar a condição sobre fato novo na guarda também derrubou o caso, com zero lavras. `ponto/tests/test_c7_razao_sobra_sem_banco.py:162`, `:166` · `ponto/services/cartorio.py:1504`, `:1962` |

Confirmei a lacuna registrada na c9. O mutante do coletor que volta a projetar só horas com razão `DESCONHECIDA` passa pelo selo AST. No trecho do coletor executado em memória com duas batidas no mesmo minuto, esse mutante marcou as duas como sobras e zerou o aberto. A leitura crua no cartão e a retirada da checagem de `entradas_abertas` no render derrubaram seus respectivos testes. `ponto/tests/test_razao_sobra_porta_pdf.py:179`, `:182` · `relatorios/pdf_espelho.py:566`, `:581`, `:656` · `ponto/tests/test_c7_razao_sobra_sem_banco.py:35`

### Pista

**[nao verificado]** Os casos ORM do E1 ficam na pista, incluindo unicidade na borda, acervo, canônica, contadores, recusa do backfill e reemissão. Também ficam os cinco casos ORM da fonte, a lavra e col306, os leitores de chamado, folha, supra, espelho e PDF, e os dois casos de comportamento de Falta Um Significado. `chamados/tests/test_e1_v6_horizonte.py:63`, `:477`, `:507` · `escala/tests/test_razao_sobra_fonte.py:86` · `ponto/tests/test_razao_sobra_lavra.py:25`, `:193` · `ponto/tests/test_razao_sobra_leitores.py:32` · `relatorios/tests/test_falta_um_significado.py:93`, `:121`

**[nao verificado]** Também ficam Isento ORM, B5-u real, Grade, X1, os controles e mutantes ORM do E4c B2, os quatro tetos SQL do chokepoint e o PDF da marca espúria. Dados de produção, suíte Django e certificação seguem **[nao verificado]**. A certificação dos REDs e dos mutantes cabe ao Code e ao verificador Opus. `ponto/tests/test_e3_isento_na_impressao.py:252` · `ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:79` · `ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:41` · `escala/tests/test_grade_folga_vale_em_toda_competencia.py:99` · `ponto/tests/test_x1_folga_sem_adesao.py:39` · `chamados/tests/test_e4c_b2_cerca_retratar.py:548`, `:593`, `:623` · `ponto/tests/test_selo_chokepoint_escrita.py:491`, `:526` · `relatorios/tests/test_cartao_marca_espuria.py:70` · `docs/LEIS.md:147`

### `git diff --stat`

`git diff --check` passou. A contagem nas duas bases foi de **0 `except` adicionados e 0 removidos**. O delta c10 é o comentário do modelo e o selo mostrado acima. `chamados/models.py:2698` · `chamados/tests/test_e1_v6_horizonte.py:3`, `:36`

**Contra `1c5d1ddd1`**

```text
 app/chamados/models.py                     | 14 +++++++-------
 app/chamados/tests/test_e1_v6_horizonte.py |  6 +++---
 2 files changed, 10 insertions(+), 10 deletions(-)
```

**Contra `595cb42aa`**

```text
 app/chamados/models.py                             |  14 +-
 app/chamados/tests/test_e1_v6_horizonte.py         |   6 +-
 app/core/templatetags/hasner_filters.py            |   6 +
 app/escala/orfa_classe.py                          | 131 +++++++----
 app/escala/services/leitor_celula.py               |  36 ++-
 app/escala/tests/test_razao_sobra_fonte.py         | 183 +++++++++++++++
 app/escala/utils.py                                | 156 +++++++++----
 .../management/commands/processar_cartorio.py      |   3 +
 app/ponto/services/cartorio.py                     |  73 +++++-
 app/ponto/services/espelho.py                      |   8 +-
 app/ponto/supra_juiz.py                            |  13 +-
 app/ponto/tests/test_c7_razao_sobra_sem_banco.py   | 169 ++++++++++++++
 app/ponto/tests/test_e3_isento_na_impressao.py     |   7 +-
 app/ponto/tests/test_o219_versao_da_regra.py       |   4 +-
 app/ponto/tests/test_razao_sobra_lavra.py          | 243 +++++++++++++++++++
 app/ponto/tests/test_razao_sobra_leitores.py       | 257 +++++++++++++++++++++
 app/ponto/tests/test_razao_sobra_porta_pdf.py      | 183 +++++++++++++++
 app/relatorios/cartao_pela_celula.py               |   4 +-
 app/relatorios/pdf_espelho.py                      | 172 ++++++--------
 app/relatorios/tests/test_falta_um_significado.py  |   4 +-
 app/templates/ponto/espelho.html                   |   8 +-
 21 files changed, 1451 insertions(+), 229 deletions(-)
```

## 29/11 17:49 · sessao dd2f1bb59e13 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**5f1260bfa — CURADO no código para os itens 3, 4 e 5 do aval. BLOQUEIA a certificação do pouso a prova ORM do RED_4.** O teste volta ao caso original da c10 e chama o consumidor real, mas a execução desta cópia parou no import de `django.contrib`. Rodei os 14 testes de memória e os dois testes do selo AST extraído, todos verdes. RED_4 ORM, mutação ORM, suíte integral e efeito em produção [nao verificado]. `app/ponto/services/cartorio.py:1572`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/ponto/tests/test_adesao_cartorio_memoria.py:207`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`, `app/ponto/tests/test_csf_turno_sem_marcos.py:287`, `CLAUDE.md:442`.

| Item | Estado | Verificação |
|---|---|---|
| **(a) Aval 3 · laudo c11 1, 3 e 6(b)** | **CURADO / SEM ACHADO** | Quando há candidato a compor o CSF, a guarda lê **todas** as `PerguntaDisputa` com `celula_id=cel.pk`, inclusive carimbadas, validadas e ligadas a veredito `NULL`, vazio ou acusador. F6 lê as datas em memória e gravadas, com `conversa` decidindo se cada leitura fornece dia de fato. A consulta antecede a lavra. O veto preserva o protesto, soma 1 e deixa seguir lavra, carimbo e precedência do avulso. As duas curas da c9 seguem. `app/ponto/services/cartorio.py:1561`, `app/ponto/services/cartorio.py:1572`, `app/chamados/services/fio.py:1513`, `app/ponto/services/cartorio.py:1975`, `app/ponto/services/cartorio.py:1997`, `app/ponto/services/cartorio.py:2198`. |
| **(a) Alcance residual · laudo c11 1(ii), 2 e 6(a)** | **DE PÉ / FILA E4C-F1-B2b** | Nos dois sentidos: a guarda pode ver perguntas que o E2 exclui por carimbo, validação, veredito, C6 ou tranca. O E2 pode carimbar perguntas de **outras células** do colaborador e pode ler uma FK alterada depois da guarda. Para a mesma FK já presente na leitura, a c12 fecha o buraco do veredito acusador. O E2 relê sob trava e chama a porta existente. O coletor nessa porta continua desligado. Carimbo efetivo fora do recorte em produção [nao verificado]. `app/ponto/services/cartorio.py:1069`, `app/ponto/services/cartorio.py:1572`, `app/chamados/reconciliador.py:679`, `app/chamados/reconciliador.py:699`, `app/chamados/reconciliador.py:747`, `app/chamados/reconciliador.py:783`, `app/chamados/reconciliador.py:1515`, `app/chamados/services/fio.py:1198`, `app/chamados/services/fio.py:1640`, `app/chamados/models.py:3511`. |
| **(b) Aval 4 · laudo c11 4** | **CURADO / SEM ACHADO** | O censo encontrou três chamadas: `vigiar_escrita_de_perguntas`, `reter_se_vetada` e `_julgar_colab_corpo`. O selo registra o terceiro como leitura interina autorizada até a B2b. Injetei em memória uma quarta chamada com import apelidado. O censo produziu quatro referências e caiu na asserção `[SELO]`, com zero erros. `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1643`, `app/ponto/services/cartorio.py:1574`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:570`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:634`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:641`. |
| **(c) Aval 5 · laudo c11 6** | **CURADO / SEM ACHADO** | `cel.data` entra primeiro em `dias_csf`. O único veto chama `competencia_do_dia_entregue`, que resolve a janela da empresa e consulta K6. Se algum dia for `None`, o próprio veto encerra como indecidível e o cartório preserva o protesto. Em memória, retirar a data da célula derrubou o teste específico na asserção `protegida == 1`. `app/ponto/services/cartorio.py:1444`, `app/ponto/services/cartorio.py:1574`, `app/chamados/services/fio.py:1470`, `app/chamados/services/vigia_fio.py:849`, `app/ponto/janelas.py:60`, `app/core/juizes.py:350`, `app/ponto/tests/test_adesao_cartorio_memoria.py:232`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`. |
| **(d) RED_4 · laudo c11 5** | **CURADO no desenho / BLOQUEIA a certificação** | O caso original volta com `cobranca_indevida`, zero conversas e `apply_=True`. O `concorde` provisório fica em teste próprio. O caso exige `carimbar.assert_not_called()`, `protegida == 1`, nova lavra em novembro e fotos de setembro, decisões, TXT e retrato preservados após o consumidor. Com o veto, o chamado do caso conserva o protesto e fica fora de `_adiados`. O teste observa a releitura real do E2 no consumidor. O caminho síncrono bem-sucedido `lavra → E2 → reconciliar` tem a asserção de ordem no RED_1. O consumidor é exercitado até o retorno, com asserção de eventos lidos e falhas, sem asserção de baixa em `processado_em`. `89a772ca6:app/ponto/tests/test_csf_turno_sem_marcos.py:250`, `app/ponto/tests/test_csf_turno_sem_marcos.py:101`, `app/ponto/tests/test_csf_turno_sem_marcos.py:169`, `app/ponto/tests/test_csf_turno_sem_marcos.py:228`, `app/ponto/tests/test_csf_turno_sem_marcos.py:272`, `app/ponto/tests/test_csf_turno_sem_marcos.py:292`, `app/ponto/tests/test_csf_turno_sem_marcos.py:307`, `app/ponto/tests/test_csf_turno_sem_marcos.py:318`, `app/ponto/services/cartorio.py:1640`, `app/ponto/services/cartorio.py:1061`, `app/chamados/reconciliador.py:1497`, `app/chamados/reconciliador.py:1556`. |
| **(e) Testes existentes e `except`** | **SEM ACHADO** | A c12 substitui a expectativa da c11 que exigia excluir as perguntas sob veredito acusador. Sai a asserção interna do mock sobre o filtro antigo. O teste agora exige a chamada só com a FK, o veto e a lavra em apply. O diff tem **0 `except` novos** nos quatro arquivos. `5b3f450a0:app/ponto/tests/test_adesao_cartorio_memoria.py:222`, `5b3f450a0:app/ponto/tests/test_adesao_cartorio_memoria.py:332`, `app/ponto/tests/test_adesao_cartorio_memoria.py:222`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`, `app/ponto/tests/test_adesao_cartorio_memoria.py:437`, `app/ponto/services/cartorio.py:1567`, `app/ponto/tests/test_csf_turno_sem_marcos.py:228`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:634`. |

**Mordida do RED_4.** Restaurar `qs_perguntas_absolviveis(c).filter(celula_id=cel.pk)` é o mutante do caso acusador. Confirmei **cinco falhas de asserção, zero erros** em memória, todas em `protegida == 1`. No ORM, as primeiras asserções que detectariam a regressão são `carimbar.assert_not_called()` e `protegida == 1`. Para o `concorde` provisório, o mutante é manter só a data da célula e perder a data de setembro. Esse corte também falhou por asserção em memória. A asserção que falha primeiro no ORM de cada caso [nao verificado]. `5b3f450a0:app/ponto/services/cartorio.py:1570`, `app/chamados/reconciliador.py:747`, `app/ponto/tests/test_adesao_cartorio_memoria.py:213`, `app/ponto/tests/test_adesao_cartorio_memoria.py:222`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`, `app/ponto/tests/test_csf_turno_sem_marcos.py:248`, `app/ponto/tests/test_csf_turno_sem_marcos.py:292`.

### (f) Escritores e leitores

| Campo ou contador | Quem escreve → quem lê |
|---|---|
| `CelulaDia.pk`, `data`, `dna` e `PerguntaDisputa.celula_id` | A porta da célula cria a linha com `data` e `dna`, e a inserção atribui o PK. `_nascer` grava a FK da pergunta e `rechavear_data_evento` pode movê-la. O cartório lê `data`, exige `dna` e filtra a FK pelo PK. `app/ponto/portas/celula.py:293`, `app/ponto/portas/celula.py:306`, `app/chamados/models.py:3323`, `app/chamados/services/fio.py:1198`, `app/ponto/services/cartorio.py:1444`, `app/ponto/services/cartorio.py:1561`, `app/ponto/services/cartorio.py:1572`. |
| `PerguntaDisputa.pk`, `conversa`, `data_evento` | `_nascer` grava `conversa` e insere a pergunta. `gravar_dia_do_fato` atribui `data_evento`. F6 lê o PK e as duas fotos de `conversa` e `data_evento`. O `update(data_evento=…)` do RED monta o estoque legado só na fixture. `app/chamados/models.py:3323`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1513`, `app/ponto/tests/test_csf_turno_sem_marcos.py:248`. |
| `dias_csf`, `memo_competencia`, `csf_competencia_protegida` | O cartório monta os dias, inicia o memo e incrementa o contador por célula vetada no ramo. O veto lê os dias. `competencia_do_dia_entregue` lê e preenche o memo por empresa, mês e ano. O comando lê o contador na linha `fim` e os REDs o conferem. `app/ponto/services/cartorio.py:1442`, `app/ponto/services/cartorio.py:1574`, `app/chamados/services/fio.py:1478`, `app/chamados/services/vigia_fio.py:849`, `app/ponto/management/commands/processar_cartorio.py:72`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`. |
| `cods`, `_adiados_pela_lampada`, `julgadas`, `carimbadas` | O corpo publica `cods` e os contadores, e enfileira os chamados adiados. A lavra e a fábrica usam os códigos. `julgar_colab` drena os adiados depois da lavra, e o comando lê os contadores. `app/ponto/services/cartorio.py:1061`, `app/ponto/services/cartorio.py:1104`, `app/ponto/services/cartorio.py:1581`, `app/ponto/services/cartorio.py:1640`, `app/ponto/services/cartorio.py:1975`, `app/ponto/services/cartorio.py:1997`, `app/ponto/management/commands/processar_cartorio.py:66`. |
| `ata`, `veredito`, `protestos`, `julgada_em`, `impressao` | A porta da célula lavra, carimba e acrescenta precedência à ata. C6 e E2 leem o veredito e a prova da ata. A folha lê os protestos. O cartório usa `julgada_em` e `impressao` para decidir o pulo. `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/ponto/portas/celula.py:1242`, `app/chamados/juizes.py:1554`, `app/chamados/reconciliador.py:747`, `app/folha/export.py:1422`, `app/ponto/services/cartorio.py:1499`. |
| Carimbo, validação e decisões | `carimbar` atribui `materializada_em`, `materializada_por_id` e `via_resolucao` pela porta existente. A validação grava sua projeção e o ato via `DecisaoPergunta.registrar`. E2 filtra as colunas de carimbo e validação. C6 lê a decisão composta. `app/chamados/models.py:3420`, `app/chamados/models.py:3487`, `app/chamados/models.py:3523`, `app/chamados/services/validacao.py:164`, `app/chamados/models.py:4823`, `app/chamados/reconciliador.py:747`, `app/chamados/juizes.py:1504`. |
| TXT, retrato e outbox observados no RED | `ExportacaoDominio.registrar` e `invalidar` gravam a exportação e sua invalidação, lidas por K6. `lavrar_retrato_folha` escreve o retrato que `linhas_do_retrato` lê. A porta da célula emite `EventoCelula`. O consumidor lê os pendentes, grava a baixa ou a falha e devolve os contadores `eventos` e `falhas` lidos pelo RED. `app/folha/models.py:158`, `app/folha/models.py:182`, `app/folha/export.py:693`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/folha/retrato_folha.py:134`, `app/ponto/portas/celula.py:981`, `app/chamados/reconciliador.py:1389`, `app/chamados/reconciliador.py:1493`, `app/chamados/reconciliador.py:1547`, `app/ponto/tests/test_csf_turno_sem_marcos.py:313`. |

| Classe | Triagem |
|---|---|
| **2º juiz / derivação paralela** | **SEM ACHADO.** O cartório seleciona as linhas e entrega os dias a F6 e ao veto existente, que delega a janela e K6. `app/ponto/services/cartorio.py:1572`, `app/chamados/services/fio.py:1470`, `app/chamados/services/fio.py:1501`, `app/chamados/services/vigia_fio.py:849`. |
| **2º escritor / relógio fora da borda** | **SEM ACHADO no delta.** A mudança em produção é a troca do seletor de leitura. Lavra e carimbo continuam nas portas existentes, recebendo `agora`. `app/ponto/services/cartorio.py:1572`, `app/ponto/services/cartorio.py:1975`, `app/ponto/services/cartorio.py:1997`. |
| **Selo sem mordida** | **SEM ACHADO** no censo e nos testes de memória. **BLOQUEIA** a certificação do RED_4 ORM, conforme (d). `app/chamados/tests/test_e4c_b2b_f0_espinha.py:641`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`. |
| **Campo com dois significados** | **SEM ACHADO novo.** `data_evento` já distingue dia do turno e dia civil pela flag `conversa`. F6 respeita o discriminador nas duas fotos. O contador agrega vetos à composição, inclusive os que a c11 já contava. `app/chamados/juizes.py:339`, `app/chamados/services/fio.py:1517`, `5b3f450a0:app/ponto/services/cartorio.py:1574`, `app/ponto/services/cartorio.py:1576`. |
| **Custo SQL por célula** | **FILA — medida em produção.** A consulta da guarda substitui a da c11, e F6 já fazia uma releitura em lote por PK. O recorte maior pode trazer mais linhas e consultar K6 para competências adicionais fora do memo. Nos cinco subcasos que a c11 deixava passar, a c12 contou um dia protegido por subcaso e lavrou esse dia. Volume, latência e custo SQL na frota [nao verificado]. `5b3f450a0:app/ponto/services/cartorio.py:1570`, `app/ponto/services/cartorio.py:1572`, `app/chamados/services/fio.py:1513`, `app/chamados/services/vigia_fio.py:849`, `app/ponto/tests/test_adesao_cartorio_memoria.py:222`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`. |

## 29/11 17:46 · sessao dd010c10e6c7 · ORDEM-VIVA-2911-1700 · leitura · origem=Code

# ORDEM-VIVA-2911-1700 — censo da raia INSTRUMENTO

**A primeira ação é medir `PISTA3-CHROMIUM-SAI`.** A inteira de pouso pela porta `suite.sh` continua na VM. `SUITE-POR-IMPACTO` tem dono Codex para a parte aberta, mas o desenho anterior também incluía `pre-push.sh`, que é do opus. `CODEX-CUSTO-POR-OBRA` já tem dois arquivos fechados identificados no dossiê, então o Codex pode preparar o rascunho e o opus aplica. `bin/suite.sh:501` · `bin/suite.sh:505` · `app/docs/BACKLOG.md:1177` · `app/docs/RELATO.md:16067` · `CLAUDE.md:389`

**Base da conferência.** O anexo raspado já traz a linha `ORDEM-VIVA-2911-1700` e relata o marcador movido. Na cópia, o marcador ainda aponta para `ORDEM-VIVA-2911-1030`. A cópia veio sem `.git` e `logs/`. Os SHAs abaixo são os registrados no BACKLOG, no RELATO ou no anexo. Histórico por `git log`, conteúdo dos dossiês e `verordem` da 1700 ficam **[nao verificado]**. `app/docs/BACKLOG.md:8` · `app/docs/BACKLOG.md:1939` · `.gitignore:53`

**Regra comum aos briefs.** As mãos abaixo valem para os caminhos citados. Conferi esses caminhos com `mao_unica` da cópia. O juiz classifica diff ilegível ou registro de juízes ilegível como MÃO ÚNICA. MÃO DUPLA pede mapa e censo. A LISTA FECHADA é uma segunda decisão e alcança também o selo de `bin/tests/` que nomeia um fechado no texto da base ou da cópia. Em todos os briefs, **PROIBIDO** significa sem `except` novo, sem laço sem teto, sem tocar prod e sem misturar pouso de produto. A sessão confere o motivo do RED e o mutante antes de gravar. Instrumento novo pede contrato de cinco linhas. Merge que toca `bin/` pede o recibo do opus sobre o diff guardado. `bin/mao_unica.py:199` · `bin/mao_unica.py:220` · `bin/codex_pergunta.sh:266` · `bin/codex_pergunta.sh:276` · `CLAUDE.md:387` · `CLAUDE.md:394` · `CLAUDE.md:469` · `CLAUDE.md:471`

## A — fila da vaga que o produto deixar

### 1. `PISTA3-CHROMIUM-SAI`

- **Linha, estado e pouso.** A obra da fila é `PISTA3-CHROMIUM-SAI`, aberta para medir o ambiente. A linha registra `test_MORDE_gatilho_ausente` falhando 2/2 na pista3 e verde na pista 2 com o mesmo código de app. `SMOKE-CHROMIUM-ENCERRA-0` é o achado correlato de `test_MORDE_excecao_na_medicao`, com quatro ocorrências na linha e uma quinta anotada no RELATO. Os recortes vazio e carregado e a inteira em `7c6644b2` ficaram verdes na medição registrada às 12:32. Isso deixa a causa **[nao verificado]**. O componente de rota `SUITE-ROTEIA-F2` já pousou como `a6e4ed534`, e o RELATO registra a troca posterior do host automático para `pista3`. SHA de pouso da obra CHROMIUM **[nao verificado]**. `app/docs/BACKLOG.md:2702` · `app/docs/BACKLOG.md:842` · `app/docs/RELATO.md:16308` · `app/docs/RELATO.md:16266` · `app/docs/BACKLOG.md:2274` · `app/docs/RELATO.md:15609`
- **O que o 1730 exige.** `--dir` com recorte efetivo ou inteira `pre-opus <OBRA>` pode ir para fora da VM. A rota automática aponta para pista3 e a pista 2 consta como pedido direto. A inteira `pouso <OBRA>` fica fora da condição de roteamento. Se houver recorte elegível com motivo `pouso`, o `case` da linha 505 também manda à VM. Sem `--dir`, a chamada segue pela VM. Uma inteira verde de verificação na pista3 vale como evidência daquela árvore. A mudança da porta de pouso é a fatia posterior ao CHROMIUM. `bin/suite.sh:320` · `bin/suite.sh:379` · `bin/suite.sh:501` · `bin/suite.sh:505` · `bin/suite.sh:559` · `app/docs/BACKLOG.md:2221` · `app/docs/RELATO.md:16066` · `gestao_instrumento_2911_1700.txt:1`
- **Mão, dossiê e dependências.** MÃO DUPLA, Codex leitura e, se sair a correção documental, Codex construtor em `app/docs/{BACKLOG,MODO-CHAT-CODEX,RELATO}.md`. Dossiê colhido em `logs/PISTA3-CHROMIUM-SAI/DOSSIE/r.md`. O JS lança Chromium, encaminha `stderr` e transforma até saída 0 antecipada em falha. O teste Python lê o JSON e exige `motivo` vazio e `pronto=True`. L097 registrou o flake em sua inteira, um cruzamento de bateria. O diff documental independe dos arquivos de produto e de W2/N4 citados. Qualquer mudança em `pista_certifica.sh` é do opus. `app/docs/RELATO.md:16065` · `app/docs/RELATO.md:16066` · `app/core/tests/smoke_feriado_chromium.js:18` · `app/core/tests/smoke_feriado_chromium.js:34` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:579` · `app/docs/RELATO.md:16308` · `CLAUDE.md:390`

> **Brief 1 — Codex.** Leia os recibos e logs dos dois casos com o mesmo SHA e passe ao Ronald os comandos de leitura do ambiente: `df -h /dev/shm`, `free -m`, `uptime`, versão do Chromium e estado da pista. Registre por tentativa host, imagem, concorrência, `stderr` e prova de execução do teste. RED da rota: o mutante `pouso_vai_a_pista` deve acusar SSH no caso de pouso. RED do smoke: `gatilho-ausente` e `excecao-na-medicao` precisam morder pelo motivo esperado no selo. Use os selos existentes. Proibido comum e sem mudar a certificação. Entregue causa medida e smoke verde, ou linha própria de retirada da inteira de pouso, com o diff documental e o laudo. `bin/tests/test_suite_rota_pista.sh:288` · `bin/tests/test_suite_rota_pista.sh:444` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619` · `app/docs/BACKLOG.md:2702` · `app/docs/RELATO.md:16066`

### 2. `SUITE-POR-IMPACTO` [nao verificado]

- **Linha, estado e pouso.** Aberta na 1700, dono Codex, PRONTO-5 opção (a) decidido. `2d91d5905` é a base reportada da raia recuperada. Houve rebase de quatro commits em `7cd053ac` com sete selos de host verdes. O mapa antigo ficou sem promoção e falta replay na base atual, rebase e pouso próprio. Pouso da obra **[nao verificado]**. A linha ainda condiciona a entrada ao pouso da E3, que a GRADE da cópia registra em voo. O calendário citado tem pouso registrado em `8c23399a`. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:15404` · `app/docs/RELATO.md:5943` · `app/docs/RELATO.md:5931` · `app/docs/GRADE-MESTRA.md:585` · `app/docs/RELATO.md:6781`
- **Mão, dossiê e cruzamento.** MÃO DUPLA para `bin/suite.sh`, `bin/vizinhos_da_volta.py` e o seletor de instrumento. Hoje `--volta` lê o diff pelo helper de vizinhos, que emite labels de testes tocados, referências e selos globais. `suite.sh` consome essas labels, aplica a lista de `regua.sh` e decide recorte ou inteira. Dossiê próprio em `logs/SUITE-POR-IMPACTO/` **[nao verificado]**. O desenho anterior cita `bin/pre-push.sh`. Esse arquivo e a alteração no selo existente `bin/tests/test_suite_rota_pista.sh`, que nomeia `pista_certifica.sh`, exigem opus. O Codex pode rodar o selo existente. A reinjeção PRONTO-5 cruza `ponto/tests` na árvore descartável do replay. O diff de instrumento proposto fica em `bin/`. Diff exato das quatro voltas de produto **[nao verificado]**. `bin/suite.sh:195` · `bin/suite.sh:200` · `bin/suite.sh:273` · `bin/vizinhos_da_volta.py:2` · `app/docs/BACKLOG.md:1177` · `bin/tests/test_suite_rota_pista.sh:79` · `bin/codex_pergunta.sh:276` · `app/docs/RELATO.md:6852`

> **Brief 1 — Codex, parte aberta.** Sobre o main do dia, gere na pista3 o mapa teste→arquivo por contexto de coverage e ligue a seleção à volta intermediária em `bin/suite.sh` e ao seletor em `bin/`. Preserve selos de host e AST. RED PRONTO-5(a): injete as cinco regressões de O261(C) só na árvore de replay. A seleção tem de incluir `test_cartorio_veto_nao_e_emitido`, `test_furo_parcial_sem_cobranca` e `test_veto_que_cai_rejulga`, e o replay precisa pegar as cinco. Mutante: retire do mapa a ligação de um desses módulos e exija que o selo acuse a perda. Prove inteira para mapa >24 h e para template, migration, settings, fixture, conftest ou `bin/`. Só registre exclusão de smoke do mapa com a falha de carga demonstrada. Proibido comum, sem DIFF-POR-IMPACTO nem GATE-PELA-CLASSE nesta volta. Entregue SHA, mapa, replay, RED/GREEN, arquivos e eventual rascunho fechado ao opus. Verificador final e inteira no mesmo hash. `app/docs/BACKLOG.md:1176` · `app/docs/RELATO.md:6852` · `app/docs/RELATO.md:5943` · `bin/suite.sh:200` · `CLAUDE.md:389`

### 3. `OTIMIZA-1`

- **Linha, estado e pouso.** É `OTIMIZA-1`, interrompida até o pouso de `SUITE-POR-IMPACTO`, embora listada como aberta na fila do anexo. PRONTO-6 foi construído em `2d91d5905`, com selo verde e quatro falhas no mutante da trava. Faltam replay, inteira, verificador e pouso. `OTIMIZA-1-COMPLEMENTO-CARGA` é registro separado, condicionado à E3 e ao contrato próprio. `app/docs/BACKLOG.md:2650` · `app/docs/BACKLOG.md:742` · `app/docs/RELATO.md:5939`
- **Mão e censo.** MÃO DUPLA, Codex para `bin/trava_teste.sh`, `bin/pista_estado.py`, `bin/gerar_estado.py` e selo próprio com texto fora da lista. O RELATO aponta brief em `logs/PREPARACAO/censos/OTIMIZA-1.md`. Dossiê em `logs/OTIMIZA-1/` **[nao verificado]**. A trava é o escritor previsto de `logs/suites.log`, com início, fim, chamador, escopo e rc real. `pista_estado` lê a trilha e o histórico first-parent dos merges para o ESTADO. Na cópia, `gerar_estado.py:265` lê recusa, e a seção proposta ainda depende da implementação da raia. `pre-push.sh` é chamador da trava e fica com o opus se o diff recuperado precisar alterá-lo. O complemento toca `vigiar_fio_morto.py`, com cruzamento registrado com BUG-PAR/HJ-090/E3. `app/docs/RELATO.md:4274` · `app/docs/RELATO.md:5939` · `app/docs/RELATO.md:5942` · `bin/gerar_estado.py:265` · `bin/pre-push.sh:142` · `bin/codex_pergunta.sh:280`

> **Brief 1 — Codex, após SUITE-POR-IMPACTO.** Recupere só o delta PRONTO-6 de `2d91d5905`. Faça a trava registrar uma linha por execução e publique inteiras/pousos, evitadas e escapes em 24 h. RED com inteira, recorte, rc não zero e fonte ausente. Mutante: suprima a linha na trava real ou troque o rc gravado por 0. O selo tem de morder. Fonte ausente sai `sem medida`. Proibido comum, sem escrita na trilha real pelos selos e sem o complemento de carga. Entregue delta, replay, selo e mutante, inteira, verificador e pouso próprio. `app/docs/BACKLOG.md:2650` · `app/docs/RELATO.md:5939` · `app/docs/RELATO.md:5942`

### 4. `CODEX-CUSTO-POR-OBRA`

- **Linha, estado e pouso.** Registrada e aberta na 1700. O placar agregado MAIS-CODEX já existe na cópia. `gerar_estado.py` chama `disjuntor.ler/linha`, que imprime tokens por papel, orçamento, placar e disparos. Falta fechar a tabela por obra e volta, triagem e série conforme o contrato. Pouso dessa tabela **[nao verificado]**. O BACKLOG diz 24 h e pp estimados. O contrato v2 diz dia civil, conciliado com as sessões, e `pp: sem medida (sem calibracao)`. O dossiê registra as duas decisões em aberto. `app/docs/BACKLOG.md:976` · `bin/gerar_estado.py:294` · `bin/disjuntor.py:2855` · `bin/disjuntor.py:2879` · `app/docs/RELATO.md:6285` · `app/docs/RELATO.md:16067`
- **Mão, dossiê e cruzamento.** MÃO DUPLA, **opus aplica**, Codex rascunha. Dossiê colhido em `logs/CODEX-CUSTO-POR-OBRA/DOSSIE/r.md`. O wrapper é o escritor de `chamadas.log` e dos JSONL por chamada. A sessão é a escritora prevista de `triagem_vN.txt`. `disjuntor.py` lê e formata para `gerar_estado.py`. Há colisão direta com W2 em `disjuntor.py` e com N4 em `codex_pergunta.sh`. A linha pede pouso depois de `CLAUDE-MD-ENXUTO`; o pouso da primeira edição consta em `9ce5181d`. A linha própria não nomeia `CLAUDE-MD-ENXUTO-2` como pré-requisito. A aplicação ainda depende das duas decisões do contrato e da vaga do opus depois da fila autorizada do 1730. `app/docs/RELATO.md:16065` · `app/docs/RELATO.md:16067` · `bin/codex_pergunta.sh:703` · `bin/codex_pergunta.sh:901` · `app/docs/RELATO.md:6285` · `app/docs/BACKLOG.md:976` · `app/docs/BACKLOG.md:1097` · `CLAUDE.md:389` · `codex_maximo_2911_1730.txt:1`

> **Brief 1 — Codex rascunha, opus aplica após fechar janela e pp.** Em `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `bin/gerar_estado.py` e selo, case `ini/fim` por obra, hash e PID, sessão para tokens, JSONL para volta/anexo e triagem da sessão para achados. Preserve leitores existentes da trilha. RED com duas obras de papéis distintos, `ini` órfão, triagem faltante e fonte ilegível. Mutante: conte o órfão como chamada concluída ou converta ausência em zero. Exija igualdade entre soma da tabela e universo de `fim`. Proibido comum, sem cron novo, sem pp sem calibração e sem o Codex aplicar na fechada. Entregue rascunho em `logs/CODEX-CUSTO-POR-OBRA/`, contrato fechado, RED/GREEN, mutante e recibo do opus para pouso próprio. `app/docs/RELATO.md:6285` · `app/docs/RELATO.md:16067` · `bin/codex_pergunta.sh:703` · `CLAUDE.md:389` · `CLAUDE.md:394`

### 5. Sobra F4 de `CUSTO-DE-COORDENACAO`

- **Linha, estado e pouso.** O ID da linha é `CUSTO-DE-COORDENACAO`, **F4, vocabulário exclui diários de máquina**. A F1 v8 tem pouso registrado em `824500282`. A sobra indicada na 1700 é `wt-custo-f4-pouso-090117` em `df24302c5`. O RELATO registra `9c1ed91ab`, a cura `b7238e355`, os dois commits de selos `366a91cdf` e `f991818de`, o vermelho Chromium na pista 2 e o verde da mesma SHA na pista3 sobre main antigo. Também registra que a F4 ficou fora do merge da FUJ. Na cópia, o P1 ainda varre `.md` e o selo de leitores do RELATO já tem a distinção AST para a lista de exclusão. Falta conferir o delta residual, mesclar main, fazer inteira atual e pousar separadamente. Pouso integral da F4 **[nao verificado]**. `app/docs/BACKLOG.md:2283` · `app/docs/RELATO.md:15587` · `app/docs/RELATO.md:15282` · `app/docs/RELATO.md:15349` · `app/docs/RELATO.md:15357` · `app/docs/RELATO.md:15441` · `app/pautas/tests/test_contract_vocabulario.py:19` · `bin/tests/test_relato_guarda_pedido_de_patch.sh:49`
- **Mão, dossiê e cruzamento.** MÃO DUPLA, Codex e pouso pela sessão. O escopo conhecido tem `app/pautas/tests/test_contract_vocabulario.py`, `bin/tests/test_relato_guarda_pedido_de_patch.sh` e a correção documental registrada. Nenhum desses caminhos, no conteúdo conferido, cai na fechada. Há recibos registrados em `logs/CUSTO-DE-COORDENACAO/f4pouso/`. `DOSSIE/` **[nao verificado]**. Mapa: autores escrevem código, docs e diários. P1 lê a árvore e aplica o vocabulário. O selo de host lê AST para inventariar leitores reais do RELATO. O delta registrado não inclui `disjuntor.py`, `hook_stop_fila1.py` nem `mao_unica.py`. O main atualizado é o pré-requisito imediato, e o Chromium é um cruzamento de verificação. `app/docs/RELATO.md:15282` · `app/docs/RELATO.md:15302` · `app/docs/RELATO.md:15349` · `app/pautas/tests/test_contract_vocabulario.py:27` · `bin/tests/test_relato_guarda_pedido_de_patch.sh:49` · `bin/codex_pergunta.sh:283`

> **Brief 1 — Codex, retomada para pouso.** Compare `df24302c5` ao main e preserve apenas a sobra F4. Limite aos dois selos e ao ajuste documental residual identificado. RED: palavra vetada em fonte de produto precisa morder e a mesma palavra em diário excluído precisa ficar fora. Mutante: remova a exclusão do diário ou use uma lista de inclusão como se fosse exclusão no selo de leitores. Proibido comum, sem juntar F1 ou produto. Entregue SHA mesclada com o main, lista do delta, selos e mutantes, inteira de verificação e prova pela rota de pouso vigente. `app/docs/BACKLOG.md:2283` · `app/docs/RELATO.md:15282` · `app/docs/RELATO.md:15441` · `bin/tests/test_relato_guarda_pedido_de_patch.sh:53` · `bin/suite.sh:501`

### 6. `INVENTARIO-GERADOR`

- **Linha, estado e pouso.** A obra é `INVENTARIO-GERADOR`, aberta. `INVENTARIO-PELA-REGRA` e `INVENTARIO-RETOMA-2811-1905` são a leitura de origem. `INVENTARIO-V0-ESPINHA` entregou a foto de 77 obras e o contrato de saída. `INVENTARIO-SECAO-TESTES` é outra fatia, depois do fim de semana. A primeira `lista.md` e `nascentes.md` já constam como publicadas. O gerador e seu SHA de pouso ficam **[nao verificado]**. `app/docs/BACKLOG.md:2240` · `app/docs/BACKLOG.md:2241` · `app/docs/BACKLOG.md:2248` · `app/docs/BACKLOG.md:2249` · `app/docs/BACKLOG.md:2252` · `app/docs/RELATO.md:14958` · `app/docs/RELATO.md:16187`
- **Mão, dossiê e dependências.** MÃO DUPLA, Codex. Dossiê colhido em `logs/INVENTARIO-GERADOR/DOSSIE/r.md`, com `CONTRATO-DE-SAIDA.md` registrado. As fontes são as etiquetas escritas nos casos, o resultado da última suíte e o DIFF DP. O gerador projetará lista, nascentes e frentes. O `relato.sh` é o chamador e publica a projeção pela passagem existente de raspagem. Caminhos do dossiê: `bin/gerar_inventario.py`, `bin/relato.sh` e `bin/tests/test_inventario_gerador.sh`. `raspar_publico.py` é dependência fechada. A retomada exige ACORDA e WRAPPER antes. W2 tem pouso c8 registrado. ACORDA c5 tem entrega `ac1288c44` e três bloqueantes anotados, então o pouso do pré-requisito **[nao verificado]**. `app/docs/RELATO.md:16068` · `app/docs/RELATO.md:16187` · `app/docs/RELATO.md:14861` · `bin/relato.sh:109` · `bin/relato.sh:125` · `app/docs/BACKLOG.md:2241` · `app/docs/RELATO.md:16324` · `app/docs/RELATO.md:15823` · `app/docs/RELATO.md:15830`

> **Brief 1 — Codex, após ACORDA e WRAPPER.** Feche o contrato de cinco linhas. Implemente `bin/gerar_inventario.py` e o encaixe em `bin/relato.sh`, com `bin/tests/test_inventario_gerador.sh`. Derive a saída das etiquetas, última suíte e DIFF DP pelo contrato v0. RED: caso sem etiqueta deve ser nomeado com arquivo:linha. Mutante: ignore esse caso ou atribua uma etiqueta padrão e exija falha. Proibido comum, sem mudar casos de produto, crons ou raspador. Entregue SHA, fixtures, paridade MD/JSON e prova da publicação raspada. `app/docs/BACKLOG.md:2248` · `app/docs/RELATO.md:16068` · `app/docs/RELATO.md:16187` · `bin/relato.sh:125` · `CLAUDE.md:471`

## B — `CLAUDE-MD-ENXUTO-2`

- **Linha, estado e pouso.** `CLAUDE-MD-ENXUTO-2` tem rascunho aprovado `c8807a4598c8`, corpo `46b054bc1f93`, e meta de **≤45.500 B**. O congelamento da linha tinha como saída o primeiro pouso E4C-F5, registrado em `eb3611186`. A primeira edição pousou em `9ce5181d`. A segunda aguarda a vez após N4 pelo 1730. A cópia ainda traz `vagas_codex=3` e teto 3. O verde do selo às 13:09 está registrado, e N4 no ar, rajada de quatro e pouso da ENXUTO-2 ficam **[nao verificado]**. `app/docs/BACKLOG.md:3084` · `app/docs/BACKLOG.md:1097` · `app/docs/RELATO.md:1036` · `app/docs/RELATO.md:15664` · `app/docs/RELATO.md:16293` · `bin/codex_vagas.conf:1` · `bin/codex_admissao.py:55` · `codex_maximo_2911_1730.txt:1`
- **Mão, dossiê e cruzamento.** MÃO DUPLA, `CLAUDE.md` reservado ao opus. Rascunho registrado em `logs/FICHAS-2111-1440/f2/`. Dossiê próprio **[nao verificado]**. Codex escreve o rascunho e opus escreve a regra vigente em `CLAUDE.md` e a lápide em `app/docs/LAPIDES.md`. O selo lê nomes, âncoras e a literalidade dos blocos de `PISTA.md`. `relato.sh` publica `CLAUDE.md` pela raspagem. W2 cruza `CLAUDE.md` nas cláusulas 7b. `FAXINA-E-N4` também prevê mexer nesse arquivo, além dos quatro caminhos N4 citados. Reaplique o rascunho contra o texto depois dessas mudanças. `CLAUDE.md:389` · `app/docs/RELATO.md:1036` · `app/docs/RELATO.md:16320` · `app/docs/BACKLOG.md:2203` · `bin/tests/test_claude_md_regras_preservadas.sh:55` · `bin/relato.sh:114` · `bin/relato.sh:142`

> **Brief 1 — Codex rascunha, opus aplica depois de N4.** Reconfronte `c8807a4598c8` cláusula por cláusula com o texto vivo pós-W2/N4. Trabalhe em `CLAUDE.md` e `app/docs/LAPIDES.md`, confira `app/docs/PISTA.md` e rode o selo existente. Transforme o item NOTURNO aprovado em lápide com ponteiro. RED: regra removida ou ponteiro órfão. Mutantes: apague uma linha operativa preservando o bloco e, separadamente, troque um caractere do bloco. Os dois devem morder. Proibido comum, sem mudar o sentido de cláusula ou aplicar pelo Codex. Entregue rascunho em `logs/CLAUDE-MD-ENXUTO-2/`, revisão cláusula a cláusula, ≤45.500 B, `/usage` antes/depois e SHA do pouso próprio. `app/docs/BACKLOG.md:3084` · `bin/tests/test_claude_md_regras_preservadas.sh:92` · `bin/tests/test_claude_md_regras_preservadas.sh:107` · `CLAUDE.md:389` · `gestao_instrumento_2911_1700.txt:1`

## C — registros e condição de abertura

### `DESPACHANTE-DETERMINISTICO`

- **Linha e estado.** ID do anexo, fatia de `CUSTO-DE-COORDENACAO`. A linha 1700 raspada o cita. Li

[truncado em 20000 de 25751 caracteres]

## 29/11 17:46 · sessao 9da1a4a661f9 · FERIADO-L097-MOTOR · construtor · origem=Code

A c14 está na cópia sobre `e861bcd5e`. O retrato do feriado conserva os 240 minutos fora da janela com estado `nao`, lendo o mapa da fatia que os calculou. A porta do ADMIN continua apta a autorizar esses minutos. O lote confirma cada revogação separadamente e trava a foto antes da medição que publica. [espelho.py:1238] [he_pendente_lavrado.py:96] [he_pendente_lavrado.py:200] [he_pendente_lavrado.py:223] [portas/he.py:195]

## As nove falhas da c13

**Aval A** abaixo é o trecho da LEIS-DA-TARDE-2911-1450, item 2, “so a recusa do ADMIN segura/solta o dia; a do sistema envelhece sem pagar”. **Aval B** é o trecho da LEIS-DO-FIM-DA-TARDE-2911-1630, item 1, “loader poe a recusa de origem sistema revogada como 'nao'”. As linhas da tabela são da base c13. [leis_da_tarde_2911_1450.txt:1] [leis_do_fim_da_tarde_2911_1630.txt:1]

| Falha | Asserção que caiu, contrato e classe |
|---|---|
| O273 `MORDE_todo_leitor` | `_crus == []`, com a regra antiga “nenhum `DecisaoHE.objects` le decisao sem `vigentes()`”. **(i)** B exige precisamente a leitura que caiu no selo. O selo agora admite uma ocorrência, no carregador do `MotorBase`, com `origem=ORIGEM_SISTEMA` e `estado=NAO`. [test_o273_recusa_do_sistema_envelhece.py:525] |
| O273 serialização | `assertRaises(DatabaseError)` no `FOR UPDATE NOWAIT` antes de medir. **(ii)** A foto deve estar travada desde a medição final até a publicação. A falha está presente na c13, cujo serviço media antes de travar. [test_o273_recusa_do_sistema_envelhece.py:414] [he_pendente_lavrado.py:202, base c13] |
| C4 recusa do dia julgado | `self._tres() == (0, 0, 4)` após revogar a recusa do sistema. **(i)** O teste esperava quatro horas pagas, em conflito com A e B. Permanecem as provas de que a recusa do vizinho não bloqueia e a recusa do ADMIN no próprio dia bloqueia. [test_feriado_um_juiz_porta.py:735] | [nao verificado]
| C5 lote | `(erros, dias, pendentes, colabs) == (0, 0, 0, [])`. **(i)** A foto vazia supunha que a revogação liberava as quatro horas. B conserva as pontas. Publicar `sem_decisao` no retrato para esses mesmos minutos era a regressão adicional do item 3b. [test_feriado_um_juiz_porta.py:918] |
| C5 relavra pela porta | `_confere(... feriado=4)` cobrava quatro horas no mensal, no `DiaPago` e na rubrica. **(i)** A exige envelhecer sem pagar. O teste ainda cobra a marca, a relavra e a autorização posterior pelo ADMIN. [test_feriado_um_juiz_porta.py:898] [test_feriado_um_juiz_porta.py:891, c14] | [nao verificado]
| C6 falha em `DiaPago` | No retry, `_confere(... feriado=4)`. **(i)** A muda o valor esperado após o retry. O rollback continua exigindo recusa vigente, foto anterior e carimbos da folha intactos. [test_feriado_um_juiz_porta.py:945] [test_feriado_um_juiz_porta.py:947, c14] |
| C6 falha no retrato | O mesmo `_confere(... feriado=4)` no retry, com falha injetada na relavra do retrato. **(i)** A muda o valor do retry. O teste segue cobrando que a falha reverta também as lavras da folha. [test_feriado_um_juiz_porta.py:945] [test_feriado_um_juiz_porta.py:952] | [nao verificado]
| C6 dry-run | `(dias, pendentes, recusas_revogadas, colabs) == (0, 0, 1, [])`. **(i)** B contradiz a foto vazia. Continuam as provas de igualdade com o apply, recusa ainda vigente, foto gravada intacta e folha sem pagamento após o dry-run. [test_feriado_um_juiz_porta.py:982] [test_feriado_um_juiz_porta.py:984, c14] |
| C6 relavra parcial | `retrato['colabs'] == []`. **(i)** B conserva a linha de 240 minutos. O teste cobra `relavrado_em` posterior, preservação de `calculado_em` e a recusa de agir sobre a foto completa antiga. [test_feriado_um_juiz_porta.py:1001] [test_feriado_um_juiz_porta.py:1018, c14] | [nao verificado]

## Escritores e leitores

- `_carregar_decisoes_he` escreve `_he_decisoes`. A guarda do motor lê o mapa para calcular. O espelho lê o mesmo mapa da fatia que publicou os minutos fora da janela e escreve `he_estado_calculo`. `_linha_do_colaborador` consome esse campo na foto do lote e na relavra individual. Para os 240 minutos do caso, a projeção é um dia com `estado='nao'` e zero pendentes no retrato. [motor_calculo_v2.py:1561] [motor_calculo_v2.py:1646] [espelho.py:1238] [he_pendente_lavrado.py:96] [he_pendente_lavrado.py:298] [test_feriado_um_juiz_porta.py:882]
- `_linha_do_colaborador` escreve `estado`, minutos, pontas e `sem_decisao`. `_totais_do_retrato` lê as linhas e escreve `dias` e `pendentes`. `lavrar` usa esses campos para gravar `detalhe`, `numerador`, `denominador` e `valor`. O comando lê os totais e `recusas_revogadas`, contado por `apurar` e repassado à foto final. A relavra individual escreve `relavrado_em` mesmo se a linha medida for idêntica, preserva `calculado_em` e a Gestão lê os dois carimbos. [he_pendente_lavrado.py:96] [he_pendente_lavrado.py:118] [he_pendente_lavrado.py:181] [he_pendente_lavrado.py:232] [he_pendente_lavrado.py:236] [he_pendente_lavrado.py:306] [lavrar_he_pendente.py:38] [ponto/views.py:846]
- No censo, o motor é o leitor de `vigentes()` que decide pagamento do feriado. O TXT lê `horas_extras_100_feriado` do mensal. A Gestão, a Central, o rótulo do espelho, a ponta pequena e o portão do TXT consultam a **decisão vigente** para fila, operação ou prontidão. Nenhum desses leitores precisa migrar para decidir pagamento. Assim, a Gestão pode oferecer o ato ao ADMIN enquanto a foto registra o bloqueio observado no cálculo. [motor_calculo_v2.py:1577] [folha/export.py:437] [gestao_he.py:93] [gestao_he.py:123] [gestao_he.py:302] [gestao_he.py:502] [espelho.py:944] [ponta_pequena.py:53] [folha/porta_export.py:691]

## REDs e verificação

- **Mutantes rodados em memória.** Retirar o ramo do sistema liberou os 240 minutos. Retirar `origem=ORIGEM_SISTEMA` incluiu a recusa revogada do ADMIN. Ignorar `he_estado_calculo` ou a fatia que publicou o feriado voltou a marcar `sem_decisao`. Retirar o recorte do feriado afetou a folga comum. Mover a trava para depois da medição, retirar a conferência das decisões ou pôr as revisões individuais sob um único `atomic` também derrubou as asserções. O MORDE rejeitou tanto uma cópia da consulta autorizada fora do carregador quanto um leitor cru com alias em outro arquivo. [test_feriado_l097_c11.py:171] [test_feriado_l097_c11.py:205] [test_feriado_l097_c11.py:211] [test_feriado_l097_c11.py:235] [test_feriado_l097_c11.py:312] [test_o273_recusa_do_sistema_envelhece.py:508]
- **Mutantes dos integrados para a pista.** Tirar a recusa envelhecida do mapa deve derrubar C4 e a checagem de pagamento no C5 e nos retries. Voltar a classificar a foto só por `vigentes()` deve derrubar C5, o dry-run e a relavra parcial. Gravar no dry-run, deixar mensal ou `DiaPago` sobreviver à falha, ou redatar a foto completa deve derrubar as respectivas asserções de persistência. Execução desses mutantes e do `NOWAIT` real [nao verificado]. [test_feriado_um_juiz_porta.py:735] [test_feriado_um_juiz_porta.py:882] [test_feriado_um_juiz_porta.py:938] [test_feriado_um_juiz_porta.py:1006] [test_feriado_um_juiz_porta.py:1034] [test_o273_recusa_do_sistema_envelhece.py:415]

**Arquivos tocados.** `ponto/services/espelho.py`, `ponto/services/he_pendente_lavrado.py`, `ponto/tests/test_feriado_l097_c11.py`, `ponto/tests/test_feriado_um_juiz_porta.py` e `ponto/tests/test_o273_recusa_do_sistema_envelhece.py`. Sete testes sem banco passaram, além do MORDE executado por AST. `git diff --check` passou e a comparação do AST registrou **0 `except` novo**. [espelho.py:1238] [he_pendente_lavrado.py:223] [test_feriado_l097_c11.py:101] [test_feriado_um_juiz_porta.py:719] [test_o273_recusa_do_sistema_envelhece.py:508]

Suíte de banco, DIFF das frotas 10 e 11, contenção real e incidência em produção **[nao verificado]**. A certificação do rito fica com o Code e o opus verificador. [CLAUDE.md:387] [nao verificado]

## 29/11 17:44 · sessao 889dff9678d0 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A c12 amplia a guarda do CSF para todas as `PerguntaDisputa` ligadas à célula por `celula_id`. A consulta acontece antes da lavra e inclui perguntas carimbadas, validadas ou ligadas a uma célula cujo veredito acusa. Quando o veto incide, o cartório preserva o protesto, incrementa `csf_competencia_protegida` e segue com a lavra ordinária. `app/ponto/services/cartorio.py:1561`, `app/ponto/services/cartorio.py:1572`, `app/ponto/services/cartorio.py:1581`, `app/ponto/services/cartorio.py:1975`.

**Leis, custo e fila**

- As curas 1 e 2 da c9 seguem no código. A lavra e o carimbo da célula continuam depois da guarda. A precedência do avulso também segue. O veto continua único, em `fio.veto_de_competencia`, sobre os dias lidos por `dias_das_perguntas`. A própria data da célula entra primeiro em `dias_csf` e passa pela janela da empresa até K6. `app/ponto/services/cartorio.py:1574`, `app/ponto/services/cartorio.py:1997`, `app/ponto/services/cartorio.py:2198`, `app/chamados/services/fio.py:1470`, `app/chamados/services/vigia_fio.py:849`, `app/folha/export.py:661`.
- **Custo incremental.** Um dia aberto deixa de compor quando já é candidato ao CSF, os dias que a c11 examinava passariam pelo veto e uma pergunta adicional da mesma célula traz um dia entregue ou indecidível. F6 considera o dia em memória e o gravado, conforme o indicador `conversa` de cada leitura. Nos cinco cenários em memória que a c11 deixava passar, a c12 contou **um dia protegido por cenário** e lavrou esse dia. O total na frota e o custo SQL em produção ficam [nao verificado]. `app/ponto/services/cartorio.py:1561`, `app/ponto/services/cartorio.py:1572`, `app/chamados/services/fio.py:1478`, `app/chamados/services/fio.py:1514`, `app/ponto/tests/test_adesao_cartorio_memoria.py:222`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`.
- **FILA E4C-F1-B2b.** A guarda lê a FK antes da lavra. O rechaveamento pode mudar essa FK, e o E2 síncrono e o do consumidor relêem o colaborador inteiro sob a trava do E2. A corrida e o alcance às outras células continuam possíveis pelo desenho. A ocorrência efetiva fica [nao verificado]. O censo registra o terceiro chamador somente de leitura e a saída prevista quando a B2b pousar. `app/chamados/services/fio.py:1194`, `app/ponto/services/cartorio.py:1069`, `app/chamados/reconciliador.py:679`, `app/chamados/reconciliador.py:1515`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:630`.

**RED e mutantes**

| Prova | Resultado e mutante |
|---|---|
| Guarda larga em memória | **14 testes passaram.** Com a fonte de `5b3f450a0`, os cinco subcasos novos ou repostos falharam na asserção `protegida == 1`, com zero erros. Restaurar `qs_perguntas_absolviveis(c).filter(celula_id=cel.pk)` reproduziu as cinco falhas. Reintroduzir separadamente `materializada_em__isnull=True` ou `validada_em__isnull=True` derrubou o respectivo subcaso. `app/ponto/tests/test_adesao_cartorio_memoria.py:222`, `app/ponto/tests/test_adesao_cartorio_memoria.py:428`. |
| Lavra e K6 em memória | Acrescentar `continue` após o incremento falhou em `julgada_em`. Retirar a data da célula de `dias_csf` falhou no selo de K6. Manter apenas a data da célula falhou no veto pela pergunta de setembro. `app/ponto/tests/test_adesao_cartorio_memoria.py:213`, `app/ponto/tests/test_adesao_cartorio_memoria.py:232`, `app/ponto/tests/test_adesao_cartorio_memoria.py:431`. |
| Censo F0 | **2 testes AST passaram.** Acrescentar ao cartório uma quarta chamada via import apelidado de `dias_das_perguntas` produziu exatamente quatro referências e uma falha `[SELO]`, com zero erros. `app/chamados/tests/test_e4c_b2b_f0_espinha.py:620`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:641`. |
| RED_4 ORM, acusador e sem conversa | O teste usa `apply_=True`, exige `carimbar.assert_not_called()`, `protegida == 1`, nova lavra em novembro e as fotos de setembro intactas. Roda o consumidor real com os eventos emitidos por esse julgamento e observa a releitura real do E2. A fixture de setembro usa o caso de saída faltante para manter viva a premissa da cobrança de setembro durante o consumo. Mutante para a pista: restaurar o seletor da c11. A execução ORM na base e no mutante fica [nao verificado]. `app/ponto/tests/test_csf_turno_sem_marcos.py:228`, `app/ponto/tests/test_csf_turno_sem_marcos.py:238`, `app/ponto/tests/test_csf_turno_sem_marcos.py:287`. |
| RED_4 ORM, `concorde` provisório | Caso separado, com a conversa sem resposta da c11 e as mesmas verificações de proteção. Mutante para a pista: reduzir `dias_csf` à data da célula, retirando a data de setembro do veto. Execução ORM [nao verificado]. `app/ponto/tests/test_csf_turno_sem_marcos.py:231`, `app/ponto/tests/test_csf_turno_sem_marcos.py:262`, `app/ponto/tests/test_csf_turno_sem_marcos.py:318`. |

A suíte adjacente de impressão passou **24 testes** com a borda de justificativas dublada em memória. A execução direta parou no import de `django.utils`. Ficam para a pista `CsfTurnoSemMarcosTest` inteira, incluindo os dois RED_4, as classes ORM de `test_e4c_b2b_f0_espinha` e a suíte integral. O import do RED_4 parou em `django.contrib`, antes de qualquer acesso a banco. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_e3_nb_impressao_memoria.py:1`, `app/ponto/tests/test_csf_turno_sem_marcos.py:5`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:102`, `CLAUDE.md:387`.

**Quem escreve e quem lê**

| Campo | Escritor → leitor |
|---|---|
| `CelulaDia.pk`, `data`, `dna` e `PerguntaDisputa.celula_id` | O ORM materializa o PK na criação da célula. A porta da célula fornece `data` e `dna`. `_nascer` grava a FK da pergunta e `rechavear_data_evento` pode trocá-la. O cartório lê a data, exige DNA e recorta as perguntas pelo PK. `app/ponto/portas/celula.py:293`, `app/chamados/models.py:3323`, `app/chamados/services/fio.py:1198`, `app/ponto/services/cartorio.py:1444`, `app/ponto/services/cartorio.py:1572`. |
| `PerguntaDisputa.pk`, `conversa`, `data_evento` | O nascimento grava a pergunta e o discriminador de conversa. `gravar_dia_do_fato` atribui a data. F6 lê o PK, a conversa e a data da pergunta em memória e no banco. `app/chamados/models.py:3323`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1514`. |
| `dias_csf`, `memo_competencia`, `csf_competencia_protegida`, `cods` | O cartório monta os dias, cria o memo, incrementa o contador e publica os códigos. O veto lê os dias. `competencia_do_dia_entregue` lê e preenche o memo. `processar_cartorio` lê o contador, e a lavra e a fábrica leem os códigos. `app/ponto/services/cartorio.py:1442`, `app/ponto/services/cartorio.py:1574`, `app/chamados/services/vigia_fio.py:849`, `app/ponto/management/commands/processar_cartorio.py:72`, `app/ponto/services/cartorio.py:1104`, `app/ponto/services/cartorio.py:1975`. |
| `ata`, `veredito`, `protestos`, `julgada_em`, `impressao` | A porta da célula lavra e carimba. C6 lê o veredito, a folha lê os protestos e o cartório lê a impressão para decidir o pulo. `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1231`, `app/chamados/juizes.py:1554`, `app/folha/export.py:1422`, `app/ponto/services/cartorio.py:1499`. |
| Carimbo, decisões, TXT, retrato e outbox observados pelo RED | `PerguntaDisputa.carimbar` e `DecisaoPergunta.registrar` gravam a projeção e os atos, lidos por C6. `ExportacaoDominio.registrar` e `invalidar` gravam o TXT e sua invalidação, lidos por K6. `lavrar_retrato_folha` grava o retrato, lido por `linhas_do_retrato`. A porta da célula emite `EventoCelula` e o consumidor lê e dá baixa. O RED fotografa esses registros. `app/chamados/models.py:3523`, `app/chamados/juizes.py:1504`, `app/folha/models.py:158`, `app/folha/models.py:182`, `app/folha/export.py:693`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/folha/retrato_folha.py:134`, `app/ponto/portas/celula.py:981`, `app/chamados/reconciliador.py:1547`, `app/ponto/tests/test_csf_turno_sem_marcos.py:252`. |

O padrão é **Policy Enforcement Point**. O cartório aplica a decisão de competência à composição do CSF. O censo funciona como *fitness function* com a lista autorizada de chamadores. `app/docs/GLOSSARIO.md:33`, `app/docs/PLANO-PADROES.md:9`, `app/ponto/services/cartorio.py:1575`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:630`.

**Quatro arquivos tocados.** O diff passou em `git diff --check` e acrescentou **0 `except`**. [cartorio.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/services/cartorio.py:1567), [test_adesao_cartorio_memoria.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/tests/test_adesao_cartorio_memoria.py:222), [test_csf_turno_sem_marcos.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/tests/test_csf_turno_sem_marcos.py:228), [test_e4c_b2b_f0_espinha.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/tests/test_e4c_b2b_f0_espinha.py:634). [nao verificado]

## 29/11 17:42 · sessao e34778e46899 · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

### 1. O que o 7g pega

| Caso | Veredito | Mutante que cai |
|---|---|---|
| **(e)** | **SEM ACHADO** | Exigir `symbolic-ref HEAD = refs/heads/main` além da igualdade dos SHAs. Com `HEAD` destacado no SHA de `main`, o mutante dispensaria o recibo. O teste exige recusa pelo motivo `sem aprovacao do opus final` e confere que `HEAD` e `main` continuam no SHA inicial. [bin/tests/test_wrapper2_lista_fechada.sh:248](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:248) · [bin/disjuntor.py:1437](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1437) |
| **(f1)** | **SEM ACHADO** | Reler `HEAD` para decidir se pousa. Com `HEAD=main` e `pai1=main~1`, o mutante cobra recibo e devolve `5`. A chamada direta exige `0`. [bin/tests/test_wrapper2_lista_fechada.sh:261](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:261) · [bin/disjuntor.py:1454](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1454) |
| **(f2)** | **SEM ACHADO** | O mesmo mutante, no outro sentido. Com `HEAD=main~1` e `pai1=main`, a releitura libera com `0`. O teste exige `5` com motivo de recibo ausente. [bin/tests/test_wrapper2_lista_fechada.sh:270](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:270) · [bin/disjuntor.py:1485](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1485) |

**FILA — mutantes que sobrevivem ao 7g.** Confirmei em memória, com respostas Git simuladas, três mutantes que passam pelas asserções do 7g: dispensar o recibo numa **outra branch simbólica no mesmo SHA de `main`**, aceitar apenas SHA-1 numa fixture SHA-1 e tratar erro Git genérico `rc 128` como cópia. Há também uma lacuna no hook: se ele passar uma **segunda leitura de `HEAD`** em `--pai1`, os casos que passam pelo hook mantêm `HEAD` estável, enquanto (f1)/(f2) chamam Python diretamente. [bin/disjuntor.py:1431](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1431) · [bin/tests/test_wrapper2_lista_fechada.sh:107](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:107) · [bin/tests/test_wrapper2_lista_fechada.sh:261](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:261) · [bin/tests/test_wrapper2_lista_fechada.sh:276](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:276) · [bin/commit_msg.sh:44](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:44)

### 2. Prosa e limite do fast-forward

- **SEM ACHADO — FILA 1 do opus c9 fechada na prosa.** O comentário agora diz que `merge_pede_ff` reconhece pedidos explícitos no Bash do `PreToolUse`. Confirmei em memória que `git merge X` passa por essa guarda e que `--no-ff` posterior prevalece. Com FF habilitado e ancestralidade compatível, o Git pode mover `main` sem criar o commit que acionaria a porta. O instalador põe `merge.ff=false`. A configuração efetiva em produção é `[nao verificado]`. [bin/disjuntor.py:1353](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1353) · [bin/disjuntor.py:1255](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1255) · [bin/disjuntor.py:2465](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:2465) · [bin/hooks.sh:83](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/hooks.sh:83)
- **FILA — precisão da prosa.** O cabeçalho do selo dá a regra certa em 7g: cópia dispensa recibo quando os SHAs diferem. A frase geral “merge numa cópia passa” precisa dessa condição, inclusive para uma branch simbólica no mesmo SHA. A lista do comentário sobre FF também omite `-c merge.ff` sem valor e os valores `yes`, `on` e `1`, que o código reconhece. [bin/tests/test_wrapper2_lista_fechada.sh:4](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:4) · [bin/disjuntor.py:1259](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1259) · [bin/disjuntor.py:1349](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1349) · [bin/disjuntor.py:1437](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1437)
- **FILA — documentação ainda divergente.** A L-126 e o guia ainda generalizam a cobrança. O guia também manda ir direto ao deploy quando falta `MERGE_HEAD`, embora essa ausência deixe a porta do recibo fora do fluxo. [app/docs/LEIS.md:147](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/app/docs/LEIS.md:147) · [app/docs/MODO-CHAT-CODEX.md:38](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/app/docs/MODO-CHAT-CODEX.md:38) · [app/docs/MODO-CHAT-CODEX.md:62](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/app/docs/MODO-CHAT-CODEX.md:62) · [bin/commit_msg.sh:38](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:38)

### 3. BLOQUEIA do ver1 c9

- **SEM ACHADO — exigir `HEAD` simbólico em `main`.** Fechado por (e). [bin/tests/test_wrapper2_lista_fechada.sh:248](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:248)
- **SEM ACHADO — o juiz reler `HEAD` em vez de usar `pai1`.** Fechado por (f1) e (f2). [bin/tests/test_wrapper2_lista_fechada.sh:266](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:266) · [bin/disjuntor.py:1437](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1437)
- **FILA — a base do digest ainda é `HEAD`.** Simulei diff vazio contra o `HEAD` relido com `pai1` igual a `main`. A porta retornou `0` antes de julgar `pai1`. Um commit real concluir nessa corrida é `[nao verificado]`. [bin/disjuntor.py:1366](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1366) · [bin/disjuntor.py:1451](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1451)

### 4. Quem escreve e quem lê

| Valor | **SEM ACHADO** — escritor e leitor |
|---|---|
| `PAI1` / `pai1` | O hook captura `HEAD` em `PAI1`, usa o valor como primeiro `-p` do objeto de verificação e envia o mesmo valor em `--pai1`. O CLI e `merge_obra` o repassam à porta, e `_merge_pousa` o valida e compara. [bin/commit_msg.sh:24](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:24) · [bin/commit_msg.sh:44](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:44) · [bin/disjuntor.py:3028](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:3028) · [bin/disjuntor.py:1315](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1315) · [bin/disjuntor.py:1435](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1435) |
| `MERGE_HEAD` | O Git escreve ao iniciar o merge pendente. O hook lê o arquivo para anexar os demais pais e acionar `--merge-obra`. Python consulta a ref na chamada sem árvore, e `mao_unica` a usa no diff de três pontos. [bin/tests/test_wrapper2_lista_fechada.sh:118](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:118) · [bin/commit_msg.sh:26](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:26) · [bin/commit_msg.sh:38](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:38) · [bin/disjuntor.py:1446](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1446) · [bin/mao_unica.py:274](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/mao_unica.py:274) |
| `refs/heads/main` | O Git atualiza a ref no commit aceito em `main`. A fixture também a altera por `reset` e renomeia a branch no caso (c). `_merge_pousa` lê `refs/heads/main^{commit}` no repositório do diretório corrente. [bin/tests/test_wrapper2_lista_fechada.sh:227](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:227) · [bin/tests/test_wrapper2_lista_fechada.sh:275](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:275) · [bin/disjuntor.py:1431](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1431) |
| `APROVA-DIFF` | O rito atribui a escrita ao opus final. O wrapper reserva `final/` contra suas próprias saídas. `_aprovacoes_da_obra` lê arquivos regulares e casa a identidade da obra, e a porta exige o digest correspondente em cada obra. A autoria efetiva do recibo anexado é `[nao verificado]`. [app/docs/MODO-CHAT-CODEX.md:63](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/app/docs/MODO-CHAT-CODEX.md:63) · [bin/codex_pergunta.sh:151](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/codex_pergunta.sh:151) · [bin/disjuntor.py:1409](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1409) · [bin/disjuntor.py:1463](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1463) |
| Digest | `digest_guardado` calcula SHA-256 dos registros em bytes do diff, excluindo `app/docs/`, quando há caminho guardado. `--digest-guardado` imprime o valor para o recibo. No hook, a porta recalcula a partir da árvore capturada por `git write-tree` e compara com os valores lidos. [bin/disjuntor.py:1366](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1366) · [bin/disjuntor.py:3010](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:3010) · [bin/commit_msg.sh:20](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/commit_msg.sh:20) · [bin/disjuntor.py:1451](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1451) · [bin/disjuntor.py:1470](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1470) |

### 5. `except`, laço e relógio

**SEM ACHADO.** Zero `except` novo, zero laço novo sem teto e zero leitura nova de relógio no diff. O `for` novo percorre três entradas fixas. O `time.time()` já existente continua uma vez na borda do CLI. A nova consulta Git tem uma chamada por julgamento, sem `timeout` explícito. [bin/tests/test_wrapper2_lista_fechada.sh:238](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/tests/test_wrapper2_lista_fechada.sh:238) · [bin/disjuntor.py:1426](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:1426) · [bin/disjuntor.py:3028](/home/ronald/codex_ws/96bcd74c132623ddd853a8634fe1d2e4352d1ba2/bin/disjuntor.py:3028)

A sintaxe Bash passou e os mutantes Python foram exercitados em memória. A execução integral do 7g, a identidade do commit e da base e as três falhas preexistentes citadas no laudo ficaram `[nao verificado]`. [nao verificado]

## 29/11 17:41 · sessao 7ca1ba4c72ae · RAMO2-HERANCA-VAO · construtor · origem=Code

**Caminho 4.** Restaurei `ponto/motor_calculo_v2.py` ao blob de `11c669925`, com `cmp = 0`. Também obtive `cmp = 0` para `ponto/turnos.py`, `core/juizes.py` e os 329 arquivos versionados de `escala/`. O delta sobre a c4 tem dois arquivos: o motor restaurado e os testes dos casos 1, 2, 3 e Espelho, marcados com `expectedFailure` e com o pré-requisito nos docstrings. O caso D já passa e segue como controle. A contagem nos quatro arquivos da c4 ficou em **35 → 35 `except`**. [ponto/motor_calculo_v2.py:2562] [ponto/turnos.py:1192] [core/juizes.py:215] [ponto/tests/test_ramo2_heranca_vao.py:102] [ponto/tests/test_ramo2_heranca_vao.py:155]

### Onde a entrega deixa de bastar

- O fechamento entrega as batidas reais do pad a cada fatia. A entrega da c4 também consulta o juiz com as duas geometrias, guarda as respostas em `motor._turnos_na_virada` e restaura as células da fatia antes de chamar o cálculo. O motor-base faz sua própria consulta com **um** `tipo_escala`, o vínculo da fatia e `self.celulas_alimentadas`. `_turnos_juiz` e `_dia_turno_juiz` nascem dessa consulta dentro de `calcular_mes`. [ponto/services/fechamento.py:327] [ponto/services/fechamento.py:380] [ponto/services/fechamento.py:401] [ponto/motor_calculo_v2.py:944] [ponto/motor_calculo_v2.py:2532]
- O laço começa com o dia de `_dia_turno_juiz`. Para um vão de 0 a 6 h, só preserva esse dia quando o juízo local reconhece **os dois pares fechados pelas mesmas pontas em dias distintos**. Nos demais casos, sobrescreve o dia com `_prev_dj`. O corte da fatia vem depois. Assim, a resposta do outro vínculo fica fora da decisão, mesmo quando o fechamento já a obteve. [ponto/motor_calculo_v2.py:2562] [ponto/motor_calculo_v2.py:2586] [ponto/motor_calculo_v2.py:2615]
- O caso 2 fecha a prova: as duas fatias recebem as quatro batidas e a fixture tem zero células. Com a geometria diurna, o juiz põe o segundo par no dia 21 e a fatia antiga o descarta. Com a noturna, põe o mesmo par no dia 20 e a fatia nova o descarta. Trocar o template passado a `calcular_mes` também troca a escala efetiva usada pelo cálculo. No Espelho, alimentar diretamente a consulta local com o DNA real da véspera resolveu a fixture em memória, mas os casos 1–3 continuam sem esse insumo. A entrega aprovada, por si só, não resolve o conjunto. [ponto/tests/test_ramo2_heranca_vao.py:120] [ponto/tests/test_ramo2_heranca_vao.py:146] [ponto/tests/test_ramo2_heranca_vao.py:186] [ponto/services/espelho.py:1087] [ponto/motor_calculo_v2.py:2457] [ponto/motor_calculo_v2.py:2476]

### RED e mutantes em memória

Rodei **54 testes sem banco**, com substitutos para Django e ORM: herança, composição, dia local e regra e partição de feriado, incluindo C7. A cópia entregue deu **50 verdes e 4 falhas esperadas**, com zero erros. Desativando os decoradores em memória, os quatro falharam por asserção. Com o diff abaixo carregado só em memória, os 54 passaram. [ponto/tests/test_ramo2_heranca_vao.py:36] [ponto/tests/test_composicao_de_fatias_e_total.py:67] [ponto/tests/test_composicao_de_fatias_e_total.py:248] [ponto/tests/test_feriado_um_juiz.py:740] [ponto/tests/test_feriado_um_juiz.py:851] [nao verificado]

| Caso | Falha reproduzida |
|---|---|
| **1 · Noturno → diurno** | Substituir `_juizos = _turnos_na_virada.get(_dia)` por `_juizos = None` duplica 300 min. Competência 11 / 12 / conjunta: **540 / 300 / 840**, esperado **540 / 0 / 540**. [ponto/tests/test_ramo2_heranca_vao.py:156] |
| **2 · Diurno → noturno** | O mesmo mutante perde 300 min. **240 / 0 / 240**, esperado **540 / 0 / 540**. [ponto/tests/test_ramo2_heranca_vao.py:164] |
| **3 · Volta da pausa** | O mesmo mutante duplica a cauda de 90 min. **660 / 90 / 750**, esperado **660 / 0 / 660**. [ponto/tests/test_ramo2_heranca_vao.py:172] |
| **D · Um dia por vínculo** | Exigir também `data_ini <= _vespera < _dia <= data_fim` põe os **480 min no dia 20** nos vãos de **0 h e 6 h**. O controle de **6 h + 1 s** passa. O mesmo mutante derruba C7. [ponto/tests/test_ramo2_heranca_vao.py:102] [ponto/tests/test_feriado_um_juiz.py:1092] |
| **Espelho · DNA da véspera** | Carregar células só em `ini..fim` devolve **300 min** na competência 12, esperado **0**. Apagar a leitura dos dois juízos também reproduz a falha. [ponto/services/espelho.py:1087] [ponto/tests/test_ramo2_heranca_vao.py:186] |

### Diff para o pedido de `!` ao Ronald

**23 linhas adicionadas, 8 removidas**, somente em `MotorBase.calcular_mes`. O diff usa a entrega já presente na c4. Fora da virada identificada pelo fechamento, a decisão local da base continua valendo. [ponto/services/fechamento.py:370] [ponto/motor_calculo_v2.py:2562] [ponto/motor_calculo_v2.py:2586]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2560,11 +2560,15 @@
         )

         # Duas pontas coincidentes identificam o par fechado do juiz. Sem esse dado, vale a heranca legada.
-        _dias_dos_pares_do_juiz = {
-            (localizar(t.entrada.timestamp), localizar(t.saida.timestamp)): t.data_turno
-            for t in _turnos_juiz or () if t.entrada is not None and t.saida is not None
-        }
-        _prev_fim = None
+        def dias_dos_pares(turnos):
+            return {
+                (localizar(t.entrada.timestamp), localizar(t.saida.timestamp)): t.data_turno
+                for t in turnos or () if t.entrada is not None and t.saida is not None
+            }
+
+        _dias_dos_pares_do_juiz = dias_dos_pares(_turnos_juiz)
+        _turnos_na_virada = getattr(self, '_turnos_na_virada', {})
+        _prev_fim = _prev_par = None
         _prev_dj = _prev_dia_juiz = None
         # O76 (P7.1, corte Ronald 27/09): O DIA DO TURNO SAI DO JUIZ, e o mapa dele JA EXISTIA --
         # `self._dia_do_turno`, cuja docstring diz "So o dia sai daqui". O `MotorTurnoPartido` (:1374) e
@@ -2585,15 +2589,26 @@
         _dia_jornada_por_periodo = {}
         for entrada, saida in periodos:
             entrada_local = localizar(entrada)
-            _dia_do_par_juiz = _dias_dos_pares_do_juiz.get((entrada_local, localizar(saida)))
+            _par = (entrada_local, localizar(saida))
+            _dia_do_par_juiz = _dias_dos_pares_do_juiz.get(_par)
             data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())
             _novo_turno = None not in (_prev_dia_juiz, _dia_do_par_juiz) and _dia_do_par_juiz != _prev_dia_juiz
             if _prev_fim is not None and _prev_dj is not None:
                 _gap_h = (entrada_local - _prev_fim).total_seconds() / 3600
-                if 0 <= _gap_h <= 6 and not _novo_turno:
-                    data_jornada = _prev_dj
+                if 0 <= _gap_h <= 6:
+                    _dia = entrada_local.date()
+                    _vespera = _dia - datetime.timedelta(days=1)
+                    _juizos = _turnos_na_virada.get(_dia)
+                    if _juizos and _prev_par[0].date() == _vespera:
+                        _novo_turno = all(pares.get(_prev_par) == _vespera and pares.get(_par) == _dia
+                                          for pares in map(dias_dos_pares, _juizos))
+                        if _novo_turno:
+                            data_jornada = _dia
+                    if not _novo_turno:
+                        data_jornada = _prev_dj
             _prev_dj = data_jornada
             _prev_dia_juiz = _dia_do_par_juiz
+            _prev_par = _par
             # O93 (aval Ronald 27/09 ~15:xx): A HERANCA EXIGE PERIODO ANTERIOR QUE TERMINOU. A regra da
             # cauda (29/07) diz "periodo que comeca ate 6 h DEPOIS DA SAIDA do anterior herda o dia dele";
             # esta linha dava a um periodo ABERTO um fim FALSO -- a propria entrada dele --, e ai o
```

**Quem escreve e quem lê no delta.**

| Campo | Escrita e leitura |
|---|---|
| `motor._turnos_na_virada` | `apurar_por_fatia` monta a tupla de respostas por dia, escreve o atributo antes de calcular e o remove no `finally`. A c5 conserva essa escrita da c4. O diff recoloca a leitura no laço de herança. [ponto/services/fechamento.py:389] [ponto/services/fechamento.py:401] [ponto/motor_calculo_v2.py:2591] |
| `entrada.timestamp`, `saida.timestamp`, `data_turno` | `registrar_batida` grava os instantes. O juiz trabalha com cópias e `_mk` escreve as pontas e o dia no `Turno`. `dias_dos_pares` lê os mesmos campos do juízo local e das duas respostas da virada. [ponto/registro_batida.py:171] [ponto/turnos.py:312] [ponto/turnos.py:1524] [ponto/motor_calculo_v2.py:2562] |
| `_par`, `_prev_par`, `_novo_turno`, `data_jornada` | O próprio laço forma o par corrente, retém o par anterior e usa os dois para decidir a herança. O corte lê `data_jornada` antes de admitir o período. O dia admitido segue para o mapa publicado pelo motor e mesclado pelo fechamento, com o mesmo contrato da c4. [ponto/motor_calculo_v2.py:2586] [ponto/motor_calculo_v2.py:2615] [ponto/motor_calculo_v2.py:2646] [ponto/motor_calculo_v2.py:1169] [ponto/services/fechamento.py:434] | [nao verificado]

**Pista:** suíte com Django e ORM reais, incluindo `DuplaContagemDia20Test`, `CaracterizacaoEspelhoTest` e `FeriadoUmJuizPortaTest`, mais o DIFF da frota por dia e rubrica. O zero fora das viradas na frota e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [ponto/tests/test_dupla_contagem_dia20.py:9] [ponto/tests/test_caracterizacao_espelho.py:16] [ponto/tests/test_feriado_um_juiz_porta.py:16] [ponto/management/commands/diff_calculador.py:214] [nao verificado]

## 29/11 17:11 · sessao a6ab0fb55de7 · RAMO2-HERANCA-VAO · construtor · origem=Code

Implementei a c4 sobre `11c669925`. Na virada, `apurar_por_fatia` entrega as mesmas batidas do pad ao juiz com a geometria de cada vínculo e compartilha as duas respostas entre as fatias. Para vãos de 0 a 6 h, o motor veta a herança quando ambas confirmam as mesmas pontas fechadas em dias distintos. Fora dessa virada, o espelho entrega ao cálculo o recorte original de células, e o motor mantém o julgamento da própria fatia. [ponto/services/fechamento.py:370] [ponto/services/espelho.py:1087] [ponto/motor_calculo_v2.py:2593]

`cmp` retornou 0 contra a base para `ponto/turnos.py`, `core/juizes.py`, `escala/alimentacao.py`, `escala/utils.py`, `escala/servico_jornada.py`, `escala/models.py` e a função `MotorBase._turnos_do_juiz`. Os bytes do motor fora do bloco de herança são idênticos. A contagem de `except` nos quatro arquivos ficou em **35 → 35**. [core/juizes.py:215] [ponto/turnos.py:1192] [ponto/motor_calculo_v2.py:944] [ponto/motor_calculo_v2.py:2562]

```text
 app/ponto/motor_calculo_v2.py             | 33 ++++++++++---
 app/ponto/services/espelho.py             |  6 ++-
 app/ponto/services/fechamento.py          | 79 +++++++++++++++++++++++++++----
 app/ponto/tests/test_ramo2_heranca_vao.py | 48 +++++++++++++++++--
 4 files changed, 144 insertions(+), 22 deletions(-)
```

### RED → mutante

Valores em minutos, na ordem **competência 11 / competência 12 / conjunta**. Os três `expectedFailure` foram retirados. Na c2 e no mutante que apaga a leitura das duas respostas em `_juizos`, os três falharam por asserção, com zero erros. [ponto/motor_calculo_v2.py:2604] [ponto/tests/test_ramo2_heranca_vao.py:154]

| Caso | Cura | Falha reproduzida |
|---|---:|---|
| 1 · Noturno → diurno | **540 / 0 / 540** | Apagar a leitura de `_juizos` faz os 300 min entrarem nas duas fatias. **540 / 300 / 840**. [ponto/tests/test_ramo2_heranca_vao.py:154] |
| 2 · Diurno → noturno | **540 / 0 / 540** | O mesmo mutante perde os 300 min. **240 / 0 / 240**. [ponto/tests/test_ramo2_heranca_vao.py:162] |
| 3 · Volta da pausa | **660 / 0 / 660** | O mesmo mutante volta a contar 90 min da cauda. **660 / 90 / 750**. [ponto/tests/test_ramo2_heranca_vao.py:170] |
| D · Um dia por vínculo | **240 no dia 20 + 240 no dia 21** | Exigir que os dois dias provados pelo juiz caibam na fatia corrente faz os 480 min caírem no dia 20, nos vãos de **0 h e 6 h**. O controle de **6 h + 1 s** passa. [ponto/tests/test_ramo2_heranca_vao.py:102] [ponto/motor_calculo_v2.py:2605] |
| Espelho · DNA da véspera no pad | **0 na competência 12** | Carregar o DNA só em `ini..fim` faz o espelho devolver **300 min** na competência 12. A c2 também falha por asserção. [ponto/services/espelho.py:1087] [ponto/tests/test_ramo2_heranca_vao.py:185] |

### Quem escreve e quem lê

| Campo | Escrita e leitura |
|---|---|
| **Vínculo** | O serviço de vínculo grava `data_inicio`, `data_fim`, `ativa` e `tipo_escala`. `vinculo_do_dia` lê `escala_geradora_id`, `pk` e a vigência. `apurar_por_fatia` lê os `pk` para identificar a virada e entrega `tipo_escala` dos dois vínculos ao juiz. Se faltar o dono de um dia externo do pad, consulta o carregador daquele dia. [colaboradores/services/vinculo.py:274] [colaboradores/services/vinculo.py:287] [colaboradores/services/vinculo.py:643] [escala/alimentacao.py:205] [escala/alimentacao.py:270] [ponto/services/fechamento.py:274] [ponto/services/fechamento.py:375] |
| **Marcos** | O cadastro grava `hora_inicio`, `hora_fim`, `hora_inicio_intervalo`, `hora_fim_intervalo` e o segundo par de intervalo. `marcos_do_template` lê esses seis campos. `montar_dna` escreve `dna.marcos`; a porta da célula grava o DNA e a geradora. `marcos_dna_periodo` lê `(colaborador_id, data)` e `hi`, `hf`, `hii`, `hfi`. O juiz usa esses marcos para bordas, pausa, véspera e teto. Com segundo intervalo declarado, o adaptador conserva o template. [escala/services/cadastro_tipo.py:218] [ponto/turnos.py:1504] [ponto/management/commands/gerar_celulas.py:88] [ponto/portas/celula.py:294] [escala/utils.py:84] [ponto/turnos.py:1230] [ponto/turnos.py:1299] [ponto/turnos.py:1430] [ponto/motor_calculo_v2.py:950] |
| **Batidas e resposta do juiz** | `registrar_batida` grava `timestamp` e `tipo`; o modelo define `is_intervalo` e `criado_em`. A entrega agrupa pelo dia local de `timestamp`. O juiz lê `tipo`, `is_intervalo` e `criado_em` no pareamento e trabalha sobre cópias. O motor lê `entrada.timestamp`, `saida.timestamp` e `data_turno` de cada resposta, cruza as pontas e escreve `data_jornada`. O corte da fatia lê esse dia antes de admitir o período. [ponto/registro_batida.py:171] [ponto/models.py:23] [ponto/models.py:79] [ponto/services/fechamento.py:259] [ponto/turnos.py:355] [ponto/turnos.py:1326] [ponto/turnos.py:1517] [ponto/motor_calculo_v2.py:2563] [ponto/motor_calculo_v2.py:2634] |
| **Dia do período** | O motor publica `dia_da_jornada`, o fechamento mescla o mapa, e `particionar_ft` pode reatribuir o dia de um FT. Leem o mapa `DiaPago`, a testemunha de exportação, o calculador e `diff_calculador`. [ponto/motor_calculo_v2.py:1169] [ponto/motor_calculo_v2.py:2665] [ponto/services/fechamento.py:434] [ponto/calculador/regras.py:408] [ponto/calculador/regras.py:441] [ponto/services/dia_pago.py:109] [folha/porta_export.py:106] [ponto/calculador/alimentacao.py:529] [ponto/management/commands/diff_calculador.py:214] |

**Leitores diretos de `apurar_por_fatia`.** O fechamento lê `resultado`, `dias_cobertos`, `regua_por_dia`, `carimbo_regua`, `contexto_por_periodo_ft` e `contexto_por_dia`. `autoridade_do_periodo` lê `resultado`, `motor`, `regua_por_fatia` e os dois contextos. O PDF lê `resultado` e `regua_por_fatia`. [ponto/services/fechamento.py:922] [ponto/services/fechamento.py:1142] [ponto/services/espelho.py:1204] [relatorios/pdf_espelho.py:419]

**Leitores diretos de `autoridade_do_periodo`.** O espelho lê `batidas`, `feriados`, `esc`, `tipo_escala`, `resultado` e `regua_por_fatia`. Calendário, autorização de HE, testemunha da folha, `diff_janela_he` e `aplicar_09_he_intra` leem `resultado`. `diff_calculador` lê também `esc`, `feriados`, `contexto_por_periodo_ft` e `contexto_por_dia`. [ponto/services/espelho.py:1273] [ponto/services/espelho.py:1342] [colaboradores/services/calendario.py:602] [ponto/services/autorizacao_he_periodo.py:96] [folha/porta_export.py:77] [ponto/management/commands/diff_janela_he.py:59] [ponto/management/commands/aplicar_09_he_intra.py:87] [ponto/management/commands/diff_calculador.py:161] [ponto/management/commands/diff_calculador.py:360]

**Leitores diretos de `espelho_do_colab`.** A tela lê `dias`, `resumo` e `carimbo_convencao`. O app lê `dias`, `resumo`, `batidas`, `esc`, `tipo_escala` e `resultado`. O PDF lê `dias` e as rubricas `noturnas_relogio` e `acrescimo_noturno` do `resumo`. A ficha lê `resumo`, a porta de exportação lê `resumo`, `dias` e `resultado`, HE pendente lê `dias` e CxR lê `resultado.dias_cadastro_x_realidade`. Nos comandos, `e6_oraculo` lê `dias` e CxR do `resultado`, `e6_piso_autopsia` lê `dias`, `vinculo_do_dia_divergentes` lê `resumo` e `dias`, `pdf_x_espelho_divergentes` lê `dias`, e `diff_pdf_x_espelho` lê `resumo`. [ponto/views.py:162] [api/views.py:1361] [api/views.py:1388] [relatorios/pdf_espelho.py:598] [colaboradores/services/ficha.py:201] [folha/porta_export.py:483] [folha/porta_export.py:542] [ponto/services/he_pendente_lavrado.py:81] [ponto/services/cxr_na_lista.py:78] [ponto/management/commands/e6_oraculo.py:169] [ponto/management/commands/e6_oraculo.py:320] [ponto/management/commands/e6_piso_autopsia.py:65] [relatorios/management/commands/vinculo_do_dia_divergentes.py:68] [relatorios/management/commands/pdf_x_espelho_divergentes.py:97] [relatorios/management/commands/diff_pdf_x_espelho.py:76]

**Teste local e pista.** Passaram **54 testes sem banco**, com substitutos em memória para Django e ORM. O recorte inclui herança, composição, dia local, regras e partição de feriado, inclusive C7. Os três REDs também passaram com a carga inicial de vínculos recortada a cada competência. Ficam para a pista a suíte com Django e ORM reais, a passagem pela porta de lavratura e o DIFF da frota da competência 11 por dia e rubrica, com delta zero fora das viradas. Dados de produção e certificação pelo Code e pelo opus **[nao verificado]**. [ponto/tests/test_ramo2_heranca_vao.py:36] [ponto/tests/test_composicao_de_fatias_e_total.py:255] [ponto/tests/test_feriado_um_juiz.py:740] [ponto/tests/test_feriado_um_juiz.py:1092] [ponto/tests/test_feriado_um_juiz_porta.py:578] [ponto/management/commands/diff_calculador.py:214] [nao verificado]

## 29/11 16:48 · sessao c25766e47fa0 · FERIADO-L097-MOTOR · verificador · origem=Code

**BLOQUEIA a c13.** O selo de leitura da O273 falha na cópia, e os testes integrados da L-097 ainda cobram o efeito anterior à regra B. [test_o273_recusa_do_sistema_envelhece.py:507](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:507) [test_feriado_um_juiz_porta.py:732](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:732)

### O que bloqueia?

1. **O selo O273 rejeita a consulta nova.** Executei o corpo do selo em memória, sem Django nem banco. A asserção encontrou um único leitor fora da porta de leitura, `_DHE.objects.filter(...)`, no ramo que inclui as recusas do sistema. A suíte inteira verde é requisito do pré-verificador. [motor_calculo_v2.py:1578](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1578) [test_o273_recusa_do_sistema_envelhece.py:523](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:523) [CLAUDE.md:442](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/CLAUDE.md:442)
2. **Os testes integrados ainda esperam 4 h pagas ou retrato vazio após revogar a recusa do sistema.** A c13 conserva os 240 min fora da janela. Como o retrato consulta `vigentes()`, esses minutos ficam em um dia pendente com `sem_decisao`. As expectativas antigas aparecem na revogação direta, na relavra, no lote, nos dois retries após rollback, no dry-run e na atualização parcial. Conflito confirmado por leitura. Execução integrada [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:735`, `:898`, `:918`, `:945`, `:948`, `:951`, `:982`, `:1001`. [he_pendente_lavrado.py:96](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/he_pendente_lavrado.py:96) [he_pendente_lavrado.py:293](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/he_pendente_lavrado.py:293)

### O que mudou e quem lê o mapa?

**SEM ACHADO de escopo no diff fornecido.** Os únicos hunks do motor são `_carregar_decisoes_he` e a guarda de `:1646`. O loader passa a escrever `None` no `except` existente, o que preserva o bloqueio em falha quando A libera o mapa vazio. Os dois blobs novos da cópia conferem com o diff anexo. A identidade dos commits `e861bcd5e` e `b6a1f1f8f` fica [nao verificado], pois a cópia veio sem `.git`. [motor_calculo_v2.py:1561](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1561) [motor_calculo_v2.py:1646](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1646) [test_feriado_l097_c11.py:149](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:149)

O loader é o único escritor produtivo de `_he_decisoes`. Inicializa `{}`, inclusive se falta `_cid`, grava o mapa após a consulta e grava `None` se a leitura falha. `_he_decisoes_lidas` guarda o resultado na instância. O censo encontrou três leitores produtivos. [motor_calculo_v2.py:1566](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1566)

| Leitor | `None`, `{}` e `'nao'` |
|---|---|
| `_dia_sem_previsto_fora_da_janela`, primeira guarda | Só `'autorizado'` retorna por autorização. `None`, `{}` e `'nao'` de qualquer origem seguem para as próximas guardas. [motor_calculo_v2.py:1620](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1620) |
| Exceção do feriado | Na folga elegível com escala certa, `{}` ou chave ausente solta o par. `None` e `'nao'` na data julgada mantêm o bloqueio. Escala incerta retorna antes dessa guarda. [motor_calculo_v2.py:1629](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1629) [motor_calculo_v2.py:1645](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1645) |
| `_janela_do_dia` | Os três valores entregam `autorizado=False` aos recortes de entrada e saída. [motor_calculo_v2.py:1828](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1828) [motor_calculo_v2.py:1872](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1872) [motor_calculo_v2.py:1916](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1916) |

### O `OR` duplica a chave ou recupera uma recusa revogada do admin?

**SEM ACHADO.** O `|` combina predicados sobre a mesma tabela. Uma recusa vigente do sistema pode satisfazer os dois lados e continua sendo a mesma linha. O filtro fixa o colaborador, a constraint garante uma linha por data para ele e `.only('data', 'estado')` limita os campos carregados. A recusa revogada do admin fica fora de `vigentes()` e fora do ramo `origem=sistema`. Na sonda em memória, tanto a revogação marcada quanto a projetada deram `(trabalhados, fora) = (240, 0)` para admin e `(0, 240)` para sistema. SQL no ORM real e constraint aplicada em produção [nao verificado]. [motor_calculo_v2.py:1577](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1577) [models.py:1282](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/models.py:1282) [models.py:1376](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/models.py:1376)

**O admin pode substituir a recusa revogada no mesmo dia.** `decidir_he` trava a linha existente por colaborador e data. Como ela está revogada, passa pela guarda de idempotência e chega a `_gravar`, que conserva o PK, escreve `origem='admin'` e limpa as três marcas de revogação. O novo `'nao'` vigente bloqueia e `'autorizado'` libera. A porta de ponta pequena escreve `sistema/nao` via o mesmo `_gravar`. `_marcar_revogada` escreve as marcas e a porta de revogação só a chama para `sistema/nao`. A Gestão e o retrato leem `vigentes()`, de modo que a recusa envelhecida pode bloquear no cálculo e abrir pendência para o admin. [he.py:195](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:195) [he.py:75](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:75) [he.py:388](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:388) [he.py:420](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:420) [he.py:498](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:498) [gestao_he.py:123](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/gestao_he.py:123)

### O `except` é exercitado? Quais mutantes os REDs pegam?

**Cinco testes C11/C13 passaram sem banco.** O RED (a) entrou no `except` ao forçar `RuntimeError` em `vigentes()`. O integrado de `:827` injeta a mesma falha e cobra os 240 minutos pendentes. Execução desse integrado e ocorrência do `except` em produção [nao verificado]. [test_feriado_l097_c11.py:149](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:149) [test_feriado_um_juiz_porta.py:827](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:827)

- **(a)** Mata voltar ao teste booleano do mapa em A e voltar a `{}` no `except`. O contrato mudou: na base o teste cobrava `{}` em falha. Agora cobra `None` e `(0, 240)` em falha, além de `{}` e `(240, 0)` em consulta vazia. É uma mudança de contrato com asserções adicionais. `app/ponto/tests/test_feriado_l097_c11.py:56` na base do diff anexo. [test_feriado_l097_c11.py:149](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:149)
- **(b) e (c)** Matam retirar o ramo do sistema em B e retirar `get(dia) != 'nao'`. **(c)** também mata conservar a origem antiga ou a marca de revogação na troca pelo admin. Mutantes executados em memória. [test_feriado_l097_c11.py:166](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:166) [test_feriado_l097_c11.py:178](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:178)
- **`:601`** Pela leitura, pega o retorno ao teste booleano de A. Injeta `{}` e cobra 4 h tanto na escala certa quanto na incerta. O carregador simulado deixa B e o `except` fora desse caso. Execução [nao verificado]. [test_feriado_um_juiz_porta.py:573](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:573) [test_feriado_um_juiz_porta.py:601](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:601)

### Checklist

- **FILA — selo sem mordida.** Tirar `origem=ORIGEM_SISTEMA` passou pelos três REDs em memória. A fixture tem uma recusa administrativa vigente no vizinho, e (c) põe a recusa administrativa vigente no próprio dia. Falta a recusa administrativa **revogada** no dia julgado para pegar esse mutante. [test_feriado_l097_c11.py:125](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:125) [test_feriado_l097_c11.py:178](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:178)
- **FILA — comentário com o contrato antigo.** `:1642` ainda descreve `{}` como falha e exige um mapa preenchido para liberar. O código separa `{}` de `None`. [motor_calculo_v2.py:1642](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1642)
- **SEM ACHADO — segundo juiz, segundo escritor, relógio e derivação paralela.** `vigentes()` segue como juiz da vigência. A consulta especial serve à guarda do feriado e incorre no bloqueio do selo já apontado. A guarda reutiliza o dia do turno, o feriado e o ciclo. `segmentos_do_motor` consome o par efetivo que o motor publicou. O delta do motor tem leitura e atribuições em memória, sem escrita persistida ou leitura nova de relógio. [models.py:1282](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/models.py:1282) [motor_calculo_v2.py:1645](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1645) [calculador/alimentacao.py:74](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/calculador/alimentacao.py:74)
- **SEM ACHADO no delta da ordem de trava.** O apply trava a decisão, marca a revogação, lavra mensal e DiaPago, e depois relavra o retrato. A consulta nova é simples. O teste de ordem com dublê passou. Contenção real [nao verificado]. [he.py:490](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:490) [he.py:520](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:520) [fechamento.py:1952](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/fechamento.py:1952) [test_feriado_l097_c11.py:261](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:261)

**DIFF de frota 10 e 11 igual a zero fora do alvo, suíte inteira verde e incidência em produção** [nao verificado]. [nao verificado]

## 29/11 16:48 · sessao a59a05b4c425 · - · - · origem=Ronald (tmux)

**BLOQUEIA.** Executei, em memória e sem Django, o corpo do selo `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes`. A asserção falhou exclusivamente pela nova leitura `_DHE.objects.filter` no motor. A autorização do efeito sobre o feriado deixa uma catraca existente vermelha. [motor_calculo_v2.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1578), [test_o273_recusa_do_sistema_envelhece.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:507), [CLAUDE.md](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/CLAUDE.md:442).

**BLOQUEIA por inspeção.** Seis testes de integração preservam efeitos anteriores à c13. O c4 exige pagamento após revogação do sistema nas linhas 732–736. Os dois c5 exigem pagamento ou retrato vazio nas linhas 898–903 e 915–918. Os dois rollbacks c6 exigem pagamento e retrato vazio após o retry nas linhas 943–952. O c6 de dry-run/apply exige retrato vazio nas linhas 982–984. O retrato usa decisões vigentes e publica pendência se recebeu pontas com decisão ausente. Execução dos seis [nao verificado]. [test_feriado_um_juiz_porta.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:720), [he_pendente_lavrado.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/he_pendente_lavrado.py:96).

**SEM ACHADO no dado da porta.** A combinação usa `OR` sobre a mesma tabela, filtrada no colaborador, com unicidade `(colaborador,data)` no modelo e na migration. A mesma linha pode cair nos dois predicados sem se duplicar. `.only` projeta campos. Uma recusa admin revogada falha nos dois lados. Testei com o dublê do queryset que admin `'nao'` vigente bloqueia, admin revogada ou projetada solta, sistema `'nao'` vigente, projetada ou revogada bloqueia. ORM real [nao verificado]. [models.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/models.py:1282), [models.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/models.py:1376), [0069_decisao_he.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/migrations/0069_decisao_he.py:42), [motor_calculo_v2.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/motor_calculo_v2.py:1577).

**SEM ACHADO em escritor, trava e relógio.** `decidir_he` trava a linha crua, verifica vigência e passa a mesma linha a `_gravar`, que troca origem e estado, limpa as três marcas e mantém a PK. Autorizar ou negar como admin substitui a recusa sistema revogada. A recusa automática vigente com o mesmo estado ainda dá `no_op`. `recusar_ponta_pequena` usa o mesmo `_gravar` para escrever `sistema,nao`. `_marcar_revogada` escreve a revogação sob a porta que limita origem e estado. O apply trava decisão, marca, lavra folha e por último trava e relavra o retrato. O lote mede de novo após os commits individuais e publica sob trava própria. O relógio permanece na marca e na borda do retrato. O loader faz leitura simples. Concorrência real [nao verificado]. [he.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:75), [he.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:195), [he.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:388), [he.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:420), [he.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/portas/he.py:490), [fechamento.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/fechamento.py:1952), [he_pendente_lavrado.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/he_pendente_lavrado.py:197), [he_pendente_lavrado.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/services/he_pendente_lavrado.py:283).

**REDs.** Os cinco testes sem banco passaram. Injetando mutantes somente em memória, (a) matou a guarda de truthiness e o `except` voltando a `{}`. (b) e (c) mataram tirar o `OR` e ignorar `'nao'` da data. (c) matou omitir troca de origem pelo admin. Os três deixaram passar o mutante que remove apenas o filtro `origem=sistema`, pois o único admin `'nao'` do teste é vigente. A linha 601 usa loader simulado com `{}` e cobra totais 4h/4h, portanto por inspeção distingue A da truthiness. Execução da linha 601 e falhas de produção [nao verificado]. Existe também injeção de erro no loader no teste de integração c5. [test_feriado_l097_c11.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:149), [test_feriado_l097_c11.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_l097_c11.py:166), [test_feriado_um_juiz_porta.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:601), [test_feriado_um_juiz_porta.py](/home/ronald/codex_ws/e861bcd5ea33294635fc8f06fdc2a2b7518adf94/app/ponto/tests/test_feriado_um_juiz_porta.py:827).

## 29/11 16:47 · sessao 70101901eb14 · - · - · origem=Ronald (tmux)

**BLOQUEIA** — testes integrados da cópia ainda exigem 4 h pagas e nenhuma pendência após revogar a recusa do sistema. A c13 mantém 240 min fora da janela e publica a pendência. O espelho entrega essa ponta ao retrato, que a rotula `sem_decisao` ao excluir a linha revogada de `vigentes()`. Conflitos em `app/ponto/tests/test_feriado_um_juiz_porta.py:732–736`, `:891–903`, `:912–918`, `:940–946`, `:977–984` e `:998–1002`. Cadeia em `app/ponto/motor_calculo_v2.py:1577–1584,1645–1666`, `app/ponto/services/espelho.py:757–763,790` e `app/ponto/services/he_pendente_lavrado.py:96–119,157–171,293–305`. Execução integrada [nao verificado].

**SEM ACHADO** no escopo do motor e nos leitores. O diff anexo toca o loader e a expressão de `:1646`. Os blobs da cópia conferem com o lado novo do anexo. Identidade commit/base [nao verificado]. O loader escreve `{}` inicialmente, atualiza o mapa após consulta bem-sucedida e grava `None` em exceção. O memo fica na instância. `:1620` e `:1828` leem apenas autorização, então `None`, `{}` e `'nao'` dão sem autorização. `:1646` conserva o bloqueio com `None` ou `'nao'` e libera `{}` quando as demais guardas passam. A folga de escala incerta sai antes dessa guarda. `app/ponto/motor_calculo_v2.py:1561–1584,1612–1648,1816–1828,1866–1877,1909–1921`.

**SEM ACHADO** de novo juiz, escritor, relógio, derivação paralela ou inversão de trava. O motor reutiliza o memo da folga, o dia do turno, `eh_feriado`, a certeza e a lista dos ciclos. `particionar_ft` consome o mesmo dia de turno e classifica a rubrica. `_gravar` troca estado e origem na mesma linha, limpa as marcas e registra a trilha. `_marcar_revogada` escreve apenas a marca pela porta do sistema, que trava primeiro a decisão, relavra folha e DiaPago e toma a trava do retrato depois. `app/ponto/motor_calculo_v2.py:1013–1028,1050–1061,1630–1648,2596–2608,2645–2661,3818`; `app/ponto/calculador/regras.py:426–448`; `app/ponto/portas/he.py:44–86,195–208,388–390,394–422,439–440,490–529`; `app/ponto/services/fechamento.py:1952–1969`; `app/ponto/services/he_pendente_lavrado.py:264–297`. Contenção real [nao verificado].

**SEM ACHADO** na escolha das linhas. `vigentes()` filtra marca e IDs projetados. O outro lado aceita somente `sistema/nao`, inclusive revogada ou projetada. O OR filtra a mesma tabela e a unicidade por colaborador e dia garante uma chave por data. Uma troca pelo admin atualiza a mesma linha, que deixa o ramo sistema. Recusa admin vigente entra como `'nao'`. Recusa admin revogada fica fora dos dois ramos e solta o feriado elegível. Sonda com dublê confirmou admin real/projetada `({}, (240,0))` e sistema real/projetada `({dia:'nao'}, (0,240))`. ORM e constraint em produção [nao verificado]. `app/ponto/models.py:1254–1286,1373–1377`, `app/ponto/portas/he.py:65–86,195–208`, `app/ponto/motor_calculo_v2.py:1577–1584,1645–1666`, `app/ponto/tests/test_feriado_l097_c11.py:56–120`.

**REDs** — executei o arquivo sem banco, cinco testes verdes. Mutantes em memória. (a) mata `and self._he_decisoes` e `except → {}` por asserção. A retirada isolada de `is not None` faz (a) dar `AttributeError`. (b) e (c) matam o carregador com apenas `vigentes()` e a retirada de `get(dia) != 'nao'`. Remover o filtro `origem=sistema` deixa os três verdes, lacuna do selo de admin revogada. `:601` morde a volta à truthiness pela montagem de `{}` e pela exigência das 4 h com escala certa, enquanto usa um substituto do loader. O teste integrado `:827` também injeta falha em `vigentes()`. A asserção antiga de `{}` em falha foi substituída por um contrato novo que exige `None` mais bloqueio, e também exige pagamento com `{}` obtido com sucesso. `app/ponto/tests/test_feriado_l097_c11.py:125–193`; `app/ponto/tests/test_feriado_um_juiz_porta.py:573–584,601–612,827–855`. `:601`, suíte integrada e ocorrência produtiva de exceção [nao verificado].

**FILA** — comentário de `app/ponto/motor_calculo_v2.py:1642–1644` ainda diz que `{}` reúne consulta vazia e falha e que só mapa com decisões libera. Memo por instância já conserva a primeira leitura se o mesmo objeto for reaproveitado. O fluxo de fatia monta um motor e calcula uma vez. `app/ponto/motor_calculo_v2.py:1566–1584,2480–2503`; `app/ponto/services/fechamento.py:332–349`.

## 29/11 16:47 · sessao 5a4b19d37290 · - · - · origem=Ronald (tmux)

**BLOQUEIA.** O selo O273 falhou quando executei seu corpo em memória. Ele acusa exatamente a nova leitura `_DHE.objects.filter(...)` no motor. A suíte Django também conserva asserções que exigem pagamento ou retrato vazio após revogar a recusa do sistema, em conflito com o item B. A execução dessas asserções com banco fica [nao verificado]. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:507–525`, `app/ponto/motor_calculo_v2.py:1578`, `app/ponto/tests/test_feriado_um_juiz_porta.py:732–736`, `:893–903`, `:915–918`, `:940–952`, `:980–984`, `:999–1002`.

**FILA.** O mutante que retira `origem=ORIGEM_SISTEMA` e inclui qualquer `nao` revogada sobrevive aos três REDs. A única recusa administrativa do cenário é vigente e de dia vizinho. O comentário da guarda também conserva o contrato anterior de `{}` para falha e consulta vazia. `app/ponto/tests/test_feriado_l097_c11.py:125–130`, `:149–193`, `app/ponto/motor_calculo_v2.py:1578–1584`, `:1642–1646`.

**SEM ACHADO.** Rodei os cinco casos de `test_feriado_l097_c11.py` sem banco e sem escrita. Todos passaram. Mutações em memória, com falhas por asserção: [nao verificado]

- **(a)** Mata restaurar a condição booleana de A e restaurar `{}` no `except`. O contrato anterior esperava `{}` em falha e o novo cobra `None` e `(0, 240)`, cobrando ainda `{}` e `(240, 0)` na leitura vazia. `app/ponto/tests/test_feriado_l097_c11.py:149–164`.
- **(b) e (c)** Matam B reduzido a `vigentes()` e a retirada da checagem `!= 'nao'`. **(c)** mata também preservar a origem antiga ou preservar a marca ao trocar a decisão. `app/ponto/tests/test_feriado_l097_c11.py:166–193`, `app/ponto/portas/he.py:76`, `:83`.
- **:601** Exige quatro horas para escala certa e incerta com `{}` injetado. Pela leitura, pega o mutante de A que volta à condição booleana. Como simula o carregador, não mede B nem falha de consulta. Sua execução é [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:573–584`, `:601–612`.
- **`except`** O RED (a) o percorreu forçando `RuntimeError` em `vigentes()`. O caso ORM :827 injeta a mesma falha e exige bloqueio e pendência de 240 minutos. A execução ORM e a ocorrência real em produção ficam [nao verificado]. `app/ponto/tests/test_feriado_l097_c11.py:149–161`, `app/ponto/tests/test_feriado_um_juiz_porta.py:827–857`, `app/ponto/motor_calculo_v2.py:1572–1584`.

## 29/11 16:43 · sessao a54e3e49fe3d · CODEX-FAZ-TUDO-WRAPPER-2 · verificador · origem=Code

**BLOQUEIA pelo selo 7g.** Com as entradas de 7g, sobreviveram dois mutantes que alteram o contrato central: um exige que `HEAD` seja simbólico para `main`, mesmo quando os SHAs coincidem, e o outro relê `HEAD` em vez de usar `pai1`. Os dois caíram com casos adicionais em memória. No código da c9, a comparação de SHAs está de acordo com o item 1 do aval. `leis_da_tarde_2911_1450.txt:1`, `bin/disjuntor.py:1423–1434`, `bin/tests/test_wrapper2_lista_fechada.sh:209–245`.

Os cinco arquivos conferem com os blobs do diff anexo. Rodei os mutantes e o CLI Python em memória, com entradas Git simuladas, e conferi a sintaxe dos dois scripts Bash. O 7g original cria e apaga arquivos e refs, então ficou [nao verificado] ponta a ponta. O hash do commit e sua base também ficaram [nao verificado], pois a cópia veio sem metadados Git. `diff.patch`, `bin/tests/test_wrapper2_lista_fechada.sh:15`, `bin/tests/test_wrapper2_lista_fechada.sh:102–117`.

### Quem escreve e quem lê cada valor?

| Valor | Quem escreve e quem lê |
|---|---|
| `HEAD`, `PAI1`, `MERGE_HEAD` | O Git fornece `HEAD` e `MERGE_HEAD`. O hook verifica `HEAD` com `git rev-parse -q --verify HEAD`, captura o SHA com `git rev-parse HEAD` e coloca `-p "$PAI1"` primeiro no `commit-tree`. Resolve o caminho de `MERGE_HEAD` com `git rev-parse --git-path MERGE_HEAD` e anexa seus pais depois. `bin/commit_msg.sh:21–29`. |
| Árvore, mensagem e `pai1` | O hook captura a árvore com `git write-tree` no ambiente do índice, limpa `GIT_*` e, se houver o arquivo `MERGE_HEAD`, entrega ao CLI a mensagem passada por `stripspace`, `--arvore` e `--pai1`. A `CASA` escolhe o script Python. O Git chamado pelo juiz consulta o repositório do diretório corrente. O CLI repassa os valores a `merge_obra`, que lê `OBRA:` e chama `aprovacao_do_guardado`. `bin/commit_msg.sh:14–46`, `bin/disjuntor.py:1312–1317`, `bin/disjuntor.py:1423–1434`, `bin/disjuntor.py:3013–3027`. |
| `main_sha` e `pousa` | `_merge_pousa` lê `refs/heads/main^{commit}` do Git, valida a forma dos dois SHAs e produz `(True\|False\|None, motivo)`. `aprovacao_do_guardado` consome o resultado. `bin/disjuntor.py:1423–1455`. |
| Digest, recibo e relógio | `digest_guardado` calcula o SHA-256 do diff inteiro em bytes, menos `app/docs/`, se houver `bin/` ou `migrations/` no diff coberto. O opus final é o escritor previsto do recibo. `_aprovacoes_da_obra` lê os arquivos regulares e casa a identidade de cada `OBRA:` e o digest. O wrapper barra suas próprias saídas em `final/`. O CLI fornece `agora` uma vez ao B3. `bin/disjuntor.py:1343–1348`, `bin/disjuntor.py:1363–1375`, `bin/disjuntor.py:1396–1420`, `bin/disjuntor.py:1460–1483`, `bin/codex_pergunta.sh:151–170`, `bin/disjuntor.py:1328–1334`, `bin/disjuntor.py:3025`. |

### O que a porta devolve? `NAO SEI` recusa?

| Caso com diff guardado | `_merge_pousa` | Efeito na porta |
|---|---|---|
| `HEAD` em `main` e SHAs iguais | `(True, None)` | Cobra recibo certo de cada obra. Sem ele, `rc 5`. `bin/disjuntor.py:1434`, `bin/disjuntor.py:1456–1483`. |
| `HEAD` destacado no SHA de `main`, outra branch no mesmo SHA, ou `HEAD` simbólico que resolve para esse SHA | `(True, None)` | Mesma cobrança. O nome da branch e o tipo de `HEAD` ficam fora da comparação. `bin/commit_msg.sh:24–25`, `bin/disjuntor.py:1423–1434`. |
| Outra branch ou worktree com primeiro pai de SHA diferente, inclusive branch `main-copia` | `(False, None)` | `(0, None)` na porta do recibo. O B3 segue com `mao_unica` e, quando aplicável, `estado_b3`. `bin/disjuntor.py:1320–1334`, `bin/disjuntor.py:1434`, `bin/disjuntor.py:1454–1455`. |
| Ref ausente, `rev-parse` de `main` com `rc != 0`, saída inválida ou `pai1` ausente, vazio ou malformado | `(None, motivo)` | `NAO SEI`, `rc 5`. Executei também a falha real de `rev-parse` no diretório sem Git. `bin/disjuntor.py:1428–1433`, `bin/disjuntor.py:1451–1453`. |

Se o Git lança exceção ao iniciar, ou se `diff-tree` falha, a exceção sobe e o hook recusa o retorno não zero. Se o diff sai sem caminho guardado, a função retorna antes de consultar `main`. Na chamada direta **sem árvore**, qualquer retorno não zero da consulta a `MERGE_HEAD` dá `rc 0` **na porta do recibo**. O hook normal fornece a árvore. `bin/disjuntor.py:1366–1373`, `bin/disjuntor.py:1427–1429`, `bin/disjuntor.py:1443–1450`, `bin/commit_msg.sh:19–20`, `bin/commit_msg.sh:44–46`.

### O 7g morde quais mutantes?

- **Morreram** nas asserções de 7g em memória: cobrar sempre `(b/b')`, dispensar sempre `(a)`, inverter a igualdade `(a/b/b')`, tratar `main` ilegível como `False` `(c)`, tratar `pai1` inválido como `False` `(d)` e liberar `NAO SEI` `(c/d)`. `bin/tests/test_wrapper2_lista_fechada.sh:213–245`, `bin/disjuntor.py:1428–1455`.
- **Sobreviveram**: exigir `HEAD` simbólico em `main`, reler `HEAD`, liberar falha Git com `rc 128` e aceitar somente SHA-1. Caíram, respectivamente, nos controles adicionais de SHA igual fora de `main`, `HEAD` relido diferente do pai capturado, falha genérica do Git e SHA de 64 caracteres. Worktree real, ref simbólica real e publicação ficaram [nao verificado]. `bin/tests/test_wrapper2_lista_fechada.sh:213–245`, `bin/disjuntor.py:1428–1434`.

### Há pouso sem recibo? A prosa confere? [nao verificado]

**FILA — atualização de `main` sem novo commit.** O merge na cópia **com SHA igual** já pede recibo. Com SHA diferente, um merge pode nascer sem recibo e depois alcançar `main` se sua história permitir fast-forward. O código declara esse limite. A configuração instalada põe `merge.ff=false` e o `PreToolUse` barra pedidos explícitos de FF no Bash que ele intercepta. O pre-push versionado julga o SHA enviado e não reaplica `APROVA-DIFF`. Aceitação pelo remoto e proteções instaladas em produção ficaram [nao verificado]. `bin/disjuntor.py:1346–1354`, `bin/disjuntor.py:2462–2469`, `bin/hooks.sh:75–83`, `bin/pre-push.sh:27–42`.

**FILA — prosa.** `CLAUDE.md` e `MODO-CHAT-CODEX.md:63` conferem se “1º pai = `refs/heads/main`” for lido como **igualdade de SHAs**. “Merge na cópia passa” precisa dessa condição explícita. O parágrafo de `MODO-CHAT-CODEX.md:38` ainda cobra recibo de todo merge guardado, e a instrução da linha 62 de ir direto ao deploy sem `MERGE_HEAD` conflita com o pré-requisito do recibo caso tenha havido FF guardado. `CLAUDE.md:393–400`, `app/docs/MODO-CHAT-CODEX.md:38`, `app/docs/MODO-CHAT-CODEX.md:60–68`, `bin/disjuntor.py:1346–1354`.

### Checklist restante

- **SEM ACHADO — 2º juiz, 2º escritor, relógio e ordem de trava.** `_merge_pousa` decide a igualdade. O hook tem uma atribuição efetiva de `PAI1`, e a fronteira de `final/` é compartilhada pelo wrapper e pelo leitor. A autoria do opus é regra do rito, sem autenticação no leitor do recibo. `agora` vem do CLI para o B3. A porta do recibo roda antes da trava de estado do B3 e não adquire uma trava própria. `bin/commit_msg.sh:24–25`, `bin/codex_pergunta.sh:151–170`, `bin/disjuntor.py:345–361`, `bin/disjuntor.py:1315–1329`, `bin/disjuntor.py:1378–1420`, `bin/disjuntor.py:3025`.
- **FILA — derivação paralela e campo `pai1` / `HEAD`.** A decisão de pouso usa o pai capturado, mas o digest usa `HEAD` relido como base. Em memória, fiz essa releitura devolver diff vazio com um pai capturado cujo diff seria guardado. A porta devolveu `0` antes de consultar `main`. Se o Git conseguir concluir um commit nessa corrida real, [nao verificado]. No fluxo `--no-ff` com referências estáveis, a porta verifica o recibo antes do commit. `bin/commit_msg.sh:24–46`, `bin/disjuntor.py:1363–1373`, `bin/disjuntor.py:1448–1455`.

## 29/11 16:43 · sessao 6a4a0b65e497 · FERIADO-L097-MOTOR · construtor · origem=Code

Implementei a c13. Na folga elegível em feriado, `{}` libera o par e `None` o bloqueia. O carregador reúne as decisões vigentes e as recusas do sistema, de modo que a recusa envelhecida ainda entra como `nao`. A porta do admin continua sendo quem troca a recusa por autorização. [ponto/motor_calculo_v2.py:1561](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1561) · [ponto/motor_calculo_v2.py:1646](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1646) · [ponto/portas/he.py:195](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:195)

### Escopo e prova

`cmp` retornou 0 contra `b6a1f1f8fe7c79ae98ad7b8c7fd1a46869d25844` após retirar as linhas 1561–1584 e 1646 de ambos os arquivos. Os **252.036 bytes restantes são idênticos**. A contagem AST de `except` ficou em **18 → 18** no motor e **0 → 0** nos testes. O comentário em `:1642` ainda descreve o contrato antigo por estar fora do aval. [ponto/motor_calculo_v2.py:1561](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1561) · [ponto/motor_calculo_v2.py:1642](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1642) · [ponto/tests/test_feriado_l097_c11.py:149](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_l097_c11.py:149)

```text
 app/ponto/motor_calculo_v2.py            |  30 +++---
 app/ponto/tests/test_feriado_l097_c11.py | 151 ++++++++++++++++++++++++++++---
 2 files changed, 155 insertions(+), 26 deletions(-)
```

### RED-CERTO sem banco

`PYTHONDONTWRITEBYTECODE=1 python3 -S -m unittest ponto.tests.test_feriado_l097_c11` passou **5/5** com a cura. Na base, os dois controles passaram e os três REDs falharam por asserção, com duas falhas no RED (a). O teste antigo do carregador foi atualizado para o contrato do aval, mantendo a verificação da chamada única a `vigentes()`. [ponto/tests/test_feriado_l097_c11.py:149](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_l097_c11.py:149) · [ponto/tests/test_feriado_l097_c11.py:196](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_l097_c11.py:196) [nao verificado]

| RED | Falha na base e mutante morto |
|---|---|
| **(a) Vazio × falha** | A base bloqueia com consulta vazia e guarda `{}` na falha. Repor `{}` no `except` libera indevidamente 240 min após falha. Restaurar a guarda por veracidade bloqueia indevidamente os 240 min da consulta vazia. [teste:149](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_l097_c11.py:149) | [nao verificado]
| **(b) Recusa envelhecida** | A base libera 240 min no recálculo da revogação e numa nova instância. Retirar a união com as recusas do sistema e carregar só `vigentes()` reproduz as duas liberações. [teste:166](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_l097_c11.py:166) | [nao verificado]
| **(c) Ato do admin** | A base já respeita a recusa e a autorização do admin. O RED pega os 240 min liberados **antes** do ato, enquanto a recusa envelhecida ainda deveria bloquear. Excluir o `nao` do admin das vigentes libera durante a recusa. Retirar a guarda de origem da porta também mata o teste, pois o sistema passa a revogar a recusa do admin. [teste:178](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_l097_c11.py:178) · [ponto/portas/he.py:498](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:498) | [nao verificado]

O corpo do RED `:601`, com fechamento substituído em memória, deu **4 h incerta / 0 h certa** na base e no mutante da guarda, e **4 h / 4 h** na cura. A execução Django do teste integral fica para a pista. [ponto/tests/test_feriado_um_juiz_porta.py:601](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:601) [nao verificado]

### Escritores e leitores

| Dado | Escrita e leitura |
|---|---|
| `_he_decisoes` e `_he_decisoes_lidas` | `_carregar_decisoes_he` escreve ambos e lê o sinalizador. O bloqueio integral lê `autorizado` em `:1620`, a guarda do feriado lê `None` e `nao` em `:1646`, e a janela publica `autorizado` em `:1828` para entrada e saída em `:1872` e `:1916`. [`ponto/motor_calculo_v2.py:1561`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1561) |
| `colaborador_id`, `data`, `estado`, `origem` | `_gravar` insere a chave e escreve o estado e a origem. `decidir_he` fornece `admin`, `recusar_ponta_pequena` fornece `sistema`. O loader filtra o colaborador, usa `origem` e `estado` para buscar as recusas do sistema e projeta `data` e `estado` no mapa. [`ponto/portas/he.py:66`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:66) · [`ponto/portas/he.py:206`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:206) · [`ponto/portas/he.py:388`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:388) · [`ponto/motor_calculo_v2.py:1577`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1577) |
| `revogada_em`, `revogada_motivo`, `minutos_na_revogacao` | `_marcar_revogada` grava os três e registra o ato na trilha. `_gravar` limpa os três. `vigentes()` lê `revogada_em` e exclui os `pk` projetados. O loader recupera a recusa envelhecida pelo ramo `sistema` + `nao`. Porta, retrato e Gestão consultam a vigência. [`ponto/portas/he.py:420`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:420) · [`ponto/portas/he.py:83`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:83) · [`ponto/models.py:1282`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/models.py:1282) · [`ponto/motor_calculo_v2.py:1578`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1578) · [`ponto/portas/he.py:148`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:148) · [`ponto/services/he_pendente_lavrado.py:217`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/he_pendente_lavrado.py:217) · [`ponto/services/gestao_he.py:92`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/gestao_he.py:92) |
| `minutos_na_decisao`, `motivo`, `decidida_por` | `_gravar` escreve os três. A revogação lê a foto dos minutos, a trilha lê minutos e motivo, e a Gestão soma a foto das vigentes. A autoria usada na guarda vem de `origem`. [`ponto/portas/he.py:75`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:75) · [`ponto/portas/he.py:417`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:417) · [`ponto/portas/he.py:498`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/portas/he.py:498) · [`ponto/services/gestao_he.py:126`](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/services/gestao_he.py:126) |

### Pendências da pista

- **Selo O273 vermelho confirmado sem banco.** O teste estrutural rejeita a leitura das recusas do sistema fora de `vigentes()`, justamente o ramo que inclui a recusa envelhecida. O selo ficou como estava. [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:507](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:507) · [ponto/motor_calculo_v2.py:1578](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/motor_calculo_v2.py:1578) [nao verificado]
- **Banco [nao verificado].** Ficam para a pista o RED integral de certeza `:601`, a falha de consulta `:827`, a autorização do admin `:770` e a proteção da recusa do admin no O273 `:150`. Revogação, relavra, rollback e projeção também ficam para a pista. Os testes de feriado ainda esperam pagamento ou retrato vazio após revogar em `:735`, `:898`, `:918`, `:945` e `:982`. [ponto/tests/test_feriado_um_juiz_porta.py:601](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:601) · [ponto/tests/test_feriado_um_juiz_porta.py:882](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_feriado_um_juiz_porta.py:882) · [ponto/tests/test_o273_recusa_do_sistema_envelhece.py:150](/home/ronald/wt-codex-feriado-l097-motor-092230/app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:150) [nao verificado]
- Igualdade dos valores lavrados em `FechamentoMensal` e `DiaPago`, diff de frota 10/11, produção, suíte Django completa e certificação pelo Code e pelo opus **[nao verificado]**. [nao verificado]

## 29/11 16:35 · sessao d7bda3b29ae9 · RAZAO-DA-SOBRA · construtor · origem=Code

**C9 interrompida no selo E1.** A versão 5 foi declarada para a competência **11/2026**, mas o selo E1 exige que o maior horizonte vigente do cartório coincida com o início congelado do índice de perguntas. Reproduzi a falha da asserção em memória: o cartório passa a apontar para **21/10/2026** com corte 21, enquanto o modelo e a migration fixam **21/09/2026**. Parei as edições nesse ponto. O selo E1 e a migration continuam no blob da base. [chamados/tests/test_e1_v6_horizonte.py:36](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e1_v6_horizonte.py:36) · [chamados/models.py:2706](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/models.py:2706) · [chamados/migrations/0053_pergunta_unica_por_familia.py:24](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/migrations/0053_pergunta_unica_por_familia.py:24)

Em **29/11/2026**, a aberta é **12/2026** e a anterior é **11/2026**. O corte efetivo tem teto no dia 28, então o dia 29 já pertence à competência 12. A v5 usa o mesmo default literal de aberta + anterior da v4. Se chega fato novo em competência 10, `versao_para` continua devolvendo **4** e a célula rejulga com nova impressão, sem `razoes_orfas`. A rotina conserva a foto histórica com sobra e impressão vencida quando falta fato novo. A entrada explícita `forcar` conserva o comportamento da base. [ponto/janelas.py:24](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/janelas.py:24) · [ponto/janelas.py:66](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/janelas.py:66) · [ponto/services/cartorio.py:161](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:161) · [ponto/services/cartorio.py:265](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:265) · [ponto/services/cartorio.py:1496](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1496)

### RED-CERTO dos três casos da c9

Cada caso passou no código da cópia, falhou na c7 pela asserção indicada e falhou novamente com o mutante aplicado em memória. O ensaio executou o corpo do cartório e `carimbar` com persistência dublada. [ponto/tests/test_c7_razao_sobra_sem_banco.py:41](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:41) [nao verificado]

| Caso | RED na c7 | Mutante que derruba o caso |
|---|---|---|
| **a. Antes do horizonte, impressão vencida, sem fato novo** | A foto e a impressão são regravadas. | Apagar o bloco que pula a foto histórica na ausência de fato novo. [ponto/services/cartorio.py:1501](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1501) · [ponto/tests/test_c7_razao_sobra_sem_banco.py:140](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:140) |
| **b. Na primeira data da competência 11** | Zero carimbos com a impressão anterior da v4. | Remover a entrada `(5, '2026-11')` da declaração. [ponto/services/cartorio.py:162](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:162) · [ponto/tests/test_c7_razao_sobra_sem_banco.py:150](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:150) |
| **c. Fato novo antes do horizonte** | A edição do DNA provoca nova lavra, mas ela grava `razoes_orfas` na v4. | Forçar `incluir_razoes=True` na montagem persistida. Também executei a retirada da condição `houve_fato_novo`, que derruba a exigência de nova lavra. [ponto/services/cartorio.py:1504](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1504) · [ponto/services/cartorio.py:1962](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1962) · [ponto/tests/test_c7_razao_sobra_sem_banco.py:159](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:159) | [nao verificado]

### Separação e falhas do recorte

As mudanças do desenho A em `chamados/` e em `ponto/portas/celula.py` voltaram ao blob de `595cb42aa`. No cartório saíram o veto prévio, a cerca da unidade e a releitura do fio da c7. `nunca_bateu` voltou ao ramo da base e a precedência voltou a `fatos_do_dia`. A assinatura registrada de `_match_marcos` também voltou à da base, incluindo `tipos_orfas`. Comparei 600 alinhamentos em memória com a base, cobrindo células, horas das sobras, consumo, direções e conservação das ocorrências. [ponto/services/cartorio.py:1330](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1330) · [ponto/services/cartorio.py:1486](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:1486) · [ponto/services/cartorio.py:2122](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/services/cartorio.py:2122) · [escala/utils.py:595](/home/ronald/wt-codex-razao-da-sobra-121013/app/escala/utils.py:595) · [core/juizes.py:220](/home/ronald/wt-codex-razao-da-sobra-121013/app/core/juizes.py:220)

| Falha da c7 | Situação na cópia |
|---|---|
| `test_chaves_do_ato_sao_exatamente_as_medidas` | **Saiu no censo AST.** A releitura voltou à chamada da base e o selo passou. `ponto/tests/test_out_do_lote.py:195` |
| `test_a2_e2_admite_uma_e_veta_outra_antes_de_carimbar` | **Saiu da bateria da obra.** O teste exercitava o repasse com admissão mista do desenho A. `8d09c4a8f:app/chamados/tests/test_razao_sobra_e2_fabrica.py:65` |
| `test_dl_desligamento`, `test_mutante_engolido_sobrevive`, `test_mutante_if_veto`, `test_mutante_sem_cerca`, `test_mutante_sem_escopo_fechar_beco`, `test_mutante_sem_escopo_reatar_pergunta_orfa`, `test_mutante_sem_escopo_resolver_perguntas_por_chamado_resolvido`, `test_mutante_sem_escopo_retratar_com_motivo`, `test_sem_mutante_tudo_verde` | **Previsão de sair com a reversão.** O controle de desligamento exige o carimbo da pergunta entregue e participa de `CASOS` em todos os mutantes. Resultado ORM **[nao verificado]**. `chamados/tests/test_e4c_b2_cerca_retratar.py:526`, `:548`, `:570`, `:623` |
| `test_registrar_batida_com_1_furo_vivo_que_ela_fecha`, `test_registrar_batida_com_3_furos_vivos_que_ela_fecha`, `test_registrar_batida_com_1_furo_vivo_que_fica`, `test_registrar_batida_com_3_furos_vivos_que_ficam` | **Pista.** Saiu o veto K6 da lavra. A classificação da sobra ainda pode consultar CxR, e os tetos SQL seguem **[nao verificado]**. `ponto/tests/test_selo_chokepoint_escrita.py:491`, `:526` · `escala/utils.py:1019` |
| `test_espuria_nao_fabrica_turno_aberto` | **Pista.** O coletor e o render continuam alterados. O teste exige zero abertos, ausência do aviso e presença de `16:19` no PDF **[nao verificado]**. `relatorios/tests/test_cartao_marca_espuria.py:70` · `relatorios/pdf_espelho.py:563`, `:947` |

### Quem escreve e quem lê

| Campo ou projeção | Escritor → leitores |
|---|---|
| `REGRA_VERSOES`, `VERSAO_RAZAO_SOBRA`, `regra`, `impressao` | A declaração é validada no import. `versao_para` lê a tupla e `janela_atual`. O cache do corpo entrega `regra` aos dois hashes e à seleção da ata. `carimbar` grava `impressao`, que as duas guardas de pulo leem. O placar e o PDF sem ata também chamam `versao_para`. `ponto/services/cartorio.py:161`, `:273`, `:284`, `:1160`, `:1265`, `:1330`, `:1475`, `:1496` · `ponto/portas/celula.py:1218` · `relatorios/pdf_espelho.py:567` |
| Demais leitores da versão | O selo E1 lê a maior competência. Os selos O219, Isento, Grade v5, Grade Folga, B5-u e X1 leem a declaração ou o leitor de versão. Os ensaios de memória NB, E3 e c9 substituem ou extraem esse leitor. `chamados/tests/test_e1_v6_horizonte.py:38` · `ponto/tests/test_o219_versao_da_regra.py:79`, `:92` · `ponto/tests/test_e3_isento_na_impressao.py:96`, `:105` · `ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:51`, `:107` · `escala/tests/test_grade_folga_vale_em_toda_competencia.py:70` · `ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:128` · `ponto/tests/test_x1_folga_sem_adesao.py:146` · `ponto/tests/test_e3_nb_impressao_memoria.py:170` · `chamados/tests/test_e3_pos_suite_sem_banco.py:147` · `ponto/tests/test_c7_razao_sobra_sem_banco.py:58` |
| `ocorrencias`, `ocupantes`, `_sobras`, `_saidas_da_parcial` | `_match_marcos` entrega ocorrências e ocupantes aos montadores. Os montadores preservam as sobras na linha e `_marcar_ausencias` registra as saídas que abrem a parcial. `_dar_razao_as_sobras` consome os dois campos transitórios e escreve `dia.razoes_orfas`. `escala/utils.py:595`, `:804`, `:1032`, `:1348`, `:1810`, `:2195` |
| `ata.orfas`, `ata.n_orfas`, `ata.razoes_orfas` | `ata_do_dia` monta, `lavrar_veredito` atribui e `carimbar` persiste. `sobras_da_ata` lê os três campos e conserva multiplicidade das fotos legadas. `grade_da_celula` projeta para declaração e folha. Cartão, espelho, supra, PDF e placar também consomem a projeção. `ponto/services/cartorio.py:756`, `:1961` · `ponto/portas/celula.py:1128`, `:1218` · `escala/services/leitor_celula.py:186`, `:429` · `chamados/services/declaracao_texto.py:104` · `folha/export.py:338` · `relatorios/cartao_pela_celula.py:294` · `ponto/services/espelho.py:708` · `ponto/supra_juiz.py:531` · `relatorios/pdf_espelho.py:563` |
| `batida_id`, `instante`, `hora`, `razao`, `data`, `tipo`, `escala_nao_descreve` | `razao_da_sobra` escreve. O PDF casa por `batida_id` e o placar lê identidade, instante e razão. `hora` e `instante` alimentam a hora visual. Supra, filtro do template e PDF leem `razao`. Leitura direta de `data`, `tipo` e `escala_nao_descreve` da ocorrência pelos consumidores alterados **[nao verificado]**. `escala/orfa_classe.py:124` · `escala/services/leitor_celula.py:180` · `ponto/services/cartorio.py:811` · `relatorios/pdf_espelho.py:568`, `:871` · `core/templatetags/hasner_filters.py:22` · `templates/ponto/espelho.html:249` |
| `sobras_por_razao`, `sobras_sem_razao`, `atas_sem_razao`, `minutos_ambiguos`, `atas_no_horizonte_sem_razao` | `medir_razoes_sobras` produz os quatro primeiros. O lote acumula os dois primeiros e usa `atas_sem_razao` para `atas_no_horizonte_sem_razao`. O comando imprime os três acumulados. O selo de foto legada lê `minutos_ambiguos`. `ponto/services/cartorio.py:804`, `:1157` · `ponto/management/commands/processar_cartorio.py:71` · `escala/tests/test_razao_sobra_fonte.py:144` |
| `orfas_grade`, `orfa`, `razao_orfa`, `turnos_abertos`, `datas_turno_aberto`, `entradas_turno_aberto` | O espelho escreve `orfas_grade` para calendário e cartão. O coletor do PDF escreve as marcações e os abertos em memória. O render lê as marcações e entradas, e `dia_decidido` lê as datas. O coletor também repassa `agora` a `folha_manda`. `ponto/services/espelho.py:864` · `templates/ponto/espelho.html:151`, `:249` · `relatorios/pdf_espelho.py:575`, `:582`, `:596`, `:617`, `:947` · `ponto/services/dia_decidido.py:354` |

### Testes sem banco e pista [nao verificado]

**74 testes passaram** no recorte com extração AST e dublês de importação, incluindo O219, dispensa em três montagens, `nunca_bateu`, censo do `out`, cartão, PDF e os três casos da c9. Um caso O219 dependia de `freezegun` e ficou **[nao verificado]**. O selo E1 falhou separadamente pela divergência de datas reproduzida acima. `ponto/tests/test_o219_versao_da_regra.py:193` · `ponto/tests/test_ausencia_ata_dispensa.py:42`, `:74` · `ponto/tests/test_out_do_lote.py:195` · `ponto/tests/test_c7_razao_sobra_sem_banco.py:140` · `chamados/tests/test_e1_v6_horizonte.py:43`

- **Cartão e render.** A leitura direta de `ata['orfas']` derrubou o selo do cartão. Retirar a checagem de `entradas_abertas` derrubou a asserção do render. No coletor, voltar a ler somente as horas e projetar `DESCONHECIDA` **sobreviveu** à catraca AST, embora o blob da base a derrube. `ponto/tests/test_razao_sobra_porta_pdf.py:179` · `ponto/tests/test_c7_razao_sobra_sem_banco.py:25` · `relatorios/pdf_espelho.py:566`, `:650`
- **Fonte e lavra para a pista.** Mutantes pendentes de execução **[nao verificado]**: retirar repetição para a saída oposta, colapsar ocorrências por minuto, deslocar o residual para a véspera, deduplicar a foto legada, contar ambiguidade com PK, retirar razão da primeira ata ou da persistência, omitir cada acumulador, recolher a saída por hora e retirar a razão da saída que abre a parcial. Ficam os casos col306 de **474 minutos e dispensa**, duas relavras e fronteira R1 de **10/11 s**. `escala/tests/test_razao_sobra_fonte.py:87`, `:101`, `:113`, `:132`, `:144`, `:164` · `ponto/tests/test_razao_sobra_lavra.py:63`, `:109`, `:144`, `:161`, `:194`
- **Leitores para a pista.** Mutantes pendentes **[nao verificado]**: retirar ocorrências da grade entregue à declaração e à folha, tirar a razão da mensagem do supra, voltar o espelho às horas, casar o PDF por hora ou por período inteiro, omitir `agora` ou reutilizar a sobra da linha vizinha. Ficam dinheiro, causa e retenção da competência 11, os tetos SQL e a suíte Django. A certificação da suíte, dos REDs e dos mutantes é do Code e do Opus. `ponto/tests/test_razao_sobra_leitores.py:62`, `:88`, `:93`, `:107`, `:134`, `:190`, `:200`, `:231` · `ponto/tests/test_selo_chokepoint_escrita.py:491`

### `git diff --stat 595cb42aa`

A contagem no diff foi de **0 `except` adicionados e 0 removidos**. As três montagens com dispensa passaram pelo selo da base. `ponto/tests/test_ausencia_ata_dispensa.py:42`, `:74`

```text
 app/core/templatetags/hasner_filters.py            |   6 +
 app/escala/orfa_classe.py                          | 131 +++++++----
 app/escala/services/leitor_celula.py               |  36 ++-
 app/escala/tests/test_razao_sobra_fonte.py         | 183 +++++++++++++++
 app/escala/utils.py                                | 156 +++++++++----
 .../management/commands/processar_cartorio.py      |   3 +
 app/ponto/services/cartorio.py                     |  73 +++++-
 app/ponto/services/espelho.py                      |   8 +-
 app/ponto/supra_juiz.py                            |  13 +-
 app/ponto/tests/test_c7_razao_sobra_sem_banco.py   | 169 ++++++++++++++
 app/ponto/tests/test_e3_isento_na_impressao.py     |   7 +-
 app/ponto/tests/test_o219_versao_da_regra.py       |   4 +-
 app/ponto/tests/test_razao_sobra_lavra.py          | 243 +++++++++++++++++++
 app/ponto/tests/test_razao_sobra_leitores.py       | 257 +++++++++++++++++++++
 app/ponto/tests/test_razao_sobra_porta_pdf.py      | 183 +++++++++++++++
 app/relatorios/cartao_pela_celula.py               |   4 +-
 app/relatorios/pdf_espelho.py                      | 172 ++++++--------
 app/relatorios/tests/test_falta_um_significado.py  |   4 +-
 app/templates/ponto/espelho.html                   |   8 +-
 19 files changed, 1441 insertions(+), 219 deletions(-)
```

## 29/11 16:29 · sessao 5a13cf9b19a3 · VIGIA-ORFAS-NO-ESTADO · verificador · origem=Code

**BLOQUEIA a c6 por dois pontos.** O diff ainda reúne o produtor e o instrumento no mesmo pacote de pouso, contra a L-105. A c6 também pode publicar um RELATO cuja projeção reprova no próprio verificador de prova, embora a origem tenha passado. `app/docs/LEIS.md:131` `app/chamados/management/commands/reconciliar_chamados.py:117` `bin/relato.sh:60` `bin/relato.sh:76` `bin/disco_estado.py:457` `bin/relato_afirma_com_prova.py:47`

### BLOQUEIA da ver1 c5

| Achado da c5 | Veredito na c6 |
|---|---|
| Janela curta ou falta de cópia pública apaga uma medida válida e mistura disponibilidade com medição | **RESOLVIDO · SEM ACHADO.** A c6 lê o log primeiro e devolve `frase` e `aviso` em campos distintos. Nas três fixtures de topo curto e na retenção sem cópia, ESTADO e RELATO receberam o mesmo `16`, com carimbo e aviso separado. Na última, o RELATO ficou só com cabeçalho, frase e aviso. `bin/vigia_orfas_estado.py:102` `bin/vigia_orfas_estado.py:112` `bin/gerar_estado.py:399` `bin/tests/test_vigia_orfas_no_estado.sh:150` `bin/tests/test_vigia_orfas_no_estado.sh:252` |
| Produtor em `app/` e instrumento em `bin/` no mesmo pouso | **DE PÉ · BLOQUEIA.** Primeiro pousam o comando e seu teste Django. Depois, em pouso próprio, entram leitor, projeção, publicação e selo de host. Para a primeira publicação trazer um número, o log precisa já conter uma rodada com carimbo elegível. `app/docs/LEIS.md:131` `CLAUDE.md:358` `app/chamados/management/commands/reconciliar_chamados.py:117` `app/chamados/tests/test_selo_universo_reconciliador.py:73` `bin/vigia_orfas_estado.py:52` `bin/vigia_orfas_estado.py:70` |

**Compatibilidade nos dois sentidos.** O leitor novo recebeu a saída do produtor velho e devolveu `nao sei — total sem carimbo UTC`. A regex antiga do teste Django, retirada no hunk anexo, rejeitou a saída carimbada. A regex nova aceitou a saída nova e rejeitou a antiga. No diff contra `main`, o leitor público do total entra como arquivo novo. Consumidores externos e o leitor executável da c4 ficam **[nao verificado]**. `bin/vigia_orfas_estado.py:19` `bin/vigia_orfas_estado.py:52` `app/chamados/tests/test_selo_universo_reconciliador.py:73` `app/docs/BACKLOG.md:2086`

### Checklist

| Classe | Veredito |
|---|---|
| Segundo juiz registrado | **SEM ACHADO** para elegibilidade, vitalidade e fechamento. Contador e tratador usam `perguntas_orfas_reatavies`. O instrumento lê o total pronto. As autoridades de vitalidade e fechamento continuam no registro. `app/chamados/reconciliador.py:1640` `app/chamados/reconciliador.py:1676` `app/core/juizes.py:292` `app/chamados/management/commands/reconciliar_chamados.py:99` `bin/vigia_orfas_estado.py:48` |
| Segundo escritor fora da porta | **SEM ACHADO** no fluxo de publicação. O produtor emite em stdout, o cron anexa ao log, o projetor grava em `$TMP`, e o raspador escreve as páginas de destino. O DISCO continua gravando o RELATO privado pela porta de `esteira_vigia`. `app/chamados/management/commands/reconciliar_chamados.py:118` `app/config/crons.py:1921` `bin/relato.sh:72` `bin/relato.sh:122` `bin/raspar_publico.py:40` `bin/disco_estado.py:431` |
| Relógio fora da borda | **SEM ACHADO** no vigia. O produtor carimba o fim das medições e o CLI captura o epoch que chega ao leitor como `agora` obrigatório. `Medido em` é o cabeçalho geral do ESTADO. **FILA** para o limite superior ausente. Às `16:37 UTC`, aceitei em sonda um carimbo de `16:38 UTC`. O piso deu `16:15 UTC` em UTC e São Paulo. Fusos instalados **[nao verificado]**. `app/chamados/management/commands/reconciliar_chamados.py:115` `bin/gerar_estado.py:324` `bin/gerar_estado.py:332` `bin/gerar_estado.py:438` `bin/vigia_orfas_estado.py:36` `bin/vigia_orfas_estado.py:74` |
| Derivação paralela | **SEM ACHADO** para o número, a frase e a fonte da agenda. Uma leitura gera a frase das duas páginas, e o corte consulta `CRONS`. **FILA** para a definição da janela. O encaixe reaproveita os classificadores do hook, mas tem seu próprio laço. Em sonda, com uma linha útil seguida de DISCO ou `## Corpo`, o hook devolveu duas linhas e o projetor informou janela incompleta. O hook e o B3 leem o RELATO privado. `bin/vigia_orfas_estado.py:30` `bin/vigia_orfas_estado.py:102` `bin/vigia_orfas_estado.py:119` `bin/disco_estado.py:438` `bin/disco_estado.py:448` `bin/hook_stop_fila1.py:32` `bin/hook_stop_fila1.py:516` `bin/disjuntor.py:784` |
| Ordem de trava | **SEM ACHADO** de inversão no caminho lido. A ordem é `relato.lock` → `disco.lock` → trava do diretório do RELATO durante a gravação do DISCO. `codex_estado.sh --gerar` sai antes do ramo que toma `relato.lock`. **FILA** para prova e projeção abrirem o RELATO privado em momentos distintos, e para o checkout público poder ficar com só uma das páginas atualizada se a segunda escrita falhar. O shell sai antes do commit nesse caso. Concorrência real **[nao verificado]**. `bin/relato.sh:27` `bin/relato.sh:44` `bin/disco_estado.py:498` `app/core/esteira_vigia.py:846` `bin/codex_estado.sh:54` `bin/codex_estado.sh:65` `bin/relato.sh:60` `bin/vigia_orfas_estado.py:105` `bin/raspar_publico.py:23` `bin/relato.sh:139` |
| Ordem da prova | **BLOQUEIA** novo. O shell verifica a origem e depois insere o parágrafo. Com `**FOI FEITO**` na linha 2 e `PROVA:` na linha 8, rodei o verificador real em memória. A origem deu `rc=0`. A projeção deslocou a prova para a linha 11 e deu `rc=1`. O shell entrega essa projeção ao raspador sem verificar a prova de novo. A mesma sonda no RELATO da cópia acrescentou zero recusas. Ocorrência em produção **[nao verificado]**. `bin/relato.sh:60` `bin/relato.sh:76` `bin/disco_estado.py:457` `bin/disco_estado.py:467` `bin/relato_afirma_com_prova.py:33` `bin/relato_afirma_com_prova.py:47` `bin/relato.sh:126` |
| Campo com dois significados | **SEM ACHADO** na separação entre medida e disponibilidade após a correção da c5. **FILA** para o mesmo registro admitir um total geral ou um total de `--colab`. O cron declarado roda sem recorte. **FILA** também para a raspagem. Um total sintético de 11 dígitos virou `[cpf]`. Entrada de total recortado no log oficial e ocorrência de total com 11 dígitos em produção **[nao verificado]**. `bin/vigia_orfas_estado.py:112` `app/chamados/management/commands/reconciliar_chamados.py:43` `app/chamados/management/commands/reconciliar_chamados.py:59` `app/chamados/management/commands/reconciliar_chamados.py:118` `app/config/crons.py:395` `bin/nome_no_texto.py:41` `bin/nome_no_texto.py:110` |

### Selo e RED

**SEM ACHADO** nos casos que fecham a perda da medida. Rodei o caso do produtor com dependências simuladas e as 18 fixtures de página em memória, com CLI do gerador, projetor, raspador e asserções do selo. Todos passaram na c6. Deram RED os mutantes que retiram ou antecipam o carimbo, apagam `16` no topo curto ou sem cópia, somem com o aviso separado, ignoram o total truncado ou aceitam o legado como fresco. `bin/tests/test_vigia_orfas_no_estado.sh:137` `bin/tests/test_vigia_orfas_no_estado.sh:183` `bin/tests/test_vigia_orfas_no_estado.sh:230`

**FILA** para dois mutantes que passaram nas 18 fixtures. Reler `time.time()` dentro da projeção passou porque o selo congela o relógio no mesmo valor. Suprimir a comparação dos `fstat` também passou. Com uma fixture extra que faz os `fstat` divergirem, a c6 devolveu `nao sei` e o mutante deu RED. O selo integral, que cria temporários, a suíte Django e o RED contra o checkout real da c4 ficam **[nao verificado]**. `bin/tests/test_vigia_orfas_no_estado.sh:73` `bin/tests/test_vigia_orfas_no_estado.sh:113` `bin/tests/test_vigia_orfas_no_estado.sh:270` `bin/vigia_orfas_estado.py:68` `bin/vigia_orfas_estado.py:102`

### Quem escreve e quem lê

| Campo ou valor | Quem escreve | Quem lê |
|---|---|---|
| `orfas`, inteiro decimal, inclusive `0` explícito | `reconciliar_chamados` soma o universo de `perguntas_orfas_reatavies` e escreve a linha em stdout. O cron anexa stdout e stderr a `logs/reconciliador.log`. `app/chamados/management/commands/reconciliar_chamados.py:99` `app/chamados/management/commands/reconciliar_chamados.py:118` `app/config/crons.py:1921` | `_linha_log` extrai o texto decimal, o teste Django extrai o inteiro e o selo de host testa `0`. `bin/vigia_orfas_estado.py:19` `bin/vigia_orfas_estado.py:51` `app/chamados/tests/test_selo_universo_reconciliador.py:65` `bin/tests/test_vigia_orfas_no_estado.sh:235` |
| Insumos da elegibilidade: `disputa`, `disputa.colaborador`, `motivo`, `chamado_destino`, `fechada_em`, `materializada_em` | Emissão cria a disputa com colaborador. O nascimento da pergunta grava disputa, motivo e destino inicial. `fio` reaponta o destino e a FK admite `SET_NULL`. Fechar e reabrir gravam `fechada_em`. As portas do carimbo gravam e limpam `materializada_em`. `app/chamados/services/disputa_emissao.py:601` `app/chamados/models.py:3323` `app/chamados/services/fio.py:1085` `app/chamados/models.py:3828` `app/chamados/models.py:2191` `app/chamados/models.py:2411` `app/chamados/models.py:2435` `app/chamados/models.py:3387` | O seletor usa esses campos para o contador e o tratador. A condição `materializada_em IS NULL` é de elegibilidade para reatar. `app/chamados/reconciliador.py:1649` `app/chamados/reconciliador.py:1655` `app/chamados/reconciliador.py:1676` |
| Carimbo, rótulo, quebra de linha, rodapé e alarme | O comando escreve ISO UTC com offset após as medições, seguido do total, rodapé e eventual alarme em stderr. `app/chamados/management/commands/reconciliar_chamados.py:115` `app/chamados/management/commands/reconciliar_chamados.py:123` | O parser exige total completo com offset, reconhece os rodapés e sinaliza saída posterior inesperada. O envelope registra o retorno do comando separadamente. `bin/vigia_orfas_estado.py:19` `bin/vigia_orfas_estado.py:48` `bin/cron_run.sh:11` |
| `CRONS`, `cmd`, `por_empresa`, `log`, `sched`, `agora`, tamanho e `mtime_ns` | `C()` declara a agenda e o destino, o CLI captura `agora` em segundos Unix, e o filesystem informa os metadados do descritor. `app/config/crons.py:29` `app/config/crons.py:395` `bin/gerar_estado.py:438` `bin/vigia_orfas_estado.py:46` | O render do cron usa a declaração. O vigia calcula o penúltimo disparo, aceita igualdade no piso e usa tamanho e `mtime_ns` para detectar mudança durante a leitura. `app/config/crons.py:1913` `bin/vigia_orfas_estado.py:27` `bin/vigia_orfas_estado.py:63` |
| `RELATO_FONTE`, retenção, janela e metadados da projeção | Shell escolhe a origem privada ou a cópia pública a partir da saída do verificador e escreve o aviso de retenção no ESTADO. O projetor escreve a frase, a procedência e o aviso de disponibilidade no temporário do RELATO. O DISCO escreve seu próprio aviso pela porta do RELATO privado. `bin/relato.sh:59` `bin/relato.sh:72` `bin/relato.sh:81` `bin/vigia_orfas_estado.py:94` `bin/disco_estado.py:413` | Projetor lê origem, janela e rótulos anteriores. `gerar_estado` lê `frase` e `aviso` e, se pedido, emite a frase em stdout. Hook e B3 leem a janela privada. `bin/vigia_orfas_estado.py:99` `bin/disco_estado.py:436` `bin/gerar_estado.py:324` `bin/gerar_estado.py:422` `bin/hook_stop_fila1.py:500` `bin/disjuntor.py:794` |
| Temporários, lista de nomes e páginas finais | Shell fornece caminhos e lista ao fluxo. `gerar_estado` grava ESTADO, o projetor grava RELATO e o raspador escreve ambos no checkout público. `bin/relato.sh:24` `bin/relato.sh:32` `bin/gerar_estado.py:421` `bin/vigia_orfas_estado.py:117` `bin/raspar_publico.py:40` | O raspador lê nomes e os dois temporários. O shell inclui as duas páginas no commit. Na retenção seguinte, o projetor pode reler a cópia pública do RELATO. `bin/raspar_publico.py:19` `bin/relato.sh:125` `bin/relato.sh:153` `bin/relato.sh:74` |

Os sete blobs da cópia conferem com os destinos do diff anexo. `mao_unica.py` classificou os sete caminhos como **mão dupla**. O render isolado do reconciliador saiu com `*/15 --alarme`. O render integral parou em `CronNaoCabe` na agenda de `sombra.sh`, **FILA** fora do diff. HEAD, ancestralidade contra `main`, merge efetivo, crontab instalado, banco, log e páginas em produção **[nao verificado]**. `bin/mao_unica.py:220` `bin/mao_unica.py:261` `app/config/crons.py:270` `app/config/crons.py:350` `app/config/crons.py:395` `app/config/crons_duracao.json:78`

## 29/11 16:22 · sessao a18dd3ceb500 · VIGIA-ORFAS-NO-ESTADO · construtor · origem=Code

**C6 implementada na cópia.** Às 16:37 UTC, ESTADO e RELATO publicaram a mesma frase com o total **16** e o carimbo **16:30 UTC**, tanto com uma única linha operacional quanto na retenção sem cópia pública. A falta de janela ou de cópia aparece em um aviso próprio nas duas páginas. Na retenção sem cópia, o projetor lê o log antes de verificar a existência do arquivo. [Selo:128](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_vigia_orfas_no_estado.sh:128) [Projetor:102](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/vigia_orfas_estado.py:102)

**Arquivos tocados.** [vigia_orfas_estado.py:94](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/vigia_orfas_estado.py:94), [gerar_estado.py:324](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/gerar_estado.py:324), [relato.sh:69](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/relato.sh:69) (comentário) e [test_vigia_orfas_no_estado.sh:152](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_vigia_orfas_no_estado.sh:152). **Zero `except` novos.** A contagem por AST ficou em `0 → 0` no vigia e `6 → 6` no gerador.

### RED → mutante

| Caso | RED na c5 | Mutante executado |
|---|---|---|
| Uma linha operacional | A frase dizia `nao sei` por falta de janela. | Sobrescrever a frase com `nao sei` quando o encaixe da janela falha. Os três topos curtos deram RED. [Selo:252](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_vigia_orfas_no_estado.sh:252) |
| Retenção sem cópia pública | A frase dizia `nao sei` por falta de cópia. | Mover a leitura para dentro do ramo em que a cópia existe e devolver `nao sei` no ramo ausente. O caso deu RED. [Selo:259](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_vigia_orfas_no_estado.sh:259) |
| Aviso separado | O selo exige uma linha própria de aviso nas duas páginas. | Omitir o aviso do RELATO derrubou os dois casos principais. Deixar o aviso antigo contar como linha operacional derrubou `topo_curto_com_antigo`. [Selo:152](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_vigia_orfas_no_estado.sh:152) |

### Quem escreve e quem lê

- **Total e carimbo.** `reconciliar_chamados` escreve ambos em stdout. A configuração encaminha a saída a `reconciliador.log`. O vigia lê e valida o registro e compõe a frase usada nas duas páginas. A validação do log determina quando sai `nao sei`. [reconciliar_chamados.py:117](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/app/chamados/management/commands/reconciliar_chamados.py:117) [crons.py:395](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/app/config/crons.py:395) [crons.py:1921](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/app/config/crons.py:1921) [vigia_orfas_estado.py:44](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/vigia_orfas_estado.py:44)
- **Disponibilidade do RELATO.** O projetor compõe o aviso e grava o RELATO temporário. `gerar_estado.py` recebe a frase e o aviso e grava o ESTADO. `relato.sh` entrega os dois arquivos ao raspador, que os lê e grava no destino. [vigia_orfas_estado.py:113](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/vigia_orfas_estado.py:113) [gerar_estado.py:400](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/gerar_estado.py:400) [relato.sh:122](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/relato.sh:122) [raspar_publico.py:23](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/raspar_publico.py:23)

**Selos locais.** O [selo principal](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_vigia_orfas_no_estado.sh:279) terminou com `FALHAS=0`. Também passaram [relato_afirma_com_prova:66](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_relato_afirma_com_prova.sh:66), [relato_publica_claude_md:31](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_relato_publica_claude_md.sh:31), [placar_grade:220](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_placar_grade.sh:220), [codex_estado:123](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_codex_estado.sh:123), [painel_e_do_code:28](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_painel_e_do_code.sh:28), [interrompidas_estado:95](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_interrompidas_estado.sh:95) e [leitor_dia_estado:73](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/tests/test_leitor_dia_estado.sh:73).

**FILA.** O total sintético de 11 dígitos segue sujeito à máscara `[cpf]`. [nome_no_texto.py:41](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/nome_no_texto.py:41) [nome_no_texto.py:110](/home/ronald/wt-codex-vigia-orfas-no-estado-150308/bin/nome_no_texto.py:110)

**[nao verificado]** Banco, log e páginas de produção, cron instalado, suíte integral e certificação pelo Code e pelo opus verificador. [nao verificado]

_9280 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
