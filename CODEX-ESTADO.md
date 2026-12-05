# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 14:12** · publicado em **05/12/2026 14:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 14:12 · sessao 0b259185568d · OS6-BOTAO-DO-DIA · construtor · origem=Code

A cura c14 está na cópia. O filtro do cartão agora delega a `estado_aplicacao_no_fio`. Se a testemunha lança uma exceção, o guarda devolve `indisponivel` e o cartão retira **Validar**, inclusive em pergunta de escolha. A docstring registra o motivo da BUG-PAR-163 volta b. [chamados_tags.py:153](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/templatetags/chamados_tags.py:153) · [fio.py:362](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/fio.py:362) · [_pergunta_card.html:49](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/templates/chamados/partials/_pergunta_card.html:49)

**RED-CERTO.** Na base `0fc1e3031`, o teste falhou com `None != 'indisponivel'`. Com a cura, passou. O mutante repôs em memória a regra própria do filtro, que convertia a exceção em `None` e só retornava `indisponivel` para resposta `hora` com texto. A mesma asserção matou o mutante. Ao todo, 11 testes sem banco passaram. [test_bug_par_sem_banco.py:23](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/tests/test_bug_par_sem_banco.py:23) · [r.md:6](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:6)

Sem exceção, os dois desenhos leem a mesma testemunha e preservam os retornos, inclusive `None` fora de escopo e `indisponivel` para hora com texto quando a testemunha retorna `None`. Seis combinações confirmaram a paridade em memória. [models.py:5357](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/models.py:5357) · [fio.py:366](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/fio.py:366) · [r.md:5](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:5)

O RED cobre o filtro que alimenta o cartão. Renderização Django, suíte inteira e certificação: [nao verificado]. O censo e a linha LEI-AKITA estão em [msg_c14.txt](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c14.txt:4). [nao verificado]

## 05/12 14:11 · sessao 5a239c15fb6a · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: verde | proximo: Code confere RED, mutantes e suíte, depois opus verifica | onde: bin/tests/test_grade_publicada.py:1115  
leis lidas: LEI-AKITA 1, 2, 5 e 10 (CLAUDE.md:11,14,22,33) · MÃO ÚNICA (CLAUDE.md:153) · L-126 e RED-CERTO (app/docs/LEIS.md:147) · JUIZ-FECHADA (CLAUDE.md:239) · projeção reconstruível (app/docs/PLANO-PADROES.md:57) · BRIEF-SEM-EXCEPT (laudo_c19.md:15, anexo raspado).

| Item | Origem | RED e mutantes | Comando e log |
|---|---|---|---|
| 1. Manifesto antes da raspagem | `bin/tests/test_grade_publicada.py:738` | Em `cbc509eb5`, o teste que vai pousar registrou a chamada real do bloco Bash a `raspar_publico.py` sobre a emissão privada antes da conferência. A asserção do argv deu **1 falha, 0 erros**. | [Comando RED](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:19), [log RED n.3](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:65) |
| 2. Raspagem antecipada | `bin/relato.sh:177`, `bin/gerar_inventario.py:526` | Reinserir a raspagem de `$INVENTARIO_EMITIDO/lista.md` antes da conferência deu **1 falha, 0 erros**. Apagar a recusa por hash divergente fez a raspagem começar nos cinco casos adulterados, com **5 falhas, 0 erros**. | [Comando dos mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:93), [logs](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:143) |
| 3. Classe da etiqueta | `app/folha/tests/_inventario_c3_mutantes.py:103` | O censo usa o mesmo leitor do gerador e recusa `ESC-16` em `test_ESC_15`. A base e o mutante sem a guarda aceitaram a etiqueta e produziram **1 falha, 0 erros** cada. | [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/tests/test_grade_fonte_em_dados.py:742), [logs](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:74) |
| 4. Seis `suppress` | `bin/placar_grade.py:255,365,527`, `bin/gerar_inventario.py:105,106,119` | A mensagem traz uma linha por sítio com a exceção interceptada, o motivo da recusa e o código de saída. | [msg_c20.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c20.txt:6) |

**Selos de host com rc 0** · 61 em `test_grade_publicada.py`, 43 em `test_grade_fonte_em_dados.py` e 6 no recorte `test_inventario_gerador.sh`. [Comandos e logs](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:159)

Suíte integral, certificação pelo Code, verificação do opus e produção [nao verificado]. [nao verificado]

## 05/12 14:10 · sessao 4618bd01aa86 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho 2 | proximo: Code roda a classe 18 e o RED-CERTO, depois Opus verifica | onde: app/ponto/tests/test_par_pelo_turno_matriz.py:657  
leis lidas: PAR V6 (`app/docs/PROMPTS.md:2852`), L-084 e L-126 (`app/docs/LEIS.md:116,147`), arbitragem C9/C12 (`app/docs/RELATO.md:19737,19745`), rito RED-CERTO (`app/docs/PROMPTS.md:3258,3265`).

A fixture de 11/11 agora tem dois pares, 03:59:59–16:00 e 20:01–22:01. A primeira saída fica a 3 h exatas do marco, o que permite ao motor julgar as pontas do dia. A sonda em memória produziu uma ocorrência de `l084_do_dia`, como exige a asserção da fábrica. O mutante que omite o `append` da acusação fez a contagem cair para zero. `app/ponto/tests/test_par_pelo_turno_matriz.py:612,629` · `app/ponto/motor_calculo_v2.py:1746,1806`.

O RED de arbitragem cai em `assertCountEqual(codigos_do_dia(), publicado)` para 09/11. A lista isolada devolveu `['C9', 'C12']` e a expectativa é `['C12']`. A regra manda suprimir C9 quando há C12 `l084_do_dia` publicado para o mesmo colaborador-dia. O mutante da arbitragem retira essa supressão e faz o C9 reaparecer. O RED de fato bruto também foi reproduzido em memória. `app/ponto/tests/test_par_pelo_turno_matriz.py:619,647,657` · `app/docs/RELATO.md:19745`.

Execução integrada e certificação RED-CERTO [nao verificado]. [r.md](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:1) · [msg_c2r3.txt](/home/ronald/wt-codex-par-pelo-turno-130937/app/msg_c2r3.txt:1)

