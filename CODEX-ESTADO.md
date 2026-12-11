# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 19:59** · publicado em **11/12/2026 20:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 19:59 · sessao 037e95f2203e · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval, preservar os casos sem prova e reconferir | onde: .claude/skills/cura-e-selos/SKILL.md:44

## 1. Conferência do aval

**DECIDIDO PELA LEI CLÁUSULA PÉTREA + L-105/L-107: opus em `wt-*`, pouso próprio e `bin/deploy.sh --sem-migrate` no mesmo ato do merge | contestavel.** `disjuntor.py` está na lista fechada, assim como o selo que o nomeia. A pétrea exige opus final completo. O merge exige `APROVA-DIFF` da árvore que pousa. A L-105 sustenta separar a obra do pacote de produto. A posição exata na fila viva e eventuais arquivos em disputa estão [nao verificado]. O BACKLOG da cópia ainda descreve o escopo anterior. (`CLAUDE.md:228–236`, `CLAUDE.md:280–287`, `bin/codex_pergunta.sh:293–302`, `.claude/skills/codex-e-agentes/SKILL.md:28–35`, `app/docs/LEIS.md:131–133`, `.claude/skills/raias-e-pouso/SKILL.md:17–19`, `app/docs/BACKLOG.md:2898`)

**DECIDIDO PELA LEI SIMPLIFICA-V3 + CODEX item 5: selos de host verdes e suíte inteira verde antes do opus final e do pouso | contestavel.** A dispensa de `x_aval.txt:1` diverge da regra escrita, que mantém suíte verde antes de todo pouso e exige a inteira antes do final. O diff só em `bin/` dá o escopo dos selos de host. A trava livre é outra condição, verificável com `bin/trava_teste.sh --quem`, e o retorno `livre` informa sobre o chamador da trava. O aval fornecido é hipótese de ordem e escopo pelo rito 0745. A lei já resolve a divergência, então cabe corrigir e reconferir. A dispensa da inteira exigiria autorização expressa conforme a PARADA 2. Recibo válido, trava livre e eventual corte posterior estão [nao verificado]. (`app/docs/CORTES.md:638`, `CLAUDE.md:153–161`, `CLAUDE.md:176–179`, `CLAUDE.md:191–213`, `.claude/skills/cura-e-selos/SKILL.md:38–51`, `bin/trava_teste.sh:14–41`, `bin/disjuntor.py:3564–3605`)

## 2. Contrato dos dois leitores

**2a. DECIDIDO PELA LEI P12 + LEI-AKITA 7–9: cauda sem prova de completude dá `None` com trilha | contestavel.** Um lançamento anterior ao recorte pode continuar vivo. `[]` afirmaria que nenhum agente está vivo. `None` preserva `nao sei`, mas hoje o Stop transforma os dois valores em conjunto vazio e omite o aviso `TaskStop`. A guarda de `/clear` também trata os dois como falsos e já documenta que `nao sei` não prende. Portanto, com o escopo de dois leitores, mantenha `lista | None`, devolva `None` para arquivo maior que `_CAUDA_BYTES` sem prova do prefixo e registre o motivo na trilha existente do disjuntor. O custo é perder o aviso `TaskStop` do Stop nessa leitura, inclusive para um agente que tenha lançamento visível na cauda. O B1 do `PreToolUse` mede o agente por outra chamada. Com arquivo inteiro legível, preserve as regex, a ordem dos lançamentos, a deduplicação e `[]` para ausência comprovada. (`bin/disjuntor.py:139`, `bin/disjuntor.py:220–231`, `bin/disjuntor.py:494–510`, `bin/disjuntor.py:515–542`, `bin/disjuntor.py:4232–4237`, `bin/hook_stop_fila1.py:1275–1285`, `bin/hook_stop_fila1.py:1715–1720`, `bin/tests/test_disjuntor.sh:295–309`, `CLAUDE.md:26–32`)

**2b. DECIDIDO PELA LEI P18 + PARADA 5: só registrar piso demonstrado e preservar a semeadura histórica pelo CLI | contestavel.** Há dois chamadores diretos de `_ler_transcript` na cópia. Os dois chamam `_marcos_do_transcript`. (`bin/orcamento_contexto.py:265–287`, `bin/orcamento_contexto.py:303–339`)

| Chamador | Evidência de que precisa |
|---|---|
| `piso_do_ciclo` | Para `compact`, o **último** `compact_boundary` e o primeiro turno do modelo depois dele. Para `clear`, o `/clear` nos primeiros 15 registros válidos do arquivo ou, se comprovadamente ausente, o primeiro turno do arquivo. A borda de orçamento atende Stop e `PreToolUse`. (`bin/orcamento_contexto.py:278–317`, `bin/hook_stop_fila1.py:1419–1426`, `bin/hook_stop_fila1.py:1645–1654`, `bin/hook_stop_fila1.py:1885–1887`) |
| `semear_pisos` | Todos os marcos elegíveis, inclusive os anteriores à cauda, e o primeiro turno de cada um. Entra por `--semear-pisos` e é chamado pelo selo C1. (`bin/orcamento_contexto.py:320–340`, `bin/orcamento_contexto.py:426–435`, `bin/tests/test_disjuntor.sh:172–178`) |

