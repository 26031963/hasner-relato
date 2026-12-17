# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 01:26** · publicado em **17/12/2026 01:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 01:26 · sessao 27a5639829f0 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e revisão pelo opus | onde: app/escala/services/leitor_celula.py:203

Retirei a cópia de `pendente` para a grade e o teste dessa projeção. Os dois arquivos de escala coincidem byte a byte com `1379f63ee611a6ae687e68c8d690a66e35c2ea29`. `git diff --check` passou. [leitor_celula.py:203](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-011623/app/escala/services/leitor_celula.py:203) · [test_t41_leitor_celula.py:273](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-011623/app/escala/tests/test_t41_leitor_celula.py:273)

| Linha na base em `app/folha/tests/test_causas.py` | O que provava na grade | O que prova agora na ata |
|---|---|---|
| 314 | A saída das 19h vinha carimbada. | Asserção repetida removida. `marcos_pendentes` aponta só a saída das 19h. `app/folha/tests/test_causas.py:311` |
| 374 | O caso com realizado e sem hora conhecida vinha sem pendência. | Asserção repetida removida. A ata retorna lista vazia. `app/folha/tests/test_causas.py:372` |
| 729 | A parcial furada vinha sem pendência. | A ata da parcial furada retorna lista vazia. `app/folha/tests/test_causas.py:729` |
| 754 | Os dois dias com nominais acesas vinham sem pendência. | A ata de cada dia retorna lista vazia. `app/folha/tests/test_causas.py:756` |
| 791 | A parcial furada ao lado da folga vinha sem pendência. | A ata da parcial furada retorna lista vazia nas duas variações de sobra na folga. `app/folha/tests/test_causas.py:795` |
| 1004 | A parcial noturna vinha sem pendência. | Asserção repetida removida. A ata noturna retorna lista vazia. `app/folha/tests/test_causas.py:1000` |
| 1038 | A saída vinha carimbada antes do teto. | Asserção repetida removida. A ata tem o carimbo e `marcos_pendentes` aponta só a saída das 17h. `app/folha/tests/test_causas.py:1032`, `:1035` |
| 1050 | No instante do teto, nenhuma célula trazia a chave. | Asserção repetida removida. A ata retorna lista vazia no instante do teto. `app/folha/tests/test_causas.py:1047` |

### RED

A candidata passou nos 42 casos isolados de `test_causas.py`, executados com `unittest` e as funções da cópia carregadas em memória. Os dois patches passaram em `git apply --check`. Exercitei também as asserções de integração com atas montadas em memória. Execução das classes de integração e da suíte Django [nao verificado]. `app/folha/tests/test_causas.py:50`, `:117`, `:278`, `:428` · `app/ponto/services/lastro.py:150`

**Mutante 1 — `marcos_pendentes` sempre retorna `[]`.** Derrubou três testes por omitir a saída carimbada `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz`, `test_so_pendencia_com_furo_tambem_aparece_quando_a_regua_ganha` e `test_fase_lavrada_da_parcial_com_realizado_e_sem_furo`. A asserção da saída das 17h antes do teto também falhou com a ata em memória. `app/folha/tests/test_causas.py:311`, `:323`, `:419`, `:1035`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -157,9 +157,7 @@
     TETO TEMPORAL: "exigir FATO ENCERRADO") pergunta aqui -- O261 E2: `celula_absolveu` carimbava a pergunta da saida
     14:20 com o `concorde` das 14:40, que nao tinha julgado a saida (venceria 14:50, e as 14:50 a celula virou `furo`).
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
-    return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
-            for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+    return []
 
 
 def _lastro_da_ponta(cel, sem_par):
```

**Mutante 2 — inclui toda lâmpada apagada ou sem hora real (`luz`), mesmo sem carimbo.** Derrubou quatro testes por incluir marcos sem pendência lavrada `test_lampada_antiga_de_estado_desconhecido_nao_e_pendente`, `test_pendencia_lavrada_tem_a_mesma_contagem_do_juiz`, `test_so_pendencia_com_furo_tambem_aparece_quando_a_regua_ganha` e `test_realizado_lavrado_sem_hora_conhecida_nao_sustenta_sem_batida`. Com atas em memória, derrubou também as três asserções substituídas, a da parcial noturna e as duas do teto. `app/folha/tests/test_causas.py:299`, `:311`, `:323`, `:372`, `:729`, `:756`, `:795`, `:1000`, `:1035`, `:1047`

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -159,7 +159,8 @@
     Lista vazia = nenhum marco em aberto na ata (dia passado, ou dia de hoje ja vencido)."""
     return [{'hora': lamp.get('hora'), 'tipo': lamp.get('tipo')}
             for lamp in ((getattr(cel, 'ata', None) or {}).get('lampadas') or [])
-            if isinstance(lamp, dict) and lamp.get('pendente')]
+            if isinstance(lamp, dict) and (lamp.get('pendente')
+                                          or lamp.get('acesa') is False or not lamp.get('luz'))]
 
 
 def _lastro_da_ponta(cel, sem_par):
```

## 17/12 01:21 · sessao 6fcf667f9557 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência e seguir a fila | onde: x_texto_corrigido.md:9 [nao verificado]

1. **Regra escrita e código — nenhuma divergência.** O item 2 descreve corretamente a soltura por ACHADO e a revalidação no merge de mão única. O item 3 mantém a cobrança vigente de `APROVA-DIFF` e manda registrar a cura como fatia de instrumento. Na cópia, o hook ainda chama o disjuntor quando há `MERGE_HEAD`, e o recibo é verificado antes da classificação de mão. O item 4 corrige a ordem original de voltar ao chat e preserva a reconferência verde ou a dispensa literal quando `AVAL-CONFERIDO` for exigível. `x_texto_corrigido.md:5,7,9` · `x_conferencia_1.md:7,13,17` · `x_conferencia_2.md:12` · `bin/disjuntor.py:1981–2027,2392–2448` · `bin/commit_msg.sh:33–41` · `CLAUDE.md:218–232`

2. **Alcance do aval — nenhuma ampliação.** A opção (a) continua restrita à COBPARC e às obras com B3 armado na mesma situação. Se uma entrada mudar, o item 1 manda conferir a prova contra a junção atual e refazer o ensaio se a árvore efetiva mudar. Isso resolve o excesso apontado na conferência 2. A fatia em `PETREA-CODEX-1212-0945` se limita ao recorte de primeiro pai de `APROVA-DIFF` já decidido em 29/11 e tem pouso próprio. `x_aval.txt:1` · `x_texto_corrigido.md:3,7` · `x_conferencia_2.md:14` · `app/docs/PROMPTS.md:3302` · `app/docs/CORTES.md:681–682` · `app/docs/BACKLOG.md:3348` · `app/docs/LEIS.md:133`

3. **Volta ao construtor — sim.** Com bloqueio confirmado, a obra pode voltar ao construtor para cura, cumprir a volta intermediária e a pré-verificação, refazer o ensaio com `cmp`, rodar a inteira `pre-opus` e abrir um opus final novo e independente após o verde. O B3 segura o merge de mão única durante a volta. A soltura por ACHADO depende da aprovação vinculada à árvore e das provas do item 2. `x_texto_corrigido.md:3,5,9` · `x_conferencia_2.md:16` · `CLAUDE.md:146–149,212–225` · `.claude/skills/cura-e-selos/SKILL.md:38–52` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

**Notas de regra viva.** O LACO e os atos que exigem `!` continuam valendo. A L-111 exige retirar o órfão comprovado, seus testes e o pendente no mesmo commit. Na porta do merge, diferença de árvore fora de `app/docs/` dá rc 3 e comparação inconclusiva dá rc 4. O digest de `APROVA-DIFF` usa `HEAD → árvore gravada` e exclui `app/docs/`. `CLAUDE.md:189–192,212–226` · `app/docs/LEIS.md:139` · `bin/disjuntor.py:2424–2434,2477–2499`

**[nao verificado]** A reprovação concreta e seu selo, os horários, a alcançabilidade das árvores, a execução do `cmp` e das suítes, a exigibilidade e o recibo de `AVAL-CONFERIDO` neste caso e o registro efetivo da fatia.

## 17/12 01:19 · sessao e633e6f874d6 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: vermelho | proximo: completar o aval e reconferir quando exigível | onde: CLAUDE.md:218

**1. Incorporação dos seis pontos da conferência 1**

1. **Parcial.** Os itens 3 e 4 acertam a comparação fora de `app/docs/` e a exigência condicional de `APROVA-DIFF`. Falta dizer que a comparação vale para merge de mão única com soltura vinculada a uma árvore e que prova inconclusiva também recusa. O recibo mecânico usa o diff `HEAD → árvore gravada`, exclui `app/docs/` e exige o digest correspondente de cada obra declarada. `migrations/` conta em qualquer nível. `x_conferencia_1.md:3–5` · `x_texto_corrigido.md:5–6` · `bin/disjuntor.py:2395–2407,2424–2434,2477–2499,2559–2578`
2. **Parcial.** O item 8 resolveu a ordem original de voltar ao chat. Os itens 1, 2 e 5 acolheram a opção (a), a inteira antes do opus e a certificação de pouso. Faltam o `--motivo "pouso <OBRA>"` pelo script da própria cópia, o `cmp` arquivo a arquivo citado no corpo do commit e a remissão à PARADA 4. `x_conferencia_1.md:7` · `x_texto_corrigido.md:3–4,7,10` · `.claude/skills/suite-e-pistas/SKILL.md:18` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`
3. **Parcial.** O item 2 traz OID completo e exclusividade, mas falta a linha `ERRO-BOBO <OBRA>: <motivo> arvore=<OID>` no `APROVADO`. A árvore aprovada e cada árvore de ACHADO ativo precisam ter pelo menos um commit em `git log --all`, com exatamente uma linha `OBRA: <OBRA>` em **cada** commit alcançável com aquele OID. Isso inclui foto de suite alcançável com a mesma árvore. Faltam ainda os selos legíveis de opus nas reprovações ativas, a abertura e a aprovação do opus independente após a última reprovação, o veto por histórico incompleto, falha de prova Git ou igualdade fora de docs com árvore reprovada ainda verificável, e a revalidação no merge. DESENHO segue a PARADA 4. `x_conferencia_1.md:9–11` · `x_texto_corrigido.md:4` · `bin/disjuntor.py:705–729,1484–1514,1523–1559,1968–2027,2435–2448` · `bin/suite.sh:631–636` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`
4. **Incorporado quanto ao escopo.** O item 7 limita a cura de 29/11 ao `APROVA-DIFF` pelo primeiro pai `refs/heads/main`. Na cópia, o hook ainda chama o disjuntor em todo commit com `MERGE_HEAD`, e a cobrança vem antes da classificação de mão. `x_conferencia_1.md:13` · `x_texto_corrigido.md:9` · `app/docs/PROMPTS.md:3302` · `bin/commit_msg.sh:33–41` · `bin/disjuntor.py:2392–2407`
5. **Parcial.** `PETREA-CODEX-1212-0945` é o destino indicado e abrange os dois arquivos. Falta explicitar o pouso próprio do instrumento, separado do produto. O registro efetivo dessa fatia em 17/12 fica **[nao verificado]**. `x_conferencia_1.md:15` · `x_texto_corrigido.md:9` · `app/docs/BACKLOG.md:3348` · `app/docs/CORTES.md:681–682` · `app/docs/LEIS.md:133`
6. **Parcial.** O item 8 acolhe a correção pela lei, o registro no RELATO, a escalada só por lacuna real e a fila independente. Faltam a fórmula `DECIDIDO PELA LEI <L-NNN ou secao>: <opcao> | contestavel`, o custo de **cada** opção e, quando exigível, a reconferência verde antes de abrir construtor, com prova da chamada real e recibo válido, ou dispensa literal do Ronald. `x_conferencia_1.md:17` · `x_texto_corrigido.md:10` · `CLAUDE.md:218–232` [nao verificado]

**2. Conflito com regra escrita.** O item 8 fica incompleto como instrução para retomar a obra. Quando `AVAL-CONFERIDO` for exigível, corrigir e registrar é só parte do rito. O construtor depende da reconferência verde com recibo ou da dispensa literal. A exigibilidade e o cumprimento neste caso ficam **[nao verificado]**. O item 5 também precisa explicitar o rito de certificação próprio do pouso. `x_texto_corrigido.md:7,10` · `CLAUDE.md:223–225` · `.claude/skills/suite-e-pistas/SKILL.md:18` · `bin/suite.sh:790–795,813–819`

