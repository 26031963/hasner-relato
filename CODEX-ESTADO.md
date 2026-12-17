# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 23:20** · publicado em **16/12/2026 23:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 23:20 · sessao 27728af08432 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir os dois selos por fase e devolver a cura ao opus construtor | onde: bin/suite_impacto_host.sh:28

### 1. Vigência em 16/12

A volta r3 parou em `test_codex_pergunta.sh`. O executor cortou o selo aos 300 s com rc `124` e devolveu `71/VOLTA_INFRA`. O `FALHA IMPACTO` do anexo é a mensagem do agregador. O resultado integral do selo no SHA r3 é [nao verificado]. A inteira `pre-opus` e a de `pouso` também exigem rc `0` da bateria de host para começar. `x_volta_r3.txt:2`, `x_volta_r3.txt:6`, `bin/suite_impacto_host.sh:24–37`, `bin/suite_impacto.py:301–306`, `bin/volta_intermediaria.sh:74–82`.

| Corte | Vigência e condição literal |
|---|---|
| **SELOS-LENTOS-TETO-1312-1115** | Vigente na cópia. Só `test_censo_antes_da_vaga.sh` tem **420 s**. `test_codex_n_vagas.sh`, `test_b3_solta_sozinho.sh` e os demais têm **300 s**. A fatia 2/2 fica sem vez até 16/12 às 18h e deve trazer os 168 mutantes de volta aos 300 s. Esse horário é o fim da espera da fatia. A remoção do teto de 420 s depende da entrega dela. `app/docs/BACKLOG.md:1524–1525`, `bin/suite_impacto_host.sh:8–17`. |
| **TETO-HOST-1212-0715** | Encerrado com SELOS-LENTOS no comboio de 13/12 às 14h22. O limite externo era 15/12 às 07h15. Só cobria `test_codex_n_vagas.sh`, `test_censo_antes_da_vaga.sh` e `test_b3_solta_sozinho.sh`, na volta e na inteira do comboio, com **rc 124 e zero `FALHA` até o corte**. Exigia prova integral verde dos três, sem teto, uma vez em separado no SHA de cada pouso. `app/docs/CORTES.md:317`, `app/docs/CORTES.md:674`, `app/docs/BACKLOG.md:1524`, `app/docs/RELATO.md:4444–4445`. |
| **COMBOIO-POUSA-JA-V2-1312-1306** | Consumido no mesmo pouso. Acrescentava `test_codex_pergunta.sh`, `test_suite_motivo.sh` e `test_disjuntor.sh` à regra anterior **só naquele pouso**, com corte em 300 s, zero `FALHA` do selo e prova integral verde sem teto no SHA que pousasse. Mantinha bateria, inteira verde, opus final completo por obra e `APROVA-DIFF`. Substituiu inteiro o 1300. `x_aval_comboio_v2.txt:1`, `app/docs/PROMPTS.md:3880`, `app/docs/BACKLOG.md:3313–3314`, `app/docs/RELATO.md:4444–4445`. |
| **VERMELHO-DE-BASE-HOST-1312-0010** | Venceu, no máximo, em 15/12 às 07h15. Valia na bateria **de pouso**, para vermelho real com mesmo selo, montagem, rc e saída byte a byte na main que era base do pouso. Exigia gravar os dois SHAs, rc e saídas, e mostrar por arquivo que o diff poupava tudo o que o selo lia ou testava. Excluía `124` expressamente. O pai `0612-2210` era nominal para `Fatia2RegistroTest` e `test_alarme_vigia_a_sessao.sh`, com expiração por item no pouso da dona. A remoção do alarme pousou. Para `Fatia2RegistroTest`, a comparação é pelo mesmo teste e assert. `app/docs/PROMPTS.md:3613–3614`, `app/docs/PROMPTS.md:3617`, `app/docs/BACKLOG.md:2897`, `app/docs/BACKLOG.md:3312`. |

**Nenhum aval vigente libera esta volta ou dá passagem geral a uma obra que toque `bin/`.** `SELO-SO-QUANDO-MUDA` delimita a volta. Toque em `bin/`, `.claude/`, `CLAUDE.md` ou `app/docs/` aciona a bateria. No anexo, o próprio executor anunciou `app/docs/BACKLOG.md`. O rito desta obra exige volta verde, inteira verde, opus final completo para a pétrea e `APROVA-DIFF` do diff guardado por obra antes do merge. O digest cobre o diff inteiro, exceto `app/docs/`. `x_volta_r3.txt:1`, `app/docs/CORTES.md:678`, `CLAUDE.md:146–150`, `CLAUDE.md:301–307`, `.claude/skills/cura-e-selos/SKILL.md:38–54`, `bin/disjuntor.py:2488–2499`, `bin/disjuntor.py:2549–2589`.

### 2. Encurtar ou repartir, e quem constrói

**É permitido como cura técnica**, com cada caso, controle e mutante preservado e com veredito obrigatório pela bateria normal. Ela descobre cada `test_*.sh` e aplica o teto por arquivo. `SO_CASOS` é uma sonda de RED/GREEN que sai `3` quando verde e omite a bateria de mutantes. O selo irmão usa esse modo e exige os dois nomes atuais na lista fechada. Uma repartição precisa preservar esses contratos. `CLAUDE.md:22–32`, `CLAUDE.md:189–192`, `.claude/skills/paradas-e-avais/SKILL.md:40–49`, `bin/suite_impacto_host.sh:8–37`, `bin/tests/test_codex_pergunta.sh:1325–1330`, `bin/tests/test_wrapper2_lista_fechada.sh:39–43`, `bin/tests/test_wrapper2_lista_fechada.sh:65–70`.

**Nesta obra, constrói o opus, em `wt-*`.** A obra abriu em 05/12, antes do corte 0950 de 12/12, e os dois selos são pétreos pela `JUIZ-FECHADA`. O despacho anterior para repartir o selo B3 na mesma obra aplicou esse rito. Em obra pétrea aberta depois do 0950, os itens entregues e seus selos, inclusive mistos, passam ao Codex após o pouso da adaptação do wrapper e do disjuntor. O opus constrói `deploy.sh`, `raspar_publico.py`, seus selos exclusivos e `.git*`. A guarda desta cópia ainda recusa caminhos da lista fechada no inventário do Codex. `app/docs/BACKLOG.md:2539`, `app/docs/CORTES.md:681–682`, `app/docs/RELATO.md:5427`, `CLAUDE.md:280–284`, `CLAUDE.md:293–305`, `bin/codex_pergunta.sh:293–302`, `bin/codex_pergunta.sh:347–357`.

### 3. Onde vai o tempo e qual é o menor desenho

- **`test_codex_pergunta.sh`.** A forma relê o wrapper por ocorrência de `python3 -I`. O corpo roda quatro papéis de leitura e **171 casos** contra o original. `_nova_wt` faz `git worktree add` e `_roda` abre o wrapper em outro processo, com Codex falso. `c_lista_grande` cria 900 entradas Git. Revalidação e pausa sondam a cada 50 ms, com até 200 iterações nas esperas limitadas. Os testes de FIFO usam `timeout 20` como limite de guarda. Depois, cada uma das **178 linhas de mutação** abre um Python, relê o original, regrava o wrapper e repete o caso associado. A r3 imprimiu a prova de forma e cortou antes do placar final de mutantes. `bin/tests/test_codex_pergunta.sh:58–76`, `bin/tests/test_codex_pergunta.sh:124–161`, `bin/tests/test_codex_pergunta.sh:287–295`, `bin/tests/test_codex_pergunta.sh:328–342`, `bin/tests/test_codex_pergunta.sh:622–631`, `bin/tests/test_codex_pergunta.sh:1005–1011`, `bin/tests/test_codex_pergunta.sh:1290–1338`, `bin/tests/test_codex_pergunta.sh:1514–1545`, `x_volta_r3.txt:2–5`.
- **`test_disjuntor.sh`.** Há provas iniciais de espelho e cópia fiel, **47 casos normais, 44 controles e 200 mutantes declarados**. Cada controle e mutante prepara uma raiz gravável, copia os instrumentos e consulta a base do checador. Cada mutante ainda lança Python para aplicar a edição e repete o caso inteiro. Casos como `b3_codex` repetem triagens e merges Git reais. Entre as esperas, `trilha_relato` exercita o prazo do escritor sob trava, `b3cx_trava` o prazo do estado, e `b3cx_resposta_trava` espera **4 s** sondando que a resposta ainda não apareceu, além de duas pausas de 0,3 s. Os `sleep 15/30` dos detentores de trava são interrompidos nos caminhos normais desses casos. `bin/tests/test_disjuntor.sh:741–750`, `bin/tests/test_disjuntor.sh:1223–1233`, `bin/tests/test_disjuntor.sh:1349–1368`, `bin/tests/test_disjuntor.sh:1537–1546`, `bin/tests/test_disjuntor.sh:1780–1793`, `bin/tests/test_disjuntor.sh:1855–1870`, `bin/tests/test_disjuntor.sh:1925–2006`, `bin/tests/test_disjuntor.sh:2319–2326`, `bin/disjuntor.py:375–386`, `app/core/esteira_vigia.py:850–863`.

**Menor repartição a ensaiar, sem contar com ganho de otimização.** Dois selos para `codex_pergunta`, frente aos 348–363 s históricos. Três para `disjuntor`, frente aos 613–661 s históricos, porque dois de 300 s sequer comportam essa carga serial. Distribuir por **tempo medido**, mantendo cada cenário inteiro, fixture gravável própria e um inventário que confira a união de casos, controles e mutantes. Preservar os nomes atuais e a interface `SO_CASOS`. Para tentar reduzir antes de repartir, os primeiros pontos a medir são a geração em lote das mutações do wrapper e a preparação de uma cópia fiel reutilizável como molde para as raízes descartáveis do disjuntor. `app/docs/RELATO.md:5325`, `app/docs/RELATO.md:5556`, `app/docs/RELATO.md:5796`, `x_aval_comboio_v2.txt:1`, `bin/tests/test_codex_pergunta.sh:1520–1539`, `bin/tests/test_disjuntor.sh:1925–1943`, `bin/tests/test_disjuntor.sh:1979–2006`.

**Caber com folga no r3 está [nao verificado].** Falta cronometrar, na mesma montagem de host e sem bateria concorrente, preparação, casos originais, controles, cópia/aplicação por mutante e execução de cada caso associado. Depois, medir cada arquivo proposto no SHA da cura, pela bateria normal, com o inventário completo e rc `0`. Usaria **270 s por arquivo** como meta de engenharia para deixar 30 s de margem. `app/docs/PROMPTS.md:3870`, `bin/suite_impacto_host.sh:8–37`, `bin/suite_impacto_host.sh:57–75`.

### 4. Outros selos acima de 300 s nos anexos

- `test_suite_motivo.sh`: **368 s**, verde sem teto na árvore anterior do comboio. `x_aval_comboio_v2.txt:1`, `app/docs/PROMPTS.md:3880`.
- `test_censo_antes_da_vaga.sh`: **362,8 s** na o10, com 168 mutantes mortos. Tem teto próprio de 420 s. `x_aval_selos_lentos.txt:1`, `app/docs/BACKLOG.md:1524`.
- `test_b3_solta_sozinho.sh`: **332 s** na medida j7, dos quais **208 s** antes do primeiro mutante. Também há medidas abaixo do teto, **296 s** na base anterior e **270 s** na j19. `app/docs/RELATO.md:5325`, `app/docs/RELATO.md:5427`, `app/docs/RELATO.md:5796`.

Tempo integral desses três no SHA r3 e medida anexa acima de 300 s para `test_codex_n_vagas.sh` [nao verificado]. O `test_ensaio_fora_do_postgres_de_prod` aparece como vermelho de montagem na vp2, sem duração acima do teto demonstrada. `app/docs/RELATO.md:5850`.

### 5. O que exigiria decisão nova

A lei escrita resolve o **rito atual**. A lacuna só surge se a pergunta for **autorizar passagem excepcional com o timeout ainda presente**. O PRINCÍPIO e a L-105 exigem suite verde. A L-074 define o veredito pelo rc. `SELO-SO-QUANDO-MUDA` define quando a bateria entra. `TETO-HOST-ESCOPO` liberava alterações do executor fora do teto. `SELOS-LENTOS-TETO` só cobre o censo. `0715` e `1306` encerraram. `0010` venceu e excluía `124`, e `2210` tem outros nomes. O contrato v2 exige a volta verde antes da inteira. Nenhum desses textos dá o novo `!`. `CLAUDE.md:162–174`, `app/docs/LEIS.md:103`, `app/docs/LEIS.md:133`, `app/docs/CORTES.md:674–678`, `app/docs/BACKLOG.md:1524–1525`, `app/docs/BACKLOG.md:2539`, `app/docs/PROMPTS.md:3613–3614`, `app/docs/PROMPTS.md:3880`.

- **A. Curar os selos sob o teto vigente.** Custo de perfil, construção pétrea e nova prova no SHA da cura, seguida de volta, inteira e opus final. É o caminho já autorizado. `CLAUDE.md:293–307`, `.claude/skills/paradas-e-avais/SKILL.md:40–49`, `.claude/skills/cura-e-selos/SKILL.md:49–54`.
- **B. Pedir `!` literal e temporário para os nomes comprovados.** Fixar escopo, dono, expiração, `124` com zero `FALHA` até o corte e prova integral verde sem teto no SHA de cada pouso, mantendo os demais portões. Custo de conferência e prova adicional por SHA. Só `codex_pergunta` e `disjuntor` já somavam **15 min 46 s** na árvore anterior do comboio. O custo na r3 é [nao verificado]. `CLAUDE.md:189–203`, `CLAUDE.md:219–226`, `app/docs/CORTES.md:674`, `x_aval_comboio_v2.txt:1`.

## 16/12 23:20 · sessao 4376278da023 · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suíte, depois opus verificar | onde: app/ponto/portas/celula.py:1197

A consulta de ausência roda imediatamente antes de `igual` na repetição. Na aplicação, roda por lado e acumula os impedimentos. As recusas por CNPJ, vínculo, desligamento e lavra incluem a ausência com o mesmo texto. Só os dois arquivos do brief foram alterados. [celula.py:1001](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/portas/celula.py:1001), [celula.py:1197](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/portas/celula.py:1197), [test_o10d_permuta_reciproca.py:266](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:266)

Os dois arquivos compilaram em memória, `git diff --check` passou e os seis diffs abaixo passaram em `git apply --check` contra a candidata. Suíte, RED na base e execução dos mutantes [nao verificado]. Na leitura inicial, uma janela de 131 linhas excedeu a referência de ~120. [celula.py:987](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/portas/celula.py:987), [test_o10d_permuta_reciproca.py:445](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:445) [nao verificado]

### RED esperado

| Caso | Asserção esperada |
|---|---|
| Ausência com falta de plantão, CNPJ diferente, vínculo vencido ou lavra | A base j7 perde o outro motivo. O teste de vínculo exige ambos os avisos também após uma permuta aplicada. [test_o10d_permuta_reciproca.py:287](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:287) | [nao verificado]
| Repetição intacta nas quatro células | Os três estados vivos dão `recusada` com o aviso completo. `rejeitada` dá `igual`. O teste verifica escritas, callbacks e estado das células. [test_o10d_permuta_reciproca.py:184](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:184) | [nao verificado]
| Ordem das travas | Donos, cartas, células e consulta. A j7 consulta antes de entrar nas barreiras na aplicação e antes de conferir a ausência de reedição na repetição. A aplicação também cobre a célula faltante. [test_o10d_permuta_reciproca.py:565](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:565), [test_o10d_permuta_reciproca.py:619](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:619) |

### Mutantes independentes

Cada diff parte da candidata de 116.285 bytes. [celula.py:987](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/portas/celula.py:987)

**(a)** Pula a guarda de `igual`. A repetição com ausência viva retornaria `igual`. 116.019 bytes. [test_o10d_permuta_reciproca.py:184](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:184)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1196,6 +1196,2 @@
                     ).exists():
-                        _barr = _ausencias_vivas_da_permuta(lados)
-                        if _barr:
-                            _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t} for t in _barr)
-                            raise _PermutaRecusada(None)
                         return 'igual'
```

**(b1)** Omite o aviso de ausência na recusa por CNPJ. 116.129 bytes. [test_o10d_permuta_reciproca.py:291](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:291)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1203,4 +1203,2 @@
             if _emp is None or _emp != _empresa_do_colab(colab_b.pk):
-                _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t}
-                               for t in _ausencias_vivas_da_permuta(lados))
                 raise _PermutaRecusada('permuta entre EMPRESAS diferentes (CNPJ) nao existe (regra 3)')
```

**(b2)** Omite o aviso de ausência na recusa por vínculo ou desligamento. 116.248 bytes. [test_o10d_permuta_reciproca.py:295](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:295)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1021,3 +1021,3 @@
     if out:
-        return out + _ausencias_vivas_da_permuta(lados)
+        return out
     # (4) competencia LAVRADA (TXT emitido ou holerite publicado): a guarda da regeneracao, nas quatro celulas. [nao verificado]
```

**(b3)** Omite o aviso de ausência na recusa por lavra. 116.253 bytes. [test_o10d_permuta_reciproca.py:307](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:307)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1034,3 +1034,3 @@
     if out:
-        return out + _ausencias_vivas_da_permuta(lados)
+        return out + []
     for c, cede, assume in lados:
```

**(c)** Restaura a recusa exclusiva da j7. O caso com falta de plantão perderia esse aviso. 115.937 bytes. [test_o10d_permuta_reciproca.py:287](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:287)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1021,3 +1021,3 @@
     if out:
-        return out + _ausencias_vivas_da_permuta(lados)
+        return out
     # (4) competencia LAVRADA (TXT emitido ou holerite publicado): a guarda da regeneracao, nas quatro celulas. [nao verificado]
@@ -1034,5 +1034,4 @@
     if out:
-        return out + _ausencias_vivas_da_permuta(lados)
+        return out
     for c, cede, assume in lados:
-        out.extend(_ausencias_vivas_da_permuta(((c, cede, assume),)))
         try:
@@ -1175,2 +1174,6 @@
             lados = [(colab_a, d1, d2), (colab_b, d2, d1)]
+            _barr = _ausencias_vivas_da_permuta(lados)
+            if _barr:
+                _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t} for t in _barr)
+                raise _PermutaRecusada(None)
             trilha_pk = LogAuditoria.objects.filter(
@@ -1196,6 +1199,2 @@
                     ).exists():
-                        _barr = _ausencias_vivas_da_permuta(lados)
-                        if _barr:
-                            _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t} for t in _barr)
-                            raise _PermutaRecusada(None)
                         return 'igual'
@@ -1203,4 +1202,2 @@
             if _emp is None or _emp != _empresa_do_colab(colab_b.pk):
