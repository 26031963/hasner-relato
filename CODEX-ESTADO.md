# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 03:50** · publicado em **30/11/2026 03:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 03:50 · sessao 1ea99acf2eed · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

No cenário `E 07:02 → S 12:01 → toque 12:30`, o juiz existente devolve `E` com o turno ainda aberto. O botão legado agora mostra **REGISTRAR ENTRADA** com o catálogo padrão e envia `E`. A view usa a mesma sugestão para encaminhar esse POST sem pedir confirmação extra. [turnos.py:2492](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/turnos.py:2492) · [apto.html:88](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:88) · [views.py:339](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:339)

A catraca agora segue a origem do tipo gravado ao detectar comparações, `match` e consultas a mapas locais, inclusive quando o código de comparação é um alias. A origem dos rótulos é `Batida.TIPO_CHOICES`, projetado por `resposta_batida`. [test_contract_no_raw_tipo_judgment.py:126](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:126) · [models.py:12](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/models.py:12) · [resposta_batida.py:7](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:7)

### RED-CERTO

- **Catraca na tipo7.** Com o detector da base, os cinco casos novos falharam com `AssertionError: AssertionError not raised`. São o alias do laudo, a coleção nomeada, o `match` com constante qualificada e os mapas locais por índice e por `.get()`. O mutante foi restaurar o detector da tipo7 em memória. [test_contract_no_raw_tipo_judgment.py:234](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_contract_no_raw_tipo_judgment.py:234)
- **Catálogo alternativo.** O caso ampliado passa na tipo7 intacta. Ao trocar `rotulo = catalogo[tipo]` por `entrada = 'E'` e `rotulo = 'Entrada' if tipo == entrada else catalogo[tipo]`, a catraca acusou `1 site(s) [23] excede teto 0`. O teste de comportamento falhou no dedup e no reuso da porta **em cada kernel**, com `AssertionError: 'Entrada já registrada às 18:03' != 'Chegada já registrada às 18:03'`. [resposta_batida.py:22](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:22) · [test_dedup_retratada_c3.py:74](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:74) [nao verificado]
- **Botão legado na tipo7.** Com `E → Chegada` e `S → Partida`, a execução produziu as três falhas abaixo. Restaurar só o template da tipo7 reproduziu as duas primeiras. Remover só a comparação com `tipo_sugerido` da confirmação na view reproduziu a terceira. [test_bater_legado_tipo_sugerido.py:84](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_bater_legado_tipo_sugerido.py:84)

```text
AssertionError: 'REGISTRAR PARTIDA' != 'REGISTRAR CHEGADA'
AssertionError: 'S' != 'E'
AssertionError: 'ponto/triagem/turno_confirmar.html' != 'ponto/triagem/apto.html'
```

A execução local passou **57 testes** com dublês em memória e Jinja2 para renderizar o fragmento do formulário. A checagem integrada do admin parou na importação de `django.contrib`. Suíte Django integrada, clique em Chromium e produção **[nao verificado]**. [test_bater_legado_tipo_sugerido.py:90](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_bater_legado_tipo_sugerido.py:90) · [test_chokepoint_batida_gate.py:79](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_chokepoint_batida_gate.py:79) [nao verificado]

### Quem escreve e quem lê

| Campo ou status | Escritor e leitores |
|---|---|
| `tipo_sugerido` | A triagem escreve o retorno de `proximo_tipo_de`. A view lê para buscar o rótulo e para verificar se uma entrada em turno aberto diverge da sugestão. `apto.html` e a v2 leem para preencher o formulário e apresentar o botão. O JS legado envia o formulário online e lê o mesmo campo para a fila offline. [triagem_batida.py:198](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:198) · [views.py:283](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:283) · [views.py:339](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:339) · [apto.html:88](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:88) · [apto.html:228](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:228) · [bater_ponto_v2.html:104](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:104) |
| `rotulo_batida` | Após a criação, a triagem escreve o rótulo pelo tipo gravado. `apto.html` e a v2 leem no título da confirmação HTML. [triagem_batida.py:757](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:757) · [apto.html:15](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:15) · [bater_ponto_v2.html:51](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:51) |
| `ok` | Os kernels publicam a mensagem composta pelo serializador com o tipo e a hora gravados. A v2 valida a resposta e exibe `mensagem` em `textContent`. [api/views.py:774](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:774) · [api/views_core.py:768](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:768) · [resposta_batida.py:16](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:16) · [bater_ponto_v2.html:160](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:160) |
| `ja_registrada` | Nas APIs, dedup e reuso da porta publicam a mensagem de `resposta_batida_existente`. A v2 a exibe como aviso. O navegador legado recebe o JSON por navegação. O reuso da porta inclui a mensagem do serializador e o dedup antecipado legado retorna apenas `status` e `id`. [resposta_batida.py:49](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:49) · [triagem_batida.py:668](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:668) · [triagem_batida.py:723](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:723) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [apto.html:228](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:228) |
| `ignorada_intervalo` | Nas APIs, `resposta_se_colidiu` escreve a mensagem a partir do retrato da batida oposta devolvido pela porta. A v2 a exibe como aviso. No legado, a triagem escreve a frase genérica e o navegador recebe o JSON por navegação. [registro_batida.py:168](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/registro_batida.py:168) · [resposta_batida.py:28](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:28) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [triagem_batida.py:713](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:713) · [apto.html:228](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:228) |
| Offline | Os dois templates escrevem «salva no celular» com o rótulo do catálogo. `static/pwa.js` enfileira o código e, no replay 2xx com JSON legível, remove a pendência pelo ID local sem consumir `status`, `mensagem` ou `rotulo_batida`. [apto.html:275](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:275) · [bater_ponto_v2.html:383](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:383) · [pwa.js:107](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:107) · [pwa.js:143](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:143) |

LEI-AKITA: origem=`ponto/turnos.py:2492` e `ponto/services/resposta_batida.py:7`, testemunha=`ponto/tests/test_bater_legado_tipo_sugerido.py:16`, RED=`ponto/tests/test_contract_no_raw_tipo_judgment.py:218` e `ponto/tests/test_dedup_retratada_c3.py:74`, quem-mais-le=`templates/ponto/bater_ponto_v2.html:104`, `api/views.py:559` e `api/views_core.py:545`, juizes novos=0 (`ponto/views.py:280`), padrao=Single Source of Truth

## 30/11 03:47 · sessao e60dd66805e0 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 5

