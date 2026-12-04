# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 15:45** · publicado em **04/12/2026 15:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 15:45 · sessao cfec6dbbe9ad · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c6 fecha a regra na origem. A projeção escapa a pontuação de cada texto livre e delimita o parágrafo dos dois lados. O `markdown-it` confirmou que os **13 textos livres históricos** e os **18 casos de prova nos nove campos** renderizam como parágrafos autônomos, cada um com um único nó de texto igual à entrada. [placar_grade.py:144](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:144) · [r.md:10](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:10)

A conferência final da cópia deu **469 lidas, 0 recusas e Markdown idêntico byte a byte à projeção**. Passaram **37 testes de Placar** e **3 de Inventário**, incluindo a publicação simulada do RELATO. Regenerei o Markdown por `--cabecalho`. O diff sobre a c5 contém **40 barras de escape e quatro LF**, com as posições registradas no relatório. [r.md:39](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:39) [nao verificado]

Os seis testes novos falharam na c5 e cada um matou seu mutante em memória. Os mutantes retiraram o escape de `*`, suprimiram a linha vazia entre blocos, retiraram a guarda de espaço final, admitiram crase no texto livre, recusaram o código inline declarado ou omitiram `ausencia_fim` quando os demais campos da seção estavam vazios. Os REDs da c4 e da c5 também foram reexecutados, incluindo a reposição do localizador antigo e a troca da contagem de LF por `splitlines()`. [r.md:22](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:22) [nao verificado]

A mensagem com a linha `LEI-AKITA` está em [msg_c6.txt:1](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c6.txt:1), conforme a restrição de escrita Git desta volta. Suíte inteira, certificação do Code, verificação do Opus e publicação real [nao verificado]. [nao verificado]

## 04/12 15:42 · sessao 37d2a6f60e69 · OS6-BOTAO-DO-DIA · construtor · origem=Code

**OS6-BOTAO-DO-DIA c4 entregue na cópia.** A gaveta lê a porta vigente do C19 para a data, confere o verbo gravado e só exibe o botão quando a guarda do destino permite. A sonda conta também linhas mistas, dias agregados sem data e colaboradores transferidos. Calendário do dia não conta como botão de Decidir ausência. [Cura e referências](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:4)

**RED-CERTO local.** Passaram 43/43 testes OS6. Sobre a c3, os 14 testes novos deram 21 falhas por asserção, contando subcasos, com zero erros. Os 25 mutantes isolados também falharam por asserção, com zero erros. [Resultados e tabela antes/depois](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:21) [nao verificado]

- **Destino.** Os mutantes reaplicaram o cartão ou o ID de ausência gravado, aceitaram verbo divergente, restauraram links legados na divergência ou fixaram a leitura em 11/11. O último caiu pelo `href` do cartão errado. [M01–M04, M19 e M25](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:37)
- **Guardas.** Os mutantes exigiram Central para Ausências, ignoraram `ver_ausencias` ou o RBAC do chamado, ou retiraram do modal e da gaveta as condições de resposta, validação prévia, pendência e estado de aplicação. [M05–M10 e M20–M24](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:47)
- **Universo e lavra.** Os mutantes descartaram o legado da linha mista ou os dias sem data, usaram a chave bruta do `in_bulk`, omitiram a falta do transferido, aceitaram qualquer link da data, zeraram o subtotal, contaram só botões ou retiraram a data do verbo lavrado. [M11–M18](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:53)

O comando de relavratura e o universo afetado estão no [r.md](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:11). A linha LEI-AKITA está no [msg_c4.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c4.txt:3). Suíte Django completa, cliques reais, relavratura e placar de produção [nao verificado]. A certificação segue com Code e opus. [Registro da entrega](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:1) [nao verificado]

## 04/12 15:42 · sessao a20f52c38882 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**Volta c18 vermelha no censo amplo.** A regra literal acusou 108 ocorrências em 3.683 arquivos, com 7 em `app/core/tests/` e 101 fora do escopo autorizado. [Relato do censo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:18)

A porta valida o prazo até `threading.TIMEOUT_MAX` antes de lançar. Se `Timer.start()` falhar, ela encerra o grupo, recolhe o filho e propaga a exceção original. O selo exige argv literal, origem por import e `Event` atribuído antes do `with Popen`. [Porta](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_processo.py:13) · [Selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:332)

**49 testes passaram no recorte local.** Dos 55 mutantes, 53 falharam por asserção, com zero erros. As mutações retiram isoladamente as guardas de argv e de origem, da validação de prazo, da ordem do `Event`, da assinatura do callback e do recolhimento na falha de `start()`. O cruzamento de seis mutantes de espera com seis sondas confirmou que cada mutante liberou apenas sua própria infração. Os dois mutantes do driver dependem de Node e ficam [nao verificado]. [Resultados](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:14) · [Tabela guarda → mutante → teste](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:21) [nao verificado]

O delta de `censo_portas --listar` frente a `995bbfbbe` fica [nao verificado]. A sonda estática observou **delta zero em `smoke=`**, com 81 marcações em 387 rotas candidatas, com e sem as fontes alteradas. A suíte inteira e o opus final ficam [nao verificado]. [Medição](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:19)

Entregues [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) e [msg_c18.txt com LEI-AKITA](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c18.txt:5).

## 04/12 15:32 · sessao ff3e8f7c469d · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar a regra da prosa livre e selar os contraexemplos | onde: bin/placar_grade.py:54
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3495`), projeção reconstruível (`app/docs/PLANO-PADROES.md:57`).

### 1. Linha física `L<n>` — curado na origem

O decodificador registra o índice inicial de cada item durante o próprio parse. `ler` usa os índices do array `registros` decodificado e conta LF entre eles no texto da mesma leitura. Os índices são a única fonte para localizar registros. A posição serve tanto para a recusa `L<n>` quanto para o campo `linha` dos registros válidos. `bin/placar_grade.py:169`, `bin/placar_grade.py:205`, `bin/placar_grade.py:220`, `bin/placar_grade.py:230`

- **Sondas.** Com U+2028 literal no registro anterior, TAB, CRLF e chave escapada deram `L4`, dois objetos na mesma linha deram `L2` e JSON compacto deu `L1`. Num leiaute adicional com `metadados` primeiro, chave escapada e mistura de LF, CRLF e CR, os três modos apontaram `L4` para o objeto multilinha com grade inválida, `L21` para `[]` e `L22` para `null`. O registro válido ficou com `linha=3`. `bin/tests/test_grade_fonte_em_dados.py:537`, `bin/placar_grade.py:205`, `bin/placar_grade.py:220`
- **RED em memória.** Repor apenas o localizador da c4 preservou rc 1 e o motivo `grade`, mas devolveu `registro 2` em TAB, linha compartilhada, JSON compacto e chave escapada. CRLF normalizado passou nos dois. Em outro mutante, trocar a contagem de LF por `splitlines()` fez o U+2028 literal deslocar `L4` para `L5`, com a mesma recusa. `03e16443a:bin/placar_grade.py:178`, `bin/placar_grade.py:222`, `bin/tests/test_grade_fonte_em_dados.py:555`

### 2. Prosa livre — ainda bloqueia

A c5 recusou cerca de crases, cabeçalho, listas com `-` e `1.`, citação, HTML, escape com barra invertida, `|` isolado e cerca `~~~` aberta. Nos três modos, a recusa veio do campo de prosa. Em memória, devolver diretamente a string livre em `_linha_de_prosa` fez os dois casos do selo da c5 — a tabela com `|` isolado e a cerca `~~~` — passarem com `0/0/0`, mesmo com o MD correspondente preparado. O RED caiu na aceitação da fonte e na sobrescrita do placar anterior. `bin/placar_grade.py:153`, `bin/placar_grade.py:246`, `bin/tests/test_grade_fonte_em_dados.py:463`

**Contraexemplos na c5 intacta.** Os três casos abaixo deram `0/0/0` em `--cabecalho`, `--conferir` e `--placar` com o MD correspondente. Renderizei a projeção em memória com `markdown-it` no modo CommonMark. `bin/placar_grade.py:54`, `bin/placar_grade.py:153`, `bin/placar_grade.py:397`, `bin/placar_grade.py:411`, `bin/placar_grade.py:431`, `bin/placar_grade.py:449`

| Valor em `rodape` | Efeito medido |
|---|---|
| `["Texto -*.forte*."]` | Os asteriscos admitidos pela regra de glob geram `<em>.forte</em>`. `bin/placar_grade.py:58` |
| `["Texto  ", "Continua"]` | Os dois espaços finais geram uma quebra explícita `<br />`. `bin/placar_grade.py:56`, `bin/placar_grade.py:401` |
| `[{"citacao":"Citacao"}, "Texto livre"]` | A linha livre entra no `<blockquote>` anterior. Com `{"item":"Item"}`, entra no `<li>`. A validação examina cada item isoladamente e a projeção junta as linhas consecutivas. `bin/placar_grade.py:159`, `bin/placar_grade.py:246`, `bin/placar_grade.py:397` |

### Leitores e regressão

- **Placar, cabeçalho e conferência** passam pelo mesmo `ler`. **Inventário** usa `linha` nas referências dos registros aceitos e converte a primeira recusa em rc 75. Na sonda, a cerca reteve a rodada anterior e a ênfase aceita permitiu gerar a rodada nova. `bin/placar_grade.py:411`, `bin/placar_grade.py:431`, `bin/placar_grade.py:449`, `bin/gerar_inventario.py:325`, `bin/gerar_inventario.py:425`, `bin/gerar_inventario.py:551`
- **Publicação do RELATO.** O placar confere a cópia privada do par JSON/MD antes do inventário. O raspador recebe o mesmo MD conferido e o placar gerado. No trecho Bash testado com escrita e Git simulados, a cerca saiu com rc 1 antes da raspagem da Grade e do push. A ênfase aceita chegou ao push simulado. `bin/relato.sh:114`, `bin/relato.sh:127`, `bin/relato.sh:132`, `bin/relato.sh:192`, `bin/relato.sh:241`, `bin/raspar_publico.py:23`, `bin/tests/test_grade_fonte_em_dados.py:178`
- **Verde preservado.** Passaram 31 testes de Placar, 3 de Inventário e `bash -n bin/relato.sh`. `--conferir` deu **469 lidas, 0 recusas e MD idêntico byte a byte à projeção**. Entre as cópias c4 e c5, também conferi igualdade dos bytes do MD, de todos os campos dos registros em ordem e dos metadados resolvidos. São 487 + 67 complementos e 141 obsoletas, com `resolve` em 14/469 e BO medido em 6 das 308 linhas com a coluna. `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:114`, `bin/placar_grade.py:234`, `bin/placar_grade.py:420`, `app/docs/GRADE-MESTRA.md:23`, `app/docs/GRADE-MESTRA.md:27`, `app/docs/GRADE-MESTRA.md:29`
- **Lista fechada.** Comparei as cópias nomeadas. A c5 altera três caminhos: `app/docs/GRADE-MESTRA.json`, `bin/placar_grade.py` e `bin/tests/test_grade_fonte_em_dados.py`. O juiz marcou zero caminhos fechados, e `bin/tests/test_placar_grade.sh` preservou bytes e modo. No diff acumulado desde `0a1b59ab1`, o juiz marcou esse selo pelo texto da base, que nomeia `raspar_publico.py`. `bin/codex_pergunta.sh:270`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`, `bin/tests/test_placar_grade.sh:8`, `0a1b59ab1:bin/tests/test_placar_grade.sh:22`

Metadados Git dos commits, carimbo do Opus, suíte inteira, publicação real da linha no RELATO e renderização em produção [nao verificado]. [nao verificado]

## 04/12 15:32 · sessao a5aa5045fe95 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: proteger a relavra S2 na origem e cobrir o ramo hora com RED | onde: app/chamados/models.py:322, app/chamados/management/commands/backfill_fio_morto_e4b.py:191
leis lidas: LEI-AKITA 1/2/5 (`CLAUDE.md:11–23`), L-126 e L-113 × DINHEIRO 2 (`app/docs/LEIS.md:147,155–156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:37–51,1688–1700`), FOLGA-ALCANCA-O-DIA e ESPELHO-VERDADE (`app/docs/CORTES.md:660,662`), QUATRO-0412-1310 item 2 e RED-CERTO (`app/docs/PROMPTS.md:3494`, `.claude/skills/cura-e-selos/SKILL.md:15–19`).

### 1. Correção na origem