Na borda do hook, aceite o piso de `compact` quando a cauda contiver o último marco e o primeiro turno elegível comprovado. Marco fora da cauda, `clear` com início recortado ou primeiro turno sem `usage` positivo dão `None`. O hook mantém `piso_pendente` e não grava novo piso. O gatilho ainda pode usar um piso histórico já registrado. Em contraprova sintética na cópia, o piso integral de `120000` virou `190000` para `clear` e `None` para `compact` quando a cauda foi passada como se começasse no byte zero. O encaixe escolhido mantém a leitura histórica já existente exclusivamente no CLI. Uma semeadura limitada à cauda perderia marcos elegíveis. (`bin/orcamento_contexto.py:250–257`, `bin/orcamento_contexto.py:278–339`, `bin/hook_stop_fila1.py:1419–1427`, `bin/tests/test_disjuntor.sh:179–198`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`)

## 3. Selo `a78af99f9`

**DECIDIDO PELA LEI LEI-AKITA 5/8: ajustar o oráculo e repetir o RED/GREEN na mesma base | contestavel.** O shell está ausente da cópia. No anexo, o único vivo é lançado antes dos 16.000 registros de enchimento. Na cauda só ficam o lançamento e a morte de `a3333333`. O selo intacto executaria a função, mas reprovaria a implementação mínima pelo oráculo das linhas 45–48. (`CLAUDE.md:22–30`, `x_selo_agentes_em_fluxo_a78af99f9.sh:25–50`, `bin/orcamento_contexto.py:65`)

- **Linhas 6–10 e 15.** Atualizar a descrição e as referências dos chamadores. Manter `HOOK_STOP_RAIZ` para isolar eventual trilha e retirar a justificativa sobre o cursor. (`x_selo_agentes_em_fluxo_a78af99f9.sh:6–15`, `bin/hook_stop_fila1.py:1282`, `bin/hook_stop_fila1.py:1715`, `bin/disjuntor.py:220–228`)
- **Linhas 25–32 e 34–50.** Preservar o caso grande, esperar `None` e verificar o RSS antes da asserção semântica, para que o RED de memória tenha seu próprio motivo. Acrescentar um caso que caiba inteiro na janela e espere só `a2222222`, cobrindo entrega e morte. Manter a chamada à função real e os `49152` KiB como limite **do selo**. (`x_selo_agentes_em_fluxo_a78af99f9.sh:25–50`, `bin/disjuntor.py:494–510`)
- **RED na cópia.** Reproduzi o núcleo do selo com o fixture do anexo via pipe, substituindo só a abertura do arquivo. Em `90.848.910` bytes, a função real devolveu `['a2222222']` e acrescentou `152.448` KiB de RSS, acima de `49.152` KiB. Isso reproduz o defeito de memória na cópia. A execução do shell integral, o GREEN e a identidade Git do commit `a78af99f9` estão [nao verificado]. Os blobs dos dois leitores na cópia coincidem com os blobs-base indicados no diff. (`bin/disjuntor.py:494–510`, `x_selo_agentes_em_fluxo_a78af99f9.sh:16–50`, `x_v6_diff_2_leitores.diff`, índices `91c8db3d9` e `4d866c70f`)

## 4. Selos de host e RSS

**DECIDIDO PELA LEI LEI-AKITA 5/8 + INSTRUMENTO-SÓ-COM-EFEITO: rodar os 14 selos nomeados na cópia, mais o selo ajustado, e medir o processo do Stop real | contestavel.** A lista abaixo usa as menções literais a `disjuntor.py` ou `orcamento_contexto.py` em `bin/tests/`. Resultado dos selos [nao verificado]. (`x_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

| | | |
|---|---|---|
| `bin/tests/test_agente_no_modelo.sh:7` | `bin/tests/test_b3_solta_sozinho.sh:12` | `bin/tests/test_censo_antes_da_vaga.sh:16` |
| `bin/tests/test_codex_n_vagas.sh:29` | `bin/tests/test_codex_pergunta.sh:86` | `bin/tests/test_disco_estado.sh:576` |
| `bin/tests/test_disjuntor.sh:31` | `bin/tests/test_hook_esperando_com_prova.sh:199` | `bin/tests/test_hook_stop_borda.sh:661` |
| `bin/tests/test_mao_unica.sh:9` | `bin/tests/test_orcamento_contexto.sh:27` | `bin/tests/test_rc_sem_colher.sh:3` |
| `bin/tests/test_verificador_grava_so_laudo.sh:7` | `bin/tests/test_wrapper2_lista_fechada.sh:4` | |

No host, prefixar o **comando efetivo do Stop** com `/usr/bin/time -a -v -o /home/ronald/saas-hasner/logs/HOOK-STOP-9G-1012-1335/time_stop.log`, mantendo a cerca e o comando já ativos depois de `-o <arquivo>`. Deixar o harness disparar um Stop real com o `transcript_path` no stdin e registrar HEAD, hora, tamanho do transcript, `Maximum resident set size`, tempo e status. Para exercer os dois leitores, a amostra precisa alcançar a leitura de agentes e a avaliação com `piso_pendente`. O RELATO da cópia confirma o caminho histórico `logs/HOOK-STOP-9G-1012-1335/time_stop.log` e registra **1.870.008 kB, 3,43 s, exit 0** no antes. O log em si, a configuração efetiva no host e o depois estão [nao verificado]. (`.claude/settings.json:3–9`, `bin/hook_stop_fila1.py:1419–1426`, `bin/hook_stop_fila1.py:1715–1719`, `bin/hook_stop_fila1.py:1843–1851`, `app/docs/RELATO.md:1253`, `app/docs/RELATO.md:1261`)

## 5. Arquivos e recorte da v6

**DECIDIDO PELA LEI L-001/L-004 + MENOS-E-MAIS: dois leitores, um selo e a janela já existente de 4 MiB | contestavel.** (`app/docs/LEIS.md:59–63`, `CLAUDE.md:162–167`, `bin/orcamento_contexto.py:65`, `x_aval.txt:1`)

`ARQUIVOS: bin/disjuntor.py bin/orcamento_contexto.py bin/tests/test_disjuntor_agentes_em_fluxo.sh`

- **Cabe.** A abertura binária, `seek` ao fim, `ini = max(0, tam - nbytes)`, `seek(ini)` e `read(tam - ini)` de `le_cauda`. A leitura limitada ao tamanho observado evita trazer os bytes acrescentados depois do `seek`. Aplique-a só nos dois sítios e preserve a informação de que faltou prefixo. Do hunk de agentes, cabem as regex e a montagem dos IDs na ordem já usada. Coordenadas da v6 no lado `+`. (`x_v6_diff_2_leitores.diff`, `bin/disjuntor.py:574–583` e hunk `+608,175`; `bin/orcamento_contexto.py:119–136` da cópia)
- **Fica fora.** Cursor único, estado persistido, `Maquina`, `Leitura`, novos tetos, `TravaOcupada`, classe `Agentes` e sentinela. Também ficam fora as mudanças em `medir_b1`, B3, `ultima_fala`, juiz do aval, placar, eventos Codex, `medir_contexto`, `inicio_do_transcript` e a máquina de piso delegada ao disjuntor. Os dois caminhos exibidos no anexo são os leitores. O restante da árvore v6 está [nao verificado]. (`x_aval.txt:1`; `x_v6_diff_2_leitores.diff`, hunks de `bin/disjuntor.py` `+384,7`, `+468,131`, `+608,175`, `+805,75`, `+1187,31`, `+1223,111`, `+3151,7`, `+3707,11`, `+4705,46`, `+5135,43` e de `bin/orcamento_contexto.py` `+116,7`, `+156,23`, `+256,29`)

## BRIEF do construtor opus

- `PAPEL: construir` · `OBRA: HOOK-STOP-9G-1012-1335` · `model: opus` · `wt-*` sobre o HEAD. Abrir após a reconferência verde, quando exigível. (`CLAUDE.md:210–213`, `CLAUDE.md:228–235`, `CLAUDE.md:280–287`) [nao verificado]
- `ARQUIVOS: bin/disjuntor.py bin/orcamento_contexto.py bin/tests/test_disjuntor_agentes_em_fluxo.sh` (`x_aval.txt:1`)
- Reusar a janela de 4 MiB e o `seek` binário, ler só os bytes observados e desconsiderar o fragmento inicial. (`bin/orcamento_contexto.py:65`, `bin/orcamento_contexto.py:119–136`, `x_v6_diff_2_leitores.diff`, `bin/disjuntor.py:574–583` no lado `+`)
- Agentes com prefixo desconhecido dão `None` e motivo na trilha existente. Com arquivo inteiro, preservar ordem, deduplicação e o contrato `lista | None`. (`bin/disjuntor.py:220–231`, `bin/disjuntor.py:494–510`)
- Piso com marco ou primeiro turno incerto dá `None` e conserva a pendência. Preservar a semeadura integral no caminho do CLI. (`bin/orcamento_contexto.py:278–340`, `bin/orcamento_contexto.py:426–435`, `bin/hook_stop_fila1.py:1419–1426`)
- Provar RED de RSS na base e GREEN no diff. No selo, cobrir arquivo inteiro e lançamento anterior à cauda. Na prova P18, cobrir marco dentro e fora da cauda, `/clear` cujo início foi recortado e primeiro turno sem `usage`. (`x_selo_agentes_em_fluxo_a78af99f9.sh:25–50`, `bin/tests/test_disjuntor.sh:151–198`)
- Entregar selo ajustado e 14 selos de host verdes, pré-verificação Codex, inteira verde e opus final com `APROVA-DIFF` do diff que pousa. Commit com `LEI-AKITA`, `juizes novos=0` e `padrao=n/a (instrumento)`. (`CLAUDE.md:58–65`, `.claude/skills/cura-e-selos/SKILL.md:38–51`, `.claude/skills/codex-e-agentes/SKILL.md:28–35`)
- Pouso próprio com trava livre e `bin/deploy.sh --sem-migrate`. Fechar após o Stop real com RSS e trilha em `time_stop.log`, registrando o efeito e a hora no RELATO. (`x_aval.txt:1`, `app/docs/LEIS.md:131–133`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `app/docs/RELATO.md:1253`)

## 11/12 19:55 · sessao d13dae74a744 · INTERVALO-CADASTRADO-OVERRIDE-UMA-PAUSA · sonda · origem=Code

RESUMO: verde | proximo: registrar a saida simples e fechar a triagem | onde: CLAUDE.md:220 [nao verificado]

## 2. Quanto afeta?

A linha tipo `1` registrou **0 modelos divergentes** no cadastro consultado. As três linhas tipo `3` registraram os totais abaixo. Fonte dos números: dado raspado fornecido. Campos: `sonda.py:34–42` e `sonda.py:100–110` do anexo.

| Medida | 10/2026 | 11/2026 | Total |
|---|---:|---:|---:|
| Modelos divergentes com célula | 0 | 0 | 0 |
| Colaboradores distintos afetados | 0 | 0 | 0 |
| Colaborador-dias afetados | 0 | 0 | 0 |
| Colaborador-dias de trabalho afetados | 0 | 0 | 0 |
| Empresas afetadas com TXT vigente (K6) | 0 | 0 | 0 |
| Colaboradores afetados com linha de valor no TXT | 0 | 0 | 0 |

O K6 só é consultado para empresas com células afetadas. O total de empresas com TXT vigente no tenant e a existência de valores errados em exportações históricas ficam **[nao verificado]**. A saída fornecida chegou à linha de total e não apresenta erro. O código de saída do wrapper fica **[nao verificado]**. `sonda.py:59–86` e `sonda.py:100–110` do anexo, `app/folha/export.py:661–699`, `bin/sonda_leitura.sh:245–251`.

**Saída simples.** Com **0 colaboradores afetados** e **0 linhas de valor encontradas para os afetados**, registrar o resultado no RELATO e no BACKLOG e fechar a triagem. O recorte deixa **0 cadastros para corrigir** e **0 colaboradores para listar ao DP**. Para prevenção, a opção da MENOS-E-MAIS é uma trava em `TipoEscala.clean()` com aviso simples. `CLAUDE.md:162–167`, `CLAUDE.md:220–225`, `app/escala/models.py:347–353`.

## 11/12 19:55 · sessao 6be83606f5c3 · PAR-PELO-TURNO · construtor · origem=Code

**PAR-PELO-TURNO p17 ficou com três bloqueios.** A cópia contém as correções de B2, B3, B4 e B7, a parte de espelho e lavras históricas de B5 e os selos restaurados de B8. O laudo traz os comandos, os resultados e os leitores de cada sítio alterado. [Laudo p17](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1)

- **B1** depende de `calculador/alimentacao.py` para entregar a intra publicada à lavra oráculo e do selo SHA do Partido para cobrir a consulta pelo dia julgado. [Pendência B1](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:5)
- **B5** depende de `colaboradores/services/calendario.py` para levar o estado da decisão ao template. [Pendência B5](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:6)
- **Matriz B3** depende de ajustar a fixture de colisão em p3. Ela exige C9 numa figura que a L-084 exclui. [Falha da matriz](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:7)

Em memória, o C9 com pausa publicou **240 min pendentes** e autorizou **120 HE50 + 120 HE100** nas duas lavras, com os valores esperados no TXT. A L-132 confirmou **240 min em D e 300 em D+1**, com zero falta e DSR perdido em D+1. O pareador conserva a régua sem uma guarda de 11 h. [C9 até o TXT](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:104) · [L-132](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:15)

**Mutantes verificados em memória**

- **02** recoloca a pausa e o vão na HE. Caem os testes do 12×36 e do Partido. [Mutante B2](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:23) [nao verificado]
- **03** perde o DNA sem bordas, volta à comparação circular e suprime o aviso. Caem os testes de DNA e L-084. [Mutante B3](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:24) [nao verificado]
- **04** volta a fechar pelo teto diário acima de 26 h. Caem os três testes de envelope. [Mutante B4](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:25) [nao verificado]
- **05** projeta a ponta antes da grade final e volta a chamar a lavra separada de fechada. Caem os testes do espelho e das lavras históricas. [Mutante B5](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:26) [nao verificado]
- **07** devolve os fragmentos da ata. O teste legado volta de **419 para 778 min**. [Mutante B7](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:27) [nao verificado]
- **08** vaza HE50 com total zero e omite a ponta comum. Caem A6/A6b no mensal e no v3, e a composição C11. Os selos restaurados passaram na HEAD e ficaram vermelhos com o mutante. [Mutante B8](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:28)

Os seis módulos PAR em memória deram **60 verdes e uma falha em p3**. Os dois comandos Django pararam antes da coleta por falta de `django.core`. A integração com ORM e a certificação pelo Code e pelo Opus seguem [nao verificado]. [Execução](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:30)

## 11/12 19:54 · sessao bc1ac5d13d46 · CUSTO-DE-COORDENACAO · leitura · origem=Code

RESUMO: achado | proximo: recuperar os pacotes e confirmar slot de sobra antes da primeira chamada | onde: app/docs/BACKLOG.md:1996

### 1. Ordem e vagas

**DECIDIDO PELA LEI `app/docs/BACKLOG.md:8–9,1996` e `.claude/skills/fila-e-dossie/SKILL.md:16–35`: abrir SONDA e CONFERENTE antes do pouso, em série, somente com capacidade que sobrar depois dos passos prontos de maior prioridade | contestavel**

- O “já” do 1955 é hipótese de ordem. O topo da cópia prioriza PAR, INTERVALO e FOLHA até o pouso e dá a primeira sobra à CADEIA-DO-CONTRATO-20 quando despachável. O dado inclui TOLERÂNCIA no comboio cujo pouso libera o CONSTRUTOR. Antes de cada chamada, o Code confere a fila viva, despacha os passos prioritários prontos e usa a sobra para o canário. Se o comboio ganhar um passo pronto durante uma chamada, ele tem precedência na próxima abertura. A VAGA-NUNCA-OCIOSA inclui leitura, sonda e verificação e protege o trabalho em voo. Fila, ocupação e sobra de agora **[nao verificado]**. (`x_aval.txt:2`, `CLAUDE.md:191–198`, `app/docs/BACKLOG.md:1996`, `.claude/skills/fila-e-dossie/SKILL.md:16–35`)
- **Sim, uma chamada pode ocupar um slot que o comboio usaria.** Com o mesmo `LOGD`, os papéis disputam `slot.gate` e `slot.N` no mesmo teto de execução, cujo default é seis. A leitura pode segurar o gate enquanto espera um slot. A lease de construtor é separada, com quatro vagas na configuração da cópia. O portão de horário e `/health/` é acionado na admissão de um construtor quando já há outro construtor vivo. SONDA e CONFERENTE passam pelo gate comum de execução. (`bin/codex_pergunta.sh:129–144,167,482,710–735,931–969`, `bin/codex_vagas.conf:1`)
- A cota semanal é compartilhada na mesma conta Pro. O orçamento interno só avisa no ESTADO. Se o CLI devolver limite reconhecido pelo wrapper, registrar `75 LIMITE` como rodada indisponível para aquele modelo. Saldo e débito efetivos **[nao verificado]**. L-117 rege a criação de lei, L-126 e o corte de vagas regem a construção, e L-105 preserva o pouso da raia verde. A ordem e o uso da sobra já têm regra escrita. (`.claude/skills/codex-e-agentes/SKILL.md:16–20`, `.claude/skills/paradas-e-avais/SKILL.md:11–17`, `bin/codex_pergunta.sh:1142–1156`, `app/docs/LEIS.md:131,138,147`, `app/docs/CORTES.md:627`)

### 2. Via e envelope

**DECIDIDO PELA LEI `.claude/skills/codex-e-agentes/SKILL.md:16–20,38–40`: manter `bin/codex_pergunta.sh` intacto e usar shim de `codex` no `PATH` só do ensaio, alterando somente modelo e esforço | contestavel**

O `codex exec -m` do 1955 descreve a seleção que o shim faz dentro da chamada do wrapper. Para os dois braços, usar o arquivo de leitura do hash original que o wrapper usa em `~/codex_ws/<hash>`, sem worktree de construtor, pista ou VM. Se “sem cópia” também impedir criar esse arquivo de leitura, confirmar que ele já existe, pois o wrapper o materializa por `git archive` quando falta. (`x_aval.txt:2`, `x_laudo_1915.md:3,64,67`, `app/docs/PROMPTS.md:1680–1681`, `bin/codex_pergunta.sh:853–869,1021–1022,1085–1088`)

**DECIDIDO PELA LEI `.claude/skills/codex-e-agentes/SKILL.md:16–20` e `app/docs/BACKLOG.md:1194`: usar `CODEX_OBRA=CANARIO-MODELO`, `CODEX_PAPEL=sonda` e `--sonda <script-original.py>` para as 13 sondas em cada um dos dois modelos, uma chamada por vez e na sobra da fila | contestavel**

O wrapper roda `bin/sonda_leitura.sh` pelo Code, contra PROD por padrão. O Python roda com a role `leitor` e a árvore montada em leitura. Só a saída raspada chega ao modelo. Falha de envelope ou raspagem dá `rc=4` antes do CLI. As leis lidas permitem as 26 consultas de leitura por essa via. A L-077 veda POST de produção e a trava de um run por banco trata de `juliani_db_test`. O envelope existente mantém credencial, grants e trilha de operação. O gate de slots vem **depois** da consulta, então a checagem de sobra deve preceder o lançamento. Carga e duração das 26 em PROD **[nao verificado]**. (`x_aval.txt:2`, `app/docs/LEIS.md:104`, `CLAUDE.md:142–149`, `bin/sonda_leitura.sh:54–59,115–193,232–250`, `bin/codex_pergunta.sh:872–884,914–969`)

### 3. Antes da primeira chamada

1. **Comum.** Confirmar o registro da fatia sob CUSTO-DE-COORDENACAO no BACKLOG vivo, a fila e a sobra. Validar no lançamento normal o modelo e esforço efetivos, o sandbox `read-only` e o cpuset. Esses estados vivos estão **[nao verificado]**. (`CLAUDE.md:258–264`, `.claude/skills/fila-e-dossie/SKILL.md:16–35`, `app/docs/BACKLOG.md:2420`, `x_laudo_1915.md:64`, `bin/codex_pergunta.sh:1021–1022,1085–1088`)
2. **SONDA.** Recuperar os 13 pacotes de `entrada_vivas/sondas_m1`: `q.md`, hash, script e parâmetros originais, anexos, evidência raspada usada e resposta aceita do Sol. Congelar o gabarito fora do prompt. Conferir o dado efetivamente entregue aos dois modelos contra o original, inclusive o corte de 300 KB. Se o dado mudou e a equivalência ficou sem prova, marcar a comparação **[nao verificado]**. (`x_aval.txt:2`, `x_laudo_1915.md:63–65`, `app/docs/PROMPTS.md:1680`, `bin/codex_pergunta.sh:872–910`)
3. **CONFERENTE.** Partir dos 43 registros e dos cinco controles já selecionados no 1915. Recuperar para cada rodada o aval literal, `q.md`, `r.md`, hash, papel e anexos efetivamente usados, mais a aceitação do veredito. Resolver os vínculos pendentes e deduplicar por chamada e recorte para fechar o `N` reproduzível. Os cinco verdes ainda precisam de comprovação pelo pacote. (`x_laudo_1915.md:7–33,67`, `bin/codex_pergunta.sh:795–798`, `bin/disjuntor.py:3564–3574`)
4. **Três pontos cegos.** Em C7, separar a conferência do 1913 da eventual chamada do 0845 e recuperar a evidência da data. Em INTERVALO 0905, localizar a conferência original e a L-031 que ela recebeu, usando o 0912 para verificar a correção. Em B2–B4, recuperar `contrato_2224`, seus 11 anexos, a chamada que deixou passar a referência e a correção literal aceita. Fechar o gabarito pelo que era demonstrável em cada rodada. Esforço de Terra e Luna no CONFERENTE **[nao verificado]**. (`x_laudo_1915.md:37–50,67`, `x_pontos_cegos.txt:3–17`)

### 4. Delta do brief pré-comboio

- Abrir (1) e (3) conforme cada pacote estiver pronto, com **uma chamada total do canário por vez** e conferência de sobra a cada abertura. (2) só após o pouso de PAR + INTERVALO + TOLERÂNCIA + FOLHA. (`x_aval.txt:2`, `app/docs/BACKLOG.md:1996`, `.claude/skills/fila-e-dossie/SKILL.md:22–35`)
- Wrapper, gate e trilha comuns. Script, shim e artefatos do ensaio sob `logs/CANARIO-MODELO/`. Zero mecanismo novo em produção. (`x_aval.txt:2`, `CLAUDE.md:162–167`, `bin/codex_pergunta.sh:167–173,914–969`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)
- (1) `sonda` via `--sonda`, Luna 6 e Terra 6.1 em `medium`, 13 casos por modelo, Sol aceito reservado à correção. (`x_aval.txt:2`, `x_laudo_1915.md:63–65`)
- (3) Repetir no papel de leitura original, com Sol 6.2 `high` e `medium`, Terra 6.1 e Luna 6. Fixar no manifesto os esforços apurados antes de rodar. Code corrige às cegas e Ronald arbitra equivalências e achados novos. (`x_aval.txt:2`, `x_laudo_1915.md:45–50,67`)
- Colher modelo/esforço, rodada, tokens pelo último total acumulado do `thread_id`, tempo, voltas, acertos e falsos alarmes. Publicar os três pontos cegos por modelo e os falsos alarmes nos cinco controles. (`x_laudo_1915.md:47–50,68–69`, `bin/codex_limite_estado.py:185–212`)
- Publicar a parcial de (1)+(3) em `logs/CANARIO-MODELO/r.md` com a primeira linha `RESUMO:`. A entrega é a medição, sem recibo de aval vivo, recomendação de troca ou pouso. (`x_aval.txt:2`, `x_laudo_1915.md:57,69`, `.claude/skills/codex-e-agentes/SKILL.md:59`, `bin/disjuntor.py:3564–3574`)

## 11/12 19:51 · sessao 3c4f1cf0b652 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o censo do item 4 para incluir o comando supra_juiz | onde: app/ponto/management/commands/supra_juiz.py:118

O item 4 exige que os dois comandos usem a mesma porta de adesão. O único sítio de produção fora do censo identificado é `app/ponto/management/commands/supra_juiz.py`. O comando importa `primeira_batida` na linha 69 e calcula o piso nas linhas 118–119. O arquivo listado no censo, `app/ponto/supra_juiz.py`, recebe o piso já calculado para classificar a célula. `app/ponto/management/commands/supra_juiz.py:69,118–119,190` · `app/ponto/supra_juiz.py:227–229,314` · `x_laco_a6_r.md`, delta item 4.

Apliquei a parada do censo antes de editar. A cura, o commit e as provas da a7 ficaram pendentes. Nenhum teste foi executado nesta volta. Contagem de aprovados, falhas restantes, verificação de mão única e baixa de 4 para 0 [nao verificado]. [nao verificado]

## Mutantes

Aplicação e execução dos mutantes [nao verificado].

```text
RESTO-35 A7: ler o dia julgado no DIFF, na autópsia, na adesão e na grade

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
quem-mais-le: DIFF padrão e --colab, E6 piso, cartório, retroativo de furos, alarme do supra-juiz e reconciliador da grade
LEI-AKITA: origem=leitores do dia julgado, testemunha=juiz de turnos e mapa de períodos por identidade, RED=pendente, padrao=n/a (instrumento)
```

## 11/12 19:51 · sessao 20d2891c257b · INTERVALO-CADASTRADO-OVERRIDE-UMA-PAUSA · leitura · origem=Code

RESUMO: achado | proximo: medir 10 e 11/2026 com a sonda antes de abrir obra | onde: app/ponto/juiz_batida.py:162

## 1. Já faz?

**O defeito no juiz está confirmado.** `TipoEscala.pausas_do_dia(dia)` devolve o par do override. Com uma única pausa, o juiz pula a soma e lê o par padrão do modelo. No exemplo, devolve `(60, 'janela declarada')` para uma pausa de 30 min. O `except Exception` efetivo está nas linhas 160–161. Uma falha ao ler as pausas cai silenciosamente no mesmo caminho do padrão. `app/escala/models.py:298–308`, `app/escala/models.py:335–345`, `app/ponto/juiz_batida.py:156–180`.

**O `clean` barra o exemplo 08–17 com 30 min, mas aceita a classe do defeito.** A validação calcula o piso pelo horário de cada override. Para 08–17, exige 60 min. Para 08–14, aceita 30 min mesmo quando o par padrão é de 60. Conferi em memória com as funções extraídas da cópia: no segundo caso, o `clean` aceitou e o juiz devolveu 60. Um override com par `hii/hfi` faz o `save()` derivar modo fixo. `app/escala/models.py:17–21`, `app/escala/models.py:347–353`, `app/escala/models.py:593–602`, `app/escala/models.py:692–705`, `app/escala/models.py:790–799`.

**O previsto já lê a pausa do dia.** Ele lê as pausas pelo vínculo, usando o DNA da célula quando disponível, e as desconta da jornada. O motor também pode usar os pares batidos vindos da ata. Já o **mínimo cadastrado do motor** vem do juiz chamado sem data no construtor. Depois, `_intra_minima` usa o perfil, quando definido, ou o maior valor entre esse cadastro e o piso do dia. Portanto, acertar o previsto ou a pausa batida não demonstra que o mínimo cadastrado esteja certo. `app/escala/models.py:1193–1219`, `app/escala/utils.py:2452–2481`, `app/ponto/motor_calculo_v2.py:664`, `app/ponto/motor_calculo_v2.py:737–769`, `app/ponto/motor_calculo_v2.py:934–950`, `app/ponto/motor_calculo_v2.py:2077–2084`.

## 2. Quanto afeta?

**10 e 11/2026:** quantidade de modelos, colaboradores, dias e dinheiro errado já exportado **[nao verificado]**. A sonda foi conferida com dados simulados em memória. Execução no tenant **[nao verificado]**. A entrada da obra depende dessa medida. Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída prevista é correção de cadastro ou lista ao DP. `CLAUDE.md:220–225`.

A sonda compara o override vigente no cadastro com o valor que o juiz usa quando descarta a pausa única: primeiro par escalar positivo, depois duração declarada. Conta células pelo vínculo que responde no dia e pela janela de cada empresa. O total de dias é em **colaborador-dia**, com datas distintas e células de trabalho também informadas. A competência 09 fica fora da seleção. Um dia civil de setembro pode pertencer à competência 10. `app/ponto/juiz_batida.py:162–180`, `app/escala/alimentacao.py:240–298`, `app/escala/models.py:1844–1848`, `app/ponto/janelas.py:22–33`, `app/folha/export.py:47–51`.

O K6 informa se a empresa tem TXT vigente naquela competência. A sonda também procura linhas de valor no TXT pela matrícula **atual** do colaborador e imprime só o PK. Esse cruzamento indica presença no TXT. A correspondência histórica da matrícula e eventual valor errado continuam **[nao verificado]**. `app/folha/export.py:224–255`, `app/folha/export.py:661–699`, `app/folha/export.py:829–849`, `app/folha/models.py:75–86`.

Saída numérica, por tipo de linha. O wrapper já carrega Django no schema `juliani`. `bin/sonda_leitura.sh:235–241`.

| Tipo | Campos após o tipo |
|---|---|
| `1` | ano, quantidade de modelos divergentes, PKs dos modelos |
| `2` | ano, PK do modelo, dia da semana (`0` = segunda), minutos padrão, minutos do override |
| `3` | ano, mês (`0` = total de 10 e 11), modelos com célula, colabs distintos, colaborador-dias, datas distintas, colaborador-dias de trabalho, colabs em empresa com TXT vigente, colabs com linha de valor encontrada |
| `4` | ano, mês, PK da empresa, entrega K6 (`0` ou `1`), PK do TXT (`0` se ausente), colaborador-dias, quantidade de colabs, PKs dos colabs |
| `5` | ano, mês, PK da empresa, PK do TXT, quantidade de colabs com linha de valor encontrada, PKs desses colabs |

```python
# INTERVALO-CADASTRADO-OVERRIDE-UMA-PAUSA
from collections import namedtuple
from datetime import date, timedelta

from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import escalas_do_periodo_por_colab, vinculo_do_dia
from escala.models import CelulaDia, TipoEscala
from folha.export import competencia_entregue, janela_competencia, partes_da_linha

ANO = 2026
MESES = (10, 11)
Exposicao = namedtuple("Exposicao", "celula modelo_pk txt_pk no_txt")


def duracao(inicio, fim):
    return (fim.hour * 60 + fim.minute - inicio.hour * 60 - inicio.minute) % 1440


def matriculas_com_valor(txt, mes):
    linhas = txt.conteudo.splitlines()
    if len(linhas) != txt.total_linhas:
        raise ValueError((txt.pk, len(linhas), txt.total_linhas))
    competencia = f"{ANO}{mes:02d}"
    matriculas = set()
    for numero, linha in enumerate(linhas, 1):
        item = partes_da_linha(linha)
        if item is None:
            raise ValueError((txt.pk, numero))
        if item["reg"] == "10" and item["competencia"] == competencia and item["valor"]:
            matriculas.add(item["matricula"])
    return matriculas


def resumo(mes, linhas):
    print(3, ANO, mes,
          len({l.modelo_pk for l in linhas}),
          len({l.celula.colaborador_id for l in linhas}),
          len(linhas),
          len({l.celula.data for l in linhas}),
          sum(l.celula.trabalha is True for l in linhas),
          len({l.celula.colaborador_id for l in linhas if l.txt_pk}),
          len({l.celula.colaborador_id for l in linhas if l.no_txt}))


divergencias = {}
semana = [date(ANO, 10, 1) + timedelta(days=i) for i in range(7)]
for te in TipoEscala.objects.filter(horarios_por_dia__isnull=False).iterator():
    inicio, fim = te.hora_inicio_intervalo, te.hora_fim_intervalo
    padrao = (duracao(inicio, fim) if inicio and fim else 0) or (te.intervalo_duracao_min or 0)
    for dia in semana:
        if not te._override_do_dia(dia):
            continue
        pausas = te.pausas_do_dia(dia)
        if len(pausas) == 1:
            minutos = duracao(*pausas[0])
            if minutos and minutos != padrao:
                divergencias[te.pk, dia.weekday()] = (padrao, minutos)

por_mes = {mes: [] for mes in MESES}
empresas_com_celula = []
if divergencias:
    for empresa in Empresa.objects.only("dia_inicio_competencia").order_by("pk"):
        for mes in MESES:
            inicio, fim = janela_competencia(empresa, mes, ANO)
            celulas = list(CelulaDia.objects.filter(
                colaborador__empresa_id=empresa.pk, data__range=(inicio, fim),
            ).only("colaborador", "data", "escala_geradora", "trabalha").order_by())
            por_chave = {(c.colaborador_id, c.data): c for c in celulas}
            vinculos = escalas_do_periodo_por_colab(
                {c.colaborador_id for c in celulas}, inicio, fim,
                mais={c.escala_geradora_id for c in celulas},
            )
            grupo = []
            for (cid, dia), celula in por_chave.items():
                ec = vinculo_do_dia(cid, dia, vinculos.get(cid, ()), celulas=por_chave)
                if ec and (ec.tipo_escala_id, dia.weekday()) in divergencias:
                    grupo.append((celula, ec.tipo_escala_id))
            if not grupo:
                continue

            ids = sorted({c.colaborador_id for c, _ in grupo})
            txt = competencia_entregue(empresa.pk, mes, ANO, registro=True)
            txt_pk = txt.pk if txt is not None else 0
            no_txt = set()
            if txt is not None:
                matriculas = matriculas_com_valor(txt, mes)
                no_txt = {
                    cid for cid, codigo in Colaborador.objects.filter(pk__in=ids)
                    .values_list("pk", "codigo_dominio")
                    if (codigo or "").strip() and codigo.strip().zfill(10) in matriculas
                }
            por_mes[mes].extend(
                Exposicao(c, modelo_pk, txt_pk, c.colaborador_id in no_txt)
                for c, modelo_pk in grupo
            )
            empresas_com_celula.append(
                (mes, empresa.pk, txt_pk, len(grupo), ids, sorted(no_txt))
            )

modelos = sorted({pk for pk, _ in divergencias})
print(1, ANO, len(modelos), *modelos)
for (pk, weekday), (padrao, minutos) in sorted(divergencias.items()):
    print(2, ANO, pk, weekday, padrao, minutos)
for mes in MESES:
    resumo(mes, por_mes[mes])
resumo(0, [linha for mes in MESES for linha in por_mes[mes]])
for mes, empresa_pk, txt_pk, dias, ids, no_txt in sorted(empresas_com_celula):
    print(4, ANO, mes, empresa_pk, int(bool(txt_pk)), txt_pk, dias, len(ids), *ids)
    if txt_pk:
        print(5, ANO, mes, empresa_pk, txt_pk, len(no_txt), *no_txt)
```

## 3. Cabe na origem?

**Sim, para a chamada com data.** O juiz existente já recebe `dia` e a soma já funciona para um par. Aceitar uma única pausa positiva quando o dia é explícito corrige o retorno de 60 para 30 no exemplo. A troca global de `> 1` por `>= 1` também faria os leitores sem data adotarem a pausa única **do dia da execução**. Conferi esse efeito em memória. Isso é insuficiente para corrigir o cálculo por dia no motor, cujo construtor chama o juiz sem data e guarda um único mínimo cadastrado. O ajuste local cabe no juiz existente. Se a medida demonstrar que é preciso mudar a leitura diária do mínimo **no motor**, editar esse arquivo exige `!`. `app/ponto/juiz_batida.py:145–180`, `app/ponto/motor_calculo_v2.py:934–950`, `app/ponto/motor_calculo_v2.py:2077–2084`, `CLAUDE.md:162–167`, `CLAUDE.md:176–190`.

| Leitor | Efeito da troca global |
|---|---|
| `MotorBase.__init__` | Pode carregar 30 em vez de 60 para toda a instância quando o weekday de hoje tem esse override. O mínimo efetivo ainda passa pelo perfil ou pelo piso. `app/ponto/motor_calculo_v2.py:934–950`, `app/ponto/motor_calculo_v2.py:2077–2084` |
| `calculador/periodo.regua_do_dia` | Recebe `dia`, mas chama o juiz sem passá-lo. O campo `intra_cadastrada_min` pode mudar pelo weekday de hoje. O mínimo da régua também considera o intervalo declarado do dia e o piso. `app/ponto/calculador/periodo.py:195–208`, `app/ponto/calculador/periodo.py:510–517` |
| `calculador/alimentacao` | Também chama sem data, inclusive após resolver o vínculo do dia. O número vai para `regras.do_dia` como `intra_cadastrada_min`. `app/ponto/calculador/alimentacao.py:471`, `app/ponto/calculador/alimentacao.py:570–579`, `app/ponto/calculador/alimentacao.py:600–606` |
| `diff_calculador` | Chama sem data e atribui o resultado a `_cad_min`, variável local sem uso posterior. `app/ponto/management/commands/diff_calculador.py:163–170` |
| `juiz_batida.py:367` | Chama sem data. O número alimenta `cadastrado_min` e a pausa preassinalada quando falta batida. Com as duas batidas, os minutos saem da ata. `app/ponto/juiz_batida.py:366–398`, `app/ponto/juiz_batida.py:425–430` |
| `juiz_batida.py:409` | Passa `celula.data`, mas só entra nesse ramo com DNA de intervalo livre e sem marcos de pausa. O override com par completo salvo normalmente é fixo. `app/ponto/juiz_batida.py:399–419`, `app/escala/models.py:335–345`, `app/escala/models.py:790–799` |
| `folha/export.py:1264` | É uma menção no docstring. O retentor chama `periodos_do_dia(c, None)` e decide pelas pontas e lâmpadas apagadas. Usa os papéis da ata. `app/folha/export.py:1264–1281` |

O `except Exception` continua capaz de mascarar um erro de leitura independentemente da condição de tamanho. A guarda de 09/2026 consta na cópia. A decisão de abrir obra fica pendente da contagem e da evidência financeira de 10 e 11. `app/ponto/juiz_batida.py:156–162`, `app/ponto/services/fechamento.py:37–45`, `CLAUDE.md:220–225`.

## 11/12 19:51 · sessao 492df6257b86 · - · - · origem=Ronald (tmux)

B3 e B4 implementados. O pareador preserva o DNA sem bordas, aplica a L-084 com os marcos ancorados no dia julgado e mantém o envelope de 26 h nos dois fechamentos tardios. O aviso cadastral chega à lista C12. `app/ponto/turnos.py:1057` · `app/ponto/turnos.py:1150` · `app/ponto/turnos.py:1531` · `app/ponto/motor_calculo_v2.py:1851` · `app/ponto/tests/test_par_pelo_turno_p17.py:105`

Em memória, os seis testes deram 12 falhas de asserção na HEAD e passaram na candidata. O mutante 03 devolveu o C9 indevido e suprimiu o aviso. O mutante 04 voltou a fechar acima de 26 h. Ambos caíram sem erros. Os seis controles de virada de p1 passaram, incluindo 240/300. Integração Django e ORM [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p17.py:26` · `app/mutantes_p17/03-dna-e-l084.patch:1` · `app/mutantes_p17/04-fechos-tardios.patch:1` · `app/ponto/tests/test_par_pelo_turno_p1.py:389`

A matriz ainda tem um vermelho fora do censo. O p3 espera C9 para `20E–04:59S+1` com cadastro `04:00–04:30` em D, embora ambas as pontas estejam longe pela L-084. A porta autorizada usa `06E`, que preserva a coincidência das duas saídas às 04:59 e o recorte comum de 29 minutos. `app/ponto/tests/test_par_pelo_turno_p3.py:114` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1219`

## 11/12 19:48 · sessao 2f48d70a81de · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: Code conferir a decisão e despachar RESTO-35 A a7 | onde: app/ponto/management/commands/diff_calculador.py:310

**DECIDIDO PELA LEI L-025, L-085, L-099 e LEI-AKITA 1–2: (i) CONTINUAR com o mesmo escopo | contestável.** O LAÇO disparou com o mesmo `onde` e 4 → 4. Os quatro bloqueios têm cura nos leitores e nas portas existentes. O erro do DIFF padrão aparece sem executar o motor, portanto a suspensão integral do item 1 no brief a6 excede o `!`. O Code confere a decisão antes de abrir a a7. `x_verif_a2_r.md:1` · `x_verif_a6_r.md:1,7,9` · `x_brief_a6.md:1` · `CLAUDE.md:191–208` · `app/docs/LEIS.md:76,117,122,138`

A cópia contém os blobs de partida do patch para DIFF (`e52e06522`), adesão (`4be02a6a3`) e grade (`9c3c738d7`). A linha 310 do resumo é a referência da candidata no laudo. Os 228 testes e o recibo final de mutantes vêm dos anexos. Identidade Git da candidata, reexecução independente da suite e efeito em produção [nao verificado]. `x_diff_codigo.patch:1` · `x_verif_a6_r.md:1,3` · `x_red_a6.txt:1–10` · `app/ponto/management/commands/diff_calculador.py:308–311` · `app/ponto/services/adesao.py:31–45` · `app/ponto/management/commands/reconciliar_grade.py:84–90`

### Limites da fatia

O BACKLOG da cópia registra o pouso de `1bed50241`. O aval posterior o qualifica como parcial e mantém a mãe viva com 49 sítios restantes. O RESTO-35 conserva inclusive o P13. A divisão de donos já dada põe `motor_calculo_v2.py:2663` com **MOTOR-LE-O-TURNO nº 37** e `:2691` com **VAO-DA-JORNADA-JUIZ nº 38**, para escrita só após o comboio. A remoção do ramo civil de `InsumosDoDono` segue no pouso próprio de **APOSENTA-ORACULO**, com o censo dos chamadores. A projeção de folga do DIFF pode exigir a chave no caminho que já tem mapa, sem antecipar a migração geral de `DiaPago._dia_de` atribuída ao MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:1913,2379,2510` · `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:2` · `x_aval_aposenta.txt:1` · `app/ponto/management/commands/e6_oraculo.py:153` · `app/ponto/services/dia_pago.py:122–132` · `app/ponto/calculador/alimentacao.py:370–404`

O veto literal a **meia migração** em `BACKLOG.md:2504` é da COMPETENCIA-PAGA-UM-JUIZ. Para esta obra, o critério é o da própria catraca: sítio `J` vivo mantém a célula vermelha. A baixa dos quatro bloqueios da a7 e o aceite da mãe são contagens distintas. O aceite da mãe exige `DIVIDA_DIA_DA_BATIDA = 0` e a célula verde no mesmo commit de integração. `app/docs/BACKLOG.md:1913,2504` · `app/ponto/tests/test_contract_no_batida_date.py:446,576–577` · `app/core/contratos_estruturais.py:224–231` · `x_aval_1750.txt:1`

### MENOS-E-MAIS e ENTRADA-DE-OBRA

| Bloqueio | Já faz? Quanto afeta? Cabe na origem? |
|---|---|
| **1. DIFF** | O juiz já dá **20/11** ao par de **120 min** que o padrão põe em **21/11**. `--colab` ainda perde uma entrada de duas com o mesmo instante, e a projeção isolada aceita redatação civil. Colabs e dias em produção [nao verificado]. Retirar a atribuição civil do DIFF e a chave por instante do `MAPA`. A origem é a resposta já disponível do juiz ou o mapa por identidade, conforme o lado da comparação. `x_verif_a6_r.md:7,9` · `app/ponto/management/commands/diff_calculador.py:201–203,269–286,324–336` · `app/ponto/calculador/regras.py:398–406` |
| **3. Autópsia** | Com a última saída retirada, a sonda dá **0/0** onde há **120 min fechados em 20/11** e uma abertura em **21/11**. Colabs e dias em produção [nao verificado]. Retirar o agrupamento próprio e o descarte do grupo ímpar. O juiz já fornece o dia, as pontas e o estado aberto. `x_verif_a6_r.md:13` · `app/ponto/management/commands/e6_piso_autopsia.py:75–95` · `app/ponto/turnos.py:43,716–724,1864–1879` |
| **4. Cartório** | O classificador já responde com o piso julgado, mas a lavra existente pode sair com **`pulados=1`** antes de chegar nele. Colabs e dias em produção [nao verificado]. A origem é a impressão dos insumos da lavra. Ela precisa distinguir a mudança efetiva de pré-adoção em célula já carimbada, dentro do horizonte aplicável. `x_verif_a6_r.md:15` · `app/ponto/services/cartorio.py:500–514,1631–1659,1722–1729` · `app/ponto/supra_juiz.py:314,385–388` · `app/docs/LEIS.md:145` |
| **5. Grade** | Uma retratação entre leituras abortou a candidata antes do plano. Colabs e dias em produção [nao verificado]. Retirar a dupla leitura da mesma decisão. A seleção pela janela julgada e o piso da primeira viva precisam sair do mesmo lote apurável entregue ao juiz, ordenado por `timestamp, pk`. A carga existente já admite o reaproveitamento do histórico. `x_verif_a6_r.md:17` · `app/ponto/turnos.py:3149–3174,3350–3380` · `app/ponto/management/commands/reconciliar_grade.py:84–106` |

A ENTRADA-DE-OBRA exige volume medido para abrir **obra nova**. O material não permite aplicar o corte de 10 colaboradores nem verificar dinheiro errado já exportado. Aqui os quatro casos são defeitos estruturais do caminho da obra viva. Validação de cadastro ou aviso simples não corrige atribuição civil, perda de par, impressão vencida ou leituras desencontradas. `CLAUDE.md:11–25,162–167,220–225` · `app/docs/LEIS.md:122` · `x_verif_a6_r.md:7–17`

**A sugestão do verificador é parcial.** Consumir `data_de_adesao` nos dois comandos elimina a duplicação, mas o helper da candidata ainda escolhe a primeira viva numa leitura e busca sua PK em outra. A cura é compartilhar a porta **e** formar o piso do mesmo histórico julgado. Uma leitura apurável resolve a corrida da seleção e do piso da grade quando o juiz julga esse próprio lote. A impressão do cartório ainda precisa da sua cura, assim como o DIFF e a autópsia. `x_verif_a6_r.md:15,17` · `app/ponto/turnos.py:3066–3070,3165–3174` · `app/ponto/services/cartorio.py:1631–1659`

### Delta do contrato a7

1. **DIFF padrão.** Retirar a sequência civil do caminho padrão em favor dos pares com dia explícito da autoridade existente. Com escala 22–06 e marcas 00:10–02:10 de 21/11, afirmar **120 min em 20/11 e 0 em 21/11**. Mutante que restaura `pares=None` cai nessa asserção. `app/ponto/management/commands/diff_calculador.py:324–336,413` · `app/ponto/calculador/nucleo.py:110,241` · `x_verif_a6_r.md:7`
2. **DIFF `--colab` e folga.** Imprimir os **dois** períodos de entrada simultânea, com **1 h em cada dia**. Projetar **2 h em 20/11 e 0 em 21/11** pelo mapa do resultado. Matar separadamente a chave por instante e a projeção pelo dia civil. Provar chave ausente como falha explícita de procedência, com prova separada da rota normal que já a exige na partição. `app/ponto/management/commands/diff_calculador.py:201–234,265` · `app/ponto/calculador/alimentacao.py:370–404` · `app/ponto/calculador/regras.py:398–406` · `x_verif_a6_r.md:9`
3. **Autópsia.** Remover o agrupador local e ler os pares e aberturas do juiz. Afirmar **120/120 min** com os dois pares completos e **120/0 min, aberto só em 21/11**, ao retirar a saída das 06:00. O mutante que restaura o descarte do grupo ímpar cai na asserção do detalhe diário. `app/ponto/management/commands/e6_piso_autopsia.py:75–95,130–146` · `app/ponto/turnos.py:716–724` · `x_verif_a6_r.md:13`
4. **Adesão e cartório.** Unificar o piso em `adesao.py`, consumido por `emitir_furo_retroativo.py`, `supra_juiz.py` e cartório. Fazer a impressão distinguir o efeito do piso dentro do horizonte, inclusive para o carimbo legado da prova. Primeira viva **S 06:00 de 21/11**, piso **20/11**: a célula já carimbada deve chegar a `FURO_SEM_COBRANCA` e, com os mesmos insumos na repetição, ser pulada. Retirar o insumo da impressão deve derrubar a asserção de reclassificação. `x_verif_a6_r.md:15,17` · `app/ponto/services/cartorio.py:1631–1659,1722–1729` · `app/docs/LEIS.md:145`
5. **Grade.** Reusar o histórico apurável para seleção, piso e alimentação das batidas da montagem. Preservar a união com chamado aberto e operação. Na janela de **20/11**, uma viva civil de **21/11** julgada em **20/11** dá **1 candidato e piso 20/11**. Na leitura seguinte, já retratada, dá **0 candidatos por batida**. O mutante que relê durante o primeiro ato deve falhar na asserção do plano. O teste registra eventual `ValueError` como resultado do ensaio, sem deixar a exceção interromper a asserção. `app/ponto/management/commands/reconciliar_grade.py:84–118,318–327` · `app/ponto/turnos.py:3165–3174,3372–3392` · `x_verif_a6_r.md:17`
6. **Baixa 4 → 0.** Baixar cada item só quando a entrada normal cumprir o caso e o mutante cair pela asserção indicada. Preservar o controle do desvio com **10 dias e `hf=1800`**, os selos e os gabaritos de negócio. Os `AttributeError` da a6 documentam a quebra dos dublês e não valem como RED-CERTO dos quatro bloqueios. Antes do pouso, suite inteira, verificação de mão única e proteção de **09/2026** com **zero escrita**. Motor e registro de juízes intocados. Texto de **EC141-PA9-PA10** na cópia [nao verificado]. `x_verif_a6_r.md:11` · `x_a6_r.md:42–51` · `app/docs/PROMPTS.md:3225` · `app/docs/LEIS.md:136,138,156` · `CLAUDE.md:156–161,176–179` · `app/ponto/services/fechamento.py:37–44` · `app/ponto/management/commands/diff_calculador.py:98–114`

## 11/12 19:47 · sessao 6b9f134fe1aa · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Corrigi a ordem dos gerenciadores no helper dos dois testes. Agora o `patch` de FCM continua ativo enquanto a captura executa o callback. [test_competencia_paga_f7_fila.py](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/chamados/tests/test_competencia_paga_f7_fila.py:294) [nao verificado]

Na prova isolada, os dois casos falharam na f15, passaram na f16 e voltaram a falhar com `Called 0 times` quando o mutante removeu `transaction.on_commit(enviar)`. O diff passou em `git apply --check`. A execução com Django fica para o Code [nao verificado]. [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:13) [nao verificado]

O laudo inclui o comando do recorte CI e a mensagem de commit. O commit ficou pendente pela proibição inicial do brief e pelo acesso somente de leitura a `.git`. [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:29) [nao verificado]

## 11/12 19:46 · sessao 9562bfad2c3e · - · - · origem=Ronald (tmux)

B7 concluído na cópia. O teste legado usa o pareador e o adaptador reais. Na base, somou 778 minutos por conservar um fragmento da geometria. A cura reconhece as pontas pelos instantes publicados na ata, entrega 419 minutos e preserva o par vizinho. O mutante restitui os 778 e derruba a asserção. `ponto/motor_calculo_v2.py:747` · `ponto/tests/test_atela_pergunta_sem_par.py:692` · `mutantes_p17/07-ata-legada-devolve-fragmentos.patch:1`

O B1 passou a cobrar os marcos publicados das duas pontas. Na base, os dois marcos vieram vazios. O inventário registrou as projeções geométricas, distinguiu as duas atribuições da herança e retirou os endereços obsoletos. `ponto/tests/test_b1_relogio_riscado_e_aviso.py:147` · `ponto/tests/test_contract_no_batida_date.py:328` · `ponto/tests/test_contract_no_batida_date.py:414`

Em memória, passaram os 31 testes do módulo da ata, os 7 do B1 e os 10 do inventário. Django integrado e produção [nao verificado]. `ponto/tests/test_atela_pergunta_sem_par.py:680` · `ponto/tests/test_b1_relogio_riscado_e_aviso.py:70` · `ponto/tests/test_contract_no_batida_date.py:466`

## 11/12 19:45 · sessao c588e165ce87 · - · - · origem=Ronald (tmux)

B5 corrigido no espelho e em Cadastro × Realidade. O espelho aplica a ponta e o marco publicados após a montagem final da grade, identifica a ocorrência única e sinaliza colisões. A lista distingue os formatos lavrados de par separado e fechado. `ponto/services/espelho.py:399,770` · `templates/ponto/espelho.html:250` · `ponto/services/teto_na_lista.py:113` · `escala/services/cadastro_realidade.py:428`

Os dois testes b5 falharam por asserção na base e passaram com a cura. O mutante restaura o índice anterior à remontagem, o marco visual e o rótulo fixo de par fechado. Os dois testes voltaram a falhar, com cinco asserções e zero erros. O módulo C11 passou com 10 testes em memória, com fuso dublado. `ponto/tests/test_feriado_l097_c11.py:340,364` · `mutantes_p17/05-leitores-voltam-a-derivar.patch:1`

O estado no calendário ainda bloqueia B5. A alteração precisa de `colaboradores/services/calendario.py` para transportar o estado por dia e preservar a forma da lista de pontas. Esse arquivo está fora do censo. Renderização Django e produção [nao verificado]. `colaboradores/services/calendario.py:684,822` · `templates/colaboradores/partials/_calendario_grade.html:131` · `ponto/tests/test_bob_dia_pago_se_contradiz.py:230`

## 11/12 19:44 · sessao e378455f1512 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c19 está na cópia. Só as prontas que colidem com a âncora pelo S148 são antecipadas. O HX-BECO mantém a disputa aberta quando há irmã `hora` ou `data_hora` pronta, para o Regularizar plantá-la. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:814) · [becos.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/becos.py:24)

**65 testes sem banco passaram.** Os 20 mutantes falharam por asserção e os patches passaram em `git apply --check`. Os novos reproduzem o veto silencioso de C7, a antecipação de todas as prontas e o fecho com irmã pronta e pai resolvido. O selo de C7 já passa na c18, que propaga a exceção. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) [nao verificado]

**Pendências.** O recorte Django parou no import de `django.core`. O selo HTTP e o Opus ficam [nao verificado]. O commit ficou pendente pelo veto de escrita em Git. O relatório contém o comando CI, os patches e a mensagem de commit. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:20) [nao verificado]

## 11/12 19:44 · sessao d07f3970dd7f · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir as afirmações da ENTRADA-DE-OBRA e reconferir antes de reabrir c16 | onde: x_brief_c16.md:14

Cinco pontos da v2 foram resolvidos. A ENTRADA-DE-OBRA agora traz o aval literal, mas ainda descreve incorretamente a guarda da c15 e afirma ausência de erro no exportado sem medição. `x_aval_entrada.txt:1`, `x_brief_c16.md:14`, `app/escala/models.py:583–635`, `app/docs/RELATO.md:72` e `:1863` (anexo).

## Seis pontos da v2

1. **Endereços de B1 e B3 — resolvido.** `TipoEscala.intervalo_modo_efetivo` está em `:243`, `pausas_do_dia` em `:287`, a precedência do override em `:304` e o limite do segundo par em `:310–314`. `marcos_do_dia` está em `:332`. `valor_efetivo` começa em `:809` e seu retorno está em `:816`. `eh_dia_trabalho` começa em `:819` e o ramo da personalizada em `:864`. `x_brief_c16.md:5` e `:7`, `app/escala/models.py:243`, `:287`, `:304–314`, `:332` e `:809–869`.
2. **Endereços do CENSO — resolvido.** O texto distingue os leitores do `TipoEscala` dos métodos de `EscalaColaborador` em `:1111` e `:1179`. Conferem `minutos_dos_marcos_previstos`, `intervalo_cadastrado` e o filtro `devido == 60` da lista. `clean()` passa por `_validar_horarios_por_dia`, que chama `_validar_intervalo_piso_legal` em `:710`. `x_brief_c16.md:16–28`, `app/escala/models.py:353–358`, `:583`, `:623–635`, `:689–710`, `:1111` e `:1179`, `app/escala/utils.py:2391`, `app/ponto/juiz_batida.py:136–162`, `app/relatorios/pendencias.py:149–156`.
3. **Ciclos 12x36 e 24x48 — resolvido.** O B3 manda julgar o turno cadastrado no `TipoEscala` quando `eh_dia_trabalho` retorna `None`. A fase continua no vínculo. A fixture da 157 usa o 12x36 padrão e o brief exige recusa e presença na lista. `x_brief_c16.md:7`, `app/escala/models.py:117–121`, `:819–832` e `:1284–1308`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55–71`.
4. **SDF — resolvido.** O brief explicita que a volta segue sem ramo SDF até a SDF-CADASTRO, conforme o corte 0912 e a decisão das 16:20. A exceção de `intervalo_indenizavel=True` tem campo e guarda na cópia. O eventual pouso do cadastro SDF fica [nao verificado]. `x_brief_c16.md:5`, `app/docs/RELATO.md:1853` e `:2104` (anexo), `app/escala/models.py:106–108` e `:583–588`.
5. **ENTRADA-DE-OBRA — pendente.** O literal foi fornecido e a saída simples cabe na origem. A resposta às duas primeiras perguntas ainda precisa de correção. `x_aval_entrada.txt:1`, `x_brief_c16.md:14`.

   - aval nao confere: em **JÁ FAZ?**, o brief diz que a guarda da c15 mede bruto e primeira pausa e deixa passar o override de 30 min com padrão de 60. A guarda soma as pausas do padrão, calcula a jornada líquida e julga o override. A execução isolada das funções da cópia devolveu **510 min líquidos, 30 declarados, piso de 60**, portanto recusa. Quem devolve os **60 min do modelo** nesse exemplo é `intervalo_cadastrado(tipo, dia)`. `x_brief_c16.md:14`, `app/escala/models.py:591–635`, `app/escala/utils.py:2391–2408`, `app/ponto/juiz_batida.py:156–179`.
   - aval nao confere: em **QUANTO AFETA?**, o brief afirma “sem dinheiro errado exportado por esta trava”. O recorte registra a 157, PK 590, vigente em 15/11, com 720 min de jornada, pausa zero e dois colaboradores. Registra também o piso de 60 devolvido pelo motor. Dias afetados, incidência do override unitário e efeito em valores gravados ou exportados ficam [nao verificado]. `x_brief_c16.md:14`, `app/docs/RELATO.md:72` e `:1863` (anexo), `app/ponto/motor_calculo_v2.py:2077–2084`.

6. **Registros do RELATO — resolvido.** A CORRECAO das 19:42 supera a ordem antiga de ler `intervalo_cadastrado`. Ela manda ler `TipoEscala.marcos_do_dia` e `pausas_do_dia`, registra SDF e ciclos e separa o destino do defeito `len > 1`. Na cópia, L-032 está em `:80` e L-034 em `:82`. Para o main, a CORRECAO informa `:82` e `:84`, respectivamente. `x_relato.txt:última linha` (anexo), `app/docs/RELATO.md:68`, `:72`, `:2104` e `:2213` (anexo), `app/docs/LEIS.md:80–82`.

## Escopo, lei e itens da v1

- **O desenho da entrega fica dentro do aval.** A trava motivada no `TipoEscala` usa jornada líquida `> 360` e pausa `< 60`, respeita a exceção de indenização e o encaminhamento de SDF e preserva a validação preexistente de 15 min. A lista única do DP lê o mesmo veredito para os tipos vigentes e filtra o piso de 60. A ABRANGÊNCIA volta ao brief como primeira linha do cadastro de regras de lei/CCT. Pautas, fábrica, fechamento e cálculo ficam fora da intervenção. Isso atende ao MENOS-E-MAIS no desenho. `x_brief_c16.md:4–14` e `:30`, `app/escala/models.py:6–21`, `:623–635` e `:798–802`, `app/relatorios/pendencias.py:135–157`, `app/docs/PROMPTS.md:3757–3758` e `app/docs/BACKLOG.md:2910` (anexos).
- **A opção (a) aplica a lei escrita e o corte 1615.** O `TipoEscala` é a fonte dos marcos e pausas para a validação de cadastro. Pela LEI-AKITA 2, a lista lê o veredito da origem. Pela LEI-AKITA 9, a intervenção termina no cadastro e no aviso. A L-032 rege o desconto do intervalo cadastrado no cálculo e o tratamento da batida dentro do envelope. O aval e o código referenciam o art. 71 para o piso da trava. O texto oficial da CLT fica [nao verificado] pelas fontes fornecidas. Encaminhar o defeito `len > 1` a registro próprio cabe nesse corte e dispensa lei nova. A efetivação do registro e a liberação do B3 ficam [nao verificado]. `CLAUDE.md:14–16`, `:29–32` e `:174–209`, `app/core/juizes.py:1214–1218`, `app/docs/LEIS.md:80` e `:138`, `app/escala/models.py:6–21`, `x_brief_c16.md:3–5`, `app/docs/PROMPTS.md:3757` e `logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/PROXIMO.md:53` (anexos).
- **Os cinco labels existem.** O teste a inverter está em `:116` e o do segundo par isolado em `:108`. O literal do aval, o PROMPTS e o BACKLOG raspados concordam sobre o corte. O PROXIMO registra a reprovação da c15 e o primeiro despacho da c16. A cópia está sem metadados Git, então a identidade do HEAD, o diff contra `7f73a7391` e a restauração exata pedida em B4 ficam [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:1`, `:108` e `:116`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:1`, `app/escala/tests/test_celula_segundo_intervalo.py:1`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:1`, `app/ponto/tests/test_noturno_desconta_intervalo.py:1`, `app/docs/PROMPTS.md:3757–3758`, `app/docs/BACKLOG.md:2910` e `logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/PROXIMO.md:53` (anexos), `x_brief_c16.md:1`, `:8` e `:30`.

Restauração das fixtures e do leitor semanal, selo LEI-AKITA, RED, mutantes, suíte e prova de cálculo intacto são **trabalho devido da c16**. Resultados [nao verificado]. `x_brief_c16.md:6–12` e `:32–35`, `CLAUDE.md:22–23` e `:58–64`, `app/docs/GLOSSARIO.md:11`.

## 11/12 19:43 · sessao 04a617ebd8c2 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o censo de producao da c67 antes de reabrir | onde: x_brief_c67.md:16

### 1. Referências e registros

- **Motor conferido.** `MotorBase.calcular_mes` consulta `eh_dia_trabalho(data_jornada)` em `:2732`, publica `_folga_do_par` em `:2741` e separa `periodos_ft` de `periodos`. Com célula prévia, `eh_dia_trabalho` devolve `cel.trabalha`. Também existem `feriado_vira_folga`, o juiz de dobra e a partição consumida pelo mensal e pelo diário. Os valores da reprodução vêm do relato da sonda. A reprodução independente fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1017, :2518, :2732, :2741, :2776, :3646` · `app/escala/models.py:1105, :1384` · `app/ponto/calculador/regras.py:404, :425` · `app/ponto/services/fechamento.py:1196` · `app/ponto/services/dia_pago.py:261` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/laco_suite_0820/r.md:9` (anexo).
- **Endereços da 1840.** A v2 identifica a numeração de origem e delimita por função. Na cópia, `reconciliador.py:1985` está em `reatar_pergunta_orfa`. O consumidor começa em `:1545`, chama `_consumir_recalculo_da_regen` em `:1592`, e a chamada ao escritor mensal está em `:1650`. Na porta, `:1162` é leitura em memória e a emissão persistida passa por `:1076` e `:1114`. O carimbo de precedência está em `:1398` e o registro do callback em `fechamento.py:2210–2218`. A PARADA 3 começa em `CLAUDE.md:180`, e o `:174` citado pela decisão é a PARADA 1 na cópia. Os endereços exatos e os métodos exclusivos da revisão de origem ou da `120643cd8` ficam [nao verificado]. `x_brief_c67.md:15–19` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/decisao_1840/r.md:3, :15, :25` (anexo) · `app/chamados/reconciliador.py:1545, :1592, :1635, :1650, :1985` · `app/ponto/portas/celula.py:1076, :1114, :1160, :1398` · `app/ponto/services/fechamento.py:2210` · `CLAUDE.md:174, :180`.
- **Demais rotas e leis.** Há correspondência no código para materialização e vitalidade, dia e premissa, precedência, fábrica e descarimbo, pauta e trilha, emissão reentrante e leitura da ponta. O push de supervisão está em `detectar_ausencias.py:788` e o repasse S123 em `:816` na cópia. L-001, L-004, L-007, L-020, L-085, L-086, L-097, L-099, L-113, L-114, L-117, L-124, BO-B e o contrato do Outbox estão registrados. O corte anterior de motor cobre `:1574–1590`, com finalidade própria. `app/chamados/juizes.py:90, :654, :793, :1613` · `app/chamados/services/materializacao.py:535, :585` · `app/escala/servico_jornada.py:354` · `app/ponto/precedencia.py:367` · `app/chamados/services/disputa_emissao.py:476, :615, :1341` · `app/chamados/services/relavra_via.py:246` · `app/chamados/services/fecho_runtime.py:139` · `app/pautas/services.py:203, :209` · `app/ponto/management/commands/detectar_ausencias.py:788, :816` · `app/chamados/push_utils.py:49` · `app/ponto/services/ponta_pequena.py:60` · `app/ponto/services/he_pendente_lavrado.py:84` · `app/docs/LEIS.md:59, :62, :65, :71, :115, :117, :118, :122, :138, :145, :154–156` · `app/docs/PROMPTS.md:1370, :3176` · `app/docs/CORTES.md:502`.
- **Histórico.** O recorte vivo registra c42 `69f2c2380` como base e c43/c44 fora da candidata. A cópia não tem metadados Git. A existência e a ancestralidade dos objetos, a exclusão efetiva dos deltas na wt e o conteúdo dos anexos intermediários apenas citados ficam [nao verificado]. `app/docs/PROMPTS.md:3735, :3752` (anexo) · `app/docs/RELATO.md:2164, :2223` (anexo) · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/PROXIMO.md:265` (anexo).
- **Registro do laço corrigido.** As 18:40 registram que o gatilho `(c)` não casou. A correção das 19:39 identifica expressamente a frase das 18:46 e registra o despacho como decisão técnica pelo mesmo rito, pela PARADA 5. O ponto da v1 fechou. `app/docs/RELATO.md:2194, :2198, :2238` (anexo) · `CLAUDE.md:191–206`.

### 2. Escopo literal e censo

- **aval nao confere: o censo v2 acrescenta `celula.py:319` como sítio de edição de produção.** O item 2 da 1840 fecha sete sítios até a entrega persistida e a entrada do escritor mensal. O brief declara que mantém esse contrato e acrescenta `:319` separadamente pelo Fato 3. A inclusão é uma ampliação textual, independentemente do conteúdo da linha na wt. Na cópia, `:319` pertence a `regenerar_celulas_vinculo` e monta DNA. A leitura de `ec._state.db` na wt e sua legitimidade ficam [nao verificado]. O próprio brief já inclui o teste do dublê e manda parar e listar o sítio caso a cura exija produção fora do censo. `x_brief_c67.md:7, :11, :15–21` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/decisao_1840/r.md:25–26` (anexo) · `app/ponto/portas/celula.py:137, :319` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:267` · `CLAUDE.md:31`.
- **As três adições de prova ficaram delimitadas e motivadas.** São os testes da c66 sob o mesmo contrato, o dublê de cadastro futuro e o C20. A cópia contém `EC`, `EventosFuturosTest` e o teste C20 nomeado. Os quatro REDs da obra, a atribuição das regressões à c62, o verde ORM, o consumo financeiro, a corrida e os mutantes são trabalho devido do construtor [nao verificado]. A exigência de aceite integral continua nos itens 8 e 9 incorporados pelo brief. `x_brief_c67.md:2, :5–12, :20` · `app/ponto/tests/test_cadastro_futuro_sem_banco.py:267, :318` · `app/chamados/tests/test_c20_juiz3_outbox.py:286` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/decisao_1840/r.md:31–32` (anexo).
- **O corte de motor e a base conferem no texto.** A c67 veda editar o motor e mantém os vetos de fechamento, calendário e 09/2026. O aval mantém c42 como base de seleção, c43/c44 fora e o feriado com célula prévia encaminhado ao dono indicado no laudo, aproveitando a obra registrada se houver. O nome desse dono e o encaminhamento efetivo ficam [nao verificado]. `x_brief_c67.md:1–2, :18, :22` · `app/docs/PROMPTS.md:3735, :3752` (anexo) · `app/docs/RELATO.md:3` (anexo) · `app/ponto/services/fechamento.py:39` · `CLAUDE.md:119, :176–179`.

### 3. PAREI C45

O `C45-PAR-EM-FERIADO` aparece na **linha 3** do RELATO vivo com `RESPONDIDA por FOLHA-SEM-MOTOR-1112-0830` às 08:31 e às 14:38. PROXIMO e BACKLOG também registram o fechamento. `app/docs/RELATO.md:3` (anexo) · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/PROXIMO.md:251` (anexo) · `app/docs/BACKLOG.md:2589` (anexo) · `bin/hook_stop_fila1.py:1763`.

### 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

**Conferem no desenho.** O brief pede cura na origem e preferência pela solução menor, com reúso de `EventoCelula`, JSON, catraca e auditoria estrita. A entrega durável trata a perda estrutural da obra registrada. A ENTRADA-DE-OBRA rege abertura de obra nova, que o brief veda, e a L-117 veda lei nova por iniciativa do Code. A execução dessas condições fica [nao verificado]. `x_brief_c67.md:11, :22, :24–25` · `CLAUDE.md:162–167, :220–225` · `app/docs/LEIS.md:122, :138` · `app/docs/BACKLOG.md:2589` · `app/docs/CORTES.md:502` · `app/escala/models.py:1859, :1880` · `app/core/observ.py:94–110`.

## 11/12 19:42 · sessao 5279b9c1e054 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir DIFF, autopsia, cartorio e grade e repetir as provas | onde: app/ponto/management/commands/diff_calculador.py:310

Os **26 blobs da cópia** conferem com os prefixos finais do diff fornecido. A identidade do commit e a comparação independente com `7f73a7391` ficam [nao verificado]. Em memória, passaram **147 testes funcionais e 54 testes dos selos**. Reproduzi a morte dos oito mutantes de A3, incluindo o do par-relâmpago pelo inventário. Os **228 testes** são o resultado do recorte fornecido. A execução independente via Django CI e os efeitos em produção ficam [nao verificado]. `diff_resto35.patch:2` · `x_red_a6.txt:1` · `x_red_a6.txt:10` · `app/ponto/tests/test_contract_no_batida_date.py:540` · `app/config/settings/ci.py:6`

## Bloqueios reproduzidos

1. **DIFF padrão ainda atribui minutos pelo calendário.** Com escala 22–06 e batidas de 21/11 às 00:10 e 02:10, o juiz real pôs as duas PKs em **20/11**. Executei o ramo padrão do DIFF e o núcleo devolveu **120 min em 21/11**. Com o dia do juiz na tripla, devolveu **120 min em 20/11**. A recusa de par sem dia só vale quando `pares` é fornecido. Esse erro ocorre sem executar o motor. `app/ponto/turnos.py:3233` · `app/ponto/management/commands/diff_calculador.py:308` · `app/ponto/management/commands/diff_calculador.py:397` · `app/ponto/calculador/nucleo.py:107` · `app/ponto/calculador/nucleo.py:124` · `app/ponto/calculador/nucleo.py:225`

   O laço das rubricas do motor agora distingue períodos por identidade. Com duas entradas no mesmo instante e dias distintos no mapa, obtive **1 h em cada dia** nas rubricas, mas o `MAPA --colab` imprimiu **uma entrada só**. Na projeção de folga isolada, **2 h em 20/11** viraram **2 h em 21/11** ao retirar a chave. A partição normal exige essa chave antes da projeção. O defeito de atribuição dentro do motor, em `:2663` e `:2691`, segue com os donos nº 37 e nº 38 pelo aval, após o comboio. `app/ponto/management/commands/diff_calculador.py:219` · `app/ponto/management/commands/diff_calculador.py:234` · `app/ponto/calculador/regras.py:406` · `app/ponto/calculador/alimentacao.py:379` · `app/ponto/calculador/alimentacao.py:393` · `app/ponto/services/dia_pago.py:132` · `app/ponto/motor_calculo_v2.py:2663` · `app/ponto/motor_calculo_v2.py:2691` · `x_aval_motor_2663.txt:2`

2. **Desvio, bloqueio A2 nº 2 curado na origem.** Com o juiz real e as constantes de produção, a saída civil de `hoje+1` completou **10 dias julgados** e deu `hf=1800`. Substituí essa saída pela cauda de `ini−1`, gravada civilmente em `ini`. A amostra ficou abaixo do mínimo e devolveu `None`. A mesma data julgada seleciona a PK, agrupa a marca e ancora o minuto. `app/chamados/services/desvio_escala.py:10` · `app/chamados/services/desvio_escala.py:59` · `app/chamados/services/desvio_escala.py:68` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:47`

3. **Autópsia, caso original corrigido e grupo ímpar ainda errado.** Reproduzi os dois pares do A2 com o juiz real. O detalhe publicou **120 min em 20/11 e 120 min em 21/11**. Tirei só a saída das 06:00. O juiz conservou o par fechado de 20/11 e a entrada aberta de 21/11, mas a autópsia publicou **0 min nos dois dias**. O agrupamento de seis horas junta os dois turnos e o `continue` descarta o par fechado junto com a ponta solta. `app/ponto/tests/test_dia_da_batida_resto35a3.py:89` · `app/ponto/turnos.py:3233` · `app/ponto/management/commands/e6_piso_autopsia.py:82` · `app/ponto/management/commands/e6_piso_autopsia.py:93` · `app/core/juizes.py:201`

4. **Cartório, piso corrigido quando classifica, mas uma lavra existente pode ser pulada.** Com a primeira marca retratada e a primeira viva sendo uma saída às 06:00 de 21/11, o juiz real deu piso **20/11**. No cenário de trabalho sem batida da prova, o classificador mudou de `FURO_PRE_ADOCAO` para `FURO_SEM_COBRANCA`. Executei também o gate com uma célula já carimbada e a mesma impressão. Ele devolveu `pulados=1` antes de classificar. A impressão do ramo com adesão omite o piso e seu efeito em `pre_adocao`. `app/ponto/services/adesao.py:28` · `app/ponto/services/adesao.py:42` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:104` · `app/ponto/services/cartorio.py:1623` · `app/ponto/services/cartorio.py:1648` · `app/ponto/services/cartorio.py:1718` · `app/ponto/supra_juiz.py:385`

5. **Grade, regressão de concorrência.** Simulei duas leituras do ORM com o juiz real entre elas. A PK estava viva no primeiro lote e retratada no histórico lido em seguida. O comando abortou com `ValueError` antes de formar o universo. O mesmo descompasso é possível no helper de adesão, que busca a primeira viva e depois indexa outro resultado por PK. Ocorrência em produção [nao verificado]. `app/ponto/management/commands/reconciliar_grade.py:83` · `app/ponto/management/commands/reconciliar_grade.py:93` · `app/ponto/turnos.py:3026` · `app/ponto/turnos.py:3066` · `app/ponto/services/adesao.py:38`

## Derivações e chamadores fora do diff

- **Dia civil ainda ativo.** O núcleo usa `tu[0].date()` para quantificar o DIFF padrão. Seus contadores brutos são evidência civil. O cartório conserva `localdate(b.timestamp)` para selecionar as marcas da impressão. Os contadores de presença das duas APIs continuam civis, enquanto o contexto da saída usa o juiz. Fora do diff, a disputa ainda pode usar o dia civil da saída para calar um órfão da virada, e o leitor P13 de plantio ainda consta como `J`. O inventário mediu **173 registros, 36 J, 50 derivações, 47 B1, 102 ocorrências e 9 pareadores**. `app/ponto/calculador/nucleo.py:114` · `app/ponto/calculador/nucleo.py:225` · `app/ponto/services/cartorio.py:1582` · `app/api/views.py:303` · `app/api/views.py:628` · `app/api/views_core.py:289` · `app/api/views_core.py:617` · `app/chamados/services/disputa_emissao.py:730` · `app/chamados/services/disputa_emissao.py:798` · `app/chamados/juizes.py:283` · `app/ponto/tests/test_contract_no_batida_date.py:162` · `app/ponto/tests/test_contract_no_batida_date.py:413` · `app/core/medida_turno_do_par.py:425`
- **APIs e desvio.** As duas APIs já substituíam ou removiam a data provisória antes do emissor de disputas. Pelo fluxo, a troca provisória não muda a data entregue ao emissor. O desvio muda amostra, mediana e texto do explicador. O `flip_automatico --apply` pode mudar a causa gravada e a nota do chamado. `app/api/views.py:738` · `app/api/views_core.py:727` · `app/chamados/services/disputa_emissao.py:649` · `app/chamados/services/desvio_escala.py:104` · `app/chamados/services/desvio_escala.py:119` · `app/chamados/services/explicador.py:200` · `app/ponto/management/commands/flip_automatico.py:70`
- **Propositor, adesão e comandos.** O veto posicional chega ao reconciliador, à disputa e aos alertas. Uma retratada retirada da carga pode mudar o veredito diurno. O cartório recebe eventos de batida e chamado e roda em lote. O piso pode alterar o alarme do supra-juiz, a seleção do retroativo e o contador da grade lido pelo placar. No abandono, a véspera julgada pode transformar três dias em quatro e antecipar a primeira falta. Os consumidores de `ids_com_adesao` continuam lendo o conjunto de vivas e, onde informada, a janela de instantes. `app/chamados/reconciliador.py:113` · `app/chamados/services/disputa_emissao.py:135` · `app/ponto/management/commands/processar_alertas_turno.py:203` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:152` · `app/ponto/signals.py:105` · `app/chamados/signals.py:230` · `app/config/crons.py:616` · `app/ponto/management/commands/supra_juiz.py:190` · `app/ponto/management/commands/emitir_furo_retroativo.py:101` · `bin/placar_code.sh:554` · `app/ponto/management/commands/marcar_abandono_provisorio.py:57` · `app/ponto/services/adesao.py:45`
- **Calculador.** `periodo.py` e `alimentacao.py`, inclusive no fechamento, entregam o dia explícito ao núcleo. Não encontrei nesses chamadores uma dupla atingida pela nova recusa. O ramo civil segue em `InsumosDoDono` e chega ao CLI E6, Cadastro x Realidade, listas de teto e CxR, férias, pautas discordantes e censo de fase. A remoção desse oráculo tem pouso próprio pelo aval. Deltas de frota [nao verificado]. `app/ponto/calculador/periodo.py:350` · `app/ponto/calculador/alimentacao.py:92` · `app/ponto/calculador/alimentacao.py:518` · `app/ponto/services/fechamento.py:1480` · `app/ponto/management/commands/e6_oraculo.py:153` · `app/ponto/management/commands/e6_oraculo.py:328` · `app/escala/services/cadastro_realidade.py:239` · `app/ponto/services/teto_na_lista.py:72` · `app/ponto/services/cxr_na_lista.py:99` · `app/ferias/management/commands/listar_ferias_com_batida.py:53` · `app/ponto/management/commands/pautas_discordantes.py:86` · `app/ponto/management/commands/censo_fase_12x36.py:287` · `x_aval_aposenta.txt:1`

## L-110 e fronteiras sem mutante

Os sete módulos de A5/A6 preservam as asserções e os valores esperados no diff fornecido. `diff_resto35.patch:112` · `x_a5_r.md:5` · `x_a6_r.md:5`

| Módulo | O que mudou na fixture |
|---|---|
| E3 nunca-bateu | A consulta vazia virou `data_de_adesao → None`. `app/ponto/tests/test_e3_nb_impressao_memoria.py:160` |
| Ausência/ata | O piso continua dois dias antes da célula quando há adesão, e `None` no outro caso. `app/ponto/tests/test_ausencia_ata_dispensa.py:84` · `app/ponto/tests/test_ausencia_ata_dispensa.py:95` · `app/ponto/tests/test_ausencia_ata_dispensa.py:139` |
| E3 pós-suíte | A consulta vazia virou `None` na nova porta. `app/chamados/tests/test_e3_pos_suite_sem_banco.py:172` |
| O66 C | A consulta aceita ordenar por instante e PK. O dublê informa por PK o dia declarado na marca da fixture. `app/chamados/tests/test_o66_classe_c_memoria.py:41` · `app/chamados/tests/test_o66_classe_c_memoria.py:113` · `app/chamados/tests/test_o66_classe_c_memoria.py:133` |
| C7 | A porta devolve a data da marca já usada no cenário. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:75` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:118` |
| E4B C5 | A5 preserva o piso cinco dias antes da reescrita. A6 declara as duas marcas vivas com `retratada_em=None`, campo filtrado em produção. Retirar cada campo isoladamente reproduziu `AttributeError` na prova correspondente. `app/ponto/tests/test_e4b_c5_sem_banco.py:584` · `app/ponto/tests/test_e4b_c5_sem_banco.py:728` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1205` · `app/ponto/services/adesao.py:32` |
| OS6 | O dublê passa a fornecer o dia da entrada já fixado no cenário. `app/ponto/tests/test_os6_turno_aberto_saida.py:125` · `app/ponto/tests/test_os6_turno_aberto_saida.py:511` |

No diff acumulado, os dois testes do calculador que ganharam `d0` preservam os números. Os dois testes do E6 que passaram a esperar `ValueError` **mudaram o gabarito do contrato técnico**. A L-085 sustenta o dia dos minutos no caso válido. A decisão prévia de exigir `ValueError` como critério da fatia fica [nao verificado]. `app/ponto/tests/test_calculador_regras.py:171` · `app/ponto/tests/test_calculador_regras.py:187` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:151` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:172` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:183` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:136`

A fronteira alterada mais clara **sem mutante é o `MAPA --colab`**. M19 fixa `colab=False` e termina antes da projeção de folga. O recorte também deixa sem mutante o DIFF padrão, a autópsia de grupo ímpar, a impressão do cartório e a retratação entre as leituras da grade. Os testes das duas APIs param no contexto provisório. O mutante do par-relâmpago muda a classificação no inventário. `app/ponto/tests/test_dia_da_batida_resto35a.py:72` · `app/ponto/tests/test_dia_da_batida_resto35a.py:140` · `app/ponto/tests/test_contract_no_batida_date.py:565` · `x_red_a6.txt:2` · `x_red_a6.txt:10`

## Guarda e MENOS-E-MAIS

O diff fornecido remove o `except Exception` do mapa e o fallback civil do laço principal do DIFF. A chave ausente nesse laço sobe como `KeyError` antes do rodapé. O ramo civil padrão e o fallback da projeção de folga continuam. O diff fornecido traz **zero `except` novo, zero juiz novo em `core/juizes.py` e zero edição no motor ou na `GUARDA_COMPETENCIA`**. A autópsia lê 09/2026 por padrão. O DIFF pula o detalhamento das empresas guardadas. Retroativo e abandono mantêm portas de escrita com seleção alterada. Escrita efetiva em 09/2026 [nao verificado]. `x_diff_codigo.patch:1` · `app/ponto/management/commands/diff_calculador.py:98` · `app/ponto/management/commands/diff_calculador.py:234` · `app/ponto/management/commands/diff_calculador.py:535` · `app/ponto/management/commands/e6_piso_autopsia.py:41` · `app/ponto/services/fechamento.py:39` · `app/ponto/management/commands/emitir_furo_retroativo.py:149` · `app/ponto/management/commands/marcar_abandono_provisorio.py:77`

Não encontrei mecanismo novo de casuísmo de cadastro. O excesso concreto é a mesma regra de adesão repetida em dois comandos e a grade que lê duas vezes o histórico antes de restringir os candidatos. A simplificação cabe nas portas existentes: consumir `data_de_adesao` nos dois comandos e formar seleção e piso da grade a partir da mesma leitura apurável. Uma trava de cadastro não resolve uma retratação entre consultas. O custo SQL em produção fica [nao verificado]. `x_aval_menos_e_mais.txt:1` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/services/adesao.py:36` · `app/ponto/management/commands/reconciliar_grade.py:83` · `app/ponto/turnos.py:3066`

## 11/12 19:42 · sessao ebd3163235ef · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 18 | proximo: validar a porta de leitura e executar as sondas no tenant autorizado | onde: bin/sonda_leitura.sh:191

### ESMERIL-SEM-BORDA

```python
# ESMERIL-SEM-BORDA
# bin/sonda_leitura.sh:237-240 — Django e tenant juliani já carregados pelo executor.
# bin/sonda_leitura.sh:191-193,216-218,248-250 — o executor provisiona e escreve trilha.
# app/config/settings/saas.py:118-142,160-166 — o Django abre logs antes da sonda.
# Confirmação do hash Git da cópia e execução em PROD [nao verificado].
# app/ponto/services/dia_do_colab.py:57-62; app/ponto/services/abriu_nao_bateu.py:165-174
# app/ponto/turnos.py:3001-3034; app/ponto/services/fechamento.py:627-655
# app/folha/export.py:661-699,795-850; app/folha/services/vigia_txt.py:53-95
# Cotejo mensal dos dois leitores. Atribuição de um delta à borda [nao verificado].
import logging
from collections import Counter
from datetime import datetime, time, timedelta

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from folha.export import (
    _rubricas_map, competencia_entregue, hash_do_txt, montar_linhas_export,
    validar_layout_dominio,
)
from folha.services.vigia_txt import _desmontar
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.turnos import batidas_apuraveis

logging.disable(logging.CRITICAL)
ID = "ESMERIL-SEM-BORDA"


def conferir_txt(emp, mes, ids, divergentes, total):
    if not ids:
        return
    reg = competencia_entregue(emp.pk, mes, 2026, registro=True)
    if reg is None or hash_do_txt(reg.conteudo or "") != reg.hash_sha256:
        for pk in sorted(ids):
            print(ID, mes, pk, "TXT_incomparavel", "[nao verificado]")
        return
    fs = recalcular_fechamento_mes(
        mes, 2026, empresa_id=emp.pk, colaborador_ids=ids,
        somente_leitura=True, calcular_devido=True, retornar_objeto=True, propagar_falha=True,
    )
    antigo = (reg.conteudo or "").splitlines()
    novo, _ = montar_linhas_export(emp, mes, 2026, fechamentos=list(fs.values()))
    if validar_layout_dominio(antigo) or validar_layout_dominio(novo):
        raise ValueError(f"layout inválido: empresa={emp.pk} mês={mes}")
    av, ad, _, _ = _desmontar(antigo)
    nv, nd, _, _ = _desmontar(novo)
    tipos = {r.codigo_fopag.zfill(4): r.tipo for r in _rubricas_map(emp).values()}
    chaves = {pk: (cod or "").strip().zfill(10) for pk, cod in
              Colaborador.objects.filter(empresa=emp).values_list("pk", "codigo_dominio")}
    contagem = Counter(chaves.values())
    for pk in sorted(ids):
        mat = chaves.get(pk, "")
        if not mat.isascii() or not mat.isdecimal() or len(mat) != 10 or mat == "0" * 10 or contagem[mat] != 1:
            print(ID, mes, pk, "chave_TXT_indeterminada", "[nao verificado]")
            continue
        print(ID, mes, pk, "mensal_devido", int(pk in fs))
        for chave in sorted(k for k in av.keys() | nv.keys() if k[0] == mat):
            rub = chave[1]
            antes, depois = av[chave], nv[chave]
            datas_antes, datas_depois = sorted(ad.get(chave, ())), sorted(nd.get(chave, ()))
            tipo = tipos.get(rub, "valor")
            print(ID, mes, pk, rub, tipo, "devido", depois, "vigente", antes,
                  "datas_devidas", datas_depois, "datas_vigentes", datas_antes)
            if antes != depois or datas_antes != datas_depois:
                divergentes.add(pk)
                total[tipo] += abs(depois - antes)


for mes in (10, 11):
    afetados, divergentes, total = set(), set(), Counter()
    for emp in Empresa.objects.all():
        dia, fim = janela_fechamento(mes, 2026, emp)
        base = batidas_apuraveis(None).filter(colaborador__empresa=emp)
        pares = set()
        while dia <= fim:
            seguinte = dia + timedelta(days=1)
            inicio = timezone.make_aware(datetime.combine(dia, time.min))
            limite = timezone.make_aware(datetime.combine(seguinte, time.min))
            perda = base.filter(timestamp__gt=limite - timedelta(seconds=1), timestamp__lt=limite)
            pontuais = set(base.filter(timestamp=limite).values_list("colaborador_id", flat=True))
            antes = set(base.filter(timestamp__gte=inicio, timestamp__lt=limite,
                                    colaborador_id__in=pontuais).values_list("colaborador_id", flat=True))
            pares.update((pk, dia) for pk in perda.values_list("colaborador_id", flat=True))
            pares.update((pk, dia) for pk in pontuais - antes)
            dia = seguinte
        ids = {pk for pk, _ in pares}
        afetados.update(ids)
        conferir_txt(emp, mes, ids, divergentes, total)
    print(ID, mes, "afetados", len(afetados))
    print(ID, mes, len(divergentes), f"min={total['horas'] * .6:.2f}/dias={total['dias']}/valor={total['valor']}")
```

### INTERMITENTE-K-FORA-DO-DNA

```python
# INTERMITENTE-K-FORA-DO-DNA
# bin/sonda_leitura.sh:237-240 — Django e tenant juliani carregados pelo executor.
# app/escala/utils.py:1477-1495; app/docs/BACKLOG.md:1712
# app/folha/export.py:453-466,831-849
def conferir_txt():
    print("NAO-EXPORTA largura posicional dos marcos do intermitente é campo da grade")


conferir_txt()
```

### JANELA-DO-NOTURNO-CRAVADA

```python
# JANELA-DO-NOTURNO-CRAVADA
# bin/sonda_leitura.sh:237-240
# app/docs/BACKLOG.md:1832; app/docs/PROMPTS.md:1290-1293
# app/core/regua_cct.py:231-258; app/ponto/motor_calculo_v2.py:82-118,1089-1112
# app/ponto/services/fechamento.py:627-655; app/folha/export.py:461,661-699,795-850
# Faixas convencionais por vigência [nao verificado]. O cotejo abaixo mede o
# motor atual nos colabs expostos a CCT. O total jurídico fica indeterminado.
import logging
from collections import Counter
from datetime import timedelta

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import _aplicacao_vigente
from escala.alimentacao import vinculos_dos_dias
from folha.export import (
    _rubricas_map, agregar_export_dominio, competencia_entregue, hash_do_txt,
    montar_linhas_export, validar_layout_dominio,
)
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

logging.disable(logging.CRITICAL)
ID = "JANELA-DO-NOTURNO-CRAVADA"


def conferir_txt(emp, mes, ids):
    if not ids:
        return set(), 0
    rub = _rubricas_map(emp).get("adicional_noturno")
    if rub is None:
        print(ID, mes, emp.pk, "NAO-EXPORTA", "adicional_noturno sem rubrica ativa")
        return set(), 0
    reg = competencia_entregue(emp.pk, mes, 2026, registro=True)
    if reg is None or hash_do_txt(reg.conteudo or "") != reg.hash_sha256:
        for pk in sorted(ids):
            print(ID, mes, pk, "TXT_incomparavel", "[nao verificado]")
        return set(), 0
    fs = recalcular_fechamento_mes(
        mes, 2026, empresa_id=emp.pk, colaborador_ids=ids, somente_leitura=True,
        calcular_devido=True, retornar_objeto=True, propagar_falha=True,
    )
    antigas = (reg.conteudo or "").splitlines()
    novas, _ = montar_linhas_export(emp, mes, 2026, fechamentos=list(fs.values()))
    if validar_layout_dominio(antigas) or validar_layout_dominio(novas):
        raise ValueError(f"layout inválido: empresa={emp.pk} mês={mes}")
    a, b = map(agregar_export_dominio, (antigas, novas))
    mats = {pk: (cod or "").strip().zfill(10) for pk, cod in
            Colaborador.objects.filter(empresa=emp).values_list("pk", "codigo_dominio")}
    contagem = Counter(mats.values())
    codigo = rub.codigo_fopag.zfill(4)
    divergentes, delta = set(), 0
    for pk in sorted(ids):
        mat = mats[pk]
        if not mat.isascii() or not mat.isdecimal() or len(mat) != 10 or mat == "0" * 10 or contagem[mat] != 1:
            print(ID, mes, pk, "chave_TXT_indeterminada", "[nao verificado]")
            continue
        vigente = a.get(mat, {}).get(codigo, 0)
        atual = b.get(mat, {}).get(codigo, 0)
        print(ID, mes, pk, codigo, "motor_atual", atual, "vigente", vigente,
              "devido_pela_faixa", "[nao verificado]")
        if atual != vigente:
            divergentes.add(pk)
            delta += abs(atual - vigente)
    return divergentes, delta * .6 if rub.tipo == "horas" else delta


empresas = list(Empresa.objects.filter(regime_trabalhista="cct"))
if not any("adicional_noturno" in _rubricas_map(emp) for emp in empresas) and empresas:
    print("NAO-EXPORTA adicional_noturno sem rubrica ativa nas empresas CCT")
else:
    for mes in (10, 11):
        afetados, diferencas, total_atual = set(), set(), 0
        for emp in empresas:
            ini, fim = janela_fechamento(mes, 2026, emp)
            dias = [ini + timedelta(days=i) for i in range((fim - ini).days + 1)]
            candidatos = universo_da_competencia(mes, 2026, empresa_id=emp.pk).values_list("pk", flat=True)
            vinculos = vinculos_dos_dias((pk, dia) for pk in candidatos for dia in dias)
            ids = set()
            for (pk, dia), vinculo in vinculos.items():
                praca = getattr(getattr(vinculo, "posto", None), "praca", None)
                if vinculo is not None and _aplicacao_vigente(emp, praca, dia)[0] is not None:
                    ids.add(pk)
            afetados.update(ids)
            dif, delta = conferir_txt(emp, mes, ids)
            diferencas.update(dif)
            total_atual += delta
        print(ID, mes, "afetados_CCT", len(afetados), "delta_motor_atual", len(diferencas), round(total_atual, 2))
        print(ID, mes, "[nao verificado]", "[nao verificado]")
```

### JUIZ-DE-DONO-DO-DIA

```python
# JUIZ-DE-DONO-DO-DIA
# bin/sonda_leitura.sh:237-240
# app/chamados/juizes.py:971-1012; app/chamados/models.py:4058
# app/escala/services/cadastro_realidade.py:931,1245-1267; app/docs/CORTES.md:275
# app/ponto/services/fechamento.py:627-655; app/folha/export.py:661-699,795-850
# app/folha/services/vigia_txt.py:53-95 — cotejo das rubricas dos colabs sem dono.
import logging
from collections import Counter

from django.utils import timezone

from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa
from colaboradores.models import Colaborador, Empresa
from escala.services.cadastro_realidade import dias_na_lista, lista
from folha.export import (
    _rubricas_map, competencia_entregue, hash_do_txt, montar_linhas_export,
    validar_layout_dominio,
)
from folha.services.vigia_txt import _desmontar
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
ID = "JUIZ-DE-DONO-DO-DIA"


def conferir_txt(emp, mes, ids, divergentes, total):
    if not ids:
        return
    reg = competencia_entregue(emp.pk, mes, 2026, registro=True)
    if reg is None or hash_do_txt(reg.conteudo or "") != reg.hash_sha256:
        for pk in sorted(ids):
            print(ID, mes, pk, "TXT_incomparavel", "[nao verificado]")
        return
    fs = recalcular_fechamento_mes(
        mes, 2026, empresa_id=emp.pk, colaborador_ids=ids, somente_leitura=True,
        calcular_devido=True, retornar_objeto=True, propagar_falha=True,
    )
    antigo = (reg.conteudo or "").splitlines()
    novo, _ = montar_linhas_export(emp, mes, 2026, fechamentos=list(fs.values()))
    if validar_layout_dominio(antigo) or validar_layout_dominio(novo):
        raise ValueError(f"layout inválido: empresa={emp.pk} mês={mes}")
    av, ad, _, _ = _desmontar(antigo)
    nv, nd, _, _ = _desmontar(novo)
    tipos = {r.codigo_fopag.zfill(4): r.tipo for r in _rubricas_map(emp).values()}
    mats = {pk: (cod or "").strip().zfill(10) for pk, cod in
            Colaborador.objects.filter(empresa=emp).values_list("pk", "codigo_dominio")}
    contagem = Counter(mats.values())
    for pk in sorted(ids):
        mat = mats[pk]
        if not mat.isascii() or not mat.isdecimal() or len(mat) != 10 or mat == "0" * 10 or contagem[mat] != 1:
            print(ID, mes, pk, "chave_TXT_indeterminada", "[nao verificado]")
            continue
        print(ID, mes, pk, "mensal_devido", int(pk in fs))
        for chave in sorted(k for k in av.keys() | nv.keys() if k[0] == mat):
            a, b = av[chave], nv[chave]
            da, db = sorted(ad.get(chave, ())), sorted(nd.get(chave, ()))
            tipo = tipos.get(chave[1], "valor")
            print(ID, mes, pk, chave[1], tipo, "devido", b, "vigente", a,
                  "datas_devidas", db, "datas_vigentes", da)
            if a != b or da != db:
                divergentes.add(pk)
                total[tipo] += abs(b - a)


agora = timezone.now()
donos = dias_na_lista(lista(agora=agora, falha_da_c5_sobe=True))
for mes in (10, 11):
    afetados, divergentes, total = set(), set(), Counter()
    for emp in Empresa.objects.all():
        perguntas = PerguntaDisputa.objects.filter(
            PerguntaDisputa.q_vivas(), colaborador__empresa=emp, conversa=False,
            data_evento__range=janela_fechamento(mes, 2026, emp),
            via_resolucao__in=(PerguntaDisputa.VIA_ADESAO, PerguntaDisputa.VIA_CADASTRO_FOLGA),
        ).select_related("colaborador__empresa", "disputa", "celula", "chamado_destino")
        pares = {(p.colaborador_id, p.data_evento) for p in perguntas.iterator()
                 if pergunta_viva(p, agora=agora)
                 and donos.get((p.colaborador_id, str(p.data_evento))) not in ("CADASTRO", "BATIDA", "ESTRUTURA")}
        ids = {pk for pk, _ in pares}
        afetados.update(ids)
        conferir_txt(emp, mes, ids, divergentes, total)
    print(ID, mes, "afetados", len(afetados))
    print(ID, mes, len(divergentes), f"min={total['horas'] * .6:.2f}/dias={total['dias']}/valor={total['valor']}")
```

### JV1-MERGE-FILA

```python
# JV1-MERGE-FILA
# bin/sonda_leitura.sh:237-240
# app/docs/BACKLOG.md:2774 — recorte F2, cortes 2 e 28. F1, F3 e F4 [nao verificado].
# app/escala/alimentacao.py:54-76; app/ponto/services/fechamento.py:627-655,793-822,853-859
# app/folha/export.py:455-457,661-699,795-850
import logging
from collections import Counter
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core import feriados
from escala.alimentacao import celulas_do_periodo
from folha.export import (
    _rubricas_map, agregar_export_dominio, competencia_entregue, hash_do_txt,
    montar_linhas_export, validar_layout_dominio,
)
from ponto.janelas import corte_da_empresa
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
ID = "JV1-MERGE-FILA"
EVENTOS = ("hora_extra_feriado_diurna", "hora_extra_100_diurna")
ler_feriados = feriados.feriados_do_colab
agora = timezone.now()


def bordas(colab, ini, fim, **kwargs):
    celulas = kwargs.get("celulas")
    if celulas is not None:
        for dia in (ini, fim):
            chave = (colab.pk, dia)
            if chave not in celulas:
                celulas.update(celulas_do_periodo([colab.pk], dia, dia))
    return ler_feriados(colab, ini, fim, **kwargs)


def apurar(emp, mes):
    return recalcular_fechamento_mes(
        mes, 2026, empresa_id=emp.pk, somente_leitura=True, calcular_devido=True,
        retornar_objeto=True, propagar_falha=True, agora=agora,
    )


def conferir_txt(emp, mes, codigos, ids, esperado, divergentes, total):
    if not ids:
        return
    reg = competencia_entregue(emp.pk, mes, 2026, registro=True)
    if reg is None or hash_do_txt(reg.conteudo or "") != reg.hash_sha256:
        for pk in sorted(ids):
            print(ID, mes, pk, "TXT_incomparavel", "[nao verificado]")
        return
    linhas = (reg.conteudo or "").splitlines()
    if validar_layout_dominio(linhas):
        raise ValueError(f"layout inválido: TXT pk={reg.pk}")
    vigente = agregar_export_dominio(linhas)
    mats = {pk: (cod or "").strip().zfill(10) for pk, cod in
            Colaborador.objects.filter(empresa=emp).values_list("pk", "codigo_dominio")}
    contagem = Counter(mats.values())
    for pk in sorted(ids):
        mat = mats[pk]
        if not mat.isascii() or not mat.isdecimal() or len(mat) != 10 or mat == "0" * 10 or contagem[mat] != 1:
            print(ID, mes, pk, "chave_TXT_indeterminada", "[nao verificado]")
            continue
        for rub, tipo in sorted(codigos.items()):
            a, b = vigente.get(mat, {}).get(rub, 0), esperado.get(mat, {}).get(rub, 0)
            print(ID, mes, pk, rub, "devido_F2", b, "vigente", a)
            if a != b:
                divergentes.add(pk)
                total[tipo] += abs(b - a)


empresas = [e for e in Empresa.objects.all() if corte_da_empresa(e) in (2, 28)]
mapas = {e.pk: {r.codigo_fopag.zfill(4): r.tipo for evento, r in _rubricas_map(e).items()
               if evento in EVENTOS} for e in empresas}
if empresas and not any(mapas.values()):
    print("NAO-EXPORTA HE de feriado e HE 100 sem rubrica ativa no recorte F2")
else:
    for mes in (10, 11):
        alvos, afetados_f2, divergentes, total = set(), set(), set(), Counter()
        for emp in empresas:
            codigos = mapas[emp.pk]
            if not codigos:
                print(ID, mes, emp.pk, "NAO-EXPORTA", "HE sem rubrica ativa")
                continue
            fs_antes = apurar(emp, mes)
            with patch.object(feriados, "feriados_do_colab", bordas):
                fs_depois = apurar(emp, mes)
            antes, _ = montar_linhas_export(emp, mes, 2026, fechamentos=list(fs_antes.values()))
            depois, _ = montar_linhas_export(emp, mes, 2026, fechamentos=list(fs_depois.values()))
            if validar_layout_dominio(antes) or validar_layout_dominio(depois):
                raise ValueError(f"layout inválido: empresa={emp.pk} mês={mes}")
            a, b = map(agregar_export_dominio, (antes, depois))
            ids = set(fs_antes) | set(fs_depois)
            alvos.update(ids)
            for pk in ids:
                f = fs_depois.get(pk) or fs_antes[pk]
                mat = (f.colaborador.codigo_dominio or "").strip().zfill(10)
                if any(a.get(mat, {}).get(r, 0) != b.get(mat, {}).get(r, 0) for r in codigos):
                    afetados_f2.add(pk)
            conferir_txt(emp, mes, codigos, ids, b, divergentes, total)
        print(ID, mes, "alvos", len(alvos), "afetados_F2_na_rubrica", len(afetados_f2))
        print(ID, mes, len(divergentes), f"min={total['horas'] * .6:.2f}/dias={total['dias']}")
```

### O277

```python
# O277
# bin/sonda_leitura.sh:237-240
# app/docs/BACKLOG.md:1747; app/core/regua_cct.py:428-479
# app/ponto/motor_calculo_v2.py:1021-1037,3115-3131,3928-4006
# app/ponto/calculador/regras.py:366; app/escala/alimentacao.py:346
# app/folha/export.py:457,661-699,795-850
# Recorte da sonda original: DiaPago com HE de feriado. O SDF sem flag fica
# [nao verificado]. O cálculo em memória aplica o corte da dobra ao alvo confirmado.
import logging
from collections import Counter
from unittest.mock import patch

from colaboradores.models import Colaborador, Empresa
from core import regua_cct
from escala.alimentacao import vinculos_dos_dias
from folha.export import (
    _rubricas_map, agregar_export_dominio, competencia_entregue, hash_do_txt,
    montar_linhas_export, validar_layout_dominio,
)
from ponto.calculador.regras import intermitente_do_tipo
from ponto.models import DiaPago
from ponto.services.fechamento import recalcular_fechamento_mes

logging.disable(logging.CRITICAL)
ID = "O277"
EVENTO = "hora_extra_feriado_diurna"
montar_motor = regua_cct.get_motor_cct


def sem_dobra(colab, dia, **kwargs):
    tipo = kwargs.get("tipo_escala")
    if intermitente_do_tipo(tipo) or getattr(tipo, "feriado_e_dia_trabalho", None) is True:
        kwargs["feriado_em_dobra"] = False
    return montar_motor(colab, dia, **kwargs)


def conferir_txt(emp, mes, ids, rub, divergentes, total):
    if not ids:
        return
    reg = competencia_entregue(emp.pk, mes, 2026, registro=True)
    if reg is None or hash_do_txt(reg.conteudo or "") != re

[truncado em 20000 de 77509 caracteres]

## 11/12 19:37 · sessao 4fb08f0df754 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 8 | proximo: devolver ao comboio para corrigir a intra na origem e fechar os REDs de dinheiro, pareamento e leitores | onde: app/ponto/motor_calculo_v2.py:3155

1. **A flag de indenização ainda fica sem efeito na origem.** Em memória, `08E–22S`, cadastro `08–17` e pausa `12–13` produziram **60 min indenizados com a flag falsa**, tanto no 12×36 quanto no Comercial. A releitura já preserva a indenização publicada do C9, mas ainda reescreve a dos pares comuns. O Partido continua consultando a intra pelo instante civil da saída. **Acréscimo exato:** na INTERVALO, ler a flag e o cadastro do dia julgado na origem, publicar desconto e indenização uma vez e fazer a releitura consumir esses valores. Cobrar ambas as flags, com e sem C9, no motor, na releitura e nas duas lavras. Corrigir também o selo do caso 14, que exige **zero de intervalo devido** onde a matriz fixa **60 devidos e zero indenizado**. `app/ponto/motor_calculo_v2.py:1417,3155,3171,3382,3638,3647` · `app/ponto/calculador/periodo.py:765–774` · `app/ponto/tests/test_par_pelo_turno_p1.py:191–211` · `app/docs/LEIS.md:79–80` · `x_matriz_r.md:43` · `x_aval_2130.txt:1`

2. **O C9 inclui pausa descontada na pendência e na HE autorizada.** Com marcos `20–00` e batidas `20E 02S 03E 05S`, a sonda em memória reconheceu a pausa `02–03` e apurou **480 trabalhados**. Publicou **300 pendentes** e, ao autorizar, **300 de HE**, dos quais **240 noturnos**. Depois de retirar a pausa, a ponta tem **240 trabalhados**. **Acréscimo exato:** publicar, autorizar e repartir o noturno a partir dos mesmos trechos líquidos do motor, retirando a pausa efetivamente descontada e os vãos sem trabalho. Cobrar **240 pendentes → 120 HE50 + 120 HE100** nessa figura, da Gestão às duas lavras e ao TXT. O RED atual de autorização tem duas batidas, sem pausa. `app/ponto/motor_calculo_v2.py:478–494,1620–1634,2023–2038,3148–3162` · `app/ponto/tests/test_feriado_um_juiz_porta.py:928–1003` · `app/docs/LEIS.md:80,115`

3. **O C9 usa marcos que a célula não declarou e pode contrariar a L-084 da própria janela.** O pareador dá **C9 540/480** a `20E–05S` tanto sem mapa quanto com mapa vazio. Um registro explícito de D sem bordas elimina o C9, mas o carregador omite esse registro e as duas entradas do motor ainda convertem `{}` em `None`. Há outra divergência reproduzida em memória: no cadastro `08–12`, `12E` em D e `12S` em D+1 dão **C9 1.440/480** pela comparação de horas do relógio, enquanto a janela vê as duas pontas longe dos marcos no dia julgado e aplica L-084. **Acréscimo exato:** preservar a diferença entre ausência de célula e célula sem bordas, conservar o controle em que só D+1 tem célula e usar o mesmo juízo L-084 com instantes ancorados em D. Cobrar par, dia, C9 e aviso cadastral no pareador, no motor e na lista. `app/escala/utils.py:94–109` · `app/ponto/turnos.py:294–308,1266,1528–1539,3273–3279` · `app/ponto/motor_calculo_v2.py:548–551,1004–1008,1784–1808` · `app/ponto/tests/test_par_pelo_turno_p3.py:12–27` · `app/docs/LEIS.md:71,116`

4. **O pós-fecho reabre a guarda de 26 h.** No pareador real em memória, com DNA `07–06`, `07E` em D e `09:30S` em D+1, o ramo principal separa o par de **26 h 30**, mas a passagem seguinte o fecha pelo teto diário de **27 h**. **Acréscimo exato:** aplicar o envelope de 26 h também aos fechamentos tardios, preservando seus demais critérios. Exigir entrada aberta e saída órfã acima do limite, inclusive com teto diário maior que 26 h. Cobrir a borda em segundos. `app/ponto/turnos.py:89–93,1056–1065,1141–1152,1408–1413,1457` · `app/ponto/tests/test_o280_bateria_da_lei.py:2245–2261` · `app/docs/PROMPTS.md:2852`

5. **Os leitores ainda conseguem publicar três versões da ponta.** O espelho perde o riscado em ata legada sem `instante_batida` e pode descartá-lo ao reconstruir a grade por sobreposição com sobra. Seu tooltip usa o marco da grade. O calendário já usa o instante e o marco publicados, mas o template chama de **“HE pendente”** inclusive uma ponta recusada. Além disso, Cadastro × Realidade lê a mesma chave de snapshot anterior e imprime **“par fechado”** também para itens lavrados na época em que a chave significava par separado. **Acréscimo exato:** projetar a ponta publicada depois da montagem final da grade, resolver a identidade quando ela for única e declarar ambiguidade quando houver colisão. Usar o marco e o estado publicados nos leitores. Distinguir o formato antigo do novo na lista e testar as duas lavras históricas em memória. A existência de snapshot legado ativo em produção está [nao verificado]. `app/escala/services/leitor_celula.py:184–187` · `app/ponto/services/espelho.py:690–727,878–887` · `app/templates/ponto/espelho.html:250` · `app/templates/colaboradores/partials/_calendario_grade.html:131–133` · `app/ponto/services/teto_na_lista.py:8,91–110` · `app/escala/services/cadastro_realidade.py:429–439` · `x_diff_codigo.patch:1`

6. **A L-132 fecha a atribuição 240/300. O aviso de descanso ainda falta.** Os testes da p16 cobram as pontas, os dias, os recortes e zero falta/DSR perdido em D+1. O caso deixa **240 min de repouso e déficit de 420 min**. O alvo do aviso consta como sem construção e o ESC-09 está pulado. **Acréscimo exato:** entregar e provar o aviso pela INTERJORNADA-ALERTA, com **420 min de déficit** nessa virada e as mesmas jornadas **240/300**. A PAR deve continuar usando a regra de pareamento vigente, sem introduzir uma régua de 11 h. `app/ponto/tests/test_par_pelo_turno_p1.py:354–373` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1298–1320` · `app/ponto/tests/test_inventario_escala.py:349–379` · `app/docs/BACKLOG.md:2152` · `x_aval_1830.txt:1`

7. **Já há vermelho demonstrável fora dos 917.** Em memória, o teste B1 falha ao exigir que o espelho leia o cadastro da saída. O selo de data achou **8 sítios sem registro e 11 registros obsoletos**. O RED dos **419 min da ata legada** quebra no acesso a `turnos_por_par`. **Acréscimo exato:** fazer o B1 cobrar as duas pontas publicadas, conferir cada uso de data pela regra antes de atualizar o inventário e alimentar o RED legado pelo adaptador real, mantendo a asserção de **419** e a preservação de um par vizinho. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:147–172` · `app/ponto/tests/test_contract_no_batida_date.py:335–343,467–473` · `app/ponto/turnos.py:1463,1468,1486,1502,1520` · `app/ponto/motor_calculo_v2.py:752,2762` · `app/ponto/tests/test_atela_pergunta_sem_par.py:692–710`

8. **Dois selos perderam propriedades que a regra mantém.** A6 deixou de cobrar `HE50 + HE100 = HE total` no mensal e no v3. C11 trocou o controle de uma ponta comum de **40 antes do marco**, em outro dia da composição, por **60 em dia sem previsto**. A ponta comum reaparece em outro teste, no mesmo dia de um C9. **Acréscimo exato:** cobrar zero de cada parcela de HE em A6/A6b e restaurar, na composição C11, a ponta comum publicada no segundo dia, junto aos dois registros de 240 do primeiro. `app/ponto/tests/test_o280_bateria_da_lei.py:2225–2243,3739–3746` · `app/ponto/tests/test_feriado_l097_c11.py:280–302` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1138–1143` · `app/docs/LEIS.md:60,154`

### 1. Os cinco bloqueios da p7

| P7 | Veredito na p16 |
|---|---|
| **1. Intra** | **Parcial.** O diff protege a indenização do C9 na releitura. O selo p5 agora exige geometria e HE retida, e a porta varia as flags sem cobrar a indenização. A flag falsa ainda deu **60** na sonda dos contínuos. `app/ponto/calculador/periodo.py:765–789` · `app/ponto/tests/test_par_pelo_turno_p5.py:67–98` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1005–1043` · `app/ponto/motor_calculo_v2.py:3155–3171,3636–3647` |
| **2. Noturno do C9 até o TXT** | **Resolvido para a figura da p7.** O calculador soma o adicional publicado pelo motor. O teste impede que ele o recalcule e cobra **60 relógio, 68,57 legais, 120/120 de HE, 30/30 de HE noturna**, além das duas lavras e da rubrica `0025=114`. A figura com pausa é o bloqueio 2 deste laudo. `app/ponto/calculador/alimentacao.py:611–623,649–662` · `app/ponto/calculador/regras.py:732–745` · `app/ponto/tests/test_feriado_um_juiz_porta.py:950–1003` |
| **3. Cauda do Partido** | **Resolvido.** O Partido lê a saída da base separadamente e conserva a saída trabalhada. O teste exige D/D, **300+283 trabalhados**, base **240**, **43 pendentes** e HE zero. O caso inteiro depois do marco exige **11 trabalhados, base zero, 11 pendentes**. `app/ponto/motor_calculo_v2.py:1982–1999,3276–3295` · `app/ponto/tests/test_par_pelo_turno_p5.py:10–65` |
| **4. Saída posicional nos leitores** | **Parcial.** A chave do calendário passou ao instante, e a ponta fornece o sentido. A porta cobra `E` gravada, seta de saída, **60 depois de 17:00** e frase no PDF. No espelho ela só cobra a lista de pendências. O riscado e o tooltip ainda têm os caminhos do bloqueio 5. `app/colaboradores/services/calendario.py:714–731` · `app/ponto/services/espelho.py:690–727` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1221–1257` |
| **5. Falha de consulta de decisão** | **Resolvido no carregador e nas portas testadas.** O cache só fica lido após a consulta materializada. O RED faz `vigentes()` e a iteração falharem, exige a mesma exceção no espelho e no fechamento e ausência de linhas gravadas. `{}` segue coberto à parte. `app/ponto/motor_calculo_v2.py:1576–1597` · `app/ponto/tests/test_feriado_um_juiz_porta.py:850–900` · `app/ponto/tests/test_feriado_l097_c11.py:166–184` |

### 2. Gabaritos alterados

- **Teto, fecho e dia.** COL129 e o selo H passam de aberto/órfã para par fechado C9, incluindo **1.287/780**, pela V6 e pelo caso 14. BOB e O280 C6/C6b/C6c passam a **660 trabalhados, zero aberto**, com **60 de pausa** quando o teste mede o desconto. No BOB, **130→90 fora da janela** mede a parte dentro do par. O filtro da ata conserva o par vizinho e a herança sem par julgado passa a exigir “não sei”, pela L-085 e pelo aval 2130. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:40,86–100` · `app/ponto/tests/test_h_portao_teto_do_dia.py:26–29` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:175–177,202–231` · `app/ponto/tests/test_o280_bateria_da_lei.py:3137–3171` · `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:60–73` · `app/ponto/tests/test_ramo2_heranca_vao.py:273,853,870–872` · `app/docs/LEIS.md:115,117,153`
- **Cauda, noturno, pontualidade e banco.** L-097(b) e matriz 10 justificam **240→270** no Partido até 07:30, **180→240** de noturno no controle de régua legal, **11 de trabalho com base zero** no D1 e a separação de **36,65 trabalhados na cauda / 37 pendentes arredondados** no caso semanal. O abono mantém base **490**, passa a **510 trabalhados** e publica **20 pendentes**. **0→5** com parcial e **0→12** sem parcial seguem o marco `23:50` de D. B-I28 mantém **735**, bases **720/0**, pontas **9/4/11** e tira os **11 de HE** e a acusação ancorada no dia civil. A contribuição noturna segue L-035 e a régua da fixture. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:235–243,394–415,444–451` · `app/ponto/tests/test_ramo2b_c2h_saida.py:171–177` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:64–69,132–140` · `app/ponto/tests/test_ramo2b_c2x_janela.py:41–44` · `app/ponto/tests/test_ramo2b_motor_reds.py:102–152` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:143–153,282–313` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957–4976` · `app/docs/LEIS.md:83,115–117`
- **Feriado e autorização.** Em F11b, a nova ficha `08–19` coloca o par de **900** no teto exato e sustenta **840 de dobra / 60 de HE100 noturna**. A ficha anterior permanece como controle retido. A prova de feriado sem limite do suprimido também muda a ficha para o teto exato e liga a flag para isolar a dobra. Na antecipação autorizada, **60 declarados** sustentam **300→240**, **120/180→120/120** e **24/36→30/30**. A consulta vazia continua distinta da consulta com erro, e a porta do 12×36 substitui a antiga prova unitária de **240 pendentes** com ou sem recusa revogada. `app/ponto/tests/test_o280_bateria_da_lei.py:1722–1752` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:475–476,520–523` · `app/ponto/tests/test_feriado_um_juiz_porta.py:945–977,1259–1279,1430–1469` · `app/ponto/tests/test_feriado_l097_c11.py:166–184` · `app/docs/LEIS.md:115`
- **Virada.** **540/0→240/300**, **11 h de falta→0** e **1 semana de DSR perdida→0** têm lastro na L-132 para a figura da p16. A outra mudança, **4 h de dobra mais 4 h pendentes → 8 h de dobra em D**, tem lastro específico no corte anterior de feriado com vão menor que 6 h. O corte atribui a mudança à RAMO2-HERANCA-VAO. O aval 2130, sozinho, não autoriza ampliar essa mudança na PAR. A revogação da exceção de feriado pela L-132 está [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:1306–1320,1862–1867` · `app/ponto/tests/test_feriado_um_juiz.py:1152–1157` · `app/ponto/motor_calculo_v2.py:2747–2762` · `app/docs/CORTES.md:658` · `x_aval_1830.txt:1` · `x_aval_2130.txt:1`
- **Sem justificativa pela regra.** O **zero de intervalo devido** do caso 14, a perda das provas financeiras das flags na evolução p7→p16, a retirada da identidade de HE de A6 e a troca de figura no C11 são as perdas acima. Os **60 indenizados** de A6/A6b permanecem na p16 com flag verdadeira. A atualização do SHA do Partido é um selo de bytes. `app/ponto/tests/test_par_pelo_turno_p1.py:209–211` · `app/ponto/tests/test_par_pelo_turno_p3.py:40–49` · `app/ponto/tests/test_par_pelo_turno_p5.py:67–98` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1019–1043` · `app/ponto/tests/test_feriado_l097_c11.py:280–302` · `app/ponto/tests/test_o280_bateria_da_lei.py:2229,2240,3742,3745,4549,4552` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–80` · `x_verif_p7_r.md:3`

### 3. As 11 falhas esperadas

O `blame` atribui os 11 decoradores à conta Git de **Ronald**. O recibo da pista fornece a contagem, sem nomes nem tracebacks individuais. `x_recorte_p16.txt:1`

| Pinos | Origem no Git e linha na candidata |
|---|---|
| F2b mensal e F2b v3 | `0227d9ad09`, `f6b16a7e3a` · `app/ponto/tests/test_o280_bateria_da_lei.py:1347,3489` |
| F10h intra, F10h prorrogação, F7g prorrogação | `513f0b18bf`, `2cb3a05557`, `af77149c64` · `app/ponto/tests/test_o280_bateria_da_lei.py:1620,1634,1887` |
| F7c desconto da pausa e F7e descanso gozado v3 | `5d61543a8d`, `ad299e5cba` · `app/ponto/tests/test_o280_bateria_da_lei.py:2059,3687` |
| B-B27 v3, ordem das batidas | `da69571651` · `app/ponto/tests/test_o280_bateria_da_lei.py:5055` |
| FN2 noturno da dobra e FD6 suprimido maior que o par | `20d14dfaab` · `app/ponto/tests/test_o280_bateria_da_lei.py:5929,5958` |
| K1 Partido, 440 de dobra e 30 de intra | `29488e3bbf` · `app/ponto/tests/test_feriado_um_juiz_porta.py:391–404` |

F10h, F7g, F7e, B-B27, FN2/FD6 e K1 atravessam geometria ou rubricas que a obra toca. Qualquer exceção satisfaz o decorador, portanto o total de 11 não certifica que falharam pela causa antiga. Regressão efetivamente escondida por um desses 11 na pista [nao verificado]. A lacuna de intra observada também ficou fora de asserções de testes ordinários, conforme o bloqueio 1. `app/ponto/tests/test_o280_bateria_da_lei.py:1591–1640,1887–1901,3687–3708,5055–5070,5923–5970` · `app/ponto/tests/test_feriado_um_juiz_porta.py:391–404,1019–1043`

### 4–5. Leitores, escopo e guardas

- **Calculador e DiaPago.** O calculador lê o noturno e a HE do C9 e ainda rederiva desconto e intra nos caminhos do bloqueio 1. A dobra C9 em DiaPago lê os valores publicados. `_dia_de` ainda usa a data civil inclusive quando recebeu mapa vazio ou sem a chave do período. O fechamento normal passa o mapa. Ocorrência de chave faltante em produção [nao verificado]. Na apuração com mapa fornecido, uma chave ausente deve ficar sem dia julgado. `app/ponto/calculador/alimentacao.py:611–662` · `app/ponto/calculador/periodo.py:747–789` · `app/ponto/services/dia_pago.py:109–132,146–166,207–220` · `app/ponto/services/fechamento.py:1452`
- **Espelho, PDF, calendário e export.** Espelho e calendário carregam a lista do motor. O PDF imprime a lista e o estado do espelho. A porta do export lê essas pendências e o TXT lê as rubricas do mensal. Transportar o instante pelas células, mostrar a ponta julgada e expor a anomalia sem dia são toques de leitor dentro da PAR. O rótulo fixo do calendário e a reinterpretação da lavra C9 antiga excedem esse transporte. O `!` de 2130 se aplica ao motor nas três obras. `app/escala/utils.py:325–329,1207–1211` · `app/colaboradores/services/calendario.py:660–690,714–731` · `app/ponto/services/espelho.py:690–740,878–887` · `app/relatorios/pdf_espelho.py:299–302,628–643` · `app/folha/porta_export.py:556` · `app/folha/export.py:461` · `x_aval_2130.txt:1`
- **Exceções e autoridade.** O diff não adiciona cláusula `except`. Ainda amplia um bloco que captura e ignora erro ao acrescentar `real.isoformat()` à publicação de Cadastro × Realidade. Há capturas anteriores no previsto, na leitura de marcos e na lavratura. A de decisões corrigida propaga a falha. `PeriodoCalculo.c9` tem um escritor, e o pareador é a autoridade registrada. As duas respostas efetivas da L-084 e o fallback de DNA são divergências concretas do bloqueio 3. As chamadas novas a `timezone.now()` na porta testada estão sob `freeze_time`. `app/ponto/motor_calculo_v2.py:1444–1449,1576–1597,1902–1908,2825,3069–3072` · `app/ponto/services/fechamento.py:1473,1519,1540–1548` · `app/ponto/tests/test_feriado_um_juiz_porta.py:15,1120,1161,1200,1228` · `x_diff_codigo.patch:1`
- **09/2026.** A guarda e os arquivos da porta e do export ficam fora dos hunks. A alteração em fechamento é na composição de anomalias. O leitor de Cadastro × Realidade continua podendo incluir 09 no retrato e precisa respeitar a semântica da lavra que está exibindo. Escrita, recálculo de gravado ou emissão em produção [nao verificado]. `app/ponto/services/fechamento.py:39–45,426–444,758–785` · `app/ponto/services/teto_na_lista.py:8–11,35–69` · `x_stat_total.txt:1`

### 6–8. Mutantes, MENOS-E-MAIS e pouso [nao verificado]

M1–M3 e M16 testam a véspera e a distinção de DNA. M4/M13/M15 testam a cauda, a pendência e a base. M5–M9 cobrem carimbo C9, limites, retratada e par degenerado. M11/M12/M14 cobrem feriado, extra declarada e lavra do noturno. A01 muda diretamente o destino do segundo par da L-132. M10, que zera todo o trabalho, é um teste amplo de sanidade. O recibo dá falha nos 17, com erros adicionais em alguns. O teste e a primeira asserção que matou cada mutante na pista estão [nao verificado]. `x_mutantes_p16.patch:1` · `x_recorte_p16.txt:2–18` · `app/ponto/tests/test_par_pelo_turno_p1.py:354–373`

- **Mutante plausível do pareador.** Somar **1 segundo** ao limite do ramo direto sobreviveu a **20 testes puros** em memória. M7 soma **60 segundos**, e A7 sela os minutos inteiros. Falta exigir **26 h − 1 s, 26 h e 26 h + 1 s**, com as duas pontas e os estados, no fecho direto e nas passagens tardias. Sobrevivência no recorte de 917 [nao verificado]. A troca `>=` por `>` da p7 já tem teste específico para igualdade. `app/ponto/turnos.py:1408,1495` · `app/ponto/tests/test_o280_bateria_da_lei.py:2245–2261` · `app/ponto/tests/test_pausa_zero_guarda_le_o_mesmo.py:147–163`
- **Mutante plausível da L-132.** Remover a verificação do **dia publicado** por um dos dois juízos, preservando a coincidência das pontas. A01 cobre concordância total. Os negativos vizinhos mudam a saída. Falta uma borda com os mesmos instantes e com **D/D** num juízo e **D/D+1** no outro, cobrando a guarda de concordância nas janelas isoladas e na conjunta. Sobrevivência no recorte de 917 [nao verificado]. `app/ponto/motor_calculo_v2.py:2747–2762` · `app/ponto/tests/test_par_pelo_turno_p1.py:354–389`
- **MENOS-E-MAIS.** A batida posicional e o C9 têm regra escrita. O C9 criado a partir de marcos ausentes ou que falham na L-084 deve ficar no tratamento cadastral previsto pela regra. O descanso abaixo de 11 h deve seguir como aviso da obra própria. Há estado de transporte dispensável no d

[truncado em 20000 de 20965 caracteres]

## 11/12 19:36 · sessao abd65110293f · - · - · origem=Ronald (tmux)

A base e o commit podem ser verificados pelo Git da cópia indicada em `x_rotulos_recorte.txt:1`. O diff reproduz os 47 arquivos, 2.989 inserções e 1.402 deleções informados em `x_stat_total.txt:1`. [nao verificado]

**Bloqueios adicionais reproduzidos em memória**

1. **C9 próprio de cadastro incorreto suprime 120 min de HE.** Comercial 6×1, parâmetros genéricos 08–12, `marcos_do_dia` com override 08–18, sem DNA e com 08E–18S. Na base, o motor entregou 600 trabalhados e 120 HE. A p16 entrega 600, C9 600/480, zero HE e pendência vazia. Com o mesmo override e o campo genérico alterado para 18h, a p16 volta a 120 HE. O teto usa a borda genérica, enquanto a janela usa o cadastro do dia. Fornecer ao pareador os marcos da autoridade para o dia julgado e acrescentar teste mensal e da lista C9 com override e DNA ausente. `app/ponto/turnos.py:1528,1555` · `app/escala/models.py:326,1144` · `app/ponto/motor_calculo_v2.py:1599,1774,3724`.
2. **C9 autorizado inclui o intervalo nos minutos de HE.** Marcos 09–13, extra declarada de 60 antes e `04E 05S 05:30E 13S`. O mensal confirma 510 trabalhados, 30 de pausa, C9 540/480, pendência de 240 e, ao autorizar, HE50/100 de 120/120. O trecho 04–08 contém 30 de intervalo. Publicar 210 de pendência e autorizar 120/90, usando a interseção do descanso com os trechos publicados. Cobrar os dois estados e a chegada às lavras. `app/ponto/motor_calculo_v2.py:487,1620,2023,3148` · `app/ponto/tests/test_feriado_um_juiz_porta.py:928` · `app/docs/LEIS.md:80`.
3. **ATA antiga perde o riscado no espelho.** A célula de ATA legada chega com `instante_batida=None`, e o espelho só encontra pendência por instante. Também substitui as células já marcadas por `tipo` e `hora` quando há sobreposição de sobra. O teste p16 só verifica a lista do espelho, o riscado no calendário e a frase no PDF. Projetar a pendência sobre a grade final, identificar a batida legada por vínculo único e preservar a ambiguidade quando houver colisão. Testar o ícone no espelho com ATA anterior à nova chave. `app/escala/services/leitor_celula.py:187,542` · `app/ponto/services/espelho.py:518,693,720` · `app/relatorios/pdf_espelho.py:628` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1169,1239,1255`.

**Asserções afrouxadas**

- A composição C11 perdeu a ponta comum de 40 min no segundo dia. O novo gabarito 60 é válido para uma pendência inteira sem jornada, mas mede outra publicação. Repor a ponta comum no segundo dia, conservando as duas de 240 do primeiro. O teste de decisão revogada foi transferido para uma prova ORM. `app/ponto/tests/test_feriado_l097_c11.py:280,294,299` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1259`.
- Os A6/A6b voltaram a exigir 60 de intra com flag verdadeira e a V6 sustenta HE automática zero. O diff removeu a identidade explícita de soma dos componentes no A6 mensal e relido. Exigir HE50 e HE100 zerados junto ao total nas seis ocorrências. `app/ponto/tests/test_o280_bateria_da_lei.py:2229,2240,3742,3745,4549,4552`.
- Os pinos de intra da p6 saíram. As provas seguintes mantêm geometria, com e sem C9, e deixam de afirmar a rubrica financeira. A porta alterna as duas flags sem cobrar os 150/0 esperados no caso anterior. L-031 exige prova financeira pela INTERVALO, com flag verdadeira e falsa, período, releitura e ambas as lavras. `app/ponto/tests/test_par_pelo_turno_p3.py:40` · `app/ponto/tests/test_par_pelo_turno_p5.py:67,94` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1019` · `app/docs/LEIS.md:79`.
- As duas asserções de troca com feriado mudam quatro horas de dobra para oito e retiram 240 min de pendência. O corte do feriado sustenta a conta, mas dá esse ramo à RAMO2-HERANCA-VAO. É uma mudança distinta da virada L-132 sem feriado. `app/ponto/tests/test_feriado_um_juiz.py:1156` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1862` · `app/ponto/motor_calculo_v2.py:2757` · `app/docs/CORTES.md:658`.

**Falhas esperadas**

O `git blame` atribui os onze decoradores à conta Ronald. O recorte agregado sustenta o total. A correspondência individual e o ponto da falha na pista ficam `[nao verificado]`. Os pinos de pausa, dobra, geometria e ordem podem encobrir outra falha no mesmo teste, como reconhece a própria O280. `x_recorte_p16.txt:1` · `app/ponto/tests/test_o280_bateria_da_lei.py:5065`.

| Pino | Commit atribuído | [nao verificado]
|---|---|
| F2b mensal, faixa de 15 min `app/ponto/tests/test_o280_bateria_da_lei.py:1347` | `0227d9ad09` |
| F10h, pausa entre pares `app/ponto/tests/test_o280_bateria_da_lei.py:1620` | `513f0b18bf` |
| F10h, prorrogação da cauda `app/ponto/tests/test_o280_bateria_da_lei.py:1634` | `2cb3a05557` |
| F7g, prorrogação da jornada `app/ponto/tests/test_o280_bateria_da_lei.py:1887` | `af77149c64` |
| F7c, desconto da pausa `app/ponto/tests/test_o280_bateria_da_lei.py:2059` | `5d61543a8d` |
| F2b v3, decisão de cadastro `app/ponto/tests/test_o280_bateria_da_lei.py:3489` | `f6b16a7e3a` |
| F7e v3, descanso gozado `app/ponto/tests/test_o280_bateria_da_lei.py:3687` | `ad299e5cba` |
| B-B27 v3, ordem das batidas `app/ponto/tests/test_o280_bateria_da_lei.py:5055` | `da69571651` |
| FN2 e FD6, dobra por dia `app/ponto/tests/test_o280_bateria_da_lei.py:5929,5958` | `20d14dfaab` |
| K1, 440 de dobra e 30 de intra `app/ponto/tests/test_feriado_um_juiz_porta.py:391` | `29488e3bbf` |

## 11/12 19:36 · sessao 799d8850c8ce · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: impedir o fecho com irma pronta e restringir a mudanca da ancora ao D2 | onde: app/chamados/services/becos.py:60

Conferi a cópia em modo somente leitura e entrego aqui o conteúdo do `r.md`. As linhas abaixo são da cópia. O vínculo Git da árvore com `2eb6bf9e7` fica **[nao verificado]** porque a cópia veio sem metadados Git. O hash consta no recorte fornecido. `x_red_c18.txt:1`

## 1. Os três bloqueios da c17

1. **Legado já materializado — resolvido na origem.** O Resolver admite o legado sem validação quando o C6 ainda o dá por vivo. A validação preserva a materialização anterior e consulta C7 se a fila da disputa estiver vazia. O selo verifica uma chamada a `fechar` e zero replantios. `app/ponto/services/veredito_celula.py:275` · `app/chamados/services/validacao.py:858` · `app/chamados/services/validacao.py:877` · `app/ponto/tests/test_resolver_f1a.py:294`
2. **Irmã pronta — bloqueio 1.** A guarda do Resolver agora respeita a fila nos dois tipos. Com pai resolvido, o `on_commit` abre outro caminho. O beco vê as perguntas respondidas, consulta C7 e chama `fechar` mesmo com a irmã validada e ainda sem plantio. O C6 exclui a validada das vivas, e o Regularizar procura uma disputa aberta. Reproduzi uma chamada indevida a `fechar` com `HX-BECO` para irmã `hora` e `data_hora`. As mesmas sondas passaram com pai ausente ou aberto. O caso com pai resolvido pela porta HTTP fica **[nao verificado]**. `app/chamados/services/validacao.py:877` · `app/chamados/signals.py:252` · `app/chamados/services/becos.py:31` · `app/chamados/services/becos.py:60` · `app/chamados/juizes.py:1619` · `app/chamados/services/fio.py:179` · `app/chamados/services/fio.py:831` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:755`
3. **Lavra comum — resolvido na origem.** A lavra voltou à posição anterior ao `atomic` do registrador. Na colisão, ela roda em modo estrito dentro do `atomic` externo que cobre a recusa inteira. `app/chamados/models.py:3766` · `app/chamados/models.py:3773` · `app/chamados/services/materializacao.py:1931` · `app/chamados/veredito_lavrado.py:276`

Com fila vazia, a cauda consulta o C7 da própria disputa. Na sonda em memória, uma muda viva ou uma resposta sem veredito impediu `fechar`. Uma pergunta de outra disputa ficou fora da consulta. A eleição da outra metade do intervalo também exige a mesma disputa. C7 ausente levantou `AttributeError` e C7 falho propagou o `RuntimeError` injetado. O caminho do callback tem o `engolir` preexistente. `app/chamados/services/materializacao.py:2305` · `app/chamados/services/materializacao.py:2396` · `app/chamados/services/materializacao.py:150` · `app/chamados/models.py:2072` · `app/chamados/models.py:2086` · `app/chamados/signals.py:247`

## 2. Atomicidade da recusa D2

Na porta `_carimbar_recusa`, a releitura inclui a célula. Com lâmpada `is True` e aceite do escritor, carimbo, autor, instante, lavra, motivo e ocorrência aplicável ficam na mesma transação. Uma exceção reverte a escrita e restaura a instância. A falha da irmã sem destino também sobe e impede que a principal ganhe outra recusa. A ocorrência exige destino e aceite do carimbo ou mudança real de motivo. `app/chamados/services/materializacao.py:1915` · `app/chamados/services/materializacao.py:1938` · `app/chamados/services/materializacao.py:1944` · `app/chamados/services/materializacao.py:2265` · `app/chamados/models.py:3692` · `app/chamados/models.py:3766` · `app/chamados/tests/test_a27_recusa_com_dono.py:150`

Com `False` ou `None`, **o carimbo e a lavra ficam vazios**. A recusa ainda grava o motivo novo e, havendo destino, a ocorrência. A devolução tira a validação antes da quitação e preserva a resposta e a batida alheia. O selo noturno exige esses efeitos desde S148, com a batida oposta em D+1. `app/chamados/models.py:3695` · `app/chamados/services/materializacao.py:1941` · `app/chamados/services/materializacao.py:2484` · `app/chamados/services/validacao.py:318` · `app/chamados/services/validacao.py:874` · `app/ponto/registro_batida.py:213` · `app/chamados/tests/test_a27_recusa_com_dono.py:119`

## 3 e 6. Escopo e MENOS-E-MAIS

**Bloqueio 2 — o ato da âncora ainda muda o contrato de uma pergunta anterior fora da colisão.** Toda validação direta inédita de `data_hora` antecipa **todas** as prontas de menor PK e as chama com `propagar_mudanca=True`. Se uma anterior sem relação com a âncora muda de escopo sob a trava, a exceção interrompe a validação da âncora antes do seu carimbo. No lote comum, a mesma recusa entra em `erros` e o lote segue. m1 e m14 justificam preservar o commit anterior quando ele causa a colisão e devolver a âncora no próprio ato. Esses selos deixam sem prova a mudança de contrato para a anterior sem colisão. A fatia ainda excede o item 1 da decisão 1855. `app/chamados/services/validacao.py:814` · `app/chamados/services/validacao.py:830` · `app/chamados/services/materializacao.py:2380` · `app/chamados/services/materializacao.py:2464` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:458` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:461`

Do c17 ao c18, saíram o atalho terminal, o adiamento geral do beco e a contagem especial do lote comum. Voltaram o fecho avulso com fila vazia e a lavra comum na posição da base. Entraram os selos de S148 noturno, legado e Regularizar pelo Fio. A validação ainda transporta IDs tentados e contagem da âncora para a cauda. Também sobrou o auxiliar de teste `_confirmar_pai_resolvido_e_autocommit`, sem chamada na cópia. `app/chamados/services/validacao.py:877` · `app/chamados/services/validacao.py:891` · `app/chamados/services/materializacao.py:2475` · `app/chamados/signals.py:247` · `app/chamados/models.py:3766` · `app/chamados/tests/test_a27_recusa_com_dono.py:79` · `app/chamados/tests/test_a27_recusa_com_dono.py:471` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/ponto/tests/test_resolver_f1a.py:294`

Os diffs fornecidos mostram reuso da lâmpada, do escritor de carimbo e do C7. A captura genérica da materialização agora relança a falha marcada da colisão, e a lavra estrita relança a falha do juiz. O tratamento comum preexistente continua nas mesmas fronteiras. O incremental fornecido não lista escrita em `app/docs/`. A verificação Git desse diretório no acumulado fica **[nao verificado]**, pois o patch acumulado o exclui. `app/chamados/models.py:3692` · `app/chamados/models.py:3774` · `app/chamados/services/materializacao.py:2265` · `app/chamados/services/materializacao.py:2308` · `app/chamados/veredito_lavrado.py:276`

## 4. Mutantes

Reapliquei m1–m17 isoladamente em memória. Para cada um, rodei um selo dirigido e obtive **uma falha de asserção e zero erros**. Os 61 testes locais selecionados passaram na cópia original. No anexo com banco, a candidata tem 249 verdes e todos os mutantes têm falhas. m3 e m8 também têm erros nessa rodada. A causa desses erros adicionais fica **[nao verificado]**. `app/chamados/tests/e4_catracas.py:4` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:29` · `app/ponto/tests/test_resolver_f1a.py:61` · `app/ponto/tests/test_resolver_passa_na_frente.py:116` · `x_red_c18.txt:1` · `x_red_c18.txt:12` · `x_red_c18.txt:17`

| Mutantes | Efeito verificado |
|---|---|
| m1, m14, m15, m17 | Commit anterior preservado, devolução da âncora no próprio ato, total repassado e tentativa única. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:458` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:461` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:777` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:792` |
| m2, m5, m6, m7, m16 | Irmã pronta segura o fecho direto, o legado consulta C7 e o carimbo terminal sozinho conta zero. R2 e R4 fixam os totais 1 e 2. `app/ponto/tests/test_resolver_f1a.py:290` · `app/ponto/tests/test_resolver_f1a.py:294` · `app/ponto/tests/test_resolver_f1a.py:307` · `app/ponto/tests/test_resolver_f1a.py:398` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:783` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:786` |
| m3, m4, m8–m13 | Lavra persistida, falha da irmã sem destino, `True` estrito, célula fresca, ocorrência condicionada e rollback. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:114` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:123` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:139` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:180` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:200` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:222` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:795` |

**Sobrou um mutante relevante.** Transformar exceção de `pode_fechar()` em veto silencioso na cauda deixou os 61 testes verdes. A sonda dirigida distingue o mutante porque exige que o erro suba. Sobrevivência na bateria com banco **[nao verificado]**. `app/chamados/services/materializacao.py:2308`

## 5. Bloqueios de c10 a c15

O caso recuperável do c15 segue resolvido. A falha depois da ocorrência da âncora sobe e reverte o ato dela, preservando a saída anterior. A cópia também conserva os selos de devolução sob a mesma trava, falha da irmã sem destino e colisão entre as metades revertidas. A conferência item a item dos demais bloqueios c10–c15 fica **[nao verificado]**, pois os laudos correspondentes não vieram no dado. `app/chamados/tests/test_a27_recusa_com_dono.py:318` · `app/chamados/tests/test_a27_recusa_com_dono.py:479` · `app/chamados/tests/test_a27_recusa_com_dono.py:150` · `app/chamados/tests/test_bug_par_projetado.py:930`

## 7. Inteira, Opus e pouso [nao verificado]

**Ainda não.** Corrigir a quitação com pai resolvido e selar Resolver → Regularizar com as duas irmãs prontas pela porta real. Restringir a mudança da âncora e manter o RED da saída anterior. Selar também a propagação da falha de C7. Depois, certificar a árvore corrigida com recorte, mutantes, inteira e Opus final no mesmo hash. Inteira, Opus final e estado do B3 **[nao verificado]**. `app/chamados/services/becos.py:60` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/chamados/services/validacao.py:814` · `app/chamados/services/materializacao.py:2308` · `CLAUDE.md:158` · `app/docs/CORTES.md:638`

D1, leitores e Vigia D2, e D3 continuam devidos na obra completa. O estado de `#51467`, `#56641` e o contador em produção ficam **[nao verificado]**. `app/docs/BACKLOG.md:2581` · `app/chamados/juizes.py:774` · `app/chamados/services/relavra_via.py:181` · `app/chamados/services/vigia_fio.py:822`

## 11/12 19:35 · sessao ddea314bdad8 · - · - · origem=Ronald (tmux)

Confirmei o commit `963934482633dff213d51a0fb14962133fb9327a` pelo Git da worktree indicada. O diff integral mantém `GUARDA_COMPETENCIA` e não altera `app/folha/`. Não acrescenta captura `except`. Os novos usos de `timezone.now()` nos testes estão em classes congeladas. Gravações e emissões históricas em produção [nao verificado]. `x_rotulos_recorte.txt:1` · `app/ponto/services/fechamento.py:39,758,777` · `app/ponto/tests/test_feriado_um_juiz_porta.py:15` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:43–47`

1. **C9 paga pausa dentro da HE.** A sonda com o pareador e o MotorComercial reais, sem ORM, usou cadastro `09–13`, 60 extras declarados antes e `04E 06S 07E 13S`. O par tem C9 `540/480`, 480 trabalhados e 60 de pausa descontada. Publica 240 pendentes e, após autorizar, paga 240 HE. No trecho `04–08` há 180 trabalhados. Acrescentar a interseção dos trechos de HE com o trabalho líquido na origem e provar 180 pendentes e 120/60 autorizados pelas lavras e TXT. O teste integrado existente usa a figura sem pausa. `app/ponto/motor_calculo_v2.py:1620–1634,2022–2038,3627–3634` · `app/docs/LEIS.md:80` · `app/ponto/tests/test_feriado_um_juiz_porta.py:945–1003`
2. **O teto de 26 h perde no pós-fecho.** Reproduzi em memória DNA `07–06`, `07E` em D e `09:30S` em D+1. O ramo principal separa e a pós-passagem fecha o par de 26h30, pois o teto diário é 27h. A segunda pós-passagem tem a mesma lacuna. Preservar suas guardas e aplicar também o teto de 26 h. Cobrar 26 h e 26h+1s com teto cadastrado maior. M7 só ataca o ramo principal. `app/ponto/turnos.py:1049–1065,1140–1152,1408,1457` · `app/docs/PROMPTS.md:2852` · `x_mutantes_p16.patch`
3. **O C9 volta ao template com DNA vazio ou parcial.** Para `20E→05S` e template `20–00`, o pareador real devolveu C9 `540/480` com `{}` e com DNA contendo somente D+1. O motor também reduz `{}` a `None` em duas entradas. Preservar a distinção e validar explicitamente qualquer regra de folga-feriado dependente de marcos de template. `app/ponto/turnos.py:1266,1528,3274–3279` · `app/ponto/motor_calculo_v2.py:548–551,1004–1008` · `app/escala/utils.py:104–109` · `app/ponto/tests/test_feriado_um_juiz_porta.py:744–756`
4. **C9 FT longo tem dois valores de noturno.** Executei os dois medidores reais para `21D→23D+1`, sem pausa e com prorrogação. O medidor do motor retorna 1.560 e o da partição, que lê a união das janelas, retorna 1.500. A partição de FT-feriado mede de novo mesmo com C9. Mensal e DiaPago consomem seu valor, enquanto a soma do espelho lê o período. Publicar a união no escritor e exigir igualdade no C9 acima de 17 h que alcança a segunda janela noturna. `app/ponto/motor_calculo_v2.py:123–135,169–178,1121–1125` · `app/ponto/calculador/regras.py:405–408,432–450` · `app/ponto/services/fechamento.py:1222–1225` · `app/ponto/services/dia_pago.py:271–279` · `app/ponto/services/espelho.py:99–103`
5. **O riscado diverge entre leitores.** O espelho procura exclusivamente `instante_batida`, que a ata antiga pode não ter. Pode também substituir a grade já marcada ao encontrar órfã no mesmo minuto. Seu tooltip ainda lê o marco da grade. Calendário lê o marco do motor, mas o novo badge chama de pendente até o dia recusado. PDF imprime a lista e o estado do espelho. Acrescentar testes de ata antiga, colisão com órfã e recusa. Preservar a identificação comprovada e o sentido, marco e estado publicados. `app/escala/services/leitor_celula.py:173–194` · `app/ponto/services/espelho.py:691–727,878–887` · `app/templates/ponto/espelho.html:250` · `app/colaboradores/services/calendario.py:717–731` · `app/templates/colaboradores/partials/_calendario_grade.html:131–133` · `app/relatorios/pdf_espelho.py:629–643` · `app/ponto/tests/test_feriado_um_juiz_porta.py:847–859,1225–1257`
6. **A suite ampla já tem RED confirmado.** Executei os sete métodos B1 em memória, com `SimpleTestCase` substituído por `unittest.TestCase`. Um falhou porque exige a derivação removida em espelho. Migrar a prova para exigir as duas pontas publicadas e ausência de segunda decisão. Dois dublês de módulos do recorte amplo também não oferecem a nova API. A execução integrada desses dublês está [nao verificado]. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:156–172` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:251–252` · `app/chamados/tests/e3_lu3_apoio.py:133–135` · `app/ponto/services/espelho.py:392–397,420`

`PeriodoCalculo.c9` tem uma atribuição na apuração, com o valor do pareador. Restam fallbacks legados na data civil do `DiaPago` quando o mapa não responde e no motor para previsto, intervalo e limite comercial em caso de erro. O fechamento normal entrega o mapa. A ausência de chave nessa porta em produção está [nao verificado]. `app/ponto/motor_calculo_v2.py:1444–1448,1518–1524,2825,3071,3789–3792` · `app/ponto/services/dia_pago.py:126–132` · `app/ponto/services/fechamento.py:1452`

O novo rótulo C9 também chama de fechado qualquer snapshot antigo da mesma chave. Um leitor de migração pode preservar o significado da lavra antiga até sua atualização. O dado raspado não informa se existe snapshot antigo ativo [nao verificado]. `app/ponto/services/teto_na_lista.py:8,91–109` · `app/escala/services/cadastro_realidade.py:429–439` · `app/config/crons.py:521`

_12144 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