1. **Vínculo com a árvore lida, ver6b #1.** A c10 barra a árvore compartilhada por commits alcançáveis de X e Y. Ainda solta X se o aprovador leu o `HEAD` de X e declarou a árvore B de Y, cujo único commit alcançável declara X. A sonda gravou B em `arvore_solta`. O handback exige o `HEAD^{tree}` efetivamente lido, e o código confere a declaração do commit alcançável. A prova também pode envelhecer entre as transações. Na sonda, uma ref de Y passou a apontar para B depois da consulta de vínculo, e o merge de mão única devolveu RC 0. `.claude/agents/verificador.md:19`, `bin/disjuntor.py:695`, `bin/disjuntor.py:1062`, `bin/disjuntor.py:1297`, `bin/disjuntor.py:1751`
2. **Reprovação gravada pela metade, ver6b #2.** Com meta ilegível, a varredura sequencial agora guarda A. Na sonda intercalada, T1 gravou `r1` e armou X com histórico vazio. Antes de T2, houve rearme humano. Outro transcript reprovou C e aprovou A com mudança só em `app/docs/`. O merge de mão única devolveu RC 0 antes e depois de T2. A gravação tardia de A preservou `arvore_solta`. Também reproduzi a soltura no mesmo transcript com `rev-parse` de A retornando 128 e a prova da candidata válida. A soltura ficou gravada e o PreToolUse devolveu `B3-NAO-GRAVOU`. `bin/disjuntor.py:1253`, `bin/disjuntor.py:1293`, `bin/disjuntor.py:1352`, `bin/disjuntor.py:1361`, `bin/disjuntor.py:1382`, `bin/disjuntor.py:1539`
3. **Meta sem papel, ver6b #3.** Curado para `{}`, `null` e `""`. Com `{"agentType":" "}`, a string passa no teste de papel e cai no `continue` de outro papel. Com um `REPROVADO` final legível, a sonda deixou o commit passar sem gravar a reprovação. `bin/disjuntor.py:919`, `bin/disjuntor.py:943`, `bin/disjuntor.py:1217`, `bin/disjuntor.py:2889`
4. **Histórico inválido, ver6b #4.** Curado para `[7]`, prefixo curto e ingresso de F40 novo quando o Git confirma ausência. F40 já gravado pela c9 sobrevive à troca de versão e ao rearme. Na sonda, a c10 aceitou a forma do histórico e vetou uma aprovação válida em outro transcript porque `diff-tree` falhou sobre F40. `bin/disjuntor.py:1221` (c9), `bin/disjuntor.py:1011`, `bin/disjuntor.py:1018`, `bin/disjuntor.py:1391`, `bin/disjuntor.py:1424`, `bin/disjuntor.py:1539`
5. **`b3_sem_obra_obs` aceita um elemento que o contador recusa.** `agent-.jsonl` casa com a varredura e fornece `aid=''`. Com um final sem obra, a sonda gravou `{"aid":"","ts_observado":…}` e o commit passou. O contador devolveu `None`. A guarda valida a lista anterior, e o `append` recebe o ID extraído sem aplicar essa guarda. Ocorrência desse nome no harness real [nao verificado]. `bin/disjuntor.py:942`, `bin/disjuntor.py:948`, `bin/disjuntor.py:3252`, `bin/disjuntor.py:3266`, `bin/disjuntor.py:3274`, `bin/disjuntor.py:3294`

## FILA

| Limite do construtor | Efeito |
|---|---|
| OID de commit em `arvore=` | Conservador. Como reprovação ativa, falha no vínculo que exige `%T`. Arquivado, o OID fica no histórico e a comparação usa a árvore do commit, vetando conteúdo igual fora de `app/docs/`. `bin/disjuntor.py:1011`, `bin/disjuntor.py:1035`, `bin/disjuntor.py:1065`, `bin/disjuntor.py:1419` |
| F40 no mesmo transcript | Conservador com meta legível. Após rearme e novo disparo, F40 continua na união dos selos e o erro no diff veta a soltura. F40 **persistido pela c9** é o bloqueio 4. `bin/disjuntor.py:1391`, `bin/disjuntor.py:1424` |
| Árvore de DESENHO | DESENHO ativo exige ação humana. Depois do rearme humano e de um novo ACHADO, a árvore antiga pode voltar: a sonda readmitiu A mesmo com `arvore=A` no handback DESENHO arquivado. O formato oficial de DESENHO pede a lei. `.claude/agents/verificador.md:20`, `bin/disjuntor.py:683`, `bin/disjuntor.py:1382`, `bin/disjuntor.py:1539` |
| Dono inalcançável e commit forjado | **Pode soltar**, conforme o bloqueio 1. O quantificador só cobre os commits enumerados por `git log --all`. `bin/disjuntor.py:1057`, `bin/disjuntor.py:1062`, `bin/disjuntor.py:1072` |
| `OSError` do Git | A exceção preserva T1 e deixa o recibo vazio quando há reprovação a registrar. O commit é recusado. A árvore continua sem gravação, portanto rearme e outra sessão antes da recuperação abrem a janela do bloqueio 2. `bin/disjuntor.py:998`, `bin/disjuntor.py:1352`, `bin/disjuntor.py:1443`, `bin/disjuntor.py:2889` |

## Escritores, leitores e classes

- **`arvores_reprovadas`.** `decide_b3._fn` é o escritor lógico. `_com_estado` persiste o JSON sob `flock`. `_candidata_solta` é o leitor para decisão e passa a união para `_prova_solta`. Ambos usam `_historico_b3` para a **forma** da lista. A existência é provada na admissão de um OID novo, enquanto a comparação do leitor exige que os OIDs ainda resolvam. O campo aceita tree-ish de reprovação e `arvore_solta` guarda a árvore exata aprovada. `bin/disjuntor.py:351`, `bin/disjuntor.py:1018`, `bin/disjuntor.py:1258`, `bin/disjuntor.py:1304`, `bin/disjuntor.py:1388`, `bin/disjuntor.py:1424`
- **`b3_sem_obra_obs`.** `_anota_sem_obra` escreve, `_b3_sem_obra` conta IDs distintos e `ler` publica. Compartilham `_obs_sem_obra_valida` para elementos existentes. O novo elemento escapa à validação, conforme o bloqueio 5. O legado `b3_sem_obra` tem campo e contador próprios e é consultado na deduplicação. `bin/disjuntor.py:3128`, `bin/disjuntor.py:3252`, `bin/disjuntor.py:3264`, `bin/disjuntor.py:3274`, `bin/disjuntor.py:3291`
- **Meta e autoridade.** O harness é identificado como produtor dos arquivos dos agentes, com a implementação da escrita do meta [nao verificado]. `_meta` lê o JSON. B3 passa por `_papel_b3`, B1 usa `_meta(estrito=True)` para sua própria isenção e `_agentes_24h` lê para exibição. Stop, PreToolUse e merge chegam à decisão única `decide_b3`. A distinção entre `selos` e `ilegiveis` reaproveita a mesma extração da reprovação. A derivação que diverge está na união para soltar, que lê os selos legíveis diretamente e depende do histórico para os ilegíveis. `bin/disjuntor.py:449`, `bin/disjuntor.py:467`, `bin/disjuntor.py:529`, `bin/disjuntor.py:919`, `bin/disjuntor.py:1256`, `bin/disjuntor.py:1391`, `bin/disjuntor.py:1457`, `bin/disjuntor.py:2891`, `bin/disjuntor.py:3312`, `bin/hook_stop_fila1.py:1576`
- **Relógio, trava e exceções.** O delta tem zero cláusulas `except` e zero leituras de relógio novas. O fallback preexistente de `agora` continua. O rearme mantém RELATO → estado → `RESPONDIDA` após confirmação. T2 relê o estado e compara a chave da candidata, mas usa a mesma fotografia do transcript. Na sonda, um novo handback reprovou B durante a prova, e T2 ainda soltou B. A varredura seguinte reconheceu a reprovação. `bin/disjuntor.py:1214`, `bin/disjuntor.py:1225`, `bin/disjuntor.py:1294`, `bin/disjuntor.py:1352`, `bin/disjuntor.py:1409`, `bin/disjuntor.py:1443`, `bin/disjuntor.py:1521`, `bin/disjuntor.py:1550`