-                _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t}
-                               for t in _ausencias_vivas_da_permuta(lados))
                 raise _PermutaRecusada('permuta entre EMPRESAS diferentes (CNPJ) nao existe (regra 3)')
```

**(d)** Consulta as quatro células antes da trava dos donos e reaproveita os avisos. Os dois selos encontrariam a consulta antes das travas. 116.199 bytes. [test_o10d_permuta_reciproca.py:565](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:565), [test_o10d_permuta_reciproca.py:619](/home/ronald/wt-codex-o10-d-permuta-reciproca-231356/app/ponto/tests/test_o10d_permuta_reciproca.py:619)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1021,3 +1021,3 @@
     if out:
-        return out + _ausencias_vivas_da_permuta(lados)
+        return out
     # (4) competencia LAVRADA (TXT emitido ou holerite publicado): a guarda da regeneracao, nas quatro celulas. [nao verificado]
@@ -1034,5 +1034,4 @@
     if out:
-        return out + _ausencias_vivas_da_permuta(lados)
+        return out
     for c, cede, assume in lados:
-        out.extend(_ausencias_vivas_da_permuta(((c, cede, assume),)))
         try:
@@ -1136,2 +1135,3 @@
             # A trava dos dois donos cobre também células ausentes e precede as guardas de interjornada e DSR.
+            _ausencias = _ausencias_vivas_da_permuta([(colab_a, d1, d2), (colab_b, d2, d1)])
             _donos = (colab_a.pk, colab_b.pk)
@@ -1196,3 +1196,3 @@
                     ).exists():
-                        _barr = _ausencias_vivas_da_permuta(lados)
+                        _barr = _ausencias
                         if _barr:
@@ -1204,5 +1204,5 @@
                 _locais.extend({'dias': 0, 'de': None, 'ate': None, 'texto': t}
-                               for t in _ausencias_vivas_da_permuta(lados))
+                               for t in _ausencias)
                 raise _PermutaRecusada('permuta entre EMPRESAS diferentes (CNPJ) nao existe (regra 3)')
-            _barr = _barreiras_da_permuta(lados, _emp)
+            _barr = _barreiras_da_permuta(lados, _emp) + _ausencias
             if _barr:
```

## 16/12 23:12 · sessao 31f5c60c7a26 · O10-D-PERMUTA-RECIPROCA · leitura · origem=Code

RESUMO: achado | REDUZIR | proximo: repor a ordem da j6 e completar a recusa por ausência | onde: app/ponto/portas/celula.py:1175

**1. Os achados.** O laço disparou de 1 para 2 bloqueios no mesmo arquivo. O bloqueio 1 nasceu na j7: a recusa antecipada esconde CNPJ, vínculo ou lavra e deixa de acumular ausência com falta de plantão. No 2, a j6 já tinha uma janela entre a consulta de cada lado e a última escrita do ato, a trilha da permuta, depois das duas trocas. A j7 abriu um trecho adicional antes da consulta antiga, passando pela busca de trilha, eventual comparação das células, CNPJ, vínculo e lavra. `x_laudo_j6.md:1`, `x_laudo_j7.md:1`, `CLAUDE.md:212`, `x_diff_j7.patch:40`, `app/ponto/portas/celula.py:1014`, `app/ponto/portas/celula.py:1174`, `app/ponto/portas/celula.py:1211`, `app/ponto/portas/celula.py:1219`

O POST de férias trava o período aquisitivo. O espelho grava `ferias` aprovada sem tomar a trava dos donos que o atestado do DP usa. O cartório pula dia futuro. Confirmação concorrente em produção **[nao verificado]**. No mesmo dia, a precedência lê os dois fatos e dá efeito a férias. O cartório carimba a ata e o fechamento lê a cobertura. A escala permutada continua gravada. Se o plantão precisar ser redistribuído, a correção é do DP pela porta de edição de escala. `app/ferias/views.py:315`, `app/ferias/services.py:575`, `app/ponto/services/ausencia.py:442`, `app/ponto/services/ausencia.py:1574`, `app/ponto/services/cartorio.py:2372`, `app/ponto/services/cartorio.py:2415`, `app/ponto/precedencia.py:379`, `app/ponto/precedencia.py:396`, `app/ponto/services/fechamento.py:894`, `app/ponto/portas/celula.py:734`

**2. As formas.**

- **(a) j7.** Pega a ausência em toda repetição com cartas válidas. Perde motivos e antecipa a leitura no caminho que escreve. `app/ponto/portas/celula.py:1174`, `app/ponto/portas/celula.py:1201`
- **(b) Dois pontos.** Cumpre o aval quando a repetição chegaria a `igual`. No caminho de aplicação, repõe a lista e a janela da j6 se a chamada ficar **por lado**, no ponto antigo. Sobra um furo: vínculo vencido derruba a comparação e a barreira de vínculo devolve antes da ausência. O V2 exige que a recusa também diga colaborador, dia, tipo e status. `x_diff_j7.patch:40`, `app/ponto/portas/celula.py:1014`, `app/ponto/portas/celula.py:1187`, `x_aval_v2.txt:3`
- **(c) Escolha.** Use a função de ausência imediatamente antes de `igual` e, na aplicação, no ponto da j6 por lado. Nas saídas antecipadas de CNPJ, vínculo e lavra, acrescente a ausência ao motivo já encontrado. Cada caminho consulta cada célula uma vez. O V2 já dá a regra. `app/ponto/portas/celula.py:987`, `app/ponto/portas/celula.py:1014`, `app/ponto/portas/celula.py:1196`, `x_aval_v2.txt:3`, `CLAUDE.md:175`

**3. Fila.** Retire a ampliação criada pela j7. Para a janela herdada, proponho uma linha de apuração no BACKLOG junto à O10-D: *Férias confirmadas entre a guarda e a trilha da permuta — reproduzir pelas portas e medir o efeito*. A fila de remarcação F-346 cobre outro ato. O saldo fica em fila pela evidência disponível. Reprodução pela porta com violação do aval ou efeito vedado volta ao bloqueio. O pouso segue no `!` de escala. `CLAUDE.md:162`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2780`, `app/docs/BACKLOG.md:2801`, `app/docs/CORTES.md:597`

**4. Construção.**

- `app/ponto/portas/celula.py:987` e `app/ponto/tests/test_o10d_permuta_reciproca.py:184`. **RED:** repetição intacta com os três estados vivos recusa sem escrever e rejeitada dá `igual`. Repetição com vínculo vencido fala os dois motivos. Aplicação com falta de plantão acumula os dois. **Mutantes:** pular a guarda do `igual`, omitir ausência numa saída antecipada e voltar à recusa exclusiva da j7. O selo existente deve interceptar também a consulta de ausência na aplicação e na repetição. **RED do selo:** donos → cartas → células → consulta, inclusive com célula faltante na aplicação. **Mutante:** mover a consulta para antes das travas. `app/ponto/tests/test_o10d_permuta_reciproca.py:291`, `app/ponto/tests/test_o10d_permuta_reciproca.py:516`
- `app/docs/BACKLOG.md:2780`. Corrigir `d1=d2 aceito` e registrar a tela admin como fatia 2. **Conferência RED:** a linha atual falha nos dois pontos. **Mutantes de texto:** restaurar o aceite ou omitir a fatia 2. `x_aval_v2.txt:2`, `x_aval_v2.txt:4`

A saída truncada levou à releitura parcial de algumas janelas. Execução dos REDs e mutantes **[nao verificado]**.

## 16/12 23:12 · sessao 20ee3848f034 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: fixar a rodada e conferir a materialização única da dobra | onde: app/ponto/motor_calculo_v2.py:3169

A candidata chama o escritor da dobra durante o cálculo de cada período e pode voltar a chamá-lo depois de unir as janelas. A guarda pelo juiz do mesmo dia, pedida no brief de `a`, pode satisfazer o selo estrutural e ainda deixar a segunda materialização. O aval exige uma única materialização, depois de consolidar os minutos. O diff entregue de `a` e o número de materializações em execução ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3504` · `x_brief_19a2.md:21` · `x_aval.txt:1` · `LEIS.md:120`

## 6. Matriz de isolamento

**População fixa proposta.** Usar em todas as células os rótulos Django da seção 6b, incluindo as fatias e os casos incompatíveis, com a classificação já registrada para interpretar o resultado. Em arquivo misto, usar os rótulos de método indicados. Os 18 módulos próprios com nome de obra ou de caso têm 148 métodos localizados na cópia. Somam-se os rótulos próprios identificados em arquivos mistos. Congelar a lista resolvida de IDs, a ordem, os skips esperados e a contagem por célula. Um rótulo ausente, uma falha de importação e um skip precisam aparecer com seus estados próprios. O inventário resolvido pelo runner e a presença desses IDs nos outros SHAs ficam [nao verificado]. `x_aval.txt:1` · `x_arquivos.txt:10` · `x_arquivos.txt:37` · `app/folha/tests/test_porta_do_export.py:635`

Para testar a causa dos **118 vermelhos da suíte inteira**, fixar também este painel de regressão. Os nomes abaixo são rótulos de módulo sob `<app>.tests`, com prefixo `test_`. Ele complementa a bateria própria da PAR. `x_triagem.md:5` · `x_aval.txt:1` [nao verificado]

| Grupo | Rótulos fixos e resultado esperado se a triagem estiver certa |
|---|---|
| **A · motor e selos** | `ponto` → `selo_l086_feriado_previsto_nao_dobra`, `ramo2b_turno_que_cruza`, `o93_dia_da_jornada`, `contract_juiz_batida`; `core` → `contract_feriado_com_praca`. A previsão para `a` cobre 9 do selo da dobra, 3 selos de leitura e 1 R8 autorizado. RED7, no mesmo módulo do R8, tem outra investigação. `x_triagem.md:16` · `x_triagem.md:17` · `x_triagem.md:22` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:291` |
| **B · vigência e aprovação** | `escala` → `contract_juiz_escala`; `folha` → `e4_parte5_dinheiro`, `porta_folha`; `ponto` → `e5_fechamento_como_leitura`, `ramo2_heranca_vao`. A previsão para `b` cobre 2 de vigência, 1 de segunda aprovação, 1 de `dict.update` em memória e 6 da assinatura da virada. `x_triagem.md:15` · `x_triagem.md:16` · `x_triagem.md:19` · `x_triagem.md:21` |
| **C · dublês e isolamento** | `chamados` → `o66_classe_c_memoria`, `e3_r3_c15_sem_banco`; `ponto` → `e3_nb_impressao_memoria`, `atela_pergunta_sem_par_lote`, `cartorio_adiamento`, `cartorio_c13_sem_banco`, `e4b_c5_sem_banco`, `os6_turno_aberto_saida`, `c7_razao_sobra_sem_banco`, `feriado_sem_limite_do_suprimido`, `ramo2b_c2l_red_motor`, `ramo2b_c2u_export`, `ramo2b_porta_7a_testemunha`, `furo_parcial_sem_cobranca`, `veto_que_cai_rejulga`, `cadastro_futuro_c5b`; `core` → `selo_freeze_setup_nao_emprestado`. A previsão para `c` cobre 73 de dublês/extração, 1 selo de freeze e 3 de data ou fronteira transacional. Incluir `folha.tests.test_porta_do_export` como controle da fixture modificada. Os três pickles de O66 ficam em investigação. `x_triagem.md:9` · `x_triagem.md:14` · `x_triagem.md:20` · `x_triagem.md:23` · `x_brief_19c.md:5` |
| **Pendências comuns às células** | `ponto` → `selo_chokepoint_escrita`, `inventario_escala`, `o10b_editar_dia_troca`, `regen_previsto_exato`, `regen_previsto_exato_orm`; `core` → `smoke_feriado_chromium_encerramento`; mais RED7 e O66 já incluídos. São 4 C8 com `+1` consulta, 4 smokes, 4 pickles e 6 casos com causa final em aberto. A ordem das travas é a hipótese para ESC_03, G01, G03 e RED7. Os dois casos ORM da REGEN seguem com causa [nao verificado]. `x_triagem.md:18` · `x_triagem.md:23` · `x_triagem.md:24` · `app/ponto/services/fechamento.py:1366` · `app/ponto/services/dia_pago.py:164` |

A base abaixo é a candidata v6.18. Os oito SHAs vêm do anexo. A cópia entregue não permite conferir os objetos Git nem os diffs de cada árvore [nao verificado]. **V** significa que os vermelhos atribuídos ao grupo devem sumir se a cura fizer o que o brief descreve. **R** significa que a mesma assinatura de falha deve persistir se a causa estiver isolada. Os resultados por célula são previsões, e **V** por grupo ainda deixa as pendências comuns. `x_arvores.txt:1` · `x_aval.txt:1` · `x_triagem.md:5`

| Célula | SHA informado | A | B | C | Referência |
|---|---|:---:|:---:|:---:|---|
| base | `309f5bca4632641eb341a8fdbbb2317055f162ce` | R | R | R | `x_arvores.txt:1` · `x_triagem.md:5` |
| a | `ca6416107ff2a9ac7caf534822acdb936326d55d` | V | R | R | `x_arvores.txt:2` · `x_brief_19a2.md:5` |
| b | `beeda4fd64914637e31e6cbf052cb35bd14f575a` | R | V | R | `x_arvores.txt:3` · `x_brief_19b.md:5` |
| c | `d8309cf2a9f3168e75d38d56f749f39a9af547a6` | R | R | V | `x_arvores.txt:4` · `x_brief_19c.md:5` |
| a+b | `38852be3994a49a8e622a9b985db2ddb97663c9d` | V | V | R | `x_arvores.txt:5` · `x_brief_19a2.md:5` · `x_brief_19b.md:5` |
| a+b+c | `a78245c8cdf792e0ef19c0d388a16fcaf734bbb3` | V | V | V | `x_arvores.txt:6` · `x_aval.txt:1` |
| a+c, condicional | `92e5d42210b15f9132ef40836b102adf627a5829` | V | R | V | `x_arvores.txt:7` · `x_aval.txt:1` |
| b+c, condicional | `04ecd7f5220bb21ddca529e1de5724bd193b7b48` | R | V | V | `x_arvores.txt:8` · `x_aval.txt:1` |

Se `a+b` passar e `a+b+c` falhar, comparar **o mesmo ID e a mesma assinatura nova** em `c`, `a+c` e `b+c`. Falhar já em `c` aponta para `c` sozinho. Reproduzir só em `a+c` ou só em `b+c` aponta para aquela interação. Reproduzir apenas em `a+b+c` deixa a combinação dos três sob suspeita. O aval manda abrir as duas células condicionais nesse cenário. `x_aval.txt:1` · `x_arvores.txt:4` · `x_arvores.txt:7`

**Arquivos em comum.** As três listas `ARQUIVOS` são disjuntas, inclusive nas interseções por par. Há dependências de execução. Os testes de `c` substituem `versao_he_por_jornada` e as travas usadas pelo fechamento, e a fixture de exportação de `c` empresta o `setUp` da volta 6. A sobreposição efetiva dos diffs e eventuais ajustes feitos ao compor as árvores ficam [nao verificado]. `x_brief_19a2.md:5` · `x_brief_19b.md:5` · `x_brief_19c.md:5` · `app/ponto/services/fechamento.py:2209` · `app/folha/tests/test_porta_do_export.py:912`

**O que falta fixar antes da rodada**

- **Ambiente.** Registrar imagem ou ambiente exato, versões efetivas de Python, dependências e PostgreSQL, módulo de settings, locale, ordem/seed, workers, configuração dos subprocessos e diretórios temporários. Fixar a primeira comparação em serial para expor a exceção que o pickle esconde. Se houver rodada paralela, repetir a matriz com a mesma configuração paralela. A cópia declara Django `5.2.14`, psycopg `3.2.3`, freezegun `1.5.5` e settings de teste PostgreSQL. Ambiente efetivamente usado [nao verificado]. `app/requirements.txt:13` · `app/requirements.txt:21` · `app/requirements.txt:43` · `app/config/settings_test.py:1` · `x_triagem.md:23`
- **Relógio.** Fixar o instante externo com offset, `TZ`, o relógio dos subprocessos e as bordas de cada fixture, com o mesmo instante para a mesma invocação em todas as árvores. A cópia usa `America/Sao_Paulo` e `USE_TZ=True`, e há freezes locais na volta 6 e no teste da virada do TXT. O instante externo original, a concordância entre processos e o encerramento do freeze emprestado em cada árvore ficam [nao verificado]. `app/config/settings/base.py:94` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34` · `app/folha/tests/test_porta_do_export.py:1056` · `app/core/tests/test_smoke_feriado_chromium_encerramento.py:98`
- **Banco inicial.** Restaurar para cada célula o mesmo estado inicial de teste, com versão, schema/migrações, fixtures, sequências de PK e estado de competência, entrega e pagamento registrados. Fixar as fronteiras de commit dos atos. A matrícula automática pode introduzir a trava de Colaborador antes da trava de Empresa, e é nessa ordem que a lavra pode barrar. Snapshot inicial e sentinelas reais das execuções [nao verificado]. `app/config/settings_test.py:4` · `app/colaboradores/models.py:427` · `app/ponto/services/fechamento.py:1350` · `app/ponto/services/dia_pago.py:164`
- **Critério de comparação.** Para R8, o sim conserva **800/420/80/0** e zero alerta, e o não e o silêncio conservam o alerta uma vez. Na candidata, o teste distingue presença de ausência; a contagem de um alerta ainda precisa ser cobrada. Para `b`, a segunda aprovação exige `ValueError` e o carimbo único. Para C8, identificar o SQL incremental antes de atribuir o `+1`. Para REGEN, comparar `dry = projeção = gravado` com a mesma representação de data e hora. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:129` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:230` · `x_brief_19a2.md:22` · `app/folha/tests/test_porta_folha.py:58` · `app/ponto/tests/test_selo_chokepoint_escrita.py:349` · `app/ponto/tests/test_regen_previsto_exato_orm.py:85`

## 6b. Classificação prévia

`V2` a `V18` abreviam `ponto.tests.test_par_pelo_turno_v6_volta<N>`, `P` acrescenta `_portas`, e `Acervo` e `Fronteira` usam os sufixos correspondentes de `ponto.tests.test_par_pelo_turno_`. Nas linhas por método, `test_` está implícito. Cada referência aponta ao método ou à classe inteira quando a cobrança é uniforme. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:35` · `app/ponto/tests/test_par_pelo_turno_acervo.py:41` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:62`

**NUCLEO** inclui os controles que delimitam a v6 e o transporte do resultado certificado. **FATIA 2** é Partido/Comercial, **3** é TXT, **4** é grade/ata/espelho e **5** é retrato/PDF. Onde escrevo **FATIA — travas**, **avisos**, **holerite** ou **outros motores**, a destinação é a expansão indicada no aval. O número ou a obra dona já registrada para esses casos fica [nao verificado]. Em método misto, a linha indica a cobrança decisiva e cita a parte que precisa ser preservada no núcleo. `x_aval.txt:1` · `x_backlog_par.txt:2` · `x_backlog_par.txt:3` · `x_backlog_par.txt:4` · `x_backlog_par.txt:5`

