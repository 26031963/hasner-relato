# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 14:32** · publicado em **17/12/2026 14:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 14:32 · sessao 732b221f0bf9 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: preservar a deduplicação do recibo legado e vincular morte e baixa à lease realmente adquirida | onde: bin/rc_sem_colher.py:487

## Cinco bloqueios de `x_6`, na ordem do laudo

1. **Disparo duplo — parcialmente curado. BLOQUEIO 1.** O `75` do verificador deixou de autorizar retry. Para o mesmo par e recibo, `RECUSA` ocorre antes do GO, uma reserva sem `FIM` continua segurando o par se o leitor morrer, e o relógio recuado adia a tentativa pela comparação de idade. A republicação por si só preserva esses freios. O furo novo é republicar **o mesmo recibo** apontando para outro `lanca.sh` que execute o mesmo elo. Um `LANCADO` legado sem `FIM` sai do índice da obra, e a deduplicação só consulta o novo par. Com a admissão livre, sai outro GO. O selo do legado troca o recibo e deixa esse caso descoberto. O mesmo tratamento pode calar um recibo verde novo no caminho antigo se o relógio recuar: `consumiu()` aceita a hora do `LANCADO` legado sem comprovar a identidade do recibo. `bin/acorda.py:574`, `bin/acorda.py:600`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:572`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:787`, `bin/rc_sem_colher.py:798`, `bin/tests/test_colher_rc.sh:1291`

2. **Reserva órfã — há saída operacional, com a falha de segurança do item 3.** O leitor fecha com `FIM`. Se ele morrer, o cron configurado para rodar a cada minuto reconcilia na primeira passagem com prova suficiente. A sessão pode pedir a baixa sob `lanca.lock`, sem prazo automático. `SEM_GO` libera o mesmo par a partir de 180 s, se houver plano elegível. A cauda sem quebra de linha impede inclusive a baixa e depende de reparo da trilha. Dos 16 pares de produção descritos, o formato PID único por si só deixa de travar *outros* pares. Quais obras e recibos estão envolvidos e o que ficou preso depois do pouso [nao verificado]. `bin/acorda.py:373`, `bin/acorda.py:419`, `bin/acorda.py:468`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:737`, `app/config/crons.py:346`, `x_2_brief.md:34`

3. **Morte por suposição — parcialmente curada. BLOQUEIOS 2 e 3.** Com a pasta original registrada corretamente, a lease herdada barra `MORTE_SEM_RECIBO`. PID `0`, início ausente e erro de leitura como `EACCES` ficam incertos. `ENOENT` conta como morte do PID, e reserva antiga sem inode fica fora da reconciliação automática. `bin/acorda.py:403`, `bin/acorda.py:427`, `bin/acorda.py:436`, `bin/rc_sem_colher.py:340`, `bin/codex_admissao.py:265`, `bin/codex_admissao.py:294`

   - **BLOQUEIO 2 — o inode registrado pode ser o da pasta errada.** A ACORDA fotografa a pasta A. Antes da admissão, B ocupa o caminho e o titular toma e confere a lease de B. A volta ao caminho depois de `CONFERE` e antes do segundo `lstat`. A ACORDA grava A e dá GO com a lease de B, pois o titular abre o executor sem revalidar a pasta no GO. Se executor e leitor morrerem, um descendente ainda pode segurar B enquanto a reconciliação trava A e grava `MORTE_SEM_RECIBO`. `bin/acorda.py:563`, `bin/acorda.py:275`, `bin/acorda.py:582`, `bin/acorda.py:588`, `bin/acorda.py:436`, `bin/acorda.py:446`, `bin/codex_admissao.py:276`, `bin/codex_admissao.py:288`
   - **BLOQUEIO 3 — a baixa pode fechar uma reserva antiga com descendente vivo.** Numa reserva da f2 com três campos e `LANCADO` com executor e leitor, ambos podem ter saído enquanto um descendente mantém a lease da pasta movida. A baixa toma a lease da pasta substituta e só consulta `/proc/locks` para reservas de quatro campos. A sessão chama `--baixa-manual GATILHO LANCADOR MOTIVO`; a porta usa `lanca.lock` exclusivo e grava `FIM` com código `?`, recibo `-`, `origem=manual` e justificativa em hexadecimal. Para o mesmo par e a mesma identidade de recibo, esse `FIM` continua barrando outro GO. Presença do formato misto no host [nao verificado]. `bin/acorda.py:476`, `bin/acorda.py:484`, `bin/acorda.py:495`, `bin/acorda.py:498`, `bin/acorda.py:501`, `bin/acorda.py:622`, `bin/rc_sem_colher.py:407`, `bin/rc_sem_colher.py:637`

4. **Recusas reais de vez — curado para o verificador; suíte real ainda sem cobertura.** O único papel que a ACORDA lança pelo wrapper é `verificador`. O gate bloqueante e a espera de slot desse papel ficam fora de `_prazo_espera`, que só recusa por prazo no construtor. É coerente devolver o `75` do verificador à sessão, com `LIMITE` ou divergência. A suíte direta é outra porta. O selo comprova a classificação de um `75` simulado, mas a suíte da cópia traduz o `75` remoto em `1` e, com `ACORDA_GERACAO` preenchida, devolve `71` antes de chegar à trava local. Essa perda na rota já existia na base. `bin/acorda.py:162`, `bin/acorda.py:177`, `bin/acorda.py:569`, `bin/codex_pergunta.sh:938`, `bin/codex_pergunta.sh:955`, `bin/rc_sem_colher.py:572`, `bin/suite.sh:390`, `bin/suite.sh:807`, `bin/suite.sh:829`, `bin/tests/test_colher_rc.sh:1181`

5. **Republicação durante os 120 s — curado para a recusa registrada do mesmo par e recibo.** `_vez()` conserva a espera pela identidade do recibo, inclusive após republicar o plano. O cron exige idade de pelo menos 120 s e janela inferior a 180 s. O selo cobre a republicação tanto após `RECUSA` quanto após `FIM` sem vez. `bin/rc_sem_colher.py:158`, `bin/rc_sem_colher.py:651`, `bin/rc_sem_colher.py:798`, `bin/tests/test_colher_rc.sh:1194`

## Prova, censo, selo, custo e mutante

**Prova da chamada.** `SEM_VAGA` de admissão sai da sondagem de vagas ou da resposta do titular e é gravado antes do GO. Para `LIMITE`, inode, offset e tamanho observado eliminam o prefixo de uma chamada anterior e rejeitam a troca do arquivo. O titular ainda abre o `.out` pelo nome, em append, e o leitor mede o fim quando recebe o RC. Um append de outro escritor no mesmo inode dentro desse intervalo entra na leitura. O laudo `.md` vai para arquivo próprio, mas o stderr do CLI é recopiado e pode fornecer a frase literal antes de o wrapper decidir `LIMITE`. A classificação por essa frase já existia na f2. Ocorrência no host [nao verificado]. `bin/acorda.py:252`, `bin/acorda.py:275`, `bin/acorda.py:301`, `bin/acorda.py:352`, `bin/acorda.py:576`, `bin/acorda.py:590`, `bin/codex_admissao.py:294`, `bin/codex_pergunta.sh:1088`, `bin/codex_pergunta.sh:1099`, `bin/codex_pergunta.sh:1142`, `bin/codex_pergunta.sh:1194`, `x_6_laudo_f2.md:5`

**6. Censo.** Em execução, o parser de `rc_sem_colher.py` lê os dois formatos de reserva e `LANCADO`, `RECUSA`, `FIM` comum e `FIM` manual. `colher_rc.py` usa o mesmo parser. A ACORDA o usa na passagem, no fechamento pelo leitor e na baixa, além de conferir a última quebra de linha. Nos selos, `test_colher_rc.sh` lê eventos e detalhes de fixtures. `test_rc_sem_colher.sh` escreve formatos de fixture e lê o veredito. Em `test_acorda.sh`, os leitores por coluna aceitam o envelope de sete colunas, mas `_rastro` exige quatro campos em `RESERVADO`/`SEM_GO` e cinco em `LANCADO`; rejeita o PID único e o `FIM` manual. Consumidores externos [nao verificado]. `bin/rc_sem_colher.py:356`, `bin/colher_rc.py:113`, `bin/acorda.py:375`, `bin/acorda.py:478`, `bin/acorda.py:553`, `bin/tests/test_colher_rc.sh:474`, `bin/tests/test_colher_rc.sh:1347`, `bin/tests/test_rc_sem_colher.sh:1139`, `bin/tests/test_acorda.sh:162`, `bin/tests/test_acorda.sh:175`, `bin/tests/test_acorda.sh:181`, `bin/tests/test_acorda.sh:207`, `bin/tests/test_acorda.sh:251`, `bin/tests/test_acorda.sh:841`

**7. Selo.** A f3 mantém a garantia da f2 de segurar o par independente enquanto a reserva estiver incerta. O caso 5 agora cobra trilha vazia se a saída falhar antes da reserva e força a falha depois da reserva para continuar exigindo `SEM_GO`, espera antes de 180 s e um único GO depois. A saída por baixa do par independente é coberta em `test_colher_rc.sh`. Retirar o sufixo de `rc=1` mantém a exigência de devolver o recibo e confere com a decisão de rótulo. O dado registra falhas iniciais nos dois selos protegidos e `rc=0` nas últimas linhas. Reexecução nesta verificação [nao verificado]. `bin/tests/test_acorda.sh:373`, `bin/tests/test_acorda.sh:399`, `bin/tests/test_acorda.sh:956`, `bin/tests/test_colher_rc.sh:1243`, `x_2_brief.md:33`, `x_2_brief.md:35`, `x_4_contrato.md:56`, `x_9_red.txt:1`, `x_9_red.txt:18`

**8. Custo por pergunta.** Sobre a leitura integral já existente, o diff acrescenta classificação do legado, parsing do `FIM` manual e indexação da última tentativa aberta de cada par por obra. A consulta pode voltar a percorrer obras com mais de 24 h se tiverem reserva aberta e fazer até duas leituras de `/proc/<pid>/stat` por reserva examinada no diagnóstico. A nova varredura integral da trilha para validar um `FIM`, a leitura do `.out` e a sondagem de `/proc/locks` ficam fora da pergunta ao juiz. Tempo medido [nao verificado]. `bin/rc_sem_colher.py:246`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:407`, `bin/rc_sem_colher.py:487`, `bin/rc_sem_colher.py:1065`, `bin/acorda.py:362`, `bin/acorda.py:377`, `bin/acorda.py:459`

**9. Mutante provável.** Retirar só a checagem do PID do **leitor** na baixa manual. A fixture põe o PID vivo no campo do executor e grava `0 ?` para o leitor. Falta o controle inverso, com executor morto, leitor vivo e lease já solta, que é possível entre o fechamento do descritor e a tomada de `lanca.lock` para gravar `FIM`. Sobrevivência por execução [nao verificado]. `bin/acorda.py:367`, `bin/acorda.py:373`, `bin/acorda.py:485`, `bin/tests/test_colher_rc.sh:1282`

## FILA

1. **Suíte real.** A tradução de `75` remoto em `1` antecede a candidata. O selo com `suite.sh` substituída deixa essa rota sem prova. `bin/suite.sh:390`, `bin/suite.sh:807`, `bin/tests/test_colher_rc.sh:1181`
2. **Origem de `LIMITE`.** A janela de bytes melhorou, mas o stderr compartilhado ainda pode fornecer o marcador literal. `bin/acorda.py:306`, `bin/acorda.py:317`, `bin/codex_pergunta.sh:1142`, `x_6_laudo_f2.md:5`
3. **Cauda incompleta.** O escritor termina a linha ou a manutenção da trilha a recompõe sob `lanca.lock`. Cron, leitor de `FIM` e baixa param até lá, sem teto automático. `bin/acorda.py:373`, `bin/acorda.py:382`, `bin/acorda.py:476`, `bin/acorda.py:544`
4. **Espera já aberta.** O laço repete o filtro a cada 5 s. Só chama o juiz de novo se houver `.rc` com ctime suficiente. Um `FIM` de morte sozinho pode deixar a espera ir até o teto de 300 s. `bin/disjuntor.py:4008`, `bin/disjuntor.py:4019`, `bin/acorda.py:446`
5. **Recusa de recibo novo no mesmo par.** Uma recusa de A em T pode impedir o registro da recusa de B em T+60, pois o limitador de escrita olha só o par. Se a vaga abrir em T+120, B pode lançar 60 s depois da sua própria recusa. O limitador é da base. `bin/acorda.py:576`, `bin/rc_sem_colher.py:663`, `bin/rc_sem_colher.py:803`, `x_6_laudo_f2.md:13`

Os cinco blobs conferem com os destinos do diff fornecido. A identidade Git da árvore no hash pedido e os efeitos no host [nao verificado]. `x_1_diff_f3.patch:2`, `x_9_red.txt:1`

## 17/12 14:30 · sessao c6861121ab10 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: nomear a dona do B3 na porta do TXT e confirmar os destinos de A1 e B7 | onde: app/docs/BACKLOG.md:2185

## 1. Aval e ordem viva

A divergência está no item 3. Ele manda encaminhar os cinco defeitos às donas citadas no laudo, mas a única dona inequívoca entre A1, B1, B3 e B7 é a O317. No B3, o laudo cita uma dona para **limitar a matrícula no cadastro**, uma mudança separada da correção do **POST que aprova antes de validar**. A linha do cadastro também está fechada sem obra. A distinção muda o destino do RED e o cumprimento do `PRONTO`. `x_aval.txt:1` · `x_laudo.md:33` · `x_laudo.md:41` · `app/docs/BACKLOG.md:2185`

- **ORDEM-VIVA-1712-1320.** O novo corte retira a primeira vaga de Codex e de pista reservada à PAR e substitui, para a PAR, o `PRONTO` de estar no ar pelo encerramento sem pouso. Seguem a ordem das demais obras, as dependências reais e os portões de pouso. A vaga volta à primeira obra apta pela ordem vigente. `x_aval.txt:1` · `app/docs/BACKLOG.md:8` · `app/docs/BACKLOG.md:2009` · `.claude/skills/fila-e-dossie/SKILL.md:25` · `.claude/skills/fila-e-dossie/SKILL.md:35`
- **PAR-TXT-O10D-RUNNER-1612-1825.** Cai a prioridade total da PAR. Seguem a catraca `DIVIDA_DIA_DA_BATIDA` só descer, o teto medido e O10-D em vaga de sobra. A reserva da ACORDA já perdeu objeto na ordem das 13:20, que a registra entre as obras que saíram. A permissão para **construir** o runner em cópia e sombra já veio do corte das 13:20. A troca exige novo aval, com a sequência de pouso ESMERIL, PETREA wrapper e depois o restante. `app/docs/BACKLOG.md:3366` · `app/docs/BACKLOG.md:2009` · `app/docs/CORTES.md:684` · `x_aval.txt:1`
- **PAR-RECORTE-B-V2-1712-1050.** Segue a guarda de `f7b7d8cc0` e o tratamento das dependências pela fatia efetiva. Caem o recomeço da 1/7 depois da 7/7 e a concentração dos cinco defeitos na PAR. O passivo continua proibido neste aval. B1 antes de qualquer aplicação é pré-requisito para um ato futuro, cujo aval segue exigível. `app/docs/PROMPTS.md:3958` · `app/docs/BACKLOG.md:2164` · `app/docs/BACKLOG.md:3337` · `CLAUDE.md:189` · `x_aval.txt:1`
- **Lei e prova.** A sonda de leitura e o RED pela porta real cabem no rito. A medida usa as batidas apuráveis **antes do pareamento** da 11, cobre os quatro recortes do aval e apura HE, noturno e DSR por colaborador e jornada, com positivos e negativos em separado. Com diferença, volta ao chat para decidir o apurador isolado. Com zero, os casos vão à bateria v3 e à lista mensal do DP. A medida encerra uma entrega de leitura, enquanto a certificação de cálculo segue pela bateria. A lei de 23/11 e a regra da troca de vínculo continuam vigentes. A abertura de B8 como obra própria passa pela `ENTRADA-DE-OBRA` e pelo dossiê antes de construtor. Exposição de B8 e resultado da medida [nao verificado]. `x_aval.txt:1` · `CLAUDE.md:165` · `CLAUDE.md:233` · `.claude/skills/fila-e-dossie/SKILL.md:32` · `app/docs/CORTES.md:654` · `app/docs/LEIS.md:155` · `app/docs/LEIS.md:159`

## 2. Donas dos cinco defeitos

| Caso | O que o laudo cita e o que consta na cópia |
|---|---|
| **A1** | Cita `BACKLOG.md:1549` ao falar de admissão dos mesmos PKs e põe a prova na volta 22. Dona nominal ausente. A referência literal cai na O68 nesta cópia. A **O69 — VÍNCULO-DO-DIA**, que trata de dobra por sobreposição e está fechada, é a correspondência temática a confirmar. `x_laudo.md:11` · `app/docs/BACKLOG.md:1549` · `app/docs/BACKLOG.md:1551` |
| **B1** | **O317 — O306-PASSIVO-ENTRA-PELA-PORTA**, expressamente nomeada. A referência `:1806` do laudo corresponde à obra que está na linha `:1808` da cópia. `x_laudo.md:33` · `app/docs/BACKLOG.md:1808` |
| **B3** | Cita `BACKLOG.md:2176` para a mudança **separada** de cadastro. A linha correspondente é **CDV-CODIGO-11-DIGITOS**, fechada sem obra. Dona do defeito de aprovação antes da validação ausente no laudo. `x_laudo.md:41` · `app/docs/BACKLOG.md:2185` |
| **B7** | Cita `BACKLOG.md:2147` e `:2432` como referências da finalidade já avalizada. Dona nominal ausente no laudo. **PAUTA-09-TERCEIRO-LADO** é a linha viva que identifica B7 expressamente e ainda remete a cura à 7/7. É o destino a confirmar no encerramento. `x_laudo.md:53` · `app/docs/BACKLOG.md:2151` · `app/docs/BACKLOG.md:2438` · `app/docs/BACKLOG.md:3343` |
| **B8** | Sem dona citada. Já existe a **mesma classe geral** de perda de atualização por `save()` integral de instância antiga em **LOST-UPDATE-AUSENCIA**. **PREVISTO-ZERADO-SEM-GUARDA** também registra `save()` integral na aprovação do mensal. As duas linhas tratam de outros caminhos. A corrida específica em que o recálculo apaga a aprovação está sem linha própria identificada. `x_laudo.md:55` · `x_laudo.md:57` · `app/docs/BACKLOG.md:1532` · `app/docs/BACKLOG.md:2671` |

## 3. Fatias que encerram

| Numeração do aval | Numeração viva | Fatia |
|---|---|---|
| 2/6 | 2/7 | Partido e Comercial. `app/docs/BACKLOG.md:3338` |
| 3/6 | 3/7 | TXT. `app/docs/BACKLOG.md:3340` |
| 4/6 | 4/7 | Grade, ata e espelho. `app/docs/BACKLOG.md:3341` |
| 5/6 | 5/7 | Retrato e PDF. `app/docs/BACKLOG.md:3342` |
| 6/6 | 6/7 | Dobra legada, já registrada como fechada pela medida. `app/docs/BACKLOG.md:3339` |

**A 7/7 encerra junto**, por efeito dos itens 1 e 3. Ela foi aberta para curar os cinco casos e perdeu esse escopo com a transferência. A 1/7 encerra como candidata sem pouso. HE por jornada, lei de 23/11 e noturno ficam no encaminhamento condicionado à medida. O `PRONTO` exige o `PROXIMO` com `encerrada sem pouso`, as cinco linhas de destino no BACKLOG e a entrega da medida. `x_aval.txt:1` · `app/docs/BACKLOG.md:2164` · `app/docs/BACKLOG.md:3337`

## 4. Existência no código e porta real do RED

Os cinco caminhos são alcançáveis no código da cópia. A execução dos REDs, a incidência em produção e o SHA da `main` remota ficam [nao verificado].

