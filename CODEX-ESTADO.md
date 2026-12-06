# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 19:27** · publicado em **06/12/2026 19:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 19:27 · sessao 83a4099b2fc0 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 7 | proximo: devolver ao construtor os contraexemplos e refazer o RED-CERTO no caminho real do E6 | onde: app/ponto/management/commands/e6_oraculo.py:149

1. **L‑032. O E6 pode dar `BATE` com uma hora a mais.** Em 02/09/2026, jornada fixa 07:00–17:00, DNA com pausas 10:00–10:30 e 13:00–14:00, batidas E 07:00 e S 17:00. Pela regra escrita, 600 − 90 = **510 min**. O diff lê `intervalo_do_dia`, que entrega só a primeira pausa. E6 e espelho chegam aos mesmos **570 min**. Outro caso, no mesmo dia, com pausa fixa 12:00–13:00 e batidas E 12:30 e S 17:00. Há 30 min de pausa dentro do trecho fechado, mas `_janela_declarada` desloca a janela para amanhã e o novo E6 dá **270 em vez de 240 min**. A extração preserva esses defeitos da autoridade existente. O golden de pausa subpiso cobre uma única janela. `app/docs/LEIS.md:80` · `app/escala/models.py:1171` · `app/escala/models.py:1208` · `app/ponto/turnos.py:608` · `app/ponto/services/espelho.py:272` · `app/ponto/management/commands/e6_oraculo.py:149` (diff) · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:90` (diff)

2. **L‑084. O teste do vão passa com a exceção da lei desligada.** O golden de 14h30 tem entrada e saída exatamente nos marcos. Ele testa a retirada do corte cru e o teto normal do dia. A L‑084 e o corte `H-TETO-DO-DIA-x-L-084` tratam das **duas** pontas a mais de 3h. Em 02/09/2026, DNA 07:00–15:00, livre, E 03:00 e S 20:00, a exceção fecha **1.020 min**. Apagá-la derruba esse caso e deixa o golden passar. Há uma falha de integração adicional. No mesmo cadastro, **sem célula**, E 07:00 e S 22:00 têm uma ponta no marco e excedem o teto de 12h. O fechamento direto só consulta o mapa de DNA, cai no envelope de 26h e o diff publica **900 min**. Reproduzi **900 sem mapa e 0 com mapa** no pareador em memória. O helper do RED injeta esse mapa. `app/docs/LEIS.md:116` · `app/docs/PROMPTS.md:1486` · `app/ponto/turnos.py:1437` · `app/ponto/turnos.py:3114` · `app/escala/utils.py:84` · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:41` (diff)

3. **L‑099. Uma marca viva some da evidência e muda o dono.** Em 02/09/2026, vínculo válido 07:00–17:00, livre, sem fase deslocada nem C×R, marcas E 07:00, S 17:00 e S 18:00 com `is_intervalo=True`. O pareador publica o turno fechado 07:00–17:00 e deixa a última marca sem turno. O juiz de dia por PK mantém essa marca em 02/09. O HEAD cru entrega três horários e dono **BATIDA**. O diff conserva `brutas=3`, mas entrega dois horários, paridade par e dono **ESTRUTURA**. Em `pautas_discordantes --apply`, uma pauta viva de BATIDA cujo único dia seja esse pode sair do alvo e ser fechada. O censo do construtor lista o chamador, mas omite essa transição e seu efeito na escrita existente. `app/ponto/turnos.py:1378` · `app/ponto/turnos.py:2997` · `app/ponto/calculador/nucleo.py:241` (HEAD) · `app/ponto/calculador/nucleo.py:104` (diff) · `app/ponto/management/commands/e6_oraculo.py:98` · `app/ponto/management/commands/pautas_discordantes.py:118` · `app/ponto/services/pautas_dos_discordantes.py:147` · `app/ponto/services/pautas_dos_discordantes.py:196`

4. **L‑002 e LEI‑AKITA 1, 2 e 7. O diff compartilha a geometria e a escolha da pausa, mas cria outra soma do realizado.** Em 02/09/2026, jornada livre 07:00–17:00, E 07:00:59 e S 17:00:00, o realizado da casa dá **600 min** pelo minuto de relógio. O novo piso dá **599,0167 min**, arredondados a **599** se a linha for ao CSV. A tolerância de 10 min encobre a diferença na comparação. O helper de pausa é uma extração da regra existente. A segunda derivação está na soma do núcleo. O caminho de sequência crua continua acessível como contrafactual e o comando escolhe explicitamente `turnos=`. A mudança de dono do achado 3 chega aos escritores existentes de pautas e lavras. `CLAUDE.md:11` · `CLAUDE.md:14` · `CLAUDE.md:26` · `app/ponto/turnos.py:588` · `app/ponto/turnos.py:723` · `app/ponto/calculador/nucleo.py:124` (diff) · `app/ponto/management/commands/e6_oraculo.py:151` (diff) · `app/ponto/management/commands/e6_oraculo.py:365` · `app/ponto/management/commands/e6_oraculo.py:401`

5. **O novo piso combina leituras sem um corte comum.** No caso 07:00–17:00, se a consulta civil vê apenas E 07:00 e a S 17:00 é gravada antes da consulta de turnos, a mesma execução pode publicar `brutas=1`, dois horários e piso 600. O diff não acrescenta `now()`. Ele torna obrigatória a consulta de turnos que já era feita sem `ate=self.agora`. O novo caminho também consulta células depois de `vinculos_dos_dias` já tê-las carregado. Tempo de frota e incidência da corrida [nao verificado]. `app/docs/LEIS.md:100` · `app/ponto/management/commands/e6_oraculo.py:156` (HEAD) · `app/ponto/management/commands/e6_oraculo.py:131` (diff) · `app/ponto/turnos.py:1862` · `app/ponto/turnos.py:3048` · `app/escala/alimentacao.py:362`

6. **L‑110. Os REDs têm valores esperados explícitos, mas deixam sobreviver mutantes das leis citadas.** O de madrugada testa L‑085 ao exigir 408,85 min em 30/09 e testar uma saída fora do envelope. A L‑020 entra no caminho real pelo DNA da célula, mas o teste fornece os marcos em memória e não distingue DNA congelado de template alterado. O de col600 testa a saída já indicada pela ata, L‑087, e o vizinho de 262 min preserva o par fechado da BUG‑144. Com só três marcas, col600 jamais entra na borda L‑115, que exige quatro. **Desligar só `_borda_posicional` sobrevive aos quatro REDs**. No caso col270 da bateria, cadastro 08:00–17:00 com pausa 12:00–13:00 e marcas E 14:59, S 18:11, S 19:11, E 23:00, o mesmo mutante derruba **421 para 192 min**. Também sobrevive perder a carga da ata antes do pareador, pois o teste injeta os papéis prontos. O próprio HEAD registra ramos herdados que voltam ao tipo gravado. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:119` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:153` · `app/docs/LEIS.md:179` · `app/docs/TICKETS.md:1006` · `app/docs/PROMPTS.md:3225` · `app/ponto/turnos.py:664` · `app/ponto/turnos.py:1907` · `app/ponto/tests/test_bateria_lavratura.py:1363` · `app/ponto/tests/test_bateria_lavratura.py:1386` · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:39` (diff)

7. **L‑114. O R1 muda de universo e o diff apaga a pergunta que registrava a transição.** Em 03/09/2026, E 07:00 e S 17:00, pausa fixa 12:00–13:00 sem batida, espelho 540 com carimbo 60. O HEAD calcula piso 600 e exclui o dia. O diff calcula 540 e acrescenta **um ao denominador e um ao numerador**. A etiqueta de corte próprio também fica sem ocorrências no caminho julgado. O selo chamado “sai da comparação” só testa o predicado e passa após a retirada do `continue`. O placar conserva a fonte R1 e `crons.py` segue descrevendo um E6 cego a pareador e célula. O diff ainda apaga a pergunta de série, o contrato do instrumento e registros de outras obras, e devolve ao SMOKE já pousado a indicação de tarefa pendente. A pergunta de série não travava a construção. Sua resposta e a comparabilidade histórica estão [nao verificado]. `app/docs/LEIS.md:152` · `app/docs/LEIS.md:154` · `app/docs/RELATO.md:4` · `app/docs/RELATO.md:634` · `app/docs/RELATO.md:5601` · `app/docs/BACKLOG.md:848` · `app/core/placar_estrutural.py:126` · `app/config/crons.py:1082` · `app/ponto/management/commands/e6_oraculo.py:354` (HEAD) · `app/ponto/management/commands/e6_oraculo.py:334` (diff) · `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90`

**Quem mais lê e o que move.** Além das pautas, a mudança de paridade alcança teto, lavra C×R, censo 12×36, relatório de férias e lista do admin, que usa o dono para escolher ações. Os leitores de `pares=` em `periodo`, `alimentacao` e `diff_calculador` mantêm a aritmética, inclusive a base de HE. Os selos antigos de sequência continuam exercitando o caminho cru. `app/ponto/services/teto_na_lista.py:86` · `app/ponto/services/cxr_na_lista.py:99` · `app/ponto/management/commands/censo_fase_12x36.py:287` · `app/ferias/management/commands/listar_ferias_com_batida.py:53` · `app/escala/services/cadastro_realidade.py:1078` · `app/ponto/calculador/periodo.py:350` · `app/ponto/calculador/alimentacao.py:518` · `app/ponto/management/commands/diff_calculador.py:413` · `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:101`

**Motor, exportada e dinheiro.** O diff não edita `motor_calculo_v2.py`, a guarda ou a exportação. A extração da pausa preserva por leitura a conta de `realizado_dos_turnos` para as mesmas entradas válidas. O que muda é a leitura do E6, inclusive se pedirem a competência guardada 09/2026, e o roteamento administrativo pelo dono. `--so-txt` usa a classificação de exportação para filtrar a medição. Alteração em gravado, TXT ou dinheiro em frota [nao verificado]. `app/docs/LEIS.md:147` · `app/ponto/turnos.py:739` (HEAD) · `app/ponto/turnos.py:759` (diff) · `app/ponto/services/fechamento.py:39` · `app/ponto/management/commands/e6_oraculo.py:303` · `app/ponto/management/commands/e6_oraculo.py:442`

Os seis arquivos-base conferem com os IDs de blob do anexo. Usei o pareador do HEAD e uma transcrição do ramo novo em memória com adaptadores. Hash global do commit, suite Django, evidências originais de RED e mutantes, scripts do REMEDE, opus final e resultado sobre os 43 dias [nao verificado]. [nao verificado]

## 06/12 19:26 · sessao a79bf9985c0a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde | proximo: registrar 0/748 e 0/282 no recorte medido | onde: saida_sonda_r.md:7 [nao verificado]

**(2) RECUSADAS — 0 de 748.** O predicado da recusa inicial é `_dia_do_plantio(p) is None`. A sonda replica a seleção de `p.data_evento`, `p.celula.data` e `data_do_fato_de(p)[2]`, nessa ordem. Ela chama `data_do_fato_de` real, que lê o dia forte do chamado que lista a pergunta. O atalho por `celula_id` é equivalente para os registros do modelo, pois `CelulaDia.data` é obrigatória. As 748 tinham `data_evento`, então todas passam pelo primeiro ramo. (`sonda_vol26.py:22`, `app/chamados/services/passivo_validado.py:104` e `:355` no diff, `app/chamados/services/fio.py:77`, `app/escala/models.py:1696`, `saida_sonda_r.md:7`.)

**Universo de (2).** `reparar()` usa o mesmo `classificar`, que percorre perguntas validadas de tipo `hora` ou `data_hora`. Das quatro classes, só `sem_plantio_nenhum` chega à guarda nova. A sonda cobre essa classe inteira no schema `juliani`. O caminho real pode restringir por empresa e colaborador antes da guarda. O recorte por competência vem depois. A rechecagem sob trava no `--apply` é outra etapa, cujo resultado fica [nao verificado]. (`sonda_vol26.py:8`, `sonda_vol26.py:18`, `app/chamados/services/vigia_carimbo.py:113`, `app/chamados/services/passivo_validado.py:66`, `:344`, `:367` e `:401`, `app/chamados/services/passivo_validado.py:471` no diff.)

**(6) RETIDOS — 0 de 282.** O predicado do `SKIP` novo é `dia_do_fato(c, estruturado=True) is None`. A sonda chama o juiz real do HEAD e simula o argumento novo trocando só `_dia_do_contexto_fraco` por uma função que devolve `None`. Isso preserva célula, data declarada, batida por ID e disputa. Se os quatro degraus falham, o diff devolve `None` no mesmo ponto em que o HEAD chamaria os degraus 5–6. A condição medida é, portanto, a mesma. (`sonda_vol26.py:38`, `app/chamados/juizes.py:101`, `:130` e `:144`, `app/chamados/juizes.py:138` no diff, `app/ponto/management/commands/reconciliar_fantasmas.py:169` no diff, `saida_sonda_r.md:8`.)

**Universo de (6).** A sonda usa os mesmos `MODULOS_ALVO` e `VIVOS` do comando. `--colab` só restringe esse conjunto, e `--inicio` e `--fim` são avaliados depois do `SKIP` por falta de âncora. O contador inclui qualquer `SKIP` por esse motivo, inclusive casos que o HEAD já pularia. O rótulo auxiliar `head_usava_pendentes` testa só a presença do campo, enquanto o HEAD exigia que o parser devolvesse alguma data. Como houve zero `SKIP` por falta de âncora, essa diferença não afeta o resultado. (`sonda_vol26.py:34`, `:42` e `:45`, `app/ponto/management/commands/reconciliar_fantasmas.py:157`, `:183` e `:190`, `app/ponto/management/commands/reconciliar_fantasmas.py:169` no diff, `saida_sonda_r.md:8`.)

Hash do commit da cópia e nova execução em produção [nao verificado]. [nao verificado]

## 06/12 19:26 · sessao 0de8f3e0d251 · - · - · origem=Ronald (tmux)

**Achados de censo e efeitos**

1. **O insumo do dono perde batida apurável.** Em 02/09/2026, escala normal 07:00–17:00, sem janela fixa, E 07:00, S 17:00 e S 18:00 com `is_intervalo=True`. Em memória, o caminho cru contou três marcas. O pareador publicou apenas 07:00–17:00, fechado, com 600 minutos. O juiz do dia da batida atribui a marca apurável sem turno reclamante ao dia civil. O patch lê somente `t.batidas`, produz paridade par e troca BATIDA por ESTRUTURA quando cadastro, fase e CXR não impõem outro dono. Com espelho lavrado em 570, o delta fica em 30 e muda de dono. `app/ponto/models.py:29`, `app/ponto/calculador/nucleo.py:239–251`, `app/ponto/turnos.py:1378–1383`, `app/ponto/turnos.py:2977–3006`, `app/ponto/management/commands/e6_oraculo.py:98–110`, `app/ponto/management/commands/e6_oraculo.py:263–269`, patch `app/ponto/calculador/nucleo.py:104–107`.

2. **A consequência chega a estados existentes.** Para o dia discordante sem fio, BATIDA entra no alvo da pauta. ESTRUTURA sai. A pauta viva pode ser fechada em `--apply`. As lavras CXR, teto e fase gravam donos, e a UI escolhe rótulo e porta por esse valor. O relatório do construtor lista classes de leitores, mas não demonstra esses efeitos. `app/ponto/management/commands/pautas_discordantes.py:86–118`, `app/ponto/services/pautas_dos_discordantes.py:147–164`, `app/ponto/services/pautas_dos_discordantes.py:196–213`, `app/ponto/services/cxr_na_lista.py:99–103`, `app/ponto/services/cxr_na_lista.py:142–146`, `app/ponto/services/teto_na_lista.py:72–86`, `app/ponto/services/teto_na_lista.py:110–115`, `app/ponto/management/commands/censo_fase_12x36.py:287–301`, `app/escala/services/cadastro_realidade.py:813–827`.

3. **R1 muda de universo sob o mesmo nome.** Caso do próprio selo HEAD de 03/09, E 07:00, S 17:00, intervalo fixo 12:00–13:00, tela 540 com carimbo 60. O HEAD exclui esse caso da comparação. O patch calcula 540 e acrescenta um BATE ao numerador e um dia ao denominador. O teste `sai_da_comparacao` segue exercitando apenas o predicado que permaneceu idêntico. O catálogo de comandos ainda anuncia comparação cega sem pareador/célula e a ficha do R1 descreve exclusão de janela. O anexo suprime a pergunta de lei sobre a série e o registro do contrato do instrumento. `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:59–66`, `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90–94`, `app/ponto/management/commands/e6_oraculo.py:350–366`, patch `app/ponto/management/commands/e6_oraculo.py:334–345`, `app/config/crons.py:1082–1093`, `app/core/espelho_verdade.py:189`, `app/core/placar_estrutural.py:126–136`, `app/docs/RELATO.md:4`, `app/docs/RELATO.md:633–634`, `app/docs/LEIS.md:152`.

4. **Teste do vão mascara a alimentação real.** Em 02/09/2026, vínculo normal livre 07:00–15:00, E 07:00 e S 22:00. O teto declarado é 12 horas e uma ponta está no marco. Em memória, o pareador HEAD com mapa de DNA deixa o turno aberto, realizado zero. Com o mesmo horário no template e sem célula, o pareador dá 900 minutos porque o fechamento direto usa 26 horas na falta do DNA. O patch publica esses 900, e o teste fabrica o mapa sempre. `app/docs/PROMPTS.md:1259`, `app/docs/PROMPTS.md:1484–1486`, `app/escala/utils.py:84–108`, `app/ponto/turnos.py:1437–1463`, `app/ponto/turnos.py:1955–1965`, `app/ponto/turnos.py:3114–3116`, patch `app/ponto/calculador/nucleo.py:120–133`, patch `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:41–58`.

5. **Mudam as consultas do dono.** `.horas` aciona o oráculo completo e novas consultas de cadastro. `vinculos_dos_dias` já carrega as células, consultadas novamente pelo patch. A carga do turno usa o histórico inteiro e só limita por instante quando recebe `ate`. Se a saída S 17:00 entrar entre a consulta civil e a consulta de turno, a mesma leitura pode ter `brutas=1`, duas marcas atribuídas e piso 600. Tempo e volume em frota [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:156–160`, `app/ponto/turnos.py:1862–1876`, `app/ponto/turnos.py:3048–3055`, `app/escala/alimentacao.py:362–370`, patch `app/ponto/management/commands/e6_oraculo.py:131–151`.