#### Pareamento, jornada, vigência, lavra e leitura

| Rótulo | Classe e referência |
|---|---|
| `Fronteira.SimplesTest` | **NUCLEO**, controles do motor simples fora da elegibilidade. `app/ponto/tests/test_par_pelo_turno_fronteira.py:176` |
| `Fronteira.OutroCicloTest` | **FATIA 2**, Partido contínuo e ciclo 6x1. `app/ponto/tests/test_par_pelo_turno_fronteira.py:209` |
| `Fronteira.HistoricoTest` | **NUCLEO**, geometria e autorização em outubro. `app/ponto/tests/test_par_pelo_turno_fronteira.py:220` |
| `Fronteira.PartidoTest` | **FATIA 2**, envelopes, posição do fecho e blocos. `app/ponto/tests/test_par_pelo_turno_fronteira.py:247` |
| `Fronteira.PartidoNoturnoTest` | **FATIA 2**, partição do noturno. `app/ponto/tests/test_par_pelo_turno_fronteira.py:305` |
| `Fronteira.ComercialTest` | **FATIA 2**, envelope, publicação diária e semanal. `app/ponto/tests/test_par_pelo_turno_fronteira.py:330` |
| `Fronteira.PlantaoTest` | **FATIA — outros motores**, 26 h e faixas de HE em Plantão. `app/ponto/tests/test_par_pelo_turno_fronteira.py:380` |
| `Fronteira.IntermitenteTest` | **FATIA — outros motores**, envelope e recorte do Intermitente. `app/ponto/tests/test_par_pelo_turno_fronteira.py:403` |
| `Fronteira.ViradaDaCompetenciaTest` | **NUCLEO**, A6/C04 com troca e mesmo vínculo, C05 e C38. `app/ponto/tests/test_par_pelo_turno_fronteira.py:425` |
| `V2.PortaDasDuasLeisTest` | **NUCLEO**, corte 20/21, classe, ciclo e versões 5/6/7. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:35` |
| `V2.ApuracaoDasDuasLeisTest` | **NUCLEO**, C37, C9, C38, C28, fragmentos, herança, contribuição 244, pausa da ata e decisão de HE. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:80` |
| `V2.LavraAbertaTest` | **NUCLEO**, C37 em duas passagens, Plano B, P12, C9 e os dois O85. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:284` |
| `V6.jornadas_distintas_no_dia_e_na_borda_da_competencia` | **NUCLEO**, donos, recorte e dinheiro por competência. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:103` |
| `V6.envelope_da_saida_na_ultima_jornada` | **NUCLEO**, 26 h inclusive, 26 h + 1 s e identidade lida. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:145` |
| `V6.prorrogacao_da_jornada_com_pausa_e_split` | **NUCLEO**, pausa julgada, prorrogação e rubricas. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:160` |
| `V6.trecho_fechado_do_turno_aberto_publica_noturno` | **NUCLEO**, dinheiro do trecho fechado. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:198` |
| `V6.c9_na_dobra_publica_300_minutos_com_janela_vazia` | **NUCLEO**, C9 em dia de dobra. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:210` |
| `V6.falha_da_consulta_preserva_lavra_e_avisa_dp_sem_parar_lote` | **FATIA — avisos**. A preservação da lavra frente à consulta sem resposta é cobrança de núcleo. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:224` |
| `V6.revogacao_aberta_relavra_ponta_acima_do_limite` | **NUCLEO**, decisão e relavra da ponta. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:261` |
| `V6.gestao_preserva_foto_entregue_ou_paga_pedida_a_mao` | **FATIA — travas**, foto em competência entregue ou paga. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:274` |
| `V6.aprovacao_individual_preserva_mensal_e_diaria_depois_da_entrega` | **FATIA — travas**, atuação da aprovação após entrega. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306` |
| `V9.ParPeloTurnoVolta9Test` | **NUCLEO**, jornadas e pausa, A6, admissões por PK/dia/competência, três cenários C9/folga e transporte na virada. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:29` |
| `V9P.previsto_indisponivel_preserva_lavra_e_resposta_zero_legitima_grava` | **NUCLEO**, distingue `None` de zero e preserva lavra nas repetições. A exigência de pauta acompanha avisos. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63` |
| `V9P.pauta_do_devido_omite_o_c9_indisponivel_e_publica_um_aviso` | **FATIA — avisos**, pauta do devido. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101` |
| `V9P.holerite_trava_empresa_antes_do_lote_e_preserva_8_horas` | **FATIA — holerite/travas**, concorrência entre publicação e fechamento. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140` |
| `V12.virada_de_competencia_carrega_o_par_anterior_inteiro_para_julgar_a_heranca` | **NUCLEO**, par anterior inteiro e totais das duas competências. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:49` |
| `V12.troca_do_12x36_para_comercial_atribui_quatro_horas_ao_novo_vinculo` | **NUCLEO**, atribuição da jornada entre vínculos. Comercial entra como vínculo de fronteira. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:135` |
| `V12.c9_com_janela_publica_a_cauda_a_partir_do_limite_efetivo_da_base` | **NUCLEO**, cauda e limite efetivo. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:153` |
| `V12.espelho_e_gestao_mostram_sem_decisao_apos_revogar_a_recusa_de_trinta_minutos` | **NUCLEO**, os dois leitores dão os mesmos 30 min e o mesmo estado após revogação. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:179` |
| `V14.ParPeloTurnoVolta14Test` | **NUCLEO**, virada com soma das partes, vínculo/célula editada, feriado sem dobra e controle de dobra pelo ciclo. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:31` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:100` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:186` |
| `V15.quatro_pares_pertencem_a_novembro_antes_do_recorte` | **NUCLEO**, herança antes do recorte. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62` |
| `V15.controle_seis_horas_encerram_a_heranca_na_borda` | **NUCLEO**, borda de seis horas. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:80` |
| `V15.borda_sem_fecho_preserva_lavras_e_abre_uma_discussao_ao_dp` | **FATIA — avisos**. Preservar a recusa de nova lavra quando falta dono. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91` |
| `V15.o85_recebe_as_marcas_do_par_herdado_que_foi_creditado` | **NUCLEO**, marcas creditadas e ingresso no O85. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:136` |
| `V15.controle_o85_conserva_quatro_horas_sem_vinculo` | **NUCLEO**, 240 + 240 em dias distintos. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:145` |
| `V15.sim_da_gestao_preserva_o_marco_do_c9_com_saida_desativada` | **NUCLEO**, C9 mantém a base e autoriza a cauda. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:150` |
| `V15.controle_sim_com_saida_ativa_conserva_as_faixas` | **NUCLEO**, 1.020 trabalhados, HE50 120 e HE100 180. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:175` |
| `V15.vazio_na_madrugada_nao_prorroga_o_noturno` | **NUCLEO**, negativo da prorrogação. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:199` |
| `V15.controle_trabalho_na_madrugada_prorroga_a_cauda` | **NUCLEO**, positivo da prorrogação. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:204` |
| `V15.pausa_curta_preserva_o_desconto_financeiro_da_jornada_ate_seis_horas` | **NUCLEO**, controle de desconto e faixas no 12x36. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:220` |
| `V15.controle_pausa_ainda_desconta_acima_de_seis_horas` | **NUCLEO**, controle complementar de desconto. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:224` |
| `V15.post_reapura_a_foto_quando_a_gestao_relavra_antes_da_escrita` | **NUCLEO**, intercalamento por `patch`, com HE100 de 8 h para zero no mensal e na diária. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` |
| `V15.controle_post_com_a_foto_vigente_preserva_a_relavra` | **NUCLEO**, decisão vigente e relavra. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:265` |
| `V15.controle_feriado_simples_sem_sim_conserva_a_conta_por_par` | **NUCLEO**, HE50 de 120 por par. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:274` |
| `V15.controle_feriado_simples_com_sim_usa_uma_faixa_na_jornada_de_dois_pares` | **NUCLEO**, uma faixa para a jornada de dois pares. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:284` |
| `V17.TetoDeclaradoVolta17Test` | **NUCLEO**, C9 com as duas pontas fora da janela. `app/ponto/tests/test_par_pelo_turno_v6_volta17.py:10` |
| `V17P.sim_em_dia_comum_preserva_o_marco_oferecido_pela_gestao` | **NUCLEO**, 360 min pendentes e a mesma base após o sim. `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:32` |
| `V17P.par_posterior_preserva_o_aviso_do_aberto_na_borda` | **FATIA — avisos**. Preservar a recusa e as lavras anteriores quando o dono do aberto fica indefinido. `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:64` |
| `V18.ParPeloTurnoVolta18Test` | **NUCLEO**, C9/L-084 de 540 min e crédito único dos mesmos PKs, 240 min nas duas ordens de vigência. `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:27` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:40` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:76` |
| `V18.MotorVolta18Test` | **NUCLEO**, isolamento da admissão entre fatias. `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:121` |
| `ponto.tests.test_ata_com_par_disjunto.AtaComParDisjuntoTest` | **NUCLEO**, A1 com os dois pares via apuração na comp. 11, contraste com a comp. 10 e com Comercial inelegível. `app/ponto/tests/test_ata_com_par_disjunto.py:92` · `app/ponto/tests/test_ata_com_par_disjunto.py:98` · `app/ponto/tests/test_ata_com_par_disjunto.py:108` |

#### Portas de exportação e retrato

| Rótulo | Classe e referência |
|---|---|
| `V12P.previsto_sem_resposta_grava_reserva_legada_e_veta_so_a_fatia_elegivel` | **NUCLEO**, reserva legada e ausência de certificado na v6. `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:69

[truncado em 20000 de 37657 caracteres]

## 16/12 23:09 · sessao 563aa1cf7f5e · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: provar a releitura da decisão em duas transações e isolar o corte | onde: app/ponto/services/fechamento.py:1387

**A trava da decisão de HE é a linha do Colaborador.** A candidata toma Empresa → Colaborador, relê a empresa do colaborador e compara a decisão vigente com a foto usada na apuração. Se a foto mudou, reapura com as travas já tomadas e descarta o resultado anterior. A trava da Empresa serializa a corrida com entrega do TXT ou publicação do holerite. A decisão humana, por sua vez, toma Colaborador → `DecisaoHE`, inclusive quando ainda precisa criar a primeira decisão. As sentinelas em `on_commit` registram a ordem. As travas de linha são adquiridas no banco. `app/ponto/services/fechamento.py:1350` · `app/ponto/services/fechamento.py:1387` · `app/chamados/models.py:3202` · `app/ponto/portas/he.py:151` · `app/ponto/portas/he.py:219` · `app/folha/export.py:615` · `app/holerite/management/commands/processar_lote_holerite.py:138`

### Censo de corte

O corte abaixo cobre as mudanças de produção listadas no anexo. **FICA** identifica o requisito do núcleo, sujeito às correções apontadas. Os números das fatias seguem `x_backlog_par.txt:1–5`. A atribuição de cada linha ao diff com a base está [nao verificado].

| Arquivo de produção | Corte |
|---|---|
| `app/core/regua_cct.py:428` | **FICA** — a fábrica recebe a competência empresarial e injeta a versão de HE que habilita o 12x36. |
| `app/escala/services/cadastro_realidade.py:430` | **FICA** — leitura de C9 na lista. Mostra o par fechado acima do teto a partir da lavra do indicador. |
| `app/folha/export.py:615` | **MISTO** — ficam a trava compartilhada onde entrega e lavra precisam se serializar e o impedimento cadastral usado pelo bloqueio mínimo. A montagem e classificação especiais do TXT, inclusive a projeção de abertos para o carimbo, vão para 3/5. A ampliação geral da trava fica com `PORTA-CONFERE-TRAVA`. `app/folha/export.py:63` · `app/folha/export.py:646` · `app/folha/export.py:957` · `app/docs/BACKLOG.md:2121` |
| `app/folha/management/commands/lavrar_retrato_folha.py:81` | **SAI → 5/5** — trava da Empresa e preservação seletiva de linhas elegíveis na foto entregue ou paga. `x_backlog_par.txt:5` |
| `app/folha/management/commands/regerar_txt_dominio.py:123` | **MISTO** — fica a recusa na emissão efetiva sem resultado certificado. Vão para 3/5 a reapuração e comparação de matrículas/rubricas, o fluxo de avisos e o protocolo de arquivo novo e recuperação. A retirada da comparação depende de uma conferência equivalente de que o conteúdo vem da lavra certificada. `app/folha/management/commands/regerar_txt_dominio.py:47` · `app/folha/management/commands/regerar_txt_dominio.py:133` · `app/folha/management/commands/regerar_txt_dominio.py:174` · `x_backlog_par.txt:3` |
| `app/folha/models.py:175` | **FICA** — a porta de registro precisa recusar a emissão sem certificação antes de criar o histórico do TXT. A recusa adicional por competência entregue ou paga é decidida no helper e segue o corte dele. `app/folha/models.py:186` · `app/folha/porta_export.py:1639` |
| `app/folha/porta_export.py:384` | **MISTO** — ficam a exigência de medição reconhecida e a recusa de elegível sem resposta. Vão para 3/5 a comparação detalhada de matrículas/rubricas, o teto diagnóstico e as verificações de formato que excedem o bloqueio mínimo. A publicação de avisos acompanha a Pauta DP. `app/folha/porta_export.py:703` · `app/folha/porta_export.py:935` · `app/folha/porta_export.py:1555` · `app/folha/porta_export.py:1606` · `app/folha/porta_export.py:1641` · `x_backlog_par.txt:3` · `app/docs/BACKLOG.md:2147` |
| `app/folha/views.py:142` | **MISTO** — ficam o bloqueio do POST e o transporte do resultado. Enquanto o POST apurar ao vivo, precisa travar os colaboradores elegíveis antes da leitura. Vão para 3/5 a reapuração específica do TXT, a comparação de conteúdo com o gravado e os efeitos administrativos associados à emissão. `app/folha/views.py:194` · `app/folha/views.py:214` · `app/folha/views.py:250` · `app/folha/views.py:300` · `x_backlog_par.txt:3` |
| `app/holerite/management/commands/processar_lote_holerite.py:130` | **SAI → COMPETENCIA-PAGA-UM-JUIZ** — protocolo de publicação Empresa → Colaborador quando o cadastro dá a empresa → Lote, com releitura do conjunto de empresas. É dependência da proteção contra corrida com o marco pago, se ela for mantida. `app/holerite/management/commands/processar_lote_holerite.py:138` · `app/docs/BACKLOG.md:2524` |
| `app/holerite/views.py:1173` | **SAI → COMPETENCIA-PAGA-UM-JUIZ** — locks e retentativa no upload avulso e veto à retirada do último comprovante de pagamento. `app/holerite/views.py:1177` · `app/holerite/views.py:1198` · `app/docs/BACKLOG.md:2524` |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:62` | **SAI → Pauta DP do pago × devido**, registrada na E1. O comando recebe a indisponibilidade e publica aviso com as evidências. O núcleo conserva o motivo da recusa em memória. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:193` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:234` · `app/docs/BACKLOG.md:2147` |
| `app/ponto/adaptador_motor.py:37` | **FICA** — transporta a identidade, o veredito do par e as pausas já julgadas para o motor. `app/ponto/adaptador_motor.py:85` |
| `app/ponto/calculador/alimentacao.py:555` | **SAI → O-DIA-PAGO S5** — projeção das rubricas da PAR para a versão `oraculo`. O fechamento chama esse trecho na lavra de sombra após gravar a versão `motor`. `app/ponto/calculador/alimentacao.py:574` · `app/ponto/services/fechamento.py:1719` · `app/ponto/services/fechamento.py:1761` · `app/docs/BACKLOG.md:1288` |
| `app/ponto/calculador/regras.py:395` | **FICA** — partição de folga trabalhada pelo dia da jornada, pelo juízo do feriado e pelo sinal C9. A partição alimenta mensal e diária. `app/ponto/calculador/regras.py:406` · `app/ponto/services/dia_pago.py:144` |
| `app/ponto/janela_he.py:203` | **FICA** — leitura das pontas líquidas, do estado e da resposta da consulta publicados por jornada. Usada pelo espelho e pelo leitor de HE. `app/ponto/services/espelho.py:430` · `app/ponto/services/he_pendente_lavrado.py:90` |
| `app/ponto/janelas.py:12` | **FICA** — envelope e carga das bordas para o mesmo par atravessar a competência como contexto, com crédito no dia dono. `app/ponto/janelas.py:22` · `app/ponto/services/fechamento.py:265` · `app/ponto/services/fechamento.py:404` |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:103` | **SAI → GUARDA-09-TODO-ESCRITOR / O140** — colheita e backfill do campo de furo em diária exportada, com vetos e reversão. O núcleo mantém a produção do furo na passagem normal. `app/ponto/management/commands/apurar_furo_da_exportada.py:122` · `app/ponto/services/fechamento.py:1406` · `app/docs/BACKLOG.md:1819` · `app/docs/BACKLOG.md:2692` |
| `app/ponto/management/commands/desvio_o68b.py:194` | **SAI → O68b** — ampliação de travas e retentativa por troca de empresa na reversão de um snapshot. Destino proposto pela operação que o comando executa. `app/ponto/management/commands/desvio_o68b.py:209` · `app/docs/BACKLOG.md:1268` |
| `app/ponto/management/commands/lavrar_he_pendente.py:37` | **SAI → Gestão de HE / O273** — mudança no comando de retrato, incluindo a saída por competência entregue ou paga. A decisão e a relavra de dinheiro ficam na porta de HE e no fechamento. `app/ponto/management/commands/lavrar_he_pendente.py:39` · `app/ponto/portas/he.py:564` · `app/docs/BACKLOG.md:1311` · `app/docs/BACKLOG.md:1752` |
| `app/ponto/management/commands/plano_b_no_dinheiro.py:78` | **SAI → MOTOR-LE-O-TURNO-DIA-DO-PAR** — instrumentação que cruza a identidade dos pares da ata com o resultado do motor. Destino proposto pelo objeto da medição. `app/ponto/management/commands/plano_b_no_dinheiro.py:86` · `app/docs/BACKLOG.md:2128` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:59` | **SAI → MOTOR-LE-O-TURNO** — adapta o vigia à competência, aos turnos e às pausas publicados pelo motor elegível. `app/ponto/management/commands/vigiar_motor_autoridade.py:73` · `app/ponto/management/commands/vigiar_motor_autoridade.py:86` · `app/docs/BACKLOG.md:2531` |
| `app/ponto/motor_calculo_v2.py:904` | **FICA no 12x36 liberado** — foto da decisão, identidade do par, C9, cálculo definitivo e HE consolidada por jornada. Partido e Comercial pertencem a 2/5. A emissão do alerta provisório e as duas chamadas que materializam dobra precisam de correção no núcleo. `app/ponto/motor_calculo_v2.py:1693` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:2173` · `app/ponto/motor_calculo_v2.py:3004` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3504` · `x_backlog_par.txt:2` |
| `app/ponto/portas/he.py:151` | **MISTO** — ficam a trava de Colaborador antes de consultar/criar/alterar `DecisaoHE` e a relavra pelo escritor canônico. Saem para a Gestão de HE/O273 o acoplamento ao retrato e a extensão da guarda de Empresa na revogação por causa desse retrato. A ordem e a proteção da folha entregue são tratadas com o escritor do mensal. `app/ponto/portas/he.py:219` · `app/ponto/portas/he.py:376` · `app/ponto/portas/he.py:518` · `app/ponto/portas/he.py:545` · `app/ponto/portas/he.py:564` · `app/docs/BACKLOG.md:1752` |
| `app/ponto/portas/regen_exportada.py:267` | **SAI → REGEN-EM-EXPORTADA** — veto novo e regra de ordem na regeneração de células. A chamada ao fechamento continua passando pela validação comum da lavra. `app/ponto/portas/regen_exportada.py:290` · `app/docs/PROMPTS.md:3562` |
| `app/ponto/services/cartorio.py:162` | **MISTO** — ficam a versão de HE por jornada a partir da comp. 11 e a seleção dessa versão. Vão para 4/5 a expansão do tratamento de ata/célula e os adiamentos associados. A expansão geral da disciplina de locks vai para `PORTA-CONFERE-TRAVA`. `app/ponto/services/cartorio.py:288` · `app/ponto/services/cartorio.py:1073` · `app/ponto/services/cartorio.py:1318` · `app/ponto/services/cartorio.py:2474` · `x_backlog_par.txt:4` · `app/docs/BACKLOG.md:2121` |
| `app/ponto/services/dia_pago.py:144` | **MISTO** — fica a lavra diária com jornada e rubricas da mesma passagem do mensal, inclusive C9. Saem a ampliação da guarda no backfill de furo para `GUARDA-09-TODO-ESCRITOR` e a guarda avulsa de acervo para a obra dona do `DiaPago`. Para a chamada pelo mensal, a validade da decisão é conferida no atomic do fechamento. `app/ponto/services/dia_pago.py:164` · `app/ponto/services/dia_pago.py:417` · `app/ponto/services/dia_pago.py:730` · `app/ponto/services/fechamento.py:1719` · `app/docs/BACKLOG.md:1287` · `app/docs/BACKLOG.md:2692` |
| `app/ponto/services/espelho.py:1016` | **MISTO** — ficam a entrada compartilhada de apuração com competência e a leitura mínima de dia e pendência. Vão para 4/5 a apresentação de recortes, o riscado e a projeção ampliada para o espelho. `app/ponto/services/espelho.py:421` · `app/ponto/services/espelho.py:802` · `app/ponto/services/espelho.py:1217` · `x_backlog_par.txt:4` |
| `app/ponto/services/fechamento.py:268` | **MISTO** — ficam apuração definitiva, vínculo canônico, crédito único por identidade, recusa por insumo indisponível, releitura sob trava, mensal e diária. Saem a publicação do aviso para Pauta DP, a reforma geral de travas de lote/evento para `PORTA-CONFERE-TRAVA` e a resposta nova da aprovação individual por decisão expressa do aval. A comparação própria da vigência deve ir para a juíza. `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:404` · `app/ponto/services/fechamento.py:979` · `app/ponto/services/fechamento.py:1216` · `app/ponto/services/fechamento.py:1387` · `app/ponto/services/fechamento.py:1719` · `app/ponto/services/fechamento.py:1923` · `app/ponto/services/fechamento.py:2610` · `app/escala/alimentacao.py:240` · `x_aval.txt:1` |
| `app/ponto/services/he_pendente_lavrado.py:58` | **MISTO** — fica o leitor de minutos da jornada e da consulta indisponível, usado na decisão automática. Vão para Gestão de HE/O273 a simulação de revogações, a publicação em lote e a relavra parcial do retrato. O retrato da folha e PDF seguem em 5/5. `app/ponto/services/he_pendente_lavrado.py:90` · `app/ponto/services/he_pendente_lavrado.py:175` · `app/ponto/services/he_pendente_lavrado.py:229` · `app/ponto/services/he_pendente_lavrado.py:300` · `app/ponto/services/ponta_pequena.py:65` · `app/docs/BACKLOG.md:1752` · `x_backlog_par.txt:5` |
| `app/ponto/services/ponta_pequena.py:65` | **FICA** — consome a medida da jornada e evita transformar consulta indisponível em recusa automática. `app/ponto/services/ponta_pequena.py:98` |
| `app/ponto/services/teto_na_lista.py:73` | **FICA** — para o 12x36 elegível, transporta o C9 publicado com estado e PKs para a lista. A leitura atual depende da autoridade compartilhada com o espelho. `app/ponto/services/teto_na_lista.py:89` · `app/ponto/services/teto_na_lista.py:113` |
| `app/ponto/turnos.py:51` | **FICA** — identidade estável pelos PKs, par certificado e C9 sinalizado pelo juiz, preservado o envelope de 26 h. Extensão da regra a Partido e Comercial segue em 2/5. `app/ponto/turnos.py:61` · `app/ponto/turnos.py:1115` · `app/ponto/turnos.py:1515` · `x_backlog_par.txt:2` |
| `app/ponto/views.py:1539` | **SAI por decisão expressa do aval** — retirar a resposta nova na aprovação individual e restaurar o contrato de segunda aprovação com `ValueError`. O teste anterior cobra a exceção e uma única linha. `app/folha/tests/test_porta_folha.py:58` · `x_aval.txt:1` |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:248` | **SAI → 3/5 / PORTA-MEDE-A-QUE-VAI-SAIR** — agregação e apresentação de metadados textuais do selo. A prova mínima de medição continua no carimbo da porta. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:312` · `app/folha/porta_export.py:935` · `app/docs/BACKLOG.md:2507` · `x_backlog_par.txt:3` |

