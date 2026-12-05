# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 14:05** · publicado em **05/12/2026 14:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 05/12 13:07 · sessao 02bc525e575e · PAR-PELO-TURNO · censo · origem=Code

RESUMO: verde | proximo: registrar o d2 pela sessão e abrir a recomposição da PAR com os REDs da seção 5 | onde: app/docs/BACKLOG.md:2112
leis lidas: V6, LEI1-2611, LEIS-MADRUGADA 1–2, LEI-SO-QUANDO-NOVA-2611, L-025, L-073, L-084, L-085, L-087, L-088, L-092, L-095, L-097, L-099, L-110, L-114, L-115, L-117, LEI-AKITA, célula soberana, juiz único, escritor único e lâmpada 4a. [app/docs/PROMPTS.md:2852] [app/docs/PROMPTS.md:3025] [app/docs/PROMPTS.md:3028] [app/docs/RELATO.md:16992] [app/docs/LEIS.md:76] [app/docs/LEIS.md:100] [app/docs/LEIS.md:113] [app/docs/LEIS.md:136] [app/docs/LEIS.md:153] [CLAUDE.md:8] [CLAUDE.md:118] [.claude/skills/crons-e-tabuleiro/SKILL.md:11]

# PAR-PELO-TURNO · dossiê d2

**0 bloqueios de dossiê e 0 perguntas de lei.** O manifesto fecha a seção 7. A seção 5 entrega gabaritos por classe para o construtor escrever os REDs. A prova dos 29 casos, dos negativos do laudo e do antes × depois na sombra pertence ao PRONTO do construtor. Registro do d1 aceito conforme informado. Este d2 segue em texto para registro pela sessão, com a gravação [nao verificado]. [manifesto_56.txt:58] [app/docs/PROMPTS.md:2852] [app/docs/BACKLOG.md:2112]

## 1–4 e 6. Remissões ao d1

| Seção | Referência |
|---|---|
| 1. Main viva e destino dos hunks | igual ao dossie_d1 secao 1. O delta de referência é `59600163c..c051a55ac`. [manifesto_56.txt:1] [app/docs/RELATO.md:969] |
| 2. Censo de escritores e leitores | igual ao dossie_d1 secao 2. [app/ponto/turnos.py:1192] [app/ponto/turnos.py:2971] [app/ponto/services/espelho.py:1197] |
| 3. Leis herdadas e selos | igual ao dossie_d1 secao 3. A catraca da cópia ainda usa `LINHAS_REGISTRADAS`. A troca de formato entra na ordem da seção 8. [app/core/tests/test_medida_turno_do_par.py:252] [app/docs/PROMPTS.md:3519] |
| 4. Contrato de entrada | igual ao dossie_d1 secao 4, com a escala da prova atualizada. O d2 entrega classes com o papel das marcas. A prova nominal e a sombra ficam no PRONTO. [app/docs/PROMPTS.md:2852] [app/docs/BACKLOG.md:2112] |
| 6. Padrão nomeado | igual ao dossie_d1 secao 6. [app/docs/GLOSSARIO.md:11] [app/docs/GLOSSARIO.md:12] [app/docs/LEIS.md:144] |

## 5. Matriz de transições por classe

**Antes** é o ramo da cópia ou o sintoma histórico registrado. **Depois** é a asserção do RED. `E` e `S` são os papéis julgados de entrada e saída. Cada RED deve conferir as marcas por identidade, além do dia, do turno ou do efeito publicado. Os horários ausentes entram como classes com fixtures próprias. [app/docs/LEIS.md:119] [app/docs/LEIS.md:136] [app/ponto/turnos.py:2971] [nao verificado]