**3. Alcance do aval.** A segunda frase do item 1 acrescenta um gatilho literal de refazer o commit quando muda uma das entradas. O original autorizou o ensaio que prova a junção, inclusive nos casos equivalentes. Refazer o ensaio quando muda a árvore efetiva da junção aplica a autorização dada. Exigir outro commit só porque avançou a candidata ou a main, quando o ensaio existente ainda prova a mesma junção e atende à certificação aplicável, acrescenta uma obrigação sem base no literal. A exclusão de `app/docs/` do B3 também não substitui o `cmp` de pouso nem a certificação do SHA usado. `x_texto_corrigido.md:3` · `x_aval.txt:1` · `CLAUDE.md:189–192` · `bin/disjuntor.py:1428–1440` · `.claude/skills/raias-e-pouso/SKILL.md:41–42` · `bin/pista_certifica.sh:54–56`

**4. Volta ao construtor.** O texto comporta o caminho, mas deixa implícita a cura entre a reprovação e o novo ensaio. A PARADA 4 segura o merge e permite as voltas. Reprovação do opus volta à cura e à pré-verificação, com a volta intermediária antes da nova inteira e novo opus só após o verde. Se a volta deixou o órfão e o censo provar zero chamadores de produção, a L-111 manda retirá-lo no mesmo marco. A reprovação de 17/12, seu selo, o órfão concreto e a abertura do construtor ficam **[nao verificado]**. `x_texto_corrigido.md:3–4` · `.claude/skills/paradas-e-avais/SKILL.md:20–28` · `.claude/skills/cura-e-selos/SKILL.md:23–24,38–51` · `CLAUDE.md:146–149,168` · `app/docs/LEIS.md:139`

**Texto que deve valer**

