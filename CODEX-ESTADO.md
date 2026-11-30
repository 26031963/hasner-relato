# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 03:02** · publicado em **30/11/2026 03:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 03:02 · sessao fc2f3fe02035 · - · - · origem=Ronald (tmux)

- O despacho aceita um `lanca.sh` que executa ação proibida. O filtro procura palavras no texto bruto e o Bash interpreta o arquivo depois. Conferi em memória que `git 'mer''ge' main` passa. Trocar o arquivo entre a leitura e a execução também basta, pois sob a trava só se relê `PROXIMO.md`. A fixture aprovada roda `printf` sem passar pela admissão. `bin/rc_sem_colher.py:136-139,510-536,557-560,578-579`, `bin/tests/test_rc_sem_colher.sh:997-1002,1043-1046`.
- A reserva de execução é SHA-256 do texto de `PROXIMO.md`, com `<hash> <volta>` em `.despacho` sob `flock` exclusivo não bloqueante. O juiz sincroniza a reserva antes de executar e a cancela no rc 2/75. O wrapper também devolve 75 por `LIMITE` depois de executar Codex. Exemplo com papel verificador, saída fora de `logs/OB-B` e limite após iniciar Codex, o `.rc` original continua colhível e a rodada seguinte chama o mesmo plano. D5 já demonstra o efeito seguido de retry ao remover o recibo entre rodadas. `bin/rc_sem_colher.py:176-192,553-589`, `bin/codex_admissao.py:93-100`, `bin/codex_pergunta.sh:96,217-238,718-725,985-989,1047-1056`, `bin/tests/test_rc_sem_colher.sh:1062-1068`.
- Pausa presente no check recusa. A publicação sob a meta-trava pode ocorrer entre o check e o subprocesso, e o verificador não passa pelo ramo que revalida a pausa do construtor. `bin/pausar.sh:23-30,69-71`, `bin/rc_sem_colher.py:557-579`, `bin/codex_pergunta.sh:467,539-552,942-946`.
- A marca de colheita usa a foto anterior ao lançamento e escreve depois sem reler o RELATO sob sua trava. Se a sessão colher o mesmo rc enquanto o launcher roda, o juiz apenda outra marca. A hora escrita vem da borda anterior ao lançamento. A trava de obra segue tomada através da execução e do `flock` bloqueante do diretório do RELATO. Outro titular que detenha esse último inode mantém a espera aberta após o launcher retornar. O mesmo inode tem aquisição limitada na porta canônica do arquivo. `bin/rc_sem_colher.py:539-589,595-605,632-634,713`, `app/docs/RELATO.md:16409`, `app/core/esteira_vigia.py:834-860`.
- A medida informada de 01:36:39 a 02:04:12 dá 27min33s. Timestamps brutos [nao verificado]. O shell só aplica `timeout 300` ao laço posterior, o juiz espera Bash e o wrapper espera Codex. O `.rc` novo só encerra o laço e é listado, o juiz é consultado no início de outra espera. O carimbo do Stop é limitação de frequência por evento e inexiste disparo de parede independente na configuração inspecionada. `bin/disjuntor.py:2144-2151`, `bin/rc_sem_colher.py:578-579`, `bin/codex_pergunta.sh:980-989`, `CLAUDE.md:348-351`, `.claude/settings.json:3-10`, `bin/hook_stop_fila1.py:1704-1727,1790`.
- Para `OBRA PARADA`, conferi em memória a mesma foto de OB-B, rc 11:40 e relógio 12:00. Colhido às 11:43 lista desde 11:44. Superado às 11:43 devolve lista vazia. Um brief há 960 s e rc anterior sem colheita também devolvem lista vazia. Sem `PROXIMO.md`, o brief posterior suprime ainda `RC SEM COLHER`. `bin/rc_sem_colher.py:242-262,302-308,488-506`.
- Timeout ou carimbo inválido preservam silêncio via falha-aberto, mas pulam a transição que o Stop fazia depois de `BACKLOG ilegivel`. Exemplo `PAREI` com borda preenchida e carimbo symlink conserva a borda antiga, pois `_libera_zerando` deixa de rodar. Retorno estranho ou script `.py` ausente produz retorno não zero capturado e segue a decisão. Dois Stops concorrentes podem ler o carimbo vencido antes da gravação e ambos chamar o juiz. `bin/hook_stop_fila1.py:143-153,696-703,1092-1097,1709-1727,1781-1802,1863-1864`.

## 30/11 03:01 · sessao 23b933445bd1 · - · - · origem=Ronald (tmux)

OBRA PARADA diverge do contrato c7 para `superado`. Com RAIAS fresca, `OB-B/v1/r.rc` às 11:40 e apenas `- 11:43 superado OB-B v1/r.rc (11:40)`, às 12:00 sem job a obra some de PARADA e de SEM COLHER. Reproduzi PARADA em memória. A marca suprime SEM COLHER e invalida a colheita usada por PARADA. `bin/rc_sem_colher.py:156-158,255-264,302-308,488-493`

O passo de sessão na própria D8 é `merge`, mas a asserção exige o estado da célula, `verificador devido`. O c7 pede o estado no caso geral. Para o caso específico do contrato v2 item 3(c), o plano da sessão sequer é lido. A publicação recente do plano também não reinicia o prazo, pois `PROXIMO.md` é excluído da foto de atividade. `bin/tests/test_rc_sem_colher.sh:924-945,989-992`; `bin/rc_sem_colher.py:222-223,475-506`

Uma lease realmente viva pode deixar a obra listar se outra chamada segura simultaneamente `meta.lock`. A sonda escolhe `False` sem examinar o JSON ou o flock da vaga. O vigia usa `_ocupada` para PARADA, enquanto OCIOSA recompõe o mesmo predicado e pode sondar a mesma obra outra vez. `bin/rc_sem_colher.py:392-408,456-472,503-506,723-725`

Os IDs da lista vêm de todas as raias, e o estado terminal é delegado ao juiz existente. A interseção com a foto perde pastas e `.rc` com mais de 24h, embora o ID ainda esteja em RAIAS. O início normal usa o fim do minuto de colheita e o mtime da volta montada, escolhendo o maior, e exige mais de 900 s. `bin/rc_sem_colher.py:119,195-245,475-506`; `bin/hook_stop_fila1.py:156-175`

A marca automática também usa o horário da entrada do juiz depois que o lançamento síncrono termina. Um lançamento iniciado às 01:36 que termina às 02:04 com rc 1 e sem `.rc` novo grava `01:36` na colheita de 02:04. Com brief de 01:35, a avaliação seguinte pode acusar desde 01:37. `bin/rc_sem_colher.py:493-506,537-540,578-586,713`

Amostrei três mutantes em memória. `parada-cabeca-R1` eliminou a não-cabeça OB-B. `parada-do-rc-R2` trocou `desde=11:44` por `11:30`. `parada-fora-da-raia-R4` reinseriu PUSH. O harness exige âncora única e `AssertionError`. A suíte integral escreve arquivos e ficou [nao verificado]. `bin/tests/test_rc_sem_colher.sh:924-943,989-992,1200-1216,1358-1365`

## 30/11 02:59 · sessao 184140007b59 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## 1. O que a R3b fecha

**Item 4 — parcial.** A R3b entrega o R4 por empresa para 11/2026. O delta R5 da segunda rodada, o alarme de órfãs e a conferência do uso do admin nos casos ainda retidos ficam [nao verificado]. O BECO anterior já fornece o nominal de (a) e os totais de (b)–(f). A igualdade das contagens de `ExportacaoDominio` e `FechamentoMensal` na R3b verifica apenas essas duas cardinalidades. `stdout JSON:1–3` · `app/docs/RELATO.md:15303` · `app/docs/PROMPTS.md:3155–3157` · `bin/r5_idempotencia_frota.py:40–101,122–133`

**Sonda mínima restante do item 4:**

1. **R5.** Obter, a partir da mesma foto inicial, o delta `foto3 − foto2` para 11/2026, empresas 2/3/4, em célula/ata, chamado, `DiaPago` e hash do `FechamentoMensal`, com nascidos, mortos e alterados. O roteiro existente está fixado na 10 e executa cartório com `apply` e recálculo. O delta precisa vir de uma execução em sombra com escrita, fora desta leitura. `bin/r5_idempotencia_frota.py:26–27,40–101,104–132`
2. **Órfãs e BECO.** Contar por empresa as órfãs que o vigia indica como encerráveis e sem evento pendente vivo, filtrando `data_evento` pela janela de cada empresa. Reaproveitar o nominal de (a) e os totais de (b)–(f). Cruzar só os casos ainda retidos e devolver `colNN`, dia, motivo, porta oferecida, quem podia agir e ato registrado, se houver. Nas duas retenções de (e), acrescentar a guarda que efetivamente barrou o caso. `app/chamados/reconciliador.py:1166–1176,1325–1341,440–463,558–598` · `app/ponto/janelas.py:54–57` · `app/chamados/models.py:677–712` · `app/folha/fora_da_folha.py:231–250` · `app/core/models.py:285–306`

**Item 5 — medido no escopo do validador interno.** Empresas 2/3/4 com **362 / 62 / 16 linhas**, zero erros de cada tipo e **2 / 0 / 1** saídas no crivo cadastral. A view passa os mesmos fechamentos em memória à classificação e à montagem e valida as linhas resultantes. A identidade da foto com a do BECO e o reuso dos mesmos objetos na execução da sonda ficam [nao verificado]. Para fechar essa amarração, basta vincular o resultado ao identificador do dump do BECO e à chamada que reutilizou os objetos. Se esse vínculo não existir, basta repetir classificação, montagem e validação na foto do BECO. O leiaute assinado do DP, inclusive 0025, segue [nao verificado]. `stdout JSON:1–3` · `app/folha/views.py:215–220,273–287` · `app/docs/PROMPTS.md:3156–3157,3170`

## 2 e 3. Donos e linhas novas para `lista.md`

O caminho do juiz na cópia é `app/ponto/management/commands/e6_oraculo.py`. Quando há uma divergência por dia-colaborador, `InsumosDoDono.dono(dia)` carrega os insumos reais. Folga indefinida ou vínculo ausente dão **CADASTRO** primeiro. Batida solta real em turno aberto ou paridade ímpar dão **BATIDA**. Depois, fase deslocada lavrada ou Cadastro × Realidade dão **CADASTRO**, e o resíduo dá **ESTRUTURA**. O juiz opera sobre o dia, enquanto a L-099 também cobre diretamente a incoerência entre leitores. `app/ponto/management/commands/e6_oraculo.py:98–110,182–212` · `app/docs/LEIS.md:122` · `app/docs/ESTRUTURAL.md:29–39`

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| R3b · `cartao_x_txt` | 7 | VIVA COM DONO · **ESTRUTURA**, classe cartão lido × fechamento gravado · `O48 / FECHAMENTO-ONLINE`, passo 5. `O1 / COERENCIA-PORTAO` é a obra fechada do portão. `app/docs/BACKLOG.md:1397,1472` | `app/relatorios/cartao_pela_celula.py:44–76,217–254` · `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51–75` · `app/folha/views.py:273–283` | **2 colaboradores na competência inteira**, repetidos nas três saídas. O comando compara rubricas do cartão com o gravado. A diferença contra as linhas montadas em memória, os `colNN` e a causa de cada delta ficam [nao verificado]. O juiz diário não se aplica ao total mensal. `stdout JSON:1–3` |
| R3b · `he_pendente` | 7 | PASSIVO OPERACIONAL · janela de **CADASTRO** pela L-097. Dono de eventual divergência pela L-099 [nao verificado]. `app/docs/LEIS.md:115,122` | `app/folha/porta_export.py:155–201,483–502` · `app/ponto/services/espelho.py:741–768` | **2.539 / 617 / 151** entradas do espelho. A coleta conta por ponta e também transporta o caso de dia sem previsto inteiro. O filtro de decisão viva é aplicado na trava. `stdout JSON:1–3` · `app/folha/porta_export.py:691–706` |
| R3b · `he_pendente_trava_dias` | 7 | PASSIVO DO ADMIN · **CADASTRO** para a regra da janela e do limite, decisão do admin pela L-097 e O214. Erro cadastral ou outro defeito individual [nao verificado]. `app/docs/LEIS.md:115` · `app/docs/BACKLOG.md:1313` | `app/folha/porta_export.py:205–242,691–706` · `app/ponto/services/gestao_he.py:69–95` | **0 / 0 / 9** dias-colaborador únicos acima do limite e sem decisão vigente. A trava estava ligada nas três empresas. `stdout JSON:1–3` |
| R3b · `lavratura_sem_furo_apurado` | 7 | VIVA COM DONO · **ESTRUTURA**, classe lavratura sem apuração de furo · `O140`. `app/docs/BACKLOG.md:1367` | `app/folha/porta_export.py:429–439,717–719` · `app/ponto/services/dia_pago.py:599–622` | **1 / 3 / 0** colaboradores com pelo menos uma linha diária de `DiaPago` com `furo_apurado=NULL` no escopo da testemunha. A regra declara o dono e mantém o sinal fora de `falhas`. `stdout JSON:1–3` |
| R3b · `dias_em_aberto` | 7 | VIVA -- precisa sonda · passivo do DP pela regra escrita. Dono L-099 por dia [nao verificado]. `app/docs/LEIS.md:87,122` · `app/docs/BACKLOG.md:1437` | `app/ponto/services/dia_decidido.py:354–363` · `app/ponto/services/dias_em_aberto.py:40–47,77–85` · `app/ponto/management/commands/e6_oraculo.py:98–110,182–195` | **93 / 3 / 2** dias. A lista reúne turno aberto, saída órfã e furo apurado, descontando os já decididos e o turno em curso. Para atribuir **BATIDA**, **CADASTRO** ou **ESTRUTURA**, falta o dia-colaborador e a leitura dos insumos do juiz. `stdout JSON:1–3` |
| R3b · `espelho_x_dia_pago` | 7 | VIVA -- precisa sonda · **ESTRUTURA** para a quebra de paridade R4 sob os mesmos insumos. Classe espelho calculado × `DiaPago` lavrado · `O-DIA-PAGO`, fatia 2. Dono L-099 por dia e obra da causa específica [nao verificado]. `app/docs/LEIS.md:122,154` · `app/docs/BACKLOG.md:1272` | `app/folha/porta_export.py:57–77,106–125,602–616` · `app/ponto/management/commands/e6_oraculo.py:182–195` | **7 / 0 / 0** diferenças diárias. Para atribuir a causa, faltam `colNN`, dia, os dois valores e o carimbo da lavra. O `ESPELHO-FERIADO-DOBRA` do BACKLOG é um antecedente fechado da competência 10. A correspondência com os sete da 11 fica [nao verificado]. `stdout JSON:1–3` · `app/ponto/models.py:378–383` · `app/docs/BACKLOG.md:1677` |
| R3b · `linha_x_badge_nao_medido.fora_do_txt` | 7 | COBERTURA · sem dono L-099 para o contador. Motivo individual da exclusão [nao verificado]. `app/docs/LEIS.md:122` · `app/folha/porta_export.py:258–276` | `app/folha/porta_export.py:385–400,450–457,662–677` | **258 / 60 / 7** comparações sem badge. `fora_do_txt` é o motivo devolvido quando o comparador recebe `badge=None`. O número mede ausência de comparação. `stdout JSON:1–3` |
| R3b · `falhas` | 7 | AGREGADO · herda os donos dos componentes. `O292` cobre a decomposição por empresa e competência. `app/docs/BACKLOG.md:1724` | `app/folha/porta_export.py:691–706,738–742,768–779` | **2 / 2 / 11**. São **2** de cartão × gravado na competência, contados uma vez, mais **9** dias de HE da emp4. `falhas_proprias = 0 / 0 / 9` e `falhas_da_competencia = 2 / 2 / 2`. `stdout JSON:1–3` |
| R3b · crivo `sem_codigo_dominio` | 7 | VIVA · **CADASTRO**, lista do admin pela regra escrita. `app/docs/LEIS.md:122` · `app/folha/export.py:980–983` | `app/folha/export.py:819–833,980–983` | **1 / 0 / 1** no campo `codigo_dominio`. Emp2 `col677` e emp4 `col758`, fora antes da montagem. `stdout JSON:1,3` |
| R3b · crivo `codigo_dominio_invalido` | 7 | VIVA · **CADASTRO**, lista do admin. `CODIGO-DOMINIO-VALIDO` cobre o crivo. `app/docs/LEIS.md:122` · `app/docs/BACKLOG.md:2089` | `app/folha/export.py:819–833,984–989` | **1 / 0 / 0** no campo `codigo_dominio`. Emp2 `col1041`, fora antes da montagem. Correção individual do cadastro [nao verificado]. `stdout JSON:1` |

## 30/11 02:56 · sessao f04aa22d2e90 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 4

1. **O vínculo ainda aceita uma árvore da obra errada.** Se um commit alcançável carrega a árvore de Y e declara apenas `OBRA: OBRA-X`, `_tree_da_obra` devolve `True` para X. Com os demais requisitos satisfeitos, essa árvore pode soltar X. O código prova a existência de uma mensagem com o ID, enquanto o handback exige a árvore do `HEAD` efetivamente lido. Confirmei o retorno com a saída do Git simulada em memória. `bin/disjuntor.py:1024`, `bin/disjuntor.py:1033`, `bin/disjuntor.py:1371`, `.claude/agents/verificador.md:19`
2. **Uma reprovação com meta ilegível arma o B3 sem guardar a árvore.** Com `PermissionError` no meta de `r1`, o handback `ACHADO` sobre A grava `r1` em `reprovados`, mas a árvore fica fora de `arvores_reprovadas`. Reproduzi em memória: após o rearme arquivar `r1`, um segundo transcript reprova C e aprova A com mudança só em `app/docs/`. Na segunda varredura, X solta. O selo entre transcripts usa meta legível. `bin/disjuntor.py:938`, `bin/disjuntor.py:945`, `bin/disjuntor.py:956`, `bin/disjuntor.py:1215`, `bin/disjuntor.py:1343`, `bin/disjuntor.py:1491`, `bin/tests/test_b3_solta_sozinho.sh:560`
3. **Um meta legível com papel ausente ainda faz a reprovação sumir da varredura.** Com o mesmo `REPROVADO` legível e `meta.json` igual a `{}`, `_meta(estrito=True)` devolve `{}`. A varredura pula o agente e o PreToolUse de `git commit` recebe `[True]` sem gravar a reprovação. Confirmei em memória. O selo simula falta de permissão, enquanto `{}` percorre outro ramo. `bin/disjuntor.py:467`, `bin/disjuntor.py:932`, `bin/disjuntor.py:1177`, `bin/disjuntor.py:2841`, `bin/tests/test_b3_solta_sozinho.sh:578`
4. **O escritor confirma histórico que o leitor considera inutilizável.** Com `arvores_reprovadas: [7]`, o escritor acrescenta A e retorna `[True]` se gravar. `_candidata_solta` rejeita `[7, A]`. Um `ACHADO` com 40 hex de objeto inexistente também entra no histórico antes da prova. Depois de arquivado e fora do transcript, esse OID continua vetando aprovações futuras quando o `diff-tree` falha, mesmo após rearme. O selo de histórico ilegível usa um objeto JSON inteiro, e o selo do hex inventado reinicia a fixture antes de testar outra volta. `bin/disjuntor.py:685`, `bin/disjuntor.py:1215`, `bin/disjuntor.py:1311`, `bin/disjuntor.py:1340`, `bin/disjuntor.py:1000`, `bin/disjuntor.py:1376`, `bin/disjuntor.py:1491`, `bin/tests/test_b3_solta_sozinho.sh:619`, `bin/tests/test_b3_solta_sozinho.sh:203`

### Os quatro exemplos da ver5

| Ponto | Resultado na c9 e selo que acusa a reversão |
|---|---|
| **1. Declaração ambígua ou forjada** | `OBRA: OBRA-X OBRA-Y` produz `[None]`, o merge dá RC 1 e a linha deixa de vincular a árvore. `APROVA-DIFF OBRA-X OBRA-Y` deixa de fornecer digest para X. A declaração forjada com um único ID continua aceitando o vínculo do bloqueio 1. `c_declaracao_de_duas_obras` acusa a reversão no passo **2** para vínculo, **5** para a resposta do merge e **7** para recibo. `bin/disjuntor.py:651`, `bin/disjuntor.py:1033`, `bin/disjuntor.py:1685`, `bin/disjuntor.py:1797`, `bin/tests/test_b3_solta_sozinho.sh:537`, `bin/tests/test_b3_solta_sozinho.sh:542`, `bin/tests/test_b3_solta_sozinho.sh:544` |
| **2. A reprovada em outro transcript** | Com meta legível no primeiro transcript, A permanece no histórico após B soltar X. No segundo, A com mudança só em docs e A exata mantêm X parada. `c_reprovada_de_outro_transcript` acusa a retirada da escrita ou da união com o histórico no passo **4**. A variante com meta ilegível ainda falha conforme o bloqueio 2. `bin/disjuntor.py:1215`, `bin/disjuntor.py:1343`, `bin/disjuntor.py:1376`, `bin/tests/test_b3_solta_sozinho.sh:560`, `bin/tests/test_b3_solta_sozinho.sh:736` |
| **3. Meta ilegível e observação inválida** | O `PermissionError` da ver5 agora arma Y, gera aviso após gravação bem-sucedida e exclui a aprovação daquele agente. `c_meta_ilegivel_conta_contra` acusa as reversões nos passos **1**, **2** e **4**, respectivamente. Com `b3_sem_obra_obs: {"aid":"x"}`, a observação devolve `None` e o commit recebe `B3-NAO-GRAVOU` com o campo no motivo. `c_sem_obra_ilegivel_recusa`, passo **1**. O meta `{}` ainda falha conforme o bloqueio 3. `bin/disjuntor.py:932`, `bin/disjuntor.py:1204`, `bin/disjuntor.py:1298`, `bin/disjuntor.py:2845`, `bin/disjuntor.py:3211`, `bin/tests/test_b3_solta_sozinho.sh:578`, `bin/tests/test_b3_solta_sozinho.sh:593` |
| **4. Ocorrência arquivada com escrita indisponível** | Corrigido na decisão sob trava. Com a chave em `rearmado` ou `liberado` e a árvore já no histórico, duas tentativas podem passar mesmo com falha de escrita. Se a árvore conhecida ainda faltar, o acréscimo exige gravação. `c_arquivada_nao_trava` acusa a exigência indevida nos passos **3/6** e protege a reprovação nova no **7**. `bin/disjuntor.py:1215`, `bin/disjuntor.py:1223`, `bin/disjuntor.py:1309`, `bin/tests/test_b3_solta_sozinho.sh:604`, `bin/tests/test_b3_solta_sozinho.sh:747` |

### Histórico, leitores e recibo