**Em parte.** O parser de `data_hora` saiu do materializador e passou a servir tanto à escrita quanto à conferência prévia. O ramo `hora` reutiliza o derivador do plantio e ambos consultam a janela usada pelo receiver. A releitura confere a competência efetiva antes de replanejar o dia. Esses caminhos usam o calendário e a guarda existentes. A seleção da cascata, porém, é uma previsão no despacho que diverge da carga efetiva da escrita. O contrato de vitalidade foi corrigido na própria fonte, preservando a chave da allowlist. (`app/chamados/services/materializacao.py:1480,1693–1724`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–199,507–517`, `app/ponto/signals.py:19–28,115–117`, `app/chamados/tests/test_contract_leitores_vitalidade.py:1,152–158`)

### 2. Alcance de setembro e atomicidade

- **Âncora e dia relido.** No apply, a resposta de 25/08 pertence a setembro com corte 21. A de 21/09 pertence a outubro, mas a janela de recomposição inclui 19 e 20/09. Ambas são barradas antes de `registrar_batida`. Já o dia 20/09, planejado para outubro com corte 20 e relido com corte 21, é barrado antes de `DecisaoPergunta.registrar`. (`app/ponto/janelas.py:24–33,60–63`, `app/ponto/signals.py:115–117`, `app/chamados/tests/test_e4_backfill_porta_c3.py:263–273,516–525`)
- **Bloqueio 1 — o fecho ainda alcança uma escrita de setembro antes da cerca.** Em sonda em memória, plantei em 03/11 com uma pergunta não validada de 25/08, de outra disputa **já fechada**, ligada ao mesmo chamado-destino. A varredura do apply só consulta outras disputas abertas. O S128 fez zero chamadas a `carimbar`, mas `_gravar_estado` chamou `lavrar` para a pergunta de setembro. Essa relavra seleciona pelo destino e pela ausência de validação, inclusive em disputa fechada, e grava os campos do veredito. Com a alteração refletida na foto simulada, o apply publicou `bang:fora_da_competencia_alvo` e desfez o dia. O contraexemplo demonstra chegada à porta de escrita e dependência da cerca posterior. Commit em setembro por esse caso [nao verificado]. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:176–181,539–557`, `app/chamados/models.py:322–332`, `app/chamados/veredito_lavrado.py:254–276`, `app/chamados/services/foto_e4b.py:145–163,255–274`)
- **Complemento e registros de outra competência.** O complemento só monta o plano, exclui empresas guardadas no mês pedido e exige a janela da empresa. A reabertura explícita confere a carga do credor. Mudanças de outra competência que apareçam na foto são recusadas antes do commit do dia, inclusive quando a outra competência está aberta. A guarda nova do plantio é específica do apply: fora dele, uma batida institucional de 21/09 que passe pela guarda de outubro ainda pode disparar a recomposição de `TurnoMaterializado` em setembro. O recálculo de `FechamentoMensal` consulta a guarda própria. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:240–283,539–557`, `app/chamados/services/disputa_emissao.py:1958–1997`, `app/chamados/services/foto_e4b.py:145–163`, `app/ponto/registro_batida.py:149–184`, `app/ponto/signals.py:19–36,115–117`, `app/ponto/nucleo.py:40–59,70–83`, `app/ponto/services/fechamento.py:977–994`)
- **Recusa integral do dia.** O BANG da cascata sai antes de chamar qualquer materializador. O savepoint desfaz inclusive a decisão registrada antes da checagem, e o comando remove os pushes previstos e callbacks daquele dia. No lote misto da sonda ficou `[32]`, do dia vizinho. Retirar só o rollback deixou `[30, 32]`. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:223–234,531–537,563–567`, `app/chamados/tests/test_e4_backfill_porta_c3.py:414–429,527–534`)

### 3. Novembro aberto

**Passa com setembro ainda guardado.** Na variante em memória, usei corte 21, semente em 03/11, dia vizinho em 04/11 e pergunta da outra disputa em 05/11. Mantive a guarda de setembro e simulei somente setembro como exportado. O S128 chegou ao dublê de `carimbar` e as decisões `[30, 32]` ficaram. Há também excesso de recusa: com a outra disputa aberta e sua única pergunta de 25/08 já materializada, sem destino e sem fecho no cenário, o despacho barrou novembro. Ao retirar só a varredura, o mesmo cenário passou com zero carimbos nessa pergunta. O despacho lê todas as perguntas da disputa aberta, enquanto S128 e S144 filtram as que podem carimbar. (`app/chamados/tests/test_e4_backfill_porta_c3.py:363–429,527–534`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:173–181`, `app/chamados/services/disputa_emissao.py:2191–2226`, `app/chamados/services/materializacao.py:2246–2248,2371–2384`)

### 4. REDs e mutantes

Reexecutei os três REDs com o código de produção de `9735db62c`. Deram **3 falhas por asserção, zero erros**: `registrar([30])` na releitura, `registrar_batida` na âncora e `carimbar` na outra disputa. Na cópia, os três passaram. Cada mutante isolado caiu ao retirar o instante de `data_hora`, reduzir a janela ao dia civil, omitir a competência efetiva, omitir a varredura da cascata ou omitir o rollback do BANG. (`app/chamados/tests/e4_catracas.py:1–9`, `app/chamados/tests/test_e4_backfill_porta_c3.py:263–273,516–534`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:173–199,507–517,531–537`)

**Bloqueio 2 — o ramo `hora` ficou sem RED.** Desativei só esse ramo na conferência prévia. Os **9 testes da porta passaram**. O teste antigo da irmã agora monta perguntas `escolha`, e o novo teste de batida usa `data_hora`. Falta uma testemunha de `hora` em que o dia da pergunta seja liberado e o instante derivado ou a janela de recomposição alcance setembro. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:185–199`, `app/chamados/tests/test_e4_backfill_porta_c3.py:291–300,516–525`)

### 5. Quem mais lê e muda de valor

- **Materialização.** A validação, a ação de disputa e o fio chamam o mesmo S84. O diff preserva a seleção de prontas e o resultado do parser para esses chamadores. S144 continua com o mesmo inventário de não materializadas. A mudança de comportamento fica no despacho do apply, que agora também lê o instante e pode devolver os BANGs novos. (`app/chamados/services/validacao.py:849–854`, `app/chamados/services/acoes_disputa.py:139–150`, `app/chamados/services/fio.py:860–873`, `app/chamados/services/materializacao.py:1693–1724,2246–2259,2371–2384`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:164–199,229–234`)
- **Backfill.** Mudam o resultado por dia, os totais do comando e o DIFF quando um dia passa a ser recusado. LISTA e DRY ficam fora das guardas novas de despacho. O censo explícito e o ato continuam usando a política `pela_guarda` da carga da tarefa, e o vigia padrão continua com sua política padrão. Impacto nos 42 passivos em produção [nao verificado]. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:229–234,398–413,507–517,631–649`, `app/chamados/services/vigia_fio.py:637–646`, `app/chamados/services/tarefa_do_dia.py:665–670`)

### 6. Testes existentes e catraca [nao verificado]

A comparação por AST encontrou **zero asserções removidas ou trocadas** nos dois testes editados. Os bytes do contrato de vitalidade falham em ASCII no pai e compilam na cópia. A asserção passou com `SimpleTestCase` substituído por `unittest.TestCase`, pois o ambiente carece de `django.test`. Os 107 testes da porta e do recorte em memória passaram. O delta não introduziu `try` nem `except`. (`app/chamados/tests/test_contract_leitores_vitalidade.py:1,12,156–158,357–361`, `app/chamados/tests/test_e4_backfill_porta_c3.py:256–561`, `app/chamados/tests/e4_apoio.py:1–16`, `app/chamados/services/materializacao.py:1693–1719`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:140–199,507–517`)

A catraca F5 é idêntica no pai e no commit. Reexecutei seu contador: **E3 138/138**, **C7 65/66** em ambos. O esperado continua em 66 e a falha é herdada. Suíte Django integral, concorrência PostgreSQL, reversão real, DIFF de frota e integridade de setembro em produção [nao verificado]. (`app/chamados/tests/test_e4c_f5_duble_conforme.py:21–24,30–37,78–89`)

## 04/12 15:27 · sessao 80bde41c9b8c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: PAREI ! motor_calculo_v2.py:2608, motor_calculo_v2.py:715, motor_calculo_v2.py:623 | onde: [app/ponto/motor_calculo_v2.py:2608](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:2608)

| Caso | Fechamento f18 | Bloqueio restante |
| --- | --- | --- |
| Duas atas reivindicam a madrugada | **420 min em 24/10**, com e sem geradora vigente | Na chamada direta, **660 min** em vez de 420. `motor_calculo_v2.py:715` |
| Duas jornadas em dias distintos | **960 min em 24/10 e 0 em 25/10** | A herança de seis horas sobrescreve o mapa correto do pareador. A regra exige **480 min em cada dia**. `motor_calculo_v2.py:2608` |
| Retratada no minuto da volta | **419 min 20 s**, com a volta apurável de `02:00:50` | Na chamada direta com a lista crua, **420 min 9 s**. `motor_calculo_v2.py:623` |

Os REDs deram **6 falhas de asserção na f17**. Na f18, **83 de 84** testes passaram em memória. O RED da atribuição do dia segue aberto. A catraca passou **35/35**, com **74 B1** e os endereços atualizados. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:19) [nao verificado]

| Mutante isolado | Falha observada |
| --- | --- |
| Suprimir o registro da ata recusada e preservar o veto do pareador | Voltaram **660 min** nas duas variantes. `turnos.py:1785` |
| Retirar o filtro do lote na entrada do fechamento | Voltaram **420 min 9 s**. `fechamento.py:259` |
| Voltar a aceitar só `acesa` como prova de borda | Folha e vigia voltaram a isentar nos dois casos com instante ausente. `juiz_batida.py:309` |

O relato inclui o censo de C2, folha e vigia, a prova das duas bordas da L-033 e a linha LEI-AKITA. O commit está pendente porque o índice da worktree fica fora das raízes graváveis. Suíte integral Django e certificação pelo Code e pelo opus **[nao verificado]**. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:21) [nao verificado]

## 04/12 15:23 · sessao 903d04050a55 · OS6-BOTAO-DO-DIA · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: PAREI OS6-BOTAO-DO-DIA-0412-1355 até corrigir a publicação do acervo, provar a porta utilizável, fechar o universo da sonda e repetir o aceite | onde: app/folha/portas_retencao.py:121,165; app/folha/retrato_folha.py:1100,1117; app/folha/management/commands/sondar_botoes_do_retrato.py:41,54; app/templates/chamados/painel_gestao.html:535  
leis lidas: LEI-AKITA 1/2/5/8/9 e MÃO ÚNICA `CLAUDE.md:11,14,22,29,31,156`; L-001/002/003/126 `app/docs/LEIS.md:59,60,61,147`; UI L1/L2/L4 `app/docs/LEIS-UI.md:12,23,39`; FIO-E0-V4, E3-V10-DEGRAU, LU-01/03/07 e TELA-JUIZ-DESTINO `app/docs/CORTES.md:513,541,542,544,548,663`; rito de verificação `.claude/skills/cura-e-selos/SKILL.md:31`.

### 1. Acervo gravado — bloqueia na origem

A cura na origem é parcial. Nos furos, a lavra já serializava a ação e o alvo publicados pelo C19. A mudança de escritor da c3 passa a gravar também o verbo direto nos turnos, como `resolver_dia`. Quem persiste continua sendo `lavrar_retrato_folha --apply`. No registro antigo com data e verbo, o alvo ausente ou sumido é resolvido ao abrir a gaveta. O próprio RED exige que o JSON permaneça sem o alvo. Relavratura do acervo [nao verificado]. `app/folha/fora_da_folha.py:233`, `app/folha/portas_retencao.py:112,165,268`, `app/chamados/services/tarefa_do_dia.py:945`, `app/folha/retrato_folha.py:1333`, `app/folha/management/commands/lavrar_retrato_folha.py:65,72,77`, `app/folha/tests/test_os6_botao_do_dia_c2.py:142,148`

O legado sem verbo deixou de emprestar a classificação vigente do C19. A c3 também suprimiu o modal genérico de `admin` e o vínculo sem data nos caminhos legados reproduzidos. Essas são correções **no leitor**. A publicação diária que falta ao legado continua faltando. `app/folha/portas_retencao.py:137,148`, `app/folha/retrato_folha.py:999,1088,1126`, `app/folha/tests/test_os6_botao_do_dia_c3.py:35,46,52`

**Alvo sumido.** A gaveta pede ao C19 a porta da data original e aceita o único alvo que ele devolve se o verbo coincidir. A escolha entre duas perguntas Validar é do C19. Reproduzi o alvo `42` sumido com dois Validar no turno. O C19 escolheu `41/81` e a gaveta usou `41/81`. Em ensaio separado, com outro alvo válido em 11/11, a leitura de 10/11 usou o de 10/11. A política de quando substituir permanece na gaveta: com `43/82` ainda vivo no gravado e o C19 escolhendo `41/81` para o mesmo turno, saíram `43/82`, `com_botao` e zero consultas ao C19. O leitor preserva um alvo vivo pela identidade, sem conferir se ele ainda é a porta daquele turno. `app/chamados/services/tarefa_do_dia.py:709,724,870,881`, `app/folha/portas_retencao.py:169,174,183,185,217`, `app/chamados/services/fio.py:351,356`

