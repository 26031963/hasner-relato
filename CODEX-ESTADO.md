# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 01:46** · publicado em **05/12/2026 01:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 01:46 · sessao 52922514af47 · CRON-15-PRAZO-1212 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o relógio da marca e provar a virada no mesmo processo | onde: app/core/tests/marca_cron15.py:52  
leis lidas: LEI-AKITA 2, 5 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`), L-062 (`app/docs/LEIS.md:96`), esmeril de fuso (`.claude/skills/cura-e-selos/SKILL.md:25`), certificação de pista (`.claude/skills/suite-e-pistas/SKILL.md:45`).

1. **Prazo duro — bloqueia.** Em memória, com `America/Sao_Paulo` e um import novo em cada horário, a marca valeu às **22:00** e às **23:59:59** de 12/12/2026 e venceu às **00:00** de 13/12. Às 22:00 locais já eram 01:00 UTC de 13/12. Repetindo o mesmo instante com o processo em UTC, a marca saiu cedo. `date.fromtimestamp(time.time())` usa o fuso do processo. O Django da cópia configura `America/Sao_Paulo`, e o fuso efetivo do processo em produção é [nao verificado]. [`marca_cron15.py:27`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:27) [`marca_cron15.py:52`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:52) [`marca_cron15.py:57`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:57) [`base.py:94`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/config/settings/base.py:94)

   **Contraexemplo no mesmo processo.** Importei às 23:59:59 e avancei o relógio para 00:00. `no_prazo()` continuou verdadeiro, o decorador continuou aplicando `expectedFailure` e o render do install ainda aceitou a linha da sombra do host de teste. Com um novo import às 00:00, o render recusou com `CronNaoCabe`. A leitura única no import já existia na base e está registrada no backlog. Ela impede a garantia literal de expiração à meia-noite. [`marca_cron15.py:20`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:20) [`marca_cron15.py:52`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:52) [`marca_cron15.py:60`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/tests/marca_cron15.py:60) [`crons.py:97`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/core/management/commands/crons.py:97) [`BACKLOG.md:2703`](/home/ronald/codex_ws/997730fb979b67c22195f214f1be150154a8c2b8/app/docs/BACKLOG.md:2703)

2. **Escopo literal — confere no diff fornecido.** Os dois blobs conferem com o `index` do anexo. Só mudam a docstring e a constante `PRAZO`, de 04/12 para 12/12. O texto vincula a prorrogação a `CRON-15-SOMBRA-CABE` e `SOMBRA-DA-VIRADA` e exige novo aval para outra prorrogação. O tripwire, o corredor de 4680 s, os leitores e os 15 nomes ficam intactos. A varredura AST encontrou os mesmos 15 decoradores na cópia. O diff acrescenta zero `try/except`. `delta.diff:1`, `delta.diff:9`, `delta.diff:24`, `app/core/tests/marca_cron15.py:8`, `app/core/tests/marca_cron15.py:12`, `app/core/tests/marca_cron15.py:29`, `app/core/tests/marca_cron15.py:32`, `app/core/tests/test_marca_cron15.py:48`.

3. **Leitores — coerentes com a constante.** O comando passa `hoje=None` no caminho normal e imprime `2026-12-12` a partir de `PRAZO.isoformat()`. `bin/crons.sh` delega ao comando e só passa o crontab do host no `install`. Os dois selos usam `PRAZO` e `PRAZO + 1 dia`, com data injetada ou `_HOJE_REAL` substituído. Assim, cobrem a comparação e deixam a virada do processo fora do teste. A docstring de `test_marca_cron15.py` ainda cita 14/11. `app/core/management/commands/crons.py:57`, `app/core/management/commands/crons.py:71`, `app/core/management/commands/crons.py:119`, `bin/crons.sh:23`, `app/core/tests/test_marca_cron15.py:7`, `app/core/tests/test_marca_cron15.py:73`, `app/core/tests/test_crons_marca_cobre_install.py:99`, `app/core/tests/test_crons_marca_cobre_install.py:122`.

4. **Inteira — verde no anexo.** O recibo da pista registra o SHA `997730fb979b67c22195f214f1be150154a8c2b8`, `Ran 18983 tests in 2391.930s`, `OK (skipped=95, expected failures=43)`, `rc=0` e `oom=0`. A certificação formal de pouso fica [nao verificado]. A linha anexada termina em `rc=0 -> 0`, e a rota de pouso registra `certifica_rc` em campo próprio. `inteira_resumo.txt:4`, `inteira_resumo.txt:6`, `inteira_resumo.txt:10`, `bin/suite.sh:790`, `bin/suite.sh:808`.

## 05/12 01:45 · sessao 1200e87c7871 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter os TSVs completos, a regra Atribuicao por ID e as fotos de 01:17 | onde: obra_parte01.tsv:8  
leis lidas: L-061 e L-099 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:122`); LEI-DO-MIOLO-CEDE-A-LAMPADA (`app/docs/CORTES.md:423`); F5 Contrato V2, item 5 (`app/chamados/juizes.py:836`).

O trecho recebido tem **165 IDs distintos com trio da obra legível**, dos quais 164 têm linha completa. O ID 34807 termina no meio de `vinculadas`. As partes da base, as tabelas de `prova_c12_r.md` e as fotos de 01:17 ficaram [nao verificado]. A conferência de 271 IDs em cada lado foi informada no pedido. Nesta leitura, o pareamento material foi **0 de 271**. O conteúdo parcial segue abaixo, em texto. A gravação de `r.md` está vedada pela regra de somente leitura do pedido. `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`, `app/docs/RELATO.md:683`, `app/docs/RELATO.md:705`.

### Contagem por resultado e classe de troca

| Resultado | IDs | Evidência |
|---|---:|---|
| `obra` | 0 confirmados | [nao verificado] |
| `base` | 0 confirmados | [nao verificado] |
| `insumo` | 0 confirmados | [nao verificado] |
| `[nao verificado]` | 271 pendentes no universo declarado | 165 com trio da obra visível e 106 com identidade [nao verificado]. `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`, `app/docs/RELATO.md:705` |

A classe `ramo base → ramo obra` está [nao verificado] para os 271. No trecho visível, o ramo **da obra** soma `95 destino_encerrado + 50 slot_sem_lastro + 9 sem_lastro + 9 lampada_espelho + 1 slot + 1 slot_vinculada = 165`. A cobertura fecha em `165 + 106 = 271` sobre o universo declarado. A contagem por classe de troca permanece [nao verificado]. `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`, `app/docs/RELATO.md:705`.

### Conferência material, cortes e regressões

| ID | Campo material observado na obra | Fonte |
|---|---|---|
| 2667 | `pergunta.slot_motivo=PLANTIO_SEM_TS`; `destino.id=5131`, `encerrado=true` e `janela_viva.dentro=false`. A cópia documenta a validade do destino encerrado fora da janela viva. | `obra_parte00.tsv:2`, `app/chamados/juizes.py:836`, `app/chamados/juizes.py:851` |
| 15450 | `pergunta.janelas` registra `primeira_do_juiz=null` no slot; `vinculadas` registra a batida 100122 às 13:20, após o fim da janela do slot às 12:20. | `obra_parte00.tsv:63` |
| 21274 | `pergunta.janelas` aponta `primeira_do_juiz.id=88815`; `batidas_ramo` contém a mesma batida, do tipo `E`, com `retratada_em=null`. | `obra_parte00.tsv:91` |
| 25844 | `pergunta.marcos_espelho` registra `hfi` acesa, `tipo_cobrado=E`, `tipo_real=E` e a vinculada 112688 no minuto da luz. O corte documenta saída e retorno de intervalo como lâmpadas do DNA da célula. | `obra_parte00.tsv:100`, `app/docs/CORTES.md:423` |
| 27080 | `pergunta.slot_tipo=S`; a janela contém a batida 90635 do tipo `E` e registra `primeira_do_juiz=null`. A busca por janela na cópia filtra pelo tipo. | `obra_parte00.tsv:111`, `app/chamados/juizes.py:248` |
| 33772 | `vinculadas` e `batidas_ramo` registram a batida 106170, com `pergunta_origem_id=33772`, `retratada_em=null` e horário dentro da janela informada. | `obra_parte00.tsv:153` |

A classificação por ID como mudança intencional ou regressão está [nao verificado]. Os campos acima são observações de um lado. Os cortes citados dão a regra aplicável aos exemplos, e atribuir uma troca à obra ainda exige o par e a tabela de resultado da `prova_c12_r.md` [nao verificado]. `app/docs/LEIS.md:122`, `app/docs/RELATO.md:695`.

### Direção histórica da c10

O relato registra **118 `sim→nao` e 153 `nao→sim`** na c10. Para as fotos de 01:17, registra **154 `nao→sim` e 116 `sim→nao`** na contagem de 270, e destaca o ID **38431**, `sim→sim` na c10 e `sim→nao` nas fotos. Para 38431, a direção nesta sonda é **[nao verificado]** porque o ID não aparece no trecho recebido. A concordância por ID entre fotos e sonda também é **[nao verificado]** pela ausência dos pares. `app/docs/RELATO.md:651`, `app/docs/RELATO.md:694`, `obra_parte00.tsv:2–158`, `obra_parte01.tsv:1–8`.

### Tabela parcial por ID

Para cada ID abaixo, **trio base**, **direção base→obra**, **igualdade dos três digests** (`apuraveis`, `dna`, `insumos`), **resultado** e **linha decisiva da conferência material** ficam `[nao verificado]`. A coluna de fonte cita os campos `veredito`, `ramo` e `testemunha` da obra. `—` representa testemunha vazia. `obra_parte00.tsv:1`, `obra_parte01.tsv:8`, `app/docs/RELATO.md:695`.

| ID | Trio obra | Fonte |
|---:|---|---|
| 2667 | sim, destino_encerrado, 5131 | `obra_parte00.tsv:2` |
| 2750 | nao, slot_sem_lastro, — | `obra_parte00.tsv:3` |
| 2900 | nao, slot_sem_lastro, — | `obra_parte00.tsv:4` |
| 3499 | sim, destino_encerrado, 7690 | `obra_parte00.tsv:5` |
| 3828 | sim, destino_encerrado, 8615 | `obra_parte00.tsv:6` |
| 3964 | sim, destino_encerrado, 8882 | `obra_parte00.tsv:7` |
| 4064 | sim, destino_encerrado, 9003 | `obra_parte00.tsv:8` |
| 4518 | nao, sem_lastro, — | `obra_parte00.tsv:9` |
| 4618 | nao, slot_sem_lastro, — | `obra_parte00.tsv:10` |
| 4634 | nao, slot_sem_lastro, — | `obra_parte00.tsv:11` |
| 4635 | nao, slot_sem_lastro, — | `obra_parte00.tsv:12` |
| 4637 | nao, slot_sem_lastro, — | `obra_parte00.tsv:13` |
| 4755 | nao, slot_sem_lastro, — | `obra_parte00.tsv:14` |
| 4898 | nao, slot_sem_lastro, — | `obra_parte00.tsv:15` |
| 4939 | sim, destino_encerrado, 7103 | `obra_parte00.tsv:16` |
| 4995 | nao, slot_sem_lastro, — | `obra_parte00.tsv:17` |
| 6034 | nao, slot_sem_lastro, — | `obra_parte00.tsv:18` |
| 6258 | nao, slot_sem_lastro, — | `obra_parte00.tsv:19` |
| 6369 | sim, destino_encerrado, 10891 | `obra_parte00.tsv:20` |
| 6373 | sim, destino_encerrado, 11548 | `obra_parte00.tsv:21` |
| 7009 | sim, destino_encerrado, 11740 | `obra_parte00.tsv:22` |
| 7747 | nao, slot_sem_lastro, — | `obra_parte00.tsv:23` |
| 8746 | nao, slot_sem_lastro, — | `obra_parte00.tsv:24` |
| 8973 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:25` |
| 9310 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:26` |
| 9716 | sim, destino_encerrado, 9957 | `obra_parte00.tsv:27` |
| 9886 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:28` |
| 10208 | sim, destino_encerrado, 15234 | `obra_parte00.tsv:29` |
| 10995 | nao, slot_sem_lastro, — | `obra_parte00.tsv:30` |
| 11067 | sim, destino_encerrado, 14821 | `obra_parte00.tsv:31` |
| 11263 | nao, slot_sem_lastro, — | `obra_parte00.tsv:32` |
| 11732 | sim, destino_encerrado, 15349 | `obra_parte00.tsv:33` |
| 11770 | sim, destino_encerrado, 15265 | `obra_parte00.tsv:34` |
| 11983 | sim, destino_encerrado, 12171 | `obra_parte00.tsv:35` |
| 11988 | sim, destino_encerrado, 11547 | `obra_parte00.tsv:36` |
| 12007 | sim, destino_encerrado, 10862 | `obra_parte00.tsv:37` |
| 12013 | sim, destino_encerrado, 10094 | `obra_parte00.tsv:38` |
| 12037 | sim, destino_encerrado, 9223 | `obra_parte00.tsv:39` |
| 12043 | sim, destino_encerrado, 8664 | `obra_parte00.tsv:40` |
| 12051 | sim, destino_encerrado, 8393 | `obra_parte00.tsv:41` |
| 12054 | sim, destino_encerrado, 7837 | `obra_parte00.tsv:42` |
| 12067 | sim, destino_encerrado, 7480 | `obra_parte00.tsv:43` |
| 12081 | sim, destino_encerrado, 6219 | `obra_parte00.tsv:44` |
| 12088 | sim, destino_encerrado, 5445 | `obra_parte00.tsv:45` |
| 12092 | sim, destino_encerrado, 5036 | `obra_parte00.tsv:46` |
| 12300 | sim, destino_encerrado, 14238 | `obra_parte00.tsv:47` |
| 12426 | sim, destino_encerrado, 18332 | `obra_parte00.tsv:48` |
| 12465 | sim, destino_encerrado, 14630 | `obra_parte00.tsv:49` |
| 12608 | sim, destino_encerrado, 15234 | `obra_parte00.tsv:50` |
| 13029 | sim, destino_encerrado, 7064 | `obra_parte00.tsv:51` |
| 13036 | sim, destino_encerrado, 9512 | `obra_parte00.tsv:52` |
| 13040 | sim, destino_encerrado, 10061 | `obra_parte00.tsv:53` |
| 13044 | sim, destino_encerrado, 11421 | `obra_parte00.tsv:54` |
| 13048 | sim, destino_encerrado, 13584 | `obra_parte00.tsv:55` |
| 13295 | sim, destino_encerrado, 14039 | `obra_parte00.tsv:56` |
| 13319 | sim, destino_encerrado, 15469 | `obra_parte00.tsv:57` |
| 14548 | sim, destino_encerrado, 15739 | `obra_parte00.tsv:58` |
| 14756 | sim, destino_encerrado, 15774 | `obra_parte00.tsv:59` |
| 14897 | sim, destino_encerrado, 15374 | `obra_parte00.tsv:60` |
| 14901 | sim, destino_encerrado, 15909 | `obra_parte00.tsv:61` |
| 15233 | sim, destino_encerrado, 16106 | `obra_parte00.tsv:62` |
| 15450 | nao, slot_sem_lastro, — | `obra_parte00.tsv:63` |
| 15542 | nao, sem_lastro, — | `obra_parte00.tsv:64` |
| 15557 | sim, destino_encerrado, 16377 | `obra_parte00.tsv:65` |
| 15675 | nao, slot_sem_lastro, — | `obra_parte00.tsv:66` |
| 15711 | sim, destino_encerrado, 16509 | `obra_parte00.tsv:67` |
| 15722 | sim, destino_encerrado, 16560 | `obra_parte00.tsv:68` |
| 15857 | nao, slot_sem_lastro, — | `obra_parte00.tsv:69` |
| 15890 | nao, slot_sem_lastro, — | `obra_parte00.tsv:70` |
| 16037 | sim, destino_encerrado, 16794 | `obra_parte00.tsv:71` |
| 16190 | sim, destino_encerrado, 16981 | `obra_parte00.tsv:72` |
| 16411 | sim, destino_encerrado, 17179 | `obra_parte00.tsv:73` |
| 20805 | nao, slot_sem_lastro, — | `obra_parte00.tsv:74` |
| 20841 | sim, destino_encerrado, 17702 | `obra_parte00.tsv:75` |
| 20843 | sim, destino_encerrado, 17700 | `obra_parte00.tsv:76` |
| 20846 | sim, destino_encerrado, 17699 | `obra_parte00.tsv:77` |
| 20849 | sim, destino_encerrado, 17698 | `obra_parte00.tsv:78` |
| 20850 | sim, destino_encerrado, 17698 | `obra_parte00.tsv:79` |
| 20860 | sim, destino_encerrado, 17722 | `obra_parte00.tsv:80` |
| 20866 | nao, slot_sem_lastro, — | `obra_parte00.tsv:81` |
| 20872 | nao, slot_sem_lastro, — | `obra_parte00.tsv:82` |
| 20875 | nao, slot_sem_lastro, — | `obra_parte00.tsv:83` |
| 20878 | nao, slot_sem_lastro, — | `obra_parte00.tsv:84` |
| 20883 | sim, destino_encerrado, 17232 | `obra_parte00.tsv:85` |
| 20934 | nao, slot_sem_lastro, — | `obra_parte00.tsv:86` |
| 20991 | nao, slot_sem_lastro, — | `obra_parte00.tsv:87` |
| 21041 | nao, slot_sem_lastro, — | `obra_parte00.tsv:88` |
| 21093 | sim, destino_encerrado, 18125 | `obra_parte00.tsv:89` |
| 21122 | nao, slot_sem_lastro, — | `obra_parte00.tsv:90` |
| 21274 | sim, slot, 88815 | `obra_parte00.tsv:91` |
| 21300 | nao, sem_lastro, — | `obra_parte00.tsv:92` |
| 22026 | nao, slot_sem_lastro, — | `obra_parte00.tsv:93` |
| 22269 | sim, destino_encerrado, 19018 | `obra_parte00.tsv:94` |
| 23356 | nao, slot_sem_lastro, — | `obra_parte00.tsv:95` |
| 23359 | sim, destino_encerrado, 19142 | `obra_parte00.tsv:96` |
| 24950 | sim, destino_encerrado, 20151 | `obra_parte00.tsv:97` |
| 25140 | sim, destino_encerrado, 20798 | `obra_parte00.tsv:98` |
| 25441 | sim, destino_encerrado, 21001 | `obra_parte00.tsv:99` |
| 25844 | sim, lampada_espelho, 112688 | `obra_parte00.tsv:100` |
| 25863 | sim, destino_encerrado, 21207 | `obra_parte00.tsv:101` |
| 26103 | sim, destino_encerrado, 21788 | `obra_parte00.tsv:102` |
| 26574 | sim, destino_encerrado, 22224 | `obra_parte00.tsv:103` |
| 26738 | sim, destino_encerrado, 22228 | `obra_parte00.tsv:104` |
| 26842 | nao, slot_sem_lastro, — | `obra_parte00.tsv:105` |
| 26882 | sim, lampada_espelho, 104155 | `obra_parte00.tsv:106` |
| 26883 | nao, slot_sem_lastro, — | `obra_parte00.tsv:107` |
| 26931 | nao, slot_sem_lastro, — | `obra_parte00.tsv:108` |
| 26932 | nao, slot_sem_lastro, — | `obra_parte00.tsv:109` |
| 26940 | sim, destino_encerrado, 21871 | `obra_parte00.tsv:110` |
| 27080 | nao, slot_sem_lastro, — | `obra_parte00.tsv:111` |
| 27105 | nao, slot_sem_lastro, — | `obra_parte00.tsv:112` |
| 27222 | nao, sem_lastro, — | `obra_parte00.tsv:113` |
| 27224 | nao, sem_lastro, — | `obra_parte00.tsv:114` |
| 27249 | sim, destino_encerrado, 22561 | `obra_parte00.tsv:115` |
| 27250 | nao, slot_sem_lastro, — | `obra_parte00.tsv:116` |
| 27252 | nao, slot_sem_lastro, — | `obra_parte00.tsv:117` |
| 27329 | nao, slot_sem_lastro, — | `obra_parte00.tsv:118` |
| 27348 | nao, slot_sem_lastro, — | `obra_parte00.tsv:119` |
| 27381 | nao, slot_sem_lastro, — | `obra_parte00.tsv:120` |
| 27390 | nao, slot_sem_lastro, — | `obra_parte00.tsv:121` |
| 27393 | sim, destino_encerrado, 22627 | `obra_parte00.tsv:122` |
| 27394 | sim, destino_encerrado, 22626 | `obra_parte00.tsv:123` |
| 27395 | sim, destino_encerrado, 22625 | `obra_parte00.tsv:124` |
| 27396 | sim, destino_encerrado, 22624 | `obra_parte00.tsv:125` |
| 27397 | sim, destino_encerrado, 22623 | `obra_parte00.tsv:126` |
| 27398 | sim, destino_encerrado, 22622 | `obra_parte00.tsv:127` |
| 27399 | nao, slot_sem_lastro, — | `obra_parte00.tsv:128` |
| 27460 | nao, slot_sem_lastro, — | `obra_parte00.tsv:129` |
| 27471 | sim, destino_encerrado, 19141 | `obra_parte00.tsv:130` |
| 27567 | sim, destino_encerrado, 22686 | `obra_parte00.tsv:131` |
| 27569 | sim, destino_encerrado, 22685 | `obra_parte00.tsv:132` |
| 27675 | nao, sem_lastro, — | `obra_parte00.tsv:133` |
| 29252 | nao, sem_lastro, — | `obra_parte00.tsv:134` |
| 29373 | sim, destino_encerrado, 22472 | `obra_parte00.tsv:135` |
| 29928 | sim, destino_encerrado, 22315 | `obra_parte00.tsv:136` |
| 31177 | nao, slot_sem_lastro, — | `obra_parte00.tsv:137` |
| 31178 | nao, slot_sem_lastro, — | `obra_parte00.tsv:138` |
| 31353 | sim, destino_encerrado, 22360 | `obra_parte00.tsv:139` |
| 31418 | nao, sem_lastro, — | `obra_parte00.tsv:140` |
| 31464 | sim, destino_encerrado, 21864 | `obra_parte00.tsv:141` |
| 31833 | nao, slot_sem_lastro, — | `obra_parte00.tsv:142` |
| 31938 | sim, destino_encerrado, 33631 | `obra_parte00.tsv:143` |
| 31942 | sim, destino_encerrado, 33633 | `obra_parte00.tsv:144` |
| 32340 | sim, destino_encerrado, 20841 | `obra_parte00.tsv:145` |
| 32652 | sim, destino_encerrado, 23311 | `obra_parte00.tsv:146` |
| 32684 | nao, slot_sem_lastro, — | `obra_parte00.tsv:147` |
| 33509 | sim, lampada_espelho, 156711 | `obra_parte00.tsv:148` |
| 33585 | sim, destino_encerrado, 23728 | `obra_parte00.tsv:149` |
| 33586 | sim, destino_encerrado, 23728 | `obra_parte00.tsv:150` |
| 33654 | sim, destino_encerrado, 24048 | `obra_parte00.tsv:151` |
| 33727 | sim, lampada_espelho, 106261 | `obra_parte00.tsv:152` |
| 33772 | sim, slot_vinculada, 106170 | `obra_parte00.tsv:153` |
| 33818 | sim, lampada_espelho, 126669 | `obra_parte00.tsv:154` |
| 33819 | sim, lampada_espelho, 126670 | `obra_parte00.tsv:155` |
| 33930 | sim, destino_encerrado, 24010 | `obra_parte00.tsv:156` |
| 33931 | sim, destino_encerrado, 24010 | `obra_parte00.tsv:157` |
| 33956 | sim, lampada_espelho, 138709 | `obra_parte00.tsv:158` |
| 33978 | sim, destino_encerrado, 24146 | `obra_parte01.tsv:1` |
| 33979 | sim, destino_encerrado, 24146 | `obra_parte01.tsv:2` |
| 34040 | sim, destino_encerrado, 23958 | `obra_parte01.tsv:3` |
| 34191 | sim, lampada_espelho, 109299 | `obra_parte01.tsv:4` |
| 34504 | nao, sem_lastro, — | `obra_parte01.tsv:5` |
| 34578 | nao, slot_sem_lastro, — | `obra_parte01.tsv:6` |
| 34672 | sim, lampada_espelho, 137910 | `obra_parte01.tsv:7` |
| 34807 | nao, slot_sem_lastro, — | `obra_parte01.tsv:8` (linha truncada) |

## 05/12 01:44 · sessao e315595bbd29 · SUITE-POR-IMPACTO · construtor · origem=Code

Corrigi `--volta` na origem. Na c7, `tenants.tests` fazia a suite sair com rc 1 antes de preencher `ONLY`. A cura restaura a filtragem da base `82cd87218`: o rótulo fora das `LABELS` é descartado e `appA.tests.test_x` chega sozinho à trava. O recibo observa o resultado da execução. [Causa e cura](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:6) · [Filtro restaurado](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:459)

**Verificação:** os 91 testes Python passaram. O trecho do selo pétreo que reproduz a regressão passou na base e na cura, e falhou na c7 com as duas mensagens do anexo. Os mutantes desse trecho também foram rejeitados na cura. [Saídas registradas](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:14) [nao verificado]

Os cinco mutantes dirigidos produziram o RED esperado:

- Recusar toda a seleção ao encontrar um rótulo externo trocou o rc 7 da trava por rc 1. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1105) [nao verificado]
- Antecipar a recusa de um rótulo malformado trocou o rc 2 da guarda por rc 1. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1122) [nao verificado]
- Remover a guarda do gravador deixou o recibo acrescentar TSV ao arquivo de `VOLTA_PORQUE`. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1132) [nao verificado]
- Tornar a captura obrigatória trocou o rc 99 da trava por rc 3. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1259) [nao verificado]
- Adiar a leitura de `LABELS` para depois da validação das flags trocou o rc 1 por rc 2. [Teste](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1305) [nao verificado]

**Pendências:** os dois selos Bash completos ficaram [nao verificado] porque criam `.git` e fazem commits nas fixtures. O commit da entrega ficou pendente pela proibição do brief. A mensagem LEI-AKITA está pronta. A equivalência para todo `argv` e sinais também fica [nao verificado]. [Relatório](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:12) · [Mensagem de commit](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c7b.txt:6) [nao verificado]

## 05/12 01:39 · sessao c67b5436f1c1 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher e parear as duas sondas materiais no corte das fotos | onde: plano_c12_r.md:179
leis lidas: LEI-AKITA 2, 5, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-099, L-092, L-126, L-130 e L-113 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:155`) e L-123 (`app/docs/PLANO-PADROES.md:61`).