- **Histórico.** O único escritor lógico encontrado é `decide_b3._fn`, com `setdefault` e `append`. `_com_estado` grava fisicamente o JSON sob `flock`. A candidatura é o único leitor para decisão e a prova recebe a união já calculada. Rearme, solta por `ERRO-BOBO`, solta por `DESENHO` e migração preservam o campo. Rodar duas vezes com os mesmos OIDs preserva a lista sem duplicatas. O estado **inteiro** pode mudar entre as duas chamadas: se reprovação e aprovação já estão no transcript, a primeira chamada arma e a segunda pode soltar. Campo ausente equivale a lista vazia. Um valor como `{}` impede a solta automática e produz motivo no recibo se houver árvore a anotar. Uma lista com elemento de outro tipo percorre o bloqueio 4. `bin/disjuntor.py:863`, `bin/disjuntor.py:382`, `bin/disjuntor.py:1213`, `bin/disjuntor.py:1238`, `bin/disjuntor.py:1258`, `bin/disjuntor.py:1284`, `bin/disjuntor.py:1340`, `bin/disjuntor.py:1376`, `bin/disjuntor.py:1491`
- **Declaração.** Merge e `_tree_da_obra` compartilham `_obras_do_texto`. `APROVA-DIFF` usa o mesmo validador de identidade e descarta a linha ambígua. `commit_msg.sh` delega ao merge quando há `MERGE_HEAD` e recusa RC 1. O Stop consulta `julga_b3` e reconhece citações no RELATO, onde X e Y podem ser nomeados separadamente. `rc_sem_colher.py` lê nomes de diretório e marcas de colheita do RELATO. `regua_tickets.sh` lê citações entre colchetes com dígito e confere a tabela. A linha do exemplo fica fora desses dois últimos formatos. `bin/disjuntor.py:655`, `bin/disjuntor.py:808`, `bin/disjuntor.py:1010`, `bin/disjuntor.py:1033`, `bin/disjuntor.py:1685`, `bin/disjuntor.py:1797`, `bin/commit_msg.sh:33`, `bin/commit_msg.sh:41`, `bin/hook_stop_fila1.py:117`, `bin/hook_stop_fila1.py:1576`, `bin/rc_sem_colher.py:24`, `bin/rc_sem_colher.py:57`, `bin/regua_tickets.sh:81`
- **Recibo.** Para um acréscimo reconhecido e marcado em `novo`, falha de escrita deixa `[False]` e recusa. Com achado ou final sem obra, JSON de estado ilegível ou trava ocupada abortam antes de `_fn`, deixam `reg=[]` e dão `B3-NAO-GRAVOU` genérico. Sem achado nem final sem obra, `[True]` é posto antes de consultar o estado, então o PreToolUse pode passar apesar da falha. O merge de mão única com estado ilegível ou trava ocupada dá RC 4. Mão dupla sai antes dessa consulta. Há passagem sem a reprovação gravada quando a varredura a perde, como no bloqueio 3. `bin/disjuntor.py:365`, `bin/disjuntor.py:373`, `bin/disjuntor.py:1177`, `bin/disjuntor.py:1311`, `bin/disjuntor.py:1391`, `bin/disjuntor.py:1697`, `bin/disjuntor.py:2841`, `bin/tests/test_b3_solta_sozinho.sh:630`

### Classes e regressões

- **Juiz, escritor, relógio e trava.** A decisão continua em `decide_b3`, e a escrita do histórico tem um único ponto. Apliquei o delta fornecido como evidência da contagem: **0 cláusulas `except` novas**, com **64 cláusulas Python** na cópia, e **0 novos pontos de leitura do relógio**. O fallback de `agora` continua, e o novo aviso de meta ilegível usa o relógio da trilha existente. A prova Git fica entre as duas transações de estado, fora do `flock`, e a segunda recalcula a chave da candidata. No rearme, a ordem continua RELATO → estado → marca `RESPONDIDA` após confirmar a gravação. `bin/disjuntor.py:209`, `bin/disjuntor.py:351`, `bin/disjuntor.py:1175`, `bin/disjuntor.py:1204`, `bin/disjuntor.py:1217`, `bin/disjuntor.py:1251`, `bin/disjuntor.py:1309`, `bin/disjuntor.py:1360`, `bin/disjuntor.py:1473`, `bin/disjuntor.py:1502`
- **Os três mutantes reancorados removem o que declaram.** Cada âncora ocorre uma vez. Apliquei as substituições em memória: `B3-topo-fora-da-trava` move a leitura para fora, violando `b3_atomico` **1**. `v2-id-cru` devolve `O9` para `O9 (C)`, violando `b3` **17**. `v2-obra-cruza-linha` devolve `Y9 FOO-BAR` para `OBRA: Y9` seguido de `FOO-BAR`, violando `b3_codex` **52**. Os executores contam qualquer RC diferente de zero como morte. `bin/tests/test_disjuntor.sh:475`, `bin/tests/test_disjuntor.sh:934`, `bin/tests/test_disjuntor.sh:957`, `bin/tests/test_disjuntor.sh:1295`, `bin/tests/test_disjuntor.sh:1672`, `bin/tests/test_disjuntor.sh:1858`, `bin/tests/test_disjuntor.sh:1982`, `bin/tests/test_b3_solta_sozinho.sh:661`

### FILA

- Estado legado com chave arquivada e transcript indisponível não recupera a árvore. A porta do PreToolUse também continua sem reconhecer `git` e `commit` separados por continuação de linha. `bin/disjuntor.py:928`, `bin/disjuntor.py:1213`, `bin/disjuntor.py:1519`, `bin/disjuntor.py:2831`
- `b3_sem_obra_obs: [7]` também expõe divergência de validação. O escritor aceita acrescentar o ID e o contador devolve `None` para a lista resultante. O selo da ver5 cobre o objeto JSON no lugar da lista. `bin/disjuntor.py:3211`, `bin/disjuntor.py:3232`, `bin/disjuntor.py:3240`, `bin/tests/test_b3_solta_sozinho.sh:593`
- As sondas foram em memória, com Git, gravação e falhas simulados quando necessário. As suítes integrais criam arquivos temporários. Identidade Git da cópia, RCs integrais, logs RED, censo e incidência em produção ficam **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:29`, `bin/tests/test_disjuntor.sh:37`

## 30/11 02:56 · sessao 1437d316bc0e · INVENTARIO-PELA-REGRA · sonda · origem=Code

## R3b na sombra · 11/2026

As referências `stdout JSON:1`, `:2` e `:3` identificam as três linhas JSON do dado raspado, na ordem das empresas 2, 3 e 4.

| Empresa | R4 — contadores diferentes de zero | `cartao_x_txt` | Item 5 — linhas e erros de layout | Item 5 — saídas pelo crivo cadastral | `antes == depois` |
|---|---|---:|---|---|---|
| **2** | `universo=220`, `dias_em_aberto=93`, `espelho_x_dia_pago=7`, `he_pendente=2539`, `lavratura_sem_furo_apurado=1`, `linha_x_badge_nao_medido.fora_do_txt=258`, `falhas=2`, `falhas_da_competencia=2` | **2** | **362** linhas, **0** erros de cada tipo | **2** saídas. `sem_codigo_dominio=1` (`col677`, campo `codigo_dominio`), `codigo_dominio_invalido=1` (`col1041`, campo `codigo_dominio`), `cadastro_zero=0` | **Sim.** `ExportacaoDominio=0`, `FechamentoMensal=478` nas duas contagens. `stdout JSON:1` |
| **3** | `universo=57`, `dias_em_aberto=3`, `he_pendente=617`, `lavratura_sem_furo_apurado=3`, `linha_x_badge_nao_medido.fora_do_txt=60`, `falhas=2`, `falhas_da_competencia=2` | **2** | **62** linhas, **0** erros de cada tipo | **0** saídas. `sem_codigo_dominio=0`, `codigo_dominio_invalido=0`, `cadastro_zero=0` | **Sim.** `ExportacaoDominio=0`, `FechamentoMensal=117` nas duas contagens. `stdout JSON:2` |
| **4** | `universo=16`, `dias_em_aberto=2`, `he_pendente=151`, `he_pendente_trava_dias=9`, `linha_x_badge_nao_medido.fora_do_txt=7`, `falhas=11`, `falhas_da_competencia=2`, `falhas_proprias=9` | **2** | **16** linhas, **0** erros de cada tipo | **1** saída. `sem_codigo_dominio=1` (`col758`, campo `codigo_dominio`), `codigo_dominio_invalido=0`, `cadastro_zero=0` | **Sim.** `ExportacaoDominio=0`, `FechamentoMensal=23` nas duas contagens. `stdout JSON:3` |

- **R4.** `cartao_x_txt=2` é uma contagem da competência inteira e entra uma vez em qualquer soma entre empresas. A trava de HE estava ligada nas três empresas, com **0 / 0 / 9** dias acima do limite e sem decisão. `fora_do_txt` registra casos em que a comparação linha × badge ficou sem medição. `stdout JSON:1–3` · [app/folha/porta_export.py:258](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/porta_export.py:258) · [app/folha/porta_export.py:691](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/porta_export.py:691) · [app/folha/porta_export.py:766](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/porta_export.py:766)
- **Layout.** Em cada empresa, deu zero para tamanho, constante e campo não numérico do `reg10`; tamanho, formato e data inválida do `reg11`; quantidade de `reg11` diferente do valor da rubrica `8792`; e linha desconhecida. Os três `colNN` da tabela saíram pelo crivo antes da montagem. `stdout JSON:1–3` · [app/folha/export.py:266](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/export.py:266) · [app/folha/export.py:821](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/export.py:821) · [app/folha/export.py:980](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/export.py:980)
- **Execução.** O trecho fornecido traz os três JSONs, com `erro_cartao_x_txt=false` nos três, e nenhum traceback. Código de saída do processo [nao verificado]. `stdout JSON:1–3`

## O que fica MEDIDO no R2

- **Item 4 — MEDIDO na parte R4.** R5, becos e órfãs para este recorte ficam [nao verificado]. O R5 exige comparar o estado após a segunda rodada com o estado após a primeira. A igualdade das duas contagens da R3b cobre `ExportacaoDominio` e `FechamentoMensal`. `stdout JSON:1–3` · [app/docs/PROMPTS.md:3155](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/docs/PROMPTS.md:3155) · [bin/r5_idempotencia_frota.py:122](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/bin/r5_idempotencia_frota.py:122)
- **Item 5 — MEDIDO.** A montagem, a validação de layout e o crivo cadastral estão medidos nas três empresas da comp. 11/2026. A view chama a montagem e, em seguida, `validar_layout_dominio`. `stdout JSON:1–3` · [app/docs/PROMPTS.md:3156](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/docs/PROMPTS.md:3156) · [app/folha/views.py:270](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/folha/views.py:270)

**Próxima menor medição:** contar as órfãs sem evento nas empresas 2/3/4, recortando pela janela da comp. 11 de cada empresa e reaproveitando o predicado de leitura do vigia. O comando aceita filtro por colaborador, então o recorte por empresa e competência precisa ser aplicado na coleta. [app/ponto/management/commands/reconciliar_perguntas_orfas.py:24](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/ponto/management/commands/reconciliar_perguntas_orfas.py:24) · [app/chamados/reconciliador.py:1325](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/chamados/reconciliador.py:1325) · [app/ponto/janelas.py:54](/home/ronald/codex_ws/bf674e931a7acb37646a2aefc3be4e580d9bf787/app/ponto/janelas.py:54)

## 30/11 02:51 · sessao 26325395ccb6 · E4C-F8 · leitura · origem=Code

A sonda chama `flip_automatico --competencia` em seco, com o relógio fixado em **30/11/2026 às 07:12:00, America/Sao_Paulo**. O comando calcula a janela com todas as empresas ativas e chama o `avaliar_fila` da árvore montada. A separação entre empresas 2, 3 e 4 acontece só na saída. [app/config/crons.py:707](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/crons.py:707) · [app/ponto/management/commands/flip_automatico.py:24](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:24) · [app/config/settings/base.py:94](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/settings/base.py:94)

- **Fronteira seco/apply.** O comando monta o lote e retorna em `:52` com `apply=False`. A chamada a `flip_tipo`, as notas e o push ficam depois desse retorno. A sonda ainda abre uma transação PostgreSQL `READ ONLY` e força rollback antes de imprimir. Uma exceção propagada sai com traceback e código 1 pelo `shell --command`. O seletor conserva seus próprios fallbacks, como o de `marcos_do_dia`. [app/ponto/management/commands/flip_automatico.py:38](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:38) · [app/ponto/management/commands/flip_automatico.py:52](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:52) · [app/ponto/management/commands/flip_automatico.py:69](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:69) · [app/ponto/management/commands/flip_automatico.py:79](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:79) · [app/ponto/services/flip_auto.py:71](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:71)
- **O que sai.** `total_AUTO` conta PKs distintos de batida, incluindo os membros dos lotes. `itens_AUTO` conta os itens julgados AUTO. A sonda observa as perguntas da consulta real da fonte 2, antes da busca da vizinha, e publica também os PKs das vizinhas que a função devolveu. Agrupa `recusa_motivo` pelo valor exato e publica só o código do catálogo, um PK representativo e a contagem. O texto armazenado pode conter nome. [app/ponto/management/commands/flip_automatico.py:38](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:38) · [app/ponto/services/flip_auto.py:128](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:128) · [app/chamados/catalogo/recusa.py:96](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/chamados/catalogo/recusa.py:96) · [app/chamados/services/validacao.py:1016](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/chamados/services/validacao.py:1016)
- **Custo.** O caminho seco da árvore nova faz varredura da competência, consulta turnos e simula a grade até duas vezes por candidato. Esse caminho usa pareamento e cálculo do realizado dos turnos, sem executar o motor de folha. O tempo e a carga em produção são [nao verificado]. [app/ponto/services/flip_auto.py:31](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:31) · [app/ponto/services/flip_auto.py:282](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:282) · [app/ponto/services/flip_auto.py:300](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:300) · [app/ponto/services/simular_dia.py:5](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/simular_dia.py:5) · [app/escala/utils.py:1952](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/escala/utils.py:1952) · [app/ponto/turnos.py:795](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/turnos.py:795)

**Velho × novo.** Use o mesmo snapshot da sombra para os dois processos. Monte o `app/` de uma cópia já existente de `bf674e931` na primeira execução e o `app/` da nova na segunda. Compare os `batida_pks_AUTO` por empresa nos dois sentidos e confira `pergunta_pks_consulta_fonte2` para localizar diferenças na fonte 2. Use o contêiner direto abaixo. O `bin/sombra.sh --rodar` consulta a lavra em prod, grava arquivos e repõe a lavra na sombra antes de executar a sonda. A disponibilidade da cópia antiga, do snapshot e a compatibilidade da interface antiga são [nao verificado]. [bin/sombra.sh:136](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:136) · [bin/sombra.sh:157](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:157) · [bin/sombra.sh:182](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:182) · [bin/sombra.sh:483](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:483)

Passe o bloco Python via stdin, por exemplo com um heredoc. Use `SONDA_ARVORE` para o caminho absoluto do `app/` já preparado, com `logs/` e `media/` como pontos de montagem, e `SONDA_ENV` para o env-file existente. Para o par na sombra, use `SONDA_SETTINGS=config.settings.sombra`, `SONDA_HOST=sombra_db`, `SONDA_DB=sombra` e `SONDA_FLIP_ALVO=sombra`. Para uma leitura só da árvore nova em prod, os valores correspondentes são `config.settings.saas`, `saas_db`, `saas_hasner` e `prod`. [bin/sombra.sh:72](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:72) · [bin/sombra.sh:179](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:179) · [app/config/settings/sombra.py:47](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/settings/sombra.py:47) · [app/config/settings/saas.py:83](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/config/settings/saas.py:83)

`docker run --rm -i --read-only --log-driver=none --cpuset-cpus "${TESTE_CPUSET:-4-7}" --cpus 1 --network saas-hasner_default --env-file "$SONDA_ENV" -e DJANGO_SETTINGS_MODULE="$SONDA_SETTINGS" -e POSTGRES_HOST="$SONDA_HOST" -e POSTGRES_DB="$SONDA_DB" -e POSTGRES_PORT=5432 -e SONDA_FLIP_ALVO="$SONDA_FLIP_ALVO" -e 'PGOPTIONS=-c default_transaction_read_only=on' -e HTTP_PROXY=http://127.0.0.1:9 -e HTTPS_PROXY=http://127.0.0.1:9 --mount "type=bind,source=$SONDA_ARVORE,target=/app,readonly" --tmpfs /app/logs --tmpfs /app/media -w /app saas-hasner-core:latest python -B manage.py shell --command 'import sys; exec(compile(sys.stdin.read(), "<sonda-flip>", "exec"))'` [bin/sombra.sh:182](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sombra.sh:182) · [bin/recursos.sh:41](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/recursos.sh:41)

Se a cópia antiga estiver indisponível, a evidência histórica fica em **40=40 e 0/187 de paridade**, conforme o laudo fornecido, que remete a `logs/ESPINHA-BRIEFS/F8/brief.md:78` e `:110`. A árvore nova, sozinha, identifica os PKs candidatos **no snapshot lido**, com o relógio de decisão das 07:12. A igualdade por PK com a antiga, os dados presentes na hora real do cron e os flips efetivamente gravados são [nao verificado]. O `--apply` ainda verifica o usuário `sistema` e passa pelas guardas do escritor. [app/ponto/management/commands/flip_automatico.py:59](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:59) · [app/ponto/services/flip_batida.py:33](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_batida.py:33)

Conferi a sintaxe e o relatório em memória com o comando da cópia e ORM simulado. Totais, PKs, motivos e execução com PostgreSQL real são [nao verificado]. [app/ponto/management/commands/flip_automatico.py:21](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/management/commands/flip_automatico.py:21)

```python
import io
import json
import os
from collections import Counter, defaultdict
from datetime import datetime, timezone as datetime_timezone
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.core.management import call_command
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.recusa import traduzir_recusa
from chamados.models import PerguntaDisputa
from colaboradores.models import Colaborador
from ponto.models import Batida
from ponto.services import flip_auto


def sondar():
    empresas = (2, 3, 4)
    zona = ZoneInfo("America/Sao_Paulo")
    referencia = datetime(2026, 11, 30, 7, 12, tzinfo=zona)
    alvo = os.environ.get("SONDA_FLIP_ALVO", "sombra")
    banco = {"prod": "saas_hasner", "sombra": "sombra"}[alvo]
    if connection.settings_dict["NAME"] != banco:
        raise RuntimeError("Banco configurado diverge do alvo da sonda")
    if alvo == "sombra" and connection.settings_dict["HOST"] != "sombra_db":
        raise RuntimeError("O ensaio exige o servidor sombra_db")

    consultas_fonte2 = []
    candidatos_fonte2 = set()
    avaliacoes = []
    avaliar_real = flip_auto.avaliar_fila
    fonte2_real = flip_auto.fila_flip_recusas
    manager = PerguntaDisputa.objects
    filter_real = manager.filter

    def observar_consulta(*args, **kwargs):
        consulta = filter_real(*args, **kwargs)
        consultas_fonte2.append(consulta)
        return consulta

    def observar_fonte2(*args, **kwargs):
        with patch.object(manager, "filter", new=observar_consulta):
            candidatos = fonte2_real(*args, **kwargs)
        candidatos_fonte2.update(candidato[2] for candidato in candidatos)
        return candidatos

    def observar_avaliacao(*args, **kwargs):
        resultado = avaliar_real(*args, **kwargs)
        avaliacoes.append(resultado)
        return resultado

    with schema_context("juliani"), transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != (banco, "juliani"):
                raise RuntimeError("Banco ou schema efetivo inesperado")

        with (
            timezone.override(zona),
            patch.object(timezone, "now", return_value=referencia.astimezone(datetime_timezone.utc)),
            patch.object(flip_auto, "avaliar_fila", new=observar_avaliacao),
            patch.object(flip_auto, "fila_flip_recusas", new=observar_fonte2),
        ):
            call_command("flip_automatico", competencia=True, apply=False, stdout=io.StringIO())

        if len(avaliacoes) != 1 or not consultas_fonte2:
            raise RuntimeError("A sonda nao observou uma avaliacao e a consulta da fonte 2")

        # Projeção do lote que o comando monta em flip_automatico.py:38.
        itens, _ = avaliacoes[0]
        autos = set()
        itens_auto = Counter()
        for item in itens:
            if item["veredito"] == "auto":
                batida = item["batida"]
                itens_auto[batida.colaborador.empresa_id] += 1
                autos.update(pk for pk, _tipo in (item.get("flips") or [(batida.pk, item["para"])]))

        por_empresa = defaultdict(list)
        fonte2_por_empresa = defaultdict(list)
        for pk, empresa in Batida.objects.filter(
            pk__in=autos | candidatos_fonte2
        ).values_list("pk", "colaborador__empresa_id"):
            if pk in autos:
                por_empresa[empresa].append(pk)
            if pk in candidatos_fonte2:
                fonte2_por_empresa[empresa].append(pk)

        perguntas = {pergunta.pk: pergunta for consulta in consultas_fonte2 for pergunta in consulta}
        empresa_do_colab = dict(Colaborador.objects.filter(
            pk__in={p.colaborador_id for p in perguntas.values()}
        ).values_list("pk", "empresa_id"))
        perguntas_por_empresa = defaultdict(list)
        motivos_por_empresa = {empresa: defaultdict(list) for empresa in empresas}
        for pk, pergunta in sorted(perguntas.items()):
            empresa = empresa_do_colab[pergunta.colaborador_id]
            if empresa in motivos_por_empresa:
                perguntas_por_empresa[empresa].append(pk)
                motivos_por_empresa[empresa][pergunta.recusa_motivo].append(pk)

        relatorio = {}
        for empresa in empresas:
            motivos = [
                {
                    "codigo": traduzir_recusa(texto)[0] if texto else "VAZIO",
                    "pergunta_pk_representante": pks[0],
                    "total": len(pks),
                }
                for texto, pks in motivos_por_empresa[empresa].items()
            ]
            relatorio[empresa] = {
                "total_AUTO": len(por_empresa[empresa]),
                "itens_AUTO": itens_auto[empresa],
                "batida_pks_AUTO": sorted(por_empresa[empresa]),
                "batida_pks_fonte2": sorted(fonte2_por_empresa[empresa]),
                "pergunta_pks_consulta_fonte2": perguntas_por_empresa[empresa],
                "recusa_motivo_por_contagem": sorted(
                    motivos, key=lambda grupo: (grupo["codigo"], grupo["pergunta_pk_representante"])
                ),
            }

        transaction.set_rollback(True)

    print(json.dumps({
        "referencia": referencia.isoformat(),
        "schema": "juliani",
        "alvo": alvo,
        "empresas": relatorio,
    }, sort_keys=True))


sondar()
```