## Selos e mutantes

Nas sondas em memória, os seis casos novos reproduziram os passos **2, 4, 1, 2, 2 e 1** na c9, na ordem do selo, e passaram na c10. As 62 âncoras do selo ocorreram uma vez. Os nove mutantes novos atingiram estas asserções. `bin/tests/test_b3_solta_sozinho.sh:641`, `bin/tests/test_b3_solta_sozinho.sh:725`, `bin/tests/test_b3_solta_sozinho.sh:739`, `bin/tests/test_b3_solta_sozinho.sh:812`, `bin/tests/test_b3_solta_sozinho.sh:833`

| Mutante | Passo e motivo |
|---|---|
| `vinculo-algum-commit` | 2, solta a árvore compartilhada por X e Y. `bin/tests/test_b3_solta_sozinho.sh:645` |
| `sem-papel-pula`, `ilegivel-sem-arvore` | 1, `{}` perde a reprovação. 4, o equivalente de A só com docs volta. `bin/tests/test_b3_solta_sozinho.sh:657`, `bin/tests/test_b3_solta_sozinho.sh:673` |
| `escritor-sem-predicado`, `predicado-frouxo` | 2, aceita `[7]`. 3, aceita o prefixo. `bin/tests/test_b3_solta_sozinho.sh:693` |
| `oid-sem-prova`, `nao-sei-a-favor`, `oid-inexistente-e-tree` | 2, grava F40. 6, aceita commit sem Git. 2, grava F40. `bin/tests/test_b3_solta_sozinho.sh:701`, `bin/tests/test_b3_solta_sozinho.sh:711` |
| `sem-obra-obs-forma` | 1, aceita a lista `[7]`. `bin/tests/test_b3_solta_sozinho.sh:721` |

**Há casos que passam com parte da regra apagada.** Relaxar só a validação de prefixo no **leitor** deixa `c_historico_invalido_recusa` verde, porque o caso verifica o recibo do escritor. Apagar só o **acréscimo** de árvores deixa `c_oid_inexistente_nao_veta` verde, porque o controle com Git verifica o recibo. Os selos sequenciais também deixam passar a janela do bloqueio 2. As sondas dos oito mutantes realinhados atingiram suas guardas, e `B3-topo-fora-da-trava` moveu a leitura observada para fora da transação, o que viola `b3_atomico` passo 1. `bin/tests/test_b3_solta_sozinho.sh:652`, `bin/tests/test_b3_solta_sozinho.sh:687`, `bin/tests/test_b3_solta_sozinho.sh:712`, `bin/tests/test_b3_solta_sozinho.sh:767`, `bin/tests/test_b3_solta_sozinho.sh:809`, `bin/tests/test_b3_solta_sozinho.sh:825`, `bin/tests/test_b3_solta_sozinho.sh:847`, `bin/tests/test_disjuntor.sh:957`, `bin/tests/test_disjuntor.sh:1858`

Os blobs dos três arquivos conferem com o delta anexo. As sondas simularam Git, persistência e intercalação em memória. Identidade do commit via `HEAD`, RCs integrais, logs RED, morte efetiva dos 62 mutantes na suíte e incidência em produção [nao verificado]. As suítes integrais criam arquivos temporários. `bin/tests/test_b3_solta_sozinho.sh:29`, `bin/tests/test_disjuntor.sh:37`

## 30/11 03:20 · sessao d1b4647e5824 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 2

