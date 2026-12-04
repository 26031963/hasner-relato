# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 21:01** · publicado em **03/12/2026 21:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 21:01 · sessao 30a1b19537c4 · CUSTO-DE-COORDENACAO-B3-POR-EFEITO · censo · origem=Code

O pouso c9 do Resolver foi recusado porque o B3 seguia armado por `DESENHO`. Há marcas escritas de lei nova, `!` e lei existente, mas nenhuma classifica de forma inequívoca cada pergunta de um B3 com achados mistos. `app/docs/RELATO.md:20` `app/docs/RELATO.md:27` `app/docs/RELATO.md:28` `bin/disjuntor.py:1491` `bin/disjuntor.py:1902`

## CENSO
leitores:
- **Decisão de soltura.** `decide_b3` avalia cada obra armada. `_aprovacao_que_solta` é um nome que ficou nos comentários. O caminho executado é `_candidata_solta` → `_prova_solta` → `_solta_vale`. A candidatura exige reprovações ativas classificadas como `ACHADO` de opus e um verificador final opus independente da mesma obra, aberto depois da última reprovação, com aprovação posterior e `ERRO-BOBO` no handback. `bin/disjuntor.py:1397` `bin/disjuntor.py:1424` `bin/disjuntor.py:1461` `bin/disjuntor.py:1481` `bin/disjuntor.py:1502` `bin/disjuntor.py:1520`
- **Handback.** `_reprovacoes_finais` lê os transcripts e o papel do agente. `_veredito_e_obra` confirma a abertura de leitura final e lê `APROVADO` ou `REPROVADO` no `SubagentHandback`. `_selo_do_handback` tira modelo e horário do registro e extrai o OID inteiro da árvore aprovada de `ERRO-BOBO <obra>: <motivo> arvore=...`, reconhecido por `linhas_libera_b3`. Na reprovação, só a forma válida de `ACHADO` fornece árvore ao selo. O campo `lei=` de `DESENHO` fica sem interpretação. `bin/disjuntor.py:674` `bin/disjuntor.py:681` `bin/disjuntor.py:702` `bin/disjuntor.py:723` `bin/disjuntor.py:934` `bin/disjuntor.py:1299`
- **Topo do RELATO e rearme.** `_topo_consistente` usa os bytes da leitura estável e delega o recorte a `_bloco_do_topo` → `_topo`, que devolve duas linhas úteis além da faixa de censo. Na soltura pelo topo, `decide_b3` usa `linhas_libera_b3` e aceita `DESENHO <obra>` com lei da lista, pergunta com texto e referência válida, fora da fotografia do disparo, com mtime suficiente e ainda sem consumo. Para o turno, o Stop lê `PAREI: !` pela primeira linha útil. `RESPONDIDA por REARMA B3` é terminal para o alarme e deixa de iniciar por `PAREI:` para o Stop. A decisão do B3 consulta `rearmado` no estado persistido. `bin/disjuntor.py:797` `bin/disjuntor.py:833` `bin/disjuntor.py:1368` `bin/disjuntor.py:1378` `bin/disjuntor.py:1422` `bin/hook_stop_fila1.py:462` `bin/hook_stop_fila1.py:500` `bin/hook_stop_fila1.py:516` `bin/hook_stop_fila1.py:1680` `bin/alarme_sessao_ociosa.py:138`
- **Árvore do pouso.** `_difere_da_solta` compara árvores fora de `app/docs/`. `_reprovada_veta` usa a comparação na prova da soltura. `merge_obra` usa a mesma função sobre a árvore do índice, devolve `3` se houver diferença e `4` se a comparação ficar indeterminada. Depois revalida o vínculo e o estado. `bin/disjuntor.py:1010` `bin/disjuntor.py:1079` `bin/disjuntor.py:1909` `bin/disjuntor.py:1930`
- **Chamadores e recados.** `bin/hooks.sh` instala o `commit-msg` que delega a `bin/commit_msg.sh`. Este passa o `git write-tree` a `--merge-obra` → `merge_obra` → `estado_b3` → `julga_b3` → `decide_b3`. O `PreToolUse` chama `julga_b3` antes de commit, na abertura de verificador final com obra e na de verificador Codex com obra. O Stop chama `julga_b3` e publica o aviso. `_B3_COMO_SOLTA` é o texto usado por `guarda_chave`, pelo aviso de disparo e por `mensagem_b3`, chamada no Stop e nas recusas por obra parada. `bin/hooks.sh:75` `bin/commit_msg.sh:20` `bin/commit_msg.sh:39` `bin/disjuntor.py:3657` `bin/disjuntor.py:1587` `bin/disjuntor.py:1551` `.claude/settings.json:9` `.claude/settings.json:68` `bin/disjuntor.py:3081` `bin/disjuntor.py:3095` `bin/disjuntor.py:3112` `bin/hook_stop_fila1.py:1625` `bin/hook_stop_fila1.py:1857` `bin/disjuntor.py:244` `bin/disjuntor.py:1392` `bin/disjuntor.py:1902` `bin/disjuntor.py:2072`
- **Selos existentes.** `test_disjuntor.sh` cobre disparo, aviso no Stop, rejeição de linha inválida ou fora da janela, consumo único, aprovação após `ACHADO` e recusa da árvore reprovada. `test_b3_solta_sozinho.sh` cobre `DESENHO` ainda armado, identidade e independência do verificador, recado, comparação pela árvore do índice e rearme que marca `RESPONDIDA`. Os vizinhos cobrem aviso de borda, `lei:` versus `!` no Stop e o recibo `APROVA-DIFF`. Resultado de execução [nao verificado]. `bin/tests/test_disjuntor.sh:357` `bin/tests/test_disjuntor.sh:374` `bin/tests/test_disjuntor.sh:397` `bin/tests/test_disjuntor.sh:422` `bin/tests/test_disjuntor.sh:755` `bin/tests/test_b3_solta_sozinho.sh:143` `bin/tests/test_b3_solta_sozinho.sh:163` `bin/tests/test_b3_solta_sozinho.sh:179` `bin/tests/test_b3_solta_sozinho.sh:249` `bin/tests/test_b3_solta_sozinho.sh:292` `bin/tests/test_b3_solta_sozinho.sh:396` `bin/tests/test_hook_stop_borda.sh:244` `bin/tests/test_hook_parei_so_lei.sh:54` `bin/tests/test_wrapper2_lista_fechada.sh:118`
escritores:
- A sessão registra a `PERGUNTA DE DESENHO` com números e, quando chega a resposta, registra `RESPONDIDA por <aval/hora>`. A autoria da linha de liberação `DESENHO <obra>` é regra de conduta. No Resolver, o aval de 19:05 mandou gravar a linha literal, presente no topo da cópia. `.claude/skills/paradas-e-avais/SKILL.md:20` `.claude/skills/paradas-e-avais/SKILL.md:42` `app/docs/RELATO.md:27` `app/docs/PROMPTS.md:3438` `app/docs/RELATO.md:4`
- O verificador final escreve `APROVADO` ou `REPROVADO` e, nos casos de desenho, `CLASSE-REPROVACAO: DESENHO lei=...`. O opus final independente escreve `ERRO-BOBO ... arvore=...` ao aprovar a volta curada de um `ACHADO`. O recibo de outra guarda, `APROVA-DIFF ... guardado=...`, é gravado pelo opus final em `logs/<OBRA>/final/` para merge de `bin/` ou migrations. `.claude/agents/verificador.md:18` `.claude/agents/verificador.md:20` `.claude/agents/verificador.md:21` `.claude/skills/codex-e-agentes/SKILL.md:29` `bin/disjuntor.py:2029`
- `decide_b3` grava disparo, fotografia, consumo e soltura em `disjuntor_estado.json` via `_com_estado`. Na soltura automática grava `arvore_solta` e `reps_solta`. A linha manual de `DESENHO` limpa esses campos. O rearme grava `rearmado`, desarma e limpa o vínculo. Depois de persistir, `_responde_parei_b3` grava `RESPONDIDA por REARMA B3` no `PAREI` correspondente e o rearme deixa trilha. `bin/disjuntor.py:129` `bin/disjuntor.py:351` `bin/disjuntor.py:901` `bin/disjuntor.py:1386` `bin/disjuntor.py:1406` `bin/disjuntor.py:1433` `bin/disjuntor.py:1461` `bin/disjuntor.py:1635` `bin/disjuntor.py:1675` `bin/disjuntor.py:1683` `app/core/esteira_vigia.py:915`
decisoes:
- **1. Marcas escritas.** `lei:` indica lei faltante, predicado novo ou candidatas em conflito, como o juiz novo de RAZAO-DA-SOBRA. `PAREI: !` registra uma parada excepcional, como o pedido explícito de `!` do FERIADO-L097. `DECIDIDO PELA LEI` registra aplicação de lei escrita, como V2/O44 nos achados do Resolver. `lei=` só referencia a lei ou o conflito. As marcas coexistem em registros mistos. O Resolver tem uma pergunta de desenho e uma pergunta de lei sob o mesmo aval, além de um `PAREI: ! B3` que registra a recusa do pouso. Há também `RESPONDIDA por ver2`, de modo que o prefixo sozinho não prova aval. Nenhuma dessas marcas, por si, classifica a pergunta exata que armou o B3. `CLAUDE.md:170` `CLAUDE.md:176` `CLAUDE.md:182` `.claude/agents/verificador.md:20` `app/docs/RELATO.md:20` `app/docs/RELATO.md:27` `app/docs/RELATO.md:28` `app/docs/RELATO.md:947` `app/docs/RELATO.md:962` `app/docs/RELATO.md:1078` `app/docs/PROMPTS.md:3421`
- **2. Recusa do pouso c9.** O RELATO registra o despacho às 19:01, a recusa às 19:02 e o arquivamento do `rc 3` da tentativa das 19:01. A guarda foi `B3_PARADA` em `merge_obra`. A c2 reprovou por `DESENHO`, o `final_c9` aprovou sem `ERRO-BOBO` e faltava `DESENHO RESOLVER-PASSA-NA-FRENTE` na janela aceita. O hook imprimiu o `rc 3` do juiz e saiu com `1`. O anexo das 19:05:23 mostra o relançamento com aviso sobre a árvore certificada, `B3-MERGE livre` e merge `a103bd362`. O RELATO registra árvore lida pelo final `8f87ad80c` e árvore certificada `8d8d0571d`. A equivalência fora de `app/docs/` entre a árvore aprovada e a que pousou, e o log bruto da recusa inicial, ficam [nao verificado]. `app/docs/RELATO.md:20` `app/docs/RELATO.md:213` `app/docs/RELATO.md:251` `app/docs/RELATO.md:254` `app/docs/RELATO.md:258` `bin/commit_msg.sh:39` `bin/commit_msg.sh:41` `bin/disjuntor.py:1491` `bin/disjuntor.py:1900` `bin/disjuntor.py:1946`
- **3. Encaixe proposto.** Na mesma observação de `_topo_consistente`, ampliar o recorte de `_topo` para expor a resposta vinculada à pergunta e ao aval. A resposta do Resolver está na linha 27, fora da janela atual, que pega as linhas 3 e 4. No mesmo `_selo_do_handback`, ler a árvore explicitamente atestada pelo opus final para aprovação após `DESENHO`. Hoje a árvore aprovada só é extraída do `ERRO-BOBO`. Juntar os dois sinais em `decide_b3`/`_candidata_solta`, reutilizar a prova Git e a revalidação no merge com o alcance de `DESENHO` explícito, pois `_solta_vale` hoje exige árvores de `ACHADO` ativo. A linha manual validada por `linhas_libera_b3` entra como requisito adicional para lei nova ou `!`. Os três selos pedidos são resposta com aprovação que solta, falta de aprovação que segura e lei nova que exige a linha. Primeiro efeito real da cura [nao verificado]. `bin/hook_stop_fila1.py:516` `bin/disjuntor.py:833` `bin/disjuntor.py:690` `bin/disjuntor.py:1398` `bin/disjuntor.py:1422` `bin/disjuntor.py:1461` `bin/disjuntor.py:1481` `bin/disjuntor.py:1093` `bin/disjuntor.py:1912` `app/docs/RELATO.md:3` `app/docs/RELATO.md:4` `app/docs/RELATO.md:27` `app/docs/BACKLOG.md:2345`
perguntas de lei:
- Qual marca vinculada à pergunta e ao aval deve decidir se a linha `DESENHO` continua obrigatória quando a mesma reprovação reúne achados decididos por lei existente e um achado que pede lei nova ou `!`? `app/docs/RELATO.md:27` `app/docs/RELATO.md:28` `app/docs/RELATO.md:14506`

## 03/12 21:00 · sessao a79b661617a7 · - · - · origem=Ronald (tmux)

O B3 atual lê `DESENHO <obra>` no RELATO ou uma aprovação independente da cura de `ACHADO` no handback. `RESPONDIDA por` ainda não autoriza soltura. O rc 3 de RESOLVER foi registrado como B3 armado por DESENHO. `bin/disjuntor.py:1398`, `bin/disjuntor.py:1422`, `bin/disjuntor.py:1900`, `app/docs/RELATO.md:20`.