## 30/11 02:42 · sessao 0fc47aea3b8d · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Corrigi a única âncora de mutação quebrada que encontrei. Em P4, o mutante troca o `with` combinado por `with usar_relogio_do_ato(**relogio):`, retirando apenas o `atomic`. O teste agora exige duas escritas e verifica que a segunda ocorre na profundidade do chamador. O diff contém somente esse teste. [chamados/tests/test_e1_v15g_portas.py:198] [chamados/services/fio.py:1047] [nao verificado]

### Prova RED-CERTO

Rodei os métodos de teste existentes sobre o fonte da cópia compilado em memória, com dublês da conexão e do ORM. O mutante manual foi aplicado ao fonte completo em memória, independentemente do helper `mutante`. O chamador estava na profundidade `1`. [chamados/tests/test_e1_v15g_portas.py:43] [chamados/tests/test_e1_v15g_portas.py:182] [chamados/tests/test_e1_v15e_contrato_de_saida.py:342] [nao verificado]

| Execução | Resultado observado |
|---|---|
| `test_MORDE_sem_o_atomic_proprio` de c28 | **VERMELHO** na montagem. A âncora antiga casou `0` vezes e nenhuma escrita foi medida. `chamados/tests/test_e1_v15g_portas.py:198` · `chamados/tests/test_e1_v15e_contrato_de_saida.py:346` |
| `test_as_escritas_sao_dentro_do_atomic_proprio` com o fonte intacto | **VERDE**. Profundidades `[3, 2]`. `chamados/tests/test_e1_v15g_portas.py:192` |
| `test_MORDE_sem_o_atomic_proprio` corrigido | **VERDE**. Profundidades `[2, 1]`. A segunda escrita igualou a profundidade do chamador e o relógio permaneceu disponível nas duas escritas. `chamados/tests/test_e1_v15g_portas.py:196` · `chamados/services/fio.py:1093` |
| `test_as_escritas_sao_dentro_do_atomic_proprio` com a remoção manual | **VERMELHO** no asserto de profundidade. `AssertionError: False is not true : (1, [2, 1])`. `chamados/tests/test_e1_v15g_portas.py:194` |

### Censo das âncoras

As contagens usam o trecho que cada instrumento consulta. Para `mutante`, esse trecho é a função extraída do arquivo. Nas linhas agrupadas, a contagem vale para cada ocorrência listada. [chamados/tests/test_e1_v15e_contrato_de_saida.py:331]

| Arquivo e linhas | Contagem na cópia |
|---|---|
| `chamados/tests/test_e1_v15g_portas.py:122, 198, 254` | P3 `1`, P4 `0 → 1`, P5 `1` |
| `chamados/tests/test_e1_v15h.py:121` | `1` |
| `chamados/tests/test_e1_v15e_contrato_de_saida.py:515, 519, 527` | `1` cada. Os três controles recompilam uma definição cada, sem substituição textual. |
| `chamados/tests/test_e1_fila.py:167, 312, 535, 558, 577` | `1` cada |
| `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:380, 383, 395, 399, 401, 403, 405, 409, 412, 415, 421, 423` | `1` cada |
| `chamados/tests/test_e1_v15d_um_ponto_de_escrita.py:130, 131, 157, 166` | `1` cada |
| `chamados/tests/test_e3_catraca_respondedores.py:580, 828` | `1` cada |
| `chamados/tests/test_e4c_b2b_f0_espinha.py:64, 84, 93, 96` | `1` cada |
| `chamados/tests/e4c_f5_volta3_mutantes.py:71, 75, 101` | `1` cada |
| `chamados/tests/e4c_f5_volta2_mutantes.py:35` | `1` após a renomeação do parâmetro |
| `chamados/tests/test_e4c_f5_voltaA_sitios.py:59, 60, 67` | `1` chamada do compositor por mutante |
| `chamados/tests/e4c_f5_voltaA_mutantes.py:12, 13, 15, 16, 18` e `chamados/tests/e4c_f5_voltaC_mutantes.py:13` | `1` prefetch por alvo |
| `chamados/tests/test_e4c_f5_guarda_reconciliador.py:74, 81, 82, 97` | `2` blocos `atomic` no AST. O seletor usa o primeiro, com `1` trava, `1` alvo `frescas` na posição esperada e `1` guarda direta com `exists()` |
| `chamados/tests/test_e2_pergunta_so_ao_c6.py:38, 216` | `1` guarda de veto no AST |
| `chamados/tests/e4b_c12_sitios.json:40, 48, 435` | `1` segmento executável por sítio, S05, S06 e E08 |
| `chamados/tests/test_contract_leitores_vitalidade.py:304` | `1` |
| `chamados/tests/test_selo_derivacao_pela_data_da_pergunta.py:130` e `chamados/tests/test_selo_desempate_destino.py:170` | `1` cada |
| `chamados/tests/test_validar_pergunta_listada.py:87, 88` | `1` e `3`. Ambos os asserts verificam presença. |
| `chamados/tests/test_e4_c20.py:121, 122, 123, 124` | `2` referências de `_linhas_antes` no asserto de presença. A atribuição, a troca de destino, `acordar_celulas(` e `p.save(` casam `1` vez cada. |

### Recorte Python

Passaram **93 testes** nos quatro módulos executáveis do recorte da obra, incluindo os **18** de OS6 e o cenário da colisão no reapontamento. Os módulos E1 pedidos e outros módulos da obra pararam na importação por falta de Django. O resultado do recorte com Django e ORM fica **[nao verificado]**. [chamados/tests/test_os6_relogio_memoria.py:360] [chamados/tests/test_e4b_c4v11_memoria.py:48] [chamados/tests/test_e4b_classe_e_memoria.py:328] [ponto/tests/test_adesao_cartorio_memoria.py:34] [chamados/tests/test_e1_v15g_portas.py:16] [chamados/tests/test_e1_v15h.py:13] [chamados/tests/test_e1_v15e_contrato_de_saida.py:34] [nao verificado]

No recorte complementar, passaram os dois selos C12 e os dois casos C20 que leem diretamente os fontes censados. O módulo C20 completo teve um erro de importação de `django.utils` na fixture de cadastro. [chamados/tests/test_e4b_c12_selo.py:21] [chamados/tests/test_e4b_c12_base_sitio_mudou.py:19] [chamados/tests/test_e4_c20.py:30] [chamados/tests/test_e4_c20.py:117] [chamados/services/fabrica_da_celula.py:333]

LEI-AKITA: origem=chamados/services/fio.py:1047, testemunha=chamados/tests/test_e1_v15g_portas.py:196, RED=chamados/tests/test_e1_v15g_portas.py:194 com mutante manual em memória, quem-mais-le=chamados/tests/test_os6_relogio_memoria.py:360 e chamados/reconciliador.py:1099, juizes novos=0, padrao=n/a (instrumento).

## 30/11 02:41 · sessao 42d915bb8c58 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 2

1. **A catraca ainda deixa passar o rótulo fixo.** No serializador, injetei `tipo_gravado = batida.tipo` seguido de `if tipo_gravado not in ('E', 'S')` para trocar a mensagem por `Saída já registrada às 18:02`. O reuso de uma batida `X` passou a dizer “Saída” com `tipo='X'`. A catraca e os 43 testes C1–C4 ficaram verdes. Na triagem, o próprio ternário do ver3 também passou pela catraca e pelos 43 testes. Com `S → Partida`, o reuso dessa casca devolveu `Saída já registrada às 18:02`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:17–18,68–118,122–144` · `app/ponto/services/resposta_batida.py:7–18,42–63` · `app/ponto/services/triagem_batida.py:698–725` · `app/ponto/tests/test_dedup_retratada_c3.py:58–68`
2. **O dedup antecipado ainda deriva em paralelo o rótulo de `ja_registrada`.** Na cópia intacta, a mesma batida `S` às 18:02 com catálogo `S → Partida` deu `Saída já registrada às 18:02` quando já estava visível no dedup e `Partida já registrada às 18:02` quando apareceu na porta. Reproduzi nos dois kernels. A diferença chega à v2, que mostra `mensagem` literalmente nesse status. O RED novo força a segunda trajetória com `porta.assert_called_once()`. `app/api/views.py:528–545,669–673` · `app/api/views_core.py:514–531,660–664` · `app/ponto/services/resposta_batida.py:7–18,52–63` · `app/ponto/tests/test_dedup_retratada_c3.py:58–68` · `app/templates/ponto/bater_ponto_v2.html:163–179`

### BLOQUEIA 1 do ver3

**Fechado para o mutante exato nos três pontos.** Reintroduzi o ternário sobre o tipo local no reuso de `app/api/views.py:671–673`, `app/api/views_core.py:662–664` e `app/ponto/services/resposta_batida.py:52–59`, um por vez.

- **Catraca.** Cada injeção produz `1 site` e `excede teto 0`, derrubando `self.assertEqual(violacoes, [])`. O RED do selo exige essa falha com `assertRaisesRegex`. Ao desligar o rastreamento de locais em memória, os três subcasos falharam nesse asserto com `AssertionError not raised`. O RED embutido usa `'S' != tipo_gravado` nos kernels e o ternário do laudo no serializador. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:137–144,183–215`
- **Comportamento.** No teste `test_RED_rotulo_do_reuso_da_porta_le_o_catalogo_nos_dois_kernels`, a chamada à porta e o asserto de `status` passam. Cai `assertEqual(resposta['mensagem'], 'Partida já registrada às 18:02')`, recebendo `Saída já registrada às 18:02`. Mudar um kernel derruba seu subcaso. Mudar o serializador derruba os dois. `app/ponto/tests/test_dedup_retratada_c3.py:58–68`

### Alcance da catraca

| Forma sondada | Resultado |
|---|---|
| `tipo = alias = batida.tipo` e `alias == 'E'`, ou cópia em instruções separadas | Acusa nos três arquivos com rastreamento de locais. Também rastreia alvo simples com anotação ou `:=`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:68–97,107–117` |
| `tipo, = (batida.tipo,)`, `tipo in ('E', 'S')`, `match tipo` com `case 'E' \| 'S'`, ou comparação dentro de lambda que captura o local | Escapam nos três arquivos. O detector só recolhe alvos `Name`, separa os escopos e exige `Compare` com `==` ou `!=` e literal escalar. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:55–97,107–117` |
| `dict(Batida.TIPO_CHOICES)`, `tipo not in catalogo`, `catalogo[tipo]` e ajuste do rótulo `Saida` | A leitura legítima fica verde. `app/ponto/services/resposta_batida.py:7–18` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:45–52,107–117` |

A varredura alcançou **777 arquivos Python sob `app/`**. Chave, `.get()` e variáveis locais têm cobertura apenas em `api/views.py`, `api/views_core.py` e `ponto/services/resposta_batida.py`, todos com teto zero. Nos demais, inclusive `ponto/services/triagem_batida.py`, `ponto/views.py` e `ponto/registro_batida.py`, a regra se limita ao acesso direto `.tipo` naquela forma de comparação. `ponto/turnos.py` é a autoridade isenta, e os tetos dos demais estão na allowlist. Ficam fora Python iniciado por `test`, diretórios que casam com `tests`, `migrations`, `.git`, `node_modules` ou `static`, fontes fora de `app/`, templates e JS. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:13–52,100–144`

### Quem escreve e quem lê

| Campo | Escrita e leitura na cópia |
|---|---|
| `status` | Os kernels escrevem `ok` e o `ja_registrada` antecipado. O serializador escreve `ja_registrada` no reuso e `ignorada_intervalo` na colisão. A v2 escolhe confirmação ou aviso por esse campo. `app/api/views.py:535–545,791–802` · `app/api/views_core.py:521–531,785–796` · `app/ponto/services/resposta_batida.py:29–38,53–63` · `app/templates/ponto/bater_ponto_v2.html:167–181` |
| `id`, `tipo`, `timestamp`, `sequencia` | Os kernels escrevem os campos da nova batida ou da dupla da consulta, cujo filtro exige o tipo do toque. O serializador escreve os da batida reaproveitada ou da **oposta** que causou a recusa. A v2 lê `tipo` e `timestamp` em `ok` e monta o título `Entrada/Saída`. `app/api/views.py:528–545,791–802` · `app/api/views_core.py:514–531,785–796` · `app/ponto/services/resposta_batida.py:25–35,52–59` · `app/templates/ponto/bater_ponto_v2.html:159–175` |
| `mensagem`, `sucesso`, `em_disputa`, `motivos_disputa`, `aviso` | Kernels e serializador escrevem os quatro primeiros. `sucesso=True` também sai na recusa. `em_disputa` e `motivos_disputa` vêm das anomalias em `ok` e saem como `False` e `[]` nos avisos. `aviso` é escrito pelos kernels em `ok`. A v2 lê `mensagem` nos avisos e dispensa os outros quatro campos. `app/api/views.py:535–545,789–802` · `app/api/views_core.py:521–531,783–796` · `app/ponto/services/resposta_batida.py:29–38,53–63` · `app/templates/ponto/bater_ponto_v2.html:159–181` |
| `conflito.motivo` e `conflito.batida` | A porta escreve o motivo e, na recusa automática por colisão, o retrato com `id`, `tipo`, `timestamp` e `sequencia`. Os kernels entregam o retrato ao serializador. O motivo tem leitores no lote, nas justificativas, no veredito, na ação autorizada, na materialização e na regularização externa. `app/ponto/registro_batida.py:105–119,163–181` · `app/api/views.py:669–670` · `app/api/views_core.py:660–661` · `app/ponto/services/resposta_batida.py:21–38` · `app/ponto/views.py:1854–1889` · `app/ponto/services/justificativa.py:195–205,492–501` · `app/ponto/services/veredito_celula.py:328–336` · `app/chamados/services/acoes_chamado.py:52–56` · `app/chamados/services/materializacao.py:1618–1654,1736–1740` · `app/chamados/services/regularizacao_ext.py:78–89` |