1. **A catraca pega os mutantes da ver4, mas ainda deixa passar a mesma derivação por um alias do literal.** Em memória, troquei `rotulo = catalogo[tipo]` por `entrada = 'E'` seguido de `rotulo = 'Entrada' if tipo == entrada else catalogo[tipo]`. Com `E → Chegada`, o reuso devolveu `Entrada já registrada às 18:03`. Os 50 testes da catraca e de C1–C4 passaram com a mutação. O detector exige o literal `E` ou `S` na comparação, e os REDs de reuso com catálogo renomeado exercitam `S` e `X`. `app/ponto/services/resposta_batida.py:22` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:116–149` · `app/ponto/tests/test_dedup_retratada_c3.py:58–101`
2. **O botão legado ainda é um segundo juiz do tipo do toque.** A triagem entrega `tipo_sugerido` de `proximo_tipo_de`, mas `/ponto/bater/` escolhe o rótulo e o código enviado pelo botão a partir de `turno_aberto`. Com `E` às 07:02, `S` às 12:01 e toque às 12:30, o turno segue aberto e o juiz devolve `E`. O botão oferece `SAÍDA` e envia `S`. A sonda em memória confirmou que o POST legado pode gravar essa `S`. A escolha é preexistente e está nas linhas do botão tocadas pelo delta. `app/core/juizes.py:217` · `app/ponto/urls.py:11` · `app/ponto/services/triagem_batida.py:198–204,698–712` · `app/templates/ponto/triagem/apto.html:88–103,229–239` · `app/ponto/views.py:367–375` · `app/ponto/registro_batida.py:182–187` · `app/ponto/tests/test_turno_aberto_de_marcos.py:50–60,90–98`

**BLOQUEIA 2 da ver4 — curado na origem.** Nos dois kernels, o dedup antecipado e o reuso da porta convergem em `resposta_batida_existente`. Para a mesma `S` às 18:02 com catálogo `S → Partida`, ambos devolvem `Partida já registrada às 18:02`. Reintroduzi o literal no dedup de cada kernel, um por vez. O RED falhou pela troca de `Partida` por `Saída`, com as duas trajetórias distinguidas pelo asserto de chamada à porta. `app/api/views.py:531–534,662–666` · `app/api/views_core.py:517–520,653–657` · `app/ponto/services/resposta_batida.py:49–75` · `app/ponto/tests/test_dedup_retratada_c3.py:74–86`

### Quem escreve e quem lê

| Campo ou texto | Escritor e leitor |
|---|---|
| `rotulos_batida` | `Batida.TIPO_CHOICES` fornece os nomes. `rotulos_batida()` projeta o mapa e aplica o acento de `Saída` fora da colisão. A view publica o mapa no contexto. A v2 lê o mapa no selo de saída, no botão e nos atributos `data-rotulo-*`. O `apto` lê no aviso de saída sem entrada, no cartão de turno, nos botões e nos mesmos atributos. `turno_confirmar` e `turno_regularizar` usam o mapa nos textos e controles. `app/ponto/models.py:12–15` · `app/ponto/services/resposta_batida.py:7–25` · `app/ponto/views.py:268–270` · `app/templates/ponto/bater_ponto_v2.html:83,104–117` · `app/templates/ponto/triagem/apto.html:39–42,56–59,88–103` · `app/templates/ponto/triagem/turno_confirmar.html:6–7,18` · `app/templates/ponto/triagem/turno_regularizar.html:16,25–28` |
| `ok` e `mensagem` | Os dois kernels publicam `ok`, `tipo` e `timestamp` da batida gravada. O serializador compõe `mensagem` com o catálogo e a hora desse registro. A v2 valida `tipo`, `timestamp` e `mensagem`, usa o tipo para a cor e exibe o texto recebido literalmente. `app/api/views.py:774,783–793` · `app/api/views_core.py:768,777–787` · `app/ponto/services/resposta_batida.py:16–25` · `app/templates/ponto/bater_ponto_v2.html:160–186` |
| `rotulo_batida` na confirmação HTML | A triagem escreve `sucesso`, `tipo_batida`, `rotulo_batida` e `hora_registro` após a criação. `apto` e v2 leem o rótulo no título e usam `tipo_batida` para a cor. `app/ponto/services/triagem_batida.py:757–761` · `app/templates/ponto/triagem/apto.html:4–17` · `app/templates/ponto/bater_ponto_v2.html:43–53` |
| `ja_registrada` e `mensagem` | O serializador escreve o payload nos dois caminhos da API e no reuso da porta pelo POST legado. O dedup antecipado do POST legado escreve só `status` e `id`. A v2 online exibe `mensagem` como aviso. O formulário legado faz POST por navegação e recebe o JSON diretamente. `app/ponto/services/resposta_batida.py:49–75` · `app/ponto/services/triagem_batida.py:664–668,723–725` · `app/templates/ponto/bater_ponto_v2.html:182–184` · `app/templates/ponto/triagem/apto.html:229–236` · `app/ponto/views.py:374–375` |
| `ignorada_intervalo` e `mensagem` | A porta fornece o retrato da oposta. Nas APIs, `resposta_se_colidiu` escreve o status e o aviso com o tipo e a hora desse retrato, e a v2 mostra a frase. No POST legado, a triagem reconsulta a oposta e escreve um aviso genérico. `app/ponto/registro_batida.py:116–119,168–175` · `app/ponto/services/resposta_batida.py:28–46` · `app/api/views.py:662–663` · `app/api/views_core.py:653–654` · `app/templates/ponto/bater_ponto_v2.html:182–184` · `app/ponto/services/triagem_batida.py:700,713–722` |
| Rótulo offline e replay | A v2 e o `apto` compõem «salva no celular» com o rótulo do toque lido do mapa no HTML. `pwa.js` enfileira o código e os horários, envia o POST e, em 2xx com JSON legível, baixa pelo `id` local sem consumir `status`, `mensagem` ou `rotulo_batida`. O service worker delega o replay à página. `app/templates/ponto/bater_ponto_v2.html:381–402` · `app/templates/ponto/triagem/apto.html:283–288` · `app/static/pwa.js:107–122,137–180` · `app/static/sw.js:112–129` |

### Classes de reprovação

- **Escritor e relógio.** As três cascas gravam pela porta `registrar_batida`. As quatro verificações estáticas da porta passaram em memória. O delta da API formata o `timestamp` gravado para o ISO e para a mensagem. As leituras de relógio da triagem e do feedback offline são preexistentes. `app/core/portas.py:103–105` · `app/ponto/registro_batida.py:176–187` · `app/ponto/tests/test_chokepoint_batida_gate.py:42–74` · `app/api/views.py:774,783–789` · `app/api/views_core.py:768,777–783` · `app/ponto/services/triagem_batida.py:129,626–627,761`
- **Selo e RED.** A catraca acusa os casos diretos da ver4. Desligar `in`/`not in` e `match` fez quatro subcasos falharem com `AssertionError not raised`. Restaurar a mensagem fixa em `ok` derrubou um subcaso por kernel. Suprimir `rotulo_batida` derrubou o da triagem. A catraca percorre Python e deixa os templates e o JS fora da varredura. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:134–149,173–229` · `app/ponto/tests/test_dedup_retratada_c3.py:88–101`
- **Semântica, `except` e fallback.** `tipo` identifica a batida referenciada pelo `id`, inclusive a oposta em `ignorada_intervalo`. `sucesso=True` já é compartilhado entre criação, reuso e colisão, então a v2 distingue o desfecho pelo `status`. O delta não acrescenta `except` em produção. Acrescenta a exigência de `mensagem` em `ok`. Se faltar, a v2 usa o aviso de não confirmação. O serializador explicita código fora do catálogo. A indexação direta da triagem depende de o código gravado estar no catálogo, e o POST só encaminha `E` ou `S` para criação. `app/ponto/services/resposta_batida.py:16–25,36–45,66–75` · `app/api/views.py:783–793` · `app/ponto/views.py:264–270,367–375` · `app/ponto/services/triagem_batida.py:759–761` · `app/templates/ponto/bater_ponto_v2.html:169–186`

### FILA