### Dependências que condicionam o corte

- **Validade da decisão até a lavra.** Preservar a foto de entrada, a trava compartilhada de **Colaborador**, a releitura sob essa trava e a reapuração ou recusa antes de gravar. A foto é um mapa `dia → estado`; consulta que falha retorna `None`, e consulta bem-sucedida sem decisão retorna `{}`. A prova se aplica ao estado consumido pelo motor e aos escritores que participam da trava. A foto inclui recusas do sistema mesmo revogadas; equivalência com `vigentes()` para toda transição de revogação [nao verificado]. `app/ponto/motor_calculo_v2.py:1693` · `app/ponto/motor_calculo_v2.py:1726` · `app/ponto/services/fechamento.py:1204` · `app/ponto/services/fechamento.py:1379` · `app/ponto/services/fechamento.py:1387`
- **Entrega e pagamento.** Enquanto o caminho retiver o veto por marco, a ordem mínima dessa corrida é **Empresa → releitura do marco → Colaborador → releitura da decisão → mensal/diária**. Os escritores do marco precisam compartilhar a trava da Empresa. Retirar a participação da publicação do holerite enquanto se conta com esse veto abre a corrida. A proteção histórica da `GUARDA_COMPETENCIA` e a vedação nova para todo 12x36 elegível têm escopos distintos. O recorte da lei manda recalcular fora da guarda, preservando o TXT anterior e a trilha. Aval específico para o veto mais amplo [nao verificado]. `app/ponto/services/fechamento.py:1350` · `app/ponto/services/fechamento.py:1377` · `app/ponto/services/fechamento.py:2156` · `app/holerite/management/commands/processar_lote_holerite.py:138` · `LEIS.md:160` · `LEIS.md:161`
- **Export certificado.** Hoje, a prova está distribuída: o selo mede pela autoridade usada pelo espelho; o POST e o regerador confrontam a apuração com o gravado; `registrar` reconfere carimbo, versão, falta de medida e formato. Para transferir a comparação a 3/5, é preciso que a emissão ainda receba o resultado certificado ou valide que o conteúdo veio dele. A vinculação do conteúdo à lavra somente pelo carimbo atual está [nao verificado]. `app/folha/porta_export.py:577` · `app/folha/porta_export.py:1629` · `app/folha/views.py:250` · `app/folha/management/commands/regerar_txt_dominio.py:174` · `app/folha/models.py:186`
- **C9, pendência e avisos.** A lista C9, a medição do export e a decisão de ponta pequena ainda consomem a autoridade ou os campos que passam pelo espelho e pela Gestão de HE. O leitor mínimo fica junto com o núcleo. A recusa por falta de resposta precisa sobreviver à remoção de `publicar_aviso()` e `emissao_com_avisos()`. `app/ponto/services/teto_na_lista.py:89` · `app/folha/porta_export.py:587` · `app/ponto/services/he_pendente_lavrado.py:76` · `app/ponto/services/ponta_pequena.py:98` · `app/ponto/services/fechamento.py:1216` · `app/folha/porta_export.py:1555`

### Teste concorrente reproduzível do item 2 [nao verificado]

1. **Preparação.** Usar `TransactionTestCase` com duas conexões PostgreSQL independentes, relógio fixo, fixture confirmada antes de abrir as duas transações e comp. 11 aberta. Reaproveitar o caso da volta 15 com os mesmos PKs e `AUTORIZADO`, cujo gabarito é **8 h de HE100 no mensal e 8 h no `DiaPago`**. O teste existente intercala a recusa na mesma execução por mock. A corrida da volta 9 disputa publicação de holerite com fechamento. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:28` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:228` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`
2. **T2 confirma antes da releitura.** T1 abre o recálculo real e pausa na saída de `apurar_por_fatia`, depois de capturar `AUTORIZADO` e antes da trava de Colaborador. Esse é o ponto de encontro. T2 chama a porta real `decidir_he` para gravar `NAO` e confirma seu atomic. Só então liberar T1. Exigir que T1 detecte a diferença, reapure e deixe **0 h no mensal e 0 h na diária**, com um único crédito do par pelos mesmos PKs. O mutante que pula a releitura deve deixar T1 gravar a conta velha e falhar nesse teste. `app/ponto/services/fechamento.py:1201` · `app/ponto/services/fechamento.py:1387` · `app/ponto/portas/he.py:219` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:93`
3. **T1 releu antes de T2.** Pausar T1 após a releitura sob Colaborador e antes de escrever. T2 tenta `decidir_he` para o mesmo colaborador. Confirmar com `pg_blocking_pids` que T2 espera por T1, liberar T1 e observar o commit da lavra de **8/8** antes de autorizar T2 a concluir a troca. Depois que T2 confirmar a recusa e o evento relavrar, deve ficar **0/0**. Usar eventos com timeout nos pontos de encontro. Esse controle verifica o intervalo entre releitura e commit. `app/ponto/services/fechamento.py:1379` · `app/ponto/services/fechamento.py:1719` · `app/chamados/models.py:3202` · `app/ponto/portas/he.py:255` · `app/ponto/tests/test_f4e_ordem_batida.py:243`

**Pendências de prova.** Na candidata ainda há comparação própria de vigência, sucesso silencioso na segunda aprovação, publicação de alerta na passagem provisória e materialização de dobra em dois pontos. Proteger a segunda chamada de dobra pelo juiz, como pede o brief 19a2, ainda deixa duas chamadas quando ambas passam. O aval exige uma materialização após consolidar os minutos. A dupla materialização no código é verificável; dobra indevida em produção [nao verificado]. A matriz isolada dos construtores, o teste concorrente, o SQL incremental de C8, ruff e mypy estão [nao verificado]. `app/ponto/services/fechamento.py:389` · `app/ponto/services/fechamento.py:1923` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3393` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3504` · `x_aval.txt:1`

## 16/12 23:09 · sessao fb5c6709ab6e · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: resolver com Ronald o escopo do motor e corrigir o brief da 19a2 | onde: app/ponto/motor_calculo_v2.py:3169

A 19a2 corrige **quem autoriza** a segunda chamada da dobra, mas o brief conserva as duas materializações que o aval manda reduzir a uma. A autorização por linha também ficou ambígua. A condição de **PARADA para redesenho** ainda não está demonstrada. `x_aval.txt:1` · `x_brief_19a2.md:20` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3507`

### 1. Vigência, lei e triagem

- **Vigência.** Na cópia `35ae89c42`, identificada como HEAD no recorte, `fechamento.py:232` é o comentário que aponta para `vinculo_do_dia`. As chamadas estão em `:239` e `:274`. Na candidata, a juíza continua em `alimentacao.py:240`, com o mesmo arquivo da cópia `35ae89c42`. As chamadas equivalentes ficam em `fechamento.py:349` e `:385`. A linha `:232` da candidata importa o carregador de células, e `:254` completa os insumos da ata. A referência Git `main` independente dessas cópias está [nao verificado]. `35ae89c42/app/ponto/services/fechamento.py:232` · `35ae89c42/app/ponto/services/fechamento.py:239` · `35ae89c42/app/ponto/services/fechamento.py:274` · `app/escala/alimentacao.py:240` · `app/ponto/services/fechamento.py:232` · `app/ponto/services/fechamento.py:254` · `app/ponto/services/fechamento.py:349` · `app/ponto/services/fechamento.py:385`
- **A comparação própria existe.** Em `:389`, o fechamento compara o fim da vigência da geradora de uma célula editada para decidir se pede outro vínculo para a troca. A lei escrita responde à autoridade e à cobertura. Texto corrigido: **a juíza resolve a vigência, inclusive o fim da geradora. Uma geradora encerrada ainda vale no dia que sua vigência cobre. A troca confirmada conserva a precedência prevista no aval e consome a resposta da juíza.** É o que o brief da 19b pede. O resultado da implementação está [nao verificado]. `app/ponto/services/fechamento.py:385` · `app/ponto/services/fechamento.py:389` · `app/escala/alimentacao.py:284` · `app/escala/alimentacao.py:294` · `app/docs/PROMPTS.md:1443` · `LEIS.md:155` · `x_brief_19b.md:20`
- **L-086.** Confere a revogação **da cláusula de feriado**, pelo corte de **27/09, 03:xx**. Texto corrigido: **o feriado é o do dia de início julgado da jornada e a dobra segue `feriado_em_dobra` do ciclo, inclusive em plantão previsto. O 12x36 tem feriado simples como regra do ciclo, com exceção por cláusula de CCT cadastrada.** A cláusula de domingo previsto continua vigente. A emenda da L-097 de 27/11 manda pagar o feriado elegível diretamente pelo ciclo. O comentário da candidata em `:3494` ainda reproduz o critério revogado. `LEIS.md:117` · `LEIS.md:119` · `LEIS.md:120` · `app/ponto/motor_calculo_v2.py:1101` · `app/ponto/motor_calculo_v2.py:1140` · `app/ponto/motor_calculo_v2.py:3494` · `app/ponto/motor_calculo_v2.py:4308` · `app/core/regua_cct.py:477`
- **Triagem.** O anexo fecha em **118 ocorrências em 33 módulos**, com **74 erros + 44 falhas**. Os subtotais também fecham: **83 (a) + 17 (b) + 1 (c) + 11 (d) + 6 sem causa final**. Os seis são Inventário (1), O10b (2), RED7 (1) e REGEN ORM (2). O **+1 SQL** aparece nos quatro cenários do selo. A atribuição à trava de Empresa, as causas finais dos seis e a recontagem pelo resultado bruto estão [nao verificado]. `x_triagem.md:5` · `x_triagem.md:18` · `x_triagem.md:24` · `x_leitura_diag.md:7`
- **Demais afirmações do aval.** O código restringe HE por jornada a `Motor12x36ComEscala` do ciclo 12x36 a partir da comp. **11/2026**. Há teste dos **mesmos PKs creditados uma vez**, com **240 min** nas duas ordens de vínculos, e porta de TXT que recusa a passagem elegível sem testemunha pronta, versão reconhecida ou medição completa. A L-110 sustenta os gabaritos pela regra e as propriedades fixas. O resultado da matriz de isolamento, da suíte do núcleo, de ruff e de mypy na integração está [nao verificado]. `app/ponto/motor_calculo_v2.py:902` · `app/ponto/services/cartorio.py:162` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:76` · `app/folha/porta_export.py:1629` · `LEIS.md:138` · `x_aval.txt:1`

### 2. Quais linhas do motor estão liberadas

Pela letra do **COMBOIO-2130**, a autorização é **por escopo e invariantes, sem lista de linhas**. `:2094`, `:3168` e `:3393–3396` cabem nesse critério quanto ao assunto que tratam. O resultado ainda tem de preservar o juiz existente, o dia julgado, as regras de intervalo e tolerância, o escritor único de C9 e o rito de sombra e opus. A redação original sobre a flag também recebeu o corte posterior **L031-BATIDA-CURTA-2207**, que a restringe à pausa sem batida. `x_avais_motor.txt:9` · `app/docs/PROMPTS.md:3700` · `app/docs/PROMPTS.md:3704` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3168` · `app/ponto/motor_calculo_v2.py:3393`

Pela letra do **PAR-INTEGRADOR-V2**, “só nas linhas já liberadas” admite ler a autorização do COMBOIO como válida e também admite uma restrição nominal. O aval novo não identifica uma lista fechada nem um SHA de referência. As listas numeradas anteriores eram de cortes e bases específicos. A tabela 2 aparece no brief como mapa. **A lei escrita não resolve qual leitura Ronald quis.** Frase para decidir: **“O item 3 mantém o COMBOIO-2130 por escopo e invariantes ou passa a exigir lista fechada? Se for lista fechada, qual SHA e quais linhas estão autorizados?”** `x_aval.txt:1` · `x_avais_motor.txt:2` · `x_avais_motor.txt:9` · `x_brief_19a2.md:8` · `x_parada_19a.md:3`

### 3. Feriado e R8

| Ponto na candidata | O que escreve |
|---|---|
| `app/ponto/motor_calculo_v2.py:3504` | `calcular_periodo` faz a **primeira dobra por par** em `:3507`. No feriado simples que cai no `else`, `:3541` grava eventual HE50/100 e `:3550` grava o split noturno. O dia comum e o feriado simples autorizado com janela vigente saem antes, em `:3496`. |
| `app/ponto/motor_calculo_v2.py:1800` | O bloqueio de dia sem previsto zera HE, HE100 feriado e os splits noturnos quando o par cai nessa guarda. O mensal chama esse bloqueio em `:3016`. |
| `app/ponto/motor_calculo_v2.py:3166` | Com prorrogação noturna, mais de um par e janela unida, o mensal escreve novamente o noturno e chama de novo o escritor da dobra em `:3169`, por par, sob guarda do valor já gravado. O ramo alternativo reaplica o split de HE em `:3171`. |
| `app/ponto/motor_calculo_v2.py:2173` | O escritor de HE comum da jornada, chamado em `:3178`, grava total, HE50, HE100 e o indicador de HE100. O split de HE noturna sai de `:1259`. |
| `app/ponto/motor_calculo_v2.py:2192` | O helper da dobra é o mesmo nas duas chamadas. Usa os campos de HE como intermediários em `:2208`, chama o split e fixa total, HE100, HE100 feriado, HE100 noturna e indicador em `:2214`. |

**A lei escrita resolve a divergência da 19a2.** Texto corrigido: **na passagem `he_por_jornada`, recolher os minutos sem materializar a dobra por par e publicar as rubricas uma vez, no fechamento do grupo consolidado, sob o juízo positivo do dia.** O ponto da publicação fica no bloco de `:3152`, depois da união das janelas e antes do saldo de banco em `:3182`. A dobra usa a rotina existente, com os pares consolidados, sem usar as colunas finais como área de cálculo. A guarda nova em `:3168` sozinha ainda deixa a chamada de `:3507` e a chamada de `:3169`. O selo atual cobra juízo positivo em cada chamada. O aval novo também cobra **uma chamada efetiva de materialização**. `x_aval.txt:1` · `LEIS.md:65` · `LEIS.md:115` · `LEIS.md:120` · `app/ponto/motor_calculo_v2.py:835` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3507` · `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:367`