| Caso | Caminho conferido e RED pela porta real |
|---|---|
| **A1** | **POST `/ponto/fechamento/recalcular/`**. Com dois vínculos sobrepostos e ambas as fatias sem dia atribuído por célula, cada fatia usa a faixa inteira, admite as mesmas batidas e concatena os períodos no resultado que alimenta a lavra. O RED usa um par de 240 min que ambas as fatias apuram e exige um único crédito de 240 min no mensal e na diária. `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:330` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:429` · `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1426` |
| **B1** | **`materializar_passivo_validado --apply`**, em banco de teste, com complemento avulso validado, mensal aberto em competência entregue fora da GUARDA e plantio real admitido. A batida agenda recálculo pós-commit. O mesmo ato chama a REGEN, que recalcula dentro da transação. O RED observa o commit e exige **uma lavra** para a mesma pessoa e competência. `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/materializacao.py:1703` · `app/ponto/janelas.py:102` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` |
| **B3** | **POST `/folha/exportar/gerar/`**, com a porta de emissão liberada, rubrica emitível e matrícula de 11 dígitos. O cadastro aceita dígitos sem limitar a dez, `zfill(10)` preserva o excedente, a view aprova e audita antes de montar e recusar a linha de 44 caracteres. O RED exige que a recusa preserve status, carimbos e trilha de aprovação do lote. `app/folha/urls.py:21` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:35` · `app/folha/export.py:273` · `app/folha/views.py:136` · `app/folha/views.py:221` · `app/folha/views.py:244` |
| **B7** | **`pauta_pago_x_devido_exportada` em dry**, com competência 09 entregue e guardada e um devido de referência diferente do pago. A chamada usa `somente_leitura=True` e deixa `calcular_devido=False`. A GUARDA devolve o próprio gravado e o comando cai em `sem_movimento`. O RED exige a diferença no plano da Pauta e o hash do gravado intacto. A prova do devido pela regra nova inclui conferir a régua usada pela fábrica. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:65` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` · `app/ponto/services/fechamento.py:631` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:946` |
| **B8** | **Dois POSTs reais**, `/ponto/fechamento/recalcular/` e `/ponto/fechamento/aprovar-colaborador/`, com transações distintas em banco de teste. Intercalar a leitura do mensal aberto no recálculo, o commit da aprovação e o `save()` integral da instância antiga. O modelo veta `aprovado → aprovado`, deixando passar a instância antiga como `aberto`. O RED exige cifras novas **e** aprovação preservada. Nesta cópia, a aprovação individual lê por `get_object_or_404` e chama `aprovar` com a mesma instância, sem a releitura sob trava descrita no laudo. `app/ponto/urls.py:31` · `app/ponto/urls.py:33` · `app/ponto/views.py:1493` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:502` · `x_laudo.md:55` |

## 5. Obras com espera pela PAR no BACKLOG

Com o encerramento, sai a espera pela **vaga ou pelos arquivos em disputa**. Quando a linha exige um resultado que viria do pouso, esse resultado precisa ser conferido na main ou reapontado para a obra que o entregará. O encerramento sem pouso por si só deixa esse requisito em aberto. `x_aval.txt:1` · `app/docs/PROMPTS.md:3958` · `.claude/skills/fila-e-dossie/SKILL.md:35`

| Obra | Efeito do encerramento |
|---|---|
| **RC1-4-TOLERANCIA-58** | Sai a disputa pela raia do motor e calculador. Seguem o DIFF da 11 e o `!` do motor. `app/docs/BACKLOG.md:801` · `CLAUDE.md:189` |
| **RC1-6-EXPORT-FILTRO-NO-JUIZ** | Sai a disputa por `folha/export.py` e `folha/views.py`. A linha ainda exige TXT idêntico e 09/10 intactas. `app/docs/BACKLOG.md:803` |
| **GESTAO-HE-FATIA-2-LOTE-E-LIMITE** | Cai a trava PAR. Persiste a ordem de esperar a troca da S5b antes de construir. `app/docs/BACKLOG.md:1445` |
| **PREVISTO-ZERADO-SEM-GUARDA** | A referência à 7/7 precisa apontar para os escritores e defeitos efetivamente transferidos. Seguem DESLIGADO e FOLHA-ONLINE. `app/docs/BACKLOG.md:1532` |
| **TOLERANCIA-SEM-LEITOR** | Dia julgado e pontas publicadas precisam de prova na main ou de nova dependência. A valoração da pausa segue ligada a INTERVALO. A linha de preparação também precisa abandonar a espera pelo pouso da PAR. `app/docs/BACKLOG.md:1845` · `app/docs/BACKLOG.md:3367` |
| **EC141-JORNADA-42H-1012-1110** | Sai a espera pelo pouso da PAR. Seguem INTERVALO e as condições próprias de motor e exportação. `app/docs/BACKLOG.md:2009` · `app/docs/BACKLOG.md:2010` |
| **V3-AUTORIDADE2-DIVERGE** | Sai a espera nominal. A divergência entre as autoridades precisa ser conferida na main antes do encaminhamento. `app/docs/BACKLOG.md:2077` |
| **MOTOR-LE-O-TURNO / MOTOR-LE-O-TURNO-DIA-DO-PAR** | O plano da fatia seguinte e a cura de `_vespera` precisam de conferência na main, pois a linha previa verificá-la no pouso da PAR. `app/docs/BACKLOG.md:2537` · `app/docs/BACKLOG.md:2131` |
| **INTERMITENTE-MARCO-19H-PERDE-30MIN** | Sai a espera pelo pouso da PAR. O encaminhamento continua em LEIS-2711-1610 / S6-DOBRA. `app/docs/BACKLOG.md:2165` |
| **A-TELA-PARTE-2** | Sai a trava PAR registrada. A obra segue pela fila com o próprio escopo de juiz único para `Em aberto`. `app/docs/BACKLOG.md:2171` |
| **COMPETENCIA-PAGA-UM-JUIZ** | Sai a espera pela PAR nos arquivos compartilhados. Segue a dependência da FOLHA. `app/docs/BACKLOG.md:2530` |
| **FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO** | A construção já podia andar na main. A referência à 7/7 era para o passivo, que segue proibido neste aval e tem B1 como pré-requisito futuro. `app/docs/BACKLOG.md:2617` · `x_aval.txt:1` |
| **INTERVALO-PRE-ASSINALADO-CONTRATO** | A trava escrita é de resultado da 1/7. Reavaliar na main o gabarito `540/0/540`, o `!` do motor e o DIFF da 11 antes de considerar a construção apta. `app/docs/BACKLOG.md:2900` |
| **APOSENTA-ORACULO / SDF-CADASTRO / CODEX-UPDATE** | As linhas ainda nomeiam o comboio antigo. Retira-se a espera pelo pouso da PAR. Seguem INTERVALO e, nas duas primeiras, TOLERANCIA, conforme as respectivas linhas. `app/docs/BACKLOG.md:2902` · `app/docs/BACKLOG.md:2903` · `app/docs/BACKLOG.md:2944` |
| **BUG-ORFAO-COM-PAR** | Sai a trava PAR. Segue DESLIGADO. `app/docs/BACKLOG.md:3423` |
| **JUSTIFICATIVA-K2-MOTOR-X-ATA** | Sai a trava PAR. Segue o `!` de motor. `app/docs/BACKLOG.md:3445` |

## 17/12 14:29 · sessao a0293b3fa188 · - · - · origem=Ronald (tmux)

- DSR da main vem de `ResultadoMes.horas_reflexo_dsr × 60`, somado por fatia. O motor usa `HE50 + HE100 − HE100_feriado` dos períodos normais e multiplica pelo número de repousos dividido pelos dias trabalhados. A semana perde o DSR quando falta um dia obrigatório sem justificativa. A folga trabalhada fica fora dessa base. `app/ponto/motor_calculo_v2.py:2865-2949` · `app/ponto/services/fechamento.py:122` · `app/ponto/services/fechamento.py:434`
- A atribuição exata por jornada pode observar as adições reais com `sys.settrace` nas linhas 2944 e 3793. Em `MotorComercial`, descartar a adição da classe base, pois o override zera e recompõe. `MotorTurnoPartido` conserva o DSR calculado pela base antes de substituir a HE dos períodos. Ratear pela HE final perde essa diferença. Validar a soma das parcelas contra o agregado real. `app/ponto/motor_calculo_v2.py:2944` · `app/ponto/motor_calculo_v2.py:3220` · `app/ponto/motor_calculo_v2.py:3243` · `app/ponto/motor_calculo_v2.py:3481` · `app/ponto/motor_calculo_v2.py:3755-3795`
- Para uma medida marginal, rotular a base comum de presença, justificativas, repousos e fatias. Caso a lei altere esses dados, a recomposição exige a semana inteira. O reflexo efetivamente calculado no Domínio fica [nao verificado]. `app/docs/LEIS.md:119` · `app/folha/export.py:468-474`
- `autoridade_do_periodo` usa o motor real por fatia e fornece períodos, contexto da FT e calendário. O fallback sem vínculo diverge do escritor. A promoção da FT de feriado exige `particionar_ft` e `dobra_da_folga_feriado` para obter HE100 e noturno finais de cada período. `app/ponto/services/espelho.py:1216-1247` · `app/ponto/services/fechamento.py:1188-1215` · `app/ponto/services/dia_pago.py:139`
- Validar `('leitor', 'sombra', 'juliani', 'on')`, usar savepoint por caso e registrar tentativas bloqueadas mesmo quando a função as engole. O envelope operacional registra trilha própria. A derivação anterior da frota levou 117 s. A expectativa de 2–5 min para esta sonda fica [nao verificado]. `bin/sonda_leitura.sh:42-45` · `bin/sonda_leitura.sh:237-250` · `app/ponto/services/fechamento.py:1978`

## 17/12 14:28 · sessao 27ebd72b71a3 · - · - · origem=Ronald (tmux)

A main em memória pode ser lida por `autoridade_do_periodo` e `periodos_do_resultado`. Os períodos registram pontas cruas, dia da jornada, HE 50/100 e noturno legal. O vínculo com batidas exige correspondência unívoca pelo instante. Períodos repetidos por fatia permanecem na leitura. `app/ponto/services/espelho.py:1021` · `app/ponto/services/espelho.py:1214` · `app/ponto/calculador/nucleo.py:367` · `app/ponto/motor_calculo_v2.py:208` · `app/ponto/services/fechamento.py:425`

O DSR da main sai como reflexo semanal agregado sobre HE 50/100, excluída a dobra de feriado. A contribuição por jornada pode ser reconstruída na fatia única se reconciliar com o agregado real. O reflexo no Domínio depende da folha. `app/ponto/motor_calculo_v2.py:2859` · `app/ponto/motor_calculo_v2.py:3751` · `app/folha/export.py:467`

O anexo fixa V2 para a medida. A cópia também registra V3, que retirou o teto como corte e o cadastro de maior jornada. Convém identificar V2 na saída para que os resultados sejam interpretados no recorte solicitado. `x_4_lei_2311.txt:1` · `app/docs/PROMPTS.md:2829`

## 17/12 14:28 · sessao a42fba8da617 · - · - · origem=Ronald (tmux)

- `regua_para` seleciona vínculo e regime. Para empresa CCT, `_aplicacao_vigente` distingue convenção válida, empate e falta de aplicação. Empate, ausência de convenção ou regime vazio devem sair como `NAO MEDIDO` na simulação. `app/core/regua_cct.py:231` · `app/core/regua_cct.py:297`
- O previsto líquido vem de `minutos_previstos_do_dia`. Os marcos vêm do vínculo e da célula vigente. Para o limite geométrico provisório, o teto atual mede a amplitude dos marcos mais 240 minutos. Afastamento de 180 minutos em ambas as pontas e vão de 660 minutos são condições distintas. `app/escala/utils.py:2391` · `app/escala/models.py:1237` · `app/ponto/turnos.py:73` · `app/docs/CORTES.md:654`
- O noturno soma as interseções entre os blocos efetivamente trabalhados e 22h–05h, mais a prorrogação quando habilitada. O fator é `60/52,5` ou `1` quando a CCT afasta a hora reduzida no 12x36. O adicional percentual deve aparecer como parâmetro, pois a unidade medida é minutos. `app/ponto/motor_calculo_v2.py:82` · `app/core/regua_cct.py:153` · `app/core/regua_cct.py:469`
- O HE comum usa excedente após limite previsto e tolerância, com até 120 minutos a 50% e restante a 100%. A regra CCT de minutos legais e limite de 480 é consumida apenas pela família turno partido na main. Decisão vigente, HE declarada e configuração de janela têm de entrar na classificação. Compensação declarada exige acordo escrito. `app/ponto/motor_calculo_v2.py:1825` · `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/motor_calculo_v2.py:3701` · `app/core/regua_cct.py:91` · `app/core/models.py:65`
- O reflexo de DSR publicado pelo motor usa uma base semanal, exclui HE100 de feriado, e depende de presença, dias previstos e justificativas. Atribuir parte desse reflexo a uma jornada é uma convenção da sonda e requer reconciliação com o agregado real. `app/ponto/motor_calculo_v2.py:2885` · `app/ponto/motor_calculo_v2.py:2923` · `app/ponto/motor_calculo_v2.py:3772`
- O wrapper indicado pelo usuário aprovisiona permissões, gera temporário e grava trilha. O roteiro pode validar `leitor` / `sombra` / `juliani` / `READ ONLY` e preservar a leitura estrita no seu próprio escopo. `bin/sonda_leitura.sh:28` · `bin/sonda_leitura.sh:216` · `bin/sonda_leitura.sh:225` · `bin/sonda_leitura.sh:246`

## 17/12 14:24 · sessao b1f85620fb77 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: medir fichas com vínculo diferente do carimbo da célula | onde: app/docs/BACKLOG.md:1953

Percorri o anexo vivo de **CELULA-DE-ESTADO-TEM-FORMA** a **BO-[nome]-0511-CENSO**, linhas **1823–2091** do BACKLOG da cópia, pulando as linhas já julgadas pela 1712ac. O bloco na cópia continua até a linha 2965. A ordem viva depois da última linha fornecida e a identidade Git da cópia com o hash informado ficam [nao verificado]. `x_lista_1712ac.md:3` · `app/docs/BACKLOG.md:1823,2091,2965`

O placar registrado é **19/20**. POS-20 mantém as condições do corte, com exceção para bug provado em produção e para quebra de contrato ou fio morto novo com prova numérica. A moratória geral de instrumento caiu. A L-105 ainda exige pouso próprio de instrumento. B3 armado barra o merge de mão única. O estado individual de B3 que o material não declara fica [nao verificado]. `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/CORTES.md:530` · `app/docs/RELATO.md:4498` · `app/docs/LEIS.md:133,140` · `bin/disjuntor.py:2464–2506`

### Primeiras linhas, na ordem

| Linha | Julgamento |
|---|---|
| **1823 · CELULA-DE-ESTADO-TEM-FORMA** | Fechada na conciliação. A cauda antiga descreve um selo de forma e deixa o desenho da coluna de estado para corte próprio. Os números são de linhas de tabela. `app/docs/BACKLOG.md:1823` |
| **1824 · CONTROLE-SEM-PLANTIO** | O comando ainda tem `--ensaiar` e `--apply`, sem modo de controle. É instrumento ligado ao ensaio do O317, com `passivo_validado.py` em voo. O `!` histórico é do **apply**. O DIFF citado mede 17 colaboradores perdendo e 8 ganhando; a parcela devida só à relavra e os dias [nao verificado]. `app/docs/BACKLOG.md:1824` · `app/chamados/management/commands/materializar_passivo_validado.py:50–68` · `x_arquivos_em_voo.md:115,202` |
| **1825 · BO-CARTAO-ESTRELA-X-REALIZADO** | Complemento da R4/O256. A foto histórica dá **2 colaboradores e 3 datas**, com RED em col1128 de 29/08. O censo da classe e o dono L-099 ainda faltam. O braço da régua e da invalidação cruza a FOLHA-ONLINE. O `!` citado para emp3 trata do apply do O317. `app/docs/BACKLOG.md:1825` · `app/docs/LEIS.md:124` · `x_arquivos_em_voo.md:119–127,153–157` |
| **1826 · GRAVADO-NAO-CARIMBA-A-REGUA** | A cópia carimba por dia. O leitor de causa consulta `DiaPago`, e o `FechamentoMensal` segue sem carimbo próprio. A linha mede **17 de 17 colaboradores sem linhas de dia** nas respectivas competências; dias afetados [nao verificado]. Espera censo fechado e ESPELHO-VERDADE. A cura cruza `models.py` e `fechamento.py` da FOLHA-ONLINE. `app/docs/BACKLOG.md:1826` · `app/ponto/models.py:403–474` · `app/folha/porta_export.py:286–292` · `x_arquivos_em_voo.md:149,157` |
| **1827 · CADASTRO-DE-CCT-SEM-CARTORIO** | A trilha de criar, ativar e desativar já está na porta. O saldo espera o corte **invalidar a lavra ou só avisar**, e a porta está em voo. A medida histórica é **396 colaboradores sob uma régua e 28 sob outra** na comp. 10; dias [nao verificado]. Aviso na origem é a opção que aguarda o corte. `app/docs/BACKLOG.md:1827` · `app/core/services/aplicacao_convencao.py:89,123–156` · `x_arquivos_em_voo.md:125` |
| **1828 · DECIMO-LEITOR-A-PRACA** | **Já faz.** `regua_para` busca o vínculo da data de referência. A linha histórica mede **38/594 colaboradores e 0 mudanças de sindicato**. O código registra a medida posterior de **135 dias-colab** com praça diferente antes da cura. `app/docs/BACKLOG.md:1828` · `app/core/regua_cct.py:321–329` |
| **1829–1831 · PROTEGE / REGUA-COMPLEMENTO / BO-CARTAO-COMPLEMENTO** | **PROTEGE** pede `!` para mover células de leis existentes e tem pouso próprio; o parser ainda pula células vazias. **REGUA-COMPLEMENTO** foi absorvida. **BO-CARTAO-COMPLEMENTO** mantém o RED de col1128, depende da medida causal da 09 × 10 e segue na obra dona do cartão. `app/docs/BACKLOG.md:1829–1831` · `bin/tests/test_lei_protege_sitio.sh:58–92` |
| **1832 · ESCREVER-CORTA-PAUTA-EM-SILENCIO** | **Defeito confirmado.** `escrever` ainda grava `texto[:500]`. A linha registra **22 chamadores**, texto real de **561 caracteres** e pior caso de **1.647**. Colaboradores, dias e pautas vivas no teto [nao verificado]. A obra exige o **censo fechado dos chamadores**. Cabe validação no ponto de escrita para expor o erro; preservar todo o conteúdo das emissões automáticas também exige conferir como cada chamador trata a recusa ou empacota o texto. `app/docs/BACKLOG.md:1832` · `app/pautas/services.py:126–173,176–208` |
| **1833 · PAUTA-DIA-EM-ABERTO-USA-O-PACKER** | O empacotador comum existe e o comando ainda usa o laço próprio. A hipótese de uma **filha** individual maior que 500 não se sustenta para as entradas previstas pelo produtor: nome e posto têm até 200 caracteres cada, e o restante vem de índice, número de dias e rótulos fixos. A cabeça tem corte próprio na linha 43. Perda em produção e colaboradores/dias afetados [nao verificado]. `app/docs/BACKLOG.md:1833` · `app/pautas/management/commands/pauta_dia_em_aberto.py:26–61` · `app/ponto/services/dias_em_aberto.py:34–51,68–74,120–144` · `app/colaboradores/models.py:219–220,320` |
| **1834–1837 · IMPORT TARDIO / PREMIG / CARIMBO DA 09 / REVERSÃO DA 10** | **IMPORT TARDIO** é instrumento; a linha comprova um incidente e um contorno manual. **PREMIG** pede `!` para apagar. **CARIMBO DA 09** mede **25 linhas `DiaPago`**, com dono pendente pela L-099 e competência paga. **REVERSÃO DA 10** é instrumento antes do apply; os restauradores ainda importam `CAMPOS`, e o escritor grava os quatro campos apontados. O comando que fornece `CAMPOS` está em voo. `app/docs/BACKLOG.md:1834–1837` · `bin/restore_relavratura_10_2026.py:29–34` · `bin/restore_o263_comp10.py:21–27` · `app/ponto/services/fechamento.py:1313–1369` · `x_arquivos_em_voo.md:141` |
| **1838 · APLICACAO-CONVENCAO-SEM-VIGENCIA** | Espera a vez da raia CCT e o pouso da RÉGUA-DO-PERÍODO. `AplicacaoConvencao` e sua porta estão em voo. A vigência da linha segue ausente; a seleção confere a vigência do sindicato. Validação pode recusar cadastro ambíguo, mas a consulta histórica precisa da vigência da própria aplicação. Dias afetados [nao verificado]. `app/docs/BACKLOG.md:1838` · `app/core/models.py:119–164` · `app/core/regua_cct.py:231–274` · `x_arquivos_em_voo.md:122,125` |
| **1839–1841 · APLICAÇÃO ATIVA / COL30 / ABRANGÊNCIA** | **APLICAÇÃO ATIVA:** o cálculo retorna o piso para empresa sem regime CCT antes de consultar a aplicação. O dado traz **1 → 0** linhas; cabe validação ou aviso de cadastro, e a porta está em voo. **COL30:** **1 colaborador**, dias e causa da exclusão [nao verificado]; investigar antes de relavrar, com export e lista `fora` em voo. **ABRANGÊNCIA:** a triagem mais nova manda cadastro/lista ao DP e registra **271/560 ativos** no recorte da hora de 60 min; dias e enquadramento dos instrumentos ainda pendentes [nao verificado]. `app/docs/BACKLOG.md:1839–1841` · `app/core/regua_cct.py:349–366` · `app/folha/fora_da_folha.py:147–151,190–199` · `x_arquivos_em_voo.md:24–25,125,137` |
| **1842–1849 · NOTURNO / TOLERÂNCIA / PRONTIDÃO / FURO** | **PERCENTUAL:** campo rotulado sem efeito; ligar exige DIFF e aval, e o cadastro está em voo. **JANELA:** `!` no motor inviolável. **EXCEDENTE**, **INTERVALO MÍNIMO** e **TETO 12×36** têm baixa. **TOLERÂNCIA** espera PAR e INTERVALO. **PRONTIDÃO** precisa da regra cadastrável; **3 bombeiros** é o universo nomeado, com dias e incidência da cláusula [nao verificado]. **FURO `False`** persiste quando a lista foi consultada e omite o dia ainda em curso; `dia_pago.py`, `fechamento.py` e `models.py` estão em voo. `app/docs/BACKLOG.md:1842–1849` · `app/core/regua_cct.py:57–78` · `app/ponto/motor_calculo_v2.py:44–45` · `app/ponto/services/fechamento.py:473–500` · `app/ponto/services/dia_pago.py:378` · `x_arquivos_em_voo.md:127,149,154,157` |
| **1850–1857 · SUPRA / LAPIDE / CENSO CCT / O325** | **TRES-GRAFIAS**, **O323**, **O324** e **O326** têm baixa. **SUPRA** é ponteiro para O258/C1, com `supra_juiz.py` em voo. **LAPIDE** acompanha o marco do O197 pela L-106. **CENSO CCT** é leitura para DP/Jurídico, condicionada aos instrumentos. **O325** mede **601/607 fechamentos** vencidos na 09; dias [nao verificado]. A invalidação ainda zera `derivado_em`; a cura cruza o escritor em voo e tocar a 09 exige `!`. `app/docs/BACKLOG.md:1850–1857,1874` · `app/docs/LEIS.md:134` · `app/ponto/services/fechamento.py:1963,2007` · `x_arquivos_em_voo.md:27,157,206` |
| **1858–1866 · ORÁCULO / RETIFICAÇÃO** | **O327** tem a trava de lei registrada para ancoramento e mede **107/608 colaboradores** recusados no ensaio da 10; o recorte **C11-93** fechou por medida própria. **V3-BATERIA** vem depois da O261 e os dimensionamentos pendem de lei. **RETIFICAÇÃO** mede **109 dias-colab/26 colaboradores** de estrutura: a **8069** vem primeiro, mas a porta de export em comum está em voo; a **243** tem corte próprio. **BO-HE**, **SEM-CELULA**, **BREAKER**, **PLACAR-R6** e **JUIZ-CLASSIFICAR-POSICAO** têm baixa. `app/docs/BACKLOG.md:1858–1866` · `x_arquivos_em_voo.md:137–139,201` |
| **1867–1872 · ORIGEM S84 / ÓRFÃS / FALTA EM FOLGA** | **S84 já faz:** o rótulo consta de `ORIGEM_CHOICES`. A medida anterior foi **1.019 batidas/177 colaboradores**; dias [nao verificado]. **ITEM-4 já faz:** o reconciliador consulta a lâmpada do marco. **FALTA-EM-FOLGA:** o cartório já deriva o veredito para cobertura integral ou dia sem trabalho. Das **2.525 folgas em 40 colaboradores** do dado histórico, a interseção atual com falta aprovada fica [nao verificado]; eventual cura no cartório cruza a FOLHA-ONLINE. **ITEM-3**, **REJULGAR-4** e **CENSO-DAS-DUAS-CASAS** têm baixa. `app/docs/BACKLOG.md:1867–1872` · `app/ponto/models.py:17–24` · `app/chamados/reconciliador.py:1263–1296` · `app/ponto/services/cartorio.py:1452–1517` · `x_arquivos_em_voo.md:153` |

### Demais linhas abertas do anexo

| Trecho | Julgamento |
|---|---|
| **1873–1886 · CASAS / TERMÔMETRO** | **E1, C1, PERGUNTA-RESPONDIDA, E2, E3, PAR-RELÂMPAGO, REABRIR** e **FECHADOR** têm baixa. **C2** já tem vigia; o fechamento do legado depende da prova de inclusão na lista. **C3** tem 4/7 no ar no registro histórico, e a cópia já julga órfãs pela lâmpada; o saldo do termômetro pede censo dos leitores. **E4** separa os escritores, que esperam `!`, dos leitores; o censo da pergunta 2 já zerou na cópia documentada. **E5** já aparece declarada no código. **TERMÔMETRO-VIRA-LISTA** já lê o escore no Cadastro x Realidade. **REABRIR-PREMISSA-DO-MARCO** fechou por medida sem defeito. `app/docs/BACKLOG.md:1873–1886` · `app/ponto/management/commands/detectar_vinculo_divergente.py:8–23` · `app/chamados/reconciliador.py:1263–1296` · `app/docs/RELATO.md:13370` · `app/core/regua_cct.py:321–328` · `app/escala/services/cadastro_realidade.py:88` |
| **1887–1904 · CONTADOR / BUILDER / RETRATADOR / FLAP** | **CONTADOR** já tem leitor no placar. **BUILDER** já filtra por posto e agrupa o PDF. **O249** descreve o escritor retirado: a cópia lavra sinal para a lista do admin; a reprodução dos **2 colaboradores/2 dias** no fluxo novo fica [nao verificado]. **ADMIN-RESOLVE-FLAP** aponta para a cura de trilha do CONTRATO-19; `_gravar_estado` está em arquivo em voo. As linhas restantes do trecho têm baixa, medida encerrada ou são ponteiros da raia. `app/docs/BACKLOG.md:1887–1904` · `bin/placar_code.sh:202–210` · `app/relatorios/views.py:1409–1422,1490–1515` · `app/ponto/management/commands/detectar_par_relampago.py:126–130` · `app/chamados/models.py:214,337` · `x_arquivos_em_voo.md:54,107` |
| **1905–1928 · ORÁCULO / EVENTOS / DIA** | **ORÁCULO-SÓ-FOLGA** ainda pede medida do defeito; **79** é universo residual. **LOTE-VAZA** mede **1 colaborador/1 dia** no DIFF antigo; a causa falta e `fechamento.py` está em voo. **RELÂMPAGO-DURAÇÃO** pede medida de cron. **CONTRATO-20-DOIS-EVENTOS** tem saída parcial registrada; saldo atual [nao verificado]. **EMISSOR** cruza `detectar_ausencias.py`; **PAR-COMPLETO**, `turnos.py`; **O122** está em construção. **ESMERIL-7** vai aos marcos das famílias pela L-111. **C2-OS-19** vai ao DP (**6 chamados/6 pessoas**). **SELFIE-RETRO** já produz `ultima_batida` e o upload consulta `batida_origem`. **C5** pede remedição e dono L-099; **27 dias/18 colaboradores** são históricos. **DIA-CHAO-S148** cruza `registro_batida.py` e pede volume. **SELO-RELATO** já tinha construtor e espera o portão de selos de host. As demais linhas do trecho têm baixa ou saída simples. `app/docs/BACKLOG.md:1905–1928` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:98` · `app/api/foto_recebida.py:39–45` · `app/docs/RELATO.md:1034` · `x_arquivos_em_voo.md:5,79,151,157,205,230–235` |
| **1929–1955 · ATA / ESMERIL / FICHA** | **ATA-X-TURNO-PAUSA** tem **122 dias-colab/40 colaboradores históricos**, mas a retomada exige refazer a prova por competência, incluindo a 09, e resolver duas falhas de suíte. **ESMERIL-V2** espera 20/20 e disparo explícito. **DESCARTADAS-SEM-LEITOR** tem função, mas a falta é de projeção do contador; volume [nao verificado]. **VÍNCULO-DE-HOJE-FORA-DO-CENSO** pede medida por leitor e cruza `espelho.py` e `regen_exportada.py`. **SELO-IMPORT-TARDIO-INSTAVEL** tem dois incidentes; causa e reprodução [nao verificado]. **EMPRESA-ID-ISDIGIT já faz**, com teste ASCII e decimal. **FICHA** omite a célula ao alimentar o juiz; requer medir a diferença e preservar o orçamento do modal. Validação ou aviso na origem não fornece o vínculo que a ficha deve mostrar. **CATRACA** tem selo pousado, com o saldo de dinheiro na E4. As outras linhas do trecho têm baixa, inclusive os itens R1, o retrato de HE e o subtipo de folga que foi para cadastro. `app/docs/BACKLOG.md:1929–1955` · `app/api/hora_do_aparelho.py:156` · `app/relatorios/views.py:1592` · `app/colaboradores/services/ficha.py:121–129,224–239` · `app/escala/alimentacao.py:240–298` · `app/core/tests/test_selo_performance.py:407` · `x_arquivos_em_voo.md:164,204` |
| **1956–1978 · LASTRO / INSTRUMENTOS / CCT / FASE** | **DOIS-DESTINOS** tem ordem de espera, **2 colaboradores** no smoke e `regua_defesa.py` em voo. **BUG-LASTRO** e **CLASSE-2** foram absorvidas por REABRIR. **SETE-CRONS** segue pelos eventos e vigias já registrados; o saldo isolado [nao verificado]. **LASTRO-DEGRAU-2** espera o juiz do par e cruza `lastro.py`. **GERAR-DIAGRAMA** ainda chama `saas_core`; é instrumento com saída simples pela mensagem do selo, e alcance em colaboradores/dias [nao verificado]. **DEPLOY-AGENDADO** já converte em base dez. **R1-ESTRUTURA-91** ainda pede a medida do defeito. **CARIMBO-DA-CONVENÇÃO** já aparece na tela e no PDF por fatia. **RÉGUA-VOLTA** mede parâmetros iguais no ensaio e cruza a porta em voo. **V-FASE-PENDENTE-912** espera O141/L-118; **DONO-DEPENDE-DA-JANELA** tem corte aplicado no leitor as-of; **MIUDOS** segue registrado sem contagem; **LAVRA-TODAS-AS-COMPS** pede medida de custo. **HOLERITE** já pousou e espera o clique. **AUDIT** é insumo de leitura. As demais baixas constam nas próprias linhas. `app/docs/BACKLOG.md:1956–1978` · `app/config/crons.py:2181–2209` · `bin/gerar_diagrama.py:9–15` · `bin/deploy_agendado.sh:90–92` · `app/ponto/services/espelho.py:985–1004,1384` · `app/relatorios/pdf_espelho.py:415` · `app/escala/services/fase_12x36.py:117–166` · `x_arquivos_em_voo.md:77,125,169` |
| **1979–2053 · ORDENS / ACOMPANHAMENTOS / INSTRUMENTOS** | **F3-RECORTE** publicou a medida A; a cauda B espera MODO-COMUM. As ordens históricas foram sucedidas pela **1712-1320**, que governa o topo e devolve a vaga ao bloco. **EC141** espera PAR+INTERVALO e compartilha o motor. **ACORDA-DESPACHA** espera o CUSTO e cruza o wrapper em voo. **RAZÃO-DESENHO-A** e **ACORDA-V5-RESTO** estão sem vez por corte. **B3-ARMADAS** é leitura. As duas **FERIADO** fecham com zero; **DESLIGADO-REVERSÃO** só abre se houver apply do passivo. **ISOLAMENTO** e **WRAPPER-ABRIDOR** são trabalhos de instrumento, com alcance e prova atual [nao verificado], na área do wrapper em voo. **OS6-VOLTA-SMOKE** mede **3 + 1 colaboradores**, abaixo de 10, com dias e dinheiro errado exportado [nao verificado]; **OS6-B53B** segue como complemento. **ESPERA-NEGA** cruza `disjuntor.py`; **SESSAO-LE-SO-O-RESUMO** espera ENXUTO. O restante são baixas, ordens substituídas ou registros de despacho. `app/docs/BACKLOG.md:1979–2053` · `x_arquivos_em_voo.md:15,216–223` |
| **2054–2091 · TRAVAS / LASTRO / V3 / SOMBRA** | **TRAVAS-SEM-MEMÓRIA** tem pré-requisito de pouso e escopo de instrumento em arquivos reservados; **CODEX-N-VAGAS** já tem configuração versionada e `flock`, com a medida operacional de N=2 [nao verificado]. **PORTÃO-NAO-REGRESSÃO** tem congelamento próprio; **AUDITORIA-DE-TRAVAS** é leitura e **TRAVAS-T2** é só registro. **F3-PORTA-E-CRON** combina medida, prazo e `!` de motor. **LASTRO-FILA-OPUS** está em voo. **R1-E6PLACAR** e **R1-RÓTULOS** são instrumento de placar; **V3-IMPACTO** tem cobertura incompleta; **V3-AUTORIDADE2** espera PAR; **V3-ALIMENTAÇÃO** depende da autoridade V3 e cruza `dia_pago.py`. **CODEX-BANCO** aguarda instrumento próprio. **H12/H06** já têm a pergunta de rescisão e a falta pela grade na cópia. **SOMBRA-NAO-CABE-2** tem saldo de medição/cadência; **BATERIA-DINHEIRO** espera espúrias e E4D. **MODO-COMUM-PASSE** ainda lê a flag atual, com desenho e contagem pendentes. **BO-[nome]** é censo de leitura; o material desse censo fica [nao verificado]. As demais linhas são medidas encerradas, baixas ou ordens anteriores. `app/docs/BACKLOG.md:2054–2091` · `bin/codex_pergunta.sh:556–558` · `app/folha/export.py:54` · `app/chamados/services/materializacao.py:1146` · `app/core/constants.py:13–18` · `x_arquivos_em_voo.md:154,167–170,216–223` |