- **Replay e nativos.** `ignorada_intervalo` ainda sai da fila offline sem aviso visível. A hora exibida ao salvar no celular é lida após o enfileiramento e pode divergir da hora capturada para a fila. O backlog identifica o APK como leitor do endpoint. O texto exibido no Android e no iOS é [nao verificado]. `app/static/pwa.js:107–122,153–175` · `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/templates/ponto/triagem/apto.html:283–288` · `app/docs/BACKLOG.md:2453–2455`
- **Retrato da recusa legada.** Se a oposta for retratada entre a decisão da porta e a reconsulta, o POST legado pode devolver `id` e `tipo` nulos. A API conserva o retrato devolvido pela porta. `app/ponto/services/triagem_batida.py:700,713–722` · `app/ponto/services/resposta_batida.py:28–46` · `app/ponto/tests/test_dedup_retratada_c2.py:252–261,339–352`
- **Alcance da verificação.** Rodei os 50 testes em memória com `SimpleTestCase` substituído por `unittest.TestCase`. O teste de tela usa Chromium e cria diretório temporário. Execução Chromium, suíte Django integrada, ancestralidade Git e incidência em produção [nao verificado]. `app/ponto/tests/test_dedup_retratada_c2.py:59–62,132–167` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165–181`

## 30/11 03:19 · sessao 9f436f6288bb · - · - · origem=Ronald (tmux)

- **BLOQUEIA 1 da ver4 permanece na catraca.** Os mutantes exatos agora são recusados. Um mutante novo substitui a leitura em `resposta_batida.py:22` por `entrada = 'E'` e `rotulo = 'Entrada' if tipo == entrada else catalogo[tipo]`. A catraca exige um literal no par da comparação. A sonda em memória acusou zero sites e os 50 testes da catraca e C1–C4 passaram intactos e mutados. Com `E → Chegada`, o reuso do kernel retornou `Entrada já registrada às 18:03`. Os RED de catálogo alterado exercem S/X. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:116–149,196–229` · `app/ponto/tests/test_dedup_retratada_c3.py:58–101`
- **BLOQUEIA 2 da ver4 curado na origem.** Dedup e reuso compartilham `resposta_batida_existente`. Fixar “Saída” no dedup de um kernel derrubou o subcaso correspondente. Fixar “Saída” em `ok` derrubou o subcaso correspondente de cada kernel e remover `rotulo_batida` derrubou o da triagem. Desligar `in`/`not in`/`match` fez quatro subcasos do selo falharem com `AssertionError not raised`. `app/api/views.py:531–534,783–789` · `app/api/views_core.py:517–520,777–783` · `app/ponto/services/resposta_batida.py:49–72` · `app/ponto/tests/test_dedup_retratada_c3.py:74–101` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:196–229`
- **Segundo juiz ativo no template alterado.** Em `/ponto/bater/`, `apto.html` seleciona, rotula e manda `S` quando há `turno_aberto`. O juiz já publica `tipo_sugerido=E` na volta do almoço com turno aberto. Os testes do juiz usam `E 07:02`, `S 12:01` e `12:30` para comprovar as duas premissas. O POST legado entrega `S` à porta. O rótulo selecionado ainda pode divergir do juiz mesmo sendo lido do catálogo. `app/ponto/urls.py:11` · `app/ponto/views.py:244–254,289–294,367–379` · `app/templates/ponto/triagem/apto.html:88–103,211–239` · `app/ponto/services/triagem_batida.py:198–204,698–712` · `app/core/juizes.py:215–219` · `app/ponto/tests/test_turno_aberto_de_marcos.py:50–59,90–98` 
- **Relógio offline sobrevivente.** A fila captura `timestamp_dispositivo` antes de concluir a gravação local. A v2 e `apto` leem um novo `Date()` depois do `await`. Se a transação cruzar a virada do minuto, o texto pode mostrar outra hora. A leitura já existia no lado anterior do delta. `app/static/pwa.js:107–122,143–147` · `app/templates/ponto/bater_ponto_v2.html:383–399` · `app/templates/ponto/triagem/apto.html:283–288`
- A sonda dos 50 usou `unittest.TestCase` no lugar de `django.test.SimpleTestCase`, trechos com dublês e aberturas em memória. Chromium, Django integrado, SQL e incidência em produção [nao verificado]. O teste Chromium renderiza a v2 sem `rotulos_batida` e exige contagem offline zero, portanto sua cobertura não inclui os novos textos offline nem `apto`. `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:35,167–181` · `app/ponto/tests/test_camera_alternativa_previa.py:144–158`

## 30/11 03:19 · sessao 4e25e75debbb · E4C-F8 · sonda · origem=Code

**1. Rodou segundo a saída raspada.** A árvore indicada como nova emitiu o JSON das empresas 2, 3 e 4 às 07:12 de 30/11/2026 em São Paulo. O trecho fornecido termina no JSON e não contém linha de erro. O código de saída efetivo, o hash da árvore executada e o rollback estão [nao verificado]. O envelope registra o código de saída na trilha. [bin/sonda_leitura.sh:249](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sonda_leitura.sh:249)

**2. `total_AUTO`, `itens_AUTO` e `batida_pks_AUTO` completa.** Valores do JSON fornecido. Conferência em produção [nao verificado].

```json
{
  "2": {"total_AUTO": 3, "itens_AUTO": 2, "batida_pks_AUTO": [168529, 168553, 168598]},
  "3": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []},
  "4": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []}
}
```

**3. `pergunta_pks_consulta_fonte2` por empresa.** Valores do JSON fornecido. Conferência em produção [nao verificado].

```json
{
  "2": [51350, 51682, 51683, 52312, 52313, 53231, 53232, 53971, 53972, 54688, 58661, 58803, 60953, 61270, 62790],
  "3": [],
  "4": []
}
```

**Comparação por PK com `r_velho.md`, nos dois sentidos.** Todas as diferenças abaixo são vazias nos trechos fornecidos. A comparação de `batida_pks_fonte2` está [nao verificado], pois o anexo velho só lista os PKs das perguntas da consulta. A cópia distingue a consulta de perguntas da busca das batidas correspondentes. [app/ponto/services/flip_auto.py:128](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/app/ponto/services/flip_auto.py:128)

| Empresa | AUTO só no velho | AUTO só no novo | Consulta fonte 2 só no velho | Consulta fonte 2 só no novo |
|---|---|---|---|---|
| 2 | `[]` | `[]` | `[]` | `[]` |
| 3 | `[]` | `[]` | `[]` | `[]` |
| 4 | `[]` | `[]` | `[]` | `[]` |

**4. `recusa_motivo_por_contagem` por empresa.** Valores do JSON fornecido. Conferência em produção [nao verificado].

```json
{
  "2": [
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51350, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51682, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51683, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52312, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52313, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53231, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53232, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53971, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53972, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 54688, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58661, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58803, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 60953, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 61270, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 62790, "total": 1}
  ],
  "3": [],
  "4": []
}
```

## 30/11 03:18 · sessao 0113e48ca18a · E4C-F8 · sonda · origem=Code

**1. Rodou segundo o anexo.** A sonda emitiu o JSON das três empresas. O anexo não contém linha de erro. O código de saída efetivo do envelope está [nao verificado]. [bin/sonda_leitura.sh:249](/home/ronald/codex_ws/6d43fe48ff020298dc59f145368c2e7cf08aa41a/bin/sonda_leitura.sh:249)

**2. `total_AUTO`, `itens_AUTO` e `batida_pks_AUTO` completa por empresa.** Transcrição do anexo [nao verificado].

```json
{
  "2": {"total_AUTO": 3, "itens_AUTO": 2, "batida_pks_AUTO": [168529, 168553, 168598]},
  "3": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []},
  "4": {"total_AUTO": 0, "itens_AUTO": 0, "batida_pks_AUTO": []}
}
```

**3. `pergunta_pks_consulta_fonte2` por empresa.** Transcrição do anexo [nao verificado].

```json
{
  "2": [51350, 51682, 51683, 52312, 52313, 53231, 53232, 53971, 53972, 54688, 58661, 58803, 60953, 61270, 62790],
  "3": [],
  "4": []
}
```

**4. `recusa_motivo_por_contagem` por empresa.** Transcrição do anexo [nao verificado].

```json
{
  "2": [
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51350, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51682, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 51683, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52312, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 52313, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53231, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53232, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53971, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 53972, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 54688, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58661, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 58803, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 60953, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 61270, "total": 1},
    {"codigo": "PARIDADE", "pergunta_pk_representante": 62790, "total": 1}
  ],
  "3": [],
  "4": []
}
```

## 30/11 03:03 · sessao 50fb13c46cf0 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

A tipo7 usa **`Batida.TIPO_CHOICES`** como autoridade do rótulo. Nos dois kernels, o dedup e o reuso da porta chegam a `resposta_batida_existente`. Com `S → Partida`, a mesma batida devolve **`Partida já registrada às 18:02`** pelas duas trajetórias. [ponto/models.py:12](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/models.py:12) · [api/views.py:534](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:534) · [api/views_core.py:520](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:520) · [ponto/tests/test_dedup_retratada_c3.py:74](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:74)

### Quem escreve e quem lê

| Status | Escritor e leitor |
|---|---|
| `ok` | `mensagem_batida_registrada` escreve o texto com o tipo e o horário da batida gravada. Os kernels publicam `mensagem` e a v2 a exibe. No POST HTML, a triagem projeta `rotulo_batida` e os templates leem esse campo. [resposta_batida.py:16](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:16) · [api/views.py:789](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:789) · [api/views_core.py:783](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:783) · [bater_ponto_v2.html:174](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:174) · [triagem_batida.py:760](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:760) · [apto.html:15](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:15) |
| `ja_registrada` | `resposta_batida_existente` escreve o payload que a v2 lê. Os dois dedups da API e o reuso da porta usam essa função. O dedup antecipado do formulário legado retorna `status` e `id`. [resposta_batida.py:49](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:49) · [triagem_batida.py:668](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:668) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) |
| `ignorada_intervalo` | A porta fornece o retrato da batida oposta. `resposta_se_colidiu` escreve a mensagem com o rótulo desse retrato e a v2 a exibe. A triagem legada escreve um aviso genérico sem rótulo de tipo. [registro_batida.py:175](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/registro_batida.py:175) · [resposta_batida.py:28](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:28) · [bater_ponto_v2.html:182](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [triagem_batida.py:717](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:717) |

O replay offline baixa a pendência pelo `id` local após um 2xx com JSON legível. O backlog identifica o APK como leitor do endpoint. O texto exibido no Android e no iOS é [nao verificado]. [static/pwa.js:153](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:153) · [docs/BACKLOG.md:2455](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/docs/BACKLOG.md:2455)

### RED-CERTO

Na tipo6, os três testes novos deram **12 falhas de subteste**. A saída registrou `AssertionError not raised` na catraca, `'Saída já registrada às 18:02' != 'Partida já registrada às 18:02'` nos dois dedups e a divergência equivalente na confirmação de batida nova. Na tipo7, **50 testes passaram**, incluindo os 45 de C1–C4. [Log e comando local](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:3) [nao verificado]

- **Injeções do laudo.** Recolocar `tipo_gravado = batida.tipo` seguido de `not in ('E', 'S')` e “Saída” fixa para `X` deu 3 falhas em C1–C4. Recolocar o ternário `Entrada/Saída` sobre o tipo local deu 8 falhas no serializador e 2 na triagem. A catraca acusou `1 site(s) ... excede teto 0` em cada injeção. [Log dos mutantes](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:58)
- **Regra compartilhada.** Restaurar o escritor fixo do dedup, um kernel por vez, derrubou o teste de paridade com a porta. Restaurar o literal em `ok`, um kernel por vez, ou remover `rotulo_batida` da triagem derrubou o teste de batida nova. [Log dos mutantes](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:66) [nao verificado]
- **Catraca.** Desligar a detecção de `in`/`not in` e `match`, retirar a triagem da varredura ampliada, apagar o rastreamento por desempacotamento ou apagar a captura de locais fez o teste novo falhar em cada mutante. [Log dos mutantes](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:71) [nao verificado]

Recorte Django `ponto api`, Chromium, SHA da cópia e certificação pelo Code e pelo opus [nao verificado]. Comando para a sessão rodar o recorte. [bin/suite.sh:26](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/bin/suite.sh:26) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 /home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/bin/suite.sh \ [nao verificado]
  --dir /home/ronald/wt-codex-tela-diz-tipo-do-toque-005710 --only "ponto api"
```