Na lavra da folga-feriado, o caminho elegível com C9 lê as rubricas do par. O helper compartilhado ainda deriva a dobra para folgas **sem** C9 nos caminhos que alcançam esse ramo. Mensal e `DiaPago` consomem esse helper. Isso localiza a derivação residual, sem evidência de dois pagamentos na passagem elegível. `app/ponto/calculador/regras.py:424` · `app/ponto/services/dia_pago.py:139` · `app/ponto/services/dia_pago.py:154` · `app/ponto/services/dia_pago.py:284` · `app/ponto/services/fechamento.py:1497`

**R8 procede e a letra alcança as duas pontas.** A candidata força `autorizado=False` para medir e só reaplica o sim depois. A saída provisória acusa em `:2094`. A entrada também recebe a janela provisória e pode acusar em `:2036`. Texto corrigido pelo aval: **a medição provisória das duas pontas não publica. O estado definitivo governa o alerta.** No caso R8, o sim espera **800/420/80/0** e nenhum alerta. Não e silêncio esperam alerta. A cobertura da entrada pelo diff final da 19a2 está [nao verificado]. `x_aval.txt:1` · `x_brief_19a2.md:21` · `app/ponto/motor_calculo_v2.py:2036` · `app/ponto/motor_calculo_v2.py:2094` · `app/ponto/motor_calculo_v2.py:3393` · `app/ponto/motor_calculo_v2.py:3412` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:129`

### 4. Segunda aprovação

A base da obra chamava `save()`, que levantava `ValueError` ao reaprovar. A troca já está na **v6.8**: sob trava, o serviço passou a devolver o objeto aprovado sem salvar de novo. Na candidata, isso está em `fechamento.py:1923–1928`. A volta exata que introduziu a mudança, entre a v6.5 ainda com o contrato antigo e a v6.8, está [nao verificado]. `f07a83619/app/ponto/services/fechamento.py:1602` · `0ac3d393a/app/ponto/services/fechamento.py:1650` · `ba4dfa32f/app/ponto/services/fechamento.py:1688` · `app/ponto/models.py:500` · `app/ponto/services/fechamento.py:1923`

`test_porta_folha.py:58` exige a exceção na **segunda** aprovação. A view individual transforma o objeto devolvido em sucesso e trata `None` como recusa. Na candidata, `None` ocorre se a linha sumiu ou mudou de empresa. Os testes da volta 6 e do acervo cobram **primeira** aprovação bem-sucedida e preservação do dinheiro gravado. Lote e TXT chamam `aprovar_lote`, que tem contrato próprio. `app/folha/tests/test_porta_folha.py:58` · `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1921` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:342` · `app/ponto/tests/test_par_pelo_turno_acervo.py:627` · `app/ponto/views.py:1386` · `app/folha/views.py:264`

O aval responde diretamente: **sob a trava, a segunda aprovação volta a levantar `ValueError`, sem nova escrita nem carimbo.** Isso desfaz o sucesso silencioso da repetição. A releitura e o `save(update_fields=...)` da primeira aprovação têm cobertura própria contra a regravação de valores antigos. A 19b pede a volta do contrato. A 19a2 trata do motor e a 19c é só de testes. Pelos briefs, nenhuma das três contraria a volta. Os diffs finais estão [nao verificado]. `x_aval.txt:1` · `x_brief_19b.md:21` · `x_brief_19a2.md:5` · `x_brief_19c.md:7` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:342`

### 7. Condição de parada

**O bloqueio atual é de conferência do aval e da 19a2. Redesenho obrigatório está [nao verificado].** A comparação de vigência pode sair do fechamento para a juíza existente. A segunda materialização pode sair do cálculo por par e ficar no fechamento do grupo. Para a garantia transacional, o mensal já relê a foto de HE sob a trava do colaborador e refaz a apuração antes da escrita quando ela muda. O teste concorrente localizado disputa **publicação de holerite × fechamento**. A prova reproduzível de **mudança da decisão de HE entre apuração e lavra** está [nao verificado]. `app/escala/alimentacao.py:240` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/services/fechamento.py:1380` · `app/ponto/services/fechamento.py:1387` · `app/ponto/portas/he.py:219` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:140`

A comparação própria, a guarda da regravação e a janela provisória já aparecem em voltas anteriores. Isso prova **persistência no código**. O histórico também registra uma tentativa anterior encerrada por devoluções recorrentes de pausa/intra. Para a v6.18, a repetição da **mesma falha causal já diagnosticada** na volta integrada seguinte, ou uma cura que quebre outra invariante antes satisfeita, está [nao verificado]. O dado disponível sustenta devolver a divergência de escopo ao Ronald e aplicar a regra já escrita de uma materialização. `599f31bef/app/ponto/services/fechamento.py:329` · `7b1c25fb4/app/ponto/motor_calculo_v2.py:3172` · `ea7f08a32/app/ponto/motor_calculo_v2.py:3395` · `app/docs/PROMPTS.md:3728` · `x_triagem.md:17` · `x_aval.txt:1`

## 16/12 23:08 · sessao 508da40230a3 · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: preservar os motivos da recusa e fechar a corrida com férias | onde: app/ponto/portas/celula.py:1175

**BLOQUEIA**

1. **A ausência viva passou a esconder outros motivos.** Com cartas válidas, ausência e vínculo vencido, competência lavrada ou empresa diferente, a base informava esse impedimento. Com ausência e dia cedido sem plantão, a base acumulava os dois avisos. A j7 devolve só o aviso de ausência. Todo caminho que consultava ausência continua consultando. Data igual e cartas inválidas continuam saindo antes. `x_diff_j7.patch:40`, `app/ponto/portas/celula.py:1131`, `app/ponto/portas/celula.py:1163`, `app/ponto/portas/celula.py:1175`, `app/ponto/portas/celula.py:1201`
2. **A j7 amplia a janela de corrida com férias.** O atestado do DP usa a mesma trava dos donos. O agendamento de férias trava o período aquisitivo, e o espelho pula a trava do colaborador. Férias futuras podem confirmar entre a consulta nova e o ponto onde a base consultava. As trocas seguem sem reler a ausência. Execução concorrente em banco [nao verificado]. `app/ponto/views.py:2638`, `app/ponto/services/ausencia.py:442`, `app/ferias/views.py:315`, `app/ferias/services.py:498`, `app/ponto/services/ausencia.py:1574`, `app/ponto/services/cartorio.py:2415`, `x_diff_j7.patch:40`, `app/ponto/portas/celula.py:1211`

**J6 fechado na origem.** Por leitura, uma `suspensao` de 02 a 05/11 cobre os dias 03 e 04. Para A e B, isso alcança A cede, A assume, B cede e B assume. Os três estados vivos recusam antes da trilha e do `igual`, sem escrita. Rejeitada fica fora da consulta. `app/ponto/models.py:675`, `app/ponto/turnos.py:2972`, `app/ponto/services/ausencia.py:1030`, `app/ponto/portas/celula.py:993`, `app/ponto/portas/celula.py:1174`

**Mutantes.** O recorte registra seis falhas no RED da j7, J5.1–3 nos testes de porta pública, DNA/reedição e upload, e M1–M9 nos testes das regras indicadas. M10 atinge os testes de trilha, com duas falhas e um erro. A asserção exata de cada morte, o traceback de M10 e o vínculo da execução ao hash completo ficam [nao verificado]. `x_red.txt:1`, `x_red.txt:2`, `x_red.txt:8`, `x_red.txt:10`, `x_red.txt:14`, `app/ponto/tests/test_carta_permuta.py:42`

**FILA**

1. O selo de ordem diz cobrir as guardas, mas só intercepta `_barreiras_da_permuta`. Passaria com a nova consulta antes das travas. `app/ponto/tests/test_o10d_permuta_reciproca.py:516`, `app/ponto/tests/test_o10d_permuta_reciproca.py:539`
2. Rollback externo pode deixar o upload da carta. Chamador em produção [nao verificado]. `app/ponto/portas/carta_permuta.py:24`
3. Regeneração sem cobrança viva pode gravar sobre célula editada após ler `origem='gerada'`. Ocorrência [nao verificado]. `app/ponto/portas/celula.py:267`, `app/ponto/portas/celula.py:346`
4. P1 cobre o callback da troca. A edição avulsa segue sem esse selo. `app/colaboradores/tests/test_feriado_matriz_p1.py:205`, `app/ponto/portas/celula.py:770`
5. O BACKLOG ainda diz `d1=d2 aceito` e omite a tela como fatia 2. `app/docs/BACKLOG.md:2780`, `x_aval_v2.txt:2`, `x_aval_v2.txt:4`

A conferência foi estática. Duas janelas de leitura excederam o limite pedido. [nao verificado]

## 16/12 23:05 · sessao a05fdb8ae319 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: atualizar a documentação do gate | onde: app/docs/JUIZES.md:118

**BLOQUEIA — 0**

- O bloqueio da c1 fechou. Antes da recusa e antes do veredito, os testes exigem pai vivo, guarda ativa pelo juiz e exatamente uma recusa do próprio pai na trilha. O mutante libera o gate sem gravar essa trilha. Os dois testes falharam na nova asserção, com a mensagem dela. `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:69`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:199`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:216`, `x_relatorio_c3.md:13`, `x_red.txt:8`, `x_red.txt:10`
- A candidata passou 41 testes e a volta inteira passou 20.296, segundo o anexo. A docstring descreve a retenção inicial e os dois desfechos. `x_red.txt:2`, `x_red.txt:17`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:12`

**FILA — 2**

1. `JUIZES.md` ainda cita o contador removido. A abertura da docstring também pode nomear a função que o gate chama diretamente, `perguntas_que_seguram_csf`. `app/docs/JUIZES.md:118`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:3`, `app/chamados/models.py:741`
2. O censo marcou **2 → 0** órfãos sem dono, restaurando as duas definições em memória para medir o antes. O selo completo ainda reprovaria pelos dois falsos escritores de `_vivas_entre`, ante a base de zero. `bin/esmeril_chamado_censo.py:191`, `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/tests/test_esmeril_chamado_censo.sh:50`, `app/chamados/models.py:383`, `app/chamados/models.py:398`

Hash da cópia, execução de M1/M2 e texto literal da troca no relato c1 [nao verificado].

## 16/12 23:04 · sessao 0aabf8d41318 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: identificar a marca vigente que vincula o aceite RED-CERTO ao SHA e à volta, ou autorizar esse vínculo na marca V6 da sessão | onde: app/docs/PROMPTS.md:3225

**Decisão 6.** O formato obrigatório do aceite registra obra, teste e resultado. Duas voltas da mesma obra que exercitem o mesmo teste podem produzir a mesma linha de aceite. O exemplo arquivado que cita um commit o faz em texto livre e com SHA abreviado. A marca V6 que a colheita valida identifica obra, caminho e minuto do recibo. Falta uma publicação da sessão que permita ao juiz distinguir o aceite da volta atual de um aceite anterior. (`app/docs/PROMPTS.md:3224–3225`, `app/docs/RELATO-ARQUIVO.md:57278`, `bin/rc_sem_colher.py:190–198`, `bin/colher_rc.py:94–107`)

**O vínculo do término cabe no escopo.** O titular envia `PID <n>` e depois `RC <n>`, com término por sinal representado por `128 + sinal`. O leitor destacado já sobrevive ao `--uma-vez` e hoje descarta esse RC. Esse leitor pode registrar o fim e a identidade do recibo pela trilha existente. O registro comprova o término para o relógio compartilhado pela ACORDA, pela colheita e pela espera. O aceite do motivo do RED e dos mutantes é um ato da sessão. (`bin/codex_admissao.py:135–136`, `bin/codex_admissao.py:303–308`, `bin/acorda.py:195–212`, `bin/acorda.py:232–245`, `bin/colher_rc.py:104–113`, `bin/disjuntor.py:3929–3932`, `app/docs/PROMPTS.md:3225`)

Parei antes de editar conforme a regra de escopo. A atualização de `colher_rc.py` ficou pendente da validação compartilhada da leitura de triagem. A porta já publica o candidato e a marca V6 sob `lanca.lock`. Cura, REDs, mutantes, suíte, disparo real em mão única e medição posterior [nao verificado]. (`bin/colher_rc.py:137–168`)

## 16/12 23:03 · sessao 178ad3766d8e · TESTE-RETRATADA-INTERMITENTE · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir a dupla Django na ordem fuso → retratada, com `--parallel 1` | onde: app/core/tests/test_contract_fuso_uma_fonte.py:75

Alterei apenas o teste de fuso. Ele importa o módulo compartilhado antes da troca de fuso, carrega uma instância isolada sob `Pacific/Kiritimati` e confere que `Marcacoes` continua sendo a mesma classe no módulo compartilhado. [app/core/tests/test_contract_fuso_uma_fonte.py:75](/home/ronald/wt-codex-teste-retratada-intermitente-230001/app/core/tests/test_contract_fuso_uma_fonte.py:75) [nao verificado]

Na sonda sem banco, fuso → retratada perdeu `('E', '22:00')` na base para avulso, lote e rescisão. A candidata passou nos três subcasos. A comparação de fuso ainda falhou com `America/Sao_Paulo` fixo. Execução da dupla pelo runner Django [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:235`, `app/core/tests/test_contract_fuso_uma_fonte.py:85`

A outra chamada direta a `reload` encontrada fica em `bin/backlog_estado.py:61`. O teste a executa em subprocesso. `bin/tests/test_hook_stop_borda.sh:175`

O mutante repõe `reload(mod)`. A comparação de fuso passa e a asserção de identidade falha na sonda. `app/core/tests/test_contract_fuso_uma_fonte.py:85`, `app/core/tests/test_contract_fuso_uma_fonte.py:87`

```diff
--- a/app/core/tests/test_contract_fuso_uma_fonte.py
+++ b/app/core/tests/test_contract_fuso_uma_fonte.py
@@ -79,9 +79,7 @@
 
         marcacoes_antes = mod.Marcacoes
         with override_settings(TIME_ZONE='Pacific/Kiritimati'):
-            spec = importlib.util.spec_from_file_location('relatorios._pdf_espelho_teste_fuso', mod.__file__)
-            isolado = importlib.util.module_from_spec(spec)
-            spec.loader.exec_module(isolado)
+            isolado = importlib.reload(mod)
             self.assertEqual(str(isolado.BRT_TZ), 'Pacific/Kiritimati',
                              'a constante nao acompanhou o settings')
         self.assertIs(mod.Marcacoes, marcacoes_antes, 'o teste trocou a classe no modulo compartilhado') [nao verificado]
```

## 16/12 23:00 · sessao 8320c2c8f983 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter o `lanca.sh` produtor e o `r.rc` raspado da mesma execução | onde: bin/codex_pergunta.sh:98

**A decisão 3 bloqueia a fatia 1.** A trilha grava o par gatilho/lançador, a geração, o SHA do plano e o PID do Bash lançado. O produtor de `logs/<OBRA>/<etapa>/r.rc` é o `lanca.sh` da sessão. Nos selos da cópia, o recibo simulado tem apenas o código de retorno, com ou sem hora. Com esses campos, um zero recém-gravado no mesmo caminho pode vir tanto da execução registrada quanto de outra execução. O campo que distingue os dois casos no recibo real está [nao verificado]. (`bin/acorda.py:109–113`, `bin/acorda.py:195–212`, `bin/acorda.py:238–245`, `bin/codex_pergunta.sh:95–100`, `bin/tests/test_acorda.sh:97–100`, `bin/tests/test_colher_rc.sh:315–329`)

**A mesma lacuna alcança a decisão 7.** O `.id` vincula o laudo à chamada do verificador. O vínculo entre essa chamada e o `r.rc` que abriria a leitura segue [nao verificado]. `colher_rc.py` já publica o plano separado e a marca V6 sob a trava, após consultar o juiz compartilhado. A evidência que falta fica no produtor do recibo. (`bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1603–1611`, `bin/colher_rc.py:94–113`, `bin/colher_rc.py:155–168`)

Parei antes de editar, conforme a regra de escopo. Para retomar, falta uma amostra raspada do produtor e do recibo da mesma execução que mostre qual dado existente identifica o lançamento. Com essa prova, a regra dos 180 s pode ser aplicada no predicado que já é consultado pela ACORDA, pela colheita e pela espera. (`x_2_texto_corrigido.md:8`, `bin/rc_sem_colher.py:399–410`, `bin/acorda.py:232–235`, `bin/colher_rc.py:104–125`, `bin/disjuntor.py:3919–3932`)

Cura, REDs, mutantes, suíte, lançamento real em mão única e medição depois [nao verificado]. [nao verificado]

## 16/12 22:58 · sessao 1781f055ef63 · TESTE-RETRATADA-INTERMITENTE · leitura · origem=Code

RESUMO: o teste de fuso recria `Marcacoes` e o extrator do teste fica com a classe antiga | proximo: isolar a carga do teste de fuso | onde: app/core/tests/test_contract_fuso_uma_fonte.py:88

**Onde some.** `_coletar_dados_espelho` usa `dia['batidas']` no avulso e no lote. Na rescisão, usa marcações cruas e copia a condição de órfã por PK. `_build_story` desenha as marcas vivas com a classe `Marcacoes` vigente. O teste importou essa classe antes dos dois `reload`s e seu `isinstance` rejeita o objeto novo, mesmo quando ele contém `('E', '22:00')`. A sonda em memória reproduziu esse `[]`. `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:569`, `app/relatorios/pdf_espelho.py:595`, `app/ponto/tests/test_retratada_um_jeito.py:24`, `app/ponto/tests/test_retratada_um_jeito.py:111`, `app/core/tests/test_contract_fuso_uma_fonte.py:88`