## CENSO
leitores:
- `_aprovacao_que_solta` é uma referência antiga. Os executáveis são `_candidata_solta` e `_prova_solta`, chamados por `decide_b3`. A candidatura exige todas as reprovações ativas `ACHADO`, mais outro opus final da mesma obra, aberto depois da última reprovação, sem reprovação própria e com `APROVADO` mais `ERRO-BOBO ... arvore=`. A prova roda entre duas transações e compartilha `_solta_vale` com o merge. `bin/disjuntor.py:20`, `bin/disjuntor.py:1424`, `bin/disjuntor.py:1481`, `bin/disjuntor.py:1520`, `bin/disjuntor.py:1461`, `bin/disjuntor.py:1930`.
- `_reprovacoes_finais` chama `_veredito_e_obra`, que lê o `SubagentHandback` e chama `_selo_do_handback`. O selo usa modelo e relógio do registro. Para `APROVADO`, extrai árvore quando encontra `ERRO-BOBO` válido. `linhas_libera_b3` reconhece também `DESENHO` com lei do catálogo e pergunta com referência válida. No topo, `decide_b3` aceita apenas `DESENHO` posterior ao disparo e ainda não consumido. `bin/disjuntor.py:934`, `bin/disjuntor.py:702`, `bin/disjuntor.py:723`, `bin/disjuntor.py:674`, `bin/disjuntor.py:797`, `bin/disjuntor.py:1422`.
- `_topo_consistente` usa uma fotografia estável dos bytes do RELATO e delega o recorte de duas linhas úteis a `hook_stop_fila1._bloco_do_topo` e `_topo`. Para o Stop, `_linha_do_topo` fornece a primeira linha a `_parei_do_em_curso`, que exige `PAREI:` com `!`. O alarme usa `_ESTADO_TERMINAL` para ignorar o PAREI citado numa `RESPONDIDA`. A decisão do B3 lê o campo de estado `rearmado`. `bin/disjuntor.py:833`, `bin/hook_stop_fila1.py:500`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:462`, `bin/hook_stop_fila1.py:1680`, `bin/hook_stop_fila1.py:65`, `bin/alarme_sessao_ociosa.py:141`, `bin/disjuntor.py:1368`.
- `_difere_da_solta` compara árvores fora de `app/docs/`. Seus chamadores são `_reprovada_veta`, na prova, e `merge_obra`, na comparação com `git write-tree` do commit. `_B3_COMO_SOLTA` compõe recados de guarda, disparo e `mensagem_b3`. `bin/disjuntor.py:1010`, `bin/disjuntor.py:1082`, `bin/disjuntor.py:1912`, `bin/commit_msg.sh:20`, `bin/disjuntor.py:2072`, `bin/disjuntor.py:244`, `bin/disjuntor.py:1392`, `bin/disjuntor.py:2084`.
- `hooks.sh` instala o wrapper de `commit-msg`, que delega a `commit_msg.sh`. `--merge-obra` encaminha a árvore do índice e consulta `estado_b3` e `estados_b3`, que passam por `julga_b3` e `decide_b3`. `PreToolUse` varre antes de commit, de abertura de Codex verificador e de Agent verificador final. O Stop chama `julga_b3` e coleta o recado como aviso. `bin/hooks.sh:75`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:3657`, `bin/disjuntor.py:1900`, `bin/disjuntor.py:1937`, `bin/disjuntor.py:1551`, `.claude/settings.json:68`, `bin/disjuntor.py:3081`, `bin/disjuntor.py:3095`, `bin/disjuntor.py:3112`, `.claude/settings.json:9`, `bin/hook_stop_fila1.py:1625`, `bin/hook_stop_fila1.py:1857`.
- Selos conferidos por leitura. `test_disjuntor.sh` cobre a transição, sintaxe e fotografia do topo. `test_b3_solta_sozinho.sh` cobre `ACHADO`, `DESENHO`, independência, árvore do índice e `REARMA`. Os vizinhos cobrem aviso no Stop, distinção entre `lei:` e `!` para o turno e porta do merge de mão única. `bin/tests/test_disjuntor.sh:338`, `bin/tests/test_disjuntor.sh:755`, `bin/tests/test_disjuntor.sh:1031`, `bin/tests/test_b3_solta_sozinho.sh:131`, `bin/tests/test_b3_solta_sozinho.sh:143`, `bin/tests/test_b3_solta_sozinho.sh:179`, `bin/tests/test_b3_solta_sozinho.sh:292`, `bin/tests/test_b3_solta_sozinho.sh:396`, `bin/tests/test_hook_stop_borda.sh:244`, `bin/tests/test_hook_parei_so_lei.sh:54`, `bin/tests/test_mao_unica.sh:153`.
escritores:
- A sessão leva a pergunta ao RELATO e registra `RESPONDIDA por <aval/hora>`, baixando a respondida no histórico. A linha `DESENHO <obra>` é reservada ao autor do aval por conduta. `_responde_parei_b3` também grava `RESPONDIDA por REARMA B3`, após `_rearma_sob` persistir o rearme, e registra `REARMA` na trilha. `.claude/skills/paradas-e-avais/SKILL.md:20`, `.claude/skills/paradas-e-avais/SKILL.md:41`, `app/docs/RELATO.md:27`, `bin/disjuntor.py:1635`, `bin/disjuntor.py:1675`, `bin/disjuntor.py:1687`.
- O verificador final escreve `CLASSE-REPROVACAO: DESENHO lei=` no laudo e entrega seu veredito por handback. O opus final independente escreve `ERRO-BOBO ... arvore=` ao aprovar cura de ACHADO. `APROVA-DIFF` para caminho guardado é um recibo separado escrito pelo opus final em `logs/<OBRA>/final/`. `.claude/agents/verificador.md:18`, `.claude/agents/verificador.md:19`, `bin/disjuntor.py:723`, `bin/disjuntor.py:1955`.
decisoes:
- A convenção escrita é `lei:` para falta de lei, predicado novo ou leis candidatas, `PAREI: !` para trava que exige aval, e `DECIDIDO PELA LEI` quando uma lei existente responde. Há exemplos nas linhas de RAZAO, ABONO e RESOLVER. O `lei=` de `CLASSE-REPROVACAO: DESENHO` cobre tanto falta de lei quanto disputa ou mudança de desenho pela lei citada. A presença das marcas explícitas distingue casos, mas `RESPONDIDA` sozinha não faz a classificação. `CLAUDE.md:170`, `CLAUDE.md:176`, `CLAUDE.md:182`, `app/docs/RELATO.md:5`, `app/docs/RELATO.md:1325`, `app/docs/RELATO.md:27`, `app/docs/RELATO.md:1309`, `.claude/agents/verificador.md:20`.
- Em RESOLVER, o RELATO registra despacho às 19:01, recusa B3 rc 3 com a obra armada por DESENHO e final c9 `APROVADO` sem `ERRO-BOBO`, e novo pouso após o aval. Isso corresponde à guarda `B3_PARADA` de `merge_obra`, cujo rc 3 é reportado por `commit_msg.sh`, que sai 1. O anexo das 19:05 mostra `B3-MERGE livre`, produzido pela saída rc 0. O conteúdo do log arquivado do primeiro pouso é [nao verificado]. `app/docs/RELATO.md:20`, `app/docs/RELATO.md:251`, `app/docs/RELATO.md:254`, `app/docs/RELATO.md:258`, `bin/disjuntor.py:1900`, `bin/disjuntor.py:1946`, `bin/commit_msg.sh:41`.
- Encaixe proposto no `decide_b3`, entre a fotografia e as candidaturas já existentes. É preciso ler a resposta na mesma fotografia e no mesmo reconhecedor de topo, pois as respostas reais de RESOLVER e OS6 já desceram além das duas linhas úteis. `_selo_do_handback` deve transportar a árvore da aprovação DESENHO pelo mesmo handback, pois hoje `APROVADO` sem `ERRO-BOBO` deixa a árvore vazia. A candidatura e a prova precisam acomodar DESENHO, porque hoje a prova exige árvores de reprovações ativas `ACHADO`. A soltura pode então persistir o vínculo da aprovação no mesmo mecanismo de duas transações e deixar a comparação final com `_difere_da_solta`. `app/docs/RELATO.md:3`, `app/docs/RELATO.md:27`, `app/docs/RELATO.md:29`, `bin/disjuntor.py:857`, `bin/disjuntor.py:690`, `bin/disjuntor.py:1093`, `bin/disjuntor.py:1321`, `bin/disjuntor.py:1398`, `bin/disjuntor.py:1409`, `bin/disjuntor.py:1461`, `bin/disjuntor.py:1912`.
perguntas de lei:
- nenhuma

## 03/12 21:00 · sessao c5b8fb2e648f · - · - · origem=Ronald (tmux)

A cópia registra `lei:`, `PAREI: !` e `DECIDIDO PELA LEI`, mas o texto do B3 não vincula essas marcas inequivocamente à pergunta inteira. `CLASSE-REPROVACAO: DESENHO lei=` cobre mudança de padrão, falta de lei e disputa de autoridade. `RESPONDIDA por` também aparece em respostas do verificador e em rearmes administrativos. CLAUDE.md:170, CLAUDE.md:176, CLAUDE.md:179, .claude/agents/verificador.md:20, app/docs/RELATO.md:27, app/docs/RELATO.md:28, app/docs/RELATO.md:962, app/docs/RELATO.md:1078, app/docs/RELATO.md:14504, app/docs/RELATO.md:14506, bin/disjuntor.py:1635.

- A sessão publica a pergunta com números e registra `RESPONDIDA por <aval/hora>`. A linha `DESENHO <obra>` exige autorização pela conduta. O comando de liberação do RESOLVER manda registrar a linha literal que consta no topo. .claude/skills/paradas-e-avais/SKILL.md:20, .claude/skills/paradas-e-avais/SKILL.md:42, app/docs/PROMPTS.md:3438, app/docs/RELATO.md:4.
- `rearma_b3` e `_rearma_sob` alteram o estado, e `_responde_parei_b3` marca o `PAREI: ! <obra> B3` como `RESPONDIDA por REARMA B3` após a gravação do estado. bin/disjuntor.py:1623, bin/disjuntor.py:1635, bin/disjuntor.py:1655, bin/disjuntor.py:1675, bin/disjuntor.py:1683.
- O verificador final escreve o veredito e `CLASSE-REPROVACAO: DESENHO lei=`. Só o opus final independente que aprova a cura de ACHADO escreve `ERRO-BOBO <obra>` com `arvore=`. A primeira linha `APROVADO` sozinha não fornece árvore ao leitor. .claude/agents/verificador.md:18, .claude/agents/verificador.md:20, .claude/agents/verificador.md:21, bin/disjuntor.py:690, bin/disjuntor.py:723.
- O rc 3 das 19:01 consta no RELATO; a recusa do B3 com a obra armada está em `merge_obra`, comunicada por `commit_msg.sh`. O histórico distingue árvore lida pelo opus `8f87ad80c` e árvore certificada `8d8d0571d`. O anexo só mostra o relançamento após a linha `DESENHO`; APROVA na árvore efetiva e equivalência fora de `app/docs/` ficam [nao verificado]. app/docs/RELATO.md:20, app/docs/RELATO.md:213, app/docs/RELATO.md:254, bin/commit_msg.sh:39, bin/commit_msg.sh:41, bin/disjuntor.py:1900.
- Proposta: usar a mesma observação consistente do RELATO, ampliando nela o recorte tipado para captar a resposta por obra sem alterar a janela de duas linhas do Stop. Na mesma leitura de handback, obter a árvore aprovada do verificador final e alimentar a prova em duas transações. A prova atual exige ocorrência ACHADO ativa e não aceita a classe DESENHO como entrada sem mudança de contrato. bin/disjuntor.py:833, bin/hook_stop_fila1.py:500, bin/disjuntor.py:674, bin/disjuntor.py:1085, bin/disjuntor.py:1398, bin/disjuntor.py:1461, bin/disjuntor.py:1481, bin/disjuntor.py:1912.

Pergunta de lei: qual marca escrita e vinculada à pergunta inteira autoriza tratar uma `RESPONDIDA por` como solução por lei existente, quando `PAREI: ! B3` registra só a trava ou quando a mesma pergunta contém itens de lei nova ou `!`? app/docs/RELATO.md:20, app/docs/RELATO.md:27, app/docs/RELATO.md:28, app/docs/RELATO.md:14504, app/docs/RELATO.md:14506.

## 03/12 21:00 · sessao c4f6be224ff9 · - · - · origem=Ronald (tmux)

- O `rc 3` das 19:01 veio de `merge_obra` ao encontrar `B3_PARADA`. O `commit_msg.sh` imprime esse código e retorna `1`. O censo do ocorrido registra reprovação DESENHO na c2, aprovação na c9 sem `ERRO-BOBO` e ausência da linha `DESENHO` na tentativa inicial. O trecho raspado de 19:05:23 mostra o relançamento liberado. O log bruto da recusa está [nao verificado]. `bin/disjuntor.py:1897`, `bin/disjuntor.py:1902`, `bin/commit_msg.sh:39`, `bin/commit_msg.sh:41`, `app/docs/RELATO.md:20`, `app/docs/RELATO.md:254`, `app/docs/RELATO.md:258`.
- Os selos cobrem disparo e aviso no Stop, aceitação e consumo do `DESENHO` no topo, soltura por aprovação após `ACHADO`, e veto à árvore errada. Os vizinhos cobrem independência do opus, exigência atual de `DESENHO`, árvore do índice, `REARMA`/`RESPONDIDA`, aviso de borda e mão dupla. `bin/tests/test_disjuntor.sh:354`, `bin/tests/test_disjuntor.sh:374`, `bin/tests/test_disjuntor.sh:387`, `bin/tests/test_disjuntor.sh:422`, `bin/tests/test_b3_solta_sozinho.sh:142`, `bin/tests/test_b3_solta_sozinho.sh:162`, `bin/tests/test_b3_solta_sozinho.sh:248`, `bin/tests/test_b3_solta_sozinho.sh:291`, `bin/tests/test_b3_solta_sozinho.sh:395`, `bin/tests/test_hook_stop_borda.sh:244`, `bin/tests/test_mao_unica.sh:153`.
- As marcas escritas são `lei:` para pergunta de lei e `PAREI: !` para pedido de `!`. `DECIDIDO PELA LEI` identifica a aplicação de regra escrita. O próprio RESOLVER tem uma pergunta de desenho decidida por lei e uma pergunta de lei separada para o achado 3, sob o mesmo aval. A classificação `lei=` cobre situações distintas e o parser atual descarta esse campo. `CLAUDE.md:170`, `CLAUDE.md:176`, `CLAUDE.md:179`, `app/docs/RELATO.md:5`, `app/docs/RELATO.md:27`, `app/docs/RELATO.md:28`, `app/docs/RELATO.md:962`, `app/docs/PROMPTS.md:3421`, `.claude/agents/verificador.md:20`, `bin/disjuntor.py:685`.
- Reusar o recorte e a fotografia do topo, ampliando a saída para a resposta associada, pois a janela atual de duas linhas úteis fica antes da marca do RESOLVER. Reusar o parser de handback e a transição de `decide_b3`, ampliando a leitura para o OID da aprovação DESENHO. `_aprovacao_que_solta` só figura em comentários. A implementação usa `_candidata_solta`, `_prova_solta` e `_solta_vale`. A prova atual exige árvores de reprovações ACHADO, então o alcance DESENHO precisa de tratamento no mesmo predicado, com a árvore final conferida via `_difere_da_solta`. `bin/hook_stop_fila1.py:500`, `bin/disjuntor.py:833`, `app/docs/RELATO.md:3`, `app/docs/RELATO.md:4`, `app/docs/RELATO.md:27`, `bin/disjuntor.py:690`, `bin/disjuntor.py:1398`, `bin/disjuntor.py:1424`, `bin/disjuntor.py:1481`, `bin/disjuntor.py:1520`, `bin/disjuntor.py:1085`, `bin/disjuntor.py:1912`.

## 03/12 20:55 · sessao 5624916980e3 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**Cinco classes da obra.** A c12 introduziu quatro classes, que somam 20 ocorrências. A quinta veio da c6 e reapareceu na árvore recomposta da c11. A comparação estática usa a base `a4ec1e447` e a ref local `main` em `01ce3611a`. Resultado dos mesmos testes na main viva [nao verificado]. `app/folha/retrato_folha.py:1087` · `app/folha/retrato_folha.py:1120` · `app/folha/portas_retencao.py:97` · `app/chamados/services/tarefa_do_dia.py:780` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:175`

### 1. Classes dos 21 registros