### `resolver_f1_prova_c12.py`

Conteúdo integral para o `r.md`, entregue aqui sob a regra de leitura. A sonda traz os 271 IDs das fotos, incluindo `38431`, e usa o timestamp com fuso do arquivo original em ambas as chamadas. A sonda foi compilada em memória e o mapeamento de três retornos do juiz da base foi conferido com consultas simuladas. A execução na Sombra e a prova material dos IDs seguem **[nao verificado]**. `CLAUDE.md:31`, `obra.tsv:2–272`, `base.tsv:2–272`, `plano_c12_r.md:68–176`, `app/chamados/juizes.py:810–821`.

O lado obra roda o juiz que retorna veredito, ramo e testemunha. O lado base observa o juiz booleano e usa o menor PK do queryset que respondeu `exists()` quando esse foi o teste decisivo. As consultas suplementares recebem a marca `sonda` em `fonte` ou `slot_fonte`. Os limites do slot e do vínculo vêm das consultas observadas. As horas e os minutos civis são apresentados no fuso local. `app/chamados/juizes.py:240–298`, `app/chamados/juizes.py:810–871`, `CLAUDE.md:123–124`. [Juiz c12 e retornos](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:746) · [Observação das janelas no medidor c12](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:103)

O TSV expõe códigos, IDs e instantes. Respostas, contextos, ata e DNA bruto entram apenas no cálculo dos digests. `apuraveis_sha256` cobre os pares `(pk, timestamp)` de todas as batidas que a porta retorna para o colaborador, ordenados por PK. Esse universo cobre também as leituras do juiz que usam a foto atual e dispensam um limite por timestamp. `dna_sha256` cobre o DNA da célula ligada à pergunta. `insumos_sha256` amplia a comparação aos campos de batida listados no script, às vinculadas, às células lidas, à pergunta, às decisões, à trilha e ao destino. Compare também as batidas brutas das janelas relevantes, pois a primeira do slot pode ser uma retratada. `app/ponto/turnos.py:2941–2968`, `app/escala/models.py:1692–1712`, `app/chamados/models.py:2895–2938`, `app/chamados/models.py:4623–4636`, `app/chamados/juizes.py:240–252`, `app/chamados/juizes.py:868–871`. [Leitura da lâmpada com teto temporal](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:846)