### Sonda única de leitura

A sonda mede **FICHA-LE-O-CARIMBO** em colaboradores ativos com célula de hoje que nomeia uma geradora. Compara as duas chamadas ao mesmo juiz. Conta à parte os casos em que o carimbo não produz vínculo válido, para não atribuí-los de saída à ficha. É um recorte de um dia, portanto cada divergência conta uma pessoa e um dia-colab. Uso efetivo do modal, orçamento de consultas após uma cura e resultado da sonda [nao verificado]. `app/docs/BACKLOG.md:1953` · `app/colaboradores/services/ficha.py:121–129` · `app/escala/alimentacao.py:240–298` · `app/core/tests/test_selo_performance.py:407`

```python
from collections import Counter

from django.db import connection, transaction
from django.utils import timezone
from escala.alimentacao import vinculo_do_dia
from escala.models import CelulaDia, EscalaColaborador

hoje = timezone.localdate()
totais = Counter(medidos=0, colabs=0, dias_colab=0, carimbo_sem_vinculo=0)

with transaction.atomic(), connection.cursor() as cursor:
    cursor.execute("SET TRANSACTION READ ONLY")
    celulas = CelulaDia.objects.filter(
        data=hoje, colaborador__situacao="ativo", escala_geradora__isnull=False,
    )
    for cel in celulas.iterator():
        pk = cel.colaborador_id
        vinculos = list(EscalaColaborador.objects.filter(
            colaborador_id=pk,
        ).order_by("-data_inicio"))
        atual = vinculo_do_dia(pk, hoje, vinculos)
        pela_celula = vinculo_do_dia(pk, hoje, vinculos, celulas={(pk, hoje): cel})
        totais["medidos"] += 1
        if pela_celula is None:
            totais["carimbo_sem_vinculo"] += 1
        elif getattr(atual, "pk", None) != pela_celula.pk:
            totais.update(colabs=1, dias_colab=1)

print(dict(totais))
```

## 17/12 14:23 · sessao 76cd146fec08 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | decisao: reduzir | proximo: Code confere e registra o LACO, depois volta 3 para corrigir o placar e o RED | onde: bin/codex_runner_compara.py:525

**DECIDIDO PELA LEI, PARADA 3(c) — reduzir escopo | contestável.** Os dois laudos registram cinco bloqueios e apontam o mesmo arquivo. O Code deve conferir, aplicar e registrar a decisão antes de abrir outro construtor. A volta 2 já substituiu o oráculo recortado pelo wrapper integral, copiado byte a byte. A volta 3 fica com a prova das guardas 1 e 2 e com o isolamento da execução normal. O corte do Ronald autoriza construir em cópia e sombra e reserva a troca do wrapper ao aval dele. (`x_1_laudo_r1.md:1`, `x_2_laudo_r2.md:1`, `CLAUDE.md:204–219`, `bin/codex_runner_compara.py:218–223`, `bin/codex_runner_compara.py:409–418`, `app/docs/BACKLOG.md:3360`, `app/docs/BACKLOG.md:3367`, `x_5_aval.txt:1`)

O **PRINCÍPIO** julga o bloqueio por achado. A emenda exige porta de produção ou dado real para a prova da LEI-AKITA 6 e também manda corrigir regressão da volta ou entrega obrigatória incompleta. É por esse último critério que ficam os erros no placar e no RED. **MENOS-E-MAIS** manda cortar o endurecimento que dependeria de alguém adulterar a própria cópia, preservando a prova de destino e do executor falso na chamada normal. Incidente de produção demonstrado [nao verificado]. (`CLAUDE.md:22–34`, `CLAUDE.md:158–179`, `app/docs/LEIS.md:63`, `app/docs/LEIS.md:214–224`, `app/docs/CORTES.md:646`, `app/docs/BACKLOG.md:3344`, `.claude/skills/cura-e-selos/SKILL.md:35–53`)

### Os cinco bloqueios e a menor volta

| Laudo 2 | Decisão, mudança e RED |
|---|---|
| **1. Entradas internas executam código arbitrário** | **Sai o endurecimento das entradas internas.** `--runner` carrega o módulo indicado e `rodar()` aceita o executável preparado. A CLI pública chega à recusa por falta de estado e executor. A prova fornecida dessa execução arbitrária depende de trocar os insumos da própria cópia. **Fica um ajuste na chamada normal:** `provar_executor()` hoje executa `codex --prova-falso` antes de conferir o caminho resolvido. Confira o caminho primeiro e só então invoque o falso pelo caminho absoluto. **RED:** ponha no `PATH` um substituto inofensivo que gravaria uma sentinela. Exija `EXECUTOR_NAO_PROVADO` e sentinela ausente. (`bin/codex_runner_compara.py:261–275`, `bin/codex_runner_compara.py:312–326`, `bin/codex_runner_compara.py:492–504`, `bin/codex_runner.py:369–389`, `bin/codex_runner.py:409–420`) |
| **2. Corrida de caminho, SIGKILL e grupo do executor** | **Sai o endurecimento contra troca concorrente de ancestral, limpeza após `SIGKILL` e paridade de encerramento com o titular.** Ficam a pasta descartável e as recusas estáticas de destino vivo, symlink e hardlink. O anexo relata duas linhas novas em `vagas.log` e `bin` vivo igual. O wrapper escreve `abriu` e `fechou` no log derivado do repositório da chamada, e a fixture fornece seu próprio repositório. Caminho e autoria das duas linhas relatadas [nao verificado]. A evidência da volta 3 deve identificar o caminho do log da fixture e os registros da chamada. (`bin/codex_runner.py:120–149`, `bin/codex_runner.py:295–311`, `bin/codex_runner.py:371–393`, `bin/codex_runner_compara.py:200–208`, `bin/codex_runner_compara.py:513–524`, `bin/codex_pergunta.sh:515`, `bin/codex_pergunta.sh:672`, `bin/codex_pergunta.sh:749`, `x_4_matriz.txt:6`) |
| **3. Fora do Git vira `DIVERGENTE`** | **Corrige agora.** Selecione os casos e reutilize `Destinos` no pré-check, inclusive para o diretório que receberia a cópia do runner. A origem pode ser identificável para o comparador e indeterminada para os dois arquivos copiados sob `--pasta`. Emita `NAO EXECUTADO` por caso selecionado e rc global `3` antes de criar a fixture. **RED:** fontes em worktree válida e `--pasta` vazia fora do Git. Na matriz inteira, exija 47 `NAO EXECUTADO`, zero divergências e nenhum wrapper chamado. Os sete ficam `NAO COBERTO` quando o wrapper de fato os executa. (`bin/codex_runner.py:105–118`, `bin/codex_runner.py:344–351`, `bin/codex_runner_compara.py:444–452`, `bin/codex_runner_compara.py:484–489`, `bin/codex_runner_compara.py:513–559`, `x_2_laudo_r2.md:11`) |
| **4. RED de isolamento aceita a falha errada** | **Corrige agora.** Rode o controle de replay sob `timeout` próprio, com fixture completa e destino descartável. No controle de `LOGD`, forneça pergunta válida, estado preparado e falso que devolva quota. Compare a recusa e os efeitos esperados em cada execução. **RED do replay:** retirar a checagem deve criar o arquivo esperado no destino descartável. **RED de `LOGD`:** retirar o confinamento deve produzir a tentativa de gravar `limite.log` no destino descartável, com efeito observado. Erro de pai, erro de fixture ou simples perda de texto deixa o RED sem prova. (`bin/codex_runner_compara.py:279–309`, `bin/codex_runner_compara.py:705–713`, `bin/codex_runner_compara.py:760–769`, `bin/codex_runner_compara.py:805–832`, `bin/codex_runner.py:322–330`, `bin/codex_runner.py:357–370`) |
| **5. Artefato indevido vira ausência** | **Corrige agora.** Observe com `lstat` a presença e o tipo antes de ler bytes. Exija ausência nas recusas e arquivo regular onde houver conteúdo esperado. No caso `falha_abre_limite`, exija o diretório plantado nos dois lados. **RED:** um runner mutante deixa um diretório `exec.jsonl` após `flag_sem_valor`; exija `DIVERGENTE` no campo de ausência, com o mesmo rc e zero chamadas ao executor. (`bin/codex_runner_compara.py:57`, `bin/codex_runner_compara.py:88–89`, `bin/codex_runner_compara.py:245–250`, `bin/codex_runner_compara.py:329–335`, `bin/codex_runner_compara.py:373–376`, `bin/codex_runner_compara.py:470–477`) |

Do comparador saem a sondagem que executa antes de conferir o caminho, a morte de mutante por mera perda de texto e o `asdict` de `caso.json`. O replay lê só `texto`, `falha`, `jsonl`, `stderr` e `bruto`. O RED desse corte é exigir essas cinco chaves e o mesmo replay. Os patches continuam disponíveis com `--red`. (`bin/codex_runner_compara.py:16`, `bin/codex_runner_compara.py:234`, `bin/codex_runner_compara.py:261–266`, `bin/codex_runner_compara.py:292–309`, `bin/codex_runner_compara.py:546–549`, `bin/codex_runner_compara.py:678–682`, `bin/codex_runner_compara.py:816–830`)

### Prova para o Ronald

**Ainda falta a rodada corrigida e conferida.** O anexo registra **40 iguais, 0 divergentes, 7 não cobertos**, 40 mutantes de runner e 13 controles declarados mortos. A matriz já inclui `sonda` e a precedência sonda inválida × anexo inválido. Para levar o resultado como prova, refaça a matriz e os REDs com os bytes da cópia identificados, com as quatro contagens, o efeito específico de cada RED e a trilha da vaga atribuída à fixture. O alcance é o cálculo do timeout, o argv e a classificação do `124` injetado, sob a fixture com vaga livre, censo aceito e relógio fixo. Identidade Git desta cópia, execução dos selos e vencimento real do timeout [nao verificado]. (`x_4_matriz.txt:2–6`, `bin/codex_runner_compara.py:67–79`, `bin/codex_runner_compara.py:152–164`, `bin/codex_runner_compara.py:183–184`, `bin/codex_runner_compara.py:217–244`, `bin/codex_runner_compara.py:546–551`, `.claude/skills/cura-e-selos/SKILL.md:35–44`)

**A guarda 3 espera.** Hoje o runner recebe os bytes do prompt já montado pelo wrapper. Isso prova o repasse ao executor. A guarda 3 tem prova própria de resolução, ordem dos anexos, envelope e raspagem, incluindo os limites em bytes. (`bin/codex_runner_compara.py:438–441`, `bin/codex_runner.py:387–389`, `bin/codex_pergunta.sh:123–126`, `bin/codex_pergunta.sh:162–166`, `bin/codex_pergunta.sh:873–913`, `x_2_laudo_r2.md:49–51`)

### Censo fechado da volta 3 proposta

| Dado ou efeito | Escritores | Leitores |
|---|---|---|
| Executor falso e parâmetros do replay | `preparar()` escreve `fakebin/codex` e `caso.json`. (`bin/codex_runner_compara.py:227–234`) | `provar_executor()`, `replay()` e `executar_runner()`. (`bin/codex_runner_compara.py:261–266`, `bin/codex_runner_compara.py:279–326`) |
| Pré-check e placar | Git fornece a origem a `Destinos`; `entrada()` emite os vereditos e o total. (`bin/codex_runner.py:91–118`, `bin/codex_runner_compara.py:513–551`) | `comparar()`, `veredito()`, `controles()` e `red()` consomem a preparação e as observações. O Code confere o resultado para o RELATO. (`bin/codex_runner_compara.py:409–426`, `bin/codex_runner_compara.py:484–489`, `bin/codex_runner_compara.py:525–549`, `bin/codex_runner_compara.py:835–862`, `CLAUDE.md:204–217`) |
| Artefatos da matriz e sentinelas do RED | A fixture planta `limite.log` nos casos de falha. Replay escreve registro e resposta. Runner escreve JSONL, stderr e `limite.log`. Wrapper abre a trilha do executor, publica a resposta e escreve seu `limite.log`. Os controles escrevem os mutantes na pasta descartável. (`bin/codex_runner_compara.py:245–250`, `bin/codex_runner_compara.py:292–309`, `bin/codex_runner_compara.py:816–823`, `bin/codex_runner.py:295–311`, `bin/codex_runner.py:390–396`, `bin/codex_pergunta.sh:995–1010`, `bin/codex_pergunta.sh:1092–1107`, `bin/codex_pergunta.sh:1152–1157`) | `chamadas()`, `contrato_wrapper()`, `comparar()`, `controles()` e `red()` leem os registros, tipos, bytes e efeitos. (`bin/codex_runner_compara.py:329–335`, `bin/codex_runner_compara.py:355–398`, `bin/codex_runner_compara.py:447–477`, `bin/codex_runner_compara.py:778–832`, `bin/codex_runner_compara.py:835–862`) |
| Trilha da vaga da fixture | Wrapper escreve `abriu` e `fechou` pelo mesmo escritor. (`bin/codex_pergunta.sh:449`, `bin/codex_pergunta.sh:515`, `bin/codex_pergunta.sh:672`, `bin/codex_pergunta.sh:749`) | A prova proposta lê o caminho e os registros da fixture. Os leitores existentes são o ESTADO e o selo de vagas. (`bin/codex_vagas_estado.py:18–53`, `bin/tests/test_codex_n_vagas.sh:163`, `bin/tests/test_codex_n_vagas.sh:404–444`) |