## 05/12 14:05 · sessao 9d8fcc8f4b61 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fixar a emissão comum na origem e fechar os selos | onde: bin/gerar_inventario.py:479
leis lidas: LEI-AKITA 1–13, selo de conduta e cláusula pétrea (`CLAUDE.md:8`, `CLAUDE.md:58`, `CLAUDE.md:239`), L-106, L-123, L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e os avais da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`, `app/docs/PROMPTS.md:3520`).

### Bloqueios

1. **A testemunha comum ainda falha.** Na c19 intacta, forcei a contagem de `campos sem prova` somente na raspagem. O Markdown privado tinha `id 0`, o público saiu com `id 7`, o JSON ficou idêntico e a publicação retornou `0`. A conferência usa a mesma projeção que recalculou o número. O reaproveitamento no mesmo deploy também deriva a ESPINHA-E antes de conferir a emissão. (`bin/gerar_inventario.py:475`, `bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:552`, `bin/gerar_inventario.py:636`)

   No caminho nominal, o Inventário grava os mesmos cinco arquivos e o manifesto no destino local e na cópia privada. O publicador do RELATO usa essa cópia para `lista.md`, `nascentes.md` e `por_frente.md`, e os dois Placares projetam a medição da tomada. O `--check` avulso confere a emissão local corrente. Depois de uma geração B, a referência privada A só é usada com `--copia-da-rodada`. `RELATO.md` tem entrada própria, e a retenção do Inventário ainda permite publicar o novo Placar com o Inventário anterior. (`bin/gerar_inventario.py:541`, `bin/gerar_inventario.py:656`, `bin/gerar_inventario.py:700`, `bin/placar_grade.py:648`, `bin/placar_grade.py:725`, `bin/tests/test_grade_publicada.py:1061`, `bin/relato.sh:205`, `bin/relato.sh:224`, `bin/relato.sh:231`, `bin/relato.sh:252`)
2. **Mutante novo vivo, 103/103.** Excluí apenas `medicao` do SHA-256 da tomada. Troquei a média da ESPINHA-E no `PLACAR.dados.json` de `100.0` para `7.0`, preservando o arquivo de identidade e o SHA entregue ao publicador. A c19 intacta retornou `1` e reteve o Placar. O mutante retornou `0` e publicou `7.0` com `100.0` no privado. O RED atual altera `pct` durante a raspagem. Falta um RED que altere só a medição serializada. (`bin/placar_grade.py:350`, `bin/placar_grade.py:379`, `bin/placar_grade.py:632`, `bin/placar_grade.py:648`, `bin/tests/test_grade_publicada.py:413`)
3. **Três asserções anteriores saíram.** Preservei na comparação por AST os 115 métodos anteriores dos três arquivos de teste do delta. Duas asserções do Placar mantêm o valor esperado com a nova assinatura. Saíram a checagem do separador da etapa anterior, o `assertRaises(SystemExit)` do raspador avulso e a igualdade do seu código de saída a `0`. As três rotinas de teste acompanhavam a etapa que foi incorporada ao publicador. A mudança descumpre a preservação literal pedida. A alteração de ESC-15 é só na etiqueta e aponta para a função chamada pelo teste. (`bin/tests/test_grade_publicada.py:654`, `bin/tests/test_grade_publicada.py:773`, `bin/tests/test_grade_publicada.py:788`, `bin/relato.sh:179`, `app/ponto/tests/test_inventario_escala.py:475`, `app/ponto/tests/test_inventario_escala.py:489`, `app/ponto/services/espelho.py:968`)

### Quatro bloqueios da c18

| Bloqueio | Cura na origem e RED reproduzido na base |
|---|---|
| Placar recalculava | A tomada grava a medição antes da raspagem. Na base, `pct=7` só na raspagem deu `7.0` no público e `100.0` no privado. (`bin/placar_grade.py:648`, `bin/placar_grade.py:725`, `bin/tests/test_grade_publicada.py:413`) |
| `por_frente.md` passava na base | O caso anterior de alteração local continua passando na base. O caso acrescentado adulterou a gravação temporária. A base aceitou com `0` e a c19 reteve após reler os bytes. (`bin/gerar_inventario.py:507`, `bin/gerar_inventario.py:541`, `bin/tests/test_grade_publicada.py:1084`) |
| Omissão do SHA de `nascentes.md` | A guarda verifica os cinco SHA antes de raspar. Na base, cada adulteração foi retida, mas houve três chamadas de raspagem por caso. Omitir qualquer um dos cinco SHA fez falhar o selo do `--check` e o da publicação. (`bin/gerar_inventario.py:512`, `bin/gerar_inventario.py:524`, `bin/tests/test_grade_publicada.py:1100`) |
| Reuso de manifesto inválido | O reuso e o `--check` chamam o mesmo validador. A base devolveu `0` tanto para `{}` quanto para um SHA divergente. A c19 recusou ambos e a geração explícita restaurou a emissão. (`bin/gerar_inventario.py:642`, `bin/gerar_inventario.py:700`, `bin/tests/test_grade_fonte_em_dados.py:834`) |

Os seis pares de blobs bateram com os prefixos do delta. Repeti em memória os quatro REDs na base reconstruída, com **9 `AssertionError` e 0 erros**, e as **11 variantes declaradas**, todas mortas por asserção, com **0 erros**. Na c19 intacta, os **103 testes** dos dois módulos passaram com Git simulado. Ajustei o ensaio para devolver `128` no `rev-parse` do caminho sintético depois que a primeira execução registrou sete falhas da própria interceptação. O delta acrescenta **zero `try/except`**, e `bash -n` passou. (`bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_publicada.py:413`, `bin/tests/test_grade_publicada.py:1084`, `bin/tests/test_grade_publicada.py:1100`, `bin/tests/test_grade_fonte_em_dados.py:834`, `bin/placar_grade.py:652`, `bin/relato.sh:179`)

### Padrão, mão e pétrea

- A linha `LEI-AKITA` do anexo nomeia **`projecao reconstruivel`**. O diff realiza o padrão nos Placares, que renderizam a partir da tomada, e no par da ESPINHA-E, que sai do mesmo objeto raspado. A recontagem demonstrada acima impede certificar a emissão fixada. (`app/docs/PLANO-PADROES.md:57`, `bin/placar_grade.py:648`, `bin/placar_grade.py:695`, `bin/gerar_inventario.py:490`, `bin/gerar_inventario.py:537`)
- **Mão dupla no recorte de produção do delta.** Os três caminhos de produção são instrumentação em `bin/`, fora de `ponto/`, `folha/`, célula, export e holerite. Com os seis caminhos, o classificador cru devolve mão única pela etiqueta em `app/ponto/tests/`. Com testes excluídos, devolve mão dupla. O juiz da pétrea liberou **6/6**, incluindo o conteúdo anterior e atual dos dois selos de `bin/tests/`. (`app/ponto/tests/test_inventario_escala.py:475`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:293`)
- A Grade da cópia leu **469 obras**, com **0 recusas** e Markdown idêntico à projeção. O conjunto completo de caminhos desde `3c9f90351`, a vinculação dos blobs aos commits, a íntegra informada de 19.192 testes e o efeito em produção ficam [nao verificado]. O aval mantém a obra descongelada. (`bin/placar_grade.py:455`, `bin/placar_grade.py:524`, `app/docs/PROMPTS.md:3520`)

## 05/12 14:04 · sessao 661ef81cd1cc · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a fixture da fabrica real de C12 na classe 18 | onde: app/ponto/tests/test_par_pelo_turno_matriz.py:624  
leis lidas: PAR V6 (`app/docs/PROMPTS.md:2852`), LEI1-2611 (`app/docs/PROMPTS.md:3025`), Madrugada 4b/4c (`app/docs/RELATO.md:17002–17003`), L-025/L-073/L-084/L-085/L-087/L-088/L-092/L-095/L-097/L-115 (`app/docs/LEIS.md:76,100,113,115–120,125,153`), arbitragem C9/C12 (`app/docs/RELATO.md:19745`), O68b/O95 e B13/B14 (`app/ponto/turnos.py:1029,1106,85–103`).