| Classe | Testes e ocorrências | Exceção e origem | [nao verificado]
|---|---|---|
| A — 2 | `test_M6_ausencia_publica_acao_e_folha_da_link` e `test_RED_drawer_da_folha_nao_publica_validar_para_residual_decidir`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:597` · `app/chamados/tests/test_e3_r3_c14_sem_banco.py:114` | `NameError: _link_da_tarefa`. `app/folha/retrato_folha.py:1120` |
| B — 14 | `test_acoes_da_porta_chegam_a_folha_com_link` (`validar`, `decidir_ausencia`, `resolver_dia`), `test_o_que_segura_tambem_transporta_o_dia_ao_link` e `MatrizV8Test`: R1, R4, R5, R9, R12 (3 subtestes), R13 (2 subtestes) e R14. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:882` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:33` · `app/chamados/tests/test_e3_portas_tarefa.py:519,558,570,617,660,682,714` | `ImportError: cannot import name 'DONO_DO_FIO'`. `app/folha/portas_retencao.py:97` |
| C — 3 | `test_retrato_grava_as_acoes_da_folha_e_reabre_suas_telas`, `test_link_de_ausencia_da_folha_pede_so_decisao` e `test_dia_do_turno_atravessa_porta_folha_e_href`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:935` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:325` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:56` | `NameError: _com_porta_do_tipo`. `app/folha/retrato_folha.py:1087` |
| D — 1 | `test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario`. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:326` | `AttributeError: 'types.SimpleNamespace' object has no attribute '_cels'`. `app/chamados/services/tarefa_do_dia.py:780` |
| E — 1 | `test_ruff_zero`. `app/core/tests/test_contract_esmeril.py:24` | `AssertionError: 1 != 0`, causado pelo Ruff `B023` na captura de `item`. `app/folha/tests/test_os6_fio_unico_sem_banco.py:175` |

### 2. Origem no diff e sítio da cura

- **A — c12.** O diff troca a montagem do link dentro de `portas_da_linha` por `+ link = _link_da_tarefa(nome, chave, dia_do_turno=dia)`. A função existe no módulo real. O carregador por AST compila uma função por vez e deixou a auxiliar fora tanto de `portas_retrato()` quanto da montagem própria do M6. Carregar as auxiliares reais no mesmo namespace e fazer o M6 usar o apoio compartilhado. Preservar `?somente_decisao=1` e o rótulo `Decidir no fio`. `app/folha/retrato_folha.py:1026` · `app/folha/retrato_folha.py:1120` · `app/chamados/tests/e4_apoio.py:15` · `app/chamados/tests/e3_portas_apoio.py:111` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:590` · `app/chamados/tests/test_e3_r3_c14_sem_banco.py:115`
- **B — c12.** Em `publicacao_da_retencao`, o diff troca o mapa local `{'admin': 'admin', 'colab': 'colaborador', 'chamado': 'admin'}` por `+ from folha.retrato_folha import DONO_DO_FIO, FIO_GRAVADO_DO_CARTORIO, PORTA_DA_ACAO`. O módulo substituto em `leitores()` só expõe `portas_da_linha`. Usar o módulo real nesse ponto ou expor nele os símbolos reais, incluindo `_link_da_tarefa`, que `_destinos_publicados` também passou a importar. A assinatura de `publicacao_da_retencao` é a mesma. O anexo registra a quebra antes das asserções de fio, rota, data e `nao_sei`. `app/folha/portas_retencao.py:94` · `app/folha/portas_retencao.py:187` · `app/chamados/tests/e3_v8_apoio.py:74` · `app/folha/fora_da_folha.py:283`
- **C — c12.** No ramo `tarefas_retencao`, o diff troca o retorno direto dos links filtrados por um retorno condicional e acrescenta `+ return _com_porta_do_tipo(linha, botoes, {porta['href'] for _, porta in portas})`. É outro `NameError` do mesmo carregador de A. Carregar `_com_porta_do_tipo` junto de `_link_da_tarefa` em `portas_retrato()`. As três caracterizações continuam cobrando a reabertura das telas, `somente_decisao=1` e as datas do turno. `app/folha/retrato_folha.py:1050` · `app/folha/retrato_folha.py:1087` · `app/chamados/tests/e3_portas_apoio.py:120` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:936` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:57` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:326`
- **D — c6 (`1dc8144de`), presente no diff da base para a c11.** `a4ec1e447..e59edfec3` troca `- return self._tarefas[cid][dia]` pelo bloco que acrescenta `+ celula = self._cels.get(cid, {}).get(dia)`. A `main` local ainda tem o retorno direto em `01ce3611a:app/chamados/services/tarefa_do_dia.py:774`. A carga real inicializa `_cels` na classe-base. A cura é acrescentar `_cels={}` ao `SimpleNamespace` desse teste, como no teste vizinho. Preservar a expectativa dos três pares fio/ação e as verificações de lote sem calendário. `app/chamados/services/tarefa_do_dia.py:544` · `app/chamados/services/tarefa_do_dia.py:780` · `app/ponto/turnos.py:3071` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:307` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:328` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:356`
- **E — c12.** O diff acrescenta, dentro do `for`, `+ fonte = modulo('folha.fora_da_folha', fora_da_folha=lambda *a, **kw: {'itens': [item]}, ...)`. O defeito está na função do dublê. Vincular o valor da iteração com `lambda *a, item=item, **kw: {'itens': [item]}`. O contrato do Ruff continua exigindo retorno zero. `app/folha/tests/test_os6_fio_unico_sem_banco.py:171` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:175` · `app/core/tests/test_contract_esmeril.py:22`

**Asserção que mudou com o contrato.** A c12 já atualizou a caracterização do drawer de `por_cid[3] == []` para um botão `Vínculo da escala` com `reverse('colaboradores:painel_vinculo', args=[3])`, para `dono='ninguem'` e `tipo='escala'`. Esse teste está fora dos 21 registros. Entre os 21, as curas indicadas são nos apoios, nos dublês e no código do teste que disparou o Ruff. Falhas adicionais de asserção depois dessas curas [nao verificado]. `app/folha/tests/test_retrato_folha_drawer.py:64` · `app/folha/tests/test_retrato_folha_drawer.py:137` · `app/folha/retrato_folha.py:1089` · `app/chamados/tests/e3_portas_apoio.py:120` · `app/chamados/tests/e3_v8_apoio.py:74` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:307` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:175`

TRI-C12: classes=5 obra=5 pre_existente=0 cura=app/chamados/tests/e3_portas_apoio.py:111;app/chamados/tests/test_e3_degrau_dono_e_porta.py:590;app/chamados/tests/e3_v8_apoio.py:74;app/chamados/tests/test_e3_r3_c5_sem_banco.py:307;app/folha/tests/test_os6_fio_unico_sem_banco.py:175

## 03/12 20:49 · sessao b79e3af0ebf4 · ESCALA-NAO-DESCREVE · construtor · origem=Code

Apliquei as sete curas da c4 na cópia. Os sete casos da triagem passaram em memória. Ao todo, passaram **127 testes distintos**: 64 selos e vizinhos, 60 de cadastro futuro e 3 da troca à meia-noite. O Ruff 0.17.4 passou com o `ruff.toml` da cópia. [core/tests/test_medida_turno_do_par.py:568] [ponto/tests/test_cadastro_futuro_c5b.py:148] [colaboradores/tests/test_feriado_matriz_p1.py:195] [ruff.toml:1] [nao verificado]

| Cura | Contraexemplo | Quem mais lê |
|---|---|---|
| **Âncora P1** | A âncora agora encontra `hoje=hoje`. O mutante troca o despacho por `timezone.localdate()` e cai na asserção `MORDE` quando o relógio vira entre as duas edições. [colaboradores/tests/test_feriado_matriz_p1.py:67] [colaboradores/tests/test_feriado_matriz_p1.py:176] | O mesmo despacho recebe regeneração e reversão. [colaboradores/tests/test_feriado_matriz_p1.py:60] [ponto/portas/celula.py:405] |
| **Lista do relógio** | Retirei as duas entradas. Repor qualquer uma faz o selo acusar um teste já congelado. [core/tests/test_selo_teste_sem_relogio.py:72] [escala/tests/test_bug136_plano_em_lote_relavra.py:69] [escala/tests/test_torneira_folgas.py:37] | O placar conta as entradas da mesma lista. [../bin/placar_code.sh:458] | [nao verificado]
| **Vigência canônica** | O Plano usa `q_vinculo_cobre_a_data` com janela inclusiva e devolve um `QuerySet`. O teste novo dá RED na c3, que rejeita `fim`. Com o mutante que usa o primeiro dia no limite de `data_inicio`, a asserção cai porque o vínculo que começa no último dia deixa de entrar. [escala/alimentacao.py:219] [escala/views_plano_folgas.py:61] [escala/tests/test_contract_juiz_escala.py:355] | O seletor de postos e a grade leem a consulta mensal. A fase na tela e a consulta de colaboradores em operação usam a forma de um dia. [escala/views_plano_folgas.py:54] [escala/views_plano_folgas.py:72] [escala/services/fase_na_tela.py:161] [colaboradores/queries.py:64] | [nao verificado]
| **Linhas B1** | Registrei `1716` para `_so_a_data` e `762, 764, 770, 790, 861, 900, 946, 958` para `recalcular_fechamento_mes`. Repor os números da c3 derruba a igualdade exata. [core/tests/test_medida_turno_do_par.py:333] [core/tests/test_medida_turno_do_par.py:568] | O painel de estado também lê os sítios medidos. [../bin/turno_do_par_estado.py:54] |
| **CLASSIFICAR** | Registrei `plano_folgas_aplicar` e `plano_folgas_toggle` em `B2_menos_B1`. Omitir um deles derruba a igualdade com a publicação do censo. [core/tests/test_medida_turno_do_par.py:418] [core/tests/test_medida_turno_do_par.py:574] | O painel de estado publica a classificação do mesmo censo. [../bin/turno_do_par_estado.py:66] |
| **Prévia sem instanciar modelo** | A prévia passa `escala_geradora_id`, `trabalha` e `dna` ao juiz de minutos. Repor `CelulaDia(...)` faz o selo acusar uma construção fora da porta. Em memória, o dia com duas pausas deu 465 minutos e a folga deu zero. [escala/folgas.py:768] [escala/utils.py:2284] [ponto/tests/test_chokepoint_celula_gate.py:50] | A edição individual e o lote leem a mesma prévia. [escala/views_plano_folgas.py:156] [escala/views_plano_folgas.py:224] |
| **Registro D2** | A correção de folga declara `substitui_dono=False` para preservar o dono de uma futura sobreposta. O censo exige 14 chamadores e a declaração literal da folga. Remover o argumento matou o mutante pela asserção D2. [escala/folgas.py:447] [ponto/services/cadastro_futuro.py:28] [ponto/tests/test_cadastro_futuro_c5b.py:171] | Alterações de calendário e feriado usam o mesmo suplemento. [escala/folgas.py:719] [ponto/services/cadastro_futuro.py:88] |

O P1 rodou com dublês de relógio e persistência. O teste novo de vigência usou um dublê de `Q`. A suíte inteira e a integração Django com banco, incluindo BUG136, torneira e os casos do Plano de Folgas, ficaram [nao verificado]. A certificação cabe ao Code e ao opus verificador. [docs/LEIS.md:147] [escala/tests/test_bug136_plano_em_lote_relavra.py:70] [escala/tests/test_torneira_folgas.py:38] [escala/tests/test_folga_alcanca_o_dia.py:37] [nao verificado]

O brief também proíbe `git commit`. Mantive o diff na cópia e deixei a mensagem preparada. [docs/LEIS.md:147] [../CLAUDE.md:58] [nao verificado]

```text
ESCALA-NAO-DESCREVE c4: corrigir as sete falhas da triagem c3

Leis aplicadas: L-128 (docs/LEIS.md:150), vigência Q1 (docs/CORTES.md:435),
escritor único da folga (docs/CORTES.md:658) e D2 (ponto/services/cadastro_futuro.py:28).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
LEI-AKITA: origem=escala/alimentacao.py:219 e escala/folgas.py:447 e :768, testemunha=ponto/portas/celula.py:698 e docs/CORTES.md:435 e :658, RED=colaboradores/tests/test_feriado_matriz_p1.py:202 + escala/tests/test_contract_juiz_escala.py:355 + ponto/tests/test_cadastro_futuro_c5b.py:148, quem-mais-le=escala/views_plano_folgas.py:54 e :72 e :156 e :224, juizes novos=0, padrao=escritor unico
```

C4-ESCALA: commit=nao-gerado curas=7 testes_rodados=127 [nao verificado]

## 03/12 20:47 · sessao e8d435c2b8eb · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

Resolvi o único conflito em [test_medida_turno_do_par.py:325](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:325). Os 35 métodos de teste e suas asserções são idênticos aos dos dois pais. O conflito estava nos valores esperados pela comparação exata: a árvore recomposta tem as ocorrências do cartório nas linhas **1250 e 1407** e a do crédito parcial na linha **132**. [Asserção:571](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:571) · [Cartório:1250](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1250) · [Cartório:1407](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1407) · [Crédito parcial:132](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/credito_parcial.py:132) [nao verificado]

**RED observado.** Recoloquei em memória os valores de cada pai. Com os da main, `[1236, 1393]` e `[77]`, e com os da obra, `[1249, 1406]` e `[132]`, a asserção falhou com `linhas mudaram: registrar no MESMO commit`. Com os valores recompostos, passou. A resolução preserva os testes existentes. [test_medida_turno_do_par.py:571](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:571) [nao verificado]

- **`chamados/juizes.py`** preserva a cobertura parcial em dias de `trabalho` e `ausencia`, além da consulta do Resolver ao acervo trancado. A cobertura lê `tipo_dia` e `cobertura_parcial` da grade ou da ata. O Resolver lê a tranca pelo par colaborador e dia. São entradas independentes. [juizes.py:482](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/chamados/juizes.py:482) · [juizes.py:1044](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/chamados/juizes.py:1044) · [juizes.py:1136](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/chamados/juizes.py:1136)
- **`ponto/services/cartorio.py`** preserva a relavra recortada pelo abono da grade, os campos da parcial na impressão e na ata, e o uso de `esta_desligado(c)` nos dois portões de cobrança. A ata alimenta `dia_sem_trabalho` durante o julgamento. A guarda de desligamento lê `c.situacao`, independentemente da ata. [cartorio.py:475](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:475) · [cartorio.py:785](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:785) · [cartorio.py:1216](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1216) · [cartorio.py:1511](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1511) · [cartorio.py:1817](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1817) · [cartorio.py:1883](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1883) · [desligamento.py:34](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/colaboradores/services/desligamento.py:34)

**Checagens.** Passaram 54 testes distintos em memória: 35 da catraca, 4 de relavra e 15 casos puros ou estruturais. O Ruff passou em todo `app/` com o `ruff.toml` da raiz, e `git diff --check` passou. A edição ficou no arquivo do conflito. [Catraca:28](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:28) · [Relavra:149](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_relavra_abono_parcial.py:149) · [Cobertura:94](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_cobparc_marco_no_periodo.py:94) · [Selo do cartório:150](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:150) · [Selo da grade:42](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_aus_celula_pelo_juiz.py:42) · [ruff.toml:4](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ruff.toml:4) [nao verificado]

**Pendente.** A suíte Django, incluindo os demais casos de madrugada, grade e integração com ORM, ficou sem execução. O ambiente não importa `django.test` e o escopo veda acesso ao banco. [requirements.txt:13](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/requirements.txt:13) · [config/settings_test.py:4](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/config/settings_test.py:4) · [nao verificado] [nao verificado]

C23-ABONO: resolvido=1 conflitos=0 testes_rodados=54

## 03/12 20:45 · sessao cabecf872d59 · RAZAO-DA-SOBRA · leitura · origem=Code

O laudo confirma a divergência do **contador de turnos abertos**. A consequência no export é mais estreita: esse contador pode barrar o **carimbo de aprovação**. A retenção de um colaborador no **TXT** vem do veredito da célula. Trocar apenas `FechamentoMensal.turnos_abertos` pode liberar aprovações, mas, pelo fluxo do código, libera **zero dias e zero colaboradores da retenção do TXT**. O tamanho da mudança nas aprovações está [nao verificado]. `app/ponto/services/fechamento.py:1126`, `app/folha/export.py:941`, `app/folha/export.py:1086`, `app/folha/export.py:1438`, `app/folha/views.py:223`, `app/folha/views.py:252`, `app/folha/views.py:276`.

## (a) e (b) Censo e efeito

A unidade de contagem é o ponto de leitura. Agrupei as referências repetidas dentro de um mesmo template ou ramo e contei à parte o HTML e o CSV quando têm leituras próprias. A soma é **24 pontos no fluxo da aplicação + 15 em ferramentas de diagnóstico**. `dinheiro` significa que **esse campo** fornece valor pago ou conteúdo de linha do TXT. Até quando o objeto também contém rubricas, o contador é usado para trava, aviso, contagem, score, transporte ou auditoria. A cadeia de emissão usa `status == 'entra'` e os eventos de folha. `app/folha/export.py:819`, `app/folha/export.py:831`, `app/folha/export.py:941`, `app/folha/export.py:1086`, `app/folha/export.py:1438`.

| Pontos | Leitor e uso do campo | Competência guardada |
|---:|---|---|
| 1 | **Fechamento** lê `resultado.turnos_abertos` para formar o contador. O motor conta `resultado.periodos` com `turno_aberto`. `app/ponto/motor_calculo_v2.py:373`, `app/ponto/services/fechamento.py:1126` | A guarda pula a derivação para a empresa protegida e entrega o gravado na leitura. `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:721` |
| 2 | **Chamadas de compatibilidade** no fechamento e em `classificar_export` passam o contador a `motivos_retencao_espelho`. A função ignora esse argumento e julga pela célula. `app/ponto/services/fechamento.py:1189`, `app/folha/export.py:1086`, `app/folha/export.py:1438` | O export pode ler o gravado de uma guardada e consultar a célula. A chamada do fechamento fica depois da guarda. `app/folha/export.py:889`, `app/folha/export.py:1443`, `app/ponto/services/fechamento.py:659` |
| 1 | **Persistência do fechamento** copia o contador no `update()` de linha já aprovada. A linha aberta é salva pelo `save()` do mesmo escritor. `app/ponto/services/fechamento.py:1244`, `app/ponto/services/fechamento.py:1276` | A escrita do contador é barrada para a empresa protegida. `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:721`, `app/ponto/services/fechamento.py:971` |
| 2 | **Transporte do fechamento** inclui o campo tanto na cópia destacada quanto na projeção em dicionário. `app/ponto/services/fechamento.py:1880`, `app/ponto/services/fechamento.py:1889`, `app/ponto/management/commands/aplicar_09_corte_b.py:71` | Ambos podem devolver o valor gravado pela saída da guarda. `app/ponto/services/fechamento.py:668` |
| 4 | **Lista de fechamento** forma `r.turnos`; a view conta colaboradores em `n_turno_aberto`; o template da página mostra a pílula; o template da linha usa o valor para filtro, célula e badge. `app/ponto/services/fechamento_lista.py:114`, `app/ponto/views.py:1242`, `app/templates/ponto/fechamento.html:62`, `app/templates/ponto/fechamento.html:111`, `app/templates/ponto/_fech_linha.html:2`, `app/templates/ponto/_fech_linha.html:47`, `app/templates/ponto/_fech_linha.html:63` | Exibem o gravado do mês selecionado, inclusive quando guardado. `app/ponto/views.py:1166` |
| 1 | **Painel individual** mostra estado, contagem e aviso e desabilita o botão de aprovar pelo contador. `app/templates/ponto/partials/painel_fechamento.html:10`, `app/templates/ponto/partials/painel_fechamento.html:40`, `app/templates/ponto/partials/painel_fechamento.html:83`, `app/templates/ponto/partials/painel_fechamento.html:102` | Usa `fechamento_lido` e recebe o gravado na guardada. `app/ponto/views.py:1025`, `app/ponto/services/fechamento.py:1896` |
| 1 | **`classificar_export`** produz `travas_aprovacao += ('turno_aberto',)` quando o contador é positivo. É a decisão de aprovação usada pela lista, pelo lote, pela aprovação individual e pelo carimbo automático ao gerar o TXT. `app/folha/export.py:938`, `app/ponto/services/fechamento_lista.py:106`, `app/ponto/views.py:1202`, `app/ponto/views.py:1340`, `app/ponto/views.py:1540`, `app/folha/views.py:252` | O lote lê o gravado. A aprovação individual e o gerador usam a leitura que devolve o gravado na guardada. `app/ponto/views.py:1322`, `app/ponto/views.py:1512`, `app/folha/views.py:215`, `app/ponto/services/fechamento.py:659` |
| 1 | **Dashboard do supervisor** mostra o badge do fechamento corrente. `app/core/views.py:426`, `app/templates/core/dashboard_supervisor.html:115` | Lê o gravado da janela corrente de cada empresa. `app/ponto/janelas.py:92` |
| 3 | **Inteligência** soma o contador no painel, devolve a coluna no detalhamento de inconsistências e filtra, ordena e devolve a coluna no detalhamento de turnos abertos. `app/inteligencia/views.py:117`, `app/inteligencia/views.py:365`, `app/inteligencia/views.py:373` | Lê o gravado da janela corrente de cada empresa. `app/ponto/janelas.py:92` |
| 1 | **Score de escala** desconta cinco pontos por turno aberto e grava o score. `app/inteligencia/management/commands/calcular_scores.py:30`, `app/inteligencia/management/commands/calcular_scores.py:95`, `app/inteligencia/management/commands/calcular_scores.py:104` | Usa `fechamento_lido` na janela corrente, com leitura do gravado se guardada. A escrita é em `ScoreColaborador`. `app/inteligencia/management/commands/calcular_scores.py:72`, `app/inteligencia/management/commands/calcular_scores.py:88`, `app/ponto/services/fechamento.py:1896` |
| 4 | **Relatórios** mostram a coluna de turnos abertos em Horas do Mês e em Inconsistências, cada qual em HTML e CSV. `app/relatorios/views.py:99`, `app/templates/relatorios/horas_mes.html:70`, `app/relatorios/views.py:164`, `app/templates/relatorios/inconsistencias.html:43` | Leem o gravado do mês selecionado. `app/relatorios/views.py:72`, `app/relatorios/views.py:143` |
| 1 | **Cartão pela célula** copia o contador no mapa de totais. `folha_manda` descarta essa chave antes de aplicar os totais. A comparação por rubrica também lê o mapa, mas compara outras chaves. `app/relatorios/cartao_pela_celula.py:112`, `app/relatorios/cartao_pela_celula.py:254`, `app/relatorios/cartao_pela_celula.py:266`, `app/relatorios/cartao_pela_celula.py:354` | Pode ler o gravado da guardada pelo fechamento lido ou diretamente no comparador. `app/relatorios/cartao_pela_celula.py:69`, `app/relatorios/cartao_pela_celula.py:250`, `app/ponto/services/fechamento.py:1896` |
| 2 | **REGEN-EM-EXPORTADA** inclui o campo no hash e nos valores de antes/depois da trilha. Uma mudança só no contador pode aparecer como campo alterado na auditoria. `app/ponto/portas/regen_exportada.py:56`, `app/ponto/portas/regen_exportada.py:62`, `app/ponto/portas/regen_exportada.py:77`, `app/ponto/portas/regen_exportada.py:194` | Lê o registro protegido. A derivação que poderia alterar o contador passa pela guarda do fechamento. `app/ponto/portas/regen_exportada.py:121`, `app/ponto/portas/regen_exportada.py:194`, `app/ponto/services/fechamento.py:640` |

**15 leituras de diagnóstico.** Todas tratam esse campo como contagem de acompanhamento, comparação ou trilha. Comandos parametrizáveis podem ler o gravado da guardada quando ela está no escopo. Na comparação que usa `somente_leitura`, a guardada devolve o próprio gravado. `app/ponto/services/fechamento.py:659`.

- **6** — `simular_folha` lista o contador dos retidos, `e6_piso_autopsia` o imprime, `aplicar_09_corte_b`, `aplicar_09_he_intra` e `celula_veredito_velho` o fotografam, e `diff_reclassificar_partido` o compara. `app/folha/management/commands/simular_folha.py:58`, `app/folha/management/commands/simular_folha.py:84`, `app/ponto/management/commands/e6_piso_autopsia.py:125`, `app/ponto/management/commands/aplicar_09_corte_b.py:204`, `app/ponto/management/commands/aplicar_09_he_intra.py:125`, `app/ponto/management/commands/celula_veredito_velho.py:91`, `app/ponto/management/commands/celula_veredito_velho.py:104`, `app/ponto/management/commands/diff_reclassificar_partido.py:90`, `app/ponto/management/commands/diff_reclassificar_partido.py:178`.
- **5** — `recalcular_fechamento` inclui o campo na foto, três DIFFs incluem a chave pelo `CAMPOS` canônico, e a Pauta pago × devido compara essa mesma chave no pacote da exportada. O efeito do contador na Pauta é marcar diferença entre campos. `app/ponto/management/commands/recalcular_fechamento.py:54`, `app/ponto/management/commands/recalcular_fechamento.py:67`, `app/ponto/management/commands/diff_col900.py:45`, `app/ponto/management/commands/diff_janela_he_total.py:101`, `app/ponto/management/commands/diff_passivo_s84.py:50`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:139`.
- **4** — `r5_idempotencia_frota` inclui o campo na impressão digital do fechamento na competência configurada. `diff_o118_col221` e os dois snapshots de relavratura leem **10/2026**, que está fora da tabela da guarda deste HEAD. `bin/r5_idempotencia_frota.py:71`, `bin/diff_o118_col221.py:15`, `bin/diff_o118_col221.py:23`, `bin/snapshot_o263_comp10.py:40`, `bin/snapshot_o263_comp10.py:54`, `bin/snapshot_relavratura_10_2026.py:25`, `bin/snapshot_relavratura_10_2026.py:29`, `app/ponto/services/fechamento.py:37`.