```python
import hashlib
import json
import logging
import re
import sys
from contextlib import ExitStack
from datetime import date, datetime, time, timedelta
from pathlib import Path

from django.core.management.base import CommandError
from django.db import connection, transaction
from django.db.models.query import QuerySet
from django.utils import timezone

from chamados import juizes as j
from chamados.catalogo.modulos import MOTIVOS as TIPOS_DESTINO
from chamados.catalogo.motivos import MOTIVOS
from chamados.catalogo.motor import ENCERRADOS, VIAS_ENCERRAMENTO
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, PerguntaDisputa,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA, MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.services.materializacao import _ts_tipo_do_plantio
from core.models import LogAuditoria
from core.observ import engolidos
from escala.models import CelulaDia
from ponto.juiz_batida import periodos_do_dia
from ponto.models import Batida
from ponto.turnos import batidas_apuraveis

IDS = tuple(map(int, """
2667 2750 2900 3499 3828 3964 4064 4518 4618 4634 4635 4637
4755 4898 4939 4995 6034 6258 6369 6373 7009 7747 8746 8973
9310 9716 9886 10208 10995 11067 11263 11732 11770 11983 11988 12007
12013 12037 12043 12051 12054 12067 12081 12088 12092 12300 12426 12465
12608 13029 13036 13040 13044 13048 13295 13319 14548 14756 14897 14901
15233 15450 15542 15557 15675 15711 15722 15857 15890 16037 16190 16411
20805 20841 20843 20846 20849 20850 20860 20866 20872 20875 20878 20883
20934 20991 21041 21093 21122 21274 21300 22026 22269 23356 23359 24950
25140 25441 25844 25863 26103 26574 26738 26842 26882 26883 26931 26932
26940 27080 27105 27222 27224 27249 27250 27252 27329 27348 27381 27390
27393 27394 27395 27396 27397 27398 27399 27460 27471 27567 27569 27675
29252 29373 29928 31177 31178 31353 31418 31464 31833 31938 31942 32340
32652 32684 33509 33585 33586 33654 33727 33772 33818 33819 33930 33931
33956 33978 33979 34040 34191 34504 34578 34672 34807 35281 35300 35529
35844 35960 36073 36075 36147 36389 36412 37232 37233 37383 37384 38129
38151 38161 38291 38430 38431 38829 38875 38967 39009 39571 39772 40000
40151 40199 40200 40233 40435 40726 41013 41355 42486 42487 42502 42634
42772 43443 43581 43630 43843 43879 43880 44046 44366 44430 44662 44757
44758 45046 45200 45221 45222 45225 45601 45738 45819 45884 45885 45991
45999 46025 46434 46435 46753 47144 48752 49126 50079 50080 50663 50756
50801 51086 51892 52239 53174 53446 53898 54223 54583 54584 54789 54797
57517 57990 58113 58122 58552 58762 59061 59063 59092 59123 59680 60524
60593 60596 60872 61136 61184 62031 63358
""".split()))

NAO_VERIFICADO = '[nao verificado]'
C12 = hasattr(j, '_decisao_materializacao_de_fato')
JUIZ = j._decisao_materializacao_de_fato if C12 else j._pergunta_materializada_de_fato
COD_JUIZ = JUIZ.__code__
COD_VINCULO = j._plantio_na_hora_do_slot.__code__
COD_TRILHA = j._retratada_com_trilha.__code__
COD_SLOT = j._slot_esperado.__code__
COD_PLANTIO = _ts_tipo_do_plantio.__code__
COD_PRIMEIRA = j._batida_existente_na_janela.__code__
COD_ESPELHO = j.fato_do_marco_no_espelho.__code__
COD_JANELA = j._dentro_da_janela_viva.__code__
COD_FILTER, COD_EXISTS = QuerySet.filter.__code__, QuerySet.exists.__code__

RAMOS_VIA = {
    750: 'via_identidade_ou_sem_dia', 752: 'via_fora_da_janela',
    759: 'via_lei_acusa', 763: 'via_lei_sem_acusacao_ou_indisponivel',
}
RAMOS_NEGATIVOS = {
    812: 'veto_sem_lastro', 853: 'sem_lastro',
    870: 'slot_sem_lastro', 871: 'slot_sem_lastro',
}
RAMOS_BATIDA = {'slot', 'slot_vinculada', 'lampada_espelho', 'plantio_sem_slot_existencia'}
MOTIVOS_PUBLICOS = {m.id for m in MOTIVOS} | set(j.MARCO_DA_PERGUNTA)
TIPOS_PUBLICOS = (set(TIPOS_DESTINO) | MOTIVOS_PUBLICOS |
                 set(MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA) |
                 set(MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA) | {'disputa_supervisao'})
STATUS_PUBLICOS = {status for status, _ in ChamadoColaborador.STATUS_CHOICES}
COLUNAS = (
    'id', 'veredito', 'ramo', 'testemunha', 'corte', 'juiz_linha', 'colaborador_id',
    'pergunta', 'batidas_ramo', 'vinculadas', 'destino', 'trilha',
    'apuraveis_n', 'apuraveis_sha256', 'dna_sha256', 'insumos_sha256',
)


def local(instante):
    if instante is None:
        return None
    if timezone.is_naive(instante):
        instante = timezone.make_aware(instante)
    return timezone.localtime(instante).isoformat()


def minuto_civil(instante):
    if instante is None:
        return None
    if timezone.is_aware(instante):
        instante = timezone.localtime(instante).replace(tzinfo=None)
    return instante.replace(second=0, microsecond=0).isoformat(timespec='minutes')


def json_padrao(valor):
    if isinstance(valor, datetime):
        return local(valor)
    if isinstance(valor, date):
        return valor.isoformat()
    raise TypeError('Tipo sem representação canônica')


def json_canonico(valor):
    return json.dumps(valor, default=json_padrao, sort_keys=True, separators=(',', ':'),
                      ensure_ascii=True, allow_nan=False)


def sha(valor):
    return hashlib.sha256(json_canonico(valor).encode('ascii')).hexdigest()


def codigo(valor, permitidos):
    return valor if not valor or valor in permitidos else NAO_VERIFICADO


def hhmm(valor):
    return valor if isinstance(valor, str) and re.fullmatch(
        r'(?:[01]?[0-9]|2[0-3]):[0-5][0-9](?::[0-5][0-9])?', valor) else None


def menor_pk(qs, pid):
    pk = qs.order_by('pk').values_list('pk', flat=True).first()
    if pk is None:
        raise CommandError(f'ID {pid}: exists positivo sem testemunha')
    return pk


def retorno_base(p, aceito, dados, consultas):
    linha, prova, dest_ok = dados['juiz']
    if linha in RAMOS_VIA:
        return aceito, RAMOS_VIA[linha], p.via_resolucao if aceito else None
    if aceito and linha in (819, 821):
        if linha == 819:
            return True, 'plantio_sem_slot_existencia', menor_pk(consultas[COD_JUIZ], p.pk)
        return True, 'slot_vinculada', menor_pk(consultas[COD_VINCULO], p.pk)
    if linha in RAMOS_NEGATIVOS:
        if not aceito:
            return False, RAMOS_NEGATIVOS[linha], None
        if linha == 853 and dest_ok:
            return True, 'destino_encerrado', p.chamado_destino_id
        if COD_TRILHA in consultas:
            return True, 'retratacao_com_trilha', menor_pk(consultas[COD_TRILHA], p.pk)
        if linha in (870, 871) and prova is not None:
            return True, 'slot', prova.pk
    raise CommandError(f'ID {p.pk}: retorno da base sem mapa na linha {linha}')


def observar(p, dia, hoje, agora):
    dados, consultas = {}, {}

    def colher(frame, evento, retorno):
        if evento != 'return':
            return
        code = frame.f_code
        pai = frame.f_back.f_code if frame.f_back else None
        vars_frame = frame.f_locals
        if code is COD_JUIZ and vars_frame.get('p') is p:
            dados['juiz'] = (frame.f_lineno, vars_frame.get('_prova'), vars_frame.get('_dest_ok'))
        elif code is COD_EXISTS and retorno is True and pai in (COD_JUIZ, COD_VINCULO, COD_TRILHA):
            consultas[pai] = vars_frame['self']
        elif code is COD_PLANTIO and pai is COD_SLOT:
            dados['plantio'] = (frame.f_lineno, vars_frame.get('_hora_fonte'),
                                vars_frame.get('_tm'), vars_frame.get('_div'))
        elif code is COD_FILTER and pai is COD_VINCULO:
            dados['vinculo'] = (vars_frame['args'], vars_frame['kwargs'])
        elif pai in (COD_JUIZ, observar.__code__):
            if code is COD_SLOT:
                dados['slot'] = retorno
            elif code is COD_PRIMEIRA:
                dados['primeira'] = (vars_frame['ini'], vars_frame['fim'], retorno)
            elif code is COD_ESPELHO:
                dados['espelho'] = (vars_frame.get('_chaves', ()), retorno)
            elif code is COD_JANELA:
                dados['janela_viva'] = (vars_frame.get('ini_ant'), vars_frame.get('fim'), retorno)

    with ExitStack() as restaurar:
        restaurar.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(colher)
        bruto = JUIZ(p, hoje=hoje, agora=agora)
        decisao = bruto if C12 else retorno_base(p, bruto, dados, consultas)
        fontes = {
            campo: 'juiz' if campo in dados else 'sonda'
            for campo in ('slot', 'primeira', 'vinculo', 'espelho', 'janela_viva')
        }
        if 'slot' not in dados:
            j._slot_esperado(p, agora=agora)
        slot = dados['slot']
        if slot.motivo == 'SLOT':
            if 'primeira' not in dados:
                j._batida_existente_na_janela(p.disputa.colaborador, slot.ts, slot.tipo)
            if 'vinculo' not in dados:
                j._plantio_na_hora_do_slot(p, slot.ts, p.batidas_plantadas.filter(retratada_em__isnull=True))
        if 'espelho' not in dados:
            j.fato_do_marco_no_espelho(p, **({'ler_lampada': True} if C12 else {}))
        if 'janela_viva' not in dados:
            j._dentro_da_janela_viva(dia or hoje, hoje=hoje)
    return decisao, dados, fontes


def batida(b):
    return {
        'id': b.pk, 'colaborador_id': b.colaborador_id, 'pergunta_origem_id': b.pergunta_origem_id,
        'tipo': codigo(b.tipo, ('E', 'S')), 'timestamp_local': local(b.timestamp),
        'minuto_civil': minuto_civil(b.timestamp), 'retratada_em': local(b.retratada_em),
    }


def janelas_do_slot(dados, fontes, colab_id):
    if 'primeira' not in dados:
        return []
    ini, fim, primeira = dados['primeira']
    candidatas = Batida.objects.filter(colaborador_id=colab_id, timestamp__range=(ini, fim))
    saida = [{
        'janela': 'slot', 'fonte': fontes['primeira'], 'inicio': local(ini), 'fim': local(fim),
        'primeira_do_juiz': batida(primeira) if primeira is not None else None,
        'batidas_na_janela': [batida(b) for b in candidatas.order_by('timestamp', 'pk')],
    }]
    args, kwargs = dados['vinculo']
    filtros = [dict(q.children) for q in args[0].children] if args else [kwargs]
    nomes = ('vinculo_D', 'vinculo_D+1') if args else ('vinculo_data_hora',)
    for nome, filtro in zip(nomes, filtros, strict=True):
        saida.append({
            'janela': nome, 'fonte': fontes['vinculo'],
            'inicio': local(filtro['timestamp__gte']), 'fim': local(filtro['timestamp__lte']),
        })
    return saida


def marcos_do_espelho(p, dados, vinculadas):
    chaves, resultado = dados['espelho']
    if not chaves:
        return []
    cel = p.celula
    papeis = ()
    if resultado is not None:
        papeis = resultado if C12 else periodos_do_dia(cel, None, com_intervalo=False)['papeis']
    por_chave = {papel['chave']: papel for papel in papeis}
    marcos_dna = (cel.dna or {}).get('marcos') or {}
    tipo, _ = j.MARCO_DA_PERGUNTA[p.motivo]
    marcos = []
    for chave in chaves:
        papel = por_chave.get(chave, {})
        minuto = minuto_civil(papel.get('instante_luz'))
        marcos.append({
            'chave': chave, 'tipo_cobrado': tipo, 'hora_dna': hhmm(marcos_dna.get(chave)),
            'previsto_local': local(papel.get('instante_marco')), 'acesa': papel.get('acesa'),
            'tipo_real': codigo(papel.get('tipo_real'), ('E', 'S')), 'minuto_luz': minuto,
            'vinculadas_no_minuto': [
                b for b in vinculadas if minuto is not None and b['minuto_civil'] == minuto
            ],
        })
    return marcos


def fato_destino(p, dia, dados, fontes):
    ini_ant, fim, dentro = dados['janela_viva']
    ini = ini_ant - timedelta(days=1) if ini_ant is not None else None
    janela = {
        'dia_testado': dia, 'dentro': dentro if dia and ini is not None else None,
        'fonte': fontes['janela_viva'],
        'inicio_local': local(datetime.combine(ini, time.min)) if ini is not None else None,
        'fim_dia_inclusivo': fim,
        'fim_local_exclusivo': local(datetime.combine(fim + timedelta(days=1), time.min))
        if fim is not None and ini is not None else None,
    }
    d = p.chamado_destino
    if d is None:
        return {'id': None, 'janela_viva': janela}
    return {
        'id': d.pk, 'colaborador_id': d.colaborador_id, 'dia_do_fato': j.dia_do_fato(d, fortes=True),
        'tipo': codigo(d.modulo_origem, TIPOS_PUBLICOS),
        'categoria': codigo(d.categoria, TIPOS_PUBLICOS),
        'subcategoria': codigo(d.subcategoria, TIPOS_PUBLICOS),
        'status': codigo(d.status_local, STATUS_PUBLICOS), 'encerrado': d.status_local in ENCERRADOS,
        'encerrado_em': local(d.resolvido_em), 'via': codigo(d.via_encerramento, VIAS_ENCERRAMENTO),
        'motivos_atendidos': j.motivos_atendidos(d.categoria, d.subcategoria),
        'janela_viva': janela,
    }


def foto_celula(cel):
    if cel is None:
        return None
    return (cel.pk, cel.colaborador_id, cel.data, cel.trabalha, cel.dna, cel.ata, cel.veredito)


def hash_batidas_apuraveis(colab, cache):
    if colab.pk not in cache:
        batidas = batidas_apuraveis(colab).order_by('pk').values_list(
            'pk', 'timestamp', 'tipo', 'pergunta_origem_id', 'is_intervalo', 'escala_id',
        )
        registros = list(batidas.iterator(chunk_size=2000))
        pares = [(pk, ts) for pk, ts, *_ in registros]
        cache[colab.pk] = (len(pares), sha(pares), sha(registros))
    return cache[colab.pk]


def linha(p, corte, hoje, agora, cache):
    antes = engolidos()['total']
    dia = j._dia_de_turno_da_pergunta(p)
    (aceito, ramo, testemunha), dados, fontes = observar(p, dia, hoje, agora)
    slot = dados['slot']
    colab = p.disputa.colaborador
    vinculadas_db = list(p.batidas_plantadas.order_by('pk'))
    vinculadas = [batida(b) for b in vinculadas_db]
    janelas = janelas_do_slot(dados, fontes, colab.pk)
    destino = fato_destino(p, dia, dados, fontes)
    d = p.chamado_destino
    tipo_marco, _ = j.MARCO_DA_PERGUNTA.get(p.motivo, (None, None))
    marco = j.entrada_de_marco(d, p.motivo, slot.tipo or tipo_marco)
    plantio_linha, hora_fonte, tipo_plantio_marco, divergiu = dados.get('plantio', (None,) * 4)
    atos = LogAuditoria.objects.filter(
        acao='retratar_pergunta_obsoleta', modelo='PerguntaDisputa', objeto_id=p.pk,
    ).order_by('pk').values_list('pk', 'acao', 'modelo', 'objeto_id', 'criado_em')
    trilha = [
        dict(id=pk, acao=acao, modelo=modelo, objeto_id=objeto, criado_em=local(ts))
        for pk, acao, modelo, objeto, ts in atos
    ]
    batidas_ramo = []
    if ramo in RAMOS_BATIDA:
        pks = [int(pk) for pk in str(testemunha).split(',')]
        por_pk = Batida.objects.in_bulk(pks)
        if set(pks) != set(por_pk):
            raise CommandError(f'ID {p.pk}: testemunha de batida ausente')
        batidas_ramo = [batida(por_pk[pk]) for pk in pks]
    lida = DecisaoPergunta.composta(p, agora=agora)
    pergunta = {
        'tipo_resposta': p.tipo_resposta, 'motivo': codigo(p.motivo, MOTIVOS_PUBLICOS),
        'instancia_marco': codigo(p.instancia_marco, ('inicio', 'fim', 'int_ida', 'int_volta', 'int_ida:2', 'int_volta:2')),
        'data_evento': p.data_evento, 'dia_do_turno': dia, 'celula_id': p.celula_id,
        'celula_dia': p.celula.data if p.celula else None,
        'celula_colaborador_id': p.celula.colaborador_id if p.celula else None,
        'respondida_em_no_corte': local(lida.respondida_em), 'materializada_em': local(p.materializada_em),
        'slot_motivo': slot.motivo, 'slot_tipo': slot.tipo, 'slot_ts_local': local(slot.ts),
        'slot_fonte': fontes['slot'], 'janelas': janelas,
        'plantio_linha': plantio_linha, 'hora_fonte': hhmm(hora_fonte),
        'tipo_pelo_marco': tipo_plantio_marco, 'tipo_divergiu': divergiu,
        'marco_destino': {'tipo': codigo(marco.get('tipo'), ('E', 'S')), 'hora': hhmm(marco.get('hora'))}
        if marco else None,
        'espelho_reconhece_marcos': dados['espelho'][1] is not None,
        'marcos_espelho': marcos_do_espelho(p, dados, vinculadas),
    }
    n, apuraveis_sha, apuraveis_estendidos_sha = hash_batidas_apuraveis(colab, cache)
    cel_dia = CelulaDia.objects.filter(colaborador_id=colab.pk, data=dia).first() if dia else None
    dna_sha = sha(p.celula.dna if p.celula else None)
    atos_pergunta = sorted(
        (a.pk, a.ato, a.ato_em, a.ato_texto, a.respondida_original_em,
         a.validada_original_em, a.resposta_mantem_validacao)
        for a in p.decisoes.all()
    )
    insumos_sha = sha({
        'apuraveis_estendidos': apuraveis_estendidos_sha, 'celulas': [foto_celula(c) for c in (p.celula, cel_dia)],
        'pergunta': (p.pk, p.colaborador_id, colab.pk, p.disputa_id, p.celula_id, p.motivo,
                     p.instancia_marco, p.data_evento, p.conversa, p.tipo_resposta,
                     p.resposta_colab, p.respondida_em, p.validada_em, p.materializada_em,
                     p.via_resolucao, p.disputa.contexto),
        'decisoes': atos_pergunta, 'trilha': trilha,
        'vinculadas': [(b.pk, b.colaborador_id, b.pergunta_origem_id, b.tipo, b.timestamp,
                       b.retratada_em) for b in vinculadas_db],
        'destino': (d.pk, d.colaborador_id, d.celula_id, d.modulo_origem, d.categoria,
                    d.subcategoria, d.status_local, d.via_encerramento, d.resolvido_em,
                    d.contexto_json, foto_celula(d.celula)) if d else None,
    })
    pergunta['engolidos'

[truncado em 20000 de 33786 caracteres]

## 05/12 01:31 · sessao 5b67ae53f467 · UI-RESCISAO · construtor · origem=Code

Apliquei a cura c1e na cópia. As três ausências da fixture agora registram `self.ator`, e a ausência sem decisão usa `aguardando_decisao`. Declarei a tela **Folha → Rescisão → posição do colaborador**, que exibe **“Fonte do resumo:”**, e publiquei `rescisao.py::posicao` em `B2_menos_B1`, no `CLASSIFICAR` do selo do turno. [Fixture](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/tests/test_rescisao.py:99) · [Leitores](/home/ronald/wt-codex-ui-rescisao-001531/app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42) · [Turno](/home/ronald/wt-codex-ui-rescisao-001531/app/core/tests/test_medida_turno_do_par.py:420) [nao verificado]

Antes da cura, os dois censos produziram **39 testes, 2 falhas**. Depois, passaram **3 testes de leitores, 36 de turno e 15 casos do selo do diagrama**, com adaptadores em memória. [Execuções](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:11) · [REDs](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:35) [nao verificado]

O `MUT_SEM_INFORMATIVO` substituiu em memória o iterador de `posicao['informativo']` por `()`. A sonda passou com o código original e falhou com o mutante por falta de **“Furo no espelho”**. A execução pelo GET do Django está [nao verificado]. [Prova do mutante](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:38) [nao verificado]

**MAPA a regenerar pela sessao.** A falta de Django bloqueou a regeneração do par e a execução da matriz de rescisão. [Relato](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) · [Mensagem de commit](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1e.txt:1) [nao verificado]

## 05/12 01:26 · sessao c2c6bd0cbda4 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: conferir as provas materiais por ID e reconciliar o histórico de 38431 | onde: plano_c12_r.md:179  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-099, L-092, L-126, L-130 e L-113 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:155`) e L-123 (`app/docs/PLANO-PADROES.md:61`).

**Veredito para o opus final: não.** O cruzamento fecha em **271 de 271 IDs**. O diff c10 fornecido contém **270 trocas de veredito**, todas reproduzidas nas fotos. **0 de 270** têm dono comprovado. No universo das fotos, a contagem por dono fecha em `obra=0`, `base=0`, `dado=0`, `[nao verificado]=271`. `obra.tsv:2–272`, `base.tsv:2–272`, `diff_passivo_limpo.txt:5–1050`, `plano_c12_r.md:179–189`

| Base → obra nas fotos | `igual` | `inverte` | `ausente` | Total |
|---|---:|---:|---:|---:|
| `nao → sim` | 154 | 0 | 0 | 154 |
| `sim → nao` | 116 | 0 | 1 | 117 |
| **Total** | **270** | **0** | **1** | **271** |

Contagem pelos vereditos dos anexos, pareados por ID. A previsão do plano era de 153 ganhos e 118 perdas no c10. O trecho fornecido registra **154 ganhos, 116 perdas e 1 par `sim → sim`**. O ID **27394** é um dos ganhos e tem os dois lados em hunks diferentes. `obra.tsv:2–272`, `base.tsv:2–272`, `diff_passivo_limpo.txt:5–1050`, `diff_passivo_limpo.txt:482–488`, `plano_c12_r.md:12`

- **38431** fica `ausente` na coluna de direção porque o c10 registra `sim → sim`. As fotos registram `sim → nao`, de `slot_vinculada` com testemunha `119701` na base para `sem_lastro` na obra. A causa da diferença histórica fica **[nao verificado]**. `diff_passivo_limpo.txt:723–726`, `base.tsv:186`, `obra.tsv:186`, `plano_c12_r.md:179`
- **Prova de dono.** Nos 154 ganhos reproduzidos, os ramos da obra apontam 124 destinos encerrados, 26 lâmpadas do espelho, 3 slots com vinculada e 1 slot. Nas 116 perdas reproduzidas, a base aponta 85 slots com vinculada, 30 slots e 1 `plantio_sem_slot_existencia` (4518). Os TSVs localizam as testemunhas por PK. A confirmação material da janela e do destino, do tipo, minuto e marco das batidas, e da igualdade dos insumos fica **[nao verificado]**. `obra.tsv:2–272`, `base.tsv:2–272`, `base.tsv:9`, `plano_c12_r.md:181–189`
- **Pouso pela L-099.** Há **0 IDs com `dono=obra` comprovado e 0 contradições confirmadas**. O bloqueio é o fechamento da atribuição por ID. A cópia traz o juiz booleano, incluindo a aceitação por existência no ramo legado. O `arquivo:linha` executado na obra `a88d2e46d` por ID fica **[nao verificado]**. `app/docs/LEIS.md:122`, `plano_c12_r.md:181–189`, `app/chamados/juizes.py:720`, `app/chamados/juizes.py:810–821`

A tabela segue a ordem dos TSVs. Contando o cabeçalho como linha 1, cada linha da tabela tem o mesmo número nos dois anexos. A direção usa `<` como base e `>` como obra no diff c10. `obra.tsv:1–272`, `base.tsv:1–272`, `diff_passivo_limpo.txt:5–1050`, `plano_c12_r.md:9`