6. **Dinheiro e exportação.** O anexo modifica a comparação, inclusive quando consultada em 09/2026 guardada, e alimenta mudanças de dono em lavras e pautas. `pares=` preserva os caminhos do calculador e da base de HE. A extração de pausa conserva os ramos numéricos do `realizado_dos_turnos` para as entradas vigentes, por inspeção. A seleção `--so-txt` consulta `classificar_export`, e os valores do E6 saem na tabela e no CSV. Efeito em TXT, exportada gravada e rubricas em frota [nao verificado]. `app/ponto/services/fechamento.py:39–49`, `app/ponto/calculador/alimentacao.py:518–522`, `app/ponto/calculador/periodo.py:350`, `app/ponto/management/commands/diff_calculador.py:413`, `app/ponto/turnos.py:739–754`, patch `app/ponto/turnos.py:690–707`, `app/ponto/management/commands/e6_oraculo.py:303–313`, `app/ponto/management/commands/e6_oraculo.py:442–451`.

## 06/12 19:25 · sessao 2a5d40389bd8 · - · - · origem=Ronald (tmux)

1. **L-032 perde a segunda pausa e pode dar falso `BATE`.** Em 02/09/2026, cadastro fixo 07:00–17:00 com pausas 10:00–10:30 e 13:00–14:00, marcas E 07:00 e S 17:00. A regra escrita desconta ambas, dando 510 min. O patch pede `intervalo_do_dia`, que só entrega a primeira, e a tela usa a mesma leitura. Ambos dão 570 min. Confirmei a conta em memória com o pareador e o realizado do HEAD, usando adaptadores para timezone e constantes. `app/docs/LEIS.md:80` · `app/escala/models.py:1171` · `app/escala/models.py:1208` · `app/ponto/management/commands/e6_oraculo.py:149` (diff) · `app/ponto/services/espelho.py:272` · `app/ponto/services/espelho.py:808`

2. **L-032 ignora janela que já começou.** No mesmo dia, cadastro fixo 07:00–17:00, pausa 12:00–13:00, marcas E 12:30 e S 17:00. A interseção com o trecho fechado é 30 min, dando 240 min pela regra. `_janela_declarada` pula para o dia seguinte quando a entrada passa das 12:00, e a extração conserva 270 min e janela zero. Confirmei o retorno da autoridade do HEAD em memória. `app/docs/LEIS.md:80` · `app/ponto/turnos.py:608` · `app/ponto/turnos.py:743` · `app/ponto/turnos.py:702` (diff)

3. **A nova evidência omite marca viva e muda dono.** Em 02/09, escala 07:00–17:00, pausa fixa 12:00–13:00, marcas S 06:00 com `is_intervalo=True`, E 07:00 e S 17:00. O pareador absorve a primeira antes de haver turno, mas o juiz do dia por PK ainda a atribui ao dia civil. No E6 do diff, `brutas=3`, `horas=['07:00','17:00']`, par. No leitor de `dono(data)`, com cadastro válido e C×R falso, isso troca `BATIDA` por `ESTRUTURA`. `app/ponto/models.py:29` · `app/ponto/turnos.py:1378` · `app/ponto/turnos.py:2942` · `app/ponto/turnos.py:2997` · `app/ponto/calculador/nucleo.py:99` (diff) · `app/ponto/management/commands/e6_oraculo.py:98` · `app/ponto/management/commands/e6_oraculo.py:182`

4. **Os REDs deixam dois mutantes.** Col600 injeta `S` às 21:00 e tem três marcas. A borda L-115 exige pelo menos quatro, e `502` vem de `_fim_fechado`, lendo a saída já definida. Desabilitar só `_borda_posicional` sobrevive aos quatro REDs. A bateria do HEAD já fornece o pino col270 com 421 min contra 192 e pausa fechada de 60 min. No teste do vão, as duas pontas estão alinhadas. Retirar a exceção L-084 também sobrevive. Um pino é 02/09, DNA 07:00–15:00, E 03:00 e S 20:00. Ambas as pontas passam de três horas, e os 1.020 min contam pela exceção ao teto normal de 12 h. `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:72` (diff) · `app/ponto/turnos.py:592` · `app/ponto/turnos.py:664` · `app/ponto/tests/test_bateria_lavratura.py:1386` · `app/docs/PROMPTS.md:1486` · `app/ponto/turnos.py:1437` · `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:81` (diff)

5. **O piso permanece uma segunda conta e a janela do ato continua aberta.** Para E 07:00:59 e S 17:00:00 sem pausa, o E6 retorna 599,0167 min e o realizado retorna 600 pelo minuto de relógio. No caminho novo, `self.agora` também fica de fora do carregamento do juiz, embora exista o parâmetro `ate`. Uma consulta às 12:00 pode usar a S das 17:00 já presente na cópia. A falha de corte existia no cru e passa ao caminho julgado. `CLAUDE.md:14` · `app/ponto/calculador/nucleo.py:124` (diff) · `app/ponto/turnos.py:588` · `app/ponto/turnos.py:723` · `app/ponto/management/commands/e6_oraculo.py:149` · `app/ponto/management/commands/e6_oraculo.py:156` · `app/ponto/turnos.py:1862` · `app/ponto/turnos.py:3048`

## 06/12 19:25 · sessao f109935f3e97 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

A reserva CSF agora consulta a lavra deste julgamento pelo mesmo leitor usado na execução. O chamado que lavra `furo` fica em `_protestam`, segue pela ATELA e o lote termina. No caso inverso, a lavra aplicável de `cobranca_indevida` mantém o chamado em `_csf`. [cartorio.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-191049/app/ponto/services/cartorio.py:1718) · [Teste do lote](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-191049/app/ponto/tests/test_atela_pergunta_sem_par_lote.py:29) [nao verificado]

**RED-CERTO.** A recomposição falhou em `self.assertNotIn(resultado.ch.pk, csf)` com `AssertionError: 34 unexpectedly found in [34]`. A cura deu `Ran 1 test · OK`. O mutante que restaurou a condição com `cel.veredito` anterior falhou na mesma asserção. [r.md — RED e mutante](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-191049/app/r.md:17)

**Recorte local.** 271 testes passaram em 22 módulos. Um módulo teve quatro erros no `setUp` por falta de `django.db`. Os módulos ORM ficaram fora da execução pelo limite de banco do brief. O relatório inclui o resultado por módulo, o censo de leitores e a linha `LEI-AKITA`. [r.md — resultados](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-191049/app/r.md:29) [nao verificado]

Normalizei o caminho absoluto do teste no patch para esta cópia. c7a e c7b ficaram no diff, com o HEAD original, conforme a proibição de commits do brief. [r.md — recomposição](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-191049/app/r.md:9) [nao verificado]

## 06/12 19:23 · sessao 9cbca7ded994 · - · - · origem=Ronald (tmux)

Triagem nominal enviada ao agente principal. Apliquei o predicado a 76 candidatos únicos nos três arquivos pedidos e classifiquei 25 como a, 29 como b e 22 como c. Também classifiquei os seis candidatos de `folha/models.py`, quatro b e dois c. `app/folha/export.py:23`, `app/folha/porta_export.py:26`, `app/folha/services/rescisao.py:19`, `app/folha/models.py:70`

O censo AST com aliases e a busca HTML/JS localizaram leitores adicionais de K1, K4/K7, K6, K12, K18, C20, NF4 e NK1. A equivalência semântica fora dos recortes segue [nao verificado]. `app/core/management/commands/gerar_diagrama.py:475`, `app/folha/views.py:213`, `app/ponto/services/fechamento.py:1775`, `app/chamados/services/tarefa_do_dia.py:618`, `app/templates/folha/historico_exportacoes.html:25`, `app/folha/porta_export.py:1445`, `app/chamados/services/tarefa_do_dia.py:597`, `app/folha/retidos_pdf.py:90`, `app/templates/ponto/_fech_linha.html:29`

O consolidado dos anexos soma **200 perguntas, 169 com dinheiro e 31 sem caminho no fluxo examinado**. As três novas da c3 acrescem três caminhos de dinheiro às 166 marcações positivas da base corrigida. `app/folha/export.py:400`, `app/folha/export.py:478`, `app/ponto/motor_calculo_v2.py:1089`

## 06/12 19:23 · sessao 76c728bdf827 · - · - · origem=Ronald (tmux)

Triagem manual de `DiaPago` concluída na cópia. O predicado c4 selecionou **16 funções** entre 18 definições. A classificação fechou em **8 a + 6 b + 2 c = 16**. [dia_pago.py](/home/ronald/codex_ws/20c8006b79a40e2dcf67c6d7ef1cd471deca3b2c/app/ponto/services/dia_pago.py:50)

- **a — 8:** `_dia_de` (`:109`), `lavrar` (`:160`), `retratar_exportada` (`:440`), `soma_da_competencia` (`:583`), `apurar_furo_da_exportada` (`:631`), `competencias_do_intervalo` (`:748`), `pago_do_dia` (`:913`) e `rubricas_do_dia` (`:947`). Cobrem perguntas já inventariadas em B10, F5, K16, K18 e TT5.
- **b — 6 funções, 5 perguntas:** procedência exigida para lavrar (`:50`), dobra da folga-feriado após abatimento (`:139`), abono residual e realizado limitado na grade financeira (`:399`), contagem de dias abonados (`:726`) e total lavrado de um intervalo com distinção entre falta de apuração e falta de lavratura (`:768`, `:798`).
- **c — 2:** `_linha` inicializa o mapa de acumulação (`:191`) e `linhas_do_periodo` consulta e indexa os registros por data (`:879`).

A soma das marcações da c3 fecha em **200 perguntas, 169 com caminho para dinheiro e 31 sem caminho no fluxo examinado**. As duas partições do próprio anexo confirmam o total. O agregado histórico permanece **[nao verificado]** fora do texto fornecido.

Para B06, o filtro AST literal confirmou **44 sítios em 34 arquivos**. A oitava coordenada que apareceu no grupo de sete na c3 é `app/core/services/painel_op.py:76`, fora do filtro literal. O sítio aplicável está em `app/core/services/painel_op.py:93`.

## 06/12 19:21 · sessao ba9fa7063a74 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter sonda_vol26.py para conferir os predicados | onde: app/docs/RELATO.md:630

**Saída crua dos contadores fornecidos** [nao verificado por nova execução]

```text
(2) classes: {'com_registro': 12061, 'sem_plantio_nenhum': 748, 'slot_nao_derivavel': 2350, 'plantio_fora_do_slot': 150}
(2) sem_plantio_nenhum por ancora: {'data_evento': 748} RECUSADAS(novo)= 0 pks= []
(6) universo VIVOS x MODULOS_ALVO = 282 RETIDOS(novo)= 0 detalhe HEAD: {} pks= []
```

**(2) Zero perguntas passam a ser recusadas por falta de âncora.** As 748 candidatas reportadas tinham `data_evento`, primeira escolha tanto no HEAD quanto no diff. O HEAD usava `timezone.localdate(ts)` na ausência de `data_evento`. O diff tenta, na ordem, `p.data_evento`, `p.celula.data` e o terceiro retorno de `data_do_fato_de(p)`, que consulta o dia forte do chamado que lista a pergunta. Se o resultado for `None`, `reparar` registra `DATA_EM_DISPUTA` antes de consultar a competência. [HEAD, passivo_validado.py:119](/home/ronald/codex_ws/6d07704f52a3b7f3cb07d6de14656b484916453b/app/chamados/services/passivo_validado.py:119), [fio.py:77](/home/ronald/codex_ws/6d07704f52a3b7f3cb07d6de14656b484916453b/app/chamados/services/fio.py:77), diff `app/chamados/services/passivo_validado.py:104` e `:354`.

**(6) Zero cobranças retidas entre 282, com `detalhe HEAD: {}` e nenhum PK no dado fornecido.** No HEAD, `dia_do_fato(c)` podia recorrer aos carimbos `ultima_batida.timestamp` e `entrada_timestamp`. Se o juiz ainda devolvesse `None`, o comando tentava extrair datas de `pendentes` apenas para `entrada_bloqueada_turno_aberto`. Com datas, verificava se algum turno seguia aberto e podia chegar à retratação em `--apply`. No diff, célula, data declarada, batida identificada e disputa compõem a âncora estruturada. Sem resultado nesses degraus, o comando emite `SKIP` para revisão no admin. [HEAD, juizes.py:101](/home/ronald/codex_ws/6d07704f52a3b7f3cb07d6de14656b484916453b/app/chamados/juizes.py:101), [juizes.py:165](/home/ronald/codex_ws/6d07704f52a3b7f3cb07d6de14656b484916453b/app/chamados/juizes.py:165), [reconciliar_fantasmas.py:179](/home/ronald/codex_ws/6d07704f52a3b7f3cb07d6de14656b484916453b/app/ponto/management/commands/reconciliar_fantasmas.py:179), [reconciliar_fantasmas.py:248](/home/ronald/codex_ws/6d07704f52a3b7f3cb07d6de14656b484916453b/app/ponto/management/commands/reconciliar_fantasmas.py:248), diff `app/chamados/juizes.py:138` e `app/ponto/management/commands/reconciliar_fantasmas.py:169`.

**Conferência da sonda.** O zero de (2) é coerente com a âncora reportada para as 748 candidatas. O agregado de (6) não mostra quais degraus foram usados nem se a sonda contou os casos que já davam `SKIP` no HEAD. `python3 -B ./sonda_vol26.py` retornou `Errno 2`. A composição implementada pela sonda, o cabeçalho e uma linha de eventual divergência ficam [nao verificado]. O relatório foi entregue aqui, em respeito à regra de somente leitura.

## 06/12 19:21 · sessao 662fb61d4e6b · - · - · origem=Ronald (tmux)

- **B06.** Na cópia atual, a AST confirmou 44 palavras-chave `retratada_em__isnull=True` em 34 arquivos, fora do corpo do juiz. O grupo “Painel e vigia” tem sete cópias. A oitava coordenada citada pela c3 é a borda de 24 horas, usada também por uma chamada ao juiz. O grep de `retratada_em` em HTML/JS retornou uma ocorrência de exibição. `app/ponto/turnos.py:2907`, `app/core/services/painel_op.py:76`, `app/core/services/painel_op.py:83`, `app/core/services/painel_op.py:93`, `app/core/views.py:173`, `app/core/views.py:376`, `app/core/views.py:779`, `app/core/views.py:1185`, `app/ponto/services/deslogados.py:161`, `app/ponto/services/deslogados.py:174`, `app/templates/folha/_rescisao_posicao.html:51`

- **A13.** A proposta chama `.clean()` no objeto `AgendamentoFerias` recém-construído. A aprovação de solicitação tem outro caminho concreto, que chama `.full_clean()` e depois grava. A regra pura de fracionamento tem duas chamadas no modelo e uma na situação de férias. O caminho interno do framework fica [nao verificado]. `app/ferias/services.py:330`, `app/ferias/services.py:775`, `app/ferias/services.py:785`, `app/ferias/services.py:786`, `app/ferias/models.py:264`, `app/ferias/models.py:366`, `app/ferias/models.py:374`, `app/ferias/situacao.py:227`