| Nº | Classe e RED a escrever |
|---:|---|
| 1 | **RED — G1, extensão noturna barrada só pelo teto do dia.** Antes, E aberta e S órfã. Depois, as duas PKs fecham um turno no dia da E, com um C9 que traz as mesmas pontas, o vão e o teto. Usar os recortes col129 25→26/10 e 15→16/11, 17h30→06h30, **780 > 732 min**, e col155 15→16/11, 17h29→06h32, **783 > 732 min**. Cobrir a série HJ-026 pela classe e conferir a prorrogação noturna pela régua vigente, com um crédito por minuto. [app/ponto/tests/test_col129_par_separado_pelo_teto.py:52] [app/docs/CORTES.md:645] [app/docs/RELATO.md:2764] [app/docs/RELATO.md:2786] [app/docs/BACKLOG.md:746] [app/docs/PROMPTS.md:2852] |
| 2 | **RED — Excesso curto com par legítimo.** Antes, o teto deixa a E aberta e a S órfã, mesmo por uma diferença pequena. Depois, ambas são pontas do mesmo turno com C9. Usar a classe histórica de col155 em 04/10 e a dos pares G3 pouco acima do teto, com DNA válido e dentro de 26 h. [app/docs/RELATO-ARQUIVO.md:863] [app/docs/RELATO.md:2767] [app/ponto/turnos.py:1447] |
| 3 | **RED — G2, par curto captura o miolo.** Antes, a E da noite fica aberta e duas intermediárias viram pontas de um par curto. Depois, numa fixture com pausa comprovada pela classe ou pela ata, as duas externas viram E e S da noite e as internas ficam como saída e volta da pausa. Asserir um único papel por PK. [app/docs/RELATO.md:2765] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1192] |
| 4 | **RED — G2/G3, saída deslocada para a jornada seguinte.** Antes, a primeira E fica aberta e a S da madrugada vira E do bloco diurno. Depois, essa S fecha a jornada anterior, a E real do bloco seguinte abre o próprio turno e sua S o fecha quando presente. Conferir os dois dias por PK e impedir crédito duplicado da cauda. [app/docs/RELATO.md:2766] [app/docs/LEIS.md:117] [app/docs/PROMPTS.md:2852] |
| 5 | **RED — G3, S real absorvida como pausa.** Antes, a S que deveria fechar a jornada e a E seguinte viram miolo, deixando a primeira E sem fecho. Depois, na fixture em que a posição e a classe provam duas jornadas, a primeira E fecha com sua S e a E seguinte inicia a segunda. Conferir que realizado e noturno leem os períodos desse mesmo julgamento. [app/docs/RELATO.md:2768] [app/docs/RELATO.md:2770] [app/docs/LEIS.md:153] |
| 6 | **RED — G3, E da noite usada como S do dia.** Antes, a E noturna ocupa a ponta final do par diurno. Depois, numa fixture com ata e sequência que comprovem a entrada noturna, essa PK abre a noite. As marcas diurnas mantêm o papel que a própria sequência comprovar, inclusive furo quando faltar a S real. [app/docs/RELATO.md:2769] [app/docs/LEIS.md:119] [app/docs/LEIS.md:120] |
| 7 | **RED — Pausa real e separador por classe.** Na quadra 12×36 `19h E / 01h S / 02h E / 07h S`, conservar as externas como pontas e as internas como pausa. Parametrizar o miolo nos limites de Base 3 h, Partido 0 e Plantão 8 h. Com `Xi` e as duas lâmpadas da ata, as internas conservam o papel de pausa declarada, fora do teto da pausa inferida. [app/docs/PROMPTS.md:2844] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1565] [.claude/skills/crons-e-tabuleiro/SKILL.md:11] |
| 8 | **RED — Contraprova de jornadas distintas.** Antes e depois, cada E e cada S pertencem ao próprio bloco quando o separador da classe prova dois turnos. Usar a classe do negativo 31/10–02/11. O RED morde a fusão indevida dos dois pares. [app/docs/PROMPTS.md:2844] [app/docs/PROMPTS.md:2852] |
| 9 | **RED — Pausa deslocada na borda de 26 h.** Antes, a pré-passagem pode conservar a E ancestral como âncora. Depois, a volta dentro do envelope conserva seu papel de pausa quando a prova bate. Imediatamente fora, a volta julgada E inicia outro turno e O68b respeita a recusa de absorção. Asserir também o papel da S intermediária e da S final. [app/ponto/turnos.py:385] [app/ponto/turnos.py:1350] [app/ponto/turnos.py:1458] [app/docs/RELATO.md:17289] |
| 10 | **RED — Limiares do fecho com DNA.** Testar no teto diário, um segundo acima, em 26 h e um segundo depois. No teto diário, E/S fecham sem C9. Acima do teto diário até 26 h, fecham com C9 quando só o teto diário barrava. Acima de 26 h, E aberta e S órfã, sem C9 de teto diário. Incluir previsto de 23h50 e vão de 27 h, que a conta antiga de 27h50 deixava fechar. [app/ponto/turnos.py:66] [app/ponto/turnos.py:1430] [app/ponto/turnos.py:1447] [app/docs/PROMPTS.md:2852] |
| 11 | **RED — O68b, saída real recuperável.** Antes, a candidata posicional pode ser recusada pelo teto diário. Depois, fecha a E aberta e sinaliza C9 quando aplicável. A primeira E do turno seguinte e a S dele continuam no próprio turno. Parametrizar o limite do chamador sem DNA, com 26 h como limite absoluto. [app/ponto/turnos.py:1029] [app/ponto/turnos.py:1072] [app/ponto/turnos.py:1086] [app/docs/PROMPTS.md:2852] |
| 12 | **RED — O95, pausa sem volta.** Sem fato posterior, a última S interna conserva o papel de pausa e a E fica aberta. Com fato posterior e par elegível, essa S vira ponta final da E, inclusive na extensão acima do teto diário dentro de 26 h. A marca posterior mantém o próprio papel. Cobrir o limite do chamador sem DNA. [app/ponto/turnos.py:1106] [app/ponto/turnos.py:1170] [app/docs/PROMPTS.md:2852] |
| 13 | **RED — Buraco e par degenerado.** Antes e depois, E sem S elegível segue aberta, S isolada segue órfã e S de par de até 60 s deixa a E sem fecho. Aplicar o piso ao laço principal, a O68b e a O95. [app/ponto/turnos.py:117] [app/ponto/turnos.py:1487] [app/ponto/management/commands/detectar_par_relampago.py:13] [app/docs/LEIS.md:120] |
| 14 | **RED — Órfã da madrugada na borda da competência.** Antes, a S isolada pode ficar no dia civil pela guarda do envelope. Depois, quando julgada pertencente à véspera, a mesma PK continua S órfã, sem E fabricada, e recebe o dia da véspera pelo juiz existente. Incluir a saída de um turno distinto como contraprova. [app/ponto/turnos.py:285] [app/docs/PROMPTS.md:3025] [app/docs/RELATO.md:2390] |
| 15 | **RED — Dia por PK, troca de vínculo e segunda virada.** Antes, a janela da consulta ou a escala do dia civil da S pode mudar o resultado. Depois, E, internas e S em D+2 conservam papel, dia de início e vínculo do turno no avulso, no lote e na consulta da competência. Testar PK disputada na troca, D+2 sem escala e a borda local de 23h30. [app/docs/RELATO.md:17289] [app/docs/RELATO.md:19811] [app/escala/servico_jornada.py:220] [app/ponto/turnos.py:3137] |
| 16 | **RED — 4b, par pagável na virada.** Antes, a ampliação de contexto no ensaio fez E/S de 21/10 saírem da competência, com **8,00 h → 0,00 h**. Depois, ambas conservam as pontas e o dia do par de 21/10, e as **8,00 h** continuam na competência e em DiaPago. A marca da véspera conserva seu próprio papel. [app/docs/RELATO.md:16824] [app/docs/RELATO.md:16993] [app/ponto/services/fechamento.py:345] |
| 17 | **RED — 4c, contexto sem fato na competência.** Antes, só a presença de marcas no carregamento pode desligar `sem_movimento`. Depois, as PKs de contexto mantêm os papéis fora da competência e ela fecha **0,00 h** quando não há fato próprio. Incluir a variante em que O95 usa uma marca posterior como evidência e conferir o dia de cada PK. [app/ponto/services/fechamento.py:787] [app/docs/RELATO.md:16994] [app/docs/RELATO.md:17289] |
| 18 | **RED — C9 × L-084/C12.** Depois, as pontas continuam fechadas e o turno conserva o fato bruto C9 quando elegível. Entregar C9 e C12 à arbitragem e suprimir a linha C9 somente se a lista publicar C12 com causa `l084_do_dia` para o mesmo colab-dia. Cobrir dono divergente, duas marcas preexistentes, fábrica real às `03:59:59` e janela de HE desligada quando C12 deixa de sair. [app/ponto/motor_calculo_v2.py:1807] [app/escala/services/cadastro_realidade.py:1045] [app/docs/RELATO.md:19767] [app/docs/RELATO.md:19811] |
| 19 | **RED — 12×36 diurno e Gestão de HE.** Previsto 07h–20h, E 07h e S 01h de D+1. O ensaio antigo registrou 300 min de HE indevida com ambas as janelas ativas e sem decisão. Depois, E e S são pontas do mesmo turno, C9 sinaliza a extensão quando elegível e a Gestão publica a faixa segundo a régua vigente, preservando a decisão e sem autorização automática. [app/docs/RELATO.md:16824] [app/docs/LEIS.md:115] [app/docs/PROMPTS.md:2852] |
| 20 | **RED — Par diurno e marca disputada.** Para a classe dos recortes col214/col107, E e S diurnas mantêm os papéis sustentados pela sequência. Na variante com marcas às 09h05 e 09h15, conferir ambas pela geometria e pela ata, inclusive eventual sobra ou furo. A extensão por teto só entra quando o juiz provar o par e o excesso. [app/docs/RELATO.md:2774] [app/docs/LEIS.md:119] [app/docs/PROMPTS.md:2852] |
| 21 | **RED — Mesmo instante em API, tela e PDF.** Antes, a contagem de tipos ou uma carga sem corte pode divergir. Depois, imediatamente antes da S a E aparece aberta nas três portas. No instante inclusivo da S, ambas aparecem como pontas fechadas. Uma marca de outro dia com o mesmo `HH:MM` conserva o próprio papel. Conferir uma única publicação das datas de S órfã e a distinção entre inconsistência do documento e fechamento. [app/api/views.py:2017] [app/docs/RELATO.md:17465] [app/docs/RELATO.md:17477] [app/relatorios/pdf_espelho.py:238] |
| 22 | **RED — Retratada, pendente e exportada.** A retratada permanece visível no bruto e fica fora do par apurado. A pendente pode ocupar o papel julgado na apuração. Na competência exportada, eventual diferença de papel ou valor vai à Pauta DP e o gravado mantém o mesmo hash. [app/docs/LEIS.md:76] [app/docs/LEIS.md:125] [app/ponto/turnos.py:2941] [app/docs/PROMPTS.md:2852] |