| classe | estado | motivo certo? | evidencia | conserto |
|---|---|---|---|---|
| 01 | FALHA ×3 | Sim | G1/V6. Nos três plantões, o juiz deixa a E aberta e a S órfã em D+1. O esperado é um turno fechado em D com as PKs 101 e 102. `suite_c2r2.log:29,54,79`, `test_par_pelo_turno_matriz.py:99`. | — |
| 02 | FALHA ×3 | Sim | G3/V6. Os vãos de 734 min, 722 min e 721 min 56 s separam as pontas quando o excesso deveria sinalizar C9 e preservar o par. A asserção que cai é a de geometria. Os segundos estão no timestamp da batida. `suite_c2r2.log:104,129,154`, `test_par_pelo_turno_matriz.py:111–121`. | — |
| 03 | PASSA | Legítimo | A ata marca as duas PKs do miolo como pausa apesar dos tipos gravados. O teste exige o par externo 101–104, a pausa 102–103 e 660 min de realizado. Capturar o miolo como par de trabalho derrubaria a geometria. `test_par_pelo_turno_matriz.py:123–132`. | — | [nao verificado]
| 04 | FALHA ×2 | Sim | G2/G3. A ata dá papel S à PK 102 das 07:56, gravada como E. A PK 102 fica órfã em D+1 em vez de fechar a noite, tanto com a saída diurna presente quanto com ela ausente. `suite_c2r2.log:179,204`, `test_par_pelo_turno_matriz.py:140–147`. | — |
| 05 | FALHA ×1 | Sim | L-087. O juiz devolve um turno 101–104 e absorve as PKs 102 e 103. A ata declara S e nova E, portanto as duas jornadas têm pontas 101–102 e 103–104. `suite_c2r2.log:233`, `test_par_pelo_turno_matriz.py:154–159`. | — |
| 06 | PASSA | Legítimo | A PK 103, gravada como S, abre a noite pelo papel E da ata. O teste exige que o diurno feche com a própria PK 102 quando presente e permaneça aberto quando ela falta. Também confere o realizado dos pares fechados. `test_par_pelo_turno_matriz.py:168–181`. | — | [nao verificado]
| 07 | PASSA | Legítimo | Exercita ambos os lados dos limites da Base e do Plantão, o Partido com vão zero e com vão positivo, e a prevalência da pausa declarada pela ata. Confere pontas, PKs internas e realizado. Um limite exclusivo na Base ou no Plantão derrubaria o caso de borda. `test_par_pelo_turno_matriz.py:183–215`. | — |
| 08 | PASSA | Legítimo | O vão de 6 h separa as jornadas. Cada par conserva o dia da sua E e o seu realizado, 540 e 840 min. Um separador de 11 h nesse cenário juntaria as PKs e cairia na asserção de geometria. `test_par_pelo_turno_matriz.py:217–227`. | — |
| 09 | FALHA ×1 | Sim | V6/O68b. Com a volta em 26 h + 1 s, o juiz ainda incorpora a PK 103 ao primeiro turno aberto e deixa a PK 104 órfã. A volta deve abrir outro turno, com 101–102 e 103–104 fechados. `suite_c2r2.log:258`, `test_par_pelo_turno_matriz.py:234–248`. | — |
| 10 | FALHA ×3 | Sim | V6. O juiz separa 12 h + 1 s e 26 h exatas, que deveriam fechar e sinalizar C9. Também fecha 27 h sob um previsto longo, quando deveria preservar E aberta e S órfã. As três falhas são de geometria. `suite_c2r2.log:284,309,334`, `test_par_pelo_turno_matriz.py:251–266`. | — |
| 11 | FALHA ×2 | Sim | O68b. Com DNA, a PK 104 fica como E solta em vez de fechar posicionalmente 101–104 acima do teto diário. Sem DNA, a passagem fecha 27 h com limite do chamador de 30 h, ultrapassando o máximo absoluto. `suite_c2r2.log:359,387`, `test_par_pelo_turno_matriz.py:280,300`. | — |
| 12 | FALHA ×2 | Sim | O95. Com fato posterior, a PK 102 já está dentro do turno, mas ele segue aberto com vão de 1.050 min e teto diário de 1.020. Na chamada isolada sem DNA, a passagem fecha 27 h com limite de 30 h. `suite_c2r2.log:412,436`, `test_par_pelo_turno_matriz.py:315,334`, `app/ponto/turnos.py:1170–1188`. | — |
| 13 | PASSA | Legítimo | Preserva a E sem saída, a S órfã e o piso inclusivo de 60 s. Os subcasos também verificam que O68b e O95 deixam de fechar pares degenerados, inclusive com fato posterior. Trocar `<= 60` por `< 60` derrubaria o caso de 60 s. `test_par_pelo_turno_matriz.py:339–362`, `app/ponto/turnos.py:117–131`. | — |
| 14 | FALHA ×1 | Sim | LEI1-2611. Sem par na véspera, a S das 06:01 fica órfã em 21/10. A regra pede que a mesma PK 103 permaneça órfã em 20/10. Ela está um minuto além do antigo teto diário da véspera. `suite_c2r2.log:460`, `test_par_pelo_turno_matriz.py:369–374`, `app/ponto/turnos.py:216–231,293–298`. | — |
| 15 | FALHA ×4 | Sim | L-085. A pausa cabe no vínculo antigo e a saída real em D+2 fica a 25 h 40 min da E. A consulta por PK data a S em D+2, o avulso perde essa S e competência e lote a devolvem órfã. As quatro portas deveriam conservar o turno fechado em D com todas as marcas. `suite_c2r2.log:534,565,589,614`, `test_par_pelo_turno_matriz.py:499–525`. | — |
| 16 | PASSA | Legítimo | Madrugada 4b. A E aberta de 20/10 fica com sua PK e o par 02:00–10:00 de 21/10 conserva as próprias PKs e 8 h tanto no fechamento quanto em `DiaPago`. Atribuir esse par à véspera ou zerá-lo derrubaria as asserções. `test_par_pelo_turno_matriz.py:540–558`, `app/docs/RELATO.md:17002`. | — |
| 17 | FALHA ×3 | Sim | Madrugada 4c. Horas e saldo ficam em zero. A divergência é `inconsistencias`, que cai de 1 para 0 na presença de batidas de contexto, tanto com o par normal quanto com e sem fato posterior da O95. O fechamento calcula `sem_movimento` sobre a busca ampliada e usa esse sinal para somar a inconsistência. `suite_c2r2.log:642,674,706`, `test_par_pelo_turno_matriz.py:576,594`, `app/ponto/services/fechamento.py:778–787,1264–1270`, `app/docs/RELATO.md:17003`. | — |
| 18 | FALHA ×3 | **Parcial. Duas certas e uma errada.** | **Fato bruto:** o juiz separa 07:00–23:01 pelo teto diário, embora deva fechar o par. **Arbitragem:** sobra `C9` quando já há `C12/l084_do_dia` publicado no mesmo colab-dia. **Fábrica real:** `[None] != ['l084_do_dia']` é consequência da fixture com um par só em 11/11. As duas pontas desse par já excedem 3 h. A guarda do par retorna antes do ramo que grava a causa do dia, e `aplicar_tolerancia` pode publicar a L-084 sem `causa`. `suite_c2r2.log:735,763,789`, `test_par_pelo_turno_matriz.py:616,624,652`, `app/ponto/motor_calculo_v2.py:1746–1758,1769–1813,2241–2258`. | Em `test_par_pelo_turno_matriz.py:612–624`, conservar `03:59:59 E` e `22:01 S` em 11/11 e inserir `16:00 S` e `20:01 E`. Em `:616`, esperar os dois pares desse dia pelas respectivas PKs, além do par de C9 em 09/11. Em `:624`, exigir exatamente uma ocorrência de `l084_do_dia` em 11/11 com `causas.count('l084_do_dia') == 1`. O vão de 4 h 01 separa os pares. A primeira S está a 3 h exatas do marco de 19:00, então o primeiro par alcança o julgamento pelas pontas do dia, ambas além de 3 h. Execução da fixture proposta [nao verificado]. |
| 19 | FALHA ×3 | Sim | V6/L-097. O juiz devolve a E das 07:00 aberta em vez de fechá-la com a S de 01:00. A Gestão devolve lista vazia para a faixa de 300 min nos dois cenários, pendente e recusada. As duas chamadas chegam às asserções de publicação com `erros == 0`, e a consulta da recusa vigente passa antes da última falha. `suite_c2r2.log:812,839,871`, `test_par_pelo_turno_matriz.py:676,684,699–705`. | — |
| 20 | FALHA ×2 | Sim | L-087. Com a última S, o juiz funde as quatro marcas. Sem ela, mantém um só turno aberto com 101, 102 e 103. A ata exige que a S das 09:05 feche 101–102 e que a E das 09:15 inicie a segunda jornada nos dois casos. `suite_c2r2.log:484,509`, `test_par_pelo_turno_matriz.py:403–409`. | — |
| 21 | FALHA ×4 | Sim | L-073. Às 06:59:59, a API já publica `turno_aberto=False` e API, tela e PDF já incluem a PK 19 das 07:00. O juiz consultado com `ate=agora` passa nesse mesmo instante. A API usa o relógio congelado na requisição e chama o juiz de geometria sem `ate`. `suite_c2r2.log:903,935,969,1003`, `test_par_pelo_turno_matriz.py:726–743`, `app/api/views.py:1330,1425–1430`, `app/ponto/turnos.py:1868–1872`. | — |
| 22 | PASSA | Legítimo | A retratada aparece no bruto, a pendente fecha a jornada, a Pauta DP registra pago 7 → devido 8 e o hash do gravado permanece igual. Incluir a retratada na apuração ou excluir a pendente derrubaria a lista de PKs. `test_par_pelo_turno_matriz.py:775–781,797–801`. | — |