- **NVC.** As duas faces têm seis chamadas nominais em quatro arquivos. `app/escala/alimentacao.py:224`, `app/escala/alimentacao.py:237`, `app/escala/services/cadastro_realidade.py:358`, `app/ponto/portas/celula.py:179`, `app/ponto/portas/celula.py:1004`, `app/ponto/services/vigia_cadastro_futuro.py:78`

- **H01/H02.** Os dois templates usam `fora_da_janela` para o riscado da ponta com recorte real. A pendência exportável vem do campo `he_fora_da_janela`, que pode conter a ponta mesmo sem o recorte. O grep encontrou três ocorrências do primeiro campo em duas linhas e dois arquivos e uma linha HTML para o segundo campo. `app/templates/ponto/espelho.html:202`, `app/templates/ponto/espelho.html:250`, `app/templates/colaboradores/partials/_calendario_grade.html:136`, `app/ponto/janela_he.py:305`, `app/ponto/janela_he.py:309`, `app/colaboradores/services/calendario.py:760`, `app/ponto/services/espelho.py:797`, `app/folha/porta_export.py:190`

- **Classes b verificadas.** O saldo que permite corrigir ou remarcar um gozo existente soma de volta a reserva daquele agendamento. A possibilidade de remarcar pela porta comum julga estado e início pelo relógio entregue à função. O cancelamento DP/admin julga os estados sob trava, devolve o saldo e retira o agendamento do universo que o TXT consulta. Essas são três perguntas distintas das entradas A10 e NF2. `app/ferias/models.py:219`, `app/ferias/models.py:222`, `app/ferias/models.py:276`, `app/ferias/models.py:334`, `app/ferias/models.py:337`, `app/ferias/services.py:644`, `app/ferias/services.py:662`, `app/ferias/services.py:708`, `app/ferias/services.py:712`, `app/ferias/services.py:729`, `app/ferias/views.py:542`, `app/ferias/views.py:744`, `app/folha/export.py:494`, `app/folha/export.py:507`

- **Totais herdados.** Os próprios subtotais da c3 somam **169 sim e 31 não**, em 200 perguntas. A AST desta cópia mediu **791 Python, 5.690 defs e 434 lambdas** no recorte de referências e **796/5.738/434** no recorte ampliado sem `tests.py`. O `+1` arquivo tem um candidato documentado em `processo_grupo.py`, da obra SMOKE pousada depois do despacho da c2. A identidade da diferença inteira fica [nao verificado]. `app/core/management/commands/gerar_diagrama.py:435`, `app/core/medida_turno_do_par.py:231`, `app/core/processo_grupo.py:7`, `app/docs/RELATO.md:6`, `app/docs/RELATO.md:614`, `app/docs/RELATO.md:635`, `app/docs/RELATO.md:7146`

A cobertura semântica de rederivações permanece parcial. A sonda estática deve ligar por ID cada chamada nominal, alias local e reexport, resolver receptores de modelo por origem da atribuição, cruzar as chaves produzidas com leituras de templates/JS e rastrear cada saída até a exibição ou a escrita. O ramo realmente acionado, a população e os valores em produção ficam [nao verificado]. `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:80`, `app/ponto/services/fechamento.py:1425`

## 06/12 19:16 · sessao 39340f26ee74 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Implementei as quatro curas do E6. Os quatro casos falharam no HEAD pela regra esperada. Com a cura, passaram no recorte local de 85 testes. Cada mutante fez falhar somente o caso da sua classe. [RED no HEAD](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/evid_red_oraculo.txt:54) · [Mutantes e recorte verde](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/evid_mutantes_oraculo.txt:26) [nao verificado]

- **Madrugada.** A chave civil da primeira batida devolveu os 408,85 min a 01/10. A regra os atribui a 30/09. [M1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/evid_mutantes_oraculo.txt:28)
- **Pareamento.** Desligar a borda L-115 e usar a penúltima marca no turno ímpar devolveu 262 min. A saída das 21:00 indicada pela ata dá 502 min. [M2](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/evid_mutantes_oraculo.txt:54)
- **Corte por vão.** Reaplicar o corte por sequência dentro do turno julgado devolveu 300 min. O turno declarado dá 810 min. [M3](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/evid_mutantes_oraculo.txt:74)
- **Pausa cadastrada.** Descontar a pausa abaixo do piso e ignorar a janela fixa devolveu 591,42 min. A L-032 dá 546 min. [M4](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/evid_mutantes_oraculo.txt:94)

O CSV conserva as 13 colunas na mesma ordem, a tabela por dono e a fórmula da `SOMA`. O relato registra os leitores diretos, o REMEDE c11/c12 conforme o anexo e a pergunta sobre a série histórica do R1. O impacto em frota está [nao verificado]. [Relato e censo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:17) · [Mensagem da obra](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/msg_oraculo.txt:1)

O recorte local usou adaptadores em memória porque o import nativo do Django falhou. O caso de col600 usa papéis sintéticos para as duas primeiras marcas, cujos papéis originais estão [nao verificado]. A certificação fica com o Code e o opus. [Montagem do caso](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:7) · [Limite da verificação](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:15)

## 06/12 19:16 · sessao 8e3846311345 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Apliquei as sete regras nos 14 sítios da C.1, usando os juízes existentes. O diff ficou na cópia, sem commit. Os 14 casos falharam por asserção no HEAD (`rc=1`) e passaram com a cura (`rc=0`). As duas catracas de fonte também passaram. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5) [nao verificado]

**Mutantes executados em memória** — cada um retornou `rc=1`, sem erro de execução. [Vereditos](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:24)

1. **M1** devolveu o dia civil para a tentativa inédita. Falharam sete casos.
2. **M2** voltou a escolher a competência pelo instante quando faltava âncora. Falhou um caso.
3. **M3** voltou a agrupar a jornada observada pelos marcos da régua em teste. Falhou um caso. [nao verificado]
4. **M4** restaurou as batidas cruas e os limites civis da competência. Falharam os dois casos de borda.
5. **M5** voltou a alimentar a abertura intermitente com a lista que inclui retratadas. Falhou um caso.
6. **M6** voltou a aceitar o texto de `pendentes` como âncora para retratação. Falhou um caso.
7. **M7** voltou a calcular o prazo de “parou no meio” pela data física da última marca. Falhou um caso.

Os predicados de contagem dos itens 2 e 6 estão no relatório. Volume em produção e suíte Django/ORM ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Predicados](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:57) · [Verificações da cópia](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:64) [nao verificado]

## 06/12 19:12 · sessao aa95e589e04a · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | proximo: recuperar a lista nominal da c2 e fechar os censos de leitores por pergunta | onde: app/docs/MAPA.md:80

O P0 tem **dois bloqueios de cobertura**. A triagem dos 4.313 candidatos não pode ser reconciliada com a c2 sem a lista nominal ou o predicado exato que a gerou **[nao verificado]**. O censo de rederivações avançou em leitura, mas a cobertura por pergunta segue parcial. A tabela consolidada chega a **200 perguntas localizadas, 168 com caminho de código para dinheiro e 32 sem caminho no fluxo examinado**. Isso inclui três perguntas novas e a correção de uma soma da c2. O aval exige uma lista fechada para concluir P0. `app/docs/PROMPTS.md:3602`, `app/docs/MAPA.md:75`, `app/docs/MAPA.md:80`, `app/folha/export.py:400`, `app/folha/export.py:478`, `app/ponto/motor_calculo_v2.py:1089`

## 1. Triagem semântica

O anexo informa 4.266 corpos selecionados por estrutura, 287 por nome e 4.313 na união. Ele não identifica os membros por `arquivo:linha` e símbolo qualificado **[nao verificado]**. A cópia fornece a seleção dos arquivos de produção e o detector de ligação a juízes. A identidade da união da c2, as contagens **a / b / c** e a classificação candidato a candidato ficam **[nao verificado]**. `app/core/medida_turno_do_par.py:231`, `app/core/management/commands/gerar_diagrama.py:435`, `app/core/management/commands/gerar_diagrama.py:555`

O critério aplicado foi comparar **o que se decide, para quais entradas e com qual resposta**. Uma composição entra em **a** quando responde a uma pergunta existente, inclusive por delegação. Entra em **b** quando decide um fato ou efeito distinto, ainda que a c2 já tenha citado o código na cadeia de outra pergunta. Entra em **c** quando a função só localiza, transporta ou apresenta dados e nenhuma escolha de domínio depende dela. A mesma função pode servir a mais de uma pergunta, como as saídas `status`/`motivo` e `travas_aprovacao` de `classificar_export`. `app/docs/PROMPTS.md:3602`, `app/folha/export.py:902`, `app/folha/export.py:943`, `app/core/management/commands/gerar_diagrama.py:475`

| Classe | Funções classificadas na leitura da c3, com pertença à união da c2 **[nao verificado]** |
|---|---|
| **a — 3 exemplos** | `checar_fracionamento` → **A13**, chama `clean()` no agendamento proposto, `app/ferias/services.py:321`, `app/ferias/services.py:331`. `motivos_retencao_espelho` → **K2**, encaminha a retenção ao juiz da célula, `app/folha/export.py:1435`, `app/folha/export.py:1441`. `_folha_do_juiz` → **TT6**, traduz o motivo já julgado e preserva a chave original, `app/ponto/services/fechamento_lista.py:25`, `app/ponto/services/fechamento_lista.py:32`. |
| **b — 3 perguntas localizadas** | `dias_ferias_com_batida` → **NF4**, `app/folha/export.py:478`. `rubrica_atraso_parcial` → **NK6**, `app/folha/export.py:400`. `MotorBase.calcular_noturnas` → **NK7**, `app/ponto/motor_calculo_v2.py:1089`. |
| **c — 2 exemplos** | `_base_do_from` resolve o caminho de import relativo, `app/core/management/commands/gerar_diagrama.py:475`. `_pontilhado` extrai um nome pontilhado da AST, `app/core/management/commands/gerar_diagrama.py:487`. |

### Linhas novas da c3

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho sítios/arquivos |
|---|---|---|---:|---|---|---|---|---|---|---|
| **NF4** | Que dias de férias têm batida apurável na competência e a que turnos pertencem? | ausência/férias | 2 | `dias_ferias_com_batida`, `app/folha/export.py:478` | Fora da entrada A08, que responde gozo hoje. `app/core/juizes.py:280` | 0/1, cruza faixas e batidas apuráveis por dia civil e usa o dia do turno para encaminhar. `app/folha/export.py:507`, `app/folha/export.py:517`, `app/folha/export.py:527` | Classificador do TXT, `app/folha/export.py:899`. Retrato e destinos leem os campos, `app/folha/retrato_folha.py:1244`, `app/folha/portas_retencao.py:138`. | Aviso por agendamento e comando por ausência diária, com universos descritos abaixo. `app/ferias/situacao.py:271`, `app/ferias/management/commands/listar_ferias_com_batida.py:41` | **Sim**, retém no TXT. `app/folha/export.py:988` | 1 chamada nominal em 1 arquivo e 2 variantes em 2 arquivos no recorte. `app/folha/export.py:899`, `app/ferias/situacao.py:271`, `app/ferias/management/commands/listar_ferias_com_batida.py:41` |
| **NK6** | Quantas horas entram na rubrica de falta parcial quando há atraso e saída antecipada? | fechamento/folha/export | 2 | `rubrica_atraso_parcial`, `app/folha/export.py:400` | Fora da entrada TT5, que registra o conjunto de eventos. `app/core/juizes.py:755` | 3 → 2, combina duas horas já apuradas para responder uma rubrica. `app/folha/export.py:416`, `app/folha/export.py:465` | Emissão por mensal e conferência cartão × mensal. `app/folha/export.py:465`, `app/relatorios/cartao_pela_celula.py:261`, `app/relatorios/cartao_pela_celula.py:262` | Os três sítios delegam. O espelho apresenta as parcelas separadas. `app/templates/ponto/espelho.html:53`, `app/templates/ponto/espelho.html:54` | **Sim**, evento `atraso_diurno` passa pelo catálogo e entra na montagem. `app/folha/export.py:465`, `app/folha/export.py:836` | 3 chamadas em 2 arquivos, incluindo alias de módulo. `app/folha/export.py:465`, `app/relatorios/cartao_pela_celula.py:244`, `app/relatorios/cartao_pela_celula.py:261` |
| **NK7** | Quantos minutos noturnos de relógio e legais vale um par com intervalo julgado? | fechamento/folha/export | 2 | `MotorBase.calcular_noturnas`, `app/ponto/motor_calculo_v2.py:1089` | Fora da entrada B02, que registra o contrato de cálculo do período inteiro. `app/core/juizes.py:1223` | 1/2, usa janela local, prorrogação, intervalos julgados e fator da CCT. `app/ponto/motor_calculo_v2.py:82`, `app/ponto/motor_calculo_v2.py:1103`, `app/ponto/motor_calculo_v2.py:1110` | Escritor do período, chamado em três implementações do motor. `app/ponto/motor_calculo_v2.py:1123`, `app/ponto/motor_calculo_v2.py:3101`, `app/ponto/motor_calculo_v2.py:3208`, `app/ponto/motor_calculo_v2.py:3555` | O calculador compartilha a janela e o desconto do motor, mas recompõe a agregação. A face por par está em `app/ponto/calculador/periodo.py:482` e a face por lista está em `app/ponto/calculador/regras.py:66`. | **Sim**, horas no mensal, adicional no TXT e cálculo por rubrica na lavra do oráculo. `app/ponto/services/fechamento.py:1187`, `app/ponto/services/fechamento.py:1388`, `app/ponto/services/fechamento.py:1480`, `app/folha/export.py:461` | 1 chamada à face do motor e 3 chamadas à face do calculador em 2 arquivos. `app/ponto/motor_calculo_v2.py:1123`, `app/ponto/calculador/periodo.py:504`, `app/ponto/calculador/regras.py:810`, `app/ponto/calculador/regras.py:948` |

## 2. Censo de leitores com caminho para dinheiro

A leitura usou ligações AST de nome, classe ou módulo, inclusive alias, e busca dos campos em HTML e JS seguida de inspeção do produtor e do destino. Chamadas ao juiz, exibição de saída, rederivações parciais e decisões sobre a mesma pergunta têm efeitos diferentes no censo. Os recortes confirmados seguem abaixo. Para os demais IDs, valem as coordenadas do anexo c2 como cobertura parcial. A lista exaustiva por ID permanece **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:78`, `app/docs/MAPA.md:80`

### B06 — universo apurável

O juiz aceita colaborador ou todos, com bordas opcionais, ou um lote já recortado. O filtro em memória preserva a ordem do lote e o ORM ordena por `timestamp`. A AST localizou **44 sítios em 34 arquivos** com o filtro literal `retratada_em__isnull=True` fora do corpo do juiz. São cópias do predicado, com os seguintes universos e usos. `app/ponto/turnos.py:2907`, `app/ponto/turnos.py:2926`, `app/ponto/turnos.py:2932`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:29`