```text
id	valor_obra	valor_base	direcao_c10	dono
2667	sim	nao	igual	[nao verificado]
2750	nao	sim	igual	[nao verificado]
2900	nao	sim	igual	[nao verificado]
3499	sim	nao	igual	[nao verificado]
3828	sim	nao	igual	[nao verificado]
3964	sim	nao	igual	[nao verificado]
4064	sim	nao	igual	[nao verificado]
4518	nao	sim	igual	[nao verificado]
4618	nao	sim	igual	[nao verificado]
4634	nao	sim	igual	[nao verificado]
4635	nao	sim	igual	[nao verificado]
4637	nao	sim	igual	[nao verificado]
4755	nao	sim	igual	[nao verificado]
4898	nao	sim	igual	[nao verificado]
4939	sim	nao	igual	[nao verificado]
4995	nao	sim	igual	[nao verificado]
6034	nao	sim	igual	[nao verificado]
6258	nao	sim	igual	[nao verificado]
6369	sim	nao	igual	[nao verificado]
6373	sim	nao	igual	[nao verificado]
7009	sim	nao	igual	[nao verificado]
7747	nao	sim	igual	[nao verificado]
8746	nao	sim	igual	[nao verificado]
8973	sim	nao	igual	[nao verificado]
9310	sim	nao	igual	[nao verificado]
9716	sim	nao	igual	[nao verificado]
9886	sim	nao	igual	[nao verificado]
10208	sim	nao	igual	[nao verificado]
10995	nao	sim	igual	[nao verificado]
11067	sim	nao	igual	[nao verificado]
11263	nao	sim	igual	[nao verificado]
11732	sim	nao	igual	[nao verificado]
11770	sim	nao	igual	[nao verificado]
11983	sim	nao	igual	[nao verificado]
11988	sim	nao	igual	[nao verificado]
12007	sim	nao	igual	[nao verificado]
12013	sim	nao	igual	[nao verificado]
12037	sim	nao	igual	[nao verificado]
12043	sim	nao	igual	[nao verificado]
12051	sim	nao	igual	[nao verificado]
12054	sim	nao	igual	[nao verificado]
12067	sim	nao	igual	[nao verificado]
12081	sim	nao	igual	[nao verificado]
12088	sim	nao	igual	[nao verificado]
12092	sim	nao	igual	[nao verificado]
12300	sim	nao	igual	[nao verificado]
12426	sim	nao	igual	[nao verificado]
12465	sim	nao	igual	[nao verificado]
12608	sim	nao	igual	[nao verificado]
13029	sim	nao	igual	[nao verificado]
13036	sim	nao	igual	[nao verificado]
13040	sim	nao	igual	[nao verificado]
13044	sim	nao	igual	[nao verificado]
13048	sim	nao	igual	[nao verificado]
13295	sim	nao	igual	[nao verificado]
13319	sim	nao	igual	[nao verificado]
14548	sim	nao	igual	[nao verificado]
14756	sim	nao	igual	[nao verificado]
14897	sim	nao	igual	[nao verificado]
14901	sim	nao	igual	[nao verificado]
15233	sim	nao	igual	[nao verificado]
15450	nao	sim	igual	[nao verificado]
15542	nao	sim	igual	[nao verificado]
15557	sim	nao	igual	[nao verificado]
15675	nao	sim	igual	[nao verificado]
15711	sim	nao	igual	[nao verificado]
15722	sim	nao	igual	[nao verificado]
15857	nao	sim	igual	[nao verificado]
15890	nao	sim	igual	[nao verificado]
16037	sim	nao	igual	[nao verificado]
16190	sim	nao	igual	[nao verificado]
16411	sim	nao	igual	[nao verificado]
20805	nao	sim	igual	[nao verificado]
20841	sim	nao	igual	[nao verificado]
20843	sim	nao	igual	[nao verificado]
20846	sim	nao	igual	[nao verificado]
20849	sim	nao	igual	[nao verificado]
20850	sim	nao	igual	[nao verificado]
20860	sim	nao	igual	[nao verificado]
20866	nao	sim	igual	[nao verificado]
20872	nao	sim	igual	[nao verificado]
20875	nao	sim	igual	[nao verificado]
20878	nao	sim	igual	[nao verificado]
20883	sim	nao	igual	[nao verificado]
20934	nao	sim	igual	[nao verificado]
20991	nao	sim	igual	[nao verificado]
21041	nao	sim	igual	[nao verificado]
21093	sim	nao	igual	[nao verificado]
21122	nao	sim	igual	[nao verificado]
21274	sim	nao	igual	[nao verificado]
21300	nao	sim	igual	[nao verificado]
22026	nao	sim	igual	[nao verificado]
22269	sim	nao	igual	[nao verificado]
23356	nao	sim	igual	[nao verificado]
23359	sim	nao	igual	[nao verificado]
24950	sim	nao	igual	[nao verificado]
25140	sim	nao	igual	[nao verificado]
25441	sim	nao	igual	[nao verificado]
25844	sim	nao	igual	[nao verificado]
25863	sim	nao	igual	[nao verificado]
26103	sim	nao	igual	[nao verificado]
26574	sim	nao	igual	[nao verificado]
26738	sim	nao	igual	[nao verificado]
26842	nao	sim	igual	[nao verificado]
26882	sim	nao	igual	[nao verificado]
26883	nao	sim	igual	[nao verificado]
26931	nao	sim	igual	[nao verificado]
26932	nao	sim	igual	[nao verificado]
26940	sim	nao	igual	[nao verificado]
27080	nao	sim	igual	[nao verificado]
27105	nao	sim	igual	[nao verificado]
27222	nao	sim	igual	[nao verificado]
27224	nao	sim	igual	[nao verificado]
27249	sim	nao	igual	[nao verificado]
27250	nao	sim	igual	[nao verificado]
27252	nao	sim	igual	[nao verificado]
27329	nao	sim	igual	[nao verificado]
27348	nao	sim	igual	[nao verificado]
27381	nao	sim	igual	[nao verificado]
27390	nao	sim	igual	[nao verificado]
27393	sim	nao	igual	[nao verificado]
27394	sim	nao	igual	[nao verificado]
27395	sim	nao	igual	[nao verificado]
27396	sim	nao	igual	[nao verificado]
27397	sim	nao	igual	[nao verificado]
27398	sim	nao	igual	[nao verificado]
27399	nao	sim	igual	[nao verificado]
27460	nao	sim	igual	[nao verificado]
27471	sim	nao	igual	[nao verificado]
27567	sim	nao	igual	[nao verificado]
27569	sim	nao	igual	[nao verificado]
27675	nao	sim	igual	[nao verificado]
29252	nao	sim	igual	[nao verificado]
29373	sim	nao	igual	[nao verificado]
29928	sim	nao	igual	[nao verificado]
31177	nao	sim	igual	[nao verificado]
31178	nao	sim	igual	[nao verificado]
31353	sim	nao	igual	[nao verificado]
31418	nao	sim	igual	[nao verificado]
31464	sim	nao	igual	[nao verificado]
31833	nao	sim	igual	[nao verificado]
31938	sim	nao	igual	[nao verificado]
31942	sim	nao	igual	[nao verificado]
32340	sim	nao	igual	[nao verificado]
32652	sim	nao	igual	[nao verificado]
32684	nao	sim	igual	[nao verificado]
33509	sim	nao	igual	[nao verificado]
33585	sim	nao	igual	[nao verificado]
33586	sim	nao	igual	[nao verificado]
33654	sim	nao	igual	[nao verificado]
33727	sim	nao	igual	[nao verificado]
33772	sim	nao	igual	[nao verificado]
33818	sim	nao	igual	[nao verificado]
33819	sim	nao	igual	[nao verificado]
33930	sim	nao	igual	[nao verificado]
33931	sim	nao	igual	[nao verificado]
33956	sim	nao	igual	[nao verificado]
33978	sim	nao	igual	[nao verificado]
33979	sim	nao	igual	[nao verificado]
34040	sim	nao	igual	[nao verificado]
34191	sim	nao	igual	[nao verificado]
34504	nao	sim	igual	[nao verificado]
34578	nao	sim	igual	[nao verificado]
34672	sim	nao	igual	[nao verificado]
34807	nao	sim	igual	[nao verificado]
35281	nao	sim	igual	[nao verificado]
35300	sim	nao	igual	[nao verificado]
35529	sim	nao	igual	[nao verificado]
35844	nao	sim	igual	[nao verificado]
35960	nao	sim	igual	[nao verificado]
36073	sim	nao	igual	[nao verificado]
36075	sim	nao	igual	[nao verificado]
36147	nao	sim	igual	[nao verificado]
36389	nao	sim	igual	[nao verificado]
36412	sim	nao	igual	[nao verificado]
37232	sim	nao	igual	[nao verificado]
37233	sim	nao	igual	[nao verificado]
37383	sim	nao	igual	[nao verificado]
37384	sim	nao	igual	[nao verificado]
38129	nao	sim	igual	[nao verificado]
38151	sim	nao	igual	[nao verificado]
38161	sim	nao	igual	[nao verificado]
38291	nao	sim	igual	[nao verificado]
38430	nao	sim	igual	[nao verificado]
38431	nao	sim	ausente	[nao verificado]
38829	nao	sim	igual	[nao verificado]
38875	sim	nao	igual	[nao verificado]
38967	sim	nao	igual	[nao verificado]
39009	nao	sim	igual	[nao verificado]
39571	nao	sim	igual	[nao verificado]
39772	nao	sim	igual	[nao verificado]
40000	sim	nao	igual	[nao verificado]
40151	nao	sim	igual	[nao verificado]
40199	sim	nao	igual	[nao verificado]
40200	sim	nao	igual	[nao verificado]
40233	nao	sim	igual	[nao verificado]
40435	nao	sim	igual	[nao verificado]
40726	sim	nao	igual	[nao verificado]
41013	sim	nao	igual	[nao verificado]
41355	nao	sim	igual	[nao verificado]
42486	sim	nao	igual	[nao verificado]
42487	nao	sim	igual	[nao verificado]
42502	sim	nao	igual	[nao verificado]
42634	nao	sim	igual	[nao verificado]
42772	nao	sim	igual	[nao verificado]
43443	sim	nao	igual	[nao verificado]
43581	nao	sim	igual	[nao verificado]
43630	sim	nao	igual	[nao verificado]
43843	sim	nao	igual	[nao verificado]
43879	sim	nao	igual	[nao verificado]
43880	sim	nao	igual	[nao verificado]
44046	sim	nao	igual	[nao verificado]
44366	nao	sim	igual	[nao verificado]
44430	nao	sim	igual	[nao verificado]
44662	nao	sim	igual	[nao verificado]
44757	sim	nao	igual	[nao verificado]
44758	sim	nao	igual	[nao verificado]
45046	sim	nao	igual	[nao verificado]
45200	nao	sim	igual	[nao verificado]
45221	sim	nao	igual	[nao verificado]
45222	sim	nao	igual	[nao verificado]
45225	nao	sim	igual	[nao verificado]
45601	sim	nao	igual	[nao verificado]
45738	nao	sim	igual	[nao verificado]
45819	sim	nao	igual	[nao verificado]
45884	sim	nao	igual	[nao verificado]
45885	sim	nao	igual	[nao verificado]
45991	sim	nao	igual	[nao verificado]
45999	nao	sim	igual	[nao verificado]
46025	nao	sim	igual	[nao verificado]
46434	sim	nao	igual	[nao verificado]
46435	nao	sim	igual	[nao verificado]
46753	sim	nao	igual	[nao verificado]
47144	nao	sim	igual	[nao verificado]
48752	nao	sim	igual	[nao verificado]
49126	sim	nao	igual	[nao verificado]
50079	nao	sim	igual	[nao verificado]
50080	nao	sim	igual	[nao verificado]
50663	nao	sim	igual	[nao verificado]
50756	nao	sim	igual	[nao verificado]
50801	sim	nao	igual	[nao verificado]
51086	sim	nao	igual	[nao verificado]
51892	nao	sim	igual	[nao verificado]
52239	nao	sim	igual	[nao verificado]
53174	nao	sim	igual	[nao verificado]
53446	sim	nao	igual	[nao verificado]
53898	nao	sim	igual	[nao verificado]
54223	nao	sim	igual	[nao verificado]
54583	sim	nao	igual	[nao verificado]
54584	nao	sim	igual	[nao verificado]
54789	sim	nao	igual	[nao verificado]
54797	nao	sim	igual	[nao verificado]
57517	nao	sim	igual	[nao verificado]
57990	nao	sim	igual	[nao verificado]
58113	nao	sim	igual	[nao verificado]
58122	sim	nao	igual	[nao verificado]
58552	nao	sim	igual	[nao verificado]
58762	nao	sim	igual	[nao verificado]
59061	sim	nao	igual	[nao verificado]
59063	nao	sim	igual	[nao verificado]
59092	nao	sim	igual	[nao verificado]
59123	sim	nao	igual	[nao verificado]
59680	nao	sim	igual	[nao verificado]
60524	nao	sim	igual	[nao verificado]
60593	nao	sim	igual	[nao verificado]
60596	nao	sim	igual	[nao verificado]
60872	nao	sim	igual	[nao verificado]
61136	sim	nao	igual	[nao verificado]
61184	nao	sim	igual	[nao verificado]
62031	nao	sim	igual	[nao verificado]
63358	nao	sim	igual	[nao verificado]
```

## 05/12 01:24 · sessao 9a6d93d38908 · UI-RESCISAO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a fixture, declarar o leitor e o candidato de turno, regenerar o MAPA | onde: app/folha/tests/test_rescisao.py:99
leis lidas: L-099 (`app/docs/ESTRUTURAL.md:29`), L-110 (`app/docs/LEIS.md:136`), LEI-AKITA 1, 2, 5, 9, 10 e 13 (`CLAUDE.md:11`, `:14`, `:22`, `:31`, `:33`, `:39`), L9 (`app/docs/LEIS-UI.md:95`), AUSENCIA-COBRE (`app/ponto/turnos.py:2548`), LEI-DESLIGADO-NAO-TRAVA (`app/folha/export.py:1320`), O58 e O59 (`app/docs/BACKLOG.md:1503`, `:1504`)

## 1. Dono de cada queda

**Inteira: 5 da UI-RESCISAO, 15 do CRON-15 e 1 do instrumento de smoke Chromium.** O ERROR do GREEN repete o mesmo defeito de fixture da inteira. A classificação usa os tracebacks, o código da cópia e os censos estáticos reproduzidos em leitura. O diff integral `bdb99948b..695e933bb` ficou [nao verificado], pois a cópia está sem metadados Git e a base indicada não está disponível nela. `app/folha/tests/test_rescisao.py:99`, `app/core/tests/marca_cron15.py:32`, `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:112`, `app/core/tests/test_medida_turno_do_par.py:575`, `app/core/tests/test_selo_diagrama_do_codigo.py:46`, `:98`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`.

| Ocorrência | Dono e prova |
|---|---|
| Inteira ERROR — `test_posicao_le_os_fatos_atuais_sem_emitir` | **(a) UI-RESCISAO.** O `create()` da fixture c1d chega ao `INSERT` com `registrado_por_id=NULL`. `app/folha/tests/test_rescisao.py:1`, `:99`, `app/ponto/models.py:814`, `:921`. |
| GREEN ERROR — `test_posicao_le_os_fatos_atuais_sem_emitir` | **(a) UI-RESCISAO.** Mesmo `NotNullViolation`, no mesmo `create()`, antes do GET da posição. `GREEN_c1d.log:15`, `app/folha/tests/test_rescisao.py:99`, `:112`, `app/ponto/models.py:814`. |
| Inteira FAIL — `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | **(c) Instrumento de smoke Chromium/CDP da edição de ausência.** `Invalid InterceptionId.` chega em `medidas['motivo']` enquanto a sonda aguarda o GET. `app/core/tests/test_smoke_clique_ausencia_efeito.py:35`, `:161`, `:168`, `:176`, `app/core/tests/smoke_feriado_chromium.js:48`, `:58`. |
| Inteira FAIL — `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | **(a) UI-RESCISAO.** O censo inclui `folha/services/rescisao.py::posicao` em `B2_menos_B1` e a publicação `CLASSIFICAR` ficou sem a entrada. `app/folha/services/rescisao.py:68`, `:82`, `app/core/medida_turno_do_par.py:430`, `app/core/tests/test_medida_turno_do_par.py:420`, `:575`. |
| Inteira FAIL — `test_MORDE_o_censo_de_LEITORES_esta_declarado_e_nao_cresceu_calado` | **(a) UI-RESCISAO.** A diferença de conjuntos é o template da posição, ausente de `LEITORES`. `app/templates/folha/_rescisao_posicao.html:34`, `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42`, `:112`. |
| Inteira FAIL — `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | **(a) UI-RESCISAO.** O diagnóstico é `DIVERGE: docs/MAPA.md`. Os POSTs de busca e PDF entram no censo que alimenta o mapa. `app/core/tests/test_selo_diagrama_do_codigo.py:29`, `:46`, `app/folha/views_rescisao.py:37`, `:76`, `app/core/management/commands/gerar_diagrama.py:802`, `:842`, `:923`. |
| Inteira FAIL — `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | **(a) UI-RESCISAO.** A queda é na checagem **depois** da restauração do `.mmd`. O mesmo `MAPA.md` mantém o retorno em `1`. `app/core/tests/test_selo_diagrama_do_codigo.py:88`, `:93`, `:95`, `:98`, `app/core/management/commands/gerar_diagrama.py:923`. |

Os **15 ERRORs restantes** são **(b) CRON-15 vencida / `CronNaoCabe`**, um por linha abaixo. Todos constam de `MARCADOS`. A cópia traz `PRAZO=04/12/2026`. No dia 05/12 o decorador devolve o teste sem `expectedFailure`. Reproduzi em leitura a mesma recusa do traceback: `sombra.sh` tem `5188 s`, arredondados a 87 min. Com o vizinho às 05:25 e 2 min de tolerância, o início exigido é 03:56, antes do piso 04:05. A prorrogação até 12/12 e a obra `CRON-15-PRAZO-1212` são informadas no pedido. A aplicação do aval nesta cópia está [nao verificado]. `app/core/tests/marca_cron15.py:27`, `:32`, `:52`, `:57`, `:60`, `app/config/crons_duracao.json:78`, `app/config/crons.py:219`, `:266`, `:271`.

| ERROR da inteira | Entrada do traceback até a causa comum |
|---|---|
| `test_por_empresa_expande_universo` | `app/chamados/tests/test_contract_crons.py:59` → `linhas()` em `app/config/crons.py:1911` |
| `test_sem_duplicata` | `app/chamados/tests/test_contract_crons.py:51` → `linhas()` em `app/config/crons.py:1911` |
| `test_allowlist_nao_esta_podre` | `app/chamados/tests/test_contract_crons.py:109` → `_pares()` lê `sched` em `:94` |
| `test_ordem_dos_estagios_diarios` | `app/chamados/tests/test_contract_crons.py:104` → `_pares()` lê `sched` em `:94` |
| `test_placar_acusa_dependencia_quebrada` | `app/chamados/tests/test_contract_crons.py:405` → `esperados()` em `app/core/management/commands/pipeline_placar.py:45` |
| `test_sem_sobreposicao_no_bloco_diario` | `app/chamados/tests/test_contract_crons.py:349` lê `sched` diretamente |
| `test_MORDE_a_corrente_nao_viaja_INLINE_na_linha` | `app/chamados/tests/test_contract_crons.py:155` → `linhas()` em `app/config/crons.py:1911` |
| `test_MORDE_nenhuma_linha_renderizada_passa_do_TETO_do_cron` | `app/chamados/tests/test_contract_crons.py:140` → `linhas()` em `app/config/crons.py:1911` |
| `test_exit2_e_alarme_nao_erro` | `app/chamados/tests/test_contract_crons.py:201` → `placar()` → `esperados()` em `app/core/management/commands/pipeline_placar.py:112`, `:45` |
| `test_placar_acusa_nao_rodou_e_erro` | `app/chamados/tests/test_contract_crons.py:181` → `placar()` → `esperados()` em `app/core/management/commands/pipeline_placar.py:112`, `:45` |
| `test_toda_linha_renderizada_passa_pelo_envelope` | `app/chamados/tests/test_contract_crons.py:121` → `linhas()` em `app/config/crons.py:1911` |
| `test_o_derivado_respeita_o_PISO_do_dump` | Chamada direta em `app/chamados/tests/test_cron_longo_sai_da_medida.py:68` → `app/config/crons.py:271` |
| `test_o_derivado_termina_ANTES_do_vizinho_com_a_tolerancia` | Chamada direta em `app/chamados/tests/test_cron_longo_sai_da_medida.py:57` → `app/config/crons.py:271` |
| `test_MORDE_com_medida_ele_deriva_como_sempre` | Chamada direta em `app/chamados/tests/test_cron_longo_sai_da_medida.py:136` → `app/config/crons.py:271` |
| `test_horario_livre_e_nome_desconhecido_contam_sempre` | `app/core/tests/test_contract_crons_duracao_horario.py:54` lê `sched` diretamente |

Toda leitura indireta de `sched` acima passa pelo `__getitem__`, que executa a função da sombra e chega ao mesmo `raise`. `app/config/crons.py:94`, `:350`, `:271`.

## 2. Causa e cura mínima da posição

**Cura no teste.** Adicionar `registrado_por=self.ator` às **três** criações de `Ausencia`. A primeira aborta em `:99` e as duas seguintes também omitem a FK obrigatória. O ator já existe na fixture. Para representar a ausência ainda sem decisão, usar `status='aguardando_decisao'` na segunda criação. O literal `pendente` saiu das escolhas do modelo e é um problema da fixture distinto do `NOT NULL` observado. `app/folha/tests/test_rescisao.py:36`, `:99`, `:101`, `:103`, `app/ponto/models.py:693`, `:814`, `:921`.

**O teste diz a regra, sim.** Ele fixa o recorte até o desligamento, exige o saldo com o sinal do espelho, distingue ausência aprovada de ausência ainda sem decisão, mostra falta decidida e furo informativo, delega proporcionais ao Domínio e exige zero emissões na consulta. A queda ocorre na montagem dos fatos, antes de qualquer uma dessas verificações. A correção da fixture preserva as asserções e a obrigatoriedade da autoria em produção. `app/folha/tests/test_rescisao.py:80`, `:99`, `:107`, `:113`, `:126`, `app/ponto/turnos.py:2548`, `app/folha/export.py:169`, `:1339`, `app/ponto/models.py:814`.

## 3. Censo de leitores

Há **um** leitor adicional no censo reproduzido, `templates/folha/_rescisao_posicao.html`. É a posição no drawer **Folha → Rescisão**, que imprime **“Fonte do resumo:”** seguido do valor publicado, quando presente. O escritor fornece `folha`, `lavratura` ou `sem apuracao ainda` no ramo da competência completa. `app/templates/folha/index.html:14`, `app/folha/views_rescisao.py:46`, `app/templates/folha/_rescisao_posicao.html:34`, `app/relatorios/cartao_pela_celula.py:328`, `:347`, `:352`.

Acrescentar o caminho relativo a `app/` em `LEITORES`, manter a igualdade exata entre conjuntos e registrar no RELATO a tela e a palavra exibida. A lista passa de três para quatro arquivos. `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42`, `:71`, `:87`, `:112`.

## 4. Os dois MORDE do diagrama

**Regenerar o par na wt. O arquivo que o traceback demonstrou divergente é `app/docs/MAPA.md`.** O gerador compara ambos separadamente. O primeiro MORDE usa uma mensagem fixa que nomeia o `.mmd`. No segundo, a aresta temporária já foi removida quando a checagem final acusa o mapa. A busca e a emissão são reconhecidas pelo censo estático por aceitarem POST, e o mapa publica essa contagem. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `:85`, `:95`, `app/core/management/commands/gerar_diagrama.py:842`, `:923`, `app/core/portas_da_tela.py:55`, `:139`, `app/folha/views_rescisao.py:37`, `:76`.

No ambiente Django apontado para **`<wt>/app`**, executar `python manage.py gerar_diagrama` e depois `python manage.py gerar_diagrama --check`. O primeiro grava `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md` na wt. Entra no diff o que mudar. O atalho `python3 bin/gerar_diagrama.py` usa `docker exec saas_core`, portanto seu alvo depende de qual árvore o contêiner está servindo. `app/core/management/commands/gerar_diagrama.py:36`, `:858`, `:923`, `:931`, `:949`, `bin/gerar_diagrama.py:15`, `CLAUDE.md:33`.

## 5. Turno do par e smoke de ausência

- **Turno do par é da UI-RESCISAO.** A medição em memória confirmou uma única adição a `CLASSIFICAR['B2_menos_B1']`, `folha/services/rescisao.py::posicao`, imediatamente antes de `folha/views_retrato.py::_recorte_da_barra`. A expressão é `timezone.localtime(agora).date()`, usada para o teto civil da leitura. O próprio instrumento mantém candidatos B2 fora dos contadores estritos. `app/folha/services/rescisao.py:82`, `app/core/medida_turno_do_par.py:197`, `:224`, `:424`, `:430`, `app/core/tests/test_medida_turno_do_par.py:420`, `:575`.
- **Smoke é do instrumento Chromium/CDP da edição de ausência.** O POST de teste, o toast e a persistência passaram antes da chamada ao navegador. O erro de interceptação interrompeu a medição antes das asserções sobre efeito, chips e painel. O pedido CDP específico que perdeu o ID, a causa da perda e a intermitência estão [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:130`, `:138`, `:143`, `:161`, `:168`, `:177`, `app/core/tests/smoke_feriado_chromium.js:48`, `:58`, `:78`.

