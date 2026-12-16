# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 20:17** · publicado em **16/12/2026 20:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 20:17 · sessao 04f4699a44d5 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado 4 | proximo: colher volta_vp2 e, se verde, abrir verif_vp2 | onde: x_acorda_proximo.md:1 [nao verificado]

**Ponto de partida.** O aval libera mapa e contrato em leitura. A construção da 3b espera o pouso da ACORDA-NA-PORTA-USO, com prioridade total da PAR-PELO-TURNO. O último registro fornecido espera a volta pela porta da candidata, depois `verif_vp2` e pouso próprio. A identidade Git da cópia e os resultados posteriores ficam [nao verificado]. (`x_aval.txt:1`, `x_acorda_proximo.md:1–4`) [nao verificado]

## 1. Mapa da volta hoje

| Passo | Quem lança e quem colhe | O que acorda a sessão |
|---|---|---|
| **Construtor** | A sessão despacha Codex pelo wrapper ou abre o agente Opus conforme o rito. `rito.py abertura` valida e imprime o comando, sem opção `--encadeia`. No caminho destacado, o lançador grava `r.rc`. A sessão colhe a entrega sem próximo mecânico utilizável. | Entrega do agente, falha ou recibo que a ACORDA deixa para a sessão. (`bin/rito.py:50–83,115–125`, `bin/codex_pergunta.sh:95–106`, `CLAUDE.md:241–264`, `x_acorda_proximo.md:19–24`) |
| **Conferência e commit** | O dado mostra entrega → conferência/ruff → commit pela sessão. Com `--encadeia`, a porta grava `construindo` no GO, confere inventário e resposta nova, commita por caminho com hooks e arma o SHA em `PROXIMO.md`. A ACORDA colhe o `r.rc` verde do lançador. | Conferência manual, falha de commit ou `NAO armou`, que hoje pode sair com rc 0. A armação pode falhar depois de o commit já existir. (`x_acorda_proximo.md:24–26`, `bin/codex_pergunta.sh:587–638,1054–1066,1185–1194`, `bin/acorda.py:81–105`) |
| **Recorte, RED e mutantes** | A sessão prepara os lançadores. No plano armado, `acorda.py` lança RED e os elos mecânicos a partir dos recibos anteriores. O lançador publica o resultado e a prova da volta. O dado também mostra recorte destacado que abriu sozinho o verificador. | A sessão ainda confere o motivo real do RED e a mordida do mutante. Recibo vermelho, elo vencido ou devolução da cadeia também chegam à sessão. (`bin/acorda.py:81–105,215–245`, `bin/volta_intermediaria.sh:7–12,84–106`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `app/docs/RELATO.md:5735`) |
| **Verificador Codex** | Lançador do recorte pode abri-lo após verde, como na j18. Pelo plano ACORDA, o elo tipado `verificador` exige mão dupla. Mão única ou classificação incerta devolve o despacho à sessão. O wrapper publica laudo e `.id` após sucesso. A sessão confere achados e faz a triagem. | Laudo que exige triagem, falha da chamada ou decisão de LAÇO. `rc=0` pode trazer `bloqueia N`. (`bin/acorda.py:85–105`, `app/docs/BACKLOG.md:2539`, `bin/codex_pergunta.sh:1171–1183`, `app/docs/RELATO.md:5735–5740`) |
| **Inteira** | A sessão pode armar o lançador ou despachá-lo. A ACORDA admite `inteira` mecânica, e o contrato da base prevê inteira de pré-Opus após aceite do verificador. O lançador entrega a prova da suíte e o rc. | Fila ou falha devolvida, ou inteira verde no ponto em que cabe à sessão abrir o final. Execução desse caminho no vp3 [nao verificado]. (`bin/acorda.py:85–105`, `app/docs/BACKLOG.md:2539`, `bin/volta_intermediaria.sh:66–106`, `x_acorda_proximo.md:1–3`) |
| **Opus final** | Quando exigido, a sessão abre e colhe o agente após a inteira verde. O Opus final assina `APROVA-DIFF` do diff que pousará. Reprovação volta à pré-verificação. | O ponto de abrir o Opus e a entrega `APROVADO` ou `REPROVADO`. (`.claude/skills/cura-e-selos/SKILL.md:48–57`, `.claude/skills/codex-e-agentes/SKILL.md:28–36,68`, `bin/codex_pergunta.sh:579–582`) |
| **Pouso** | A sessão confere a árvore e os portões, abre um `lanca.sh` destacado para merge e deploy e colhe o rc com o motivo. O lançador executa o revert e o deploy do revert se o deploy falhar. Instrumento fecha com o primeiro efeito real medido. | Decisão de pousar, resultado do pouso e comprovação do efeito. (`.claude/skills/raias-e-pouso/SKILL.md:57–72`, `bin/disjuntor.py:2549–2589`) |

## 2. Buracos

1. **A sessão ainda monta o próximo passo e julga a entrega.** `rito.py colheita` devolve `executar-proximo`. `colher_rc.py` recebe o plano e a marca V6 prontos, grava `PROXIMO.md` e depois a marca no RELATO. A sessão ainda reúne rc, RESUMO, cauda, próximo e hora, confere o RED e tria todo achado. (`bin/rito.py:41–47`, `bin/colher_rc.py:86–168`, `.claude/skills/relato-e-pendentes/SKILL.md:28–39`, `.claude/skills/cura-e-selos/SKILL.md:42–50`)
2. **O relógio do plano pode vencer enquanto o elo trabalha.** `vai_consumir()` conta 180 s desde a publicação do plano inteiro e a própria ACORDA exige esse predicado para lançar. Um recibo que chega após o teto pode deixar o próximo elo sem lançamento. O dado registra selos de 270 e 348 s e uma medição de 704 s. (`bin/rc_sem_colher.py:351–369,399–411`, `bin/acorda.py:233–245`, `x_acorda_proximo.md:6–9`)
3. **Acordar e lançar são atos de portas diferentes.** A espera consulta `rc_sem_colher.py`: rc 3 lista pendências, rc 1 indica defeito e o teto de 300 s encerra a espera. O Stop confere `ESPERANDO` e avisa por mudança da fila. `COLHE-AUTO` chega como aval para colher, despachar pela ORDEM VIVA e rearmar a espera. `RETOMA-VAGA` é atribuído ao despertador e aparece abrindo construtor. A configuração lista o `acorda_code.sh` externo a cada cinco minutos e `acorda.py` a cada minuto. O emissor literal de `COLHE-AUTO` e os predicados vivos do host ficam [nao verificado]. Se o produtor morre sem rc, o ramo de `OBRA PARADA` que exige o arquivo também pode deixá-la pendurada. (`bin/disjuntor.py:3918–3932`, `bin/hook_stop_fila1.py:1903–1971`, `app/docs/PROMPTS.md:3795,3899,3907`, `app/config/crons.py:345–347`, `bin/rc_sem_colher.py:630–675`, `app/docs/BACKLOG.md:1526`)
4. **O wrapper corta o envelope raspado e segue para o CLI.** O consumidor pode receber um laudo ou anexo incompleto com o rodapé normal de fim do dado. (`bin/codex_pergunta.sh:873–884,909–912`)

## 3. Contrato proposto para a 3b

**Núcleo mínimo.** Estender `bin/acorda.py` para reconciliar, colher e despachar os passos já autorizados, e `bin/rc_sem_colher.py` para devolver somente as exceções dessas voltas. Usar `PROXIMO.md`, recibos das etapas e `disparos.tsv` sob a trava atual. A rotina grava em `logs/`. `rito.py` e `colher_rc.py` continuam como portas da sessão nos pontos de decisão. O `--encadeia`, os lançadores e os crons existentes dão a entrada. O comando concreto dos lançadores de produção fica [nao verificado]. (`x_aval.txt:1`, `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:287–310,383–411`, `bin/rito.py:41–47,94–101`, `bin/colher_rc.py:137–168`)

| Evento | Quem age, o que grava e quando acorda |
|---|---|
| **rc verde** | Lançador publica `r.rc` atômico com etapa e identidade. ACORDA cruza obra, volta, SHA, recibo e papel do lançador, registra a colheita na trilha e abre o elo permitido. A janela de 180 s do despacho começa no recibo elegível, com reserva preservada. Sessão dorme com o próximo comprovado. `NAO armou`, SHA trocado, aceite ausente ou rc final divergente acordam para conferência. (`bin/acorda.py:81–113,215–245`, `bin/rc_sem_colher.py:351–411`, `bin/codex_pergunta.sh:800–829,1185–1194`) |
| **Candidata vermelha ou mutante vivo** | Lançador grava caso, motivo, SHA e prova. ACORDA segura verificador e inteira, registra a devolução e abre só uma tentativa de correção já autorizada para aquele caso. Sessão dorme nessa rota. Motivo novo, ausência de prova ou correção fora do combinado acordam como divergência. No construtor, a lease vem só da porta do wrapper. (`CLAUDE.md:146–150`, `bin/volta_intermediaria.sh:84–106`, `bin/acorda.py:147–208`, `bin/codex_pergunta.sh:695–710,897`) |
| **Verificador verde, bloqueia ou fila** | ACORDA aceita verde com laudo da chamada, `.id` e recibo vinculados e portões anteriores satisfeitos. Registra e abre inteira. Fila já triada segue com destino registrado. Bloqueio já confirmado só abre cura autorizada depois do LAÇO. Achado ou fila inéditos acordam para a sessão conferir e gravar pela triagem existente. LAÇO confirmado acorda e segura o construtor. (`bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:42–53`, `.claude/skills/codex-e-agentes/SKILL.md:61–70`, `CLAUDE.md:212–218`) |
| **75 `LIMITE`** | Wrapper registra `limite.log` e o lançador preserva rc, papel e evidência. ACORDA encaminha só se já houver rota Sonnet autorizada para leitura, censo ou sonda, com o DESPACHO exigido pelo rito. Sessão dorme nesse caso. Construtor, verificador ou ausência dessa rota acordam como divergência. A chamada Codex fica encerrada. (`bin/codex_pergunta.sh:1143–1167`, `CLAUDE.md:284–287`, `bin/disjuntor.py:4051–4084`) |
| **`SEM_VAGA` ou suíte sem vez** | ACORDA preserva a posição e guarda motivo e tentativa na trilha. Reconsidera pela ORDEM VIVA, nas portas atuais de vaga ou pista, sem promover a etapa. Sessão dorme. Motivo ilegível ou recibos contraditórios acordam como divergência. (`bin/codex_pergunta.sh:683–710`, `bin/acorda.py:147–189`, `bin/volta_intermediaria.sh:89–93`, `app/docs/PROMPTS.md:3906–3907`) |
| **rc 3 ou timeout** | Lançador guarda rc, origem e diagnóstico. Inventário, lease perdida ou trilha quebrada acordam como divergência e barram uso da WT. Lease perdida exige preservá-la. Suíte rc 3 significa que ela ficou sem executar. `124` do executor e `71` de infra da volta pedem diagnóstico. Só uma retomada previamente autorizada e com estado anterior comprovado segue em silêncio. O rc 3 do juiz é o aviso de pendência. (`bin/codex_pergunta.sh:800–829,1123–1167`, `bin/volta_intermediaria.sh:84–101`, `bin/disjuntor.py:3918–3932`) |
| **Morte sem rc** | ACORDA reconcilia identidade do processo, lease e recibo antes de decidir. Terminada a execução sem recibo, publica uma vez um `.rc` de supervisão com origem e motivo, preservando o `r.rc` do lançador. O juiz expõe a divergência, e a sessão acorda. Prova incerta segura novo GO. O leitor do titular hoje descarta o valor recebido. (`bin/acorda.py:195–209,233–245`, `bin/rc_sem_colher.py:465–484,630–650,735–763`, `bin/disjuntor.py:3923–3932`) |

**Limite do contrato.** RED-CERTO exige que a sessão confira o motivo observado e o mutante. Reusar somente aceite já conferido e ligado à prova da mesma volta. Se o RED novo exigir aceite antes do verificador, haverá passagem pela sessão nesse ponto. Eliminar também essa passagem exige decisão de rito. Para o objetivo valer no host, o despertador precisa respeitar o veredito da mesma porta. Esse vínculo fica [nao verificado]. (`.claude/skills/codex-e-agentes/SKILL.md:21–23`, `app/docs/BACKLOG.md:2539`, `app/config/crons.py:345–347`, `x_aval.txt:1`)

## 4. Invariantes e pétrea

- **Um DISPARO por rc.** Preservar `lanca.lock`, par gatilho/lançador, SHA, geração, `RESERVADO` antes de GO e `LANCADO` com PID depois. Após reserva vencida, só repetir com prova de que o GO anterior ficou sem execução. (`bin/acorda.py:109–113,215–245`, `bin/rc_sem_colher.py:287–310,351–397`)
- **Um run por banco, inclusive push.** Usar `suite.sh`, a trava e os recibos da pista. Preservar N configurado, meta, pausa, `CONFERE` e lease. A preparação do despacho do construtor não toma uma segunda vaga antes do wrapper. (`CLAUDE.md:142–150`, `bin/suite.sh:417–429,856–888`, `bin/codex_pergunta.sh:683–710`, `bin/acorda.py:147–189`)
- **Opus final e pouso ficam com a sessão.** O esquema da porta veda esses elos. Vincular também os lançadores ao papel previsto, pois o primeiro `- lanca` do plano legado passa sem teste de tipo. B3 continua no merge, com uma reprovação final ou três voltas Codex procedentes. LAÇO compara mesmo arquivo em `onde:` e bloqueios sem queda, ou mesmos testes na inteira de duas voltas. Com prova, segura construtor até a sessão conferir e aplicar a decisão do Codex leitura. (`bin/codex_pergunta.sh:578–582`, `bin/acorda.py:85–105`, `bin/disjuntor.py:151–154,1854–1875,2419–2459`, `CLAUDE.md:212–218`)
- **Pétrea.** `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py` e selos que nomeiam itens fechados na base ou na candidata passam pelo `JUIZ-FECHADA`. Isso alcança `test_acorda.sh`, `test_rc_sem_colher.sh` e `test_codex_sonda.sh`. Todo diff pétreo é mão única, com Opus final completo e `APROVA-DIFF` da árvore do pouso. Para obra nova pós-0950, o Codex constrói a parte que lhe cabe após pousar a mudança própria do wrapper, disjuntor e selo. A guarda da cópia ainda recusa essa parte. (`bin/codex_pergunta.sh:293–303,347–357`, `bin/tests/test_acorda.sh:59–69`, `bin/tests/test_rc_sem_colher.sh:3–14`, `bin/tests/test_codex_sonda.sh:2–6`, `CLAUDE.md:293–307`)

## 5. Medida antes/depois

Comparar janelas fechadas de 99 min com o mesmo fuso, régua de `%COTA`, conjunto de sessões e carga de voltas comparável. Somar `TURNOS` e `%COTA` de `COLHE-AUTO`, registrar quantidade de acordadas e conferir também `RETOMA-VAGA` e o total da janela. Cada linha soma **todo** uso de assistente até o aval seguinte ou 60 min, inclusive `SUB`, despacho, rearme e trabalho intercalado. A fonte varre todos os projetos do Code. (`x_veraval_fonte.txt:6–11,18–47`, `app/docs/PROMPTS.md:3907`)

Em `[18:09, 19:48)`, as cinco linhas `COLHE-AUTO` somam **276 turnos**, dos quais **18 SUB**, e **1,208 pontos de `%COTA`**. O total das linhas da janela é **333 turnos e 1,659 pontos**, dando **72,8%** de cota. A linha iniciada às 19:48 segue por mais 19 min. O denominador dos **62%** citados no aval e a medição depois ficam [nao verificado]. (`x_veraval_antes.txt:1–11`, `x_aval.txt:1`)

## 6. Fatias de construção, em ordem

1. **Recibo, relógio e disparo** — `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/tests/test_acorda.sh`. RED: recorte termina após 180 s e o próximo abre uma vez, inclusive com duas passagens concorrentes. Mutantes: relógio pelo mtime original do plano e deduplicação sem o gatilho. (`bin/acorda.py:215–245`, `bin/rc_sem_colher.py:351–411`)
2. **Vez, falha e morte** — mesmos dois módulos e `bin/tests/test_rc_sem_colher.sh`. RED: `SEM_VAGA` preserva posição, `LIMITE` segue só na rota autorizada, morte sem rc aparece uma vez e lease viva segura o novo GO. Mutantes: tratar todo 75 como limite e exigir `r.rc` para reconhecer morte. (`bin/codex_pergunta.sh:463–476,697–710`, `bin/rc_sem_colher.py:630–650,735–763`)
3. **RED e laudo antes da inteira** — mesmos módulos e `bin/tests/test_acorda.sh`. RED: aceite com motivo divergente, laudo de outra chamada ou `rc=0` com bloqueio seguram a inteira. Controle verde avança, fila confirmada preserva destino, LAÇO segura construtor e finais voltam à sessão. Mutante: promover pelo zero sem conferir a prova. (`bin/acorda.py:81–105`, `bin/disjuntor.py:1580–1628`, `CLAUDE.md:212–218`, `app/docs/BACKLOG.md:2539`)
4. **Corte do envelope** — `bin/codex_pergunta.sh` e `bin/tests/test_codex_sonda.sh`, pelo rito pétreo acima. (`bin/codex_pergunta.sh:293–303,873–884`, `bin/tests/test_codex_sonda.sh:105–123`)