### 2. Porta utilizável — bloqueia

**Cartões.** `_is_gestor` é a mesma função chamada pela gaveta, pela Central e pelo GET do modal. `pode_agir_chamado` também é a mesma função usada pelo modal e pelo POST. São guardas reais compartilhadas. A publicação do alvo pelo C19 ocorre antes dessas guardas, e a Central lista cartões mesmo para quem pode vê-los sem poder agir. O formulário de Validar tem ainda condições de estado da pergunta. A disponibilidade da c3 verifica chamado, âncora e pergunta viva. Assim, a identidade disponível e o RBAC, por si sós, não provam que o formulário está disponível. `app/colaboradores/views.py:949`, `app/chamados/views.py:37,722,871,888,932`, `app/chamados/utils.py:68`, `app/chamados/services/tarefa_do_dia.py:886`, `app/chamados/services/fio.py:351,387,768`, `app/templates/chamados/partials/modal_fio.html:124,228,280,314`

**Perfis.** Supervisão com acesso à Central perde o botão de um chamado do DP e recebe `sem_acao`, como exige o portão do chamado. Há também uma perda fora da Central. Com `ver_cadastro`, `ver_folha` e `ver_ausencias`, sem `_is_gestor`, reproduzi **Decidir ausência** no legado datado em c2 e `sem_portao` em c3. O GET de Ausências exige `ver_ausencias`. No caminho diário, reproduzi o inverso: sem `ver_ausencias`, a gaveta devolveu `com_botao` para a rota cujo GET recusa esse perfil. A incidência em usuários reais está [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c3.py:73`, `app/folha/retrato_folha.py:1100,1104`, `app/colaboradores/views.py:949,963`, `app/ponto/views.py:2099,2102`

### 3. Universo e contador — bloqueia

**“Retrato sem verbo por data” entra em `sem_destino` quando o extrator encontra a data.** Em memória, na empresa sintética 19, Validar agregado em duas datas deu `2 classificados`, `sem_destino=2` e dois avisos. Quando o portão e o destino faltam juntos, a c3 mantém as duas faltas. A sonda imprime as ocorrências por empresa e competência, sem subtotal próprio para esse rótulo. Quantidade nas três empresas reais: **[nao verificado]**. `app/folha/portas_retencao.py:137,148,218`, `app/folha/retrato_folha.py:1117,1122`, `app/folha/management/commands/sondar_botoes_do_retrato.py:56,62,64`, `app/folha/tests/test_os6_botao_do_dia_c3.py:115,132`

**A soma fecha sobre o conjunto extraído. Há dias que esse conjunto ou suas faltas omitem.** Reproduzi três casos em memória.

- Uma linha mista com publicação diária numa data e `decidir_ausencia` explicitamente gravado em outra contou só a primeira. O retorno antecipado ignora a ação datada do legado. Uma ação agregada com `dias=2` e sem datas deu `0 classificados` e `sem_destino=0`. `app/folha/portas_retencao.py:121,133,139,143`, `app/folha/management/commands/sondar_botoes_do_retrato.py:41`
- Um Validar de colaborador transferido deu `1 fora do leitor / 1 classificados`, zero botões e `sem_destino=0`. Reproduzi o mesmo placar com o ID gravado em texto. A gaveta localiza a linha por comparação textual, enquanto a sonda busca a chave bruta no retorno de `in_bulk`. `app/folha/management/commands/sondar_botoes_do_retrato.py:42,47,54,57`, `app/folha/portas_retencao.py:192`, `app/folha/retrato_folha.py:984,991`
- Passei `decidir_ausencia` com motivo `espelho_furo` pelo publicador real. Ele produziu só **Calendário do dia**. A gaveta marcou `com_botao` e `sem_destino=False` porque encontrou um link com a mesma data, embora faltasse o botão do verbo gravado. `app/folha/portas_retencao.py:47,231,252,261`, `app/folha/retrato_folha.py:1112,1117`

### 4. Testes, mutantes e aceite — bloqueia [nao verificado]

| Teste alterado | Veredito | [nao verificado]
|---|---|
| `test_e3_degrau_dono_e_porta.py` | M6 preserva as duas asserções e acrescenta a data à fixture. O caminho antigo sem data saiu desse controle. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:586,592,593` |
| `test_os6_botao_do_dia_c2.py` | O RED legado inverte o contrato antigo: agora exige lista vazia, aviso e nenhuma consulta ao C19. É a mudança exigida para o legado sem verbo. O teste de contagem continua cobrando quatro classificados. `app/folha/tests/test_os6_botao_do_dia_c2.py:150,155,158,208,221` |
| `test_os6_fio_unico_sem_banco.py` | O controle troca presença de vínculo por lista vazia para `admin` sem publicação diária. Os dois controles dos outros fios continuam. Passaram 24/24. `app/folha/tests/test_os6_fio_unico_sem_banco.py:279,284,286` |
| `test_retrato_portas_ferias_com_batida.py` | O controle de furo troca três checagens do modal por lista vazia. Perde a prova positiva daquela rota, coerente com a retirada do modal. Os três controles de férias passaram com dublê de URL, assim como o controle alterado. `app/folha/tests/test_retrato_portas_ferias_com_batida.py:65,73,87,104` |

**Catraca verde em memória.** Executei o corpo da contagem e seu RED. Os nove módulos bateram, inclusive `138/138` no E3. No E3 isolado foram 75 testes, zero falhas de asserção e um erro de importação de `django.utils`. A suíte Django completa está [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:14,30,78,84`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:281`, `app/chamados/juizes.py:8`

**RED-CERTO.** Passaram os 29 OS6, incluindo os quatro casos sintéticos do aval. Com as fontes c2 em memória, os 15 testes c3 e o legado atualizado da c2 produziram **26 falhas por asserção, zero erros**, contando subcasos. Os seis blobs de produção comparados batem com o delta anexado. O parentesco Git `HEAD~1..HEAD` está [nao verificado]. `app/folha/tests/test_os6_botao_do_dia.py:93,100,104,110,114`, `app/folha/tests/test_os6_botao_do_dia_c2.py:150`, `app/folha/tests/test_os6_botao_do_dia_c3.py:35,73,96,115,173,185`

- **Mutantes isolados de rota, data e escolha.** Modal genérico válido e alvo de outra data derrubaram 4/4 cada na asserção de `href`. Uma rota nova caiu na asserção de pertencimento à URLconf. Inverter a escolha do C19 derrubou J.A 941. Aceitar âncora terminal derrubou o teste de ordem da c2. `app/chamados/urls.py:25,42`, `app/chamados/services/tarefa_do_dia.py:825,870,890`, `app/folha/tests/test_os6_botao_do_dia.py:93,104`, `app/folha/tests/test_os6_botao_do_dia_c2.py:226,243`
- **Mutantes isolados de acervo, acesso e contagem.** Emprestar o verbo agregado, restaurar o modal `admin`, desligar a consulta do alvo ausente ou sumido, aceitar verbo divergente ou pergunta morta, liberar `_is_gestor` ou `pode_agir_chamado`, contar só as datas lidas, apagar a falta sob portão recusado, omitir o verbo direto na lavra e remover o cartão de **O que destrava** caíram por asserção, sem erro. `app/folha/tests/test_os6_botao_do_dia_c2.py:146,184,198`, `app/folha/tests/test_os6_botao_do_dia_c3.py:42,50,90,108,135,146,181,195`
- **Mutante sobrevivente.** Trocar a data de `carga.tarefa()` por 11/11 passou no RED de republicação da c3. Ele verifica a janela da carga, mas o dublê devolve a mesma porta para qualquer dia. Com um fornecedor que distingue as datas, minha asserção de `href` passou na c3 e derrubou o mutante, que abriu `43/82` no lugar de `41/81`. `app/folha/portas_retencao.py:180,183`, `app/folha/tests/test_os6_botao_do_dia_c2.py:40,43`, `app/folha/tests/test_os6_botao_do_dia_c3.py:105,110`

**Quem mais lê.** O retorno alterado em `fio.py` tem como consumidor de produção a Folha. Meu Atendimento, fio do gestor, modal, API e disputa continuam nos montadores anteriores. Em `tarefa_do_dia.py`, a alteração de valor está na projeção lavrada dos turnos. Pautas, vigia, furo sem canal, Cadastro x Realidade e `diff_e3_sombra` continuam lendo a tarefa ou sua porta. Ponto continua lendo `_rotulo_da_escala`. Em `portas_retencao.py` e `retrato_folha.py`, **O que destrava** volta de “Calendário do dia” para “Validar no fio ou Calendário do dia” no caso combinado, usando o formatador que `o_que_segura` já lê. Essa frase lê a publicação e pode manter o rótulo de um cartão omitido para o usuário. `app/chamados/services/fio.py:351,370`, `app/folha/portas_retencao.py:160,319,332`, `app/chamados/views.py:564,674,888`, `app/api/views.py:1022`, `app/chamados/models.py:2618`, `app/chamados/services/tarefa_do_dia.py:945`, `app/ponto/services/pautas_dos_discordantes.py:70`, `app/chamados/services/vigia_fio.py:391,636`, `app/chamados/services/furo_sem_canal.py:98`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/management/commands/diff_e3_sombra.py:145`, `app/ponto/views.py:2091`, `app/folha/retrato_folha.py:1203`, `app/folha/fora_da_folha.py:302`

**Aceite.** O código liga a URL da gaveta à Central existente e ao seletor do cartão ou pergunta. Clique nos quatro casos reais, smoke em navegador para Fernando e placar de zero dias com ação sem destino nas três empresas **[nao verificado]**. `app/templates/folha/_retrato_o_que_fazer.html:70,80`, `app/templates/chamados/painel_gestao.html:455,535,541`, `app/folha/management/commands/sondar_botoes_do_retrato.py:62,67`

## 04/12 15:22 · sessao 7036b6778414 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir detecção, prazo e cobertura de mutantes, conferir o diff e a mensagem, rodar a inteira verde e encaminhar ao opus final | onde: app/core/tests/test_selo_smoke_processo.py:667
leis lidas:
LEI-AKITA 1, 5, 8, 9 e 10, PADRAO-NA-CURA (L-123), MÃO ÚNICA e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:57`, `CLAUDE.md:155`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:44`

### 0. Retorno aos três bloqueios do ver_c16

- **(a) Desempacotamento de `executable` — curado no coletor de valores.** O exemplo anterior agora produz `4: comando nao resolvido`. A coleta registra o `Store` dentro da tupla, e a resolução rejeita o nome com mais de um vínculo. O teste cruza as cinco APIs com `executable` posicional, nomeado e `argv`. O coletor de apelidos de lançadores ainda tem a brecha do item 1. `app/core/tests/test_selo_smoke_processo.py:192`, `app/core/tests/test_selo_smoke_processo.py:266`, `app/core/tests/test_selo_smoke_processo.py:1014`
- **(b) Cancelamento durante a saída e `Timer(None)` literal — curados nos pontos relatados.** A limpeza agora fica depois do `with Popen`. Com filho de `0,45 s`, prazo de `0,06 s` e entrada inválida, a sonda devolveu `UnicodeEncodeError` em `0,078 s`. O selo acusou tanto `Timer(None, ...)` quanto `cancel()` após `communicate()` dentro do `with`. O prazo ainda tem as brechas do item 2. `app/core/tests/smoke_processo.py:17`, `app/core/tests/smoke_processo.py:28`, `app/core/tests/smoke_processo.py:31`, `app/core/tests/test_selo_smoke_processo.py:572`, `app/core/tests/test_selo_smoke_processo.py:614`
- **(c) As cinco guardas ganharam mutantes que morrem por asserção.** Reexecutei `MUT_SELO_IGNORA_ARIDADE_DE_ARGS`, `MUT_SELO_IGNORA_EXECUTABLE_DIRETO`, `MUT_SELO_ACEITA_TIMEOUT_NA_ESPERA`, `MUT_SELO_IGNORA_ORIGEM_DE_SUPPRESS` e `MUT_SELO_IGNORA_ORIGEM_DE_EVENT`. Produziram, respectivamente, 5, 5, 2, 1 e 1 falhas, com zero erros em cada execução. Os cinco têm `rc=1` no anexo. `app/core/tests/smoke_feriado_chromium_mutantes.py:173`, `app/core/tests/smoke_feriado_chromium_mutantes.py:222`, `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c17/rc.txt:6`, `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c17/rc.txt:11`

### 1. Bloqueio — o censo perde o lançador e pode ler um `argv` antigo

O censo devolveu `[]` para este smoke em memória. O desempacotamento perde a origem de `lancar` antes da etapa que examina chamadas. Com isso, escapam o `Popen`, a espera implícita do `with` e o `wait(timeout=0.01)`. `threading.Timer` está fora do conjunto de lançadores e só tem a origem conferida dentro de uma porta reconhecida. A sonda executou o AST. Execução do Chromium [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:17`, `app/core/tests/test_selo_smoke_processo.py:117`, `app/core/tests/test_selo_smoke_processo.py:611`, `app/core/tests/test_selo_smoke_processo.py:667`

```python
from subprocess import Popen as abrir
from threading import Timer as Relogio

(lancar,) = (abrir,)
with lancar(['chromium', '--version']) as p:
    alarme = Relogio(None, p.terminate)
    alarme.start()
    p.wait(timeout=0.01)
```

Uma chamada direta também escapou. Com `argv = ['grep']`, seguido de `argv[0] = 'chromium'` e `subprocess.Popen(argv)`, o censo devolveu `[]`. A escrita por índice preserva o vínculo do nome, e o classificador lê o primeiro elemento da lista original. `app/core/tests/test_selo_smoke_processo.py:202`, `app/core/tests/test_selo_smoke_processo.py:266`, `app/core/tests/test_selo_smoke_processo.py:330`

### 2. Bloqueio — há caminhos em que a saída de `Popen` fica sem prazo efetivo

- **Exceção antes de o alarme partir.** No helper intacto, injetei uma falha na partida da thread com `limite_s=0.06` e um filho que dormia `0,45 s`. O `with Popen` esperou o filho e a chamada terminou em `0,489 s`. O `join()` encobriu a falha injetada com `RuntimeError: cannot join thread before it is started`. `app/core/tests/smoke_processo.py:17`, `app/core/tests/smoke_processo.py:28`, `app/core/tests/smoke_processo.py:31`
- **Intervalo `None` recebido pela porta.** O selo aceita o chamador com `limite_s=None`. O helper encaminha o valor ao `Timer`. Com o mesmo filho, a sonda retornou código `0` em `0,540 s`. A guarda confere o vínculo do parâmetro no corpo da porta. `app/core/tests/test_selo_smoke_processo.py:614`, `app/core/tests/test_selo_smoke_processo.py:670`, `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_processo.py:28`
- **Callback aprovado com `Event` ainda indisponível.** Mover apenas `expirou = Event()` para depois do `with` e da limpeza, antes de `if expirou.is_set()`, retornou `[]` no censo. A resolução aceita a origem do `Event` sem verificar a ordem da atribuição. Na sonda com entrada inválida e prazo de `0,06 s`, o callback lançou `NameError` antes de `killpg` e a espera implícita durou `0,481 s`. `app/core/tests/test_selo_smoke_processo.py:266`, `app/core/tests/test_selo_smoke_processo.py:509`, `app/core/tests/test_selo_smoke_processo.py:524`, `app/core/tests/smoke_processo.py:15`, `app/core/tests/smoke_processo.py:22`

### 3. Bloqueio — o catálogo mata os mutantes, mas deixa uma guarda sem prova isolada

O anexo registra `INTACTO rc=0` e 39 mutantes com `rc=1`, sem `rc=2`. Na cópia, o recorte intacto passou 39 testes, com 3.683 arquivos e zero acusações no censo. Reexecutei 37 mutantes, todos com falha de asserção e zero erros. A reexecução local dos dois mutantes do driver Node fica [nao verificado]. `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c17/rc.txt:1`, `app/core/tests/test_selo_smoke_processo.py:1274`, `app/core/tests/smoke_feriado_chromium_mutantes.py:433`, `app/core/tests/smoke_feriado_chromium_mutantes.py:448`

- **Sobreposição confirmada.** `MUT_SELO_CANCEL_ANTES_DA_ESPERA` aprova toda a sequência depois de `start()`. No cruzamento, deixou passar cancelamento antes e depois de `communicate()`, timeout finito e `input=alarme.cancel()`. Assim, também remove as guardas exercitadas por `MUT_SELO_IGNORA_ESPERA_IMPLICITA` e `MUT_SELO_ACEITA_TIMEOUT_NA_ESPERA`. O cancelamento anterior é um caso próprio. `MUT_SELO_SEM_START` agora ficou isolado da partida de outro alarme e das guardas da espera na mesma sonda. `app/core/tests/smoke_feriado_chromium_mutantes.py:103`, `app/core/tests/smoke_feriado_chromium_mutantes.py:161`, `app/core/tests/smoke_feriado_chromium_mutantes.py:222`, `app/core/tests/smoke_feriado_chromium_mutantes.py:255`
- **Guarda sem mutante isolado.** O selo rejeita `def encerra_grupo(obrigatorio):` porque o `Timer` chama o callback sem argumentos. Removi em memória apenas a guarda que exige zero parâmetros. A porta alterada passou calada e os 37 testes do selo permaneceram verdes. `app/core/tests/test_selo_smoke_processo.py:594`, `app/core/tests/smoke_feriado_chromium_mutantes.py:337`

| Regra ou comportamento | Mutantes do catálogo |
|---|---|
| Identificação da API e da origem do lançador | `MUT_SELO_SEM_REFERENCIAS`, `MUT_SELO_SEM_PEXPECT_PTY`, `MUT_SELO_SEM_GETATTR_DINAMICO`, `MUT_SELO_SEM_REEXPORTACOES`. `app/core/tests/smoke_feriado_chromium_mutantes.py:337` |
| Alcance do censo e asserção sobre o lançamento encontrado | `MUT_SELO_SEM_CENSO_AMPLO`, `MUT_LANCAMENTO_FORA`. `app/core/tests/smoke_feriado_chromium_mutantes.py:281`, `app/core/tests/smoke_feriado_chromium_mutantes.py:350` |
| Classe do comando, resolução por nome, valor indeterminado e cadeias de shell | `MUT_SELO_SEM_FILTRO_DE_COMANDO`, `MUT_SELO_SEM_VARIAVEL_NOMEADA`, `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO`, `MUT_SELO_SHELL_SO_PRIMEIRA_PALAVRA`. `app/core/tests/smoke_feriado_chromium_mutantes.py:351`, `app/core/tests/smoke_feriado_chromium_mutantes.py:425` |
| Assinatura e vínculos do executável | `MUT_SELO_EXECUTABLE_POSICIONAL`, `MUT_SELO_IGNORA_ARIDADE_DE_ARGS`, `MUT_SELO_IGNORA_EXECUTABLE_DIRETO`, `MUT_SELO_KWARGS_EXECUTABLE`, `MUT_SELO_IGNORA_OUTROS_VINCULOS`, `MUT_SELO_ACEITA_ATRIBUICAO_NAO_SIMPLES`, `MUT_SELO_ACEITA_VALOR_NAO_LITERAL`. `app/core/tests/smoke_feriado_chromium_mutantes.py:388`, `app/core/tests/smoke_feriado_chromium_mutantes.py:429` |
| Declaração da porta, origem do `Popen`, vínculo do processo e sessão própria | `MUT_SELO_PORTA_POR_NOME`, `MUT_SELO_SEM_ORIGEM_POPEN`, `MUT_SELO_SEM_VINCULO_PROCESSO`, `MUT_SELO_SEM_SESSAO_PROPRIA`. `app/core/tests/smoke_feriado_chromium_mutantes.py:364`, `app/core/tests/smoke_feriado_chromium_mutantes.py:374` |
| Sinal, PID, origens e caminho até o encerramento do grupo | `MUT_SELO_SEM_SIGKILL`, `MUT_SELO_SEM_ORIGEM_KILLPG`, `MUT_SELO_SEM_PID_DO_LANCADO`, `MUT_SELO_IGNORA_ORIGEM_DE_SUPPRESS`, `MUT_SELO_IGNORA_ORIGEM_DE_EVENT`, `MUT_SELO_KILL_INALCANCAVEL`. `app/core/tests/smoke_feriado_chromium_mutantes.py:365`, `app/core/tests/smoke_feriado_chromium_mutantes.py:377`, `app/core/tests/smoke_feriado_chromium_mutantes.py:410` |
| Origem, callback, intervalo e partida do alarme | `MUT_SELO_SEM_ORIGEM_TIMER`, `MUT_SELO_SEM_VINCULO_TIMER`, `MUT_SELO_ACEITA_TIMER_SEM_PARAMETRO_DE_PRAZO`, `MUT_SELO_SEM_START`, `MUT_SELO_START_DE_OUTRO`. `app/core/tests/smoke_feriado_chromium_mutantes.py:366`, `app/core/tests/smoke_feriado_chromium_mutantes.py:378`, `app/core/tests/smoke_feriado_chromium_mutantes.py:387`, `app/core/tests/smoke_feriado_chromium_mutantes.py:416` |
| Timeout explícito e alarme durante as esperas | `MUT_SELO_ACEITA_TIMEOUT_NA_ESPERA`, `MUT_SELO_CANCEL_ANTES_DA_ESPERA`, `MUT_SELO_IGNORA_ESPERA_IMPLICITA`. `app/core/tests/smoke_feriado_chromium_mutantes.py:407`, `app/core/tests/smoke_feriado_chromium_mutantes.py:419` |
| Execução do helper e do driver | `MUT_CANCELA_ANTES_DA_SAIDA` testa a espera excepcional, `MUT_SEM_KILLPG` testa o neto que mantém o pipe aberto, `MUT_SEM_ERRORTEXT` testa o veredito de erro de navegação e `MUT_LE_FETCH_APOS_FIM` testa o descarte da resposta tardia. `app/core/tests/smoke_feriado_chromium_mutantes.py:434` |

### 4. Produto

**A ausência de mudança de comportamento fora de `tests/` frente a `995bbfbbe04af822494de34a9676bb626ddb1d2b` fica [nao verificado].** A base e os metadados Git ficaram indisponíveis na cópia. O relato aponta três alterações anteriores no diff longo, nos argumentos do encerramento de competência, na montagem da execução Docker do vigia e nas opções de saída do integrador. O código atual confirma os pontos de execução. O efeito frente à base fica [nao verificado]. `bin/codex_pergunta.sh:775`, `logs/SMOKE-CHROMIUM-ENCERRA-0/c17/r_app.md:34`, `app/chamados/services/competencia_trancada.py:319`, `app/core/esteira_vigia.py:751`, `app/core/integrador_lote.py:243`

O leitor fora dos testes usa os fontes de smoke para calcular `smoke=` e `portas_sem_smoke`. O relato mede delta zero nesse atributo para 386 rotas literais candidatas, com 81 marcações de cada lado. O resultado do comando completo e a reprodução da comparação ficam [nao verificado]. `logs/SMOKE-CHROMIUM-ENCERRA-0/c17/r_app.md:33`, `app/core/portas_da_tela.py:74`, `app/core/portas_da_tela.py:124`, `app/core/portas_da_tela.py:166`, `app/core/management/commands/censo_portas.py:15`

### 5. LEI-AKITA e opus final

A linha literal `LEI-AKITA` do commit, seu `padrao=` e a correspondência do rótulo com o diff ficam [nao verificado]. O código visível realiza **Architecture Conformance Test**, o **selo** do glossário. O teste usa AST para exigir a porta de lançamento, e a porta vincula o prazo ao encerramento do grupo de processos. Os contraexemplos acima mostram onde essa garantia falha. `CLAUDE.md:57`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:631`, `app/core/tests/test_selo_smoke_processo.py:1274`, `app/core/tests/smoke_processo.py:18`

Para a classificação **MÃO ÚNICA** informada, o classificador confirma a regra pelo segmento `ponto/`, e o rito exige **opus final depois da suíte inteira verde**. O conjunto exato de caminhos do diff, a inteira desta árvore e a triagem em `c17/q.md` ficam [nao verificado]. `bin/mao_unica.py:23`, `bin/mao_unica.py:199`, `bin/mao_unica.py:230`, `.claude/skills/cura-e-selos/SKILL.md:44`

## 04/12 15:18 · sessao 47104105c63e · GRADE-FONTE-EM-DADOS · construtor · origem=Code

C5 aplicada na cópia. A conferência da Grade saiu com **469 obras lidas, 0 recusas e Markdown idêntico byte a byte à projeção**. Passaram **31 testes de Placar**, incluindo os 29 anteriores, e **3 de Inventário**. A publicação pelo relato foi exercitada com escrita e Git simulados. [app/r.md:27](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:27) [nao verificado]

- **Linha física.** O leitor usa a posição entregue pelo decodificador na mesma leitura. Os REDs cobrem TAB, CRLF, U+2028 literal, objetos na mesma linha e chave escapada. O mutante que voltou ao ordinal devolveu `registro 2`. O que contou com `splitlines()` trocou L4 por L5. [bin/placar_grade.py:169](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:169) · [app/r.md:18](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:18)
- **Metadados.** Títulos, citações e itens passaram a ter tipos explícitos. O leitor valida o texto inteiro por uma regra fechada. `--cabecalho`, `--conferir` e `--placar` devolveram rc 1 para a linha `|` isolada seguida de três células e para a cerca `~~~` aberta. O mutante que devolveu a prosa crua aceitou ambos e derrubou os REDs de largura e LF/CR. Retirar a validação da perspectiva também fez o RED de LF falhar. [bin/placar_grade.py:153](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:153) · [app/r.md:20](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:20)

O diretório Git da worktree fica fora das raízes graváveis. A mensagem com `LEI-AKITA` está em [app/msg_c5.txt:3](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c5.txt:3). Commit, publicação real e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

## 04/12 15:16 · sessao 0916c6ddcd80 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta_c5 ficou na cópia. O apply consulta a guarda existente antes de registrar a âncora `data_hora`, antes de despachar o dia relido sob trava e antes de iniciar um plantio cuja cascata pode alcançar outra disputa guardada. Nesse último caso, a recusa é integral: o S128 seleciona o que fecha depois da transição. [Despacho do plantio](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/management/commands/backfill_fio_morto_e4b.py:140) · [Releitura sob trava](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/management/commands/backfill_fio_morto_e4b.py:507) [nao verificado]

As três regressões falharam por asserção na porta_c4. Isoladamente, os mutantes que retiram a leitura do instante, reduzem a janela ao dia civil, pulam a competência relida ou omitem a carga da cascata fizeram as respectivas escritas serem chamadas. Retirar só o rollback manteve a recusa publicada, mas deixou as decisões `[30, 32]` gravadas onde só `[32]` podia persistir. Os seis mutantes herdados também falharam por asserção. [Tabela dos mutantes](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:17) [nao verificado]

Passaram **9 testes da porta e 98 do recorte em memória**. O selo corrigido compilou a partir dos bytes e importou pela via padrão. Os dois métodos F5 passaram com `unittest.TestCase` no lugar de `SimpleTestCase`. A catraca manteve **E3 138/138** e a falha herdada **C7 65/66**. Suíte Django integral, PostgreSQL e produção [nao verificado]. [Resultados e comandos](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:31) · [Importação do selo](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:9) [nao verificado]

O commit ficou pendente porque o índice e os refs da worktree ficam na árvore viva, fora das raízes graváveis. O `r.md` contém o corpo com `OBRA` e `LEI-AKITA` para a conferência do Code e do opus. [Corpo do commit](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:47) [nao verificado]

## 04/12 15:14 · sessao ec04783ce5e8 · OS6-BOTAO-DO-DIA · construtor · origem=Code

**OS6 c3 entregue na cópia.** O legado sem verbo por data é contado e exibe **retrato sem verbo por data**, sem botão inferido. O cartão da Central exige `_is_gestor` e `pode_agir_chamado`. Se o alvo gravado sumiu, a gaveta consulta o C19 e aceita um alvo disponível com o mesmo verbo. [Gaveta](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/folha/retrato_folha.py:1071) · [Alvo e autorização](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/folha/portas_retencao.py:165)

A sonda fixa o universo pelo gravado antes de chamar a gaveta. Dias omitidos entram em `fora_do_leitor`. Quando faltam acesso e destino, `sem_portao` é o estado principal e as duas faltas somam em colunas próprias. **O que destrava** voltou a exibir **Validar no fio ou Calendário do dia** no caso coberto. [Sonda](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/folha/management/commands/sondar_botoes_do_retrato.py:33) · [Texto da gaveta](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/folha/retrato_folha.py:1203)

**RED-CERTO local.** Na c2, os 15 testes novos e a expectativa corrigida do legado produziram 26 falhas de asserção e zero erros. Na c3, passaram os 29 testes OS6, incluindo os quatro do aval, e o recorte ampliado de 210 testes. Os 23 mutantes isolados falharam por asserção. Entre eles estão atribuir o verbo agregado às datas, restaurar o modal genérico, omitir a permissão do chamado, aceitar republicação com verbo diferente e montar o universo depois da gaveta. A tabela completa e a linha `LEI-AKITA` estão no relato. [r.md](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:12) [nao verificado]

O commit ficou pendente pela vedação da volta e pela proteção do índice. Suíte Django completa, navegador real, relavratura e placar de produção **[nao verificado]**. [Limites da verificação](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:16) · [Linha para o commit](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:46) [nao verificado]

## 04/12 15:12 · sessao 4cff315f158b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fazer a apuração mensal respeitar a reivindicação das atas, o dia do turno e o universo apurável | onde: app/ponto/motor_calculo_v2.py:715  
leis lidas: LEI-AKITA `CLAUDE.md:8,39,57`; célula soberana L-020, vigência L-021/E1, universo apurável L-025, isenção L-033, teto L-073, L-084, L-085, L-087, L-123 e L-126 `app/docs/LEIS.md:71,72,76,81,100,116,117,119,144,147` · `app/escala/alimentacao.py:273`

### Bloqueios

1. **Duas atas podem pagar a mesma madrugada.** A ata de 24/10 fecha `22h–06h` com pausa `01h–02h`. A de 25/10 reivindica novamente `02h–06h`. Pela L-085 e pela reivindicação única das batidas, o esperado são **420 min em 24/10**. O pareador descarta a segunda reivindicação, mas a leitura direta reinsere o segundo período. Em memória, `calcular_mes` somou **660 min**, ante **720 na f16**. Reproduzi a sobreposição também com a mesma geradora vigente nas duas células. `app/docs/LEIS.md:117` · `app/ponto/turnos.py:1773,1787` · `app/ponto/motor_calculo_v2.py:638,711,715,2658`
2. **O fechamento ainda pode atribuir duas jornadas a um dia.** Com duas atas distintas, `24/10 22h–25/10 06h` e `25/10 08h–16h`, a L-085 dá **480 min em cada dia**. O cálculo mensal manteve os dois períodos, mas atribuiu **960 min a 24/10**, tanto na f16 quanto na f17. `_turnos_do_juiz` chama o pareador sem o mapa da ata, e a etapa mensal ainda pode herdar o dia anterior pelo vão de até seis horas. É um caminho paralelo no leitor de dinheiro, embora o selo f14 do pareador passe. `app/docs/LEIS.md:117` · `app/ponto/turnos.py:1515,1533` · `app/ponto/motor_calculo_v2.py:959,2546,2603,2660` · `app/ponto/services/fechamento.py:344`
3. **Uma retratada pode fornecer o instante usado para descontar a pausa.** Com ida apurável às `01:00:10`, volta apurável às `02:00:50` e retratada às `02:00:01`, o controle deu **419 min 20 s**. Com a lista crua, o motor escolheu `02:00:01` e deu **420 min 9 s**. O mapa exclui a retratada da contagem por minuto, mas a busca do instante real pega a primeira marca daquele minuto. Isso viola L-025 e L-087 na entrada crua. O fechamento normal carrega `batidas_apuraveis`; incidência em produção **[nao verificado]**. `app/docs/LEIS.md:76,119` · `app/ponto/turnos.py:1592,2901` · `app/ponto/motor_calculo_v2.py:623,696,740` · `app/ponto/services/fechamento.py:737`

### REDs, mutantes e controles

| Caso pela regra | Resultado em memória |
|---|---|
| Intermitente vigente, `S/E` e `E/S` gravados | f17 deu **420 min**, pausa `01h–02h` e quatro PKs em 24/10 nos dois casos. A f16 caiu na asserção de período único pela sobra `02h–06h`. `app/ponto/tests/test_premarcacao_sem_marcos.py:218,234` |
| Uma e três pausas com segundos | f17 deu **420 e 360 min**, com as janelas exatas. A f16 deu **480** nos dois casos. O caso de três pausas usa oito posições sintéticas. `app/ponto/tests/test_premarcacao_sem_marcos.py:253` · `app/escala/utils.py:1401` |
| Pausa de 181 min | f17 deu **299 min e quatro PKs em 24/10**. A f16 caiu pela sobra `04h01–06h`. `app/ponto/tests/test_premarcacao_sem_marcos.py:273` |
| Geradora encerrada em 23/10 ou futura em 26/10 | f17 preservou os **420 min** do controle nos dois casos. A f16 acrescentou `02h–06h`. Quando a geradora terminava no próprio dia 25, a ata passou a valer e as bordas separaram **180 + 240**, mesmo com outro vínculo vigente. `app/ponto/tests/test_premarcacao_sem_marcos.py:284` · `app/escala/alimentacao.py:283` |

- **Sete falhas de asserção na f16, zero erros.** Mutantes isolados do construtor: retirar `Xi` deu **3** falhas por período extra; apagar `inicio/fim` deu **5** por perda do desconto; vetar só na publicação deu **2** pela reaplicação da ata sem vigência. Nos meus mutantes, usar o tipo gravado derrubou só a inversão, datar pela saída deslocou três casos para 25/10, ignorar a vigência derrubou os dois casos inválidos e excluir o último dia derrubou o controle do fim inclusivo. Incluir retratadas no censo apagou o mapa de quatro papéis. `app/ponto/tests/test_premarcacao_sem_marcos.py:218,227,234,253,273,284` · `app/ponto/turnos.py:318,1592,1629` · `app/ponto/juiz_batida.py:174,301,362` · `app/escala/alimentacao.py:286`
- **48/48 no recorte da f17**, com dublês de Django e ORM. O pareador preservou **480+480** do f14, carimbou a volta em **26h00** e recusou em **26h01**, inclusive com os controles de eco e marca de intervalo. Só a ida ou só a volta lavrada como borda preservou **180+240**. Retirar cada veto isoladamente fez a respectiva ponta cair em **420 no primeiro dia**. A pausa `23h30–00h30` deu **420 min e quatro PKs em 24/10**. `app/ponto/tests/test_premarcacao_sem_marcos.py:112,119,126,144,180` · `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:85` · `app/ponto/tests/test_flip_auto_relogio.py:22` · `app/ponto/turnos.py:1310` · `app/ponto/juiz_batida.py:231,296`
- **A chave é `(colaborador, data)`.** Dois vínculos do mesmo colaborador preservaram os 420 min, com ou sem geradora na célula. Duas células persistidas para a mesma chave esbarram na unicidade do modelo. A carga normal excluiu a ata de outro colaborador e o juiz recusou uma FK geradora de outro titular. Com uma célula estrangeira **sem geradora** injetada diretamente no mapa fornecido pelo chamador, a publicação aceitou os papéis. Alcance dessa entrada fora da sonda **[nao verificado]**. `app/escala/models.py:1846` · `app/escala/alimentacao.py:73,273` · `app/ponto/juiz_batida.py:183` · `app/ponto/turnos.py:1565,1611` · `app/ponto/motor_calculo_v2.py:525`

### Leitores, custo e escopo

- **C2.** Reproduzi **480 → 420** e a exclusão da geradora futura da média. A pausa vem da L-087 e da célula soberana. A exclusão vem da vigência E1. O líquido e a média são aritmética da própria C2 sobre a resposta em `HH:MM`. Com a pausa `01:00:10–02:00:50`, essa leitura deu **420 min** e o motor, que buscou as batidas, deu **419 min 20 s**. `app/escala/services/cadastro_realidade.py:295,300,303,312` · `app/ponto/juiz_batida.py:326` · `app/ponto/motor_calculo_v2.py:740`
- **Folha e vigia.** Reproduzi a perda da isenção com geradora futura e a manutenção com a vigente. E1 recusa a ata fora da vigência, portanto falta a prova das duas bordas exigida pela L-033. O vigia lê a mesma isenção e agrega seus resultados. `app/docs/LEIS.md:81` · `app/escala/alimentacao.py:276` · `app/folha/export.py:1274,1297,1371` · `app/folha/services/vigia_pausa.py:61,157`
- **Custo.** Com descritor e ORM dublados, um lote de dois colaboradores fez **uma carga** de histórico e **zero acessos frios** à FK. Três chamadas do motor sobre as mesmas células fizeram **três cargas** de histórico e zero acessos frios. Logo, o caminho por frota ainda tem carga por colaborador/fatia, já presente no pai. Três células frias com a mesma FK fizeram **três acessos** na leitura direta. C2, folha e vigia percorrem células sem carregar essa relação em lote. SQL real, latência e efeito financeiro em produção **[nao verificado]**. `app/ponto/turnos.py:1536,1568` · `app/ponto/juiz_batida.py:177,182` · `app/ponto/motor_calculo_v2.py:527,643` · `app/escala/services/cadastro_realidade.py:295` · `app/folha/export.py:1392` · `app/folha/services/vigia_pausa.py:156`
- **Catraca e LEI-AKITA.** Pai e f17 deram **35/35**, **9 pareadores, 77 derivações e 74 B1**, com **2953** e **3089**. Medidor, catraca, motor e os **331 arquivos de `app/escala/`** são idênticos byte a byte ao pai. Zero `try/except` novos. O corpo literal traz `padrao=juiz unico`, e o delta realiza o padrão na decisão posicional e na vigência da geradora. `vinculo_do_dia` decide a vigência e `_papel_da_ata` segue como o único leitor do mapa no pareador. A decisão de aceitar a mesma ata ainda diverge entre os caminhos do motor, como mostram os bloqueios. Suíte Django integral **[nao verificado]**. `0c40b1972:corpo:6` · `app/docs/GLOSSARIO.md:12` · `app/core/tests/test_medida_turno_do_par.py:114,342,553,569` · `app/ponto/turnos.py:866,1613,2953,3089` · `app/ponto/juiz_batida.py:185,296` · `app/ponto/motor_calculo_v2.py:643,959`

## 04/12 15:05 · sessao 25ad2f39b014 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: preservar L<n> em todo JSON de edição aceito e fechar a guarda dos metadados livres | onde: bin/placar_grade.py:150
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9 e selo de conduta (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:57`), cláusula pétrea (`CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3495`), projeção reconstruível (`app/docs/PLANO-PADROES.md:57`).

### 1. Casos da base e `L<n>` — cura parcial

- **Portões e BO cobertos na origem.** A mesma regra valida o portão com BO medido ou `?`. Além das três combinações da base, testei em complementos `talvez` com BO **0 medido** e fonte válida, que recebeu rc 1 por `portao`, e `arquivo congelado pasta/extra.py` e `colisao com O-99` com BO `?`, que passaram. Os três mutantes isolados inverteram somente o caso correspondente do selo. `0a1b59ab1:bin/tests/test_placar_grade.sh:97`, `0a1b59ab1:bin/tests/test_placar_grade.sh:150`, `bin/placar_grade.py:69`, `bin/placar_grade.py:102`, `bin/tests/test_grade_fonte_em_dados.py:499`, `bin/tests/test_grade_fonte_em_dados.py:505`
- **U+2028 corrigido no avanço das linhas.** Repor `splitlines()` em memória manteve o rc 1 e a recusa por `grade`, mas trocou `L4` por `L5`. O RED caiu no número da linha. Com dois U+2028 literais na obra anterior, a c4 ainda apontou `L4`. Ao trocar apenas a indentação de `"registros"` por uma tabulação, com cada objeto ainda na própria linha, a c4 devolveu `registro 2` para o mesmo erro físico em L4. A busca inicial aceita apenas espaços e cai no diagnóstico ordinal. `app/docs/GRADE-MESTRA.json:1175`, `bin/placar_grade.py:178`, `bin/placar_grade.py:192`, `bin/placar_grade.py:229`, `bin/tests/test_grade_fonte_em_dados.py:513`
- Reexecutei também os mutantes restantes do selo da c3. Pular cada uma das três tabelas estruturadas aceitou o pipe indevido naquela tabela. Trocar rc 1 por 2 falhou na asserção do rc. Aplicar `rstrip()` aceitou a linha em branco extra em `--conferir` e `--placar`. `bin/placar_grade.py:241`, `bin/placar_grade.py:418`, `bin/placar_grade.py:446`, `bin/tests/test_grade_fonte_em_dados.py:319`, `bin/tests/test_grade_fonte_em_dados.py:338`, `bin/tests/test_grade_fonte_em_dados.py:437`

### 2. Publicação do RELATO — curada na origem

- O placar confere o par copiado para o diretório privado. O raspador recebe o mesmo Markdown e o placar gerado. Uma origem pulada deixa a respectiva saída ausente no diretório novo. A falha ao copiar essa saída encerra o ciclo antes do Git. `--origem` fornece o caminho para consultar o `HEAD` do recibo. `bin/relato.sh:112`, `bin/relato.sh:127`, `bin/relato.sh:192`, `bin/relato.sh:203`, `bin/raspar_publico.py:23`, `bin/placar_grade.py:434`, `bin/placar_grade.py:449`
- Além dos casos do construtor, simulei erro de leitura na cópia do **JSON**, sumiço do **PLACAR** entre `-f` e a raspagem, e falha no `git add` do **inventário**. A c4 retornou rc 1 sem `push` nem `publicado` nos três. Retirei uma guarda por vez. Cada mutante chegou ao `push`, imprimiu `publicado` e saiu 0. O mesmo ocorreu ao retirar a propagação do rc 1 da conferência no Bash. `bin/relato.sh:122`, `bin/relato.sh:127`, `bin/relato.sh:192`, `bin/relato.sh:203`, `bin/relato.sh:231`, `bin/tests/test_grade_fonte_em_dados.py:178`, `bin/tests/test_grade_fonte_em_dados.py:392`
- Reproduzi os REDs individuais do `add` principal, dos mapas, do CODEX-ESTADO e do `commit`. Sem a guarda, o primeiro caiu em `nada mudou` com rc 0. Os outros alcançaram o `push` com rc 0. A garantia medida é sobre a publicação pelo Git. O script pode já ter alterado o diretório local de publicação quando um `add` ou o `commit` falha. `bin/relato.sh:203`, `bin/relato.sh:224`, `bin/relato.sh:233`, `bin/relato.sh:240`, `bin/tests/test_grade_fonte_em_dados.py:399`, `bin/tests/test_grade_fonte_em_dados.py:410`

### 3. Markdown em metadados livres — ainda contorna a guarda

- Em `rodape`, injetei `["| A | B |", "|---|---|", "| a | b | c |"]`. Os três modos deram rc 1 com **“3 colunas, esperadas 2”**, mesmo com o Markdown correspondente já em memória. Remover só a comparação de largura deu `0/0/0`. Reproduzi também os REDs da c4 para largura em citação, LF/CR na prosa e LF em perspectiva. `bin/placar_grade.py:150`, `bin/placar_grade.py:172`, `bin/tests/test_grade_fonte_em_dados.py:452`, `bin/tests/test_grade_fonte_em_dados.py:464`, `bin/tests/test_grade_fonte_em_dados.py:473`
- **A c4 intacta também dá `0/0/0`** se eu inserir uma linha literal `|` entre o divisor e a linha de três células. `_celulas_markdown` devolve lista vazia para essa linha, a guarda zera a largura e a projeção conserva a linha de três células. Uma cerca `~~~` sem fechamento em `abertura` também passou nos três modos. A heurística reconhece alguns formatos da prosa, e a comparação byte a byte aceita a projeção que ela deixou passar. O aval proíbe heurística de tabela em Markdown. `bin/placar_grade.py:140`, `bin/placar_grade.py:167`, `bin/placar_grade.py:358`, `bin/placar_grade.py:390`, `bin/placar_grade.py:418`, `app/docs/PROMPTS.md:3495`

### 4. Selo da lista fechada — intacto na c4

- Comparei as cópias nomeadas com `git diff --no-index` e executei o `JUIZ-FECHADA` do wrapper sobre os caminhos do diff. De `1c40d4f48` a `03e16443a`, os três caminhos do anexo mudaram, **zero** foram classificados como fechados e `bin/tests/test_placar_grade.sh` manteve bytes e modo. De `0a1b59ab1` a `03e16443a`, o juiz marcou **um** caminho fechado, esse selo, porque o texto da base nomeava `raspar_publico.py`. `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`, `0a1b59ab1:bin/tests/test_placar_grade.sh:22`, `bin/tests/test_placar_grade.sh:8`
- No RED em memória, retirei a menção ao raspador de uma versão simulada do selo. O juiz real continuou marcando o caminho pelo texto da base. Mudar o juiz para ler apenas a versão nova fez a marcação sumir. O wrapper aplica essa decisão no fim da volta, e o disjuntor carrega o mesmo juiz. O carimbo do Opus final segue exigido para o diff acumulado. Autoria e carimbo [nao verificado]. `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:332`, `bin/codex_pergunta.sh:1022`, `bin/disjuntor.py:3062`, `CLAUDE.md:248`

### Leitores e conferência da cópia

- **Cabeçalho, conferência e placar** passam por `ler`. **Inventário** também usa `ler` e converte a recusa em rc 75. Na sonda de `rodape`, a tabela recusada reteve a rodada do inventário. Com a linha `|`, o inventário retornou 0 e gerou a rodada nova. O **RELATO** roda o placar antes do inventário. Se o placar recusa, o ciclo sai antes da raspagem geral. O timer chama o serviço que executa `relato.sh`. `bin/placar_grade.py:404`, `bin/placar_grade.py:424`, `bin/placar_grade.py:442`, `bin/gerar_inventario.py:325`, `bin/gerar_inventario.py:550`, `bin/relato.sh:127`, `bin/relato.sh:132`, `bin/hasner-relato.timer:6`, `bin/hasner-relato.service:15`
- Passaram **29 testes de Placar**, **3 de Inventário** e `--conferir`, com **469 obras, zero recusas e Markdown igual byte a byte**. Comparei com a base em ordem e por balde e estado. As 119 diferenças literais em `fonte` eram o sufixo de quantidade de complementos que a projeção recompõe. Os **487 + 67 complementos** e as **141 obsoletas** preservaram ordem e células. `resolve` ficou em **14/469** e o BO em **6 medidas de 308 linhas com a coluna**. `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_inventario_gerador.sh:4`, `0a1b59ab1:bin/placar_grade.py:69`, `bin/placar_grade.py:259`, `bin/placar_grade.py:334`, `bin/placar_grade.py:381`, `app/docs/GRADE-MESTRA.md:23`
- As sondas executaram as mutações em memória, com as operações de escrita e Git do RELATO simuladas. Suíte inteira, metadados dos commits, linha de fechamento publicada no RELATO, execução instalada e efeito em produção [nao verificado]. `bin/tests/test_grade_fonte_em_dados.py:92`, `bin/tests/test_grade_fonte_em_dados.py:178`, `app/docs/PROMPTS.md:3495`

## 04/12 15:01 · sessao 10b3a840ee6f · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: barrar a competência efetiva antes do ato e corrigir a codificação do selo de vitalidade | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:150,461 e app/chamados/tests/test_contract_leitores_vitalidade.py:1,156  
leis lidas: LEI-AKITA (`CLAUDE.md:8–32,57–65`), L-126 e L-113 × DINHEIRO 2 (`app/docs/LEIS.md:147,155–156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:37–51,1688–1700`), FOLGA-ALCANCA-O-DIA e ESPELHO-VERDADE (`app/docs/CORTES.md:660,662`), QUATRO-0412-1310 item 2 e RED-CERTO (`app/docs/PROMPTS.md:3494`, `.claude/skills/cura-e-selos/SKILL.md:15–19`).

### Origem e guarda de setembro

O bloqueio de K6 foi curado na origem para o apply. `CargaDaTarefa._ler_vida` deixa de consultar K6 quando recebe `pela_guarda=True`. O censo explícito, o planejamento e a releitura do ato usam essa mesma carga. A exposição continua passando por `_pela_decisao`, sem predicado de passivo no vigia. A irmã datada de 25/08, no corte 21, também ficou barrada no despacho, inclusive quando pendente de validação. O despacho consulta a guarda existente sobre o inventário compartilhado com o plantio e o S144. (`app/chamados/services/tarefa_do_dia.py:283–298,665–670`, `app/chamados/services/vigia_fio.py:637–646`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–103,140–159,190–195,397,467`, `app/chamados/services/materializacao.py:2249–2262,2374–2386`, `app/chamados/tests/test_e4_backfill_porta_c3.py:256–270,322–339`)

**Bloqueio 1. Setembro guardado ainda chega a portas de escrita.** O pedido direto, o censo explícito e o complemento consultam a guarda antes de selecionar. A reabertura explícita do credor confere a pergunta de origem e as irmãs da carga. As rotas abaixo excedem essa cobertura. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:215–242,345–358`, `app/chamados/services/vigia_fio.py:575–590`, `app/chamados/services/disputa_emissao.py:1958–1998`)

- **Irmã `data_hora`.** Em memória, uma semente de novembro levou uma âncora validada da mesma disputa até `registrar_batida`, interceptada com `25/08/2026 08:00`, competência 09 no corte 21. A âncora nasce como conversa e o despacho a pula porque ela não tem dia de turno. O ramo de plantio tira o instante da resposta. A guarda consultou apenas novembro no ensaio. (`app/chamados/services/disputa_emissao.py:1383–1392`, `app/chamados/juizes.py:339–343`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:148–159,190–195`, `app/chamados/services/materializacao.py:1711–1736,2061–2067`, `app/ponto/janelas.py:24–33,60–63`)
- **Releitura.** No `handle` real com I/O em memória, 20/09 entrou no plano de outubro com corte 20. Simulei corte 21 na releitura da mesma empresa. O dia passou a setembro guardado e chegou a `DecisaoPergunta.registrar`. A cerca posterior devolveu `bang:fora_da_competencia_alvo` e restaurou o estado simulado. Sob trava, o comando reconfirma o ID da empresa e a guarda do mês pedido. A consulta pré-commit também usa o mês pedido. (`app/colaboradores/views.py:545–549`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:348–361,426–436,454–481,489–507,526–530`, `app/chamados/services/foto_e4b.py:145–164`)
- **Cascata.** O fecho de destino ou clone no plantio aciona S143/S128. O S128 varre outras disputas abertas do colaborador e pode acionar S144. Em ensaio isolado do S128, uma pergunta de setembro de outra disputa chegou a `carimbar`, e a cerca interna de K6 vetou a escrita. O veto nessa fronteira é posterior ao despacho da cascata. (`app/chamados/services/materializacao.py:1365–1397`, `app/chamados/signals.py:93–121,153–171`, `app/chamados/services/disputa_emissao.py:2025–2038,2191–2257`, `app/chamados/services/fio.py:1565–1575,1631–1687`)

### Leitores e contador

Na mesma janela de novembro, com K6 verdadeiro, a sonda deu `alcance_nao_sei=0` no vigia padrão e `1` no censo explícito. A tarefa padrão omitiu o passivo fora dos marcos, como exige o controle novo. S128 lê o credor pelo K6 padrão, S144 lê o inventário e o lastro, e o contrato de vitalidade fiscaliza carimbos por AST. No censo explícito e no ato, a mudança também pode expor `aguarda_validacao` e `celula_acusa_sem_pergunta_viva`. Folha, Cadastro × Realidade, furo sem canal e sombra seguem com a carga padrão. Os chamadores de materialização fora do apply usam a mesma seleção de prontas, agora pelo inventário extraído. (`app/chamados/tests/test_e4_backfill_porta_c3.py:256–270`, `app/chamados/management/commands/vigiar_fio_morto.py:193`, `app/chamados/services/vigia_fio.py:637–646`, `app/chamados/services/disputa_emissao.py:2105–2111`, `app/chamados/services/materializacao.py:2249–2262,2374–2386`, `app/chamados/services/tarefa_do_dia.py:159–164,374–381,665–670`, `app/folha/fora_da_folha.py:66–72`, `app/escala/services/cadastro_realidade.py:551`, `app/chamados/services/furo_sem_canal.py:94`, `app/chamados/management/commands/diff_e3_sombra.py:134–145`)

Para **dias retidos**, `soma(rota|papel) == alcance_universo == linhas + omitidos`. `alcance_nao_sei` conta dias sinalizados. A cardinalidade dos passivos é outra medida: há passivos com `porta_fila` ou `porta_pergunta`, e o backfill parte da rota `sem_porta`. Seleção dos 42 em produção, reversão, DIFF e integridade de setembro [nao verificado]. (`app/chamados/services/vigia_fio.py:533–539,575–594,629–646,704–713`, `app/chamados/tests/test_o261e_f5_alcance.py:463–472`, `app/chamados/tests/test_e3_portas_tarefa.py:170–195`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:79–82,366–373`, `app/docs/PROMPTS.md:3494`)

### REDs, mutantes e catraca

No pai `c2e078300`, os dois REDs deram **duas falhas por asserção e zero erros**. Com K6 verdadeiro, o primeiro deu `plano=1 tarefa_nada=1`. No segundo, a irmã `#31` apareceu em `[30, 31]` no interceptador de `_materializar_uma`. Na cópia, passaram os seis testes da porta e os 98 do recorte em memória. Cada mutante rodou isolado: reintroduzir K6 na carga, no censo ou no ato, retirar a guarda do plantio, conferir só prontas e ignorar o BANG deram uma falha por asserção cada. Retirar **só o rollback do savepoint** sobreviveu ao RED do plantio. O teste cobre a recusa publicada e a interrupção do plantio, com o fecho em dublê. (`app/chamados/tests/e4_catracas.py:1–9`, `app/chamados/tests/test_e4_backfill_porta_c3.py:256–339`, `app/chamados/tests/test_e4b_classe_e_memoria.py:217`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:481–487`)

**Bloqueio 2. O contrato de vitalidade deixou de importar.** A cópia declara ASCII e o delta pôs acentos nas linhas 156 e 158. A compilação dos bytes dá `SyntaxError` antes da asserção. O corpo passa quando carregado como texto Unicode, como faz o executor de selos. Dois testes F5 também importam esse módulo pela via padrão. (`app/chamados/tests/test_contract_leitores_vitalidade.py:1,156–158,357–361`, `app/chamados/tests/e4b_c4_verificar.py:177–184`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:688–701`)

A catraca F5 deu **138/138 no E3** e **65/66 no C7**, tanto no pai quanto na cópia. A execução em memória dos seis métodos deu cinco verdes e essa falha de contagem herdada. Nos oito arquivos de teste alterados, o AST mostrou zero asserções removidas ou enfraquecidas e 17 novas, todas nos dois REDs. No E3, a volta só inicializa `_pela_guarda=False` nos dois dublês, e os dois casos passaram. O delta acrescenta zero `try`/`except`. Suíte Django integral, concorrência PostgreSQL e selo no corpo do commit [nao verificado]. (`app/chamados/tests/test_e4c_f5_duble_conforme.py:21,24,30–37,78–89`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:322–355`, `app/chamados/tests/test_e4_backfill_porta_c3.py:256–339`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:140–159,190–195,481–487`)

## 04/12 15:01 · sessao d8108f353f08 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suíte integral, depois opus verificar | onde: app/ponto/juiz_batida.py:187  
leis lidas: LEI-AKITA, L-020, L-021, L-025, L-073, L-084, L-085, L-087, L-123 e L-126. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/r.md:2)

Na f17, o motor devolve **420 min em 24/10**, com as quatro PKs nesse dia e a pausa de **01h–02h**, também com template intermitente e as batidas internas invertidas. Com pausa de **181 min**, devolve **299 min em 24/10**. A célula de 25/10 com geradora fora da vigência deixa de acrescentar o período sobreposto de 02h–06h. [Testes do motor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/ponto/tests/test_premarcacao_sem_marcos.py:234) [nao verificado]

Os quatro REDs falharam por asserção na f16, com sete subcasos. O recorte f17 passou **80/80 em memória**, incluindo 26h00, 26h01 e 480+480. A catraca passou **35/35**, com 9 pareadores, 77 derivações e 74 funções B1. [REDs e recorte](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/r.md:13) · [Catraca B1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/r.md:17) [nao verificado]

| Mutante isolado | Resultado |
| --- | --- |
| Suprimir a publicação `Xi` das pontas posicionais | Três falhas. Volta o período adicional com template ou pausa de 181 min. [turnos.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/ponto/turnos.py:1629) |
| Apagar `inicio` e `fim` da primeira janela posicional | Cinco falhas. O cálculo volta a 480 min com uma ou mais pausas. [juiz_batida.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/ponto/juiz_batida.py:362) |
| Aplicar a vigência só com `com_intervalo=False` | Duas falhas. O motor volta a acrescentar 02h–06h com geradora vencida ou futura. [juiz_batida.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/ponto/juiz_batida.py:174) |

Além do pareador e do motor, o C2 lê o juiz e passou de **480 para 420 min** no caso posicional em memória. A folha e seu vigia passaram a recusar a isenção por furo de pausa no caso com geradora futura. [Censo de leitores](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/r.md:15) [nao verificado]

**Commit pendente.** O diretório Git da worktree fica fora das raízes graváveis. O patch e a linha `LEI-AKITA` com `padrao=juiz unico` estão na cópia. Suíte integral, custo SQL real, impacto em produção e certificação pelo Code e pelo opus [nao verificado]. [Entrega](/home/ronald/wt-codex-dia-da-batida-juiz-unico-145045/app/r.md:19) [nao verificado]

## 04/12 15:00 · sessao ab87f0795169 · - · - · origem=Ronald (tmux)

- **Bloqueio introduzido pela volta.** O contrato de leitores de vitalidade declara ASCII na primeira linha e recebeu caracteres UTF-8 nas linhas 156 e 158. A compilação dos bytes passou no pai e deu `SyntaxError` na cópia, antes da asserção. Dois testes F5 que importam `_funcao_de` também ficam impedidos de rodar. O mesmo corpo passou em memória após leitura como `str`, mecanismo que o executor de selos também usa. (`app/chamados/tests/test_contract_leitores_vitalidade.py:1,156–158,357–361`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:688–701`, `app/chamados/tests/e4b_c4_verificar.py:177–184`)
- **Catraca F5 vermelha no pai e na cópia.** A função original contou 138/138 em `test_e3_degrau_dono_e_porta`, e 65/66 em `test_e4b_c4v7_memoria` nas duas árvores. Rodei os seis testes da catraca com `unittest.TestCase` no lugar de `SimpleTestCase` e os nós reais do modelo em memória. Cinco passaram e só o subteste de contagem de C7 falhou. Execução com Django real [nao verificado]. (`app/chamados/tests/test_e4c_f5_duble_conforme.py:8,21,24,30–37,50–51,78–89`, `app/chamados/models.py:24–25,4605–4606,4920–4934`)
- **Asserções existentes preservadas.** A comparação por AST dos oito arquivos de testes alterados encontrou zero asserções removidas ou trocadas e 17 novas, todas nos dois REDs. No E3, a montagem alterada acrescenta `_pela_guarda=False` e os cinco testes dirigidos passaram. A quebra de importação do contrato de vitalidade impede sua execução pela suíte padrão. (`app/chamados/tests/test_e4_backfill_porta_c3.py:256–339`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:289,322–355`, `app/chamados/tests/test_e3_c8b_sem_banco.py:211,247–250`, `app/chamados/tests/test_e3_c8c_sem_banco.py:41,49`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:48,56`, `app/chamados/tests/test_e4b_c4_orm_protocolo.py:114`, `app/chamados/tests/test_e4b_classe_e_memoria.py:612,809`, `app/chamados/tests/test_contract_leitores_vitalidade.py:1,156–158`)

## 04/12 14:58 · sessao 053a8fdd14be · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c4 passou na cópia com **469 lidas, 0 recusas e Markdown idêntico à projeção**. Passaram os **29 testes de Placar** e os **3 de Inventário**. [r.md:10](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:10) [nao verificado]

O relato confere uma cópia privada do par JSON e Markdown e usa esse mesmo Markdown na raspagem, junto com o PLACAR gerado. O JSON fica como entrada privada. Origem ausente na cópia, `git add` com erro ou `git commit` com erro barram o push. [r.md:7](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:7) [nao verificado]

A validação do JSON identifica o campo e a posição de tabelas malformadas e de quebras em campos de uma linha. As três opções da CLI recusam a fonte. O diagnóstico de registros conta LF e aponta **L4** mesmo com U+2028 no registro anterior. [Cura e censo](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:6)

Os **22 mutantes** deram RED por asserção. Foram exercitados os seguintes cortes:

- Aceitar `talvez` com BO medido, recusar separadamente os dois portões com ID e BO `?`, restaurar `splitlines()`, omitir cada uma das três guardas de metadados, devolver rc 2 para MD divergente e comparar com `rstrip()`. [r.md:27](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:27)
- Apagar a guarda de largura, pular as guardas da perspectiva e das quebras na prosa, contar o marcador de citação como parte da tabela e buscar o Git do recibo no diretório temporário. [r.md:33](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:33) · [r.md:42](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:42)
- Ignorar a falha de cada `cp`, voltar a ler o Markdown original na raspagem ou o JSON original no placar, e retirar separadamente as saídas com erro dos três `git add` e do `git commit`. [r.md:37](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/r.md:37) [nao verificado]

O commit ficou pendente porque o diretório Git da worktree está fora das raízes graváveis. A mensagem com `LEI-AKITA` está em [msg_c4.txt](/home/ronald/wt-codex-grade-fonte-em-dados-144500/app/msg_c4.txt:3). Suíte inteira, certificação pelo Code, carimbo pelo opus e publicação real [nao verificado]. [nao verificado]

## 04/12 14:57 · sessao aa722f310f14 · OS6-BOTAO-DO-DIA · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: PAREI OS6-BOTAO-DO-DIA-0412-1355 até corrigir a publicação do acervo, conferir a porta utilizável e medir o universo completo | onde: app/folha/portas_retencao.py:117,155; app/folha/management/commands/sondar_botoes_do_retrato.py:45  
leis lidas: LEI-AKITA 1/2/5/8/9 `CLAUDE.md:11,14,22,29,31`, MÃO ÚNICA `CLAUDE.md:156`, L-001/002/003/126 `app/docs/LEIS.md:59,60,61,147`, UI L1/L2/L4 `app/docs/LEIS-UI.md:12,23,39`, FIO-E0-V4, E3-V10-DEGRAU, LU-01/03/07 e TELA-JUIZ-DESTINO `app/docs/CORTES.md:513,541,542,544,548,663`.

### 1. Acervo gravado — bloqueia

Para um registro que já tem **data e verbo**, a gaveta pede ao próprio C19 o alvo e só o aceita se o verbo coincidir. A escolha do chamado e da pergunta continua no C19. A consulta usa o instante de abertura da gaveta e o registro continua sem `alvo`, como o RED novo confirma. A cura desse acervo ficou na leitura. O escritor já serializa o alvo publicado quando faz uma nova lavra. `app/colaboradores/views.py:1022,1027` `app/folha/portas_retencao.py:108,142,150` `app/chamados/services/tarefa_do_dia.py:870,881` `app/folha/tests/test_os6_botao_do_dia_c2.py:89,95` `app/folha/management/commands/lavrar_retrato_folha.py:65,77`

No legado **sem verbo por data**, a gaveta escolhe as datas candidatas e aceita nelas o verbo atual do C19. Reproduzi uma linha com `validar` agregado em duas datas que ganhou dois botões **Decidir**. Aqui a gaveta reconstitui a classificação do Retrato, o que fere a LEI-AKITA 2. Também reproduzi uma linha antiga com fio `admin` e sem publicação diária que emitiu **Validar no fio** para o modal genérico e **Vínculo da escala**, ambos sem data. Com o usuário recusado pela Central, o modal genérico ainda saiu e `_is_gestor` recebeu zero chamadas. `CLAUDE.md:14` `app/folha/portas_retencao.py:125,152` `app/folha/retrato_folha.py:999,1051,1116,1150`

### 2. Porta da Central — bloqueia

**O portão de entrada é a mesma função.** A gaveta, a página da Central e o GET do modal chamam `_is_gestor`. O link usa as rotas existentes e o JavaScript foca o cartão ou a pergunta publicados. Quando o HTML chega sem o alvo, aparece o aviso. `app/colaboradores/views.py:940,944` `app/chamados/views.py:37,722,871` `app/chamados/urls.py:25,42` `app/templates/chamados/painel_gestao.html:455,535,541,543`

A entrada na Central deixa uma segunda condição em aberto. Em memória, um gestor com competência de supervisão recebeu **Validar** e estado `com_botao` para um chamado do DP. O portão do chamado recusou a ação. O modal usa `pode_agir_chamado` para exibir o bloco de validação e o POST usa a mesma função para recusar. Em outro ensaio, o chamado gravado `42` sumiu e o C19 já publicava `41` para a mesma data. A gaveta fez zero consultas ao C19 e devolveu `alvo_inexistente`, embora o alvo substituto estivesse disponível na fixture. `app/folha/portas_retencao.py:142,159,174` `app/chamados/utils.py:52,68` `app/chamados/views.py:932` `app/templates/chamados/partials/modal_fio.html:124` `app/chamados/services/fio.py:759,767`

### 3. Sonda e universo — bloqueia

**A sonda chama o mesmo leitor da gaveta sobre `RetratoFolha.linhas` gravado**, com o mesmo portão dos links. A seleção difere da view, que exige `ver_cadastro`, `ver_folha` e empresa visível. Os quatro estados somam as chaves colaborador/data devolvidas pelo leitor. O denominador, porém, é a própria soma dessas chaves. `app/folha/retrato_folha.py:134,146` `app/colaboradores/views.py:959,1017,1022,1027` `app/folha/management/commands/sondar_botoes_do_retrato.py:28,34,39,45,60`

Reproduzi três formas de o placar perder a falta:

- `validar` agregado, duas datas e C19 atual vazio → **0 sem destino / 0 classificados**, sem botão nem aviso. Os registros vazios são descartados. O número histórico de dias Validar nesse formato é [nao verificado]. `app/folha/portas_retencao.py:131,152` `app/folha/management/commands/sondar_botoes_do_retrato.py:45,60`
- `decidir_ausencia` legado com data explícita → **1 dia com ação gravada, 0 dias devolvidos à sonda**. O caminho legado gera o link, mas devolve `{}` para os dias. `app/folha/retrato_folha.py:1096,1116,1140`
- Validar diário sem alvo, com acesso recusado → **1 sem portão, 0 sem destino**. A precedência esconde a falta de publicação. Um alvo publicado que já sumiu também fica fora de `sem_destino`, no estado `alvo_inexistente`. `app/folha/portas_retencao.py:168,179` `app/folha/tests/test_os6_botao_do_dia_c2.py:162`

### 4. C19 — curado na origem pela c1

O C19 guarda o par ação/pergunta de cada instância alcançável e escolhe o primeiro desse conjunto. Reproduzi o resultado `decidir_ausencia` para as três instâncias do achado. Fora dos quatro golden, usei dois Validar de conteúdo igual, sem fila, com primeiro cartão terminal. O código publicou **43/pergunta 92**. O mutante por igualdade publicou **41/pergunta 91**, a âncora terminal. Em outro caso, com dois Decidir residuais `88` e `4`, o código publicou `4` e o mutante que inverteu a seleção publicou `88`. `app/chamados/services/tarefa_do_dia.py:818,864,870,881,885` `app/folha/tests/test_os6_botao_do_dia_c2.py:190,207`

### 5. Catraca e outros leitores

**Catraca verde.** Executei o corpo do teste de contagem em memória. Todos os nove módulos bateram, inclusive **138/138** em `test_e3_degrau_dono_e_porta.py` e **0/0** em `e3_v8_apoio.py`. O recorte de 132 testes teve zero falhas de asserção e um erro de importação de `django.utils` no teste da consulta padrão. Suíte Django completa [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:14,30,78` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:281,865` `app/chamados/juizes.py:8`

Os consumidores anteriores dos montadores de `fio.py` incluem Meu Atendimento, o fio do gestor, o modal, a API e o modelo de disputa. A função acrescentada é chamada pela Folha. Em `colaboradores/views.py`, o drawer da lista sem competência fica fora do novo ramo e Ponto continua lendo `_rotulo_da_escala`. **Há mudança de valor em “O que destrava”**: numa linha com Validar publicado e calendário causal, medi **“Validar no fio ou Calendário do dia” → “Calendário do dia”**. Já `o_que_segura` continua chamando o formatador com a inclusão do cartão habilitada. `app/chamados/views.py:564,674,888` `app/api/views.py:1022` `app/chamados/models.py:2618` `app/folha/portas_retencao.py:163,280` `app/colaboradores/views.py:1015,1045` `app/ponto/views.py:2091` `app/folha/retrato_folha.py:1083,1189` `app/folha/fora_da_folha.py:302`

### 6. RED-CERTO e smoke

Os **quatro RED e o RED novo passaram na c2**. Com o ramo diário da c1 reconstruído do delta, o RED novo caiu na igualdade da lista de botões, com `[]` recebido. Os quatro RED caíram na igualdade do `href` tanto com o modal genérico quanto com o chamado trocado. O parentesco Git `HEAD~1..HEAD` ficou [nao verificado]. `app/folha/tests/test_os6_botao_do_dia.py:93,100,104,110,114` `app/folha/tests/test_os6_botao_do_dia_c2.py:89,93`

Mutantes próprios e isolados em memória, todos derrubados por asserção:

| Regra | Mutante e resultado |
|---|---|
| Autoridade e botão da data | Trocar o chamado por `999` e, em ensaio separado, usar o modal da pessoa. **4/4** falhas no `href` em cada ensaio. `app/folha/portas_retencao.py:183` `app/folha/tests/test_os6_botao_do_dia.py:93` |
| Porta existente | Publicar `nova_porta`. Caiu na verificação de pertencimento à URLconf. `app/chamados/services/tarefa_do_dia.py:890` `app/chamados/urls.py:25,42` |
| Acervo | Suprimir a consulta ao C19 só para o diário antigo. Caiu na ausência do botão. `app/folha/portas_retencao.py:143` `app/folha/tests/test_os6_botao_do_dia_c2.py:93` |
| Acesso e existência | Em ensaios separados, liberar o portão indevidamente e aceitar alvo ausente. Caíram ao emitir links que deveriam ser omitidos. `app/colaboradores/views.py:941` `app/folha/portas_retencao.py:174` `app/folha/tests/test_os6_botao_do_dia_c2.py:129,143` |
| Contador | Descartar `sem_destino` na sonda. O ensaio autorizado caiu de **4 para 3 classificados** e falhou. `app/folha/management/commands/sondar_botoes_do_retrato.py:47` `app/folha/tests/test_os6_botao_do_dia_c2.py:186` |
| Ordem do C19 | Repor a seleção por igualdade e, em ensaio separado, inverter a seleção do residual. Caíram no alvo terminal e no chamado `88`, respectivamente. `app/chamados/services/tarefa_do_dia.py:819,870,885` `app/folha/tests/test_os6_botao_do_dia_c2.py:207` |

**PAREI com 3 bloqueios.** Na simulação do JavaScript para o smoke, os três Validar focaram a pergunta, o Decidir focou o cartão e os dois alvos ausentes exibiram aviso. Smoke em navegador para Fernando, clique nos quatro casos reais e **zero dias com ação sem destino nas três empresas** [nao verificado]. `app/templates/chamados/painel_gestao.html:452,535,541,543` `app/folha/management/commands/sondar_botoes_do_retrato.py:34,50,60`

## 04/12 14:53 · sessao 06f9e76e685f · RESOLVER-F1 · construtor · origem=Code

Registrei **139 asserts** na catraca E4C-F5, com o motivo no comentário. A catraca detecta desvios na contagem registrada, inclusive a perda de asserts. A c3 manteve a checagem de `AGORA` por identidade e acrescentou a checagem de `com_resolver_f1a` com `True` e `False`. Nenhum assert foi removido ou afrouxado. [Catraca](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_e4c_f5_duble_conforme.py:21) · [Diff assert a assert](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:4)

**RED e mutantes.** O registro antigo falhou com `139 != 138`. Com 139, a catraca passou. Retirar o assert novo em memória produziu `138 != 139`. Retirar só o argumento `com_resolver_f1a` da chamada do drawer fez o teste falhar nos dois estados. [Resultados](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:19) [nao verificado]

**Recorte local adaptado: 103 passaram**, sendo 88 de chamados e 15 de ponto. O recorte oficial parou antes da coleta por falta de `django.core`, e os cinco casos da grade pararam por falta de `django.template`. O resultado oficial fica [nao verificado]. [Recorte](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:26)

O patch ficou na cópia de trabalho. A mensagem de commit está pronta com `LEI-AKITA` e `padrao=juiz unico`. [msg_c4.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c4.txt:10) [nao verificado]

## 04/12 14:50 · sessao b2f97c915946 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

Porta_c4 implementada na cópia. Os quatro testes da porta_c3 e os dois novos passaram. Rodei também um recorte de **98/98 verdes**. Na base `c2e078300`, os dois RED novos falharam por asserção, com zero erros. [r.md:13](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:13) · [Recorte executado](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:28)

- **K6 no apply.** Com a guarda vazia, o mesmo dia de novembro dá `plano=1 resolvido=1` com K6 falso ou verdadeiro. O censo e o ato usam a política do apply, e a tarefa padrão conserva K6. [Teste pelo handle e censo reais](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_porta_c3.py:256) [nao verificado]
- **Setembro na cascata.** A guarda barra a disputa antes de chamar o materializador. Novembro recebe `bang:plantio_toca_competencia_guardada:09/2026` porque a porta processa a disputa inteira e seu fechamento pode carimbar pendentes. Nenhuma das irmãs chega a `_materializar_uma` no ensaio guardado. [Conferência da carga](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/management/commands/backfill_fio_morto_e4b.py:140) · [RED da cascata](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_porta_c3.py:272) [nao verificado]

| Mutante isolado | Asserção que falhou |
| --- | --- |
| Restaurar K6 na carga | Novembro vira `tarefa_nada`. [r.md:19](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:19) | [nao verificado]
| Restaurar K6 só no censo | O censo volta a consultar K6. [r.md:20](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:20) | [nao verificado]
| Restaurar K6 só no ato | Novembro vira `tarefa_nada`. [r.md:21](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:21) | [nao verificado]
| Remover a guarda do plantio | Setembro chega a `_materializar_uma`. [r.md:22](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:22) | [nao verificado]
| Conferir só as prontas | O plantio começa com uma pendente guardada alcançável pelo fecho. [r.md:23](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:23) | [nao verificado]
| Suprimir o ramo que publica a recusa | O resultado vira `segue_sem_porta`. [r.md:24](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:24) | [nao verificado]

A guarda tardia desfez o lote e imprimiu `rc=0`. Exigência de `rc != 0` para esse BANG [nao verificado]. Os erros de importação dos ensaios adicionais também ocorreram na base. [Guarda tardia](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:9) · [Ensaios adicionais](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:41) [nao verificado]

**Commit pendente.** O índice da worktree fica fora das raízes graváveis. `OBRA:` e `LEI-AKITA:` com `padrao=` estão no relatório para o Code. Suite inteira, certificação e produção [nao verificado]. [r.md:45](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:45) [nao verificado]

_10339 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