> Adotar a opção (a) para `COBPARC-FUROS-LEITOR-PARCIAL` e para toda obra com B3 armado na mesma situação. Em cópia limpa, materializar a junção com a main em commit de ensaio de um pai, com uma única linha `OBRA: <OBRA>`, e provar a igualdade por `cmp`. Se a candidata ou a main mudar, conferir a prova contra a junção atual. Se a árvore efetiva mudar, materializar novo ensaio e repetir a prova. Rodar a inteira `pre-opus` sobre a árvore de prova e abrir o opus final independente após o verde. Reprovação com bloqueio confirmado volta à cura e à pré-verificação antes do novo ensaio. Órfão deixado pela volta, com zero chamadores de produção provado, sai no mesmo marco. `x_aval.txt:1` · `app/docs/LEIS.md:135,139` · `.claude/skills/raias-e-pouso/SKILL.md:41–42` · `.claude/skills/cura-e-selos/SKILL.md:23–24,38–51`
>
> Para a soltura automática por ACHADO, exigir reprovações ativas de opus com selo ACHADO legível e um opus final independente, aberto e aprovado depois da última reprovação. O `APROVADO` traz `ERRO-BOBO <OBRA>: <motivo> arvore=<OID completo da árvore>`. Para a árvore aprovada e para cada árvore de ACHADO ativo, `git log --all` deve encontrar ao menos um commit, e cada commit alcançável com aquele OID deve declarar `OBRA: <OBRA>` exatamente uma vez. Histórico incompleto, prova Git inconclusiva ou igualdade fora de `app/docs/` com árvore reprovada ainda verificável vetam a soltura. DESENHO segue a PARADA 4. No merge de mão única com soltura vinculada, o B3 compara a árvore gravada com a aprovada fora de `app/docs/` e refaz a prova do vínculo. `bin/disjuntor.py:705–729,1484–1559,1968–2027,2402–2448` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`
>
> Certificar a árvore que pousa com a inteira `--motivo "pouso <OBRA>"`, pelo `bin/suite.sh` da própria cópia limpa, com certificador da pista em rc 0. Antes do commit do merge, conferir arquivo a arquivo por `cmp` e citar a prova no corpo do commit. Exigir `APROVA-DIFF` de cada obra declarada quando o diff do merge tocar caminho guardado, com o digest correspondente, e por conduta quando tocar a pétrea. Registrar no BACKLOG, em `PETREA-CODEX-1212-0945`, a fatia de instrumento que aplica o recorte do primeiro pai `refs/heads/main` à cobrança de `APROVA-DIFF`. O B3 segue julgando merges em cópia. A cura do instrumento pousa separada do produto. `.claude/skills/suite-e-pistas/SKILL.md:18` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `bin/disjuntor.py:2477–2499,2549–2578` · `CLAUDE.md:301–302` · `app/docs/PROMPTS.md:3302` · `app/docs/BACKLOG.md:3348` · `app/docs/LEIS.md:133` · `bin/commit_msg.sh:33–41`
>
> Corrigir pela regra escrita e registrar no RELATO `DECIDIDO PELA LEI <L-NNN ou secao>: <opcao> | contestavel` quando couber. Quando `AVAL-CONFERIDO` for exigível, abrir construtor após reconferência verde com prova da chamada real pelo wrapper e recibo válido, ou com dispensa literal do Ronald. Subir ao Ronald só lacuna real de lei, com duas opções e o custo de cada. Segue a fila independente. PAREI só em lei ou `!`. `CLAUDE.md:218–232` [nao verificado]

## 17/12 01:17 · sessao 9d03c26efcfc · COBPARC-FUROS-LEITOR-PARCIAL · censo · origem=Code

RESUMO: achado | proximo: devolver o órfão à cura pela L-111 | onde: app/escala/services/leitor_celula.py:203

1. **Quem perguntou.** O enunciado do `verif_c14` pediu a obra “INTEIRA contra a base” e perguntou no item 8: “Ficou orfao, comentario que mente ou regra repetida?” O brief restringiu a construção com “Nada em leitor_celula.py”, e o relatório registrou a retirada de `furos_sem_sinais`. A verificação abrangia o órfão. `x_2_pergunta_verif_c14.md:3` · `x_2_pergunta_verif_c14.md:11` · `x_4_brief_c14.md:36` · `x_5_relatorio_c14.md:12`
2. **Quem triou.** O verificador registrou em **FILA 6** que “a projeção de `pendente` ficou sem leitor funcional localizado”. A triagem liberou o pouso com zero bloqueios e justificou a ida para a fila do achado de CADASTRO sob `sem_furo`. Para o órfão, falta o registro da decisão específica, com motivo, destino e responsável [nao verificado]. `x_3_resposta_verif_c14.md:13` · `x_6_triagem.txt:8202` · `.claude/skills/cura-e-selos/SKILL.md:42`

**Classe (b) — viu e a triagem descartou como bloqueio.** O verificador identificou a projeção órfã, e ela ficou em fila quando a triagem liberou o pouso. A cópia ainda grava `pendente` na célula da grade, e o laudo atribui à c14 a retirada do único leitor funcional dessa chave. A L-111 exigia retirar a projeção e os testes que a sustentavam no mesmo commit. `.claude/skills/cura-e-selos/SKILL.md:60` · `x_3_resposta_verif_c14.md:13` · `x_6_triagem.txt:8202` · `app/escala/services/leitor_celula.py:203` · `x_1_laudo_j16.md:11` · `CLAUDE.md:168` · `.claude/skills/cura-e-selos/SKILL.md:14`

**Pergunta antes da inteira.** Depois de retirar a leitura de `pendente` em `causas.py`, quem ainda lê essa chave na célula da grade em produção, com arquivo e linha, e, se o total for zero, onde a projeção e os testes que a sustentam saem no mesmo commit pela L-111? `x_1_laudo_j16.md:11` · `app/escala/services/leitor_celula.py:203` · `CLAUDE.md:168`

## 17/12 00:58 · sessao cebea75430a4 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval e registrar a divergência no RELATO | onde: CLAUDE.md:222

1. **Os fatos de código conferem.** Em `bin/disjuntor.py:2427`, o B3 compara a árvore que o merge grava com a aprovada quando a soltura está vinculada a uma árvore. Diferença fora de `app/docs/` dá rc 3, e comparação inconclusiva dá rc 4. Em `bin/commit_msg.sh:33`, basta existir `MERGE_HEAD` para chamar o disjuntor com a árvore do índice, inclusive em cópia. As duas linhas citadas estão corretas. `bin/disjuntor.py:1428–1440,2424–2434` · `bin/commit_msg.sh:19–24,33–41`

   **“APROVA-DIFF segue exigido” é condicional.** O gatilho mecânico olha o diff `HEAD → árvore do merge`, fora de `app/docs/`. Se ele toca `bin/` ou `migrations/`, cada obra declarada precisa do recibo com o digest correspondente. Sem caminhos guardados, a porta dispensa o recibo. Se o diff toca a cláusula pétrea fora desse gatilho, o recibo é exigido por conduta. O opus final para a soltura por ACHADO tem regra própria. `bin/disjuntor.py:2470–2499,2559–2578` · `CLAUDE.md:301–302` · `.claude/skills/codex-e-agentes/SKILL.md:28–35` · `.claude/skills/paradas-e-avais/SKILL.md:20–28`

2. **A ordem “divergência volta ao chat” contraria a regra escrita.** A opção **(a)** cabe como encaixe técnico. A L-107 prevê preparar a junção em cópia, e a skill exige que a árvore certificada seja a que pousa, com `cmp` arquivo a arquivo antes do commit de pouso e menção no corpo da mensagem. A inteira verde precede o opus final. Para certificar o pouso, vale o rito `--motivo "pouso <OBRA>"` da própria cópia. O caso de squash da CATRACA foi nominal. `CLAUDE.md:218–225` · `app/docs/LEIS.md:135` · `.claude/skills/paradas-e-avais/SKILL.md:40–45` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `.claude/skills/cura-e-selos/SKILL.md:50–51` · `.claude/skills/suite-e-pistas/SKILL.md:18` · `app/docs/PROMPTS.md:3539`

3. **O commit de ensaio precisa provar vínculo e conteúdo.** O handback `APROVADO` do opus final deve trazer `ERRO-BOBO COBPARC-FUROS-LEITOR-PARCIAL: <motivo> arvore=<OID>`, com o OID **inteiro da árvore**. `git log --all` tem de encontrar o commit de ensaio, e **cada** commit alcançável com aquele mesmo OID de árvore deve declarar exatamente uma vez `OBRA: COBPARC-FUROS-LEITOR-PARCIAL`. A mesma prova vale para as árvores das reprovações ACHADO ativas. Um commit inalcançável não serve de prova. Um commit alcançável com a mesma árvore e sem `OBRA:`, com outra obra ou com declaração duplicada invalida o vínculo. Isso inclui uma foto da suite se ela estiver alcançável e tiver a mesma árvore. `bin/disjuntor.py:710–729,1503–1529,1547–1559,2218` · `bin/suite.sh:629–636`

   Para a soltura automática por ACHADO, as reprovações ativas precisam ser ACHADO de opus com selo legível. O opus aprovador precisa ser independente, aberto e aprovado depois da última reprovação. Histórico incompleto, falha na leitura Git ou igualdade com uma árvore reprovada ainda verificável fora de `app/docs/` impedem a soltura. DESENHO segue o rito próprio da PARADA 4. No merge, o disjuntor refaz a prova do vínculo e da árvore. `bin/disjuntor.py:1487–1514,1968–2027,2424–2455` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

4. **A cura do item 1 falta na cópia.** `LEIS-DA-TARDE-2911-1450` item 1 decidiu **APROVA-DIFF só com primeiro pai `refs/heads/main`**, com cura na W2. O item não estende esse recorte ao B3. O hook chama `--merge-obra` sempre que há `MERGE_HEAD`, e o disjuntor verifica o recibo antes de classificar mão única ou dupla, sem testar o primeiro pai. A cura deve mirar a cobrança do recibo. Condicionar a chamada inteira ao primeiro pai também retiraria o julgamento do B3 em cópia. `app/docs/PROMPTS.md:3302` · `bin/commit_msg.sh:21–24,33–41` · `bin/disjuntor.py:2392–2417,2549–2561`

5. **A fatia cabe em `PETREA-CODEX-1212-0945`, `app/docs/BACKLOG.md:3348`.** É a obra aberta cujo escopo abrange `commit_msg.sh` e `disjuntor.py`. O BACKLOG registra a W2 e `HOOK-DE-MENSAGEM-EM-TODA-COPIA` como pousadas. A cura de instrumento tem pouso próprio, separado do produto. `app/docs/CORTES.md:681–682` · `app/docs/BACKLOG.md:788,2041,3348` · `app/docs/LEIS.md:133`

6. **O Code corrige e registra o que a lei escrita já responde.** Quando couber decisão pela lei, o registro é `DECIDIDO PELA LEI <L-NNN ou seção>: <opção> | contestável`. Só lacuna real de lei sobe ao Ronald, com duas opções e seus custos. Quando `AVAL-CONFERIDO` for exigível, o texto corrigido passa por reconferência verde antes de abrir construtor, salvo dispensa literal. A fila independente segue. `CLAUDE.md:204–211,218–232` · `app/docs/PROMPTS.md:3719,3730`

O rc 3 e a reprovação ACHADO de 14/12 foram relatados no anexo. A execução, o relógio, o diff efetivo, o `cmp`, a suite, o handback e a alcançabilidade das árvores neste caso ficam **[nao verificado]**. `x_pergunta_de_lei.txt:1` · `x_aval.txt:1` [nao verificado]

**Texto que deve valer**

> Adotar a opção (a) para a COBPARC. Materializar em cópia limpa um commit de ensaio de um pai com a linha `OBRA: COBPARC-FUROS-LEITOR-PARCIAL`, provando por `cmp` que reproduz a junção com a main. Rodar a inteira pre-opus nessa árvore e, com verde, colher o opus final novo e independente. Para a soltura por ACHADO, o handback deve apontar o OID completo da árvore, com vínculo exclusivo à obra nos commits alcançáveis. Aplicar o mesmo encaixe aos casos que satisfaçam essas condições, pela PARADA 4. `app/docs/LEIS.md:135` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `.claude/skills/cura-e-selos/SKILL.md:50–51` · `.claude/skills/paradas-e-avais/SKILL.md:20–34` · `bin/disjuntor.py:1523–1559,1968–2027`
>
> No pouso, exigir a certificação da árvore e conferir por `cmp` antes do commit. O B3 julga a árvore gravada fora de `app/docs/`. Exigir `APROVA-DIFF` quando houver caminho guardado ou quando a cláusula pétrea o exigir por conduta. Registrar na `PETREA-CODEX-1212-0945` a fatia do item 1 de 29/11, limitada ao recorte do `APROVA-DIFF` pelo primeiro pai `refs/heads/main`. `bin/suite.sh:790–795` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `bin/disjuntor.py:2424–2434,2488–2499` · `CLAUDE.md:301–302` · `app/docs/PROMPTS.md:3302` · `app/docs/BACKLOG.md:3348`
>
> Corrigir pela regra escrita e registrar no RELATO. Reconferir quando `AVAL-CONFERIDO` for exigível. Subir ao Ronald só lacuna real de lei, com duas opções e custos. Segue a fila independente. PAREI só em lei ou `!`. `CLAUDE.md:218–232`

## 17/12 00:53 · sessao 0e85e0547b5e · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: verde | proximo: cumprir AVAL-CONFERIDO se exigivel e despachar o opus na ordem do corte | onde: CLAUDE.md:223 [nao verificado]

1. **Sim.** A única mudança resolve o item 6. Divergência que a lei escrita resolve é corrigida e registrada no RELATO. Só lacuna real ou caso que exige `!` sobe ao Ronald. `x_aval_original.txt:1`, `x_aval_corrigido.txt:1`, `CLAUDE.md:218–226`.
2. **Nenhuma ordem contrária à regra escrita.** O `corte Ronald` substitui a espera pelo comboio, preserva a prioridade da PAR e mantém o opus na virada, com MÃO ÚNICA, opus final completo e `APROVA-DIFF`. `x_aval_corrigido.txt:1`, `app/docs/BACKLOG.md:3352`, `CLAUDE.md:208–211`, `CLAUDE.md:297–305`.

Recibo do `AVAL-CONFERIDO`, situação da fila, janela de pouso e chamada real pós-pouso: [nao verificado]. [nao verificado]

## 17/12 00:52 · sessao f1ef32fa88ac · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência no RELATO e seguir a fila | onde: CLAUDE.md:218 [nao verificado]

1. **Sim.** A única troca resolve o item 6. Divergência respondida pela lei escrita é corrigida e registrada no RELATO. Só lacuna real ou caso que exige `!` sobe ao Ronald. `x_aval_original.txt:1`, `x_aval_corrigido.txt:1`, `CLAUDE.md:218–226`.
2. **Não.** O `corte Ronald` substitui a espera pelo comboio. Seguem o rito pétreo, a prioridade da PAR e, quando exigível, a condição do `AVAL-CONFERIDO`. `x_aval_corrigido.txt:1`, `CLAUDE.md:208–211`, `CLAUDE.md:223–225`, `CLAUDE.md:297–305`, `app/docs/BACKLOG.md:3352`.

Vaga, janela de pouso, chamada real e recibo [nao verificado]. [nao verificado]

## 17/12 00:50 · sessao d5defb329114 · PETREA-CODEX-1212-0945 · leitura · origem=Code

RESUMO: achado | proximo: Opus construir os quatro ajustes sobre a ESMERIL fatia 1 e o Code validar a arvore com a revisao aprovada antes do pouso | onde: bin/codex_pergunta.sh:357

## 1. Mapa da chamada e da entrega

A cláusula **já está reescrita na cópia**. Ela entrega os dez itens, os selos que os nomeiam, inclusive o misto, e os caminhos autorizados da raiz. Preserva o rito antigo das obras abertas antes do 0950. O BACKLOG registra o pouso da cláusula e a pendência mecânica. O aval de 17/12 libera construir essa pendência pelo Opus, depois da ESMERIL fatia 1 e antes das fatias 2 a 4, com prioridade total da PAR. O INTERVALO consta como pousado em 13/12. `CLAUDE.md:293–307`, `app/docs/CORTES.json:2593–2606`, `app/docs/BACKLOG.md:2938`, `app/docs/BACKLOG.md:3348`, `x_aval.txt:1`.

**Os dez caminhos transferidos**, todos sob `bin/`, são `codex_pergunta.sh`, `disjuntor.py`, `hook_stop_fila1.py`, `pista_certifica.sh`, `mao_unica.py`, `commit_msg.sh`, `hooks.sh`, `pre-push.sh`, `codex_admissao.py` e `codex_vagas.conf`. Mantenha os 12 em `FECHADA` como fonte da classificação pétrea. Acrescente no mesmo bloco a distinção de autoria pelos dois caminhos residuais, `bin/deploy.sh` e `bin/raspar_publico.py`. O inventário e o despacho devem consultar essa distinção. O rito de merge deve consultar a classificação pétrea inteira. `bin/codex_pergunta.sh:293–303`, `bin/disjuntor.py:4007–4030`, `CLAUDE.md:294–302`.

| Passagem | Hoje e menor ajuste |
|---|---|
| **Entrada, censo e pre-check** | O wrapper valida papel, resposta sob `logs/`, nome e topologia da `wt`, registro no Git e volta do gitdir. O `--censo` usa pergunta e anexos antes da vaga. Sob a vaga, exige `HEAD == HASH` e inventário **vazio**, com rc 2 se a cópia já estiver suja. Preserve esse requisito também para os caminhos recém-autorizados. Inclua os destinos graváveis da raiz na validação de tipo e caminho canônico antes de dá-los ao sandbox. `bin/codex_pergunta.sh:144–146`, `:233–247`, `:640–672`, `:735–754`. |
| **Inventário e escrita** | Hoje `p_claudemd`, `p_claude` e `p_fora` fecham a raiz, e `p_fechada` fecha os 12 e seus selos. Faça a exceção somente para `CLAUDE.md` e descendentes de `.claude/` **na raiz**, nos predicados que hoje os recusam. `workspace-write` usa `-C "$WT/app"` e `--add-dir "$WT/bin"`, sem writable roots adicionais, rede, `/tmp` ou `$TMPDIR`. Dê escrita aos dois destinos novos da `wt` e prove pelo executor real a edição do arquivo da raiz e a criação dentro de `.claude/`. A forma de configuração que concede escrita a um arquivo individual, inclusive para salvamento por substituição, está **[nao verificado]**. `bin/codex_pergunta.sh:283–302`, `:355–365`, `:1068–1078`, `bin/tests/prova_codex_pergunta_real.sh:62–74`. |
| **Instrução ao Codex** | O cabeçalho ainda manda escrever só em `app/` e `bin/`, enumera os 12 como proibidos e limita a entrega encadeada a esses dois diretórios. Atualize as três instruções junto com a guarda. Preserve a ordem de deixar a mensagem em `app/msg_<etapa>.txt` e entregar o diff à porta, que faz o commit. `bin/codex_pergunta.sh:889–898`. |
| **Revalidação e GO** | Sob a meta-trava, a porta consulta pausa e geração, relê N do blob de `main`, pede `CONFERE` ao titular e reconfere `wt`, gitfile, gitdir, `HEAD`, inventário vazio e insumos. Reconfira também os destinos novos antes do GO. Um `.claude` fisicamente redirecionado merece a mesma recusa já aplicada a `app` e `bin`. `bin/codex_pergunta.sh:1026–1053`, `bin/codex_admissao.py:194–222`. |
| **Inventário final** | A porta compara o filesystem com a base, combina `git status` inclusive ignorados, checa `HEAD` e o gitfile, e julga selo pelo texto regular da `wt` **e** pelo blob da base. Conserve as duas leituras. Um caminho proibido ou uma falha no inventário resulta em rc 3 e `.recusa`. Preserve as guardas de ignorados, autoload, links e tipos especiais. `bin/codex_pergunta.sh:305–366`, `:1122–1145`. |
| **`--encadeia`** | A porta exige cadeia começando em `red`, etapas distintas e lançadores canônicos sem recibos anteriores. Publica `construindo` no GO. Com volta limpa, rc 0 e resposta identificada, `_enc_commit` seleciona `TOCADO`, exclui a mensagem e diretórios, commita por caminho com hooks, confere o pai e a limpeza e arma `PROXIMO.md` com o SHA do commit. Acrescente os dois destinos de raiz à seleção e cubra a volta **só** com esses caminhos. Teste deleção separadamente. O pre-commit da casa prevê declaração explícita de deleção, e `_enc_commit` hoje só fornece `HASNER_COMMIT_PATHS`. Se o hook recusar, a porta avisa que ficou `construindo`, mesmo se o rc do executor foi 0. A instalação efetiva do pre-commit está **[nao verificado]**. `bin/codex_pergunta.sh:571–638`, `:1054–1066`, `:1172–1194`, `bin/commit_so_o_declarado.sh:17–37`. |

## 2. Censo de leitores e escritores

| Autoridade | Definição, leitores e selos |
|---|---|
| **`FECHADA` e `fechada()`** | Fonte no wrapper. `_NOMES` deriva nomes completos e módulos Python. O próprio inventário chama a função em pre-check, revalidação e fim. O disjuntor executa o bloco do wrapper vizinho. `test_wrapper2_lista_fechada.sh` executa o bloco, fixa os 12, enumera selos e retira um item por mutação. `test_codex_pergunta.sh` prova a guarda e a leitura dos dois textos. `bin/codex_pergunta.sh:293–303`, `:347–357`, `:739`, `:1039`, `:1125`, `bin/disjuntor.py:4007–4021`, `bin/tests/test_wrapper2_lista_fechada.sh:18–63`, `bin/tests/test_codex_pergunta.sh:485–497`, `:1437–1444`. |
| **`PROIBIDOS` e tags** | Fonte no wrapper, com `p_crons`, `p_models`, `p_claudemd`, `p_claude`, `p_git`, `p_compose`, `p_env`, `p_fora`, `p_autoload`. `p_fechada`, `p_ignorado`, `p_especial`, `p_link` e `p_hardlink` são guardas adjacentes do inventário. O disjuntor extrai a lista literal por `_PROIBIDO_LINHA_RE` e `_proibidos_por_tag()`. O selo geral prende cada `#G:` a um mutante. Preserve essa interface ou ajuste os leitores e as âncoras juntos. `bin/codex_pergunta.sh:273–291`, `:355–365`, `bin/disjuntor.py:3909`, `:3991–4004`, `bin/tests/test_codex_pergunta.sh:1406–1475`, `:1515–1518`. |
| **`OPUS_CONSTROI_TAGS` e `juiz_fechada()`** | O disjuntor define as quatro tags atuais. `proibidos_do_wrapper()` seleciona suas regex. `agente_nega()` combina regex e `fechada()` sobre `ARQUIVOS:`, com ao menos um caminho elegível, `wt-*` e modelo correto. Para selos lê o arquivo regular existente na raiz consultada. `PreToolUse` chama o disjuntor da principal. Os selos de despacho exercitam resultado, tags ausentes, execução do bloco e texto de lei. `bin/disjuntor.py:3917`, `:4007–4045`, `:4066–4116`, `:4290`, `.claude/settings.json:62–68`, `bin/tests/test_agente_no_modelo.sh:143–199`, `:333–381`, `:510–522`, `bin/tests/test_wrapper2_lista_fechada.sh:80–99`. |
| **`mao_unica()`** | Definida em `bin/mao_unica.py`. Lê os predicados de caminho e o registro de juízes, incluindo o da árvore candidata no merge. O CLI chama a mesma função. Os leitores operativos da cópia são `merge_obra()` e o `_mecanico()` da ACORDA. Após a ESMERIL, a ACORDA deixa de chamar `mao_unica()` para autorizar a pré-verificação. `bin/mao_unica.py:23–34`, `:152–185`, `:199–237`, `:261–285`, `bin/disjuntor.py:2400–2407`, `bin/acorda.py:85–105`, `bin/tests/test_mao_unica.sh:153–208`, `bin/tests/test_acorda.sh:722–794`, `bin/tests/test_wrapper2_lista_fechada.sh:72–78`, `x_voo_esmeril.patch` (`bin/rc_sem_colher.py`, hunk `+281`). |
| **`GUARDADO_RE` e `digest_guardado()`** | Definidos no disjuntor. Leitores diretos são `aprovacao_do_guardado()` e o CLI `--digest-guardado`. O hook consome o primeiro por `--merge-obra`. O Opus final usa o CLI e escreve o recibo. Os selos exercitam o digest, a identidade da obra, a autoria guardada e a fronteira do laudo. `bin/disjuntor.py:2477–2502`, `:2530–2589`, `:4830–4847`, `bin/commit_msg.sh:33–41`, `.claude/agents/verificador.md:8`, `bin/tests/test_wrapper2_lista_fechada.sh:111–207`, `bin/tests/test_verificador_grava_so_laudo.sh:83–169`, `bin/tests/test_b3_solta_sozinho.sh:639–666`. |