**Por que alterna.** A falha aparece quando o teste de fuso roda depois da importação do teste de retratada e antes dele no mesmo processo. A distribuição dos workers nas rodadas anexadas é [nao verificado]. Esse mecanismo independe de relógio, memo, ordem de query, PK reaproveitada e mapas de vínculo ou célula. O mensal, o espelho e o calendário conferem a retratada das 02h. A cobrança positiva das 22h só ocorre nos três subcasos por origem. `app/core/runner_quarentena.py:52`, `app/core/tests/test_contract_fuso_uma_fonte.py:88`, `app/ponto/tests/test_retratada_um_jeito.py:226`

**Entrada de obra.** Por esse mecanismo, o PDF de espelho ou rescisão preserva a entrada que o renderizador recebeu. O falso vermelho afeta três subcasos da suíte. Impacto real em produção [nao verificado]. A cura cabe no teste de fuso, com a biblioteca padrão. `app/relatorios/pdf_espelho.py:595`, `app/relatorios/pdf_espelho.py:754`, `app/relatorios/pdf_espelho.py:769`, `app/ponto/tests/test_retratada_um_jeito.py:235`, `app/core/tests/test_contract_fuso_uma_fonte.py:86`

**CENSO FECHADO — identidade de `Marcacoes`**

- **Leitores:** construtor do PDF `app/relatorios/pdf_espelho.py:595` e extrator do teste `app/ponto/tests/test_retratada_um_jeito.py:111`.
- **Escritores:** definição da classe `app/relatorios/pdf_espelho.py:116`, referência capturada `app/ponto/tests/test_retratada_um_jeito.py:24`, recargas da classe `app/core/tests/test_contract_fuso_uma_fonte.py:88` e `app/core/tests/test_contract_fuso_uma_fonte.py:94`.

**DECISÕES / ARQUIVOS.** Carregar uma instância isolada de `pdf_espelho` sob o fuso alternativo e conferir a identidade da classe no módulo compartilhado antes e depois. A alteração proposta fica em `app/core/tests/test_contract_fuso_uma_fonte.py:75`.

**RED / mutante.** Rodar `test_MORDE_o_espelho_acompanha_o_settings` seguido de `test_saida_02h_retratada_aparece_na_vespera_inclusive_na_borda`, com `--parallel 1`. O RED deve cair nas três origens. O mutante que repõe `reload(mod)` deve derrubar também a asserção de identidade. Execução Django [nao verificado]. `app/core/tests/test_contract_fuso_uma_fonte.py:76`, `app/ponto/tests/test_retratada_um_jeito.py:238`

## 16/12 22:54 · sessao 4d49dabc9422 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir os dois falsos verdes e repetir os selos | onde: bin/esmeril_chamado_censo.py:101

**BLOQUEIA**

1. Os três censos ignoram uma chamada real no argumento padrão de um `def` homônimo. Em memória, `def com_dia_sem_celula(self, c=com_dia_sem_celula()): ...` deixou o dono sem vermelho nominal. O mesmo ocorreu com `pausas_de_celulas` em célula e turno. `bin/esmeril_chamado_censo.py:219`, `bin/esmeril_celula_censo.py:174`, `bin/esmeril_turno_censo.py:272`
2. `_vivas_entre` ainda deixa passar escrita. Redefini o método sob `if True` na própria classe, com `update(**{"status_local": novo})`. O censo completo deu `rc=0`, **0 escritas vermelhas e 2 exceções**, ambas do corpo antigo. O mesmo `update` no corpo original revoga a exceção. `bin/esmeril_chamado_censo.py:101`, `bin/esmeril_chamado_censo.py:143`, `app/chamados/models.py:376`

**FILA**

- Na base da célula, falta a menção do selo de chamado a `com_dia_sem_celula`. Turno bate fora do **0 → 2 SEM DONO** previsto. Chamado bate integralmente. O leitor de `FAMILIA` rodou com **5/7**. `bin/esmeril_celula_censo_de_hoje.txt:31`, `bin/tests/test_esmeril_chamado_censo.sh:221`, `bin/esmeril_turno_censo_de_hoje.txt:6`, `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/esmeril_familias.py:38`

Os plantios simples de remoção, chamada e redefinição sob `if`, `try` ou decorador deram vermelho nominal nos três censos. Os donos atuais existem nos sítios declarados, com motivos sustentados pelo código e pelos testes da cópia. As duas portas antigas saíram, exceção sem escrita deu vermelho e o desligamento já usa `.fechar()`. `bin/esmeril_celula_censo.py:180`, `bin/esmeril_turno_censo.py:280`, `bin/esmeril_chamado_censo.py:159`, `bin/esmeril_chamado_censo.py:225`, `bin/esmeril_chamado_censo.py:290`, `app/chamados/models.py:861`, `app/chamados/models.py:3624`, `app/colaboradores/services/desligamento.py:205`

Reexecução dos selos completos, confirmação do hash e comportamento em produção [nao verificado].

## 16/12 22:53 · sessao f79a54dbbfb5 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver a catraca do juiz batida e o verificador compartilhado de praça, depois certificar no Code e no opus | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/contrato_feriado.py:66

**Decisão 1 · L-086.** A guarda em `3168` consultava o valor já gravado. Agora consulta `_feriado_dobra_no_dia(dia)` para o dia do grupo. A primeira gravação consulta o mesmo juiz em `3506`. Os nove RED existentes passaram na execução local e voltaram a falhar com o mutante. A comparação em memória de dois pares fictícios no mesmo feriado manteve os minutos, tanto no ciclo com dobra quanto no ciclo simples. Gabarito completo do anexo [nao verificado]. A rubrica é lida pelo fechamento, pelo `DiaPago` e pelo calculador de período. [Regravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168) · [Primeira gravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3506) · [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385) · [Fechamento](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:1486) · [DiaPago](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/dia_pago.py:230) · [Calculador](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/calculador/periodo.py:795)

**Decisão 2 · R8.** `2001` e `2041` recebem a opção de publicar. `2036` e `2094` usam a opção só na emissão. `3394` documenta a distinção e `3395` a `3398` passam a decisão às duas pontas. Com `sim`, o recorte só mede a base e o alerta fica ausente. Com `não` ou silêncio, o recorte é aplicado e sai um alerta de 80 minutos. O RED conferiu **800 trabalhados, 420 noturnos, 80 HE50 no sim, 0 HE50 no não e no silêncio, e 0 HE100 em todos**. Os controles com `he_por_jornada=False` deram a mesma resposta na candidata e na `main`, inclusive no alerta. O fechamento agrega a lista publicada, que também é lida pelo espelho e por Cadastro x Realidade. [Entrada](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2001) · [Saída](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2094) · [Medição](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3393) · [RED](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_ramo2b_turno_que_cruza.py:172) · [Fechamento](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:127) · [Espelho](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/espelho.py:752) · [Cadastro x Realidade](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/cxr_na_lista.py:79) [nao verificado]

**Decisão 3 · Selos.**

- **O93.** Antes cobrava `saida` ou `None` como fim anterior. Agora cobra a saída julgada, com a saída do par como alternativa e `None` para o aberto. O selo passou na execução local. [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_o93_dia_da_jornada.py:109) · [Motor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2959) [nao verificado]
- **Juiz batida.** A cobrança segue em **13** auxiliares privados com `dia` ou `jornada` no nome. O censo mede **14** porque inclui `_apurar_he_por_jornada`, que distribui HE pelos pares do dia recebido. Atualizar o número exigiria subir a catraca. [Censo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_contract_juiz_batida.py:145) · [Catraca](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_contract_juiz_batida.py:355) · [Auxiliar](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2173)
- **Feriado com praça.** A cobrança segue em **zero** chamadas ao juiz sem lugar. O verificador compartilhado reconhece `self.eh_feriado`, mas acusa `motor.eh_feriado` no fechamento, onde `elegivel` identifica um `MotorBase` e a montagem injeta os feriados do colaborador. A correção do verificador compartilhado pede `app/core/contrato_feriado.py`, fora dos arquivos de escrita. [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/core/tests/test_contract_feriado_com_praca.py:40) · [Verificador](/home/ronald/wt-codex-par-pelo-turno-224101/app/core/contrato_feriado.py:66) · [Tipo do motor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:472) · [Leitor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:616) · [Injeção](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:1185)

**Invariantes e verificação.** O diff reutiliza o juiz e o dia já resolvido. As mudanças do R8 controlam a emissão e preservam a medição da pausa, o cadastro que decide seu desconto e a indenização. A atribuição de `PeriodoCalculo.c9` segue no mesmo sítio. A comparação local usou a cópia e dados fictícios. Foram **46 de 48 testes** com adaptadores mínimos de Django em memória, com as duas falhas acima. Suíte Django, sombra integral do gabarito e certificação por Code e opus [nao verificado]. [Dia do grupo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3150) · [Cadastro da pausa](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:992) · [Medição da pausa](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3439) · [C9](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3385) [nao verificado]

**Mutante 1 · Restaura a guarda pelo valor gravado.** [L-086](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3166,5 +3166,5 @@
                         for p in pares:
                             self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if self._feriado_dobra_no_dia(dia):
+                            if p.minutos_extra_100_feriado:
                                 self._escrever_dobra_do_dia([p], janelas=janelas)
                             elif p.minutos_extra:
```

**Mutante 2 · Restaura a emissão durante a medição da base.** Só o cenário elegível com `sim` voltou a falhar, pelo alerta de 80 minutos. [R8](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_ramo2b_turno_que_cruza.py:207)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3394,7 +3394,7 @@
             # Com o sim, o recorte mede a base. Sem o sim, ele também é a janela aplicada. [nao verificado]
             e, _min_fora_janela = self._entrada_efetiva(
-                periodo.entrada, periodo.saida, _j=padrao, publicar_alerta=not autorizado)
+                periodo.entrada, periodo.saida, _j=padrao)
             s, _min_fora_saida, _s_he = self._saida_efetiva(
-                periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True, publicar_alerta=not autorizado)
+                periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True)
             marco_da_ponta = _s_he
             if (periodo.c9 is not None and _s_he == periodo.saida
```

## 16/12 22:52 · sessao 52b8fea53526 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: incluir o arquivo da volta 6 no escopo da extração | onde: app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36

**153 testes em memória passaram.** A única asserção editada foi a de tipo de data no C5b. Os gabaritos de número e veredito foram preservados. `app/ponto/tests/test_cadastro_futuro_c5b.py:228`

1. **Dublês do cartório.** O66 e NB passaram a responder `entregas_travadas`. Adiamento, C13, OS6 e E4b receberam o sentinela e a consulta de ordem da entrega. E4b lê da fonte a versão aplicável ao dia e alimenta os casos sem vínculo elegível para HE por jornada. A tela usa essa mesma fixture. `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:158` · `app/ponto/tests/test_cartorio_adiamento.py:33` · `app/ponto/tests/test_cartorio_c13_sem_banco.py:35` · `app/ponto/tests/test_os6_turno_aberto_saida.py:469` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1253` · `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:24`
2. **C7.** A extração AST agora carrega a declaração anotada e as constantes de que `versao_para` depende. O teste e o cartório leem os valores da mesma fonte. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:56` · `app/ponto/services/cartorio.py:162` · `app/ponto/services/cartorio.py:288`
3. **Empresa e elegibilidade.** C15 usa uma empresa fictícia na trava em memória do retrato. Feriado e a testemunha compartilhada por C2L e C2U entregam elegibilidade vazia para os casos legados e `motivo=None` para os itens classificados como `entra`. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:54` · `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:354` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:26` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:9` · `app/ponto/tests/test_ramo2b_c2u_export.py:11` · `app/folha/porta_export.py:577`
4. **Fixture congelada.** A análise AST do selo ainda aponta um empréstimo. A extração precisa do arquivo que define o `setUp`, fora da lista autorizada. A volta 9 também toma esse setup. `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:115` · `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:30`
5. **Atos sucessivos.** Furo parcial e queda do veto passaram a `TransactionTestCase` com relógio fixo para que os registros de trava terminem no commit de cada ato. As cobranças esperadas continuam nas asserções originais. `app/ponto/tests/test_furo_parcial_sem_cobranca.py:35` · `app/ponto/tests/test_furo_parcial_sem_cobranca.py:122` · `app/ponto/tests/test_veto_que_cai_rejulga.py:26` · `app/ponto/tests/test_veto_que_cai_rejulga.py:146` · `app/chamados/services/trava_do_colaborador.py:58`
6. **C5b.** A asserção distingue dia civil de instante sem exigir identidade exata com a classe que o freeze substitui. Ela verifica o valor encaminhado pelo sinal de feriado. `app/ponto/tests/test_cadastro_futuro_c5b.py:228` · `app/core/signals.py:22`

A execução integral de porta do export, feriado, C2L, C2U, 7a, furo parcial e queda do veto fica **[nao verificado]**. A execução local usou os testes em memória e a extração da asserção pura do veto. A certificação cabe ao Code e ao Opus. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:8` · `app/ponto/tests/test_veto_que_cai_rejulga.py:135`

### RED do veto

A asserção extraída passou na candidata e falhou no mutante porque a impressão com veto ficou igual à impressão sem veto. `app/ponto/tests/test_veto_que_cai_rejulga.py:139` · `app/ponto/services/cartorio.py:533`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -530,8 +530,6 @@
         ','.join('%s:%s' % (c.pk, c.status_local) for c in chamados),
         str((dna or {}).get('dna_versao')) + str((dna or {}).get('marcos')),
     ]
-    if veto:
-        partes.append('veto:%s' % veto)
     # VIGIA-DE-HORA (18/09): o dia CORRENTE julgado ate o teto guarda quantos marcos ja venceram -- o relogio e insumo.
     # Sem isto o marco que vence as 13:30 nao mudava nada, a celula carimbada as 07:35 era pulada e o furo da tarde so
     # aparecia no cartorio de amanha. Dia passado (teto=None) guarda a impressao de sempre.
```

### RED da trava da entrega

O teste do lote passou na candidata e falhou no mutante porque a releitura encontrou zero chamadas à trava da empresa, quando exigia uma. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1280`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1108,8 +1108,6 @@
             # lavra ordinária pode prosseguir, sem tocar a ata sem par.
             if ato_unitario is not None and ato_unitario.ordem_inversa:
                 transacoes.enter_context(_tx_fecho.atomic())
-            else:
-                _travar_entrega()
             if ato_unitario is not None:
                 ato_unitario.em_transacao = True
             from chamados.services.trava_do_colaborador import colaboradores_travados
```

## 16/12 22:51 · sessao ef4ed3ae17f3 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: a ordem das travas barra G01, G03 e RED7 | proximo: corrigir as fixtures e medir o SQL incremental | onde: app/ponto/services/fechamento.py:1366 · app/ponto/services/dia_pago.py:172

### Onde a lavra para

| Caso | Caminho e decisão |
|---|---|
| **ESC_03** | `fechar` materializa e julga em lote, depois chama o mensal. O lote da fixture usa `reler_lote=False`; a fábrica ainda pode abrir disputa e registrar **Colaborador** antes de **Empresa**. O ramo compatível é `ordem_travas`. Primeiro registro e veto efetivo **[nao verificado]**. A sonda é `retornar_barrados=True` e a fila de sentinelas entre as duas chamadas. Confirmado esse ramo, curar a **fixture** com uma fronteira real entre os atos e preservar **480/660/0**. `app/ponto/tests/test_inventario_escala.py:159` · `app/folha/tests/_celulas.py:26` · `app/ponto/services/cartorio.py:1024` · `app/ponto/services/cartorio.py:1199` · `app/chamados/services/disputa_emissao.py:540` · `app/ponto/services/fechamento.py:1366` · `app/ponto/tests/test_inventario_escala.py:244` |
| **G01 e G03** | A matrícula automática trava o colaborador anterior ao criar o próximo. O `TestCase` retém essas travas e o mock executa o mensal antes do commit. A fatia 12x36 chega a `ordem_travas` por faltar **Empresa antes de Colaborador**. Ambos falham no controle, antes de `_trocar`. Curar a **fixture** com commits reais entre cadastro, controle e troca. Preservar o furo previsto do cedente, a folga trabalhada do controle e o adicional noturno do substituto. `app/ponto/tests/test_o10b_editar_dia_troca.py:69` · `app/ponto/tests/test_o10b_editar_dia_troca.py:87` · `app/colaboradores/models.py:427` · `app/chamados/services/trava_do_colaborador.py:58` · `app/ponto/tests/test_o10b_editar_dia_troca.py:119` · `app/ponto/services/fechamento.py:2562` · `app/ponto/services/fechamento.py:1366` · `app/ponto/tests/test_o10b_editar_dia_troca.py:146` · `app/ponto/tests/test_o10b_editar_dia_troca.py:170` |
| **RED7** | O cadastro em série também deixa **Colaborador** travado pela matrícula automática. A chamada avulsa de `lavrar` encontra a fatia 12x36 elegível, recusa a ordem e devolve `0` antes do `bulk_create`. O teste descarta esse retorno. Curar a **fixture** com matrículas explícitas ou transações separadas e exigir retorno positivo, **1.041 min e 0 HE**. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:184` · `app/colaboradores/models.py:427` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:291` · `app/ponto/services/dia_pago.py:164` · `app/ponto/services/dia_pago.py:417` |

A recusa é da passagem de **HE por jornada v6**, vigente a partir de 11/2026 na candidata. O diff exato com a **main** **[nao verificado]**. A sonda é comparar os escritores no SHA-base e repetir com a mesma fronteira transacional. O teste identifica **col1010 em 05/11** como origem da geometria do RED7. Colaborador real exposto ao veto de ordem **[nao verificado]**. A sonda é cruzar fatia elegível, competência aberta e a sequência de travas do ato real. `app/ponto/services/cartorio.py:162` · `app/ponto/services/fechamento.py:1350` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113`

### C8 e a rodada serial