LEI-AKITA: origem=`Batida.TIPO_CHOICES` ([modelo](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/models.py:12)), testemunha=`S` às 18:02 com `Partida` nos dois caminhos ([C3](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:74)), RED=tipo6 e mutantes ([log](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/tela_diz_tipo7_red_certo.txt:3)), quem-mais-le=v2, triagem HTML e replay PWA ([v2](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:169), [triagem](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/triagem/apto.html:15), [replay](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:153)), juizes novos=0 ([serializador](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/resposta_batida.py:3)), padrao=[Single Writer Principle](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/docs/GLOSSARIO.md:12)

## 30/11 03:03 · sessao 64f7e2b294db · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

BLOQUEIA 9

1. **BLOQUEIA — o despacho valida texto e executa outro artefato.** Os literais `merge`, `deploy`, `opus`, `apply`, `--aplicar` e `push` são barrados no texto lido. Contraexemplo: um `lanca.sh` com `quem: codex` e `passo: verificador` chama um segundo script que faz o merge. O segundo arquivo fica fora da validação. Também é possível trocar o próprio `lanca.sh` entre a leitura e o Bash, pois sob a trava só se relê `PROXIMO.md`. A admissão depende da conduta do lançador. O selo D1 aceita um lançador que só grava recibo e sai. `bin/rc_sem_colher.py:136-139,510-536,553-579,611-618` · `bin/tests/test_rc_sem_colher.sh:997-1002,1043-1046`

2. **BLOQUEIA — o mesmo `PROXIMO.md` pode disparar Codex duas vezes.** A marca de idempotência é `<SHA-256 do texto do plano> <pasta da volta ou ->` em `logs/<OBRA>/.despacho`, gravada com `fsync` sob `flock` exclusivo não bloqueante da pasta da obra. O rc 2/75 apenda `-<hash>` e libera a reserva. Contraexemplo: um relance de rc 124 colhido usa o wrapper como verificador. O Codex chega a rodar e encontra `LIMITE`. O wrapper devolve 75 **depois** da execução e só publica `.rc` próprio para construtor. Na rodada seguinte, o rc 124 continua sendo o último, a reserva foi cancelada e o mesmo plano pode disparar de novo. D5/D5-2 também demonstram duas execuções do mesmo lançador, com recibo antes da primeira devolução. `bin/rc_sem_colher.py:176-192,553-589,603-634` · `bin/codex_admissao.py:93-100` · `bin/codex_pergunta.sh:96,718-735,985-989,1047-1056` · `bin/tests/test_rc_sem_colher.sh:997-1002,1062-1068`