| Sítios | Universo e uso |
|---:|---|
| 4 | **Registro.** Janela em torno da tentativa. A porta usa a lista para deduplicar o mesmo tipo e detectar o tipo oposto. As duas APIs escolhem a oposta mais recente para explicar a colisão. `app/ponto/registro_batida.py:138`, `app/ponto/registro_batida.py:165`, `app/api/views.py:683`, `app/api/views_core.py:672` |
| 2 | **Sequência e tipo.** Marcas criadas desde um corte para aferir a sequência. Última marca em 14 horas para decidir o próximo tipo no ramo intermitente. `app/ponto/turnos.py:2387`, `app/ponto/turnos.py:2472` |
| 8 | **Plantio e lastro da pergunta.** Batidas associadas à pergunta, ou perto do instante do slot, para provar plantio, excluir pergunta já materializada, carimbar coincidência, sondar, migrar ou vigiar. O vigia overnight exige ainda origens específicas, aprovação e pergunta de hora. `app/chamados/juizes.py:838`, `app/chamados/juizes.py:839`, `app/chamados/services/materializacao.py:1248`, `app/chamados/services/vigia_carimbo.py:77`, `app/chamados/management/commands/carimbar_por_batida_coincidente.py:73`, `app/chamados/management/commands/medir_ramo_slot_celula.py:122`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:139`, `app/ponto/management/commands/vigia_plantio_overnight.py:73` |
| 8 | **Adesão e primeira presença.** Vida inteira ou janela opcional, reduzida a primeira marca, última ou existência. Alimenta cobrança de adesão, corte de furo, ficha e vigia. A senha provisória conta somente marcas de origem `app` desde o corte. `app/chamados/services/adesao.py:62`, `app/chamados/services/adesao.py:147`, `app/ponto/services/adesao.py:35`, `app/ponto/services/adesao.py:58`, `app/ponto/services/cartorio.py:1309`, `app/ponto/services/faltas_de_hoje.py:55`, `app/colaboradores/services/ficha.py:145`, `app/colaboradores/services/senha_provisoria.py:25` |
| 7 | **Painel e vigia.** Cinco seleções de IDs com marcas nas últimas 24 h, usadas antes de consultar turno vivo. Dois sítios do vigia de deslogados consultam existência na vida e hora da última marca. `app/core/services/painel_op.py:76`, `app/core/services/painel_op.py:93`, `app/core/views.py:173`, `app/core/views.py:376`, `app/core/views.py:779`, `app/core/views.py:1185`, `app/ponto/services/deslogados.py:161`, `app/ponto/services/deslogados.py:174` |
| 5 | **Cobrança e folga.** Janela civil de entradas para sugerir folga, janela civil para testar silêncio, carga desde a borda inicial para particionar fila ou conferir lastro e seleção de retroativas S84 vivas sem pergunta. `app/chamados/services/limbo_folgas.py:38`, `app/chamados/services/limbo_folgas.py:157`, `app/chamados/services/fila_por_causa.py:191`, `app/ponto/services/lastro.py:280`, `app/ponto/services/passivo_s84.py:54` |
| 6 | **Diagnóstico, escala e férias.** Desvio de marcos, observação de meio período, propostas de escala, dias com marca na correção retroativa, intervalo abaixo do piso e aviso por férias sobrepostas. Cada destino acrescenta a sua própria janela ou seleção. `app/chamados/services/desvio_escala.py:60`, `app/escala/services/meio_periodo.py:160`, `app/escala/services/propositor.py:478`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:95`, `app/ponto/services/piso_intervalo.py:41`, `app/ferias/situacao.py:279` |
| 4 | **Comandos.** Amostras de batidas por janela para diff do calculador, diff de HE e autópsia do piso. A marcação retroativa de foto acrescenta origens de aparelho e conferência de `FotoBatida`. `app/ponto/management/commands/diff_calculador.py:270`, `app/ponto/management/commands/diff_janela_he.py:94`, `app/ponto/management/commands/e6_piso_autopsia.py:72`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:68` |

Fora do predicado ORM literal, o motor filtra **em memória** marcas com timestamp dentro de um par e usa o total para decidir se a ata pode substituir os períodos. O calendário reaplica a guarda sobre marcas de turnos para compor a exibição. O HTML da rescisão lê `retratada_em` para rotular evidência crua. A equivalência do universo completo de cada sítio com B06 fica **[nao verificado]**. `app/ponto/motor_calculo_v2.py:717`, `app/ponto/motor_calculo_v2.py:721`, `app/colaboradores/services/calendario.py:447`, `app/templates/folha/_rescisao_posicao.html:51`

### E04 — grade da célula e três perguntas vizinhas

A grade percorre a janela inteira, inclusive dias sem célula. Antes da admissão e no próprio dia da demissão, minutos ou marcas lavradas na ata podem prevalecer sobre o cadastro. Depois da demissão, o dia fica fora. O mensal usa `fora_vinculo` e `sem_celula` para decidir se tem base para apurar o previsto. A AST ligou 22 chamadas em 17 arquivos à face da grade. `app/escala/services/leitor_celula.py:431`, `app/escala/services/leitor_celula.py:465`, `app/escala/services/leitor_celula.py:470`, `app/ponto/services/fechamento.py:1288`, `app/chamados/services/tarefa_do_dia.py:690`, `app/folha/export.py:338`

| Vizinho | Universo, precedência e uso |
|---|---|
| **Retenção do TXT** | Corta a janela por admissão e demissão antes de carregar as células. Um dia sem célula e sem vínculo que o cubra sai do laço. Dia passado dentro do vínculo pode reter por `sem_celula`, com tratamento próprio para o dia da demissão, veredito e protestos. As linhas `1382` e `1417` são dois degraus do mesmo leitor. `app/folha/export.py:1382`, `app/folha/export.py:1395`, `app/folha/export.py:1417`, `app/folha/export.py:1430` |
| **Status lavrado do calendário, Q09** | Parte de pares colaborador–data e testa turno aberto e andamento antes da lavra. Depois lê `status_dia` ou usa a natureza do fato para compor o rótulo. A saída alimenta a oferta de resolver dia, que tem porta de escrita. `app/ponto/status_dia.py:271`, `app/ponto/status_dia.py:287`, `app/ponto/status_dia.py:308`, `app/colaboradores/services/calendario.py:731`, `app/colaboradores/services/calendario.py:903`, `app/templates/colaboradores/partials/_calendario_grade.html:145`, `app/ponto/views.py:3583` |
| **Prévia da proposta** | Percorre somente células existentes, de dias passados cobertos por vínculo, e seleciona lâmpadas explicitamente apagadas com hora. Usa isso para propor dias. Quando testa se a proposta cobre toda a retenção, delega ao juiz da folha por import local. `app/folha/previa.py:77`, `app/folha/previa.py:81`, `app/folha/previa.py:86`, `app/folha/previa.py:117`, `app/folha/previa.py:170` |

### Demais recortes confirmados

| IDs | Rederivação, universo e uso do resultado |
|---|---|
| **B03, B05** | **B03.** A estatística de vínculo compara distância ao raio sobre as últimas marcas com par de coordenadas não nulo. O juiz unitário também considera a precisão antes de classificar `fora`. O cliente usa a própria geometria para a captura. `app/ponto/services/geofence.py:51`, `app/ponto/services/geofence.py:58`, `app/ponto/services/geofence.py:114`, `app/templates/ponto/bater_ponto_v2.html:235`. **B05.** Drawer e dois trechos JS testam a veracidade do par para exibir selo, mapa ou pino. Os três filtros SQL aceitam zero, com recortes de histórico, vínculo e evidência com precisão. Filtros de template e a chave `b.tem_gps` no drawer leem respostas já produzidas. `app/ponto/services/geofence.py:145`, `app/colaboradores/services/drawer.py:68`, `app/templates/core/dashboard2.html:250`, `app/templates/core/dashboard2.html:295`, `app/chamados/views.py:693`, `app/ponto/services/geofence.py:51`, `app/ponto/services/vinculo_na_lista.py:50`, `app/core/templatetags/hasner_filters.py:38`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:51` |
| **B07, B08, B10** | **B07/B08.** O evento de recálculo acrescenta o dia civil; par-relâmpago compõe suas próprias bordas com os dias julgados. **B10.** Chaves de período divergem em finalidade entre crédito parcial, lavra de `DiaPago`, correção de evidência e mensal. O fallback civil pertence a esses recortes. `app/ponto/services/fechamento.py:1892`, `app/ponto/services/fechamento.py:2283`, `app/ponto/services/par_relampago_na_lista.py:336`, `app/ponto/services/par_relampago_na_lista.py:504`, `app/ponto/services/credito_parcial.py:77`, `app/ponto/services/dia_pago.py:132`, `app/ponto/services/esmeril_espelho.py:179`, `app/ponto/services/fechamento.py:1051` |
| **A13** | A validação da proposta chega a `AgendamentoFerias(...).clean()` por `checar_fracionamento` antes da criação. A situação de férias lê a mesma regra pura para frações existentes e publica aviso. A checagem antecipada `dias < FRACAO_MINIMA` é outro recorte: usa só a fração proposta e orienta o usuário. `app/ferias/views.py:259`, `app/ferias/services.py:321`, `app/ferias/services.py:331`, `app/ferias/services.py:578`, `app/ferias/models.py:264`, `app/ferias/situacao.py:223`, `app/ferias/situacao.py:341` |
| **F2, F5** | **F2.** A fila classifica `feriado_nao_lido` por pertença da data ao conjunto. O juiz considera a precedência da célula. `app/chamados/services/fila_por_causa.py:228`, `app/ponto/precedencia.py:242`. **F5.** O arquivador deriva mês/ano com corte sem clamp. O painel sem empresa usa corte comum quando existe e mês civil nos demais casos. O formulário faz o clamp para persistir o cadastro. O HTML lê e envia o parâmetro. `app/chamados/management/commands/arquivar_competencia_encerrada.py:178`, `app/api/views_mensageria.py:725`, `app/colaboradores/views.py:525`, `app/ponto/janelas.py:36`, `app/templates/colaboradores/empresa_form.html:54` |
| **K1, K2, TT6** | **K1.** O atributo `data-vazio` recompõe `horas_trabalhadas == 0` com a condição adicional de zero turnos. O JS usa isso para filtrar abertos e pode selecionar os visíveis para aprovação. A porta lê `travas_aprovacao` pelo alias `_classificar_export` e reaplica o modo da operação. **K2/TT6.** O bloco de inclusão usa o resultado do juiz. O serviço traduz a chave para a tela e conserva `motivo_juiz`. `app/templates/ponto/_fech_linha.html:2`, `app/templates/ponto/fechamento.html:122`, `app/templates/ponto/fechamento.html:138`, `app/templates/ponto/fechamento.html:149`, `app/ponto/views.py:1321`, `app/ponto/views.py:1340`, `app/folha/export.py:934`, `app/ponto/services/fechamento_lista.py:32`, `app/ponto/services/fechamento_lista.py:104`, `app/templates/ponto/_fech_linha.html:12` |
| **K15, K16** | **K15.** A escrita dos números apurados está em `app/ponto/services/fechamento.py:1385`. Os outros sítios confirmados aqui alteram carimbo, estado de aprovação ou validade do previsto. `app/ponto/services/fechamento.py:1641`, `app/ponto/services/fechamento.py:1754`, `app/ponto/services/fechamento.py:1956`. **K16.** A lavra do motor parte dos períodos e mapas do mesmo cálculo mensal. O recorte de exportada atualiza campos específicos e o backfill de furo grava só o carimbo e `furo_apurado`. O HTML da rescisão lê as rubricas retornadas. `app/ponto/services/fechamento.py:1425`, `app/ponto/services/dia_pago.py:571`, `app/ponto/services/dia_pago.py:710`, `app/templates/folha/_rescisao_posicao.html:53` |
| **K17, Q08, TT3, TT4** | **K17.** O espelho recompõe previsto na janela exata e, quando o resumo ainda não traz o valor, soma turnos abertos dos dias da apuração. O portão compara espelho e PDF. **Q08/TT4.** No portão, a soma de `minutos_realizados` nos dias da competência confere a coluna contra o topo em horas. **TT3.** O espelho conta inconsistências dos períodos do dia, respeita isenção e usa a contagem na conferência com o PDF. `app/ponto/services/espelho.py:665`, `app/ponto/services/espelho.py:679`, `app/ponto/services/espelho.py:1317`, `app/ponto/services/espelho.py:1356`, `app/folha/porta_export.py:537`, `app/folha/porta_export.py:558`, `app/folha/porta_export.py:570` |
| **H01, H02, H04, H08, H09** | **H01/H02.** A marcação recompõe pontas pelo delta da primeira entrada e da última saída prevista, com saída habilitada e sem marco `missing`. O HTML lê os minutos por ponta. **H04/H08/H09.** O portão delega a soma do dia e o limiar ao código de HE, deduplica dia–colaborador e só soma a falha quando a configuração da empresa a habil

[truncado em 20000 de 31956 caracteres]

## 06/12 19:10 · sessao 1ba8db28985f · PAR-PELO-TURNO · construtor · origem=Code

**PAREI no RED. A cura ficou pendente.** As classes 01 e 05 pedem minutos trabalhados à função que mede o desconto de pausa. Com as pontas corretas e sem pausa, ela devolve `0`. O cálculo bruto já devolve os valores esperados. A linha inviolável é `app/ponto/motor_calculo_v2.py:196`. [Prova isolada](/home/ronald/wt-codex-par-pelo-turno-190242/app/evid_red_recomp.txt:377) · [Retorno do motor](/home/ronald/wt-codex-par-pelo-turno-190242/app/ponto/motor_calculo_v2.py:196)

A matriz foi gravada byte a byte de `56dd88bac`. O recorte sem banco mediu **9 classes vermelhas pela regra, 1 pelo oráculo e 5 verdes**. A execução Django parou no import de `django.core`. As sete classes ORM, a prova das 8 h em DiaPago, os vizinhos e os mutantes da cura ficam **[nao verificado]**. [Evidência do RED](/home/ronald/wt-codex-par-pelo-turno-190242/app/evid_red_recomp.txt:1) · [Tabela e censo](/home/ronald/wt-codex-par-pelo-turno-190242/app/r.md:9)

O mutante candidato restaura o teto diário como veto ao fecho no laço principal. As classes 01, 02 e 10 devem cair pelo pareamento **[nao verificado]**. O diff dos arquivos rastreados está vazio. [Registro de mutantes](/home/ronald/wt-codex-par-pelo-turno-190242/app/evid_mutantes_recomp.txt:3) · [Mensagem da volta](/home/ronald/wt-codex-par-pelo-turno-190242/app/msg_recomp.txt:1)

## 06/12 19:09 · sessao d30638e61c2b · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a reserva CSF na origem e selar a transição de cobranca_indevida para furo | onde: app/ponto/services/cartorio.py:1712

## A. Lei

**Para o efeito final, a lei escrita responde.** Quando a lavra aplicável ao chamado é `furo` de batida sem par, ATELA tem fundamento para a pergunta e o CSF recusa a retratação. **Para a reserva antes da lavra, os textos consultados deixam o encaixe em aberto.** A precedência do efeito sai da aplicação conjunta dos contratos existentes. `app/docs/CORTES.md:650`, `app/docs/PROMPTS.md:3578`, `app/docs/CORTES.md:523`, `app/ponto/supra_juiz.py:651`, `app/ponto/supra_juiz.py:655`.

| Candidata | Responde à precedência? |
|---|---|
| **Escritor único, LEI-AKITA 7 e L-007** | Não responde porque exige uma porta canônica por campo de estado e trilha para o ato crítico. A regra incide sobre a escrita e deixa a seleção de candidatos a cargo do fluxo. `CLAUDE.md:26`, `app/docs/LEIS.md:65`. |
| **Juiz único e L-002** | Não responde porque exige uma autoridade por pergunta. «Há furo que pede resposta?» e «o sistema pode retratar esta cobrança?» são perguntas distintas. `app/docs/LEIS.md:60`, `app/core/contratos_estruturais.py:264`, `app/docs/CORTES.md:523`. |
| **Célula soberana, L-020** | Não responde porque fixa a autoridade sobre dia, marcos e DNA, inclusive a porta de reescrita. O contrato da célula deixa a composição dos dois encaminhamentos a cargo do cartório. `app/docs/LEIS.md:71`. |
| **Lâmpada 4a, L-061 e O261-E-F1** | Responde quanto à leitura e à ordem porque o consumidor lê a ata e o corte manda lavrar → E2 → reconciliar. O corte também manda ler os marcos deste julgamento ao decidir se a cobrança ainda está viva. A reserva pré-lavra fica sem regra explícita nesses textos. `.claude/skills/crons-e-tabuleiro/SKILL.md:11`, `app/docs/LEIS.md:95`, `app/docs/PROMPTS.md:1691`, `app/docs/PROMPTS.md:1696`. |
| **ATELA, L-088 + corte de 24/11 + aval de 06/12** | Responde pelo lado ATELA porque o dia encerrado que satisfaz o corte lavra `FURO_PARCIAL` e a pergunta devida nasce dessa lavra. O aval trata da pergunta própria, com a exceção do dia cheio e a guarda de competência no corte. `app/docs/LEIS.md:120`, `app/docs/CORTES.md:650`, `app/docs/PROMPTS.md:3578`, `app/docs/BACKLOG.md:2242`. |
| **E4B, O168-JUIZ-CSF e contrato vigente** | Responde pelo lado da execução porque `pode_executar_csf` é a autoridade para retratar, pela lavra aplicável ao chamado. O aval de 05/12 substitui integralmente o desenho de 04/12 citado no relato. O complemento de 06/12 mantém a pergunta de execução no juiz e atribui a reescrita à regeneração. Esses cortes deixam a reserva baseada no veredito anterior sem regra explícita. `app/docs/CORTES.md:523`, `app/docs/PROMPTS.md:3504`, `app/docs/PROMPTS.md:3549`, `app/docs/PROMPTS.md:3559`, `app/ponto/supra_juiz.py:610`, `app/ponto/supra_juiz.py:643`. |
| **L-092/L-113, L-124 e L-117** | Não respondem porque tratam, respectivamente, do gravado e do recálculo em exportada, do horizonte de rejulgamento e da criação de lei. Essas regras delimitam a aplicação e o rito. `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:145`, `app/docs/LEIS.md:138`. |