**Quem decide no export.** `classificar_export` retém a pessoa como `furo_espelho` quando `motivos_retencao_celula` retorna motivos. A célula pode continuar retendo um dia cujo turno desapareça do contador, por exemplo por outro protesto ou por falta de célula julgada. Há também uma trava do **arquivo inteiro** na porta de exportação: divergência da contagem entre tela e PDF entra nas falhas da medição. Esse comparador já recebe os dois resumos que chamam o juiz da sobra. `app/folha/export.py:1086`, `app/folha/export.py:1336`, `app/folha/export.py:1403`, `app/folha/export.py:1430`, `app/folha/porta_export.py:483`, `app/folha/porta_export.py:503`, `app/folha/porta_export.py:702`, `app/folha/porta_export.py:826`, `app/ponto/services/espelho.py:602`, `app/relatorios/pdf_espelho.py:551`.

## (c) Sítio-fonte

**Um sítio de decisão, `recalcular_fechamento_mes`, na atribuição de `turnos_abertos`.** Contar os períodos que `dia_aberto_descontada_a_sobra` devolve, com as sobras vinculadas à batida, faz a leitura em memória e a persistência saírem da mesma conta. Para esse desenho, são **dois pontos de integração** se for extraída a alimentação já usada pelo espelho: a preparação reutilizável das sobras e a atribuição do fechamento. A alimentação precisa ser acessível sem chamar `espelho_do_colab` inteiro, pois ele volta ao fechamento por `folha_manda`. O gravado da empresa guardada sai antes da atribuição. `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/services/espelho.py:595`, `app/ponto/services/espelho.py:1346`, `app/relatorios/cartao_pela_celula.py:73`, `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1231`.

**Juiz em cada leitor: 14 pontos efetivos**, contando a trava de aprovação e os leitores operacionais que usam o número antigo para lista, badge, filtro, relatório ou score. A conta exclui transporte do gravado, diagnóstico, descarte e argumentos ignorados. Se o objetivo for **só a trava de aprovação**, um ponto basta, `app/folha/export.py:941`; os demais consumidores continuam com o contador antigo. Para alinhar a publicação, o fechamento deve receber as sobras já vinculadas e declarar o universo: hoje o contador mensal conta `periodos`, enquanto o espelho também recebe `periodos_ft`. `app/folha/export.py:941`, `app/folha/export.py:1438`, `app/ponto/motor_calculo_v2.py:373`, `app/ponto/services/espelho.py:445`, `app/ponto/services/espelho.py:683`.

## (d) Comando para a SOMBRA

```bash
docker run --rm -i --read-only --network saas-hasner_default \
  --env-file "${SOMBRA_ENV:?informe o arquivo de ambiente usado pela sombra}" \
  -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
  -e 'PGOPTIONS=-c default_transaction_read_only=on' \
  -v /home/ronald/wt-codex-razao-da-sobra-181451/app:/app:ro \
  -w /app --entrypoint python saas-hasner-core:latest -B - <<'PY'
from collections import Counter
from unittest.mock import patch

import django
from django.conf import settings

settings.LOGGING_CONFIG = None
django.setup()

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from colaboradores.models import Empresa
from folha.export import (
    TRAVAS_FORA_DO_CARIMBO_DO_TXT, classificar_export, motivos_retencao_celula,
)
from ponto.janelas import janela_atual
from ponto.juiz_dia_aberto import dia_aberto_descontada_a_sobra
from ponto.models import FechamentoMensal
from ponto.services import fechamento
from ponto.services.espelho import espelho_do_colab
from ponto.turnos import dia_das_batidas

if not settings.HASNER_SOMBRA or connection.settings_dict["HOST"] != "sombra_db":
    raise SystemExit("Conexão fora da sombra")

agora = timezone.now()
hoje = timezone.localtime(agora).date()
total = Counter()
apurar = fechamento.apurar_por_fatia

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database(), current_setting('transaction_read_only')")
        if cursor.fetchone() != ("sombra", "on"):
            raise SystemExit("Banco ou modo de transação incorreto")

    with schema_context("juliani"):
        for empresa in Empresa.objects.filter(ativa=True).order_by("pk"):
            ini, fim = janela_atual(hoje, empresa)
            mes, ano = fim.month, fim.year
            # Janela aberta para a sonda inclui aprovação parcial.
            marcos = fechamento.marcos_da_competencia(empresa.pk, mes, ano)
            if any(marcos[chave] for chave in ("exportada", "trancada", "paga")):
                continue

            periodos_abertos = {}

            def observar(colab, *args, **kwargs):
                apuracao = apurar(colab, *args, **kwargs)
                periodos_abertos[colab.pk] = [
                    p for p in apuracao.resultado.periodos if p.turno_aberto
                ]
                return apuracao

            with patch.object(fechamento, "apurar_por_fatia", observar):
                fechs = list(fechamento.recalcular_fechamento_mes(
                    mes, ano, empresa_id=empresa.pk, somente_leitura=True,
                    retornar_objeto=True,
                ).values())

            colabs = {f.colaborador_id: f.colaborador for f in fechs}
            abertos_gravados = set(FechamentoMensal.objects.filter(
                colaborador__empresa=empresa, mes=mes, ano=ano, status="aberto",
            ).values_list("colaborador_id", flat=True))

            def foto():
                itens = classificar_export(empresa, mes, ano, fechamentos=fechs)
                trava = {i["colaborador_id"] for i in itens
                         if "turno_aberto" in i["travas_aprovacao"]}
                carimbo = {i["colaborador_id"] for i in itens
                           if i["status"] == "entra"
                           and i["colaborador_id"] in abertos_gravados
                           and not (set(i["travas_aprovacao"])
                                    - set(TRAVAS_FORA_DO_CARIMBO_DO_TXT))}
                retidos = {i["colaborador_id"] for i in itens
                           if i["status"] == "fora" and i["motivo"] == "furo_espelho"}
                dias = {(cid, d["data"]) for cid in retidos
                        for d in motivos_retencao_celula(
                            colabs[cid], ini, fim, hoje=hoje, com_dias=True,
                        )[1]}
                return trava, carimbo, retidos, dias

            trava_antes, carimbo_antes, txt_antes, dias_txt_antes = foto()
            dias_sem_aberto = set()
            periodos_sem_dia = 0

            for f in fechs:
                brutos = periodos_abertos[f.colaborador_id]
                if len(brutos) != f.turnos_abertos:
                    raise SystemExit("Contador bruto divergiu do fechamento lido")
                if not brutos:
                    continue

                esp = espelho_do_colab(f.colaborador, hoje, ini, fim, agora=agora)
                elegiveis = dia_aberto_descontada_a_sobra(
                    brutos, (s for d in esp["dias"] for s in d["sobras_da_linha"]),
                )
                f.turnos_abertos = len(elegiveis)

                dia_por_pk = dia_das_batidas(f.colaborador, esp["data_ini"], esp["data_fim"])
                dia_por_instante = {}
                for batida in esp["batidas"]:
                    dia_por_instante.setdefault(batida.timestamp, dia_por_pk.get(batida.pk))
                dias_brutos = {dia_por_instante.get(p.entrada) for p in brutos}
                dias_elegiveis = {dia_por_instante.get(p.entrada) for p in elegiveis}
                periodos_sem_dia += sum(
                    dia_por_instante.get(p.entrada) is None for p in brutos
                )
                dias_sem_aberto.update(
                    (f.colaborador_id, d) for d in dias_brutos - dias_elegiveis
                    if d is not None and ini <= d <= fim
                )

            trava_depois, carimbo_depois, txt_depois, dias_txt_depois = foto()
            contagem = Counter(
                empresas_medidas=1,
                dia_colab_sem_turno_aberto=len(dias_sem_aberto),
                colabs_sem_trava_turno=len(trava_antes - trava_depois),
                colabs_liberados_para_carimbo=len(carimbo_depois - carimbo_antes),
                dia_colab_liberados_da_retencao_txt=len(dias_txt_antes - dias_txt_depois),
                colabs_liberados_da_retencao_txt=len(txt_antes - txt_depois),
                periodos_brutos_sem_dia_mapeado=periodos_sem_dia,
            )
            total.update(contagem)
            print(empresa.pk, f"{mes:02d}/{ano}", dict(contagem))

print("TOTAL", dict(total))
PY
```

IMPACTO-RETENCAO: leitores=39 dinheiro=0 so_retencao=39 | fonte: app/ponto/services/fechamento.py:1126

## 03/12 20:41 · sessao 77c18066ec8b · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

A c4 tem três curas na cópia de trabalho. A entrega ficou sem commit porque o brief também proíbe `git commit` e `.git` está em modo somente leitura. [nao verificado]

1. **Templates.** O `rg -n` em `templates/` encontrou seis ocorrências de `request.GET.voltar` ou `request.GET.next` na c3, em quatro arquivos. Fechamento e Folha usavam o valor no `href`, inclusive com `javascript:void(0)`. Ausências e Vínculos liam o valor para decidir se exibiam o botão. Os quatro agora usam `{% voltar %}` para resolver o destino. A Folha continua enviando `voltar=/folha/` ao Fechamento. O selo ficou vermelho na c3, passou na c4 e voltou a falhar ao restaurar, um por vez, os quatro leitores antigos. [Fechamento:6](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/ponto/fechamento.html:6) · [Folha:5](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/folha/index.html:5) · [Folha:35](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/folha/index.html:35) · [Ausências:32](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/ponto/ausencias.html:32) · [Vínculos:22](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/colaboradores/vincular.html:22) · [Selo:172](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_selo_volta_ao_contexto.py:172) [nao verificado]
2. **Comunicados.** Ciência, confirmação, console e salvamento do sininho usam `destino_volta`. Os testes cobrem `javascript:void(0)`, `//externo.invalid/rota/`, o marcador legado `chamados` e um destino local com filtros e âncora. Na c3, a regra paralela descartava uma URL absoluta do próprio host e o console repassava os candidatos crus. Os três testes ficaram vermelhos na c3. Na c4, falharam com os mutantes que devolveram `next` cru na ciência ou na confirmação, repassaram `voltar` cru ao formulário ou recolocaram `voltar` cru na query do sininho. Os outros leitores são os formulários de Ciência e do Console. [Views:43](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:43) · [Views:62](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:62) · [Views:94](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:94) · [Views:222](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:222) · [Ciência:10](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/comunicados/ciencia.html:10) · [Console:17](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/comunicados/console.html:17) · [Testes:19](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_volta_comunicados.py:19) [nao verificado]
3. **Terminologia.** As duas docstrings agora dizem “padrão” e o teste termina em `_no_padrao`. Os templates que passam o argumento público `fallback=` continuam usando essa assinatura. [respostas.py:58](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/respostas.py:58) · [nav_extras.py:11](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/templatetags/nav_extras.py:11) · [nav_extras.py:39](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/templatetags/nav_extras.py:39) · [Teste renomeado:99](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_volta_ao_contexto.py:99) [nao verificado]