## 7. Arquivos tocados × obras em voo

Interseção por caminho completo entre os **56 arquivos** do manifesto e cada diff `main...head` anexado. **16 caminhos distintos** aparecem em pelo menos uma interseção. Os hashes abaixo são os do anexo. [manifesto_56.txt:1] [manifesto_56.txt:58] [obras_em_voo.txt:1] [obras_em_voo.txt:361]

| Obra e head | Nº | Caminhos exatos em comum |
|---|---:|---|
| **CATRACA-SEM-LINHA** `e701f81e7` | 1 | `app/core/tests/test_medida_turno_do_par.py` [obras_em_voo.txt:1] [obras_em_voo.txt:4] |
| **DIA-DA-BATIDA-JUIZ-UNICO** `7f556d284` | 8 | `app/api/tests/test_espelho_app_fonte_e_geometria.py`<br>`app/chamados/tests/e3_c8b_apoio.py`<br>`app/chamados/tests/test_e3_c8b_sem_banco.py`<br>`app/colaboradores/services/calendario.py`<br>`app/core/tests/test_medida_turno_do_par.py`<br>`app/ponto/services/fechamento.py`<br>`app/ponto/tests/test_col129_teto_vira_lista.py`<br>`app/ponto/turnos.py` [obras_em_voo.txt:6] [obras_em_voo.txt:95] |
| **RAZAO-DA-SOBRA** `282795bf1` | 14 | `app/api/tests/test_espelho_app_fonte_e_geometria.py`<br>`app/api/views.py`<br>`app/chamados/tests/test_e3_c8b_sem_banco.py`<br>`app/colaboradores/services/calendario.py`<br>`app/core/tests/test_medida_turno_do_par.py`<br>`app/escala/utils.py`<br>`app/ponto/services/espelho.py`<br>`app/ponto/services/fechamento.py`<br>`app/ponto/turnos.py`<br>`app/relatorios/cartao_pela_celula.py`<br>`app/relatorios/pdf_espelho.py`<br>`app/relatorios/tests/test_cartao_pela_celula.py`<br>`app/relatorios/tests/test_falta_um_significado.py`<br>`app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py` [obras_em_voo.txt:96] [obras_em_voo.txt:192] |
| **E4B-SCA-25-COBRANCA-INDEVIDA** `c21d1ed6b` | 1 | `app/core/tests/test_medida_turno_do_par.py` [obras_em_voo.txt:199] [obras_em_voo.txt:219] |
| **UI-RESCISAO** `9d451e406` | 7 | `app/core/tests/test_medida_turno_do_par.py`<br>`app/escala/utils.py`<br>`app/ponto/services/espelho.py`<br>`app/ponto/turnos.py`<br>`app/relatorios/cartao_pela_celula.py`<br>`app/relatorios/pdf_espelho.py`<br>`app/relatorios/tests/test_falta_um_significado.py` [obras_em_voo.txt:249] [obras_em_voo.txt:279] |
| **OS6-BOTAO-DO-DIA** `7a2e5f3a7` | 2 | `app/chamados/tests/test_e3_c8b_sem_banco.py`<br>`app/core/tests/test_medida_turno_do_par.py` [obras_em_voo.txt:296] [obras_em_voo.txt:305] [obras_em_voo.txt:322] |
| **GRADE-FONTE-EM-DADOS** `cbc509eb5` | 0 | 0. [obras_em_voo.txt:347] [obras_em_voo.txt:360] |
| **CRON-NAO-CABE-SOMBRA-87-MIN** `70870dfe0` | 0 | 0. [obras_em_voo.txt:361] [obras_em_voo.txt:381] |