- **C8.** O anexo registra **+1** nos quatro cenários. O `SELECT … FOR NO KEY UPDATE` de Empresa sai de `app/folha/export.py:628`, mas sua atribuição ao delta **[nao verificado]**. Os chamados do setup já disparam o cartório antes da captura. Outra fonte é a releitura de vínculos e células para julgar elegibilidade. Compare SQL normalizado com pilha e sentinelas nos quatro cenários. Se for releitura, reaproveite o cadastro e a célula relida sob trava. Se for o lock, preserve a aquisição de Empresa antes de Colaborador e teste se ela cabe numa leitura que já ocorre nessa fronteira. **Sem subir o teto nesta volta.** `x_serial.txt:554` · `x_serial.txt:573` · `x_serial.txt:592` · `x_serial.txt:611` · `app/chamados/signals.py:230` · `app/ponto/services/cartorio.py:1094` · `app/ponto/services/cartorio.py:1120` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1367` · `PLANO_PISCADA.md:10`
- **Ordem, freeze e paralelo.** A fuga identificável é `ParPeloTurnoVolta6Test.setUp(self)`, que inicia o freeze da classe emprestada sem o `tearDown` correspondente. O vínculo com as falhas da REGEN ou do Chromium **[nao verificado]**. A sonda é rodar isolado, depois imediatamente após `EmissaoVolta9Test` no mesmo processo e, por fim, no paralelo com traceback interno. O verde serial preserva `dry = projeção = gravado`. O smoke pulado segue sem veredito. O O66 já expõe em série o `ImportError` do dublê. `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4` · `app/ponto/tests/test_regen_previsto_exato_orm.py:85` · `app/core/tests/smoke_processo.py:54` · `app/ponto/services/cartorio.py:1319` · `app/chamados/tests/test_o66_classe_c_memoria.py:95`

### Brief da cura

**CENSO FECHADO**

leitores:
- `app/ponto/services/fechamento.py:1207`, `app/ponto/services/fechamento.py:1366`, `app/ponto/services/fechamento.py:1882`
- `app/ponto/services/dia_pago.py:172`, `app/ponto/services/cartorio.py:1325`, `app/escala/alimentacao.py:240`, `app/ponto/portas/regen_exportada.py:166`

escritores:
- `app/folha/export.py:628`, `app/chamados/models.py:3202`, `app/ponto/services/fechamento.py:1464`, `app/ponto/services/dia_pago.py:419`, `app/ponto/motor_calculo_v2.py:2094`

| DECISÕES | ARQUIVOS | RED, um mutante por cura |
|---|---|---|
| Separar os atos das fixtures e cobrar a lavra | `app/ponto/tests/test_inventario_escala.py:159` · `app/ponto/tests/test_o10b_editar_dia_troca.py:119` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:299` | Restaurar, respectivamente, o atomic compartilhado, o callback imediato e a matrícula automática no atomic. |
| Tratar C8 após identificar o SQL | `app/ponto/services/cartorio.py:1325` e `app/ponto/services/fechamento.py:2217` se for releitura. `app/folha/export.py:628` se for aquisição duplicada. | Reintroduzir a consulta identificada e fazer os quatro tetos morderem. `app/ponto/tests/test_selo_chokepoint_escrita.py:349` |
| Extrair setup sem freeze e completar os dublês do acervo | `app/folha/tests/test_porta_do_export.py:909` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36` · `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:156` | Reemprestar o `setUp` decorado. Para os dublês, retirar `entregas_travadas` e reproduzir o erro. |
| Corrigir em produção o alerta provisório do R8 | Na cópia do motor, coordenar `_saida_efetiva` e o cálculo da base em `app/ponto/motor_calculo_v2.py:2094` e `app/ponto/motor_calculo_v2.py:3393`. Se C8 for releitura, coordenar o trecho de elegibilidade de `fechamento.py:2217` pelo leitor já existente em `app/escala/alimentacao.py:240`. | Voltar a publicar o alerta durante a medição provisória. O **sim** deve dar **800/420/80/0** e nenhum alerta. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:137` |

## 16/12 22:51 · sessao 566a6a3541d6 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs ORM e encaminhar ao opus | onde: app/folha/causas.py:119

A candidata está nos dois arquivos pedidos, sobre a base `766c4704b09feae2a4c458d2b8c164f13765a803`. O diff passa em `git diff --check`. [app/folha/causas.py:39](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-224104/app/folha/causas.py:39) · [app/folha/tests/test_causas.py:715](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-224104/app/folha/tests/test_causas.py:715)

### Decisões

| Decisão | Resultado na candidata | Fonte e demais leitores |
|---|---|---|
| **1. P** | Conserva o juiz e a previsão positiva lavrada para incluir a parcial com `trabalha=False`. O intermitente `360/360` entra em P. A folga `0/210` fica fora. `app/folha/causas.py:39` | Juiz em `app/chamados/juizes.py:507`. Projeção em `app/escala/services/leitor_celula.py:549`, consumida pelo fechamento em `app/folha/export.py:329`. |
| **2. F** | Conta datas previstas fora de CADASTRO pela mesma leitura do Raio-X. A ponta sem par conta com as nominais acesas. O `n_missing` cobre atas agregadas sem lâmpadas. `app/folha/causas.py:130` | `app/ponto/services/lastro.py:120` · `app/relatorios/furos.py:46` · `app/relatorios/furos.py:231` |
| **3. O e C** | O conta uma vez por data com sobra. C abrange toda parcial `sem_periodo` dentro da janela elegível. A folga trabalhada com duas sobras contribui uma data para O e uma para C. `app/folha/causas.py:127` · `app/folha/causas.py:139` | `app/escala/services/leitor_celula.py:249` · `app/escala/services/leitor_celula.py:559` · `app/ponto/supra_juiz.py:433` |
| **4. Promoções** | Saem `furos_sem_sinais` e as duas promoções. Os casos retestados passam a `indeterminado`, com a precedência da régua e da fase lavrada. `app/folha/causas.py:141` | O fechamento grava a causa em `app/ponto/services/fechamento.py:1326`. A lista e o Retrato leem o JSON gravado em `app/ponto/services/fechamento_lista.py:126` e `app/folha/retrato_folha.py:1173`. |
| **5. Evidência** | `indeterminado` registra a ponta sem par lavrada, o subtotal de CADASTRO e, quando presente, o realizado da parcial com zero previsto. A frase de `0/210` sai também com F=0. `app/folha/causas.py:164` | A linha e o lote exibem a evidência em `app/templates/ponto/_fech_linha.html:31` e `app/templates/ponto/_fech_lote.html:8`. |
| **6. Legado** | Fora da janela elegível, o classificador usa o mesmo bloco legado. A folga isolada tem asserção do JSON inteiro. Minutos, valores, retenção e TXT seguem por suas entradas próprias. `app/folha/causas.py:28` · `app/folha/causas.py:58` · `app/folha/tests/test_causas.py:907` | `app/folha/export.py:551` · `app/folha/export.py:838` · `app/folha/export.py:1093` · `app/folha/export.py:1448`. O hash lê o JSON gravado em `app/ponto/portas/regen_exportada.py:56`. |

### Casos RED

Os testes de integração usam aprovação pelo DP, cartório e leitura da ata com relógio fixo. A execução dessas portas com ORM fica **[nao verificado]**. `app/folha/tests/test_causas.py:430` · `app/folha/tests/test_causas.py:484` · `app/folha/tests/test_causas.py:522` · `app/folha/tests/test_causas.py:535`

| Caso | P/F/O/C | Causa e evidência esperadas | Teste | [nao verificado]
|---|---|---|---|
| Intermitente `360/360` com outra parcial furada | `2/1/1/0` | `indeterminado` | `app/folha/tests/test_causas.py:835` |
| Parcial fechada, com previsto e realizado positivos | `1/0/0/0` | `sem_furo` | `app/folha/tests/test_causas.py:755` |
| Nominais acesas e saída sem par lavrada | `1/1/0/0` | `indeterminado`, com a ponta na evidência | `app/folha/tests/test_causas.py:736` |
| Parcial furada e folga `0/210` com duas sobras na mesma data | `1/1/1/0` | `indeterminado`, com `0/210` | `app/folha/tests/test_causas.py:886` |
| Parcial dispensada e duas datas com sobra | `1/0/2/0` | `orfa_isolada` | `app/folha/tests/test_causas.py:945` |
| A mesma janela, com folga `0/210` na terceira data com sobra | `1/0/3/0` | `indeterminado`, com `0/210` | `app/folha/tests/test_causas.py:950` |
| Parcial furada e folga trabalhada sem período | `1/1/1/1` | `indeterminado`, com CADASTRO | `app/folha/tests/test_causas.py:913` |
| Parcial dispensada e parcial com um marco vencido apagado | `2/1/0/0` | `indeterminado`. Com `FASE_INVERTIDA`, `escala_fase_deslocada` | `app/folha/tests/test_causas.py:715` |
| Folga `0/210` isolada | `0/0/1/0` na montagem | JSON legado completo com `sem_previsao_escala` | `app/folha/tests/test_causas.py:907` |

**Testes antigos que perdem a promoção.** Cada caso mantém a asserção de contagem e passa a exigir `indeterminado`. [nao verificado]

- Parcial, dia comum e CADASTRO com ou sem sobra em folga, recorte do marco apagado fora de CADASTRO, marcador de isenção com furo e dia previsto sem ata. `app/folha/tests/test_causas.py:135` · `app/folha/tests/test_causas.py:144` · `app/folha/tests/test_causas.py:149` · `app/folha/tests/test_causas.py:231`
- Furo e sobra junto de outro furo, sinais coexistentes e realizado sem hora identificada junto de dia comum furado. `app/folha/tests/test_causas.py:330` · `app/folha/tests/test_causas.py:351` · `app/folha/tests/test_causas.py:356`
- Parcial dispensada junto da furada, folga com e sem sobra, intermitente com e sem parcial no dia da sobra e entrada isolada em folga intermitente. `app/folha/tests/test_causas.py:715` · `app/folha/tests/test_causas.py:774` · `app/folha/tests/test_causas.py:816` · `app/folha/tests/test_causas.py:835` · `app/folha/tests/test_causas.py:860`
- Dia comum antes de receber batidas, realizado noturno junto de furo comum, vencimento no teto inclusivo e sobra lavrada junto de outro dia furado. `app/folha/tests/test_causas.py:955` · `app/folha/tests/test_causas.py:971` · `app/folha/tests/test_causas.py:1010` · `app/folha/tests/test_causas.py:1053`

**Execução local.** Passaram 5 testes de `app/folha/tests/test_causas_sem_previsao.py:33`, 42 testes sem ORM de `app/folha/tests/test_causas.py:50` com dependências de Django isoladas e 10 comparações de JSON em memória com lavra e leitor reais sobre insumos fictícios. Cada mutante abaixo quebrou a comparação correspondente. A base já acertava P no caso `0/210`. Nesse caso o RED é contra o mutante, que eleva P de 1 para 2. Os outros quatro casos divergiram da candidata também na base. A suíte ORM, a certificação e o efeito em produção ficam **[nao verificado]**. `app/folha/causas.py:39` · `app/folha/causas.py:119` · `app/folha/tests/test_causas.py:715`

### Mutantes contra a candidata

**1. P pela guarda de batida casada com realizado.** A folga `0/210` entra em P e o placar vira `2/1/1/0`. `app/folha/tests/test_causas.py:886`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -39,7 +39,7 @@
     uteis = [d for d in (grade.get('dias') or []) if d and d.get('tipo_dia') not in IGNORADOS]
     if any(d.get('tipo_dia') == 'ausencia' for d in uteis):
         from chamados.juizes import ausencia_parcial_cobra_o_resto
-        from ponto.supra_juiz import _dia_sem_trabalho_pelo_juiz
+        from ponto.supra_juiz import _celulas_com_hora, _dia_sem_trabalho_pelo_juiz
 
         # O leitor entrega uma linha por data. Grades sem data usam a posicao da linha.
         dias = {d.get('data') or i: d for i, d in enumerate(uteis)}
@@ -47,7 +47,10 @@
         # A previsao lavrada distingue convocacao de folga trabalhada.
         parciais_previstas = {
             data for data in parciais
-            if not _dia_sem_trabalho_pelo_juiz(dias[data]) or (dias[data].get('minutos_previstos') or 0) > 0
+            if not _dia_sem_trabalho_pelo_juiz(dias[data]) or (
+                _celulas_com_hora(dias[data].get('celulas'))
+                and (dias[data].get('minutos_realizados') or 0) > 0
+            )
         }
         if parciais_previstas:
             return _classificar_com_parcial(dias, parciais, parciais_previstas, regua)
```

**2. F só por `missing`.** A ponta lavrada cai de F e a janela devolve `sem_furo`. `app/folha/tests/test_causas.py:736`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -129,8 +129,7 @@
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: dias previstos com lastro de furo fora do CADASTRO, e o recorte das parciais com periodo.
     faltas = {data: faltas_na_ata(d) for data, d in dias.items() if data in previstos and data not in cadastro}
-    furos = {data for data, marcos in faltas.items()
-             if marcos or (not atas[data].get('lampadas') and (atas[data].get('n_missing') or 0) > 0)}
+    furos = {data for data in previstos - cadastro if _miss(dias[data])}
     furos_parciais = {data for data in furos & parciais_previstas if dias[data].get('periodo_parcial')}
     # A e AP: dias do vinculo sem celula ou ata, e o recorte previsto.
     sem_apuracao = {data for data in dias if not atas.get(data)}
```

**3. C restrito a P.** O CADASTRO da folga desaparece e C cai de 1 para 0. `app/folha/tests/test_causas.py:913`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -125,7 +125,7 @@
     # P: dias de trabalho e parciais elegiveis.
     previstos = {data for data, d in dias.items() if d.get('tipo_dia') == 'trabalho'} | parciais_previstas
     # C e CA: parciais sem periodo na janela inteira, e quantas tem marco nominal apagado.
-    cadastro = {data for data in parciais if dias[data].get('periodo_parcial') == 'sem_periodo'}
+    cadastro = {data for data in parciais_previstas if dias[data].get('periodo_parcial') == 'sem_periodo'}
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: dias previstos com lastro de furo fora do CADASTRO, e o recorte das parciais com periodo.
     faltas = {data: faltas_na_ata(d) for data, d in dias.items() if data in previstos and data not in cadastro}
```

**4. Aviso condicionado a furo sem sinais.** Desaparece a frase de `0/210` na janela com três datas com sobra e F=0. `app/folha/tests/test_causas.py:930`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -117,7 +117,7 @@
 
 
 def _classificar_com_parcial(dias, parciais, parciais_previstas, regua):
-    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO
+    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO, _celulas_com_hora
     from relatorios.furos import faltas_na_ata
 
     atas = {data: d[INSUMO_DIA_SEM_TRABALHO]['ata'] for data, d in dias.items()
@@ -174,8 +174,14 @@
                 if marco.get('marco') == 'batida_sem_par':
                     _, detalhe = FURO_PARCIAL_SEM_PAR[marco['tipo']]
                     evidencia += f' {detalhe}.'
+        ha_furo_sem_sinais = any(
+            not (_celulas_com_hora(dias[d].get('celulas')) or d in orfas
+                 or any(c and c.get('pendente') for c in dias[d].get('celulas') or [])
+                 or (dias[d].get('minutos_realizados') or 0) > 0)
+            for d in furos
+        )
         for data, dia in dias.items():
-            if data in parciais and data not in parciais_previstas:
+            if ha_furo_sem_sinais and data in parciais and data not in parciais_previstas:
                 realizados = dia.get('minutos_realizados') or 0
                 if (dia.get('minutos_previstos') or 0) == 0 and realizados > 0:
                     evidencia += f' dia com parcial aprovada, 0 minuto previsto e {realizados} minutos realizados.'
```

**5. Furo sem sinal promovido a `falta_real`.** A janela `2/1/0/0` troca a causa mesmo com o mesmo placar. `app/folha/tests/test_causas.py:715`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -117,7 +117,7 @@
 
 
 def _classificar_com_parcial(dias, parciais, parciais_previstas, regua):
-    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO
+    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO, _celulas_com_hora
     from relatorios.furos import faltas_na_ata
 
     atas = {data: d[INSUMO_DIA_SEM_TRABALHO]['ata'] for data, d in dias.items()
@@ -158,6 +158,13 @@
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
         causa = 'sem_furo'  # (vii)
+    elif not (orfas - previstos) and any(
+        not (_celulas_com_hora(dias[d].get('celulas')) or d in orfas
+             or any(c and c.get('pendente') for c in dias[d].get('celulas') or [])
+             or (dias[d].get('minutos_realizados') or 0) > 0)
+        for d in furos
+    ):
+        causa = 'falta_real'
     else:
         causa = 'indeterminado'  # (ix)
 
```

## 16/12 22:50 · sessao a34f59604e8a · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde 11 | proximo: Code e opus verificarem a candidata | onde: app/ponto/services/fechamento.py:388

Passaram 10 testes do repositório e uma sonda de escrita e carimbo, em execução isolada com relógio fixo e dublês em memória. Os três mutantes produziram as falhas esperadas. Suíte Django completa e integração com banco [nao verificado]. `app/escala/tests/test_contract_juiz_escala.py:230` · `app/folha/tests/test_e4_parte5_dinheiro.py:120` · `app/folha/tests/test_porta_folha.py:58` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:49` · `app/ponto/tests/test_ramo2_heranca_vao.py:569`

1. **Vigência.** O fechamento comparava o fim da geradora com o dia. Agora consulta `vinculo_do_dia` para a geometria da troca, cuja confirmação continua governando o crédito. O censo identifica as duas linhas que carregam candidatas para o juiz da batida. O espelho também chama a apuração por fatia. Nos dois casos fictícios, o par rendeu 240 minutos uma vez, na geradora quando ela ainda cobria o dia e no vínculo escolhido pela vigência quando a edição apontava para a geradora já vencida. `app/ponto/services/fechamento.py:254` · `app/ponto/services/fechamento.py:385` · `app/ponto/services/fechamento.py:536` · `app/escala/alimentacao.py:297` · `app/escala/tests/test_contract_juiz_escala.py:89` · `app/ponto/juiz_batida.py:250` · `app/ponto/services/espelho.py:1218` · `app/folha/tests/test_e4_parte5_dinheiro.py:180`
2. **Segunda aprovação.** O retorno silencioso virou `ValueError` após a releitura travada, antes de chamar o relógio e o `save()`. A view consome essa porta. O teste da main passou com ORM em memória. `app/ponto/services/fechamento.py:1915` · `app/ponto/models.py:501` · `app/ponto/views.py:1539` · `app/folha/tests/test_porta_folha.py:58`
3. **Leitura.** O selo confundia `leitura.update(refeitos)` com persistência. Agora examina o alvo da chamada nos ramos de leitura. A apuração usa esse dicionário como retorno, e o leitor individual consome o resultado. O `QuerySet.update` plantado em memória foi detectado. `app/ponto/services/fechamento.py:1396` · `app/ponto/services/fechamento.py:1877` · `app/ponto/services/fechamento.py:2476` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:56`
4. **Herança da virada.** Os dublês do espelho e do PDF passaram a fornecer a empresa fictícia e a resposta de elegibilidade, e as chamadas da virada passaram o mapa por `_turnos_na_virada`. Os quatro testes passaram com as expectativas anteriores. O PDF lê o espelho, e o motor consome o mapa. `app/ponto/tests/test_ramo2_heranca_vao.py:580` · `app/ponto/tests/test_ramo2_heranca_vao.py:878` · `app/ponto/services/espelho.py:1068` · `app/relatorios/pdf_espelho.py:241` · `app/ponto/motor_calculo_v2.py:2867`

### Mutante 1 · devolve a comparação ao fechamento

Os selos acusaram a decisão local. O teste da juíza recebeu `None` para a edição vencida, e o teste do dinheiro acusou a ausência da consulta à juíza para a troca. `app/escala/tests/test_contract_juiz_escala.py:245` · `app/escala/tests/test_contract_juiz_escala.py:290` · `app/folha/tests/test_e4_parte5_dinheiro.py:185` · `app/folha/tests/test_e4_parte5_dinheiro.py:211`

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -295,8 +295,6 @@
         if e is None:
             return None
         if e.data_fim is not None and e.data_fim < data:
-            if para_troca and getattr(cel, 'origem', None) == 'editada':
-                return vinculo_do_dia(colaborador_id, data, escalas)
             return None
         if e.data_inicio is not None and e.data_inicio > data:
             return None
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -383,10 +383,13 @@
                     celulas_dos_turnos.update(celulas_do_periodo([colab.pk], dia, dia))
                 candidatos = escalas_do_dia(colab.pk, dia, celulas=celulas_dos_turnos)
             dono = vinculo_do_dia(colab.pk, dia, candidatos, celulas=celulas_dos_turnos)
+            celula = celulas_dos_turnos.get((colab.pk, dia))
             vinculo_da_edicao = dono
-            if dono is None:
-                vinculo_da_edicao = vinculo_do_dia(
-                    colab.pk, dia, candidatos, celulas=celulas_dos_turnos, para_troca=True)
+            if dono is None and getattr(celula, 'origem', None) == 'editada' and any(
+                e.pk == celula.escala_geradora_id and e.data_fim is not None and e.data_fim < dia
+                for e in candidatos
+            ):
+                vinculo_da_edicao = vinculo_do_dia(colab.pk, dia, candidatos)
             donos_dos_turnos[dia] = dono, vinculo_da_edicao
         return donos_dos_turnos[dia]
 
```

### Mutante 2 · devolve sucesso silencioso na segunda aprovação

A asserção que exige `ValueError` falhou. `app/folha/tests/test_porta_folha.py:64`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1917,9 +1917,7 @@
         if atual is None or atual.colaborador.empresa_id != empresa_id:
             return None
         if atual.status == 'aprovado':
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. Reabra explicitamente antes de editar.'
-            )
+            return atual
         atual.status = 'aprovado'
         atual.aprovado_por = por
         atual.aprovado_em = timezone.now()