3. **BLOQUEIA — a foto é compartilhada, as listas publicadas divergem.** As duas chamadas usam o mesmo `main`, a mesma passagem por `_obras_vivas` e as mesmas funções de lista. Contraexemplo J1: com `--sem-despacho`, OB-V aparece em `RC SEM COLHER`. Com despacho aceito, o filtro a retira. O mesmo conjunto de despachadas filtra `SEM PROXIMA`, `OCIOSA` e `PARADA`. A flag pula reserva, execução e marca no RELATO. A prova de `ESPERANDO` roda com `memoriza=False`. As escritas do carimbo e da trilha pertencem ao Stop. `bin/rc_sem_colher.py:411-425,702-725` · `bin/hook_stop_fila1.py:765-791,1713-1726,1790-1792` · `bin/tests/test_rc_sem_colher.sh:1152-1158`

4. **BLOQUEIA — faltam a cadência de dois minutos e o despertar descritos no contrato.** Contraexemplo: entre 12:00 e 12:10, sem evento Stop e sem nova entrada na `ESPERA_UNICA`, a configuração da cópia não executa o vigia. Um Stop às 12:02 consulta com `--sem-despacho` e deixa o aviso na trilha. Um rc que chega durante o laço encerra a espera e é listado, sem nova chamada ao juiz naquele comando. Dois Stops concorrentes também podem ler o mesmo carimbo vencido e ambos consultar, pois a leitura e a atualização ocorrem sem trava. A primeira lacuna do laudo procede. As portas atuais de `block` retêm o turno, e a regra manda que fila pendente só avise. `.claude/settings.json:3-10` · `bin/disjuntor.py:2144-2151` · `bin/hook_stop_fila1.py:1712-1727,1782-1794,1816-1825` · `CLAUDE.md:264-265,270-277`

5. **BLOQUEIA — falha do vigia altera o caminho do Stop.** Contraexemplo: `PAREI` válido, borda preenchida e carimbo expirado. Se o juiz demora 30 s, o Stop espera sincronamente e cai no `ALLOW` de falha aberta, pulando `_libera_zerando`. A borda antiga fica. Um carimbo que seja diretório provoca o mesmo desvio já na abertura. O `BACKLOG` ilegível continua bloqueando antes do vigia. Carimbo ausente é criado. Juiz `.py` ausente ou rc estranho chega como retorno não zero capturado e, se a chamada retorna normalmente, segue pela trilha e pelas portas anteriores. Esses ramos do vigia ficam sem JSON de bloqueio e sem stdout. `bin/hook_stop_fila1.py:143-153,696-703,1092-1097,1709-1727,1781-1802,1860-1864`

6. **BLOQUEIA — `OBRA PARADA` perde fatos exigidos pelo contrato.** Contraexemplo do item 5 do c7: OB-B está numa RAIAS válida, tem rc às 11:40 e só uma marca `11:43 superado`, sem job ou avanço às 12:00. A marca suprime `SEM COLHER` e `_colheita` a rejeita para `PARADA`. O outro recorte é de 24 h: uma OB-B não cabeça ainda na RAIAS, com pasta, rc e colheita de 25 h e sem avanço, some da foto. No caso normal, a regra usa o maior entre o fim do minuto da colheita e o mtime do marcador da volta, exige **mais** de 900 s, exclui pousada pelo juiz do Stop e retorna 3 quando lista com RAIAS válida. `bin/rc_sem_colher.py:119-127,195-249,255-264,302-308,475-506,725-745` · `bin/hook_stop_fila1.py:156-175`

7. **BLOQUEIA — `OBRA PARADA` pode acusar com job local vivo.** Contraexemplo: OB-B tem JSON de vaga e flock da vaga vivos, mas outra admissão segura `meta.lock`. `_lease_viva` devolve `False` sem sondar a vaga. Há também um caso no Stop: o orçamento pode provar `ESPERANDO` por `arquivo=` e gravar o mtime antes do vigia. O juiz filho relê a memória já atualizada, vê o mesmo mtime e perde a prova que acabou de liberar o Stop. Job de pista sem fato local fica do lado de listar, como previsto no c7. `bin/rc_sem_colher.py:57-59,392-425,471-472,501-506` · `bin/hook_stop_fila1.py:785-806,943-952,1466-1480,1774-1790`

8. **BLOQUEIA — o despacho síncrono ultrapassa o teto da espera.** O `timeout 300` começa depois do juiz. O juiz espera o Bash e o wrapper espera o Codex. Um lançador que retorna após 301 s já excede o teto, mesmo com resposta válida. A segunda pergunta do laudo procede. De `01:36:39` a `02:04:12` são **27 min 33 s**. Os timestamps originais e a duração ponta a ponta da `ESPERA_UNICA` ficam [nao verificado]. Se `r.md.lock` já existia, seu mtime tampouco prova o início da chamada, pois a aquisição abre em append sem atualizar o arquivo. O item 3 pede tratar 2/75. A interface atual entrega o rc final após a execução. `CLAUDE.md:339-351` · `bin/disjuntor.py:2144-2151` · `bin/rc_sem_colher.py:578-586` · `bin/codex_pergunta.sh:187-206,598-619,888-906,980-989,1085`

9. **BLOQUEIA — a colheita automática abre outro caminho de escrita no RELATO.** Contraexemplo: a sessão registra a mesma colheita enquanto o lançador roda. O juiz decide pela foto antiga e apenda outra linha ao fim, sem conferir a marca sob a trava. A linha ainda recebe a hora da entrada do juiz, embora seja publicada após o retorno. A ordem é trava da obra → lançador → trava exclusiva do diretório do RELATO, esta última sem prazo. Um titular de `app/docs` pode manter o juiz preso mesmo após o lançador sair. O escritor existente usa o mesmo inode, com aquisição limitada. `bin/rc_sem_colher.py:539-589,595-605,632-634,709-719` · `bin/disjuntor.py:254-270` · `app/core/esteira_vigia.py:834-860,915-927`

## FILA