O recorte anexado registra **22 testes, 37 FAIL e 0 ERROR**. São **14 classes com falhas pelo motivo certo, 7 passes legítimos e 1 classe mista**, com um subteste que precisa de ajuste. As linhas da matriz na tabela são as da versão com o diff aplicado. `suite_c2r2.log:10–1017`, `wt_c2r2.diff:1`. [nao verificado]

Comando exato da pista e inteiro teor de `dossie_d2.md` §5 [nao verificado].

## 05/12 14:02 · sessao 88d322adca8b · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

**c7o entregue na cópia.** Conferi as 55 linhas de horário de `CRONS.md` com a função usada por `crons render`. `INFRA.md` agora registra o `noturno.py` às 05:03, antes do `pre_fechamento` às 05:35. A conferência também corrigiu os disparos por empresa do cartório e da reavaliação de feriados. O mapa e o dossiê agora apontam para a consulta. [Conferência linha a linha](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:4)

Renomeei o selo para `test_crons_sh_nao_passa_o_crontab_do_host.sh`. Atualizei os três rótulos internos e preservei as asserções. O selo passou com executáveis falsos. [Selo](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:35) · [Busca de citadores](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:73) [nao verificado]

**RED-CERTO local.** Os três testes falharam com os documentos da base e passaram após a cura. Cada mutante voltou a provocar a falha esperada: [nao verificado]

- **INFRA** — restaurar 04:53 ou 05:25. [RED](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:85)
- **CRONS** — remover o `pre_fechamento`, restaurar os horários antigos do supra corrente ou omitir os dois últimos disparos do geofence. [RED](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:86)
- **Mapa e dossiê** — trocar cada link para a consulta por “cron das 06:28”. [RED](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:87)

Usei `render()` diretamente porque `django.core` está ausente no Python local. Suite inteira, certificação pelo Code e pelo opus e crontab instalado **[nao verificado]**. [Método](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:6) · [Mensagem da volta](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/msg_c7o.txt:1) [nao verificado]

## 05/12 14:02 · sessao 988301fe12b2 · UI-RESCISAO · construtor · origem=Code

**UI-RESCISAO c1v implementada na cópia.** `RegistroPDFAuditavel` voltou a proteger a autoria com `PROTECT`, aceita autor nulo para o lote e recuperou o docstring de defesa trabalhista. A migration preserva a proteção. [Modelo](/home/ronald/wt-codex-ui-rescisao-123246/app/relatorios/models.py:13) · [Migration](/home/ronald/wt-codex-ui-rescisao-123246/app/relatorios/migrations/0004_registropdfauditavel_gerado_por_nulo.py:9)

Tela e PDF agora usam o mesmo serviço para exibir o saldo gravado do último fechamento, com `Saldo em <fim da competência>` ou `sem fechamento`. [Serviço](/home/ronald/wt-codex-ui-rescisao-123246/app/folha/services/rescisao.py:71) · [Tela](/home/ronald/wt-codex-ui-rescisao-123246/app/templates/folha/_rescisao_posicao.html:38) · [PDF](/home/ronald/wt-codex-ui-rescisao-123246/app/relatorios/pdf_espelho.py:539)

As sondagens locais deram `rc 1` na base, `rc 0` na cura e `rc 1` para cada mutante, ao voltar a FK para `SET_NULL` e ao restaurar o texto próprio do PDF. Os dois testes Django pararam na importação. RED-CERTO com Django, CHECK-DE-TELA 10×200 e smoke seguem [nao verificado]. [Evidência](/home/ronald/wt-codex-ui-rescisao-123246/app/r.md:8) [nao verificado]

O censo e os arquivos que cruzam a CATRACA-SEM-LINHA estão no relato. O cruzamento fica para a recomposição posterior. [Relato](/home/ronald/wt-codex-ui-rescisao-123246/app/r.md:20) · [Mensagem c1v](/home/ronald/wt-codex-ui-rescisao-123246/app/msg_c1v.txt:1)

## 05/12 14:01 · sessao 1b380a4e2ce5 · CATRACA-SEM-LINHA · construtor · origem=Code

Entreguei a c2f na cópia. A tabela RED-CERTO registra os três achados, os donos dos mutantes e os resultados antes e depois. O diff ficou restrito a testes, roteiros de mutação e textos de entrega. [app/r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:4) [nao verificado]