**Verificação local.** Passaram dois testes do selo no `unittest` e três testes de Comunicados em execução isolada com adaptadores de teste. O Ruff 0.17.4 disponível localmente passou nos seis arquivos Python tocados com o `ruff.toml` da raiz. O ambiente carece de `django.test` e `django.conf`. A execução integral dos testes de volta, o censo de rotas pelo Django e o smoke do sininho ficaram [nao verificado]. A certificação fica com o Code e o Opus. [Selo:172](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_selo_volta_ao_contexto.py:172) · [Testes de Comunicados:5](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_volta_comunicados.py:5) · [ruff.toml:4](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/ruff.toml:4) [nao verificado]

C4-TELA: commit=sem_commit curas=3 testes_rodados=5 [nao verificado]

## 03/12 20:37 · sessao 1dd5ccc6c0a5 · ESCALA-NAO-DESCREVE · leitura · origem=Code

**Os sete caídos são OBRA.** Rodei os seis testes estáticos isoladamente, com os arquivos de cada revisão em memória. Todos passaram na base `6df340d414d699f4266f81defb8aa9669fff7614` e reproduziram as falhas no HEAD `2834a9100`. Para o mutante, executei a montagem real nas duas revisões. O alvo encaixou na base e a montagem falhou no HEAD. O cenário completo da troca à meia-noite ficou [nao verificado]. [app/colaboradores/tests/test_feriado_matriz_p1.py:80](/home/ronald/wt-codex-escala-nao-descreve-144940/app/colaboradores/tests/test_feriado_matriz_p1.py:80)

1. **`test_MUTANTE_editar_perde_o_dia_morre` — OBRA.** A obra passou a calcular `hoje` em `editar_dia` e a despachá-lo como `hoje=hoje`. O mutante ainda procura o trecho literal com `hoje=timezone.localdate(agora)` e falha na montagem. **Cura:** atualizar a âncora para `hoje=hoje` e manter a substituição por `hoje=timezone.localdate()` no despacho, preservando a exigência de que o cenário mate o mutante. [app/ponto/portas/celula.py:666](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/portas/celula.py:666) [app/ponto/portas/celula.py:698](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/portas/celula.py:698) [app/colaboradores/tests/test_feriado_matriz_p1.py:67](/home/ronald/wt-codex-escala-nao-descreve-144940/app/colaboradores/tests/test_feriado_matriz_p1.py:67) [app/colaboradores/tests/test_feriado_matriz_p1.py:199](/home/ronald/wt-codex-escala-nao-descreve-144940/app/colaboradores/tests/test_feriado_matriz_p1.py:199) [nao verificado]

2. **`test_a_lista_so_encolhe` — OBRA.** A obra congelou o relógio em `test_bug136_plano_em_lote_relavra.py` e `test_torneira_folgas.py`. Os dois arquivos saíram do censo de relógio solto e ficaram na lista. **Cura:** remover as duas entradas de `testes_sem_relogio.txt`. [app/escala/tests/test_bug136_plano_em_lote_relavra.py:69](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/tests/test_bug136_plano_em_lote_relavra.py:69) [app/escala/tests/test_torneira_folgas.py:37](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/tests/test_torneira_folgas.py:37) [app/core/tests/testes_sem_relogio.txt:267](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/testes_sem_relogio.txt:267) [app/core/tests/testes_sem_relogio.txt:292](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/testes_sem_relogio.txt:292) [app/core/tests/test_selo_teste_sem_relogio.py:72](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_selo_teste_sem_relogio.py:72)

3. **`test_o_censo_e_a_lista_congelada_nos_dois_sentidos` — OBRA.** `_vinculos_do_mes` reescreve em SQL os limites da vigência. O selo exige zero cópias. **Cura:** estender `q_vinculo_cobre_a_data` para aceitar o fim da janela e usá-la na view, preservando o `QuerySet` e `COPIAS` vazio. [app/escala/views_plano_folgas.py:61](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/views_plano_folgas.py:61) [app/escala/alimentacao.py:219](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/alimentacao.py:219) [app/escala/tests/test_contract_juiz_escala.py:354](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/tests/test_contract_juiz_escala.py:354)

4. **`test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` — OBRA.** A documentação de `calcular_devido` deslocou em duas linhas os sítios B1 de `_so_a_data` e `recalcular_fechamento_mes`. **Cura:** registrar no mesmo commit as duas entradas de `LINHAS_REGISTRADAS`: `[1716]` e `[762, 764, 770, 790, 861, 900, 946, 958]`, respectivamente. [app/ponto/services/fechamento.py:550](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/services/fechamento.py:550) [app/ponto/services/fechamento.py:1716](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/services/fechamento.py:1716) [app/core/tests/test_medida_turno_do_par.py:333](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:333) [app/core/tests/test_medida_turno_do_par.py:566](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:566) [nao verificado]

5. **`test_a_classificar_publicado_sem_entrar_como_criterio_amplo` — OBRA.** `localdate(agora)` acrescentou `plano_folgas_aplicar` e `plano_folgas_toggle` ao censo `B2_menos_B1`. **Cura:** registrar os dois nomes em `CLASSIFICAR['B2_menos_B1']` no mesmo commit, mantendo os critérios e os contadores. [app/escala/views_plano_folgas.py:166](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/views_plano_folgas.py:166) [app/escala/views_plano_folgas.py:238](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/views_plano_folgas.py:238) [app/core/tests/test_medida_turno_do_par.py:364](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:364) [app/core/tests/test_medida_turno_do_par.py:572](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:572) [nao verificado]

6. **`test_MORDE_nenhuma_escrita_de_celula_fora_da_porta` — OBRA.** A prévia instancia `CelulaDia(...)` em memória, e o censo conta o próprio construtor como operação `nova`. **Cura:** passar a `minutos_previstos_do_dia` um `SimpleNamespace` com `escala_geradora_id=ec.pk`, `trabalha` e `dna`. A allowlist fica vazia. [app/escala/folgas.py:766](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/folgas.py:766) [app/core/censo_escritas.py:536](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/censo_escritas.py:536) [app/escala/alimentacao.py:269](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/alimentacao.py:269) [app/escala/utils.py:2314](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/utils.py:2314) [app/ponto/tests/test_chokepoint_celula_gate.py:22](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/tests/test_chokepoint_celula_gate.py:22)

7. **`test_d2_ato_de_linha_do_tempo_declara_que_substitui` — OBRA.** `_relavrar_folgas_corrigidas` acrescenta o 14º chamador de `regenerar_futuras_do_cadastro`. O teste isolado passou com 13 na base e caiu com `14 != 13` no HEAD. **Cura:** declarar `substitui_dono=False` no novo chamador e registrá-lo nominalmente no D2 como evento de atributo, atualizando a igualdade exata para 14 e preservando a checagem dos atos de linha do tempo. [app/escala/folgas.py:447](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/folgas.py:447) [app/ponto/services/cadastro_futuro.py:28](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/services/cadastro_futuro.py:28) [app/ponto/tests/test_cadastro_futuro_c5b.py:148](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/tests/test_cadastro_futuro_c5b.py:148) [app/ponto/tests/test_cadastro_futuro_c5b.py:171](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/tests/test_cadastro_futuro_c5b.py:171) [nao verificado]

TRI-C3: obra=7 base=0 flake=0 | cura: âncora P1, lista do relógio, vigência canônica, linhas B1, CLASSIFICAR, prévia sem ORM, registro D2

## 03/12 20:33 · sessao 94e0baf8195a · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

Os sete pares são **OBRA_PELA_LEI** no campo `minutos_abonados` da grade. São seis reduções a zero e um aumento de 0 para 185 minutos, no colab 288. `dias.txt:16`, `dias.txt:17`, `dias.txt:22`, `dias.txt:23`, `dias.txt:31`, `dias.txt:41`, `dias.txt:42` · [app/escala/utils.py:1299](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:1299) · [app/escala/utils.py:2161](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2161) [nao verificado]

### Lei escrita

- **JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO** manda pagar, mediante justificativa aprovada, o que falta para o trabalhado chegar ao previsto, contando inclusive os pares fechados anteriores. O teto da parcial na grade é o período cadastrado. O corte está em `d50207bfa:app/docs/CORTES.md:558` e na linha 563 da árvore do DIFF. [app/docs/CORTES.md:563](/home/ronald/wt-codex-abono-pouso-144436/app/docs/CORTES.md:563) · [app/docs/PROMPTS.md:3086](/home/ronald/wt-codex-abono-pouso-144436/app/docs/PROMPTS.md:3086)
- **ABONO-FECHA-0312-1025 (1)(b)** manda que a saída do recorte seja a de `realizado_dos_turnos`. O mesmo aval aprova o escopo C1–C6. C2 cobre expressamente a parcial paga com uma única entrada em aberto e zero realizado. **ABONO-AMPLIA-0312-2005** exige que cada mudança decorra da regra. [app/docs/PROMPTS.md:3411](/home/ronald/wt-codex-abono-pouso-144436/app/docs/PROMPTS.md:3411) · [app/escala/tests/test_abono_parcial_sem_par_fechado.py:53](/home/ronald/wt-codex-abono-pouso-144436/app/escala/tests/test_abono_parcial_sem_par_fechado.py:53) · [app/docs/PROMPTS.md:3442](/home/ronald/codex_ws/d47924c9c9310f71ab16ab797856f4c8e34012d4/app/docs/PROMPTS.md:3442)

### De onde saem os minutos

Nos sete registros, `saida_real=null`. A entrada solta deixa o turno aberto. `realizado_dos_turnos` ainda pode entregar em `bordas` a saída do último par fechado que contou. Com apenas uma entrada, o realizado é zero e a lista de bordas fica vazia. A grade pede essa lista quando há parcial paga com período e, se houver trabalho contado, recorta pelo primeiro e pelo último timestamp entregues. [app/ponto/turnos.py:609](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:609) · [app/ponto/turnos.py:737](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:737) · [app/ponto/turnos.py:778](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:778) · [app/escala/utils.py:2126](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2126) · [app/escala/utils.py:2145](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2145) [nao verificado]

O antes rotulava a parcial como `ausencia` e, por esse rótulo, `dia_pago.py` abonava `previsto − min(realizado, previsto)`. Essa conta reproduz os seis valores positivos do anexo e dispensa qualquer saída posicional ou fabricada. Na obra, a parcial sem período gera zero no campo de abono da grade. O crédito por minutos declarados tem caminho próprio. A parcial de efeito `desconta` fica fora do universo pago. `dia_pago.py` lê o valor explícito da grade e reserva a conta do saldo para ausência integral. [app/escala/utils.py antes:1262](/home/ronald/codex_ws/d47924c9c9310f71ab16ab797856f4c8e34012d4/app/escala/utils.py:1262) · [app/ponto/services/dia_pago.py antes:428](/home/ronald/codex_ws/d47924c9c9310f71ab16ab797856f4c8e34012d4/app/ponto/services/dia_pago.py:428) · [app/escala/utils.py:1259](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:1259) · [app/escala/utils.py:1299](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:1299) · [app/ponto/services/credito_parcial.py:35](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/credito_parcial.py:35) · [app/ponto/services/credito_parcial.py:41](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/credito_parcial.py:41) · [app/ponto/services/dia_pago.py:431](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/dia_pago.py:431)

### Veredito por dia

| Colab e data | Saída que o realizado conta | Antes → obra, em minutos | Veredito e prova |
|---|---|---|---|
| 349 · 2026-10-07 | S **12:59:18.183** do par fechado. E 13:53 fica aberta. | **440 − 357 = 83 → 0**. A parcial tem efeito `desconta`. | **OBRA_PELA_LEI** `app/docs/CORTES.md:350` · `dias.txt:16` |
| 354 · 2026-10-19 | Nenhuma. Só E 14:16. | **480 − 0 = 480 → 0**. Declaração sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:17` |
| 905 · 2026-10-16 | Nenhuma. Só E 13:00. | **660 − 0 = 660 → 0**. Atestado do dia sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:22` |
| 42 · 2026-10-22 | S **11:00:14.660** do par fechado. As batidas de 12:12 e 13:29 são entradas. | **528 − 221 = 307 → 0**. Declaração sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:23` |
| 288 · 2026-10-30 | Nenhuma. Só E 18:22. | **0 → 185**. Com zero realizado, o atestado **18:56–22:01** cabe inteiro no trecho previsto **17:00–23:00**. São 185 minutos, abaixo do saldo de 660. O anexo mostra `antes_chave=false`. A linha de grade consumida pelo antes está [nao verificado]. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3411` · `app/docs/CORTES.md:563` · `app/escala/utils.py:2145` · `dias.txt:31` |
| 892 · 2026-11-09 | S **12:02:29.876** do par fechado. E 12:59 fica aberta. | **660 − 317 = 343 → 0**. A parcial tem efeito `desconta`. | **OBRA_PELA_LEI** `app/docs/CORTES.md:350` · `dias.txt:41` |
| 936 · 2026-11-04 | Última S contada **13:19:04.273**. E 19:00 fica aberta. | **720 − 244 = 476 → 0**. Declaração sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:42` |

DIA-C21: obra_pela_lei=7 antes_pela_lei=0 lei_nova=0 | prova: app/docs/PROMPTS.md:3411

## 03/12 20:24 · sessao 75d5326404de · ABONO-X-SAIDA-ANTECIPADA · sonda · origem=Code

### 1. Stdout raspado fornecido

A transcrição abaixo vai das duas linhas `sonda_leitura` até `ADJUDICA-C19`. A reexecução ficou pendente. O arquivo executável `sonda.py` não foi localizado nas cópias disponíveis [nao verificado], e o wrapper grava um arquivo de credenciais e cria uma cópia temporária da sonda. [bin/sonda_leitura.sh:126](/home/ronald/wt-codex-abono-pouso-144436/bin/sonda_leitura.sh:126) · [bin/sonda_leitura.sh:216](/home/ronald/wt-codex-abono-pouso-144436/bin/sonda_leitura.sh:216) [nao verificado]

```text
sonda_leitura: sonda.py [26b6c19d2d6704ff] no cpuset 4-7, lendo sombra como leitor (LEITURA)
sonda_leitura: arvore=/home/ronald/wt-codex-abono-pouso-144436/app (copia), banco segue sombra como leitor [nao verificado]