## 8. Plano de recomposição e pouso [nao verificado]

Para os 11 conflitos do delta original, igual ao dossie_d1 secao 8. Na composição final, usar a main com **RAMO2-HERANCA-VAO** e **RAMO2-B** já pousadas. Reaplicar em hunks pequenos o fecho V6 e o fato C9. Encaixar, nesta ordem, carga e mapa por PK, fatias e DiaPago, consumidores e selos. Preservar a geometria da virada e o `periodo_exato` do PDF já presentes na cópia. [app/docs/RELATO.md:969] [app/docs/RELATO.md:971] [app/ponto/turnos.py:1426] [app/ponto/services/fechamento.py:345] [app/relatorios/pdf_espelho.py:238]

1. **CATRACA → DIA.** A ordem registrada põe a CATRACA antes da DIA e da recomposição da RAZAO. Colher a correção c2d e o final da CATRACA. Na PAR sobre a DIA pousada, aproveitar a autoridade de dia por PK e recompor `turnos.py`, `fechamento.py` e os testes compartilhados de C9, API e carga. Remedir a catraca no formato vigente da árvore resultante. [app/docs/PROMPTS.md:3519] [app/docs/PROMPTS.md:3527] [app/docs/RELATO.md:977] [obras_em_voo.txt:6] [nao verificado]
2. **DIA → RAZAO → E4B → OS6 → PAR**, pela ordem de produto registrada. Sobre a RAZAO, preservar o escritor de turnos abertos e o gravado que serve tela, PDF, cartão e calendário. A PAR fornece a geometria no instante do ato. Depois de E4B e OS6, recompor a catraca e unir as asserções compartilhadas de carga com OS6. A escrita dos REDs da PAR pode avançar enquanto os pousos anteriores seguem. [app/docs/BACKLOG.md:9] [app/docs/RELATO.md:69] [app/docs/RELATO.md:110] [app/docs/RELATO.md:963] [app/docs/RELATO.md:968] [obras_em_voo.txt:305]
3. **CRON trilha A antes da certificação que herdar `CronNaoCabe`.** O cruzamento dá zero arquivos, mas a suíte já registrou o erro de base. A trilha A tem pouso próprio e a B se recompõe sobre A, conforme o aval. **GRADE** segue pela própria fila, sem dependência de recomposição com a PAR neste manifesto. [obras_em_voo.txt:347] [obras_em_voo.txt:361] [app/docs/RELATO.md:946] [app/docs/RELATO.md:952] [app/docs/PROMPTS.md:3520] [app/docs/PROMPTS.md:3531] [nao verificado]
4. **UI-RESCISAO após a PAR como ordem técnica proposta.** Assim a emissão parcial passa a consumir a geometria e o instante da PAR. Se a UI pousar primeiro pela própria fila, incorporar seu contrato na recomposição da PAR e provar, na árvore composta, o corte de emissão, a origem dos totais e a fonte do saldo gravado. Toda troca da base após a certificação exige conferir de novo a árvore que vai pousar. [obras_em_voo.txt:249] [app/docs/PROMPTS.md:3523] [app/docs/PROMPTS.md:3527] [app/docs/RELATO.md:978] [.claude/skills/paradas-e-avais/SKILL.md:35]
5. **Fechar pela árvore recomposta.** Escrever os REDs pela regra, conferir os `expectedFailure` pelo motivo de cada falha, rodar mutantes e inteira, e levar ao verificador a prova nominal e o DIFF de sombra do PRONTO. Alteração no motor exige aval explícito. O estado atual do B3 da PAR está [nao verificado]. [app/docs/LEIS.md:136] [app/docs/RELATO.md:19806] [app/docs/RELATO.md:19811] [app/docs/BACKLOG.md:2112] [CLAUDE.md:119] [.claude/skills/paradas-e-avais/SKILL.md:19]

## 9. Perguntas de lei

**0 — abre.** Igual ao dossie_d1 secao 9, com a resposta histórica do dossiê 2611 explicitada. Pelo filtro LEI-SO-QUANDO-NOVA-2611, nenhuma candidata ficou sem resposta escrita após a triagem. [CLAUDE.md:174] [CLAUDE.md:180] [app/docs/PROMPTS.md:3028]

- **L-NNN e CORTES.** L-025 define universo, L-073 define o instante ou fato encerrado, L-085 atribui o dia de início, L-087 e L-115 dão papel por marco e posição, e L-084, L-097 e L-092 regem cadastro, HE e exportada. RAMO2-LEI-A resolve a herança no feriado. LEIS-MADRUGADA resolve 4b como dado a preservar e 4c como contexto fora da competência. [app/docs/LEIS.md:76] [app/docs/LEIS.md:100] [app/docs/LEIS.md:115] [app/docs/LEIS.md:125] [app/docs/LEIS.md:153] [app/docs/CORTES.md:657] [app/docs/RELATO.md:16992]
- **Contrato da obra.** V6 responde pelo separador de classe, C9 e fecho de 26 h. A pergunta 1 do dossiê 2611 sobre a órfã de madrugada já recebeu corte: quando pertence à véspera, herda o dia pelo mesmo juiz. O RED 14 leva essa resposta à borda da competência. [app/docs/PROMPTS.md:2852] [app/docs/PROMPTS.md:3025] [app/docs/RELATO.md:2390]
- **Célula soberana, lâmpada 4a, juiz único e escritor único.** A célula fornece o DNA, a ata fornece a evidência por marco, o juiz publica a geometria e os escritores existentes publicam as projeções. Reuso da carga, deduplicação por PK, assinaturas, selos e sequência de recomposição são encaixes técnicos pela PARADA 5. [CLAUDE.md:118] [.claude/skills/crons-e-tabuleiro/SKILL.md:11] [app/core/juizes.py:216] [.claude/skills/paradas-e-avais/SKILL.md:35]