O **PWA online** usa a v2. No replay, `pwa.js` baixa qualquer 2xx com JSON legível pelo **`id` local** da fila, inclusive `ignorada_intervalo`, sem exibir a mensagem. HTTP 400 baixa com aviso no console. HTTP 5xx ou falha de rede conserva a pendência. O service worker delega o sync à página. O backlog identifica o APK como leitor do endpoint e documenta uso de `em_disputa` no Android 3.9.3. O consumo dos demais campos no Android e no iOS é [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:366–385` · `app/static/pwa.js:126–182` · `app/static/sw.js:33–36,112–129` · `app/docs/BACKLOG.md:2439,2455`

Os dois blobs conferem com o delta tipo5→tipo6, que muda só testes. Rodei 48 testes de contrato e dedup e quatro verificações estáticas da porta em memória. A decisão de tipo ao vivo continua delegada a `proximo_tipo_de`, e `primeira_entrada_gravada` projeta a primeira `E` da lista civil do `/api/me`. O delta acrescenta zero `except`, fallback ou veto em runtime. O HTTP 403 preexistente por situação cadastral segue nos kernels. O `X` nas sondas preservou código e hora com aviso explícito. HEAD e ancestralidade Git, Chromium nas duas cascas, ORM/SQL e incidência em produção [nao verificado]. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:55–118,183–215` · `app/ponto/tests/test_dedup_retratada_c3.py:58–68` · `app/api/tests/test_contract_paridade_kernels.py:25–39` · `app/ponto/tests/test_chokepoint_batida_gate.py:42–74` · `app/api/views.py:293–309,403–411,565–572` · `app/api/views_core.py:281–297,389–397,551–563` · `app/ponto/turnos.py:2320–2334` · `app/ponto/services/resposta_batida.py:7–18`

### FILA

- **Sync offline e app nativo.** A fila já tem item para tornar visível o desfecho de `ignorada_intervalo`. O texto apresentado pelo app nativo segue [nao verificado]. `app/static/pwa.js:153–175` · `app/docs/BACKLOG.md:2453–2455`
- **Retrato da recusa legada.** Com retratação entre a porta e o retorno, a triagem perde `id` e `tipo` ao reconsultar. Na mesma sonda, os dois kernels devolveram o retrato da oposta que motivou a recusa. `app/ponto/services/triagem_batida.py:698–722` · `app/ponto/tests/test_dedup_retratada_c2.py:252–261,339–352`

## 30/11 02:35 · sessao e69a4c1fcfae · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Fechei o BLOQUEIA 1 na cópia. A tipo5 já montava a `mensagem` do reuso pela mesma função de catálogo usada na colisão. O delta acrescenta o teste de reuso com catálogo alternativo nos dois kernels e faz a catraca detectar `==` e `!=` com `'E'` ou `'S'` quando o campo do retrato passa por uma variável local, inclusive em ternário. O teto continua 0 nos três arquivos, com a mesma allowlist. [resposta_batida.py:7](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:7) · [resposta_batida.py:59](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:59) · [test_dedup_retratada_c3.py:58](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:58) · [test_contract_no_raw_tipo_judgment.py:22](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:22) · [test_contract_no_raw_tipo_judgment.py:68](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:68) [nao verificado]

### RED e verde [nao verificado]

Reinseri em memória `tipo = batida.tipo` e troquei a chamada ao catálogo pelo ternário `'Entrada' if tipo == 'E' else 'Saída'` no ramo `ja_registrada`. O teste confirmou a chamada à porta e o `status` antes de falhar na frase, nos dois kernels. [test_dedup_retratada_c3.py:58–68](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:58) · [test_contract_no_raw_tipo_judgment.py:189](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:189) [nao verificado]

```text
(sitio='api/views.py') ... FAIL
(sitio='api/views_core.py') ... FAIL
AssertionError: 'Saída já registrada às 18:02' != 'Partida já registrada às 18:02'
FAILED (failures=2)

Sem o mutante
Ran 1 test in 0.071s
OK
```

O selo registrou o ternário do laudo e, nos kernels, a comparação `'S' != tipo_gravado` após ler `['tipo']` do envelope. Com o mutante do laudo, a catraca acusou `ponto/services/resposta_batida.py: 1 site(s) [60] excede teto 0`. Ao retirar do detector o ramo `ast.Name`, o teste do selo deu `FAILED (failures=3)`, com `AssertionError not raised` nos três arquivos. [test_contract_no_raw_tipo_judgment.py:111](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:111) · [test_contract_no_raw_tipo_judgment.py:183](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:183)

**Recorte Python: `Ran 48 tests in 20.217s` · `OK`.** Incluiu a catraca, dedup C1–C4 e paridade dos kernels. Usei `unittest` com `SimpleTestCase` substituído em memória para os selos AST. ORM real, Chromium e produção ficam [nao verificado]. [test_dedup_retratada_c1.py:1](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c1.py:1) · [test_dedup_retratada_c4.py:1](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c4.py:1) · [test_contract_paridade_kernels.py:26](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/tests/test_contract_paridade_kernels.py:26)

### Quem escreve e quem lê o envelope de reuso

| Campos | Quem escreve | Quem lê |
|---|---|---|
| `status` | O serializador escreve `ja_registrada`. [resposta_batida.py:54](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:54) | A tela v2 escolhe o aviso pelo status. [bater_ponto_v2.html:170](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:170) |
| `mensagem` | O serializador lê o tipo da batida devolvida e monta a frase com `Batida.TIPO_CHOICES` e a hora local. [resposta_batida.py:10](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:10) · [resposta_batida.py:59](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:59) | A tela v2 entrega `d.mensagem` ao aviso, que exibe o texto. [bater_ponto_v2.html:165](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:165) · [bater_ponto_v2.html:177](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:177) |
| `id`, `tipo`, `timestamp`, `sequencia` | O serializador projeta os dados da batida que a porta devolve, com `timestamp` em ISO local. [registro_batida.py:143](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/registro_batida.py:143) · [resposta_batida.py:52](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:52) | O C3 confere os quatro campos no reuso. A v2 lê `tipo` e `timestamp` no ramo `ok`. Leitores nativos [nao verificado]. [test_dedup_retratada_c3.py:80](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:80) · [bater_ponto_v2.html:171](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:171) |
| `sucesso`, `em_disputa`, `motivos_disputa` | O serializador escreve `True`, `False` e `[]`. [resposta_batida.py:60](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:60) | O C3 confere os três campos. Leitores nativos [nao verificado]. [test_dedup_retratada_c3.py:84](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:84) |

Os dois kernels e a triagem repassam o envelope do serializador. A fila offline dá baixa pelo `id` local após o 2xx com JSON legível. A certificação fica com o Code e o opus verificador. [api/views.py:671](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:671) · [api/views_core.py:662](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:662) · [triagem_batida.py:723](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:723) · [pwa.js:158](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:158) · [CLAUDE.md:388](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/CLAUDE.md:388)

LEI-AKITA: origem=ponto/models.py:12, testemunha=ponto/services/resposta_batida.py:59, RED=ponto/tests/test_dedup_retratada_c3.py:58 e ponto/tests/test_contract_no_raw_tipo_judgment.py:183, quem-mais-le=colisão em ponto/services/resposta_batida.py:28 e tela v2 em templates/ponto/bater_ponto_v2.html:178, juizes novos=0, padrao=Single Source of Truth.

## 30/11 02:28 · sessao 95e899c13fc8 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 1

**A catraca ainda deixa voltar o rótulo fixo no reuso da porta.** Recoloquei em memória, apenas no ramo `ja_registrada`, o ternário `'Entrada' if tipo == 'E' else 'Saída'` sobre a variável local do serializador. Com o catálogo de teste `S → Partida`, os dois kernels passaram a devolver `Saída já registrada às 18:02` em vez de `Partida já registrada às 18:02`. A catraca e os 45 testes Python da catraca e de dedup C1–C4 ficaram verdes. O teste com catálogo alternativo cobre a colisão, e o teste da tela recebe o catálogo padrão no reuso. O bloqueio fecha quando esse mutante cair no selo e o reuso tiver um RED com catálogo alternativo. `app/ponto/services/resposta_batida.py:7-18,42-63` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:45-68` · `app/ponto/tests/test_dedup_retratada_c2.py:296-306` · `app/ponto/tests/test_dedup_retratada_c3.py:58-73` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242-253`

### Os três contraexemplos da ver2

| Contraexemplo | Resultado em memória na tipo5 |
|---|---|
| Comparação direta do campo `tipo` | **Fechado nas formas pedidas.** `.tipo`, `['tipo']` e `.get('tipo')` comparados com `'E'` foram barrados nos três arquivos. Ao restaurar o detector só de atributo, os seis subcasos do RED por chave e `.get` falharam. A comparação por variável intermediária e `batida['tipo'] in ('E','S')` ainda passam nos três arquivos. É a mesma lacuna do bloqueio acima. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:17-28,45-95,97-132` |
| Motivo da justificativa | **Fechado.** Rodei os corpos dos testes com a view, os dois serviços e `resposta_acao` reais, com estado, transação e mensagens simulados. O controle passou. Interpolar o dict inteiro ou trocar o motivo por `TEXTO SEM O MOTIVO` fez a asserção da frase falhar nos três caminhos, com a justificativa pendente e o chamado em análise. `app/ponto/tests/test_justificativa_encerra_origem.py:323-349,572-603` · `app/ponto/views.py:1854-1889` · `app/ponto/services/justificativa.py:187-196,480-493` · `app/core/respostas.py:47-71` |
| Oposta `X`, toque `E` | **Fechado no servidor.** Os dois kernels devolveram `ignorada_intervalo`, `tipo='X'` e os dados da oposta, sem nova batida ou efeitos de criação. Retirar a guarda do catálogo voltou a gerar `KeyError('X')` nos dois. Inventar o rótulo `Entrada` derrubou as duas asserções do envelope. `app/ponto/registro_batida.py:105-119,168-175` · `app/ponto/services/resposta_batida.py:7-38` · `app/ponto/tests/test_dedup_retratada_c2.py:308-322` |

### Primeira entrada

`primeira_entrada_gravada` é uma projeção dos registros já carregados para exibição. Seus dois chamadores na cópia são os `api_me`, que passam os registros do **dia civil**, ordenados por `timestamp`, incluindo retratadas e voltas de intervalo. A extração é legítima para essa pergunta. A autoridade de jornada responde outra pergunta por `turno_aberto_de(...).entrada`, usando batidas vivas, pareamento e janela que atravessa a meia-noite. O dashboard já lê essa entrada. O diagnóstico de escala também seleciona uma primeira entrada, a partir dos turnos pareados por `data_turno`. O censo encontrou esses contratos distintos e nenhuma segunda autoridade para a mesma projeção de `api_me`. `app/api/views.py:293-309,354-357` · `app/api/views_core.py:281-297,342-345` · `app/core/juizes.py:215-222` · `app/ponto/turnos.py:2242-2261,2304-2334` · `app/core/views.py:167-182` · `app/ponto/services/diagnostico_escala.py:139-172`

Nos dois `api_me`, executei a seleção e o pareamento com uma entrada às 21h da véspera e o turno ainda aberto às 03h. `hora_entrada` saiu `null` com o dia civil vazio, `00:10` com uma `E` retratada e `01:00` com a volta do intervalo. A entrada do turno seguiu às 21h nos três casos. Essa diferença já estava na seleção anterior do delta. O backlog documenta que o app usa `turno_aberto` para o botão. O significado que Android ou iOS atribuem a `hora_entrada` é [nao verificado]. `app/api/views.py:293-309,354-357` · `app/api/views_core.py:281-297,342-345` · `app/ponto/turnos.py:2252-2261,2304-2334` · `app/docs/BACKLOG.md:2346`

### Tela, fila e checklist

- **Web/PWA online.** No JS real em V8, a v2 exibiu “Batida já registrada às 18:02 com tipo fora do catálogo ('X'). Aguarde um instante antes de bater de novo.” em aviso neutro, sem confirmação de gravação, toast de erro ou reenfileiramento. A frase carrega o código gravado. Mensagem ausente ou inconversível ficou sem texto. Forçar `String(texto)` no lugar da guarda voltou a enfileirar, e substituir a frase por texto fixo alterou o aviso. `app/ponto/services/resposta_batida.py:7-18,21-38` · `app/templates/ponto/bater_ponto_v2.html:159-181,366-385` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:233-264`
- **Fila offline.** No replay com o JS real, o 2xx com `X` removeu a pendência local silenciosamente. Um 400 removeu e registrou aviso no console, e um 500 conservou a pendência. A regra herdada baixa qualquer 2xx com JSON legível pelo `id` local, sem consultar `status`, `tipo`, `sucesso` ou `mensagem` do corpo. O service worker delega o sync à página. O APK é outro leitor do endpoint, e sua apresentação é [nao verificado]. `app/static/pwa.js:126-182` · `app/static/sw.js:33-36,112-129` · `app/docs/BACKLOG.md:2455`
- **Escritor, relógio e `except`.** O censo AST de escrita passou e sua contraprova detectou `create` e `update` fora da porta. A ressalva herdada do lote é a escrita do estado da **justificativa** na view, já registrada no próprio código. O relógio do fato continua entrando pelas APIs e o serializador só converte o instante recebido. O delta de produção acrescenta uma guarda de catálogo, sem `except` novo. `app/ponto/tests/test_chokepoint_batida_gate.py:42-74` · `app/ponto/registro_batida.py:163-187` · `app/ponto/views.py:1824-1838` · `app/api/views.py:497-508` · `app/api/views_core.py:483-495` · `app/ponto/services/resposta_batida.py:7-38`

### Quem escreve e quem lê

| Campo | Escrita e leitura na cópia |
|---|---|
| `conflito.motivo` | A porta escreve a recusa de competência ou a colisão. Lote e serviços de justificativa leem para formar a mensagem entregue a `resposta_acao`. Exceção autorizada, veredito, materialização e regularização externa também leem. Na materialização, a prosa ainda alimenta a tradução para código de recusa. `app/ponto/registro_batida.py:163-181` · `app/ponto/views.py:1854-1889,1948-1952,3329-3335` · `app/ponto/services/justificativa.py:195-205,492-501` · `app/chamados/services/acoes_chamado.py:52-56` · `app/ponto/services/veredito_celula.py:328-336` · `app/chamados/services/materializacao.py:1618-1654,1736-1740` · `app/chamados/services/regularizacao_ext.py:78-89` |
| `conflito.batida` e seu `id`, `tipo`, `timestamp`, `sequencia` | A porta projeta a oposta viva mais recente na recusa automática e põe `None` nos outros conflitos. Os dois kernels passam o conflito ao serializador, que lê o retrato. A triagem legada descarta o conflito e relê a oposta. `app/ponto/registro_batida.py:105-119,163-181` · `app/api/views.py:652-673` · `app/api/views_core.py:643-664` · `app/ponto/services/resposta_batida.py:21-38` · `app/ponto/services/triagem_batida.py:698-724` |
| JSON do toque `status`, `id`, `tipo`, `timestamp`, `sequencia`, `mensagem`, `sucesso`, `em_disputa`, `motivos_disputa` | Os kernels escrevem o `ok` e o dedup antecipado. O serializador escreve colisão e reuso. `tipo` identifica a batida representada pelo ramo, inclusive a oposta na colisão. A v2 lê `status` e usa `tipo`/`timestamp` para `ok`, ou `mensagem` para os avisos. `sucesso=True` também sai na recusa e, sozinho, é ambíguo como confirmação de gravação. A v2 e a fila dispensam esse bool, `id`, `sequencia`, `em_disputa` e `motivos_disputa` no corpo. Outros leitores desses campos no app nativo são [nao verificado]. `app/api/views.py:528-545,791-802` · `app/api/views_core.py:514-531,785-796` · `app/ponto/services/resposta_batida.py:21-63` · `app/templates/ponto/bater_ponto_v2.html:167-181` · `app/static/pwa.js:153-175` |
| `/api/me` `hora_entrada` e os campos associados | Os kernels escrevem `hora_entrada` a partir do `timestamp` do primeiro retrato `E` civil, `turno_aberto` a partir do juiz de jornada, `proxima_batida` a partir do juiz de tipo e `batidas_hoje` a partir da lista civil. O uso de `turno_aberto` no botão consta do backlog. Os leitores nativos dos demais campos são [nao verificado]. `app/api/views.py:293-309,354-357` · `app/api/views_core.py:281-297,342-345` · `app/docs/BACKLOG.md:2346` |

Os oito blobs da cópia conferiram com o delta fornecido. Passaram 50 testes Python/AST no controle, incluindo a paridade dos kernels. As sondas adicionais rodaram em memória. Ancestralidade do HEAD, smoke Chromium nas duas cascas, ORM/SQL real e incidência de `X` em produção ficam [nao verificado]. `app/api/tests/test_contract_paridade_kernels.py:18-39` · `app/ponto/tests/test_dedup_retratada_c2.py:1-5` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:163-186`

## 30/11 02:23 · sessao 67bd7edb870e · E4C-F8 · verificador · origem=Code

APROVA

Os dois bloqueios do ver2 fecharam na cópia. M1 usa o mesmo horizonte de Resolver dia, e as três entradas da avaliação do flip injetam o relógio. A catraca c7 confirma a posição do B1 em `[65]`. O `--apply` ainda deriva o dia do aviso a partir do timestamp da batida, e a relavra disparada pelo `save()` ainda consulta o próprio relógio. Esses caminhos ficam fora da avaliação corrigida. `app/escala/services/cadastro_realidade.py:575` · `app/colaboradores/services/calendario.py:509` · `app/ponto/views.py:3510` · `app/ponto/management/commands/tripwire_tipo_batida.py:43` · `app/ponto/management/commands/flip_automatico.py:24` · `app/ponto/management/commands/flip_automatico.py:65` · `app/ponto/signals.py:136` · `app/ponto/services/cartorio.py:2083` · `app/core/tests/test_medida_turno_do_par.py:297`

## Contraexemplo do ver2

Reexecutei em memória com duas respostas de texto `sim`, em `T−1s` e `T+1s`. Em `T`, a c4 restaurada deu **C21=True, M1=False**. A c7 deu **True, True**. Em `T−2s` e `T+1s`, a c7 deu respectivamente **False, False** e **True, True**. O corte inclusivo acontece antes da redução, e C21 recebe o texto corrente da pergunta, conforme o corte da F8. `app/chamados/tests/test_e3_r3_c6_sem_banco.py:323` · `app/chamados/models.py:4604` · `app/chamados/models.py:4700` · `app/chamados/juizes.py:1656` · `app/docs/CORTES.md:587`

Ao restaurar cada chamada sem `agora`, o RED correspondente falhou na view e no tripwire. O cron também falhou quando troquei `localdate(agora)` por `localdate()`. A janela de competência e a avaliação usam a mesma captura do cron. `app/chamados/tests/test_e4c_f8_sem_banco.py:21` · `app/chamados/tests/test_e4c_f8_sem_banco.py:34` · `app/chamados/tests/test_e4c_f8_sem_banco.py:97` · `app/ponto/management/commands/flip_automatico.py:24`

## Quem fornece, grava e lê

| Campo ou função | Quem fornece ou grava | Quem lê |
|---|---|---|
| `agora`, `dias`, `corte` | Cron, view e tripwire capturam `agora`. O cron calcula `dias` pela janela de competência quando pedida. Cada fonte calcula `corte = agora − dias`. `app/ponto/management/commands/flip_automatico.py:24` · `app/ponto/views.py:3509` · `app/ponto/management/commands/tripwire_tipo_batida.py:43` · `app/ponto/services/flip_auto.py:34` · `app/ponto/services/flip_auto.py:126` | Pares e recusas usam o corte inclusivo. `avaliar_fila` entrega o mesmo `agora` a `dia_encerrado` e às duas simulações. A grade deriva o dia civil de `agora` para o recorte. `app/ponto/services/flip_auto.py:43` · `app/ponto/services/flip_auto.py:129` · `app/ponto/services/flip_auto.py:282` · `app/ponto/services/flip_auto.py:300` · `app/ponto/services/simular_dia.py:5` · `app/escala/utils.py:2385` |
| `Batida.pk`, colaborador, `timestamp`, `tipo`, `origem`, aprovação e retratação | `registrar_batida` grava o nascimento. A aprovação offline usa `anotar`, assim como retratação, restauração e mudança de tipo por `flip_tipo`. `app/ponto/registro_batida.py:170` · `app/ponto/views.py:491` · `app/ponto/registro_batida.py:274` · `app/ponto/registro_batida.py:294` · `app/ponto/registro_batida.py:317` · `app/ponto/services/flip_batida.py:46` | Pares leem timestamp, tipo, origem e identidade. Recusas relêem a batida vizinha por PK. A avaliação relê tipo, origem, aprovação e retratação. A porta de escrita relê tipo e retratação sob trava. `app/ponto/services/flip_auto.py:35` · `app/ponto/services/flip_auto.py:132` · `app/ponto/services/flip_auto.py:269` · `app/ponto/services/flip_auto.py:284` · `app/ponto/services/flip_batida.py:23` |
| `ato_em`, `respondida_em`, `resposta_colab`, `validada_em`, via e motivo | Resposta humana e automática alimentam a projeção e a sequência. A validação produz V, e `DecisaoPergunta.registrar` grava sob a trava do dono. O materializador chama a porta de via e grava o motivo da recusa. `app/chamados/services/disputa_emissao.py:1531` · `app/chamados/services/disputa_emissao.py:1762` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:4855` · `app/chamados/services/materializacao.py:1591` · `app/chamados/services/materializacao.py:1816` | M1, C6 e Resolver dia leem a composta. A tarefa recorta a carga pelo instante do ato. A fila de recusas usa `q_validada_pelo_ato`, a via e o PK extraído do motivo. Procedência compartilha a fonte SQL de V. `app/escala/services/cadastro_realidade.py:575` · `app/chamados/juizes.py:1504` · `app/colaboradores/services/calendario.py:509` · `app/chamados/services/tarefa_do_dia.py:400` · `app/ponto/services/flip_auto.py:129` · `app/chamados/models.py:3767` |
| `com_intervalo`, `CelulaDia.data`, DNA, ata e papéis | `montar_dna` produz o DNA que a porta da célula grava. O cartório produz a ata e `lavrar_veredito` a aplica. `papel_por_minuto_da_ata` fornece `com_intervalo=False`; `periodos_do_dia` produz papéis, bordas e estado de abertura antes desse retorno. `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:290` · `app/ponto/services/cartorio.py:1906` · `app/ponto/portas/celula.py:1127` · `app/ponto/turnos.py:1633` · `app/ponto/juiz_batida.py:255` | Pareamento do colaborador, turno vivo e motor consomem os papéis. Motor, cadastro e folha chamam também `periodos_do_dia` com a assinatura de dois argumentos. `app/ponto/turnos.py:1952` · `app/ponto/turnos.py:2309` · `app/ponto/motor_calculo_v2.py:527` · `app/ponto/motor_calculo_v2.py:643` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1274` |
| `dia`, `data_turno`, `itens`, `placar` e efeito do flip | As fontes montam `dia` a partir de timestamps locais. O pareador produz `Turno.data_turno` e o núcleo grava a projeção materializada. `avaliar_fila` publica itens e placar em memória. `app/ponto/services/flip_auto.py:63` · `app/ponto/services/flip_auto.py:138` · `app/ponto/turnos.py:318` · `app/ponto/nucleo.py:47` · `app/ponto/services/flip_auto.py:315` | Cron e view consomem itens e placar. O `--apply` usa o dia civil da batida no diagnóstico e no filtro `contexto_json__data_turno`; a guarda de competência também usa o timestamp local. A porta de flip lê `TurnoMaterializado.data_turno` para o recompute. A nota sai pela porta do fio e o calendário lê as inversões pela trilha. `app/ponto/management/commands/flip_automatico.py:33` · `app/ponto/views.py:3510` · `app/ponto/management/commands/flip_automatico.py:65` · `app/ponto/management/commands/flip_automatico.py:77` · `app/ponto/janelas.py:84` · `app/ponto/services/flip_batida.py:53` · `app/chamados/services/nota.py:75` · `app/colaboradores/services/calendario.py:650` |

## Checklist e mutantes

- **Juiz e escritor.** M1 delega a C21, o pareador consulta o juiz registrado `periodos_do_dia` e a avaliação consulta `dia_encerrado`. O delta acrescenta zero escritores persistentes e zero `except`. O `except` do pareador já existia. Cron, POST humano e veredito usam `flip_tipo`, que grava pela porta `anotar`. `app/core/juizes.py:243` · `app/core/juizes.py:313` · `app/core/juizes.py:1215` · `app/ponto/turnos.py:1633` · `app/ponto/management/commands/flip_automatico.py:69` · `app/ponto/views.py:3445` · `app/ponto/services/veredito_celula.py:322` · `app/ponto/services/flip_batida.py:46`
- **Dia civil, dia do turno e fonte única.** Na sonda noturna, `classificar_pares` consultou **16/11**, data civil da segunda batida, e escolheu como alvo a primeira, de **15/11**. Em outra sonda, entreguei ao cron um item com dia **15/11** e alvo às **06:00 de 16/11**. Ele consultou diagnóstico e chamados em **16/11**. O B1 `[65]` é essa derivação do cron. O diagnóstico de desvio também tem uma regra própria de madrugada. O cron ainda guarda `t_alvo` e chama uma porta que inverte o tipo relido sob trava. Efeito na frota [nao verificado]. `app/ponto/services/flip_auto.py:63` · `app/ponto/services/flip_auto.py:80` · `app/ponto/services/flip_auto.py:104` · `app/ponto/management/commands/flip_automatico.py:63` · `app/ponto/management/commands/flip_automatico.py:77` · `app/chamados/services/desvio_escala.py:60` · `app/ponto/services/flip_batida.py:25` · `app/ponto/services/flip_batida.py:41`
- **Relógios e fallbacks remanescentes.** O pareador deixou de chegar ao `date.today()` do cálculo de intervalo. A leitura completa, usada por motor e cadastro, ainda alcança esse fallback. A porta de flip usa `localdate()` se faltar turno materializado. O signal do `save()` chama `julgar_celula` sem `agora`, e o cartório consulta `localdate()` e pode consultar `now()`. Em memória, com o mesmo `agora` explícito, mudar apenas o dia devolvido por `localdate()` mudou se o cartório chegou a consultar a célula. Os dois cortes da fila são inferiores e inclusivos, sem teto superior em `agora`. `app/ponto/juiz_batida.py:129` · `app/ponto/juiz_batida.py:274` · `app/ponto/services/flip_batida.py:54` · `app/ponto/signals.py:93` · `app/ponto/signals.py:136` · `app/ponto/services/cartorio.py:2083` · `app/ponto/services/cartorio.py:2104` · `app/ponto/services/cartorio.py:2113` · `app/ponto/services/flip_auto.py:34` · `app/chamados/models.py:3737`
- **Mordida.** Passaram **29 testes dirigidos sem banco** e **35 da catraca**, esta com `SimpleTestCase` substituído em memória por `unittest.TestCase`. Restaurar `[64]` falhou na igualdade de endereços, e os **15 mutantes documentados** da catraca falharam por asserção. Também derrubei `m1_sem_corte`, os quatro defaults `agora=None`, o relógio interno reintroduzido, o desvio de relógio em cada fonte, a omissão de `agora` no fim do turno e a volta do cálculo de intervalo no pareador. O mutante `m1_so_instante` exigiu a sonda com texto em branco. Cada simulação foi sondada separadamente, pois o teste do corte para antes delas. `app/core/tests/test_medida_turno_do_par.py:29` · `app/core/tests/test_medida_turno_do_par.py:82` · `app/core/tests/test_medida_turno_do_par.py:566` · `app/chamados/tests/e4c_f5_voltaB_mutantes.py:39` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:277` · `app/chamados/tests/test_e4c_f8_sem_banco.py:48` · `app/ponto/tests/test_flip_auto_relogio.py:16` · `app/ponto/services/flip_auto.py:300`

## Censo dos chamadores de produção na cópia

| Função com assinatura alterada | Todas as chamadas encontradas |
|---|---|
| `avaliar_fila` | View e cron, ambos com `agora`. `app/ponto/views.py:3510` · `app/ponto/management/commands/flip_automatico.py:33` |
| `fila_flip` | `avaliar_fila`, com `agora`. `app/ponto/services/flip_auto.py:265` |
| `pares_mesmo_tipo` | `fila_flip` e tripwire, ambos com `agora`. `app/ponto/services/flip_auto.py:146` · `app/ponto/management/commands/tripwire_tipo_batida.py:43` |
| `fila_flip_recusas` | `fila_flip`, com `agora`. `app/ponto/services/flip_auto.py:148` |
| `periodos_do_dia` | Pareador com `com_intervalo=False`. Motor, cadastro e folha usam o default `True`. A assinatura acrescenta só esse parâmetro opcional. `app/ponto/juiz_batida.py:153` · `app/ponto/turnos.py:1633` · `app/ponto/motor_calculo_v2.py:643` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1274` |

Os 15 blobs pós-delta coincidem com os hashes do anexo. Identidade do commit e da árvore de merge, execução independente da matriz ORM e do `Ran 18646 OK`, identidade das candidatas `40 → 12` e efeitos em produção [nao verificado]. [nao verificado]

## 30/11 02:21 · sessao 2a496ed7ea61 · INVENTARIO-PELA-REGRA · leitura · origem=Code

- **Universo.** Banco `sombra`, schema `juliani`, competência 11/2026, empresas 2, 3 e 4, em uma transação `REPEATABLE READ, READ ONLY`. Resultados da rodada [nao verificado]. `app/config/settings/sombra.py:13`, `app/config/settings/sombra.py:49`, `app/chamados/tests/cef_c3_sonda.py:22`
- **R4.** A chamada `medir(empresa, mes, ano)` copia o chamador real do selo. A saída preserva os contadores e publica o tamanho das listas. `universo` conta quem entra pelo gravado, os contadores de lavratura têm o recorte declarado no retorno e `cartao_x_txt` abrange a competência inteira. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:238`, `app/folha/porta_export.py:476`, `app/folha/porta_export.py:707`
- **Item 5.** `recalcular_fechamento_mes` deriva o universo da empresa em memória. `classificar_export` e `montar_linhas_export` recebem os mesmos objetos. A saída conta linhas e erros de `validar_layout_dominio`, identifica por `colNN` o campo `codigo_dominio` quando ele estoura a largura no TXT e conta as saídas por código ausente ou inválido e por `cadastro_zero`. `app/ponto/services/fechamento.py:613`, `app/folha/views.py:215`, `app/folha/views.py:276`, `app/folha/views.py:283`, `app/folha/export.py:34`, `app/folha/export.py:980`, `app/folha/export.py:1077`
- **Antes e depois.** As contagens são de registros de `FechamentoMensal` e `ExportacaoDominio` por empresa e competência, dentro da mesma transação, com rollback ao sair. O traceback de falha traz os quadros e os tipos das exceções, com mensagens limitadas às da própria sonda. `app/ponto/models.py:401`, `app/folha/models.py:75`, `app/folha/export.py:29`, `app/folha/porta_export.py:686`
- **R5.** O delta da segunda rodada fica fora porque o ensaio de 10/2026 compara estados persistidos após duas rodadas de cartório com `apply=True` e recálculo gravado. O modo seco do cartório só julga e reporta. `bin/r5_idempotencia_frota.py:26`, `bin/r5_idempotencia_frota.py:104`, `bin/r5_idempotencia_frota.py:124`, `app/ponto/management/commands/processar_cartorio.py:27`

```python
import json
import logging
import sys
import traceback
from collections import Counter
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO

from django.db import connection, transaction

from colaboradores.models import Empresa
from folha.export import (
    classificar_export,
    montar_linhas_export,
    validar_layout_dominio,
)
from folha.models import ExportacaoDominio
from folha.porta_export import medir
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes


MES = 11
ANO = 2026
EMPRESAS = (2, 3, 4)
MOTIVOS_CODIGO = ("sem_codigo_dominio", "codigo_dominio_invalido")


class FalhaSonda(RuntimeError):
    pass


def publicar(saida, registro):
    print(json.dumps(registro, ensure_ascii=False, sort_keys=True), file=saida, flush=True)


def contagens():
    return {
        empresa_id: {
            "FechamentoMensal": FechamentoMensal.objects.filter(
                colaborador__empresa_id=empresa_id, mes=MES, ano=ANO
            ).count(),
            "ExportacaoDominio": ExportacaoDominio.objects.filter(
                empresa_id=empresa_id, mes=MES, ano=ANO
            ).count(),
        }
        for empresa_id in EMPRESAS
    }


def resumir_r4(medicao):
    # Os dois dicionários de motivos e a declaração de universo têm rótulos
    # do sistema. As listas podem carregar valores associados a colaboradores.
    # app/folha/porta_export.py:707
    resumo = {}
    for chave, valor in medicao.items():
        if chave == "erro_cartao_x_txt":
            resumo[chave] = bool(valor)
        elif isinstance(valor, list):
            resumo[chave] = len(valor)
        elif chave in (
            "universo_dos_contadores",
            "linha_x_badge_nao_medido",
            "espelho_x_dia_pago_nao_medido",
        ):
            resumo[chave] = valor
        elif valor is None or type(valor) in (bool, int):
            resumo[chave] = valor
        else:
            raise FalhaSonda("R4 devolveu um formato de saída desconhecido.")
    return resumo


def erros_codigo_no_layout(empresa, fechamentos, itens, entra_ids):
    # O crivo testa dígitos ASCII. A montagem preenche até dez posições,
    # e o validador acusa o excesso no comprimento do registro 10.
    # app/colaboradores/services/cadastro.py:53
    # app/folha/export.py:34,273,834,980
    itens_por_id = {item["colaborador_id"]: item for item in itens}
    achados = []
    for fechamento in fechamentos:
        cid = fechamento.colaborador_id
        if cid not in entra_ids:
            continue

        item = itens_por_id[cid]
        if len(item["codigo_dominio"]) <= 10:
            continue

        # Reusa o objeto derivado e o veredito para localizar o erro pelo
        # ID interno, inclusive quando matrículas são repetidas.
        bloco, _ = montar_linhas_export(
            empresa, MES, ANO, itens=[item], fechamentos=[fechamento]
        )
        quantidade = sum(
            erro.startswith("reg10 len ")
            for erro in validar_layout_dominio(bloco)
        )
        if quantidade:
            achados.append({
                "colab": f"col{cid}",
                "campo": "codigo_dominio",
                "erros_layout": quantidade,
            })
    return achados


def medir_item_5(empresa):
    # app/folha/views.py:215,220,276,283
    # app/ponto/services/fechamento.py:528,613,1401
    fechamentos = list(recalcular_fechamento_mes(
        MES,
        ANO,
        empresa_id=empresa.pk,
        somente_leitura=True,
        lavrar_dias_pagos=False,
        retornar_objeto=True,
        propagar_falha=True,
    ).values())
    itens = classificar_export(empresa, MES, ANO, fechamentos=fechamentos)

    retidos_codigo = []
    cadastro_zero = []
    for item in sorted(itens, key=lambda item: item["colaborador_id"]):
        if item["status"] != "fora":
            continue
        motivo = item["motivo"]
        colab = f"col{item['colaborador_id']}"
        if motivo in MOTIVOS_CODIGO:
            retidos_codigo.append({
                "colab": colab,
                "campo": "codigo_dominio",
                "motivo": motivo,
            })
        elif motivo == "cadastro_zero":
            cadastro_zero.append(colab)

    linhas, entra_ids = montar_linhas_export(
        empresa, MES, ANO, itens=itens, fechamentos=fechamentos
    )
    erros_layout = validar_layout_dominio(linhas)
    erros_cadastro = (
        erros_codigo_no_layout(empresa, fechamentos, itens, entra_ids)
        if erros_layout else []
    )
    por_motivo = Counter(item["motivo"] for item in retidos_codigo)
    return {
        "fechamentos_derivados": len(fechamentos),
        "linhas": len(linhas),
        "erros_layout": len(erros_layout),
        "erros_cadastro_no_layout": erros_cadastro,
        "fora_crivo_cadastral": len(retidos_codigo) + len(cadastro_zero),
        "fora_crivo_por_motivo": {
            "sem_codigo_dominio": por_motivo["sem_codigo_dominio"],
            "codigo_dominio_invalido": por_motivo["codigo_dominio_invalido"],
            "cadastro_zero": len(cadastro_zero),
        },
        "fora_por_codigo_dominio": retidos_codigo,
        "fora_por_cadastro_zero": cadastro_zero,
    }


def sondar(saida):
    if (
        connection.in_atomic_block
        or getattr(connection, "schema_name", None) != "juliani"
        or connection.settings_dict["NAME"] != "sombra"
    ):
        raise FalhaSonda("Use o shell da sombra no schema juliani, fora de transação.")

    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )
                cursor.execute("SELECT current_database(), current_schema()")
                if cursor.fetchone() != ("sombra", "juliani"):
                    raise FalhaSonda("Banco ou schema fora do recorte da sonda.")

            antes = contagens()
            resultados = {}
            for empresa_id in EMPRESAS:
                empresa = Empresa.objects.get(pk=empresa_id)

                # app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219
                medicao = medir(empresa, MES, ANO)
                # A própria porta devolve certas falhas como valores.
                # app/folha/porta_export.py:76,681,1256
                if medicao["cartao_x_txt"] is None:
                    raise FalhaSonda(f"R4 emp{empresa_id} sem medição de cartão x TXT.")
                if medicao["espelho_x_dia_pago_nao_medido"].get("autoridade_levantou"):
                    raise FalhaSonda(f"R4 emp{empresa_id} com falha na autoridade do período.")

                resultados[empresa_id] = {
                    "R4": resumir_r4(medicao),
                    "item_5": medir_item_5(empresa),
                }

            depois = contagens()
            for empresa_id in EMPRESAS:
                publicar(saida, {
                    "schema": "juliani",
                    "competencia": "11/2026",
                    "empresa": empresa_id,
                    "antes": antes[empresa_id],
                    "depois": depois[empresa_id],
                    **resultados[empresa_id],
                })
            if antes != depois:
                raise FalhaSonda("As contagens antes e depois divergiram.")
        finally:
            transaction.set_rollback(True)


def executar():
    saida, diagnostico = sys.stdout, sys.stderr
    nivel_anterior = logging.root.manager.disable

    # A configuração herdada inclui handlers que escrevem em arquivo.
    # app/config/settings/saas.py:136,160,173,181
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
            sondar(saida)
    except Exception as erro:
        falha = erro
        while falha is not None:
            print("Traceback (most recent call last):", file=diagnostico)
            traceback.print_tb(falha.__traceback__, file=diagnostico)
            if isinstance(falha, FalhaSonda):
                print(f"FalhaSonda: {falha}", file=diagnostico)
            else:
                print(type(falha).__name__, file=diagnostico)
            falha = falha.__cause__
        raise SystemExit(1) from None
    finally:
        logging.disable(nivel_anterior)


executar()
```

## 30/11 02:20 · sessao ec85e97698db · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

Implementei a tipo5 na cópia. Os dois kernels agora devolvem `ignorada_intervalo` com o código gravado e a mensagem “Batida já registrada às 18:02 com tipo fora do catálogo ('X'). Aguarde um instante antes de bater de novo.” O serializador usa `Batida.TIPO_CHOICES` para os rótulos conhecidos e descreve o dado gravado quando o código está fora do catálogo. [ponto/services/resposta_batida.py:7-38] [ponto/tests/test_dedup_retratada_c2.py:308-322]

| Item | Saída do RED | Mutante executado |
|---|---|---|
| Catraca | Tipo4: `FAILED (failures=6)`, com `AssertionError: AssertionError not raised` para chave e `.get()` nos três arquivos. Na tipo5, as nove reinserções de atributo, chave e `.get()` foram barradas com `excede teto 0`. | Remover a detecção de `Subscript` ou de `.get()` fez o teste falhar em três arquivos por variante. O teto é `0` nos dois kernels e no serializador. A ampliação para dicionários cobre esses três arquivos, sem entrada nova na allowlist. [ponto/tests/test_contract_no_raw_tipo_judgment.py:17-28,45-95,115-132] | [nao verificado]
| Justificativa | Tipo4 intacta: `Ran 2 tests; failures=0`. Os leitores já extraíam `motivo`. Com os mutantes do laudo: `Ran 2 tests; failures=3` para cada mutante, uma falha no lote e duas nas portas individuais. | Interpolar o dict inteiro ou usar `TEXTO SEM O MOTIVO`. O lote confere a mensagem devolvida pelo servidor. Aprovação individual e materialização conferem a frase inteira. [ponto/views.py:1854-1857,1872-1889] [ponto/services/justificativa.py:195-196,492-493] [ponto/tests/test_justificativa_encerra_origem.py:337-349,589-603] |
| Catálogo | Tipo4: `KeyError: 'X'` nos dois kernels, antes do envelope. | Apagar o ramo de código fora do catálogo restaurou o `KeyError` nos dois. Trocar o diagnóstico por “como Saída” fez a asserção da mensagem falhar nos dois. [api/views.py:669-670] [api/views_core.py:660-661] [ponto/services/resposta_batida.py:7-38] [ponto/tests/test_dedup_retratada_c2.py:308-322] |

A catraca também encontrou a comparação por chave em cada `api_me`. Movi a seleção da primeira entrada gravada para `ponto.turnos`. A comparação em memória entre tipo4 e tipo5 devolveu respostas iguais nos oito cenários executados. [api/views.py:296-307,355] [api/views_core.py:284-295,343] [ponto/turnos.py:2332-2334]

**Censo de `Batida.tipo`.** A porta grava o `tipo` recebido nas duas criações. `anotar` aceita o campo e grava o valor recebido. O chamador de inversão restringe a escrita a `E/S`. `semear` repassa os campos em banco de ensaio, e o gerador da cópia fornece `E/S`. O importador AEJ desativado repassava o código bruto do arquivo. A view documenta sincronização Nexti direta no banco. Quem efetivamente gravou um código fora de `choices` em produção e se existe algum registro assim ficam [nao verificado]. [ponto/registro_batida.py:176-184,229-232,261-280,376-380] [ponto/services/flip_batida.py:41-49] [ponto/management/commands/gerar_batidas_smoke_motor.py:162-185] [ponto/legacy/aej_importer.py.disabled:1-4,109-114,140-151] [ponto/views.py:55-71]

**Execução local.** `Ran 65 tests … OK` no recorte Python/AST, com 30 testes dos arquivos tocados e 35 vizinhos. Os dois testes de justificativa passaram à parte com a view e os serviços em memória. Dos 28 módulos vizinhos com importação direta, 26 pararam na importação por dependências do Django, um caso de E5 passou e os dois casos de feriado exercitados pararam por falta de `django.conf`. Suite Django/SQL e certificação final [nao verificado]. [ponto/tests/test_contract_no_raw_tipo_judgment.py:72] [ponto/tests/test_dedup_retratada_c2.py:308] [ponto/tests/test_dedup_retratada_c3.py:28] [ponto/tests/test_justificativa_encerra_origem.py:18,323,572] [ponto/tests/test_chokepoint_batida_gate.py:42] [ponto/tests/test_e5_evento_mantem_o_gravado.py:88] [ponto/tests/test_feriado_um_juiz.py:129-140,182-184] [nao verificado]

LEI-AKITA: origem=ponto/registro_batida.py:168-175, testemunha=ponto/models.py:11-27 e ponto/services/resposta_batida.py:21-38, RED=ponto/tests/test_contract_no_raw_tipo_judgment.py:115 e ponto/tests/test_dedup_retratada_c2.py:308 e ponto/tests/test_justificativa_encerra_origem.py:345,599, quem-mais-le=api/views.py:670 e api/views_core.py:661 e templates/ponto/bater_ponto_v2.html:177-178, juizes novos=0, padrao=Single Source of Truth.

## 30/11 02:17 · sessao 45f4a54635ee · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

Usei `bf674e931` como main e `d63a32aec` como c2x. Reproduzi em memória os nove marcadores do anexo. A numeração dos títulos e as referências com **M** são da árvore com marcadores. Os números escritos nos hunks 1–4 são os que o censo AST mediu na proposta sem marcadores, com a alteração no escritor do hunk 9, antes da remoção da L-111. A inteira, os mutantes e a sombra da competência 11 ficam **[nao verificado]**. `conflitos.txt:262,297,318,376,590,859,705,896,3694`, `app/core/medida_turno_do_par.py:336,404–425`, `app/core/tests/test_medida_turno_do_par.py:550–570`

## Encaixe dos nove hunks

### 1. `app/core/tests/test_medida_turno_do_par.py` · M262

O main registra os deslocamentos do pareador e do juiz do turno após RETOMA-2117, FERIADO-SEM-LIMITE e FERIADO-L097-MOTOR. A c2x registra o deslocamento causado pelo RAMO2-B. Os três itens têm a mesma identidade nos dois lados. O teste exige os endereços medidos na árvore resultante. `conflitos.txt:263–269`, `be21b17ef4:app/core/tests/test_medida_turno_do_par.py:260`, `0214e5673:app/core/tests/test_medida_turno_do_par.py:261`, `923ed1ad7:app/core/tests/test_medida_turno_do_par.py:262`, `app/core/tests/test_medida_turno_do_par.py:566–570`

```python
                                     ('ponto/motor_calculo_v2.py::turnos_via_autoridade', 'porta_parear_turnos'): [564],
                                     ('ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz', 'porta_turnos_de_batidas'): [998],
                                     ('ponto/motor_calculo_v2.py::MotorBase.calcular_mes', 'heranca_por_gap'): [2712]},
```

### 2. `app/core/tests/test_medida_turno_do_par.py` · M297

O main registra a ocorrência de FDS-FÉRIAS-COM-BATIDA em `export.py:518` e a data civil usada pela testemunha de FERIADO-SEM-LIMITE. A c2u troca a leitura da testemunha pela porta `_dia_de`. O encaixe conserva a ocorrência de férias em 518 e retira da lista B1 a ocorrência de `medir`. O censo resultante mediu **9 pareadores e 80 derivações de dia**, com A1=6 e B1=77, de acordo com os totais já auto-mesclados. `2014fff63:app/core/tests/test_medida_turno_do_par.py:289`, `20d14dfaa:app/core/tests/test_medida_turno_do_par.py:290`, `app/folha/export.py:518`, `d63a32aec:app/folha/porta_export.py:342–347`, `app/core/tests/test_medida_turno_do_par.py:M113–114`

```python
                       ('folha/export.py::dias_ferias_com_batida', 'B1'): [518],
```

### 3. `app/core/tests/test_medida_turno_do_par.py` · M318

O main registra as linhas após as mudanças da janela, da dobra e da guarda de feriado. A c2v registra também que as três datas civis da pontualidade voltaram aos sítios históricos. As identidades B1 desses oito itens coincidem. O texto abaixo conserva o registro da c2v e usa as linhas medidas. `conflitos.txt:319–337`, `app/core/tests/test_medida_turno_do_par.py:304–313,566–570`

```python
                       ('ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par', 'B1'): [1067],
                       ('ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia', 'B1'): [1521],
                       # RAMO2-B c2v (opus c2t-b item 3): a pontualidade volta a `e.date()` como no main (2166/2206/2231
                       # em 59600163c); as tres linhas voltam a este sitio, mesmo numero de itens (80).
                       ('ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade', 'B1'): [2357, 2397, 2422, 2502, 2504, 2514],
                       ('ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia', 'B1'): [1435],
                       ('ponto/motor_calculo_v2.py::MotorBase.calcular_mes', 'B1'): [2707, 2895, 2955, 2959, 2960],
                       ('ponto/motor_calculo_v2.py::MotorComercial.calcular_mes', 'B1'): [3663, 3786, 3804, 3829, 3833, 3834],
                       ('ponto/motor_calculo_v2.py::MotorTurnoPartido.calcular_mes', 'B1'): [3276, 3289],
                       ('ponto/motor_calculo_v2.py::_periodos_pelo_marco', 'B1'): [639, 747, 748],
```

### 4. `app/core/tests/test_medida_turno_do_par.py` · M376

São os mesmos três sítios do hunk 1. O censo inclui os sítios nomeados nos dois contadores. A resolução repete os três endereços integrados. `conflitos.txt:377–383`, `app/core/medida_turno_do_par.py:426–440`

```python
                       ('ponto/motor_calculo_v2.py::turnos_via_autoridade', 'porta_parear_turnos'): [564],
                       ('ponto/motor_calculo_v2.py::MotorBase._turnos_do_juiz', 'porta_turnos_de_batidas'): [998],
                       ('ponto/motor_calculo_v2.py::MotorBase.calcular_mes', 'heranca_por_gap'): [2712]}}
```

### 5. `app/folha/porta_export.py` · M590

FERIADO-SEM-LIMITE dá ao dia em dobra o teto de `dobra_sem_o_suprimido`. RAMO2-B agrupa pelo dia da jornada, recorta a competência por esse dia e mede o teto sobre a base da HE. O encaixe usa a chamada da c2x e leva a regra de feriado para a função nomeada, com a mesma base que o escritor do hunk 9. `_dia_de` já define o retorno quando faltam a entrada ou a chave do mapa. `conflitos.txt:591–638`, `app/ponto/services/dia_pago.py:123–132`, `app/ponto/motor_calculo_v2.py:753–791`, `app/docs/LEIS.md:115,117`

```python
        _resultado = esp.get('resultado')
        for _linha in he_acima_do_teto_por_dia(
                _resultado.periodos if _resultado is not None else (), ini, fim,
                dia_da_jornada=getattr(_resultado, 'dia_da_jornada', None),
                previsto_do_dia=lambda _k, _c=c, _cv=_cels_inv: _mpd(_c, _k, celulas=_cv) or 0,
                declarado_do_dia=lambda _k, _c=c, _cv=_cels_inv: _idd(_c, _k, celulas=_cv) or 0):
            dif_rubrica.append(dict(colab=c.pk, **_linha))
```

Na função auto-mesclada, substituir do primeiro import local até o cálculo do teto pelo trecho abaixo. A saída mantém `trab_min` integral e as chaves do laudo. O import `_dobra_sem_supr` que ficou em `medir` sai junto. Verifiquei em memória o teto comum, o teto da dobra e o agrupamento de um par cuja entrada civil cai no dia seguinte. `app/folha/porta_export.py:M341–365,M385`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:756–774`, `d63a32aec:app/ponto/tests/test_ramo2b_c2u_export.py:15–41`

```python
    from ponto.motor_calculo_v2 import _trabalhado_da_base_da_he, dobra_sem_o_suprimido
    from ponto.services.dia_pago import _dia_de

    _por_dia = {}
    for _p in (periodos or ()):
        _k = _dia_de(_p, dia_da_jornada)
        if _k is None or not (ini <= _k <= fim):
            continue
        _a = _por_dia.setdefault(_k, [0.0, 0.0, 0.0, []])
        _a[0] += _p.minutos_extra or 0
        _a[1] += _p.minutos_intrajornada_indenizada or 0
        _a[2] += _p.minutos_trabalhados or 0
        _a[3].append((_p, _trabalhado_da_base_da_he(_p)))
    out = []
    for _k, (_he, _intra, _trab, _ps_dia) in _por_dia.items():
        if _he <= 0 or _intra <= 0:
            continue
        _prev = previsto_do_dia(_k) or 0
        if any((getattr(_p, 'minutos_extra_100_feriado', 0) or 0) > 0 for _p, _base in _ps_dia):
            _teto_he = sum(_h for _h, _n in dobra_sem_o_suprimido([
                (_base, _p.minutos_intrajornada_indenizada, getattr(_p, 'minutos_extra_100_noturna', 0))
                for _p, _base in _ps_dia if _base > 0]))
        else:
            _base_dia = sum(_base for _p, _base in _ps_dia)
            _declarado = declarado_do_dia(_k) or 0
            _teto_he = max(0.0, _base_dia - _prev - min(_intra, _declarado))
```

### 6. `app/ponto/calculador/periodo.py` · M859

FERIADO-UM-JUIZ faz `reler` somar a dobra que o motor gravou por período. A c2x recalcula a dobra sobre `_trab_he` no dia da jornada. **Os dois julgamentos são incompatíveis neste trecho.** A LEI-AKITA 2 manda a testemunha ler a autoridade. A L-085 conserva o dia da jornada e a L-097(b) conserva o recorte no escritor do motor. O `_dobra +=` auto-mesclado sobrevive, assim como `excesso_do_dia(_trab_he, _sup, regua)` para a HE comum. `CLAUDE.md:20–22`, `app/docs/LEIS.md:115,117`, `6d568d221:app/ponto/calculador/periodo.py:767–769,827`, `app/ponto/calculador/periodo.py:M632,M796–798,M851–853`

```python
        # Os períodos trazem os minutos decididos pelo juiz de cada turno.
```

### 7. `app/ponto/calculador/regras.py` · M705

FERIADO-UM-JUIZ passa a partição de folga/feriado, o ciclo, a dobra normal e o modo classificado. RAMO2-B passa minutos e pausa da base da HE. `rubricas_por_dia` já foi auto-mesclada com os dois conjuntos de argumentos. A assinatura recebe ambos e mantém os defaults. `conflitos.txt:706–709`, `app/ponto/calculador/alimentacao.py:612–628` na integração, `app/ponto/calculador/regras.py:M734–742`

```python
           ausencia_inteira=None, parciais=None, rubricas_ft=None, tipo_ciclo=None,
           dobra_normal_min=None, feriado_classificado=True,
           minutos_base_da_he=None, pausa_base_da_he_min=None):