## 6. Conformidade com o item (2)

**No caminho de Rescisão da cópia, a v1 está sem TXT e sem porta nova de export de folha.** As rotas da Rescisão entregam drawer, busca, lista, posição, histórico e PDF. O TXT tem seu caminho próprio em `exportar/gerar/`. A posição lê a resposta de `sai_pela_rescisao` para indicar o módulo próprio do Domínio. A ausência de alterações fora desse caminho no diff integral está [nao verificado]. `app/folha/urls.py:8`, `:21`, `app/folha/services/rescisao.py:110`, `app/folha/export.py:54`.

**O drawer entrega a prévia e o saldo do recorte.** O botão padrão `PDF` abre o espelho informacional inline, com registro da emissão, e o histórico devolve os bytes já guardados. O resumo mostra HE e saldo de banco com sinal e rótulo de crédito ou débito. A consulta usa o início da janela da empresa e a data de desligamento. Se a data for hoje ou futura, a leitura indica o limite de ontem e a emissão é recusada. O valor demonstrável pelo código é o saldo do **período do espelho** até esse corte. Saldo histórico acumulado anterior à janela e valores de produção estão [nao verificado]. `app/templates/folha/_rescisao_posicao.html:12`, `:19`, `:23`, `:28`, `app/folha/views_rescisao.py:68`, `:80`, `:94`, `app/folha/services/rescisao.py:12`, `:81`, `app/relatorios/pdf_espelho.py:194`, `:238`, `:288`, `app/relatorios/cartao_pela_celula.py:37`.

**A migration e o modelo dão suporte à trilha do PDF da O58.** `0003` altera a tabela existente, permite `NULL` em `hash_sha256` preservando a unicidade dos hashes presentes, inclui o tipo `espelho_livre` e acrescenta `data_inicio`, `data_fim` e `arquivo_pdf`. Autor e instante já têm campos no registro. A migration é necessária para a implementação atual de emissão recuperável, pois tanto o avulso quanto a Rescisão gravam período e bytes com `hash_sha256=None`, e o histórico serve esses bytes. `app/relatorios/migrations/0001_initial.py:17`, `:21`, `app/relatorios/migrations/0003_registro_pdf_livre.py:7`, `:16`, `:27`, `app/relatorios/models.py:35`, `:41`, `:49`, `app/relatorios/services.py:101`, `app/relatorios/views.py:1165`, `app/folha/views_rescisao.py:85`, `:94`, `app/docs/BACKLOG.md:1503`.

## 7. Cura da c1e

1. **Completar a autoria das três ausências da fixture** e usar o estado vigente para a ausência ainda sem decisão. Preservar as asserções da posição. **RED:** `test_posicao_le_os_fatos_atuais_sem_emitir` no GREEN, VIZINHOS e inteira. O mesmo erro mascara a prova de `MUT_SEM_INFORMATIVO`, que deve voltar a acusar a falta de “Furo no espelho”. `app/folha/tests/test_rescisao.py:99`, `:121`, `app/ponto/models.py:705`, `:814`.
2. **Declarar `templates/folha/_rescisao_posicao.html` em `LEITORES`** e registrar “Fonte do resumo:” no RELATO. Preservar `assertEqual`. **RED:** `test_MORDE_o_censo_de_LEITORES_esta_declarado_e_nao_cresceu_calado`. `app/templates/folha/_rescisao_posicao.html:34`, `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42`, `:112`.
3. **Publicar `folha/services/rescisao.py::posicao` em `CLASSIFICAR['B2_menos_B1']`**, na ordem do censo. Preservar os critérios e os contadores estritos. **RED:** `test_a_classificar_publicado_sem_entrar_como_criterio_amplo`. `app/core/tests/test_medida_turno_do_par.py:352`, `:420`, `:575`, `app/core/medida_turno_do_par.py:424`, `:430`.
4. **Regenerar na wt com `python manage.py gerar_diagrama`**, conferir os dois artefatos com `--check` e rodar os dois MORDE na pista. **REDs:** `test_MORDE_o_mmd_commitado_bate_com_o_codigo` e `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo`. `app/core/management/commands/gerar_diagrama.py:923`, `:931`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `:85`.
5. **Revalidar o GREEN, os quatro mutantes, VIZINHOS e a inteira no hash da c1e.** Cobrar dos mutantes as provas de busca exata, precedência do estado, recusa do Card 4 e presença do informativo. A prorrogação da marca segue com o dono de CRON-15 e a interceptação com o dono do smoke. O resultado da c1e está [nao verificado]. `app/folha/tests/test_rescisao.py:47`, `:60`, `:121`, `:130`, `app/core/tests/marca_cron15.py:27`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `CLAUDE.md:159`.

## 05/12 01:18 · sessao 0d9d0fd656cb · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

RESUMO: vermelho 1 | proximo: Code rodar a inteira com as dependências instaladas e conferir o RED | onde: app/chamados/tests/test_e3_degrau_dono_e_porta.py:285  
leis lidas: LEI-AKITA 1, 2 e 5 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`), zonas invioláveis (`CLAUDE.md:118`), L-097, L-123, L-126, L-128 e L-130 (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:150`, `app/docs/LEIS.md:151`), L2 da UI (`app/docs/LEIS-UI.md:23`) e RED-CERTO (`app/docs/PROMPTS.md:3225`).

Os **15 blocos da triagem passaram**. A execução conjunta dos três módulos teve **98 de 99 testes aprovados**, com um `ERROR` de ambiente que já ocorria antes das alterações. `test_consulta_default_preserva_em_lote_e_agora_atual` importa `chamados.juizes`, que requer `django.utils`, indisponível no Python da cópia. O recorte LU3 e os módulos completos de Resolver e Feriado passaram em uma rodada separada de **35 testes**. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:285`, `app/chamados/juizes.py:8`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:760`, `app/ponto/tests/test_resolver_passa_na_frente.py:115`, `app/ponto/tests/test_feriado_l097_c11.py:103`.

### Curas

1. **Calendário.** No ponto indicado pela triagem em `app/chamados/tests/e3_lu3_apoio.py:93`, o dublê passou a expor `recortes_da_janela_por_dia` e `ponta_recortada` do módulo real. O ajuste segue Parallel Change / Expand-Contract. `app/chamados/tests/e3_lu3_apoio.py:12`, `app/chamados/tests/e3_lu3_apoio.py:94`, `app/docs/GLOSSARIO.md:19`.
2. **Aviso da folha.** Com `_medir_abertos` ativo, a captura registra `dia em aberto falhou` e a oferta sai como `None`. Na confirmação visual, a captura registra o aviso de geometria. O ensaio em memória confirmou que uma falha visual mantém a oferta `True` tanto após uma consulta bem-sucedida à folha quanto com os dias já fornecidos. A asserção original ficou intacta. `app/colaboradores/services/calendario.py:653`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:859`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:787`, `app/docs/GLOSSARIO.md:34`.
3. **Espelho.** No ponto indicado pela triagem em `app/ponto/tests/test_feriado_l097_c11.py:249`, o dublê passou a expor `recortes_da_janela_por_dia` real. A montagem em memória fornece o símbolo `timezone` para o import da função. As listas de períodos vazias dispensam conversão de horário. Passaram as asserções originais dos 240 minutos e das pontas publicadas. `app/ponto/tests/test_feriado_l097_c11.py:228`, `app/ponto/tests/test_feriado_l097_c11.py:246`, `app/ponto/tests/test_feriado_l097_c11.py:253`, `app/ponto/tests/test_feriado_l097_c11.py:283`, `app/ponto/tests/test_feriado_l097_c11.py:311`, `app/ponto/janela_he.py:209`.
4. **R3.** A cura coube no dublê indicado em `app/ponto/tests/test_resolver_passa_na_frente.py:168`. Ele fornece `ChamadoColaborador` e expõe `ENCERRADOS` do catálogo real, permitindo que a API importe a função real do fio. Os dias 18, 20 e 21 passaram no R3. A mesma correção também fez passar os dois testes C7 de histórico. `app/ponto/tests/test_resolver_passa_na_frente.py:168`, `app/ponto/tests/test_resolver_passa_na_frente.py:343`, `app/ponto/tests/test_resolver_passa_na_frente.py:362`, `app/ponto/tests/test_resolver_passa_na_frente.py:511`, `app/api/views.py:2521`, `app/chamados/services/fio.py:219`.

### Antes e depois por teste [nao verificado]

A coluna c5 registra a execução da cópia recebida, identificada no brief como `c296d1878`. A identidade Git do hash fica [nao verificado].

| Teste ou subteste | c5 | c6 | Asserção ou chamada | [nao verificado]
|---|---|---|---|
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=False`) | FAIL | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:765` |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=True`) | FAIL | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:765` |
| `test_RED_resolver_dia_recorta_devolucao_antes_de_reduzir` | FAIL | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:840` |
| `test_falha_capturada_da_folha_nao_vira_negativa_certa` | FAIL | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:787` |
| `test_nao_perguntado_intencional_preserva_o_juiz_da_oferta` | ERROR | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:846` |
| `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora` (`segundos=0`) | FAIL | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:803` |
| `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora` (`segundos=1`) | FAIL | PASS | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:803` |
| `test_c3_viva_com_resposta_segue_sem_oferta` | FAIL | PASS | `app/ponto/tests/test_resolver_passa_na_frente.py:394` |
| `test_c6_competencia_corrente_segue_sem_oferta` | FAIL | PASS | `app/ponto/tests/test_resolver_passa_na_frente.py:471` |
| `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve` | FAIL | PASS | `app/ponto/tests/test_resolver_passa_na_frente.py:501` |
| `test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao` | FAIL na oferta | PASS na oferta e no histórico dos três dias | `app/ponto/tests/test_resolver_passa_na_frente.py:509`, `app/ponto/tests/test_resolver_passa_na_frente.py:514` |
| `test_r4_competencia_corrente_sem_pergunta_segue_sem_oferta` | FAIL | PASS | `app/ponto/tests/test_resolver_passa_na_frente.py:520` |
| `test_RED_12x36_mantem_os_240_minutos_e_a_pendencia_com_ou_sem_recusa_revogada` (`False`) | ERROR | PASS | `app/ponto/tests/test_feriado_l097_c11.py:279`, `app/ponto/tests/test_feriado_l097_c11.py:289` |
| `test_RED_12x36_mantem_os_240_minutos_e_a_pendencia_com_ou_sem_recusa_revogada` (`True`) | ERROR | PASS | `app/ponto/tests/test_feriado_l097_c11.py:279`, `app/ponto/tests/test_feriado_l097_c11.py:289` |
| `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia` | ERROR | PASS | `app/ponto/tests/test_feriado_l097_c11.py:311` |

Com os recortes reais já expostos e o dublê do Resolver ainda na c5, os três subtestes de histórico do R3 chegaram ao `ImportError` de `ChamadoColaborador`. Na c5 inicial, `test_c7_historico_ate_o_fim_da_competencia_com_celula_admin` e `test_c7_historico_publica_o_estado_da_pergunta` também deram `ERROR` por esse import. Ambos passaram na c6. `app/ponto/tests/test_resolver_passa_na_frente.py:350`, `app/ponto/tests/test_resolver_passa_na_frente.py:368`, `app/ponto/tests/test_resolver_passa_na_frente.py:514`, `app/chamados/services/fio.py:219`.

### RED-CERTO e execução

- **Mutante `aviso_de_geometria_no_ramo_da_folha`.** Em memória, troquei somente `dia em aberto falhou` por `leitura da geometria do motor falhou` no ramo `_medir_abertos`. `test_falha_capturada_da_folha_nao_vira_negativa_certa` matou o mutante com `FAIL` na asserção do aviso, depois de confirmar `None` e `nao_sei`. A mesma asserção falhou antes da cura com o dublê de janela já corrigido e passou com a cura. `app/colaboradores/services/calendario.py:664`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:783`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:787`.
- Rodei `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest chamados.tests.test_e3_degrau_dono_e_porta ponto.tests.test_resolver_passa_na_frente ponto.tests.test_feriado_l097_c11`. O único erro restante foi o de `django.utils`, presente antes e depois. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:285`, `app/chamados/juizes.py:8`.
- **nao rodei** os 12 módulos `app/ponto/tests/test_ramo2b_*.py`. A checagem do interpretador mostrou `django.test` e `freezegun` indisponíveis. O resultado desses módulos fica [nao verificado]. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:23`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:25`, `app/requirements.txt:13`, `app/requirements.txt:43`.

A mensagem de commit está em [app/msg_c6.txt](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/msg_c6.txt:1). O aceite da inteira, do RED e do mutante cabe ao Code e ao opus verificador. `CLAUDE.md:159`, `CLAUDE.md:224`, `app/docs/PROMPTS.md:3225`.

## 05/12 01:16 · sessao 8c3ce2281e03 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: Code colher as duas fotos dos 271 IDs sob o mesmo corte | onde: app/chamados/management/commands/medir_passivo_slot_celula.py:193  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (`CLAUDE.md:14`, `:22`, `:29`, `:31`), L-099, L-092, L-126, L-130 e L-113 (`app/docs/LEIS.md:122`, `:125`, `:147`, `:151`, `:155`) e L-123 (`app/docs/PLANO-PADROES.md:61`).

## 1. Os 271 IDs

O Code grava `perguntas.txt` em `logs/sombra/` da raiz do `bin/sombra.sh` que executar a medida. Usando o runner de `/home/ronald/saas-hasner`, fica `/home/ronald/saas-hasner/logs/sombra/perguntas.txt` no host e `/sombra/perguntas.txt` nos dois contêineres. O comando abaixo parte do diretório que contém o `diff_passivo_limpo.txt`. `bin/sombra.sh:64`, `:81`, `:189`, `:190`; `app/chamados/management/commands/medir_passivo_slot_celula.py:52`

```sh
awk -F '\t' '/^[<>] / && $2 ~ /^[0-9]+$/ && $6 ~ /^(sim|nao)$/ { id=$2; if (substr($0,1,1)=="<") base[id]=$6; else obra[id]=$6 } END { for (id in base) if ((id in obra) && base[id] != obra[id]) print id }' diff_passivo_limpo.txt | sort -n > /home/ronald/saas-hasner/logs/sombra/perguntas.txt
```

A contagem esperada é **271 linhas, com 271 IDs únicos**, sendo **118 `sim → nao`** e **153 `nao → sim`** de base para obra. O pareamento é pelo ID, inclusive `27394`, que aparece em blocos diferentes. `27212` consta no relato e na fixture, mas está ausente do diff fornecido. O conjunto abaixo segue o diff. `diff_passivo_limpo.txt:1–1050`, `:482–488`; `app/chamados/tests/test_sentinela_volta5_sem_banco.py:183`