- **Donos dos campos.** A sessão publica `PROXIMO.md` e `lanca.sh`. `_le_proximo` lê `quem`, `passo`, `lanca` e `rc`; `despacha` consome os quatro. `_reserva_e_lanca` escreve e lê `.despacho`. `_marca_despacho` escreve `colhido`; `marcas_datadas` lê as marcas para as listas e os relances. `pausar.sh` publica e retira a pausa; o juiz lê sua presença e recusa antes da reserva. Se a pausa é publicada entre essa leitura e o Bash, o juiz ainda inicia o lançador. O wrapper reconfere a pausa no ramo construtor. `bin/rc_sem_colher.py:71-92,145-158,176-192,539-634` · `bin/pausar.sh:39-52,63-71` · `bin/codex_pergunta.sh:539-552,598-605`
- **Donos da consulta e do aviso.** O Stop passa `--sem-despacho`; `main` interpreta a flag, calcula `paradas` e `despachados` e publica ambos em `--resumo`. Consumidor instalado desses contadores [nao verificado]. `_vigia_rc_sem_colher` é o único ponto de escrita do carimbo na cópia e lê seu mtime. `_prova_arquivo` lê seu inode para recusá-lo como prova. A decisão de cadência lê o relógio uma vez; a trilha lê outro horário para datar o registro. `main` escreve `VIGIA` via `_trilha`, e o selo lê esse rótulo. Leitor operacional do rótulo [nao verificado]. `bin/rc_sem_colher.py:702-725,736-745` · `bin/hook_stop_fila1.py:39-51,747-760,1704-1727,1790-1792` · `bin/tests/test_rc_sem_colher.sh:1140-1144`
- **Juízes, passo e fallbacks.** O Stop delega as listas ao juiz existente, que reutiliza as autoridades de fechamento, `ESPERANDO`, censo e vaga. A composição da dispensa por atividade aparece duas vezes, em `ociosas` e `_ocupada`, e pode sondar a mesma lease duas vezes numa chamada. `passo=` vem de `BACKLOG[3]`, normalizado e limitado a 80 caracteres, com fallback `SEM-LINHA`. Isso segue a fonte pedida pelo c7 no caso geral. No caso específico de sessão do v2 3(c), D8 declara `passo: merge` no plano e exige `passo=verificador devido` do BACKLOG. O selo fixa a leitura pela célula. Outro fallback relevante é `_rc_de` aceitar o primeiro número de um `.rc` sem `rc=N`, valor usado pelo despacho. `bin/rc_sem_colher.py:161-164,369-425,444-472,475-506,603-618` · `bin/tests/test_rc_sem_colher.sh:924-925,944-945,989-992`
- **Três mutantes.** `vigia-despacha` retira a flag e V4 cobra ausência de recibo, reserva e marca. `vigia-carimbo-prova` retira a exclusão do carimbo e V7 cobra a recusa da prova. `vigia-corta-saida` corta a cauda em 20 caracteres e V1 exige um prefixo mais longo, suficiente para matar esse corte. V1 só confere o prefixo, portanto um corte depois dele pode passar. O harness exige âncora única e `AssertionError`. São **0 `except` novos** no diff fornecido. Suíte integral, placar de mutantes, identidade Git do commit e do pai e medida de produção antes/depois [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1160-1189,1197-1216,1412-1420` · `bin/rc_sem_colher.py:539-589` · `bin/hook_stop_fila1.py:1709-1727,1863-1864`

## 30/11 03:03 · sessao 6e3298c98ce5 · - · - · origem=Ronald (tmux)

- O vigia depende de um evento Stop. Dez minutos sem Stop produzem zero consultas periódicas nesse caminho. Num Stop aos dois minutos, a flag permite consulta e trilha, sem despacho nem despertar. Dois Stops concorrentes que leiam o mesmo carimbo vencido consultam o juiz duas vezes. Confirmei essa execução em memória, sem escrever arquivos. `.claude/settings.json:3-9`, `bin/hook_stop_fila1.py:1709-1726,1788-1792`.
- O vigia espera o filho de forma síncrona por até 30 s. Quando há aviso, `_trilha` ainda chama Git com prazo próprio de 10 s. Timeout ou carimbo ilegível passam direto ao `ALLOW` de falha aberta e pulam o ESPERANDO, o PAREI e a atualização da borda. Confirmei em memória que timeout, rc estranho e juiz ausente deixam stdout vazio. Os dois últimos registram `VIGIA` e seguem o fluxo. BACKLOG ilegível ainda bloqueia antes do vigia. `bin/hook_stop_fila1.py:39-53,143-153,1669-1674,1713-1727,1782-1802,1860-1864`.
- O orçamento pode chamar `_esperando_uma_vez` antes do vigia e memorizar o avanço de `arquivo=`. O juiz então lê a memória deste Stop, perde a prova pela igualdade do mtime e pode acusar uma obra com espera provada. `bin/hook_stop_fila1.py:785-804,943-952,1466-1480,1774,1790`, `bin/rc_sem_colher.py:421-425,503-506`.
- O carimbo tem um ponto de escrita e leitura operacional, e também é lido para excluir prova por inode. Um hardlink preexistente do carimbo para o RELATO é aceito como arquivo regular. Vencidos os 120 s, o `ftruncate` apaga o conteúdo do inode antes da decisão de PAREI. `bin/hook_stop_fila1.py:696-703,747-760,1704-1723,1790-1794`.
- O despacho apenda a marca diretamente ao RELATO, somando uma porta de escrita à de `esteira_vigia`. A ordem é trava da obra, espera do filho, trava do diretório do RELATO sem prazo. Um detentor prolongado de `app/docs` prende o juiz mesmo após o filho concluir. Um escritor que leu a versão anterior e regrava sem flock, como `gerar_cortes.py`, pode apagar a nova marca. `bin/rc_sem_colher.py:539-589`, `bin/disjuntor.py:254-257`, `app/core/esteira_vigia.py:834-860`, `bin/gerar_cortes.py:117,136`.
- O bloqueio de duração procede. O `timeout 300` envolve só o laço posterior ao juiz, que aguarda o lançador e, transitivamente, o Codex. A diferença dos horários do laudo é 27m33s. A origem dos horários e o tempo ponta a ponta estão [nao verificado]. O mtime de uma trava já existente não prova o começo da chamada, pois o wrapper a abre por append e toma flock sem escrever nela. `CLAUDE.md:345-352`, `bin/disjuntor.py:2144-2151`, `bin/rc_sem_colher.py:578-579`, `bin/codex_pergunta.sh:187-206,888-906,948-989`.
- O mesmo plano pode lançar duas vezes se um verificador de leitura executar e o Codex retornar 2 sem produzir `.rc`. O wrapper normaliza 2 e 75 só no papel construtor. Um `relance rc 124` sobre o rc já colhido volta a passar mesmo com novos arquivos locais e, depois do `-hash`, pode lançar de novo. A condição é demonstrável no código. Ocorrência real [nao verificado]. `bin/codex_pergunta.sh:723-734,987-989,1059-1067,1085`, `bin/rc_sem_colher.py:567-582,603-608,620-634`.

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

_9469 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