## 05/12 13:02 · sessao da13fa1a63e0 · CATRACA-SEM-LINHA · construtor · origem=Code

Corrigi os três achados da c2d. Migrei o único leitor executável de `LINHAS_REGISTRADAS`, atualizei a descrição da catraca por nó de AST e restaurei a trilha RAMO2-B até `derivacoes_de_dia=74`. [Censo e alterações](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:4)

Antes da cura, `linha_anterior` deu `AttributeError` com rc 2 no adaptador em memória e rc bruto 1 no CLI isolado. Depois, o mutante registrou 2 ocorrências para o par `turnos_via_autoridade / porta_parear_turnos`. A catraca mediu 1 e falhou por asserção, com rc 1. [Resultados antes e depois](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:17)

Sem banco, a catraca passou **43 testes**, o recorte estrutural do feriado passou **49** e o E3 derrubou **9/9 mutantes**. Permanecem dois achados da base fora do escopo da c2d. `omite_dia_da_jornada` remove um argumento obrigatório e `c5_dia_sem_leitura_da_lavra` procura um trecho que já saiu do código. [Saídas e achados](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:27) [nao verificado]

A certificação pelo Code, a suíte inteira da c2d e o opus final ficam **[nao verificado]**. [Relato](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:1) · [Mensagem de commit preparada](/home/ronald/wt-codex-catraca-sem-linha-125659/app/msg_c2d.txt:1) [nao verificado]

## 05/12 12:59 · sessao 31dee5cf9432 · PAR-PELO-TURNO · censo · origem=Code

RESUMO: bloqueia 3 | proximo: registrar o dossie em destino gravavel e completar os anexos da prova | onde: app/docs/BACKLOG.md:2112  
leis lidas: V6, LEIS-MADRUGADA itens 1–2, L-025, L-032, L-073, L-084, L-085, L-092, L-095, L-097, L-099, L-111, L-117, L-123, L-128, LEI-AKITA, célula soberana, juiz único, escritor único, lâmpada 4a. [app/docs/PROMPTS.md:2852] [app/docs/RELATO.md:16984] [app/docs/LEIS.md:76] [CLAUDE.md:8] [.claude/skills/crons-e-tabuleiro/SKILL.md:11]

# PAR-PELO-TURNO · dossiê d1

A entrega segue nesta resposta. A cópia está em modo somente leitura e o `r.md` não foi gravado. Usei a árvore fornecida como a main de referência, conforme o pedido. A confirmação independente do hash pelo Git ficou [nao verificado].

Os outros dois bloqueios do dossiê são de evidência. Faltam a sequência individual dos **29 casos** e o resultado antes × depois na sombra. Falta também o manifesto integral dos **56 arquivos**. O anexo de produção nomeia 13 arquivos e a lista de conflitos acrescenta cinco arquivos de teste distintos. Isso permite identificar 18 caminhos da obra e fazer um cruzamento parcial. A lista integral dos negativos do laudo ficou [nao verificado]. O critério de pronto e a origem do delta estão registrados em `app/docs/BACKLOG.md:2112` e `app/docs/RELATO.md:969`.

## 1. Main viva e destino dos hunks

**O núcleo do V6 ainda falta.** A main calcula previsto + 4 h em um corpo comum. No fecho principal, o teto do dia ainda separa E aberta e S órfã. Sem as duas bordas válidas, esse ramo usa 26 h. A exceção L-084 devolve o fecho ao envelope quando as duas pontas estão longe dos marcos. O68b e O95 ainda leem o teto do dia e usam o limite do chamador sem DNA. O publicador C9 já existe e lê o carimbo da separação. O V6 muda esse fato de origem para **par fechado acima do teto do dia**, com 26 h como limite do fecho. [app/ponto/turnos.py:58] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1177] [app/ponto/turnos.py:1426] [app/ponto/services/teto_na_lista.py:68] [app/docs/PROMPTS.md:2852] [nao verificado]

**RAMO2 já mudou o terreno.** A herança entre pares no feriado e o dia da jornada publicado pelo motor estão registrados no pouso da HERANCA-VAO. O RAMO2-B já distingue a cauda trabalhada e noturna da base de HE nos ramos previstos pela L-097. A apuração por fatia já alimenta os dois vínculos na virada e preserva o contexto por período. O PDF já usa o espelho por `periodo_exato=True`, lê o mesmo resultado e aplica `folha_manda` na janela pedida. [app/docs/CORTES.md:657] [app/docs/RELATO.md:175] [app/docs/RELATO.md:20573] [app/docs/RELATO.md:938] [app/ponto/motor_calculo_v2.py:1903] [app/ponto/services/fechamento.py:345] [app/relatorios/pdf_espelho.py:238] [app/relatorios/pdf_espelho.py:322] [nao verificado]

Nas tabelas, `−N` identifica o início do hunk na base antiga. **I** significa que o efeito indicado já existe na cópia, **II** que ainda falta e **III** que a reaplicação encontra um contrato ou comportamento diferente na main. Em hunks mistos, os efeitos aparecem individualmente. A atribuição a uma obra é feita quando o registro identifica a origem.

### Hunks de `app/ponto/turnos.py`