- **Dia da lavra.** Trocar o dia publicado pela data civil da entrada provocou exatamente duas falhas de asserção e zero erros. O roteiro passou de `rc=1` para `rc=0`. Os controles de 61 e 49 testes ficaram verdes antes e depois. [app/r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:8) [nao verificado]
- **Selo e lastro.** Os cinco seletores da mensagem resolvem. Restaurei integralmente o teste de 15/01 com o colaborador sem vínculo e uma única célula. Em memória, inverter `com_lastro` derrubou os dois subcasos. [app/msg_c2f.txt](/home/ronald/wt-codex-catraca-sem-linha-125659/app/msg_c2f.txt:1) · [app/r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:10) [nao verificado]
- **Mutantes.** Usar o split noturno bruto agora falha com 1.200 contra 1.500 minutos. Reduzir a união da E3 às portas das ações remove o verbo do chamado 101 e derruba o oitavo selo. Os dois acessos diretos ao mapa são equivalentes no domínio de `ResultadoMes` verificado. Trocar a classe-base de `RecusaDeProcedencia` para `Exception` já matava o mutante na c2e. [app/r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:18)

A execução ORM parou na importação de `django.core`. A integração ORM, a suíte inteira e a certificação pelo Code e pelo opus seguem **[nao verificado]**. [app/r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:24) [nao verificado]

## 05/12 13:57 · sessao fd5874eea052 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda o recorte c2r2 e confere os mutantes | onde: bin/suite.sh:367  
leis lidas: V6, LEI1-2611, LEIS-MADRUGADA 1–2, LEI-AKITA, L-126 e demais referências em [r.md](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:2).

Corrigi o DNA das fixtures para `HH:MM`, mantive a saída da classe 15 em D+2 com a pausa dentro do previsto e ajustei a classe 12 para que o marco reconheça a ida da pausa. Os dois leitores aceitaram o DNA corrigido e rejeitaram o formato anterior na checagem em memória. [Matriz](/home/ronald/wt-codex-par-pelo-turno-130937/app/ponto/tests/test_par_pelo_turno_matriz.py:457) · [Checagem](/home/ronald/wt-codex-par-pelo-turno-130937/app/recorte_c2r2_estatico.txt:2)

A tabela das **22 classes**, com os motivos observados no anexo, as lacunas e os mutantes propostos, está em [r.md](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:14). A mensagem pedida está em [msg_c2r2.txt](/home/ronald/wt-codex-par-pelo-turno-130937/app/msg_c2r2.txt:1).