## B. Código

**O diff mantém a interseção na própria origem.** `_nao_protestam` alimenta o fecho por marco imediato ou adiado. A seleção de `_protestam` e a de `_csf` já aconteceram quando esse filtro roda. `app/ponto/services/cartorio.py:1628`, `app/ponto/services/cartorio.py:1710`, `app/ponto/services/cartorio.py:1715`, `app/ponto/services/cartorio.py:1723`.

1. No caso do anexo, o dia de trabalho está encerrado, tem 320 de 540 minutos, lâmpadas acesas, competência não entregue e um `batida_ausente` vivo cujo `batida_sem_par` coincide com o da ata em curso. `marcos_acesos` devolve `False` para esse marco e `_protesta` inclui o chamado em `_protestam`. O juiz acrescenta `FURO_PARCIAL`. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:29`, `app/ponto/services/lastro.py:172`, `app/ponto/services/cartorio.py:1594`, `app/ponto/services/cartorio.py:1623`, `app/ponto/supra_juiz.py:505`.
2. Com `cel.veredito == 'cobranca_indevida'` na entrada e a nova lavra `furo`, a condição de `_csf` ainda é verdadeira pelo veredito anterior. Como `_csf` recebe `list(vivos)`, **o mesmo PK entra nos dois conjuntos**. O filtro de `_nao_protestam` preserva essa dupla seleção. `app/escala/models.py:1622`, `app/ponto/services/cartorio.py:1684`, `app/ponto/services/cartorio.py:1712`, `app/ponto/services/cartorio.py:1715`.
3. No caminho do sem par, o cartório carimba, pode espelhar e repassar o mesmo chamado, e enfileira o CSF. Depois roda E2 e consulta `pode_executar_csf`. Na recomposição, `supra_juiz.py:651` lê a lavra aplicável e `:655` devolve `CSF_LAVRA_SEM_COBRANCA_INDEVIDA` para `furo`. O contraexemplo prova dupla seleção e recusa do CSF antes da escrita da retratação. `app/ponto/services/cartorio.py:2040`, `app/ponto/services/cartorio.py:2092`, `app/ponto/services/cartorio.py:2101`, `app/ponto/services/cartorio.py:2106`, `app/ponto/services/cartorio.py:2112`, `app/ponto/services/cartorio.py:1241`, `app/ponto/supra_juiz.py:655`.

- **`processar_cartorio`** alcança diretamente o contraexemplo por `julgar_colab`. A captura de `UniversoMudouSobATrava` trata a recusa do repasse. O julgamento avulso também chama `julgar_colab`. `app/ponto/management/commands/processar_cartorio.py:67`, `app/ponto/services/cartorio.py:2311`.
- **`detectar_ausencias`** tem o caminho de entrada com turno ainda aberto. Para fechar por batida, consulta o lastro gravado e cede a execução se o juiz reconhecer uma lavra CSF aplicável. No caminho especial, o cartório passa o marco ao emissor, que chama a porta de repasse. Essa porta exige a célula acusadora com o mesmo marco e competência não entregue. Esses caminhos alcançam a emissão, o repasse ou o fecho, enquanto a dupla seleção do caso já está demonstrada no cartório. `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/management/commands/detectar_ausencias.py:463`, `app/ponto/services/lastro.py:191`, `app/ponto/services/cartorio.py:2097`, `app/ponto/management/commands/detectar_ausencias.py:822`, `app/chamados/services/disputa_emissao.py:1115`.
- **O comando `supra_juiz --executar` e o consumidor de eventos** são outras entradas do CSF. Ambos consultam `pode_executar_csf` pela célula carregada. Depois de gravado `furo` no caso demonstrado, vale a mesma recusa. Ocorrência antes do novo carimbo, concorrência efetiva e dupla escrita em produção [nao verificado]. `app/ponto/management/commands/supra_juiz.py:213`, `app/chamados/reconciliador.py:1708`, `app/chamados/reconciliador.py:1725`, `app/ponto/supra_juiz.py:651`.

## C. Sonda de incidência

Sonda para o shell Django da **recomposição c5**, entregue sem execução. Mede a primeira passada ordinária do lote, com um único instante, todas as células passadas do colaborador e `forcar=False`. Em memória, abre em modo seco somente o trecho de leitura que forma `_csf` e observa os dois conjuntos antes do fecho. Conta PKs distintos por empresa, inclusive zero, com os únicos recortes pedidos: módulo `batida_ausente` e veredito anterior `cobranca_indevida`. Para esse veredito, `_csf` já contém todos os vivos, então intersectar com `_reservadas_csf` dá a mesma contagem. `app/ponto/management/commands/processar_cartorio.py:39`, `app/ponto/management/commands/processar_cartorio.py:50`, `app/ponto/services/cartorio.py:1628`, `app/ponto/services/cartorio.py:1687`, `app/ponto/services/cartorio.py:1710`, `app/ponto/services/cartorio.py:2335`.

```python
import ast
import inspect
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.models import CelulaDia
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.services import cartorio


def medir_sobreposicao():
    por_empresa = {}

    def observar(colab, cel, protestam, csf):
        if cel.veredito != "cobranca_indevida":
            return
        ids_csf = {ch.pk for ch in csf}
        por_empresa[colab.empresa_id].update(
            ch.pk for ch in protestam
            if ch.modulo_origem == "batida_ausente" and ch.pk in ids_csf
        )

    corpo = cartorio._julgar_colab_corpo
    arvore = ast.parse(inspect.getsource(corpo))

    def alvos_do_inicio(bloco):
        return [
            ast.unparse(instrucao.targets[0])
            for instrucao in bloco.body[:3]
            if isinstance(instrucao, ast.Assign)
        ]

    [bloco_csf] = [
        bloco for bloco in ast.walk(arvore)
        if isinstance(bloco, ast.If)
        and ast.unparse(bloco.test) == "apply_ and vivos"
        and alvos_do_inicio(bloco) == [
            "(_reescrita, _legadas, _fora_da_fila)", "_csf", "_reservadas_csf",
        ]
    ]
    bloco_csf.test = ast.Name(id="vivos", ctx=ast.Load())
    bloco_csf.body[3:] = [
        ast.parse("_observar(c, cel, _protestam, _csf)").body[0],
        ast.Continue(),
    ]
    ambiente = dict(vars(cartorio), _observar=observar)
    exec(compile(ast.fix_missing_locations(arvore),
                 inspect.getfile(corpo), "exec"), ambiente)

    agora = timezone.localtime(timezone.now())
    hoje = agora.date()

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        por_empresa.update(
            (empresa_id, set())
            for empresa_id in Empresa.objects.values_list("pk", flat=True)
        )
        passadas = CelulaDia.objects.filter(
            data__lt=hoje, colaborador__empresa_id__in=por_empresa,
        )
        fila = passadas.order_by().values_list("colaborador_id", flat=True).distinct()
        emissor = Emissor()

        with patch.object(cartorio, corpo.__name__, ambiente[corpo.__name__]):
            for colab_id in fila.iterator():
                colab = Colaborador.objects.get(pk=colab_id)
                celulas = list(passadas.filter(colaborador=colab).order_by("data"))
                cartorio.julgar_colab(
                    colab, celulas, hoje=hoje, agora=agora, apply_=False,
                    emissor=emissor, out=cartorio.contadores(),
                    write=lambda _: None, forcar=False,
                )

    return {empresa_id: len(ids) for empresa_id, ids in sorted(por_empresa.items())}