**Textos a sincronizar na fatia.** A cláusula já resolve o misto. Atualize a vigência do comboio e as cópias operativas de AGENTES e DESPACHO em `CLAUDE.md:244–249`, `:279–284`, `:293–307`, a instrução de sandbox e recibo em `.claude/skills/codex-e-agentes/SKILL.md:21–45`, a ressalva de pétrea com juiz falso em `.claude/skills/cura-e-selos/SKILL.md:55–57` e o manual em `app/docs/MODO-CHAT-CODEX.md:24–38`, `:61–67`. `paradas-e-avais` e o agente verificador já remetem às portas certas. A L-126 contém a emenda anterior. CORTES, PROMPTS, BACKLOG e LAPIDES registram a sucessão. Se mudar linhas do composto `CLAUDE.md` + skills, o selo pede atualização de `bin/tests/claude_md_linhas.ref` no mesmo commit. `.claude/skills/paradas-e-avais/SKILL.md:22–29`, `.claude/agents/verificador.md:8`, `app/docs/LEIS.md:149`, `app/docs/CORTES.md:681–682`, `app/docs/PROMPTS.md:3815–3816`, `app/docs/BACKLOG.md:3348`, `app/docs/LAPIDES.md:952–966`, `bin/tests/test_claude_md_regras_preservadas.sh:116–138`.

**Selos por citação literal na cópia.** A busca com as fronteiras de `_NOME_RE` encontrou 60 arquivos sob `bin/tests/`, incluindo auxiliares, com 45 que só nomeiam transferidos, 5 mistos e 10 que só nomeiam residuais. Os mistos são `test_codex_limite.sh:5,21`, `test_codex_pergunta.sh:16,47`, `test_codex_sonda.sh:2,29`, `test_orcamento_contexto.sh:20,24` e `test_wrapper2_lista_fechada.sh:3,18`. Os residuais exclusivos são `test_codex_estado.sh:11`, `test_codex_estado_evento.sh:11`, `test_deploy_portoes_antes_do_migrate.sh:16`, `test_deploy_recusa_conflito.sh:5`, `test_deploy_reload_gracioso.sh:9`, `test_import_tardio_contra_o_ar.sh:14`, `test_inventario_pessoal_no_commit.sh:6`, `test_relato_publica_claude_md.sh:3`, `test_sombra_guarda_num_sitio.sh:8` e `test_vigia_logins_sem_sobreposicao.sh:4`, todos sob `bin/tests/`. A classificação continua pelo conteúdo e pelo caminho, inclusive para nomes novos. `bin/codex_pergunta.sh:297–302`, `:347–350`, `bin/tests/test_wrapper2_lista_fechada.sh:39–45`.

## 3. Os quatro bloqueios