```text
2667 2750 2900 3499 3828 3964 4064 4518 4618 4634 4635 4637
4755 4898 4939 4995 6034 6258 6369 6373 7009 7747 8746 8973
9310 9716 9886 10208 10995 11067 11263 11732 11770 11983 11988 12007
12013 12037 12043 12051 12054 12067 12081 12088 12092 12300 12426 12465
12608 13029 13036 13040 13044 13048 13295 13319 14548 14756 14897 14901
15233 15450 15542 15557 15675 15711 15722 15857 15890 16037 16190 16411
20805 20841 20843 20846 20849 20850 20860 20866 20872 20875 20878 20883
20934 20991 21041 21093 21122 21274 21300 22026 22269 23356 23359 24950
25140 25441 25844 25863 26103 26574 26738 26842 26882 26883 26931 26932
26940 27080 27105 27222 27224 27249 27250 27252 27329 27348 27381 27390
27393 27394 27395 27396 27397 27398 27399 27460 27471 27567 27569 27675
29252 29373 29928 31177 31178 31353 31418 31464 31833 31938 31942 32340
32652 32684 33509 33585 33586 33654 33727 33772 33818 33819 33930 33931
33956 33978 33979 34040 34191 34504 34578 34672 34807 35281 35300 35529
35844 35960 36073 36075 36147 36389 36412 37232 37233 37383 37384 38129
38151 38161 38291 38430 38431 38829 38875 38967 39009 39571 39772 40000
40151 40199 40200 40233 40435 40726 41013 41355 42486 42487 42502 42634
42772 43443 43581 43630 43843 43879 43880 44046 44366 44430 44662 44757
44758 45046 45200 45221 45222 45225 45601 45738 45819 45884 45885 45991
45999 46025 46434 46435 46753 47144 48752 49126 50079 50080 50663 50756
50801 51086 51892 52239 53174 53446 53898 54223 54583 54584 54789 54797
57517 57990 58113 58122 58552 58762 59061 59063 59092 59123 59680 60524
60593 60596 60872 61136 61184 62031 63358
```

## 2. As duas sondas

**Obra primeiro.** Sem `--agora`, o comando lê `CURRENT_TIMESTAMP` do PostgreSQL e escreve `CURRENT_TIMESTAMP=<ISO 8601 com fuso>` no seu stderr. O runner junta stderr e stdout em `logs/resolver_f1_c12_obra.out`. A base recebe o valor após `=` como argumento textual de `--agora`. Nas duas fotos o comando calcula `hoje=timezone.localdate(agora)`, emite o corte usado e roda em `REPEATABLE READ, READ ONLY`. `app/chamados/management/commands/medir_passivo_slot_celula.py:68`, `:83`, `:93–105`, `:176–196`; `app/chamados/tests/test_medir_passivo_slot_celula.py:130–153`; `bin/sombra.sh:622–625`

**`logs/sombra/resolver_f1_c12_obra.py`**, com `SOMBRA_ARVORE=<árvore a88d2e46d>/app`. `app/chamados/management/commands/medir_passivo_slot_celula.py:83–105`, `:182–196`; `bin/sombra.sh:179–190`

```python
from django.core.management import call_command

call_command("medir_passivo_slot_celula", "--ids", "/sombra/perguntas.txt")
```

**`logs/sombra/resolver_f1_c12_base.py`**, com `SOMBRA_ARVORE=/home/ronald/sombra-base-resolver-c10/app`. O Code disponibiliza uma cópia literal do arquivo `app/chamados/management/commands/medir_passivo_slot_celula.py` **da c12** em `logs/sombra/resolver_f1_c12_medidor.py` no host. A base só tem `--c10` e seu juiz aceita `hoje` e `agora`, mas devolve apenas o booleano. A injeção em memória reaproveita o comando da c12 e observa o juiz real da base. Nos ramos em que ele só perguntou `.exists()`, o menor PK do queryset que respondeu `True` identifica uma testemunha da existência. `plantio_sem_slot_existencia` preserva o significado do ramo legado. [Comando da base](/home/ronald/sombra-base-resolver-c10/app/chamados/management/commands/medir_passivo_slot_celula.py:56), [juiz da base](/home/ronald/sombra-base-resolver-c10/app/chamados/juizes.py:720), [vínculo](/home/ronald/sombra-base-resolver-c10/app/chamados/juizes.py:255), [trilha](/home/ronald/sombra-base-resolver-c10/app/chamados/juizes.py:287), [retornos](/home/ronald/sombra-base-resolver-c10/app/chamados/juizes.py:810); `resolver_c10_passivo.py:7–10`; `app/chamados/management/commands/medir_ramo_slot_celula.py:52–93`

```python
import sys
from contextlib import ExitStack
from pathlib import Path
from unittest.mock import patch

import chamados.juizes as juizes
from django.core.management import call_command
from django.core.management.base import CommandError
from django.db.models import Q
from django.db.models.query import QuerySet

juiz_base = juizes._pergunta_materializada_de_fato
codigo_juiz = juiz_base.__code__
codigo_vinculo = juizes._plantio_na_hora_do_slot.__code__
codigo_trilha = juizes._retratada_com_trilha.__code__
codigo_exists = QuerySet.exists.__code__
origens_exists = {codigo_juiz, codigo_vinculo, codigo_trilha}

ramos_via = {
    750: "via_identidade_ou_sem_dia",
    752: "via_fora_da_janela",
    759: "via_lei_acusa",
    763: "via_lei_sem_acusacao_ou_indisponivel",
}
ramos_sem_lastro = {
    812: "veto_sem_lastro",
    853: "sem_lastro",
    870: "slot_sem_lastro",
    871: "slot_sem_lastro",
}


def menor_pk(queryset):
    pk = queryset.order_by("pk").values_list("pk", flat=True).first()
    if pk is None:
        raise CommandError("O exists() positivo ficou sem testemunha na foto da base.")
    return pk


def decisao_base(p, hoje=None, *, carga=None, agora=None):
    if carga is not None or p.materializada_em is None or p.tipo_resposta not in ("hora", "data_hora"):
        raise CommandError(f"ID {p.pk} fora do recorte da medida c10.")

    volta = {}
    consultas = {}

    def observar(frame, evento, retorno):
        if evento != "return":
            return
        if frame.f_code is codigo_juiz and frame.f_locals.get("p") is p:
            volta.update(
                linha=frame.f_lineno,
                destino=frame.f_locals.get("_dest"),
                destino_ok=frame.f_locals.get("_dest_ok"),
                prova=frame.f_locals.get("_prova"),
            )
        if frame.f_code is codigo_exists and retorno is True:
            pai = frame.f_back
            if pai.f_code in origens_exists and pai.f_locals.get("p") is p:
                consultas[pai.f_code] = frame.f_locals["self"]

    with ExitStack() as restaurar:
        restaurar.callback(sys.setprofile, sys.getprofile())
        sys.setprofile(observar)
        aceito = juiz_base(p, hoje=hoje, agora=agora)

    linha = volta["linha"]
    if linha in ramos_via:
        return aceito, ramos_via[linha], p.via_resolucao if aceito else None
    if linha == 819 and aceito:
        return True, "plantio_sem_slot_existencia", menor_pk(consultas[codigo_juiz])
    if linha == 821 and aceito:
        return True, "slot_vinculada", menor_pk(consultas[codigo_vinculo])
    if linha == 853 and aceito and volta["destino_ok"]:
        return True, "destino_encerrado", volta["destino"].pk
    if linha in ramos_sem_lastro:
        if not aceito:
            return False, ramos_sem_lastro[linha], None
        if codigo_trilha in consultas:
            return True, "retratacao_com_trilha", menor_pk(consultas[codigo_trilha])
        if linha in (870, 871) and volta["prova"] is not None:
            return True, "slot", volta["prova"].pk
    raise CommandError(f"Retorno da base não identificado para o ID {p.pk}, linha {linha}.")


if codigo_juiz.co_firstlineno != 720:
    raise CommandError("O mapa de retornos exige juizes.py da base da medida c10.")

fonte = Path("/sombra/resolver_f1_c12_medidor.py")
cortes = Path("/sombra/resolver_f1_c12_agora.txt").read_text(encoding="utf-8").splitlines()
if len(cortes) != 1 or not cortes[0]:
    raise CommandError("Esperado um único corte no stderr da foto da obra.")

injecoes = {"_decisao_materializacao_de_fato": decisao_base}
if not hasattr(juizes, "q_com_carimbo_de_materializacao"):
    injecoes["q_com_carimbo_de_materializacao"] = lambda: Q(materializada_em__isnull=False)

modulo = {"__name__": "resolver_f1_c12_medidor", "__file__": str(fonte)}
with patch.multiple(juizes, create=True, **injecoes):
    exec(compile(fonte.read_bytes(), str(fonte), "exec"), modulo)

call_command(
    modulo["Command"](),
    "--ids", "/sombra/perguntas.txt",
    "--agora", cortes[0],
)
```

O Code roda a sequência abaixo na raiz do runner, com os dois scripts e o medidor já em `logs/sombra/`. `ARVORE_C12` aponta para a árvore executável da obra, com `app/logs` e `app/media` disponíveis para os `tmpfs`. A trava externa cobre as duas chamadas e impede que um `--refazer` passe entre elas. O runner atual repõe a lavra da Sombra em cada `--rodar`, então a igualdade dos insumos relevantes precisa ser conferida. O timestamp comum fixa o relógio do juiz em duas transações distintas. `bin/sombra.sh:136–167`, `:179–190`, `:570`, `:615–625`; `bin/sombra_trava.sh:21–39`; `app/chamados/management/commands/medir_passivo_slot_celula.py:182–196`

```sh
(
  . bin/sombra_trava.sh
  trancar_sombra "RESOLVER-F1 c12 par de fotos" || exit 1
  SOMBRA_ARVORE="$ARVORE_C12/app" bin/sombra.sh --rodar resolver_f1_c12_obra.py resolver_f1_c12_obra || exit 1
  sed -n 's/^CURRENT_TIMESTAMP=//p' logs/resolver_f1_c12_obra.out > logs/sombra/resolver_f1_c12_agora.txt || exit 1
  SOMBRA_ARVORE=/home/ronald/sombra-base-resolver-c10/app bin/sombra.sh --rodar resolver_f1_c12_base.py resolver_f1_c12_base
)
```

De cada `logs/resolver_f1_c12_{obra,base}.out`, extrair o cabeçalho `id	veredito	ramo	testemunha` e as linhas TSV com ID numérico. Exigir **272 linhas por TSV com o cabeçalho**, o conjunto exato de `perguntas.txt` em cada lado e um único `CURRENT_TIMESTAMP=` idêntico em cada `.out`. A conferência das saídas é necessária porque o runner termina com um `echo` depois do pipeline. `app/chamados/management/commands/medir_passivo_slot_celula.py:90–105`, `:193–196`; `bin/sombra.sh:622–625`

## 3. Regra de atribuição L-099

Juntar os TSVs por `id` e conferir a **direção de cada linha** contra o diff c10. A sonda c10 chamava o juiz sem `agora` explícito. Se um par divergir do histórico, registrar os dois resultados e deixar a atribuição histórica daquele ID como **[nao verificado]** até explicar a diferença de corte, insumo ou código. `diff_passivo_limpo.txt:1–1050`; `app/chamados/management/commands/medir_passivo_slot_celula.py:100–118`; `app/docs/LEIS.md:122`

Para cada par reproduzido, conferir o ramo e a testemunha contra o fato cobrado. Em `slot` e `slot_vinculada`, conferir a batida, o tipo, a janela e o marco correspondente. Em `lampada_espelho`, conferir a vinculada viva pelo tipo e minuto civil de **cada** marco exigido. Em `destino_encerrado`, conferir destino e janela viva. Em `retratacao_com_trilha`, conferir o ato da própria pergunta e o carimbo exigido pela trilha. Quando o TSV só localizar a prova, a leitura complementar é da ata, do DNA, da batida ou do ato apontado. `app/chamados/juizes.py:240–286`, `:293–304`, `:831–863`, `:880–912`, `:1029–1078`; `app/chamados/management/commands/medir_ramo_slot_celula.py:190–224`

| Dono | Regra por ID |
|---|---|
| `obra` | **ESTRUTURA.** O ramo da obra introduz o comportamento decisivo. É regressão se a obra descarta uma prova válida aceita pela base ou aceita uma prova que não cobre o fato cobrado. Se a troca implementa um corte de regra documentado, registrar esse corte como mudança intencional da obra. `app/docs/LEIS.md:122`; `app/chamados/juizes.py:831–863`, `:880–912` |
| `base` | **ESTRUTURA.** O ramo legado já julgava incorretamente o mesmo fato, e a obra o corrige. Numa perda, isso inclui o `sim` legado por mera existência de vinculada quando ela não prova o marco cobrado. Num ganho, exige mostrar a prova válida reconhecida pela obra e o retorno legado que a deixou sem lastro. [Ramo legado da base](/home/ronald/sombra-base-resolver-c10/app/chamados/juizes.py:810); `app/chamados/juizes.py:839–863`, `:908–912`; `app/docs/LEIS.md:122` |
| `dado` | **CADASTRO** ou **BATIDA**. Exige evidência positiva de que o cadastro ou a batida é o insumo defeituoso e de que a regra está coerente com o insumo recebido. Um campo vazio no TSV indica falta de testemunha naquele retorno. Se a troca se reproduz com insumos idênticos, a diferença entre versões é estrutural, mesmo que haja também uma pendência de dado. `app/docs/LEIS.md:122`; `app/chamados/management/commands/medir_passivo_slot_celula.py:90–105`; `app/ponto/management/commands/e6_oraculo.py:53–75`, `:98–110` |

O valor da comparação para a L-099 é manter IDs, corte e insumos fixos enquanto cada árvore executa seu próprio juiz. O ramo explica a passagem que decidiu e a testemunha dá o registro para conferência. Quando a prova material ou a causa continuar indeterminada, o ID fica **[nao verificado]**. As fotos reais, a igualdade dos insumos da Sombra e a atribuição dos 271 IDs permanecem **[nao verificado]**. `CLAUDE.md:14`, `:29`; `app/docs/LEIS.md:122`; `app/chamados/management/commands/medir_passivo_slot_celula.py:93–105`; `logs/RESOLVER-F1/c12/r_wt.md:31`