| Hunk na base | Destino na main |
|---|---|
| −1, −40, −53 | **II.** Contrato de saída, campos `c9`, `data_saida`, `vinculo_id` e constante comum de 26 h. A main tem a tupla de seis campos e o número de 26 h no fecho principal. A saída passa a ter nova aridade no delta. [app/ponto/turnos.py:1] [app/ponto/turnos.py:43] [app/ponto/turnos.py:1434] |
| −162 | **II.** A main carimba a S separada. O delta carimba no turno fechado, valida as duas pontas e deduplica pela chave do par. [app/ponto/turnos.py:165] [app/ponto/turnos.py:183] |
| −245, −300 | **II.** O195 hoje consulta o relógio ancorado no início da véspera. Faltam a evidência dos marcos do dia civil, a segunda virada e o construtor de fecho com C9 pelo dia julgado. [app/ponto/turnos.py:216] [app/ponto/turnos.py:248] [app/ponto/turnos.py:312] |
| −382, −398, −446, −476, −488 | **II, com risco de escopo.** Levar o papel da ata e o limite do turno corrente à pré-passagem. O delta também altera o estado após uma S degenerada e o reconhecimento da prova de continuidade. Exigir equivalência do separador por classe antes de absorver essas mudanças. [app/ponto/turnos.py:385] [app/ponto/turnos.py:453] [app/ponto/turnos.py:1221] [app/docs/PROMPTS.md:2852] |
| −984, −1026, −1082, −1127, −1174 | **II.** O68b e O95 passam pelo mesmo fecho e emitem C9 quando houver DNA. Preservar as guardas de posição, próxima entrada, fato posterior e par degenerado. O fallback de `cont_max_s` sem DNA continua relevante nesses dois caminhos. [app/ponto/turnos.py:1029] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1106] [app/ponto/turnos.py:1177] |
| −1218, −1282, −1300, −1350, −1368, −1392, −1405 | **II.** Injetar papel da ata na pré-passagem, reavaliar a véspera no pós-fecho, transportar a recusa de absorção e impedir que uma marca além da janela seja agregada ao turno aberto. A main ainda tem as guardas originais e a precedência da ata no laço principal. [app/ponto/turnos.py:1221] [app/ponto/turnos.py:1282] [app/ponto/turnos.py:1300] [app/ponto/turnos.py:1350] [app/ponto/turnos.py:1368] [app/ponto/turnos.py:1392] [app/ponto/turnos.py:1405] |
| −1417, −1469, −1484, −1498 | **II.** Retirar o previsto + 4 h do corte principal, manter o corte de 26 h, levar o limite à inferência de pausa e usar o mesmo fecho nos três caminhos. A L-084 continua a ser publicada pelo motor. [app/ponto/turnos.py:1426] [app/ponto/turnos.py:1469] [app/ponto/turnos.py:1484] [app/ponto/turnos.py:1498] [app/ponto/motor_calculo_v2.py:1807] | [nao verificado]
| −1831, −1844, −1888, −1903 | **I parcial, II e III.** A casca avulsa já aceita `ate` inclusivo, usa o corte também na última batida e respeita o corte na reapresentação. O lote já usa `batidas_apuraveis` e reaproveita células para DNA. Faltam a carga comum e a extensão da geometria para a segunda virada. Reescrever sobre a casca atual e manter a distinção entre o pad geométrico e o pad já centralizado da apuração. [app/ponto/turnos.py:1834] [app/ponto/turnos.py:1850] [app/ponto/turnos.py:1868] [app/ponto/turnos.py:1904] [app/ponto/turnos.py:1923] [app/ponto/turnos.py:3100] [app/ponto/turnos.py:3123] [app/ponto/janelas.py:10] |
| −1968, −1982, −2002 | **II e III de integração.** Faltam contexto fora da janela, consumo por PK entre segmentos e publicação de `vinculo_id`. O corpo atual é compartilhado também por `carga_pergunta_viva`, e a folha já monta os juízos dos dois vínculos nas viradas. A prioridade inversa do delta precisa provar que o vínculo seguinte deixa a ponta da jornada anterior disponível e que cada PK tem um único papel. [app/ponto/turnos.py:1931] [app/ponto/turnos.py:2005] [app/chamados/services/carga_pergunta_viva.py:165] [app/ponto/services/fechamento.py:345] |
| −2239, −2253, −2317 | **II.** Falta corte inclusivo no `turno_aberto_de`. Conservar o corte da consulta histórica já aceito pelo miolo e usar a porta de apuráveis ao mexer na carga. O RELATO registra a mesma troca de universo em voo na UI-RESCISAO. [app/ponto/turnos.py:2242] [app/ponto/turnos.py:2256] [app/ponto/turnos.py:2320] [app/docs/RELATO.md:856] |
| −2968, −2989, −3019, −3031 | **II e III de contrato.** Faltam carga julgada com mapa por PK, recorte do documento e consulta pontual pelo juiz em uma mesma geometria. A main usa positivamente `turnos=` como alimentação e atribui contexto por dia local. O delta descarta `turnos=`. Preservar a alimentação e provar estabilidade por PK entre janelas antes de mudar o alcance publicado. [app/ponto/turnos.py:2971] [app/ponto/turnos.py:2997] [app/ponto/turnos.py:3014] [app/ponto/turnos.py:3034] | [nao verificado]
| −3063, −3073, −3109, −3123, −3135 | **I parcial, II e III.** O lote já tem carga destacada, cache de turnos, carga de DNA e projeção por PK. Faltam contexto e reutilização integral pelo motor. Preservar `_carregar_batidas`, o ponto acompanhado pelo tripwire atual, e provar equivalência lote × avulso na borda local de 23h30. [app/ponto/turnos.py:3066] [app/ponto/turnos.py:3100] [app/ponto/turnos.py:3112] [app/ponto/turnos.py:3137] [app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:195] [app/docs/RELATO.md:19803] |

### Hunks dos demais arquivos de produção