print(medir_sobreposicao())
```

A sonda conta **seleção simultânea**, antes de repasse, E2 e autorização de retratação. Releituras após escrita e totais por empresa em produção [nao verificado]. `app/ponto/services/cartorio.py:1712`, `app/ponto/services/cartorio.py:2092`, `app/ponto/services/cartorio.py:2108`.

## 06/12 18:58 · sessao adeef7aebea9 · ACORDA-FATIA2-0612 · construtor · origem=Code

A cura c4 está na cópia. Cinco casos falharam na base `b5a3c5c72` pelos motivos esperados. Com a cura, os 18 casos de `test_colher_rc.sh` passaram. [RED](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_red-c4.txt:32) · [Verde](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_verde-c4.txt:61)

- **B1.** Porta e disparo passaram a consultar `Acorda`. Reserva sem `LANCADO` mantém o rc em cobrança e permite rearme após o teto. O caso invertido foi `armada_sem_reserva_extra`, agora `reserva_de_outro_lancador`. [Juiz](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:331) · [Caso invertido](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:344)
- **B2.** Publicar `ENCERRADA` antes da V6 deixa o rc visível. O selo cobre a interrupção entre `PROXIMO` e `RELATO` e exige o par exato para o recibo de etapa tardia. [Interrupção](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:397) · [Etapa tardia](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:373)
- **B3.** A ACORDA reutiliza o titular da vaga e a função de saúde do wrapper. A consulta vale também na primeira vaga. O selo cobre vaga ocupada, `/health` 503 e disparo admitido. [Portão](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/acorda.py:116) · [Selo](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:527)

**Mutantes que caíram**

| Mutante | Falha observada |
|---|---|
| m1 — restaurar a recusa local por reserva histórica | `reserva_orfa_vence` perdeu o rearme. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:3) |
| m2 — aplicar o corte de `ENCERRADA` antes da V6 | `terminal_interrompido_antes_da_v6` perdeu o rc. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:12) |
| m3 — disparar com `Popen` direto, sem o portão | `dispara` executou com vaga ocupada e `/health` 503. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:20) |
| m4 — percorrer só `[primeiro]` em `Acorda.consumiu` | `recibo_de_etapa_tardia` perdeu o recibo exato. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:28) |

**Pendências de entrega.** A PÉTREA passou em `bash -n`. A execução integral ficou bloqueada pelas operações proibidas nas fixtures, incluindo criação de `.git`, commits e `sitecustomize.py`. Registrei as reâncoras propostas no `r.md` e deixei a mensagem com `OBRA` e a linha `LEI-AKITA` de seis campos. O commit, a certificação pelo Code e pelo opus e o efeito em produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:1) · [Mensagem de commit](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/msg_c4.txt:1) [nao verificado]

## 06/12 18:56 · sessao 602293a2c1da · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Recompus a c4 sobre `be75caed6` na cópia. O `r.md` registra os quatro conflitos, os vereditos por módulo e o censo de 682 módulos leitores. O merge e o commit ficaram pendentes pela vedação do brief. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/r.md:1)

**Bloqueio de regra.** Reproduzi em memória um chamado que protesta pelo marco sem par e, pelo veredito anterior `cobranca_indevida`, também entra na fila CSF. O executor releu a nova lavra `furo` e recusou a retratação nesse caso. Preservei os dois encaminhamentos e deixei a precedência em aberto. [cartorio.py:1712](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/ponto/services/cartorio.py:1712) [supra_juiz.py:651](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/ponto/supra_juiz.py:651)

**Testes locais.** 275 testes passaram em 22 módulos. Dez módulos falharam no carregamento ou na preparação por falta de componentes do Django. Casos ORM, estoque em sombra e hash das exportadas [nao verificado]. [Vereditos](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/r.md:48) [nao verificado]

**Mutantes da c4.** Relançar a recusa abortou o lote. Avaliar o protesto antes de completar a ata reduziu `chamados_vivos` de 1 para 0. Retirar cada um dos dois pulos fez o cartório avançar indevidamente. Retirar a restauração de `_tl.atas` expôs a ata temporária. O relatório traz também os mutantes do classificador, do lastro e da E4B. [Evidência dos REDs](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/r.md:26)

## 06/12 18:53 · sessao 6996852a2ba6 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | proximo: fechar a triagem semântica dos candidatos e os censos de leitores por pergunta antes do P1 | onde: app/docs/MAPA.md:80

A c2 conserva as **162 perguntas da c1** e acrescenta **35 perguntas localizadas**, chegando a **197 linhas de inventário**, das quais **103** têm entrada em `JUIZES`. A leitura encontrou **165 linhas com caminho de código para dinheiro** e **32 sem caminho no fluxo examinado**. As tabelas dão os caminhos e os recortes. A lista fechada exigida pelo aval ainda está **[nao verificado]**. `app/docs/PROMPTS.md:3602`, `app/core/juizes.py:190`, `app/core/juizes.py:750`, `app/core/juizes.py:1074`, `app/core/juizes.py:1221`, `app/core/juizes.py:1341`, `app/docs/MAPA.md:75`

## Como ler a medição

- **Consumidores** preserva a unidade da c1, escopos Python ou o recorte indicado. **Tamanho** usa `D sítios/arquivos` para ocorrências AST de referências às faces nomeadas, `R` para rederivações ou desdobramentos confirmados no recorte descrito, `P` para o registro `PENDENTES` e `L` para ocorrências lexicais ou receptores candidatos. `D` pode incluir referência a uma classe, constante ou função passada como valor. As parcelas podem sobrepor-se. O tamanho semântico além das parcelas demonstradas fica **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:520`, `app/core/management/commands/gerar_diagrama.py:533`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:76`
- O censo de referências analisou **790 Python, 5.686 `def`/`async def` e 434 lambdas**, com `ast.parse`, no recorte de `fontes_de_producao`. Contou coordenadas AST e arquivos, resolveu `import` e `from … import` com `as`, caminhos relativos, imports locais e reexportações nominais. Em método, a coluna distingue ligação à classe ou ao módulo de mero atributo homônimo. A resolução nominal ainda pode perder sombreamento, receptor obtido por relação ORM ou despacho por string. C27 e NA5 mostram dois desses caminhos tratados por leitura direta. `app/core/management/commands/gerar_diagrama.py:43`, `app/core/management/commands/gerar_diagrama.py:435`, `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/chamados/models.py:5408`, `app/ponto/views.py:2131`
- Em **284 HTML e 15 JS**, usei `rg -n` com fronteira de palavra para campos, nomes de filtros e chaves de saída, excluindo `tests/` e `migrations/`. O JS inline entra pelo HTML. Contei correspondências por linha ou por ocorrência conforme indicado e li o trecho para distinguir chamada de filtro, exibição e regra própria. Por exemplo, B05 tem quatro chamadas de filtro em quatro arquivos e duas expressões JS que recompõem o predicado em um arquivo. `app/core/templatetags/hasner_filters.py:38`, `app/templates/chamados/partials/modal_fio.html:523`, `app/templates/chamados/partials/_relatorio_geo.html:31`, `app/templates/core/_d2_feed.html:16`, `app/templates/ponto/batidas_offline_pendentes.html:96`, `app/templates/core/dashboard2.html:250`
- **Dinheiro** significa que a resposta participa de cálculo, escrita, invalidação, guarda ou conferência do mensal, `DiaPago`, folha ou export. Uma ação humana intermediária conta quando a rota e a porta de escrita estão encadeadas no código. `Não` vale para o fluxo indicado. Frequência, alteração efetiva de valores e execução em produção ficam **[nao verificado]**. Nas tabelas, os caminhos começam em `app/`. `J:n` é `app/core/juizes.py:n`, `FM:n` é `app/ponto/services/fechamento.py:n`, `EX:n` é `app/folha/export.py:n` e `ME:n` é `app/ponto/motor_calculo_v2.py:n`. `app/ponto/services/fechamento.py:1384`, `app/ponto/services/fechamento.py:1425`, `app/folha/views.py:187`

## Batida e dia

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho sítios/arquivos |
|---|---|---|---:|---|---|---|---|---|---|---|
| R-B | Quais marcas e retrações estão gravadas? | batida | 0 | `ponto/models.py:11`, `:70` | não | origem | 146 escopos da c1, `api/hora_do_aparelho.py:173` | B06 e B12 | sim, `FM:252` | D 179/95 pelo modelo |
| B01 | Que períodos e intervalo teve o dia? | batida | 2 | `periodos_do_dia`, `ponto/juiz_batida.py:190` | J:1222 | 0/1, abre ata e DNA | 5, `chamados/juizes.py:1077` | DB08–09 medem 3/1 na atribuição da ata | sim, `ME:659` → `FM:413` | D 5/5 |
| B02 | Quantas horas vale o par? | batida | 2 | `MotorBase.calcular_periodo`, `ME:3020` | J:1223 | 1/2, fallback de DB10 | 1 escopo ligado, `ME:2742` | Implementações concretas do contrato, `ME:3032`, `ME:3833` | sim, `FM:413` | D 2/1 e L 2/1 de receptor adicional |
| B03 | A posição está dentro do geofence? | batida | 1 | `classificar_posicao`, `ponto/services/geofence.py:95` | J:1226 | 0, não | 7, `api/views.py:2373` | R 2/2 para classe geométrica com critérios próprios, `ponto/services/geofence.py:58`, `templates/ponto/bater_ponto_v2.html:235` | sim, `ponto/services/geofence.py:292`, `:319`, `:361` → `chamados/services/fio.py:790`, `:802` → `chamados/services/acoes_chamado.py:277` → `FM:2173` | D 7/5, R 2/2 |
| B04 | A selfie está ausente para efeito de cobrança? | batida | 2 | `selfie_ausente`, `ponto/registro_batida.py:110` | J:1230 | 0/1, testa foto e prazo | 3, `api/views.py:456`, `api/views_core.py:440`, `ponto/management/commands/marcar_foto_ausente_retro.py:74` | Seletor em `templates/chamados/partials/modal_fio.html:446`; exigência pré-envio em `templates/ponto/bater_ponto_v2.html:323` | sim, `api/views.py:767` → `chamados/services/disputa_emissao.py:670` → disputa aberta guarda a regularização em `chamados/services/regularizacao_ext.py:118`; fecho dispara `chamados/signals.py:135` → `regularizacao_ext.py:222`, `:67` → `FM:2173` | D 3/3 |
| B05 | A marca tem GPS válido para a leitura? | batida | 1 | `tem_gps`, `ponto/services/geofence.py:126` | J:1236 | 0, não | 5 Python, `core/templatetags/hasner_filters.py:42`, `:49`; 4 usos HTML | R 3/2 de par *truthy*, `colaboradores/services/drawer.py:68`, `templates/core/dashboard2.html:250`, `:295`; mais 3/3 filtros SQL de não nulo, `chamados/views.py:693`, `ponto/services/geofence.py:51`, `ponto/services/vinculo_na_lista.py:50` | sim, `ponto/services/geofence.py:269` e `chamados/services/fio.py:396`, `:417`, `:790` → `chamados/services/acoes_chamado.py:277` → `FM:2173` | D 5/4, HTML 4/4, R 3/2 e variantes SQL 3/3 |
| B06 | Quais batidas entram no universo apurável? | batida | 1 | `batidas_apuraveis`, `ponto/turnos.py:2907` | não | 0, não | 58, `FM:252` | R 44/34 do predicado NULL por ORM fora do juiz; há teste em memória em `ME:718` e cargas cruas em `ponto/management/commands/emitir_furo_retroativo.py:53`, `supra_juiz.py:106`, `ponto/services/flip_auto.py:35`. Equivalência de janela e finalidade **[nao verificado]** | sim, `FM:252`, `FM:413` | D 64/48, R 44/34 no ORM |
| B07 | Qual é o dia civil local do instante? | batida | 1 | `data_local`, `ponto/turnos.py:52` | não | 0, não | 16, `FM:253` | DB21 confirma 2/1 em `_so_a_data`; o inventário de 232 conversões inclui outros universos, `ponto/tests/test_contract_no_batida_date.py:487` | sim, `FM:253`, `FM:413` | D 17/6, R 2/1 focal |
| B08 | Que dias são afetados pela revisão de uma batida? | batida | 2 | `julgar_evento_da_batida`, `ponto/turnos.py:3137` | não | 0/1/2, compõe civil em `:3159` | 5 diretos, `ponto/registro_batida.py:413`; 10 chamadas unindo as faces de evento e salvamento | R 3/2 unem dia civil à face de evento, `ponto/services/par_relampago_na_lista.py:336`, `:504`, `FM:2283`; mais 4 composições de escopo próprio em `ponto/signals.py:129`, `ponto/registro_batida.py:246`, `:393`, `:418` | sim, `FM:2173`, `FM:2283` | D 10/4 nas faces, R 7/4 nas composições |
| B09 | Em que dia mostrar marcas cruas, inclusive retratadas? | batida | 3 | `marcacoes_cruas_por_dia`, `ponto/turnos.py:3009` | não | 0/1/2, L-025 permite evidência crua | 1, `relatorios/pdf_espelho.py:261` | R 1/1 parcial, calendário por data civil, `colaboradores/services/calendario.py:378` → `templates/colaboradores/partials/_calendario_grade.html:138` | não nessa publicação, `relatorios/pdf_espelho.py:261` | D 1/1, R 1/1 |
| B10 | Qual dia o motor atribuiu ao período calculado? | batida | 3 | `ResultadoMes.dia_da_jornada`, `ME:3011` | não | 1/2, fallback em `ME:2663` | 9 escopos de atributo na c1, `ponto/services/espelho.py:352` | DB14, 6/5 | sim, `FM:1425` | R 6/5 no censo; L 23/10 pelo nome do campo |
| B11 | A nova batida pode ser aceita e gravada? | batida | 3 | `registrar_batida`, `ponto/registro_batida.py:148` | não | 0/1/2, guarda em `:191` | 12, `api/views.py:661` | BN1 e NB1; crivo de foto no cliente em `templates/ponto/bater_ponto_v2.html:323` | sim, `ponto/registro_batida.py:204`, `:212` → `FM:2173` | D 12/10, duas criações no corpo |
| B12 | Como efetivar a retratação da marca? | batida | 3 | `retratar_batida`, `ponto/registro_batida.py:365` | não | 0/2, lê marca e julga dias | 4, `ponto/services/retratar_humano.py:172` | Escrita inversa em `ponto/services/retratar_humano.py:204`; reapresentação em `ponto/turnos.py:3132` | sim, `ponto/registro_batida.py:374` → `FM:2173` | D 4/4 |
| B13 | A batida é espúria por cluster? | batida | 2 | SEM JUIZ comum, J:1239; guarda de marca `escala/utils.py:583`, assinatura do dia `ponto/services/cluster_espurio.py:15` | não | 0/2, compara marcas, marcos e ata | 3 da assinatura, `ponto/services/cluster_espurio.py:47`, `:74`, `:122` | 2/2 pontos em universos distintos, marca e assinatura | sim, `escala/utils.py:586`, `:632` → `ME:3353` → `FM:1384`; assinatura transita chamado em `ponto/services/cluster_espurio.py:187`, `:190`, `:196` → `chamados/signals.py:227` | D 3/1 para assinatura, R 2/2 no recorte original |
| B14 | O par é relâmpago? | batida | 2 | SEM JUIZ comum, J:1241; detectores em `ponto/management/commands/detectar_par_relampago.py:18`, `:153` | não | 0/1/2, compara tipo e vão | 2 escopos das faces, comando em `:244`, `:260` | 2/1 ramos do mesmo comando | não no par novo, `ponto/services/par_relampago_na_lista.py:159`, `:328`, `:511`; restauração histórica tem guardas próprias em `:335`, `:482` | D 3/2, R 2/1 |
| BN1 | A que dia pertence a tentativa sem PK nem aberto? | batida/dia | 1 | SEM JUIZ, `docs/LEIS.md:117`, `docs/CORTES.md:644` | não | 0 direto | 5 escopos, `api/views.py:591`, `ponto/services/triagem_batida.py:669` | 7/4, `api/views.py:629`, `api/views_core.py:618`, `ponto/registro_batida.py:58` | sim, `api/views.py:661`, `ponto/registro_batida.py:191` | 7/4 |
| BN2 | Slot validado sem célula ou dia forte pode usar competência civil? | batida/dia | 1 | SEM JUIZ, `docs/LEIS.md:71`, `:123` | não | 0/1, fallback civil | 1, `chamados/services/passivo_validado.py:119` | 1/1 no mesmo sítio | sim, `chamados/services/passivo_validado.py:361`, `:499` | 1/1 |
| BN3 | Como delimitar jornada observada independentemente da régua? | batida/dia | 2 | SEM JUIZ, `escala/regua_defesa.py:157`, `docs/LEIS.md:154` | não | 0 direto | 1, `escala/regua_defesa.py:157` | 1/1 no mesmo sítio | sim, `ponto/services/furos_vetados.py:45`, `ponto/services/cartorio.py:1514` | 1/1 |
| BN4 | Movimento para “sumiu” é registro físico ou presença apurável? | batida/dia | 2 | SEM JUIZ, `docs/LEIS.md:76`, `:77` | não | 0 direto | 1, `escala/services/furos_diarios.py:267` | 2/1, `escala/services/furos_diarios.py:267`, `:268` | não, `relatorios/views.py:1705` | 2/1 |
| BN5 | Onde começa a jornada intermitente sem âncora nem turno reconhecido? | batida/dia | 2 | SEM JUIZ, `escala/utils.py:1649`, `docs/CORTES.md:644` | não | 0/1, agrupa por data civil | 1, `escala/utils.py:1649` | 1/1 no mesmo sítio | sim, `escala/utils.py:2228` → `FM:608` | 1/1 |
| BN6 | Texto legado de `pendentes` basta para retratar cobrança? | batida/dia | 2 | SEM JUIZ, `ponto/management/commands/reconciliar_fantasmas.py:66`, `:179` | não | 0/1, texto substitui âncora | 1, `ponto/management/commands/reconciliar_fantasmas.py:66` | 1/1 no mesmo sítio | sim, `ponto/management/commands/reconciliar_fantasmas.py:285` → `ponto/services/cartorio.py:2037` | 1/1 |
| BN7 | Os cinco dias de “parou no meio” partem de qual dia? | batida/dia | 2 | SEM JUIZ, `ponto/services/dias_em_aberto.py:123`, `:131` | não | 0/1, carimbo civil | 1, `ponto/services/dias_em_aberto.py:123` | 1/1 no mesmo sítio | não, `pautas/management/commands/pauta_dia_em_aberto.py:106` | 1/1 |
| NB1 **nova** | Quais marcas e projeções colidem com a tentativa oposta? | batida | 2 | `colisoes_tipo_oposto`, `ponto/registro_batida.py:124` | não | 0/1, confronta marca, janela e marco próprio | 3, `ponto/registro_batida.py:194`, `chamados/services/materializacao.py:969`, `:1666` | Os dois fluxos de materialização delegam; demais equivalentes NV | sim, `ponto/registro_batida.py:194`, `:212` → `FM:2173` | D 3/2 |
| NB2 **nova** | Quem pode desfazer uma retração humana pelo prazo e quando ele vence? | batida | 2 | `ponto/services/retratar_humano.py:38`, `:52`, `:101` | não | 0/1, lê dono e carimbo da trilha | 3, `ponto/services/retratar_humano.py:104`, `:196`, `colaboradores/services/calendario.py:383` | R 2/2 de comparador, `ponto/services/retratar_humano.py:200`, `colaboradores/services/calendario.py:387`; HTML lê a oferta em `templates/colaboradores/partials/_calendario_grade.html:138` | sim, `ponto/services/retratar_humano.py:204` → `ponto/registro_batida.py:353` → `ponto/signals.py:158` | D 3/2, R 2/2, HTML 1/1 |
| NB3 **nova** | Como repor à apuração uma marca retratada por decisão humana? | batida | 3 | `desfazer`, `ponto/services/retratar_humano.py:187` | não | 0/2, consulta marca e NB2 | 1, `ponto/views.py:3484` | A porta histórica de par tem outro dono, `ponto/services/par_relampago_na_lista.py:482`; equivalentes NV | sim, `ponto/services/retratar_humano.py:204` → `ponto/registro_batida.py:353` → `ponto/signals.py:158` | D 1/1 |
| NB4 **nova** | O recálculo agendado pela batida cobre esta lavra de célula? | batida | 2 | `batida_agendada_cobre_celula`, `ponto/registro_batida.py:38` | não | 0/1, compara colaborador e janela do evento | 1, `ponto/portas/celula.py:1129` | Furto de duplicação de agenda por lote tem guarda própria em `ponto/portas/celula.py:1122`; equivalentes NV | sim, `ponto/portas/celula.py:1130` | D 1/1 |

`NV` nas tabelas significa **[nao verificado]**. Para B06, o detector mais estreito da casa foi executado à parte. Pré-filtrou **37 arquivos**, achou **zero cargas cruas e quatro cópias em quatro arquivos** no seu universo. São `chamados/services/fila_por_causa.py:190`, `escala/services/meio_periodo.py:158`, `ponto/services/lastro.py:279` e `ponto/services/piso_intervalo.py:39`. Os 44 sítios do censo c2 incluem consultas de outros escopos, por exemplo `api/views.py:681`, `ponto/turnos.py:2471` e `chamados/juizes.py:838`. `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:29`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:112`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167`

### Recortes DB da c1

Os **44 sítios** abaixo continuam como detalhe de perguntas já inventariadas. Para DB03, DB20 e DB22, o caminho foi examinado até a condição de entrada ou o destino do valor. `app/ponto/tests/test_contract_no_batida_date.py:487`, `app/ponto/tests/test_contract_no_batida_date.py:506`, `app/docs/PROMPTS.md:3601`

| ID | Pergunta do recorte | Família/camada | Juiz efetivo ou resposta aplicável, registro | Leitura e salto | Sítios medidos e consumidores do recorte | Dinheiro? | Tamanho |
|---|---|---|---|---|---|---|---|
| DB01 | Dia provisório da saída sem entrada? | batida/dia, 3 | T01 após a gravação | 0 direto | `api/views.py:632`, `api/views_core.py:621` | não, substituído em `api/views.py:755`, `api/views_core.py:747` | 2/2 |
| DB02 | Dia da retroativa na auditoria de tipo? | batida/dia, 3 | B09 para histórico | 0 direto | `chamados/management/commands/auditar_disputas.py:111` | não, relatório em `:239` | 1/1 |
| DB03 | Dia do plantio sem pergunta? | batida/dia, 2 | guarda civil, `chamados/services/materializacao.py:452` | 0 direto | 1 fallback; três chamadas em `:236`, `:958`, `:1533` | não no fluxo estático, as três passam a pergunta e `:451` exige `None`; execução observada NV | 1/1 no ramo |
| DB04 | Linha da sobra sem reclamante? | batida/dia, 2 | T01 | 0 direto | `escala/utils.py:1945` | sim, `FM:608` | 1/1 |
| DB05 | Dia da primeira apurável para o piso? | batida/dia, 1 | B06/T01 | 0 direto | `ponto/management/commands/emitir_furo_retroativo.py:75`, `reconciliar_grade.py:90`, `supra_juiz.py:128` | sim no emissor, `ponto/management/commands/emitir_furo_retroativo.py:154` | 3/3 |
| DB06 | Quantas apuráveis no dia em classificação? | batida/dia, 2 | B06/T01 | 0 direto | `ponto/management/commands/emitir_furo_retroativo.py:100`, `supra_juiz.py:196` | sim no emissor, `ponto/management/commands/emitir_furo_retroativo.py:154` | 2/2 |
| DB07 | Quais marcas sustentam o veto de dia completo? | batida/dia, 2 | `ponto/propositor.py:341` | 0 direto | `ponto/propositor.py:364` | sim, `chamados/reconciliador.py:109` | 1/1 |
| DB08 | Quais dias de ata entram na construção dos períodos? | batida/dia, 2 | T01 delimita, B01 lê | 0 direto | `ME:626` | sim, `ME:659`, `FM:413` | 1/1 |
| DB09 | Quais pares e intervalos a ata substitui? | batida/dia, 2 | mapa do motor e B01 | 0 direto | `ME:734`, `ME:735` | sim, `ME:736`, `FM:413` | 2/1 |
| DB10 | Dia do par sem entrada no mapa? | batida/dia, 2 | `ME:1039`, `ME:2663` | 0 direto | `ME:1054`, `ME:2663` | sim, `ME:1719`, `ME:2744` | 2/1 |
| DB11 | Dia do previsto e intervalo já descontado? | batida/dia, 2 | T01/Q02, `escala/utils.py:2338` | 0 direto na chave | `ME:1399`, `ME:1485` | sim, `ME:3146`, `ME:3578` | 2/1 |
| DB12 | Em que dia ancorar os marcos de pontualidade? | batida/dia, 2 | T01/T05, tolerância T07 | 0 direto | `ME:2306`, `ME:2346`, `ME:2371`, `ME:2451`, `ME:2453`, `ME:2463` | sim, `ME:2470`, `ME:3856` | 6/1 |
| DB13 | Quando o vão herda o dia anterior? | batida/dia, 2 | `ME:2665` | 0/1/2, herança local | `ME:2691` | sim, `ME:2713`, `ME:2744` | 1/1 |
| DB14 | Dia do período para crédito, rubrica, evidência ou lavra? | batida/dia, 3 | B10 | 0/3, fallbacks | `ponto/management/commands/diff_calculador.py:244`, `ponto/services/credito_parcial.py:77`, `ponto/services/dia_pago.py:132`, `ponto/services/esmeril_espelho.py:179`, `:186`, `FM:1051` | sim em crédito, DiaPago e mensal, `FM:1237`, `FM:1425` | 6/5 |
| DB15 | Que marcas a fatia pode apurar na virada? | batida/dia, 2 | `FM:253`, B06/T01/E01 | 0/1/2, civil seleciona a fatia | `FM:253` | sim, `FM:393`, `FM:413` | 1/1 |
| DB16 | Qual dia governa o flip? | batida/dia, 2 | T01/T05/T13 | 0 direto antes das guardas | `ponto/services/flip_auto.py:63`, `:140` | sim, `ponto/services/flip_batida.py:47` | 2/1 |
| DB17 | Qual entrada pertence ao turno escolhido para justificar? | batida/dia, 2 | T01, opção por data em `templates/ponto/justificativa_form.html:27` | 0 direto | `ponto/views.py:1633` | sim, `ponto/services/justificativa.py:188` | 1/1 |
| DB18 | Houve marca apurável nos sete dias de silêncio? | batida/dia, 2 | B06 e `chamados/services/limbo_folgas.py:145` | 0/1, bordas civis | `chamados/services/limbo_folgas.py:158` ×2 | sim, `ponto/management/commands/detectar_ausencias.py:761`, `:795` | 2/1 |
| DB19 | Plantio caiu fora do raio físico? | batida/dia, 2 | `chamados/services/passivo_validado.py:593` | 0/1, geometria | `chamados/services/passivo_validado.py:605` | sim, desfaz em `:607` | 1/1 |
| DB20 | Qual borda física cerca o par completo? | batida/dia, 2 | `ponto/management/commands/detectar_par_relampago.py:181`, dia por T14 | 1/2, usa a chave julgada | `ponto/management/commands/detectar_par_relampago.py:181` | não no ramo que usa a borda, `:260` → `ponto/services/par_relampago_na_lista.py:159`, `:328`, `:511` | 1/1 |
| DB21 | Qual dia civil a invalidação acrescenta? | batida/dia, 1 | `FM:1892`, composição B08 | 0, conversão civil | `FM:1892` ×2 | sim, `FM:2273`, `FM:2283` | 2/1 |
| DB22 | Como datar amostra sintética do oráculo sem dia? | batida/d

[truncado em 20000 de 91171 caracteres]

## 06/12 18:52 · sessao 8c1f2f09e4bf · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: achado 18 | proximo: conferir o contrato e validar as chaves por cadastro, ata e batidas | onde: app/docs/RELATO.md:646

# DOSSIE-ANTES-DO-CONSTRUTOR · ORACULO-E6-43-DEFEITOS

A obra é **INSTRUMENTO**, com vaga no aval `ORDEM-VIVA-0612-1845`. O dossiê segue abaixo como conteúdo de `r.md`, entregue em texto pela regra de só leitura. `app/docs/GRADE-MESTRA.md:303` · `app/docs/PROMPTS.md:3606` · `logs/ORACULO-E6-43-DEFEITOS/dossie_c1/q.md:1`

O relato arquivado registra **43 dias de defeito próprio em 16/11**, distribuídos em **17 de madrugada, 11 de pareamento posicional, 3 de corte por vão e 12 de pausa L-032**. O item 4 do aval ficou registrado na grade. A lista nominal dos 43 e o texto integral das duas fontes primárias, `V0/causas.md` e `espelho_verdade_na_brecha_1611.txt`, ficam [nao verificado]. O registro de 04/12 documenta a limpeza dos logs com mais de sete dias. `app/docs/RELATO-ARQUIVO.md:45487–45489` · `app/docs/PROMPTS.md:2446,3476` · `app/docs/GRADE-MESTRA.md:303`

## 1. Mapa das quatro classes

A entrada comum é `InsumosDoDono.__init__`. Ele lê timestamps locais de `batidas_apuraveis`, com margem de 12 h antes da janela e 14 h depois, e chama `minutos_do_oraculo(ts)` sem `pares` nem `envelopes`. O mesmo objeto já lê `turnos_do_colab` para julgar o **dono** da divergência. Essa leitura chega ao dono, enquanto o piso e o teto do E6 saem do ramo de timestamps. `app/ponto/management/commands/e6_oraculo.py:128–159,182–195,328–330,359–378` · `app/docs/LEIS.md:76`

| Classe de 16/11 | Onde o E6 erra | Lei e autoridade que responde | Re-deriva pela LEI-AKITA 2? |
|---|---|---|---|
| **Madrugada no dia do turno · 17** | `minutos_do_oraculo` usa a data civil da primeira marca do bloco. O ramo de pares já aceita o dia fornecido como terceiro elemento. `app/ponto/calculador/nucleo.py:119–145,239–243` | **L-085** e **L-020**. Ler `turnos_do_colab().data_turno`. `_data_do_turno` resolve a véspera pelo envelope do turno e `_mk` publica o dia. `app/docs/LEIS.md:71,117` · `app/core/juizes.py:215–216` · `app/ponto/turnos.py:255,292–325` | **Sim.** A chave civil volta a decidir o pertencimento que `turnos_do_colab` já entrega. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:123–141,240–242` |
| **Pareamento posicional · 11** | `minutos_do_oraculo` fecha marcas adjacentes e descarta a última quando o bloco é ímpar. `app/ponto/calculador/nucleo.py:244–251` | **L-087**, célula soberana **L-020** e **BUG-144**. Ler `turnos_do_colab` / `parear_turnos` com os papéis da ata lidos de `periodos_do_dia`. **L-115** dá à última marca o papel de saída na hipótese específica de pausa fechada, pela resposta de `_borda_posicional` lida pelo realizado. `app/docs/LEIS.md:71,119,153` · `app/docs/TICKETS.md:1006` · `app/core/juizes.py:216,1222` · `app/ponto/turnos.py:621,705–715,1177,1906–1910` | **Sim.** A sequência substitui os papéis e os pares julgados pela casa. O núcleo já tem um caminho que recebe os pares e faz a soma. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:64–85,109–159,249–251` |
| **Corte por vão · 3** | `minutos_do_oraculo` corta com gap ≥ 8 h se o bloco acumulado é par, gap > 14 h ou vão acumulado > 14 h. Se o bloco cortado é ímpar, marca `cortes`. Sem envelope, a guarda do meio do vão sai com `False`. `app/ponto/calculador/nucleo.py:177–195,219–230` | Ler `turnos_do_colab` / `parear_turnos`. No fecho, o juiz usa o teto da jornada declarada mais 4 h, com envelope de 26 h na falta de bordas válidas e na exceção das duas pontas da **L-084**. A guarda de continuidade perto de marco de intervalo tem condições próprias. `app/core/juizes.py:216` · `app/ponto/turnos.py:65–89,390,1349–1362,1428–1460` · `app/docs/LEIS.md:116` · `app/docs/PROMPTS.md:1484,1486` | **Sim.** O E6 redetermina a separação com limiares próprios. O CSV carimba que o corte produziu um bloco ímpar, mas o carimbo sozinho deixa [nao verificado] qual dos três testes disparou e qual é o minuto correto. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:219–230` · `app/ponto/management/commands/e6_oraculo.py:395–404` |
| **Pausa curta com pré-assinalação · 12** | `minutos_do_oraculo` retira do piso todo vão entre pares adjacentes. `diferenca_e_a_janela_declarada` só exclui o dia se o delta inteiro equivale à janela carimbada, com tolerância de 10 min. Com janela de 60 min e vão de 14 min, o delta de 46 min passa ao comparador. `app/ponto/calculador/nucleo.py:249–257` · `app/ponto/management/commands/e6_oraculo.py:215–239,350–365` | **L-032** e **L-020**. Ler `intervalos_do_turno`, que distingue pausa marcada de descanso reconhecido pelo piso de 15 min, e `realizado_dos_turnos`, que aplica a janela fixa cadastrada quando cabe e carimba o desconto. `intervalo_cadastrado` é o leitor do cadastro. A autoridade para o cadastro é a própria escala do dia. `app/docs/LEIS.md:71,80` · `app/core/juizes.py:224,1216–1222` · `app/ponto/juiz_batida.py:109–128` · `app/ponto/turnos.py:482–529,739–749` | **Sim**, na derivação da pausa que reduz o piso. O comparador já lê `realizado_janela_descontada` publicado pelo espelho. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:249–257` · `app/ponto/services/espelho.py:837` · `app/ponto/management/commands/e6_oraculo.py:236–239` |

## 2. Censo por classe

Datas em 2026. As saídas publicam o dono R1 e, em outra coluna, a origem da paridade. Os scripts suprimem os horários das batidas na listagem e preservam sua contagem. Por isso o censo usa **assinatura de pausa** e **carimbo de corte** como evidências distintas. `app/ponto/management/commands/e6_oraculo.py:401–404,442–451` · `logs/REMEDE-R1-0612/c11/script.py:17–26` · `logs/REMEDE-R1-0612/c12/script.py:17–26`

| Rodada | Pausa L-032 por assinatura | Corte carimbado | Total registrado para a obra |
|---|---|---|---:|
| **06/12 · comp. 11** | **col252** em 09, 10, 11, 13, 17, 18 e 19/11. `logs/REMEDE-R1-0612/c11/s.r:34–40` | **col909** 11/11, `831 / 245 / 374` min, `FORA`. **col922** 02/11, `419 / 282 / 479`, `faixa`. Ordem dos valores: espelho, piso, teto. `logs/REMEDE-R1-0612/c11/s.r:51,54` | **9** · `app/docs/RELATO.md:646` |
| **06/12 · comp. 12 parcial** | **col252** em 23, 24, 25, 26 e 27/11 e 01, 03 e 04/12. `logs/REMEDE-R1-0612/c12/s.r:28–35` | **col218** 01/12, `421 / 381 / 632` min, `faixa`. `logs/REMEDE-R1-0612/c12/s.r:27` | **9** · `app/docs/RELATO.md:646` |
| **04/12 · comp. 10** | **col252** em 23, 24, 25 e 28/09 e 01, 02, 06 e 09/10. `logs/REMEDE-FIM-DE-FESTA-0412/r1_dono_20261204.txt:14–21` | Zero no recorte atribuído. `logs/REMEDE-FIM-DE-FESTA-0412/dono_obra/r.md:8–28` | **8** · `app/docs/RELATO.md:1508` |
| **04/12 · comp. 11** | **col252** em 09, 10, 11, 13 e 17/11. `logs/REMEDE-FIM-DE-FESTA-0412/r1_dono_20261204.txt:58–62` | **col909** 11/11 e **col922** 02/11. `logs/REMEDE-FIM-DE-FESTA-0412/r1_dono_20261204.txt:75,78` | **7** · `app/docs/RELATO.md:1508` |

**O que mudou entre as rodadas.** Os **15 de 04/12** são 13 por assinatura de pausa e 2 por carimbo. A comp. 11 manteve as mesmas 37 chaves ESTRUTURA. `col252` em 18 e 19/11 já estava na saída de 04/12 como candidatura e entrou na conta de 06/12 pela assinatura. A comp. 12 só aparece na rodada de 06/12. A causa por chave dos casos novos de `col252` fica [nao verificado]. `logs/r1remede/r1_sem_dono_20261204.md:15–17,84–85` · `logs/REMEDE-R1-0612/dono_15/dono_obra.md:24,127` · `app/docs/RELATO.md:645–646`

**Classes históricas ausentes do recorte de 18.** Madrugada e pareamento posicional têm zero atribuições explícitas nesse recorte. O desaparecimento na frota fica [nao verificado]. O complemento de 04/12 já trazia `col112` 21 e 22/10 e `col746` 24/09 como candidatos a pareamento. A leitura dos 15 sem dono aponta pareamento ou corte para `col114` 15/11, `col130` 29/10, `col220` 10/11, `col874` 22/10 e `col996` 10/11, e assinatura de pausa para `col202` 26/11. O nexo por chave fica [nao verificado]. O pedido `dono_15/q.md` trata dos 15 sem obra dona do R1, universo distinto dos 15 atribuídos ao instrumento em 04/12. `app/docs/BACKLOG.md:829` · `logs/REMEDE-R1-0612/dono_15/q.md:1–3` · `logs/REMEDE-R1-0612/dono_15/r.md:7–29` · `app/docs/RELATO.md:646,1508`

## 3. Leitores e chamadores

| Leitor | O que lê ou chama |
|---|---|
| **Placar R1 e ESTADO** | `Command.handle` publica tabela e CSV. R1 lê a fonte declarada `logs/r1remede/r1_dono_*.txt`. `gerar_estado._medido_em` extrai a data do nome do arquivo, e o placar mantém o número em campo próprio. Isso permite que a data indique 04/12 enquanto a prosa do número ainda cite 24/11. O painel E6 no ESTADO também lê `logs/e6_placar.json`. `app/ponto/management/commands/e6_oraculo.py:425–451` · `app/core/placar_estrutural.py:126–136` · `bin/gerar_estado.py:32–58,79–85,146` · `app/docs/RELATO.md:647,1494` |
| **`dono_da_divergencia`** | `InsumosDoDono.dono` passa horas do E6, aberto com órfã real, cadastro do dia, fase lavrada e Cadastro × Realidade. O juiz consulta a paridade das horas do E6 após as guardas de cadastro e de batida fora de turno. `app/ponto/management/commands/e6_oraculo.py:53,98–110,182–212` |
| **Consumidores do dono** | Pautas discordantes, lavra Cadastro × Realidade, lista do teto, censo de fase, férias com batida e lista do admin C5/C11 e resolução de dono. `app/ponto/management/commands/pautas_discordantes.py:70,118` · `app/ponto/services/cxr_na_lista.py:56,103` · `app/ponto/services/teto_na_lista.py:46,86` · `app/ponto/management/commands/censo_fase_12x36.py:280–289` · `app/ferias/management/commands/listar_ferias_com_batida.py:31,57` · `app/escala/services/cadastro_realidade.py:219–242,533–597,1194–1227` |
| **REMEDE** | 04/12 chamou o comando nas comps. 10 e 11. 06/12 chamou nas comps. 11 e 12, uma execução por competência, com tabela e CSV da mesma chamada. `app/docs/BACKLOG.md:838,2341` · `logs/REMEDE-FIM-DE-FESTA-0412/c10/script.py:8–26` · `logs/REMEDE-R1-0612/c11/script.py:8–26` · `logs/REMEDE-R1-0612/c12/script.py:8–26` |
| **Calculador e DIFF** | Leem o núcleo compartilhado com `pares=`. `app/ponto/calculador/periodo.py:350` · `app/ponto/calculador/alimentacao.py:518–523` · `app/ponto/management/commands/diff_calculador.py:413` |
| **Selos** | Origem em batidas apuráveis e derivação num sítio, dia de turno com par fornecido, corte, janela declarada, ausência de lavratura, precedência do dono e cadência do R1. `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:51–62` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:110–130,151–184` · `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:83–118` · `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90–114,126–174` · `app/ponto/tests/test_e6_nao_lavrado_nao_e_zero.py:35–65` · `app/core/tests/test_l114_placar_papel_e_termometro.py:51–77` |