## 05/12 01:13 · sessao 676f18dff7cd · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: vermelho 15 | proximo: alinhar os dublês de janela HE, restaurar o aviso de dia em aberto e retestar o R3 | onde: app/chamados/tests/e3_lu3_apoio.py:93  
leis lidas: LEI-AKITA 1–2 (`CLAUDE.md:11`, `CLAUDE.md:14`), L-097, L-123, L-128 e L-130 (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:150`, `app/docs/LEIS.md:151`) e L2 da UI (`app/docs/LEIS-UI.md:23`).

**Os 15 blocos do anexo são atribuíveis ao diff da obra frente à base.** A reprodução local em Python 3.12.3 deu os mesmos 11 FAIL e 4 ERROR em 12 métodos. Na cópia de `aa0fc4cf2`, passaram as asserções correspondentes aos 15 blocos. O R3 avançou além da asserção do anexo e deu outro erro no histórico. A comparação foi feita diretamente entre os arquivos das duas cópias, pois a cópia não tem metadados Git. O diff exato `4d9fbd6e1..c296d1878` e o commit que introduziu cada linha ficam **[nao verificado]**. O relatório segue na resposta em formato de `r.md`, sem gravação. `app/colaboradores/services/calendario.py:636`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:678`, `app/ponto/services/espelho.py:377`, `app/ponto/tests/test_resolver_passa_na_frente.py:507`, `app/ponto/tests/test_resolver_passa_na_frente.py:512`.

**Relógio.** Nenhum dos 15 blocos tem data de início de falha por relógio solto. LU3 usa o instante fixo de 10/11/2026 e o dublê faz `now()` e `localdate()` levantarem se forem chamados. A matriz usa `self.agora` inicializado em 18/11/2026, inclusive no `now()` da API. O feriado usa 20/11/2026 e passa `agora=fim` explicitamente. O `timezone.now()` real do calendário só é alcançado quando `agora` vem ausente. `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:29`, `app/chamados/tests/e3_lu3_apoio.py:41`, `app/ponto/tests/test_resolver_passa_na_frente.py:19`, `app/ponto/tests/test_resolver_passa_na_frente.py:117`, `app/ponto/tests/test_resolver_passa_na_frente.py:133`, `app/ponto/tests/test_resolver_passa_na_frente.py:384`, `app/ponto/tests/test_feriado_l097_c11.py:15`, `app/ponto/tests/test_feriado_l097_c11.py:267`, `app/colaboradores/services/calendario.py:230`.

### Causas e linhas de cura

- **Calendário.** O dublê compartilhado só publica `marcar_pontas_fora`. No caminho normal, a c5 tenta importar `recortes_da_janela_por_dia` antes de chamar `autoridade_do_periodo`. A captura existente emite o aviso de geometria. Depois, o import de `ponta_recortada` falha e a porta plural emite o aviso de oferta e devolve `None`. No caminho `NAO_PERGUNTADO`, o primeiro bloco é pulado e o segundo import aparece diretamente no traceback. A cura é em `app/chamados/tests/e3_lu3_apoio.py:93`, expondo as duas funções reais no dublê compartilhado. O padrão quebrado é **Parallel Change / Expand-Contract** na migração dos consumidores do módulo. `app/docs/GLOSSARIO.md:19`, `app/ponto/janela_he.py:203`, `app/ponto/janela_he.py:228`, `app/colaboradores/services/calendario.py:629`, `app/colaboradores/services/calendario.py:636`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:678`, `app/colaboradores/services/calendario.py:195`, `app/colaboradores/services/calendario.py:203`.
- **Aviso da folha.** Há dois efeitos no mesmo bloco. O import em `:636` impede que a exceção de folha injetada na autoridade seja alcançada. Mesmo com o dublê atualizado, permanece o FAIL, pois o diff trocou `dia em aberto falhou` por `leitura da geometria do motor falhou`. A cura é em `app/colaboradores/services/calendario.py:663`, emitindo `dia em aberto falhou` quando `_medir_abertos` estiver ativo e usando o aviso de geometria para a confirmação visual. Essa mudança passou em memória com a asserção original e a captura existente. O padrão é **TIPO-SOMA** na oferta: a falha da autoridade deve continuar representada por `None`, com o diagnóstico da consulta que falhou. `../aa0fc4cf200260e7084f2388e68a6d941b6b569a/app/colaboradores/services/calendario.py:667`, `app/chamados/tests/e3_lu3_apoio.py:73`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:783`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:787`, `app/colaboradores/services/calendario.py:665`, `app/docs/GLOSSARIO.md:34`.
- **Espelho.** O dublê oferece `marcar_pontas_fora` e `pontas_do_relato`. O novo import de `recortes_da_janela_por_dia` interrompe a montagem antes de o espelho ler as pontas publicadas. A cura é em `app/ponto/tests/test_feriado_l097_c11.py:249`, expondo a função real para o resultado em memória, que já traz as duas listas de períodos vazias. Os três blocos passaram em memória com esse ajuste, incluindo as asserções dos 240 minutos e das duas pontas publicadas. O padrão é **Parallel Change / Expand-Contract** no dublê, preservando a projeção do espelho pela autoridade. `app/docs/GLOSSARIO.md:19`, `app/docs/GLOSSARIO.md:25`, `app/ponto/services/espelho.py:377`, `app/ponto/services/espelho.py:385`, `app/ponto/services/espelho.py:717`, `app/ponto/tests/test_feriado_l097_c11.py:225`, `app/ponto/tests/test_feriado_l097_c11.py:285`, `app/ponto/tests/test_feriado_l097_c11.py:307`.

**R3 após a cura.** A base e a c5 com os ajustes em memória passam pela oferta em `:507` e chegam ao histórico em `:512`. Nos três dias simulados, 18, 20 e 21/11/2026, a API importa `fio`, que exige `ChamadoColaborador`, ausente no dublê de `chamados.models`. O ponto de cura desse erro preexistente é o dublê da matriz em `:168`. Isso explica por que o método inteiro ainda fica vermelho e não acrescenta um bloco ao anexo. `app/ponto/tests/test_resolver_passa_na_frente.py:168`, `app/ponto/tests/test_resolver_passa_na_frente.py:507`, `app/ponto/tests/test_resolver_passa_na_frente.py:512`, `app/api/views.py:2521`, `app/chamados/services/fio.py:219`.

**Contador do anexo = 15** — 7 de Chamados, 5 da matriz Resolver e 3 de Feriado, com os subtestes contados como blocos.

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_nao_perguntado_intencional_preserva_o_juiz_da_oferta` | Diff da obra, calendário. O `ImportError` de `ponta_recortada` escapa no caminho `NAO_PERGUNTADO`. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:846`, `app/colaboradores/services/calendario.py:678`, `app/chamados/tests/e3_lu3_apoio.py:93` |
| `test_RED_12x36_mantem_os_240_minutos_e_a_pendencia_com_ou_sem_recusa_revogada` (`False`) | Diff da obra, espelho. A asserção dos 240 minutos no motor passa e a montagem para no import. | `app/ponto/tests/test_feriado_l097_c11.py:279`, `app/ponto/tests/test_feriado_l097_c11.py:280`, `app/ponto/tests/test_feriado_l097_c11.py:249`, `app/ponto/services/espelho.py:377` |
| `test_RED_12x36_mantem_os_240_minutos_e_a_pendencia_com_ou_sem_recusa_revogada` (`True`) | Diff da obra, espelho. Com recusa revogada, a montagem para no mesmo import antes da asserção do retrato. | `app/ponto/tests/test_feriado_l097_c11.py:275`, `app/ponto/tests/test_feriado_l097_c11.py:280`, `app/ponto/tests/test_feriado_l097_c11.py:285`, `app/ponto/services/espelho.py:377` |
| `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia` | Diff da obra, espelho. O import falha antes da leitura das duas pontas publicadas. | `app/ponto/tests/test_feriado_l097_c11.py:249`, `app/ponto/tests/test_feriado_l097_c11.py:304`, `app/ponto/tests/test_feriado_l097_c11.py:307`, `app/ponto/services/espelho.py:377` |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=False`) | Diff da obra, calendário. A porta entrega oferta `None` e a tarefa publica `('nao_sei', None, None)`. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:765`, `app/colaboradores/services/calendario.py:678`, `app/colaboradores/services/calendario.py:203`, `app/chamados/services/tarefa_do_dia.py:799`, `app/chamados/services/tarefa_do_dia.py:840` |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=True`) | Diff da obra, calendário. Com turno aberto, a mesma falha de import deixa a oferta em `None` e a tarefa sem rota. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:763`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:765`, `app/colaboradores/services/calendario.py:678`, `app/colaboradores/services/calendario.py:203`, `app/chamados/services/tarefa_do_dia.py:840` |
| `test_RED_resolver_dia_recorta_devolucao_antes_de_reduzir` | Diff da obra, calendário. Três consultas produzem dois avisos cada e a asserção de zero avisos falha antes da comparação temporal. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:839`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:840`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:202` |
| `test_falha_capturada_da_folha_nao_vira_negativa_certa` | Diff da obra, aviso da folha. As asserções de `None` e `nao_sei` passam. Falha a asserção que procura `dia em aberto falhou`. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:783`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:787`, `app/colaboradores/services/calendario.py:636`, `app/colaboradores/services/calendario.py:663` |
| `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora` (`segundos=0`) | Diff da obra, calendário. A captura devolve `None` onde a resposta no instante exige `False`. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:803`, `app/colaboradores/services/calendario.py:678`, `app/colaboradores/services/calendario.py:203` |
| `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora` (`segundos=1`) | Diff da obra, calendário. A captura devolve `None` onde a resposta futura exige `True`. | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:803`, `app/colaboradores/services/calendario.py:678`, `app/colaboradores/services/calendario.py:203` |
| `test_c3_viva_com_resposta_segue_sem_oferta` | Diff da obra, calendário. Os dois avisos derrubam `_oferta` antes de o teste receber `False`. | `app/ponto/tests/test_resolver_passa_na_frente.py:385`, `app/ponto/tests/test_resolver_passa_na_frente.py:392`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:202` |
| `test_c6_competencia_corrente_segue_sem_oferta` | Diff da obra, calendário. O rastreio local confirma os dois `ImportError` antes da asserção de oferta. | `app/ponto/tests/test_resolver_passa_na_frente.py:385`, `app/ponto/tests/test_resolver_passa_na_frente.py:469`, `app/colaboradores/services/calendario.py:636`, `app/colaboradores/services/calendario.py:678` |
| `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve` | Diff da obra, calendário. Os dois avisos impedem a asserção de oferta `True` e o teste para antes do POST. | `app/ponto/tests/test_resolver_passa_na_frente.py:385`, `app/ponto/tests/test_resolver_passa_na_frente.py:499`, `app/ponto/tests/test_resolver_passa_na_frente.py:500`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:202` |
| `test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao` | Diff da obra, calendário, no bloco do anexo. Os dois avisos derrubam a asserção de oferta antes da chamada de histórico. | `app/ponto/tests/test_resolver_passa_na_frente.py:385`, `app/ponto/tests/test_resolver_passa_na_frente.py:507`, `app/ponto/tests/test_resolver_passa_na_frente.py:512`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:202` |
| `test_r4_competencia_corrente_sem_pergunta_segue_sem_oferta` | Diff da obra, calendário. Os dois avisos derrubam `_oferta` antes de o teste receber `False` ou conferir a lista de escritas. | `app/ponto/tests/test_resolver_passa_na_frente.py:385`, `app/ponto/tests/test_resolver_passa_na_frente.py:518`, `app/ponto/tests/test_resolver_passa_na_frente.py:519`, `app/colaboradores/services/calendario.py:663`, `app/colaboradores/services/calendario.py:202` |

## 05/12 01:10 · sessao 7e6b90e4de16 · SUITE-POR-IMPACTO · construtor · origem=Code

A c7 está na cópia, sem commit. O fluxo de `suite.sh` volta ao de `29e9f5cef`. O recibo registra os rótulos e as flags efetivas na pista e na VM, e classifica o rc 75 e o rc 2 de uso como pedidos sem execução. [bin/suite.sh:193](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:193) · [app/msg_c7.txt:1](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c7.txt:1)

Os **89 testes de impacto passaram** com dublês locais e nomes de artefatos adaptados. Na base, o caso `pre-opus --only core` gravou `inteira` nas duas rotas. O mutante que fixa `escopo=inteira` reproduziu o erro. Também falharam os mutantes que suprimem o recibo de uso, aceitam `Ran` com rc 75 e descartam o escopo legado sem medição. [app/r.md:12](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:12) [nao verificado]

Os dois selos são idênticos aos da base. A execução intacta exige criar `.git` e fazer commits nas fixtures, operações vedadas nesta volta. **Selos verdes, inteira verde e primeiro efeito em volta real [nao verificado].** [app/r.md:16](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:16) [nao verificado]

## 05/12 01:10 · sessao 443e63b9a5cc · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Implementei a cura c8 na cópia. O cartório chama `relavrar_cobranca_da_folga` antes de montar a entrada de `pode_executar_csf`. Quando o juiz autoriza, `_retratar` fecha a cobrança com o motivo da lavra. [cartorio.py:1629](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/services/cartorio.py:1629)

- **Escritores antes e depois.** `lavrar_cobranca_da_folga` escreve `ata['lavra_csf']`. `_gravar_estado` escreve `status_local` pela cadeia `_retratar` → `reconciliar`. O novo chamador é o rejulgamento síncrono. O censo inclui o consumidor do evento, o comando `supra_juiz` e a preservação da chave na ata. [Censo em r.md:8](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:8)
- **Idempotência.** Se o cartório fechou a cobrança, o consumidor a exclui pelo filtro de vivos. Se ela segue viva, ele pode chamar a relavra de novo. Para o mesmo chamado e carimbo, a porta retorna antes de gravar, emitir evento ou auditar. O ensaio observou duas chamadas à relavra, uma à gravação e uma à auditoria. Concorrência entre transações [nao verificado]. [reconciliador.py:1626](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/chamados/reconciliador.py:1626), [celula.py:1042](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/portas/celula.py:1042), [teste:429](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/tests/test_e4b_c5_sem_banco.py:429) [nao verificado]
- **RED e mutante em memória.** Com o cartório do HEAD, o teste falhou por `'aberto' != 'resolvido'`. Com a cura, passou. Substituir somente a chamada nova por `pass` reproduziu a mesma falha, com zero erros. A folga sem cobrança preservou a ata e o contador de fecho. A cobrança com `marcos_faltantes` continuou pelo caminho de marco. [r.md:18](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:18) [nao verificado]

O recorte em memória passou **86 testes**. As tentativas Django de `ponto` e `colaboradores` pararam na importação de `django.core.management`. A triagem fornecida registra o `aberto` no teste existente da porta 2ato. Sua execução no HEAD, na cura e no mutante, a suíte inteira e o `APROVA` do opus para o B3 ficam [nao verificado]. [Comandos e resultados em r.md:20](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:20), [manage.py:11](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/manage.py:11) [nao verificado]

Diff na cópia, sem commit. [msg_c8.txt:1](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/msg_c8.txt:1), [r.md:1](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:1) [nao verificado]

## 05/12 01:09 · sessao 1e066e8b88fc · RESOLVER-F1 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code executar a suíte PostgreSQL e colher as duas fotos por ID | onde: app/chamados/tests/test_medir_passivo_slot_celula.py:108  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (CLAUDE.md:14, :22, :29, :31), L-099, L-092, L-126, L-130 e L-113 (app/docs/LEIS.md:122, :125, :147, :151, :155), L-123 (app/docs/PLANO-PADROES.md:61).

O juiz booleano agora projeta uma única derivação `(veredito, ramo, testemunha)`. `destino_encerrado` devolve o PK do chamado e `retratacao_com_trilha` devolve o PK do ato. A opção `--ids perguntas.txt` lê um ID por linha e emite o TSV por ID crescente. A primeira foto registra o `CURRENT_TIMESTAMP` em stderr para reaproveitamento com `--agora`. [Juiz](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:733) · [Comando](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_passivo_slot_celula.py:93)

- **RED-CERTO.** Na base, `Ran 1 test` / `FAILED (failures=1)` porque os dois casos devolveram `True` onde o selo exige ramo e PK distintos. Na cópia, `Ran 1 test` / `OK`. [Selo](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_resolver_f1_c12_sem_banco.py:35)
- **Mutante.** Troquei em memória `retratacao_com_trilha` por `destino_encerrado`, preservando `True` e `ato.pk`. O selo falhou na segunda tupla. `Ran 1 test` / `FAILED (failures=1)`. [Retorno mutado](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:742)
- **Testes preexistentes.** O comando `unittest` registrado no relato deu `Ran 70 tests` / `OK`. A rodada adicional de E3 reproduziu, na base e na cópia, dois erros de importação de `django.utils`. [Comando da bateria](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:17) · [Erros reproduzidos](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:26) [nao verificado]

**Pendências.** A captura real de SQL e a suíte Django ficam [nao verificado]. A execução local parou no import de `django.core`. A atribuição L-099 dos 271 IDs fica [nao verificado], à espera das duas fotos com o mesmo corte. [Teste de captura](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_medir_passivo_slot_celula.py:108) · [Pendências](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:28) [nao verificado]

Entregues [msg_c12.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c12.txt:3) com `juizes novos=0` e `padrao=fonte unica`, e [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1) com as evidências para o Code e o opus.

## 05/12 01:01 · sessao 307205bff4f0 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

**Vermelho no B6.** Retirei a CRON-15 dos 15 casos e removi `render_mantendo_sombra_do_host`, que o COMPLEMENTO-2111-0305 vinculava ao prazo da marca. `check` e `install` passaram a usar o mesmo render. A documentação registra a sombra às **00:13** com `--dump-agora` e o noturno às **04:53**. O selo da virada passou com **10.074 s**. [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:4) [nao verificado]

As seis colisões aparecem desde `7f275efd2`, de **04/11/2026**, quando mudaram quatro durações do JSON. A marca as escondia. No pai da virada, com os 4.620 s fabricados pelo teste antigo, o render passou e o B6 acusou as mesmas seis. A alegação de causa única era falsa para o conjunto dos 15. [Histórico e reprodução](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:11)

| Colisão apontada pelo B6 | Menor mudança para zerar o par isolado | Origem |
| --- | --- | --- |
| `calcular_scores` 03:25–03:31 × reload 03:30 | Reload → **03:31** | `app/config/crons.py:420`, `app/config/crons.py:345` |
| Auditor 07:18–07:25 × `vigia_b5_ausencia` 07:22 | Vigia → **07:25** | `app/config/crons.py:561`, `app/config/crons.py:685` |
| Auditor 07:18–07:25 × `negou_fogo_diario.sh` 07:23 | Negou-fogo → **07:25** | `app/config/crons.py:561`, `app/config/crons.py:729` |
| Auditor 07:18–07:25 × `sentinela_diario.sh` 07:24 | Sentinela → **07:25** | `app/config/crons.py:561`, `app/config/crons.py:712` |
| `vigia_plantio_overnight` 07:28–07:30 × último supra encerrado 07:29 | Plantio → **07:27** | `app/config/crons.py:670`, `app/config/crons.py:624` |
| Último supra corrente 07:37–07:39 × `censo_fase_12x36` 07:38 | Censo → **07:39** | `app/config/crons.py:628`, `app/config/crons.py:662` |

Validei os mínimos com a função real do B6, par a par. A sessão ainda precisa decidir a grade completa. Já há um tripwire às 07:25 e um disparo intermediário do supra às 07:27. [Limites da verificação](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:26)

**Veredito local.** A chamada Django com os seis módulos parou por falta de `django.core`. A execução com `unittest` e substitutos locais cobriu os cinco módulos restantes, com **52 passaram, 1 falhou (B6)** e dois casos de registro Django **[nao verificado]**. O Ruff 0.17.4 passou em todo `app/` com o `ruff.toml` da raia. A versão fixada 0.16.4 ficou **[nao verificado]**. [Resultados por módulo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:30) [nao verificado]

**RED-CERTO.** Os dois selos falharam na base, passaram com a cura e voltaram a falhar com seus mutantes. Um mutante recoloca `--crontab-do-host` no parser. O outro restaura apenas no `install` o pipe do crontab do host para `render --crontab-do-host -`. [Evidência dos mutantes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:45)

## 05/12 01:01 · sessao 34df99c10464 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: relavrar a cobrança da folga no próprio rejulgamento e rodar o RED da porta 2ato | onde: app/ponto/services/cartorio.py:1629  
leis lidas: LEI-AKITA 1, 5 e 7 (`CLAUDE.md:11`, `:22`, `:26`), L-020, L-061, L-099 e L-123 (`app/docs/LEIS.md:71`, `:95`, `:122`, `:144`), O168-JUIZ-CSF (`app/docs/CORTES.md:522`).

1. **O teste é anterior à c7.** O relato registra o mesmo método pelo nome no recorte `4150b482` de 31/10 e registra a c7 como `21d7012bd`. A cópia veio sem `.git`, então `git log` e `git diff` ficaram indisponíveis. Se a c7 editou um teste que já existia é [nao verificado]. `app/docs/RELATO.md:8006`, `app/docs/RELATO.md:586`.