A proposta de código se limita a `bin/codex_runner_compara.py`, com zero juízes novos e `padrao=n/a (instrumento)`. REDs propostos acima ainda sem execução [nao verificado]. (`CLAUDE.md:58–63`, `CLAUDE.md:212–218`, `app/docs/LEIS.md:146`, `x_3_brief_r2.md:5`, `x_5_aval.txt:1`)

## 17/12 14:21 · sessao 4cb51b2449f3 · A4-HISTORICO-UMA-ESPERA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: refazer o RED da colagem antiga com falha na frase | onde: app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:116

A c2 removeu a frase padrão órfã apontada em x_5. `PENDENTE` sem `espera` agora levanta `ValueError`, e o teste antigo que exigia a frase padrão deu lugar a um teste desse contrato. As duas chamadas de produção que podem montar uma palavra `PENDENTE` passam a espera. O bloqueio desta volta é a prova do RED da colagem antiga. `app/ponto/services/dia_decidido.py:259–267,476–479,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:58–64`

## BLOQUEIO

**M1 não demonstra a regressão de texto.** O anexo x_9 registra 147 `ERROR` em m1. A colagem da base chamava o compositor sem `espera`, o que, com a guarda da c2, levanta antes de devolver o rótulo. O RED precisa chegar à comparação entre a frase antiga e a nova na matriz, no drawer e na prévia e CSV. O RED de x_5 era da c1. `x_9_red.txt:2` · `app/ponto/services/dia_decidido.py:265–267,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:116` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:146–149` · `app/relatorios/tests/test_atestados_lote_tela.py:182–192`

## Censo e comportamento

- **Quatro chamadas de produção.** `do_dia` recebe do espelho um pedido filtrado por `ABERTAS` e passa `ESPERA[status]`. O histórico usa `veredito_do_lancamento` e passa o texto de `ESPERA` ou de `get_status_display()`. As outras chamadas, no fim de `do_dia` e em `rotulo_de`, recebem vereditos que excluem `PENDENTE`. O parâmetro continua com um significado, o texto da espera do pedido aberto. O `None` default permite omitir o argumento nos outros vereditos. Nenhum outro órfão apareceu nos pontos tocados. `app/ponto/services/espelho.py:314–332,900–907` · `app/ponto/services/ausencia.py:1030` · `app/ponto/services/dia_decidido.py:217–218,398–431,476–494,498–540,551–556,669–674`
- **Escrita e leitura do rótulo.** `cartao_do_dia` escreve o rótulo inicial e `linha_do_tempo` o substitui para abertos com a mesma composição do dia. O drawer imprime o rótulo na linha e o passa com `escapejs` ao lightbox, que usa `textContent`. A prévia imprime a frase na tabela e em “Documentos faltando”. O CSV escreve a frase em `situacao` e o código em `status`. O PDF do espelho lê `palavra_dia` pronta. A rota de lote oferece HTML, CSV e ZIP. Leitor de e-mail ou consumidor externo do CSV [nao verificado]. `app/ponto/services/dia_decidido.py:571–578,669–674` · `app/ponto/views.py:2103–2125` · `app/templates/ponto/partials/painel_ausencia.html:198,228` · `app/templates/core/_drawer_generico.html:46–67` · `app/templates/relatorios/atestados_lote.html:79–94` · `app/ponto/services/atestados_lote.py:118–131` · `app/relatorios/pdf_espelho.py:625–627` · `app/relatorios/views.py:378–398`
- **Nenhum leitor interno encontrado depende de `Tipo (espera)`.** A busca da lista mira as linhas da tabela de ausências. Os filtros leem datas, tipo e status. Cor e resumo usam o veredito. Filhas são excluídas por `documento_referencia`, e o ZIP resolve colisões pelo nome de arquivo. O selo antigo exigia a presença de `aguardando`, sem depender dos parênteses. As contagens saem das mesmas linhas renderizadas, conforme L1. A c2 usa o compositor existente e mantém separados rótulo, status e veredito. `app/templates/ponto/ausencias.html:97–100` · `app/ponto/services/atestados_lote.py:57–84,145–155` · `app/ponto/services/dia_decidido.py:646–652,669–674,689–703` · `app/ponto/tests/test_linha_do_tempo.py:86–93` · `app/docs/LEIS-UI.md:12–25`
- **Matriz e estados fechados.** São 136 combinações dos 17 tipos do catálogo congelado, dois estados, com e sem anexo, zero e 90 minutos. A frase usa o nome de apresentação seguido de uma espera. O caso cadastrado `Exame (tr.)` preserva o parêntese. Os dois estados abertos reais da árvore constam no mapa. Ao esvaziá-lo, o teste prova que o histórico usa o texto devolvido pelo modelo. Aprovada e rejeitada seguem pelo cartão original, com o mesmo texto e a mesma cor da base. Catálogo vigente e dados reais de produção [nao verificado]. `app/ponto/catalogo/ausencias.py:87–105,161–175` · `app/ponto/services/ausencia.py:1030` · `app/ponto/services/dia_decidido.py:146–149,498–540,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110–166`

## Testes e limites da prova [nao verificado]

- **M2 a M5.** As falhas listadas em x_9 atingem as asserções esperadas para mapa copiado, mesma frase nos dois estados, corte no parêntese e alteração da rejeitada. **N02 e N03** falham no teste que exige `ValueError` sem espera. **N04** também registra 147 `ERROR`. Para a mutação que omite `espera`, o erro é coerente com a guarda, mas o anexo resumido não traz o traceback para confirmar a causa de cada erro [nao verificado]. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62–64,110–166` · `app/ponto/services/dia_decidido.py:265–267,673–674`
- **Os dublês limitam o alcance da matriz.** Ela fixa o catálogo, a consulta e `tipo_real`. O drawer usa rota e ORM reais, com storage em memória e um cabeçalho PNG suficiente para a identificação do tipo. Isso cobra o HTML e o título do lightbox. A entrega do arquivo, sua decodificação no navegador e o storage de produção ficam [nao verificado]. O lote usa ORM real e lê o CSV da resposta. As antigas asserções de cardinalidade, veredito, data e resumo têm equivalentes ou cobertura mais forte. A expectativa da frase padrão foi retirada de propósito e substituída pela do erro. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62–64,88–123` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:116–149` · `app/ponto/models.py:859–868` · `app/ponto/views.py:2207–2224` · `app/relatorios/tests/test_atestados_lote_tela.py:155–192`

## FILA

1. O catálogo já encurta nomes e usa `Licença` tanto para maternidade quanto para paternidade. `app/ponto/catalogo/ausencias.py:129–175`
2. O botão do rodapé usa o partial da L9, mas abre um histórico anual em HTML com consulta própria, só de aprovadas. O teste do drawer cobra a URL e `hx-btn`. `app/templates/ponto/partials/painel_ausencia.html:258` · `app/ponto/views.py:3091–3106,3145` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:137–139`
3. O rodapé de decisão ainda escreve “Aguardando o documento” no template, fora do mapa da espera, ponto anterior de L7. `app/templates/ponto/partials/painel_ausencia.html:322,341` · `app/ponto/models.py:736–745` · `app/docs/LEIS-UI.md:77–80`
4. O push ao DP ainda diz “Aguarda validacao do DP.” mesmo quando o chamado recém-criado registra que falta o documento. `app/ponto/services/ausencia.py:923–946` · `app/ponto/views.py:2773–2784`
5. O alerta do histórico anual ainda imprime emoji, ponto anterior de L10. `app/templates/ponto/historico_atestados.html:10–14` · `app/docs/LEIS-UI.md:120–122`
6. O dia exige a chave em `ESPERA`, enquanto o histórico tem fallback. Os dois estados atuais estão no mapa. `app/ponto/services/dia_decidido.py:146–149,479,674` · `app/ponto/services/ausencia.py:1030`
7. O aviso de reversão monta a espera à mão e pode dizer “o anexo ja esta la” ao devolver ao DP uma ausência sem anexo de um tipo que dispensa documento. A confirmação de envio também tem frases próprias. `app/ponto/views.py:2792–2794,2828–2832` · `app/ponto/services/ausencia.py:1055–1062,1499`

Os quatro blobs conferem com o diff anexado. A cópia é um export sem metadados Git, então a identidade do commit completo fica [nao verificado]. O anexo x_9 relata 125 testes verdes na candidata. A execução independente e a contagem de produção ficam [nao verificado]. `bin/codex_pergunta.sh:860–866` · `x_9_red.txt:1`

## 17/12 14:19 · sessao 30b3447400dd · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: fechar as entradas de sombra e corrigir os vereditos da matriz | onde: bin/codex_runner_compara.py:492

O anexo registra **40 iguais, sete `NAO COBERTO` e 13 controles declarados mortos no RED**. O laudo abaixo é de leitura. A identidade Git da cópia no hash pedido, a execução dos selos e o estado do vivo ficam [nao verificado]. `x_7_matriz.txt:2–4`

## BLOQUEIO

1. **As entradas internas ainda podem executar código real.** No fluxo nominal, o `PATH` da fixture tem o `codex` falso na frente, o comparador comprova a resolução antes de rodar o wrapper e o titular toma vaga no repositório descartável. Na entrada direta, `--runner` carrega o Python indicado e aceita `fakebin/codex` pelo caminho. `rodar()` aceita qualquer executável regular dentro da pasta e o lança com as permissões do processo. Os argumentos de sandbox só têm efeito se o executável os aplicar. A CLI pública do runner, sem estado preparado nem executor, recusa antes desse ponto. `bin/codex_runner_compara.py:200–209`, `:261–275`, `:312–326`, `:492–504`, `bin/codex_runner.py:369–389`, `:409–420`, `bin/codex_pergunta.sh:671–695`

2. **A proteção de caminho ainda deixa uma janela de escrita fora da cópia.** A checagem barra symlink estático para a raiz principal identificada e arquivo regular já com hardlink. Depois dela, o replay reabre a trilha em append pelo nome e o runner abre JSONL e stderr pelos caminhos originais. Um ancestral trocado entre checagem e abertura pode redirecionar a escrita. `limite.log` tem defesa mais forte por descritor, `O_NOFOLLOW` e contagem de links, mas o diretório ainda é aberto pelo caminho. Com `SIGKILL` no comparador, a limpeza da pasta temporária pode ficar pendente. O timeout de `rodar()` também carece da garantia de encerramento do grupo que o titular usa ao receber EOF. O anexo registra que `vagas.log` cresceu duas linhas e que `bin` vivo ficou igual. O caminho do log e a autoria dessas linhas ficam [nao verificado]. `bin/codex_runner.py:120–149`, `:295–311`, `:371–393`, `bin/codex_runner_compara.py:286–306`, `:521`, `bin/codex_admissao.py:139–163`, `x_7_matriz.txt:6`

3. **Fora do Git, `DIVERGENTE rc 1` atribui ao runner uma decisão que ele não tomou.** A recusa `ARVORE_VIVA_INDETERMINADA` é correta. Ela ocorre na preparação do runner, antes das guardas, e chega ao comparador como mero retorno do subprocesso. O resultado certo para os 40 pares é `NAO EXECUTADO`, com rc global `3`. Vale fechar no pré-check. Se o wrapper já rodou os sete casos exclusivos dele, esses sete podem conservar `NAO COBERTO`. `bin/codex_runner.py:105–118`, `:344–351`, `bin/codex_runner_compara.py:446–452`, `:525–559`, `x_7_matriz.txt:12–20`

4. **O RED de isolamento depende do chamador e pode contar a falha errada como morte.** `replay_vivo()` chama o replay no próprio processo. Ao retirar a guarda do destino, o mutante passa a consultar o pai do comparador, que pode ser `timeout`. O RED conta qualquer perda do texto esperado como morte. Se a execução avançar até um erro de fixture, a exceção do controle pode escapar e derrubar o resumo inteiro. Rode o controle com pai e fixture próprios e exija o efeito previsto, com verificação do destino descartável. O controle de `LOGD` também precisa chegar a uma tentativa de escrita com executor preparado. Hoje entrega pergunta ausente e nenhum executor. `bin/codex_runner_compara.py:286–302`, `:705–713`, `:805–832`, `:546–559`, `bin/codex_runner.py:173–179`, `:369–370`

5. **A matriz pode dizer `IGUAL` com artefato indevido.** `ler()` devolve `None` para diretório, FIFO e symlink pendente, assim como para caminho ausente. Um runner que deixe um diretório em `exec.jsonl` após uma recusa ainda satisfaz a checagem de ausência. Compare existência e tipo antes de comparar bytes. Preserve a distinção para o diretório de `limite.log` plantado de propósito no caso de falha de abertura. `bin/codex_runner_compara.py:245–250`, `:329–330`, `:373–376`, `:470–477`

## Os cinco bloqueios da volta 1

| Volta 1 | Situação na r2 |
|---|---|
| 1. Oráculo recortado, topologia e `final/` | **Curado para os casos citados.** A fixture copia o wrapper byte a byte, relê a cópia e roda o arquivo inteiro com Bash. A topologia sem sítio e a saída em `final/` aparecem como `NAO COBERTO`. `bin/codex_runner_compara.py:96–99`, `:218–221`, `:409–437`, `:484–489` |
| 2. Estado, promoção, fecho e marcador | **Curado para os casos citados.** O titular é o real da cópia. Promoção falha, inventário, zero bruto e falha de `.rc` têm veredito próprio do wrapper. O marcador, quando esperado, é único e o último do stderr. A comparação de artefatos ainda tem o bloqueio 5. `bin/codex_runner_compara.py:100–108`, `:222–223`, `:338–346`, `:355–397`, `bin/codex_pergunta.sh:691–704`, `:1071–1085` |
| 3. Locale e NUL | **Curado nos casos exercitados.** A matriz fornece `C` e `C.UTF-8` aos dois lados. O runner corta a mensagem em bytes e retira NUL como a substituição de comando do Bash. `bin/codex_runner_compara.py:93–112`, `:200–202`, `bin/codex_runner.py:275–283`, `bin/codex_pergunta.sh:1148–1154` |
| 4. Temporário no `bin/` vivo | **Curado no caminho nominal.** O comparador confere o próprio caminho antes de criar o temporário sob `--pasta`. A garantia contra troca de caminho e morte no meio segue no bloqueio 2. `bin/codex_runner_compara.py:513–524`, `bin/codex_runner.py:102–149` |
| 5. Entradas injetadas fora da cópia | **Parcial.** `--replay`, `--runner` e `rodar()` ganharam checagens de destino. A identidade do código executado e o vínculo entre checagem e escrita continuam abertos. `bin/codex_runner_compara.py:279–326`, `:492–504`, `bin/codex_runner.py:344–393` |

## FILA

1. **Delimitar a prova da fixture.** O titular, o raspador e o mascarador vêm da cópia. A fixture provisiona vagas livres com `N=1`, força o censo a aceitar, fornece nomes e envelope sintéticos, fixa uma CPU e o relógio e fornece saúde `200`. O `mv` delega ao real, salvo na falha de `.rc` injetada. O vivo pode recusar no censo, na vaga, no portão ou na montagem do dado antes do mesmo executor. O relógio fixo também impede medir o vencimento da espera por slot. O `124` da matriz é injetado, e a execução do runner tem um teto externo de 10 s. `IGUAL` vale para as guardas 1 e 2 sob esse estado. Nos sete casos marcados o runner nem roda e o veredito é `NAO COBERTO`. Nos demais, há subprocesso do runner mesmo nas recusas com zero chamadas ao executor. O prompt copiado do wrapper prova o repasse de stdin. Ele deixa a resolução, raspagem e montagem para a guarda 3. `bin/codex_runner_compara.py:144–164`, `:183–184`, `:217–244`, `:409–458`, `:484–489`, `bin/codex_pergunta.sh:664–735`, `:872–884`, `:933–959`, `bin/codex_runner.py:387–389`

2. **Fechar o contrato de saída do runner.** Com o wrapper atual, a ajuda automática foi retirada, `LIMITE` vale 75 e o zero bruto vira recusa `3` antes de qualquer fecho. A fonte fornecida ainda pode declarar `LIMITE=256`. Com quota, a API devolve `256` e a porta interna pode terminar com status de processo `0`. Valide o intervalo do status na fonte. O stderr do executor também é repassado literalmente e pode conter uma linha com aparência de sucesso. `bin/codex_pergunta.sh:108`, `bin/codex_runner.py:35–37`, `:322–330`, `:394–424`, `bin/codex_runner_compara.py:501–504`, `:865–866`

3. **Selos.** A leitura estática dos selos conferidos não aponta vermelho pela inclusão dos dois `.py`. Os censos `#G` e `#V` leem fontes nomeadas. O `JUIZ-FECHADA` confere 12 caminhos e os selos que os citam. As varreduras de `bin/*.py` procuram cortes no topo do `RELATO` ou uma âncora específica. Resultado executado [nao verificado]. `bin/tests/test_codex_pergunta.sh:1533–1534`, `bin/tests/test_codex_n_vagas.sh:1368–1372`, `bin/tests/test_wrapper2_lista_fechada.sh:25–45`, `bin/tests/test_parei_estaciona_so_a_obra.sh:426–459`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:29`, `:65–72`

4. **Enxugar o comparador.** Grave em `caso.json` só os cinco campos que o replay consome. Concentre as asserções detalhadas de `.id`, `.rc` e vínculo com `ini/fim` nos casos que provam essas fases. Emita o diff unificado sob demanda e preserve os patches na entrega. Preserve também a prova do falso, a contagem de chamadas, o argv, os bytes e tipos dos artefatos, a ordem do marcador e o efeito específico de cada RED. `bin/codex_runner_compara.py:234`, `:292–309`, `:355–397`, `:447–477`, `:678–682`, `:823–861`

5. **Próxima fatia — guarda 3, em cópia e sombra.** Resolver pergunta e anexos uma vez e montar o prompt de cada lado com os mesmos insumos iniciais, nomes sintéticos e envelope local de um argumento. Medir separadamente a pergunta raspada no `ini` e o dado raspado no prompt. `bin/codex_pergunta.sh:123–126`, `:162–165`, `:832–913`  
   **CENSO FECHADO.** Leitores dos insumos: censo, projeção e revalidação da vaga, raspagem do `ini`, agregador e stdin do executor. Escritores: wrapper para `q.txt`, `ini`, bruto, recorte e `CAB`, e raspador para `SESSAO.md`. `bin/codex_pergunta.sh:422–433`, `:669`, `:841–858`, `:873–913`, `:1074–1089`, `bin/raspar_publico.py:19–40`  
   **RED.** Comparar bytes, ordem e argv. Cobrir troca de symlink após resolução, lista inválida, envelope que falha, UTF-8 inválido, NUL e 299.999, 300.000 e 300.001 bytes após raspar, inclusive corte multibyte. Exigir zero chamadas nas recusas e um efeito específico por mutante. Sem pouso. Troca do wrapper só com aval do Ronald. `bin/codex_pergunta.sh:124–126`, `:551`, `:873–913`, `bin/raspar_publico.py:25–40`, `x_6_aval.txt:1`

## 17/12 14:14 · sessao 6731d50b8229 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus verificador | onde: app/folha/tests/test_bo_deise_destrava.py:303

A gaveta orienta a definir a folga do mês civil da data. Quem tem acesso recebe o botão do Plano de Folgas. Quem precisa encaminhar recebe a instrução na própria data. `app/folha/retrato_folha.py:1061` `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:268`

| Decisão | Alteração e leitores | O que ficou vermelho na base |
|---|---|---|
| Tranca | A lavra consulta `dias_trancados` em lote e consulta `competencia_entregue`. A gaveta revalida pelo C19 e mostra **Competência trancada** sem botão quando a tranca é posterior. O comando de lavra e a sonda passam por esses caminhos. `app/folha/fora_da_folha.py:224` `app/folha/portas_retencao.py:264` `app/folha/retrato_folha.py:1061` `app/folha/management/commands/lavrar_retrato_folha.py:65` `app/folha/management/commands/sondar_botoes_do_retrato.py:69` | A chave era gravada em dia trancado ou competência exportada. O botão sobrevivia à tranca posterior. `app/folha/tests/test_bo_deise_destrava.py:303` `app/folha/tests/test_bo_deise_destrava.py:309` `app/folha/tests/test_bo_deise_destrava.py:314` |
| Linha mista | O resumo conserva **Validar no fio** uma vez. A data com plano ou encaminhamento sai de **Sem porta**, inclusive ao abrir uma foto antiga que gravou os dois. No caso de duas datas, a sonda contou dois estados. `app/folha/retrato_folha.py:987` `app/folha/retrato_folha.py:1129` `app/folha/fora_da_folha.py:274` `app/templates/folha/_retrato_o_que_fazer.html:47` `app/folha/tests/test_bo_deise_destrava.py:324` | O resumo omitia o rótulo de validação e a foto marcava a data da folga como **Sem porta**. `app/folha/tests/test_bo_deise_destrava.py:277` `app/folha/tests/test_bo_deise_destrava.py:324` |
| LIMBO | A lavra grava a classificação e o destino do Plano. A consulta de pai saiu desse caminho. O Beco continua lendo `pais_limbo_vivos`. `app/escala/services/cadastro_realidade.py:213` `app/folha/portas_retencao.py:249` `app/folha/portas_retencao.py:298` `app/escala/services/cadastro_realidade.py:561` | A lavra consultava o pai e gravava `limbo_id`. `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:358` |
| Consultas | A carga lê `FolgaDia` uma vez por janela de meses civis completos. Na fonte em memória, houve uma chamada ao filtro para uma pessoa e uma para três. A janela iniciada em 30/10 viu a folga de 01/10. O juiz manteve a resposta avulsa e recebeu a carga pelo vínculo da data. Cartório, `supra_juiz` e `emitir_furo_retroativo` continuam usando a interface avulsa. `app/escala/alimentacao.py:83` `app/escala/services/cadastro_realidade.py:202` `app/escala/models.py:1380` `app/ponto/supra_juiz.py:162` `app/ponto/services/cartorio.py:1318` `app/ponto/management/commands/supra_juiz.py:150` `app/ponto/management/commands/emitir_furo_retroativo.py:68` | A base fazia duas consultas para dois pares vínculo/mês e três para três pessoas. O caso de janela parcial esperava o filtro por mês completo, e o juiz avulso ainda não aceitava `folgas`. `app/folha/tests/test_bo_deise_destrava.py:344` `app/folha/tests/test_bo_deise_destrava.py:365` `app/folha/tests/test_bo_deise_destrava.py:372` `app/folha/tests/test_bo_deise_destrava.py:389` |
| Dublê | Os selos OS6 e Retrato por motivo alimentam `_carga_do_cadastro`. O selo de retenção exige a chamada com a pessoa, a janela e `com_folgas=True`. `app/folha/tests/test_os6_botao_do_dia.py:19` `app/folha/tests/test_os6_fio_unico_sem_banco.py:153` `app/folha/tests/test_retrato_porta_pelo_motivo.py:138` | O dublê devolvia a resposta mensal inteira e o teste não via a chamada à carga. `app/folha/tests/test_os6_fio_unico_sem_banco.py:153` |