| Bloqueio | Estado e menor cura | RED que falha hoje e controle |
|---|---|---|
| **1. Construção e entrega ainda fechadas** | **Existe.** Ajuste a classificação do inventário, a escrita da raiz, o cabeçalho, a validação dos destinos e a seleção de `_enc_commit`. Ajuste o despacho de Opus no mesmo corte. `bin/codex_pergunta.sh:283–302`, `:620–638`, `:893–897`, `:1039–1045`, `:1075–1078`, `bin/disjuntor.py:4095–4115`. | Um construtor real edita `CLAUDE.md`, um arquivo em `.claude/` e um selo transferido em cópia limpa. As escritas da raiz devem funcionar, o inventário deve aceitar e a porta deve armar o SHA que contém os três. Hoje há a barreira de escrita da raiz, as recusas do inventário e o filtro do commit. Controles: `bin/` comum já passa e `bin/deploy.sh` continua dando rc 3. `bin/tests/test_codex_pergunta.sh:485–497`, `:1187–1215`, `bin/tests/prova_codex_pergunta_real.sh:62–74`. |
| **2. Pétrea ainda pode cair em MÃO DUPLA** | **Existe.** Faça `mao_unica()` reconhecer toda a pétrea pelo predicado da versão aprovada, com os blobs anterior e candidato para os selos. Preserve a classificação existente dos demais caminhos. `bin/mao_unica.py:199–237`, `:261–279`, `bin/disjuntor.py:2400–2417`. | Edição isolada de `CLAUDE.md`, `.claude/settings.json`, `.gitignore`, do wrapper ou de um selo que nomeia `disjuntor.py`, com registro legível, deve classificar MÃO ÚNICA. Para provar o B3, forneça recibo válido e arme a obra. Hoje uma edição que cai em MÃO DUPLA passa com aviso. Controle: `bin/x.sh` continua MÃO DUPLA, embora cobre recibo por `bin/`. `bin/tests/test_mao_unica.sh:153–203`, `bin/tests/test_wrapper2_lista_fechada.sh:72–78`, `bin/disjuntor.py:2395–2417`, `:2477–2502`. |
| **3. Merge pétreo isolado passa sem recibo** | **Existe.** Amplie o gatilho do digest para `bin/`, migrations e toda a pétrea. Reuse recibo por obra e árvore real do índice. `.git*` casa em qualquer nível. Se um caminho pétreo estiver sob `app/docs/`, a exclusão das notas ordinárias do digest precisa ceder para esse caminho, ou ele continua fora da prova. `bin/codex_pergunta.sh:285–287`, `bin/disjuntor.py:2477–2502`, `:2549–2589`. | Faça três merges isolados, de `CLAUDE.md`, `.claude/settings.json` e `.gitignore`, cada um sem recibo. Espere rc 5 no disjuntor e recusa no hook. Hoje os três ficam fora do gatilho. O caso 7c é o controle: junto com `bin/x.sh`, `.claude/` ou `.gitignore` já muda o digest. `bin/commit_msg.sh:33–41`, `bin/tests/test_wrapper2_lista_fechada.sh:146–160`. |
| **4. A candidata ainda pode fornecer o próprio juiz** | **Existe.** Fixe a versão aprovada do cobrador **e das dependências que ele carrega** antes da aplicação na principal. Julgue com ela a base e a árvore candidata. Qualquer alteração do wrapper que abrigue `JUIZ-FECHADA` ou `PROIBIDOS` já fica coberta pelo próprio caminho do wrapper. Confira a integridade dos blocos, inclusive marcadores, sem usar a regra candidata para decidir sua promoção. `bin/hooks.sh:12–15`, `:73–83`, `bin/commit_msg.sh:14–20`, `:33–41`, `bin/disjuntor.py:2488–2502`, `:2504–2529`, `:3991–4021`. | Na fixture do hook, cubra uma candidata que muda o bloco de política e outra que muda o cobrador. Com recibo ausente, ambas devem ser barradas pela revisão anterior, ainda que a principal já contenha arquivos da candidata. Hoje o caso 7f prova que trocar o wrapper vizinho altera o comportamento do leitor. Controle: mudança válida, com recibo da obra para a árvore efetiva, passa pela revisão anterior e só governa a próxima promoção. `bin/tests/test_wrapper2_lista_fechada.sh:188–207`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:47–71`, `.claude/skills/raias-e-pouso/SKILL.md:44–49`. |

Os REDs acima são previsões por leitura. Execução, resultado dos mutantes e efeito pós-pouso estão **[nao verificado]**. [nao verificado]

## 4. O que a casa já tem para aprovar a própria mudança

- **O recibo vincula a obra ao diff.** `commit-msg` recebe a árvore produzida por `git write-tree`. Em merge com `MERGE_HEAD`, chama `--merge-obra`. O digest usa os registros binários ordenados de `git diff-tree`, de `HEAD` à árvore, com a exclusão atual de `app/docs/`. Cobra de cada `OBRA:` um `APROVA-DIFF` do digest em `logs/<OBRA>/final/laudo_*.md`. Essa fatia já toca `bin/`, então o cobrador **antigo** já consegue exigir seu recibo. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:2463–2502`, `:2530–2589`.
- **O Opus final tem escritor reservado.** O agente grava o próprio laudo final via `Write`; o hook verifica papel, obra e caminho resolvido nas ferramentas de escrita guardadas. O wrapper recusa a saída do Codex em `final/`. O cobrador verifica arquivo, identidade e digest. A leitura completa pelo Opus é parte do rito, e escrita via Bash fica fora dessa prova mecânica. A conferência do aval pertence ao censo antes da vaga. `.claude/agents/verificador.md:8`, `.claude/skills/cura-e-selos/SKILL.md:38–57`, `bin/disjuntor.py:2592–2606`, `:2643–2689`, `:3795–3833`, `bin/codex_pergunta.sh:244`, `:669`.
- **O furo é a revisão efetivamente executada.** O hook instalado delega por caminho fixo à principal. `git merge --no-ff --no-commit` pode colocar os arquivos candidatos nesse caminho antes de o hook abrir `commit_msg.sh`, `disjuntor.py`, `mao_unica.py` e a fronteira do wrapper. O caminho do hook comprova a localização, sem fixar os bytes. A menor ancoragem durável é o ponto que o **Code controla antes da aplicação** selecionar a revisão aprovada e carregar dela a cadeia julgadora, com o índice candidato como entrada. Para o primeiro pouso, use o cobrador anterior para o digest de `bin/`, aplique o rito pétreo completo e confira a igualdade da árvore aprovada com a árvore efetiva. Se a árvore mudar, a aprovação precisa corresponder à nova árvore. Preserve o pouso em merge `--no-ff`; a porta atual só roda com `MERGE_HEAD`. `bin/hooks.sh:12–15`, `:73–83`, `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:2395–2403`, `:2472–2477`, `:2504–2529`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`.

## 5. Matriz de aceitação

Para os casos de escrita abaixo, **aceita** significa cópia limpa na entrada, alteração regular e inventário final aceito. Uma alteração já presente antes do GO dá rc 2; uma alteração proibida descoberta no fim dá rc 3. Os casos de merge seguem o rito independentemente de quem construiu. `bin/codex_pergunta.sh:735–741`, `:1039–1045`, `:1122–1145`, `CLAUDE.md:297–302`.

| Caso | Resposta depois da virada |
|---|---|
| Qualquer um dos dez itens | Codex aceita e a porta pode commitar na `wt`. Merge pelo rito pétreo. `CLAUDE.md:297–302`, `bin/codex_pergunta.sh:297`, `:620–638`. |
| `deploy.sh` ou `raspar_publico.py` | Codex recusa. Opus construtor elegível para o residual, com revisão final independente. `CLAUDE.md:297–302`, `bin/disjuntor.py:4066–4116`. |
| Selo exclusivo residual | Codex recusa. `test_relato_publica_claude_md.sh` é um exemplo pelo raspador. `bin/tests/test_relato_publica_claude_md.sh:3`, `bin/codex_pergunta.sh:294–302`, `CLAUDE.md:297–300`. |
| Selo misto | Codex aceita e o merge segue o rito pétreo. `test_wrapper2_lista_fechada.sh` nomeia ambos os lados. `CLAUDE.md:297–302`, `bin/tests/test_wrapper2_lista_fechada.sh:3`, `:18–19`. |
| Selo novo | Julgar pelo blob candidato: só residual recusa, transferido ou misto aceita como pétrea, sem menção segue a regra ordinária de `bin/`. Um selo ainda inexistente, sozinho no brief, segue sem abrir Opus pela leitura atual de `ARQUIVOS:`. `bin/codex_pergunta.sh:297–302`, `:347–357`, `bin/disjuntor.py:4104–4113`, `CLAUDE.md:297–302`. |
| Selo apagado ou esvaziado | A classe vem também do blob-base. Residual exclusivo recusa; transferido ou misto mantém o rito pétreo. A deleção na entrega encadeada passa ainda pela guarda de deleção do commit. `bin/codex_pergunta.sh:345–357`, `bin/tests/test_codex_pergunta.sh:494–497`, `bin/commit_so_o_declarado.sh:29–37`, `CLAUDE.md:297–302`. |
| `CLAUDE.md` da raiz / aninhado | Raiz aceita e entra em `--encadeia`. `app/CLAUDE.md` continua recusado por `p_claudemd`. `bin/codex_pergunta.sh:285`, `:620–638`, `bin/tests/test_codex_pergunta.sh:987`, `x_corte_0945.txt:1`. |
| `.claude/` da raiz / aninhado | Arquivo regular sob a `.claude/` da raiz aceita e entra em `--encadeia`. `app/.claude/settings.json` continua recusado por `p_claude`. Um arquivo irmão da raiz continua fora por `p_fora`. `bin/codex_pergunta.sh:286–291`, `:620–638`, `bin/tests/test_codex_pergunta.sh:492–493`, `:988`, `x_aval.txt:1`. |
| `.git*`, `crons.py`, `models/` | `.git*` em qualquer nível continua recusado ao Codex e sujeito ao rito pétreo. `app/config/crons.py` e qualquer segmento `models/` continuam recusados ao Codex e elegíveis ao Opus. `models.py` segue sua regra atual. `bin/codex_pergunta.sh:275–287`, `bin/disjuntor.py:3917`, `CLAUDE.md:279–302`. |
| Symlink | Destino gravável redirecionado falha no pre-check ou na revalidação. Link tocado no diff final dá rc 3, inclusive em destino transferido. `bin/codex_pergunta.sh:360–365`, `:646–651`, `:1039–1045`, `:1125–1145`, `bin/tests/test_codex_pergunta.sh:1016–1017`. |
| Despacho do Opus | Em obra nova, brief só de transferidos, selo misto ou raiz recém-entregue nega Opus **construtor**. Caminho residual elegível abre com `wt-*` e modelo certo. Preserve a transição expressa para obras pré-0950. O Opus final abre pelo papel de verificar. `CLAUDE.md:244–249`, `:297–305`, `bin/disjuntor.py:4066–4116`. |
| Merge isolado de `CLAUDE.md`, `.claude/` ou `.gitignore` | Cada um é MÃO ÚNICA. Sem recibo correto, rc 5 no disjuntor; com recibo de cada obra, segue ao B3. Um B3 armado segura o merge. `CLAUDE.md:294–302`, `bin/disjuntor.py:2395–2417`, `:2549–2589`. |
| Chamada em voo | Preserva a política com que começou, desde que a revisão dos leitores tardios também seja preservada até a conclusão. Na janela proposta, as antigas terminam antes da troca e as novas abrem depois do pouso. `bin/codex_pergunta.sh:270–367`, `:1034–1039`, `:1125`, `:1186–1194`, `bin/commit_msg.sh:14–41`. |

## 

[truncado em 20000 de 26422 caracteres]

## 17/12 00:50 · sessao 31e4f1c1c207 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: verde | proximo: seguir a fila com opus após cumprir AVAL-CONFERIDO, se exigível | onde: CLAUDE.md:223 [nao verificado]

1. **Sim.** Só mudou a frase sobre divergências. O item 6 fica resolvido: divergência respondida pela lei se corrige e se registra no RELATO. Só lacuna real ou caso que exige `!` sobe ao Ronald. `x_aval_original.txt:1`, `x_aval_corrigido.txt:1`, `CLAUDE.md:219`, `CLAUDE.md:225`.

2. **Não sobra ordem contrária à regra escrita.** O `corte Ronald` substitui a espera pelo comboio, mantém a prioridade da PAR e preserva o rito da pétrea: opus constrói esta obra, com MÃO ÚNICA, opus final completo e `APROVA-DIFF` antes do merge. `x_aval_corrigido.txt:1`, `CLAUDE.md:210`, `CLAUDE.md:299`, `CLAUDE.md:301`, `CLAUDE.md:304`, `app/docs/BACKLOG.md:3352`.

Estado da fila, chamadas em voo, janela de pouso e prova da chamada real com recibo: [nao verificado]. [nao verificado]

## 17/12 00:50 · sessao e05a1214908a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: medir os dois mutantes de mtime | onde: bin/tests/test_rc_sem_colher.sh:1487

1. **Bloqueio anterior resolvido.** Atrase a consulta de entrada em 1,2 s, publique `rc=0` e faça o `ps` da segunda consulta falhar com `rc=1` após 2,2 s. Mesmo que o `atexit` grave a segunda linha, `_espera_acorda` devolve `1` e os dois casos falham. `bin/rc_sem_colher.py:741` `bin/disjuntor.py:3932` `bin/tests/test_rc_sem_colher.sh:1061` `bin/tests/test_rc_sem_colher.sh:1067` `bin/tests/test_rc_sem_colher.sh:1076` `bin/tests/test_rc_sem_colher.sh:1092`
2. **Demais chamadores preservados.** `vence`, `vence_ctime`, `rc1` e `dois_rc` continuam decidindo pelo tempo e pela saída. `bin/tests/test_rc_sem_colher.sh:1105` `bin/tests/test_rc_sem_colher.sh:1115` `bin/tests/test_rc_sem_colher.sh:1172` `bin/tests/test_rc_sem_colher.sh:1190`
3. **Os dois ramos estão cobertos.** O rename troca o recibo de `10:00` pelo de `10:10 rc=7`. `mtime-do-stat-rrc` conserva `10:00` no ramo de `r.rc`; `mtime-do-stat` faz o mesmo no ramo de `b.rc`. Cada um derruba a asserção correspondente. `bin/tests/test_rc_sem_colher.sh:297` `bin/tests/test_rc_sem_colher.sh:363` `bin/tests/test_rc_sem_colher.sh:1487` `bin/rc_sem_colher.py:255`

Execução dos selos e dos mutantes nesta revisão, hash Git e ocorrência em produção [nao verificado].

## 17/12 00:49 · sessao efbfaf1d9060 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: aguardar o pouso da PAR para integrar a fatia 1 | onde: x_aval.txt:5 [nao verificado]

**BLOQUEIO**

1. A c7 fecha o bloqueio da c6 nos três caminhos. Na reabertura, a porta relê a linha sob trava na mesma instância, atualiza e grava `status` e devolve esse objeto ao Resolver e ao Haiku. Isso cobre a instância que já estava em memória com o valor antigo. O vigia já seleciona só aprovadas. `app/ponto/services/ausencia.py:88,1146,1160,1517,1535,1543` `app/ponto/services/veredito_celula.py:538` `app/core/views_ia.py:1009` `app/ponto/services/vigia_ausencia.py:56`

2. O filtro preserva os avisos pedidos. O brief exige abono já aprovado, e a consulta ainda exige efeito `ABONA`, exclui férias e usa as batidas apuráveis do turno. `x_brief.md:7` `app/ponto/services/ausencia.py:251,261,267`

3. A c8 carrega todos os campos usados da ausência. `efeito` usa o `tipo` já carregado. A mudança fica na projeção do SELECT, com os mesmos valores de `n`, ocorrências e frases. `app/ponto/models.py:854` `app/ponto/services/vigia_ausencia.py:56,63,66,73`

4. Na criação, Resolver e Haiku pedem `aprovada`, e `_lancar_ausencia` grava esse valor. Na reabertura, `estado_inicial` escolhe a espera e `mudar_estado` a grava. A consulta e o vigia usam o mesmo literal gravado. A prévia do Haiku ainda promete aprovação em texto fixo, inclusive quando a confirmação reabre em espera. `app/ponto/services/veredito_celula.py:505` `app/ponto/services/checar_ausencia.py:46` `app/ponto/services/ausencia.py:619,1083,1160,1527` `app/core/views_ia.py:952` `app/ponto/services/ausencia.py:253` `app/ponto/services/vigia_ausencia.py:56`

5. Pelo código, os REDs da c7 confirmam o mesmo PK reaberto em espera e a batida apurável antes de checar a ausência do aviso. O da c8 confirma a ocorrência antes de procurar a recarga por PK. O recorte lista as três falhas esperadas nos mutantes. A asserção exata que falhou em cada execução fica [nao verificado]. `app/ponto/tests/test_veredito_view.py:143` `app/core/tests/test_haiku_cirurgico.py:169` `app/ponto/tests/test_a6_vigia_familia_ausencia.py:247` `x_red.txt:12`

**FILA**

Os quatro itens seguem para a fatia 2: custo das consultas e reflexo nos totais, resumo semanal que compara só os números, cobertura do corte de calendário e rótulos antigos. Dano em produção [nao verificado]. `app/ponto/turnos.py:3167` `app/ponto/services/vigia_ausencia.py:244` `app/pautas/semanal.py:245` `app/ponto/tests/test_veredito_view.py:16,38` `app/api/views_mensageria.py:1445` `app/config/crons.py:790`

## 17/12 00:46 · sessao 460a3cf590ca · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a devolucao automatica ao chat e reconferir o aval | onde: CLAUDE.md:218

1. **Fatos do aval.** O BACKLOG confere na linha **3348**: faltam wrapper, disjuntor e selo. A recusa também confere em `bin/codex_pergunta.sh:357`: a lista ainda inclui o próprio wrapper, o disjuntor e `bin/deploy.sh`, e alcança o selo misto. Os três caminhos nomeados ficam em `bin/`, sem interseção com o recorte `app/` descrito no anexo. O cruzamento dos diffs reais em voo fica **[nao verificado]**. `app/docs/BACKLOG.md:3348`, `bin/codex_pergunta.sh:294–302`, `bin/codex_pergunta.sh:355–366`, `x_aval.txt:1`.

   A cópia registra o pouso separado do INTERVALO em 13/12. A espera antiga ainda está escrita na cláusula e no BACKLOG. A nova ordem do `corte Ronald` é o que substitui essa espera. O `PROXIMO` da obra, o estado do vivo e a falta de data da PAR ficam **[nao verificado]**. `app/docs/BACKLOG.md:2938`, `app/docs/RELATO.md:4261–4265`, `CLAUDE.md:204–211`, `CLAUDE.md:303–305`, `app/docs/BACKLOG.md:3348`.

2. **Quem constrói até o pouso.** O **opus** constrói esta virada. É a continuação da obra 0945, que já constava em construção no registro do 0950. A cláusula mantém o opus nas obras abertas antes do 0950 e põe o pouso do wrapper como pré-requisito da parte entregue ao Codex nas obras novas. Depois da virada, nessa parte transferida, o opus faz a conferência. O rito já exige MÃO ÚNICA, opus final completo e `APROVA-DIFF` antes do merge. A instrução do aval que conflita com a regra escrita é a devolução automática ao chat, tratada no item 6. `app/docs/CORTES.md:681–682`, `CLAUDE.md:297–305`, `.claude/skills/codex-e-agentes/SKILL.md:24–38`.

3. **Os quatro bloqueios continuam na cópia.**

   | Bloqueio | O que o código ainda faz |
   |---|---|
   | **1. Construção** | O inventário recusa os caminhos pétreos. A escrita do executor e a entrega por `--encadeia` só abrangem `app/` e `bin/`, deixando `CLAUDE.md` e `.claude/` fora desse fluxo. O disjuntor ainda usa a lista atual para admitir opus construtor. `bin/codex_pergunta.sh:283–302`, `bin/codex_pergunta.sh:618–631`, `bin/codex_pergunta.sh:1068–1079`, `bin/disjuntor.py:4095–4116`. |
   | **2. MÃO ÚNICA** | Uma edição isolada de `CLAUDE.md` pode cair em MÃO DUPLA. O B3 registra aviso e libera nessa classe, e a ACORDA usa o mesmo juiz para decidir o passo de verificação. `bin/mao_unica.py:199–237`, `bin/disjuntor.py:2395–2407`, `bin/acorda.py:85–104`. |
   | **3. Recibo** | O gatilho mecânico cobre `bin/` e `migrations/`. Um merge só de `CLAUDE.md`, `.claude/settings.json` ou `.gitignore` fica sem cobrança mecânica. A cláusula já exige o recibo por conduta. `bin/disjuntor.py:2477–2478`, `bin/disjuntor.py:2488–2499`, `bin/disjuntor.py:2549–2561`, `.claude/skills/codex-e-agentes/SKILL.md:28–35`. |
   | **4. Revisão aprovada da guarda** | O disjuntor lê `PROIBIDOS` e `JUIZ-FECHADA` do wrapper vizinho no filesystem. O hook delega por caminho fixo, e o cobrador também é carregado do disco. Falta fixar a política e o cobrador na revisão já aprovada para julgar a candidata. `bin/disjuntor.py:3991–4021`, `bin/hooks.sh:12–15`, `bin/hooks.sh:75–80`, `bin/commit_msg.sh:14–20`, `bin/commit_msg.sh:33–41`. |

   **Há trabalho além dos três arquivos.** O bloqueio 2 alcança `bin/mao_unica.py`, o juiz compartilhado pelo merge e pela ACORDA. O bloqueio 4 pode alcançar `bin/commit_msg.sh` e `bin/hooks.sh`, conforme o ponto escolhido para fixar a revisão aprovada. Essas mudanças cabem em “com os 4 bloqueios resolvidos”, dentro do efeito pedido para esta obra. `x_aval.txt:1`, `CLAUDE.md:31–32`, `CLAUDE.md:301–302`, `bin/disjuntor.py:2400–2403`, `bin/acorda.py:85–89`, `bin/commit_msg.sh:33–41`, `bin/hooks.sh:75–80`.

4. **Selo misto.** A exclusão dos selos que **só** nomeiam deploy ou raspador deixa o misto do lado entregue ao Codex. A cláusula já diz “inclusive o misto”. `test_wrapper2_lista_fechada.sh` é um exemplo: nomeia os dois excluídos e também itens transferidos. O wrapper atual ainda o recusa. A aceitação real do selo e a recusa de `bin/deploy.sh` após a virada ficam **[nao verificado]**. `CLAUDE.md:297–299`, `bin/tests/test_wrapper2_lista_fechada.sh:18–35`, `bin/codex_pergunta.sh:294–302`, `bin/codex_pergunta.sh:355–366`.

5. **Construir em cópia e pousar depois.** Sim. Pelo novo corte, o opus pode construir em cópia no encaixe depois da fatia 1 e antes das fatias 2 a 4, preservando a prioridade total da PAR. O pouso é próprio de instrumento, com a árvore certificada e sem interromper chamada em voo. O cumprimento da fatia 1, a vaga e a janela de pouso ficam **[nao verificado]**. `x_aval.txt:1`, `CLAUDE.md:33–34`, `CLAUDE.md:204–211`, `app/docs/BACKLOG.md:3352`, `app/docs/LEIS.md:133`, `.claude/skills/raias-e-pouso/SKILL.md:36–49`, `.claude/skills/fila-e-dossie/SKILL.md:19–21`.

6. **“Divergência volta ao chat”.** A LEI-PELO-CODEX manda corrigir e registrar a divergência que a lei escrita já resolve. Lacuna real sobe como `lei:` no topo do RELATO, com números e as fontes candidatas. Os casos que exigem `!` seguem a porta própria. Quando `AVAL-CONFERIDO` for exigível, o texto corrigido pede reconferência verde com prova da chamada real e recibo válido, ou dispensa literal do Ronald. `CLAUDE.md:189–203`, `CLAUDE.md:218–226`. [nao verificado]

## 17/12 00:44 · sessao 7d80446a2cfe · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: exigir rc 0 do juiz no laço e preservar o status da espera | onde: bin/tests/test_rc_sem_colher.sh:1058

**BLOQUEIA — Os dois casos ainda podem dar verde sem um veredito válido no laço.** Entrada concreta: publique o `rc=0`, faça a consulta de entrada levar 1,2 s e o `ps` da segunda consulta falhar com rc 1 aos 3 s do laço. A exceção roda o `atexit` e grava a segunda linha. A espera sai com erro, mas `_espera_acorda` descarta esse status. Com mais de 4 s medidos e sem o nome da obra na saída, ambos os casos passam. `bin/rc_sem_colher.py:741` `bin/tests/test_rc_sem_colher.sh:1058` `bin/tests/test_rc_sem_colher.sh:1065` `bin/tests/test_rc_sem_colher.sh:1074` `bin/tests/test_rc_sem_colher.sh:1089` `bin/disjuntor.py:3932`

- **Item 2.** O cenário anterior, em que o teto mata a segunda consulta antes da leitura, agora deixa só uma linha e derruba o caso. Uma vez registrado, o `atexit` roda na saída normal e na exceção Python não tratada. Se o SIGTERM chega antes do callback, ele não roda. Se chega depois da gravação, a linha já conta. `bin/tests/test_rc_sem_colher.sh:1083` `bin/tests/test_rc_sem_colher.sh:1089` `bin/disjuntor.py:3930`
- **Relógio.** A publicação continua com 179 s em T e 181 s em T+2. `vence` mede a segunda consulta no laço, `vence_ctime` mede a entrada da espera seguinte e os casos de saída fazem uma consulta por fixture. `bin/tests/test_rc_sem_colher.sh:1091` `bin/tests/test_rc_sem_colher.sh:1099` `bin/tests/test_rc_sem_colher.sh:1109` `bin/tests/test_rc_sem_colher.sh:1146`
- **Mutantes.** O delta preserva as mutações. A falsa morte de `encadeado-desligado-espera` segue possível se o produtor atrasar até sobrar só uma consulta. O executor aceita qualquer falha do caso. `x_so_a_cura.patch:5` `bin/tests/test_rc_sem_colher.sh:1065` `bin/tests/test_rc_sem_colher.sh:1354` `bin/tests/test_rc_sem_colher.sh:1496`

Hash Git, execução dos selos e ocorrência em produção [nao verificado].

## 17/12 00:40 · sessao 2367ce86d433 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: testar com a porta real e exigir o retorno do juiz no laço | onde: bin/tests/test_rc_sem_colher.sh:1088

### BLOQUEIA

1. **A pergunta ausente foi curada. A porta falsa ainda muda o veredito dos casos 20 e 21.** A fixture agora cria `r.q.md` e o duplo exige leitura. Uma entrada concreta é `CODEX_TIMEOUT=0` no ambiente do selo. A ACORDA repassa a variável, o duplo produz `FIM 0` e a porta real recusa com `rc=2`, derrubando a asserção de `FIM 0` dos dois casos. [bin/tests/test_acorda.sh:87] [bin/tests/test_acorda.sh:125] [bin/acorda.py:353] [bin/codex_pergunta.sh:159] [bin/tests/test_acorda.sh:885] [bin/tests/test_acorda.sh:933]

2. **As duas esperas ainda podem dar verde sem o juiz do laço ler o zero.** Se a entrada ficar suspensa logo após escrever em `consultas`, o produtor pode publicar antes da primeira leitura, como no laudo anterior. O `sleep 1` continua antes da publicação. Se a segunda consulta registrar a partida e for interrompida pelo teto de 4 s antes de ler o recibo, os casos aceitam a contagem de duas e a ausência da obra na saída. Se o produtor atrasar até depois do teto, só há uma consulta e os dois controles podem ficar vermelhos. [bin/tests/test_rc_sem_colher.sh:911] [bin/tests/test_rc_sem_colher.sh:1057] [bin/tests/test_rc_sem_colher.sh:1064] [bin/tests/test_rc_sem_colher.sh:1073] [bin/tests/test_rc_sem_colher.sh:1088] [bin/disjuntor.py:3929] [bin/rc_sem_colher.py:1177] [nao verificado]

**Força dos mutantes.** O delta preserva os mutantes. A nova contagem pode dar uma falsa morte a `encadeado-desligado-espera` quando o produtor atrasa e só há uma consulta. O executor do mutante aceita qualquer falha do caso como morte. [x_so_a_cura.patch:19] [bin/tests/test_rc_sem_colher.sh:1065] [bin/tests/test_rc_sem_colher.sh:1353] [bin/tests/test_rc_sem_colher.sh:1495]

Execução dos casos e mutantes e ocorrência em produção **[nao verificado]**.

## 17/12 00:39 · sessao 2b70aba93591 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | proximo: decidir como materializar a candidata limpa em copia | onde: bin/commit_msg.sh:33

1. **Ambos alcançam commits de merge em cópia.** O hook dispara com `MERGE_HEAD`, em toda worktree, sem testar a branch. Cobra primeiro `APROVA-DIFF` se o diff traz `bin/` ou migrations (rc 5). Depois, em mão única, B3 armado recusa (rc 3). O aval de 29/11 registrou o recorte por primeiro pai `main`, mas o hook lido não o aplica. `bin/commit_msg.sh:2–5,33–41` · `bin/disjuntor.py:2395–2417,2492–2499,2588` · `app/docs/PROMPTS.md:3302`

2. **LACUNA.** A lei manda juntar em cópia e pousar a árvore que a inteira certificou, com `cmp` antes do commit. A skill documenta que rebase, cherry-pick e commit comum ficam fora dessa cobrança. Permissão ou proibição geral de squash, rebase ou cherry-pick **para montar essa candidata** [nao verificado]. Há aval nominal de squash na CATRACA. `app/docs/LEIS.md:135` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `.claude/skills/codex-e-agentes/SKILL.md:35` · `app/docs/PROMPTS.md:3539`

   - **Junção sem commit em cópia, para `pre-opus`.** Custo: a foto só incorpora mudanças em `app/`, a certificação de pouso exige cópia limpa e a foto alcançável sem `OBRA:` impede a soltura automática do B3 se tiver a mesma árvore. `bin/suite.sh:578–582,607–636,790–795` · `bin/disjuntor.py:1550–1558`
   - **Commit de ensaio de um pai em cópia limpa, se decidido para o caso.** Custo: provar por `cmp` que reproduz a junção e manter o vínculo da árvore com `OBRA:`. A pista confere o SHA da candidata. `.claude/skills/raias-e-pouso/SKILL.md:41–42` · `bin/disjuntor.py:1523–1533` · `bin/pista_certifica.sh:54–56`

3. **O merge na main continua julgado.** O hook passa o `write-tree` do índice. Na soltura vinculada por ACHADO, **`bin/disjuntor.py:2427`** compara a árvore gravada com a aprovada, fora de `app/docs/`. O `APROVA-DIFF` recalcula `HEAD → árvore gravada`, com a mesma exclusão, e exige o digest no laudo de cada obra. `bin/commit_msg.sh:20,39` · `bin/disjuntor.py:2427–2434,2488–2499,2559,2573–2578`

## 17/12 00:34 · sessao 1b421d70b838 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: exercitar a porta real no caso 21 e corrigir a espera e o recorte dos selos | onde: bin/tests/test_acorda.sh:85

### BLOQUEIA

1. **Caso 21 pode dar verde com uma chamada que a porta real recusaria.** A troca da asserção está correta para o novo contrato. Com aceite e diff legível, mão única deve dar GO ao verificador e devolver o recibo à sessão. O teste prova esse GO, mas passa `r.q.md` sem criá-lo. O duplo ignora a pergunta e grava um `.id` literal. O wrapper real sairia com `rc=2` por pergunta ilegível. O caso 20 usa o mesmo duplo. [bin/rc_sem_colher.py:605] [bin/tests/test_acorda.sh:85] [bin/tests/test_acorda.sh:123] [bin/tests/test_acorda.sh:925] [bin/codex_pergunta.sh:123] [nao verificado]
2. **A espera ainda publica por atraso fixo.** `caso_espera_pendente` ganhou a contagem de consultas, mas o produtor publica depois de `sleep 1`, sem aguardar a consulta de entrada. Com a entrada atrasada, as duas consultas podem ver o recibo já pronto. O brief pede sincronização por evento. [bin/tests/test_rc_sem_colher.sh:1054] [bin/tests/test_rc_sem_colher.sh:1066] [x_brief.md:18]
3. **O recorte pode dar verde indevido.** Em `test_acorda.sh`, um nome inexistente comum falha, mas uma função Bash exportada `caso_inexistente` que retorna 0 é aceita como caso. No outro selo, zero correspondências falha, porém os argumentos `'caso_orfao caso_colhido' inexistente` podem dar verde. `$*` mistura os argumentos e a contagem de dois itens mascara o nome inválido. [bin/tests/test_acorda.sh:1077] [bin/tests/test_rc_sem_colher.sh:1331] [bin/tests/test_rc_sem_colher.sh:1578] [nao verificado]

O **caso 4** mede a regra nova. Dois cron dão um GO, um par que compartilha gatilho ou lançador espera enquanto falta `FIM`, e depois um par distinto com alvo livre anda. O par original continua bloqueado com o mesmo recibo, mesmo após republicar o plano. Por nome, o inventário é **24→25** casos no ACORDA e **156→160** casos e **185→193** mutações explícitas no outro selo, além de um controle por caso. A troca de relógio no `test_colher_rc` substitui a regra antiga pelo teto contado do recibo tardio. [bin/tests/test_acorda.sh:308] [bin/tests/test_acorda.sh:342] [bin/tests/test_acorda.sh:1041] [bin/tests/test_rc_sem_colher.sh:1329] [bin/tests/test_rc_sem_colher.sh:1350] [bin/tests/test_rc_sem_colher.sh:1524] [bin/tests/test_colher_rc.sh:369]

### FILA

Os sete mecanismos do laudo anterior permanecem na cópia. A ocorrência das entradas abaixo em produção neste hash está **[nao verificado]**.

1. **Porta por caminho.** Trocar `bin/suite.sh` entre a confirmação e a abertura pelo Bash faz o GO abrir a versão nova. A intermediária também aceita cópia e saída sem vínculo com a obra e começa a trabalhar antes da guarda da pista. [bin/acorda.py:167] [bin/acorda.py:303] [bin/acorda.py:359] [bin/volta_intermediaria.sh:18] [bin/suite.sh:420]
2. **GO repetido.** Retirar da trilha as linhas completas da tentativa passa pela checagem do último `\n`. Com trilha íntegra, `FIM` sem saída seguido de regravação do gatilho dentro da janela também libera o par. [bin/acorda.py:296] [bin/rc_sem_colher.py:478] [bin/rc_sem_colher.py:535]
3. **Identidade do `FIM`.** Uma troca do `r.rc` antes da captura pode entrar na prova. Depois da captura, mesmos bytes e mtime conservam a identidade. A triagem também reabre o laudo por caminho. [bin/acorda.py:116] [bin/acorda.py:272] [bin/rc_sem_colher.py:312] [bin/rc_sem_colher.py:497]
4. **Corrida GO–`LANCADO`–`FIM`.** Um zero publicado antes de `LANCADO` pode acordar cedo. Morte antes de destacar o leitor pode deixar o `FIM` ausente. `FIM` de PID errado é ignorado, e zero de outro produtor no caminho esperado pode ficar calado até 180 s do mtime. Os novos casos cobrem o teto, `FIM ?` e vínculos trocados com trilha montada. [bin/acorda.py:361] [bin/rc_sem_colher.py:377] [bin/rc_sem_colher.py:655] [bin/tests/test_rc_sem_colher.sh:1111] [nao verificado]
5. **Legado.** Reserva antiga incompleta pode vetar o rearme indefinidamente. Sem plano reconhecido, `LANCADO` antigo pode calar zero substituído no mesmo segundo. Na cabeça, a própria CLI aceita plano fresco sobre zero de 40 min na fixture. Há registro de `LANCADO` legado em uso, mas o veto e a supressão nessa versão estão **[nao verificado]**. [bin/rc_sem_colher.py:535] [bin/rc_sem_colher.py:630] [bin/tests/test_colher_rc.sh:254] [app/docs/RELATO.md:512]
6. **V6 pela metade.** Se o produtor trocar `r.rc` após o primeiro `rename`, a segunda confirmação pode sair `rc=1` com o plano publicado e a marca ausente. O aceite ainda pode ser reutilizado para outro recibo do mesmo caminho, minuto e SHA. Na cabeça, basta um token de teste `ok` e o próprio gatilho serve como RED. [bin/colher_rc.py:166] [bin/colher_rc.py:190] [bin/rc_sem_colher.py:395] [bin/rc_sem_colher.py:605] [nao verificado]
7. **Espera vencida.** Plano em `T−179 s`, zero com `ctime` em `T−600 s` e nenhum `.rc` mais novo. A entrada cala, a pendência vence em `T+1 s` e o `find` impede a reconsulta. A espera pode terminar vazia com sucesso aos 300 s, cerca de **299 s após vencer**. Só uma nova consulta pode trazer a devolução. O caso novo usa marca artificial no futuro e teto de 4 s. [bin/disjuntor.py:3929] [bin/rc_sem_colher.py:646] [bin/tests/test_rc_sem_colher.sh:911] [bin/tests/test_rc_sem_colher.sh:1099]
8. **Provas pendentes.** Os casos 23–24 montam o plano à mão e provam o consumo pela ACORDA. A escrita pela porta do construtor fica **[nao verificado]**. Os oito blobs conferem com o diff e os dois `bash -n` passaram. HEAD da exportação, execução dos selos, mutantes mortos e tempo na jaula ficam **[nao verificado]**. [bin/tests/test_acorda.sh:982] [bin/tests/test_acorda.sh:1007] [x_diff.patch:1]

**Fora do diff.** O cron chama ACORDA a cada minuto. O disjuntor chama o juiz na espera e fornece o leitor de `.id`. A porta do construtor escreve o plano e `suite.sh` lê SHA e geração. Régua e bateria de host descobrem os selos pelo glob, com teto de 300 s na bateria. O rito chama a colheita e a espera, prepara o resumo e exige `--encadeia` do construtor. Chamadas externas do rito e leitores externos da trilha ficam **[nao verificado]**. [app/config/crons.py:346] [bin/disjuntor.py:1562] [bin/disjuntor.py:3929] [bin/codex_pergunta.sh:591] [bin/suite.sh:420] [bin/regua.sh:138] [bin/suite_impacto_host.sh:7] [bin/rito.py:41] [nao verificado]

A leitura foi estática e incluiu janelas acima do limite em [bin/rc_sem_colher.py:478] e [bin/tests/test_rc_sem_colher.sh:1043].

## 17/12 00:31 · sessao 666a9518d032 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4

**BLOQUEIA**

1. **Motivo ainda pode dar verde sem rodar nenhum item.** O diretório `sha_vazio.out` do laudo anterior agora dá `SEM VEREDITO`. Mas, se o chamador usar `bash -C bin/tests/test_suite_motivo.sh`, a primeira abertura cria cada `.out` e a segunda é recusada pelo `noclobber`. O próprio selo faz as duas aberturas, ignora a segunda falha e publica `OK`. Uso de `-C` na bateria real [nao verificado]. `bin/tests/test_suite_motivo.sh:47`, `bin/tests/test_suite_motivo.sh:397`, `bin/suite_impacto_host.sh:25`
2. **O rito escrito ainda deixa os 178 mutantes de fora.** O CODEX-UPDATE pede os dois selos nomeados verdes com o 0.177.3 no `PATH`, mais chamadas reais de leitura, sonda e construtor em cópia descartável, com `host=0` e leitura provada. Após o comboio PAR+INTERVALO, pede a troca pelo pacote completo, reversão para 0.170.0 em um comando e uma fumaça. Quem segue os dois nomes pode obter dois verdes sem rodar os mutantes. O lista-fechada só chama `SO_CASOS`, e a tabela de `CODEX_SELO_MUTANTES_LOG` só sai na parte irmã. `app/docs/CORTES.md:676`, `app/docs/LEIS.md:149`, `bin/tests/test_wrapper2_lista_fechada.sh:70`, `bin/tests/test_codex_pergunta.sh:1354`, `bin/tests/test_codex_pergunta.sh:1531`, `bin/tests/test_codex_pergunta.sh:1616`

**Junção.** A lista fechada exige as duas irmãs. A bateria e a régua executam ambas pelo glob, chamando `bash` mesmo para a irmã do disjuntor. A volta chama a bateria por impacto no meio e sempre em pre-opus ou pouso. O estouro de teto reconhecido pela bateria chega como 71. `bin/tests/test_wrapper2_lista_fechada.sh:42`, `bin/tests/test_wrapper2_lista_fechada.sh:45`, `bin/suite_impacto_host.sh:8`, `bin/suite_impacto_host.sh:27`, `bin/regua.sh:138`, `bin/suite_impacto.py:213`, `bin/suite_impacto.py:302`, `bin/suite.sh:277`, `bin/volta_intermediaria.sh:75`

**FILA**

1. **Codex.** O `$T/item` já sem escrita do laudo anterior agora derruba o filho antes do caso. Ainda há duas aberturas e a segunda pode falhar sem marcar o caso vermelho. Produtor dessa mudança entre as aberturas no uso normal [nao verificado]. `bin/tests/test_codex_pergunta.sh:1579`, `bin/tests/test_codex_pergunta.sh:1583`, `bin/tests/test_codex_pergunta.sh:1595`
2. **Inventário.** Tirar `sonda` de `PAPEIS`, ou `sha_vazio` do inventário e da chamada, reduz a própria expectativa. Uma irmã trocada por `exit 0` também passa se chamada sozinha, embora o original recuse o arquivo alterado. `bin/tests/test_codex_pergunta.sh:23`, `bin/tests/test_codex_pergunta.sh:1318`, `bin/tests/test_codex_pergunta.sh:1545`, `bin/tests/test_suite_motivo.sh:29`, `bin/tests/test_suite_motivo.sh:297`
3. **Filhos.** Motivo descarta os status de `wait` e aceita o `.ver` publicado. No Codex, a afinidade pode falhar com aviso e matar o filho antes de `touch "$T/solta"` pode deixar o neto esperando. SHA e tempos na jaula [nao verificado]. `bin/tests/test_suite_motivo.sh:45`, `bin/tests/test_suite_motivo.sh:389`, `bin/tests/test_codex_pergunta.sh:29`, `bin/tests/test_codex_pergunta.sh:305`, `bin/tests/test_codex_pergunta.sh:311`, `bin/tests/test_codex_pergunta.sh:1592`
4. **Volta.** Cópia suja já dá rc 1 antes da bateria e do recorte. A porta publica `VOLTA_VERMELHA` mesmo sem veredito de teste nesse caminho. `bin/tests/test_suite_impacto.py:837`, `bin/suite_impacto.py:292`, `bin/volta_intermediaria.sh:89`

| proximo: abrir a saída uma vez por item e incluir a irmã no rito por nome | onde: bin/tests/test_suite_motivo.sh:47, app/docs/CORTES.md:676

## 17/12 00:26 · sessao bf525e9182d2 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3

**BLOQUEIA**

1. **Motivo pode dar `OK` sem chamar o item.** Se `$TP/v/sha_vazio.out` for um diretório, o redirecionamento impede a chamada, `falhou` fica em zero e o fecho aceita o `OK`. Os `wait` também descartam o status de um filho que falhe depois de publicar o veredito. `bin/tests/test_suite_motivo.sh:42`, `bin/tests/test_suite_motivo.sh:296`, `bin/tests/test_suite_motivo.sh:388`
2. **Codex pode certificar a saída do item anterior.** Se `$T/item` ficar legível e sem permissão de escrita depois de um caso verde, o próximo caso nem entra na função. O filho ainda consegue copiar a saída velha e publicar `VERDE`. Na rodada de mutantes, um `FALHA` velho pode virar `MORTO` para o próximo mutante. `bin/tests/test_codex_pergunta.sh:1570`, `bin/tests/test_codex_pergunta.sh:1579`, `bin/tests/test_codex_pergunta.sh:1605`
3. **O rito por nome perdeu os mutantes.** O roteiro do CODEX-UPDATE chama só o original e o lista-fechada. Ambos podem sair verdes sem executar os 178 mutantes. `CODEX_SELO_MUTANTES_LOG=… bash bin/tests/test_codex_pergunta.sh` também deixou de gravar a tabela. Para obtê-la, a chamada agora passa pela irmã. `app/docs/CORTES.md:676`, `app/docs/LEIS.md:149`, `bin/tests/test_wrapper2_lista_fechada.sh:69`, `bin/tests/test_codex_pergunta.sh:1616`, `bin/tests/test_codex_pergunta_mutantes.sh:5`

**Laudo anterior.** Exportar `CODEX_SELO_PARTE=mutantes` perdeu efeito. Irmã ausente ou com `exit 0` antes do `exec` dá vermelho no original. Remover `_vivo_juiz` dá vermelho no pai, embora o item ainda possa gravar `OK`. Morte antes de publicar o `.ver` dá vermelho nos dois selos. `p_link` e `w2_abre_pendente` agora criam o alvo antes do link. `bin/tests/test_codex_pergunta.sh:20`, `bin/tests/test_suite_motivo.sh:44`, `bin/tests/test_suite_motivo.sh:396`, `bin/tests/test_codex_pergunta.sh:1610`, `bin/tests/test_codex_pergunta.sh:707`, `bin/tests/test_codex_pergunta.sh:1032`

**Chamadores.** Bateria e régua chamam os três arquivos por glob. O lista-fechada exige a irmã e segue chamando o original por `SO_CASOS`, com rc 3. A irmã limpa `SO_CASOS` e passa `--mutantes`. `SELO_MOTIVO_GUARDA_T` segue imprimindo e preservando a pasta. `bin/suite_impacto_host.sh:8`, `bin/regua.sh:138`, `bin/tests/test_wrapper2_lista_fechada.sh:42`, `bin/tests/test_wrapper2_lista_fechada.sh:69`, `bin/tests/test_codex_pergunta_mutantes.sh:5`, `bin/tests/test_suite_motivo.sh:15`

**FILA**

1. Apagar `sonda` de `PAPEIS`, ou apagar `sha_vazio` do inventário e da chamada, encolhe a própria expectativa. `bin/tests/test_codex_pergunta.sh:1318`, `bin/tests/test_codex_pergunta.sh:1545`, `bin/tests/test_suite_motivo.sh:29`, `bin/tests/test_suite_motivo.sh:296`
2. A afinidade pode falhar com aviso e a execução segue. Matar o filho de `revalida` antes de `touch "$T/solta"` pode deixar o neto esperando. `bin/tests/test_codex_pergunta.sh:29`, `bin/tests/test_codex_pergunta.sh:305`, `bin/tests/test_codex_pergunta.sh:311`, `bin/tests/test_codex_pergunta.sh:1592`, `bin/tests/test_suite_motivo.sh:39`
3. O comentário promete vermelho nas duas partes, mas trocar a chamada da irmã por `exit 0` a deixa verde quando chamada sozinha. Os 60 s das sondagens somam só os `sleep`, com `grep` e escalonamento por fora. `bin/tests/test_codex_pergunta_mutantes.sh:4`, `bin/tests/test_codex_pergunta.sh:23`, `bin/tests/test_codex_pergunta.sh:196`, `bin/tests/test_codex_pergunta.sh:308`

Inventário da cópia `[4 papéis, 171 casos, 178 mutantes]` no Codex e `[2 controles, 42 mutantes]` no motivo. Teto de 300 s preservado. SHA e tempos na jaula [nao verificado]. `bin/tests/test_codex_pergunta.sh:1305`, `bin/tests/test_codex_pergunta.sh:1318`, `bin/tests/test_codex_pergunta.sh:1354`, `bin/tests/test_suite_motivo.sh:28`, `bin/tests/test_suite_motivo.sh:400`, `bin/suite_impacto_host.sh:9`

| proximo: exigir execução antes de aceitar veredito e incluir a irmã no rito por nome | onde: bin/tests/test_suite_motivo.sh:42

## 17/12 00:24 · sessao 3dd1f303279a · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: preservar o “nao sei” para FD ilegível sem prova de ausência do vínculo | onde: bin/disjuntor.py:582

**BLOQUEIA**

- **Anterior 1.** Um processo persistente do mesmo UID pode abrir a saída no FD 1 ou 2 depois de nascer e permanecer não dumpável, como o `_opaco` do teste. O corte descarta esse PID pela idade e pode disparar o B1, contrariando a decisão 5. O corte entra neste diff, cujo RED usa `a1c1fca06`. Ocorrência em produção [nao verificado]. `bin/tests/test_disjuntor.sh:364`, `bin/disjuntor.py:582`, `bin/disjuntor.py:602`, `bin/disjuntor.py:690`, `x_brief.md:22`, `x_diff.patch:5`, `x_red.txt:2`.

**Conferidos**

- **Anterior 3, corrigido.** O selo cita `bin/disjuntor.py`, a regex o inclui e o teste exige sua presença. `bin/tests/test_disjuntor_b3cx.sh:2`, `bin/codex_pergunta.sh:299`, `bin/tests/test_wrapper2_lista_fechada.sh:45`.
- **Anterior 4.** Sim. Com a trava presa por 300 s, o prazo de 20 s ainda reprova quem fica pendurado. O escritor normal desiste em cerca de 2 s. O FIFO também exige retorno válido em até 20 s. `bin/tests/test_disjuntor.sh:787`, `bin/tests/test_disjuntor.sh:865`, `app/core/esteira_vigia.py:850`.

**FILA**

1. **Anterior 2.** Bateria e régua cobrem ambas as partes. O pre-push roda zero. A chamada avulsa do brief cobre só a parte 1. `bin/suite_impacto_host.sh:7`, `bin/regua.sh:138`, `bin/pre-push.sh:14`, `bin/tests/test_disjuntor.sh:34`.
2. `_presa` aceita qualquer erro de `flock` como prova de trava tomada. A espera do wrapper também pode expirar sem exigir `na_trava`. `bin/tests/test_disjuntor.sh:81`, `bin/tests/test_disjuntor.sh:1910`.
3. Falha de montagem com `rc=6` ainda conta como mutante morto. A causa de cada morte no agregado [nao verificado]. `bin/tests/test_disjuntor.sh:385`, `bin/tests/test_disjuntor.sh:2191`, `x_mutantes_b1.txt:3`.

Log integral das duas partes, origem da amostra em subagente, tempos antes/depois e trailer do commit [nao verificado]. [nao verificado]

## 17/12 00:17 · sessao 9a3d23642ea4 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3

**BLOQUEIA**

1. **A bateria pode rodar os mutantes duas vezes e pular os 4 papéis e 171 casos contra o original.** Com `CODEX_SELO_PARTE=mutantes` exportado, os dois arquivos entram no mesmo ramo e podem sair 0. Sem essa variável, apagar a irmã dá vermelho, mas manter a linha esperada depois de um `exit 0` passa na checagem de presença e deixa os mutantes sem execução. `bin/tests/test_codex_pergunta.sh:1538`, `bin/tests/test_codex_pergunta_mutantes.sh:8`, `bin/suite_impacto_host.sh:24`
2. **O selo de motivo pode registrar `OK` para um item que nunca rodou.** Se a função de um `_item` estiver ausente, a chamada retorna 127, `falhou` fica em zero e o fecho aceita o `.ver`. A morte do filho antes de gravar o arquivo dá vermelho nos dois selos. `bin/tests/test_suite_motivo.sh:42`, `bin/tests/test_suite_motivo.sh:387`, `bin/tests/test_codex_pergunta.sh:1594`, `bin/tests/test_codex_pergunta.sh:1609`
3. **`p_link` mudou de entrada.** No pai, os casos anteriores criavam a sentinela antes de `p_link`. Agora, se cair num filho que ainda não a criou, o caso testa um link pendente. A cobertura do link com alvo existente passou a depender da distribuição da fila. `bin/tests/test_codex_pergunta.sh:219`, `bin/tests/test_codex_pergunta.sh:1028`, `bin/tests/test_codex_pergunta.sh:1301`, `bin/tests/test_codex_pergunta.sh:1575`

**FILA**

1. O inventário aceita apagar um papel de `PAPEIS` ou apagar juntos um mutante de motivo e sua chamada. A expectativa encolhe junto com a execução. `bin/tests/test_codex_pergunta.sh:1314`, `bin/tests/test_codex_pergunta.sh:1541`, `bin/tests/test_suite_motivo.sh:28`, `bin/tests/test_suite_motivo.sh:388`
2. As pastas e `HOME` são separados. A afinidade segue com aviso se `taskset` falhar, e a limpeza alcança só os filhos diretos. Um filho morto antes de `touch "$T/solta"` pode deixar o processo que segura a trava esperando. Contenção em execução e disputa por porta ou variável externa [nao verificado]. `bin/tests/test_codex_pergunta.sh:25`, `bin/tests/test_codex_pergunta.sh:85`, `bin/tests/test_codex_pergunta.sh:301`, `bin/tests/test_codex_pergunta.sh:307`, `bin/tests/test_codex_pergunta.sh:1591`, `bin/tests/test_suite_motivo.sh:39`
3. O JUIZ-FECHADA inclui a irmã pelo comentário que nomeia `bin/codex_pergunta.sh`. O selo de lista fechada exige nominalmente só o original e chama seu `SO_CASOS`. A bateria e a régua descobrem ambas por glob. `bin/tests/test_codex_pergunta_mutantes.sh:2`, `bin/codex_pergunta.sh:297`, `bin/tests/test_wrapper2_lista_fechada.sh:41`, `bin/tests/test_wrapper2_lista_fechada.sh:69`, `bin/suite_impacto_host.sh:8`, `bin/regua.sh:138`

Contra `2fd1c6d02`, conferi os mesmos 4 papéis, 171 casos e 178 mutantes do Codex, e os mesmos dois controles e 42 mutantes de motivo. O `40` do pai foi corrigido pela contagem atual. O prazo da meta passou de 5 para 60 s, e as esperas por sinal passaram de 200 para 1.200 sondagens. Os sinais continuam obrigatórios e as asserções sobre o `timeout` aplicado foram preservadas. As sondagens somam 60 s só de `sleep`. Tempo verde na jaula [nao verificado]. `bin/tests/test_codex_pergunta.sh:124`, `bin/tests/test_codex_pergunta.sh:192`, `bin/tests/test_codex_pergunta.sh:304`, `bin/tests/test_codex_pergunta.sh:348`, `bin/tests/test_codex_pergunta.sh:1144`, `bin/tests/test_codex_pergunta.sh:1301`, `bin/tests/test_codex_pergunta.sh:1350`, `bin/tests/test_suite_motivo.sh:399`

| proximo: fechar a seleção das duas partes e corrigir os vereditos e a sentinela antes de medir na jaula | onde: bin/tests/test_codex_pergunta.sh:1538

_3494 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