```

### 8. `app/ponto/calculador/regras.py` · M896

FERIADO-UM-JUIZ dá precedência à dobra injetada, inclusive zero, e à partição de FT. A chamada de cálculo fica para o caminho sem esses dados, com a guarda de intermitência e calendário do main. Nesse caminho, a c2x fornece `_trab_he` como quantidade da dobra. A atribuição logo após o marcador final completa o `elif` abaixo. `conflitos.txt:897–910`, `app/ponto/calculador/regras.py:M912`, `app/ponto/calculador/alimentacao.py:525–530,584–592`, `app/docs/LEIS.md:115,118`

```python
    _dobra = dobra_normal_min or 0.0
    if (dobra_normal_min is None and rubricas_ft is None
            and (not feriado_classificado or dia_de_trabalho or not intermitente) and feriados is not None
            and feriado_em_dobra is not None and dia is not None):
        _dobra = dobra_de_feriado_do_dia(dia, _trab_he, feriados=feriados,
                                         feriado_em_dobra=feriado_em_dobra,
                                         calendario_injetado=feriado_classificado)
        det['dobra_feriado_min'] = round(_dobra, 2)
    elif dobra_normal_min is not None:
```

### 9. `app/ponto/motor_calculo_v2.py` · M3694

FERIADO-SEM-LIMITE usa o escritor único, tira o suprimido do dia da HE 100 e retira esse saldo do banco. RAMO2-B limita a quantidade que pode dobrar à base apurada até o marco. O laço literal da c2x escreveria a base inteira como HE 100, inclusive os minutos que a outra obra manda indenizar em rubrica própria. A conta que combina as regras é **dobra sem o suprimido, aplicada sobre a base da HE**. `conflitos.txt:3695–3707`, `app/docs/PROMPTS.md:2956`, `app/docs/LEIS.md:79–80,115`, `app/ponto/motor_calculo_v2.py:753–791`

```python
                # FERIADO-SEM-LIMITE-DO-SUPRIMIDO: o suprimido do DIA sai da dobra; o que saiu esta PAGO na intra
                # e o banco nao o recebe (C1 item 4, `_fora_da_he_na_dobra` abaixo).
                _dobra = self._escrever_dobra_do_dia(periodos_dia)
                _fora_da_he_na_dobra[dia] = trab_dia - _dobra