A rodada ampliada executou 181 testes, com 177 aprovados e quatro pulados. Na revisão final, os 43 focais passaram. Os casos selecionados falharam na base, e os 14 mutantes abaixo passaram em `git apply --check` e derrubaram suas asserções quando executados isoladamente em memória. `app/folha/tests/test_bo_deise_destrava.py:277` `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`

O módulo que importa `django.template` ficou sem execução por falta dessa dependência. Suíte completa, SQL em banco e comportamento em produção [nao verificado]. `app/folha/tests/test_retrato_porta_pelo_motivo.py:19`

## Mutantes independentes

**1. Ignorar a tranca só na lavra.** `app/folha/tests/test_bo_deise_destrava.py:303`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -268,5 +268,5 @@
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and (cid, d['data']) not in trancados:
+                if dono_folga is not None:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
```

**2. Publicar em competência exportada.** `app/folha/tests/test_bo_deise_destrava.py:309`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -227,5 +227,5 @@
             from folha.export import competencia_entregue
 
-            if competencia_entregue(empresa.pk, mes, ano):
+            if False and competencia_entregue(empresa.pk, mes, ano):
                 donos_folga = {}
             else:
```

**3. Ignorar a tranca só na gaveta.** `app/folha/tests/test_bo_deise_destrava.py:314`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -281,7 +281,5 @@
                                     pode_abrir=pode_abrir, retidos=retidos)
     for dia, plano in planos.items():
-        if (tarefas[dia] or {}).get('razao') == 'competencia_trancada':
-            resultados[dia] = ((), 'sem_acao_exigivel', False)
-        elif pode_abrir(plano['tela']):
+        if pode_abrir(plano['tela']):
             resultados[dia] = ((plano,), 'com_botao', False)
         else:
```

**4. Retirar do resumo as portas das outras datas.** `app/folha/tests/test_bo_deise_destrava.py:277`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1129,6 +1129,4 @@
     if folgas:
         rotulos = [DEFINIR_FOLGA_DO_MES]
-        rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
-                       if not (porta['tela'] == 'plano_folgas' and porta.get('data') in folgas))
         if datas_de_resposta_gravadas(linha, folgas):
             rotulos.append(DESTRAVA['colab'])
```

**5. Repetir os rótulos no resumo.** `app/folha/tests/test_bo_deise_destrava.py:277`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1133,5 +1133,5 @@
         if datas_de_resposta_gravadas(linha, folgas):
             rotulos.append(DESTRAVA['colab'])
-        _destrava = ' · '.join(dict.fromkeys(rotulos))
+        _destrava = ' · '.join(rotulos)
     elif portas_visiveis is not None:
         _destrava = texto_das_portas(portas_visiveis)
```

**6. Gravar “Sem porta” junto da orientação de folga.** `app/folha/tests/test_bo_deise_destrava.py:324`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -274,5 +274,5 @@
             if _f == 'nao_sei' and 'folga_do_mes' not in _publicacao:
                 _sem_leitura.append(_data)
-            if _f == 'nada' and 'folga_do_mes' not in _publicacao:
+            if _f == 'nada':
                 _sem_porta.append(_data)
             if _acao['acao']:
```

**7. Deixar “Sem porta” reaparecer ao ler uma foto antiga.** `app/folha/tests/test_bo_deise_destrava.py:324`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -987,11 +987,5 @@
 def linha_do_colab(retrato, colab_id):
     """A linha com os dias do colaborador na leitura do retrato gravado."""
-    from folha.portas_retencao import folgas_do_mes_gravadas
-
-    linha = linhas_por_colab_do_retrato(retrato).get(str(colab_id))
-    if linha is not None and (folgas := folgas_do_mes_gravadas(linha)):
-        return dict(linha, **{campo: [dia for dia in linha.get(campo) or () if dia not in folgas]
-                              for campo in ('dias_sem_porta', 'dias_sem_leitura')})
-    return linha
+    return linhas_por_colab_do_retrato(retrato).get(str(colab_id))
 
 
```

**8. Usar o primeiro vínculo em todas as datas.** `app/folha/tests/test_bo_deise_destrava.py:344`

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -184,5 +184,5 @@
 
     def _f(data):
-        return _insumos_do_vinculo(vinculo_do_dia(colaborador_id, data, escalas, celulas=celulas), data, _cache,
+        return _insumos_do_vinculo(escalas[0] if escalas else None, data, _cache,
                                    celulas.get((colaborador_id, data)), julgar_vinculo, folgas=folgas)
     return _f
```

**9. Reusar a resposta de um mês em outro.** `app/folha/tests/test_bo_deise_destrava.py:344`

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -220,5 +220,5 @@
                 'sem_vinculo_em_dia_de_trabalho': bool(celula is not None and celula.trabalha
                                                        and not julgar_vinculo(data, celula.ata).apos_demissao)}
-    k = (ec.pk, data.year, data.month)
+    k = ec.pk
     if k not in cache:
         argumento = {} if folgas is None else {'folgas': folgas}
```

**10. Voltar a consultar e gravar o pai LIMBO da pessoa.** `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:358`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -270,4 +270,9 @@
                 if dono_folga is not None and (cid, d['data']) not in trancados:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
+                    from chamados.services.limbo_folgas import pais_limbo_vivos
+
+                    pai = pais_limbo_vivos([cid]).get(cid)
+                    if pai is not None:
+                        _publicacao['folga_do_mes']['limbo_id'] = pai.pk
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
```

**11. Trocar a carga em lote pela consulta por par vínculo/mês.** `app/folha/tests/test_bo_deise_destrava.py:372`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -222,5 +222,5 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
-    _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs, com_folgas=True)
+    _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
     folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
               for cid, dias in candidatas.items()}
```

**12. Cortar da carga as folgas fora das datas candidatas.** `app/folha/tests/test_bo_deise_destrava.py:365`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -205,5 +205,6 @@
 
             vinculos = sorted({ec.pk for escalas in escs.values() for ec in escalas})
-            insumos['folgas'] = folgas_do_periodo(vinculos, ini, fim)
+            insumos['folgas'] = {pk: frozenset(d for d in dias if ini <= d <= fim)
+                                 for pk, dias in folgas_do_periodo(vinculos, ini, fim).items()}
         for cid in cids:
             cad[(cid, ini)] = cadastro_do_dia(col[cid], escs.get(cid, []), celulas, **insumos)
```

**13. Fazer o juiz aceitar qualquer folga do vínculo, independentemente do mês e ano.** `app/folha/tests/test_bo_deise_destrava.py:389`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1390,6 +1390,5 @@
             return False
         if folgas is not None:
-            return not any(d.year == data.year and d.month == data.month
-                           for d in folgas.get(self.pk, ()))
+            return not folgas.get(self.pk)
         return not FolgaDia.objects.filter(
             escala_colaborador=self, data__year=data.year, data__month=data.month).exists()
```

**14. Voltar a dublar a resposta mensal inteira.** `app/folha/tests/test_os6_fio_unico_sem_banco.py:153`

```diff
--- a/app/folha/tests/test_os6_botao_do_dia.py
+++ b/app/folha/tests/test_os6_botao_do_dia.py
@@ -18,11 +18,5 @@
 
 def cadastro_com_folga_definida():
-    def carga(por_jan, colabs, *, com_folgas=False):
-        def ler_dia(data):
-            return {'folga_nao_definida': False}
-
-        return {}, {(cid, ini): ler_dia for (ini, _), cids in por_jan.items() for cid in cids}
-
-    return patch('escala.services.cadastro_realidade._carga_do_cadastro', side_effect=carga)
+    return patch('escala.services.cadastro_realidade.folgas_indefinidas_do_mes', return_value={})
 
 
```

## 17/12 14:12 · sessao 407a3152c2c4 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: testar a associação entre data, estado e rótulo no PDF | onde: app/relatorios/tests/test_furos_pdf_vocabulario.py:155

## BLOQUEIO

**O bloqueio da c1 foi curado no ponto em que o rótulo se perdia.** A view agora leva o estado e o `status_rotulo` da mesma data para `semanas_calendario`. O PDF pinta a célula pelo estado e imprime o rótulo inteiro, com escape, uma vez por par distinto. A legenda segue a ordem do vocabulário e depois a ordem alfabética dos rótulos de cada estado. A mudança fica na apresentação. `app/relatorios/views.py:1604` · `app/relatorios/views.py:1613` · `app/relatorios/furos.py:199` · `app/relatorios/furos_pdf.py:60` · `app/relatorios/furos_pdf.py:89` · `app/relatorios/furos_pdf.py:105`

| Caso da c1 | Origem do texto que chega à legenda |
|---|---|
| Isento sem batida | A lavra retorna `ok` com “isento de ponto”. A porta grava o par e o D4 lê o rótulo lavrado. `app/ponto/status_dia.py:52` · `app/ponto/status_dia.py:94` · `app/ponto/status_dia.py:147` · `app/ponto/portas/celula.py:1192` · `app/ponto/portas/celula.py:1199` · `app/ponto/status_dia.py:287` |
| Dia em andamento com saída | O D4 retorna `aberto` com “Dia em andamento: as batidas do dia tem saida, e o dia ainda nao encerrou” quando há batida, o dia segue em curso e o ramo de turno vivo já foi descartado. `app/ponto/status_dia.py:56` · `app/ponto/status_dia.py:280` · `app/ponto/status_dia.py:283` |
| Próprio dia de trabalho, antes do fim e sem batida | O D4 retorna `previsto` com “Dia ainda nao encerrado, sem batida”. A condição `data <= hoje` escolhe essa frase no ramo `previsto`. `app/ponto/status_dia.py:61` · `app/ponto/status_dia.py:314` · `app/ponto/status_dia.py:319` |

Nos três casos, o calendário lê o D4 para a janela inteira e publica `status` e `status_rotulo` no dia. O dataset entrega esse calendário em `card['cal']`, e a view encaminha o par à legenda. `app/colaboradores/services/calendario.py:716` · `app/colaboradores/services/calendario.py:779` · `app/colaboradores/services/calendario.py:841` · `app/relatorios/furos.py:184` · `app/relatorios/views.py:1613` · `app/relatorios/furos_pdf.py:108`

**Dias sem par.** Todo dia retornado pelo calendário tem as duas chaves. O D4 resolve lavra vazia pelos ramos de relógio, natureza ou disponibilidade, e usa o rótulo do vocabulário quando só o rótulo lavrado está vazio. Se uma data faltar no mapa, o PDF imprime o número sem a cor de estado e sem item de legenda. O preenchimento fora do intervalo fica em branco. Se faltar uma chave em um dia entregue à view, a indexação levanta `KeyError` antes do PDF. Dados lavrados fora do contrato em produção [nao verificado]. `app/ponto/status_dia.py:195` · `app/ponto/status_dia.py:287` · `app/ponto/status_dia.py:291` · `app/ponto/status_dia.py:308` · `app/colaboradores/services/calendario.py:841` · `app/relatorios/views.py:1613` · `app/relatorios/furos.py:194` · `app/relatorios/furos_pdf.py:57` · `app/relatorios/furos_pdf.py:94`

**Leitores de `semanas`.** Os dois leitores desse cartão na árvore são a grade e a legenda do PDF. O teste direto já fabrica a nova tupla, e o teste da rota passa pela view. O HTML inclui a grade com `card.cal.dias` e `card.cal.resumo`. O espelho individual e a gestão de HE produzem suas próprias `semanas`. A busca na cópia encontrou a rota de furos como única chamada de produção ao gerador. `app/relatorios/furos_pdf.py:54` · `app/relatorios/furos_pdf.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:31` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:151` · `app/templates/relatorios/furos.html:44` · `app/ponto/views.py:203` · `app/ponto/services/gestao_he.py:328` · `app/relatorios/views.py:1625`

**Tamanho da legenda.** Os escritores da árvore produzem até **14 pares distintos**, com **743 caracteres** ao juntar todos, incluindo título e separadores. São 11 rótulos do vocabulário e três variantes fixas. Feriado vira `folga`, e o tipo de ausência escolhe entre `falta` e `ausencia`. O calendário guarda o texto do chip de ausência e o indicador de feriado em campos próprios. Esses dados podem variar por dia sem multiplicar os itens da legenda. O D4 também aceita texto já gravado na célula, cujo conteúdo em produção fica [nao verificado]. No anexo, o caso de 11 itens e dois cartões coube em uma página. A legenda usa 7 pt com entrelinha de 9 pt. A legibilidade impressa e a paginação com os 14 itens ficam [nao verificado]. `app/ponto/status_dia.py:30` · `app/ponto/status_dia.py:52` · `app/ponto/status_dia.py:56` · `app/ponto/status_dia.py:61` · `app/ponto/status_dia.py:289` · `app/ponto/status_dia.py:310` · `app/colaboradores/services/calendario.py:783` · `app/colaboradores/services/calendario.py:865` · `app/relatorios/furos_pdf.py:105` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:113` · `x_9_red.txt:1`

## RED e mutantes

O anexo registra **258 testes verdes** na candidata e falha nos cinco mutantes. Os nomes das falhas batem com as asserções abaixo. Os valores dos tracebacks e o RED contra a base inteira ficam [nao verificado]. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:7` · `x_9_red.txt:9` · `x_9_red.txt:12` · `x_9_red.txt:14` [nao verificado]

| Mutante | O que a falha cobre |
|---|---|
| Rótulo genérico | A rota acusa a troca das três frases. Os testes de ordem e de 11 estados também cobram texto específico. O teste de cor perde os textos de ausência que procura. `x_9_red.txt:2` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:101` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:121` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155` |
| Rótulo do dia anterior | A lista ordenada da rota acusa a associação de cada estado ao texto de outro dia. `x_9_red.txt:7` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:130` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155` |
| Um rótulo por estado | Somem o segundo texto de `ausencia` e seu fundo. `x_9_red.txt:9` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:103` |
| Legenda sem cor | O teste dedicado cobra tanto a cor dos dois textos quanto os dois fundos. A lacuna apontada na c1 está coberta. `x_9_red.txt:12` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:103` |
| Estado ausente | Aparecem um item e um fundo a mais. O caso sem cartões também exige ausência de legenda. `x_9_red.txt:14` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:104` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:111` |

Os dois testes que passam nesses cinco mutantes verificam a igualdade entre as chaves das paletas e do vocabulário, e as cores de fundo e número de cinco células. Nenhum dos cinco mutantes altera diretamente essas regras. `app/relatorios/tests/test_furos_pdf_vocabulario.py:62` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:67` · `x_9_red.txt:2`

## FILA

1. **Faltou girar o par inteiro entre datas na view.** Esse mutante preserva o conjunto ordenado da legenda e troca as cores dos dias. O teste da rota lê só a legenda, enquanto o teste que confere a cor de cada número monta as semanas diretamente. A asserção que falta é conferir também a cor por data no PDF da rota. `app/relatorios/views.py:1613` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:31` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:74` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155`
2. **Pendência anterior do HTML.** `sem_certidao` e `sem_dados` ainda compartilham o fundo da célula, embora tenham cards distintos no rodapé. `ausencias` e `previstos` já são contados pelo serviço e continuam sem card próprio. `app/templates/colaboradores/partials/_calendario_grade.html:79` · `app/templates/colaboradores/partials/_calendario_grade.html:173` · `app/templates/colaboradores/partials/_calendario_grade.html:208` · `app/colaboradores/services/calendario.py:913`

Os três blobs alterados conferem com o diff fornecido. A identificação Git independente do commit completo fica [nao verificado]. A execução dos testes é a registrada no anexo. Na leitura, duas janelas em `status_dia.py` passaram do limite aproximado de 120 linhas sem justificativa prévia. `x_1_diff.patch:1` · `x_9_red.txt:1` · `app/ponto/status_dia.py:30` · `app/ponto/status_dia.py:195`

## 17/12 14:11 · sessao 32ab96b9dd38 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: repetir a volta com fixtures em uma raiz autorizada | onde: .gitignore:53

A volta é **descartada, rc 3**, pela regra do brief. Rodei o selo com `TMPDIR` sob `bin/`. O selo criou e removeu diretórios temporários `logs/`, que casam com a regra de arquivos ignorados. O diff restante tem três arquivos: `bin/acorda.py`, `bin/rc_sem_colher.py` e `bin/tests/test_colher_rc.sh`. (`.gitignore:53`, `bin/tests/test_colher_rc.sh:6`, `bin/tests/test_colher_rc.sh:68`)

Na execução local dessa volta, os oito casos falharam na base com rc 1, os 44 casos passaram na candidata com rc 0 e cada um dos 14 mutantes abaixo falhou com rc 1 no caso indicado. A conferência do Code e do Opus, os selos protegidos e o comportamento em produção ficam [nao verificado]. (`bin/tests/test_colher_rc.sh:1363`)

| Decisão | Causa, cura e leitores | Caso |
|---|---|---|
| 1. Verificador | O prazo da fila e `CODEX_RESULTADO` são do construtor. O leitor de `FIM` reconhece a linha exata de `LIMITE`, e o juiz rejeita motivo de vez para o verificador, inclusive em `FIM` já gravado. (`bin/codex_pergunta.sh:828`, `bin/codex_pergunta.sh:938`, `bin/codex_pergunta.sh:940`, `bin/codex_pergunta.sh:955`, `bin/codex_pergunta.sh:1155`, `bin/acorda.py:301`, `bin/rc_sem_colher.py:572`) | `bin/tests/test_colher_rc.sh:1158` |
| 2. Suíte direta | A trava escreve a recusa antes de chamar o teste. Com rc 75, o leitor exige a frase da trava no trecho da chamada e verifica se há sinais de execução de teste nesse trecho. O juiz lê `SUITE_SEM_VEZ` e mantém o gatilho. (`bin/trava_teste.sh:36`, `bin/trava_teste.sh:42`, `bin/suite.sh:888`, `bin/acorda.py:322`, `bin/rc_sem_colher.py:651`) | `bin/tests/test_colher_rc.sh:1170` |
| 3. Republicação | A comparação com a publicação anterior descartava a recusa. O juiz usa o par e a identidade do recibo para manter os 120 s tanto de `RECUSA` quanto de `FIM` sem vez. O lançador consulta esse prazo antes do GO. (`bin/rc_sem_colher.py:651`, `bin/rc_sem_colher.py:798`, `bin/acorda.py:559`) | `bin/tests/test_colher_rc.sh:1194` |
| 4. Diretório | A reconciliação usava a lease da pasta encontrada no caminho. `RESERVADO` agora carrega dispositivo e inode, e a reconciliação exige essa identidade antes de gravar morte. O juiz ainda lê as reservas de três campos. (`bin/acorda.py:436`, `bin/acorda.py:587`, `bin/acorda.py:601`, `bin/rc_sem_colher.py:356`, `bin/rc_sem_colher.py:547`) | `bin/tests/test_colher_rc.sh:1215` |
| 5. Baixa | Uma reserva sem `FIM` bloqueava outros pares e podia omitir o lançador do aviso. O juiz mostra o lançador e o motivo em `OBRA PARADA`. Sob `lanca.lock`, a baixa verifica os processos registrados e a lease da etapa, inclusive a do inode original se a pasta foi movida. O `FIM` manual fecha a reserva e libera os outros pares. O recibo do lançador continua sendo a fonte do resultado. (`bin/rc_sem_colher.py:486`, `bin/rc_sem_colher.py:1057`, `bin/acorda.py:456`, `bin/acorda.py:468`, `bin/rc_sem_colher.py:405`) | `bin/tests/test_colher_rc.sh:1243` |
| 6. Legado | O `LANCADO` antigo com PID único entrava no conjunto de reservas abertas. O parser reconhece o formato, e o juiz conserva a deduplicação do próprio par sem gerar o aviso de reserva órfã. (`bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`) | `bin/tests/test_colher_rc.sh:1291` |
| 7. rc 1 comum | `_diagnostico` acrescentava `motivo ausente` ao vermelho comum. O diagnóstico vazio agora deixa a linha em `rc=1`. (`bin/rc_sem_colher.py:577`, `bin/rc_sem_colher.py:1374`) | `bin/tests/test_colher_rc.sh:1306` |
| 8. Offset | Um marcador anterior no `.out` compartilhado poderia classificar o 75 atual. O leitor usa o inode e o offset registrados antes do GO e lê até o tamanho observado ao colher o retorno. O caso exige divergência mesmo com um `LIMITE` válido na chamada anterior. (`bin/acorda.py:301`, `bin/acorda.py:311`, `bin/acorda.py:347`, `bin/acorda.py:588`) | `bin/tests/test_colher_rc.sh:1312` |

A porta da sessão é `bin/acorda.py --baixa-manual GATILHO LANCADOR MOTIVO`, com os dois caminhos relativos à raiz. O juiz e `colher_rc.py` compartilham o parser da trilha. (`bin/acorda.py:468`, `bin/acorda.py:617`, `bin/rc_sem_colher.py:356`, `bin/colher_rc.py:113`)

### Patch para o selo protegido

O patch passou em `git apply --check`. A expectativa de `rc=1` sem sufixo já consta de `test_rc_sem_colher.sh`. A execução dos dois selos protegidos fica [nao verificado]. (`bin/tests/test_acorda.sh:168`, `bin/tests/test_acorda.sh:950`, `bin/tests/test_rc_sem_colher.sh:1151`, `bin/tests/test_rc_sem_colher.sh:1163`)

```diff
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -167,5 +167,5 @@
 
 # Eventos na ordem (o FIM incluido) e as sete colunas de cada linha: escritor, instante, SHA do plano, reserva