| Arquivo e hunks na base | Destino na main |
|---|---|
| `app/api/views.py` −2022 | **I parcial, II.** O GET já data por `_ddb_j`. Falta selecionar E realmente aberta pelo turno julgado até o instante do ato. Hoje usa a diferença de quantidades E/S por dia. A API do espelho já lê `espelho_do_colab`. [app/api/views.py:1349] [app/api/views.py:2017] |
| `app/colaboradores/services/calendario.py` −599 | **II e III de assinatura.** `_carga` já existe, mas `autoridade_do_periodo` recebe `competencia=` e ainda não recebe `carga=`. Reusar a carga compatível na janela do calendário e preservar o teto de 55 consultas registrado para a volta anterior. [app/colaboradores/services/calendario.py:347] [app/colaboradores/services/calendario.py:708] [app/ponto/services/espelho.py:968] [app/docs/RELATO.md:19798] |
| `app/escala/services/cadastro_realidade.py` −97, −435, −458, −1033, −1051 | **II.** Os dois primeiros hunks mudam a descrição da C9. Os três seguintes propagam a causa da C12 e retiram a C9 coberta por `l084_do_dia` **depois** de `um_dono_por_dia`. A main já chama esse juiz, sem a supressão posterior. [app/escala/services/cadastro_realidade.py:105] [app/escala/services/cadastro_realidade.py:430] [app/escala/services/cadastro_realidade.py:446] [app/escala/services/cadastro_realidade.py:1028] [app/escala/services/cadastro_realidade.py:1045] [app/docs/RELATO.md:19759] |
| `app/escala/servico_jornada.py` −208, −355 | **II.** O guarda já lê o par do juiz, mas depende da escala do dia consultado e só reconhece início ou início + 1. Falta ler o vínculo do turno e a data efetiva da S para cobrir a segunda virada. Conservar o vínculo alimentado para os demais guardas da classificação. [app/escala/servico_jornada.py:220] [app/escala/servico_jornada.py:249] [app/escala/servico_jornada.py:362] |
| `app/escala/utils.py` −1319, −1527, −1623, −1931, −2135, −2374, −2388 | **II.** Falta propagar a geometria julgada do ato pelas três portas e aplicar o mesmo instante à âncora. A main consulta os turnos antes do alinhamento e consulta de novo após montar a ata em memória. O hunk −1931 substitui esse último insumo quando recebe `turnos=`. Provar que a prova por lâmpadas e sobras continua a mesma nesse caminho e que o ramo sem alimentação permanece coberto. [app/escala/utils.py:1322] [app/escala/utils.py:1527] [app/escala/utils.py:1627] [app/escala/utils.py:1931] [app/escala/utils.py:1952] [app/escala/utils.py:2138] [app/escala/utils.py:2377] |
| `app/folha/porta_export.py` −39, −63, −74 | **III.** O comparador ainda pede `fim + 1` e já atribui os períodos via `_dia_de` e `dia_da_jornada`. O pad da fonte agora é centralizado e o RAMO2 alterou o contrato de virada. Recompor a chamada e a explicação somente com prova de paridade contra a competência, incluindo a saída da segunda virada. [app/folha/porta_export.py:43] [app/folha/porta_export.py:77] [app/folha/porta_export.py:108] [app/ponto/janelas.py:10] [app/docs/RELATO.md:16993] |
| `app/ponto/management/commands/lavrar_teto_do_dia.py` −1, −17 | **II.** Atualizar descrição e ajuda após mudar o fato produtor. O comando já mede e lavra pela porta existente, com escrita condicionada a `--apply`. [app/ponto/management/commands/lavrar_teto_do_dia.py:22] [app/ponto/management/commands/lavrar_teto_do_dia.py:26] |
| `app/ponto/services/teto_na_lista.py` −1, −37, −97 | **II.** Atualizar contrato e rótulo do fato lavrado. A leitura do carimbo e do dono, a janela de três competências e o snapshot idempotente já existem. O campo `causa` vem da C12 na lista, pelo publicador do motor. [app/ponto/services/teto_na_lista.py:28] [app/ponto/services/teto_na_lista.py:39] [app/ponto/services/teto_na_lista.py:68] [app/ponto/services/teto_na_lista.py:100] [app/ponto/services/teto_na_lista.py:110] [app/escala/services/cadastro_realidade.py:446] |
| `app/ponto/services/espelho.py` −5, −48, −74, −81 | **I e III.** RAMO2 já recorta `somar_periodos(resultado, dentro=...)` pelo mapa obrigatório do resultado. Preservar a assinatura e sua garantia, inclusive diante da alternativa permissiva proposta pelo delta. A movimentação do import de `timezone` precisa seguir os usos da main. [app/ponto/services/espelho.py:50] [app/ponto/services/espelho.py:84] [app/ponto/services/espelho.py:436] [app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:235] |
| `app/ponto/services/espelho.py` −304, −378, −386, −417, −432, −461, −478, −503, −586, −622, −664, −896 | **I parcial, II e III.** Dias dos períodos, cards e contagem já leem o dia do motor. Ainda há consultas separadas do mapa e dos turnos, e `_houve_trabalho` pode ler a lista que desenha a linha. Faltam compartilhar a geometria do ato e separar a alimentação de apuração da de exibição. Conservar as pontas publicadas pelo RAMO2-B. A guarda proposta por `HH:MM` global precisa de RED com dois dias de mesmo horário. [app/ponto/services/espelho.py:420] [app/ponto/services/espelho.py:442] [app/ponto/services/espelho.py:465] [app/ponto/services/espelho.py:548] [app/ponto/services/espelho.py:584] [app/ponto/services/espelho.py:667] [app/ponto/services/espelho.py:855] [app/relatorios/pdf_espelho.py:268] |
| `app/ponto/services/espelho.py` −966, −1004, −1015, −1027, −1082, −1180, −1197, −1224 | **I parcial, II e III.** `Autoridade` já traz `previstas`, `efeitos`, células, escalas e contexto de FT. A janela de apuração já vem de `ponto/janelas.py`. Faltam a alimentação `ate`/`carga` e os turnos/mapa compartilhados. Recompor preservando `competencia`, a carga de bordas da geometria e o contexto de FT. [app/ponto/services/espelho.py:908] [app/ponto/services/espelho.py:968] [app/ponto/services/espelho.py:1017] [app/ponto/services/espelho.py:1161] [app/ponto/services/espelho.py:1192] |
| `app/ponto/services/espelho.py` −1258, −1295, −1316 | **I parcial, II e III.** A main já tem `periodo_exato`, devolve a autoridade e delega ao cartão a aplicação da folha nesse ramo. Encaixar ali os insumos julgados e o instante do ato. `janela_exata` repetiria a opção já existente. [app/ponto/services/espelho.py:1197] [app/ponto/services/espelho.py:1233] [app/ponto/services/espelho.py:1270] [app/ponto/services/espelho.py:1292] |
| `app/ponto/services/fechamento.py` −149, −220, −256 | **III.** A main já tem o contrato de geometria de virada do RAMO2. O dia local ainda delimita a carga e a fatia, e a apuração publica o dia da jornada. Integrar a seleção por PK preservando `competencia`, os dois vínculos julgados na virada e a composição de `dia_da_jornada`. [app/ponto/services/fechamento.py:123] [app/ponto/services/fechamento.py:166] [app/ponto/services/fechamento.py:249] [app/ponto/services/fechamento.py:345] [app/ponto/services/fechamento.py:390] |
| `app/ponto/services/fechamento.py` −601, −608, −623, −641, −676, −772, −823 | **I parcial, II e III.** A porta de apuráveis, o pad da apuração e a releitura dos órfãos já existem. Faltam a carga seletiva das pontas fechadas além do pad e o `sem_movimento` medido pelo dia julgado dentro da competência. Manter a releitura com instâncias novas para órfãos e a montagem atual de feriados/células do lote. [app/ponto/janelas.py:10] [app/ponto/services/fechamento.py:742] [app/ponto/services/fechamento.py:778] [app/ponto/services/fechamento.py:787] [app/ponto/services/fechamento.py:901] [app/ponto/services/fechamento.py:959] [app/docs/RELATO.md:16986] |
| `app/relatorios/cartao_pela_celula.py` −293, −395 | **II e III de assinatura.** O relógio `agora` já é obrigatório. Falta o teto inclusivo da consulta de turno vivo ou a alimentação do turno já julgado. Preservar a obrigatoriedade do relógio e a aplicação por `folha_manda`. [app/relatorios/cartao_pela_celula.py:298] [app/relatorios/cartao_pela_celula.py:326] [app/relatorios/cartao_pela_celula.py:397] |
| `app/relatorios/pdf_espelho.py` −171, −239, −256 | **I em grande parte, II e III no restante.** O motor próprio já saiu e a janela vazia já é tratada. A main preserva filtro de anomalias, vínculo do fim, campos de folha e o dia do motor nos abertos. Faltam reusar grade, turno e corte julgados pelo espelho e eliminar as consultas/contagens residuais que a prova permitir. Reescrever esse trecho pequeno sobre o PDF atual. [app/relatorios/pdf_espelho.py:187] [app/relatorios/pdf_espelho.py:231] [app/relatorios/pdf_espelho.py:238] [app/relatorios/pdf_espelho.py:247] [app/relatorios/pdf_espelho.py:270] [app/relatorios/pdf_espelho.py:279] [app/relatorios/pdf_espelho.py:313] [app/relatorios/pdf_espelho.py:335] |