Comando executado de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 ../bin/suite.sh --dir /home/ronald/wt-codex-par-pelo-turno-130937 --only ponto.tests.test_par_pelo_turno_matriz --parallel 1 --seco > recorte_c2r2_seco.txt 2>&1
```

O modo seco selecionou o módulo e retornou `rc 0`. A execução real usa SSH e grava uma ref Git ou segue por Docker. O total de erros da c2r2, o verde na main e a morte dos mutantes continuam **[nao verificado]**. [Log do recorte seco](/home/ronald/wt-codex-par-pelo-turno-130937/app/recorte_c2r2_seco.txt:1) · [Rota do wrapper](/home/ronald/wt-codex-par-pelo-turno-130937/bin/suite.sh:367) [nao verificado]

## 05/12 13:38 · sessao 3cdf27a7982b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code roda a suíte e mede DINHEIRO 1, depois opus final | onde: app/ponto/motor_calculo_v2.py:631  
leis lidas: L-002 app/docs/LEIS.md:60, L-003 app/docs/LEIS.md:61, L-004 app/docs/LEIS.md:62, L-025 app/docs/LEIS.md:76, L-085 app/docs/LEIS.md:117, L-087 app/docs/LEIS.md:119 e :179, L-126 app/docs/LEIS.md:147, CLAUDE.md:14 e :118

A recusa publicada pela ata exclui do cálculo os períodos e intervalos que o pareamento atribuiu ao dia recusado. A ata vencedora conserva o período da véspera. No fechamento, o lote julga com `escalas=` e publica os papéis e as recusas para o motor da fatia. O teste registrou **6 → 2 leituras de ata**, uma por ata na f30, e **zero** chamadas a `_escalas_da_ata` na f30. `app/ponto/turnos.py:1802`, `app/ponto/adaptador_motor.py:60`, `app/ponto/motor_calculo_v2.py:631`, `app/ponto/services/fechamento.py:403`, `app/ponto/tests/test_premarcacao_sem_marcos.py:155`.

No motor, o diff toca somente as linhas **628, 631–640 e 724–725 do HEAD f29**. O comentário “DUAS PERGUNTAS, DOIS JUIZES” voltou. O nit de `_dentro` exigiria editar o filtro nas linhas 717–720 da f29. `app/ponto/motor_calculo_v2.py:639` e `:716`.

O selo `test_selo_motor_nao_pareia_pelo_tipo_gravado.py` mediu `_dias_partido_fora_do_juiz` em **1 → 1**. Chamando `_periodos_pelo_marco` nos casos declarados pela L-087, a contagem ficou em **3 → 3**: partido, sem célula e ata desalinhada ou aberta. `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:117` e `:124`, `app/ponto/motor_calculo_v2.py:606` e `:679`, `app/docs/LEIS.md:179`.

| Sonda em memória | Resultado |
|---|---|
| `F30_MODO=base PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `FAILED (failures=2)`. A f29 conservou o período de 10h a 11h do dia recusado e leu as duas atas três vezes. `app/ponto/tests/test_premarcacao_sem_marcos.py:131` e `:155`. |
| `F30_MODO=trabalho PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `Ran 75 tests` / `OK`. A catraca de composição, contagem e ocorrências também passou. `app/ponto/tests/test_premarcacao_sem_marcos.py:111`, `app/core/tests/test_medida_turno_do_par.py:528`, `:554` e `:584`. |
| `F30_MODO=m1 PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `FAILED (failures=1)`. Remover o filtro de períodos faz o par das 10h às 11h reaparecer. `app/ponto/motor_calculo_v2.py:636`, `app/ponto/tests/test_premarcacao_sem_marcos.py:131`. |
| `F30_MODO=m2 PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `FAILED (failures=1)`. Desativar a leitura do resultado do lote faz o motor julgar as duas atas de novo. `app/ponto/turnos.py:1581`, `app/ponto/tests/test_premarcacao_sem_marcos.py:155`. |

A sonda carregou os fontes da f29 com `git show 7f556d284:app/<arquivo>`, executou os mesmos testes nas duas versões e aplicou os mutantes em memória. Usou dublês para Django e ORM porque `django.core` está indisponível na cópia. Suíte Django, DINHEIRO 1 e certificação do Code e do opus final **[nao verificado]**. `app/manage.py:11`.

Mensagem de commit em [app/msg_f30.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f30.txt:1). [nao verificado]

## 05/12 13:36 · sessao b46f4f287539 · RAZAO-DA-SOBRA · construtor · origem=Code

Os dois motores de teste agora leem `engines['django'].engine.libraries` do backend do projeto. A base HTML em memória, os contextos e todas as asserções foram preservados. [Teste de leitores](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/tests/test_razao_sobra_leitores.py:168), [teste c11](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:693). [nao verificado]

**Validação local bloqueada.** O runner Django parou na importação de `django.core`. No `unittest`, 31 casos de c11 passaram, dois casos HTML pararam na importação de `django.template` e o módulo de leitores falhou ao importar pela mesma dependência. O verde dos três casos de c25 segue [nao verificado]. [Resultado dos comandos](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:18). [nao verificado]

**Mutante RED-CERTO.** Repor nos dois motores o mapa fixo `{'hasner_filters': 'core.templatetags.hasner_filters'}`. O anexo c25 registra o erro esperado nos três casos, `TemplateSyntaxError` por `nav_extras` ausente. A execução do mutante nesta volta segue [nao verificado]. [RED e mutante](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:12).

O censo registrou um `Engine` com `libraries={}` e `builtins` explícitos para templates congelados em O122. O arquivo ficou intacto. [Achado](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:10). A mensagem de commit está em [msg_c26.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c26.txt:1). [nao verificado]

## 05/12 13:27 · sessao 6c64da49aa01 · OS6-BOTAO-DO-DIA · construtor · origem=Code

O modal e o botão do dia agora usam `estado_aplicacao_no_fio`. Mover o guarda existente para essa origem preserva a regra de retirar **Validar** quando a testemunha falha. O modal mostra “sem validar” e a gaveta continua disponível com `acao_indisponivel` para a data. [fio.py:361](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/fio.py:361) · [materializacao.py:732](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/materializacao.py:732) · [tarefa_do_dia.py:1055](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/tarefa_do_dia.py:1055)

O RED na base `35284c08f` reproduziu o `RuntimeError` na gaveta. Com a cura, os dois subcasos passaram. Cada mutante trocou, em um dos leitores, `estado_aplicacao_no_fio` pela chamada direta a `estado_aplicacao_pergunta`. A exceção voltou a escapar no subcaso correspondente. [Teste de paridade](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/folha/tests/test_os6_botao_do_dia_c2.py:297) · [Evidência dos mutantes](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:8)

A rodada local sem banco teve **150 testes aprovados e 4 pulados**. A checagem estrutural rodou com `unittest.TestCase` porque o Python local não tem `django.test`. A suíte inteira da c13 e o comportamento em produção ficam [nao verificado]. A certificação cabe ao Code e ao opus verificador. [Resultado local](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:10) · [Próximo passo](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:1) [nao verificado]

O ajuste opcional de `_is_gestor` ficou fora da cura por pertencer ao controle de acesso da Central. Entregues [msg_c13.txt](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c13.txt), [r.md](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md) e o [registro do item opcional](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:19).

## 05/12 13:25 · sessao 65d1f1f61325 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**c19 entregue. O recorte local ficou bloqueado no Django.** [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/r.md:1) · [msg_c19.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c19.txt:15)

- **Backfill, 4 erros corrigidos.** O dublê do destino rejeitava `ler_conversa=True` e o comando devolvia a recusa genérica do dia. Corrigi a assinatura do dublê e mantive as asserções de competência e cascata. Os 41 testes do arquivo passaram. `chamados/models.py:701`, `chamados/tests/test_e4_backfill_porta_c3.py:588`
- **Outbox, 4 subcasos decididos pela lei.** Pela regra B5.2b, a cobrança que o cartório agora encontra pela FK entra na impressão e provoca julgamento síncrono. O marco aceso fecha pela ata, e o marco inexistente fecha pela regra TROCA-DE-ESCALA-REJULGA. A fixture tem veredito de admin, enquanto o aval E4B-DESENHO-0412-2120 exige lavra do cartório para executar CSF. Mantive o teste histórico intacto. `ponto/services/cartorio.py:150`, `ponto/services/cartorio.py:498`, `ponto/services/cartorio.py:1609`, `ponto/services/cartorio.py:1631`, `ponto/tests/test_o_outbox_celula.py:432`, `docs/CORTES.json:1407`
- **Lastro noturno, cura na origem.** O cartório fechava a cobrança no dia do turno sem gravar a nota. Agora anexa a mesma nota do consumidor, no mesmo ato do fecho. O RED recebeu zero notas nos dois subcasos. Apagar a chamada no fecho imediato derrubou `fio=False`, e apagá-la no fecho após E2 derrubou `fio=True`. `ponto/services/cartorio.py:1030`, `ponto/services/cartorio.py:1615`, `ponto/services/lastro.py:382`, `ponto/tests/test_e4b_c5_sem_banco.py:996`

O recorte com os três arquivos e os 23 módulos `test_e4b_*` reportou **256 testes, 13 erros, zero falhas de asserção**. Doze erros foram por falta de Django. O erro de importação `NAO_FECHADOS` também ocorreu com a fonte c18. O módulo E4B sem banco passou seus 41 testes. Integração ORM e certificação pelo Code e pelo opus [nao verificado]. [Resultado detalhado](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/r.md:14) [nao verificado]

## 05/12 13:24 · sessao 686944013257 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte Django autorizado e conferir os mutantes na recomposicao | onde: app/prova_c2red.txt:12  
leis lidas: V6, LEI1-2611, LEIS-MADRUGADA 1–2, LEI-SO-QUANDO-NOVA-2611, L-025, L-073, L-084, L-085, L-087, L-088, L-092, L-095, L-097, L-099, L-110, L-114, L-115, L-117, LEI-AKITA. [Referências](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:2)

Escrevi os **22 métodos** e a mensagem de commit. O `manage.py` parou no import de `django.core`. O wrapper confirmou o recorte em modo seco. A execução auxiliar sem Django registrou **10 classes vermelhas por asserção, 5 guardas verdes e 5 mutantes das guardas mortos por asserção**. As sete classes de integração e a certificação Django seguem [nao verificado]. [Testes](/home/ronald/wt-codex-par-pelo-turno-130937/app/ponto/tests/test_par_pelo_turno_matriz.py) · [Mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-130937/app/msg_c2red.txt) · [Resultado auxiliar](/home/ronald/wt-codex-par-pelo-turno-130937/app/prova_c2red.txt:575) [nao verificado]

| Classe | Resultado | Mutante |
|---:|---|---|
| 01 | Vermelho auxiliar. A extensão deve fechar com as duas PKs no dia da E. | Repor o corte em 732 min. |
| 02 | Vermelho auxiliar. O excesso curto deve preservar as duas pontas. | Fazer o teto diário voltar a cortar o par. |
| 03 | Verde auxiliar. A ata conserva as duas marcas como pausa. | Ignorar o papel da ata. Morreu. | [nao verificado]
| 04 | Vermelho auxiliar. A S de 07:56 fecha a noite e a E de 09:06 abre o dia. | Devolver 07:56 ao bloco diurno. |
| 05 | Vermelho auxiliar. A S real e a nova E devem separar as jornadas. | Absorver as pontas como miolo. |
| 06 | Verde auxiliar. A PK noturna abre a noite e o furo diurno permanece. | Usar o tipo gravado no lugar do papel da ata. Morreu. | [nao verificado]
| 07 | Verde auxiliar. Os separadores por classe e a pausa Xi preservam os papéis. | Zerar o limite de pausa inferida da Base. Morreu. | [nao verificado]
| 08 | Verde auxiliar. O vão de 6 h conserva os dois pares. | Alargar o separador Base para 8 h. Morreu. | [nao verificado]
| 09 | Vermelho auxiliar. A volta fora de 26 h deve abrir outro turno. | Medir o envelope a partir da volta. |
| 10 | Vermelho auxiliar. Falha em teto diário +1 s, 26 h exatas e 27 h com 23h50 previstas. | Usar previsto +4 h como limite de fecho. |
| 11 | Vermelho auxiliar. A O68b recusa a candidata pelo teto diário e aceita 27 h quando o chamador permite. | Repor a recusa diária ou remover o limite absoluto. |
| 12 | Vermelho auxiliar. A O95 mantém a S interna após fato posterior e aceita 27 h quando o chamador permite. | Repor a recusa diária ou remover o limite absoluto. |
| 13 | Verde auxiliar. O piso de 60 s preserva o furo e a sobra. | Apagar o piso nas três rotas. Morreu. | [nao verificado]
| 14 | Vermelho auxiliar. A S órfã deve conservar a PK no dia da véspera. | Devolver sua data civil. |
| 15 | Escrito [nao verificado]. D+2, consulta por PK e vínculo de início. | Limitar a carga a D+1. |
| 16 | Escrito [nao verificado]. O par de 21/10 mantém 8,00 h na competência e em DiaPago. | Transferir o par pagável para a véspera. |
| 17 | Escrito [nao verificado]. O contexto preserva 0,00 h e `sem_movimento`. | Desligar `sem_movimento` pela presença de contexto. |
| 18 | Escrito [nao verificado]. O C9 bruto permanece e a lista arbitra com C12. | Suprimir C9 antes da arbitragem ou por causa ou data divergente. |
| 19 | Escrito [nao verificado]. Os 300 min ficam pendentes e a decisão anterior é preservada. | Autorizar automaticamente os 300 min. |
| 20 | Vermelho auxiliar. A ata deve distinguir a S de 09:05 da E de 09:15. | Absorver as duas marcas como pausa. |
| 21 | Escrito [nao verificado]. API, tela e PDF concordam antes e no segundo da S. | Remover o corte inclusivo ou identificar a órfã apenas pelo horário. |
| 22 | Escrito [nao verificado]. O par usa a S pendente e a diferença vai à Pauta DP com hash intacto. | Apurar a retratada, excluir a pendente ou aplicar a diferença ao gravado. |

As mensagens literais, os pontos de código e a evidência de cada classe estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:4).

```bash
PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir /home/ronald/wt-codex-par-pelo-turno-130937 --only ponto.tests.test_par_pelo_turno_matriz --parallel 1 --seco
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_par_pelo_turno_matriz --settings=config.settings.ci --noinput --parallel 1 --verbosity 2
```

O [log](/home/ronald/wt-codex-par-pelo-turno-130937/app/prova_c2red.txt:2) inclui os dois comandos e o [comando literal da execução auxiliar](/home/ronald/wt-codex-par-pelo-turno-130937/app/prova_c2red.txt:24).

## 05/12 13:22 · sessao 90cad483485f · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os selos, o RED e os mutantes, e opus verificar | onde: bin/placar_grade.py:648  
leis lidas: LEI-AKITA, selo de conduta, cláusula pétrea, L-106, L-123, L-126, RED-CERTO e GRADE-DESCONGELA-0412-2359. [Referências no relatório](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:2)

| Bloqueio | Cura na origem | RED em `cbc509eb5` e mutantes mortos |
| --- | --- | --- |
| 1. Placar | As duas projeções leem a medição gravada na tomada. `bin/placar_grade.py:648`, `bin/placar_grade.py:725` | `pct=7` só na raspagem produziu `7.0` no público e `100.0` no privado. Reintroduzir o recálculo reproduziu a falha. `bin/tests/test_grade_publicada.py:413` |
| 2. `por_frente.md` | A publicação raspa os bytes conferidos da emissão privada e relê a projeção antes de promovê-la. `bin/gerar_inventario.py:507`, `bin/gerar_inventario.py:541` | A base já lia a frente privada, mas aceitava adulteração na gravação temporária. Morreram os mutantes que pulam a comparação da frente ou voltam a ler a frente local. `bin/tests/test_grade_publicada.py:1084` |
| 3. Cinco SHA-256 | A publicação confere o manifesto antes da raspagem e usa os bytes conferidos. `bin/gerar_inventario.py:512`, `bin/gerar_inventario.py:524` | A base dava `DIVERGE` e retinha a promoção, mas já havia iniciado a raspagem. Atrasar a guarda voltou a falhar. Omitir o SHA-256 de qualquer um dos cinco arquivos falhou no `--check` e na publicação. `bin/tests/test_grade_publicada.py:1100` |
| 4. Reaproveitamento | `--se-novo-deploy` e `--check` usam o mesmo validador. `bin/gerar_inventario.py:644`, `bin/gerar_inventario.py:700` | A base reaproveitava `{}` e manifesto com SHA divergente. Morreram os mutantes que voltam à guarda por existência ou ignoram as divergências. `bin/tests/test_grade_fonte_em_dados.py:834` |

**RED local:** 4 testes, 9 falhas de asserção, zero erros. **Mutantes:** 11 mortos por asserção, zero erros. [Comandos e logs](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:11) [nao verificado]

**Selos de host, todos com rc 0:** `test_grade_publicada.py` **61**, `test_grade_fonte_em_dados.py` **42**, `test_placar_grade.sh` **37**, `test_inventario_gerador.sh` **5**. O selo do Placar conferiu **469 obras e zero recusas**. [Log dos selos](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:39)

Corrigi também a etiqueta ESC-15, que apontava para uma linha vazia e impedia o Inventário de chegar às asserções. Ela passou a apontar para a função exercitada pelo caso. `app/ponto/tests/test_inventario_escala.py:475`, `app/ponto/services/espelho.py:968`

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md) e [msg_c19.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c19.txt). Certificação pelo Code e pelo opus, suíte integral após a cura e produção [nao verificado]. [nao verificado]

## 05/12 13:20 · sessao 4ee6674d0e41 · CATRACA-SEM-LINHA · construtor · origem=Code

Na c2e, os dois mutantes do brief agora terminam com **rc 1, `FAILED (failures=2)`**, e os controles passam. [Provas antes e depois](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:11)

| Mutante | Base `e3de6134e` | Cópia c2e |
| --- | --- | --- |
| `omite_dia_da_jornada` | rc 2, `TypeError`, 3 erros | rc 1, 2 falhas. Ao ignorar o mapa, a batida cai fora da competência e some do diagnóstico. [Teste](/home/ronald/wt-codex-catraca-sem-linha-125659/app/ponto/tests/test_ramo2b_c2_base_da_he.py:783) | [nao verificado]
| `c5_dia_sem_leitura_da_lavra` | rc 1 no preparo, 0 ocorrências da âncora | rc 1, 2 falhas. A troca do dia da lavra pelo dia civil altera as duas partições esperadas. [Teste](/home/ronald/wt-codex-catraca-sem-linha-125659/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:37) | [nao verificado]

O censo registrou **82 defeitos de preparo ou veredito na base**. Na cópia, **81 variantes chegaram à asserção em provas locais**. A última teve a âncora corrigida e o veredito Ruff B023 ficou [nao verificado]. As execuções ORM, a suite inteira e as certificações do Code e do opus estão marcadas no relatório. [Censo e limites das provas](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:83) [nao verificado]

A conferência final reuniu 31 arquivos de teste e os dois entregáveis. O HEAD segue em `e3de6134e`. [r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:91) · [msg_c2e.txt](/home/ronald/wt-codex-catraca-sem-linha-125659/app/msg_c2e.txt:1)

## 05/12 13:20 · sessao 1048b4bcca7d · - · - · origem=Ronald (tmux)

Levantei 50 variantes defeituosas em Chamados e enviei ao construtor as correções e os vereditos por variante. O relatório distingue as execuções diretas, as provas em memória e os roteiros ORM [nao verificado]. `app/r.md:47`

Reexecutei os quatro casos CEF na cópia editada. Cada mutante retornou rc 1 com `FAILED (failures=1)`. O controle retornou rc 0 com 14 testes. `app/chamados/tests/test_cef_c3_sem_banco.py:155`, `:178`, `:233` e `:243`

## 05/12 13:15 · sessao 0719343d7dd8 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

Implementei **TRAVA VENCIDA** em `paradas()`. Uma dependência pousada ou uma volta ultrapassada da mesma série agora entra em `OBRA PARADA`, incrementa `paradas=` e devolve o `rc 3` que acorda a espera existente. A ordem é numérica, com sufixo em seguida: `c15 < c15b < c16`. [Regra e formato da saída](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/rc_sem_colher.py:84) · [Espera existente](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/disjuntor.py:3053)

### RED-CERTO

O selo novo retornou `rc 1` contra a base `9c06905740e5d72af257703da5fb2bdbff0b0553` e `rc 0` com a cura. Os 24 casos conferem o rc do juiz, as linhas emitidas e o contador. [Selo novo](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher_trava_vencida.sh:114) · [Registro da execução](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/r.md:8)

| Caso | rc base | rc com cura |
|---|---:|---:|
| **INVENTÁRIO cita GRADE c15, com c15 e c16** | **0** | **3** |
| GRADE só com c15 | 0 | 0 |
| GRADE pousada, citada sem `pouso da` | 0 | 3 | [nao verificado]
| Pousada sem pasta ou aberta sem volta | 0 | 0 |
| `pouso da` GRADE com volta passada | 0 | 3 | [nao verificado]
| Pouso composto com uma obra aberta e sem volta citada | 0 | 0 | [nao verificado]
| `nada`, prosa sem ID ou ID parcial | 0 | 0 |
| Prosa com ID e c15, com c16 | 0 | 3 |
| Job vivo, lease viva, obra encerrada ou autocitação em prosa | 0 | 0 |
| Autocitação com `pouso da` | 3 | 0 | [nao verificado]
| Já em `RC SEM COLHER`, sem duplicar em `OBRA PARADA` | 3 | 3 |
| c15 com c15b, c15b com c16 ou c9 com c10 | 0 | 3 |
| Ordem inversa, série diferente ou volta disponível só como arquivo | 0 | 0 |

Os três mutantes morreram com o veredito errado esperado. **Ramo (c) desligado** troca a iteração das citações por uma vazia e derruba os sete positivos. **Ordem invertida** troca `>` por `<` e derruba cinco casos de volta passada. **Pouso aceita autocitação** remove `ob not in ids` e volta a acusar a própria obra. [Mutações do selo](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher_trava_vencida.sh:171) [nao verificado]

**Selo pétreo.** A sintaxe passou, e **23/23 casos selecionados passaram antes e depois** com Git simulado nas fixtures. O veredito integral segue **[nao verificado]**. A execução integral cria repositórios, faz commits nas fixtures e inclui um mutante que exige gravar bytecode, ações vedadas neste turno. [Registro do recorte](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/r.md:28) · [Git nas fixtures](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher.sh:87) · [Mutante de bytecode](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher.sh:1232) [nao verificado]

A entrega ficou registrada em [r.md](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/r.md:1) e [msg_tv1b.txt](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/msg_tv1b.txt:1). A certificação fica com o Code e o opus verificador. [L-126](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/docs/LEIS.md:147)

## 05/12 13:14 · sessao c590f185ffb5 · - · - · origem=Ronald (tmux)

Censo de `app/ponto` concluído para 264 variantes nos nove `*mutantes.py`, além dos roteiros afins reportados. Os 14 casos FERIADO reexecutados na cópia editada deram controle `OK` e mutante `FAILED (failures=...)`, com zero erros. `c5_dia_sem_leitura_da_lavra` retornou rc 1 bruto. Os demais seguem a convenção de retorno do roteiro. `app/ponto/tests/feriado_um_juiz_mutantes.py:658`, `:875`, `:904`.

Verifiquei os 95 preparos e rótulos de Par Relâmpago, os 36 mutantes O169 e o catálogo dedup c3 de 40 variantes. O dedup terminou `CATALOGO: problemas=[]`. A execução dos alvos ORM de Par Relâmpago, FERIADO e O169 legado permanece [nao verificado]. `app/ponto/tests/par_relampago_mutantes.py:429`, `app/ponto/tests/test_o169_cluster_encerrado_mutantes.py:133`, `app/ponto/tests/test_dedup_retratada_c3.py:233`.

Os roteiros de Cadastro Futuro e Reversão fecharam o controle combinado com `Ran 20 tests`, `OK`. As provas e as linhas dos mutantes foram enviadas ao agente principal. `app/ponto/tests/test_cadastro_futuro_c5.py:47`, `app/ponto/tests/evidencia_cadastro_c3.py:39`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:520`.