-# (publicacao, identidade do gatilho, tipo), PID, e o FIM com o PID do LANCADO do mesmo par, codigo, instante e recibo.
+# (publicacao, identidade do gatilho, tipo, dev:inode da pasta), PID e o FIM do mesmo par, com codigo, instante e recibo.
 _rastro() {
   local atual='' esperado
@@ -180,5 +180,6 @@
       $2 == "SHA_PLANO" { if ($7 !~ /^[0-9a-f]{40}$/) ruim(); next }
       $2 == "RESERVADO" || $2 == "SEM_GO" {
-        if (n != 3 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/) ruim(); next }
+        if (n != 4 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/ ||
+            d[4] !~ /^[0-9]+:[0-9]+$/) ruim(); next }
       $2 == "RECUSA" {
         if (n != 6 || d[1] !~ /^[0-9a-f]{40}$/ || d[5] !~ /^(SEM_VAGA|META_OCUPADA|PAUSADO)$/ ||
@@ -947,7 +948,5 @@
   _rastro "$andou"
   _orfao "$A/devolvido"
-  local detalhe=''
-  if [[ "$4" == 1 ]]; then detalhe=' (divergencia: motivo ausente)'; fi
-  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4$detalhe" \
+  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4" \
     "$(cat "$A/devolvido")"
 }
```

### Mutantes da f3

**1.** Aceitar motivo de vez gravado para o verificador volta a esconder o `75` da sessão. (`bin/tests/test_colher_rc.sh:1158`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -572,4 +572,3 @@
     def _sem_vez(t):
-        return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
-                and t.reserva[2:3] != ('verificador',))
+        return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ)
 
```

**2.** Aceitar a frase da trava após execução de testes mantém a posição indevidamente. (`bin/tests/test_colher_rc.sh:1170`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -323,3 +323,3 @@
                     rodou |= bool(_RODOU_SUITE.match(linha)) [nao verificado]
-            if suite and recusou and not rodou: [nao verificado]
+            if suite and recusou: [nao verificado]
                 provas.add(('75', 'SUITE_SEM_VEZ'))
```

**3.** Voltar a exigir a mesma publicação libera GO aos 60 s. (`bin/tests/test_colher_rc.sh:1194`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -650,3 +650,3 @@
 
-    def _vez(self, rc, lanca, foto, recibo):
+    def _vez(self, rc, lanca, versao, foto, recibo):
         par = self._rel(rc), self._rel(lanca)
@@ -654,3 +654,3 @@
         for t in self.trilha.tentativas.get(par, ()):
-            if not self._mesmo_recibo(t, foto) or not self._sem_vez(t):
+            if not self._mesmo_recibo(t, foto) or t.reserva[0] != versao or not self._sem_vez(t):
                 continue
@@ -662,3 +662,3 @@
         espera = int(tentativa.fim[1]) / 10**9 if tentativa else None
-        if recusa and recusa[2][2] == self._chave_recibo(foto):
+        if recusa and recusa[2][1:3] == (versao, self._chave_recibo(foto)):
             espera = max(espera or 0, recusa[0])
@@ -698,3 +698,3 @@
             recibo = self.le_rc(saida) if existe_saida else None
-            recusa, espera = self._vez(rc, lanca, foto, recibo)
+            recusa, espera = self._vez(rc, lanca, versao, foto, recibo)
             if recusa and recibo:
```

**4.** Tirar a comparação com o inode registrado permite gravar morte com a lease original viva. (`bin/tests/test_colher_rc.sh:1215`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -436,3 +436,3 @@
             lease = ADM._abre_wt(etapa)
-            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
                 continue
```

**5.** Retirar a sondagem da lease original permite baixar uma reserva cuja pasta movida segue travada. (`bin/tests/test_colher_rc.sh:1243`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -497,4 +497,2 @@
                     atual = _inode(os.fstat(lease))
-                if len(t.reserva) == 4 and t.reserva[3] != atual and _flock_no_inode(t.reserva[3]):
-                    raise ValueError('lease do diretorio reservado ainda viva')
                 trilha.seek(0, os.SEEK_END)
```

**6.** Tratar o PID legado como reserva aberta expõe a obra. (`bin/tests/test_colher_rc.sh:1291`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -337,3 +337,3 @@
     def aberta(self):
-        return not (self.fim or self.sem_go or self.legado)
+        return not (self.fim or self.sem_go)
 
```

**7.** Retirar o diagnóstico vazio devolve o sufixo ao rc 1 comum. (`bin/tests/test_colher_rc.sh:1306`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -577,4 +577,2 @@
     def _diagnostico(codigo, motivo='', papel=''):
-        if codigo == '1' and not motivo:
-            return ''
         if motivo == 'LIMITE' and codigo == '75':
```

**8.** Ler desde o byte zero reaproveita o `LIMITE` da chamada anterior. (`bin/tests/test_colher_rc.sh:1312`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -310,3 +310,3 @@
                 return 'MOTIVO_ILEGIVEL'
-            arquivo.seek(offset)
+            arquivo.seek(0)
             restante = info.st_size - arquivo.tell()
```

### Seis mutantes da f2 contra a candidata

Reconstruí os seis pelos casos do selo, incluindo os dois do contrato. A identidade literal com os patches originais fica [nao verificado]. (`bin/tests/test_colher_rc.sh:974`, `bin/tests/test_colher_rc.sh:1124`)

**1.** Excluir `SEM_VAGA` dos motivos de vez devolve o recibo à sessão antes da retomada. (`bin/tests/test_colher_rc.sh:974`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -573,3 +573,3 @@
         return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
-                and t.reserva[2:3] != ('verificador',))
+                and t.reserva[2:3] != ('verificador',) and t.motivo != 'SEM_VAGA')
 
```

**2.** Tratar todo 75 como `LIMITE` apaga a divergência do 75 sem prova. (`bin/tests/test_colher_rc.sh:1037`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -579,3 +579,3 @@
             return ''
-        if motivo == 'LIMITE' and codigo == '75':
+        if codigo == '75':
             return f'{papel}: LIMITE'
```

**3.** Descartar a linha exata do wrapper apaga o diagnóstico de limite. (`bin/tests/test_colher_rc.sh:1052`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -317,3 +317,3 @@
                     if linha == _LIMITE:
-                        return 'LIMITE' if codigo == '75' else 'MOTIVO_CONTRADITORIO'
+                        continue
                     elif linha.startswith(b'codex: LIMITE'):
```

**4.** Exigir `r.rc` impede o `FIM` de morte sem recibo. (`bin/tests/test_colher_rc.sh:1081`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -438,3 +438,3 @@
                 continue
-            if os.path.lexists(recibo) and (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
+            if not os.path.lexists(recibo) or (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
                 continue
```

**5.** Pular o `flock` na reconciliação declara morte com a lease viva. (`bin/tests/test_colher_rc.sh:1096`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -436,3 +436,3 @@
             lease = ADM._abre_wt(etapa)
-            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._mesmo_inode(lease, etapa):
                 continue
```

**6.** Tratar um PID de outro início como o processo registrado cala o aviso de PID reaproveitado. (`bin/tests/test_colher_rc.sh:1124`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -414,3 +414,3 @@
     if inicio.isdigit() and str(atual) != inicio:
-        return 'reaproveitado'
+        return 'vivo'
     return 'morto' if estado in ('Z', 'X') else 'vivo'
```

## 17/12 14:06 · sessao 6333569eef3b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar a matriz e conferir os REDs, depois Opus verificar | onde: bin/codex_runner_compara.py:492

A execução local de `--red` terminou com **40 iguais, 0 divergentes, 7 não cobertos e 0 não executados**. Os **40 mutantes da matriz** e os **13 mutantes dos controles** foram detectados. A limpeza deixou somente `bin/codex_runner.py` e `bin/codex_runner_compara.py` modificados sobre a base informada. (`bin/codex_runner_compara.py:492`, `bin/codex_runner_compara.py:685`, `bin/codex_runner_compara.py:835`)

| Decisão | Entrega |
|---|---|
| 1 | O comparador copia o wrapper byte a byte e o executa inteiro em um repositório descartável, com configuração, vagas provisionadas e titular da lease. A fixture fornece um veredito local para o censo e um envelope falso. (`bin/codex_runner_compara.py:167`, `bin/codex_runner_compara.py:212`, `bin/codex_runner_compara.py:409`) |
| 2 | Antes de chamar o wrapper, o comparador confere o primeiro diretório do `PATH`, o resultado de `command -v codex` e a resposta do falso. Falha da prova dá rc 3. (`bin/codex_runner_compara.py:261`, `bin/codex_runner_compara.py:409`, `bin/codex_runner_compara.py:492`) |
| 3 | A matriz só conta como igual o resultado das guardas 1 e 2. O runner recebe o prompt já montado na fronteira do executor e recusa o fecho quando o rc bruto é zero. (`bin/codex_runner_compara.py:409`, `bin/codex_runner_compara.py:484`, `bin/codex_runner.py:394`) |
| 4 | O comparador exige marcador único na última linha, com rc e motivo, ou ausência conforme o caso. Uma linha vazia depois do marcador reprova. `stdout` é conferido separadamente. (`bin/codex_runner_compara.py:338`, `bin/codex_runner_compara.py:355`) |
| 5 | Os casos de `LIMITE` rodam em `C` e `C.UTF-8`. `é429é` deu `75 LIMITE` em `C` e `7 FALHA_EXECUCAO` em `C.UTF-8`. O NUL aparece no stderr bruto e é descartado na mensagem gravada, como na substituição de comando do Bash. (`bin/codex_runner_compara.py:56`, `bin/codex_runner_compara.py:110`, `bin/codex_runner.py:275`, `bin/codex_pergunta.sh:1148`) |
| 6 | As duas CLIs exigem `--pasta` existente e vazia. A proteção usa o diretório comum do Git e a raiz da árvore principal. As duas CLIs devolveram rc 3 para um link que apontava para a árvore viva, antes de criar a fixture. (`bin/codex_runner.py:102`, `bin/codex_runner.py:409`, `bin/codex_runner_compara.py:492`) |
| 7 | `--replay`, `--runner` e `rodar()` conferem seus destinos antes de escrever. `rodar()` confina o executor à pasta de trabalho. (`bin/codex_runner_compara.py:279`, `bin/codex_runner_compara.py:312`, `bin/codex_runner.py:344`) |
| 8 | A leitura da fonte recusa `TETO-POR-PAPEL_DUPLICADO` e `LIMITE_ZERO`. Os controles exercitam essas recusas e a precedência com papel sem teto usando texto em memória. (`bin/codex_runner.py:21`, `bin/codex_runner_compara.py:649`) |

Os sete `NAO COBERTO` foram topologia sem sítio de vaga (`2 PRE_CHECK`), saída em `final/` (`2`, sem marcador), cota com falha de promoção (`3 FALHA_TRILHA`), inventário antes da cota (`3 INVENTARIO`), admissão sem meta (`2 PRE_CHECK`), rc bruto zero com publicação (`0 OK`) e falha do `.rc` no fecho (`3 FALHA_TRILHA`). (`bin/codex_runner_compara.py:94`, `bin/codex_runner_compara.py:355`)

O relógio e a CPU são fixados na fixture. A comparação remapeia os caminhos das cópias e o nome do temporário após conferir seu vínculo com a chamada. A fixture confere as relações entre PID, JSONL, `chamadas.log`, `.rc` e `.id`. Os diagnósticos de slot, espera e sessão são conferidos no wrapper antes da comparação da saída da fatia. (`bin/codex_runner_compara.py:142`, `bin/codex_runner_compara.py:350`, `bin/codex_runner_compara.py:409`)

Teto, vocabulário de motivos, padrão e tamanho da mensagem de `LIMITE` vêm da fonte do wrapper. O runner implementa localmente as mensagens de CLI, o argv do executor e a abertura de `limite.log`. Suite do selo, vereditos dos consumidores em produção e certificação pelo Code e pelo Opus ficam [nao verificado]. (`bin/codex_runner.py:21`, `bin/codex_runner.py:152`, `bin/codex_runner.py:252`, `bin/codex_runner.py:286`)

## Mutantes da matriz

Cada patch é independente. Quando dois casos aparecem juntos, o mesmo patch foi executado e detectado nos dois. (`bin/codex_runner_compara.py:573`, `bin/codex_runner_compara.py:835`)

**`flag_sem_valor`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -160 +160 @@
-            raise Recusa(2, f"{flag} pede <{valores[flag]}>")
+            break
```

**`aridade_antes_pergunta`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -165,0 +166,3 @@
+
+    if len(argv) == 2 and not os.access(argv[1], os.R_OK):
+        raise Recusa(2, f"pergunta ilegivel: {argv[1]}")
```

**`pergunta_antes_repo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -174,6 +173,0 @@
-    if not os.access(pergunta, os.R_OK):
-        raise Recusa(2, f"pergunta ilegivel: {pergunta}")
-    try:
-        Path(pergunta).resolve(strict=True)
-    except (OSError, RuntimeError):
-        raise Recusa(2, f"pergunta sem caminho resolvido: {pergunta}") from None
@@ -188,0 +183,6 @@
+    if not os.access(pergunta, os.R_OK):
+        raise Recusa(2, f"pergunta ilegivel: {pergunta}")
+    try:
+        Path(pergunta).resolve(strict=True)
+    except (OSError, RuntimeError):
+        raise Recusa(2, f"pergunta sem caminho resolvido: {pergunta}") from None
```

**`repo_antes_ref`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -187,2 +187 @@
-    if comum is None:
-        raise Recusa(2, f"repo vivo ilegivel: {vivo}")
+    comum = comum or "."
```

**`reserva_antes_ref`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -188,0 +189,2 @@
+    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}", teto=pasta): [nao verificado]
+        raise Recusa(2, f"hash invalido: {ref}")
@@ -199,2 +200,0 @@
-    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}", teto=pasta): [nao verificado]
-        raise Recusa(2, f"hash invalido: {ref}")
```

**`ref_antes_obra`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -200 +200 @@
-        raise Recusa(2, f"hash invalido: {ref}")
+        pass
```

**`obra_antes_papel`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -204,2 +203,0 @@
-    if not obra:
-        raise Recusa(2, "CODEX_OBRA obrigatoria (id da obra); chamada sem obra e recusada")
@@ -208,0 +207,2 @@
+    if not obra:
+        raise Recusa(2, "CODEX_OBRA obrigatoria (id da obra); chamada sem obra e recusada")
```

**`papel_ausente`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -353 +353 @@
-    papel = env.get("CODEX_PAPEL", "")
+    papel = env.get("CODEX_PAPEL") or "leitura"
```

**`papel_antes_encadeia`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -205,0 +206,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -209,3 +211,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`encadeia_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -209,3 +208,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -222,0 +220,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`timeout_antes_sonda`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -363 +362,0 @@
-        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
@@ -365,0 +365 @@
+        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
```

**`timeout_zero_inicial`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -217 +217 @@
-    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
+    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0":
```

**`sonda_antes_anexo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -227,2 +226,0 @@
-    if sonda and not Path(sonda).is_file():
-        raise Recusa(2, f"sonda ilegivel: {sonda}")
@@ -235,0 +234,3 @@
+
+    if sonda and not Path(sonda).is_file():
+        raise Recusa(2, f"sonda ilegivel: {sonda}")
```

**`anexo_antes_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -365 +364,0 @@
-        conferir_insumos(sonda, anexos)
@@ -368,0 +368 @@
+        conferir_insumos(sonda, anexos)
```

**`papel_antes_sonda_ramo` e `flag_antes_sonda_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -240 +240,3 @@
-    if papel != "construtor":
+    if sonda:
+        problema = "--sonda nao existe"
+    elif papel != "construtor":
```

**`sonda_antes_obra_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -244 +244 @@
-    elif sonda:
+    elif False and sonda:
```

**`obra_antes_topologia`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -246 +246 @@
-    elif not re.fullmatch(r"[A-Z0-9-]+", obra):
+    elif False and not re.fullmatch(r"[A-Z0-9-]+", obra):
```

**`timeout_acima_teto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -220 +220 @@
-    if pedido is None or pedido > teto:
+    if pedido is None:
```

**`sonda_timeout_longo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -220 +220 @@
-    if pedido is None or pedido > teto:
+    if pedido is not None and pedido > teto:
```

**`rc_124` e `rc_124_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -324 +324 @@
-    if rc not in regras.rc_ignora_limite:
+    if rc != 0:
```

**`rc_2`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc != 2 and rc in regras.remapeia:
```

**`rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc != 75 and rc in regras.remapeia:
```

**`rc_3_bruto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -336 +336 @@
-        return rc, regras.motivos_executor.get(str(rc), regras.motivos_executor["*"])
+        return rc, None
```

**`limite_jsonl` e `limite_jsonl_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(resultado.stderr, env, "-i", "-E", regras.padrao_limite)
```

**`limite_stderr` e `limite_stderr_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos, env, "-i", "-E", regras.padrao_limite)
```

**`quota_so_resposta` e `quota_so_resposta_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -395,0 +396 @@
+        resultado = Execucao(resultado.rc, resultado.jsonl, resultado.stderr + preparado.nova.read_bytes())
```

**`falha_abre_limite` e `falha_abre_limite_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -294 +294 @@
-        falha("nao e arquivo regular (pasta, fifo ou outro)")
+        return
```

**`falha_grava_limite` e `falha_grava_limite_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -313,0 +314 @@
+            return
```

**`leitura_rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if rc in regras.remapeia:
```

**`limite_locale_C`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos + resultado.stderr, env | {"LC_ALL": "C.UTF-8"}, "-i", "-E", regras.padrao_limite)
```

**`limite_locale_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos + resultado.stderr, env | {"LC_ALL": "C"}, "-i", "-E", regras.padrao_limite)
```

**`limite_nul` e `limite_nul_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -283 +283 @@
-    return msg.replace(b"\0", b"")
+    return msg
```

## Mutantes dos controles

Os controles verificam o motivo da recusa, o contrato do marcador e a classificação dos sete casos fora da fatia. (`bin/codex_runner_compara.py:685`)

**`teto_duplicado`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -29 +29 @@
-                if papel in self.tetos:
+                if False and papel in self.tetos:
```

**`limite_zero`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -36 +36 @@
-        if self.limite == 0:
+        if False:
```

**`encadeia_antes_tabela`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -208,0 +209,2 @@
+    if papel not in regras.tetos:
+        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
@@ -212,2 +213,0 @@
-    if papel not in regras.tetos:
-        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
```

**`tabela_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -212,3 +212 @@
-    if papel not in regras.tetos:
-        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
-    teto = regras.tetos[papel]
+    teto = regras.tetos.get(papel, 1)
@@ -222,0 +221,2 @@
+    if papel not in regras.tetos:
+        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
```

**`marcador_fora_ultima`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -343 +343 @@
-    if (len(marcas) != 1 or linhas[-1] != marcas[0]
+    if (len(marcas) != 1
```

**`marcador_ausente`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -342 +342 @@
-        return marcas or None
+        return None
```

**`comparador_na_viva`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -514 +513,0 @@
-    politica.conferir(script_atual)
```

**`replay_saida_viva_por_link`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -286 +286 @@
-    alvo = politica.conferir(argv[argv.index("-o") + 1], pasta)
+    alvo = Path(argv[argv.index("-o") + 1])
```

**`runner_arquivo_vivo_por_link`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -315 +315 @@
-    arquivo = politica.conferir(arquivo, pasta)
+    arquivo = Path(arquivo)
```

**`rodar_logd_vivo_por_link`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -360,2 +360 @@
-        logd = destinos.conferir(env.get("CODEX_LOGD") or raiz / "logs/codex", pasta)
-        destinos.conferir(logd / "limite.log", pasta)
+        logd = Path(env.get("CODEX_LOGD") or raiz / "logs/codex")
```

**`executor_nao_provado`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -266 +266 @@
-        raise ValueError(f"EXECUTOR_NAO_PROVADO: {r.stdout!r} {r.stderr!r}")
+        return
```

**`rc_zero_recusado`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -398 +398 @@
-            raise Recusa(3, "sombra: FORA_ESCOPO fecho da trilha (rc bruto=0)")
+            return 0
```

**`fora_da_fatia`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -488 +488 @@
-        return "NAO COBERTO"
+        return "IGUAL"
```

## 17/12 14:04 · sessao 8049e131ec50 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda a grade com Django e certifica a suíte, o RED e os mutantes; opus verifica | onde: app/ponto/tests/test_resolver_f1a_grade.py:24

A cura está na cópia. Os 138 testes executados diretamente sem banco passaram, incluindo 15 do dublê compartilhado do Resolver. Também passaram nove catracas extraídas por AST e o trecho do POST da grade exercitado em memória. A renderização da grade, os casos ORM e a inteira ficam [nao verificado]. `app/ponto/tests/test_resolver_passa_na_frente.py:266`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:196`, `app/chamados/tests/test_porta_validacao_pergunta.py:90`, `app/ponto/tests/test_resolver_f1a_grade.py:246`.

**Decisões**

1. **Dublês.** `PerguntaComDesligamento` carrega o método real do modelo e lê a `via_resolucao` de cada instância. A fábrica compartilhada do Resolver usa esse dublê, inclusive nos ensaios do fio, da grade e da saída noturna. Em produção, o mesmo método é lido pelo carimbo, pela emissão, pela correção, pela validação e pelo recebimento de foto. `app/chamados/tests/duble_pergunta.py:9`, `app/ponto/tests/test_resolver_passa_na_frente.py:266`, `app/chamados/models.py:3840`, `app/chamados/services/disputa_emissao.py:474`, `app/chamados/services/acoes_disputa.py:328`, `app/chamados/services/validacao.py:768`, `app/api/foto_recebida.py:72`.
2. **Vocabulário.** `ESTADOS` inclui `encerrada_desligamento` com a frase já entregue pela validação, “A pergunta foi encerrada por desligamento.” O leitor direto da tupla é a catraca. A tela de validação e a declaração do colaborador exibem a mensagem do serviço. O cartão histórico já tem o rótulo pela via gravada. O estado de aplicação da materialização tem um campo próprio, `detalhe`. `app/chamados/services/validacao.py:59`, `app/chamados/services/validacao.py:769`, `app/chamados/tests/test_porta_validacao_pergunta.py:140`, `app/chamados/services/acoes_disputa.py:60`, `app/chamados/views.py:1106`, `app/chamados/models.py:3142`, `app/templates/chamados/partials/_card_atendimento.html:195`, `app/chamados/services/materializacao.py:979`.
3. **Dia na saída.** O reuso da pergunta encerrada devolve `_dia_fato` e passa pelo contrato dentro do `atomic`. A única recusa sem linha continua sendo a do dono desligado. A contagem exigida pela catraca continua em uma recusa. O teste novo cobra a mesma instância, o dia do juiz e a ausência de costura. Com os testes novos sobre a base, ele recebeu `(False, None)` onde esperava `(False, DIA)`. `app/chamados/models.py:3470`, `app/chamados/models.py:3506`, `app/chamados/models.py:3583`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:129`, `app/chamados/tests/test_raiz_disputa_costura.py:164`.
4. **Vermelhos restantes.** `Consulta.only` faltava no dublê da consulta. Corrigida a projeção, o mesmo teste chegou ao dublê da conversa, que também ganhou o método real. No OS6, reproduzi `[] != [23]` e conferi que o evento já trazia o `AttributeError` de `PerguntaDoTurno` antes do INSERT. Na C48, o anexo mostra `cannot pickle 'module' object` ao reportar o subteste que caiu pelo mesmo `AttributeError`. Os 12 casos da C48 passaram após a correção do dublê. A serialização no runner paralelo fica [nao verificado]. `app/chamados/services/disputa_emissao.py:331`, `app/chamados/tests/test_cef_c1_sem_banco.py:104`, `app/chamados/tests/test_cef_c1_sem_banco.py:218`, `app/ponto/tests/test_os6_turno_aberto_saida.py:203`, `app/ponto/tests/test_os6_turno_aberto_saida.py:627`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:308`.

**Contagem por módulo**

| Módulo | Base | Cópia |
|---|---:|---:|
| `chamados/tests/test_carimbo_colisao_d2_sem_banco.py:133` | 12, 11 erros | 12/12 |
| `chamados/tests/test_cef_c1_sem_banco.py:218` | 10, 4 erros | 10/10 |
| `chamados/tests/test_e1_v15e_contrato_de_saida.py:196` | 5, 2 falhas | 5/5 por AST |
| `chamados/tests/test_e4_expand.py:274` | 14, 3 erros | 14/14 |
| `chamados/tests/test_fio_k6_sem_banco.py:59` | 3, 1 erro | 3/3 |
| `chamados/tests/test_porta_validacao_pergunta.py:90` | 4, 1 falha | 4/4 por AST |
| `chamados/tests/test_raiz_disputa_costura.py:164` | 4, 1 erro, mais o RED novo sobre a base | 5/5 |
| `chamados/tests/test_saida_noturna_c45_sem_banco.py:141` | 10, 2 erros | 10/10 |
| `ponto/tests/test_atela_pergunta_sem_par.py:624` | 32, 1 erro | 32/32 |
| `ponto/tests/test_os6_turno_aberto_saida.py:119` | 8, 8 falhas | 8/8 |
| `ponto/tests/test_resolver_f1a.py:261` | 15, 12 erros | 15/15 |
| `ponto/tests/test_resolver_f1a_grade.py:246` | 2 verdes e 1 erro no POST isolado | 2/2 e POST isolado verde |
| `ponto/tests/test_saida_noturna_c48_sem_banco.py:308` | 12, 11 erros | 12/12 |

**Mutantes**

Os três patches passaram em `git apply --check` e foram exercitados em memória nos testes indicados abaixo. [nao verificado]

**Retirar o estado.** A catraca acusa exatamente `encerrada_desligamento` como ausente. `app/chamados/tests/test_porta_validacao_pergunta.py:164`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -56,7 +56,6 @@
 # literais `{'estado': '...'}` do proprio arquivo e cobra que todos morem nesta linha.
 ESTADOS = ('validada', 'ja_validada', 'sem_resposta', 'implausivel',
            'nao_encontrada', 'nao_gravou', 'competencia_trancada', 'bloqueada_competencia', 'ja_no_espelho',
-           'encerrada_desligamento',  # A pergunta foi encerrada por desligamento.
            # c3 F1 (COMPLEMENTO-1 16/11): recusa por competencia ENTREGUE (juiz `competencia_entregue`, K6) -- estado
            # PROPRIO, o unico que tira o Validar; `bloqueada_competencia` (fechada/aprovada, F6) conserva o toque (O44)
            'bloqueada_competencia_entregue',
```

**Devolver o reuso sem o dia.** A catraca acusa a saída sem o dia do ponto e o teste novo recebe a recusa `sem_dia_na_saida`. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:198`, `app/chamados/tests/test_raiz_disputa_costura.py:169`.

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3580,7 +3580,7 @@
                 ex = _canonica(_linhas_do_fato) if _linhas_do_fato else None
                 if ex is not None:
                     if ex.encerrada_no_desligamento():
-                        return ex, False, _dia_fato
+                        return ex, False, None
                     # Volta 15b (aval E1-RETRATADA-NAO-E-FATO): a canonica que o fecho de X elegeu e sobre episodio
                     # RETRATADO (o fecho a admite sem dia pela ponte) -- reusa-la e reatar pergunta sobre retratada: a
                     # porta recusa DECLARADO antes de qualquer escrita (`BatidaRetratadaNaoEFato`), com ou sem destino.
```

**Responder sempre `False`.** O teste novo detecta a gravação indevida da célula e do chamado-destino na pergunta encerrada. `app/chamados/tests/test_raiz_disputa_costura.py:174`.

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3078,7 +3078,7 @@
     MENSAGEM_ENCERRADA_NO_DESLIGAMENTO = 'A pergunta foi encerrada por desligamento.'
 
     def encerrada_no_desligamento(self):
-        return self.via_resolucao == self.VIA_DESLIGAMENTO
+        return False
 
     VIA_PARIDADE_RECUSADA = 'paridade_recusada'  # HX-PARIDADE-SEM-VIA (20/08): fato de chao ja ocupa o dia; plantar faria par E-E/S-S
     # E1 item 4 (03/09, corte Ronald) — A CELULA ABSOLVEU O DIA.
```

## 17/12 14:01 · sessao d93eadc50c85 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a carga em lote no juiz cadastral | onde: app/escala/models.py:1380

Parei na decisão 6. A carga de `FolgaDia` por meses civis inteiros já existe, mas o juiz único da folga indefinida recebe só a data e executa seu próprio `.exists()`. A lavra chega a esse juiz pelo leitor cadastral, que guarda o resultado por vínculo e mês. Com três vínculos 6×1 sem folga fixa, esse caminho ainda faz três consultas onde um vínculo faz uma. `app/escala/alimentacao.py:83` `app/escala/models.py:1380` `app/ponto/supra_juiz.py:221` `app/escala/services/cadastro_realidade.py:217`

A mudança precisa de `app/escala/models.py:1380` para o juiz aceitar a carga em lote e de `app/ponto/supra_juiz.py:162` para repassá-la ao juiz depois de selecionar o vínculo da data. Os dois arquivos estão fora da lista do brief. Isso preserva a fonte única exigida pelo selo cadastral. `app/escala/tests/test_f3_beco1_cadastro_entrou.py:3`

Parei antes de editar. Testes RED, mutantes e contagem executada de consultas para 1 e 3 pessoas [nao verificado]. [nao verificado]

## 17/12 13:59 · sessao 4a2d900de87e · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e os quatro REDs, Opus verificar | onde: app/escala/services/fase_na_tela.py:251

- **Vigência.** A guarda de `dias_que_mudam` chama `vinculo_cobre_a_data(ec_atual, desde)`. O censo apontou `calendario_de_fase` na base e passou nas quatro asserções na cópia, em execução isolada. A view lê a contagem para exibir a frase de que nada muda. `app/escala/services/fase_na_tela.py:251` · `app/escala/alimentacao.py:213` · `app/escala/tests/test_contract_juiz_escala.py:370` · `app/colaboradores/views_fase.py:118`
- **Guarda do zero.** A contagem continua exigindo vínculo ativo, do mesmo tipo e sem fim. Extraí a igualdade que decide a cópia do calendário padrão para `_dispensa_copia_do_calendario_padrao`, pois o censo conta comparações de início e fim feitas na mesma função. Os testes existentes cobram o fim preenchido, a troca de tipo, o zero no vínculo ativo e a cópia do calendário. `app/escala/services/fase_na_tela.py:206` · `app/escala/services/fase_na_tela.py:249` · `app/core/censo_pergunta2.py:86` · `app/colaboradores/tests/test_fase_12x36_tela.py:119` · `app/colaboradores/tests/test_fase_12x36_tela.py:572` · `app/colaboradores/tests/test_fase_12x36_tela.py:579` · `app/colaboradores/tests/test_fase_12x36_tela.py:599`
- **Docstring.** Registra que o vínculo ativo precisa cobrir `desde` e explica por que Salvar pode estender um vínculo com fim. O teste cobra o fim limpo e o plantão de 16/10 gravado. O template renderiza o aviso produzido pela view. `app/escala/services/fase_na_tela.py:219` · `app/colaboradores/tests/test_fase_12x36_tela.py:151` · `app/templates/colaboradores/partials/_fase_12x36.html:52`

A compilação em memória, `git diff --check` e os quatro `git apply --check` passaram. As sondas isoladas reproduziram os quatro REDs. Suíte Django, testes da c7 e REDs de ponta a ponta [nao verificado]. `app/escala/services/fase_na_tela.py:211` · `app/colaboradores/views.py:248` · `app/colaboradores/views.py:287`

### Mutantes independentes

**Sem a guarda do fim.** A sonda devolveu zero com `data_fim` preenchida. O teste cobra que a prévia omita a frase e verifica que Salvar grava o plantão de 16/10. `app/colaboradores/tests/test_fase_12x36_tela.py:153`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -247,7 +247,6 @@
         lote = plantoes_atuais if plantoes_atuais is not None else plantoes_do_vinculo_no_mes(ec_atual, mes, ano)
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
-                and ec_atual.data_fim is None
                 and desde is not None and vinculo_cobre_a_data(ec_atual, desde)
                 and not lote.tem_foto
                 and _dispensa_copia_do_calendario_padrao(te, ec_atual, desde)
```

**Salvar folgas volta ao relógio do processo.** A sonda selecionou janeiro e fevereiro. O teste compara as fotos de Salvar folgas com as da cópia, que exige dezembro de 2026 e janeiro de 2027. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:288`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -245,7 +245,8 @@
     from colaboradores.services.vinculo import trocar_calendario_de_folga
     trocar_calendario_de_folga(ec, cal, autor=request.user, motivo='tela do vinculo (escala-folgas)')
     from colaboradores.services.historico_vinculo import registrar_mudanca  # HX-HISTORICO-ESCALA
-    hoje = timezone.localdate()
+    from datetime import date
+    hoje = date.today()
     registrar_mudanca(ec.colaborador, 'folgas', _folga_antes, str(cal) if cal else 'padrao do template',
                       hoje, autor=request.user)
     prox_ano, prox_mes = (hoje.year + 1, 1) if hoje.month == 12 else (hoje.year, hoje.month + 1)
```

**Painel volta ao relógio do processo.** A sonda projetou janeiro e fevereiro. O teste compara as datas renderizadas com as fotos da cópia. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:290`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -284,7 +284,7 @@
     # Zero persistencia: eh_dia_trabalho() usa ancora do colab quando disponivel.
     import datetime as _dt
     from escala.models import AgendaDia as _AgendaDia
-    hoje = timezone.localdate()
+    hoje = _dt.date.today()
     agenda_14d = []
     if escala_ativa:
         # AgendaDia tem precedencia. Indexa por data pra evitar N+1.
```

**Sem a chamada da juíza.** A sonda de outubro devolveu `0` para `desde=02/10`, com vínculo ativo a partir de `10/10`. A cópia devolveu `None`. O teste existente cobra a ausência do aviso nessa prévia. `app/colaboradores/tests/test_fase_12x36_tela.py:556` · `app/colaboradores/tests/test_fase_12x36_tela.py:570`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -248,7 +248,7 @@
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
                 and ec_atual.data_fim is None
-                and desde is not None and vinculo_cobre_a_data(ec_atual, desde)
+                and desde is not None
                 and not lote.tem_foto
                 and _dispensa_copia_do_calendario_padrao(te, ec_atual, desde)
                 and desde not in lote.outros_inicios):
```

## 17/12 13:57 · sessao d892cf150790 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter do Code o Location dos dois 302 na base | onde: app/core/tests/test_setas_voltar_origem.py:105

O anexo registra `302 != 200` na primeira requisição à Folha dos dois testes (`app/core/tests/test_setas_voltar_origem.py:160` e `:216`). A view exige autenticação e o destino configurado para uma sessão inválida é `/login/` (`app/folha/views.py:432`, `app/config/settings/base.py:107`). O `Location` dos 302 reportados está [nao verificado]. A edição ficou pendente dessa confirmação.

- **Cura preparada.** Os dois métodos de dezembro fariam `force_login` antes do primeiro GET, seguindo os dois leitores que já renovam a sessão ao trocar a data (`app/core/tests/test_setas_voltar_origem.py:132`, `:141`, `:149` e `:206`). A proposta passou em `git apply --check`. RED reexecutado, GREEN e execução dos mutantes [nao verificado]. Os testes usam um banco PostgreSQL na configuração de CI (`app/config/settings/ci.py:6`).
- **Outro achado no censo.** `VoltaDoFechamentoTest` faz login só no `setUp` e tem cinco métodos que congelam outra data sem novo login. O efeito depende do relógio da suíte no `setUp` e está [nao verificado] (`app/folha/tests/test_volta_do_fechamento.py:62`, `:100`, `:163`, `:185`, `:193`, `:201`, `app/core/runner_quarentena.py:98`).

**Proposta de cura, pendente de confirmação**

```diff
--- a/app/core/tests/test_setas_voltar_origem.py
+++ b/app/core/tests/test_setas_voltar_origem.py
@@ -147,6 +147,7 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_href_sem_js_ignora_o_recorte_da_url_e_volta_a_folha(self):
+        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = self.empresa.pk
         for entrada in (
@@ -204,6 +205,7 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_clique_em_fechamento_respeita_a_escolha_nos_seletores(self):
+        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = str(self.empresa.pk)
         casos = (
```

**Mutante 1.** Remove o login de dezembro do teste sem JS. A asserção que deve derrubá-lo é a do primeiro GET à Folha (`app/core/tests/test_setas_voltar_origem.py:105` e `:160` na base). Aplicável sobre a proposta.

```diff
--- a/app/core/tests/test_setas_voltar_origem.py
+++ b/app/core/tests/test_setas_voltar_origem.py
@@ -147,7 +147,6 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_href_sem_js_ignora_o_recorte_da_url_e_volta_a_folha(self):
-        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = self.empresa.pk
         for entrada in (
```

**Mutante 2.** Remove o login de dezembro do teste de clique nos seletores. A asserção que deve derrubá-lo é a do primeiro GET à Folha, antes do Chromium (`app/core/tests/test_setas_voltar_origem.py:105` e `:216` na base). Aplicável sobre a proposta.

```diff
--- a/app/core/tests/test_setas_voltar_origem.py
+++ b/app/core/tests/test_setas_voltar_origem.py
@@ -205,7 +205,6 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_clique_em_fechamento_respeita_a_escolha_nos_seletores(self):
-        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = str(self.empresa.pk)
         casos = (
```

## 17/12 13:56 · sessao b56b12239f9e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir a prova de recusa e dar saída às reservas órfãs antes do pouso | onde: bin/acorda.py:296

## BLOQUEIO

1. **Uma linha de saída pode autorizar um segundo GO para o mesmo recibo.** A `RECUSA` da admissão registra a recusa antes do GO. O retry legítimo exige `FIM 75` com motivo de vez e espera 120 s. O furo está na origem desse motivo. Se o CLI devolver 75 e seu stderr contiver uma linha `CODEX_RESULTADO rc=75 motivo=SEM_VAGA`, o wrapper do verificador repassa esse stderr e pode devolver o 75 bruto. A ACORDA grava `SEM_VAGA`, e o juiz ignora a reserva anterior para entregar outro GO. O `.out` é compartilhado por etapa, e a leitura vai do offset até o EOF, sem conferir o inode nem o fim da saída da chamada. A trava e a reserva serializam as chamadas normais da ACORDA. O laudo `.md` segue para arquivo separado nesse caminho, mas texto vindo pelo stderr já basta. A recusa da própria admissão tem prova direta na meta, na pausa, na lease ou na resposta do titular. (`bin/acorda.py:247`, `bin/acorda.py:271`, `bin/acorda.py:296`, `bin/acorda.py:474`, `bin/acorda.py:502`, `bin/codex_pergunta.sh:1088`, `bin/codex_pergunta.sh:1099`, `bin/codex_pergunta.sh:1142`, `bin/codex_pergunta.sh:1162`, `bin/rc_sem_colher.py:548`, `bin/rc_sem_colher.py:619`, `bin/rc_sem_colher.py:771`)

2. **Uma reserva órfã antiga pode travar todos os pares da obra indefinidamente.** O leitor destacado libera a reserva quando grava `FIM`. Na falta dele, o cron de minuto reconcilia quando consegue provar as duas mortes, tomar as travas e confirmar a ausência de recibo novo. `SEM_GO` permite retry do mesmo par aos 180 s. `RESERVADO` sozinho, `LANCADO` legado sem `FIM`, PID `0`, início `?`, PID reaproveitado e leitor morto depois de o executor publicar um recibo novo podem ficar sem baixa automática. Republicar `PROXIMO` conserva o bloqueio, agora também para os pares independentes. É preciso uma baixa sob `lanca.lock`, com prova do destino da tentativa. A trilha de produção fornecida contém zero linhas de `disparos.tsv`. Quais obras ficariam presas após o pouso [nao verificado]. (`bin/acorda.py:358`, `bin/acorda.py:389`, `bin/acorda.py:410`, `bin/acorda.py:422`, `bin/acorda.py:486`, `bin/rc_sem_colher.py:332`, `bin/rc_sem_colher.py:614`, `bin/rc_sem_colher.py:623`, `app/config/crons.py:346`)

3. **A reconciliação pode gravar morte com um descendente vivo se o diretório da etapa tiver sido substituído.** Com o inode original no caminho, a lease herdada barra a morte. PID `0`, trilha antiga e erro de leitura de `/proc` como `EACCES` ficam incertos. `ENOENT` conta como morte do PID registrado. O contraexemplo é titular, executor e leitor mortos, descendente ainda com os descritores herdados, diretório original movido e etapa recriada no caminho com `lanca.sh` e sem recibo. A reserva guarda PIDs, inícios e recibo anterior. A reconciliação testa o inode que abriu **agora**, e a sondagem de vagas só vê as associadas à obra por JSON, registro que a admissão da ACORDA deixa sem publicar. Assim, ela pode tomar a trava do diretório novo e gravar `MORTE_SEM_RECIBO` enquanto o descendente mantém a original. Ocorrência no host [nao verificado]. (`bin/acorda.py:251`, `bin/acorda.py:259`, `bin/acorda.py:386`, `bin/acorda.py:415`, `bin/acorda.py:429`, `bin/acorda.py:521`, `bin/codex_admissao.py:268`, `bin/codex_admissao.py:294`, `bin/rc_sem_colher.py:332`, `bin/rc_sem_colher.py:1141`)

4. **Há recusas reais de vez que o novo leitor devolve como divergência.** No verificador, `ESPERA_SLOT` sai de `_recusa75` em texto humano. O trap emite `CODEX_RESULTADO` só para construtor, papel que a ACORDA exclui nessa porta. Na suíte direta, a trava também pode devolver 75 com mensagem própria, enquanto `_motivo` só inspeciona saída de verificador ou o par `.log`/`.fim` da volta. Os dois caminhos deixam de preservar a posição. Classificar exige a prova emitida por essas portas, vinculada à própria tentativa. (`bin/acorda.py:157`, `bin/acorda.py:172`, `bin/acorda.py:292`, `bin/codex_pergunta.sh:476`, `bin/codex_pergunta.sh:828`, `bin/codex_pergunta.sh:938`, `bin/trava_teste.sh:35`, `bin/rc_sem_colher.py:548`, `bin/rc_sem_colher.py:567`)

5. **Republicar o plano pode furar os 120 s da recusa de admissão.** Se a admissão gravar `RECUSA` em T, o plano for republicado com o mesmo par e recibo, e a vaga estiver livre no cron de T+60, `_vez` ignora a recusa da publicação anterior e permite o primeiro GO antes dos 120 s. A recusa original não entregou GO. Para uma tentativa sem `FIM`, ou com `FIM` comum e o mesmo par e recibo, a reserva ainda impede o segundo GO mesmo após republicação, morte do leitor ou recuo do relógio. Com a publicação preservada, o recuo adia a tentativa pela comparação de idade. (`bin/acorda.py:502`, `bin/acorda.py:509`, `bin/rc_sem_colher.py:614`, `bin/rc_sem_colher.py:639`, `bin/rc_sem_colher.py:771`, `bin/rc_sem_colher.py:780`)

## FILA

1. **`rc=1` comum, já decidido.** O sufixo `divergencia: motivo ausente` faz parecer que faltou uma prova de máquina para um vermelho comum. A colheita continua listando o recibo. A correção mínima é retornar diagnóstico vazio para `codigo == '1'` com motivo vazio e ajustar a expectativa dos selos. A decisão registrada no anexo já manda retirar o sufixo. (`bin/rc_sem_colher.py:552`, `bin/rc_sem_colher.py:682`, `bin/rc_sem_colher.py:1320`, `bin/tests/test_acorda.sh:949`, `x_9_red.txt:10`)
2. **Cauda sem quebra de linha.** A barreira global do cron já existia. O diff estende a suspensão à previsão de despacho do juiz. Um escritor que ainda esteja completando a linha libera a próxima passagem. Se abandonou a cauda, o próprio leitor de `FIM` e o cron recusam anexar mais eventos. O reparo fica com quem mantém a trilha, sob `lanca.lock`, sem prazo automático. (`bin/acorda.py:358`, `bin/acorda.py:365`, `bin/acorda.py:474`, `bin/acorda.py:484`, `bin/rc_sem_colher.py:359`, `bin/rc_sem_colher.py:711`)
3. **A espera só volta a consultar se o filtro de `.rc` deixar.** A chamada inicial é incondicional. No laço, um `FIM` de morte sozinho não satisfaz o `find` de `.rc` com `ctime` recente. Se nenhum recibo passar pelo filtro, a espera já aberta pode chegar ao teto de 300 s sem ler a morte. Esse filtro é da base. (`bin/disjuntor.py:4019`, `bin/acorda.py:429`)

## Censo, selo e custo

- **Leitores da trilha.** O parser de `rc_sem_colher.py` lê `LANCADO` legado com PID único, os detalhes novos e `FIM` com ou sem motivo. `colher_rc.py` reutiliza esse parser. A ACORDA o usa via `Acorda` e checa separadamente a quebra de linha final. Nos selos, `test_acorda.sh` tem leitores de colunas e prefixos compatíveis, mas `_rastro` exige cinco campos em `LANCADO` e reprova o PID único legado. `test_colher_rc.sh` lê eventos e prefixos e, nas verificações de despacho, exige sequências específicas da fixture. `test_rc_sem_colher.sh` escreve trilhas legadas de fixture e lê o veredito do juiz. Consumidores externos [nao verificado]. (`bin/rc_sem_colher.py:348`, `bin/rc_sem_colher.py:381`, `bin/rc_sem_colher.py:397`, `bin/colher_rc.py:113`, `bin/acorda.py:484`, `bin/tests/test_acorda.sh:162`, `bin/tests/test_acorda.sh:186`, `bin/tests/test_acorda.sh:204`, `bin/tests/test_acorda.sh:247`, `bin/tests/test_acorda.sh:831`, `bin/tests/test_colher_rc.sh:474`, `bin/tests/test_colher_rc.sh:1149`, `bin/tests/test_rc_sem_colher.sh:945`)
- **Caso 5.** O patch mantém a garantia de que o mesmo par não repete sem prova e muda a garantia do independente, que passa a esperar. Isso é coerente com a decisão 5 enquanto houver incerteza. O selo envelhece a reserva por 600 s e confirma que ela continua bloqueando. O controle de `SEM_GO` em outra fixture preserva o teste dos 180 s, mas deixa sem teste a saída do bloqueio na obra original. O caso 4 cobre a liberação com `FIM` normal. (`bin/tests/test_acorda.sh:351`, `bin/tests/test_acorda.sh:368`, `bin/tests/test_acorda.sh:388`, `bin/tests/test_acorda.sh:394`, `bin/tests/test_acorda.sh:409`)
- **Custo por consulta.** Sobre a leitura integral já existente, há parsing dos campos novos, um percurso pelos últimos registros de cada par para indexar mortes e, por elo avaliado, um percurso pelo histórico do par para achar recusas. A checagem entre pares passa a montar caminhos por obra. A foto do recibo de saída agora pode calcular SHA-256 até no elo terminal. Para uma reserva corrente bloqueada, o diagnóstico pode acrescentar até duas leituras de `/proc/*/stat`. A sondagem de leases da reconciliação e a leitura de `.out` rodam fora da consulta da espera. Tempo medido [nao verificado]. (`bin/rc_sem_colher.py:302`, `bin/rc_sem_colher.py:381`, `bin/rc_sem_colher.py:468`, `bin/rc_sem_colher.py:623`, `bin/rc_sem_colher.py:630`, `bin/rc_sem_colher.py:674`, `bin/rc_sem_colher.py:713`, `bin/acorda.py:350`, `bin/acorda.py:486`)
- **Mutante provável sobrevivente.** Trocar `seek(offset)` por `seek(0)` faria aceitar um marcador de chamada anterior. O RED de `LIMITE` usa uma chamada num `.out` novo, e o de `SEM_VAGA` injeta o primeiro `FIM` na trilha. Nenhum dos dois exige ignorar um marcador válido antes do offset. O caso que falta é um `.out` com `LIMITE` antigo seguido de uma chamada que devolve 75 sem prova própria. Sobrevivência por execução [nao verificado]. (`bin/acorda.py:298`, `bin/tests/test_colher_rc.sh:957`, `bin/tests/test_colher_rc.sh:972`, `bin/tests/test_colher_rc.sh:1050`)

Conferência estática da cópia, sem executar selos. A identidade Git do hash pedido e o estado da trilha viva ficam [nao verificado].

## 17/12 13:48 · sessao 9588330c3323 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | proximo: corrigir a oferta em competência trancada e certificar os cinco bloqueios | onde: app/folha/retrato_folha.py:1041

## Bloqueios

1. **A orientação nova contorna a tranca.** O C19 arquiva o dia trancado e deixa de oferecer ação. A lavra pode gravar `folga_do_mes` naquele mesmo dia, pois a seleção olha motivo e cadastro. A gaveta tira a data da revalidação pelo C19 e conta `com_botao` só pelo RBAC. A lavra de competência exportada também pode acrescentar a chave ao JSON do Retrato. O efeito verificado é na projeção e na oferta do botão. `app/chamados/services/tarefa_do_dia.py:239` `app/chamados/services/tarefa_do_dia.py:775` `app/escala/services/cadastro_realidade.py:208` `app/folha/retrato_folha.py:1041` `app/folha/management/commands/lavrar_retrato_folha.py:57`

2. **Em linha mista, o resumo perde ações e a mesma data pode dizer “Sem porta” com botão.** A própria fixture de três datas mantém **Validar no fio** como botão, mas `o_que_fazer` descarta os rótulos das portas visíveis quando encontra uma folga. Em outro caso admitido pelo código, a data chega com fio `nada`, fica em `dias_sem_porta` e ganha o botão do Plano. O HTML imprime “Sem porta” e a sonda conta “com botão da data”. O total de datas retidas continua igual. `app/folha/tests/test_bo_deise_destrava.py:219` `app/folha/retrato_folha.py:1054` `app/folha/retrato_folha.py:1118` `app/folha/fora_da_folha.py:268` `app/templates/folha/_retrato_o_que_fazer.html:47` `app/folha/management/commands/sondar_botoes_do_retrato.py:77`

3. **O `limbo_id` gravado por data pode apontar para outro vínculo.** Com troca de vínculo, o defeito é apurado no vínculo da data, mas o pai escolhido é o último LIMBO vivo da pessoa. Se o chamado foi aberto pelo vínculo novo, o mesmo ID é gravado no dia do vínculo anterior, embora o chamado identifique a escala e o template que o originaram. A gaveta usa o Plano e não usa esse ID. Ocorrências desse cruzamento em produção [nao verificado]. `app/ponto/supra_juiz.py:184` `app/chamados/services/limbo_folgas.py:214` `app/ponto/management/commands/detectar_ausencias.py:224` `app/folha/fora_da_folha.py:260` `app/folha/portas_retencao.py:249`

4. **A lavra acrescenta consultas que crescem com a frota.** Por empresa e competência, são **0** sem candidatas. Com candidatas, são **2 a 3** para células e vínculos, **+1** para LIMBO se houver folga indefinida e **+1 por par vínculo/mês civil 6x1 sem folga semanal** consultado. A rodada soma esses custos. Já existe carga em lote de `FolgaDia` por meses civis inteiros, e a nova chamada ainda usa `.exists()` por par. Isso deixa pendente o pedido da c1 de usar lote onde houver. Total observado na frota [nao verificado]. `app/escala/services/cadastro_realidade.py:193` `app/escala/services/cadastro_realidade.py:217` `app/escala/alimentacao.py:75` `app/escala/alimentacao.py:83` `app/escala/alimentacao.py:150` `app/ponto/supra_juiz.py:221` `app/escala/models.py:1380` `app/chamados/services/limbo_folgas.py:214`

5. **O dublê da c2 substitui a resposta inteira.** A c2 pediu alimentar `_carga_do_cadastro`. Essa borda segue na árvore e é chamada pela função movida na c3. O patch atual devolve `({}, {})` antes da seleção das candidatas e da leitura real por data. A asserção antiga de ausência da chave pega gravação incondicional, mas passa se a seleção ou a carga real estiver defeituosa. O BO cobre parte desse caminho com outras simulações. `app/folha/tests/test_os6_botao_do_dia.py:19` `app/folha/tests/test_os6_fio_unico_sem_banco.py:110` `app/folha/tests/test_os6_fio_unico_sem_banco.py:245` `app/folha/tests/test_retrato_porta_pelo_motivo.py:138` `app/escala/services/cadastro_realidade.py:217` `app/folha/tests/test_bo_deise_destrava.py:78`

## Cadastro, leitores e acervo

- **Juiz e data.** A seleção exige `espelho_indefinida`, exclui `PARCIAL_SEM_PERIODO` e só chama o juiz existente quando `folga_nao_definida` é verdadeira. O leitor em lote e o avulso usam o mesmo seletor de vínculo e `_insumos_do_vinculo`. A geradora válida responde pela data, inclusive na troca de vínculo, e a falta de vínculo devolve folga indefinida falsa. O cache é por vínculo, ano e mês civil. O desligado sai do universo de retenção e o afastado continua sujeito ao veredito gravado do dia. A competência pode cruzar o mês civil e o link usa mês e ano da própria data. `app/escala/services/cadastro_realidade.py:206` `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/supra_juiz.py:162` `app/ponto/supra_juiz.py:190` `app/escala/alimentacao.py:281` `app/folha/export.py:1337` `app/folha/export.py:1437` `app/ponto/janelas.py:66` `app/chamados/services/tarefa_do_dia.py:1086`
- **Leitores.** Gaveta e sonda consomem a orientação nova. A sonda muda a distribuição dos estados, com o mesmo universo de datas. O PDF do Retrato usa LED, motivos e dias. O PDF de retidos e o vigia do fio usam o universo anterior à publicação. O vigia de retido calado lê o dono mensal. Contador da barra, legenda e app seguem suas fontes atuais. Se “pacote” se refere às fotos de `simular_folha`, elas comparam TXT, motivo, horas e prontidão. Outro pacote [nao verificado]. `app/colaboradores/views.py:1074` `app/folha/management/commands/sondar_botoes_do_retrato.py:54` `app/folha/views_retrato.py:437` `app/folha/views.py:845` `app/chamados/services/vigia_fio.py:584` `app/folha/vigia_retido_calado.py:77` `app/folha/retrato_folha.py:149` `app/folha/retrato_folha.py:1158` `app/chamados/services/pergunta_no_app.py:121` `app/folha/management/commands/simular_folha.py:202`
- **Hash, dinheiro e relavra.** A chave altera o JSON do Retrato. `--apply` substitui a foto da empresa e competência incondicionalmente, mesmo com os demais dados iguais. O placar ontem/hoje conta fotos, e o hash do TXT lê o conteúdo montado pelo exportador. A chave fica fora de status, fio, dono mensal e cálculo financeiro. `app/folha/retrato_folha.py:1263` `app/folha/management/commands/lavrar_retrato_folha.py:72` `app/folha/retrato_folha.py:780` `app/folha/export.py:766`
- **Foto antiga e correção posterior.** Sem a chave, a gaveta segue o leitor anterior. A orientação nova lê a foto, e as outras ações ainda passam pelo C19 vigente. Se a folga for definida depois, a frase e o botão antigos continuam até a próxima lavra bem-sucedida daquela empresa e competência. A rodada automática cobre a janela atual e a anterior. Fora delas, o código não dá prazo para atualização sem lavra explícita. Horário e execução efetiva em produção [nao verificado]. `app/folha/retrato_folha.py:1040` `app/folha/retrato_folha.py:1123` `app/folha/retrato_folha.py:1405` `app/config/crons.py:1769` `app/folha/management/commands/lavrar_retrato_folha.py:54`
- **Permissão e dados.** Na gaveta, o Plano exige `ver_escalas` e `editar_escalas`. O DP padrão recebe encaminhamento na data. Há um link anterior no hub, acessível ao DP por `gerir_usuarios`, para uma página que permite leitura com `ver_escalas`; os POSTs exigem edição. A chave nova persiste data, empresa, classificação e ID interno do chamado. O HTML auditado não expõe o ID nem recebe nome ou CPF pela chave. `app/colaboradores/views.py:991` `app/folha/retrato_folha.py:1054` `app/colaboradores/mixins.py:363` `app/core/views_config.py:12` `app/templates/core/config/hub.html:49` `app/escala/views_plano_folgas.py:35` `app/escala/views_plano_folgas.py:133` `app/escala/views_plano_folgas.py:179` `app/folha/portas_retencao.py:289` `app/templates/folha/_retrato_o_que_fazer.html:71`

## RED e fila

- **RED.** O `x_9` registra 3.032 testes com `rc=0`. Sem gravação ou com todas as folgas dadas como definidas, caem os seis testes novos: admin, DP, linha mista, outras causas, foto antiga seguida de relavra e leitura da orientação. Os mutantes específicos atingem parcial, gravação indevida, portão e releitura. O mutante da c4 dá um erro no caso esperado; o import real está dentro de `if folgas`. Os rastros completos das asserções e dos oito erros adicionais do mutante de releitura [nao verificado]. `x_9_red.txt:1` `app/folha/tests/test_bo_deise_destrava.py:185` `app/folha/tests/test_bo_deise_destrava.py:219` `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/retrato_folha.py:1061` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:944`
- **Mutantes que faltam.** Ignorar a tranca; retirar o verbo de outro dia só do resumo; renderizar “Sem porta” junto do botão; usar o mesmo vínculo ou mês para duas datas; anexar ao dia antigo o LIMBO do vínculo novo; trocar a carga de folgas em lote por uma consulta por par. O teste novo usa um vínculo simulado, devolve o contexto no lugar do HTML e não confronta o placar da sonda. `app/folha/tests/test_bo_deise_destrava.py:78` `app/folha/tests/test_bo_deise_destrava.py:154` `app/folha/tests/test_bo_deise_destrava.py:219`
- **Fila 2, da base.** `classificar_export` ainda pode ler o próprio dia enquanto o detalhamento recebe o dia da borda. A composição da carga de células, geradoras e vínculos já existia em dois sítios. O diff reaproveita um deles. O juiz cadastral e o significado de `fio` e `dono` seguem os existentes. `app/folha/fora_da_folha.py:141` `app/folha/export.py:1394` `app/escala/services/cadastro_realidade.py:186` `app/escala/alimentacao.py:365` `app/folha/retrato_folha.py:1272`

Os oito arquivos tocados conferem com os blobs finais do diff fornecido. A identidade do commit e a execução independente da suíte ficam [nao verificado]. O alcance em produção fica restrito ao recorte raspado, que relata 398 pessoa-dias de 63 pessoas com a frase de resposta e sem link na gaveta do admin. `x_1_diff.txt:1` `x_2_brief_c1.md:7` [nao verificado]

## 17/12 13:44 · sessao a0b856233c13 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir o oráculo e isolar as escritas em cópia | onde: bin/codex_runner_compara.py:82

## BLOQUEIO

1. **O oráculo deixa o construtor passar por uma origem que o wrapper recusaria.** A fixture cria um repositório bare, simula a resolução da ref e encerra o recorte de validação logo antes de `[ -n "$VAGA" ]`. No wrapper integral, esse common-dir deixa `VAGA` vazia e a chamada sai com `2 PRE_CHECK`, sem executor. Na projeção, casos como `timeout_acima_teto` chegam ao replay e podem sair `IGUAL`. Outro falso verde possível é combinar `--construtor` em papel de leitura com uma saída em `logs/<OBRA>/final/`. O wrapper recusa o destino antes do trap, sem marcador. A projeção e o runner pulam essa fronteira e podem concordar no `2 PRE_CHECK` **com** marcador pela flag. (`bin/codex_runner_compara.py:46`, `bin/codex_runner_compara.py:85-96`, `bin/codex_runner_compara.py:133-155`, `bin/codex_runner.py:288-297`, `bin/codex_pergunta.sh:130-138`, `bin/codex_pergunta.sh:167-189`, `bin/codex_pergunta.sh:253`, `bin/codex_pergunta.sh:547-553`)

2. **A projeção substitui o estado e o fecho que determinam o resultado.** Ela fixa `_CPUSET=0`, usa a pergunta crua como `CAB`, abre JSONL e stderr por nome, roda o replay sem o titular e injeta `RECUSA` com `_PROMO=""`. O wrapper monta `CAB`, lê o cpuset da fonte, usa descritores validados, entrega `GO` ao titular e tenta promover a resposta antes de decidir lease, inventário e `LIMITE`. Com evidência de quota e promoção falha, o wrapper sai `3 FALHA_TRILHA`; a projeção pode concordar com o runner em `75 LIMITE`. O teste de rc bruto zero também faz os dois concordarem em `3 FALHA_OPERACIONAL` por corte de sombra. O wrapper pode publicar `.id` e terminar em `0 OK`, ou terminar em `3 FALHA_TRILHA` se o fecho falhar. O trap de sombra só imprime o marcador, e o observador coleta ocorrências sem exigir que o marcador seja a última linha, como faz o selo. (`bin/codex_runner_compara.py:94-128`, `bin/codex_runner_compara.py:239-243`, `bin/codex_runner.py:256-265`, `bin/codex_runner.py:298-313`, `bin/codex_pergunta.sh:800-831`, `bin/codex_pergunta.sh:888-913`, `bin/codex_pergunta.sh:995-1023`, `bin/codex_pergunta.sh:1070-1090`, `bin/codex_pergunta.sh:1094-1157`, `bin/codex_pergunta.sh:1175-1194`, `bin/tests/test_codex_n_vagas.sh:350-353`)

3. **A matriz fixa o locale que determina se há `LIMITE`.** Com rc `7` e stderr contendo apenas `é429é`, o `\b429\b` pode casar em `LC_ALL=C` e deixar de casar num locale UTF-8 em que `é` seja letra. Os dois lados da matriz recebem `C`; o trecho integral usa o locale da chamada. Há também uma diferença de bytes: a substituição de comando em `MSG="$(…)"` descarta NUL, enquanto o runner preserva esse byte na trilha. Locale efetivo do vivo e ocorrência desses dados em produção [nao verificado]. (`bin/codex_runner_compara.py:158-174`, `bin/codex_pergunta.sh:1148-1157`, `bin/codex_runner.py:210-219`, `bin/codex_runner.py:245-250`)

4. **O comparador pode escrever no `bin/` vivo.** `BIN` é a pasta do arquivo real do comparador. Se esse arquivo estiver no `bin/` vivo, a execução cria ali `sombra-runner-*`, com repositório, logs e as duas cópias da fixture. O gerenciador de contexto limpa na saída normal e nas exceções que desenrolam o contexto. Com `SIGKILL` no processo do comparador, a limpeza não roda e a pasta pode ficar. O diretório corrente e o caminho do wrapper passado por argumento não restringem esse destino. (`bin/codex_runner_compara.py:15-16`, `bin/codex_runner_compara.py:146-155`, `bin/codex_runner_compara.py:250-269`, `bin/codex_runner_compara.py:295-310`)

5. **As entradas com executor injetado aceitam destinos fora da cópia.** No fluxo normal da matriz, `taskset` vira replay, o runner recebe o mesmo executor falso e o trecho de vaga fica de fora. O CLI direto do runner recusa antes da execução por falta do estado e do executor. Já `rodar()` aceita um executor sem verificar que seja falso, grava nos caminhos de `Preparado` e resolve `CODEX_LOGD` sem confiná-lo à raiz. Assim, até um executor falso pode causar escrita em `logs/` vivo se receber esses destinos. O modo interno `--replay` também abre a trilha ao lado de `SOMBRA_CASO` antes de conferir `-o`; o modo interno `--runner` carrega o arquivo indicado e deriva os destinos da fonte recebida. CLI real ou tomada de vaga pelos dois arquivos no fluxo entregue [nao verificado]; a chamada do executor real e a admissão estão nos trechos do wrapper que a matriz pula. (`bin/codex_runner.py:117-125`, `bin/codex_runner.py:232-235`, `bin/codex_runner.py:296-324`, `bin/codex_runner_compara.py:89-98`, `bin/codex_runner_compara.py:178-215`, `bin/codex_runner_compara.py:329-336`, `bin/codex_pergunta.sh:671-710`, `bin/codex_pergunta.sh:1070-1090`)

## FILA

1. **Precedência e RED.** Nas checagens compartilhadas, a ordem coincide: CLI → origem/ref → obra → papel → `--encadeia` → teto por papel → timeout → sonda → anexos → checagens iniciais do construtor. A fronteira de saída e a topologia do construtor quebram a equivalência descrita no bloqueio 1. Com estado injetado, o runner pula essas recusas e pode sair por `LIMITE` ou `INVENTARIO` antes de emitir `FORA_ESCOPO`. A lista nominal do brief aparece na matriz, mas os pares de inválidas cobrem só ref × obra, papel × timeout e `--encadeia` × timeout. Falta, por exemplo, **sonda inexistente + anexo inexistente**. Um mutante que verifica anexos antes da sonda sobreviveria aos 26 casos. O anexo registra 26 iguais e os 26 mutantes fornecidos detectados contra a projeção. (`bin/codex_pergunta.sh:112-189`, `bin/codex_pergunta.sh:253`, `bin/codex_pergunta.sh:547-553`, `bin/codex_runner.py:143-189`, `bin/codex_runner.py:256-265`, `bin/codex_runner.py:288-306`, `bin/codex_runner_compara.py:38-69`, `x_2_brief.md:33-35`, `x_4_mutantes.txt:1-27`)

2. **A regex pode ler um teto errado em silêncio.** Se uma recalibração acrescentar `sonda) TETO_S=900;;` **antes** de `leitura|censo|sonda) TETO_S=1179;;` e esquecer de retirar `sonda` do grupo, o Bash aplica a primeira alternativa, `900`. O dicionário Python sobrescreve a chave com a última, `1179`, e aceita a tabela. A matriz atual não executa o papel `sonda`. (`bin/codex_pergunta.sh:158-161`, `bin/codex_runner.py:23-30`, `bin/codex_runner_compara.py:38-69`)

3. **O zero do runner existe na ajuda.** Com o wrapper desta cópia, rc classificado `0` vira recusa `3`, com `FALHA_OPERACIONAL` quando há marcador. `--help` sai `0` pelo `argparse` antes de `rodar()` e imprime ajuda. Há ainda um zero possível pela API injetada se a fonte fornecida declarar `LIMITE=0`: a extração aceita `0` e a recusa por quota devolve esse valor diretamente. (`bin/codex_pergunta.sh:108`, `bin/codex_runner.py:31`, `bin/codex_runner.py:260-265`, `bin/codex_runner.py:305-324`)

4. **Próxima fatia, guarda 3, em cópia e sombra.** Resolver pergunta e anexos uma vez, preservar a ordem, montar os bytes do prompt e usar lista de nomes e envelope locais de teste. Conferir que o wrapper passa um argumento ao envelope padrão e recusa sonda no construtor. (`bin/codex_pergunta.sh:123-126`, `bin/codex_pergunta.sh:162-166`, `bin/codex_pergunta.sh:551`, `bin/codex_pergunta.sh:832-913`, `bin/sonda_leitura.sh:55-71`, `x_6_aval.txt:1`)  
   **CENSO FECHADO** — leitores: censo do construtor, raspagem da pergunta para `ini`, agregador de anexos e stdin do executor. Escritores: wrapper para bruto, recorte e `CAB`; `raspar_publico.py` para `SESSAO.md`. (`bin/codex_pergunta.sh:669`, `bin/codex_pergunta.sh:841-858`, `bin/codex_pergunta.sh:873-913`, `bin/codex_pergunta.sh:1074-1089`, `bin/raspar_publico.py:19-40`)  
   **RED** — comparar bytes, ordem e argv; cruzar sonda e anexo inválidos; injetar falha de lista e de envelope, UTF-8 inválido e UTF-8 válido com NUL; medir 299.999, 300.000 e 300.001 bytes **após** a raspagem, inclusive corte multibyte. Exigir zero chamadas nos casos recusados e um mutante que cada caso derrube. A troca segue condicionada ao aval do Ronald. (`bin/codex_pergunta.sh:162-166`, `bin/codex_pergunta.sh:873-913`, `bin/raspar_publico.py:25-40`, `bin/tests/test_codex_sonda.sh:105-131`, `x_6_aval.txt:1`)

**Selos.** A leitura estática não mostrou selo que fique vermelho só pela presença dos dois `.py`. Os censos `#G` e `#V` leem o wrapper e as fontes nomeadas; o `JUIZ-FECHADA` enumera os 12 caminhos e os selos de `bin/tests/` que os nomeiam. As varreduras de `bin/*.py` conferidas procuram recortes do topo do `RELATO` ou uma âncora específica, ausentes dos dois arquivos. Execução dos selos, equivalência com o wrapper integral e identidade Git da cópia no hash informado [nao verificado]. (`bin/tests/test_codex_pergunta.sh:1533-1534`, `bin/tests/test_codex_n_vagas.sh:1368-1372`, `bin/tests/test_wrapper2_lista_fechada.sh:18-45`, `bin/tests/test_parei_estaciona_so_a_obra.sh:426-459`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:29`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:62-71`)

_3792 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