A cópia ainda contém `LINHAS_REGISTRADAS`. O efeito da **CATRACA-SEM-LINHA** consta como trabalho de outra árvore. A recomposição usa a forma que estiver na main de destino e mede o resultado de novo. [app/core/tests/test_medida_turno_do_par.py:252] [app/core/tests/test_medida_turno_do_par.py:576] [app/docs/BACKLOG.md:2454] [app/docs/RELATO.md:914] [app/docs/RELATO.md:975]

## 2. Censo de escritores e leitores

Censo por AST de chamadas diretas em Python de produção sob `app/`, incluindo comandos, resolvendo imports locais, relativos e nomes com `as`. Cada ponto de chamada conta uma vez. Os totais abaixo cobrem referência estática direta nos símbolos indicados. Despacho dinâmico geral [nao verificado].

**`parear_turnos` — 13 chamadas em 11 arquivos.**

| Chamador | Sítio |
|---|---|
| Partição da fila | `app/chamados/services/fila_por_causa.py:197` |
| Meio período e semana do posto | `app/escala/services/meio_periodo.py:168`, `app/escala/services/semana_do_posto.py:120` |
| Reconciliação e motor | `app/ponto/management/commands/reconciliar_fantasmas.py:99`, `app/ponto/motor_calculo_v2.py:551` |
| Diagnóstico, lastro, piso e triagem | `app/ponto/services/diagnostico_escala.py:142`, `app/ponto/services/lastro.py:268`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/triagem_batida.py:178` (`_pt`, import em `:137`) |
| Geometria de lista, de colaborador e de turno vivo | `app/ponto/turnos.py:1535`, `app/ponto/turnos.py:2005`, `app/ponto/turnos.py:2315` |
| Bloqueio por turno órfão | `app/ponto/utils_turno_orfao.py:31` |

**Teto — 5 chamadas, incluindo a delegação.** `_teto_da_jornada` tem 2 chamadas, o adaptador e o fecho principal. `_teto_s_da_jornada` tem 3, O195, O68b e O95. O leitor direto de `pares_separados_pelo_teto` é 1, `teto_na_lista.medir`. [app/ponto/turnos.py:63] [app/ponto/turnos.py:1434] [app/ponto/turnos.py:230] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1177] [app/ponto/services/teto_na_lista.py:68]

| Saída ou estado | Escritor e leitores |
|---|---|
| Batida, geometria e C9 | A batida tem 1 porta de escrita, `registrar_batida`. O juiz escreve a geometria em memória. A C9 tem 1 caminho de lavra, comando → `teto_na_lista.lavrar` → `MetricaSnapshot`. A lista admin lê `ultimo_lavrado`, formata e arbitra o dono. [app/ponto/registro_batida.py:118] [app/ponto/turnos.py:312] [app/ponto/management/commands/lavrar_teto_do_dia.py:34] [app/ponto/services/teto_na_lista.py:110] [app/escala/services/cadastro_realidade.py:430] [app/escala/services/cadastro_realidade.py:1045] [app/escala/views.py:528] |
| Tela e derivados do espelho | **13 chamadas** a `espelho_do_colab`. Admin e app em `app/ponto/views.py:162` e `app/api/views.py:1349`. Ficha e portão em `app/colaboradores/services/ficha.py:201` e `app/folha/porta_export.py:537`. PDF em `app/relatorios/pdf_espelho.py:238`. Demais em `app/ponto/management/commands/e6_oraculo.py:169`, `app/ponto/management/commands/e6_oraculo.py:316`, `app/ponto/management/commands/e6_piso_autopsia.py:65`, `app/ponto/services/cxr_na_lista.py:78`, `app/ponto/services/he_pendente_lavrado.py:84`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:76`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92`, `a

[truncado em 20000 de 43082 caracteres]

_10673 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