## 7. Fatia do corte

O `head -c 300000` fica **depois** de juntar sonda e anexos e raspar `SESSAO.md`, **antes** de montar o prompt. Afeta qualquer chamada com `--anexo` ou `--sonda` cujo envelope raspado exceda o teto, inclusive um verificador que receba laudo como anexo. Um corte pode partir UTF-8 e omitir a evidência no fim. Ocorrência concreta em produção [nao verificado]. (`bin/codex_pergunta.sh:873–884,904–912`)

**Cura mínima proposta:** conferir leitura e tamanho do envelope raspado. Até 300.000 bytes, entregar todos os bytes. Acima do teto, sair com rc 4 antes do CLI, informar tamanho total e identificar os insumos por nome e tamanho, preservando a raspagem. **RED:** executor falso recebe a sentinela final com 299.999 e 300.000 bytes e fica sem chamada com 300.001, inclusive com UTF-8 na borda. **Mutante:** restaurar o `head` silencioso. A ficha proposta para o BACKLOG é **ESMERIL-DA-FABRICA — corte silencioso do envelope, `bin/codex_pergunta.sh:884`**. O registro anterior de espera era só registro e conduta de dividir anexos. (`bin/codex_pergunta.sh:873–884`, `bin/tests/test_codex_sonda.sh:105–123`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`)

Leitura apenas. Uma contagem percorreu 134 linhas de `bin/rc_sem_colher.py:279–412` antes da leitura em duas janelas, e uma janela auxiliar de `bin/disjuntor.py:3991–4120` passou dez linhas do alvo.

## 16/12 20:16 · sessao f54cbeb46742 · - · - · origem=Ronald (tmux)

- A porta arma a volta, faz o commit por caminho com hooks e publica o SHA em `PROXIMO.md`. O lançador publica `r.rc`. A ACORDA verifica `r.rc`, admite pelo titular, registra `SHA_PLANO` e `RESERVADO` antes de GO e `LANCADO` depois de receber PID. O juiz cala somente o verde com consumo demonstrado ou pendência fresca. (`bin/codex_pergunta.sh:95–106,570–638,1054–1066,1185–1194`, `bin/acorda.py:81–113,148–212,215–245`, `bin/rc_sem_colher.py:351–410`)
- A janela de 180 s começa no `mtime` do plano inteiro. Se o antecessor demora mais, a mesma guarda que deixa o rc acordar a sessão impede a ACORDA de lançar o elo tardio. O contrato deve renovar a pendência por elo sob a trava e preservar identidade, consumo e reserva por rc. O RED põe o rc verde após 180 s do plano. O mutante volta a usar a publicação inicial. (`bin/rc_sem_colher.py:351–369,399–410`, `bin/acorda.py:233–245`)
- O leitor destacado hoje descarta o RC do titular. Morte sem `r.rc` exige reconciliação fora do produtor com identidade da execução, lease e prova de pista quando houver. GO ambíguo vira divergência e conserva a reserva. Uma recusa de vaga comprovadamente anterior ao GO aguarda nova passagem. (`bin/acorda.py:195–212,239–245`, `bin/codex_admissao.py:24–31,295–306`, `bin/rc_sem_colher.py:365–368`)
- A ACORDA só encadeia verificador de mão dupla. A ponta documenta outro caminho com `lanca.sh` que abre o verificador após o recorte. Conservar a distinção e preservar `RED-CERTO` com sessão conferindo o motivo e o mutante. B3 de fato recusa merge, com uma reprovação final ou três verificações Codex procedentes. LACO exige mesmo arquivo com bloqueios sem queda ou mesmos testes vermelhos na inteira em duas voltas. (`bin/acorda.py:85–105`, `x_acorda_proximo.md:36`, `.claude/skills/codex-e-agentes/SKILL.md:22–24`, `bin/disjuntor.py:151–152,1864–1870,4255–4277`, `CLAUDE.md:212–217`)
- Uma resposta Codex com execução rc 0 pode trazer bloqueios ou fila. Usar a primeira linha estruturada e provar `.id`, SHA e chamada. Preservar conferência dos achados e triagem pelo disjuntor. Itens só de fila podem seguir até o próximo limite humano previsto, com os itens preservados para conferência antes de aprovar o pouso. (`.claude/skills/codex-e-agentes/SKILL.md:61–70`, `.claude/skills/cura-e-selos/SKILL.md:42–57`, `bin/disjuntor.py:1580–1632`)
- O cron da ACORDA é de minuto. O despertador do host roda a cada cinco minutos e a cópia atribui a ele `RETOMA-VAGA`. `COLHE-AUTO` inclui colher, despachar pela ordem e rearmar a espera. A emissão e os predicados exatos do script externo ficam [nao verificado]. (`app/config/crons.py:341–347`, `app/docs/PROMPTS.md:3795,3896,3899,3907`)

## 16/12 20:15 · sessao fb60c3cedcfd · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a medida e o rito no aval, reconferir e seguir a fila | onde: CLAUDE.md:221

### Divergências

1. **“Divergência volta ao chat.”** Pela PARADA 3, divergência respondida pela lei escrita se corrige e se registra no RELATO. O chat recebe lacuna real de lei, com candidatas lidas, duas opções e seus custos. Pela PARADA 1, `lei:` e `PAREI: !` estacionam a obra, e a fila independente segue. **Opção simples:** aplicar a lei escrita e, quando exigível, reconferir o aval corrigido pelo wrapper e gravar o recibo existente. `x_aval.txt:1`, `CLAUDE.md:187–188`, `CLAUDE.md:193–225`, `app/docs/LEIS.md:140`

2. **“A sessão só acorda em lei, laço, divergência ou pouso.”** A lista literal deixa de fora devoluções da espera única, como `RC SEM PRÓXIMA` e `OBRA OCIOSA`, e decisões previstas no contrato v2, como o aceite de RED-CERTO, a triagem do laudo e a passagem ao opus final. O laço também tem gatilho escrito e exige que o Code confira a decisão antes de novo construtor. **Opção simples:** automatizar o avanço dos passos mecânicos já armados e manter as devoluções do juiz atual e os aceites da sessão. A gravação automática de `colhido` no RELATO é a F2, que segue congelada. `x_aval.txt:1`, `CLAUDE.md:212–221`, `CLAUDE.md:248–267`, `app/docs/BACKLOG.md:2539`, `app/docs/PROMPTS.md:3493,3546`

3. **“A colheita é 62% do gasto.”** De 18:09 até a fronteira de 19:48, as linhas `COLHE-AUTO` somam **1,208 ponto percentual de cota estimada**, de **1,659** no intervalo, ou **72,8%**. Incluir a linha que começa às 19:48 soma trabalho posterior à fronteira e dá **60,8%** (`1,208 ÷ 1,986`). A fonte atribui todo o trabalho da janela à mensagem que a abriu. **Opção simples:** escrever “276 turnos e 1,208 p.p. nas janelas abertas por `COLHE-AUTO`”. O custo isolado da colheita fica [nao verificado]. `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`

4. **O `Pronto` fica só no antes/depois do veraval.** A skill exige o primeiro efeito real em produção, com arquivo e hora no RELATO. **Opção simples:** manter `TURNOS/%COTA` como medida de custo e exigir também um `LANCADO` de volta real na trilha da ACORDA. `x_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`

### O que cabe na porta atual

- **`--encadeia` arma a volta.** Só aceita construtor com `--construtor`. Exige RED primeiro, aceita depois `mutantes`, `inteira` e `verificador`, e confere lançadores e ausência de `r.rc` antigo. No GO escreve `PROXIMO.md` como `construindo`. Com rc 0, resposta nova e inventário aceito, a porta faz o commit por caminho e arma o plano com o SHA. Se o commit ou a armação falhar, emite `NAO armou`. `bin/codex_pergunta.sh:145–146,570–638,1054–1066,1123–1139,1185–1194`
- **A ACORDA dispara a etapa armada.** Lê `PROXIMO.md` e o `r.rc` do lançador. Para avançar depois da primeira etapa, exige zero, lançamento anterior na trilha e tipo mecânico. Para `verificador`, consulta o juiz de mão única existente. Usa o titular e o portão de admissão atuais e registra `RESERVADO` e `LANCADO`. O juiz da espera já trata como colhido o zero consumido ou pendente dentro do teto de 180 s. Cabe orquestrar essa parte com o protocolo existente. O despacho geral de construtor por vaga e ordem é uma frente já registrada, com pré-requisitos próprios. `bin/acorda.py:44–105,116–131,147–180,215–245`, `bin/rc_sem_colher.py:351–369,386–410`, `app/docs/BACKLOG.md:2008,2539`
- **Estender `bin/codex_pergunta.sh` é tocar a pétrea.** A lei dá essa classificação e o rito. A expressão “trocar o wrapper” do aval fica sem definição na lei lida. Para obra de pétrea aberta depois do corte das 09:50, o Codex constrói a parte que lhe foi entregue após o pouso da mudança habilitadora do wrapper/disjuntor. Nesta cópia, o inventário ainda recusa o próprio wrapper. Todo diff pétreo é mão única, com opus final completo e `APROVA-DIFF` antes do merge. O pouso da ACORDA é a dependência da 3b, e a habilitação da pétrea é a dependência de um eventual construtor Codex para esse diff. `x_aval.txt:1`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `bin/codex_pergunta.sh:293–302,355–357,1123–1139`, `.claude/skills/codex-e-agentes/SKILL.md:25–38`

O mapa e o contrato em leitura, a prioridade da PAR, o limite de escopo e a construção depois do pouso da ACORDA são compatíveis com a fila. MENOS-E-MAIS pede conferir antes de construir o que a porta já resolve. Para abrir construtor, mão única exige o dossiê completo. Se houver mudança no wrapper, o contrato de instrumento tem cinco linhas no RELATO e vai uma vez ao Codex pelo wrapper. O pouso do instrumento é próprio, com merge e deploy no mesmo ato. `x_aval.txt:1`, `CLAUDE.md:175–180,233–238`, `app/docs/BACKLOG.md:2006,2539`, `.claude/skills/codex-e-agentes/SKILL.md:16–21`, `.claude/skills/fila-e-dossie/SKILL.md:16–36`, `app/docs/PISTA.md:173–179`, `app/docs/CORTES.md:397`, `app/docs/LEIS.md:133–135`

### Conta e corte dos anexos

As cinco linhas `COLHE-AUTO`, em **turnos / %COTA**, são **18:09** `1 / 0,006`, **18:20** `4 / 0,023`, **18:35** `97 / 0,424`, **19:00** `17 / 0,096` e **19:01** `157 / 0,659`. São 276 de 333 turnos no recorte, com 18 marcados `SUB`. A fonte deduplica mensagens de assistente com `usage`, conta subagentes na mesma janela e soma tokens ponderados, dividindo por 4,1 milhões por padrão. A janela começa no aval e termina antes do seguinte, com teto de 60 minutos. A economia “zero” da troca congelada e a economia futura da 3b ficam [nao verificado]. `x_aval.txt:1`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:6–11,17–47`

O corte fica em **`bin/codex_pergunta.sh:884`**. `head -c 300000` limita o conjunto da sonda e dos anexos **depois da raspagem**, sem aviso de truncamento nem rc próprio. O `rc 4` da linha anterior é da falha de raspagem. O prompt recebe o arquivo já cortado. O BACKLOG já tem `ANEXO-CORTADO`, só registrado, sem construtor nem data. Cabe referenciá-lo na linha da ESMERIL, mantendo a conduta de somar e dividir os anexos. Na cópia, o nome ESMERIL-DA-FABRICA aparece na linha de outra fatia. O `grep` das 20:10 e a identidade Git da cópia ficam [nao verificado]. `bin/codex_pergunta.sh:873–884,909–911`, `app/docs/BACKLOG.md:3332,3351`, `app/docs/PROMPTS.md:3914–3915`

## 16/12 20:15 · sessao c6b79dd72713 · - · - · origem=Ronald (tmux)

- `rito.py` valida e imprime o comando de abertura, delega a colheita ao escritor existente e manda a sessão executar o próximo. Sua espera roda a `ESPERA_UNICA` e devolve a ação à sessão. `bin/rito.py:41-47,50-83,94-101,115-125`
- A sessão confere os achados do verificador, registra classe, motivo e destino. B3 recebe só procedimento confirmado por chamada, com `.id`, SHA e trava compartilhada. O limiar é uma reprovação final ou três voltas Codex procedentes. Fila e improcedência entram como `descartado`. `.claude/skills/cura-e-selos/SKILL.md:35-57`, `bin/disjuntor.py:151-154,1580-1628,1854-1875`
- LACO compara arquivo de `onde:` e contagem em dois verificadores, ou os mesmos testes vermelhos na inteira de duas voltas. Sem prova não dispara. Quando dispara, segura o construtor até a sessão conferir e aplicar a decisão do Codex leitura. `CLAUDE.md:212-225` [nao verificado]
- RED-CERTO exige conferência do motivo e do mutante pela sessão. Toda alteração pétrea exige mão única, opus final completo e `APROVA-DIFF` no diff do pouso. Para obra pós-0950, a guarda da cópia ainda depende de pousar a mudança do wrapper/disjuntor/selo antes de aceitar o diff no Codex. `.claude/skills/codex-e-agentes/SKILL.md:21-36`, `CLAUDE.md:293-307`, `bin/disjuntor.py:2464-2475,2549-2578`
- Um run por banco continua pelas portas existentes. A volta intermediária devolve `1` para vermelho, `75` para sem vez, `3` quando a suíte não rodou, e escreve `.log`, `.porque`, `.fim`. A inteira de pouso roda pela própria cópia e a prova vincula job e SHA. `CLAUDE.md:171-174`, `bin/volta_intermediaria.sh:63-106`, `bin/suite.sh:863-896`, `.claude/skills/suite-e-pistas/SKILL.md:15-25,46`
- `COLHE-AUTO` pede colher, despachar vagas na ordem e rearmar espera. `RETOMA-VAGA` aparece oferecendo vaga e acionando despacho; o despertador externo aparece no registro, a implementação viva fica [nao verificado]. `app/docs/PROMPTS.md:3795,3896,3899,3907`, `app/docs/BACKLOG.md:2169,2465`
- Para o corte, o `rc 4` e a listagem de nomes/tamanhos são proposta mínima fundamentada na tentativa anterior, substituída por só registrar e dividir. O aval enviado reinscreve o achado na ESMERIL. `bin/codex_pergunta.sh:873-884`, `app/docs/PROMPTS.md:3914-3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`
- As cinco linhas `COLHE-AUTO` visíveis antes de 19:48 somam 276 turnos, dos quais 18 sub, e 1.208 pontos de `%COTA`; a janela visível semiaberta soma 333 turnos e 1.659 pontos. O denominador dos 62% do aval fica [nao verificado]. `x_veraval_antes.txt:2-10`, `x_veraval_fonte.txt:38-47`
- Uma janela auxiliar de `disjuntor.py:3991-4120` passou do alvo por dez linhas. Leitura apenas. [nao verificado]

## 16/12 20:15 · sessao 5e241ff054df · - · - · origem=Ronald (tmux)

- A sessão colhe com `rito.py colheita`, que usa `colher_rc.colher`, lê o rc do produtor e devolve `proximo=executar-proximo`. O escritor valida a marca V6 por obra, caminho e mtime, toma `lanca.lock` e publica `PROXIMO.md` antes da marca no RELATO. A abertura do rito só imprime o comando. A espera só grava a prova e devolve `proximo=colher`. (`bin/rito.py:41-83`, `bin/rito.py:94-101`, `bin/colher_rc.py:86-134`, `bin/colher_rc.py:137-168`)
- A espera pergunta ao juiz no começo e volta a perguntar a cada 5 s quando há `.rc` recente. Juiz 3 significa pendência. Juiz 1 é defeito. O teto de 300 s encerra a espera com sucesso de transporte. O rc verde consumido ou com plano fresco elegível fica fora. Falta de `r.rc` pode deixar a trava pendurada, pois o ramo exige arquivo existente. OCIOSA só protege a cabeça da raia elegível após 600 s. (`bin/disjuntor.py:3918-3932`, `bin/rc_sem_colher.py:383-411`, `bin/rc_sem_colher.py:630-675`, `bin/rc_sem_colher.py:799-825`, `bin/rc_sem_colher.py:892-926`, `app/docs/BACKLOG.md:1526`)
- Stop valida prova no RELATO e `ESPERANDO`, aplica B4/orçamento, respeita estacionadas e só avisa por borda da fila. B3 bloqueia o merge. (`bin/hook_stop_fila1.py:1842-1928`, `bin/hook_stop_fila1.py:1931-1971`)
- COLHE-AUTO é recebido como aval de colher tudo, despachar pela ORDEM VIVA e rearmar a espera. RETOMA-VAGA vem documentado como despertador e deu despacho de construtor. O cron histórico do host aponta para `/home/ronald/despertador/acorda_code.sh`, fora da cópia. Código literal de emissão e condições exatas [nao verificado]. (`app/docs/PROMPTS.md:3795`, `app/docs/PROMPTS.md:3896`, `app/docs/PROMPTS.md:3899`, `app/docs/PROMPTS.md:3907`, `app/docs/RELATO.md:2493`, `app/docs/RELATO.md:9129`)
- A sessão continua dona do motivo certo do RED, da confirmação de todo achado, da triagem B3 e da aplicação da decisão de LAÇO. A 3b pode consumir aceite já conferido e vinculado ao resultado. Sem prova, devolve divergência. O LAÇO requer mesmo arquivo `onde:` e contagem sem queda ou os mesmos testes vermelhos na inteira por duas voltas. Sem prova, fica suspenso e nenhum construtor abre durante o LAÇO confirmado. (`app/docs/BACKLOG.md:2539`, `.claude/skills/cura-e-selos/SKILL.md:41-50`, `CLAUDE.md:211-220`)
- As cinco linhas COLHE-AUTO anteriores à linha 19:48 somam 276 TURNOS, 18 SUB e 1,208 %COTA. Frente a 1,659 %COTA da janela semiaberta, são 72,8%. A linha iniciada às 19:48 acrescenta 0,327 e avança 19 minutos, o que dá 60,8% se incluída. Os 62% do aval ficam [nao verificado] com o recorte fornecido. A fonte agrega todo uso de assistente, inclusive SUB, até o próximo aval ou o teto de 60 min. (`x_veraval_antes.txt:1-11`, `x_veraval_fonte.txt:18-43`, `x_aval.txt:1`)

## 16/12 20:12 · sessao d83e454bda46 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o teste com a base, o mutante e o recorte | onde: app/folha/tests/test_causas.py:833

Sim, a condição muda a resposta. O montador do intermitente casa uma entrada sozinha, a cobertura parcial preserva essa célula e o realizado fica em zero sem par fechado. O leitor entrega a hora e o zero juntos. [escala/utils.py:1691](escala/utils.py#L1691), [escala/utils.py:1352](escala/utils.py#L1352), [ponto/turnos.py:716](ponto/turnos.py#L716), [escala/services/leitor_celula.py:549](escala/services/leitor_celula.py#L549)

Acrescentei o teste pela mesma porta da c11, com a folga parcial e outra parcial furada. A regra (iii) dá `adesao_zero`, com 1 dia previsto e 1 furo. A alteração ficou no teste. [folha/tests/test_causas.py:833](folha/tests/test_causas.py#L833), [folha/causas.py:160](folha/causas.py#L160)

Na prova em memória, a asserção passou com a base. O mutante remove `minutos_realizados > 0` da alternativa que aceita célula com hora. Com ele, a mesma asserção falhou com `falta_real`, 2 dias previstos e 2 furos. O `TestCase` completo pelo vigia e o recorte ficam [nao verificado]. [folha/causas.py:51](folha/causas.py#L51), [folha/tests/test_causas.py:845](folha/tests/test_causas.py#L845)

## 16/12 20:10 · sessao f6d9a19def2f · O10D-EFEITO-PERMUTA-1612-2008 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se a carta fica em Ausencia com filtro na origem ou em registro documental próprio | onde: app/ponto/services/fechamento.py:911

**Não existe efeito neutro no cadastro.** O catálogo e `TipoAusencia` oferecem só `abona`, `desconta` e `suprime`. `bloqueia_ponto=False` deixa a carta fora do aviso de batida. As células trocadas gravam o dia cedido como folga e o assumido como trabalho. (`app/ponto/catalogo/ausencias.py:44,326`, `app/ponto/models.py:575,589`, `app/ponto/services/aviso_da_batida.py:79`, `app/ponto/portas/celula.py:865`)

**Carta aprovada com um quarto efeito hipotético `neutro`, `parcial=False` e leitores intactos**

| Leitor | Dia cedido | Dia assumido | Linha que decide |
|---|---|---|---|
| Precedência | **Sim.** `permuta` ganha da folga na faixa `atestado`. | **Sim.** Ganha do trabalho. O campo `era_dia_previsto` continua vindo da célula. | `app/ponto/precedencia.py:46,79,363,381,396–407` |
| Grade | **Sim.** Troca `folga` por `ausencia`. | **Sim.** Troca `trabalho` por `ausencia`. Nos dois dias limpa células e órfãs. | `app/escala/utils.py:1310,1332–1345,1379–1381` |
| Fechamento | **Não** no previsto do motor, que já era folga. | **Sim.** O quarto valor cai no `!= DESCONTA` e retira o dia do previsto do motor. | `app/ponto/services/fechamento.py:904–912,940–943` |
| Abono pela grade | **Não** em minutos de abono numa folga com zero previsto. | **Sim**, se faltar realizado. `tipo_dia='ausencia'` abona a diferença entre previsto e realizado, inclusive com efeito `neutro`. | `app/ponto/services/dia_pago.py:422–436`, `app/ponto/services/fechamento.py:1306–1310` |
| Exportação 8792 e 8932 | **Não** com `neutro`. `desconta` entra na 8792 e `abona` entra na 8932. | **Não** com `neutro`. As duas rubricas usam o mesmo filtro por tipo e aprovação, sem testar o previsto da célula. | `app/folha/export.py:87–92,169–181,193–205` |
| `efeito_ausencia` | **Não** diretamente. | **Não** diretamente. Só `ABONA` justifica e só `SUPRIME` retira o previsto neste serviço. O mapa escolhe uma carta por dia antes desse teste e pode encobrir outra ausência se houver sobreposição. | `app/ponto/services/efeito_ausencia.py:48–65`, `app/ponto/turnos.py:2832–2833,2897–2899,2925–2927` |
| Crédito parcial | **Não.** | **Não.** Exige tipo pago e cobertura parcial. | `app/ponto/services/credito_parcial.py:29–31` |
| Motor, pela alimentação do fechamento | **Não** no ramo de falta, abono e DSR, pois o dia já era folga. | **Sim.** Recebe o previsto filtrado e deixa de apurar falta nesse dia se estiver sem trabalho. | `app/ponto/services/fechamento.py:942–951`, `app/ponto/motor_calculo_v2.py:2888–2904` |
| Espelho/PDF | **Sim.** Muda ícone e palavra do dia. | **Sim.** Mesma regra. O quarto efeito cai em `ABONADO` e a palavra sai com “(abonado)”. | `app/ponto/services/espelho.py:325–331,868–873,895`, `app/ponto/services/dia_decidido.py:278,403–404,479–482,523–528`, `app/relatorios/pdf_espelho.py:625–626` |
| Lâmpadas, aviso e pergunta | **Não** há lâmpada a mudar na folga sem marcos. **Não** há novo aviso nem cobrança normal de furo. | **Sim** nas lâmpadas e na pergunta. A ata dispensa marcos apagados e a cobertura integral pode calar a cobrança. **Não** há novo aviso ao registrar a batida. | `app/ponto/services/cartorio.py:872–884`, `app/chamados/juizes.py:522,544–546`, `app/chamados/services/materializacao.py:83–87`, `app/ponto/services/aviso_da_batida.py:79` |

**Divergência.** Semente, catálogo e faixa não neutralizam a carta. A precedência inclui toda ausência não rejeitada e a cobertura da folha inclui toda aprovada. `FORA_DO_8932` resolve só essa rubrica. Para manter a carta em `Ausencia`, é preciso autorizar a exclusão na origem dos fatos do dia e na cobertura que alimenta a folha, hoje protegida pelo aval. (`x_aval.txt:1`, `app/ponto/precedencia.py:273–279,381`, `app/ponto/turnos.py:2613–2616,2897`, `app/ponto/services/fechamento.py:894`, `app/folha/export.py:198`)

**Pergunta.** A carta deve **(a)** ficar em `Ausencia`, autorizando o filtro documental nos pontos de origem que alimentam jornada, folha e cobrança, ou **(b)** ir para um registro documental próprio, revendo a exigência de `Ausencia.tipo='permuta'`? (`x_aval.txt:1`, `app/ponto/precedencia.py:381`, `app/ponto/turnos.py:2613–2616`)

**Menor encaixe se for (a).** Além do filtro, acrescentar o efeito em `TipoAusencia.EFEITO_CHOICES` e `permuta` em `Ausencia.TIPO_CHOICES`. Incluir `permuta` no catálogo de fallback e no cadastro ativo por nova migration com `AlterField` para os dois campos e semente `RunPython` idempotente após a `0080`. O encaixe da carta é dia único, anexo obrigatório, sem bloqueio e sem parcial. O agrupamento do catálogo também precisa de rótulo próprio, pois hoje todo efeito diferente de `abona` aparece como “desconta ou suprime”. (`app/ponto/models.py:575–592,604,665,753`, `app/ponto/catalogo/ausencias.py:87,278,314–323`, `app/ponto/migrations/0052_seed_tipoausencia.py:30–47`, `app/ponto/migrations/0070_alter_ausencia_tipo.py:19`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:4`)

Mudam as asserções dos três efeitos, da partição e dos grupos em `app/ponto/tests/test_catalogo_ausencias.py:18,39,56`, e a fábrica da O10-D em `app/ponto/tests/test_o10d_permuta_reciproca.py:75`, que hoje herda carta `declaracao` em espera de `app/ponto/tests/test_o10b_editar_dia_troca.py:106`. Os selos de paridade dos choices, da semente e da API já enumeram suas fontes e devem passar com o cadastro novo. (`app/ponto/tests/test_catalogo_ausencias.py:10–16`, `app/ponto/tests/test_cadastro_tipo.py:14–18`, `app/api/tests/test_api_ausencias_tipos.py:46–51`)

Hash Git, execução dos testes e efeito observado em produção [nao verificado]. [nao verificado]

**CENSO FECHADO deste ponto**

leitores:

- app/ponto/catalogo/ausencias.py:267,293 e app/ponto/models.py:854 — efeito vigente
- app/ponto/turnos.py:2608,2651,2832,2897 e app/ponto/precedencia.py:79,381 — cobertura e precedência
- app/escala/utils.py:1310 e app/escala/services/leitor_celula.py:525,541 — grade e ata
- app/ponto/services/ausencia.py:176 e app/ponto/services/fechamento.py:904,1307 — insumo e fechamento
- app/ponto/services/dia_pago.py:430 e app/folha/export.py:140,169,193 — abono de grade e rubricas
- app/ponto/services/efeito_ausencia.py:48,59 e app/ponto/services/credito_parcial.py:30 — efeitos e crédito
- app/ponto/motor_calculo_v2.py:1187,2888 — pontualidade, falta, abono e DSR
- app/ponto/services/espelho.py:597,603,326,1114 e app/ponto/services/dia_decidido.py:403,523 — espelho e palavra
- app/ponto/services/aviso_da_batida.py:79, app/ponto/services/cartorio.py:872, app/chamados/juizes.py:522,544 e app/chamados/services/materializacao.py:83 — aviso, lâmpadas e pergunta

escritores:

- app/ponto/migrations/0052_seed_tipoausencia.py:33 e app/ponto/services/ausencia.py:1957,1959 — semente e cadastro
- app/ponto/services/ausencia.py:666,776,1132 e app/ponto/tests/test_o10b_editar_dia_troca.py:107 — cartas e aprovação
- app/ponto/portas/celula.py:731,740,867,1161 — células trocadas
- app/ponto/services/cartorio.py:773,880,2183,2386 e app/ponto/portas/celula.py:1742,1757 — ata, lâmpadas e precedência
- app/ponto/services/fechamento.py:1386 e app/ponto/services/dia_pago.py:395 — fechamento e lavratura por dia

## 16/12 20:09 · sessao fd8cc7f5538d · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e os mutantes, seguido do opus verificador | onde: app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19

Atualizei sete arquivos de teste do censo para `responder_no_app` por instância. Na revalidação, a oferta é `False` no plano inicial e `True` sob a trava. O dublê de `consulta_do_app` ficou no teste que prova a ausência da segunda leitura. Isolei também o teste do relógio padrão com os mesmos dublês do caso vizinho. A contagem dos asserts do selo conferiu. [backfill](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:143) · [consulta](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_degrau_dono_e_porta.py:283) · [selo](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e4c_f5_duble_conforme.py:89) [nao verificado]

Os casos de formato falharam na base e passaram na candidata. A rodada ampliada passou **218 testes em memória**, com um substituto de `freezegun` para o relógio do backfill e as classes ORM fora da execução. [relógio](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:41) · [esquema](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_c8b_sem_banco.py:107) · [matriz](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_portas_tarefa.py:767) [nao verificado]

- **Ignorar a oferta no backfill** fez o plano devolver `[30, 31]` em vez de `[31]` e reabrir o credor na revalidação. [plano](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251) · [revalidação](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:150)
- **Propagar a oferta para todas as instâncias do dia** fez o plano devolver `[]` em vez de `[31]`. [asserção](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251)
- **Retirar a exceção de `absorcao_rejeitada`** produziu `sem_porta_de_sistema:responder/colaborador` em vez de `reabrir_credor`. [asserção](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:277)
- **Retirar a publicação da chave e preservar o cálculo da rota** fez cair as asserções de formato. [instâncias](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_portas_v6_sem_banco.py:53) · [esquema](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_c8b_sem_banco.py:107)

Suíte completa, ORM e produção [nao verificado]. [nao verificado]

## 16/12 20:03 · sessao 07a97ae8a42c · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e mutantes, depois Opus verificar | onde: app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376

Os cinco testes novos passaram na candidata e falharam por asserção na base `7b1c25fb4cb7303054ece6493a2beb6b329a0f91`. Os quatro mutantes falharam nos testes correspondentes. Também passaram 54 testes das catracas em memória. Suíte Django com banco, concorrência em PostgreSQL e efeito em produção [nao verificado]. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376` · `app/core/tests/test_medida_turno_do_par.py:492` · `app/ponto/tests/test_contract_no_batida_date.py:465`

| Decisão | Causa, cura e leitores | Motivo do RED |
|---|---|---|
| B1 | A classificação já excluía A sem código, mas o selo ainda contava sua HE desconhecida. A medição e a recusa das portas agora leem o mesmo critério. POST e `--aplicar` emitiram somente B com `0150=50` e uma pauta de A. Com código em A, as duas portas emitiram zero TXT. `app/folha/export.py:986` · `app/folha/porta_export.py:576` · `app/folha/porta_export.py:1579` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` | A reaparece em `sem_medida_he` e torna o selo vermelho. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376` |
| B3 | A conferência de emissão barrava o ensaio. O ensaio valida o layout e gera um `NOVO` com `0150=50` por empresa entregue ou paga, com zero registros novos. O comparador continua lendo o vigente e `--aplicar` continua vetando essas competências na fatia elegível. `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/folha/management/commands/regerar_txt_dominio.py:169` · `app/folha/export.py:743` | Saem zero arquivos em vez de dois, um para cada competência da fixture. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:403` |
| B4 | O rollback da emissão levava a pauta junto. POST e comando agora chamam o escritor existente depois de encerrar a transação da emissão. O comando relata o `OSError` por empresa, segue o lote e relança o primeiro erro ao final. Os testes preservaram 8 h no mensal e na diária, uma raiz com motivo, duas batidas e uma escala. A empresa seguinte emitiu. `app/folha/views.py:127` · `app/folha/porta_export.py:1539` · `app/folha/management/commands/regerar_txt_dominio.py:82` · `app/folha/management/commands/regerar_txt_dominio.py:232` | A pauta cai de uma para zero tanto na falha de `makedirs` quanto na falha de registro pelo POST. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:431` · `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:446` |
| B4, repetição | O escritor comparava só o último bloco. Agora compara todos os blocos completos ativos da raiz. O fechamento também usa esse escritor. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92` · `app/ponto/services/fechamento.py:1218` | HE → previsto → mesma HE volta a gerar três blocos em vez de dois. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:473` |

**Mutantes contra a candidata**

B1, medir todos os elegíveis classificados. `app/folha/porta_export.py:575`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -575,6 +575,5 @@
     ids_classificados = {it['colaborador_id'] for it in itens}
-    ids_impedidos = {it['colaborador_id'] for it in itens if it['motivo'] in _IMPEDIMENTOS_INDEPENDENTES_DO_TXT}
     sem_medida_he.extend({'colab': cid, 'motivo': 'sem fechamento para a classificação'}
                          for cid in sorted(elegiveis_he - ids_classificados))
-    ids_a_medir = (elegiveis_he & ids_classificados) - ids_impedidos
+    ids_a_medir = elegiveis_he & ids_classificados
     dias_elegiveis_he = {}
```

B3, voltar a conferir a emissão no ensaio. `app/folha/management/commands/regerar_txt_dominio.py:172`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -172,4 +172,3 @@
                         break
-                if linhas and o['aplicar']:
-                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=True)
+                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                     if recusa:
```

B4, publicar o aviso dentro da transação da emissão. `app/folha/porta_export.py:1543`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1543,7 +1543,7 @@
     avisos = {}
-    try:
-        with transaction.atomic():
+    with transaction.atomic():
+        try:
             yield avisos
-    finally:
-        if avisos:
-            publicar_avisos_consulta_do_txt(empresa_id, mes, ano, avisos, elegiveis)
+        finally:
+            if avisos:
+                publicar_avisos_consulta_do_txt(empresa_id, mes, ano, avisos, elegiveis)
```

B4, comparar só o último bloco. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:100`

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -99,3 +99,3 @@
             cabeca_antiga = f'{chave}. Motivo: {motivo}. {fecho}'
-            for bloco in blocos:
+            for bloco in blocos[-1:]:
                 if any(cancelado_em is not None for _, cancelado_em in bloco):
```

## 16/12 20:03 · sessao 974ffe4dd4a3 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir o RED, os mutantes e os testes de formato | onde: app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19

A tarefa publica `responder_no_app` por instância e usa esse campo para atribuir a porta ao colaborador. O backfill lê a oferta publicada em ambos os planejamentos. A instância com `absorcao_rejeitada` continua candidata a `reabrir_credor`, mesmo quando a tarefa exibe `Responder`. Retirei `LavrarFuroSemCanalRotulosTest` e seu import de `StringIO`. `app/chamados/services/tarefa_do_dia.py:815` `app/chamados/management/commands/backfill_fio_morto_e4b.py:90,447,532` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:183`

**RED observado em memória**

- Na base, a consulta injetada interrompeu o plano. Com a cura, o plano terminou com apenas a irmã do histórico em `reabrir_credor`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:241`
- Na base, a absorção rejeitada com carimbo vigente saiu como `sem_porta_de_sistema`. Com a cura, a mesma pergunta entrou em `reabrir_credor` e conservou `porta_app` com dono `colab`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:236,256`
- Os dois testes novos e os quatro controles de recusa, bang e limbo passaram. Como `freezegun` estava indisponível, usei um substituto em memória para fixar o relógio dos controles antigos. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:86,93,160,172,241,256`

**Testes de formato preservados** [nao verificado]

| Teste ou dublê | Valor esperado com a publicação nova | [nao verificado]
|---|---|
| Dublê em `test_backfill_ato_do_dia_rotulos.py:19`, usado nos testes das linhas 41, 113 e 145 | `True` na oferta simulada. Na revalidação, `False` no plano inicial e `True` sob trava. | [nao verificado]
| Comparações em `test_e3_portas_v6_sem_banco.py:53,83,95` | `responder_no_app=False` nas instâncias comparadas. As asserções anteriores de rota e dono passaram. |
| Esquema em `test_e3_c8b_sem_banco.py:107` | Incluir a chave `responder_no_app`. |
| Comparações em `test_e3_portas_tarefa.py:550,767` | `True` na linha 550 e `False` na linha 767. As duas matrizes passaram com esses valores acrescentados aos esperados apenas em memória. |
| Dublês em `test_e4b_classe_e_memoria.py:618` e `test_e4b_c4_orm_protocolo.py:115` | `False`. Os dois casos passaram com a leitura da chave ausente como falsa. |

O recorte ampliado registrou 14 falhas de formato, contando subtestes, e dois erros de importação por Django indisponível. Suíte completa, ORM e produção [nao verificado]. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19` `app/chamados/tests/test_e3_portas_v6_sem_banco.py:53,83,95` `app/chamados/tests/test_e3_c8b_sem_banco.py:107` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:287` `app/chamados/tests/test_e3_portas_tarefa.py:21`

**Mutantes executados em memória**

1. O backfill ignora a oferta publicada. `test_plano_usa_oferta_da_instancia_sem_segunda_consulta` falhou com `[30, 31]` em vez de `[31]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -91,7 +91,7 @@
     # A oferta da tarefa substitui a reabertura quando o escritor pode receber a resposta.
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if i.get('responder_no_app') and i['razao'] != 'absorcao_rejeitada'
+        if False
     }
     atos, pids, humanos = [], {}, []
     for p in (PerguntaDisputa.objects.filter(disputa__colaborador=colab, data_evento=dia)
```

2. A oferta vale para o dia inteiro. `test_plano_usa_oferta_da_instancia_sem_segunda_consulta` falhou com `[]` em vez de `[31]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -818,6 +818,8 @@
             any(a['acao'] == RESPONDER and a['de'] == COLABORADOR for a in i['acoes'])
         )
     colab_tem_porta = any(i['responder_no_app'] for i in out['instancias'])
+    for i in out['instancias']:
+        i['responder_no_app'] = colab_tem_porta
     terminais = alimentacao.get('ancoras_terminais', ())
     admin_alcancavel = [
         (a, i['pergunta_id']) for i in out['instancias'] for a in i['acoes']
```

3. O backfill ignora `absorcao_rejeitada`. `test_absorcao_rejeitada_com_carimbo_vigente_continua_no_plano` falhou com `sem_porta_de_sistema:responder/colaborador` em vez de `reabrir_credor`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:277`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -91,7 +91,7 @@
     # A oferta da tarefa substitui a reabertura quando o escritor pode receber a resposta.
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if i.get('responder_no_app') and i['razao'] != 'absorcao_rejeitada'
+        if i.get('responder_no_app')
     }
     atos, pids, humanos = [], {}, []
     for p in (PerguntaDisputa.objects.filter(disputa__colaborador=colab, data_evento=dia)
```

## 16/12 20:02 · sessao 70d9e355b093 · O10D-RESPOSTAS-V2-1612-2000 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o efeito da carta permuta na jornada e na folha | onde: x_aval.txt:4

**1. As duas divergências anteriores ficaram respondidas.** As quatro cartas ficam fora da regra (2) e passam por validação própria. A fatia 1 fecha com RED e recusa na fonte, a tela do admin fica na fatia 2 e o app nativo fica fora da obra. Mesmo dia já é recusado. Falta acertar a mensagem, a docstring, o teste e o BACKLOG da cópia. (x_confere_anterior.md:1, x_aval.txt:3–5, app/ponto/portas/celula.py:1068,1096, app/ponto/tests/test_o10d_permuta_reciproca.py:323, app/docs/BACKLOG.md:2780)

**2. Tipo gravado.** A cópia não define `Ausencia.tipo='permuta'`. `troca_turno` é de `Justificativa`, inclusive no contrato da API. Nos testes, `_cartas` chama a fábrica da O10-B, que grava as quatro como `declaracao`, `aguardando_decisao`, em nome do admin de teste. A porta recebe os registros prontos. O par simples exige documento e recusa rejeitadas, sem exigir tipo nem aprovação. O10-C-SOLO prevê dois anexos fornecidos pelo admin. Tipo ativo e cartas em produção [nao verificado]. (app/ponto/models.py:130,665, app/ponto/catalogo/ausencias.py:87, app/api/views.py:1959,2001, app/ponto/tests/test_o10d_permuta_reciproca.py:45,75, app/ponto/tests/test_o10b_editar_dia_troca.py:106, app/ponto/portas/celula.py:838,851,1104, app/docs/PROMPTS.md:1907)

O menor caminho para um `Ausencia.tipo` novo é cadastrar `permuta` ativo, de dia único e com anexo obrigatório. O cadastro vivo dispensa migration de esquema e mudança de `choices`. Para distribuir o tipo de forma versionada, acrescente a semente e uma migration de dados. Se alterar os `choices` estáticos, registre também o `AlterField`. Esse encaixe é técnico. O efeito exige lei: `abona` entra no fechamento e na rubrica 8932, `desconta` entra como falta e `suprime` retira o previsto. Mesmo com `bloqueia_ponto=False`, a precedência padrão classifica o tipo novo na faixa de atestado. (app/ponto/models.py:575,753, app/ponto/views_tipos_ausencia.py:64,94, app/ponto/catalogo/ausencias.py:267, app/ponto/services/ausencia.py:381,610, app/ponto/migrations/0052_seed_tipoausencia.py:30, app/ponto/migrations/0070_alter_ausencia_tipo.py:19, app/ponto/services/fechamento.py:904, app/folha/export.py:169,193, app/ponto/precedencia.py:76,381, CLAUDE.md:193–201)

**Divergência.** A carta `permuta` aprovada deve **(a)** servir só de prova, sem efeito na jornada ou folha, ou **(b)** abonar o dia como ausência aprovada, inclusive na 8932? (x_aval.txt:4, app/docs/PROMPTS.md:2015, app/ponto/models.py:575, app/folha/export.py:193)

**3. Regra (2).** O juiz existente resolve: consultar as quatro células, excluir os quatro IDs e usar `esta_aberta` para as duas esperas, além de `aprovada`. A consulta já descarta rejeitadas e devolve as linhas para avisar colaborador, dia, tipo e status. Na cópia, ela só consulta os dias assumidos e projeta o tipo. Pelo aval, atestado aprovado no dia cedido também barra. A L-089 trata do efeito da ausência no dia previsto e é compatível com essa recusa. (x_aval.txt:4, app/ponto/portas/celula.py:1015, app/ponto/turnos.py:2972, app/ponto/models.py:715, app/ponto/services/ausencia.py:1030, app/docs/LEIS.md:123)

**4. Avisos e testes.** Hoje a recíproca lista **sem documento → rejeitada** e aceita espera com anexo. O par simples verifica **rejeitada → sem documento**. Para a recíproca, o encaixe é acumular **espera** (“carta da permuta ainda nao aprovada pelo DP”) **→ sem documento → rejeitada**, antes da primeira escrita. Usam `declaracao` em espera como sucesso os testes G01–G03, o de ordem das travas e o de pós-commit da O10-D, além dos testes de par simples na O10-B. (x_aval.txt:4, app/ponto/portas/celula.py:851,1130, app/ponto/tests/test_o10d_permuta_reciproca.py:130,150,162,379,477, app/ponto/tests/test_o10b_editar_dia_troca.py:106,146,239)

**5. Lei viva.** Nos trechos lidos, juiz único, escrita pela porta e `!` de escala são compatíveis com a entrega. A L-111 trata de função que perdeu o último chamador. O corte da recusa administrativa trata de criar, editar e aprovar ausência. O literal integral de 09/11 [nao verificado]. (CLAUDE.md:126,189, app/docs/LEIS.md:60,139, .claude/skills/cura-e-selos/SKILL.md:23, app/docs/CORTES.md:497,597)

**CENSO FECHADO da cura**

leitores:

- app/ponto/portas/celula.py:1015,1104,1147 — sobreposição, cartas e repetição do ato
- app/ponto/turnos.py:2931,2950 e app/ponto/models.py:715 — cobertura, interseção e estado
- app/ponto/catalogo/ausencias.py:267, app/api/views.py:1823 e app/ponto/forms.py:61 — tipo vigente
- app/ponto/precedencia.py:381, app/escala/utils.py:1310, app/ponto/services/fechamento.py:904, app/folha/export.py:193 e app/ponto/services/aviso_da_batida.py:79 — efeitos do tipo
- app/ponto/tests/test_o10d_permuta_reciproca.py:83 — chamador da recíproca na cópia

escritores:

- app/ponto/services/ausencia.py:666,1091,1946 — criação, estado e cadastro de tipo
- app/ponto/tests/test_o10b_editar_dia_troca.py:106 — cartas dos testes
- app/ponto/portas/celula.py:1161,867,731 — duas trocas e quatro edições pela porta
- app/ponto/portas/celula.py:743,878,1168,1182 — trilhas e avisos

## 16/12 20:01 · sessao aef00f935758 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs pelas portas e a suíte, depois conferir com o opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:32

- **A1.** O feriado simples era condição para manter o marco após o `sim`. Com janela vigente, base e ponta agora usam as 07h antes e depois da decisão em dia comum. Em memória, T ficou em 1.020 min, a base ficou em 660 min, a pendência caiu de 360 para zero e a HE passou de 0/0 para 120/240. O mutante voltou a pagar 120/180. O controle em feriado simples passou. A publicação alimenta o Espelho e a Gestão, cujo `sim` dispara a relavra. `app/ponto/motor_calculo_v2.py:3399` · `app/ponto/motor_calculo_v2.py:2147` · `app/ponto/services/espelho.py:430` · `app/ponto/services/gestao_he.py:426` · `app/ponto/portas/he.py:255`
- **A2.** O par fechado das 12h–16h escondia o aberto das 05h porque o fechamento consultava só o último turno. A borda agora cruza todos os `Turno.aberto` julgados com o dia financeiro da fatia. Em memória, a apuração manteve 4 h e entregou as três marcas ao ramo que veta a lavra e chama a Pauta. O mutante entregou zero marcas. O teste do POST exige zero processados, 4 h preservadas no mensal e na diária e uma pauta com as três marcas. `app/ponto/services/fechamento.py:602` · `app/ponto/services/fechamento.py:649` · `app/ponto/services/fechamento.py:1200` · `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:64`
- **A3.** A dupla distância apagava o C9 no juiz. O caminho elegível agora sinaliza pelo teto declarado, e a L-084 continua afastando a janela no motor. Em memória, o par 15h–11h fechou com C9 960/1.200, T 1.200 e HE 0/0. O mutante fechou sem C9. Os controles no teto, no ciclo 6x1 e na competência 10 passaram. O motor usa o sinal para reter a HE automática e a lista de teto lê o mesmo C9. `app/ponto/turnos.py:61` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1890` · `app/ponto/motor_calculo_v2.py:2182` · `app/ponto/services/teto_na_lista.py:93` · `app/ponto/tests/test_par_pelo_turno_v6_volta17.py:11`

**Verificação local.** Passaram 25 casos em memória com dublês e 54 testes de análise estática. Os três mutantes abaixo foram aplicados individualmente em memória e cada um fez falhar apenas seu caso. Execução dos testes A1 e A2 pelas portas Django, suíte inteira e certificação pelo Code e pelo opus [nao verificado]. O Python disponível não carrega `django.test`. `app/ponto/tests/test_par_pelo_turno_fronteira.py:63` · `app/ponto/tests/test_contract_no_batida_date.py:466` · `app/core/tests/test_medida_turno_do_par.py:511` · `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:5`

**A1 — restaura a condição de feriado simples**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3398,14 +3398,16 @@ class Motor12x36(MotorBase):
                 periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True)
             marco_da_ponta = _s_he
             if (periodo.c9 is not None and _s_he == periodo.saida
-                    and (periodo.he_retida_c9 or autorizado)
                     and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None)):
                 from ponto.janela_he import marco_de_saida
 
                 c9 = periodo.c9
-                marco_da_ponta = marco_de_saida(
-                    periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if janela:
+                feriado_simples = (janela and self.eh_feriado(dia_decisao)
+                                   and not self._feriado_dobra_no_dia(dia_decisao))
+                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                    marco_da_ponta = marco_de_saida(
+                        periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
+                if feriado_simples:
                     _s_he = marco_da_ponta
             e_base = min(e, periodo.saida)
             s_base = min(max(_s_he, e_base), periodo.saida)
```

**A2 — volta a consultar só o último turno**

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -599,13 +599,12 @@ def apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas, montar_motor, *
                     if elegivel:
                         creditados = (*r_fatia.periodos, *r_fatia.periodos_ft)
                         periodos_he.extend(creditados)
-                        entradas_abertas = {t.entrada.timestamp for t in turnos_da_fatia if t.aberto}
-                        if entradas_abertas:
+                        if turnos_da_fatia and turnos_da_fatia[-1].aberto:
+                            entrada_aberta = turnos_da_fatia[-1].entrada.timestamp
                             dias_pendentes = {
                                 r_fatia.dia_da_jornada[id(p)] for p in creditados
-                                if p.turno_aberto and p.entrada in entradas_abertas
-                                and dias_civis[p.entrada] > fatia_fim
-                                and r_fatia.dia_da_jornada[id(p)] in _dias_da_fatia
+                                if p.turno_aberto and p.entrada == entrada_aberta
+                                and dias_civis[entrada_aberta] > fatia_fim
                                 and motor.eh_feriado(r_fatia.dia_da_jornada[id(p)])
                             }
                             if dias_pendentes:
```

**A3 — repõe a dupla distância no sinalizador**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -63,7 +63,12 @@ def _sinalizar_teto_do_par(entrada, saida, marcos, data_turno):
     vao_s = (saida.timestamp - entrada.timestamp).total_seconds()
     if not declarado or vao_s <= teto_s:
         return
+    from ponto.motor_calculo_v2 import MotorBase
+
     hi, hf = marcos[:2]
+    if (_dist_marco(entrada.timestamp, [hi]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN
+            and _dist_marco(saida.timestamp, [hf]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN):
+        return
     saida._c9_fechado = {
         'data_turno': data_turno, 'entrada': entrada, 'saida': saida, 'hi': hi, 'hf': hf,
         'teto_min': teto_s / 60, 'vao_min': vao_s / 60, 'estado': 'fechado_acima_do_teto',
```

## 16/12 19:58 · sessao 74b4fba17b5d · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code e opus verificarem B2 | onde: app/folha/management/commands/lavrar_retrato_folha.py:80

- **B2, paga sem TXT.** Na base, um único elegível acionava o veto para toda a empresa. Agora, sob a trava da Empresa, o comando consulta o mesmo juiz por colaborador, reaproveita as linhas gravadas dos elegíveis e atualiza as demais. Se essas demais linhas já estiverem iguais, a rodada pula a escrita e conserva `lavrado_em`. `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/ponto/services/fechamento.py:2190`
- **Exportada.** Na fatia da PAR, o veto continua integral, inclusive na empresa mista. Fora da fatia, vale a lavra legada prevista na matriz da base. `app/folha/management/commands/lavrar_retrato_folha.py:83` · `app/ponto/tests/test_par_pelo_turno_acervo.py:373`
- **Leitores e chamada.** `montar_linhas` lê a fonte do retrato, a tela consulta o gravado e o cron chama o mesmo comando com `--apply`. `app/folha/retrato_folha.py:1215` · `app/folha/views_retrato.py:194` · `app/config/crons.py:1769`
- **RED em memória, com relógio fixo.** A base e o mutante falharam na mesma asserção, pois B ficou com motivo vazio. A candidata preservou o JSON de A byte a byte, gravou uma única linha de B com `furo_espelho` e fez zero escritas na segunda rodada e nos dois controles. Passaram 35 testes sem banco. `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:87` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:200` · `app/folha/tests/test_os6_botao_do_dia_c5.py:39`

Suíte Django com banco, concorrência real e efeito em produção [nao verificado]. [nao verificado]

**Mutante B2.** A condição volta a enviar a competência paga ao `continue` da empresa inteira. `app/folha/management/commands/lavrar_retrato_folha.py:85`

```diff
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -82,7 +82,7 @@
                     _elegiveis = {str(cid) for cid in colaboradores_com_fatia_he_por_jornada(_emp, _m, _an)}
                     if _elegiveis:
                         _marcos = marcos_da_competencia(_emp.pk, _m, _an)
-                        if _marcos['exportada']:
+                        if _marcos['exportada'] or _marcos['paga']:
                             self.stdout.write('emp%s %02d/%s: competência entregue ou paga' % (_emp.pk, _m, _an))
                             continue
                         if _marcos['paga']:
```

## 16/12 19:52 · sessao d51834a2a509 · API-RETIDOS-ROTULO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: publicar a oferta por pergunta na tarefa e conferir o veto de resposta | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94

**BLOQUEIO**

1. **A oferta ainda depende de uma segunda leitura.** A c3 corrigiu o caso estável: na sonda, A pendente ficou fora da reabertura e B, no histórico do mesmo dia, continuou candidata. Mas o backfill repete a seleção que a tarefa já fez. Injetei falha em `consulta_do_app`: no plano, abortou o lote antes da reversão, inclusive para os outros dias. Sob trava, desfez o dia e encerrou com erro. A segunda leitura contraria o pedido e introduz esse caminho de falha. `x_pedido.md:24` `app/chamados/services/tarefa_do_dia.py:682,814` `app/chamados/management/commands/backfill_fio_morto_e4b.py:90,452,537,585`
2. **Uma oferta pode esconder uma reabertura mesmo quando o POST recusa.** Na sonda em memória, uma pergunta viva, sem resposta, em disputa aberta, com ausência rejeitada e carimbo de absorção ainda vigente, saiu como pendente e com `Responder`. A prévia deu `reabriria`, mas a obra a exclui. Nesse estado, o escritor comum ao app e à web veta a resposta pelo H4. A devolução do carimbo roda após o commit e pode falhar. A reabertura da main podia limpar o carimbo pela ressuscitação. Ocorrência em produção [nao verificado]. `tarefa_do_dia.py:195` `pergunta_no_app.py:106` `backfill_fio_morto_e4b.py:114` `disputa_emissao.py:1542,1659` `app/ponto/signals.py:283,299` `app/chamados/models.py:1519,1637,5052`

**CONFERÊNCIA**

- **1. Prontidão e consumidores.** O bloqueio 1 da c2 está curado. Nos três retornos, medi em memória `(fechamentos, entram_no_txt, retidos, modulo_proprio)` de `(2,1,0,1)` com rescisão como único motivo e `(3,1,1,1)` com furo junto. `bloqueios` preserva a rescisão e o copiloto e o oráculo continuam a tratá-la como ressalva. O cliente HTTP da mensageria repassa o JSON, recebe `retidos` menor onde há rescisão identificada e pode receber a frota em outra ordem. Retrato, Raio-X, PDF e `simular_folha` usam fontes próprias. `E0-FOLHA.md` descreve a ressalva. Outros consumidores externos [nao verificado]. `app/api/views_mensageria.py:220,236,273,294` `mensageria/nucleo/ferramentas.py:1247,1264,1289` `mensageria/nucleo/core_client.py:123,137,385` `eval/oraculo.py:23` `app/folha/views_retrato.py:194` `app/folha/views.py:577,845` `app/folha/management/commands/simular_folha.py:152` `app/docs/E0-FOLHA.md:60`
- **2. `pids` e `atos`.** `ato_do_dia` monta os dois e `handle` guarda e substitui no replanejamento. O complemento só inclui o dia. Trava inicial e `_fora_da_trava` leem o inventário, que pula a chave diagnóstica. As sementes leem `materializar` e o executor despacha pelos atos e seus IDs. Só recusa comum imprime `RECUSA-REABRIR` em LISTA e DRY, sem despacho ou reversão do dia. No misto que sondei, A ficou fora, B entrou em `reabrir_credor`, a recusa ficou no diagnóstico e `perguntar` permaneceu. A reversão registra atos previstos. `DIA`, `LIMBO`, `BANG`, `DIFF`, `RESUMO` e `LEI-FALTA` leem o plano ou seu resultado. `backfill_fio_morto_e4b.py:85,143,216,295,302,348,357,452,494,537,638,666`
- **3–4. Porta, segunda rodada e vetos.** A oferta exige `Responder/colaborador` e a própria pergunta pendente em disputa aberta. POST direto pelo dono consulta C6 e as guardas da resposta. Na sonda, o primeiro APPLY reabriu e o segundo ficou com plano vazio. A reabertura de outro candidato ainda pode atingir perguntas do mesmo credor. No plano, a prioridade segue lista sem resposta → limbo → bang do credor → entrega → ato. Sob trava, vêm empresa e entrega, competência efetiva no APPLY, limbo e bang. A obra agora sai por falta de ato antes de conferir o inventário do replanejamento. Veto já visto barra inclusive o dia misto. Dia que deixou de ser executável perde a releitura de veto superveniente. `tarefa_do_dia.py:814` `pergunta_no_app.py:106` `app/api/views.py:2589,2607` `disputa_emissao.py:1948,1987` `test_e4b_classe_e_memoria.py:763` `backfill_fio_morto_e4b.py:458,502,520,529,537,543`
- **5–7. Furo, testes e autoridades.** O rótulo novo descreve células únicas por colaborador-dia, `furo/cobrado` de empresas ativas, inclusive diagnóstico. O total é o subconjunto sem rota. Testes conferem stdout e o cron o registra. Parser operacional [nao verificado]. A c4 ajusta o dublê ao contrato e a c5 confere com os 128 asserts medidos. O teste antigo trocou `segue_sem_porta` por diagnóstico para a recusa de plano, conforme a decisão da c3. A recusa durante o ato conserva a cobrança em teste próprio. O limbo conserva a cobrança e ganha mensagem específica. Sem novo escritor persistente no diff. A derivação paralela é a oferta do app do bloqueio 1. `furo_sem_canal.py:65,82,105` `app/escala/models.py:1975` `lavrar_furo_sem_canal.py:33,50` `app/config/crons.py:570,2027` `test_e3_degrau_dono_e_porta.py:463` `tarefa_do_dia.py:46,814` `test_e4b_c4_orm_protocolo.py:115` `test_e4c_f5_duble_conforme.py:36` `test_e4b_classe_e_memoria.py:775,784,1013`

**FILA**

1. **Foto parcial.** A identidade fecha nas fotos por subtração. Foto antiga sem motivos mantém `retidos=den−num`. Na parcial que sondei, a rescisão ausente ficou em `retidos` e a ressalva da IA zerou. O total da frota só inclui empresas fotografadas. `app/api/views_mensageria.py:209,220,241,269`
2. **Furo com universo vazio.** Sem empresa ativa, o texto imprime `universo None` e a lavra usa zero. O caminho já existia. `furo_sem_canal.py:73` `lavrar_furo_sem_canal.py:35,53`
3. **Prova dos mutantes.** Em memória passaram 52 testes de classe e 13 de protocolo. `entrega_sem_assertion_ato` sobreviveu na cópia. Com o dia do dublê alinhado em memória à competência `09/2026`, morreu por `AssertionError not raised`, e `entrega_cerca_equivalente` caiu na asserção de chamada ao executor. Na cópia sem esse alinhamento, este último cai pela saída da guarda. Os testes novos fixam o relógio e a revalidação depende da sequência simulada das leituras. O anexo dá o recorte verde e cinco FAIL no RED da c2. Resultado por mutante de `x_mutantes.txt`, sobrevivência com banco, desfecho da suíte inteira e identificação Git dos hashes [nao verificado]. `test_e4b_classe_e_memoria.py:1078` `test_e4b_c4_orm_protocolo.py:164,181,362` `test_e4_backfill.py:255,259` `test_backfill_ato_do_dia_rotulos.py:146` `test_prontidao_folha_rotulos.py:64` `x_red.txt:1,2,8` [nao verificado]

## 16/12 19:51 · sessao 247b00f81f11 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueia 7 | fila 4 | proximo: restringir os vetos ao ato e à pessoa e fechar os REDs pelas portas | onde: app/folha/porta_export.py:568

Os sete vetores têm portas reais e foram montados para os laudos. O dado raspado mostra cadastros mistos em 11/12, inclusive nas empresas 2 e 3, e não confirma nenhuma das sete ocorrências exatas em produção [nao verificado]. Suíte, mutantes, impacto 11/12 e integridade dos quatro gravados [nao verificado]. `x_contagens.txt:12–19` · `x_aval.txt:3–4` · `CLAUDE.md:162–174` [nao verificado]

**A1 — BLOQUEIA se a Gestão oferece 360 min e aceita o `sim`.** Pela L-097 e pelo C9, o marco das **07h vale também no dia comum**. A leitura por par da main daria **120/180** se recebesse o par pronto. Pela porta inteira, com o teto declarado de 960, a main separa o par de 1.020 e dá **0/0 desse par**. A PAR passou a fechá-lo e a oferecer 360, mas paga **120/180** depois do `sim`. O A4 de `x_03` escolheu **120/240** para a ponta oferecida e autorizada. A cura só cobriu o feriado simples. Batidas, cadastro da janela, Gestão e POST `gestao-he/decidir/` produzem a entrada. **Cura/RED:** usar o mesmo marco na base e na ponta antes e depois do `sim`. Fixar **T1.020, base 660, pendência 360→0, HE 0/0→120/240**. Mutante restringe o marco ao feriado simples. **Motor, tabela 2, linhas 51, 53 e 56.** Literal integral do contrato v6 [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:3668` · `app/ponto/urls.py:11,17,19` · `app/colaboradores/models.py:101` · `app/ponto/portas/he.py:219–255` · `app/ponto/motor_calculo_v2.py:3393–3415` · `f14150f0b/app/ponto/turnos.py:1438–1460` · `f14150f0b/app/ponto/motor_calculo_v2.py:3151–3166` · `x_03_laco_v6_15.md:13`

**A2 — BLOQUEIA se a entrada das 05h segue aberta e pertence ao feriado da fatia.** Pela L-085 e pela herança estrita, cabe preservar a lavra e avisar o DP. O juiz existente de `turnos.py` já devolve `Turno.aberto` **por turno**. O fechamento consulta só o último e o par 12–16 cala o aviso. A main podia lavrar o parcial sem essa pauta. A PAR melhorou o controle de três marcas e deixou esta variante aberta. A entrada cabe em Batida + feriado cadastrado + botão Recalcular. **Cura/RED:** cruzar todos os abertos julgados com o dia financeiro na borda. Pelo POST, exigir **4 h no mensal, 4 h na diária, zero processados e uma pauta com as três marcas pertinentes**, mesmo com o par posterior. Mutante restaura `[-1]`. **Sem motor, nenhuma linha da tabela 2.** `app/docs/LEIS.md:119` · `app/docs/CORTES.md:666` · `app/core/urls.py:42` · `app/ponto/urls.py:11,31` · `app/ponto/turnos.py:371–375` · `app/ponto/services/fechamento.py:263,603–618,1199–1227` · `f14150f0b/app/ponto/services/fechamento.py:965–968`

**A3 — BLOQUEIA com DNA 19–07 válido e consulta respondida sem decisão.** **1.200 > 960 e ≤ 1.560**. O juiz fecha e sinaliza C9, com **HE 0/0**. A leitura herdada da L-084 afasta o próprio teto declarado quando as pontas estão a mais de 180 min. O aval de 23/11 conserva as 26 h como limite de fecho e manda sinalizar o teto declarado. As duas pontas estão a **240 min** dos marcos. Hoje esse teste afasta a janela no motor e, separadamente, apaga o C9 no juiz. A main fecha pela exceção L-084 e dá **120/360** com previsto 720. A PAR conserva esse resultado indevido sob a obrigação nova. Batida e Recalcular produzem a entrada. **Cura/RED:** corrigir `_sinalizar_teto_do_par` no caminho elegível. Cobrar **um par fechado, C9 960/1.200, T1.200 e HE 0/0**. Mutante repõe a dupla distância no sinalizador. **Sem motor, nenhuma linha da tabela 2.** `app/docs/LEIS.md:118` · `app/docs/PROMPTS.md:2852,3668` · `app/ponto/urls.py:11,31` · `app/ponto/turnos.py:61–82,113–128,1506–1570` · `app/ponto/motor_calculo_v2.py:1876–1899,2173–2191` · `f14150f0b/app/ponto/turnos.py:1438–1460` · `f14150f0b/app/ponto/motor_calculo_v2.py:3151–3166`

**B1 — BLOQUEIA se a exclusão de A independe da HE desconhecida e B está apto.** Sem código Domínio é exclusão comprovada. O selo mede A mesmo assim e veta B nas duas portas. A main exclui A da emissão e da medição por matrícula. Cadastro do colaborador, comando do selo, Gerar TXT e `regerar_txt_dominio --aplicar` alcançam a figura. **Cura/RED:** usar no selo o mesmo critério de impedimento independente já usado pelas portas. Cobrar **B `0150=50`, A ausente e um aviso de A ao DP**. Controle com A apto e sem resposta dá **zero TXT**. Mutante conta todos os classificados no selo. `app/colaboradores/views.py:1334–1341` · `app/folha/export.py:986–989` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` · `app/folha/porta_export.py:568–597,1554–1564,1603–1612` · `app/folha/views.py:146–150,195–207` · `f14150f0b/app/folha/porta_export.py:531`

**B2 — BLOQUEIA no cron de retrato com 11 paga sem TXT e empresa mista.** Pela matriz, A elegível conserva a linha e B Comercial recebe `furo_espelho`. A leitura de veto sobre a empresa inteira explica **zero atualizações** e excede o recorte do aval. A main atualiza o retrato inteiro. O cron e o `lavrar_retrato_folha --apply` têm a mesma escrita. **Cura/RED:** sob a trava da Empresa, preservar as linhas elegíveis existentes por colaborador e atualizar as demais. Cobrar **A idêntica e uma linha B com o motivo novo**. Mutante restaura o `continue` da empresa. `x_decisao_da_lei.md:5–17` · `x_aval_b_2005.txt:1` · `app/config/crons.py:1769` · `app/folha/retrato_folha.py:1215–1244` · `app/folha/management/commands/lavrar_retrato_folha.py:68–88` · `f14150f0b/app/folha/management/commands/lavrar_retrato_folha.py:72–79`

**B3 — BLOQUEIA se o ensaio válido é barrado pelo marco entregue ou pago.** O veto protege o acervo. O comando sem `--aplicar` pode comparar em arquivo, como fazia a main. A PAR chamou a conferência de emissão também no ensaio. **Cura/RED:** manter a validação de layout e chamar a conferência de emissão no `--aplicar`. Em entregue e paga, cobrar **um NOVO com `0150=50` e zero registros novos**, com controle de `--aplicar` vetado. Mutante volta a chamar a conferência no ensaio. `x_aval.txt:3` · `app/folha/management/commands/regerar_txt_dominio.py:159–185` · `app/folha/porta_export.py:1591–1605` · `f14150f0b/app/folha/management/commands/regerar_txt_dominio.py:104–123`

**B4 — BLOQUEIA se falha da emissão desfaz aviso já apurado.** `makedirs` pode reverter a pauta e interromper o lote. Exceção que escapa do `atomic` externo do POST também pode revertê-la. A main já podia abortar por disco e ainda carecia desse aviso. Hoje o escritor mantém uma raiz, mas compara só o último bloco. Repetir a mesma evidência após uma causa intermediária gera um terceiro texto. Evidência nova cabe na mesma discussão. **Cura/RED:** publicar pelo escritor existente em transação que sobreviva ao erro de emissão, conter a falha de disco por empresa e comparar blocos completos da raiz. Cobrar **8 h preservadas, uma raiz com motivo, duas batidas e uma escala**, empresa seguinte processada e **dois blocos** em HE→previsto→mesma HE. Mutantes recolocam o aviso no `atomic` da emissão ou comparam só o último bloco. `x_leis.txt:1` · `app/folha/views.py:103–105,195–209` · `app/folha/management/commands/regerar_txt_dominio.py:109–138` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–117` · `f14150f0b/app/folha/management/commands/regerar_txt_dominio.py:61`

**B1–B4 ficam fora do motor e da tabela 2.** B1/B4 compartilham classificador e escritor de aviso. B2/B3 compartilham a leitura de acervo, mas a decisão depende de quem pode **gravar** e em qual ato. **Reduzir** retira o veto por empresa no retrato misto e o veto de emissão no ensaio. Continuar com o desenho atual mantém esses vetos amplos. Redesenhar exigiria migrar os leitores e atribuir outra vez as responsabilidades de juiz, selo e lavra. O recorte do aval e MENOS-E-MAIS favorecem as curas nas fontes existentes. `app/ponto/services/fechamento.py:2185–2196` · `app/folha/porta_export.py:1528–1564` · `CLAUDE.md:175–179,208–223` · `x_aval_b_2005.txt:1`

**Fila e donos propostos.** **A-F1**, virada 10→11, **PAR / admissão por competência**. A sonda só sustenta o zero na virada das empresas observadas. **A-F2**, reentrada com foto alternante, **ESTRUTURA / Fechamento**, com alternância sob travas reais [nao verificado]. **B-F1**, datas `11` do 8792, **PAR fatia 3/5 / TXT**. O comparador ignora a data e os dois montadores leem a mesma fonte viva de faltas. Produtor da divergência [nao verificado]. **B-F2**, carimbo antes de “Nenhum evento”, **ESMERIL / Folha**, pela ordem legada do POST. `x_medida_da_virada.txt:3–27` · `app/ponto/services/fechamento.py:1379–1396` · `app/folha/export.py:215–254,851–855` · `app/folha/porta_export.py:1572–1587` · `x_casos_e_itens.md:107` · `f14150f0b/app/folha/views.py:218–239` · `CLAUDE.md:165–170`

```text
CENSO FECHADO
leitores:
- app/ponto/services/fechamento.py:263
- app/ponto/services/fechamento.py:603
- app/ponto/services/fechamento.py:2196
- app/ponto/services/espelho.py:430
- app/ponto/services/teto_na_lista.py:93
- app/ponto/portas/he.py:219
- app/folha/export.py:986
- app/folha/porta_export.py:568
- app/folha/porta_export.py:1537
- app/folha/porta_export.py:1591
- app/folha/retrato_folha.py:1215
escritores:
- app/ponto/turnos.py:61
- app/ponto/motor_calculo_v2.py:2147
- app/ponto/motor_calculo_v2.py:2173
- app/ponto/services/fechamento.py:1216
- app/ponto/services/fechamento.py:1671
- app/ponto/services/fechamento.py:1711
- app/folha/porta_export.py:1406
- app/folha/views.py:300
- app/folha/management/commands/regerar_txt_dominio.py:185
- app/folha/management/commands/regerar_txt_dominio.py:203
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61

DECISOES
1. A1–A3. Selar marco do sim, aberto por turno e C9 no juiz.
2. B1/B3/B4. Unificar impedimento do TXT, restaurar ensaio e confirmar o aviso mesmo se a emissão falhar.
3. B2. Preservar a linha elegível e atualizar a linha Comercial sob a trava da Empresa.

ARQUIVOS
- Cópia 1: app/ponto/{motor_calculo_v2.py,turnos.py,services/fechamento.py} e testes de cálculo. [nao verificado]
- Cópia 2: app/folha/{porta_export.py,views.py,management/commands/regerar_txt_dominio.py}, app/pautas/management/commands/pauta_pago_x_devido_exportada.py e testes de emissão.
- Cópia 3: app/folha/management/commands/lavrar_retrato_folha.py e testes de retrato.
- As três podem editar em paralelo com testes em arquivos distintos. A cópia 1 só chama o escritor de Pauta editado pela 2. [nao verificado]
```

## 16/12 19:50 · sessao 49bb9243bfa1 · O10D-RESPOSTAS-1612-1945 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir como a regra (2) trata as quatro cartas da própria permuta | onde: x_aval.txt:4

**1. Mesmo dia.** A porta devolve `recusada` antes de escrever. Se o chamador passar `barrados`, recebe a frase que o DP leria: “permuta no MESMO dia (d1 = d2) nao e escrita por esta porta: a celula de quem assume teria de carregar o turno do OUTRO, e o DNA so carrega o template do proprio vinculo (montar_dna, P13) -- PERGUNTA DE DESENHO (O10-D, entrega.md)”. O aval já fecha essa pergunta. A redação antiga segue na docstring, no comentário do teste que registra a falta de selo e no BACKLOG, PROMPTS e RELATO. (app/ponto/portas/celula.py:1068,1096,1180; app/ponto/tests/test_o10d_permuta_reciproca.py:323; app/docs/BACKLOG.md:2780; app/docs/PROMPTS.md:2015; app/docs/RELATO.md:9707; x_aval.txt:3)

**2. Ausências.** A guarda consulta os dois dias **assumidos** e deixa passar, por essa regra, ausências só nos dias **cedidos**. Nos assumidos, barra aprovada e os dois estados de espera, de qualquer tipo, e ignora rejeitada e os quatro IDs das cartas. A cobertura inclui dia único e intervalo fechado com as pontas. Sem fim, cobre da data em diante só para `TIPOS_EM_ABERTO`. O aviso atual dá colaborador, dia e tipos deduplicados, sem identificar o registro nem seu status. O juiz já fornece as linhas e exclui rejeitadas. `esta_aberta`, via `ABERTAS`, separa as duas esperas das aprovadas entre as linhas retornadas, sem lista nova. A classe `Ausencia` começa na linha 664. (app/ponto/portas/celula.py:1002,1015; app/ponto/turnos.py:2950,2972; app/ponto/models.py:664,693,715; app/ponto/services/ausencia.py:1030)

**3. Cartas.** Hoje as quatro ficam fora da sobreposição. A validação própria exige dia exato, inclusive contra intervalo aberto, documento e status diferente de rejeitada. Uma carta em qualquer espera passa essa validação se tiver documento e cobrir só o dia. O teste de sucesso usa `declaracao` aguardando decisão. O aval anterior registrado exige **tipo permuta aprovado**. Preservá-lo implica excluir ao menos as cartas aprovadas da própria permuta, pois, pela leitura literal de “qualquer”, elas vetariam o próprio ato. O literal anterior fora da cópia fica [nao verificado]. (app/ponto/portas/celula.py:1008,1107,1122,1130; app/ponto/tests/test_o10d_permuta_reciproca.py:75,130; app/ponto/tests/test_o10b_editar_dia_troca.py:106; app/docs/PROMPTS.md:2015; x_aval.txt:4–5)

- **Divergência das cartas.** As quatro cartas ficam fora da regra (2) em qualquer estado, com a regra própria exigindo tipo permuta aprovado **(a)**, ou só as aprovadas ficam fora e as abertas recebem o aviso da regra (2) até decisão **(b)**? Em ambas, uma carta rejeitada continua inválida como prova. (x_aval.txt:4–5; app/docs/PROMPTS.md:2015; app/ponto/portas/celula.py:1015,1130)

**4. Tela e app.** Na cópia, a única chamada externa à função é de teste. Nenhuma view, API, template ou comando pede ou grava a permuta recíproca. `pedido_id` só entra na trilha. `troca_turno` grava uma `Justificativa` de um colaborador e um turno, sem o outro lado. `/api/ausencias/` grava ausência de um colaborador. O código do app nativo fica [nao verificado]. A fatia **O10-C-SOLO**, interrompida, prevê tela administrativa para a troca de duas cartas. A **O10-D-PERMUTA-NA-TELA** foi substituída pela recíproca. (app/ponto/tests/test_o10d_permuta_reciproca.py:83; app/ponto/portas/celula.py:1172; app/api/views.py:1777,1911,1959,2001; app/templates/ponto/justificativa_form.html:44; app/docs/APP-ATESTADO.md:3; app/docs/BACKLOG.md:2780,2827; app/docs/RELATO-ARQUIVO.md:47629)

- **Divergência do pronto.** A cura fecha com o RED e a recusa na fonte, deixando a entrega nas duas interfaces para outra fatia **(a)**, ou só fecha com tela e pedido do app exibindo a mesma recusa **(b)**? O literal pede **(b)**. (x_aval.txt:5; app/ponto/portas/celula.py:1180)

**5. Lei viva.** Nas leis lidas, juiz único, escrita pela porta e `!` de escala são compatíveis com o aval. O requisito anterior de carta aprovada segue aplicável pelo registro. A regra de recusa do admin em CORTES trata de criar, editar e aprovar ausência. (app/docs/LEIS.md:60,71; CLAUDE.md:126,189; app/docs/CORTES.md:497,597; app/docs/PROMPTS.md:2015)

**CENSO FECHADO da cura**

leitores:

- app/ponto/portas/celula.py:1015 — consulta de sobreposição e montagem da recusa
- app/ponto/portas/celula.py:1104 — leitura e validação das cartas
- app/ponto/turnos.py:2931 — cobertura da carta
- app/ponto/turnos.py:2950 — sobreposições
- app/ponto/models.py:715 — estado aberto via app/ponto/services/ausencia.py:1030
- app/ponto/tests/test_o10d_permuta_reciproca.py:83 — único chamador externo encontrado na cópia

escritores:

- app/ponto/portas/celula.py:1182 — texto em `barrados`
- app/ponto/portas/celula.py:1161 — composição das duas trocas
- app/ponto/portas/celula.py:866 — cada troca delega as duas edições
- app/ponto/portas/celula.py:731 — criação e atualização das células
- app/ponto/portas/celula.py:743 — trilha da edição, da troca em app/ponto/portas/celula.py:878 e da permuta em app/ponto/portas/celula.py:1168

## 16/12 19:39 · sessao 586156a13849 · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code retargetar o mutante P1 e rodar suítes e REDs | onde: app/colaboradores/tests/test_feriado_matriz_p1.py:204

Junção aplicada na cópia sobre `f14150f0b`. A checagem de sintaxe passou nos dois arquivos da entrega. [celula.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-193247/app/ponto/portas/celula.py:644), [test_o10d_permuta_reciproca.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-193247/app/ponto/tests/test_o10d_permuta_reciproca.py:379).

**Seis conflitos resolvidos**

1. Mantive a assinatura da main em `editar_dia` e acrescentei `rabo_adiado` e `permuta_id`. A trava do colaborador continua antes da célula. `app/ponto/portas/celula.py:644`, `:709`, `:718`.
2. Conservei o contrato do Plano de Folgas com `vinculo`, `apos_julgar` e `trabalha=None`, e documentei o adiamento para atos compostos. `app/ponto/portas/celula.py:669`.
3. Mantive a emissão da folga no mesmo `atomic`. Depois dela, a edição composta entrega o par ao chamador, e a edição isolada segue pelo caminho da main. `app/ponto/portas/celula.py:762`.
4. Encaixei `_rabo_no_commit`, uma vez por colaborador, com `hoje` derivado do instante da borda. `trocar_plantao` mantém `agora` obrigatório. A permuta captura um instante para as duas trocas. `app/ponto/portas/celula.py:773`, `:795`, `:1090`, `:1160`.
5. Conservei o contrato de relógio e o adiamento documentados em `trocar_plantao`. A troca e a permuta travam os colaboradores juntos por PK, relêem as cartas sob trava por PK e travam as células existentes por `(colaborador_id, data)`. `app/ponto/portas/celula.py:808`, `:837`, `:1102`.
6. Passei o mesmo `agora` às duas edições, junto com a lista de adiamento e o identificador da permuta. `app/ponto/portas/celula.py:860`.

**REDs e mutantes**

- **Troca isolada.** O teste inverte os papéis em relação aos PKs e exige os dois donos na primeira consulta, seguidos de cartas e células. Mutante para o Code aplicar: mover a trava dos donos para depois da trava das células, reproduzindo a ordem da obra. Dividir a primeira consulta em uma por dono também deve derrubar a asserção dos dois PKs. `app/ponto/tests/test_o10d_permuta_reciproca.py:352`, `:367`, `:423`.
- **Permuta.** O teste cobre quatro células e uma ausente. Verifica o conjunto do ato antes das guardas e da primeira troca, e confere o `INSERT` no cenário ausente. Mutantes para o Code aplicar: limitar a pré-trava às células do primeiro par ou mover a trava dos dois donos para depois das guardas. `app/ponto/tests/test_o10d_permuta_reciproca.py:379`, `:410`, `:419`.

**Achado P1.** Pela leitura, o mutante preexistente `editar_perde_o_dia` altera a chamada direta de `editar_dia`, enquanto seu cenário exercita a troca. Com o adiamento, a troca passa pelo callback de `_rabo_no_commit`, fora do trecho alterado pelo mutante. O teste P1 está fora dos dois arquivos autorizados. `app/colaboradores/tests/test_feriado_matriz_p1.py:69`, `:174`, `:204`, `app/ponto/portas/celula.py:763`, `:888`.

A tentativa de rodar as suítes parou na importação de `django.core.management`. Suítes, SQL executado, REDs e mutantes **[nao verificado]**. `app/manage.py:11`.

## 16/12 19:39 · sessao 4159796f5dc5 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver divergencias ao Ronald, recuperar a matriz de 14/12 e preparar o construtor apos o pouso da PAR | onde: app/docs/RELATO.md:4606

## (a) ABSORVIDO PELA PAR

Comparei as cópias locais de `076f44eb1`, `5d599866a` e `7b1c25fb4` em leitura. Usei `git diff --no-index` nos arquivos relevantes porque as cópias vieram sem `.git`. A ancestralidade dos commits, o pouso da v6_16 e a execução dos testes ficam [nao verificado]. As referências de código abaixo são da **v6_16**, exceto onde indico `5d599866a`.

| Tentativas | O que a PAR absorveu | O que sobra para a TOLERANCIA |
|---|---|---|
| **c1–c4 — dia julgado, marcos, teto e crédito de par fechado** | A v6_16 entrega `dia_jornada` do par ao cálculo e também o passa no crédito de pares fechados com turno aberto. O teto da L-093 já tem autoridade própria. `app/ponto/motor_calculo_v2.py:1273`, `:3007`, `:3022`, `:2876`. | A pontualidade ainda deriva datas pelos instantes em rotas do motor e aplica a constante por ponta. Fazer o juiz da tolerância receber o **dia publicado**, com ausência de dia visível. O dia misto continua com teto de **4 min** para 480 previstos e 476 trabalhados. `app/ponto/motor_calculo_v2.py:2642`, `:2665`, `:2672`, `:2461`; `app/docs/RELATO.md:1470`, `:2292`. |
| **c5–c8 — semanal, Partido, 12x36, tela e lote** | `5d599866a` chegou a ligar a régua de cadastro à pontualidade e ao excesso. O teste p31 cobre chegada e volta da pausa sob CCT e o piso legal quando falta aplicação da convenção. A soma do teste é de **duas pontas do par**. `5d599866a:app/ponto/tests/test_par_pelo_turno_p31.py:37`, `:50`; `5d599866a:app/ponto/motor_calculo_v2.py:2348`, `:3568`. | O p31 fica como evidência histórica e caso a trazer para a bateria. A ligação saiu da PAR deliberadamente. Na v6_16, o Partido ainda multiplica a constante pelo número de dias da semana, e tela e lote ainda têm predicados próprios. Ficam os REDs de soma diária, reconciliação semanal e ocupante da ata. `app/docs/RELATO.md:1632`, `:1654`, `:1664`, `:4606`; `app/ponto/motor_calculo_v2.py:3851`; `app/chamados/rotulos.py:154`; `app/chamados/services/validacao.py:1323`. |
| **c9–c12 — recusa localizada, C9, pausa, Gestão e TXT** | No caminho elegível, a PAR transporta identidade e C9, publica a partição e o estado da consulta, e o espelho lê as pontas publicadas. O export tem recusa explícita por falta de medida. `app/ponto/adaptador_motor.py:37`, `:85`; `app/ponto/motor_calculo_v2.py:2147`, `:3384`; `app/ponto/services/espelho.py:729`; `app/folha/porta_export.py:1608`. | Julgar a tolerância **antes** de publicar as pontas e conservar o estado da decisão. A derivação legada do espelho continua no código. Dedução e indenização da pausa seguem o contrato do INTERVALO. `app/ponto/services/espelho.py:732`; `app/docs/RELATO.md:1715`, `:1788`; `app/docs/LEIS.md:79`, `:80`, `:82`. |
| **c13–c16 — duas atas, regressões de HE e exportada** | Há testes da v6_16 para virada com pares conservados, troca de vínculo, recusa por falta de foto/previsto e emissão depois da relavra. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75`, `:100`; `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:105`, `:129`, `:155`; `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136`. | A projeção ainda gradua a conformidade por constante. Os controles do Comercial, da HE decidida e do previsto ausente precisam entrar na bateria da árvore integrada. A cura do `130→0` do Comercial e dos demais casos nominais fica [nao verificado]. `app/escala/utils.py:300`; `app/docs/RELATO.md:1807`, `:1818`, `:1827`, `:1843`. |
| **c17–c20 — integração, ocupante da grade, limite do Partido, pausa mensal e C9** | A v6_16 lê os pares da ata preservando o veredito no caminho elegível. Tem testes para C9 com saída desativada, pausa curta e borda de competência. A c20 foi encerrada como superada. `app/ponto/motor_calculo_v2.py:638`; `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62`, `:150`, `:220`; `app/docs/RELATO.md:1882`, `:1899`. | Levar **o veredito do ocupante** à grade, à frase e ao lote. Revalidar a bifurcação do Partido e do Comercial na árvore que pousar. A PAR tem fatias separadas para esses motores, TXT, grade e retrato. O **caso 13**, `08:09 E`, com divergência `0 × 9` de atraso, continua na TOLERANCIA. `app/escala/utils.py:650`, `:689`; `app/docs/BACKLOG.md:1843`, `:3327`, `:3328`, `:3329`, `:3330`; `app/docs/RELATO.md:2186`. |

A distinção decisiva é de árvore. `5d599866a` demonstra a ligação ao cadastro. A v6_16 traz a infraestrutura do par e da publicação da HE, mas ainda declara os dois campos do Sindicato sem efeito no cálculo e mantém limiares fixos inclusive no novo `_apurar_he_por_jornada`. `5d599866a:app/ponto/calculador/periodo.py:512`; `app/docs/RELATO.md:4603`, `:4606`; `app/core/regua_cct.py:72`; `app/ponto/motor_calculo_v2.py:2173`, `:2461`.

## (b) CENSO DE TOLERANCIA

| Sítio na v6_16 | Leitura ou escrita | Quem decide hoje |
|---|---|---|
| `app/core/models.py:59`, `:61`, `:81`; `app/templates/core/config/sindicato_form.html:62`, `:67` | **Lê cadastro** na tela. Modelo declara valores iniciais e valida os pisos. | `Sindicato` guarda os dois campos. |
| `app/core/views_config.py:275`, `:283`, `:305`, `:312`, `:323`, `:326`, `:338` | **Escreve cadastro** na criação e edição. POST vazio recebe o valor inicial. O retrato lê antes e depois para a trilha. | `form_sindicato`, com `full_clean` e trilha em `:244`. |
| `app/core/regua_cct.py:39`, `:54`, `:231`, `:297`, `:328`, `:353`, `:366`, `:374`, `:462` | **Lê cadastro** pelo regime, vínculo do dia, aplicação vigente e Sindicato. Lê o piso central no ramo legal. | `regua_para` escolhe a fonte. `SEM_EFEITO_NO_CALCULO` em `:72` e a fábrica em `:462` ainda deixam os dois campos fora da decisão do motor. |
| `app/ponto/motor_calculo_v2.py:47`, `:51`, `:60`, `:61`, `:65`, `:69` | **Declara constantes** de classificação de chamado, HE diária, conformidade por marca, conformidade diária, gravidade e intra. | São perguntas diferentes. `TOLERANCIA_CONFORMIDADE_DIA` aparece como declaração, sem consumo executável localizado. O teste histórico registra a orfandade. `app/ponto/tests/test_o280_bateria_da_lei.py:669`. |
| `app/ponto/motor_calculo_v2.py:2406`, `:2461`, `:2463`, `:2672`, `:3755`; `app/ponto/calculador/regras.py:114`, `:177`, `:274`, `:974`; `app/ponto/calculador/periodo.py:458`, `:468`, `:510` | **Lê constante** na pontualidade. A V3 delega o julgamento ao motor e sua `regua_do_dia` carrega previsto e intervalo. | `MotorBase.aplicar_tolerancia` julga a ponta. `_aplicar_teto_pontualidade` limita o desconto do dia. `app/ponto/motor_calculo_v2.py:1273`. |
| `app/ponto/motor_calculo_v2.py:2177`, `:3543`, `:3823`, `:3851`, `:4093`; `app/ponto/calculador/periodo.py:412`; `app/ponto/calculador/regras.py:882` | **Lê constante** em HE por jornada, no legado 12x36, no Partido diário e semanal, no Comercial e nos calculadores. **Deriva própria** no semanal, que multiplica o teto pelo número de dias. | Cada ramo ainda responde ao próprio corte de HE. |
| `app/escala/utils.py:300`, `:315`, `:617`, `:650`, `:660`, `:689`, `:707`, `:1405`; `app/escala/services/leitor_celula.py:115` | **Lê constante** para cor e gravidade. **Deriva própria** de atribuição com `tol_min` e `_alinhar`, inclusive quando chamado pelo detector ou pelo Partido. | `_match_marcos` casa marca e marco. `status_do_delta` pinta. `app/chamados/detector_anomalias.py:200`; `app/ponto/motor_calculo_v2.py:3740`. |
| `app/escala/regua_defesa.py:485`, `:490`; `app/chamados/rotulos.py:133`, `:154`, `:169`; `app/chamados/services/validacao.py:1251`, `:1266`, `:1277`, `:1323` | **Lê constante** e **deriva própria** para declarar marco cumprido, prometer desconto e admitir no lote seguro. O lote ainda checa vigência, slot e conflito. | Cada consumidor fecha a própria resposta. O slot e o veto já têm autoridade no chamado. `app/chamados/services/validacao.py:1328`, `:1330`, `:1333`. |
| `app/chamados/juizes.py:1602`, `:2155`, `:2167`, `:2295`; `app/chamados/models.py:4615` | **Lê constante** da concordância entre resposta e horário. | `classe_por_delta`. O aval de cadastro preserva essa classificação. `app/docs/PROMPTS.md:3636`. |
| `app/ponto/motor_calculo_v2.py:1974`, `:2028`, `:2078`; `app/ponto/janela_he.py:72`, `:107`, `:150`, `:262`, `:322`; `app/ponto/services/espelho.py:424`, `:729`, `:737`; `app/colaboradores/services/calendario.py:485`, `:524` | **Lê outro cadastro** para o piso de janela, `Empresa.janela_he_piso_min`. **Deriva própria** da projeção nos caminhos que ainda chamam `marcar_pontas_fora`. O comando `aplicar_janela_he_total` prepara alteração desse cadastro. | `janela_he.dentro_da_janela` compara o piso fornecido. No caminho elegível o espelho prefere a partição publicada. `app/colaboradores/models.py:69`, `:76`; `app/ponto/management/commands/aplicar_janela_he_total.py:34`, `:102`; `app/ponto/janela_he.py:203`. |
| `app/colaboradores/services/calendario.py:61`, `:73`, `:793`; `app/colaboradores/legenda_calendario.py:12`; `app/templates/colaboradores/partials/_calendario_grade.html:117` | **Lê constante** e refiltra `minutos_extra` para o selo de HE. Os textos também fixam o número. | `he_contabilizavel` aplica um segundo limiar ao número apurado. |
| `app/folha/porta_export.py:181`, `:190`, `:229`, `:236`, `:629`, `:804`; `app/ponto/services/he_pendente_lavrado.py:71`, `:73`; `app/ponto/portas/he.py:302` | **Lê o publicado** para a pendência e **lê cadastro** da empresa para decidir se a pendência já existente requer decisão. A lavra legada soma pontas quando a medida publicada está ausente. | O motor publica a medida elegível. `acima_do_limite` julga a necessidade de decisão. Na v6_16, `porta_export.py:1456` está no `except` do vigia. |
| `app/folha/porta_export.py:245`, `:281`, `:552`, `:636`; `app/ponto/portas/regen_exportada.py:358`; `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` | **Lê constante ou deriva própria** na comparação numérica de horas entre artefatos. | `linha_x_badge`, `medir` e `_diferente` julgam diferenças de representação do export. |

Outros usos localizados no pente-fino:

- **Cadastro legado e rótulos.** `Praca.tolerancia_minutos` e `PerfilApuracao.tolerancia_minutos` são campos legados. A Praça está em leitura no admin. A configuração e o contrato ainda descrevem a árvore de constantes. `app/colaboradores/models.py:184`; `app/colaboradores/admin.py:28`; `app/ponto/models.py:959`, `:972`; `app/core/views_config.py:467`; `app/core/configuracao_efeito.py:77`; `app/core/contratos_estruturais.py:299`.
- **Intra.** **Lê constante** em `app/ponto/motor_calculo_v2.py:3457`, `:3676`, `:3928`, `app/ponto/calculador/periodo.py:331` e `app/ponto/calculador/regras.py:834`, `:873`. A valoração da pausa pertence ao INTERVALO. `app/docs/PROMPTS.md:3636`; `app/docs/LEIS.md:79`, `:80`, `:81`, `:82`.
- **Envelopes operacionais.** **Deriva própria** na triagem de batida, na proximidade de batida e conflito do lote, no lastro, no desvio de escala, no termômetro e na proposta de template. São juízos de triagem, atribuição ou diagnóstico. `app/ponto/services/triagem_batida.py:418`, `:426`; `app/chamados/juizes.py:246`; `app/chamados/services/validacao.py:1256`, `:1333`; `app/ponto/services/lastro.py:61`, `:238`, `:286`; `app/ponto/management/commands/fechar_cobranca_com_lastro.py:47`; `app/chamados/services/desvio_escala.py:13`; `app/escala/regua_defesa.py:99`, `:206`, `:221`; `app/escala/services/cadastro_realidade.py:266`, `:313`; `app/escala/detector_proposta.py:135`.
- **Relógios operacionais.** **Lê constante ou deriva própria** na trilha do aparelho, lembretes, horários de cron e monitoramento do pipeline. `app/api/hora_do_aparelho.py:67`, `:144`, `:150`, `:174`; `app/ponto/turnos.py:3644`, `:3653`; `app/config/crons.py:191`, `:269`, `:292`, `:2446`, `:2485`; `app/core/management/commands/pipeline_placar.py:16`.

## (c) CONTRATO UNICO v2

**Um julgamento pela jornada publicada.** Concentrar a decisão de tolerância na origem de `MotorBase.aplicar_tolerancia`, reaproveitando `core.regua_cct.regua_para` para resolver os dois limites do Sindicato vigente no dia julgado. O piso legal central cobre a ausência de convenção aplicável, com fonte identificada. Ausência de **dia julgado** fica visível como ausência de resposta. A ata fornece marcas e papéis. O juiz avalia o conjunto de variações reais em valor absoluto no dia, incluindo déficit e sobra. Dentro dos limites cadastrados, perdoa. Se uma marca ou a soma do dia exceder o limite, considera a variação integral por natureza. A L-093 limita o desconto, a L-097 governa a sobra e o semanal reconcilia dias já julgados. `app/ponto/motor_calculo_v2.py:2406`; `app/core/regua_cct.py:297`, `:328`, `:366`; `app/docs/LEIS.md:113`, `:117`, `:119`, `:121`; `app/docs/RELATO.md:1334`, `:1335`, `:2292`; `app/docs/PROMPTS.md:3636`.

**Quem migra.** Motor por jornada e legado, V3 e semanal consomem o mesmo veredito. Grade, leitor da célula, defesa de régua, calendário, frase da folha e lote seguro leem a conformidade julgada, com a identidade da marca quando aplicável. `classe_por_delta` continua respondendo sobre concordância da resposta. A janela usa o veredito para a variação normal e continua usando vigência, extra declarada e decisão para tratar o que sobra. A UI do Sindicato continua sendo a entrada do cadastro. O contrato de efeito e os rótulos acompanham a ligação efetiva. Tudo cabe nas vias existentes de cálculo e publicação. `app/ponto/motor_calculo_v2.py:2173`, `:2406`, `:3851`; `app/ponto/calculador/regras.py:274`, `:882`; `app/escala/utils.py:300`; `app/escala/services/leitor_celula.py:115`; `app/escala/regua_defesa.py:485`; `app/colaboradores/services/calendario.py:793`; `app/chamados/rotulos.py:154`; `app/chamados/services/validacao.py:1323`; `app/chamados/juizes.py:2155`; `app/core/views_config.py:261`; `app/core/regua_cct.py:72`; `CLAUDE.md:175`.

**Porta do export.** A origem publica o resultado nas estruturas que já alimentam `pendencias_publicadas_por_dia`, o espelho e `minutos_fora_do_dia`. O TXT lê a mesma medida via `medir` e `pendencias_he_da_janela`. O limite da empresa continua decidindo se uma pendência **já medida** exige decisão. A falta de medida conserva a recusa existente. O ponto de cura é a produção da medida, antes de tela, PDF, retrato, Gestão e TXT. `app/ponto/motor_calculo_v2.py:2147`, `:2161`; `app/ponto/janela_he.py:203`; `app/ponto/services/espelho.py:729`, `:801`; `app/relatorios/pdf_espelho.py:628`; `app/ponto/services/he_pendente_lavrado.py:71`; `app/folha/porta_export.py:190`, `:236`, `:629`, `:1608`.

### REDs descritos pela regra

Os números da coluna de cadastro são **dados de teste**. O segundo cadastro em cada controle serve para fazer o mutante de limite fixo falhar. `CLAUDE.md:37`, `:39`; `app/docs/LEIS.md:138`, `:159`, `:617`.

| Caso | Cadastro e batidas da fixture | Resultado pela regra |
|---|---|---|
| **Marca, duas pontas e caso 13** | Marco `08:00–17:00`, pausa integral. Batidas externas `08:09 E / 16:51 S`. Testar Sindicato cadastrado com `5/10` e com `10/20`. | `5/10` → **9 min atraso + 9 min antecipada**, HE 0. `10/20` → **0 + 0**, HE 0. A entrada isolada `08:09 E`, com as outras marcas exatas, dá **9 min** no primeiro cadastro. As demais batidas e o cadastro efetivo do caso 13 estão [nao verificado]. `app/docs/BACKLOG.md:1843`; `app/docs/LEIS.md:113`, `:617`; `app/docs/PROMPTS.md:3636`. |
| **Teto do dia no Partido e teto do desconto** | Sindicato `5/10`. Marcos `08:00–12:00 / 13:00–17:00`. Batidas `08:04 / 12:04 / 13:04 / 17:00`. Janela desativada. | Quatro marcas somam **12 min** de variação absoluta. O intervalo permanece de 60 min e o dia tem 476 de 480 min. Desconto total **4 min**, HE **0**. A grade lê a decisão do conjunto, inclusive nas marcas que individualmente cabiam no limite. `app/docs/RELATO.md:1335`, `:1470`; `app/docs/LEIS.md:82`, `:113`. |
| **Semanal e integralidade** | Cinco dias de 528 min líquidos, `08:00–16:48`, janela desativada, Sindicato `5/10`. Seg–qui conforme cadastro e sexta com saída `17:03`. Controles de sexta `16:51` e `16:55`. | Respectivamente **15**, **0** e **7 min de HE50 na semana**. A sexta é julgada antes da reconciliação semanal. O teste de 15 pega o mutante do teto multiplicado por cinco. `app/docs/RELATO.md:1333`, `:1334`, `:1342`, `:1664`; `app/ponto/motor_calculo_v2.py:3851`. |
| **Pendência pequena na virada e porta real** | Turno ordinário `D 19:00–D+1 07:00`, pausa integral, saída da janela ativa, sem decisão ou extra declarada. E no marco e S `D+1 07:08`. Cadastro de D `10/20`, cadastro distinto em D+1 `5/10`. Controle muda somente o aplicável a D para `5/10`. | Primeiro caso: **0 min de HE pela variação e 0 de pendência**. Controle: **8 min de pendência**, HE automática **0**, tudo no dia D. Espelho, Gestão, retrato e `medir` concordam. O estado de consulta ausente continua distinguível de uma consulta respondida. `app/docs/LEIS.md:117`, `:119`; `app/ponto/janela_he.py:203`; `app/folha/porta_export.py:190`, `:629`, `:1608`. |
| **Tela e lote com ocupante da ata** | Sindicato `5/10`, marco E `08:00`, resposta e batida `08:09`. Ata em variante que corrige papel da marca e variante em que falta veredito. | Dia julgado: **9 min de atraso**, sem classificação de lote seguro por essa tolerância. Sem veredito: ausência de resposta ao julgamento do dia. Os vetos de vigência, slot e conflito continuam valendo. `app/docs/LEIS.md:119`, `:121`; `app/docs/RELATO.md:1654`, `:1664`, `:2292`; `app/chamados/services/validacao.py:1320`. |
| **Controle de escopo da pausa** | Escala `07:00–19:00`, pausa cadastrada 60 min, `intervalo_indenizavel=False`, só E `07:00` e S `19:00`. Controle com pausa batida `12:00–12:50`, fora de SDF. | Primeiro caso: **660 min líquidos, 0 HE e 0 intra indenizada**. Controle: **0 HE pela pausa e 10 min de intra indenizada**, pela regra do INTERVALO. A decisão de tolerância das marcas não substitui a valoração. `app/docs/LEIS.md:79`, `:80`, `:81`, `:82`; `app/docs/RELATO.md:1664`, `:1672`. |

### Matriz da conferência de 14/12, competência 11

O caminho do log em `logs/` está **[nao verificado]**. O anexo fornece os totais de referência `4/6/8` e a faixa `2–8 min`, sem linhas nominais. O RELATO registra outras medições da PAR, inclusive quatro pessoas da **comp. 09** e uma comparação com a árvore `5d599866a`. Essas referências não identificam as linhas desta conferência. `app/docs/RELATO.md:4604`, `:4607`, `:5531`.

| Recorte referido | Colab e dia | Cadastro e batidas | Valor pela regra por colab e dia |
|---|---|---|---|
| 4 colabs | [nao verificado] | [nao verificado] | [nao verificado] |
| 6 colabs | [nao verificado] | [nao verificado] | [nao verificado] |
| 8 colabs | [nao verificado] | [nao verificado] | [nao verificado] |

A faixa de minutos por si só não determina o resultado. A matriz precisa do dia do par, das marcas e seus papéis, do cadastro vigente e do estado da decisão. Cada linha deve declarar pontualidade, HE e pendência pela regra antes de comparar com o número medido. `app/docs/LEIS.md:117`, `:119`, `:121`, `:138`; `app/core/regua_cct.py:328`, `:366`; `app/ponto/janela_he.py:208`.

## (d) PROXIMO.md

> # TOLERANCIA-SEM-LEITOR
>
> **Estado.** Preparação v2 entregue para conferência de Ronald. A obra herda o caso do p31 e o dia e as pontas publicados pela PAR. A ligação da tolerância do Sindicato ao cálculo pertence a esta obra. `app/docs/BACKLOG.md:1843`, `app/docs/RELATO.md:4606`, `app/ponto/janela_he.py:203`.
>
> **Próximo.** Devolver as divergências do aval ao chat e recuperar o anexo nominal raspado da conferência da comp. 11 de 14/12. Caminho e matriz por dia [nao verificado]. Depois do pouso da PAR, partir da main pousada, reconferir os sítios e a dependência da valoração de pausa com o INTERVALO. As cópias c5–c20 estão superadas. `app/docs/RELATO.md:1899`, `:2292`; `app/docs/BACKLOG.md:1843`; `app/docs/PROMPTS.md:3636`.
>
> **Primeiro marco de construção.**

[truncado em 20000 de 23318 caracteres]

## 16/12 19:34 · sessao 429423cb38cb · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir o C9 e a borda sem fecho, depois rodar os REDs pelas portas | onde: app/ponto/motor_calculo_v2.py:3399

### BLOQUEIA

1. **O `sim` perde 60 min em dia comum.** Pela Gestão de HE, com cadastro `19–07`, previsto 720, batidas `20–13` e janela vigente com saída desativada, a pendência oferece **360 min**. Autorizar deve pagar **120/240** de HE50/100. Pela apuração do fechamento em memória, a pendência zera e saem **120/180**. O marco de 07h só é preservado após o `sim` no feriado simples. `app/ponto/portas/he.py:219,255` · `app/ponto/motor_calculo_v2.py:3399–3411` · `x_contrato_v6.md:141`
2. **Uma jornada posterior cala o aviso da borda.** No recálculo de novembro, feriado em 20/11, `20h–00h`, entrada aberta às `05h` e outro fechado `12h–16h` em 21/11. Deve preservar a lavra e avisar o DP, como no controle de três marcas. Em memória saíram **240 min aptos à escrita e zero aviso**, embora a entrada das 05h continue aberta e atribuída a 20/11. O fechamento só inspeciona o último turno. A borda básica do `v15_a_borda_calada` segue coberta pelo teste de três marcas. A execução do mutante literal fica [nao verificado]. `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:603–618,1199–1227` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91–110`
3. **O teto declarado deixa passar HE automática.** No recálculo 12x36 elegível, cadastro `19–07`, previsto 720, batidas `15–11`, consulta vazia. O par de **1.200 min** cabe nas 26 h e excede o teto declarado de **960**. Pela regra, fecha com C9 e **HE 0/0**. Em memória fechou sem C9 e publicou **120/360**. A distância das duas pontas suprime o sinal do teto, além de afastar a janela pela L-084. `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:61–75,1520,1568` · `app/ponto/motor_calculo_v2.py:2173–2191,1876–1899`

### Motor contra a tabela 2

| Funções | Linhas da main e veredito |
|---|---|
| `__init__`, `get_motor` | **841, 3928, 3997–4007**, liberado. `x_gabarito_e_limites_do_motor.md:47` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, foto e montagem em `calcular_mes` | **557–579, 650, 761–769, 970–985, 1569–1592, 2521–2533, 2562, 2599–2609, 3033–3042**, liberado. `x_gabarito_e_limites_do_motor.md:48–50` |
| `PeriodoCalculo`, `_publicar_particao`, `_saida_efetiva`, `Motor12x36.calcular_periodo` | **208–266, 281–285, 1837, 1860–1899, 1927–1948, 1965–1992, 2742–2745, 3053–3063, 3081–3101, 3121–3124**, liberado. A ponta ainda falha no item 1. `x_gabarito_e_limites_do_motor.md:51,53,56` |
| `calcular_mes`, identidade, troca, herança e admissão | **2630–2636, 2660–2667, 2678–2691, 2707, 3107**, liberado. O único delta do motor na v6_16 é a anotação de `pares_admitidos`. `x_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2892` |
| União e escritores do noturno, turno aberto, dobra e HE por jornada | **82–121, 430–462, 1089–1147, 1994–2016, 2783–2857, inserção antes de 2859, 3101, 3147–3167**, liberado. Nenhum hunk fora da tabela identificado no diff fornecido. `x_gabarito_e_limites_do_motor.md:54–62` |

### Controles e fila

- **Triagem.** A1 deu **5.100/0** na virada e 5.100 na janela conjunta. A2 entregou ao O85 os quatro PKs do herdeiro e só os dois do primeiro par no controle de órfão. A4 passou no feriado do teste e falhou em dia comum. A5 deu **90/480** noturnos de relógio nos dois controles. Sustentam-se A3, **240/0** no feriado simples sem `sim`, A6, **T300/HE50 60** na pausa curta, e A7 como portão de pouso. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62–90,136–224,274–301` · `x_triagem_da_volta_anterior.md:9–15`
- **Dia e faixa.** No vetor de dois pares de 240 min, a 5 h o segundo herda D apenas com feriado em D, inclusive com ambos feriados. Com feriado só em D+1, dia comum, 6 h exatas ou 7 h, fica em D+1. A troca reconhecida precede a herança. Com P120, um par de 360 deu **120/120**. Dois ou três pares disjuntos, de 240 cada e julgados como jornadas distintas, dão **240/0** ou **360/0**. A 26 h fechou; 26 h + 1 s separou. Matriz completa de troca de classe, folga, limbo e DSR [nao verificado]. `app/ponto/services/fechamento.py:173–189` · `app/ponto/motor_calculo_v2.py:2173–2191,2903–2980,3192–3277` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:103–172`
- **Carga.** Avança 32 h por lado até fronteira ou consulta vazia. Sem batidas, não expande. Um aberto isolado fez duas consultas de borda. Uma sequência sintética de 961 marcas fez **90 consultas de borda e 46 juízos**, relendo 23.159 marcas ao todo. Cada faixa com marcas também carrega células e feriados. Ordena por instante e usa a mesma busca na competência corrente, sem limite por `agora`. Custo de banco em lote real [nao verificado]. `app/ponto/janelas.py:22–81` · `app/ponto/services/fechamento.py:230–265` · `app/ponto/turnos.py:434,3100–3109`
- **Foto e leitores.** A reconta relê os insumos de uma pessoa sob as travas, com o mesmo `agora` e as mesmas opções. Devolve contagem ou mapa, reaproveita os coletores de furos e avisos e respeita o veto antes de recontar. Leitura pura fica fora desse ramo. O juiz fornece PKs, instantes, pausa e C9. O motor resolve o dia financeiro e publica minutos. Calculador e lavra convertem para horas, com DSR e banco no ajuste. Espelho e Gestão leem a ponta em segundos, mas consultam o estado vigente à parte. A lista C9 usa o dia geométrico do carimbo. Igualdade ponta a ponta, idempotência das lavras, paridade integral com a main em 08–10 e nos outros motores, corrida real, impacto e quatro gravados [nao verificado]. `app/ponto/services/fechamento.py:1342–1403,1873–1876,2454–2458` · `app/ponto/calculador/alimentacao.py:554–578` · `app/ponto/services/dia_pago.py:221–233,406–407` · `app/ponto/services/espelho.py:729–731,941–950` · `app/ponto/services/he_pendente_lavrado.py:99–112` · `app/ponto/services/teto_na_lista.py:90–115`
- **Fila 1, virada 10→11.** Reproduzi **480/240** com versão antiga seguida da atual, onde crédito único daria **480/0**. Vale a decisão de seguir sem mecanismo. A medida tem zero candidatos na virada observada das empresas 1–4. Conciliação do pago pelos PKs, fechos que o teto legado separou e dezembro completo [nao verificado]. `x_medida_da_virada.txt:3–27` · `x_decisao_da_lei.md:25–34`
- **Fila 2, reentrada.** O caso estável se encerra quando as fotos igualam. O ramo, isolado em memória com foto inicial `{}` e releitura `None` a cada tentativa, chegou a `RecursionError`. Essa alternância sob travas reais [nao verificado]. `app/ponto/services/fechamento.py:1199–1227,1379–1396`

Passaram **6 testes sem banco e 54 testes de análise estática**, estes com `SimpleTestCase` substituído em memória. O relógio do O85, os dublês e o recorte foram conferidos na árvore. A suíte Django e a aprovação reentrante da volta 6 [nao verificado]. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:53–81` · `app/ponto/tests/test_razao_sobra_fechamento.py:135–165` · `app/core/tests/test_medida_turno_do_par.py:511–567` · `app/ponto/tests/test_contract_no_batida_date.py:466` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:118` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:322–367`

## 16/12 19:31 · sessao 395cda88b117 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: alinhar o selo às portas do TXT e corrigir os vetos do retrato e do ensaio | onde: app/folha/porta_export.py:568

**BLOQUEIA**

1. **O selo barra um TXT certo.** Em 11 aberta, A está sem código Domínio e a consulta de HE falha durante `selo_leitores_no_mesmo_numero`. B tem `0150=50` válido. A classificação exclui A, mas o selo conta sua falha e as duas portas entregam **zero TXT**. O devido é emitir B e avisar o DP sobre A. No POST, a recusa do selo vem antes da coleta do aviso. Reproduzi em memória a inclusão indevida no selo. Regressão da PAR. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` · `app/folha/export.py:986` · `app/folha/porta_export.py:568–597,1555–1564,1603–1612` · `app/folha/views.py:146–150,195–207`
2. **O cron congela a linha Comercial junto com a elegível.** Em 11 paga sem TXT, A é 12x36 atual e B é Comercial, com um novo `furo_espelho`. Pela matriz, A conserva o retrato e B recebe o motivo novo. `lavrar_retrato_folha --apply` grava **zero linhas** para ambos. Reproduzi o veto em memória. A main gravava o retrato da empresa. `x_decisao_da_lei.md:5–17` · `app/config/crons.py:1769` · `app/folha/retrato_folha.py:1215–1244` · `app/folha/management/commands/lavrar_retrato_folha.py:68–88`
3. **O ensaio perdeu o TXT de comparação.** Em 11 entregue ou paga, `regerar_txt_dominio` sem `--aplicar`, com `0150=50` válido, deve gerar **um NOVO de ensaio e zero registros**, como na main. A conferência devolve **zero arquivos** antes de chegar à publicação do ensaio. Reproduzi a recusa em memória. `x_entregas.md:8` · `app/folha/management/commands/regerar_txt_dominio.py:159–185` · `app/folha/porta_export.py:1597–1602`
4. **O aviso ainda pode sumir ou se repetir.** Em 11 aberta, A sem código tem falha de HE e B tem `0150=50`. Se o disco falha ao preparar a pasta do `--aplicar`, a exceção desfaz a **única pauta** de A e interrompe as próximas empresas. O devido é preservar a lavra e **um aviso** com motivo, batidas e escala. O POST também pode desfazer avisos por exceção que escape do `atomic` externo. Em memória, HE → previsto → mesma falha de HE publicou **três textos para duas causas**, numa raiz. O aviso é obrigação da PAR. `x_leis.txt:1` · `app/folha/management/commands/regerar_txt_dominio.py:109–138` · `app/folha/views.py:103–105,195–209` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87–117`

**FILA**

- O comparador aceitou em memória a mesma `8792=1` com duas datas distintas. A linha `11` não carrega matrícula. `app/folha/export.py:215–254` · `app/folha/porta_export.py:1572–1587`
- Com classificação `entra` e zero eventos no lote inteiro, o POST pode aprovar antes de devolver “Nenhum evento”. O comando sai sem registro. O POST já seguia essa ordem na main. `app/folha/views.py:243–277` · `app/folha/management/commands/regerar_txt_dominio.py:169–179` · `x_diff_producao.txt:1`

**Conferência.** Mensal, diária e ajuste seguem **L** em 08–10, com **G** onde coexistem guarda e TXT vigente. Desde 11, **V** preserva o mensal inteiro da pessoa mista, e a ata consulta a elegibilidade por dia e admite fato novo. Aprovação e reabertura gravam o carimbo, e a restauração mantém a guarda histórica. Falha reconhecida de HE ou previsto preserva mensal e DiaPago, e o recálculo segue para a próxima pessoa. Sob as travas, uma foto de HE diferente dispara nova apuração. `app/ponto/services/fechamento.py:1197–1228,1342–1396,1888–2009` · `app/ponto/services/dia_pago.py:414–421,507–520` · `app/ponto/services/cartorio.py:1316–1348`

As duas portas comparam presença e linhas `10` por matrícula elegível. A ausência unilateral e a rubrica fora do catálogo depois de selo verde estão cobertas. O POST e o `--aplicar` seguram Empresa até o registro. A publicação do lote de holerites toma Empresa antes de Colaborador e do lote. A recusa final desfaz a aprovação do POST. No comando, o commit precede o arquivo e o anúncio `NOVO`. Se a escrita falha, o registro fica e o retry busca também os substituídos pela trilha. Corridas em PostgreSQL [nao verificado]. `app/folha/views.py:138–215,248–309` · `app/folha/management/commands/regerar_txt_dominio.py:47–79,109–130,203–219` · `app/holerite/management/commands/processar_lote_holerite.py:137–156` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136–224`

**v6_16.** Em memória, passaram 43 testes da catraca, oito do contrato de data e seis dos recortes da razão. Catraca **55**, dívida **48**. O hunk do motor é só anotação. A borda do mutante antigo segue coberta pelo teste que exige **4 h preservadas e uma pauta com as três batidas**. Os testes novos usam relógio congelado e esperados fixos, como **30 min → `0150=50`**. Suíte Django, mutantes pelas portas e impacto de produção 11/12 [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:135,537` · `app/ponto/tests/test_contract_no_batida_date.py:445,465–559` · `app/ponto/motor_calculo_v2.py:2892` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91–108` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:131–142`

_3372 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