EVIDENCIA classe=A colab=42 data=2026-10-01 fonte=dias.txt:2 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4673,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:27:17.458365-03:00","periodo":{"data_inicio":"2026-10-01","hora_inicio":"13:00:00","data_fim":"2026-10-01","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[780,1020],"minutos_declarados":240}],"parciais_atribuidas":[4673],"ausencia_id_grade":4673,"cobertura_parcial":true,"ata":{"ausencia_id":4673,"minutos_abonados":217,"chave_abono":true,"julgada_em":"2026-12-03T15:07:08.284473-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-01T07:00:00-03:00","2026-10-01T11:00:00-03:00"],["2026-10-01T12:12:00-03:00","2026-10-01T17:00:00-03:00"]]},"batidas":[["E","2026-10-01T06:59:33.876000-03:00",false],["S","2026-10-01T11:00:18.164000-03:00",false],["E","2026-10-01T12:12:03.831000-03:00",false],["S","2026-10-01T13:22:50.766000-03:00",false]],"tipo_dia":"trabalho","realizado_min":311,"turno_aberto":false,"saida_real":"2026-10-01T13:22:50.766000-03:00","saida_antecipada_min":217.15,"saldo_jornada_min":217,"abono_grade_min":217,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=42 data=2026-10-01 antes_min=0.00 obra_min=217.00 devido_min=217.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-08 fonte=dias.txt:3 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4803,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:10:03.857761-03:00","periodo":{"data_inicio":"2026-10-08","hora_inicio":null,"data_fim":"2026-10-08","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4816,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:26:23.526958-03:00","periodo":{"data_inicio":"2026-10-09","hora_inicio":"13:30:00","data_fim":"2026-10-09","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[810,1020],"minutos_declarados":240}],"parciais_atribuidas":[],"ausencia_id_grade":4803,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-12T14:14:51.279306-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-08T07:00:00-03:00","2026-10-08T11:00:00-03:00"],["2026-10-08T12:12:00-03:00","2026-10-08T17:00:00-03:00"]]},"batidas":[["E","2026-10-08T06:58:49.088000-03:00",false],["S","2026-10-08T11:00:41.646000-03:00",false],["E","2026-10-08T12:12:17.937000-03:00",false],["S","2026-10-08T12:58:16.353000-03:00",false]],"tipo_dia":"trabalho","realizado_min":288,"turno_aberto":false,"saida_real":"2026-10-08T12:58:16.353000-03:00","saida_antecipada_min":241.73,"saldo_jornada_min":240,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=42 data=2026-10-08 antes_min=240.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-09 fonte=dias.txt:4 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4803,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:10:03.857761-03:00","periodo":{"data_inicio":"2026-10-08","hora_inicio":null,"data_fim":"2026-10-08","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4816,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:26:23.526958-03:00","periodo":{"data_inicio":"2026-10-09","hora_inicio":"13:30:00","data_fim":"2026-10-09","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[810,1020],"minutos_declarados":240}],"parciais_atribuidas":[4816],"ausencia_id_grade":4816,"cobertura_parcial":true,"ata":{"ausencia_id":4816,"minutos_abonados":210.0,"chave_abono":true,"julgada_em":"2026-12-03T15:07:08.284473-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-09T07:00:00-03:00","2026-10-09T11:00:00-03:00"],["2026-10-09T12:12:00-03:00","2026-10-09T17:00:00-03:00"]]},"batidas":[["E","2026-10-09T06:59:46.649000-03:00",false],["S","2026-10-09T11:00:23.145000-03:00",false],["E","2026-10-09T12:12:30.860000-03:00",false],["S","2026-10-09T13:25:15.132000-03:00",false]],"tipo_dia":"trabalho","realizado_min":314,"turno_aberto":false,"saida_real":"2026-10-09T13:25:15.132000-03:00","saida_antecipada_min":214.75,"saldo_jornada_min":214,"abono_grade_min":210.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=42 data=2026-10-09 antes_min=0.00 obra_min=210.00 devido_min=210.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-15 fonte=dias.txt:5 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4867,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:35:58.310715-03:00","periodo":{"data_inicio":"2026-10-15","hora_inicio":null,"data_fim":"2026-10-15","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4883,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:50:30.646331-03:00","periodo":{"data_inicio":"2026-10-16","hora_inicio":null,"data_fim":"2026-10-16","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":0}],"parciais_atribuidas":[],"ausencia_id_grade":4867,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-12T14:14:50.230332-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-15T07:00:00-03:00","2026-10-15T11:00:00-03:00"],["2026-10-15T12:12:00-03:00","2026-10-15T17:00:00-03:00"]]},"batidas":[["E","2026-10-15T07:01:36.652000-03:00",false],["S","2026-10-15T11:00:13.530000-03:00",false],["E","2026-10-15T12:12:14.542000-03:00",false],["S","2026-10-15T13:27:36.425000-03:00",false]],"tipo_dia":"trabalho","realizado_min":314,"turno_aberto":false,"saida_real":"2026-10-15T13:27:36.425000-03:00","saida_antecipada_min":212.39,"saldo_jornada_min":214,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=42 data=2026-10-15 antes_min=214.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=205 data=2026-09-21 fonte=dias.txt:6 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4359,"tipo":"abon_hr","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-23T10:49:06.312929-03:00","periodo":{"data_inicio":"2026-09-21","hora_inicio":null,"data_fim":"2026-09-21","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":60}],"parciais_atribuidas":[],"ausencia_id_grade":4359,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","13:00"],["E","hfi","14:00"],["S","hf","15:20"]],"minutos_grade":440,"minutos_lavrados":440,"trechos_grade":[["2026-09-21T07:00:00-03:00","2026-09-21T13:00:00-03:00"],["2026-09-21T14:00:00-03:00","2026-09-21T15:20:00-03:00"]]},"batidas":[["E","2026-09-21T08:17:02.351000-03:00",false],["S","2026-09-21T13:02:33.773000-03:00",false],["E","2026-09-21T13:56:29.563000-03:00",false],["S","2026-09-21T15:20:16.531000-03:00",false]],"tipo_dia":"trabalho","realizado_min":369,"turno_aberto":false,"saida_real":"2026-09-21T15:20:16.531000-03:00","saida_antecipada_min":0.0,"saldo_jornada_min":71,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=205 data=2026-09-21 antes_min=71.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-09-28 fonte=dias.txt:7 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4548,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-23T13:16:17.414224-03:00","periodo":{"data_inicio":"2026-09-28","hora_inicio":null,"data_fim":"2026-09-28","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150}],"parciais_atribuidas":[],"ausencia_id_grade":4548,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-09-28T07:00:00-03:00","2026-09-28T12:00:00-03:00"],["2026-09-28T13:00:00-03:00","2026-09-28T16:00:00-03:00"]]},"batidas":[["E","2026-09-28T06:58:52.546000-03:00",false],["S","2026-09-28T12:01:24.601000-03:00",false],["E","2026-09-28T13:00:03.664000-03:00",false],["S","2026-09-28T14:31:45.245000-03:00",false]],"tipo_dia":"trabalho","realizado_min":394,"turno_aberto":false,"saida_real":"2026-09-28T14:31:45.245000-03:00","saida_antecipada_min":88.25,"saldo_jornada_min":86,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-09-28 antes_min=86.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-02 fonte=dias.txt:8 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4702,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-05T08:22:33.606747-03:00","periodo":{"data_inicio":"2026-10-02","hora_inicio":null,"data_fim":"2026-10-02","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":180}],"parciais_atribuidas":[],"ausencia_id_grade":4702,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-02T07:00:00-03:00","2026-10-02T12:00:00-03:00"],["2026-10-02T13:00:00-03:00","2026-10-02T16:00:00-03:00"]]},"batidas":[["E","2026-10-02T06:58:23.608000-03:00",false],["S","2026-10-02T12:00:10.309000-03:00",false],["E","2026-10-02T13:00:06.479000-03:00",false],["S","2026-10-02T13:59:39.432000-03:00",false]],"tipo_dia":"trabalho","realizado_min":361,"turno_aberto":false,"saida_real":"2026-10-02T13:59:39.432000-03:00","saida_antecipada_min":120.34,"saldo_jornada_min":119,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-10-02 antes_min=119.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-05 fonte=dias.txt:9 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4775,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-06T10:04:45.518564-03:00","periodo":{"data_inicio":"2026-10-05","hora_inicio":"14:30:00","data_fim":"2026-10-05","hora_fim":"16:00:00","data_fim_cadastro":null},"limites_min":[870,960],"minutos_declarados":180}],"parciais_atribuidas":[4775],"ausencia_id_grade":4775,"cobertura_parcial":true,"ata":{"ausencia_id":4775,"minutos_abonados":84,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-05T07:00:00-03:00","2026-10-05T12:00:00-03:00"],["2026-10-05T13:00:00-03:00","2026-10-05T16:00:00-03:00"]]},"batidas":[["E","2026-10-05T06:59:35.811000-03:00",false],["S","2026-10-05T12:00:09.289000-03:00",false],["E","2026-10-05T13:00:15.009486-03:00",false],["S","2026-10-05T14:35:14.918000-03:00",false]],"tipo_dia":"trabalho","realizado_min":396,"turno_aberto":false,"saida_real":"2026-10-05T14:35:14.918000-03:00","saida_antecipada_min":84.75,"saldo_jornada_min":84,"abono_grade_min":84,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=258 data=2026-10-05 antes_min=0.00 obra_min=84.00 devido_min=84.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-16 fonte=dias.txt:10 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4902,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:20:18.091451-03:00","periodo":{"data_inicio":"2026-10-16","hora_inicio":"15:00:00","data_fim":"2026-10-16","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[900,1020],"minutos_declarados":120}],"parciais_atribuidas":[4902],"ausencia_id_grade":4902,"cobertura_parcial":true,"ata":{"ausencia_id":4902,"minutos_abonados":60.0,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-16T07:00:00-03:00","2026-10-16T12:00:00-03:00"],["2026-10-16T13:00:00-03:00","2026-10-16T16:00:00-03:00"]]},"batidas":[["E","2026-10-16T06:59:52.503000-03:00",false],["S","2026-10-16T12:00:26.984000-03:00",false],["E","2026-10-16T13:00:01.151000-03:00",false],["S","2026-10-16T14:47:22.645000-03:00",false]],"tipo_dia":"trabalho","realizado_min":408,"turno_aberto":false,"saida_real":"2026-10-16T14:47:22.645000-03:00","saida_antecipada_min":72.62,"saldo_jornada_min":72,"abono_grade_min":60.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=258 data=2026-10-16 antes_min=0.00 obra_min=60.00 devido_min=60.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-19 fonte=dias.txt:11 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4910,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T14:09:00.803578-03:00","periodo":{"data_inicio":"2026-10-19","hora_inicio":null,"data_fim":"2026-10-19","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150}],"parciais_atribuidas":[],"ausencia_id_grade":4910,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-19T07:00:00-03:00","2026-10-19T12:00:00-03:00"],["2026-10-19T13:00:00-03:00","2026-10-19T16:00:00-03:00"]]},"batidas":[["E","2026-10-19T09:23:08.153000-03:00",false],["S","2026-10-19T12:00:58.549000-03:00",false],["E","2026-10-19T13:00:09.336000-03:00",false],["S","2026-10-19T16:00:12.616000-03:00",false]],"tipo_dia":"trabalho","realizado_min":337,"turno_aberto":false,"saida_real":"2026-10-19T16:00:12.616000-03:00","saida_antecipada_min":0.0,"saldo_jornada_min":143,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-10-19 antes_min=143.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=259 data=2026-09-30 fonte=dias.txt:12 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4603,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-12-03T10:15:30.187574-03:00","periodo":{"data_inicio":"2026-09-30","hora_inicio":"14:00:00","data_fim":"2026-09-30","hora_fim":"15:15:00","data_fim_cadastro":null},"limites_min":[840,915],"minutos_declarados":75}],"parciais_atribuidas":[4603],"ausencia_id_grade":4603,"cobertura_parcial":true,"ata":{"ausencia_id":4603,"minutos_abonados":75.0,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","14:00"],["S","hii","18:00"],["E","hfi","19:00"],["S","hf","22:00"]],"minutos_grade":420,"minutos_lavrados":420,"trechos_grade":[["2026-09-30T14:00:00-03:00","2026-09-30T18:00:00-03:00"],["2026-09-30T19:00:00-03:00","2026-09-30T22:00:00-03:00"]]},"batidas":[["E","2026-09-30T15:44:58.331000-03:00",false],["S","2026-09-30T18:03:33.786000-03:00",false],["E","2026-09-30T19:05:04.596000-03:00",false],["S","2026-09-30T21:57:16.690000-03:00",false]],"tipo_dia":"trabalho","realizado_min":311,"turno_aberto":false,"saida_real":"2026-09-30T21:57:16.690000-03:00","saida_antecipada_min":2.72,"saldo_jornada_min":109,"abono_grade_min":75.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=259 data=2026-09-30 antes_min=0.00 obra_min=75.00 devido_min=75.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=259 data=2026-10-14 fonte=dias.txt:13 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4859,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:27:36.658520-03:00","periodo":{"data_inicio":"2026-10-14","hora_inicio":null,"data_fim":"2026-10-14","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150},{"id":4884,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:18:52.579461-03:00","periodo":{"data_inicio":"2026-10-15","hora_inicio":null,"data_fim":"2026-10-15","hora_fim":null,"data_fim_cadastro":null},"limites_min

[truncado em 20000 de 77973 caracteres]

## 03/12 20:22 · sessao 0a76fb7b3aa4 · FIO-DUP · construtor · origem=Code

**Leitura b.** Restaurei as consultas de `c4b20682b` para o O168 e o C6. O materializador e o gate agora usam o mesmo predicado de entrada, que exige um chamado persistido da categoria `disputa_supervisao`. Restaurei `test_MORDE_destino_vivo_nao_segura_o_pai` ao lado do teste de delegação. [app/chamados/models.py:713] [app/chamados/models.py:726] [app/ponto/supra_juiz.py:573] [app/chamados/services/materializacao.py:1378] [app/chamados/tests/test_laco_hx_x_bug31.py:132]

**Roteiro RED-CERTO.** Sobrepor exatamente estes quatro arquivos de produção de `c4b20682b` e manter os testes da C11. [app/chamados/juizes.py:2729] [app/chamados/models.py:726] [app/chamados/services/materializacao.py:1378] [app/ponto/services/cartorio.py:1707]

- `app/chamados/juizes.py`
- `app/chamados/models.py`
- `app/chamados/services/materializacao.py`
- `app/ponto/services/cartorio.py`

O teste que deve cair é `LacoHxBug31Test.test_RED_materializacao_delega_o_fecho_do_pai_ao_o168`. Em memória, ele passou na cópia e caiu na asserção final com a base e com o mutante. O mutante substitui a atribuição de `pend` por `pend = irmas_respondidas_sem_consumo(alvo)`. Quando o destino fica terminal, essa chamada registra `destino_retido_irma_orfa` e impede que a segunda tentativa chegue ao gate O168. [app/chamados/services/materializacao.py:1378] [app/chamados/tests/test_laco_hx_x_bug31.py:142] [app/chamados/tests/test_laco_hx_x_bug31.py:167] [nao verificado]

Passaram 49 testes sem banco. O teste do corte histórico também passou em memória com a base sobreposta. O resultado dos quatro cenários do cartório contra a base em PostgreSQL e a certificação da C11 pelo Code e pelo opus ficam [nao verificado]. [app/chamados/tests/test_os6_relogio_memoria.py:452] [app/chamados/tests/e4b_c12_selo.py:21] [app/ponto/tests/test_fechar3_troca_escala_gate.py:463] [nao verificado]

`LEI-AKITA: origem=app/chamados/models.py:713, app/chamados/models.py:726, app/ponto/supra_juiz.py:573-575, app/chamados/services/materializacao.py:1378 | testemunha=app/chamados/models.py:738 | RED=app/chamados/tests/test_laco_hx_x_bug31.py:142 | quem-mais-le=app/ponto/supra_juiz.py:589, app/chamados/juizes.py:2731, app/chamados/services/materializacao.py:1378, app/chamados/reconciliador.py:451, app/chamados/services/disputa_emissao.py:2148, app/chamados/management/commands/auditar_invariantes_chamados.py:983 | padrao=juiz unico | juizes novos=0`

As alterações ficaram na cópia de trabalho. O brief proíbe `git commit`, então a C11 ficou sem SHA próprio. [nao verificado]

C11-FIODUP: commit=nao_criado | leitura=b | arquivos=app/chamados/models.py,app/chamados/services/materializacao.py,app/chamados/tests/e4b_c12_ast.py,app/chamados/tests/test_laco_hx_x_bug31.py,app/chamados/tests/test_os6_relogio_memoria.py,app/ponto/supra_juiz.py,app/ponto/tests/test_os6_turno_aberto_saida.py | red_base=app/chamados/juizes.py,app/chamados/models.py,app/chamados/services/materializacao.py,app/ponto/services/cartorio.py [nao verificado]

## 03/12 20:17 · sessao 8c01f548c481 · RAMO2-HERANCA-VAO · construtor · origem=Code

Atualizei somente as duas entradas B1 confirmadas pelo censo. `_so_a_data` ficou com `[1757]` e `recalcular_fechamento_mes` com `[802, 804, 810, 830, 901, 941, 987, 999]`. [Registro:326](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:326) · [Registro:328](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:328)

A execução pelo Django falhou na importação de `django.core`. Com `unittest.TestCase` como classe-base em memória, os 36 testes do módulo passaram. O RED anterior à edição falhou na igualdade do registro. Cada mutante restaurou em memória os números antigos de uma das duas entradas, separadamente, e provocou a mesma falha. [manage.py:11](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/manage.py:11) · [Catraca:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569) [nao verificado]

O commit ficou pendente porque os metadados Git da worktree estão fora das pastas graváveis. [.git:1](/home/ronald/wt-codex-ramo2-heranca-vao-184823/.git:1) [nao verificado]

C3-HERANCA: commit=nenhum | catraca=FALHA | arquivos=app/core/tests/test_medida_turno_do_par.py [nao verificado]

## 03/12 20:12 · sessao c741466f43d6 · RAMO2-HERANCA-VAO · leitura · origem=Code

1. A catraca exige igualdade exata entre `LINHAS_REGISTRADAS` e os números de linha que o censo encontra para as ocorrências A1, B1 e nomeadas. O registro deve acompanhar a alteração no mesmo commit. [app/core/tests/test_medida_turno_do_par.py:25](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:25) · [app/core/tests/test_medida_turno_do_par.py:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569) [nao verificado]

2. A falha é de **REGISTRO**. O commit `03a73709f` (`espelho_c1`) trocou uma linha por cinco em `apurar_por_fatia`. O retorno B1 de `_so_a_data` ficou idêntico e passou de `1753` no pai `6e8c40463` para `1757`. As oito ocorrências B1 de `recalcular_fechamento_mes` também avançaram quatro linhas. O censo isolado encontrou exatamente essas duas divergências e a catraca passou com as duas entradas corrigidas em memória. Isso explica a falha independentemente da ordem da suíte. [app/ponto/services/fechamento.py:407](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:407) · [app/ponto/services/fechamento.py:1757](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:1757) · [app/core/tests/test_medida_turno_do_par.py:328](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:328) · [app/core/tests/test_medida_turno_do_par.py:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569)

3. A cura é substituir as duas entradas existentes no registro. O bloco que deslocou as linhas implementa a regra da obra. O adaptador conserva o `t.data_turno` publicado pelo pareador, e o fechamento só conta a anomalia na fatia que cobre esse dia. Os testes exigem uma única contagem para a saída órfã em vínculos sobrepostos e atribuem a entrada de 21/11 às 03h ao turno de 20/11, na competência de novembro. O efeito colateral é o deslocamento dos endereços B1. [app/ponto/adaptador_motor.py:45](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/adaptador_motor.py:45) · [app/ponto/services/fechamento.py:410](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/services/fechamento.py:410) · [app/ponto/tests/test_ramo2_heranca_vao.py:852](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:852) · [app/ponto/tests/test_ramo2_heranca_vao.py:865](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:865) [nao verificado]

Substituições exatas nas linhas [326](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:326) e [328](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:328) do registro.

```python
                       ('ponto/services/fechamento.py::_so_a_data', 'B1'): [1757],
                       ('ponto/services/fechamento.py::recalcular_fechamento_mes', 'B1'): [802, 804, 810, 830, 901, 941, 987, 999],
```

Nova execução da suíte inteira [nao verificado]. [nao verificado]

**Brief de construtor** — Atualize as duas entradas B1 em `app/core/tests/test_medida_turno_do_par.py` no commit de `espelho_c1` e rode a catraca isolada. [app/core/tests/test_medida_turno_do_par.py:569](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/core/tests/test_medida_turno_do_par.py:569)

TRIA-HERANCA: REGISTRO | arquivos: app/core/tests/test_medida_turno_do_par.py | prova: app/core/tests/test_medida_turno_do_par.py:569

## 03/12 20:12 · sessao 34a0b5010cb4 · - · - · origem=Ronald (tmux)

**REGISTRO.** A catraca exige igualdade entre `LINHAS_REGISTRADAS` e os números das linhas que o censo AST encontra para cada ocorrência A1/B1 e nomeada. A atualização deve entrar no mesmo commit. O teste lê fontes em `setUpClass` e compara os resultados, sem consultar banco ou histórico Git. [app/core/tests/test_medida_turno_do_par.py:25] [app/core/tests/test_medida_turno_do_par.py:509] [app/core/tests/test_medida_turno_do_par.py:568] [app/core/medida_turno_do_par.py:446] [nao verificado]

`03a73709f` (`espelho_c1`) deslocou em quatro linhas a ocorrência B1 de `_so_a_data`, de `1753` no pai `6e8c40463` para `1757`, e as oito ocorrências de `recalcular_fechamento_mes`. O registro permaneceu com os números anteriores. [app/ponto/services/fechamento.py:405] [app/ponto/services/fechamento.py:1757] [app/core/tests/test_medida_turno_do_par.py:326] [app/core/tests/test_medida_turno_do_par.py:328]

Substituições exatas em `LINHAS_REGISTRADAS`. [app/core/tests/test_medida_turno_do_par.py:326] [app/core/tests/test_medida_turno_do_par.py:328]

```python
                       ('ponto/services/fechamento.py::_so_a_data', 'B1'): [1757],
                       ('ponto/services/fechamento.py::recalcular_fechamento_mes', 'B1'): [802, 804, 810, 830, 901, 941, 987, 999],
```

O censo em memória reproduziu exatamente essas duas divergências. Com as fontes do pai, o registro antigo conferiu. Com as duas substituições em memória, o próprio método da catraca passou. [app/core/tests/test_medida_turno_do_par.py:28] [app/core/tests/test_medida_turno_do_par.py:568] [nao verificado]

A regra funcional usa o `t.data_turno` publicado pelo pareador para contar anomalias nos dias cobertos pelo vínculo da fatia. As testemunhas verificam a exclusão fora da competência, a contagem única em vínculos sobrepostos e a entrada aberta de madrugada atribuída ao turno da véspera. A regra explica o acréscimo no código e o consequente deslocamento das ocorrências B1. [app/ponto/adaptador_motor.py:45] [app/ponto/adaptador_motor.py:54] [app/ponto/services/fechamento.py:326] [app/ponto/services/fechamento.py:405] [app/ponto/tests/test_ramo2_heranca_vao.py:796] [app/ponto/tests/test_ramo2_heranca_vao.py:834] [app/ponto/tests/test_ramo2_heranca_vao.py:855] [nao verificado]

TRIA-HERANCA: REGISTRO | arquivos: app/core/tests/test_medida_turno_do_par.py | prova: app/core/tests/test_medida_turno_do_par.py:569

## 03/12 20:10 · sessao d7da5f5693d4 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

A c16 contou **24 remoções de chave**, somando **−5.415 min**. São 16 dias da competência 10 (−3.436 min) e 8 da competência 11 (−1.979 min). As datas de setembro nas primeiras linhas pertencem à competência 10 do dump. A competência 12 não tem remoção nesse recorte. `r_dia_c16.md:23`, `dias.txt:3–23`, `dias.txt:34–42`, `dias.txt:44`.

| Competência | Dias de remoção da c16, por colab |
|---|---|
| 10/2026 | col42 08/10 e 15/10, col205 21/09, col258 28/09, 02/10 e 19/10, col259 14/10 e 15/10, col266 20/10, col349 07/10, col354 19/10, col368 21/09, col369 28/09, col655 30/09, col892 28/09, col905 16/10. `dias.txt:3–22`. |
| 11/2026 | col42 22/10, col327 10/11 e 14/11, col354 21/10, col655 21/10, col707 16/11, col892 09/11, col936 04/11. `dias.txt:23`, `dias.txt:34–42`. |

A extração A acrescenta **11 inclusões de chave** dos mesmos colabs, com +646 min na competência 10, +423 na 11 e +164 na 12. Assim, A fecha em **35 dias e −4.182 min**. Os 9 pares do aval somam **10 dias e +1.442 min**, com dois dias de col622 na competência 11. O universo da sonda fecha em **45 dias**. `dias.txt:2–46`, `r_dia_c16.md:7–10`, `app/docs/PROMPTS.md:3442`.

A sintaxe e `carregar_dias()` foram conferidas em memória, inclusive a falha ao retirar uma linha. `dias.txt:2–46`. A execução na árvore da obra, os vereditos e a causa por dia ficam **[nao verificado]**. O envelope monta `SONDA_ARVORE` somente para leitura, e o relato identifica a árvore usada na c15. `bin/sonda_leitura.sh:226–240`, `app/docs/RELATO.md:280`.

`DEVIDO_ANTES` sai com `motivo=bug_efeito_colateral`. Se a ata reproduzir o valor do diff da obra enquanto a grade viva reproduzir o antes, a hipótese é divergência na projeção da ata. Se o abono sumir e a ata da parcial estiver sem o campo de abono, a sonda aponta a hipótese já registrada na obra. A confirmação de cada causa depende da execução. `app/docs/PROMPTS.md:3442`, `app/folha/export.py:329`, `app/escala/services/leitor_celula.py:350`, `app/docs/RELATO.md:36`, `app/docs/PROMPTS.md:3411`.

| Import | Arquivo:linha |
|---|---|
| `datetime`, `json`, `sys`, `ExitStack`, `SimpleNamespace` | `sonda_c18.py:1–5` |
| `django.db.connection`, `django.db.models.Q`, `django.utils.timezone` | `sonda_c18.py:7–9`, `app/ponto/turnos.py:2844`, `app/escala/utils.py:1368` |
| `Colaborador` | `app/colaboradores/models.py:283` |
| `CelulaDia` | `app/escala/models.py:1646`, `app/escala/models.py:1683` |
| `_marcar_ausencias`, `montar_grade_prevista_periodo_por_turno` | `app/escala/utils.py:1195`, `app/escala/utils.py:1322`. Os locais específicos da candidata seguem o anexo `sonda_c18.py` e ficam [nao verificado]. |
| `Ausencia`, `TipoAusencia` | `app/ponto/models.py:663`, `app/ponto/models.py:565` |
| `_dia_das_batidas_puro`, `_q_cobertura`, `batidas_apuraveis` | `app/ponto/turnos.py:3034`, `app/ponto/turnos.py:2842`, `app/ponto/turnos.py:2941` |
| `limites_da_parcial_no_dia` | `app/docs/RELATO.md:280`, `app/docs/RELATO.md:648`. Linha da definição na candidata [nao verificado]. |

=== SONDA.PY ===
import datetime
import json
import sys
from contextlib import ExitStack
from types import SimpleNamespace

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.utils import _marcar_ausencias, montar_grade_prevista_periodo_por_turno
from ponto.models import Ausencia, TipoAusencia
from ponto.turnos import (
    _dia_das_batidas_puro, _q_cobertura, batidas_apuraveis, limites_da_parcial_no_dia,
)

# (classe, colab, data ISO, antes_min, obra_min, fonte). None = chave ausente.
DIAS = (
    ("A", 42, "2026-10-01", None, 217, "dias.txt:2"),
    ("A", 42, "2026-10-08", 240, None, "dias.txt:3"),
    ("A", 42, "2026-10-09", None, 210, "dias.txt:4"),
    ("A", 42, "2026-10-15", 214, None, "dias.txt:5"),
    ("A", 205, "2026-09-21", 71, None, "dias.txt:6"),
    ("A", 258, "2026-09-28", 86, None, "dias.txt:7"),
    ("A", 258, "2026-10-02", 119, None, "dias.txt:8"),
    ("A", 258, "2026-10-05", None, 84, "dias.txt:9"),
    ("A", 258, "2026-10-16", None, 60, "dias.txt:10"),
    ("A", 258, "2026-10-19", 143, None, "dias.txt:11"),
    ("A", 259, "2026-09-30", None, 75, "dias.txt:12"),
    ("A", 259, "2026-10-14", 88, None, "dias.txt:13"),
    ("A", 259, "2026-10-15", 96, None, "dias.txt:14"),
    ("A", 266, "2026-10-20", 242, None, "dias.txt:15"),
    ("A", 349, "2026-10-07", 83, None, "dias.txt:16"),
    ("A", 354, "2026-10-19", 480, None, "dias.txt:17"),
    ("A", 368, "2026-09-21", 66, None, "dias.txt:18"),
    ("A", 369, "2026-09-28", 420, None, "dias.txt:19"),
    ("A", 655, "2026-09-30", 114, None, "dias.txt:20"),
    ("A", 892, "2026-09-28", 314, None, "dias.txt:21"),
    ("A", 905, "2026-10-16", 660, None, "dias.txt:22"),
    ("A", 42, "2026-10-22", 307, None, "dias.txt:23"),
    ("PAR", 204, "2026-11-11", None, 80, "dias.txt:24"),
    ("PAR", 222, "2026-10-28", None, 240, "dias.txt:25"),
    ("A", 258, "2026-10-23", None, 60, "dias.txt:26"),
    ("A", 258, "2026-10-26", None, 60, "dias.txt:27"),
    ("A", 258, "2026-10-30", None, 101, "dias.txt:28"),
    ("A", 258, "2026-11-06", None, 100, "dias.txt:29"),
    ("A", 258, "2026-11-09", None, 102, "dias.txt:30"),
    ("PAR", 288, "2026-10-30", None, 185, "dias.txt:31"),
    ("PAR", 298, "2026-10-31", None, 146, "dias.txt:32"),
    ("PAR", 307, "2026-11-06", None, 180, "dias.txt:33"),
    ("A", 327, "2026-11-10", 109, None, "dias.txt:34"),
    ("A", 327, "2026-11-14", 95, None, "dias.txt:35"),
    ("A", 354, "2026-10-21", 116, None, "dias.txt:36"),
    ("PAR", 622, "2026-11-11", None, 200, "dias.txt:37"),
    ("PAR", 622, "2026-11-19", None, 200, "dias.txt:38"),
    ("A", 655, "2026-10-21", 101, None, "dias.txt:39"),
    ("A", 707, "2026-11-16", 432, None, "dias.txt:40"),
    ("A", 892, "2026-11-09", 343, None, "dias.txt:41"),
    ("A", 936, "2026-11-04", 476, None, "dias.txt:42"),
    ("PAR", 991, "2026-11-17", None, 84, "dias.txt:43"),
    ("A", 354, "2026-12-01", None, 164, "dias.txt:44"),
    ("PAR", 371, "2026-11-27", None, 37, "dias.txt:45"),
    ("PAR", 504, "2026-12-01", None, 90, "dias.txt:46"),
)
ESPERADO = {"A": (35, -4182), "PAR": (10, 1442)}  # dias.txt:2–46
VEREDITOS = ("DEVIDO_OBRA", "DEVIDO_ANTES", "NAO_SEI")
UM_DIA = datetime.timedelta(days=1)


def carregar_dias():
    dias = []
    chaves = set()
    contagens = dict.fromkeys(ESPERADO, 0)
    deltas = dict.fromkeys(ESPERADO, 0)
    for numero, (classe, cid, data, antes, obra, fonte) in enumerate(DIAS, start=2):
        dia = datetime.date.fromisoformat(data)
        chave = (cid, dia)
        if (classe not in ESPERADO or chave in chaves or fonte != f"dias.txt:{numero}"
                or (antes or 0) == (obra or 0)
                or any(v is not None and (type(v) is not int or v < 0) for v in (antes, obra))):
            raise ValueError(f"DIAS: registro invalido ou repetido em {fonte}: colab={cid} data={dia}")
        chaves.add(chave)
        contagens[classe] += 1
        deltas[classe] += (obra or 0) - (antes or 0)
        dias.append((classe, cid, dia, antes, obra, fonte))
    observado = {c: (contagens[c], deltas[c]) for c in ESPERADO}
    if len(dias) != 45 or observado != ESPERADO:
        raise RuntimeError(
            f"DIAS diverge de dias.txt:2–46: dias={len(dias)} esperado=45; "
            f"(contagem, delta_min) observado={observado} esperado={ESPERADO}"
        )
    return dias


def meia_noite(dia):
    return timezone.make_aware(datetime.datetime.combine(dia, datetime.time.min))


def local(instante):
    return timezone.localtime(instante).isoformat() if instante is not None else None


def minutos(centesimos):
    return "NA" if centesimos is None else f"{centesimos / 100:.2f}"


def periodo(a, limites):
    fim = a["data_fim"]
    if limites is not None:
        fim = max(fim or a["data"], a["data"] + UM_DIA * (limites[1] // 1440))
    elif fim is None and a["tipo"] not in Ausencia.TIPOS_EM_ABERTO:
        fim = a["data"]
    return {
        "data_inicio": a["data"], "hora_inicio": a["hora_ini"], "data_fim": fim,
        "hora_fim": a["hora_fim"], "data_fim_cadastro": a["data_fim"],
    }


def grade_do_dia(colab, dia, batidas, agora):
    dados = {"origens": (), "bordas": None}
    codigo_grade = montar_grade_prevista_periodo_por_turno.__code__

    def inspecionar(frame, evento, retorno):
        if evento != "return":
            return
        valores = frame.f_locals
        if frame.f_code is _marcar_ausencias.__code__:
            por_dia = valores.get("parciais_com_ponta") or {}
            dados["origens"] = tuple(a.pk for a, _ in por_dia.get(dia, ()))
        elif frame.f_code is codigo_grade and retorno is not None:
            previstos = valores.get("_trechos_previstos")
            dados["previstos"] = None if previstos is None else previstos.get(dia, ())
            dados["turnos"] = valores["_turnos_juiz"]
            dados["realizado_do_dia"] = valores["realizado_do_dia"]
        elif frame.f_back is not None and frame.f_back.f_code is codigo_grade:
            realizado = frame.f_back.f_locals.get("realizado_do_dia")
            if (frame.f_code is getattr(realizado, "__code__", None)
                    and valores.get("data") == dia and valores.get("bordas") is not None):
                dados["bordas"] = tuple(valores["bordas"])

    # Janela de julgamento para um dia com a cabeca D+1. app/ponto/services/cartorio.py:1188–1210
    with ExitStack() as pilha:
        pilha.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(inspecionar)
        grade = montar_grade_prevista_periodo_por_turno(
            colab, batidas, dias=2, ref=dia + UM_DIA, agora=agora,
        )
    dados["dia"] = grade["dias"][1]
    return dados


def sondar(cid, dia, antes, obra, agora):
    colab = Colaborador.objects.filter(pk=cid).first()
    if colab is None:
        return None, "NAO_SEI", "colaborador_ausente", {}
    cel = CelulaDia.objects.filter(colaborador_id=cid, data=dia).values(
        "pk", "trabalha", "dna", "ata", "julgada_em",
    ).first() or {}
    ata = cel.get("ata") or {}
    marcos = CelulaDia.marcos_presentes((cel.get("dna") or {}).get("marcos"))
    batidas = [
        SimpleNamespace(**b)
        for b in batidas_apuraveis(colab, meia_noite(dia - UM_DIA))
        .filter(timestamp__lt=meia_noite(dia + 3 * UM_DIA))
        .values("pk", "timestamp", "tipo", "is_intervalo")
    ]
    vivo = grade_do_dia(colab, dia, batidas, agora)
    linha = vivo["dia"]
    tipo_dia = linha["tipo_dia"]
    trechos = vivo["previstos"]
    ids_vivos = (set(vivo["origens"]) | {linha.get("ausencia_id")}) - {None}
    ids = (ids_vivos | {ata.get("ausencia_id")}) - {None}
    ausencias = list(Ausencia.objects.filter(colaborador_id=cid).filter(
        _q_cobertura(dia - UM_DIA, dia + UM_DIA) | Q(pk__in=ids),
    ).order_by("data", "pk").values(
        "pk", "tipo", "status", "data", "data_fim", "hora_ini", "hora_fim",
        "minutos", "aprovado_por_id", "aprovada_em",
    ))
    tipos = {t["codigo"]: t for t in TipoAusencia.objects.filter(
        codigo__in={a["tipo"] for a in ausencias},
    ).values("codigo", "efeito", "ativo", "parcial")}
    registros = []
    for a in ausencias:
        tipo = tipos.get(a["tipo"], {})
        limites = limites_da_parcial_no_dia(SimpleNamespace(**a))
        registros.append({
            "id": a["pk"], "tipo": a["tipo"], "efeito": tipo.get("efeito"),
            "tipo_ativo": tipo.get("ativo"), "tipo_aceita_parcial": tipo.get("parcial"),
            "status": a["status"], "aprovada": a["status"] == "aprovada",
            "tem_aprovador": a["aprovado_por_id"] is not None, "aprovada_em": local(a["aprovada_em"]),
            "periodo": periodo(a, limites), "limites_min": limites, "minutos_declarados": a["minutos"],
        })

    aberto = linha.get("realizado_turno_aberto")
    realizado = linha.get("minutos_realizados")
    previsto = linha.get("minutos_previstos")
    bordas = vivo["bordas"]
    if bordas is None and realizado and not aberto:
        bordas = []
        vivo["realizado_do_dia"](colab, dia, turnos=vivo["turnos"], bordas=bordas)
    saida = max(bordas) if bordas and not aberto else None
    saida_antecipada = None
    if saida is not None and trechos:
        saida_antecipada = round(sum(
            max(0, (fim - max(ini, saida)).total_seconds()) for ini, fim in trechos
        ) / 60, 2)
    alocacao = _dia_das_batidas_puro(vivo["turnos"], batidas)
    saldo = None if previsto is None or realizado is None else max(0, previsto - realizado)
    valor = linha.get("minutos_abonados")
    evidencia = {
        "fonte_regra": f"app/escala/utils.py:{montar_grade_prevista_periodo_por_turno.__code__.co_firstlineno}",
        "ausencias": registros, "parciais_atribuidas": vivo["origens"],
        "ausencia_id_grade": linha.get("ausencia_id"), "cobertura_parcial": linha.get("cobertura_parcial"),
        "ata": {"ausencia_id": ata.get("ausencia_id"), "minutos_abonados": ata.get("minutos_abonados"),
                "chave_abono": "minutos_abonados" in ata, "julgada_em": local(cel.get("julgada_em"))},
        "previsto": {"trabalha": cel.get("trabalha"), "marcos_dna": marcos, "minutos_grade": previsto,
                     "minutos_lavrados": ata.get("minutos_previstos"),
                     "trechos_grade": None if trechos is None else [[local(i), local(f)] for i, f in trechos]},
        "batidas": [[b.tipo, local(b.timestamp), b.is_intervalo] for b in batidas if alocacao[b.pk] == dia],
        "tipo_dia": tipo_dia, "realizado_min": realizado, "turno_aberto": aberto,
        "saida_real": local(saida), "saida_antecipada_min": saida_antecipada,
        "saldo_jornada_min": saldo, "abono_grade_min": valor,
        "chave_abono_grade": "minutos_abonados" in linha,
        "antes_chave": antes is not None, "obra_chave": obra is not None,
    }

    motivos = []
    if not cel:
        motivos.append("celula_ausente")
    if (tipo_dia == "trabalho" or previsto) and (
        not trechos or not {"hi", "hf"}.issubset(chave for _, chave, _ in marcos)
    ):
        motivos.append("previsto_sem_bordas")
    if ids_vivos - {a["id"] for a in registros}:
        motivos.append("ausencia_referenciada_ausente")
    vigentes = [a for a in registros if a["id"] in ids_vivos]
    if any(a["efeito"] is None for a in vigentes):
        motivos.append("efeito_do_tipo_ausente")
    if any(not a["aprovada"] for a in vigentes):
        motivos.append("ausencia_sem_aprovacao")
    if aberto:
        motivos.append("turno_aberto")
    elif realizado and saida is None:
        motivos.append("saida_do_juiz_indisponivel")

    # Fonte do valor: campo da grade viva. Guardas usam PROMPTS.md:3031 e CORTES.md:564.
    devido = None if valor is None else round(valor * 100)
    if tipo_dia == "ausencia" and not (linha.get("cobertura_parcial") or vivo["origens"]):
        motivos.append("ausencia_integral_fora_da_regra_da_parcial")
        devido = None
    elif valor is None and not ids_vivos and tipo_dia in ("trabalho", "folga"):
        devido = 0
    elif valor is None:
        motivos.append("abono_da_regra_indisponivel")
    elif valor > 0 and not any(
        a["aprovada"] and a["efeito"] == "abona" and a["limites_min"] is not None for a in vigentes
    ):
        motivos.append("abono_sem_parcial_paga_com_periodo")
    if devido is not None and (saldo is None or not 0 <= devido <= round(saldo * 100)):
        motivos.append("abono_fora_do_saldo_ou_saldo_indisponivel")

    if motivos:
        return devido, "NAO_SEI", ",".join(motivos), evidencia
    if devido == (obra or 0) * 100:
        return devido, "DEVIDO_OBRA", "grade_confere_obra", evidencia
    if devido == (antes or 0) * 100:
        evidencia["causa_provavel"] = "[nao verificado]"
        ata_min = ata.get("minutos_abonados")
        if ata_min is not None and round(ata_min * 100) == (obra or 0) * 100:
            evidencia["causa_provavel"] = "projecao_da_ata_diverge_da_grade_viva"
            evidencia["fonte_causa"] = "app/folha/export.py:329 app/escala/services/leitor_celula.py:350"
        elif obra is None and linha.get("cobertura_parcial") and ata and "minutos_abonados" not in ata:
            evidencia["causa_provavel"] = "ata_de_parcial_sem_campo_de_abono"
            evidencia["fonte_causa"] = "app/docs/RELATO.md:36 app/docs/PROMPTS.md:3411"
        return devido, "DEVIDO_ANTES", "bug_efeito_colateral", evidencia
    return devido, "NAO_SEI", "grade_diverge_dos_dois", evidencia


def main():
    dias = carregar_dias()
    if connection.settings_dict["NAME"] != "sombra" or connection.schema_name != "juliani":
        raise RuntimeError("A sonda requer o banco sombra e o schema juliani.")

    erros_sql = []

    def registrar_erro(tipo, erro, traceback):
        if erro is not None:
            erros_sql.append(erro)

    def somente_select(execute, sql, params, many, context):
        with ExitStack() as consulta:
            consulta.push(registrar_erro) [nao verificado]
            if many or not sql.lstrip().upper().startswith("SELECT "):
                raise RuntimeError("A sonda aceita somente consultas SELECT.")
            return execute(sql, params, many, context)

    grupos = ("C19", *ESPERADO)
    contagens = {g: dict.fromkeys(VEREDITOS, 0) for g in grupos}
    somas = {g: dict.fromkeys(VEREDITOS[:2], 0) for g in grupos}
    agora = timezone.now()
    with connection.execute_wrapper(somente_select):
        for classe, cid, dia, antes, obra, fonte in dias:
            devido, veredito, motivo, evidencia = sondar(cid, dia, antes, obra, agora)
            if erros_sql:
                raise erros_sql[0]
            for grupo in ("C19", classe):
                contagens[grupo][veredito] += 1
                if veredito in somas[grupo]:
                    somas[grupo][veredito] += devido
            prefixo = f"classe={classe} colab={cid} data={dia}"
            dados = json.dumps(evidencia, separators=(",", ":"), default=str)
            print(f"EVIDENCIA {prefixo} fonte={fonte} dados={dados}", flush=True)
            print(
                f"DIA {prefixo} antes_min={minutos((antes or 0) * 100)} "
                f"obra_min={minutos((obra or 0) * 100)} devido_min={minutos(devido)} "
                f"veredito={veredito} motivo={motivo}", flush=True,
            )
    for grupo in ("A", "PAR", "C19"):
        c, s = contagens[grupo], somas[grupo]
        print(
            f"ADJUDICA-{grupo}: obra_certa={c['DEVIDO_OBRA']} antes_certo={c['DEVIDO_ANTES']} "
            f"nao_sei={c['NAO_SEI']} min_obra={minutos(s['DEVIDO_OBRA'])} "
            f"min_antes={minutos(s['DEVIDO_ANTES'])}", flush=True,
        )


main()
=== FIM ===

SONDA-C19: pronta | dias=45 | prova: dias.txt:2–46

## 03/12 20:07 · sessao 63bfec0bbb26 · E4C-F5-82-FALTA · construtor · origem=Code

```diff
--- a/app/chamados/tests/test_e4c_f5_82_falta.py
+++ b/app/chamados/tests/test_e4c_f5_82_falta.py
@@ -11,5 +11,7 @@
     def test_RED_c24_disponibilidade_rele_a_eleita_sob_a_trava(self):
         chamado = self.chamado()
+        container = self.chamado()
         pergunta = self.pergunta(destino=chamado, resposta_colab='07:13', respondida_em=RESPOSTA_EM)
+        DisputaSupervisao.objects.filter(pk=pergunta.disputa_id).update(chamado=container)
         self.responder_por_ato(pergunta)
         em_memoria = DisputaSupervisao.objects.get(pk=pergunta.disputa_id)
```

O segundo chamado pertence ao mesmo colaborador. Vinculá-lo à disputa inclui a pergunta na carga do cartão de destino e permite que o teste chegue ao `assertTrue` antes de gravar o contador. `app/chamados/tests/cortes_f2_f9_apoio.py:65`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:343`, `app/chamados/tests/test_e4c_f5_82_falta.py:18`

**RED esperado com `MUT_C23_SELF_NA_ELEITA`.** Trocar `eleita.permite_correcao_no_cartao(...)` por `self.permite_correcao_no_cartao(...)` faz a regra usar a instância em memória, cujo contador ainda vale `0`. Sob a trava, a eleita relida tem contador `2`. O mutante retorna `True` e falha no `assertFalse`. `app/chamados/models.py:2473`, `app/chamados/models.py:2495`, `app/chamados/tests/test_e4c_f5_82_falta.py:24`, `app/chamados/tests/test_e4c_f5_82_falta.py:30`

Sintaxe conferida. Execução do teste e do mutante [nao verificado]. `app/chamados/tests/test_e4c_f5_82_falta.py:11`

C25: pronta | arquivos: app/chamados/tests/test_e4c_f5_82_falta.py | prova: app/chamados/tests/test_e4c_f5_82_falta.py:15

## 03/12 20:06 · sessao fb44e1bea642 · E4C-F5-82-FALTA · leitura · origem=Code

1. **FIXTURE.** A c24 (`282841f11`) adicionou o teste para matar `MUT_C23_SELF_NA_ELEITA`. A cura já está na c23 (`d82c43376`), que chama `eleita.permite_correcao_no_cartao(...)` na instância relida. A falha registrada ocorre na pré-condição da linha 16, antes de gravar o contador `2` e entrar no bloco sob a trava. `wt_log.txt:1`, `wt_log.txt:2`, `app/chamados/models.py:2495`, `app/chamados/tests/test_e4c_f5_82_falta.py:16`

2. `_correcao_disponivel_no_fio` lê os cartões vinculados do colaborador, a disputa eleita e as perguntas carregadas para o cartão. A fixture preenche `chamado_destino` na pergunta e deixa `disputa.chamado_id` nulo. A eleição ainda encontra a disputa pelo destino, mas a carga de perguntas exclui disputas sem container. A lista da eleita fica vazia, e `bool(perguntas_da_disputa)` devolve `False` mesmo com a resposta gravada. `app/chamados/models.py:2472`, `app/chamados/models.py:2479`, `app/chamados/models.py:2493`, `app/chamados/tests/cortes_f2_f9_apoio.py:77`, `app/chamados/services/fio.py:148`, `app/chamados/services/fio.py:178`, `app/chamados/services/fio.py:329`

3. A fixture contraria o comportamento já coberto pelo teste de disputa sem container, que confirma a eleição com a lista de perguntas vazia. Passagem no `--only` e efeito de ordem ou estado compartilhado seguem [nao verificado]. `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:170`

4. Em `app/chamados/tests/test_e4c_f5_82_falta.py:13`, dê à disputa da fixture um chamado-container distinto do destino, do mesmo colaborador, e confira `True` antes da gravação e `False` sob a trava após o contador chegar a `2`, conforme `app/chamados/tests/test_e4c_f5_82_falta.py:16` e `app/chamados/tests/test_e4c_f5_82_falta.py:22`.

TRIA-E4C: FIXTURE | arquivos: app/chamados/tests/test_e4c_f5_82_falta.py | prova: app/chamados/services/fio.py:148

## 03/12 19:54 · sessao e8f816826415 · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

**TELA-VOLTA-AO-CONTEXTO c3.** As seis ocorrências da LU3 passaram após a correção. O Ruff passou nos dois arquivos alterados e na raiz do app, com o `ruff.toml` da cópia. O diff ficou restrito aos dois arquivos de teste, com as asserções existentes preservadas. [e3_lu3_apoio.py:70](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/e3_lu3_apoio.py:70) · [test_e3_r3_c14_sem_banco.py:113](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:113) · [ruff.toml:4](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/ruff.toml:4) [nao verificado]

| Cura | Contraexemplo e mutante | Quem mais lê |
|---|---|---|
| A fixture LU3 carrega o `_filtros_de_volta` real no namespace do calendário. [e3_lu3_apoio.py:70](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/e3_lu3_apoio.py:70) | Removi essa linha em memória e reproduzi o RED dos quatro métodos, com **5 falhas e 1 erro**. M8 publicou `nao_sei` nos dois turnos, o recorte emitiu três avisos, C6 devolveu `None` nos dois instantes e a chamada direta levantou `NameError`. [test_e3_degrau_dono_e_porta.py:763](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_degrau_dono_e_porta.py:763) · [test_e3_degrau_dono_e_porta.py:800](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_degrau_dono_e_porta.py:800) · [calendario.py:866](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/colaboradores/services/calendario.py:866) | A tarefa do dia lê a oferta pela consulta plural. O parcial do calendário lê `filtros_volta` para os formulários da grade e do lote. [tarefa_do_dia.py:764](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/services/tarefa_do_dia.py:764) · [calendario_partial.html:67](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/colaboradores/calendario_partial.html:67) |
| Os dois laços do teste de navegação usam `alvo_`. [test_e3_r3_c14_sem_banco.py:113](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:113) · [test_e3_r3_c14_sem_banco.py:120](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:120) | Restaurei `alvo` em um laço por vez via stdin. Cada mutante voltou a acusar **F402** na linha do próprio laço. [test_e3_r3_c14_sem_banco.py:22](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:22) | `C2ResidualDecidirDizDecidir` chama o `alvo` importado. `test_ruff_zero` usa a saída do Ruff para verificar o contrato. [test_e3_r3_c14_sem_banco.py:133](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:133) · [test_contract_esmeril.py:22](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_contract_esmeril.py:22) | [nao verificado]

**Resultado local.** A classe LU3 passou com **11 testes**, e o módulo C14 passou com **19**. O `test_ruff_zero` passou isolado com `unittest.TestCase` no lugar de `SimpleTestCase`; a execução pelo Django ficou pendente por falta de `django.test`. Na rodada ampliada de **94 testes**, o único erro foi no teste vizinho `test_consulta_default_preserva_em_lote_e_agora_atual`, por falta de `django.utils`. [test_e3_degrau_dono_e_porta.py:676](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_degrau_dono_e_porta.py:676) · [test_e3_r3_c14_sem_banco.py:3](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/tests/test_e3_r3_c14_sem_banco.py:3) · [test_contract_esmeril.py:9](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_contract_esmeril.py:9) · [juizes.py:8](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/chamados/juizes.py:8) [nao verificado]

**Commit pendente.** O brief proíbe `git commit` e a sessão dá acesso somente de leitura a `.git`. A certificação fica com o Code e o opus. [LEIS.md:147](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/docs/LEIS.md:147) [nao verificado]

_10063 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