## 4. Casos RED descritos

A comparação abaixo usa a função pura do E6 em memória e os resultados legais documentados nos selos ou no relato. As reproduções nominais dos três cortes de 06/12 ficam [nao verificado], pois os recortes trazem contagem e carimbo, mas omitem as marcas e a célula. `app/ponto/calculador/nucleo.py:42,219–258` · `logs/REMEDE-R1-0612/c11/script.py:23–26` · `logs/REMEDE-R1-0612/c12/script.py:23–26`

- **Madrugada · col382.** Cadastro da véspera `23:50–07:50`. Marcas de 01/10 `01:01:26` e `07:50:17`. O E6 puro põe **408,85 min em 01/10**. O juiz dá o par a **30/09** pela L-085. Controle do selo: saída às `12:00` excede o envelope da véspera e fica em 01/10. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:55–75` · `app/ponto/calculador/nucleo.py:240–251` · `app/docs/LEIS.md:117`
- **Pareamento posicional · col600 em 02/09.** A ata dá a `21:00` o papel de saída. Marcas `12:38`, `17:00`, `21:00`. O E6 fecha `12:38–17:00` e dá **262 min**. A resposta documentada pelo marco fecha `12:38–21:00` e dá **502 min**. Os demais marcos do cadastro ficam [nao verificado]. Controle da BUG-144 e da L-115: última E solta sem pausa fechada continua fora da soma. `app/ponto/calculador/nucleo.py:64–76,244–251` · `app/docs/LEIS.md:119,153` · `app/ponto/tests/test_bateria_lavratura.py:1454–1456`
- **Corte por vão · cenário sintético.** Cadastro `07:00–21:30`, com pausa fixa `12:00–13:00`. Marcas `07:00`, `12:00`, `13:00`, `21:30`. Na última marca o gap é 8h30 com três marcas acumuladas. O vão total é 14h30 e dispara o corte. O E6 dá **300 min** e carimba o dia. Pelo teto da casa, a jornada declarada dá **18h30 de limite** ao fecho. Com a saída vinculada ao turno e a pausa marcada, o esperado é **810 min**. Controle existente do juiz: o par de 21h27 de `col879` excede o teto de 13 h do caso e fica aberto. `app/ponto/calculador/nucleo.py:219–230,240–251` · `app/ponto/turnos.py:73–89,739–749,1428–1460` · `app/ponto/tests/test_h_portao_teto_do_dia.py:28–42`
- **Pausa L-032 · col252 em 21/08, caso do selo.** Cadastro `07:00–17:00`, pausa fixa `12:00–13:00`. Marcas `06:59:50`, `12:40:52`, `12:55:12`, `17:05:35`. O E6 puro dá **591,42 min**, retirando o vão de **14m20s**. O selo do realizado espera **546 min** com **60 min** de janela carimbada. Controle: intervalo livre sem pausa reconhecida dá **606 min** e carimbo zero. `app/ponto/tests/test_pausa_zero_guarda_le_o_mesmo.py:91–98,147–153,175–188` · `app/ponto/calculador/nucleo.py:249–257` · `app/docs/LEIS.md:80`

## 5. Rascunho do CONTRATO-DE-INSTRUMENTO

1. **Quem chama.** A sessão chama o E6 pelo REMEDE, uma vez por competência aberta, semanalmente e após pouso de cálculo. `app/docs/LEIS.md:154` · `logs/REMEDE-R1-0612/aval_remede_r1_0612_1320.txt:1`
2. **Quem espera.** O leitor do R1 aguarda tabela, CSV e `rc_sombra` da mesma rodada. A esteira segue durante a espera pela sombra carimbada. `logs/REMEDE-R1-0612/cadeia.sh:8–17` · `logs/REMEDE-R1-0612/aval_remede_r1_0612_1320.txt:1`
3. **Falha e limite.** Usar o limite de 2.400 s registrado no REMEDE. Tratar timeout, `rc_sombra` diferente de zero, erro de espelho ou total incompatível como medição incompleta. A ausência de lavratura tem contador próprio. `logs/REMEDE-R1-0612/cadeia.sh:9–11` · `app/ponto/management/commands/e6_oraculo.py:315–319,342–347,406–408,425–439`
4. **Medida.** Conferir os donos contra o total e o CSV, com diferença esperada **zero**. Cobrar os vereditos legais nos quatro REDs e medir o R1 pela cadência da L-114. `app/ponto/management/commands/e6_oraculo.py:425–451` · `logs/REMEDE-R1-0612/c12/script.py:17–22` · `app/docs/LEIS.md:154`
5. **Quem desliga.** No rascunho, a sessão encerra a rodada ao colher a saída ou constatar falha. Suspender o termômetro obrigatório depende de corte explícito do Ronald. Corte de desligamento vigente [nao verificado]. `app/docs/PISTA.md:174–180` · `app/docs/LEIS.md:154` · `app/config/crons.py:1082–1093`

## 6. Perguntas de lei

**0 — Abre pela lei dos quatro casos.** L-085 e L-020 respondem o pertencimento. L-087, BUG-144 e L-115 respondem os papéis e a borda posicional. A L-084 e os cortes de 26/10 respondem o teto do fecho. L-032 responde a pausa cadastrada. Batidas, ata e cadastro ausentes nas saídas são pendências de evidência. O contrato segue como pré-requisito registrado. `app/docs/LEIS.md:71,80,116–119,138,153` · `app/docs/TICKETS.md:1006` · `app/docs/PROMPTS.md:1484–1486` · `app/docs/GRADE-MESTRA.md:303` · `CLAUDE.md:174–184`

**1 — Se o contrato mudar o significado do número publicado, qual comparação continua sendo o R1 em série histórica?** A **L-002** não responde porque fixa a autoridade do fato, sem definir o destino da série baseada em batidas cruas. A **L-114** não responde porque fixa papel, cadência e destino dos achados, sem definir o insumo do piso. O corte anterior do oráculo independente não responde porque descreve o instrumento anterior à obra dos 43. O aval de 16/11, no registro disponível, encaminha o item 4 para a grade sem explicitar essa transição. A pergunta vale para eventual troca do significado da série e não muda os quatro vereditos legais acima. `app/docs/LEIS.md:60,138,154` · `app/docs/PROMPTS.md:351,2446` · `app/ponto/calculador/nucleo.py:177–180` · `app/docs/GRADE-MESTRA.md:303`

## 06/12 18:51 · sessao ec34657c313f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recompor, certificar e pousar PAR-PELO-TURNO | onde: logs/PAR-PELO-TURNO/PROXIMO.md:2-4

=== BRIEF ===

**1. DEPENDÊNCIA — HEAD `d24cb5ff4149eb59c9cf739b6225caffcfbb0f6d`**

- **DIA-DA-BATIDA-JUIZ-UNICO está pousada.** Confirmei que o merge `0747ffc92` é ancestral do HEAD solicitado. O deploy foi registrado em 05/12 às 18:24. `app/docs/BACKLOG.md:1910`; `app/docs/RELATO.md:162`.
- **PAR-PELO-TURNO ainda não pousou.** A matriz RED foi aceita em 22 de 22 classes na cópia `56dd88bac`, que não é ancestral do HEAD solicitado. CATRACA, DIA, RAZAO, E4B e OS6 já estão no HEAD. Falta recompor a PAR sobre essa base, incluindo `app/ponto/turnos.py`, aplicar a cura pela matriz e passar por RED-CERTO, mutantes, suíte inteira, DIFF de sombra e opus final antes do pouso. `app/docs/RELATO.md:2008`; `app/docs/RELATO.md:957`; `app/docs/RELATO.md:162`; `app/docs/RELATO.md:788`; `app/docs/RELATO.md:503`; `app/docs/RELATO.md:307`; `logs/PAR-PELO-TURNO/DOSSIE/dossie_d2.md:64-70`; `logs/PAR-PELO-TURNO/PROXIMO.md:2-4`.

**DEPENDENCIA-PUXA** — `PUXA MOTOR-LE-O-TURNO -> PAR-PELO-TURNO`. O pré-requisito herda a vez porque a fatia 1 precisa da geometria e da atribuição de dia da PAR na base de `app/ponto/turnos.py`. `.claude/skills/fila-e-dossie/SKILL.md:35`; `logs/MOTOR-LE-O-TURNO/DOSSIE/r.md:3`; `logs/MOTOR-LE-O-TURNO/PROXIMO.md:9`.

travada por: PAR-PELO-TURNO

=== FIM BRIEF ===

## 06/12 18:44 · sessao bb28b7eebb56 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: levar :2691 ao Code como PAREI ! e encaminhar os 13 sítios cobertos à fatia 1 PAR | onde: app/ponto/motor_calculo_v2.py:2691

## Aval de motor

O aval está na linha **MOTOR-LE-O-TURNO**. Na cópia, `BACKLOG.md:2447` é `COMBOIO-1911-D` e `DP-LOTE-SEM-TRAVA` está em `:2448`. A trava é literal: “ponto/motor_calculo_v2.py: so com aval explicito do Ronald.” `app/docs/BACKLOG.md:2447`, `app/docs/BACKLOG.md:2448`, `app/docs/BACKLOG.md:2490`, `CLAUDE.md:119`.

Trechos literais do aval registrado no `BACKLOG.md`:

> “padrao=juiz unico; aval motor so ESTE escopo”
>
> “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.”
>
> “FATIA 1 PAR: MOTOR-PASSA-O-TURNO-A-VOLTA (573), col882 TURNO-ABERTO-DIA-CHEIO, JUIZ-DO-PAR-DUAS-ENTRADAS.”
>
> “RED casos pela regra antes; DIFF 10+11 por dono; exportada so Pauta DP; col865 com o DP.”

`app/docs/BACKLOG.md:2490`. O `PROMPTS.md` registra o mesmo aval em 07/11 às 08:15. No código, `core/juizes.py` aponta `ponto/turnos.py::turnos_do_colab` como autoridade da pertença da batida. `app/docs/PROMPTS.md:1941`, `app/core/juizes.py:216`.

Apliquei o aval à **leitura do par e do dia julgados**. A ordem das 18:45 põe na fatia 1 os sítios do anexo que passam nessa conferência, inclusive leitores de dia. A volta do intervalo já está nomeada na fatia 1, a pontualidade foi remetida à obra e o dia do par tem complemento próprio. A linha `MOTOR-LE-O-TURNO-INSTRUMENTO` registra a medição por AST. `app/docs/PROMPTS.md:3606`, `app/docs/BACKLOG.md:945`, `app/docs/PROMPTS.md:3160`, `app/docs/PROMPTS.md:2928`, `app/docs/BACKLOG.md:2100`, `app/docs/BACKLOG.md:2491`.

O `RELATO-ARQUIVO.md` registra a colheita do `DOSSIE` e a localização do `PROXIMO.md`. O conteúdo desses dois arquivos e do original `logs/motor_turno/aval.txt`, a identidade Git da cópia e os efeitos em produção ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:58620`, `app/docs/PROMPTS.md:1941`.