2. **Quem deve fechar no segundo ato é o cartório, via `_retratar` após `pode_executar_csf`.** O `apply` corrige o vínculo, regenera a célula e passa os dias já julgados ao pós-vínculo. A regeneração grava `trabalha=False` e `regenerada_em`, enfileira o evento e chama `julgar_celula(..., forcar=True)` no ato. O pós-vínculo pula esse segundo julgamento. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:211`, `:231`, `:238`; `app/ponto/portas/celula.py:306`, `:328`, `:481`; `app/colaboradores/services/pos_vinculo.py:67`.

   No cartório, a folga tira o chamado da lista que sustenta o protesto. A guarda da cobrança legada reescrita também o tira do fecho por marco. O bloco CSF só copia `lavra_csf` da ata anterior. Sem essa entrada, o juiz lê o veredito geral da folga, sem `cobranca_indevida`, e retorna `CSF_LAVRA_SEM_COBRANCA_INDEVIDA` antes de chegar ao `_retratar`. Quem chama `relavrar_cobranca_da_folga` antes do juiz é o consumidor do evento. O teste relê o chamado assim que o `apply` retorna. `app/ponto/services/cartorio.py:1503`, `:1581`, `:1629`, `:2154`; `app/ponto/supra_juiz.py:560`, `:595`; `app/chamados/reconciliador.py:1633`; `app/colaboradores/tests/test_contract_porta_2ato.py:154`.

3. **É defeito da obra, de classe.** A lacuna alcança cobranças legadas sem `marcos_faltantes` em folgas reescritas que passam pelo fecho síncrono do cartório. O relógio do teste é solto, mas a segunda-feira fica de 8 a 14 dias no passado por construção, e a recusa por falta da lavra vem antes da guarda temporal. Os 15 `CronNaoCabe` são da marca CRON-15, cujo prazo terminou em 04/12. Alcance em produção e resultado de eventual consumo posterior do evento [nao verificado]. `app/ponto/services/cartorio.py:2154`, `app/ponto/supra_juiz.py:595`, `:609`, `app/colaboradores/tests/test_contract_porta_2ato.py:78`, `app/core/tests/marca_cron15.py:27`, `:60`.

4. **Cura na origem.** No próprio rejulgamento do cartório, chamar `relavrar_cobranca_da_folga` antes de montar a entrada de `pode_executar_csf` e fechar pela porta `_retratar`. O RED já é `test_MORDE_derruba_a_cobranca_viva_do_dia_que_virou_folga`, que encontrou `aberto` após o `apply`. `app/ponto/services/cartorio.py:1629`, `:2163`, `app/colaboradores/tests/test_contract_porta_2ato.py:158`.

## 05/12 00:59 · sessao 0436aff4cc48 · CRON-15-PRAZO-1212 · construtor · origem=Code

A marca CRON-15 agora vale até **12/12/2026 às 23:59** e vence em **13/12/2026 às 00:00**. Atualizei o `PRAZO`, o comentário e o trecho correspondente da docstring. A comparação existente usa a data local e `hoje <= PRAZO`, o que inclui o dia 12 inteiro. [marca_cron15.py:8](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:8) [constante:27](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:27) [comparação:57](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/marca_cron15.py:57)

- **RED e mutantes.** Com o relógio congelado, a base falhou às 23:59 de 12/12. A alteração passou nos dois horários. Repor `date(2026, 12, 4)` repetiu o RED. O selo existente já cobre a fronteira a partir de `M.PRAZO` e foi reaproveitado: trocar `<=` por `<` falhou na linha 76, e trocar o retorno por `True` falhou na linha 77. [r.md:6](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:6) [selo:73](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/core/tests/test_marca_cron15.py:73) [nao verificado]
- **Censo.** O comando `crons` consulta `no_prazo` e formata `PRAZO` para o aviso. Os dois selos leem a mesma constante. `bin/crons.sh` usa `<PRAZO>` no comentário. Fora de `app/docs`, o único `04/12` referente à marca aparece no comentário histórico da própria constante. O relatório também lista as referências textuais antigas a 13/11 e 14/11. [r.md:12](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:12)
- **Entrega.** Os dois módulos compilaram com `py_compile`, com a gravação de bytecode interceptada em memória. A suíte Django e a certificação pelo Code e pelo opus ficam pendentes [nao verificado]. A mensagem de commit e o relatório estão na cópia. [r.md:8](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/r.md:8) [msg_c1.txt:1](/home/ronald/wt-codex-cron-15-prazo-1212-004853/app/msg_c1.txt:1) [nao verificado]

## 05/12 00:57 · sessao 586a91390c0b · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: achado | proximo: isolar carga e recarga no Chromium e conferir JSON e DOM de Pautas | onde: app/core/tests/smoke_feriado_chromium.js:113
leis lidas: LEI-AKITA 1 e 5 (`CLAUDE.md:11`, `CLAUDE.md:22`), prova por arquivo:linha (`CLAUDE.md:148`), L-123 (`app/docs/LEIS.md:144`), TESTE-SEM-RELOGIO (`app/core/tests/test_selo_teste_sem_relogio.py:1`), `suite-e-pistas` (`.claude/skills/suite-e-pistas/SKILL.md:18`) e `cura-e-selos` (`.claude/skills/cura-e-selos/SKILL.md:16`).

| Smoke | Classe e prova | Cura na origem |
|---|---|---|
| `test_smoke_clique_pauta_lida` | **(c) Sonda sem rótulos no DOM, causa raiz [nao verificado].** `SEM-LINHA []` em `pra_mim` e `supervisao` significa que, aos 700 ms, a sonda encontrou zero `strong` com o título esperado. Ela retornou antes do clique. O teste já havia exigido HTTP 200, mas o dado fornecido não mostra o JSON nem o conteúdo da lista naquele instante. `app/pautas/tests/test_smoke_clique_pauta_lida.py:75`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:84`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:170`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:199`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:210`. | Na sonda, esperar a renderização da **aba solicitada** e registrar os IDs do JSON e o estado da lista para localizar onde a pauta A some. `app/pautas/tests/test_smoke_clique_pauta_lida.py:84`, `app/templates/core/_copiloto.html:344`, `app/templates/core/_copiloto.html:475`. |
| `ausencia_efeito` | **(b) Driver Chromium/CDP.** No E4C-F8, o prazo interno de 30 s venceu na carga, depois de o Django confirmar `204` e a falta aprovada. Na Catraca, o traceback fornecido mostra outro ponto de falha: o clique já havia registrado tipo `falta` e data fixa `2026-03-04`, e o driver devolveu `Invalid InterceptionId.` enquanto a sonda aguardava o GET pós-clique. O ID e a requisição que dispararam a rejeição ficam [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:72`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/smoke_feriado_chromium.js:51`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:113`. | No driver CDP, rastrear a carga inicial e corrigir o ciclo das interceptações na recarga, vinculando cada resposta à requisição e à sessão que ainda a detêm. `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`. |
| `feriado_vira_trabalho` | **(b) Driver Chromium/CDP.** Os mutantes receberam o diagnóstico de 30 s na etapa inicial antes da comparação de geometria. Em outro caso da OS6, o Chromium saiu com código `0` e o Node retornou `1`. A data do feriado é `20/11/2026` e a classe congela o relógio Python em `27/11/2026 13:00 UTC`. `app/core/tests/smoke_feriado_chromium.js:30`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:26`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:513`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`. | No driver compartilhado, medir separadamente conexão CDP, navegação e primeiro registro da sonda para corrigir a etapa que perde a medição ou encerra o processo. `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:100`, `app/core/tests/smoke_feriado_chromium.js:123`. |
| `tipo_ausencia` | **(b) Processo Chromium.** Nos dois casos da OS6, `--dump-dom` excedeu 120 s antes de o Python ler `SEM-POST` ou o POST de edição. A fixture cadastra um tipo por código, nome e efeito, e as views da lista e do painel o selecionam por cadastro, sem recorte temporal. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:104`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:114`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:143`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:152`, `app/ponto/views_tipos_ausencia.py:28`, `app/ponto/views_tipos_ausencia.py:44`. | Centralizar o lançamento `--dump-dom` no helper Chromium e diagnosticar ali onde o subprocesso para antes de devolver o DOM. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/core/tests/test_smoke_chromium.py:104`. |
| `retrato_folha_smoke_chromium` | **(b) Processo Chromium.** Os cinco casos da OS6 passaram pelo HTTP 200 e excederam 120 s em `abre`, antes do veredito de geometria. Fixture, carimbo e GET fixam `09/2026`. A view ainda lê `timezone.now()` para frescor e recorte, mas o `mes` e o `ano` explícitos selecionam o retrato medido. `app/folha/tests/test_retrato_folha_smoke_chromium.py:125`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:246`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:258`, `app/core/tests/test_smoke_chromium.py:115`, `app/folha/views_retrato.py:179`, `app/folha/views_retrato.py:194`, `app/folha/views_retrato.py:212`, `app/folha/views_retrato.py:232`. | Corrigir o travamento no lançador `abre` ou no ambiente que ele usa, reproduzindo primeiro o mesmo HTML sob carga isolada e concorrente. `app/core/tests/test_smoke_chromium.py:104`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:262`. |

**Quem monta a lista de Pautas.** A fixture cria A e B com a competência fixa `2026-09`, ambas enviadas pela usuária de DP à Supervisão. O GET real de `pautas:aba` chama `listar_por_aba`. Em `pra_mim`, `recebidas` usa `destinatario_user` e `enviadas` usa `autor_user`, incluindo feitas e excluindo canceladas. Em `supervisao`, `recebidas` usa `destinatario_departamento`; por padrão entram as vivas, definidas por `feito_em` e `cancelado_em` nulos. A view serializa até 50 linhas por bloco, na ordem padrão de criação mais recente. `app/pautas/tests/test_smoke_clique_pauta_lida.py:144`, `app/pautas/views.py:29`, `app/pautas/views.py:61`, `app/pautas/services.py:327`, `app/pautas/services.py:345`, `app/pautas/models.py:57`, `app/pautas/models.py:134`.

A sonda injeta esse JSON no `fetch` da página. O copiloto faz o GET da aba, chama `desenhar` e insere `pautas` e `enviadas` em `#hx-pautas-lista`. **Esse caminho não filtra por data, prazo ou competência corrente.** `ancora_id` e `prazo` viajam como campos da linha. O `date.today()` da casca de holerite escolhe a competência da matriz de holerites, e o `timezone.localdate()` de `lavrar` calcula o contador de atrasadas. A consulta de Pautas é independente dessas duas leituras. `app/pautas/tests/test_smoke_clique_pauta_lida.py:57`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:153`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:167`, `app/templates/core/_copiloto.html:359`, `app/templates/core/_copiloto.html:475`, `app/pautas/views.py:39`, `app/pautas/services.py:345`, `app/pautas/services.py:378`, `app/holerite/views.py:56`.

**Virada de data no main.** Nenhuma falha observada sustenta a classe **(a)**. Em Pautas, 04→05/12 não exclui A da consulta lida. Em Ausência, março vem explícito na URL e no POST. Em Feriado, o relógio está congelado. Em Tipo de Ausência, o cadastro é lido sem data. Em Retrato, setembro vem explícito no GET. A reprodução dos erros neste hash, o valor efetivo de `--parallel` nas três rodadas e o papel causal de D-Bus ou da concorrência ficam [nao verificado]. `app/pautas/services.py:345`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:115`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:513`, `app/ponto/views_tipos_ausencia.py:28`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:258`, `bin/suite.sh:665`, `app/core/tests/smoke_feriado_chromium.js:24`.

## 05/12 00:56 · sessao 9d703859f446 · RESOLVER-F1 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter do juiz o ramo e a testemunha por ID | onde: app/chamados/juizes.py:865  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (CLAUDE.md:14, :22, :29, :31), L-099, L-092, L-126, L-130 e L-113 (app/docs/LEIS.md:122, :125, :147, :151, :155).

O juiz devolve o mesmo `True` para destino encerrado e retratação com trilha. A sonda detalhada infere o ramo pelo ponto de retorno e busca candidatas em consultas suplementares. A opção nova ficou bloqueada na condição expressa do brief. [juizes.py:865](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/juizes.py:865), [medir_ramo_slot_celula.py:23](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:23), [medir_ramo_slot_celula.py:169](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:169)

O corte proposto para as duas chamadas é o `CURRENT_TIMESTAMP` da primeira foto, salvo com fuso e reaproveitado com `hoje=timezone.localdate(agora)`. O instante efetivo, a captura SQL de c11, o `Ran N` / `OK` e a atribuição dos 271 IDs na Sombra ficam [nao verificado]. [app/r.md:6](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:6)

O mutante proposto mantém o `sim` da retratação e troca seu ramo e sua testemunha pelos de destino encerrado. A asserção da linha de retratação deve falhar. Execução do mutante [nao verificado]. [app/r.md:10](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:10)

Entregues o resumo e a mensagem com `padrao=n/a (medida)`. [app/r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md), [app/msg_c11.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c11.txt)

## 05/12 00:56 · sessao 54927f91dc45 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir o RED e rodar a suite, depois opus verificar | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:28
leis lidas: LEI-AKITA (CLAUDE.md:11, CLAUDE.md:22, CLAUDE.md:58), L-123 (app/docs/LEIS.md:144), L-126 (app/docs/LEIS.md:147), Architecture Conformance Test (app/docs/GLOSSARIO.md:15), cura-e-selos (.claude/skills/cura-e-selos/SKILL.md:16), suite-e-pistas (.claude/skills/suite-e-pistas/SKILL.md:38).

Atualizei a referência de 85 para 87. O comentário identifica os dois asserts da recusa de destino de empresa sem trava. `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:28`, `app/chamados/tests/test_e4_backfill_porta_c3.py:660`, `app/chamados/tests/test_e4_backfill_porta_c3.py:661`

- **RED inicial e mutante:** voltar apenas a referência para 85 reproduziu `87 != 85 : contagem de asserts`, com `Ran 1 test in 0.087s`, `FAILED (failures=1)` e saída 1. `app/r.md:35`, `app/r.md:37`
- **Com 87 restaurado:** `sed -n '13,30p' r.md | bash`, executado em `app/`, deu `Ran 1 test in 0.091s`, `OK` e saída 0. `app/r.md:13`, `app/r.md:38`

O `manage.py` parou no import de `django.core`. A prova executou o método de contagem do próprio selo com `unittest`. A execução pelo Django e a suíte inteira ficam [nao verificado]. `app/manage.py:11`, `app/r.md:8`, `app/r.md:10`

Entregues [msg_c17.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-005500/app/msg_c17.txt:5) com a linha LEI-AKITA e [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-005500/app/r.md:1) com o resumo e a prova. [nao verificado]

## 05/12 00:53 · sessao 0de559353de3 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fixar os valores do Placar, resolver o RED de por_frente e fechar a validação do manifesto | onde: bin/placar_grade.py:648
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O Placar recalcula na raspagem.** A tomada fixa rodada, HEAD, SHA da Grade, recibo e medição `sem_obra`. Na publicação, o Placar relê a Grade privada e refaz contagens e médias. Na mesma tomada, injetei `pct = 7` só na raspagem. A média da ESPINHA-E saiu `100.0` no Placar privado e `7.0` no público, com rc 0. A testemunha comum ainda falta. (`bin/placar_grade.py:346`, `bin/placar_grade.py:627`, `bin/placar_grade.py:648`, `bin/placar_grade.py:667`, `bin/placar_grade.py:711`)
2. **O teste de `por_frente.md` passa na base.** Ele mata o mutante também na base, porque a leitura privada já existia. A lacuna de cobertura da c17 foi fechada. O requisito literal de RED na base continua pendente para esse teste novo. (`bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1098`, `app/docs/PROMPTS.md:3225`)
3. **Mutante novo vivo, 100/100.** Excluí apenas `nascentes.md` da comparação dos SHA-256. Acrescentei `Nascentes de outra rodada` ao arquivo local e ao privado, preservando os manifestos. O controle deu `DIVERGE: nascentes.md` e reteve a publicação. O mutante deu rc 0 no `--check` e publicou a nascente adulterada junto dos outros quatro arquivos idênticos aos da emissão A. Os testes atuais adulteram `espinha_v0.md` na cópia privada. (`bin/gerar_inventario.py:511`, `bin/gerar_inventario.py:517`, `bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1093`)
4. **O reaproveitamento aceita manifesto inválido.** Depois de emitir A, troquei só `emissao.sha256.json` por `{}`. `--check` deu rc 75. Com o mesmo deploy, `--se-novo-deploy` deu rc 0, deixou `{}` e o `--check` continuou em rc 75. Ao remover o manifesto na fixture, a mesma geração o refez. A guarda verifica a existência do arquivo. (`bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:621`, `bin/gerar_inventario.py:634`, `bin/gerar_inventario.py:677`)

### Curas da c17 e provas

| Bloqueio da c17 | Resultado na origem | Repetição na base reconstruída |
|---|---|---|
| `--check` recalculava | Confere os bytes gravados antes de ler o deploy ou derivar a ESPINHA-E. (`bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:677`) | `AssertionError`, rc 1 contra 0, com divergência em `espinha_v0.json` e `lista.md`. (`bin/tests/test_grade_publicada.py:1069`) |
| Publicação dependia do par local | Confere a cópia privada. Depois de o gerador avulso gravar B, a publicação ainda entrega A. (`bin/gerar_inventario.py:516`, `bin/relato.sh:174`) | `AssertionError`, `ESPINHA-E divergente da emissão da Grade` contra rc 0. (`bin/tests/test_grade_publicada.py:1085`) |
| Mutante de `por_frente.md` vivo | Agora cai na igualdade de bytes quando a frente local é alterada. (`bin/tests/test_grade_publicada.py:1103`, `bin/tests/test_grade_publicada.py:1106`) | Passou na base intacta. Caiu por `AssertionError` com a leitura local restaurada. (`bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1106`) |

Os quatro blobs atuais e os quatro reconstruídos em memória bateram com os prefixos do delta. A base deu **2 falhas de asserção, 1 passou, 0 erros**. Na c18, as **21 variantes reconstruídas** do relato morreram por asserção, com zero erros nos alvos. Os patches exatos do construtor e o vínculo dos blobs aos hashes de commit [nao verificado]. (`bin/gerar_inventario.py:505`, `bin/tests/test_grade_publicada.py:905`, `bin/tests/test_grade_publicada.py:1016`, `bin/tests/test_grade_publicada.py:1058`)

A comparação por AST preservou os **97 métodos anteriores e as 400 expressões de asserção**. O caso da Grade inválida mantém a recusa nas duas formas de gerar. A expectativa para `--check` mudou deliberadamente para aceitar a emissão anterior válida. O delta acrescenta zero `try/except`, e `bash -n` passou. (`bin/tests/test_grade_fonte_em_dados.py:834`, `bin/tests/test_grade_publicada.py:816`, `bin/gerar_inventario.py:505`, `bin/relato.sh:184`)

### Testemunhas, padrão e escopo

- **Inventário, RELATO e `--check`.** O Inventário grava os mesmos cinco arquivos e o mesmo manifesto na rodada local e na privada. A etapa do RELATO raspa `lista.md`, `nascentes.md` e `por_frente.md` dessa cópia. A ESPINHA-E pública usa o JSON privado e renderiza novamente o par após raspar. Depois de B, o `--check` avulso aceitou B e só a chamada com `--copia-da-rodada A` comparou contra A. O texto `RELATO.md` segue uma entrada separada. (`bin/gerar_inventario.py:520`, `bin/gerar_inventario.py:634`, `bin/gerar_inventario.py:677`, `bin/relato.sh:174`, `bin/relato.sh:238`)
- **LEI-AKITA.** `projecao reconstruivel` existe no plano e é realizado no par ESPINHA-E. O Markdown sai do mesmo objeto raspado que é serializado no JSON. (`app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:486`, `bin/gerar_inventario.py:528`)
- **Mão dupla pelo escopo, pouso bloqueado pela evidência.** O classificador retornou mão dupla para os quatro caminhos, todos em `bin/` ou `bin/tests/`. Zero alterações em `ponto/`, `folha/` de produção, célula, export ou holerite. O DIFF DP entra como agregado na tabela. O juiz do wrapper liberou os quatro caminhos, incluindo o conteúdo atual e anterior dos dois selos. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/gerar_inventario.py:296`, `bin/gerar_inventario.py:543`, `CLAUDE.md:249`)
- **Bateria local.** Passaram 59 testes de publicação, 37 de Placar e 4 de Inventário, com Git simulado e datas de prova fixadas em `[nao verificado]`. A Grade da cópia deu 469 obras, zero recusas e Markdown igual à projeção. A ESPINHA-E leu 77 e emitiu 56. (`bin/tests/test_grade_publicada.py:43`, `bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_fonte_em_dados.py:801`, `bin/tests/test_placar_grade.sh:8`, `bin/gerar_inventario.py:466`)

Suíte integral do repositório, troca em disco nesta verificação, pouso, banco, logs e efeito em produção [nao verificado]. [nao verificado]

_10544 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