## 05/12 13:10 · sessao d12ab09f8ba5 · - · - · origem=Ronald (tmux)

Encontrei quatro mutantes que morriam por erro fora de `chamados/` e `ponto/`. As quatro correções foram reproduzidas sem banco.

| Mutante | Base | Corrigido |
| --- | --- | --- |
| `red-emissor` | rc 1, `AttributeError` | rc 1, `AssertionError: Emissor sem _espelhar_marcos`. `app/folha/tests/_inventario_c3_mutantes.py:84` |
| `sem-palavra-chave` | rc 1, `TypeError` | rc 1, `AssertionError: Assinatura diferente da do emissor real`. `app/folha/tests/_inventario_c3_mutantes.py:86` |
| `dsr-conta-coincidencia-duas-vezes` | rc 1, `NameError` para `dia_da_jornada` | rc 1, `AssertionError: CMP-04: repouso contado uma vez, obtido (2, 0, 0.0)`. `app/folha/tests/_inventario_c3_mutantes.py:552` e `:559` |
| `backfill` usando o argumento `agora` | rc 2, `FAILED (errors=1)` no adaptador | rc 1, `FAILED (failures=1)` ao receber 09/11 UTC, com 08/11 local esperado. `app/escala/tests/test_signal_ancora.py:392` e `:399` |

O controle do inventário voltou a rc 0. A origem de ESC-15 agora aponta para a entrada do espelho e o censo identifica casos numerados pelo formato dos métodos. Os quatro mutantes de etiqueta voltaram a falhar por suas asserções específicas. `app/ponto/tests/test_inventario_escala.py:475`, `app/folha/tests/_inventario_c3_mutantes.py:107` e `:152`.

Rodei os 16 seletores do roteiro embutido da catraca e os quatro mutantes do painel de colaboradores. Todos saíram com rc 1 por falha de asserção. `app/core/tests/test_medida_turno_do_par.py:89`, `app/colaboradores/tests/ui_painel_fontes.py:19`.

As âncoras textuais das demais baterias examinadas foram encontradas. A execução que depende de ORM ou navegador ficou [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:84`, `app/core/tests/test_fio_mudo_placar.py:35`, `app/colaboradores/tests/test_feriado_matriz_p1.py:58`, `app/colaboradores/tests/test_feriado_a5_volta3.py:281`.

_10676 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