## Conferência dos 14 sítios

**Feriado** na última coluna significa arquivo em comum no escopo registrado de `FERIADO-L097-HERANCA-D1`, preservada em voo pela ordem das 18:45. O relato registra a etapa em curso como prova e frota, com **diff de produção zero**. Edição concorrente do motor nessa etapa [nao verificado]. `app/docs/BACKLOG.md:2299`, `app/docs/PROMPTS.md:3606`, `app/docs/RELATO.md:646`, `app/docs/RELATO.md:659`.

| Sítio e função | O que muda | Cabe no aval? | Arquivo comum com outra obra em voo? |
|---|---|---|---|
| `app/ponto/motor_calculo_v2.py:626` `_periodos_pelo_marco` | Escolher as células de ata pelo dia atribuído às marcas apuráveis. `periodos_do_dia` segue lendo a ata da célula escolhida. `:645`, `:659`, `:664`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:734` `_periodos_pelo_marco` | Na substituição pela ata, retirar os pares do dia julgado. No mensal, tratar a chave ausente pelo julgamento do par. O caminho avulso tem degradação civil documentada. `:727`, `:730`, `:2594`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” Há antecedente explícito para o filtro de períodos. `app/docs/BACKLOG.md:2490`, `app/docs/BACKLOG.md:1882`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:735` `_periodos_pelo_marco` | Retirar os intervalos pela mesma atribuição usada para os pares substituídos pela ata. `:730`, `:734`, `:735`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” O antecedente nomeia também o filtro de intervalos. `app/docs/BACKLOG.md:2490`, `app/docs/BACKLOG.md:1882`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:1054` `MotorBase._dia_do_turno_do_par` | Entregar o dia julgado da entrada crua à janela de HE quando faltar a chave no mensal. O **SIM** cobre essa integração; o cálculo genuinamente avulso tem degradação civil declarada. `:1043`, `:1047`, `:1719`. | **SIM** — “dia do par = juiz do turno (L-085)”. O corte da janela tem escopo próprio: “so na ancora da janela de HE”. `app/docs/PROMPTS.md:2928`, `app/docs/CORTES.md:653`. | Feriado. O auxiliar também serve ao feriado no avulso. `app/ponto/motor_calculo_v2.py:3105`, `app/ponto/motor_calculo_v2.py:3559`. |
| `app/ponto/motor_calculo_v2.py:1399` `MotorBase._previsto_do_dia` | Passar o dia julgado aos chamadores de período que hoje entregam um instante; usar esse dia na consulta do previsto e do piso de intrajornada. `:1425`, `:2078`, `:3076`, `:3146`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” A mudança coberta é a chave da consulta. `app/docs/BACKLOG.md:2490`, `CLAUDE.md:125`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:1485` `MotorBase._intervalo_descontado_no_dia` | Consultar, pelo dia julgado, quanto intervalo o previsto daquele período já deduziu. `:1499`, `:2056`, `:3151`, `:3578`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” A leitura da grade continua em `intervalo_declarado_do_dia`. `app/docs/BACKLOG.md:2490`, `app/ponto/motor_calculo_v2.py:1494`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2306` `MotorBase._julgar_pontualidade` | Carregar os marcos de pontualidade pelo dia julgado, hoje tirado de `e.date()`. `:2276`, `:2301`, `:2306`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO” e “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2346` `MotorBase._julgar_pontualidade` | Ancorar o instante previsto de entrada no dia julgado, antes de medir a diferença. `:2344`, `:2346`, `:2350`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO”. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2371` `MotorBase._julgar_pontualidade` | Entregar o turno julgado à régua da volta do intervalo. Hoje a chamada recebe `e.date()`, marcos e pontas do período. `:2370`, `:2372`. | **SIM** — “O motor passa o turno a `escala/regua_defesa.py::cumpriu_a_volta_do_intervalo`”. É item literal da fatia 1. `app/docs/BACKLOG.md:945`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2451` `MotorBase._julgar_pontualidade` | Na entrada de madrugada de turno que cruza, usar o dia de início já julgado. Hoje o ramo deduz a véspera pela hora da entrada. `:2440`, `:2450`, `:2454`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO” e “cauda = dia de inicio do plantao”. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2453` `MotorBase._julgar_pontualidade` | No outro ramo do turno que cruza, usar o mesmo dia de início julgado como base para o marco de saída em D+1. `:2450`, `:2453`, `:2454`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO”. A obra cobre a origem do dia que ancora o marco. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2463` `MotorBase._julgar_pontualidade` | No turno que não cruza, fixar o marco de saída no próprio dia julgado. Hoje vem da data civil da entrada crua. `:2441`, `:2463`, `:2465`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO”. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2663` `MotorBase.calcular_mes` | Onde falta a entrada no mapa mensal, transportar ou recompor o dia do par pelo juiz antes do corte da competência. O ramo de herança vem depois. `:2663`, `:2665`, `:2713`. | **SIM** — “dia do par = juiz do turno (L-085)” e “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” `app/docs/PROMPTS.md:2928`, `app/docs/BACKLOG.md:2490`. | Feriado, no mesmo laço mensal. `app/docs/BACKLOG.md:2299`. |
| `app/ponto/motor_calculo_v2.py:2691` `MotorBase.calcular_mes` | Rever a atribuição que sobrescreve o dia do par com `_prev_dj` depois do crivo do vão, da cobertura e da virada de vínculo. O predicado inclusivo está em `:2667`; a sobrescrita está em `:2691`. `:2665`, `:2670`, `:2678`, `:2688`. | **NÃO** — o aval específico destina a extração do predicado, com valor igual, ao `ACHADO-MOTORBASE-VAO-6H`. A borda exata tem fatia própria no mesmo ticket. Alterar a sobrescrita em `:2691` na PAR exige aval específico para esse efeito. `app/docs/PROMPTS.md:3481`, `app/docs/PROMPTS.md:3497`, `app/docs/PROMPTS.md:3498`, `app/docs/TICKETS.md:1205`. | Feriado, no mesmo laço. `VAO-DA-JORNADA-JUIZ` também compartilha o motor e está registrada como fatia da `ESMERIL-V2`, sem vez antes do 20/20. `app/docs/BACKLOG.md:2299`, `app/docs/BACKLOG.md:2359`, `app/docs/PROMPTS.md:3545`. |

Há também registro histórico de arquivo em comum com `PAR-PELO-TURNO`. O dossiê antigo a lista como pré-requisito, junto com `DIA-DA-BATIDA-JUIZ-UNICO`, cujo pouso está registrado. O diff e o estado de voo atuais da `PAR-PELO-TURNO` ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:56044`, `app/docs/RELATO-ARQUIVO.md:58620`, `app/docs/BACKLOG.md:1910`.

## Listas para o Code

- **NÃO-CABE — `PAREI !` (1).** `app/ponto/motor_calculo_v2.py:2691`. Levar a sobrescrita do dia pelo ramo de herança para decisão explícita de escopo, com o ticket `ACHADO-MOTORBASE-VAO-6H` e seu aval próprio. `app/docs/PROMPTS.md:3497`, `app/docs/PROMPTS.md:3498`, `app/docs/PROMPTS.md:3606`.
- **CABE — fatia 1 PAR (13), em `app/ponto/motor_calculo_v2.py`.** `:626`, `:734`, `:735`, `:1054`, `:1399`, `:1485`, `:2306`, `:2346`, `:2371`, `:2451`, `:2453`, `:2463`, `:2663`. O escopo é transportar o par e o dia julgados às atas, à janela, à grade e à pontualidade, com os REDs e o DIFF por dono do aval. `app/docs/BACKLOG.md:2490`, `app/docs/PROMPTS.md:3160`, `app/docs/PROMPTS.md:3606`.

_11012 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