```

O escritor auto-mesclado ainda usa o trabalhado integral. Para o hunk acima preservar as duas regras, substituir de `_ps = ...` até o cabeçalho do `for` que grava o resultado pelo trecho abaixo. `trab_dia` já soma a base. O split de HE já lê `saida_da_base_da_he`. Nos pares sem cauda, o leitor de base devolve `minutos_trabalhados`, inclusive no Partido. `app/ponto/motor_calculo_v2.py:M1147–1156,M2045–2066,M3664–3669`, `d63a32aec:app/ponto/motor_calculo_v2.py:286–290`

```python
        _bases = [(p, _trabalhado_da_base_da_he(p)) for p in periodos]
        _ps = [(p, base) for p, base in _bases if base > 0]
        partes = []
        for p, base in _ps:
            p.minutos_extra_50 = p.minutos_extra_50_noturna = p.minutos_extra_100_noturna = 0.0
            p.minutos_extra = p.minutos_extra_100 = base
            self._aplicar_he_noturna(p)
            partes.append((base, p.minutos_intrajornada_indenizada, p.minutos_extra_100_noturna))
        total = 0.0
        for (p, _base), (he, noturna) in zip(_ps, dobra_sem_o_suprimido(partes)):
```

## Fora dos hunks

- **Janela de 4/5 valores.** `_saida_efetiva` entrega três valores ao seu chamador `_janela_do_par`. A janela entrega quatro por padrão ao Partido e cinco a 12x36 e Comercial mediante `com_base_da_he=True`. Plantão e Intermitente passam pela implementação do 12x36 com a flag de cauda desligada. As chamadas diretas da árvore conferida casam com esse contrato. `app/ponto/motor_calculo_v2.py:M1983–2011,M3074–3075,M3219–3220,M3551–3552,M3864,M3887–3890,M3930`, `d63a32aec:app/ponto/tests/test_ramo2b_c2x_janela.py:28–51`
- **Quebra concreta de aridade em `reler`.** O teste de FERIADO-UM-JUIZ em `:814` chama sem o novo argumento obrigatório `parciais_por_dia`, o que dá `TypeError` antes de julgar o feriado. Nesse teste a chamada precisa de `parciais_por_dia={}`. O `reler` já repassa `parciais` a `pontualidade_no_dia`; a bateria O280 auto-mesclada já alimenta o mapa. `app/ponto/tests/test_feriado_um_juiz.py:802–816`, `app/ponto/calculador/periodo.py:M433–434,M542,M814–818`, `app/ponto/tests/test_o280_bateria_da_lei.py:3632–3634,4031–4033`
- **Partido e dobra por par.** Os dois corpos das classes na integração em memória são iguais aos do main entregue. O Partido conserva a chamada ao escritor do FERIADO e soma `minutos_noturnos_legais - minutos_noturnos_relogio` no ramo `legais`. O selo c2x do **Partido** ainda exige o SHA-256 de `59600163c` e falha por conteúdo. Contra o main entregue, o hash do corpo é `1f7ea603d29fdfbd9c499be22f1b1c63db9b870a14ce7e068d8a6decfbde0152`. O hash do PartidoNoturno já coincide. A alteração no escritor do hunk 9 também alcança as chamadas por par de 12x36 e Comercial que entraram fora do conflito. `app/ponto/motor_calculo_v2.py:3300–3311,3332–3337`, `app/ponto/motor_calculo_v2.py:M3145,M3608`, `d63a32aec:app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`, `app/docs/PROMPTS.md:3087`
- **Guarda L-097 e atribuição semanal.** A liberação do feriado elegível vem antes do reset c2x. A consulta de HE confirmada e a ausência de recusa deixam o par chegar intacto à partição. No ramo bloqueado, o reset zera a base e colapsa o par. No banco Comercial, a base e `_fora_da_he_na_dobra` são agrupadas pelo dia da jornada, enquanto as HE pagas ainda entram na semana pela data civil da entrada. Essa diferença de chaves já está no main. A HERANÇA c13 troca esse filtro semanal pelo mapa em `:3652`. Efeito na frota **[nao verificado]**. `app/ponto/motor_calculo_v2.py:M1673–1708,M3662–3669,M3787–3797`, `app/ponto/motor_calculo_v2.py:3633–3643`, `2eca34f6f:app/ponto/motor_calculo_v2.py:3646–3653`
- **Promoção de folga-feriado.** O contrato de `FolgaEmFeriado` chama `minutos_noturnos` de split de relógio da dobra cheia e leva `minutos_noturnos_legais` separadamente. No fluxo auto-mesclado, o split da promoção e `dobra_da_folga_feriado` ainda usam `minutos_trabalhados` integral. Isso é distinto do escritor normal do hunk 9. O anexo não mostra ocorrência de cauda nessa promoção **[nao verificado]**. `app/ponto/calculador/regras.py:379–395,449–467`, `app/ponto/services/dia_pago.py:139–156`, `app/ponto/services/fechamento.py:1078–1096`

## Sítios da c2y

- **L-111.** No motor, retirar o campo e o leitor órfão e registrar a lápide. Passar o `__post_init__` e `_escrever_base_da_he` para o contrato de dois campos, minutos e instante juntos. Em `_gravar_base_da_he`, sai o cálculo `_rel/_leg` do recorte e saem os argumentos usados só por esse cálculo. Ajustar as chamadas de 12x36, Comercial, reset L-097 e crédito do dia aberto. O censo por referência encontra a chamada do órfão em teste; o Partido usa a diferença diretamente. `app/docs/LEIS.md:137`, `app/ponto/motor_calculo_v2.py:M244–246,M267–271,M293–297,M1695–1696,M2014–2043,M2868–2875,M3115,M3464–3467,M3593`, `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:387–402`
- **Provas e registros da L-111.** Retirar a asserção que sustenta o leitor e manter as asserções comportamentais do Partido. Ajustar o teste de propriedade, a lista de campos, o selo de escritor único e o tripwire. Atualizar também os chamadores de teste e a substituição textual do mutante. O censo dos hunks 1–4 precisa ser colhido de novo após a retirada de linhas. `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:361–402,547,661–753`, `d63a32aec:app/ponto/tests/test_ramo2b_c2h_saida.py:205,221,292`, `d63a32aec:app/ponto/tests/test_ramo2b_c2l_red_motor.py:90–94,187`, `d63a32aec:app/ponto/tests/test_ramo2b_c2t_escopo.py:31`, `d63a32aec:app/ponto/tests/test_ramo2b_c2x_janela.py:50–51`, `d63a32aec:app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:52`, `d63a32aec:app/ponto/tests/ramo2b_c2h_mutantes.py:57`, `app/core/tests/test_medida_turno_do_par.py:566–570`
- **PAUSA-NA-BORDA-DO-PAR.** Os dois recortes estão em `segmentos_do_motor` e em `segmentos_do_par`/`reler`. Na entrada efetiva, o `<` ainda perde a pausa descontada no dia sem cauda. Na borda da base no marco, o oráculo usa `(_s_he, _s_he, _dia)` para que o núcleo conte o vão até o marco. A cura única precisa preservar esse gozo ao aposentar o par vazio. Os testes c2t que selam a igualdade só com cauda passam a fazer parte do ajuste. A sonda da 11 tem o contador `intra_quebrada_difere_da_descontada` já consumido por `diff_calculador`. Valor da sonda e REDs da c2y **[nao verificado]**. `app/docs/PROMPTS.md:3291`, `app/docs/BACKLOG.md:2223`, `app/ponto/calculador/alimentacao.py:35–39,145–157,174–187` na integração, `app/ponto/calculador/periodo.py:M287–309,M752–765`, `app/ponto/calculador/nucleo.py:140–154`, `app/ponto/management/commands/diff_calculador.py:309–323`, `d63a32aec:app/ponto/tests/test_ramo2b_c2t_escopo.py:36–51`, `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:510–544`
- **OS6 e HERANÇA.** Os dois itens da c2y ficam fora de `app/chamados/*`. O cruzamento com a OS6 fica no **arquivo do selo AST**. A OS6 registra ali linhas de `disputa_emissao` e `cartorio`, e a c2y registra as do motor. A **HERANÇA cruza `motor_calculo_v2.py` e o mesmo `MotorBase.calcular_mes`**. Na c13, `:2605` abre o laço que decide pelo vão e `:2677` grava o dia decidido. Na árvore com marcadores, os correspondentes são M2703–2735 e M2763. A L-111 toca o crédito do dia aberto mais abaixo, em M2852–2875. A fatia de pausa toca os consumidores do mapa. A c13 também toca a catraca e `regras.py::particionar_ft`, onde separa `dia_da_rubrica` do dia já gravado no mapa. Isso cruza o arquivo dos hunks 7–8 em outra função. `f7dcb4a91:app/core/tests/test_medida_turno_do_par.py:274–275,326`, `2eca34f6f:app/ponto/motor_calculo_v2.py:2605–2627,2675–2678`, `2eca34f6f:app/core/tests/test_medida_turno_do_par.py:259,307,345`, `2eca34f6f:app/ponto/calculador/regras.py:433–457`

## Quem escreve e quem lê

| Campo ou dado | Quem escreve | Quem lê |
|---|---|---|
| `minutos_base_da_he`, `saida_da_base_da_he`, `ganho_noturno_da_base_da_he` | `_escrever_base_da_he`, chamado pelo construtor, cálculo por par, reset L-097 e crédito do dia aberto. `app/ponto/motor_calculo_v2.py:M267–271,M1693–1701,M2014–2043,M2860–2875,M3115,M3593` | `_trabalhado_da_base_da_he` abastece Comercial, releitura e vigia. A saída da base abastece o split de HE, a releitura, os segmentos do oráculo e o crédito aberto. O leitor do ganho tem chamada só no teste citado. `app/ponto/motor_calculo_v2.py:M286–297,M1147–1156,M2860–2862,M3669`, `app/ponto/calculador/periodo.py:M762–771`, `app/ponto/calculador/alimentacao.py:90,123–124,177–187` na integração, `app/folha/porta_export.py:M341–353`, `d63a32aec:app/ponto/tests/test_ramo2b_c2_base_da_he.py:387,402` |
| `dia_da_jornada` e dia civil do selo | `MotorBase.calcular_mes` atribui por `id(periodo)` e `_aplicar_teto_pontualidade` publica. Partido e Comercial publicam seus mapas no fechamento. `particionar_ft` no main pode reatribuir o dia na promoção. `app/ponto/motor_calculo_v2.py:1167–1169,2660,2918,3145–3162,3703`, `app/ponto/calculador/regras.py:436–443` | `_dia_de`, o vigia, `reler`, o oráculo e a lavra. A ocorrência civil de férias é a chamada a `localdate(b.timestamp)` no próprio export. O censo AST escreve o retrato dos sítios e a ca

[truncado em 20000 de 22439 caracteres]

## 30/11 02:15 · sessao b877a0a3659d · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Ajustei somente o teste da colisão. Ele carrega o `fio.py` inteiro em memória, verifica que o C6 recebe o par do ato e exige que a costura aceite a concorrente validada 1 s depois. O teste exige um único save e compara `update_fields` como conjunto. [test_os6_relogio_memoria.py:360](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/tests/test_os6_relogio_memoria.py:360) [nao verificado]

Reconstituí o pouso em memória a partir do anexo inline e dos pais no Git da cópia. Conferi contra o texto fornecido as assinaturas e as instruções de `reapontar_resolvedora`, `_colisao_ao_datar` e `salvar_costura`. Identidade byte a byte do módulo inteiro [nao verificado]. `fio_arvore_do_pouso.py:985`, `fio_arvore_do_pouso.py:1009`, `fio_arvore_do_pouso.py:1172`. [nao verificado]

O mutante removeu em memória apenas `, usar_relogio_do_ato(**relogio)` do `with _tx.atomic(savepoint=False)` de `reapontar_resolvedora`. No pouso, a publicação interna junto ao save ficou intacta. [fio.py:1047](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/services/fio.py:1047) · `fio_arvore_do_pouso.py:1091`, `fio_arvore_do_pouso.py:1161`. [nao verificado]

As quatro saídas abaixo mostram **17 outros testes verdes em cada execução**. Nos dois mutantes, só o teste da colisão falhou, na asserção de aceite. [test_os6_relogio_memoria.py:407](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/tests/test_os6_relogio_memoria.py:407) [nao verificado]

```text
Obra original
Ran 18 tests in 0.956s
OK

Obra com mutante
Ran 18 tests in 1.012s
AssertionError: False is not true : pergunta #2: colisao, o fato (orfao_14h, 2026-11-29) ja tem linha encerrada [3]
FAILED (failures=1)

Pouso original [nao verificado]
Ran 18 tests in 0.978s
OK

Pouso com mutante [nao verificado]
Ran 18 tests in 0.985s
AssertionError: False is not true : pergunta #2: colisao, o fato (orfao_14h, 2026-11-29) ja tem linha encerrada [3]
FAILED (failures=1)
```

A certificação cabe ao Code e ao opus verificador. [CLAUDE.md:387](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/CLAUDE.md:387)

LEI-AKITA: origem=carregamento do teste em `test_os6_relogio_memoria.py:400`, testemunha=C6 real em `juizes.py:938` e `juizes.py:1509`, RED=recusa `ja tem linha encerrada [3]` em `test_os6_relogio_memoria.py:407`, quem-mais-le=guarda do destino em `fio.py:912` e lavra em `veredito_lavrado.py:262`, juizes novos=0, padrao=Clock Injection. [nao verificado]

## 30/11 02:11 · sessao d07bd4057eba · PISTA3-NA-ESTEIRA · verificador · origem=Code

## Veredito ver9 — BLOQUEIA

1. **O certificador ainda dá verde com `rc=` duplicado no cabeçalho.** No recorte em memória, `rc=0 <TAB>rc=1` certificou com as demais provas satisfeitas. O coletor separa por espaço e tab e registra os dois tokens, mas só verifica mudança ou perda entre leituras. O certificador conta ocorrências precedidas por espaço literal e deixa passar a segunda. Reproduzi a mesma divergência com `<TAB>oom=1 oom=0`. Emissão desses formatos pelo lançador real [nao verificado]. `bin/suite.sh:363–384` · `bin/pista_certifica.sh:54–61,95–101`.

### 1. Fechamento dos bloqueios e casos de coleta

**BLOQUEIA 1 da ver8 fechado para o contraexemplo original.** A c11 exige `rc=0` em `L1`. Na sequência da ver8, a coleta publica a segunda leitura porque os tokens continuam iguais, o certificador devolve `1` pela posição do `rc=` e a rota chama a VM. A c9 certificou a mesma entrada no recorte. `bin/suite.sh:526–550,597–602` · `bin/pista_certifica.sh:54–59` · `bin/tests/test_pista_certifica.sh:115–123`.

**BLOQUEIA 3 da c10 fechado.** Ao publicar um recibo, a c11 grava o SSH de origem em `recibo_rc` e o status após normalização em `recibo_efetivo`. Em `0 → 255 idêntico → 255 vazio` e `0 → 255 idêntico → 255 idêntico`, a c11 imprime `espera_rc=255 recibo_rc=255`. Em `0 → 255 vazio → 255 vazio`, preserva a primeira publicação e imprime `espera_rc=255 recibo_rc=0`. Reproduzi as três sequências. `bin/suite.sh:511–512,531–545,559–563` · `bin/tests/test_suite_pouso_na_pista.sh:319–334,405–431`.

| Entrada | Resultado na c11 |
|---|---|
| `rc=` duplicado, separado por espaços | O juiz devolve `1`, inclusive com um `rc=0` no cabeçalho e outro `rc=` no corpo. O caso com tab é o bloqueio acima. `bin/pista_certifica.sh:54–59` · `bin/tests/test_pista_certifica.sh:124–126`. |
| `255` vazio e apenas recibo de outro job | O isolamento deixa vazio e a rota termina em infra `71`, antes do log e do juiz. Um `255` **com** bytes de outro job também dá `71`, pela comparação com o bloco bruto guardado. `bin/suite.sh:513–545,559–571`. |
| Duas leituras `0` com blocos diferentes | Se chega à segunda leitura, publica o segundo bloco isolado quando os `rc/sha/oom` já lidos permanecem iguais. Campo novo pode aparecer. Mudança ou perda dá `71` antes do juiz, assim como dois cabeçalhos do ID pedido na mesma leitura. `bin/suite.sh:363–384,513–550` · `bin/tests/test_suite_pouso_na_pista.sh:345–352,438–446`. |
| `oom=` presente e `rc=` ausente | Em leitura com SSH `0`, o juiz devolve `1` e a rota chama a VM. Se um `rc=` já lido desaparece do bloco, a coleta devolve `71` antes do juiz. `bin/suite.sh:378–383,526–529,597–602` · `bin/pista_certifica.sh:54–61`. |

### 2. Escritores e leitores

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `recibo_rc` | `_rota_pista` inicializa e limpa o campo, depois grava `ultimo_erc` para a publicação com bytes. `bin/suite.sh:392,511,538–542`. | A suite imprime o campo no diagnóstico de contradição e na linha `coleta`. O selo de pouso lê essas saídas, distinguindo o SSH `0` preservado do SSH `255` republicado. `bin/suite.sh:533,562` · `bin/tests/test_suite_pouso_na_pista.sh:331,361,408–427,443–444,713–716`. |
| `recibo_efetivo` | `_rota_pista` inicializa e limpa o campo, depois grava `erc` já normalizado para a publicação com bytes. `bin/suite.sh:392,535–543`. | A própria coleta usa o campo para autorizar a comparação de bytes e recuperar o recibo após `255`. O selo o exercita pelas duas decisões e pelas substituições dos mutantes. `bin/suite.sh:531–536` · `bin/tests/test_suite_pouso_na_pista.sh:812–814,823–828,848–852`. |

O certificador recebe SHA, log e `espera.job` e lê o `rc=` textual do recibo. `volta_intermediaria.sh` consome `$?` e agrega `71` como vermelho. A chamada à própria suite via trava devolve o status da VM. Os testes do certificador e de rota usam o arquivo de recibo ou o status do processo. `bin/suite.sh:597–602,713–716,775–776` · `bin/pista_certifica.sh:22–30,54–61` · `bin/volta_intermediaria.sh:33–53` · `bin/tests/test_pista_certifica.sh:54–60` · `bin/tests/test_suite_rota_pista.sh:146–149`.

Na cópia, o uso do significado antigo aparece apenas no código **gerado pelos mutantes** `ignora_recibo_novo`, `reaproveita_pelo_rc_do_ssh` e `compara_pelo_rc_do_ssh`. Leitores externos à cópia [nao verificado]. `bin/tests/test_suite_pouso_na_pista.sh:786–802,815–818,848–852`.

### 3. RED-CERTO e costura

Inverti o delta em memória. Os blobs reconstruídos de `pista_certifica.sh` e `suite.sh` bateram com as pré-imagens do anexo. No recorte, o `rc=0` só no corpo certifica na c9 e no mutante `rc_no_tok`, e recebe `1` na c11. O caso de duplicidade por espaço já recebe `1` na c9. Os dois casos de repetição idêntica reprovam na c9 pela asserção de `recibo_rc`, e a preservação após duas leituras vazias já passa na c9. `bin/pista_certifica.sh:54–61` · `bin/tests/test_pista_certifica.sh:115–126` · `bin/tests/test_suite_pouso_na_pista.sh:319–334,405–431,700–716`.

**Os quatro mutantes novos da coleta morrem no recorte**, com as asserções do selo. `bin/tests/test_suite_pouso_na_pista.sh:700–708,843–852`.

| Mutante | Falha reproduzida |
|---|---|
| `grava_erc_normalizado` | Certifica e imprime origem `0` para os bytes republicados por SSH `255`. `bin/tests/test_suite_pouso_na_pista.sh:410–411,843–844`. |
| `origem_sobrescrita_a_cada_leitura` | Certifica e imprime origem `255` para os bytes guardados do primeiro SSH `0`. `bin/tests/test_suite_pouso_na_pista.sh:328–333,845–847`. |
| `reaproveita_pelo_rc_do_ssh` | A última leitura vazia apaga o guardado. Sai `71` por recibo ausente, e o selo acusa a ausência do diagnóstico de contradição. `bin/suite.sh:535–545,568–571` · `bin/tests/test_suite_pouso_na_pista.sh:405–410,848–850`. |
| `compara_pelo_rc_do_ssh` | O terceiro SSH `255` idêntico dá `71` por saída contraditória, com origem guardada `255`. `bin/tests/test_suite_pouso_na_pista.sh:421–427,851–852`. |

**`recibo_sem_isolamento/caso_verde_outro_job` ainda detecta a retirada do isolamento.** Com isolamento, o juiz recusa por identidade e a VM simulada dá `7`. Sem isolamento, o cabeçalho do outro job casa com o log, o juiz recusa por falta de `rc=` na primeira linha e a VM dá os mesmos `7`. A asserção de identidade é o que mata o mutante na c11. O caso perdeu a demonstração do falso verde que produzia na c9. `caso_recibo_misto` ainda muda de `0` para `7` sem isolamento, e `caso_imagem_de_outro` exige `71` antes de log, juiz ou trava. `bin/tests/test_suite_pouso_na_pista.sh:185–218,563–581,599–607,879–887` · `bin/pista_certifica.sh:54–59`.

`caso_recibo_mais_novo` ainda passa sem comparar os tokens, pois a fixture só muda `leitura=`. Os casos de perda de `oom=`, divergência de SHA e releitura não zero exercitam essa comparação. Já retirar a republicação do `255` idêntico mantém a certificação, mas agora derruba a asserção de origem da c11. `bin/suite.sh:526–543` · `bin/tests/test_suite_pouso_na_pista.sh:345–352,384–415,833–855`.

### 4. Classes de reprovação

- **Segundo juiz e derivação paralela.** Zero juízes novos de certificação. O verde remoto de pouso depende de `cert_rc=0`. A gramática de `rc/oom` continua duplicada entre coleta e juiz, com a divergência de tab reproduzida acima. `bin/suite.sh:372–384,592–615` · `bin/pista_certifica.sh:54–61`.
- **Segundo escritor e relógio.** Um ponto de publicação de `espera.job`, na suite. O juiz escreve em cópias privadas. A estimativa usa o relógio do `ping` remoto. A coleta tem três tentativas, duas pausas de 3 s e keepalive, sem prazo total explícito por `espera`. `bin/suite.sh:425–427,449–462,509–511,538–543,556–558` · `bin/pista_certifica.sh:26–30`.
- **Selo e `except`.** Os quatro mutantes da coleta e `rc_no_tok` mordem no recorte. **0 `except` novos e 0 exceções novas de aceitação** na c11. A repetição idêntica com SSH `255` já era aceita na c9. `bin/suite.sh:531–543` · `bin/tests/test_pista_certifica.sh:119–123` · `bin/tests/test_suite_pouso_na_pista.sh:710–716,843–852`.
- **Campo com dois significados.** A origem e o status efetivo agora têm campos próprios. `fim rc=` ainda imprime `erc` efetivo no ramo certificado e `jrc` textual no histórico. `certifica_rc` registra a decisão do juiz. `bin/suite.sh:541–543,573–574,597–601,619–631`.

**FILA.** Reproduzi dois comportamentos herdados na c9 e na c11. Um log com `FAILED` ainda certifica com as demais provas satisfeitas. Um recibo com `oom=0` e sem linha `imagem=` também pode certificar após três tentativas, pois `imagem=` encerra a coleta antecipadamente e o juiz exige `oom=0` no bloco. Ocorrência em produção [nao verificado]. O ponteiro da cópia segue em `ORDEM-VIVA-2911-1700`. Primeira inteira de pouso da c11 com recibo e duração, carimbo no pouso e estado da main [nao verificado]. `bin/pista_certifica.sh:15–17,54–61,89–101` · `bin/suite.sh:549–564` · `app/docs/BACKLOG.md:8` · `app/docs/RELATO.md:15124`.

A verificação foi em memória, com SSH, I/O e VM simulados, sem escrever arquivos. Os quatro pós-blobs batem com o delta fornecido. A execução integral dos selos, a ordem histórica dos REDs e o vínculo Git dos blobs ao commit informado ficam [nao verificado]. `bin/tests/test_pista_certifica.sh:12–14` · `bin/tests/test_suite_pouso_na_pista.sh:4–9,710–716`.

## 30/11 02:08 · sessao 8c15ff4f7376 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 1.** A c27 fecha a perda do par na colisão, mas o teste da c27 quebra na árvore do pouso. Dos 22 testes em memória de OS6 e costura, 21 passaram. O teste da colisão caiu em `NameError` porque extrai `reapontar_resolvedora` sem `salvar_costura`. Ao incluir a função real só em memória, apareceu a segunda incompatibilidade do mesmo teste: ele espera `chamado_destino` antes de `data_evento` em `update_fields`, e o pouso envia a ordem inversa. O mesmo teste passou com o `fio.py` do pai c27. [test_os6_relogio_memoria.py:394](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:394) · [test_os6_relogio_memoria.py:407](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:407) · [fio.py:1088](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1088) · [fio.py:1159](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1159) [nao verificado]

### 1. Contraexemplo da ver2

Reexecutei a porta, o C6 e a lavra reais, com persistência e transação simuladas. A concorrente respondeu 1 s antes do ato e foi validada 1 s depois. Com par explícito e contexto vazio na entrada, o pouso retornou `(True, '')`, chamou a retratação da concorrente e chegou ao save. Retirando só a publicação da c27 em memória, retornou `já tem linha encerrada [3]` e parou antes do save. Com essa mesma mutação e o par instalado no contexto de entrada, voltou a aceitar. **O bloqueio funcional da ver2 está fechado.** [test_os6_relogio_memoria.py:360](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:360) · [fio.py:1091](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1091) · [fio.py:1195](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1195) · [juizes.py:1497](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:1497) [nao verificado]

### 2. Par observado em memória

| Caminho | Par recebido |
|---|---|
| Religação em `fio.py`, com `religar_celula=True` e contexto vazio na entrada | `_viva_em_competencia_aberta` chamou `pergunta_viva(p)` sem argumentos temporais. O cálculo do C6 recebeu **`hoje=2026-11-29`, `agora=2026-11-30T01:00:00Z`** pelo contexto. A FK gravada na sonda foi `19`. [fio.py:1147](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1147) · [reconciliador.py:900](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:900) · [juizes.py:938](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:938) | [nao verificado]
| Lavra da religação | `lavrar` e o juiz de materialização receberam explicitamente o mesmo par. `julgado_em` ficou `2026-11-30T01:00:00Z`. [fio.py:992](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:992) · [fio.py:1000](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1000) · [veredito_lavrado.py:272](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:272) · [veredito_lavrado.py:280](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:280) | [nao verificado]
| Outro chamador, `reemitir_chamado_do_dia` | O cálculo do C6 recebeu **`(None, None)`** na chamada avulsa e **`(2026-11-29, 2026-11-30T01:00:00Z)`** com o contexto instalado. A chamada ao auxiliar ocorre antes da chamada à porta de costura. [reconciliador.py:1053](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1053) · [reconciliador.py:1099](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1099) · [juizes.py:953](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:953) | [nao verificado]

### 3. Encaixe do merge

O índice e os arquivos da cópia diferem de `AUTO_MERGE` exatamente nos três conflitos. Fora deles, o conteúdo é o automático do Git, inclusive o teste da c27 que ficou vermelho na composição. [MERGE_MSG:3](/home/ronald/saas-hasner/.git/worktrees/wt-os6-pouso-013359/MERGE_MSG:3) · [AUTO_MERGE:1](/home/ronald/saas-hasner/.git/worktrees/wt-os6-pouso-013359/AUTO_MERGE:1) · [test_os6_relogio_memoria.py:360](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:360) [nao verificado]

- **`reconciliador.py`** mantém a rejunção da main antes da absolvição com o par da obra. O auxiliar da religação conserva a chamada sem argumentos temporais. [reconciliador.py:894](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:894) · [reconciliador.py:1545](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1545) [nao verificado]
- **`fio.py`** combina a religação e o save da main com o transporte do relógio da obra. A leitura em `salvar_costura` é a adaptação do encaixe. A publicação interna junto ao save reaplica o mesmo par e ficou redundante com a publicação externa da c27. [fio.py:985](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:985) · [fio.py:1091](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1091) · [fio.py:1160](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1160) [nao verificado]
- **Contrato de saída** combina `data_evento=hoje` da obra com os dois retornos de reúso da main. Os cinco testes AST passaram. A âncora de M2b aparece uma vez na porta. [test_e1_v15e_contrato_de_saida.py:202](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_e1_v15e_contrato_de_saida.py:202) · [test_e1_v15e_contrato_de_saida.py:520](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_e1_v15e_contrato_de_saida.py:520) · [fio.py:1277](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1277) [nao verificado]

### 4. Contexto e classes

- **Quem escreve o contexto.** A porta resolve o par explícito ou herdado e o publica no `atomic`. A publicação interna reaplica o mesmo par no save. O único `ContextVar.set` fica em `entrar_no_ato`; a saída restaura o token anterior. [fio.py:1067](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1067) · [fio.py:1091](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1091) · [fio.py:1161](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1161) · [relogio_ato.py:21](/home/ronald/wt-os6-pouso-013359/app/core/relogio_ato.py:21) · [relogio_ato.py:31](/home/ronald/wt-os6-pouso-013359/app/core/relogio_ato.py:31) [nao verificado]
- **Quem lê a partir da porta.** O C6 lê o contexto na colisão e na religação. A guarda do destino recebe o par explícito e tem leitura ambiente como fallback. `salvar_costura` lê o contexto e repassa o par à lavra, que também tem fallback ambiente quando chamada avulsa. O `post_save` da pergunta encaminha o outbox. [juizes.py:938](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:938) · [fio.py:924](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:924) · [fio.py:1125](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1125) · [fio.py:992](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:992) · [veredito_lavrado.py:262](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:262) · [signals.py:258](/home/ronald/wt-os6-pouso-013359/app/chamados/signals.py:258) [nao verificado]
- **Segundo juiz, segundo escritor e derivação paralela.** A resolução acrescenta zero juízes de vitalidade e zero pontos de escrita da costura. O SQL da absolvição seleciona candidatas e o C6 decide. Costura e rejunção usam o mesmo preparador e save. A FK consulta o juiz do dia do fato. A projeção de `janela_expira_em` continua reproduzindo a regra da janela do C6. [reconciliador.py:748](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:748) · [reconciliador.py:803](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:803) · [fio.py:1147](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1147) · [rejuncao.py:150](/home/ronald/wt-os6-pouso-013359/app/chamados/rejuncao.py:150) · [veredito_lavrado.py:119](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:119) [nao verificado]
- **Relógio fora da borda e fallback.** No ato com par, colisão, religação e lavra usaram o horizonte recebido. No avulso, o C6 pode ler `localdate()` ao chegar à janela, a lavra pode ler `now()`, o C2 lê `now()` no ramo de `parcial_so_lista` e o encerrador de órfãs pode ler `now()` por candidata. A guarda de órfãs também continua retornando `None` antes do C6 quando a resposta gravada é 1 s posterior ao horizonte, como reproduzido em memória. [juizes.py:642](/home/ronald/wt-os6-pouso-013359/app/chamados/juizes.py:642) · [veredito_lavrado.py:265](/home/ronald/wt-os6-pouso-013359/app/chamados/veredito_lavrado.py:265) · [reconciliador.py:1025](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1025) · [reconciliador.py:1302](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1302) · [reconciliador.py:1226](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1226) [nao verificado]
- **`except` novo.** Zero nos três conflitos contra cada pai. Na árvore inteira, zero adições contra a main e quatro contra a obra, todas herdadas da main. [reconciliador.py:1577](/home/ronald/wt-os6-pouso-013359/app/chamados/reconciliador.py:1577) · [motor_calculo_v2.py:1583](/home/ronald/wt-os6-pouso-013359/app/ponto/motor_calculo_v2.py:1583) · [hook_stop_fila1.py:769](/home/ronald/wt-os6-pouso-013359/bin/hook_stop_fila1.py:769) · [hook_stop_fila1.py:791](/home/ronald/wt-os6-pouso-013359/bin/hook_stop_fila1.py:791) · [hook_stop_fila1.py:794](/home/ronald/wt-os6-pouso-013359/bin/hook_stop_fila1.py:794) [nao verificado]
- **Selo sem mordida.** O teste de costura continuou verde ao retirar a publicação externa do par. Ele chama a porta sem relógio e usa dublê do auxiliar. O teste do consumidor também continuou verde ao retirar a chamada da rejunção das perguntas. [test_raiz_disputa_costura.py:111](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_raiz_disputa_costura.py:111) · [test_raiz_disputa_costura.py:152](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_raiz_disputa_costura.py:152) · [test_os6_relogio_memoria.py:335](/home/ronald/wt-os6-pouso-013359/app/chamados/tests/test_os6_relogio_memoria.py:335) [nao verificado]
- **Campo com dois significados.** `data_evento` guarda o dia do turno para fato e o dia civil da emissão para conversa. A religação exclui conversa. [models.py:3153](/home/ronald/wt-os6-pouso-013359/app/chamados/models.py:3153) · [models.py:3173](/home/ronald/wt-os6-pouso-013359/app/chamados/models.py:3173) · [fio.py:1141](/home/ronald/wt-os6-pouso-013359/app/chamados/services/fio.py:1141) [nao verificado]

Execução em produção e matriz Django/PostgreSQL [nao verificado].

## 30/11 02:08 · sessao c8f6ee73c095 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

**BLOQUEIA 3 — TELA-DIZ-TIPO-DO-TOQUE, ver2.**

1. **A catraca ainda deixa passar julgamento cru por chave de dicionário.** Reinseri `batida['tipo'] == 'E'` em cada kernel e no serializador. O selo passou nos três. A variante `batida.tipo == 'E'` foi barrada nos três. O teto zero fechou a vaga para atributo. O detector só reconhece `ast.Attribute`, embora o dado novo chegue justamente por `['tipo']`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:19-26,43-56,85-101` · `app/ponto/services/resposta_batida.py:12-18`
2. **Os dois testes alterados de justificativa deixam passar a perda do motivo.** Rodei os corpos dos testes com a view e os serviços reais, usando estado e transação em memória. Os dois passaram quando o leitor voltou a imprimir o dict inteiro e quando substituí o motivo por `TEXTO SEM O MOTIVO`. No lote, o teste só verifica a reversão do estado. No um a um, a asserção só exige a palavra `recusada`. `app/ponto/tests/test_justificativa_encerra_origem.py:323-343,566-594` · `app/ponto/views.py:1854-1857,1872-1889` · `app/ponto/services/justificativa.py:195-196,492-493`
3. **O catálogo estrito introduz uma exceção na resposta ao toque.** Em memória, uma oposta sintética com `tipo='X'` e um toque válido `E` chegaram ao serializador pelos dois kernels. O tipo3 devolveu `ignorada_intervalo`. O tipo4 levantou `KeyError('X')` antes do envelope. A consulta exclui somente o tipo pedido, e o modelo declara `choices` no campo. A existência de registros assim em produção é [nao verificado]. `app/ponto/registro_batida.py:103-119` · `app/ponto/models.py:11-15,25-28,105-112` · `app/ponto/services/resposta_batida.py:12-21` · `app/api/views.py:669-670` · `app/api/views_core.py:660-661`

### Os quatro bloqueios da ver1

| Ver1 | Contraexemplo reexecutado e resultado no tipo4 |
|---|---|
| 1. `ja_registrada` descartava a frase | **Fechado.** Nos dois kernels, o dedup antecipado devolveu “Saída já registrada às 18:00” e o reuso da porta devolveu “Entrada já registrada às 18:02”. O JS tipo3 mostrou a frase fixa nos quatro casos. O tipo4 exibiu a frase devolvida em todos. `app/templates/ponto/bater_ponto_v2.html:163-179` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242-253` |
| 2. `conflito` tinha dois contratos | **Fechado.** Na classe da ver1, `str`, concatenação e JSON descartaram `.batida`. `copy`, `deepcopy` e a reconstrução por pickle levantaram `TypeError`. A porta tipo4 passou a entregar o mesmo dict nos três ramos, com `motivo` textual e `batida` preenchida na recusa por colisão. O teste passou nas três variantes, incluindo as cópias. `app/ponto/registro_batida.py:129-132,163-187` · `app/ponto/tests/test_dedup_retratada_c2.py:266-293` |
| 3. Uma vaga de tipo cru em cada kernel | **Fechado para o contraexemplo original.** Restaurar os tetos a `1` fez o teste novo falhar nos dois kernels com `AssertionError not raised`. Com teto `0`, a reinserção de `.tipo == 'E'` foi detectada. A reinserção com `['tipo']` sobreviveu, conforme o bloqueio 1. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:19-26,43-56,85-101` |
| 4. Fallback falso e reenfileiramento após 2xx | **Fechado nos casos da ver1.** Com `mensagem` ausente, o tipo3 inventou a frase de colisão. Com `{"toString":null}`, a conversão lançou `TypeError` e a fila recebeu uma inclusão. No tipo4, os dois avisos ficaram sem texto e a fila recebeu zero inclusões. Retirar somente a guarda textual restaurou a inclusão. `app/templates/ponto/bater_ponto_v2.html:163-181,366-385` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:76-79,255-264` |

### RED-CERTO

| Teste novo ou alterado | Resultado em memória | [nao verificado]
|---|---|
| C2, contrato nos três ramos | **Morde.** O retorno antigo falha na exigência de `dict` nos três ramos. Mantendo o dict e zerando o retrato da colisão automática, falha na igualdade do conteúdo. `app/ponto/tests/test_dedup_retratada_c2.py:266-293` |
| C2, catálogo do rótulo | **Morde.** Restaurar o ternário produziu `Saida` em vez de `Partida` nos dois kernels. `app/ponto/tests/test_dedup_retratada_c2.py:295-305` |
| C2, oposta mais recente | **Morde.** Restaurar o formato antigo falha ao indexar `motivo`. Mantendo o dict e trocando `[-1]` por `[0]`, falha no retrato, pois recebe `id=1` em vez de `id=2`. `app/ponto/registro_batida.py:168-175` · `app/ponto/tests/test_dedup_retratada_c2.py:307-320` |
| Catraca, comparação reinserida | **Morde atributo e deixa passar chave.** O próprio teste fica vermelho com o teto antigo. O mutante por chave deixa verdes tanto o selo quanto o teste que o verifica. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:43-56,73-101` |
| Tela, `ja_registrada`, mensagem ausente e mensagem inconversível | **Os três mordem.** No tipo3, as falhas foram respectivamente frase fixa em quatro casos, texto indevido em quatro casos e uma inclusão offline em cada casca. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:242-264` |
| Tela, motivo de colisão após retratação | **Sobrevive ao tipo3.** Ele já entregava a mesma frase. O teste morde a troca da frase da API por `Batida recusada.` nas duas cascas. É uma regressão da regra anterior de leitura da frase, com a sonda adaptada no delta. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:233-240` · `app/ponto/tests/test_dedup_retratada_c2.py:251-260` |
| Tela, casos herdados que passam pela sonda alterada | O caso de resposta incompleta, o tipo oposto ao toque e os dois testes de horário passam no tipo3. Seus mutantes específicos falham por confirmação indevida, título do toque, hora fixa e aceitação de hora inválida ou truncada. O caso `ok` passou como controle positivo. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:188-231` |
| BUG-PAR e competência, três asserções migradas para `['motivo']` | **Mordem.** O formato textual antigo falha ao indexar. Remover a recusa correspondente faz os testes falharem porque uma batida é criada. Rodei as asserções dos testes com a porta real e a fixture em memória. `app/chamados/tests/test_bug_par_projetado.py:973-984` · `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:28-34,56-64` |
| Justificativa, lote e um a um | **Sobrevivem à perda do motivo.** Os dois mutantes e os resultados estão no bloqueio 2. `app/ponto/tests/test_justificativa_encerra_origem.py:337-343,583-594` |

### Quem escreve e quem lê

| Campo | Escritores e leitores |
|---|---|
| `conflito['motivo']` | `registrar_batida` escreve o texto de colisão ou aproveita a recusa de `competencia_fechada`, acrescentando o instante. Leem a aprovação em lote, as duas portas de justificativa, a exceção autorizada, o veredito de célula, a materialização de disputa por hora ou âncora e a regularização externa. Na disputa, o catálogo traduz o texto para código e o fluxo leva a recusa à pergunta, ao fio e à resposta. Na regularização, as duas APIs e a web leem os erros já formatados. `app/ponto/registro_batida.py:163-181` · `app/ponto/janelas.py:75-89` · `app/ponto/views.py:1854-1869` · `app/ponto/services/justificativa.py:195-205,492-501` · `app/chamados/services/acoes_chamado.py:52-56` · `app/ponto/services/veredito_celula.py:328-336` · `app/chamados/services/materializacao.py:1618-1654,1736-1740,1801-1825,2141-2142` · `app/chamados/catalogo/recusa.py:96-107` · `app/chamados/services/validacao.py:697-701,874-885` · `app/chamados/services/regularizacao_ext.py:78-89` · `app/api/views.py:3000-3008` · `app/api/views_core.py:1292-1299` · `app/chamados/views_regularizacao.py:217-222` |
| `conflito['batida']` | A consulta da porta projeta `id`, `tipo`, `timestamp`, `sequencia` das opostas vivas, ordenadas por instante e PK. A porta entrega a última na recusa automática, e `None` na competência fechada ou na criação humana com conflito. Os dois kernels encaminham o dict ao mesmo serializador, que lê o retrato. A triagem legada descarta o dict. O comando de ensaio também descarta o segundo retorno. `app/ponto/registro_batida.py:94-119,163-181` · `app/api/views.py:654-673` · `app/api/views_core.py:645-664` · `app/ponto/services/resposta_batida.py:7-24` · `app/ponto/services/triagem_batida.py:698-725` · `app/ponto/management/commands/testar_pwa.py:184,198,219,228-229` |
| `mensagem` do JSON | É escrita pelos kernels no `ok` e no dedup antecipado, e pelo helper na colisão e no reuso. A v2 lê `mensagem` em `ja_registrada` e `ignorada_intervalo`. No `ok`, monta título e cor com `tipo` e extrai `HH:MM` do `timestamp`. O sync PWA baixa a pendência após HTTP 2xx com JSON legível, sem consultar `mensagem`, `tipo` ou `status` do corpo. No 400 lê `erro`. `app/api/views.py:531-545,781-802` · `app/api/views_core.py:517-531,775-796` · `app/ponto/services/resposta_batida.py:14-24,38-50` · `app/templates/ponto/bater_ponto_v2.html:159-181,367-375` · `app/static/pwa.js:153-179` |
| `tipo` enviado e exibido | `proximo_tipo_de` alimenta o formulário. O navegador lê o toque para POST e fila offline. Os kernels podem corrigi-lo pelos juízes de turno e marcos antes de passar o valor à porta. Em `ok`, publicam o tipo passado à criação. No dedup antecipado o filtro exige o mesmo tipo. No reuso e na colisão, publicam o tipo do registro retornado ou observado. A triagem legada escreve `tipo_batida` no contexto de sucesso e as telas renderizadas leem esse campo. `app/core/juizes.py:215-224` · `app/ponto/services/triagem_batida.py:198-204,757-760` · `app/templates/ponto/bater_ponto_v2.html:42-53,102-110,159-179,352-395` · `app/api/views.py:528-541,569-600,654-655,791-797` · `app/api/views_core.py:514-527,555-586,645-646,785-791` · `app/ponto/registro_batida.py:176-187` · `app/ponto/services/resposta_batida.py:12-21,38-47` · `app/templates/ponto/triagem/apto.html:4-17` |

A configuração da cópia encaminha `/api/ponto/*` ao `saas_core`, cujo URLConf usa `views_core`. O URLConf da UI usa `views`. As duas bases web carregam `pwa.js`. O APK nativo está documentado como cliente do mesmo endpoint, identificado pelo `device_id`. O que o APK exibe em cada resposta é [nao verificado]. `Caddyfile:7-10` · `app/config/urls_core.py:4-6` · `app/api/urls_core.py:5-14` · `app/config/urls.py:37` · `app/api/urls.py:67` · `app/templates/base.html:20` · `app/templates/base_app.html:20` · `app/ponto/registro_batida.py:53-61` · `app/docs/BACKLOG.md:2455`

### Classes da lei

- **Segundo juiz e derivação paralela.** O delta delega o rótulo da colisão a `Batida.TIPO_CHOICES`. A triagem legada ainda refaz a seleção da oposta e escreve frase própria. Na mesma sonda de retratação pós-porta, devolveu `id=None` e `tipo=None`, enquanto ambos os kernels devolveram `id=2`. A materialização institucional volta ao próprio `colisoes_tipo_oposto` quando precisa de todos os PKs. A releitura legada já está registrada na fila. `app/ponto/services/resposta_batida.py:12-21` · `app/ponto/services/triagem_batida.py:700-722` · `app/ponto/tests/test_dedup_retratada_c2.py:251-260,322-335` · `app/chamados/services/materializacao.py:1638-1646` · `app/docs/BACKLOG.md:2534`
- **Segundo escritor, relógio e `except`.** O censo AST da porta e sua contraprova passaram. A criação de `Batida` continua em `registro_batida.py`. No caminho alterado, o relógio do fato entra pelas APIs e o serializador converte o instante recebido. A retratação administrativa já lê `now()` dentro da sua porta. O `except` do veredito e os `catch` da v2 já existiam. `app/core/portas.py:98-105` · `app/ponto/tests/test_chokepoint_batida_gate.py:42-74` · `app/ponto/registro_batida.py:176-187,293-302` · `app/api/views.py:497-508` · `app/api/views_core.py:483-495` · `app/api/hora_do_aparelho.py:124-153` · `app/ponto/services/resposta_batida.py:7-21` · `app/ponto/services/veredito_celula.py:328-336` · `app/templates/ponto/bater_ponto_v2.html:167-169,366-397`
- **Dois significados e fallback.** `motivo` é o texto interno, também usado pelo catálogo institucional para identificar a classe da recusa. `batida` é o retrato da oposta ou `None`. `mensagem` é a frase pública. A v2 mantém o aviso de confirmação indisponível para resposta desconhecida ou incompleta e o texto de erro HTTP quando falta `erro`. Para as duas recusas reconhecidas, usa apenas a mensagem textual recebida. `app/ponto/registro_batida.py:129-132,163-181` · `app/chamados/catalogo/recusa.py:96-107` · `app/ponto/services/resposta_batida.py:12-24` · `app/templates/ponto/bater_ponto_v2.html:163-181,372-375`
- **Batida de chão barrada em runtime.** A L-030 continua parcial. Os dois kernels devolvem 403 para desligado e férias, a porta recusa a colisão automática em 60/300 s e a v2 exige selfie antes do POST. Registrei essas barreiras herdadas fora da contagem dos três bloqueios do tipo4. A exceção nova na serialização da colisão está no bloqueio 3. `CLAUDE.md:145-148` · `app/docs/LEIS.md:78,168` · `app/docs/BACKLOG.md:2435,2514` · `app/api/views.py:403-411` · `app/api/views_core.py:389-397` · `app/ponto/registro_batida.py:21-32,168-175` · `app/templates/ponto/bater_ponto_v2.html:330-335,352-357`

Os 15 blobs da cópia coincidiram com o lado tipo4 do delta. Em somente leitura, passaram 48 casos Python/AST e as nove asserções da tela com o JS real em V8 e dublês em memória. O smoke Chromium completo, o ORM real, o isolamento SQL, a ancestralidade do hash e a incidência em produção ficam [nao verificado]. `CLAUDE.md:382-389` · `app/ponto/tests/test_dedup_retratada_c2.py:1-5` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:163-186`

## 30/11 02:05 · sessao dad464015b5b · RAMO2-HERANCA-VAO · construtor · origem=Code

A c15 corrige a FT atual, a perda de períodos nos cards, as leituras repetidas do PDF e o repasse do relógio da borda. A cobertura, a dobra e o `720/0` pela entrada do fechamento ficaram em **PAROU** no produtor do dia da jornada. [FT](ponto/calculador/regras.py:434) · [Cards](ponto/services/espelho.py:435) · [PDF](relatorios/pdf_espelho.py:231) · [Relógio](relatorios/cartao_pela_celula.py:325) · [Herança](ponto/motor_calculo_v2.py:2605)

### A · Motor

| Caso | Resultado |
|---|---|
| Cobertura | **PAROU.** A sonda reproduziu **240 min de HE**, contra **0** esperado. A geometria atribui a entrada de 00:10 a 11/06 e a herança publica 10/06. [RED](ponto/tests/test_motor_partido_dia_do_turno.py:77) · [Origem](ponto/motor_calculo_v2.py:2608) |
| HE100-feriado | **PAROU.** A sonda reproduziu **0 min**, contra **240** esperados. A cobertura chega à dobra com 10/06 publicado. [RED](ponto/tests/test_motor_partido_dia_do_turno.py:80) · [Dobra](ponto/motor_calculo_v2.py:3296) |
| Agrupamento do Partido | **PAROU na origem.** O agrupador já lê `resultado.dia_da_jornada[id(p)]`. O RED de Comercial e Partido lendo o dia herdado passou em memória. [Leitor](ponto/motor_calculo_v2.py:3158) · [RED](ponto/tests/test_ramo2_heranca_vao.py:297) |
| Dia da dobra | **PAROU na origem.** A dobra recebe o dia do grupo já formado pelo mapa publicado. Corrigir o grupo da cobertura exige mudar o dia escrito pelo `MotorBase`. [Leitor](ponto/motor_calculo_v2.py:3296) · [Escritor](ponto/motor_calculo_v2.py:2677) |

**Frase de aval necessária:** “Libero alterar a decisão de `MotorBase.calcular_mes` que publica `dia_da_jornada[id(p)]`, para separar a cobertura que a geometria abre em outro turno da cauda que deve herdar, preservando os REDs da RAMO2 e do FERIADO-UM-JUIZ c4.” [Decisão](ponto/motor_calculo_v2.py:2605) · [RED da herança](ponto/tests/test_ramo2_heranca_vao.py:63) · [RED c4](ponto/tests/test_feriado_um_juiz_porta.py:543)

### B · Bloqueios da ver1

1. **Fechamento — PAROU.** A mesma fixture deu **720/0 sem competência** e **240/480 com competência**, com a carga das bordas ligada nos dois ensaios. A entrada real informa a competência, e o fechamento retira do pad o turno externo antes da herança. O RED c4 de borda exige essa separação na fixture vizinha. O aval precisaria dizer: “Libero rever o corte da borda em `apurar_por_fatia` junto à publicação da herança, com `720/0` pela entrada real do fechamento na RAMO2 e 4 h trabalhadas na véspera mais 4 h de HE100 no feriado nas duas lavras do c4.” [Fixture RAMO2](ponto/tests/test_ramo2_heranca_vao.py:63) · [Corte](ponto/services/fechamento.py:156) · [Entrada real](ponto/services/fechamento.py:967) · [RED c4 de borda](ponto/tests/test_feriado_um_juiz.py:981) · [Duas lavras](ponto/tests/test_feriado_um_juiz_porta.py:543)
2. **FT — curada no ramo atual.** A partição exige a chave de jornada publicada. Para a rubrica, usa o corte ou uma resposta confirmada da geometria. Quando a geometria não respondeu, consulta a jornada publicada. **PAROU no contrato histórico de `_dia_de`**, cujo teste exige data civil quando a chave não existe. Mudar esse contrato ou reagrupar as promoções exige aval para a lavra e para as rubricas afetadas pelo rateio do suprimido. [Partição](ponto/calculador/regras.py:418) · [Contrato histórico](ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:68) · [Rateio](ponto/services/dia_pago.py:139)
3. **Projeção — curada nos cards e nas leituras repetidas.** O espelho conserva os períodos com entrada igual, como já faz a API. O PDF lê a soma, as linhas e os insumos do espelho, consulta sua grade uma vez e aplica a folha uma vez. **PAROU na paridade integral com o fechamento.** Igualar a competência depende do item 1. Igualar o contador de turnos também exige definir qual número vale: o teste do PDF exige turnos geométricos, e a tela conta períodos apurados. [Cards](ponto/services/espelho.py:435) · [API](api/views.py:1469) · [Coletor](relatorios/pdf_espelho.py:238) · [Competência](ponto/services/espelho.py:1259) · [Contador da tela](ponto/services/espelho.py:445) · [Teste do PDF](relatorios/tests/test_cartao_auditavel.py:98)
4. **Teto e relógio — curados.** Se a janela começa depois de ontem, o PDF devolve zero horas e zero linhas. Na janela com dias encerrados, apuração, turnos e linhas usam o mesmo fim. O fim pedido identifica a competência da folha. PDF e tela passam o instante da borda a `folha_manda`, que o passa ao juiz de turno vivo e ao fechamento online. [Teto](relatorios/pdf_espelho.py:194) · [Turnos](relatorios/pdf_espelho.py:251) · [Folha](relatorios/pdf_espelho.py:320) · [Tela](ponto/services/espelho.py:1321) · [Relógio da folha](relatorios/cartao_pela_celula.py:325) · [Fechamento](ponto/services/fechamento.py:826)

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `dia_da_jornada`, `dia_do_corte_da_virada`, `dia_da_rubrica` | O `MotorBase` escreve a jornada por identidade e o fechamento compõe os mapas e publica o corte. A FT lê ambos e decide `dia_da_rubrica` só para a partição. Lavra, espelho, API e PDF leem a jornada publicada. [Motor](ponto/motor_calculo_v2.py:2677) · [Composição](ponto/services/fechamento.py:478) · [FT](ponto/calculador/regras.py:434) · [Lavra](ponto/services/dia_pago.py:261) · [Espelho](ponto/services/espelho.py:442) · [API](api/views.py:1471) · [PDF](relatorios/pdf_espelho.py:281) |
| `celulas`, `escalas`, `previstas`, `efeitos`, `turnos`, `resumo` | As portas de escala e ausência entregam os insumos a `autoridade_do_periodo`, que os publica. `montar_dias` escreve os cards e o subtotal. O PDF lê essas publicações, consulta `vinculo_do_dia` com os insumos recebidos e entrega linhas e resumo ao render. [Carga](ponto/services/espelho.py:1060) · [Publicação](ponto/services/espelho.py:1219) · [Subtotal](ponto/services/espelho.py:458) · [PDF](relatorios/pdf_espelho.py:241) · [Render](relatorios/pdf_espelho.py:555) |
| `agora`, `datas_turno_aberto`, `datas_em_aberto`, `dias_em_aberto` | As bordas capturam `agora`. Espelho e PDF publicam os dias com períodos abertos. `folha_manda` lê a lista e o instante, publica os dias em aberto e a contagem. A palavra do dia e o calendário leem a lista. [Borda do PDF](relatorios/pdf_espelho.py:783) · [Borda da tela](ponto/views.py:101) · [Espelho](ponto/services/espelho.py:466) · [PDF](relatorios/pdf_espelho.py:311) · [Escritor](relatorios/cartao_pela_celula.py:405) · [Calendário](colaboradores/services/calendario.py:616) |

### RED-CERTO e recorte

Em memória, com substitutos para Django, ORM e ReportLab, a c14 deu **15 testes, 16 falhas por asserção e zero erros**. A cura deu **15/15 verdes**. Cada um dos **15 mutantes** abaixo voltou a falhar por asserção. O recorte em memória deu `Ran 53 tests — OK`, e as duas catracas de contagem e linhas passaram após registrar as linhas deslocadas. No Partido, `Ran 8 tests — FAILED (failures=2)` reproduziu os dois bloqueios de cobertura e feriado. [REDs de ponto](ponto/tests/test_ramo2_heranca_vao.py:82) · [REDs de relatórios](relatorios/tests/test_ramo2_c15_pdf.py:60) · [Catraca](core/tests/test_medida_turno_do_par.py:552) · [Partido](ponto/tests/test_motor_partido_dia_do_turno.py:77)

| Mutantes aplicados em memória | Motivo do RED | [nao verificado]
|---|---|
| Aceitar a primeira resposta de `_dia_do_turno_do_par`. Voltar a `_dia_de` no ramo atual. | Feriado invertido entre jornada e dia civil. Chave ausente aceita. [Testes](ponto/tests/test_ramo2_heranca_vao.py:82) |
| Indexar cards pela entrada. Marcar período aberto pela entrada no PDF. | Primeiro card perdido. Dia do período fechado também marcado como aberto. [Card](ponto/tests/test_ramo2_heranca_vao.py:624) · [PDF](relatorios/tests/test_ramo2_c15_pdf.py:92) |
| Repetir separadamente a soma, a aplicação da folha ou a consulta à grade. Restaurar as recargas do PDF. | Duas chamadas em cada um dos três primeiros casos. Na recarga, `0/0` em vez de `8 h previstas/0,5 h de abono`. [Testes](relatorios/tests/test_ramo2_c15_pdf.py:60) |
| Consultar turnos também pelo fim pedido. Restaurar `max(data_ini, ultimo_dia)`. | Duas consultas com fins distintos. Documento vazio volta a somar 4 h. [Testes](relatorios/tests/test_ramo2_c15_pdf.py:88) |
| Omitir `agora` separadamente no PDF, na tela e na chamada de `fechamento_lido` ao recálculo. Remover a recusa de `None`. Restaurar `timezone.now()` incondicional no recálculo. | Instante perdido em cada repasse. `None` aceito. Relógio do processo chamado. [Testes](relatorios/tests/test_ramo2_c15_pdf.py:109) |

O selo **REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE** passou em memória. O RED c4 da partição também passou e voltou a falhar quando o mutante regravou `dia_da_jornada`. As duas lavras com ORM, os bytes do PDF e a paridade em produção ficam **[nao verificado]**. [Selo dos oito](ponto/tests/test_regua_do_periodo_vem_da_janela.py:300) · [RED c4](ponto/tests/test_feriado_um_juiz.py:956) · [Lavras c4](ponto/tests/test_feriado_um_juiz_porta.py:543)

O recorte Django parou antes de executar testes. [Entrada do runner](manage.py:11) [nao verificado]

```text
$ PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto relatorios folha --settings=config.settings.ci --noinput
ModuleNotFoundError: No module named 'django.core'
ImportError: Couldn't import Django.
```

Certificação do Code e verificação do opus **[nao verificado]**.

**LEI-AKITA:** origem=`ponto/motor_calculo_v2.py:2677`, `ponto/services/espelho.py:1219`, `relatorios/cartao_pela_celula.py:426`, testemunha=`relatorios/pdf_espelho.py:238`, RED=`ponto/tests/test_ramo2_heranca_vao.py:82` e `relatorios/tests/test_ramo2_c15_pdf.py:60`, quem-mais-le=`api/views.py:1471` e `colaboradores/services/calendario.py:616`, juízes novos=0 (`ponto/calculador/regras.py:434`, `relatorios/cartao_pela_celula.py:405`), padrão=ler o dia publicado pela identidade do período e usar o instante recebido da borda (`ponto/services/espelho.py:442`, `relatorios/cartao_pela_celula.py:327`).

## 30/11 02:04 · sessao ead35e6decd0 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

Implementei o despacho e a regra `OBRA PARADA` em [bin/rc_sem_colher.py](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-013612/bin/rc_sem_colher.py:472). Foi o único arquivo alterado na cópia. O `JUIZ-FECHADA` classifica `test_rc_sem_colher.sh` como fechado pelo conteúdo da própria base. Rodei o selo ampliado em uma raiz falsa com arquivos independentes e deixei o diff no histórico da execução para o opus. `bin/tests/test_rc_sem_colher.sh:3`, `bin/codex_pergunta.sh:277–287,332–335`

### Despacho e parada

A sessão publica `logs/<OBRA>/PROXIMO.md` depois de preparar o lançador. `lanca` e `rc` são relativos à pasta da obra. O formato está documentado em `bin/rc_sem_colher.py:75–92`.

```yaml
quem: codex
passo: verificador
lanca: v2/lanca.sh
rc: v1/r.rc
```

- Só `quem: codex` permite despacho. Passo proibido, merge, integração, conflito, `quem` ausente ou inválido e pausa acordam a sessão com o motivo. O rc 2 ou 75 do wrapper libera a reserva e preserva o `PROXIMO.md`. `bin/rc_sem_colher.py:507–533,558–631`
- O juiz registra o hash do plano e a pasta do relance sob `flock` antes de iniciar o processo. D2 refez o `.rc` com outro minuto e manteve o mesmo `PROXIMO.md`. A segunda rodada produziu `despachados=0`, uma única marca no RELATO e nenhum novo recibo. Os dois tipos de relance também tiveram uma segunda tentativa barrada. `bin/rc_sem_colher.py:550–583`, selo proposto:859–1074
- `OBRA PARADA` inclui qualquer obra não pousada de RAIAS. O prazo usa o maior entre o fim do minuto da colheita e o mtime da volta montada sem `.rc`. Lease viva, `ESPERANDO` provado, censo vivo e `PAREI` próprio suprimem a linha. D8 retornou `OBRA PARADA OB-B suite/suite.rc desde=11:44 passo=verificador devido` com rc 3. `bin/rc_sem_colher.py:366–436,468–504,730–740`
- O lançador roda em outra sessão com stdin, stdout e stderr em `/dev/null`. A chamada do juiz aguarda o retorno do lançador para distinguir a recusa 2/75 e gravar a marca. Com o wrapper atual, essa espera pode durar até o fim da execução. `bin/rc_sem_colher.py:575–583`, `bin/codex_pergunta.sh:980–982`

### RED e vizinhos

O selo ampliado saiu **rc 0** em raiz falsa. Os 25 cenários ficaram vermelhos na c6 e passaram com a cura. Os 28 mutantes novos morreram por asserção. Para o selo legado, usei um HEAD simulado para o BACKLOG do fixture, sem executar commits. Abaixo estão trechos da saída na c6. `bin/tests/test_rc_sem_colher.sh:72–79,855–874`, selo proposto:859–1098,1237–1285

| Caso | Saída na c6 e motivo do RED |
|---|---|
| R1, R3, R5, R6 | `rc=3`, `RC SEM PROXIMA OB-B v1/r.rc 11:40 colhido=11:43`. Faltou a classe `OBRA PARADA`, inclusive a testemunha de controle de R6. |
| R2 | `rc=0`, `RESUMO sem_colher=0 sem_proxima=0 min_idade=0 ociosas=0`. A volta montada ficou sem aviso. |
| R4 | `RC SEM PROXIMA PUSH v1/r.rc 11:40 colhido=11:43`. A saída também deixou de registrar a parada de OB-B. |
| D1 e D2 | `rc=0`, `recibo=False marca=False` na primeira rodada. |
| D3, D4, D5, D6, D7 | `rc=0`, sem motivo `PROXIMO`. D5 também ficou sem tentativa do lançador falso. |
| D8 | `rc=0`, `RESUMO sem_colher=0 sem_proxima=0 min_idade=0 ociosas=0`, sem o aviso devido à sessão. |

R7 morreu ao retirar o filtro de RAIAS em R4 e ao trocar o início pelo mtime do `.rc` em R2. Os demais mutantes retiraram a lista, limitaram-na à cabeça, suprimiram timeout, aceitaram pousada, ignoraram provas de vida, descartaram o mtime da montagem ou mantiveram a parada após `.rc` novo. No despacho, retiraram marca, `setsid`, reserva, lista de passos, inspeção do lançador, pausa, tratamento de 2/75, motivo de merge, exigência de `quem`, parada com plano de sessão ou teto de um relance. Selo proposto:1237–1285, `bin/rc_sem_colher.py:472–633`

- `test_hook_stop_borda`, `test_hook_esperando_com_prova`, `test_censo_antes_da_vaga` e `test_hook_parei_so_lei` saíram **rc 0** na base e na cura. `bin/tests/test_hook_stop_borda.sh:37`, `bin/tests/test_hook_esperando_com_prova.sh:30`, `bin/tests/test_censo_antes_da_vaga.sh:29`, `bin/tests/test_hook_parei_so_lei.sh:36`
- `test_disjuntor` saiu **rc 2** nas duas, com as mesmas nove falhas na raiz falsa. Foram `b3_codex`, `b3cx_porta_dispara`, `b3cx_porta_libera`, `b3cx_resposta_trava`, os quatro `controle-` correspondentes e `mutante-cx12-sidecar-preso-passa`. O fixture de merge teve as mutações Git bloqueadas, e a âncora do mutante `cx12` já faltava na base. `bin/tests/test_disjuntor.sh:1299–1313,1655,1738,1946`

### Quem escreve, quem lê e a cadência

| Campo ou saída | Escritor e leitor |
|---|---|
| `quem`, `passo`, `lanca`, `rc` | A sessão escreve. `_le_proximo` lê os quatro campos. `despacha` usa `quem` para autorizar, `passo` para limitar a ação, `lanca` para localizar o script e `rc` para ligar o plano ao resultado. `bin/rc_sem_colher.py:75–92,173–190,515–533,589–631` |
| Marca no RELATO | O juiz escreve `- HH:MM colhido <OBRA> <rc rel> (HH:MM) rc=N`. `marcas_datadas` lê as horas, a obra e o caminho para `sem_colher` e `_colheita`. O `rc=N` fica registrado na linha, e o número usado para decidir relance vem do próprio `.rc`. `bin/rc_sem_colher.py:142–161,249–307,536–547,599–621` |
| `paradas` e `despachados` | `main` escreve os dois contadores em `--resumo`. `ESPERA_UNICA` chama sem essa flag e usa o rc 3 para pular o laço e devolver a saída à sessão. Consumo dos campos pelo ESTADO/vercodex [nao verificado]. `bin/rc_sem_colher.py:730–740`, `bin/disjuntor.py:2145–2151` |

Nenhum chamador da cópia garante uma chamada a cada dois minutos. `ESPERA_UNICA` chama na entrada e pode ficar até 300 s no laço. Ao opus cabe, em `hook_stop_fila1.py`, chamar o juiz existente quando vencerem 120 s entre invocações do Stop, antes das liberações por `PAREI` ou `ESPERANDO`, e encaminhar a saída do rc 3 à sessão. Para cobrir 120 s **sem invocações do Stop**, a própria `ESPERA_UNICA` precisa reconsultar o juiz dentro da espera. `bin/hook_stop_fila1.py:1742–1758`, `bin/disjuntor.py:2144–2151`

LEI-AKITA: origem=`PROXIMO.md`, RAIAS, RELATO e a foto de `logs/` (bin/rc_sem_colher.py:75,196,472), testemunha=recibo falso, marca, rc e contadores (selo proposto:859–1074), RED=25 na c6 e 28 mutantes mortos (selo proposto:1088,1237), quem-mais-le=`ESPERA_UNICA` (bin/disjuntor.py:2149), juizes novos=0 de domínio (bin/rc_sem_colher.py:2), padrao=n/a (instrumento).

_9460 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