```

### Mutante 3 · isenta todo `update`

O selo devolveu uma lista vazia diante do `QuerySet.update` plantado, e a asserção falhou. `app/ponto/tests/test_e5_fechamento_como_leitura.py:56` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:71`

```diff
diff --git a/app/ponto/tests/test_e5_fechamento_como_leitura.py b/app/ponto/tests/test_e5_fechamento_como_leitura.py
--- a/app/ponto/tests/test_e5_fechamento_como_leitura.py
+++ b/app/ponto/tests/test_e5_fechamento_como_leitura.py
@@ -64,9 +64,7 @@
             )
             gravacoes = [
                 ast.get_source_segment(codigo, n) for n in chamadas
-                if n.func.attr in ('save', 'update', 'create')
-                and not (n.func.attr == 'update' and isinstance(n.func.value, ast.Name)
-                         and n.func.value.id == 'leitura')
+                if n.func.attr in ('save', 'create')
             ]
             self.assertEqual(esperado, gravacoes)
 
```

## 16/12 22:46 · sessao 84dcc9aba351 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado | CONTINUAR | proximo: volta com host, inteira pre-opus e opus final | onde: bin/suite_impacto_host.sh:18

**Censo dos três bloqueios.** Os três nasceram no r3. A main do diff fornecido não criava arquivo de prova e devolvia `1` em qualquer falha do `timeout`. O laço disparou pelo mesmo arquivo e pela subida de 1 para 3 bloqueios. `bin/suite_impacto_host.sh:14–20` na preimagem de `x_diff_total.patch`; `x_laudo_r2.md:1`, `x_laudo_r3.md:1`, `CLAUDE.md:212–219`.

1. **Prova preenchida ou apagada.** O `rg` dos 138 `test_*.sh` não achou selo que escreva, apague ou varra o `/tmp` compartilhado de forma a atingir a prova. O `ls /tmp` é texto de fixture, e o `chmod` atua em pasta própria. Vagas e censo podem propagar `124` pelo prazo interno de 1800 s, depois dos tetos externos de 300/420 s, ou propagar `137` se o filho receber SIGKILL. Ocorrência na bateria [nao verificado]. Os outros `124/137` encontrados são internos a fixtures. `bin/suite_impacto_host.sh:8–17,68–75`, `bin/tests/test_censo_antes_da_vaga.sh:43–111,130,1874`, `bin/tests/test_codex_n_vagas.sh:38–106,123`, `bin/tests/test_rm_com_guarda.sh:237–240`, `bin/tests/test_acorda.sh:417–424`, `bin/tests/test_colher_rc.sh:431–440`.
2. **Abertura falha.** O redirecionamento acontece antes de iniciar o selo. Se falhar, sai `1` sem selo executado. Produtor real [nao verificado]. `bin/suite_impacto_host.sh:18–32`.
3. **Limpeza falha ou é interrompida.** O `rm` pode falhar e preservar `0`, deixando o arquivo. A interrupção pode deixar sobra na rota direta. Na jaula, o `/tmp` é da montagem. Ocorrência real [nao verificado]. `bin/suite_impacto_host.sh:34–44,68–79`.

**Quem lê o RC.** Impacto e `suite.sh --volta` abortam e propagam ambos. O wrapper grava `VOLTA_VERMELHA` para `1` e `VOLTA_INFRA` para `71`, salvo Ruff vermelho, que vence. Ambos barram a inteira quando vêm do host. ACORDA só avança com `0`, e o pouso exige recibo `0`. `1 → 71` esconde um selo vermelho sob infra. `71 → 1` manda ao construtor um vermelho sem veredito. `bin/suite_impacto.py:301–306`, `bin/vizinhos_da_volta.py:33`, `bin/suite.sh:266–277`, `bin/volta_intermediaria.sh:16–32,74–109`, `bin/acorda.py:81–101`, `bin/pista_certifica.sh:76–79`.

**Decisão.** O r3 preserva a prova do disparo e carrega os três riscos acima. Fechar só os casos com produtor demonstrado dá o mesmo delta: nenhum reparo adicional. Usar só `124/137` elimina o temporário e perde a distinção da saída espontânea. Preservar essa distinção sem arquivo exigiria outro canal para o stderr. Os três itens ficam em fila pelo PRINCÍPIO. `CLAUDE.md:162–179,233–238`, `app/docs/LEIS.md:103`, `app/docs/BACKLOG.md:1524,3350`, `bin/tests/test_suite_impacto.py:996–1033`.

**Construir: nenhum arquivo.** O r3 segue como está para volta com host, inteira e opus final. A sonda anexada registra RED na base e nos mutantes, com timeout real `124`. Volta com host, inteira e SHA certificado [nao verificado]. Os portões e tetos seguem os vigentes. Adiar a bateria da volta ou da inteira, ou afrouxar os tetos, exige palavra do Ronald. `x_red.txt:1–4`, `bin/tests/test_suite_impacto.py:1023–1033`, `CLAUDE.md:146–150,189–192`, `app/docs/CORTES.md:674,678`.

## 16/12 22:46 · sessao 3f16dc8ab3cf · ESMERIL-3B-V3-1612-2232 · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor Codex da fatia 1 para os arquivos fora da pétrea | onde: x_aval.txt:1 [nao verificado]

## Reconferência

As divergências da fatia 1 têm resposta no V3 ou na lei escrita. A abertura passa `--encadeia` na chamada efetiva da sessão. A ACORDA julga a cabeça e os elos pelo papel e pela execução, admite pré-verificador Codex em mão única e limita a triagem automática à leitura. A sessão mantém o aceite de RED novo e mutantes, o julgamento e destino de cada achado, o LAÇO, a escrita da triagem e os despachos vedados à ACORDA. O V3 libera a abertura antes do pouso da ACORDA-NA-PORTA-USO e mantém prioridade total da PAR-PELO-TURNO. `x_aval.txt:1`, `bin/acorda.py:85–105`, `bin/acorda.py:195–205`, `app/docs/PROMPTS.md:3659`, `CLAUDE.md:212–218`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `.claude/skills/cura-e-selos/SKILL.md:38–57`

**Ressalva ao item 8.** A guarda desta cópia recusa `bin/tests/test_acorda.sh` ao Codex. O V3 delega ao Code a escolha da via do selo sem parar a construção comum. A frase que fixa Opus na mesma cópia fica sujeita à vigência da pétrea. Para a parte entregue ao Codex em obra nova, a cláusula reserva ao Opus a conferência e condiciona a construção do selo ao pouso da mudança da guarda. Todo diff pétreo exige Opus final completo e `APROVA-DIFF`. A abertura do Codex para os arquivos comuns já tem autorização. `x_aval.txt:1`, `x_texto_corrigido.md:10`, `CLAUDE.md:293–305`, `bin/codex_pergunta.sh:297–302`, `bin/codex_pergunta.sh:347–357`, `bin/tests/test_acorda.sh:60–69`

**Item 4 — cabe com o wrapper atual.** A sessão usa o `r.rc` do verificador como gatilho de um **novo** `PROXIMO.md`, com a leitura como cabeça, e fornece a marca V6 e o candidato a `rito.py colheita` ou a `colher_rc.py` diretamente. `_prepara` confere obra, caminho e hora do recibo, avalia o candidato por `Acorda` e `proximo_colhido` e protege o plano anterior se ainda houver passo utilizável. `colher()` publica primeiro o plano e depois a marca, sob `lanca.lock`. O construtor precisa fazer o juiz compartilhado reconhecer e validar essa cabeça de leitura. A lista de tipos do `--encadeia` continua servindo ao plano original. `bin/rito.py:41–47`, `bin/colher_rc.py:94–125`, `bin/colher_rc.py:137–180`, `bin/rc_sem_colher.py:547–559`, `bin/acorda.py:93–105`, `bin/codex_pergunta.sh:576–594`

**Item 6 — a trilha prova o lançamento, e o recibo precisa de vínculo com ele.** `bin/acorda.py::_registra` grava hora, gatilho, lançador e geração. `_passagem` grava o SHA em `SHA_PLANO` e o PID em `LANCADO`. Obra e passos constam dos caminhos. `_trilha` hoje ignora `SHA_PLANO` e descarta geração e detalhe, então falta aproveitar esses campos no leitor. Para provar que o `r.rc` tardio veio daquela execução e daquela publicação, caminho e hora sozinhos são insuficientes. O escritor do `r.rc` é o `lanca.sh` produtor. A cópia identifica esse papel, mas o gravador efetivo de cada recibo real e um campo de vínculo já gravado nele ficam [nao verificado]. O `.id` do wrapper prova a identidade do laudo. `bin/acorda.py:109–113`, `bin/acorda.py:232–245`, `bin/rc_sem_colher.py:287–310`, `bin/rc_sem_colher.py:386–410`, `bin/codex_pergunta.sh:95–105`, `bin/codex_pergunta.sh:1171–1183`

**Fatia 4 — fica sem despacho e a 1 pode abrir.** A espera específica de 14/12 continua vigente. A substituição literal do V3 alcança os avais ESMERIL-3B de 16/12 e a ordem põe a fatia 4 depois da 3. Qualquer mudança nessa espera sobe ao Ronald para a fatia 4. `x_aval.txt:1`, `x_contrato_3b.md:55–58`, `app/docs/PROMPTS.md:3915`, `app/docs/BACKLOG.md:3332`, `app/docs/LEIS.md:62`, `CLAUDE.md:193–211`

## Brief do construtor Codex

**BASE** `35ae89c4287f9d4d77ae372b850938aa341160bd`, em cópia própria conforme LEI-AKITA 10. A exportação fornecida carece de metadados Git para confirmar o HEAD [nao verificado]. `CLAUDE.md:33–34`

**ARQUIVOS** `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py`, `bin/tests/test_rito.sh` e `bin/tests/test_colher_rc.sh`. Incluir `bin/colher_rc.py` somente se a publicação validada exigir ajuste na própria porta. `bin/tests/test_acorda.sh` segue o despacho pétreo do Code. Diff sem `app/`, sem mudança em `bin/codex_pergunta.sh`, sem juiz ou instrumento novo. A marca V6 em `app/docs/RELATO.md` é escrita operacional da porta existente. `x_texto_corrigido.md:10–11`, `x_aval.txt:1`, `bin/colher_rc.py:137–168`, `bin/codex_pergunta.sh:297–302`, `bin/tests/test_acorda.sh:60–69`

**Leitores**

- `bin/acorda.py:93` — seleciona o passo. Em `bin/acorda.py:232–245`, consulta a elegibilidade antes do GO.
- `bin/rc_sem_colher.py:287` — lê a trilha. `bin/rc_sem_colher.py:351–410` julga pendência e consumo, usados pela foto de recibos, pela colheita e pelas paradas. `bin/rc_sem_colher.py:273–277`, `bin/rc_sem_colher.py:547–559`, `bin/rc_sem_colher.py:650–653`
- `bin/colher_rc.py:104` — valida candidato e plano instalado pelo mesmo juiz. `bin/colher_rc.py:104–125`
- `bin/disjuntor.py:3929` — `ESPERA_UNICA` consulta o mesmo juiz. O rito prepara a consulta ao `vercode`. `bin/rito.py:86–101`
- `bin/hook_stop_fila1.py:1732` — autoridade para estacionamento da obra por `lei:` ou `PAREI: !`. `CLAUDE.md:187`
- `bin/disjuntor.py:1562` — lê o `.id`; a validação existente vincula papel e hash ao laudo. `bin/disjuntor.py:1603–1611`

**Escritores**

- `bin/codex_pergunta.sh:587` — escreve o plano da entrada pelo wrapper. `bin/codex_pergunta.sh:1185–1194`
- `bin/colher_rc.py:155` — publica o plano separado e a marca V6 sob a trava. `bin/colher_rc.py:155–168`
- `bin/acorda.py:109` — escreve `disparos.tsv`, com `SHA_PLANO`, `RESERVADO` e `LANCADO`. `bin/acorda.py:227–245`
- `bin/pausar.sh:74` — grava a geração e publica a pausa. `bin/pausar.sh:74–89`
- `bin/codex_pergunta.sh:98` — atribui o `r.rc` ao lançador da sessão. Caminhos dos produtores reais [nao verificado].
- `bin/codex_pergunta.sh:1175` — publica a identidade do laudo da chamada. `bin/codex_pergunta.sh:1175–1183`
- `bin/disjuntor.py:1580` — escreve o veredito de triagem pela chamada da sessão. `bin/disjuntor.py:1622–1628`, `bin/disjuntor.py:4822–4825`

**Decisões e provas exigidas**

| Nº | Decisão | RED | Um mutante |
|---|---|---|---|
| 1 | Armar na chamada efetiva. `rito.py` só prepara e a sessão passa a cadeia também na chamada direta. | Exercitar as duas entradas e verificar o plano armado com SHA e gatilho da volta. | Omitir `--encadeia` na chamada direta. `bin/rito.py:70–83`, `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:1185–1194` |
| 2 | Aplicar `< 180 s` desde a publicação para a cabeça e desde o recibo elegível para o elo tardio, no juiz compartilhado. | Recorte que termina aos 270 s abre o próximo elo. Aos 179 s da origem aplicável há pendência e aos 180 s há devolução. Exercitar cron, colheita e espera. | Usar o mtime do plano também para o elo tardio. `x_texto_corrigido.md:8`, `bin/rc_sem_colher.py:399–410`, `bin/disjuntor.py:3918–3932`, `bin/tests/test_colher_rc.sh:315–333` |
| 3 | Provar continuidade da mesma publicação, obra, volta, SHA e geração, ligando o recibo ao lançamento anterior. Respeitar pausa global e estacionamento da obra. | Zero novo em plano velho sem início provado, recibo reaproveitado, SHA ou geração trocados, plano substituído e obra pausada devolvem à sessão. | Aceitar zero recente como prova suficiente. `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:287–310`, `bin/hook_stop_fila1.py:1732–1750`, `x_texto_corrigido.md:8` |
| 4 | Reservar e deduplicar pelo par gatilho/lançador e identidade da execução, sob a trava existente. Só repetir reserva vencida com prova de que o GO anterior ficou sem execução. | Duas passagens concorrentes produzem um GO e um `LANCADO`. Par errado e reserva inconclusiva ficam sem prova de consumo. | Deduplicar só pelo lançador. `x_contrato_3b.md:42`, `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:386–397` |
| 5 | Validar papel e execução desde a cabeça, inclusive em plano legado. | Em ambas as mãos, testar construtor, Opus, pouso, deploy, apply, export, `!` e sonda de banco na cabeça e no elo. Incluir lançador com rótulo permitido e execução vedada. Todos ficam sem GO. | Restaurar a exceção da cabeça. `x_aval.txt:1`, `bin/acorda.py:64–105`, `bin/acorda.py:195–205`, `bin/codex_pergunta.sh:875–878`, `bin/sonda_leitura.sh:137–164` |
| 6 | Admitir pré-verificador Codex de leitura em mão única com diff identificado e aceite da mesma volta. | Controle em mão única lança o pré-verificador. Aceite ausente, diff ilegível e rota com sonda devolvem à sessão. | Restaurar mão dupla como requisito para o pré-verificador. `x_aval.txt:1`, `bin/acorda.py:85–90`, `bin/mao_unica.py:220–229`, `.claude/skills/cura-e-selos/SKILL.md:38–57` |
| 7 | Publicar a leitura da triagem pela colheita após o verificador. Vincular recibo, laudo e `.id` da chamada. | Laudo correspondente abre uma leitura pelo plano separado. Laudo ou `.id` trocado devolve. Achado novo chega à sessão sem escrita de veredito nem promoção da inteira. | Aceitar `rc=0` sem conferir a identidade do laudo. `bin/colher_rc.py:104–125`, `bin/colher_rc.py:155–168`, `bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1603–1628` |

**Pronto** exige `LANCADO > 0` no `vercode` para uma volta real de mão única, com hora, SHA e PID conferidos na trilha, sem pouso nem `!` disparado. Os 14 `LANCADO` do anexo são agregados de 03–05/12 e a mão das obras fica [nao verificado]. A régua antes/depois usa janelas comparáveis de 99 min. O antes registrado é de 276 turnos e 1,208 ponto de `%COTA` em `COLHE-AUTO`, contando todo o trabalho atribuído às janelas. O depois, o lançamento de aceite e os resultados dos REDs ficam [nao verificado]. `x_aval.txt:1`, `x_disparos.txt:2–9`, `x_contrato_3b.md:47–51`, `app/docs/RELATO.md:5843–5845`, `bin/acorda.py:242–245`

_3452 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
