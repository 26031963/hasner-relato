# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 16:31** · publicado em **12/12/2026 16:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 16:31 · sessao 67b4d19b4ed8 · - · - · origem=Ronald (tmux)

A VM pode medir o SHA pousado depois do deploy, com o gerador existente sob `trava_teste.sh`. O lançador da sessão deve chamar no ramo de sucesso, passar o SHA do commit, usar um retrato desse SHA e publicar somente se continuar sendo o `HEAD` da `main`. A montagem precisa dar acesso aos módulos em `bin/` e a um destino persistente, pois `/app/logs` é `tmpfs` no retrato. É uma segunda inteira que ocupa a trava pelo comando todo, atrasa régua, pre-push e vigia, e atrasa o recibo se for síncrona. Os 3.600 s são prazo para entrar na trava. Os 7.200 s mais 30 s até `KILL` cobrem o subprocesso Django, com combinação e gravação posteriores. Ocupação real [nao verificado]. Preserva a inteira certificada de pouso e pode reagir a cada pouso, mas a medição acontece em outra corrida. `x_lanca_pouso.txt:31–39` (anexo), `bin/suite.sh:367–387,876–896`, `bin/trava_teste.sh:21–42`, `bin/arvore_do_push.sh:67–82,94–103`, `bin/suite_impacto_mapa.py:449–505`, `.claude/skills/raias-e-pouso/SKILL.md:41–47`.

O vigia é o encaixe da opção noturna. O cron versionado chama todo `:05`, inclusive `00:05`. O vigia tem `flock` próprio, pula sobreposição e pausa, tenta até dez minutos pelo retrato vivo e pode materializar `HEAD`. A medição deve fixar o SHA do retrato, pois `rsync` da árvore viva sozinho dá um retrato sem identidade de commit. Hoje a inteira do vigia tem banco próprio, paralelo 2 e a mesma trava de teste. Substituir uma passada noturna acrescenta à ocupação o delta com coverage, quando comparada à passada comum, e desloca o resultado da vigilância. O orçamento declarado de 3.300 s pode ser sobrescrito pela duração medida, de 30 s no JSON versionado. Nenhum valor é teto de execução da inteira. A auditoria de 11/11 registrava vigia pausado e zero corridas/dia. Situação efetiva atual e delta de custo [nao verificado]. Sozinho, cumpre a opção noturna, com lacuna no requisito a cada pouso e sem garantia para a próxima PAR. `app/config/crons.py:139,146–160,292–296`, `app/config/crons_duracao.json:89`, `bin/vigia_arvore.sh:16–25,36–64,71–88,101–113,131–135`, `app/docs/BACKLOG.md:3269`, `x_aval.txt:1` (anexo).

O timer do integrador chama um lote a cada 5 min. A inteira de régua usa a mesma trava e paralelo 4, após recarregar a cópia e antes da confirmação do deploy do lote. Reaproveitá-la prolonga a ocupação da trava de teste, da árvore, da raia e da régua pelo acréscimo da medição. Cobre apenas lotes e exige vincular o mapa ao SHA final. O pre-push só roda no push e pode pular a inteira por carimbo. Se reaproveitado, a medição acrescenta custo à passagem que roda e atrasa o push. Os timers de teto apenas mudam vagas. Os testes de relógio e calendário estavam sem chamador automatizado na auditoria. `bin/hasner-integrador.timer:1–7`, `bin/integrador.sh:9–10,24–32,51–52`, `bin/trava.sh:57–70`, `app/core/integrador_lote.py:367–381,636–641,739–756`, `bin/regua.sh:165–169`, `bin/pre-push.sh:52–74,142–150,184–200`, `bin/hasner-teto-noite.service:1–7`, `app/docs/BACKLOG.md:3269`.

No remoto, o cert aceita provas reconhecidas por prefixos ancorados e pode conviver com outras linhas. O canal de log poderia transportar um payload numerado e validado após mudança no runner e no coletor, mas o repo atual não faz isso. O `--testrunner` do gerador é recusado e o runner de mapa só escreve a descoberta. Um payload maior faria o coletor transferir, salvar, carregar em Bash, imprimir e varrer mais bytes. A capacidade integral dos dois hosts para o volume histórico permanece [nao verificado]. `bin/pista_certifica.sh:42–56,73–114`, `bin/suite_impacto_mapa.py:472–484`, `bin/suite_impacto_runner.py:8–14`, `bin/suite.sh:756–761,788–792`.

## 12/12 16:31 · sessao 6e68446ccb35 · - · - · origem=Ronald (tmux)

**Entrada de obra:** (1) passa quanto à falha operacional. O gerador existe e o aval registra nenhum `mapa.tsv` com 36 voltas inteiras. (2) A escala operacional é 36 voltas de ~22 min. Colaboradores, dias afetados e dinheiro errado já exportado estão [nao verificado]. (3) Cabe ligar o gerador na origem em princípio. O chamador atual envia SHA, labels e paralelo, sem enviar o motivo local `pouso`, e recolhe recibo e log. O aval descreve a iniciativa como fatia de instrumento existente. A passagem literal nas três perguntas fica [nao verificado]. `CLAUDE.md:225–230`, `x_aval.txt:1`, `bin/suite_impacto_mapa.py:509–527`, `bin/suite.sh:665–669,756–792,813–824`, `app/docs/BACKLOG.md:1188`.

**Menor alteração parcial:** reaproveitar o lançador gerado pela sessão, depois do deploy bem-sucedido, para disparar a inteira instrumentada na VM sob a trava existente usando o retrato do SHA pousado. Isso responde ao gatilho por pouso com uma segunda inteira. A alternativa noturna altera só `bin/vigia_arvore.sh` para usar a passada existente quando necessária, fixando o retrato no commit e publicando após verde do gerador. Ela deixa de cobrir toda inteira verde de pouso. Ambas precisam do efeito real no `app/docs/RELATO.md`. `x_lanca_pouso.txt:33–40`, `.gitignore:53`, `bin/arvore_do_push.sh:9–17,77–81,94–98`, `bin/trava_teste.sh:21–42`, `bin/vigia_arvore.sh:36–88`, `.claude/skills/raias-e-pouso/SKILL.md:46–49,57–72`, `x_aval.txt:1`.

**Pronto literal:** nenhuma dessas alterações faz a PAR rodar por impacto enquanto seu delta contenha template. O mapa fresco remove a razão de arquivo ausente. O seletor continua aceitando somente o delta elegível e, na modalidade host, o selo pode encerrar a volta antes da decisão. O delta atual da PAR, seu SHA ancestral e um verde real da próxima volta estão [nao verificado]. `x_censo.md`, seção 6 (anexo), `bin/suite_impacto.py:34–45,93–116,220–239,289–317`, `app/docs/RELATO.md:1378`.

## 12/12 16:31 · sessao b277462c1167 · - · - · origem=Ronald (tmux)

- **Volume e log.** O repositório cita um mapa completo de 30/10, SHA `e54eae6e`, sem registrar bytes ou linhas das três gerações [nao verificado]. A geração de 1.471 s e 12.731 testes foi uma corrida vermelha de 04/11. O TSV tem um cabeçalho, um registro por teste, um por vínculo arquivo/linha/módulo e os vínculos de leitura de fonte. Uma corrida com ~20 mil testes já produz ~20 mil linhas de inventário antes dos vínculos. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:407–445`, `x_aval.txt:1` (anexo).
- O cliente pede 1.000.000 de linhas, lê o arquivo inteiro numa variável, reimprime o conteúdo e entrega o bruto ao certificador. O certificador copia e varre o arquivo. Registros `T`, `L` e `F` não colidem com as âncoras. Truncamento que descarte marcadores `AMBIENTE`, `Found`, `Ran` ou podados pode derrubar a certificação. Limite efetivo, truncamento e volume em produção [nao verificado]. O log permite transporte textual em tese, mas o gerador atual só anuncia metadados do TSV e o coletor não o remonta. A foto das pistas deixa `bin/` de fora segundo o RELATO, e a chamada direta do gerador passa `--testrunner`, que o certificador recusa. `bin/suite.sh:756–761,788–795`, `bin/pista_certifica.sh:33–45,48–56,73–110`, `bin/suite_impacto_mapa.py:437–445,476–484`, `app/docs/RELATO.md:1495`.
- **Conta.** São 36 ocorrências registradas, ~22 min e ~20 mil testes por inteira. `36 × 22 = ~792 min`, ou ~13 h 12 min somadas de execução de referência. Voltas/dia = `36 ÷ dias da amostra`, duração da amostra [nao verificado]. O censo identifica **um diff**, a PAR, com template no delta informado. O RELATO também cita um Python novo no brief antigo da PAR, mas sua presença com status `A` contra a base atual é [nao verificado]. A amostra real tem pelo menos quatro voltas com mapa ausente documentadas, mas o total de diffs bloqueados por template, `bin/`, migrations ou Python novo é [nao verificado]. Para medir, classificar uma vez por volta contra o SHA que estaria publicado e contar a união das classes. `x_aval.txt:1`, `x_censo.md` §6 (anexos), `app/docs/RELATO.md:1378–1381,4235`, `bin/suite_impacto.py:74–82,93–116,220–239`.
- **Retorno.** Somar `Tinteira − Trecorte` das voltas elegíveis e descontar o adicional de coverage/coleta em cada pouso instrumentado ou o custo total de cada segunda corrida, mais a publicação. Medir horários, quantidade de pousos/gerações, classes dos diffs, frescor do mapa, duração dos recortes e um A/B no mesmo SHA, host, imagem, labels e paralelo, separando fila e execução. O comparador histórico envolveu contagens diferentes e não dá o adicional. A próxima PAR com template teria ganho zero na seleção. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:449–505`, `bin/suite_impacto_estado.py:14–44`, `bin/suite_impacto.py:99–116,220–239`.
- **Entrada.** A regra literal vale para obra nova e o aval denomina a entrega uma fatia da obra existente. Por analogia, o gerador já faz isoladamente e falta operação, o impacto em colabs/dias e dinheiro exportado está [nao verificado] e corrigir na origem significa ligar o gerador à árvore testada, com cron apenas como complemento. A fatia não demonstra 3/3 como obra nova. `CLAUDE.md:225–230`, `x_aval.txt:1` (anexo), `app/docs/BACKLOG.md:1188`, `app/docs/PROMPTS.md:1682–1683`, `bin/suite_impacto_mapa.py:437–445`.

## 12/12 16:28 · sessao 8b9c6d14e73a · FATIA-NO-NOME-1212-1620 · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: devolver o aval ao chat para ajustar o formato ou autorizar a migração dos leitores | onde: bin/disjuntor.py:2201

## 1. Aval contra a lei e os cortes

- **Conflito direto com SIMPLIFICA-V3-2211-1726.** O corte exige `OBRA: <id>` no merge e manda recusá-lo sem essa declaração. O aval exige `fatia k/N` na própria linha e mantém os scripts como estão. O leitor exige fim de linha depois da identidade e rejeita as duas formas propostas. O nome canônico permanente é compatível com o corte. `x_aval.txt:1`, `app/docs/CORTES.md:638`, `bin/disjuntor.py:2201`, `bin/disjuntor.py:2375`.
- **L-004, L-117 e L-122.** A L-004 obriga a respeitar a condição literal, então mover a fatia para outra linha do commit exige ajuste do aval. A L-117 admite o corte literal do Ronald. A L-122 exige ADR caso a regra seja inscrita como lei nova no índice. `x_aval.txt:1`, `x_claude_vivo.md:31`, `x_leis_vivo.md:62`, `x_leis_vivo.md:140`, `x_leis_vivo.md:145`. [nao verificado]
- **L-109 e L-116.** A fatia cabe na descrição do BACKLOG, preservando o teto de 300 caracteres da célula de **estado**. No RELATO, o acréscimo em linhas novas cabe no rito se preservar o teto de 25 linhas e a gramática das declarações. Aplicar “todo registro” retroativamente às seções já escritas contradiz a L-116. A vigência a partir do próximo `PROXIMO.md` permite a leitura prospectiva. `x_aval.txt:1`, `x_leis_vivo.md:137`, `x_leis_vivo.md:157`, `.claude/skills/relato-e-pendentes/SKILL.md:15`.
- **L-126, cláusula pétrea e L-105/L-106.** O recibo existente continua vinculado à identidade e ao digest do diff guardado. Uma mudança nos leitores pétreos exigiria o rito próprio. Registrar a fatia também cabe no rito de pouso se os docs entrarem no marco e a ordem da fila for preservada. `x_leis_vivo.md:133`, `x_leis_vivo.md:134`, `x_leis_vivo.md:149`, `CLAUDE.md:293`, `app/docs/CORTES.md:389`, `app/docs/CORTES.md:390`.

## 2. Gramáticas conferidas em memória

Nas tabelas, `ID` representa `DIA-DA-BATIDA-JUIZ-UNICO`. Cada exemplo com `S` foi avaliado com `S = " fatia 3/5"` e `S = " fatia 3/?"`. Os resultados coincidiram nos dois casos. As referências apontam para as gramáticas simuladas.

### `PROXIMO.md`

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| `acorda._plano`, usado pela ACORDA e por `rc_sem_colher` | `- estado: armadaS` invalida o plano, pois o valor tem de ser exatamente `armada`. `# PROXIMO IDS` na primeira linha, com `- estado: armada` e os outros campos válidos abaixo, preserva o plano e a identidade da pasta. `bin/acorda.py:34`, `bin/acorda.py:44`, `bin/rc_sem_colher.py:344`. |
| `rc_sem_colher` e `colher_rc` | `- estado: POUSADAS` ainda é terminal. `- estado: fatia 3/5 POUSADA` e `- estado: fatia 3/? POUSADA` perdem o terminal. A leitura da trava usa `- travada por:` em campo próprio. A colheita aceita o terminal com marca `superado` e só aceita o plano armado com as condições da ACORDA. `bin/rc_sem_colher.py:187`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:613`, `bin/colher_rc.py:104`. |
| `codex_pergunta.sh --encadeia` | `- estado: armadaS` escapa da guarda que protege o plano armado de outra volta. Acrescentar `S` ao título depois do GO faz a comparação integral falhar. O próprio gerador escreve a primeira linha sem a fatia e a substitui ao armar. `bin/codex_pergunta.sh:590`, `bin/codex_pergunta.sh:607`, `bin/codex_pergunta.sh:611`. |

### BACKLOG

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| Hook, `rc_sem_colher`, censo e `interrompidas_estado` | `\| IDS \| descrição \| em voo \| …` some da leitura do bloco entre `OBRAS:INICIO` e `OBRAS:FIM`. A `/` invalida a célula de ID para o regex compartilhado. Com `ID` na primeira célula e `descriçãoS` na segunda, a linha mantém a identidade e o veredito da terceira célula. O extrator de token do censo, isoladamente, ainda vê `ID`, mas a linha inválida já ficou fora da lista que o alimenta. `bin/hook_stop_fila1.py:128`, `bin/hook_stop_fila1.py:266`, `bin/hook_stop_fila1.py:288`, `bin/rc_sem_colher.py:701`, `bin/disjuntor.py:3158`, `bin/disjuntor.py:3229`, `bin/interrompidas_estado.py:93`. |
| Marcadores, alarme e handoff | `ORDEM-VIVA-TOPO: IDS` passa a apontar para a string inteira, sem linha correspondente. `PRODUTO=IDS` em `RAIAS` também devolve a string inteira e perde a associação com a linha e a pasta canônicas. O handoff herda o veredito do ponteiro e sua busca literal de avais perde `\| IDS \|`. Já o contador bruto do alarme ainda conta a linha aberta do exemplo. `bin/hook_stop_fila1.py:266`, `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:717`, `bin/handoff_sessao.sh:71`, `bin/handoff_sessao.sh:172`, `bin/alarme_sessao_ociosa.py:90`. |
| `backlog_estado.py` | A busca com `ID` falha se a primeira célula virar `IDS`. Na célula de estado, `**POUSADA**S` ainda fecha, mas `S` antes de `**POUSADA**` perde o prefixo terminal. No escritor, 288 caracteres de texto mais `S` e os dois espaços da célula dão 300 e passam. Com 289, dão 301 e a porta recusa. A ferramenta mede a célula, não a linha inteira. `bin/backlog_estado.py:29`, `bin/backlog_estado.py:51`, `bin/hook_stop_fila1.py:66`. |
| `gerar_backlog_topo` e `fabricante_alvo` | No controle numérico `O9`, `\| O9S \| …` desaparece dos dois leitores. Com `O9` intacto e o sufixo na descrição, ambos continuam lendo `O9`. No topo público, a fatia após um título em negrito pode ficar fora do título extraído. `bin/gerar_backlog_topo.py:16`, `bin/gerar_backlog_topo.py:28`, `bin/fabricante_alvo.py:251`. |

### Commit e recibo [nao verificado]

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| `commit_msg.sh` → B3, e vínculo da árvore à obra | `OBRA: IDS` rende lista vazia de declarações. Num merge com essa única linha, o disjuntor devolve `rc=1` e o hook recusa antes de consultar o recibo. O mesmo parser impede vincular a árvore a `ID` por essa mensagem. Em commit comum, o hook passa pela guarda LEI-AKITA, sem aplicar a porta de merge. `bin/commit_msg.sh:25`, `bin/commit_msg.sh:33`, `bin/commit_msg.sh:43`, `bin/disjuntor.py:1500`, `bin/disjuntor.py:1540`, `bin/disjuntor.py:2375`. |
| `APROVA-DIFF` | `APROVA-DIFF IDS guardado=<sha256>` e `APROVA-DIFF ID guardado=<sha256>S` falham. O recibo canônico da pasta `logs/ID/final/` continua legível com o digest correto. Se o merge guardado chega à porta com declaração válida e só um recibo ornamentado, falta o digest aprovado para a obra e a porta devolve `rc=5`. `bin/disjuntor.py:2465`, `bin/disjuntor.py:2515`, `bin/disjuntor.py:2532`. |
| Ativação do AVAL-CONFERIDO e assunto de pouso | `OBRA: AVAL-CONFERIDO-NO-CENSO-0712-1345S` passa pelo pré-filtro do Git, mas falha na comparação da linha exata, mesmo com `AVAL:` correto. Já o assunto `POUSO IDS` continua lido como `POUSO ID`. São dois leitores distintos. `bin/disjuntor.py:3293`, `bin/disjuntor.py:3361`, `bin/rc_sem_colher.py:181`, `bin/rc_sem_colher.py:431`. |

### RELATO

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| Marca V6, colheita e vigia | `- 15:10 colhido IDS c25/r.rc (15:05)` perde a marca. Também perde se `S` entrar entre o caminho e a abertura do horário. `- 15:10 colhido ID c25/r.rc (15:05)S` conserva a chave `(ID, c25/r.rc, 15:05)`. O mesmo vale para `superado`. `colher_rc` e `rito colheita` recusam a marca sem a chave esperada. O vigia deixa de reconhecê-la como colhida por essa via, inclusive para recibos de aval. `bin/rc_sem_colher.py:162`, `bin/rc_sem_colher.py:190`, `bin/rc_sem_colher.py:209`, `bin/rc_sem_colher.py:487`, `bin/colher_rc.py:90`, `bin/rito.py:41`. |
| Topo, `lei:` e `PAREI: !` | `lei: IDS falta regra` e `PAREI: ! IDS \| espera Ronald` preservam `ID` e estacionam a obra andável. O mesmo vale abaixo de uma linha de diário enquanto estiverem no topo. Depois da primeira `## ` ou do segundo `# RELATO`, ficam fora. Stop, alarme, vigia e handoff consultam esse recorte ou o veredito dele. `bin/disjuntor.py:1062`, `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:1733`, `bin/rc_sem_colher.py:799`, `bin/alarme_sessao_ociosa.py:143`, `bin/handoff_sessao.sh:101`. |
| Censo e `ESPERANDO:` | `PAREI: censo-IDS \| espera Codex` e `PAREI: censo-ID \| espera CodexS` perdem a forma literal e saem da faixa de censo. `ESPERANDO: IDS \| pid=42` falha por ter produtor com mais de uma palavra. Acrescentar o sufixo ao campo `pid=` também falha. `bin/disjuntor.py:3012`, `bin/hook_stop_fila1.py:475`, `bin/hook_stop_fila1.py:910`, `bin/hook_stop_fila1.py:925`. |
| B3 e `DESPACHO` | `ERRO-BOBO IDS: motivo` conserva `ID`, assim como `DESENHO IDS: …` se os campos obrigatórios valerem. Acrescentar a fatia a uma declaração B3 já lida muda o hash da linha. `DESPACHO IDS: …` deixa de casar. `DESPACHO ID: …S` conserva `ID` e permite a exceção se o corpo trouxer Sonnet e a causa exigida. `bin/disjuntor.py:960`, `bin/disjuntor.py:1015`, `bin/disjuntor.py:1121`, `bin/disjuntor.py:3931`, `bin/disjuntor.py:4034`. |

A identidade **muda como string** nos marcadores do BACKLOG. Nas declarações mecânicas de commit, recibo e colheita ornamentadas, ela **desaparece da leitura**. Nas posições de prosa aceitas, continua `ID`. `bin/hook_stop_fila1.py:266`, `bin/rc_sem_colher.py:679`, `bin/disjuntor.py:2201`, `bin/disjuntor.py:2465`, `bin/rc_sem_colher.py:162`.

## 3. Posição que respeita o literal

**Nenhuma atende ao aval inteiro com os leitores atuais.** Os três bloqueios são a linha `OBRA:` ancorada até o fim, o gerador automático da primeira linha do `PROXIMO.md` e a linha literal do censo no RELATO. Há posições compatíveis em parte, como a descrição do BACKLOG, o título de um `PROXIMO.md` fornecido à colheita e a cauda de uma marca V6 depois do horário. Para valer em todos os registros, o próximo passo é devolver ao chat a escolha entre ajustar o literal para permitir metadado separado e autorizar mudanças nos escritores e leitores. `x_aval.txt:1`, `bin/disjuntor.py:2201`, `bin/codex_pergunta.sh:590`, `bin/hook_stop_fila1.py:475`, `bin/backlog_estado.py:36`, `bin/rc_sem_colher.py:162`.

## 4. Histórico da DIA

- O histórico anexado mostra o pouso `0747ffc92` em **05/12**. O rótulo `f35` para esse pouso está **[nao verificado]** no extrato Git e aparece ligado ao mesmo commit no RELATO da cópia, em `pouso_f35/r.rc`. O pouso `c25`, `1bed50241`, consta em **10/12** nos dois anexos. `x_git_dia.txt:14`, `x_git_dia.txt:15`, `app/docs/RELATO.md:238`, `x_git_dia.txt:2`, `x_git_dia.txt:3`, `x_dia.txt:1`.
- A **3ª fatia é compatível com a sequência**. Depois dos dois pousos, a obra está viva com `RESTO-35` em cópia e `MOTOR-14` após o comboio. O ordinal registrado no contrato, o total `N` e a ausência de outros pousos fora do extrato ficam **[nao verificado]**. Os anexos exibem árvores diferentes para `1bed50241`, `a2e7ae55d` e `3188e126d`. A árvore exata fica **[nao verificado]**. `x_aval.txt:1`, `x_dia.txt:10`, `x_git_dia.txt:3`, `x_dia.txt:1`.

## 5. Selos que mordem

- **Commit e recibo:** `test_b3_solta_sozinho.sh` cobre declaração inválida, vínculo da árvore e recibo por identidade. `test_wrapper2_lista_fechada.sh` cobre o recibo exato, outra identidade e quebra de linha. `test_censo_antes_da_vaga.sh` cobre a linha exata do merge de ativação. `bin/tests/test_b3_solta_sozinho.sh:662`, `bin/tests/test_wrapper2_lista_fechada.sh:164`, `bin/tests/test_censo_antes_da_vaga.sh:664`, `bin/tests/test_censo_antes_da_vaga.sh:1809`.
- **Plano e colheita:** `test_acorda.sh` muda o estado de um plano armado. `test_codex_pergunta.sh` cobre plano armado de outra volta e alteração depois do GO. `test_colher_rc.sh` e `test_rc_sem_colher.sh` cobrem a chave V6, o plano e o efeito de perder a marca. `bin/tests/test_acorda.sh:524`, `bin/tests/test_codex_pergunta.sh:1252`, `bin/tests/test_colher_rc.sh:167`, `bin/tests/test_colher_rc.sh:224`, `bin/tests/test_rc_sem_colher.sh:1257`.
- **Fila e topo:** `test_hook_nao_cobra_congelado.sh` e `test_raias_viva.sh` cobrem ponteiro ausente ou parado. `test_parei_estaciona_so_a_obra.sh` cobre o ID e as bordas do topo. `test_censo_antes_da_vaga.sh` cobre a faixa de censo. `test_agente_no_modelo.sh` cobre o despacho por obra. `bin/tests/test_hook_nao_cobra_congelado.sh:143`, `bin/tests/test_raias_viva.sh:68`, `bin/tests/test_parei_estaciona_so_a_obra.sh:70`, `bin/tests/test_parei_estaciona_so_a_obra.sh:210`, `bin/tests/test_censo_antes_da_vaga.sh:1231`, `bin/tests/test_agente_no_modelo.sh:212`.
- O teto de 300 tem guarda no escritor opcional. Um selo que exija `fatia k/N` nos quatro registros fica **[nao verificado]**. Os resultados acima vêm da leitura e da simulação em memória. Nenhum selo foi rodado. `x_leis_vivo.md:137`, `bin/backlog_estado.py:51`.

## 12/12 16:22 · sessao 954f0c4b11d2 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: rodar a sonda na sombra para identificar a etapa e a causa por evento | onde: app/ponto/tests/folha_c89_sonda.py:233

## 1. Por que a main pode deixar a fila pendente

O anexo de produção mostra **46 dos 48 eventos listados ainda sem baixa**, com **77 pendentes no total, todos com zero tentativas e sem erro**. O mais antigo foi criado em 07/12. O anexo da sombra mostra cinco grupos de colaborador com falha. A causa por colaborador e a passagem efetiva de cada evento pelo consumidor da main estão **[nao verificado]**. As linhas dos anexos abaixo são contadas a partir da primeira linha de conteúdo. (x_producao.txt:3, x_producao.txt:9, x_falha_sombra.txt:3)

Na **main**, se a rodada chega ao lote e recebe `adiar=True` sem falha, ela soma `adiados` e deixa `processado_em`, `tentativas` e `erro` como estavam. A próxima chamada pode pegar o mesmo evento. Uma exceção capturada ou uma falha registrada pelo processamento tem prioridade e incrementa as tentativas. O anexo traz o chamador, mas a implementação dos auxiliares da main está **[nao verificado]**. (x_consumidor_main.txt:47, x_consumidor_main.txt:54, x_consumidor_main.txt:66, x_consumidor_main.txt:86)

Na **candidata**, há duas guardas de negócio que explicam essa assinatura. A sonda abaixo identifica quando elas são efetivamente chamadas e quais motivos retornam. (app/chamados/reconciliador.py:2108, app/chamados/reconciliador.py:2120)

- **Chamado de cobrança sem furo, CSF.** Para uma cobrança viva de uma célula candidata dos dias do lote, qualquer lista não vazia de impedimentos adia. A lista pode vir de via ou código da lavra, marco pendente, relógio, dia sem encerramento, cobrança órfã de regeneração ou resposta sem veredito na conversa de origem ou destino. Um teste cobre o evento ainda pendente com zero tentativas **depois** do teto, enquanto a conversa segue aberta, e a baixa após a devolução da pergunta. Cinco dias são compatíveis com uma guarda persistente. A guarda concreta dos cinco colaboradores está **[nao verificado]**. (app/chamados/reconciliador.py:2147, app/chamados/reconciliador.py:2164, app/ponto/supra_juiz.py:648, app/ponto/supra_juiz.py:754, app/ponto/supra_juiz.py:785, app/ponto/tests/test_e4b_c12_conversa.py:174)
- **Pergunta órfã.** A etapa varre o colaborador inteiro. Uma órfã viva, sem resposta, com a lâmpada do próprio marco acesa, adia pelo teto se o dia for hoje ou futuro, ou se o encerramento ainda depender do relógio. Turno aberto sem escala ou ausência de previsto deixam a pergunta viva por essa via, sem retornar `TETO`. Assim, a idade do evento também não identifica a pergunta que o segura. (app/chamados/reconciliador.py:1352, app/chamados/reconciliador.py:1368, app/chamados/reconciliador.py:1392, app/chamados/reconciliador.py:1453, app/chamados/reconciliador.py:1470)

Na main, o pedido financeiro, quando presente e ainda sem recálculo, vem antes do juízo do lote. Fábrica de perguntas e ponta pequena também são chamadas mesmo com `adiar=True`, em etapa própria, se o fluxo chegar lá. O efeito em chamado ou pergunta depende da guarda encontrada. Defasagem do gravado, retenção no TXT e defeito vivo de produção para estes cinco estão **[nao verificado]**. (x_consumidor_main.txt:45, x_consumidor_main.txt:54, x_consumidor_main.txt:57, x_consumidor_main.txt:74, x_producao.txt:3)

## 2. O que muda na candidata

| Caminho | Efeito se ocorrer após o pouso | [nao verificado]
|---|---|
| **Vínculo da lavra.** Célula ausente ou com identidade divergente, referência inválida, despacho suspenso ou evento legado anterior a um carimbo da célula. | A candidata pode gravar `sem vínculo demonstrável com a lavra` e cobrar uma tentativa daquele evento **sem lançar exceção**. Uma foto identificada como superada tem outro tratamento: baixa com a relavra admitida na unidade quando esta pode baixar, ou com prova de que a sucessora já baixou. Sem essa prova, pode ficar adiada. (app/chamados/reconciliador.py:1814, app/chamados/reconciliador.py:1832, app/chamados/reconciliador.py:1871, app/chamados/reconciliador.py:1908) |
| **Publicação esgotada da mesma foto.** | Pode barrar a admissão e debitar o evento que reencontra aquela foto. A seleção que retém a foto exige `publicacao=True` e a mesma identidade da lavra. Há teste em que um evento comum esgotado continua no alarme e outro evento da mesma foto baixa. (app/chamados/reconciliador.py:88, app/chamados/reconciliador.py:119, app/chamados/reconciliador.py:1821, app/ponto/tests/test_folha_online_defasagem.py:191) |
| **Pedido financeiro.** | Referência a outro banco ou schema, pedido sem vínculo vigente, selo de estoque incompleto ou divergente, erro do escritor ou ausência de lavra fora dos vetos admitidos podem cobrar tentativa **só do pedido que falhou**. A etapa financeira bem-sucedida pode ficar carimbada mesmo se a unidade de célula falhar depois. (app/chamados/reconciliador.py:1723, app/chamados/reconciliador.py:1752, app/chamados/reconciliador.py:1973, app/chamados/reconciliador.py:1993, app/chamados/reconciliador.py:2034, app/chamados/reconciliador.py:2075, app/ponto/tests/test_folha_online_defasagem_c27_fila.py:347) |
| **Exceção na unidade de célula.** | Rejunção, retratação estrita, fecho, S2, entrega da relavra, fábrica ou ponta pequena podem desfazer os efeitos da unidade e gerar diagnóstico para os eventos do lote travado. A main do anexo já conta exceções e falhas reportadas, mas sua etapa de fábrica e HE roda separada do bloco anterior. (app/chamados/reconciliador.py:1791, app/chamados/reconciliador.py:1856, app/chamados/reconciliador.py:1877, app/chamados/reconciliador.py:2102, app/chamados/veredito_lavrado.py:266, app/ponto/portas/celula.py:1258, x_consumidor_main.txt:50, x_consumidor_main.txt:57, x_consumidor_main.txt:72) |

Se a mesma falha persistir e o diagnóstico for gravado em cinco passadas, o evento chega ao teto de **5**, fica sem baixa, sai da seleção viva e entra no contador de mortos. A exceção na gravação do diagnóstico tem tratamento próprio e pode deixar o placar com falha sem avançar a tentativa. No mensal, falhar antes da entrega pode deixar a relavra por fazer. Se uma relavra com invalidação falhar na apuração e a invalidação for efetivada, a prontidão de uma projeção aberta pode passar a `projecao_vencida`. O efeito nas rubricas, no TXT e no gravado destes cinco está **[nao verificado]**. (app/chamados/reconciliador.py:1548, app/chamados/reconciliador.py:1593, app/chamados/reconciliador.py:1890, app/chamados/reconciliador.py:2047, app/ponto/portas/celula.py:1245, app/ponto/services/fechamento.py:630, app/ponto/services/fechamento.py:2125, app/folha/export.py:1223)

A candidata mantém a saída saudável de **adiado**. A falha por vínculo legado é um comportamento adicional diante do código fornecido da main e pode ser regressão de compatibilidade se o evento antigo tiver uma sucessão legítima. Uma exceção numa etapa já presente na main pode revelar um problema comum, mas o trecho da main também a debitaria se ela ocorresse ali. A classificação dos cinco depende da etapa observada na sombra. (app/chamados/reconciliador.py:1814, app/chamados/reconciliador.py:1869, app/chamados/reconciliador.py:1930, x_consumidor_main.txt:66, x_consumidor_main.txt:74, x_falha_sombra.txt:3, [nao verificado])

## 3. Sonda para a sombra

Use o bloco como `logs/sombra/sonda_falhas_c90.py` e rode `SOMBRA_ARVORE=/caminho/da/copia/app bash bin/sombra.sh --rodar sonda_falhas_c90.py`. A chamada consome **a fila inteira uma vez**, como na primeira passagem do DIFF, e detalha os cinco IDs. Os observadores delegam aos juízes reais. O código captura exceções antes do truncamento da fila e imprime também os diagnósticos que dispensam exceção. (bin/sombra.sh:182, bin/sombra.sh:615, app/scripts/folha_c21_sessao.sh:81, app/ponto/tests/folha_c89_sonda.py:210, app/chamados/reconciliador.py:1741, app/chamados/reconciliador.py:1890)

A sonda reutiliza o executor temporário da c89 para **`ponto.0079` e `escala.0046`**, a proteção de sequências e a conferência pós-rollback. A transação externa usa o mesmo autocommit desligado da c89, com savepoint SQL e `raise` ao fim. Isso permite que o consumidor abra seu próprio `atomic(durable=True)` sem um `atomic()` Django externo na pilha. A saída remove CPF e os nomes mascarados pela sombra. Sintaxe conferida localmente. Execução na sombra **[nao verificado]**. (app/ponto/tests/folha_c89_sonda.py:33, app/ponto/tests/folha_c89_sonda.py:105, app/ponto/tests/folha_c89_sonda.py:145, app/ponto/tests/folha_c89_sonda.py:451, app/ponto/tests/folha_c89_sonda.py:468, app/chamados/reconciliador.py:1993, bin/sombra_mascara.py:63)

```python
import io
import logging
import re
import runpy
import sys
import traceback
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from unittest.mock import patch

sys.dont_write_bytecode = True

from django.conf import settings
from django.db import connection, transaction
from chamados import reconciliador as rec
from escala.models import EventoCelula
from ponto import supra_juiz

ALVOS = (220, 727, 902, 1039, 1086)
PESSOA = re.compile(r"\b(?:colaborador|usu[aá]rio)\s+\d{5,}\b", re.I)
CPF = re.compile(r"(?<!\d)\d{3}\.?\d{3}\.?\d{3}-?\d{2}(?!\d)")
ETAPAS = set("""
    _consumir_recalculo_da_regen _vinculo_da_lavra _consumir_unidade_celula
    trava_na_ordem _entregar_relavra perguntas_da_relavra_do_destino lavrar
    _processar_eventos_do_colaborador rejuntar_celula_dos_vivos
    rejuntar_perguntas_dos_eventos retratar_perguntas_absolvidas_por_celula
    _retratar_cobrancas_das_celulas_do_lote retratar_chamados_absolvidos_por_celula
    retratar_premissa_morta_colab encerrar_orfas_pela_lampada fechar_pelo_marco_colab
    perguntar_por_eventos decidir_eventos
""".split())

registros = defaultdict(list)
guardas = defaultdict(set)
visto = set()


def limpar(texto):
    return CPF.sub("[CPF]", PESSOA.sub("[nome]", texto))


def registrar(cid, exc, etapa, eventos=()):
    quadros = traceback.extract_tb(exc.__traceback__)
    etapa = next((q.name for q in reversed(quadros) if q.name in ETAPAS), etapa)
    chave = (cid, id(exc), etapa)
    if chave in visto:
        return
    visto.add(chave)
    cauda = "".join(traceback.format_exception(exc)).splitlines()[-6:]
    registros[cid].append((exc, limpar(
        f"etapa={etapa} eventos={tuple(eventos)} "
        f"classe={type(exc).__module__}.{type(exc).__qualname__} mensagem={exc}\n"
        + "\n".join(cauda)
    )))


def captar(_logger, _msg, *args, **kwargs):
    exc = sys.exc_info()[1]
    frame = sys._getframe(1)
    etapa = frame.f_code.co_name
    while exc is not None and frame is not None:
        codigo = frame.f_code
        if codigo is rec._consumir_unidade_celula.__code__:
            cid = frame.f_locals["colab_id"]
            if cid in ALVOS:
                registrar(cid, exc, etapa, frame.f_locals.get("ids_da_unidade", ()))
            return
        if codigo is rec.consumir_eventos_celula.__code__:
            cid = frame.f_locals.get("colab_id")
            evento = frame.f_locals.get("evento")
            if cid in ALVOS:
                registrar(cid, exc, "financeiro", () if evento is None else (evento.pk,))
            return
        frame = frame.f_back


csf_real = supra_juiz.pode_executar_csf
orfa_real = rec.veredito_orfa
vinculo_real = rec._vinculo_da_lavra


def csf(ch, cel, **kwargs):
    valor = csf_real(ch, cel, **kwargs)
    if (valor and ch.colaborador_id in ALVOS
            and sys._getframe(1).f_code is rec._retratar_cobrancas_das_celulas_do_lote.__code__):
        guardas[ch.colaborador_id].add(
            f"etapa=CSF chamado={ch.pk} dia={cel.data} guardas={valor}")
    return valor


def orfa(p, *args, **kwargs):
    valor = orfa_real(p, *args, **kwargs)
    if valor == rec.TETO and p.disputa.colaborador_id in ALVOS:
        guardas[p.disputa.colaborador_id].add(
            f"etapa=órfã pergunta={p.pk} dia={p.data_evento} guarda=teto")
    return valor


def vinculo(evento, celula, banco):
    valor = vinculo_real(evento, celula, banco)
    if evento.colaborador_id in ALVOS and valor != (True, False):
        pedido = evento.pedido_recalculo
        politica = isinstance(pedido, dict) and "politica_lavra" in pedido
        campos = ("gerada_em", "regenerada_em", "editada_em", "julgada_em", "veredito_em")
        posteriores = [campo for campo in campos if celula is not None
                       and getattr(celula, campo) is not None
                       and getattr(celula, campo) > evento.criado_em]
        guardas[evento.colaborador_id].add(
            f"etapa=vínculo evento={evento.pk} célula={getattr(celula, 'pk', None)} "
            f"vínculo={valor[0]} superada={valor[1]} política={politica} "
            f"carimbos_posteriores={posteriores}")
    return valor


class FimEnsaio(Exception):
    pass


def sondar():
    if (settings.SETTINGS_MODULE != "config.settings.sombra"
            or connection.vendor != "postgresql"
            or connection.settings_dict["NAME"] != "sombra"
            or connection.settings_dict["HOST"] != "sombra_db"
            or not connection.get_autocommit()):
        raise RuntimeError("Conexão fora da sombra ou sem autocommit inicial.")
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise RuntimeError("Conexão fora de sombra/juliani.")

    c89 = runpy.run_path("/app/ponto/tests/folha_c89_sonda.py")
    catalogo = c89["retrato_schema"]()
    foto = c89["foto_reversao"](sem_coluna_temporaria=True)
    connection.set_autocommit(False)
    try:
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ")
        c89["proteger_sequencias"]()
        with transaction.atomic():
            c89["aplicar_migracoes_temporarias"](catalogo)

        with c89["reverter_ato"]("sonda_falhas_c90"):
            fila = rec.eventos_pendentes().filter(colaborador_id__in=ALVOS)
            antes = {pk: tent for pk, tent in fila.values_list("pk", "tentativas")}
            with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
                with patch.object(logging.Logger, "exception", captar), \
                     patch.object(logging.Logger, "handle", lambda *_: None), \
                     patch.object(supra_juiz, "pode_executar_csf", csf), \
                     patch.object(rec, "veredito_orfa", orfa), \
                     patch.object(rec, "_vinculo_da_lavra", vinculo):
                    c89["executar_callbacks"]()
                    placar = rec.consumir_eventos_celula()

            linhas = list(EventoCelula.objects.filter(pk__in=antes).order_by("pk").values_list(
                "pk", "colaborador_id", "tentativas", "processado_em", "erro"))
            print("placar", placar)
            for cid in ALVOS:
                print(f"colab={cid}")
                for guarda in sorted(guardas[cid]):
                    print(limpar(guarda))
                for _, texto in registros[cid]:
                    print(texto)
                for pk, dono, tent, baixa, erro in linhas:
                    if dono != cid:
                        continue
                    diagnostico = erro.removeprefix(f"evento={pk} ")
                    etapa = "fila"
                    if diagnostico.startswith("sem vínculo demonstrável"):
                        etapa = "vínculo da lavra"
                    elif diagnostico.startswith("origem=") and " esgotada " in diagnostico:
                        etapa = "publicação da foto"
                    print(limpar(f"etapa={etapa} evento={pk} baixa={baixa is not None} "
                                 f"tentativas={antes[pk]}->{tent} erro={erro or '-'}"))
                if not registros[cid]:
                    print("classe=- mensagem=- traceback=- (sem exceção capturada)")
            raise FimEnsaio()
    finally:
        connection.run_on_commit.clear()
        connection.rollback()
        connection.set_autocommit(True)
        if (c89["retrato_schema"]() != catalogo
                or c89["foto_reversao"](sem_coluna_temporaria=True) != foto):
            raise RuntimeError("Catálogo ou dados divergentes após rollback.")


try:
    sondar()
except FimEnsaio:
    print("ROLLBACK conferido", flush=True)
except Exception as exc:
    registrar(None, exc, "sonda")
    print(registros[None][-1][1], flush=True)
    raise SystemExit(1) from None
```

## 4. Cura na origem e regra do DIFF

- **Se a sonda confirmar rejeição de legado legítimo pela c90**, o sítio é a admissão em `_vinculo_da_lavra` e a prova de sucessão em `_consumir_unidade_celula`. A regra proposta é reconhecer o legado como superado somente com prova do mesmo fato e da relavra sucessora, sob trava. A porta `emitir_evento_celula` já grava a identidade completa das novas emissões. **RED:** evento legado da mesma célula, carimbo posterior e sucessão comprovável. Antes da baixa da sucessora, zero tentativas e sem baixa do legado. Depois, baixa do legado sem repetir efeitos. Controle com célula ausente ou vínculo ambíguo continua falhando. (app/chamados/reconciliador.py:1832, app/chamados/reconciliador.py:1908, app/ponto/portas/celula.py:1176, app/ponto/tests/test_folha_online_defasagem.py:177, app/ponto/tests/test_folha_online_defasagem.py:229)
- **Se a sonda confirmar guarda de negócio válida**, preserve o adiamento e acompanhe a condição que o libera. Para CSF com conversa, o sítio de uma eventual correção é a porta que grava o veredito e acorda as células afetadas. Para cobrança órfã de regeneração, o rejulgamento pertence ao emissor. **RED:** chamar o consumidor antes e depois da liberação, manter chamado e pergunta protegidos com zero tentativas enquanto a guarda vigora, depois obter baixa e uma única trilha. A cópia já tem testes para conversa, teto e reentrega após devolução. (app/chamados/models.py:3876, app/chamados/signals.py:287, app/escala/services/regeneracao.py:20, app/ponto/tests/test_e4b_c12_conversa.py:174, app/ponto/tests/test_e4b_c12_conversa.py:197, app/ponto/tests/test_e4b_c5_sem_banco.py:430)
- **Se sair uma exceção real**, o sítio da cura é a etapa que a produziu. **RED:** reproduzir o dado mínimo pela função real, exigir que a causa original fique observável e que a unidade desfaça os efeitos quando falhar, e verificar baixa e efeitos únicos após corrigir a origem. O erro específico e a correção correspondente estão **[nao verificado]**. (app/chamados/reconciliador.py:1856, app/chamados/reconciliador.py:1877, app/ponto/portas/celula.py:1256)
- **No DIFF**, `drenar_fila` precisa distinguir, por **ID de evento**, baixa, adiamento com motivo observado, e falha. `adiados` agregado sozinho é insuficiente. Preserve o vermelho para falha do consumidor, débito novo, morto, pedido mensal sem baixa ou pendência sem causa demonstrada. Uma guarda comprovada do estoque inicial pode aparecer no relatório como pendência esperada. Se ela impedir a medição de um ato ou a comparação do gravado, marque a medição como bloqueada com o ID e o motivo. **RED da sonda:** no mesmo ensaio, um evento legitimamente adiado e outro com falha. O primeiro aparece no relatório e o segundo continua derrubando o DIFF. (app/ponto/tests/folha_c89_sonda.py:210, app/ponto/tests/folha_c89_sonda.py:227, app/ponto/tests/folha_c89_sonda.py:412, app/chamados/reconciliador.py:1847, app/chamados/reconciliador.py:1871, app/chamados/reconciliador.py:1890)

## 12/12 16:19 · sessao 430fe3509e76 · RETRATO-CAI-NO-LINK · leitura · origem=Code

RESUMO: achado | proximo: preencher USUARIO_ID e rodar a sonda | onde: bin/sonda_leitura.sh:239

`USUARIO_ID` recebe o mesmo ID passado em `--usuario`. O ID da sonda anterior está [nao verificado]. O envelope aceita um arquivo `.py`, executa no schema `juliani` e configura a role `leitor`. O Python abre uma transação `REPEATABLE READ, READ ONLY`. O envelope mantém sua própria trilha de execução. `app/folha/management/commands/sondar_botoes_do_retrato.py:13` · `bin/sonda_leitura.sh:68` · `bin/sonda_leitura.sh:140` · `bin/sonda_leitura.sh:239` · `bin/sonda_leitura.sh:248` · `app/chamados/management/commands/medir_ramo_slot_celula.py:266`

Cada par entra em uma única linha agregada. `+` reúne guardas do mesmo tipo de verbo e `|` mantém a correspondência entre tipos de verbo e guardas. `glpi_misto` indica ofertas sem formulário com e sem ticket no mesmo par. Outubro é apurado pela data civil. A sintaxe e a soma foram exercitadas em memória. A execução em produção e a repartição das 30 ocorrências estão [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1039` · `app/chamados/services/tarefa_do_dia.py:1044` · `app/chamados/models.py:52`

```python
# Imports padrão conferidos em app/core/observ.py:7 e :9,
# app/folha/tests/test_os6_botao_do_dia_c2.py:3 e :9,
# app/folha/management/commands/sondar_botoes_do_retrato.py:3.
import logging
import sys
from contextlib import contextmanager
from datetime import date
from functools import partial
from unittest.mock import patch

# app/folha/management/commands/sondar_botoes_do_retrato.py:18
# app/chamados/management/commands/medir_ramo_slot_celula.py:9 e :11
from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

# app/chamados/services/fio.py:405
# app/colaboradores/models.py:283
# app/colaboradores/views.py:940, :944 e :953
# app/folha/export.py:1356
# app/folha/retrato_folha.py:971 e :1022
# app/ponto/precedencia.py:242 e :259
from chamados.services import fio
from colaboradores.models import Colaborador
from colaboradores.views import (
    _pode_abrir_porta_do_retrato,
    _pode_ver_retratos_na_gaveta,
    _retratos_visiveis_na_gaveta,
)
from folha.export import ROTULO_DO_MOTIVO_DIARIO
from folha.retrato_folha import linhas_por_colab_do_retrato, portas_e_dias_da_linha
from ponto.precedencia import fatos_do_dia, fatos_do_periodo

USUARIO_ID = None  # ID passado em --usuario na sonda original.
MOTIVOS_DIARIOS = {*ROTULO_DO_MOTIVO_DIARIO, "ferias_com_batida"}


class ErroDaSonda(RuntimeError):
    pass


def local_do_erro(pilha):
    while pilha.tb_next is not None:
        pilha = pilha.tb_next
    return f"{pilha.tb_frame.f_code.co_filename}:{pilha.tb_lineno}"


def guarda_da_pergunta(locais):
    # Lê o cache preenchido pelo predicado que já devolveu False.
    # app/chamados/services/apresentacao_resposta.py:17
    # app/chamados/services/fio.py:380
    leitura = vars(locais["resposta"])["leitura"]
    if not leitura.respondida:
        return "sem_resposta_vigente"
    if leitura.resposta.validada_em:
        return "ja_validada"
    if locais["pergunta"].pendencia_admin:
        return "pendencia_admin"
    return locais["estado_aplicacao"]["estado"]


@contextmanager
def observar_fio(falhas):
    cod_alvos = fio.alvos_disponiveis_no_fio.__code__
    cod_cabecalho = fio.disputa_do_cabecalho_no_fio.__code__
    cod_validar = fio.pode_validar_pergunta_no_fio.__code__
    cod_testemunha = fio.estado_aplicacao_no_fio.__code__
    cod_fatos = fatos_do_periodo.__code__
    cabecalhos, recusas, ofertas = {}, {}, {}

    def colher(frame, evento, valor):
        codigo = frame.f_code
        if evento == "exception" and codigo in (cod_testemunha, cod_fatos):
            _, erro, pilha = valor
            if isinstance(erro, Exception):
                falhas.append(f"{type(erro).__name__} em {local_do_erro(pilha)}")
        elif evento == "return":
            if codigo is cod_cabecalho:
                pai = frame.f_back.f_locals
                cabecalhos[pai["chave"]] = (
                    bool(valor), tuple(p.pk for p in pai["selecionadas"]),
                )
            elif codigo is cod_validar and valor is False:
                chave = frame.f_back.f_back.f_locals["chave"]
                locais = frame.f_locals
                recusas[chave, locais["pergunta"].pk] = guarda_da_pergunta(locais)
            elif codigo is cod_alvos and valor is not None:
                alvos = frame.f_locals["alvos"]
                for chave, (chamado, tem_formulario) in valor.items():
                    if chamado is not None and not tem_formulario:
                        _, pergunta_id, verbo = alvos[chave]
                        ofertas.setdefault(chave[1], []).append(
                            (chave, chamado, pergunta_id, verbo),
                        )
        return colher

    def selecionar(frame, evento, valor):
        codigo = frame.f_code
        if codigo is cod_cabecalho and frame.f_back.f_code is not cod_alvos:
            return None
        if codigo is cod_validar:
            gerador = frame.f_back
            if gerador.f_code.co_name != "<genexpr>" or gerador.f_back.f_code is not cod_alvos:
                return None
        if codigo in (cod_alvos, cod_cabecalho, cod_validar, cod_testemunha, cod_fatos):
            frame.f_trace_lines = False
            return colher
        return None

    anterior = sys.gettrace()
    sys.settrace(selecionar)
    try:
        yield ofertas, cabecalhos, recusas
    finally:
        sys.settrace(anterior)


def classificar(oferta, cabecalhos, recusas):
    chave, chamado, pergunta_id, verbo = oferta
    tem_glpi = bool(chamado.ticket_id_glpi)
    if verbo == "decidir" and tem_glpi:
        return verbo, {"ticket_glpi"}, tem_glpi
    if verbo != "validar":
        raise ErroDaSonda("Oferta sem formulário com guarda desconhecida")

    tem_cabecalho, selecionadas = cabecalhos[chave]
    guardas = set()
    if pergunta_id is not None:
        rotulo = "validar_com_pergunta"
    elif chamado.modulo_origem == "gps_fora_geofence":
        rotulo = "validar_geofence"
        guardas.add("geofence_sem_gps")
    else:
        rotulo = "validar_sem_pergunta"

    if not selecionadas:
        if not guardas:
            guardas.add("sem_pergunta_elegivel")
    elif not tem_cabecalho:
        guardas.add("sem_disputa_cabecalho")
    else:
        guardas.update(recusas[chave, pk] for pk in selecionadas)
    return rotulo, guardas, tem_glpi


def motivo_gravado(linha, iso):
    # app/folha/retrato_folha.py:104
    # app/folha/portas_retencao.py:309
    # app/folha/fora_da_folha.py:286
    for campo in ("motivos_por_dia", "tarefas_retencao"):
        motivos = {r["motivo"] for r in linha.get(campo) or () if r.get("data") == iso}
        if motivos:
            if motivos - MOTIVOS_DIARIOS:
                raise ErroDaSonda("Código de motivo diário desconhecido")
            return "+".join(sorted(motivos))
    return "sem_motivo_gravado"


def contar(usuario, agora, falhas):
    pares = {}
    pode_abrir = partial(_pode_abrir_porta_do_retrato, usuario)
    retratos = _retratos_visiveis_na_gaveta(usuario).filter(
        mes=11, ano=2026, empresa_id__in=(1, 2, 3, 4),
    ).order_by("empresa_id")
    for foto in retratos:
        linhas = linhas_por_colab_do_retrato(foto)
        ids = {linha["colab"] for linha in linhas.values() if linha.get("colab")}
        colabs = {
            str(pk): colab
            for pk, colab in Colaborador.objects.select_related("empresa").in_bulk(ids).items()
        }
        for cid, linha in linhas.items():
            colab = colabs.get(cid)
            if colab is None or colab.empresa_id != foto.empresa_id:
                continue
            with observar_fio(falhas) as (ofertas, cabecalhos, recusas):
                _, dias = portas_e_dias_da_linha(
                    linha, colab=colab, agora=agora, usuario=usuario,
                    pode_abrir=pode_abrir, somente_estados=True,
                )
                for iso, estado in dias.items():
                    if estado["estado"] != "acao_indisponivel":
                        continue
                    dia = date.fromisoformat(iso)
                    por_verbo, tickets = {}, set()
                    for oferta in ofertas[dia]:
                        verbo, guardas, tem_glpi = classificar(oferta, cabecalhos, recusas)
                        por_verbo.setdefault(verbo, set()).update(guardas)
                        tickets.add(tem_glpi)
                    verbos = sorted(por_verbo)
                    chave = (
                        foto.empresa_id, "|".join(verbos),
                        "|".join("+".join(sorted(por_verbo[v])) for v in verbos),
                        motivo_gravado(linha, iso),
                        fatos_do_dia(colab, dia)["faixa"] or "sem_dados",
                    )
                    par = (colab.pk, dia)
                    if par in pares:
                        raise ErroDaSonda("Par colaborador-data repetido")
                    pares[par] = chave, tickets, (dia.year, dia.month) == (2026, 10)
    return pares


def estatisticas(itens):
    return (
        len(itens),
        len({cid for cid, _, _ in itens}),
        sum(outubro for _, _, outubro in itens),
        sum(tickets == {True} for _, tickets, _ in itens),
        sum(len(tickets) == 2 for _, tickets, _ in itens),
        sum(outubro and tickets == {True} for _, tickets, outubro in itens),
        sum(outubro and len(tickets) == 2 for _, tickets, outubro in itens),
    )


def emitir(pares):
    grupos, total = {}, []
    for (cid, _), (chave, tickets, outubro) in pares.items():
        item = (cid, tickets, outubro)
        grupos.setdefault(chave, []).append(item)
        total.append(item)
    print(
        "empresa", "verbo", "guarda", "motivo", "faixa", "pares", "colaboradores",
        "pares_outubro", "pares_glpi_sim", "pares_glpi_misto",
        "pares_outubro_glpi_sim", "pares_outubro_glpi_misto", sep="\t",
    )
    for chave, itens in sorted(grupos.items()):
        print(*chave, *estatisticas(itens), sep="\t")
    print("TOTAL", "", "", "", "", *estatisticas(total), sep="\t")
    print("colaborador_id", "data", "verbo", "guarda", sep="\t")
    for (cid, dia), (chave, _, _) in sorted(pares.items()):
        print(cid, dia.isoformat(), chave[1], chave[2], sep="\t")


def main():
    if type(USUARIO_ID) is not int or USUARIO_ID <= 0:
        raise ErroDaSonda("Preencha USUARIO_ID com o ID usado em --usuario")
    falhas = []

    def observar_log(logger, registro):
        # Este diagnóstico instancia Exception e inclui a resposta no log.
        # app/chamados/services/materializacao.py:604 · app/core/observ.py:79
        if (registro.name == "chamados.materializacao"
                and registro.msg == "best-effort falhou: operacao=%s %s causa=%r"
                and registro.args[:1] == ("tipo_marco_divergente",)):
            return
        if registro.levelno >= logging.ERROR or (registro.exc_info and registro.exc_info[0]):
            falhas.append(f"Erro registrado em {registro.pathname}:{registro.lineno}")

    with patch.object(logging.Logger, "handle", observar_log), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_user")
            if cursor.fetchone()[0] != "leitor" or connection.schema_name != "juliani":
                raise ErroDaSonda("Execute pelo envelope como leitor no schema juliani")
        usuario = get_user_model().objects.filter(pk=USUARIO_ID).first()
        if usuario is None or not _pode_ver_retratos_na_gaveta(usuario):
            raise ErroDaSonda("Usuário inexistente ou sem acesso ao Retrato da Folha")
        pares = contar(usuario, timezone.now(), falhas)
        if falhas:
            raise ErroDaSonda(f"{len(falhas)} falha(s) durante a leitura. Primeira: {falhas[0]}")
    emitir(pares)


try:
    main()
except ErroDaSonda:
    raise
except Exception as erro:
    raise ErroDaSonda(
        f"{type(erro).__name__} em {local_do_erro(erro.__traceback__)}"
    ) from None
```

- `sem_pergunta_elegivel` — origem publica verbo errado. O `validar` residual aponta para um cartão sem pergunta elegível naquele turno. `app/chamados/services/tarefa_do_dia.py:886` · `app/chamados/services/fio.py:431` · `app/folha/tests/test_os6_botao_do_dia_c5.py:84`
- `ticket_glpi` — origem publica verbo errado para o cartão indicado. O `decidir` residual aponta para um cartão sem o formulário local de decisão. `app/chamados/services/tarefa_do_dia.py:886` · `app/chamados/services/fio.py:400` · `app/templates/chamados/partials/modal_fio.html:727`
- `geofence_sem_gps` — guarda certa, fica o aviso. `app/chamados/services/fio.py:389` · `app/chamados/services/fio.py:437` · `app/ponto/services/geofence.py:145`
- `sem_disputa_cabecalho` — guarda certa, fica o aviso. `app/chamados/services/fio.py:352` · `app/chamados/services/fio.py:440`
- `sem_resposta_vigente` — guarda certa, fica o aviso. `app/chamados/services/fio.py:382` · `app/chamados/juizes.py:1763`
- `ja_validada` — guarda certa, fica o aviso. `app/chamados/services/fio.py:382`
- `pendencia_admin` — guarda certa, fica o aviso. `app/chamados/services/fio.py:382`
- `espera_declarado_x_gravado` — guarda certa, fica o aviso. `app/chamados/services/fio.py:384`
- `indisponivel` — guarda certa, fica o aviso quando a testemunha devolve esse estado sem exceção. `app/chamados/services/fio.py:362` · `app/chamados/services/fio.py:384`
- `invalida` — guarda certa, fica o aviso. `app/chamados/services/fio.py:384` · `app/chamados/services/materializacao.py:1017`
- `bloqueada_competencia_entregue` — guarda certa, fica o aviso. `app/chamados/services/fio.py:385` · `app/chamados/services/materializacao.py:910`
- `bloqueada_sem_dia_do_fato` — guarda certa, fica o aviso. A seleção pelo turno já exclui a pergunta sem dia do fato. `app/chamados/services/fio.py:385` · `app/chamados/services/fio.py:431` · `app/chamados/juizes.py:351`

## 12/12 16:17 · sessao 8e5c72dc5882 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: tirar os vetos artificiais da c4 e rodar o seco real de worktrees pousadas ou fechadas | onde: x_mede_72.txt:14

**1. A via das 72 h continua no aval e ainda não pode ser a principal.** Nenhuma das datas fornecidas prova os três silêncios. O `ctime` data mudanças no inode do diretório. Os `mtime` datam alterações nos respectivos arquivos administrativos. O `%W` da c4 data a criação do diretório. A sonda usa `HEAD`, `index`, `gitdir` e `ORIG_HEAD` quando presentes, sem ler `commondir`. Para provar a via do aval seria preciso cobrir as 72 h com histórico de agente, job e commits atribuível à obra. O JSON de vaga registra chamadas do construtor, `jobs_vivos()` é uma fotografia e `pousos()` lê eventos de pouso e reversão no `HEAD`. `x_aval_1318.txt:1`, `x_mede_72.txt:13–18`, `bin/retencao_disco.py:815–818`, `bin/codex_pergunta.sh:423–441`, `bin/rc_sem_colher.py:431–445`, `bin/rc_sem_colher.py:465–484`.

**Caso concreto e dano real** — [nao verificado]. O anexo mostra 35 cópias rotuladas como abertas que passaram pelo filtro da sonda. Ela não verificou processo, `flock`, ref de rescaldo ou baixa. O dado deixa sem prova tanto um caso que reúna as condições da pergunta quanto um dano ocorrido. `x_mede_72.txt:5–21`, `x_mede_72.out.txt:1–4`, `x_mede_72.out.txt:14`.

**2. HEAD fora da `main` já é autorizado.** A cópia precisa passar por uma das vias do aval e pelos vetos. Gravada a ref para o **SHA efetivamente baixado**, ficam recuperáveis esse commit e seus ancestrais. A baixa elimina o checkout e seu estado administrativo próprio. Se a branch também baixar, perde-se seu nome local e pode-se perder o histórico que só existia no reflog. A presença de estado valioso desse tipo nas candidatas está [nao verificado]. A c4 ainda veta pela ancestralidade e, após remover a cópia, tenta `branch -d`. São dois pontos distintos a ajustar. `x_aval_1318.txt:1`, `bin/retencao_disco.py:604–609`, `bin/retencao_disco.py:755–760`, `bin/retencao_disco.py:869–890`.

**3. `__pycache__` ignorado pode sair** quando a única sobra for cache descartável, com arquivos regulares `.pyc` sob um componente real `__pycache__`. Exija `!!`, recuse links e qualquer outro conteúdo. A c4 também aceita `??`; a sonda só procura a substring `__pycache__` em linhas `!!`. Os 20 da sonda ainda precisam passar pela regra do produtor. `x_aval_1318.txt:1`, `bin/retencao_disco.py:585–603`, `bin/tests/test_retencao_copias.sh:159–172`, `x_mede_72.txt:17–19`, `x_mede_72.out.txt:15`.

**4. O vínculo com a obra é necessário. O nome é uma forma de prová-lo.** Para pouso ou fechamento, use vínculo inequívoco e estado vigente. Para a via de 72 h, use o mesmo vínculo para atribuir o histórico e excluir o topo e as raias da ORDEM VIVA. Obra aberta fora da ordem **pode sair** pelo literal se os três silêncios forem provados. Com esta sonda, **fica**. Cópia sem obra identificável pelo nome pode passar com outro vínculo inequívoco. Sem vínculo demonstrado, **fica**. Os 60 casos `sem obra` passaram pelo filtro, com o vínculo ainda em aberto. `x_aval_1318.txt:1`, `app/docs/LEIS.md:62`, `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:242–285`, `bin/retencao_disco.py:538–548`, `x_mede_72.txt:10–18`, `x_mede_72.out.txt:13`.

**5. Contrato mínimo desta volta**

- **Por cópia.** Worktree registrada, caminho canônico sob a raiz do produtor, obra comprovadamente pousada ou fechada, fora do topo e das raias. Preserve as guardas de caminho e Git e o corte específico do `wt-vigia-tmux-132928`. Aceite árvore limpa ou só o cache do item 3. Exclua uso vivo por caminho, inode e montagem, conserve onde a inspeção for inconclusiva e mantenha a exclusão até a baixa. O `flock` cobre os admitidos pelo protocolo Codex. A exclusão dos demais acessos no host está [nao verificado]. Sob trava, reconfira ordem, identidade e SHA, grave a ref e use `git worktree remove` sem `--force`. Só baixe a branch correspondente se ainda apontar para o SHA salvo e estiver livre de outro checkout, com verificação válida até a baixa. `x_aval_1318.txt:1`, `app/docs/CORTES.md:648`, `bin/retencao_disco.py:805–857`, `bin/retencao_disco.py:866–890`, `bin/codex_admissao.py:265–268`, `bin/codex_admissao.py:294–306`.
- **Por passada.** Seco `wt` sem escrita, lista e tamanho por item no RELATO, apply explícito do lote listado sob a trava de disco, baixa registrada por item e `df` antes × depois. Use o escritor existente. O **recibo privado** foi acrescentado pela decisão anterior. A **porta de igualdade com o `main` remoto** foi acrescentada pela c4. O aval exige o seco com lista e tamanho **no RELATO**, o apply e o `df`. `x_aval_1318.txt:1`, `x_laco_c4.md:32`, `bin/retencao_disco.py:712–752`, `bin/retencao_disco.py:1010–1016`, `bin/retencao_disco.py:1042–1054`, `bin/relato.sh:226–232`.
- **Corte e orçamento.** Tire `%W`, `_wt_vagas` e suas fixtures, o veto de ancestralidade, o digest e a porta remota, o limite fixo de 60 e a entrada de baixa `wt` pelo timer. Mantenha os tetos de 120/300 s. Teto proposto para a volta, **1.037 linhas no produtor e 376 no selo**, contra 1.090 e 404 na cópia. A regra atual de `codex_ws` volta a avaliar o hash após a baixa. Cópias soltas, sujas com patch, sessões com mais de sete dias após conferir os quatro leitores e Docker com listagem prévia seguem na fila do aval integral. `CLAUDE.md:167–171`, `x_aval_1318.txt:1`, `x_laco_c4.md:20–23`, `bin/retencao_disco.py:79–82`, `bin/retencao_disco.py:213–241`, `bin/retencao_disco.py:494–499`, `bin/retencao_disco.py:815–831`, `bin/retencao_disco.py:847–866`, `bin/retencao_disco.py:1009`, `bin/retencao_disco.py:1090`, `bin/tests/test_retencao_copias.sh:404`, `bin/relato.sh:48`.
- **RED, em ordem.** (1) Aberta ou ambígua, topo, raia e guarda Git vetam, com vizinha elegível. (2) `flock` ocupado, processo, alias com `symlink/../..`, montagem e leitura inconclusiva vetam as cópias que podem alcançar. (3) `.pyc` ignorado passa, `??`, sujeira e outro ignorado ficam. (4) HEAD fora da `main` sai com ref prévia, e ref conflitante, troca de HEAD ou branch reapontada impedem a baixa correspondente. (5) Seco sem escrita com bytes por item, apply limitado à lista, primeira baixa visível se a segunda falhar, erro de trilha sobe e timeout confere o registro antes de contabilizar. Um mutante por guarda mantida. `bin/tests/test_retencao_copias.sh:159–183`, `bin/tests/test_retencao_copias.sh:204–230`, `bin/tests/test_retencao_copias.sh:283–359`, `bin/tests/test_retencao_copias.sh:361–385`, `CLAUDE.md:163–166`.
- **Piso no seco real.** **10 cópias e 1,00 GiB alocado no mesmo lote**, com os dois mínimos atendidos e vetadas e adiadas fora da soma. É coerente com as **16 / 1,18 GiB** limpas informadas e as **20 / 1,47 GiB** com cache na sonda. As **115 / 8,50 GiB** são resultado do filtro de metadados, e as **308 fora da `main`** foram contadas antes de testar limpeza. O total que passa pelo produtor real está [nao verificado]. Abaixo do piso, sem apply nesta volta. `x_laco_c4.md:49`, `x_mede_b.txt:29–41`, `x_mede_72.txt:14–21`, `x_mede_72.out.txt:1–15`.

## 12/12 16:16 · sessao 02c73318ea41 · HOOK-9G-RETOMA-1212-1615 · verificador · origem=Code

RESUMO: verde | proximo: aguardar o pouso da CRON e recompor a v8 sobre a main resultante | onde: x_vivo.md:47 [nao verificado]

### 1. Premissas do 1615

- **Posição 3 do 1032, depois da CRON.** Confere. O 1032 recolocou a HOOK na terceira posição da sequência original. O PROXIMO registra a resposta do TETO-HOST e manda juntar a cura sobre a árvore da CRON. O 1615 retira inteiro o 1540. `x_vivo.md:47`, `x_vivo.md:54`, `x_vivo.md:58`, `x_aval_1615.txt:1`.
- **Candidata v8 `1aba05296`.** Confere com o registro do PROXIMO, na `wt-pouso-hook-9g-112325`. O `rc=0` da inteira_v7 pertence à árvore superada `361441b81`. O HEAD atual da worktree e os recibos da árvore final estão [nao verificado]. `x_vivo.md:3`, `x_vivo.md:51–52`.
- **Rito.** Confere: recompor depois da CRON, inteira de pouso, prova integral dos três selos no SHA do pouso, opus final e pouso próprio de instrumento. A anotação intermediária das 10:50, que dizia “logo após a SELO-SO”, foi sucedida pela das 11:23. `x_vivo.md:47–52`, `x_vivo.md:58`, `app/docs/LEIS.md:131`.

### 2. Escopo e ordem

Nos avais fornecidos, a sequência efetiva é **SELO-SO feita → PETREA → CRON → HOOK → LIMPEZA-2**. A antecipação da PETREA muda a fila à frente da CRON e preserva a relação que o 1615 manda executar: **HOOK depois da CRON**. O 0950 preserva o rito antigo da HOOK. A íntegra da retomada das 13:3x está [nao verificado]. `x_vivo.md:58`, `x_vivo.md:63–65`, `x_vivo_1540.md:64`, `x_aval_1615.txt:1`.

A bifurcação do 1615 cabe no contrato mínimo dos dois leitores. A LEI-AKITA 6 manda curar na hora o bug **provado** no caminho. A leitura estática localiza as leituras residuais sem teto rígido. O efeito delas no RSS do Stop real pós-pouso está [nao verificado]. `x_vivo_1540.md:61`, `CLAUDE.md:24–25`, `x_aval_1615.txt:1`. [nao verificado]

### 3. Medida e leitores para o BACKLOG

A fonte é **`logs/HOOK-STOP-9G-1012-1335/time_stop.log`**, campo **`Maximum resident set size (kbytes)`** do `/usr/bin/time -v` do Stop real. O RELATO registra **1.870.008 kB** na medição anterior. A medição pós-pouso está [nao verificado]. Abaixo de 100 MB, registrar a fatia e fechar após cumprir o rito. Acima, curar na mesma obra e medir de novo. A igualdade exata fica sem ramo no literal. `app/docs/RELATO.md:1253`, `app/docs/RELATO.md:1261`, `app/docs/LEIS.md:61`, `x_aval_1615.txt:1`.

| Leitor residual | Caminho e leitura |
|---|---|
| `inicio_do_transcript` | O orçamento do Stop chama `avaliar`. Sem marco, procura o primeiro timestamp e pode chegar ao EOF. `bin/hook_stop_fila1.py:1427`, `bin/orcamento_contexto.py:352–359`, `bin/orcamento_contexto.py:161–174`. |
| `julga_b3` | Nos recados do Stop, lê os JSONLs dos subagentes. O incremental pode começar do byte zero e avança sem teto. Sem estado de leitura, usa `_veredito_e_obra` → `_linhas`. `bin/hook_stop_fila1.py:1705`, `bin/disjuntor.py:1752–1760`, `bin/disjuntor.py:1343–1353`, `bin/disjuntor.py:892–912`, `bin/disjuntor.py:725`, `bin/disjuntor.py:470–478`. |
| `medir_contexto` | Busca a cauda e faz `read()` até o EOF. Acréscimos concorrentes podem ultrapassar a janela observada. `bin/orcamento_contexto.py:352`, `bin/orcamento_contexto.py:119–124`. |
| `ultima_fala` | Chega ao Stop pela escada B4 e por `janela_ausente`. Também busca a cauda e faz `read()` até o EOF. `bin/hook_stop_fila1.py:1701`, `bin/disjuntor.py:2822`, `bin/disjuntor.py:2780–2789`, `bin/hook_stop_fila1.py:1450`, `bin/orcamento_contexto.py:104`, `bin/disjuntor.py:2748–2751`. |

**Observações.** A semeadura integral é da CLI, `medir_b1` roda no PreToolUse, `_cache_do_dia` alimenta o placar e `gerar_sessao.py` é chamado pelo `relato.sh`. O Stop consulta os disparos B1 gravados. Esses caminhos ficam fora da linha da fatia do Stop. A cópia registra o comando Python simples no settings, e o RELATO documenta a instrumentação usada na medição anterior. A configuração viva pós-pouso está [nao verificado]. `bin/orcamento_contexto.py:320–332`, `bin/disjuntor.py:608–618`, `bin/disjuntor.py:4480`, `bin/relato.sh:57`, `bin/hook_stop_fila1.py:1715–1719`, `.claude/settings.json:9`, `app/docs/RELATO.md:1261`.

### 4. Até fechar, em ordem

1. **Depois do pouso da CRON, recompor a v8 em cópia da main do ato.** Conferir o diff resultante e completar o `quem-mais-le`. Preservar os pousos anteriores, com `ff1828c78` na SELO-SO e o restante de `c39b68025` fora da HOOK. **L-005, L-123 e LEI-AKITA 5.** `x_vivo.md:47–52`, `app/docs/LEIS.md:63`, `app/docs/LEIS.md:144`, `CLAUDE.md:22–23`.
2. **Refazer as provas no SHA recomposto.** Colher inteira de pouso, selo de transcript grande, selos de host aplicáveis e prova integral de `b3_solta`, `codex_n_vagas` e `censo_antes_da_vaga`. A opção B dispensa o bloqueio por teto desses três na inteira e exige o resultado integral no mesmo SHA. O executor da exceção está [nao verificado]. O script genérico da cópia para no primeiro selo que excede 300 s. **L-074, TETO-HOST e 1032.** `x_vivo.md:45–47`, `x_vivo.md:58`, `x_vivo_1540.md:61`, `app/docs/LEIS.md:101`, `bin/suite_impacto_host.sh:7–15`.
3. **Colher opus final e `APROVA-DIFF` para o diff recomposto.** Recalcular o digest contra a main do ato e conferir o recibo pela porta de merge. O laudo c6 anexado aponta `adf2ef725`, da SELO-SO. **L-126 e rito antigo preservado pelo 0950.** `x_vivo_1540.md:64`, `x_vivo_1540.md:400–407`, `app/docs/LEIS.md:147`, `bin/disjuntor.py:2447–2456`, `bin/commit_msg.sh:29–41`.
4. **Pousar por `lanca.sh`, com merge `--no-ff` e `bin/deploy.sh --sem-migrate` no mesmo ato.** Pouso próprio de instrumento, com as cercas preservadas. **L-083, L-105 e L-107.** `x_vivo.md:10–11`, `x_vivo_1540.md:61`, `app/docs/LEIS.md:110`, `app/docs/LEIS.md:131–133`.
5. **Medir o Stop real e fechar pelo ramo do 1615.** Publicar o pico e a prova no RELATO. Se ficar abaixo do limite, registrar a fatia dos leitores no BACKLOG e fechar. Se ficar acima, curar na origem na mesma obra, renovar as provas e o recibo do diff novo, pousar e medir de novo. **L-001, L-003, L-010, L-116 e LEI-AKITA 6.** `x_aval_1615.txt:1`, `CLAUDE.md:24–25`, `app/docs/LEIS.md:59–61`, `app/docs/LEIS.md:68`, `app/docs/LEIS.md:152`, `bin/disjuntor.py:2556–2567`.

## 12/12 16:15 · sessao c9b39b1fcbe7 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, a suíte e os mutantes e medir 09 e 11 | onde: app/ponto/motor_calculo_v2.py:3362

A p38 descontava o previsto de cada par. A v6 consome o previsto uma vez por jornada 12x36, na ordem de entrada dos pares reconhecidos pelo laço mensal. Com 480 min trabalhados e 120 min previstos, saem 120 min de HE no primeiro par, 240 min na cauda e 6 h de reflexo no DSR. `p38 app/ponto/motor_calculo_v2.py:3296`, `app/ponto/motor_calculo_v2.py:2839`, `app/ponto/motor_calculo_v2.py:3345`, `app/ponto/tests/test_ramo2_heranca_vao.py:503`.

A v6 entra na competência 2026-11 pelo calendário da empresa e pelo dia inicial julgado. A ata, a razão da sobra e a impressão do cartório seguem com a v5 nesse horizonte. O teste de fato novo na competência 10 cobra os mesmos 240 min após deslocar as duas pontas da cauda. `app/core/regua_cct.py:439`, `app/ponto/services/cartorio.py:163`, `app/ponto/services/cartorio.py:286`, `app/ponto/services/cartorio.py:1401`, `app/ponto/services/cartorio.py:1613`, `app/ponto/services/cartorio.py:1642`, `app/ponto/tests/test_he_12x36_por_jornada.py:208`.

A Pauta lê o gravado e calcula os dois devidos em memória, com o mesmo instante de apuração. Publica por rubrica o devido antigo, o novo, a cura, outras origens e o total, inclusive quando as parcelas se anulam. A fixture da 09 cobra **3 h gravadas, 4 h no devido antigo, 6 h no novo, +2 h da cura e +1 h de outras origens**, com o mensal, as linhas de `DiaPago` e o TXT conferidos antes e depois. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:120`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:181`, `app/ponto/services/fechamento.py:733`, `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418`.

**Quem mais lê.** O mensal e o mensal órfão consomem o motor. O espelho e os diagnósticos recebem a versão pela fábrica CCT, e o vigia a fornece na chamada direta. `DiaPago` lê as faixas publicadas e os ajustes do mensal. `app/ponto/services/fechamento.py:414`, `app/ponto/services/fechamento.py:1054`, `app/ponto/services/fechamento.py:1203`, `app/ponto/services/fechamento.py:1363`, `app/ponto/services/espelho.py:1151`, `app/ponto/services/esmeril_espelho.py:172`, `app/ponto/management/commands/diff_espelho_alimentacao.py:49`, `app/ponto/management/commands/vigiar_motor_autoridade.py:58`, `app/relatorios/management/commands/diff_extrato_parcial.py:61`, `app/ponto/services/dia_pago.py:204`, `app/ponto/services/dia_pago.py:374`.

**Selos e pendências.** Além da asserção do bloqueio 1, atualizei as duas expectativas estruturais exatas do O219 para cobrar a declaração com a v6 e a assinatura com `assunto`. A variante de troca de vínculo cobra os 240 e 300 min nos respectivos dias. As divergências do calculador em Plantão, duas jornadas na mesma data e horizonte da 10 estão em `r.md`. Sintaxe, whitespace e aplicabilidade dos patches foram conferidos. Suíte, motivo efetivo dos REDs na p38, morte dos mutantes, matriz e impacto real por colaborador e rubrica em 09 e 11 [nao verificado]. `app/ponto/tests/test_o219_versao_da_regra.py:79`, `app/ponto/tests/test_o219_versao_da_regra.py:190`, `app/ponto/tests/test_par_pelo_turno_p1.py:401`, `app/r.md:3`.

### Mutantes independentes

**Base da janela.** Substitui os 210 min elegíveis da cauda pelos 240 min trabalhados. A asserção cobra 330 min de HE no total. `app/ponto/tests/test_he_12x36_por_jornada.py:66`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3318,3 +3318,3 @@
             if pares_da_jornada_he is not None and not c9:
-                pares_da_jornada_he.append((periodo, duracao))
+                pares_da_jornada_he.append((periodo, periodo.minutos_trabalhados))
             else:
```

**Desconto por jornada.** Restaura a cobrança por par na v6. O gabarito passa de 360 para 240 min, e o reflexo de 6 para 4 h. `app/ponto/tests/test_he_12x36_por_jornada.py:58`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3365,3 +3365,3 @@
         if len(pares) > 1 and previsto and versao is not None and versao >= VERSAO_HE_POR_JORNADA:
-            faixas = self._faixas_do_excedente_da_jornada(dia, pares, previsto)
+            faixas = [self._faixas_do_excedente_do_par(dia, p, base, previsto) for p, base in pares]
         else:
```

**Alcance.** Admite classes derivadas e ciclos que só compartilham a geometria. Os controles cobram a conta por par no 6x1 e a inatividade do caminho no Intermitente. `app/ponto/tests/test_he_12x36_por_jornada.py:187`, `app/ponto/tests/test_he_12x36_por_jornada.py:194`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2795,4 +2795,3 @@
         _dia_jornada_por_periodo = {}
-        he_por_jornada = (type(self) in (Motor12x36, Motor12x36ComEscala)
-                          and getattr(escala, 'tipo_ciclo', None) == '12x36')
+        he_por_jornada = isinstance(self, Motor12x36)
         jornadas_he = []
```

**Declaração.** Retira a v6 da vigência. Na competência 11, os dois pares voltam aos 240 min. `app/ponto/tests/test_he_12x36_por_jornada.py:208`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -164,3 +164,3 @@
     (1, '2026-09'), (2, '2026-10'), (3, '2026-10'), (4, '2026-10'),
-    *((v, '2026-11') for v in (VERSAO_RAZAO_SOBRA, VERSAO_HE_POR_JORNADA)),
+    (VERSAO_RAZAO_SOBRA, '2026-11'),
 )
```

**Impressão.** Faz o cartório receber a v6. O selo cobra a v5 e sua impressão. `app/ponto/tests/test_he_12x36_por_jornada.py:235`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -305,3 +305,3 @@
     aplicaveis = [v for v, horizonte in REGRA_VERSOES
-                  if horizonte <= comp and (assunto == 'he' or v != VERSAO_HE_POR_JORNADA)]
+                  if horizonte <= comp]
     return max(aplicaveis) if aplicaveis else None
```

**Calendário.** Apaga a empresa da seleção. O corte 16 perde os 360 min esperados em 20/10. `app/ponto/tests/test_he_12x36_por_jornada.py:208`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -452,3 +452,3 @@
         from ponto.services.cartorio import versao_para
-        return versao_para(dia, empresa, assunto='he')
+        return versao_para(dia, assunto='he')
 
```

**Dia inicial.** Seleciona a vigência pela entrada civil da cauda. O corte 21 passa a usar a v6 na jornada iniciada em 20/10. `app/ponto/tests/test_he_12x36_por_jornada.py:208`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3363,3 +3363,3 @@
         previsto = self._jornada_do_dia(dia)
-        versao = self._versao_he_para(dia) if self._versao_he_para is not None else None
+        versao = self._versao_he_para(pares[-1][0].entrada.date()) if self._versao_he_para is not None else None
         if len(pares) > 1 and previsto and versao is not None and versao >= VERSAO_HE_POR_JORNADA:
```

**Pausa suprimida.** Apaga a devolução dos 30 min já abatidos no previsto. A HE sobe de 110 para 140 min. `app/ponto/tests/test_he_12x36_por_jornada.py:137`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3345,3 +3345,3 @@
     def _faixas_do_excedente_da_jornada(self, dia, pares, previsto):
-        limite = self._limite_com_suprimido(previsto, [p for p, _ in pares], dia)
+        limite = previsto
         excesso = sum(max(0, base) for _, base in pares) - limite
```

**Tolerância.** Publica o excesso de 10 min que a régua zera. `app/ponto/tests/test_he_12x36_por_jornada.py:128`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3347,3 +3347,3 @@
         excesso = sum(max(0, base) for _, base in pares) - limite
-        if excesso <= 0 or excesso <= self._regua_da_tolerancia(dia)['tolerancia_dia_min']:
+        if excesso <= 0:
             return [(0, 0)] * len(pares)
```

**Saldo do previsto.** Deixa de consumir os 60 min do primeiro par. O segundo perde 60 dos 180 min esperados. `app/ponto/tests/test_he_12x36_por_jornada.py:119`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3355,3 +3355,2 @@
             extra = max(0, base - saldo_previsto)
-            saldo_previsto = max(0, saldo_previsto - base)
             faixa_50 = min(extra, saldo_50)
```

**Faixa diária.** Reabre a faixa de 50% na cauda. O selo cobra 120 HE50 no primeiro par e 240 HE100 no segundo. `app/ponto/tests/test_he_12x36_por_jornada.py:58`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3357,3 +3357,2 @@
             faixa_50 = min(extra, saldo_50)
-            saldo_50 -= faixa_50
             faixas.append((faixa_50, extra - faixa_50))
```

**Identidade.** Agrupa duas jornadas da mesma data. O controle cobra dois descontos de 120 min. `app/ponto/tests/test_he_12x36_por_jornada.py:110`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2844,3 +2844,3 @@
                         continua_jornada = True
-            if not continua_jornada:
+            if data_jornada != _prev_dj:
                 pares_da_jornada_he = None
```

**Entrada sem versão.** Retira a recusa quando as faixas divergem. O selo primeiro apura um par e depois exige a mensagem para dois pares. `app/ponto/tests/test_he_12x36_por_jornada.py:226`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3368,5 +3368,2 @@
             faixas = [self._faixas_do_excedente_do_par(dia, p, base, previsto) for p, base in pares]
-            if (self._versao_he_para is None and len(pares) > 1 and previsto
-                    and faixas != self._faixas_do_excedente_da_jornada(dia, pares, previsto)):
-                raise RuntimeError(f'versão de HE não alimentada para a jornada 12x36 de {dia}')
         for (periodo, _), (faixa_50, faixa_100) in zip(pares, faixas):
```

**Alimentação CCT.** Remove o argumento da chamada com o interruptor desligado. O selo AST aponta a chamada. `app/ponto/tests/test_he_12x36_por_jornada.py:284`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -475,3 +475,3 @@
         # None e o carimbo imprime `?`, nunca um nome que ninguem decidiu (CARIMBO-DA-CONVENCAO, 25/10).
-        return get_motor(versao_he_para=versao_he_para, **kwargs)
+        return get_motor(**kwargs)
     r = regua_para(colaborador, competencia, tipo_ciclo=_ciclo, vinculo=vinculo,
```

**Alimentação direta.** Remove a versão da chamada do vigia. O mesmo selo AST aponta esse leitor. `app/ponto/tests/test_he_12x36_por_jornada.py:284`.

```diff
--- a/app/ponto/management/commands/vigiar_motor_autoridade.py
+++ b/app/ponto/management/commands/vigiar_motor_autoridade.py
@@ -57,4 +57,3 @@
                 continue
-            motor = get_motor(tipo_escala=ec.tipo_escala,
-                              versao_he_para=lambda dia: versao_para(dia, c.empresa, assunto='he'))
+            motor = get_motor(tipo_escala=ec.tipo_escala)
             r = motor.calcular_mes(bats, ini, hoje, tipo_escala=ec.tipo_escala,
```

**Versão excepcional do mensal.** Descarta a escolha da Pauta. A leitura nova da 09 fica em 4 h, e o teste cobra 6 h. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -965,3 +965,2 @@
                 datas_previstas_trabalho=datas_previstas_trabalho,
-                versao_he=versao_he,
             )
```

**Proteção da leitura.** Permite fixar a variante fora da apuração em memória. O selo exige recusa nos três modos incompatíveis. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:501`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -732,4 +732,2 @@
     grava = not somente_leitura or lavrar_dias_pagos
-    if versao_he is not None and (grava or not calcular_devido):
-        raise ValueError('versao_he exige calcular_devido em leitura sem lavrar DiaPago')
 
```

**Leitura do devido.** Apaga `calcular_devido=True` nas duas apurações. A fixture cobra as opções de leitura e os valores da competência guardada. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418`, `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:472`.

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -129,3 +129,3 @@
                 continue
-            opcoes = dict(colaborador_ids=[pk], somente_leitura=True, calcular_devido=True,
+            opcoes = dict(colaborador_ids=[pk], somente_leitura=True, calcular_devido=False,
                           lavrar_dias_pagos=False, agora=agora, propagar_falha=True)
```

**Atribuição.** Usa a diferença total como cura. A fixture de 3, 4 e 6 h cobra +2 h da cura e +1 h das outras origens. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418`.

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -139,3 +139,3 @@
                 g, a, n = (Decimal(str(valores[k] or 0)) for valores in (pago, antigo, dev))
-                cura, outras, total = n - a, a - g, n - g
+                cura, outras, total = n - g, a - g, n - g
                 if (_diferente(a, n) or _diferente(g, a) or _diferente(g, n) or (cura and not total)):
```

**Cancelamento.** Filtra pelo total e omite a rubrica com +2 h e −2 h. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:472`.

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -140,3 +140,3 @@
                 cura, outras, total = n - a, a - g, n - g
-                if (_diferente(a, n) or _diferente(g, a) or _diferente(g, n) or (cura and not total)):
+                if _diferente(g, n):
                     parcelas[k] = {'cura': cura, 'outras_origens': outras, 'total': total}
```

**Publicação.** Retira do texto o devido antigo e as parcelas. O dry e a escrita cobram a discriminação. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418`, `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:472`.

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -181,7 +181,2 @@
             itens = _ps.itens_pago_x_devido(ln['pago'], ln['devido'], campos=ln['campos'])
-            fmt = _ps._formatar_valor_da_pauta
-            for i, campo in enumerate(ln['campos']):
-                p = ln['parcelas'][campo]
-                itens[i] += (f", devido antigo {fmt(ln['devido_antigo'][campo])}, cura {fmt(p['cura'])}, "
-                             f"outras origens {fmt(p['outras_origens'])}, diferença total {fmt(p['total'])}")
             filhas = _ps.partir_em_pautas(itens, prefixo='%s > ' % chave)
```

```text
PAR-PELO-TURNO he_c2: desconta o previsto uma vez por jornada 12x36

Aplica a v6 de HE a partir da competência 2026-11 pelo dia julgado e pelo
calendário da empresa. A Pauta mede as duas variantes do devido em memória
e publica as parcelas por rubrica.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/ponto/services/cartorio.py:286 e app/ponto/motor_calculo_v2.py:3362, testemunha=app/pautas/management/commands/pauta_pago_x_devido_exportada.py:157, RED=app/ponto/tests/test_he_12x36_por_jornada.py:58, quem-mais-le=app/ponto/services/fechamento.py:414 e app/ponto/services/espelho.py:1151, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 16:14 · sessao f8eaa7d35a29 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a correção c31, as três provas e os quatro patches mutantes. O [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/r.md:1) traz o comando para o Code, o balanço de 13 linhas removidas e 18 adicionadas em `models.py`, e a mensagem de commit. [nao verificado]

A guarda aceita `None` e `{}` e recusa os quatro HPDs de forma inválida. A geometria valida os dois pares na ordem do cadastro, aceita contiguidade e, num turno de 24 h, trata o fim da pausa na hora civil da saída como minuto 1440. [models.py:675](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/escala/models.py:675) · [models.py:696](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/escala/models.py:696)

| Mutante | Alteração e prova que o detecta |
|---|---|
| M1 | Restaura `if not m:`. A prova de `save()` exige a recusa, e a do quadro exige código e motivo para cada HPD inválido. [Save](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/escala/tests/test_hpd_art71.py:107) · [Quadro do DP](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277) |
| M2 | Limita a guarda ao primeiro par. A prova de geometria exige a recusa do segundo par fora do turno. [Teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/escala/tests/test_intervalo_piso_art71_cadastro.py:69) | [nao verificado]
| M3 | Remove a comparação com o fim da pausa anterior. A prova de geometria exige a recusa dos pares repetidos. [Teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/escala/tests/test_intervalo_piso_art71_cadastro.py:65) | [nao verificado]
| M4 | Troca `<` por `<=` na comparação com o fim anterior. A prova de geometria exige o aceite das pausas contíguas na virada. [Teste](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/escala/tests/test_intervalo_piso_art71_cadastro.py:73) | [nao verificado]

A checagem isolada reproduziu as falhas da base e dos mutantes, e os quatro patches passaram em `git apply --check -p1`. RED, GREEN e suíte no Django seguem [nao verificado], para certificação pelo Code e pelo Opus. [Registro da checagem](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-160814/app/r.md:9) [nao verificado]

## 12/12 16:11 · sessao 72b64b9ee761 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: bloqueia 8 | proximo: B reduzir a fatia a worktrees limpas de obras comprovadamente pousadas ou fechadas | onde: bin/retencao_disco.py:551

**DECIDIDO PELA LEI MENOS-E-MAIS e ENTRADA-DE-OBRA — B, REDUZIR ESCOPO | contestável.** Os laudos dispararam o LACO com o mesmo arquivo e 7 → 8 bloqueios. As duas rodadas secas informadas liberaram **0 cópias**. O maior primeiro veto exige um campo que o escritor real jamais grava. A retenção por produtor já é o caminho registrado para a obra. A próxima volta deve entregar por ele somente a baixa de worktrees registradas, limpas, com HEAD na `main` e obra comprovadamente pousada ou fechada. O impacto em colabs e dias e o espaço que essa fatia libera estão [nao verificado]. Pouso próprio de instrumento pela L-105 e nenhuma lei nova pela L-117. `x_laudo_c2b.md:1`, `x_verif_c4.md:1`, `x_motivos_vetos.txt:1`, `bin/codex_pergunta.sh:749`, `CLAUDE.md:167–171`, `CLAUDE.md:196–211`, `CLAUDE.md:225–230`, `app/docs/CORTES.md:628`, `app/docs/BACKLOG.md:2300`, `app/docs/LEIS.md:131`, `app/docs/LEIS.md:138`.

**Vai para a fila do aval integral:** prova de 72 h sem atividade, histórico legado de recusa e lease, cópias soltas, sujas ou fora da `main`, patches, baixa e retomada de branches, baixa automática de `wt` e retenção de sessões com a conferência dos quatro leitores. A regra existente de `codex_ws` pode aproveitar a baixa na passada seguinte. Volumes ficam fora desta volta, inclusive os de prod, `sombra_db` e `juliani_db_test`. `x_aval_1318.txt:1`, `x_contrato_c2.md:5`, `bin/retencao_disco.py:213–239`, `bin/retencao_disco.py:883–890`, `bin/retencao_disco.py:954–966`, `bin/relato.sh:48`.

### Prova mínima por veto

| Primeiro veto medido | Dado que serve e decisão |
|---|---|
| **181 — `vagas.log` sem fecho normal** | O escritor grava cinco campos, com `abriu` ou `fechou`, sem caminho, rc ou motivo. O JSON de vaga e seu histórico já têm `wt`, `git_dir`, obra, identidade, fecho, rc e motivo. O `fim` separado está em `chamadas.log`. Esses dados podem provar o fecho **da chamada** quando o vínculo é inequívoco. Para provar o fecho **da obra** nesta volta, use o ID inequívoco da cópia e a linha vigente `POUSADA` ou `FECHADA` do BACKLOG, pelo juiz existente. Para uso atual do Codex admitido, use o `flock` exclusivo no diretório, mantido até a baixa. O titular passa esse FD ao executor. Sai o parser de `vagas.log` da c4, com seus positivos sintéticos. `x_motivos_vetos.txt:1`, `bin/codex_pergunta.sh:415–426`, `bin/codex_pergunta.sh:437–441`, `bin/codex_pergunta.sh:515`, `bin/codex_pergunta.sh:749`, `bin/codex_pergunta.sh:796–815`, `bin/codex_admissao.py:265–268`, `bin/codex_admissao.py:294–306`, `bin/hook_stop_fila1.py:157–176`. |
| **120 — idade sem prova de criação** | O `%W` da c4 mede nascimento do diretório. Se disponível, o nascimento do diretório administrativo correto em `.git/worktrees` pode datar **o registro**. A disponibilidade desse dado no host está [nao verificado]. Data do último commit e `mtime` ajudam a ordenar uma investigação, mas um checkout recém-criado pode usar um commit antigo, e nenhum desses dados cobre histórico de agente ou job. O aval oferece pouso e fechamento como vias próprias, então sai o teste de idade desta fatia. Para investigar a via dos três silêncios, `jobs_vivos()` é uma fotografia e `pousos()` reconhece `POUSO` e reversão na história. `x_motivos_vetos.txt:2`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:815–818`, `bin/codex_pergunta.sh:423–426`, `bin/rc_sem_colher.py:431–445`, `bin/rc_sem_colher.py:465–484`. |
| **85 — obra na ORDEM VIVA** | Proteja **o ID apontado pelo `ORDEM-VIVA-TOPO` e os IDs das `RAIAS` carimbadas com ele**. Nesta cópia, o topo aponta `ORDEM-VIVA-1012-1105`. O bloco `OBRAS` fornece as linhas e seus estados, inclusive para validar o ponteiro. Reuse `defeito_raias()`, que confere o carimbo e a concordância com o HEAD. Resolva a atribuição da cópia com o juiz de identidade existente. Identidade ambígua fica. O número de vetos indevidos entre os 85 está [nao verificado]. `x_motivos_vetos.txt:3`, `app/docs/BACKLOG.md:8–9`, `app/docs/BACKLOG.md:1595`, `app/docs/BACKLOG.md:1996`, `app/docs/CORTES.md:419`, `app/docs/LEIS.md:140`, `bin/hook_stop_fila1.py:242–285`, `bin/rc_sem_colher.py:828–871`, `bin/disjuntor.py:3203–3226`. |
| **29 — guarda de caminho ou registro Git** | `git worktree list --porcelain -z` dá registro, caminho, HEAD, branch e marcadores. O `rev-parse` na própria cópia confirma topo, repositório comum e HEAD, e `merge-base --is-ancestor` confirma contenção. Preserve as guardas de árvore principal, `main`, `PROIBIDO`, cópia aninhada, `locked`, `prunable` e `wt-vigia-tmux-132928`. O exemplo `diff-abono-d06-165807` já cai pelas guardas de caminho. A divisão interna dos 29 está [nao verificado]. `x_motivos_vetos.txt:4`, `bin/retencao_disco.py:85`, `bin/retencao_disco.py:595–609`, `bin/retencao_disco.py:795–812`, `app/docs/CORTES.md:648`. |

O erro em `/proc/N/cwd` é um quinto motivo e pode encerrar a prova de todo o lote que chegou à inspeção. O `flock` exclui Codex **que passa pela admissão**. Para os demais usuários da cópia, a prova precisa cobrir `cwd`, FDs, argumentos e montagens efetivas de quem pode alcançá-la. Ilegibilidade só se descarta quando há prova de que aquele processo está fora do alcance da cópia. Se o alcance for incerto, ficam todas as candidatas que ele pode atingir. A c4 e o dado fornecido deixam [nao verificado] um mecanismo geral que impeça novos acessos fora do protocolo de `flock`. O apply explícito só cabe num lote com essa exclusão demonstrada até a baixa. `x_motivos_vetos.txt:5`, `bin/codex_admissao.py:265–268`, `bin/codex_admissao.py:294–306`, `bin/retencao_disco.py:636–701`, `bin/retencao_disco.py:832–842`.

### Linhas e destino dos oito bloqueios

| Arquivo | C4 medida | Saem ou são substituídas | Entram, no máximo | Teto final |
|---|---:|---:|---:|---:|
| `bin/retencao_disco.py` | 1.090 | 153 | 100 | **1.037** |
| `bin/tests/test_retencao_copias.sh` | 404 | 128 | 100 | **376** |

A contagem de partida é dos arquivos locais. Entradas e totais finais são **orçamento da próxima volta**. No produtor, o corte conta 80 linhas de elegibilidade, 28 de formato e leitura da porta, 11 de branch e comentários, e 34 do encaixe na passada comum e na CLI. No selo, conta a importação e a fixture de idade/vagas, os casos substituídos de limpeza, vagas, plano, ponta, teto e guardas, e o registro dos casos. O orçamento reduz os dois arquivos em pelo menos **81 linhas somadas**. Os blobs conferem com o diff fornecido. A identidade do commit e da base permanece [nao verificado]. `bin/retencao_disco.py:498–499`, `bin/retencao_disco.py:538–603`, `bin/retencao_disco.py:729–752`, `bin/retencao_disco.py:764–766`, `bin/retencao_disco.py:801`, `bin/retencao_disco.py:815–831`, `bin/retencao_disco.py:863–864`, `bin/retencao_disco.py:883–890`, `bin/retencao_disco.py:939–1016`, `bin/retencao_disco.py:1060–1090`, `bin/tests/test_retencao_copias.sh:8`, `bin/tests/test_retencao_copias.sh:66–71`, `bin/tests/test_retencao_copias.sh:159–203`, `bin/tests/test_retencao_copias.sh:232–269`, `bin/tests/test_retencao_copias.sh:320–376`, `bin/tests/test_retencao_copias.sh:394–404`, `x_diff.patch:2`.

| Nº do laudo | Destino |
|---|---|
| **1 — limpeza e ponta** | **Morre** a exceção de cache. Qualquer entrada no status com ignorados veta. **Vai à fila** a janela residual somente quando o HEAD efetivo da baixa já está preservado na `main` e em rescaldo e a árvore segue limpa. Uma troca para outro SHA limpo após o último `rev-parse` pode violar essas premissas. Essa corrida requer exclusão na hora da baixa. `bin/retencao_disco.py:585–609`, `bin/retencao_disco.py:869–874`, `bin/tests/test_retencao_copias.sh:320–332`. |
| **2 — ordem, recusa e lease** | **Morre** o protocolo de vagas inventado pela c4. Ficam agora a prova positiva de obra encerrada, o veto da ordem e o `flock`. A consolidação do histórico legado fica na fila. `bin/retencao_disco.py:538–582`, `bin/retencao_disco.py:819–834`, `bin/codex_pergunta.sh:749`. |
| **3 — uso vivo** | **Cura agora.** Resolva o caminho original antes de eliminar `..`, compare caminho e inode e conserve por alcance em caso de visão incompleta. O contraexemplo é de processo **já vivo**. A exclusão de novo uso precisa durar até o `remove`. `x_verif_c4.md:17`, `bin/retencao_disco.py:642–655`, `bin/retencao_disco.py:677–701`, `bin/retencao_disco.py:849–857`. |
| **4 — porta** | **Cura agora.** O seco explícito guarda um recibo privado do lote que gerou. A fonte e o blob do `main` anunciado pelo `origin` têm de trazer exatamente o bloco desse recibo. Dois textos editados com digest recalculado continuam sem esse lastro. `bin/retencao_disco.py:704–752`, `bin/relato.sh:226–232`, `bin/relato.sh:262`. |
| **5 — trilha e retomada** | **Morre** a falha de retry da branch nesta fatia. A branch fica como referência, e sua baixa vai à fila. Preserve a trilha imediata da worktree e a propagação de erro de escrita depois da baixa. `bin/retencao_disco.py:874–890`, `bin/retencao_disco.py:1023–1039`, `bin/tests/test_retencao_copias.sh:283–318`. |
| **6 — teto** | **Cura agora** no `wt` explícito. A leitura e a publicação também consomem saldo. Use operações limitadas pelo saldo e reserve tempo para fechar a trilha e medir o `df`. Saldo insuficiente adia o item. Timeout durante um `remove` exige conferir o registro antes de dizer se saiu. `bin/retencao_disco.py:79–82`, `bin/retencao_disco.py:507–535`, `bin/retencao_disco.py:775–776`, `bin/retencao_disco.py:874–879`, `app/core/esteira_vigia.py:850–864`. |
| **7 — selos e mutantes** | **Cura agora.** Um mutante isolado e aplicável por regra retida, com a asserção exata que cai. Morre o mutante de idade junto com a regra. O mutante do `flock` passa a ter caso próprio. A linha `finally_reg` do selo antigo fica com o opus, por pertencer à lista fechada. `x_verif_c4.md:15`, `bin/tests/test_retencao_copias.sh:334–359`, `bin/tests/test_disco_estado.sh:30`, `bin/tests/test_disco_estado.sh:731`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:285–292`. |
| **8 — seco real** | **Cura agora.** Rode a entrada seca do produtor real, com saída por item. As duas rodadas informadas deram zero. Essa medição invalida usar o ensaio como prova de ganho. `x_verif_c4.md:19`, `x_motivos_vetos.txt:1–5`, `bin/retencao_disco.py:882`, `bin/retencao_disco.py:937–939`. |

### O que pode se perder

1. **Conteúdo versionado do HEAD efetivamente removido: zero**, dadas as premissas de árvore limpa, HEAD contido na `main` e a ref de rescaldo já gravada para esse mesmo SHA. A branch também fica nesta fatia. `bin/retencao_disco.py:595–609`, `bin/retencao_disco.py:755–760`, `bin/retencao_disco.py:866–887`.
2. **A instância local da cópia**, incluindo o caminho e possível estado administrativo próprio, como reflog local de `HEAD`, configuração por worktree e referências locais de operações Git. Guardar o HEAD cobre aquele commit. A presença ou o valor desse estado nas candidatas reais está [nao verificado]. `bin/retencao_disco.py:755–760`, `bin/retencao_disco.py:871–874`.
3. **O trabalho de um processo que dependa do caminho**, inclusive se entrar depois da inspeção. Isso viola o aval mesmo com perda zero de conteúdo versionado. Estado local que comprometa a limpeza, ou que a inspeção não consiga conferir, conserva a cópia. `x_aval_1318.txt:1`, `bin/retencao_disco.py:636–701`, `bin/retencao_disco.py:595–609`, `bin/retencao_disco.py:849–874`.

### Contrato final da próxima volta

- **Arquivos e entradas.** Construir em `bin/retencao_disco.py` e `bin/tests/test_retencao_copias.sh`. Ter um seco `wt` sem escrita, a publicação explícita pelo escritor existente e um apply explícito só de `wt`, sob a trava de disco e as travas por cópia. O timer segue a entrada comum dos produtores anteriores. O selo novo acessa o raspador pelo publicador existente, como já faz a fixture. O opus trata o ajuste do selo antigo fora do diff do construtor. `CLAUDE.md:285–292`, `bin/codex_pergunta.sh:293–302`, `bin/retencao_disco.py:1042–1054`, `bin/relato.sh:48`, `bin/relato.sh:226–232`, `bin/tests/test_retencao_copias.sh:129–148`.
- **Unidade.** Worktree registrada, caminho canônico, ID inequívoco, estado vigente comprovadamente `POUSADA` ou `FECHADA`, fora do topo e das raias, árvore limpa incluindo ignorados, HEAD ancestral da `main` e uso vivo excluído. Reconferir na hora contra o item publicado e o recibo privado. Gravar rescaldo do SHA efetivo antes de `git worktree remove` sem `--force`. Preservar a branch. Gravar a baixa individual e o `df` antes/depois pelo caminho existente. Lote de até 60, com tetos de 120/300 s. `x_aval_1318.txt:1`, `bin/retencao_disco.py:79–82`, `bin/retencao_disco.py:494`, `bin/retencao_disco.py:595–609`, `bin/retencao_disco.py:755–760`, `bin/retencao_disco.py:866–882`, `bin/retencao_disco.py:1010–1016`.
- **RED, em ordem.** Uma cópia fica por vez e a vizinha passa: obra sem fecho ou ambígua, topo, raia, guarda Git, ignorado, sujo, HEAD fora da `main`, `flock` ocupado, processo/montagem e prova ilegível com alcance. Incluir `symlink/../..`, abertura concorrente e troca de ponta antes da baixa. Depois testar origin bare antes e depois do push, bloco duplicado, malformado ou divergente, bloco forjado dos dois lados sem recibo, e raspagem real. Por fim, provar ref antes da baixa, branch preservada, primeira baixa visível após falha na segunda, falha de trilha que sobe e teto com operação lenta. Apply de teste só em fixture temporária. `bin/tests/test_retencao_copias.sh:129–148`, `bin/tests/test_retencao_copias.sh:159–288`, `bin/tests/test_retencao_copias.sh:283–359`, `bin/tests/test_retencao_copias.sh:377–392`, `x_verif_c4.md:17`.
- **Pronto no seco real.** Fixo como critério técnico desta volta **pelo menos 10 cópias elegíveis e 1,00 GiB alocado**, ambos no mesmo lote, com tamanho por item, soma em GiB e contagem separada de vetadas e adiadas. Cópia com prova pendente fica fora da soma. Os **191 / 14,4 GiB** do censo anterior eram de limpeza e ancestralidade. Quantas delas passam esta fatia está [nao verificado]. Abaixo do piso, a volta fica vermelha, com o motivo medido e sem baixa. Depois do seco aprovado, publicar no RELATO, confirmar o remoto, aplicar o lote reconferido e publicar `df` antes × depois para fechar a entrega do aval. `x_contrato_c2.md:5`, `x_motivos_vetos.txt:1–5`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:729–752`, `bin/retencao_disco.py:858–882`, `bin/retencao_disco.py:929–944`.

## 12/12 16:10 · sessao 810b680bb405 · RETRATO-CAI-NO-LINK · leitura · origem=Code

RESUMO: achado | proximo: contar motivo, verbo e guarda nas 30 datas | onde: app/chamados/services/tarefa_do_dia.py:1050

**As 30 datas pertencem à mesma classe de tela: o Retrato tem um verbo gravado para a data, a tarefa vigente oferece um alvo na Central, mas o cartão desse alvo fica sem o formulário exigido.** O anexo comprova 30 de 971 pares colaborador-data, em **21 colaboradores**. A divisão por motivo, pergunta e guarda que tirou o formulário está **[nao verificado]**. A sonda imprime colaborador, data e aviso. `app/folha/portas_retencao.py:247–263` · `app/chamados/services/tarefa_do_dia.py:1005–1016,1034–1058` · `app/folha/management/commands/sondar_botoes_do_retrato.py:53–93`

### 1. Condição exata e ações do cartão

A condição por oferta é **`chamado is not None` e `not formulario`**. No resultado da data, `acao_indisponivel` exige acesso à Central, pelo menos uma oferta nessa condição, nenhuma oferta utilizável e nenhuma com formulário barrado pela permissão de agir. A ordem de precedência é `sem_acao`, `acao_indisponivel`, `alvo_inexistente`. O retorno para as 30 é `((), 'acao_indisponivel', True)`, daí as 30 faltas no subtotal `sem_destino`, mesmo com zero na categoria literal “sem destino”. `app/chamados/services/tarefa_do_dia.py:1037–1058` · `app/folha/management/commands/sondar_botoes_do_retrato.py:77–82`

| Caminho no código | Qual ação falta e por quê |
|---|---|
| **`validar` com pergunta identificada** | Falta **Validar** ou **Validar assim mesmo** se o cartão ficar sem disputa de cabeçalho, se a resposta vigente estiver sem instante ou texto, se já estiver validada, se houver `pendencia_admin`, ou se a testemunha devolver `espera_declarado_x_gravado`, `indisponivel`, `invalida`, `bloqueada_competencia_entregue` ou `bloqueada_sem_dia_do_fato`. Esta última consta na guarda, mas a própria pergunta sem dia de turno cai antes, na seleção do alvo. Se a pergunta nomeada já não estiver listada, viva e no turno exato, o resultado daquela oferta é alvo inexistente. `app/chamados/services/fio.py:352–386,425–444` · `app/chamados/juizes.py:351–355,1763–1772` · `app/templates/chamados/partials/modal_fio.html:285–325` |
| **`validar` residual, sem `pergunta_id`** | Falta **Validar** se não houver uma pergunta elegível no turno, inclusive quando o cartão tem pergunta em outra data. O chamado ainda conta como alvo existente. O RED da cópia demonstra esse caso e o controle em que só a outra data ganha botão. `app/chamados/services/fio.py:425–444` · `app/folha/tests/test_os6_botao_do_dia_c5.py:84–99` |
| **`validar` de geofence, sem pergunta** | O cartão oferece **Aceitar a batida**, **Aceitar com advertência** e **Recusar a batida** para `gps_fora_geofence` não encerrado com as duas coordenadas válidas pelo juiz `tem_gps`. Se faltar uma coordenada ou ela for zero, some a decisão direta. O leitor ainda tenta a validação por pergunta do próprio turno. `app/chamados/services/fio.py:389–397,413–443` · `app/ponto/services/geofence.py:126–145` · `app/templates/chamados/partials/modal_fio.html:542–578` |
| **`decidir` residual** | Falta a caixa **Responder / Mover este chamado** quando o alvo vivo tem `ticket_id_glpi`. Um chamado fechado já sai na consulta de terminais. O cartão GLPI exibe “Abrir no sistema completo”. O detalhe tem um seletor de status, mas o POST indicado envia somente o comentário ao GLPI. Esse seletor, por si só, não comprova uma saída de decisão. `app/chamados/services/fio.py:400–417,435–436` · `app/chamados/catalogo/motor.py:29–31` · `app/templates/chamados/partials/modal_fio.html:692–728` · `app/templates/chamados/detalhe.html:118–140` · `app/chamados/urls.py:13` · `app/chamados/views.py:289–307` |

O Fio também tem **Rejeitar resposta** e, para resposta de hora, **Corrigir**, no ramo de resposta pendente em disputa aberta. O teste de disponibilidade de `validar` procura especificamente **Validar**. Já **Decidir ausência**, **Calendário do dia**, **Conferir ausência**, **Vínculo da escala**, **Editar o dia da agenda** e **Plano de Folgas** são destinos próprios. Para **Conferir chamado** de cobrança indevida, o leitor usa o chamado acusador. Nenhuma dessas ofertas passa pelo ramo que gera este rótulo. `app/templates/chamados/partials/modal_fio.html:229–236,326–354` · `app/chamados/services/fio.py:435–444` · `app/chamados/services/tarefa_do_dia.py:925–950,960–980,1008–1032`

### 2. O que o DP vê

**A data fica, com um aviso verdadeiro sobre aquele formulário.** Na gaveta, o DP vê `AAAA-MM-DD · O formulário da ação não está disponível no cartão da data`, em texto sem link. A lista “Datas (ISO)” lê as datas gravadas, e “O que destrava” lê os botões autorizados da linha. Botões de outras datas podem aparecer no mesmo bloco. A gaveta e a sonda chamam o mesmo leitor, com o usuário e o instante da consulta. `app/colaboradores/views.py:1043–1061` · `app/folha/retrato_folha.py:1037–1060,1101–1105` · `app/folha/portas_retencao.py:105–112` · `app/templates/folha/_retrato_o_que_fazer.html:43–47,67–96` · `app/folha/management/commands/sondar_botoes_do_retrato.py:65–71`

### 3. Feriado ou folga

**Há caminho sem formulário de “Resolver dia”.** O calendário exige dia passado, pergunta aberta ou último recurso, e status `falta`, `irregular`, `aberto` ou `sem_certidao`. `folga` e `folga_trabalhada` ficam fora. Feriado é apurado para a pessoa pelo lugar do vínculo do dia e pode valer só para pagamento, com trabalho previsto. A tarefa ainda pode expor uma pergunta viva com ação administrativa em dia sem trabalho. Portanto, feriado ou folga pode coexistir com o aviso da Central, mas a ausência de **Resolver dia** no calendário é uma condição diferente. O calendário também tem a ação específica “Tornar dia de trabalho”, condicionada a feriado da pessoa, célula com `trabalha is False` e permissão de editar o dia. `app/core/feriados.py:135–166` · `app/ponto/precedencia.py:340–387` · `app/ponto/status_dia.py:143–158,308–316` · `app/colaboradores/services/calendario.py:93–103,876–884` · `app/chamados/services/tarefa_do_dia.py:285–316,361–370` · `app/templates/colaboradores/partials/_calendario_grade.html:97–98,145–152`

No anexo, **02/11 tem 6 pares, 14/11 tem 2, 15/11 tem 1 e 20/11 tem 6**, somando 15 pares em 11 colaboradores. Quais eram feriado, folga ou trabalho para cada pessoa, e se isso explica a ação ausente, está **[nao verificado]**. A sonda abaixo cruza o estado do leitor com a natureza do dia e a oferta do calendário. Para reproduzir a coorte de 12/12, precisa do mesmo usuário, instante e estado dos dados daquela execução. `app/folha/management/commands/sondar_botoes_do_retrato.py:31–45,61–93` · `app/ponto/precedencia.py:242–256` · `app/colaboradores/services/calendario.py:218–265`

```python
from collections import Counter, defaultdict
from datetime import date
from functools import partial
import logging

from django.db import connection, transaction
from colaboradores.models import Colaborador
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from colaboradores.views import (
    _pode_abrir_porta_do_retrato,
    _retratos_visiveis_na_gaveta,
)
from folha.retrato_folha import linhas_por_colab_do_retrato, portas_e_dias_da_linha
from ponto.precedencia import fatos_do_dia


def contar(usuario, agora):
    datas = {date(2026, 11, dia) for dia in (2, 14, 15, 20)}
    pares, pessoas = Counter(), defaultdict(set)
    pode_abrir = partial(_pode_abrir_porta_do_retrato, usuario)
    nivel = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            fotos = _retratos_visiveis_na_gaveta(usuario).filter(mes=11, ano=2026)
            for foto in fotos:
                linhas = linhas_por_colab_do_retrato(foto)
                colabs = Colaborador.objects.filter(empresa_id=foto.empresa_id)
                ids = {linha["colab"] for linha in linhas.values() if linha.get("colab")}
                for cid, colab in colabs.select_related("empresa").in_bulk(ids).items():
                    _, dias = portas_e_dias_da_linha(
                        linhas[str(cid)], colab=colab, agora=agora, usuario=usuario,
                        pode_abrir=pode_abrir, somente_estados=True,
                    )
                    afetadas = {dia for dia in datas if
                                dias.get(dia.isoformat(), {}).get("estado") == "acao_indisponivel"}
                    ofertas = resolver_dia_oferecido_nas_datas(colab, afetadas, agora=agora)
                    for dia in afetadas:
                        fato = fatos_do_dia(colab, dia)
                        chave = (foto.empresa_id, dia.isoformat(), fato["faixa"],
                                 bool(fato["fatos"]["feriado"]),
                                 fato["fatos"]["feriado_so_no_pagamento"], ofertas[dia])
                        pares[chave] += 1
                        pessoas[chave].add(cid)
    finally:
        logging.disable(nivel)
    return {chave: (n, len(pessoas[chave])) for chave, n in pares.items()}
```

Para discriminar **as 30**, a sonda deve contar também o motivo diário gravado, o verbo vigente, a origem do chamado e a guarda que falhou no cartão, observando os `selecionadas`, `cabecalho` e `tem_formulario` da chamada real. Cruzar pela chave de oferta `(turno, data civil, índice)`, preservando data civil e turno quando diferem. Contar cada par uma vez no total e indicar sobreposição quando houver mais de uma causa. A quebra ainda está **[nao verificado]**. `app/folha/portas_retencao.py:252–263` · `app/chamados/services/tarefa_do_dia.py:1039–1058` · `app/chamados/services/fio.py:413–445`

### 4. Entrada de obra

- **Já faz?** Sim, quanto à gaveta. Ela oferece o botão quando encontra o formulário da data e mostra o aviso quando ele falta. O anexo mede a indisponibilidade, mas uma ação válida omitida na origem nas 30 ainda está **[nao verificado]**. `app/chamados/services/tarefa_do_dia.py:1043–1058` · `app/folha/retrato_folha.py:1037–1060`
- **Quanto afeta?** Empresa 1 **0/0**, empresa 2 **21 datas/14 colaboradores**, empresa 3 **7/5**, empresa 4 **2/2**. Total **30/21**, com **7 datas em outubro** dentro do retrato 11/2026. O limiar de entrada precisa ser aplicado à causa que pedir correção. O tamanho de cada causa e eventual erro de dinheiro já exportado estão **[nao verificado]**. `app/folha/management/commands/sondar_botoes_do_retrato.py:49–93` · `CLAUDE.md:225–230`
- **Cabe na origem?** Por ora, **saída simples**: manter o aviso por data e classificar por contagem. Se a guarda estiver certa, usar a saída operacional já existente para o motivo quando comprovada. Só cabe obra se a sonda provar que a origem publica o verbo ou o alvo errado, ou omite uma ação existente e permitida. O contrato mínimo é a origem publicar **verbo, data civil, turno e alvo que oferece a ação**. O RED deve reproduzir o caso confirmado, exigir o formulário no destino para a mesma data e conservar o aviso sem link no controle bloqueado, inclusive se só a data vizinha tiver formulário. O escopo fica na publicação e na leitura da ação, com competência exportada, escala e vínculo preservados. `CLAUDE.md:218–230` · `app/chamados/services/tarefa_do_dia.py:880–898,1039–1058` · `app/folha/tests/test_os6_botao_do_dia_c5.py:84–99`

### 5. Antes ou depois

O problema de destino genérico **já existia antes da OS6-BOTAO-DO-DIA**. O registro do RED inicial aponta o modal genérico anterior, e a OS6 passou a testar explicitamente o cartão sem formulário e a contá-lo como `acao_indisponivel`. A obra tornou o problema visível por data. Se **cada uma destas 30 ocorrências**, com a sua causa atual, já existia antes do pouso está **[nao verificado]**. `app/docs/RELATO.md:8202` · `app/folha/tests/test_os6_botao_do_dia_c4.py:72–89` · `app/folha/tests/test_os6_botao_do_dia_c5.py:84–99`

### 6. Os `ERROR` gravam em banco?

**Não.** A sonda chama o leitor da gaveta. Entre os caminhos de leitura, a disponibilidade do cartão chama a testemunha de aplicação, que chega ao derivador de tipo e horário. O `ERROR tipo_marco_divergente` ocorre quando `marcos_faltantes` e o marco mais próximo da ata dão tipos `E/S` diferentes. O código instancia uma `Exception` para compor o aviso e retorna o tipo e a divergência. `registrar_engolido` incrementa contadores em memória e emite o log. O caminho de escrita tem outro chamador, `_materializar_resposta_hora`, que pode salvar a pendência e chamar `registrar_batida`. A sonda usa a leitura, sem abrir o modal ou executar seu POST. `app/folha/management/commands/sondar_botoes_do_retrato.py:65–71` · `app/chamados/services/fio.py:362–377,437–444` · `app/chamados/services/materializacao.py:575–611,989–1017,1566–1579,1701–1711` · `app/core/observ.py:73–82`

Para `intervalo_saida` e `intervalo_volta`, a divergência **pode** invalidar a hora de uma metade vinculada à célula e tirar **Validar**. Para `orfao_14h` e `saida_sem_entrada`, essa divergência, por si só, não dispara a recusa específica de intervalo. O cruzamento de qualquer aviso do anexo com os 30 pares está **[nao verificado]**. `app/chamados/services/materializacao.py:707,749–782,1014–1017` · `app/chamados/services/fio.py:380–386`

## 12/12 16:09 · sessao 79e6ab512241 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: certificar no Code e rodar o DIFF na sombra com a c90 no HEAD integrado | onde: app/ponto/tests/folha_c89_sonda.py:183

1. **Leitura dos eventos.** `EventoCelula.colaborador_id` é inteiro. A sonda agora carrega `Colaborador` e sua empresa em lote, tanto para os pendentes quanto para os eventos criados e baixados dentro do consumo. Conferi os demais campos, relações e rubricas nas declarações dos models. O leitor do JSON é `folha_c89_juntar_diff.py`. A execução ORM na sombra está [nao verificado]. `app/escala/models.py:1872`, `app/colaboradores/models.py:321`, `app/ponto/tests/folha_c89_sonda.py:170`, `app/ponto/tests/folha_c89_sonda.py:197`, `app/ponto/tests/folha_c89_juntar_diff.py:152`. Demais declarações conferidas em `app/ponto/models.py:284`, `app/ponto/models.py:401`, `app/escala/models.py:83`, `app/escala/models.py:126`, `app/escala/models.py:177`, `app/escala/models.py:871`, `app/core/models.py:5`, `app/core/models.py:84` e `app/core/models.py:155`. A seleção do operador segue o modelo de autenticação usado em `app/pautas/services.py:91`.
2. **Medição vazia.** A junção aceitaria zero pares ou linhas com `sem_par`. Agora barra a publicação com chave e contagens quando uma empresa obrigatória fica sem par, uma rubrica fica sem par ou a lista de rubricas vem vazia. A sonda e a junção recusam o mapa vazio da 09/2026. `diff.json` e `reversao.json` dependem dessa validação. Resultado e hashes na sombra [nao verificado]. `app/ponto/tests/folha_c89_sonda.py:49`, `app/ponto/tests/folha_c89_juntar_diff.py:68`, `app/ponto/tests/folha_c89_juntar_diff.py:87`, `app/ponto/tests/folha_c89_juntar_diff.py:117`, `app/ponto/tests/folha_c89_juntar_diff.py:161`.
3. **Base e fila.** O consumidor lê o próprio relógio. HOJE lê com a fila inicial pendente e NOVO lê após restaurar essa mesma condição no savepoint. A junção publica `efeito_da_fila` no cálculo online e `efeito_da_fila_no_gravado` no mensal. Cada `efeito_do_ato` usa a base pós-drenagem. A reversão efetiva e a igualdade de cadastro e células entre as duas sessões estão [nao verificado]. `app/chamados/reconciliador.py:1706`, `app/ponto/tests/folha_c89_sonda.py:412`, `app/ponto/tests/folha_c89_sonda.py:440`, `app/ponto/tests/folha_c89_juntar_diff.py:49`.
4. **Identidade de NOVO.** O lançador lia arquivos da cópia de trabalho. Agora resolve o HEAD, grava `novo.commit` ao lado de `hoje.commit` e extrai o SHA com `git archive`. A sonda e o agregador vêm do mesmo archive. O recibo da rodada real está [nao verificado]. `app/scripts/folha_c21_sessao.sh:9`, `app/scripts/folha_c21_sessao.sh:19`, `app/scripts/folha_c21_sessao.sh:56`, `app/scripts/folha_c21_sessao.sh:74`.
5. **Trava da fila.** A entrega de célula na conexão padrão relê os pendentes **sob a trava do colaborador**. A entrega em outro alias é recusada, e a etapa financeira tem sua própria trava de evento. Com a catraca ativa, a c66 já serializa a entrega. O censo da cópia não mostrou um caminho de entrega dupla impedido exclusivamente pelo `select_for_update()` de `eventos_pendentes`. A trava foi conservada e a concorrência em PostgreSQL está [nao verificado]. O emissor é `app/ponto/portas/celula.py:1289`. `app/chamados/models.py:3194`, `app/chamados/reconciliador.py:1585`, `app/chamados/reconciliador.py:1797`, `app/chamados/reconciliador.py:1854`, `app/chamados/reconciliador.py:1994`, `app/ponto/tests/test_folha_online_defasagem_c66.py:38`.
6. **Órfãos.** Removi `medir_ato` e `guardar_medicao_ato` do serviço. O teste c13 retirado, que cobria edição de template e feriado fora da medição síncrona, tem essa cobertura nos testes preservados de wizard/admin e do sinal de feriado. O rollback e o delta municipal de −480 minutos continuam no c14, agora via `medir` e `somar`. A previsão de template foi para junto da sonda, que a lê via `prever_template`. Os seis casos c27 continuam cobrindo seu alcance. Chamadores fora da cópia [nao verificado]. `334dd54a:app/ponto/tests/test_folha_online_defasagem_c13.py:252`, `app/ponto/tests/test_folha_online_defasagem_c13.py:248`, `app/ponto/tests/test_folha_online_defasagem_c18.py:101`, `app/ponto/tests/test_folha_online_defasagem_c14.py:247`, `app/ponto/services/diff_frota.py:108`, `app/ponto/tests/folha_c20_custo_e_diff.py:275`, `app/ponto/tests/folha_c89_sonda.py:337`, `app/ponto/tests/test_folha_online_defasagem_c27_sonda.py:259`.

As 22 verificações pontuais passaram sem banco. Os 10 casos c90 falharam contra a base e contra os respectivos mutantes em memória. Os patches abaixo passaram em `git apply --check` na raiz. Suíte, certificação pelo Code, verificação pelo Opus e DIFF na sombra [nao verificado]. A 0079 segue com `default=False, db_default=False`. `app/ponto/tests/test_folha_online_defasagem_c90.py:31`, `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:13`, `app/ponto/models.py:470`.

## Mutantes independentes

**Leitura da fila.** Reintroduz o join inválido. A consulta falha no primeiro lote do teste. `app/ponto/tests/test_folha_online_defasagem_c90.py:31`

```diff
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -213,5 +213,5 @@
         if mortos:
             raise FalhaSonda(f'{etapa}: {len(mortos)} eventos mortos {sorted(mortos)}')
-        lote = list(eventos_pendentes().order_by('pk'))
+        lote = list(eventos_pendentes().select_related('colaborador__empresa').order_by('pk'))
         if not lote:
             # O consumidor pode emitir e baixar eventos dentro da mesma chamada.
```

**Diagnóstico do pedido.** Deixa escapar o erro de desempacotamento em vez do diagnóstico com evento, colaborador e contagem. `app/ponto/tests/test_folha_online_defasagem_c90.py:73`

```diff
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -176,5 +176,5 @@
                 return pedido['empresa_id'], mes, ano, evento.colaborador_id
         except (AttributeError, KeyError, TypeError, ValueError):
-            raise FalhaSonda(f'1 pedido sem destino válido, evento={evento.pk}, colab={evento.colaborador_id}') from None
+            raise
     colab = colaboradores[evento.colaborador_id]
     return colab.empresa_id, *fechamento.competencia_do_fato(colab, evento.data), colab.pk
```

**Hash na fonte.** Devolve `{}` para a 09 vazia. `app/ponto/tests/test_folha_online_defasagem_c90.py:94`

```diff
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -53,6 +53,4 @@
     colaboradores = Colaborador.objects.filter(pk__in=ids).order_by('pk')
     hashes = {str(colab.pk): hash_do_gravado(colab, *GUARDADA) for colab in colaboradores.iterator()}
-    if not hashes:
-        raise FalhaSonda('09/2026: hash do gravado sem colaboradores (contagem=0)')
     return hashes
 
```

**Base NOVO.** Publica a foto pós-fila como base. O teste recebe 7 no gravado onde esperava 4. `app/ponto/tests/test_folha_online_defasagem_c90.py:103`

```diff
--- a/app/ponto/tests/folha_c89_sonda.py
+++ b/app/ponto/tests/folha_c89_sonda.py
@@ -431,5 +431,5 @@
     # HOJE e NOVO leem com a fila inicial por consumir. A medição do ato usa a fila drenada.
     return {
-        'atos': atos, 'alvos': sorted(alvos), 'grupos': medir_grupos(escopo, agora),
+        'atos': atos, 'alvos': sorted(alvos), 'grupos': grupos_apos_fila,
         'fila_inicial': {'eventos': len(eventos), 'pedidos_mensais': len(pedidos),
                          'alvos': sorted(alvos_fila), 'grupos': grupos_apos_fila},
```

**Empresa vazia.** Aceita `comparados=0 sem_par=0` em empresa obrigatória. `app/ponto/tests/test_folha_online_defasagem_c90.py:153`

```diff
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -69,5 +69,5 @@
         comparados = len(movimentos)
         sem_par = len(universo) - comparados
-        if sem_par or (chave in GRUPOS_OBRIGATORIOS and not comparados):
+        if sem_par:
             raise ValueError(f'{chave}: {parte}/{rubrica} comparados={comparados} sem_par={sem_par}')
         total = sum(movimentos, Decimal(0)) if movimentos else None
```

**Linha incompleta.** Aceita `sem_par=1` quando há outro colaborador comparável. `app/ponto/tests/test_folha_online_defasagem_c90.py:162`

```diff
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -69,5 +69,5 @@
         comparados = len(movimentos)
         sem_par = len(universo) - comparados
-        if sem_par or (chave in GRUPOS_OBRIGATORIOS and not comparados):
+        if chave in GRUPOS_OBRIGATORIOS and not comparados:
             raise ValueError(f'{chave}: {parte}/{rubrica} comparados={comparados} sem_par={sem_par}')
         total = sum(movimentos, Decimal(0)) if movimentos else None
```

**Rubricas vazias.** Publica um relatório com zero rubricas. `app/ponto/tests/test_folha_online_defasagem_c90.py:169`

```diff
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -116,6 +116,4 @@
 
     rubricas = novo['rubricas']
-    if not rubricas:
-        raise ValueError(f'competências sem rubricas (contagem=0) {sorted(chaves)}')
     grupos = {
         chave: juntar_grupo(hoje['grupos'][chave], novo['grupos'][chave], rubricas,
```

**Hash na junção.** Retira a recusa de mapas vazios ou etapas vazias. `app/ponto/tests/test_folha_online_defasagem_c90.py:174`

```diff
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -87,6 +87,4 @@
 def conferir_hashes_09(etapas, origem, *, referencia=None):
     antes = etapas.get('antes')
-    if not antes or any(not medido for medido in etapas.values()):
-        raise ValueError(f'{origem}: 09/2026 sem hash de colaboradores (contagem=0)')
     if referencia is None:
         referencia = antes
```

**Efeito da fila.** Usa HOJE como base da fila. O delta online sobe de 3 para 5 no caso fixo. `app/ponto/tests/test_folha_online_defasagem_c90.py:181`

```diff
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -56,5 +56,5 @@
                 gravado_pre = valor(novo['gravado'], cid, rubrica)
                 gravado_pos = valor(apos_fila['gravado'], cid, rubrica)
-                diferencas['efeito_da_fila'] = deltas(None, n, online_pos)['efeito']
+                diferencas['efeito_da_fila'] = deltas(None, h, online_pos)['efeito']
                 diferencas['efeito_da_fila_no_gravado'] = deltas(None, gravado_pre, gravado_pos)['efeito']
             por_rubrica[rubrica] = {'GRAVADO': valor_json(g), 'HOJE': valor_json(h), 'NOVO': valor_json(n)}
```

**Identidade de NOVO.** Volta a empacotar os arquivos locais. O conteúdo extraído diverge do SHA no recibo do teste. `app/ponto/tests/test_folha_online_defasagem_c90.py:193`

```diff
--- a/app/scripts/folha_c21_sessao.sh
+++ b/app/scripts/folha_c21_sessao.sh
@@ -74,5 +74,6 @@
 mkdir "$execucao/main" "$execucao/novo"
 git -C "$copia" archive "$main" app | tar -x -C "$execucao/main"
-git -C "$copia" archive "$novo" app | tar -x -C "$execucao/novo"
+git -C "$copia" ls-files -z -- app | tar -C "$copia" --null --no-recursion -T - -cf - |
+    tar -x -C "$execucao/novo"
 mkdir -p "$execucao"/{main,novo}/app/{logs,media}
 install -m 0644 "$execucao/novo/app/ponto/tests/folha_c89_sonda.py" "$execucao/sonda.py"
```

```text
FOLHA-ONLINE c90: mede a base com a fila pendente e vincula NOVO ao HEAD

Carrega colaboradores da fila em lote, barra DIFF sem pares ou sem hash
da 09 e mede a drenagem com colunas próprias. Extrai a sonda e o agregador
do archive da candidata. Retira medidores sem chamador do serviço e move
a previsão de template para junto da sonda.

OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
LEI-AKITA: origem=app/ponto/tests/folha_c89_sonda.py:183, testemunha=app/ponto/services/fechamento.py:674 e app/chamados/reconciliador.py:1665, RED=app/ponto/tests/test_folha_online_defasagem_c90.py:31, quem-mais-le=app/ponto/tests/folha_c89_juntar_diff.py:99 e app/scripts/folha_c21_sessao.sh:56, juizes novos=0, padrao=Transactional Outbox
```

## 12/12 16:07 · sessao d9a88569545f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde 1 | proximo: certificação pelo Code e pelo opus | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:568

O teste isolado passou. A carga em memória agora inclui `_colabs`, e o teste exige que o juiz receba esse mesmo objeto em `ids_da_carga`. Removi a expectativa de chamada a `_turnos_e_dias` porque o método atual chama o juiz diretamente. `app/chamados/tests/test_e3_c8b_sem_banco.py:579` `app/chamados/tests/test_e3_c8b_sem_banco.py:588` `app/ponto/turnos.py:3373`

O censo por AST encontrou apenas o caso corrigido. O diff ficou restrito ao teste e ao relatório. `app/r.md:3` `app/chamados/tests/test_e3_c8b_sem_banco.py:568`

O teste na base falhou por falta de `_colabs`. Com o mutante aplicado em memória, falhou porque o juiz recebeu `None` em `ids_da_carga`. `app/chamados/tests/test_e3_c8b_sem_banco.py:585` `app/ponto/turnos.py:3379`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3377,4 +3377,4 @@
         turnos, _ = _carregar_dias_das_batidas(
             [cid], ini, self.fim, self._vinculos, celulas_fornecidas=celulas, ate=ate,
-            batidas_lidas=self._batidas_lidas, celulas_lidas=self._celulas_lidas, ids_da_carga=self._colabs,
+            batidas_lidas=self._batidas_lidas, celulas_lidas=self._celulas_lidas, ids_da_carga=None,
         ).get(cid, ([], {}))
```

Suite de 402 testes e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

```text
Ajusta teste da grade ao repasse dos colaboradores da carga [nao verificado]
```

## 12/12 16:06 · sessao 5d57116eeb65 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: B REDUZIR ESCOPO, corrigir a forma do HPD e validar os dois pares de pausa na origem | onde: app/escala/models.py:696

**DECIDIDO PELA LEI — PARADA 3 e LEI-AKITA 1, 2, 6 e 9. B, contestável.** O laço disparou porque o `onde` ficou em `app/escala/models.py` e a contagem subiu de 1 para 3. A triagem confirma dois bloqueios e retira a exceção SDF dos critérios de pouso. A próxima volta fica restrita à guarda de cadastro e à lista única do DP, como manda o 1615, com o juiz de intervalo aprovado às 12:25. `x_verif_c27.md:1` · `x_verif_c30.md:1` · `CLAUDE.md:193` · `CLAUDE.md:11` · `CLAUDE.md:24` · `CLAUDE.md:31` · `x_aval_1615.txt:1` · `x_aval_desenho_1225.txt:1`

### Os três pontos da c30

1. **HPD falso ou vazio — bloqueia.** O wizard e `salvar_tipo` convertem entradas que não são mapas em `{}`. O Admin entrega o valor do `JSONField` ao mesmo `save()` sem essa conversão. Pelo código, o caminho do Admin e um `save()` direto podem persistir `[]`, `False`, `0` e `""` quando o restante do cadastro é válido. A derivação de escala também pode copiar um valor legado, pois clona o tipo e salva. POST real do Admin [nao verificado]. A sonda tem **0 dos quatro em 407 tipos**: 304 `None`, 55 `{}` e 48 mapas preenchidos. Basta **uma linha trocada** em `:696`, de `if not m:` para `if m is None:`. `{}` segue válido pelo laço vazio e os quatro valores chegam ao erro de forma que o quadro já exibe. A entrada literal `ENTRADA-DE-OBRA` está [nao verificado]. Pela regra de entrada por classe e pelo MENOS-E-MAIS, o caminho de escrita alcançável justifica a cura dentro desta volta, sem abrir obra de saneamento de estoque. `app/escala/views_wizard.py:53` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/admin.py:7` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/cadastro_tipo.py:438` · `app/escala/models.py:203` · `app/escala/models.py:695` · `app/escala/models.py:812` · `app/relatorios/pendencias.py:149` · `x_sonda_prod_1606.txt:2` · `app/docs/CORTES.md:462` · `app/docs/CORTES.md:628`

2. **SDF — a c30 cumpre os cortes lidos juntos.** O 0912 manda esperar `SDF-CADASTRO`, com cadastro nomeado e leitor, e veda inferir SDF por empresa ou texto. O 1615 mantém SDF entre as exceções da guarda, cujo uso depende desse cadastro. A L-031 trata a indenização do intervalo suprimido pelo cadastro, e a guarda atual lê `intervalo_indenizavel` para dispensar o piso de 60. A sonda traz `campos_sdf: []`. O BACKLOG registra o cadastro de feriado da O275 como retido. Portanto, uma semanal com pausa zero e flag desligada deve ser recusada e aparecer no quadro. O aviso da tela é uma orientação manual. A publicação dos cortes de dezembro em `CORTES.md` está [nao verificado]. `x_aval_0912.txt:1` · `x_aval_1615.txt:1` · `app/docs/LEIS.md:79` · `CLAUDE.md:37` · `app/docs/BACKLOG.md:1745` · `x_sonda_prod_1606.txt:40` · `app/escala/models.py:582` · `app/escala/models.py:844` · `app/templates/escala/tipos_lista.html:35`

3. **Pausas sobrepostas — bloqueia.** A sonda tem **0 sobreposições** e **1 tipo com dois pares**, o pk 548, com janelas separadas. No exemplo 08–17 com `12:00–12:30` nos dois pares, a base recusava pelos 30 minutos do primeiro par. Na c30, os dois pares chegam ao juiz, a soma dá 60 e a guarda examina só o primeiro. O `save()` pode passar e o quadro omite o tipo. A cura mínima é ampliar `_validar_intervalo_dentro_do_turno`, em `:641`, substituindo o teste escalar em `:664`–`:679` por uma passagem sobre `pausas_cadastradas()`. Meça cada par em relação à entrada, preserve a virada e exija que cada pausa caiba no turno e comece no fim da anterior ou depois, na ordem do cadastro. O RED chama `TipoEscala.save()` com o exemplo do laudo, exige mensagem de sobreposição e prova que nada foi gravado. O controle mantém duas pausas separadas de 30 minutos e aceita o cadastro. `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:24` · `x_diff_base_c30.patch:56` · `x_verif_c30.md:9` · `app/escala/models.py:259` · `app/escala/models.py:295` · `app/escala/models.py:304` · `app/escala/models.py:641` · `app/escala/models.py:664` · `app/ponto/juiz_batida.py:151` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:51`

### Contrato final da próxima volta

| Entrega | Arquivos e prova de aceite |
|---|---|
| **Guarda de cadastro** | `app/escala/models.py` continua lendo `intervalo_cadastrado(self, data)` em `app/ponto/juiz_batida.py`. Jornada acima de 6 h com pausa abaixo de 60 e flag desligada falha com motivo. Em `app/escala/tests/test_intervalo_piso_art71_cadastro.py` e `app/escala/tests/test_hpd_art71.py`, provar 0/59/60, padrão e HPD, dispensa ligada inclusive no fim de semana, os quatro HPDs falsos recusados com `None` e `{}` aceitos, e a geometria dos dois pares. Para a geometria, cobrir também segundo par fora do turno e duas pausas contíguas na virada. Preservar as recusas de 15 minutos que já existiam na base. `app/escala/models.py:17` · `app/escala/models.py:633` · `app/escala/models.py:653` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `x_aval_desenho_1225.txt:1` |
| **Uma lista de leitura para o DP** | `app/escala/views.py`, `app/relatorios/pendencias.py` e `app/templates/escala/tipos_lista.html` projetam o resultado da mesma guarda, uma linha por tipo vigente. Em `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py`, o GET real mostra uma única 157 com legado sintético `fixo`, 0 de 60 e flag desligada, mesmo com dois vínculos. Mostra também cada HPD ilegível com código e motivo, mantendo a 157 visível. Provar início e fim inclusivos e acesso exclusivo do DP ao quadro. `x_sonda_prod_1606.txt:33` · `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:41` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` |
| **Fecho** | RED contra a c30 nas duas regressões de aceite, GREEN e mutantes que reintroduzam o retorno por falsidade ou ignorem o segundo par. Preservar as provas do leitor histórico e do DNA livre em `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py` e conferir a restauração das fixtures pedida às 12:25. O Code confere a triagem antes de abrir a volta. Depois, verificador contra este contrato, suíte inteira verde e **Opus final novo** sobre a mesma árvore. Valem os limites de competência exportada, dados de escala e vínculo e L-117. `CLAUDE.md:154` · `CLAUDE.md:170` · `CLAUDE.md:193` · `.claude/skills/cura-e-selos/SKILL.md:38` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/docs/LEIS.md:138` · `x_aval_desenho_1225.txt:1` |

### Fila

- **`SDF-CADASTRO`** recebe a exceção automática, com campo nomeado e leitor. **`CCT-CADASTRO-CONTRATO-1112-0915`** recebe a primeira linha da regra no contrato da ABRANGÊNCIA e o tratamento dos mínimos por CCT. O 1615 retirou pautas, reacendimento, fecho local e alterações na fábrica desta obra. `x_aval_0912.txt:1` · `x_aval_1615.txt:1` · `app/docs/BACKLOG.md:1835`
- **Qualidade do cadastro e do Plano** recebe a queda da lista antiga com CSV `'0,7'`, os demais CSVs legados e folgas ilegíveis, a chave HPD `'00'`, a personalizada vazia, o diagnóstico de meio par escalar e a agregação de vários erros no mesmo tipo. A ampliação da faixa de 15 minutos para rejeitar uma jornada fixa de 5 h sem pausa declarada sai desta volta, pois o 1615 delimitou a mudança a jornadas acima de 6 h. `x_verif_c30.md:9` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:230` · `app/escala/models.py:844` · `app/escala/models.py:876` · `app/relatorios/pendencias.py:149` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:75` · `x_aval_1615.txt:1`

A conclusão é de leitura estática. A associação integral da cópia ao hash, a execução dos REDs e da suíte da c30, e a implantação em produção estão [nao verificado]. `x_verif_c30.md:3` [nao verificado]

## 12/12 16:06 · sessao ce915eebcf40 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

Entregue em [app/r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/r.md:1). `check` e `install` leem o crontab uma vez após o render. Falha de leitura retorna 1 com o motivo, antes do diff, do backup e da instalação. `no crontab for` vale como leitura vazia. O backup copia a leitura integral, e `crontab -` recusado retorna 1 sem anunciar instalação. [bin/crons.sh:22](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/bin/crons.sh:22) [bin/crons.sh:38](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/bin/crons.sh:38)

O selo saiu **1 na base** e **0 com a cura**, usando crontab e Docker falsos. Os seis mutantes devolveram 1 pelos casos indicados. [RED observado](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/r.md:10)

| Mutante | Caso que o derrubou |
| --- | --- |
| Ignora a falha de leitura | `check_leitura_falha` e `install_leitura_falha`. [01](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/mutantes_25/01-ignora-falha-de-leitura.patch:8) |
| Rejeita a ausência de crontab | `check_sem_crontab` e `install_sem_crontab`. [02](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/mutantes_25/02-rejeita-host-sem-crontab.patch:8) |
| Retorna 0 após falha na instalação | `install_escrita_falha`. [03](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/mutantes_25/03-aceita-falha-de-instalacao.patch:8) |
| Relê o host para gravar o backup | `install_leitura_unica`. [04](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/mutantes_25/04-rele-host-no-backup.patch:8) |
| Remove comentários do backup | `install_backup_inteiro`. [05](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/mutantes_25/05-remove-comentarios-do-backup.patch:8) |
| Preserva quebras no diagnóstico e expõe linhas que o placar contaria como diff | `check_leitura_falha` e `install_leitura_falha`. [06](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/mutantes_25/06-imprime-diagnostico-em-varias-linhas.patch:8) |

Certificação do Code e verificação do Opus pendentes. [app/r.md:32](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-160022/app/r.md:32)

## 12/12 16:05 · sessao 8f51c6adf8d8 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 8 | proximo: corrigir a prova de vagas e uso vivo, fechar os selos e repetir o seco com lista e tamanhos | onde: bin/retencao_disco.py:551

Conferi os arquivos da cópia e os resultados anexados. O blob de `bin/retencao_disco.py` coincide com o do diff da c4. A identidade do commit `a93fe57325d7c7440cb178d05e7da3d7967ffe48`, a base `f6b306adc` e a atribuição de cada mudança à c3 ou à c4 ficam [nao verificado]. `x_diff.patch:2`, `x_delta_c2_c4.patch:2`.

## BLOQUEIO · os sete pontos do laudo

| # | Estado na c4 | Cura, caso do selo e pendência |
|---|---|---|
| 1 | **Parcial** | `limpeza` deixa passar `.pyc` regular em `__pycache__` e barra `dump.sql`, `.pytest_cache`, `.pyo` e outros resíduos. `ponta` troca o HEAD durante a gravação da ref e a segunda conferência barra a baixa. Ainda há uma janela **depois** do último `rev-parse`. Uma worktree destacada pode trocar para outro commit limpo nessa janela e chegar ao `remove` com a ref de rescaldo apontando para o SHA anterior. `bin/retencao_disco.py:585`, `:595`, `:869`, `:874`, `bin/tests/test_retencao_copias.sh:159`, `:320`. |
| 2 | **Parcial** | `raias` faz duas cópias ficarem quando o BACKLOG da árvore diverge do HEAD. `vagas` barra trilha ausente, par incompleto, última abertura ainda em curso, rc não zero, `LEASE_PERDIDA` e `INVENTARIO`, com uma vizinha elegível. O positivo usa um formato que o escritor real da trilha nunca emite. A incompatibilidade bloqueia a família Codex por essa via. `bin/retencao_disco.py:538`, `:551`, `:819`, `bin/rc_sem_colher.py:828`, `bin/codex_pergunta.sh:515`, `:749`, `bin/tests/test_retencao_copias.sh:174`, `:184`. |
| 3 | **Parcial** | `argv`, `argv_sem_uso` e `inode` cobrem normalização simples, ausência de uso e alias por symlink. `montagem`, `origem` e `montagem_direta` cobrem veto global por alias ou origem desconhecida e veto por cópia em montagem direta. A normalização lexical ocorre antes da resolução de symlinks e pode apagar a evidência de um processo já vivo. O contraexemplo está abaixo. `bin/retencao_disco.py:623`, `:642`, `:692`, `:852`, `bin/tests/test_retencao_copias.sh:204`, `:215`, `:394`. |
| 4 | **Parcial** | `duplicado` e `formato` recusam o bloco inteiro. `mascara` passa o plano pelo raspador real com tamanho em MiB. O selo também exige concordância entre fonte e remoto. A porta ainda aceita um bloco montado manualmente dos dois lados, com prova e ID recalculados. Ela verifica conteúdo e publicação, sem provar que a CLI gerou o seco. O contrato não fixa expiração, portanto a idade do plano, por si só, fica fora do bloqueio. `bin/retencao_disco.py:704`, `:729`, `:863`, `bin/tests/test_retencao_copias.sh:134`, `:232`, `:270`, `x_contrato_c2.md:11`. |
| 5 | **Fechado para a trilha do laudo** | `parcial` prova uma baixa em `resumo()` e dois valores distintos de `df`. `escrita` prova que uma falha no TSV depois da remoção sobe sem emitir `FICA` para aquela cópia. Há um **novo bloqueio na retomada**. A branch é tratada depois da escrita e a próxima passada enumera apenas worktrees existentes. Uma branch que sobrou após falha ou teto fica sem retry nesse fluxo. `bin/retencao_disco.py:795`, `:874`, `:878`, `:883`, `:1010`, `:1032`, `bin/tests/test_retencao_copias.sh:283`, `:310`. |
| 6 | **Parcial** | `teto` pega saldo zerado antes de `wt`. `teto_subprocesso` pega o `stat` lento sob o saldo do produtor. Saiu a associação legada de datas entre projeção e vaga. Ainda há leituras inteiras e escrita atômica com checagem antes da operação, sem interrupção durante a operação. A reserva de 2,2 s cobre uma estimativa da publicação. `bin/retencao_disco.py:514`, `:529`, `:560`, `:712`, `:775`, `:946`, `app/core/esteira_vigia.py:850`, `:919`, `bin/tests/test_retencao_copias.sh:334`, `:345`. |
| 7 | **Parcial** | `rescaldo` cobra a ref **antes** do `remove`. `limite` cobra 60 linhas ao oferecer 61 candidatas. O RED anexo registra 19 mutantes com `rc=1`, mas não traz os patches nem as asserções que falharam. A prova individual dessas mortes fica [nao verificado]. Os vizinhos da c4 passaram no anexo, inclusive `finally_reg` no selo antigo. Esse selo foi editado fora dos dois arquivos autorizados pelo contrato da c3. `bin/tests/test_retencao_copias.sh:288`, `:307`, `:387`, `bin/tests/test_disco_estado.sh:731`, `x_red_c3.txt:1`, `x_vizinhos_c4.txt:1`, `x_contrato_c3.txt:21`. |

**Contraexemplo novo do delta.** Considere `/home/ronald/wt-alvo`, registrada, antiga, limpa, fora da ORDEM VIVA e com HEAD na `main`. Ela contém o symlink rastreado `atalho -> app/a/b`. Um processo já vivo de outro UID usa `--dir=/home/ronald/wt-alvo/atalho/../..`, que resolve para `/home/ronald/wt-alvo/app`. A c2 via o prefixo literal da cópia no argv. A c4 faz `normpath` primeiro e obtém `/home/ronald`. Com isso, o `realpath` e a comparação por inode já perderam a cópia. Com os outros vetos satisfeitos e o item publicado, essa worktree chega ao `git worktree remove`. O exemplo é derivado do código. Sua execução fica [nao verificado]. `x_delta_c2_c4.patch`, `bin/retencao_disco.py:642`, `:677`, `:692`, `:852`, `:866`.

**Oitavo bloqueio, entrega no disco real.** O seco anexado terminou com `TypeError` porque `passada()` não aceita `plano=`. A sonda ainda passava `saida=lambda s:None`, que descartaria a lista por item se a chamada chegasse ao produtor. Nenhuma lista de elegíveis, soma por família, aplicação ou comparação de `df` foi demonstrada. Isso deixa pendente o critério de pronto do aval. `x_seco_c4.txt:1–6`, `bin/retencao_disco.py:937`, `:882`, `x_aval_1318.txt:1`.

## Efeito e correção

- **`~/wt-codex-*`.** Se a trilha tem somente o formato do escritor da árvore, nenhuma passa pelo veto de vagas. `bin/codex_pergunta.sh` grava cinco campos separados por TAB: **hora, obra, PID do wrapper, número da vaga e evento `abriu` ou `fechou`**. O leitor de `wt` exige `abriu` com um sexto campo, o caminho absoluto canônico da cópia, e um `fim` pareado por `(obra, PID, vaga)`, com `0` e `OK`. Uma abertura de cinco campos limpa o mapa de últimas aberturas. O caminho existe na projeção JSON, que também recebe `rc` e `motivo` quando fecha. O `fim` com rc e motivo fica em `chamadas.log`. Presença de linhas estendidas no disco real [nao verificado]. `bin/codex_pergunta.sh:408`, `:423`, `:437`, `:515`, `:749`, `:813`, `bin/retencao_disco.py:551`, `:578`, `:819`.
- **Outras famílias `wt-*`.** Pulam o veto de vagas e podem passar em código se satisfizerem registro, caminho, ORDEM VIVA, idade, trava, uso, limpeza e ancestralidade. A vizinha dos selos demonstra isso em fixture. Nomes, quantidade e tamanho das elegíveis reais [nao verificado]. O censo da c2 agrupava 540 de 731 como sujas ou fora da `main`, sem separar os motivos. O seco falho deixa a distribuição de vetos da c4 [nao verificado]. `bin/retencao_disco.py:795`, `:819`, `:832`, `:844`, `bin/tests/test_retencao_copias.sh:199`, `:361`, `x_contrato_c2.md:5`, `x_seco_c4.txt:1`.
- **De onde vêm os vetos.** ORDEM VIVA e processo vivo são proibições expressas do aval. Registro, HEAD na `main`, limpeza, criação há mais de 72 horas, caminhos protegidos e plano publicado são condições da fatia c2. A última vaga normal, o cache restrito a `.pyc` e o veto global por origem de montagem desconhecida ou por alias vêm da c3. Um erro de leitura de `mountinfo` também encerra a prova global na c4. A frequência desse erro no host fica [nao verificado]. `x_aval_1318.txt:1`, `x_contrato_c2.md:7–13`, `x_contrato_c3.txt:4–8`, `bin/retencao_disco.py:667`, `:838`.
- **Onde corrigir.** Alinhar o escritor em `bin/codex_pergunta.sh` e os dois leitores, `bin/retencao_disco.py` e `bin/codex_vagas_estado.py`, para que a identidade da cópia e o resultado final sejam produzidos e consumidos pelo mesmo protocolo. O leitor do ESTADO hoje rejeita linhas com mais de cinco campos. Preservar o veto para legado sem vínculo demonstrável e provar o fluxo com saída do escritor real. Em `_wt_uso`, resolver o caminho original antes de eliminar `..`, comparar caminho e inode e conservar quando a resolução for inconclusiva. Depois, corrigir a sonda para capturar a saída por item, fazer o seco e conferir o bloco no remoto antes do apply com `df` antes e depois. `bin/codex_pergunta.sh:749`, `:800`, `bin/codex_vagas_estado.py:30`, `bin/retencao_disco.py:551`, `:642`, `:729`, `:1060`, `bin/relato.sh:226`, `:262`, `x_seco_c4.txt:4`, `x_aval_1318.txt:1`.

## Falhas, retomada e timer

- **Falha entre baixas.** No caso selado, a primeira cópia sai e deixa a ref e `epoch<TAB>wt<TAB>remove<TAB>1<TAB>bytes` no TSV. A segunda fica com a ref já criada. A exceção sobe e o `finally` grava os dois `df` se a medição e a escrita concluírem. Se falhar a escrita da primeira baixa, a cópia já saiu, a ref fica e a linha dessa baixa pode faltar. A próxima passada elegível relê o plano e enumera as cópias que restaram. Ela pode tentar a segunda novamente e reutilizar a ref do mesmo dia se o SHA conferir. Uma branch órfã da primeira baixa não entra nessa enumeração. `bin/retencao_disco.py:755`, `:795`, `:869`, `:878`, `:903`, `:1010`, `:1083`, `bin/tests/test_retencao_copias.sh:283`.
- **Teto e travas.** Saldo esgotado gera `adiada pelo teto`. No apply, baixas já registradas ficam, e uma conclusão `remove-teto` ganha uma linha de zero no agregado para evitar dupla contagem. Uma ref já escrita pode ficar sem baixa. Se o timeout atingir o Git durante a remoção, o estado intermediário do disco fica [nao verificado]. Trava global ocupada dá rc 75 antes da passada, sem TSV novo. Trava de uma cópia ocupada conserva aquela cópia e deixa as vizinhas seguirem. Trava do RELATO ocupada termina a publicação com erro, sem trocar o bloco. As novas tentativas dependem da próxima passada elegível e do estado das travas naquele momento. `bin/retencao_disco.py:507`, `:514`, `:832`, `:869`, `:1010`, `:1042`, `app/core/esteira_vigia.py:850`, `bin/tests/test_disco_estado.sh:443`.
- **Produtores antigos e timer.** Na passada comum, a ordem segue `codex_ws → tmp_code → codex_ses → logs_suite → cache Docker → medidos → wt`. Os antigos mantêm 120 s por produtor onde já se aplicavam e saldo global de 300 s. O prune continua com o saldo global e `until=168h`. `wt` recebe o menor saldo entre 120 s e o que sobrou da passada. O timer continua de cinco em cinco minutos, com apply antes da publicação. O `--carimbo` continua de uma hora e vale mesmo se a passada gravar só os produtores antigos e `df`. Um plano empurrado depois pode esperar o restante da hora. `--publicar-plano-wt` é a entrada nova que ignora o carimbo e roda apenas `wt`. Com `--quieto`, os vetos de `wt` agora vão para stderr. `bin/retencao_disco.py:73`, `:946`, `:960`, `:994`, `:1057`, `bin/hasner-relato.timer:6`, `bin/hasner-relato.service:15`, `bin/relato.sh:48`, `:262`.

## FILA · comportamento herdado

- `codex_ws` fotografa as worktrees **antes** de `wt`. Uma cópia presa só por essa fotografia pode entrar na passada seguinte, se passar na regra antiga. A cauda herdada ainda mede volumes com timeout próprio de 60 s e executa `df` com timeout próprio de 30 s. `bin/retencao_disco.py:213`, `:911`, `:954`, `:1006`, `bin/disco_estado.py:82`.
- A fatia deixou para depois cópias soltas, sujas, fora da `main` e as elegíveis pela via das 72 horas **sem atividade**, além de patches de rescaldo. Sessões e `/tmp/claude-1001` seguem em medição. A conferência dos quatro leitores exigida pelo aval fica [nao verificado]. Os dois leitores Python localizados filtram `.jsonl`, o que precisa ser tratado antes de comprimir as sessões. Docker segue podando cache e contando volumes órfãos. Lista, tamanho e baixa por volume continuam pendentes no aval integral. `x_contrato_c2.md:5`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:336`, `:595`, `:795`, `:911`, `:994`, `bin/gerar_codex_estado.py:80`, `bin/codex_limite_estado.py:101`.

**Mutante que sobrevive por inspeção.** Retirar `or agora - nasceu <= 3 * D` conserva a guarda para data desconhecida e aceita uma worktree jovem. As fixtures de `wt` põem o relógio quatro dias à frente e o selo não exercita uma candidata jovem nem a fronteira de 72 horas. Outro sobrevivente é retirar o `flock` por cópia. O teste de contenção existente segura a trava **global**. A execução desses mutantes fica [nao verificado]. `bin/retencao_disco.py:815`, `:834`, `bin/tests/test_retencao_copias.sh:66`, `:109`, `:394`, `bin/tests/test_disco_estado.sh:443`.

## 12/12 16:01 · sessao 0cd6ad4d5c41 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code rodar o recorte e o RED, depois opus verificar | onde: app/ponto/turnos.py:847

1. **Abono parcial e Ramo2b.** Os seis erros de `setUpClass` vieram de dois cadastros com pausa de zero minuto. As fixtures agora gravam uma pausa de 60 min pelo `objects.create()`, que passa pelo `save()` e pelo `full_clean()`. No Abono, o previsto é `720 − 60 = 660` e o trabalhado real de 06:00 a 15:00 é `540 − 60 = 480`. A L-093 limita a ponta de 240 a **180 min**. No Ramo2b, a HE50 autorizada é **30 min no R4**, **80 no R8** e **30 no Comercial**. As contas estão na matriz. O calculador usa o mesmo teto do motor e o `DiaPago` soma o trabalhado publicado. A execução das fixtures com banco fica [nao verificado]. `app/escala/models.py:587` · `app/escala/models.py:798` · `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:52` · `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:183` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:99` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:135` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:158` · `app/ponto/calculador/regras.py:293` · `app/ponto/services/dia_pago.py:209`

2. **B2.** O pareador usava a pausa para fechar o turno pela posição e descartava esse par ao publicar o fecho. O realizado então retirava a janela cadastrada. Pela L-032 e pela L-115, sai o vão batido de 18:11 a 19:11. Na sonda em memória, o B2 continuou com **421 min** (`481 − 60`) e `janela_descontada` caiu de **60 para 0**. A cura alcança os fechos dessa forma em que a ida foi gravada como saída, a ata não a contradiz e o pareador já reconheceu a volta pelo vão carimbado. O espelho lê o realizado, o cartório grava seus minutos e o E6 lê o carimbo. No caminho da folha, o motor lê a pausa do pareador, a releitura usa `intra_descontada`, o `DiaPago` soma os minutos dos pares e o cartão lê o fechamento. A lavra integrada e o impacto em folha e frota ficam [nao verificado]. `app/docs/LEIS.md:80` · `app/docs/LEIS.md:153` · `app/ponto/turnos.py:847` · `app/ponto/turnos.py:1071` · `app/ponto/tests/test_bateria_lavratura.py:1447` · `app/ponto/services/espelho.py:735` · `app/ponto/services/espelho.py:842` · `app/ponto/services/cartorio.py:779` · `app/ponto/management/commands/e6_oraculo.py:236` · `app/ponto/motor_calculo_v2.py:2712` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/dia_pago.py:209` · `app/relatorios/cartao_pela_celula.py:65`

3. **Censo.** O 36º método é `_MarcosComPrevisao.get`. O pareador chama esse método para consultar as bordas previstas de uma data. O censo por AST confirmou **16 propriedades de resultado, 19 portas das classes de motor e 1 método do mapa**. O método responde por bordas previstas, portanto a apuração segue sem entrada do dia. Atualizei o número e a docstring. A execução do contrato completo fica [nao verificado]. `app/ponto/motor_calculo_v2.py:534` · `app/ponto/turnos.py:1210` · `app/ponto/tests/test_contract_juiz_batida.py:133` · `app/ponto/tests/test_contract_juiz_batida.py:332`

**RED do B2.** O teste novo fixa a pausa batida em 50 min diante de uma janela cadastrada de 60. A regra exige `(431, 0)`. A sonda em memória deu `(421, 60)` na base e com o mutante, que apaga a publicação da pausa pelo fecho. O patch passou em `git apply --check` na raiz. A certificação do RED e da suíte fica [nao verificado]. A asserção reservada do DSR continua em 2 h. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:248` · `app/ponto/turnos.py:1071` · `app/ponto/tests/test_ramo2_heranca_vao.py:515`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1068,7 +1068,6 @@
             batidas=tuple(t.batidas) + tuple(o.batidas),
             aberto=False,
             saida_posicional=o.entrada is not None,
-            pausa_do_fecho=pausa,
             cross_meianoite=data_local(_sai.timestamp) != t.data_turno)
         del out[j]
         i += 1
```

```text
OBRA: PAR-PELO-TURNO

Publica a pausa batida do fecho posicional e regulariza os casos da p38

LEI-AKITA: origem=app/ponto/turnos.py:1071, testemunha=app/ponto/turnos.py:739, RED=app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:248, quem-mais-le=app/ponto/services/espelho.py:735 e app/ponto/motor_calculo_v2.py:2712, juizes novos=0, padrao=juiz unico
```

## 12/12 16:00 · sessao 0619d4dcaa25 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar a omissão no quadro, a exceção SDF e a contagem de pausas sobrepostas | onde: app/escala/models.py:696

Os 12 arquivos da cópia batem com os hashes de conteúdo do patch. A associação da árvore inteira ao commit `5304f7aea22c2559a4abcf4a42de702c585bebae` está [nao verificado]. `x_diff_base_c30.patch:1`

## BLOQUEIO

1. **O quadro ainda omite HPD ilegível.** `[]`, `false`, `0` e `""` retornam antes da verificação de tipo. Com padrão 08–17 e pausa de 60, a escala fica sem linha e o quadro pode informar que nenhuma escala vigente está abaixo do mínimo. O retorno antecipado vem da base. A omissão no quadro novo mantém aberto o pedido da c27. `app/escala/models.py:695` · `app/relatorios/pendencias.py:149` · `app/templates/escala/tipos_lista.html:64` · `x_verif_c27_r.md:1`
2. **O SDF do adendo é recusado.** Em uma semanal com dia trabalhável, jornada acima de 6 h, pausa efetiva zero e `intervalo_indenizavel=False`, a guarda recusa o save e inclui o tipo no quadro. Ela só lê o booleano para a dispensa de 60. O aviso de conferência manual só orienta o DP. Esse resultado diverge do corte das 16:15, que inclui SDF na exceção. O laudo c27 registrou um adiamento até SDF-CADASTRO. O teor do pedido citado e sua precedência sobre o corte fornecido estão [nao verificado]. `app/escala/models.py:582` · `app/escala/models.py:844` · `app/templates/escala/tipos_lista.html:35` · `x_aval_1615.txt:1` · `x_verif_c27_r.md:11`
3. **A soma nova pode aprovar 30 min efetivos como 60.** Num turno 08–17, grave `12:00–12:30` nos dois pares escalares. O leitor entrega ambos, o juiz soma 30 + 30 e a guarda de janela examina só o primeiro par. Pelo código, o save supera o piso e o tipo fica fora do quadro. A base recusava esse exemplo pelo primeiro par de 30 min. O teste novo cobre dois pares separados. `app/escala/models.py:274` · `app/escala/models.py:304` · `app/ponto/juiz_batida.py:151` · `app/escala/models.py:664` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:51` · `x_diff_base_c30.patch:1`

## 1. Laudo c27 e fixture c30

| Ponto do laudo | Estado na c30 |
|---|---|
| Indenizável recusado no piso de 60 | **Fechado na implementação.** A dispensa vale no padrão e no HPD. O piso de 15 continua valendo com a flag ligada. O fundamento da dispensa geral está tratado abaixo. `app/escala/models.py:585` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:75` |
| SDF | **Aberto perante o aval das 16:15.** O comportamento é o do adiamento descrito no laudo c27. `app/escala/models.py:584` · `x_aval_1615.txt:1` · `x_verif_c27_r.md:11` |
| Hora absurda escapava do GET | **Fechado para o caso do laudo.** `OverflowError` vira erro por tipo com a chave do dia. Há teste de save e GET. `app/escala/models.py:714` · `app/escala/tests/test_hpd_art71.py:91` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:256` |
| Cadastro ilegível sumia | **Parcial.** HPD inválido que chega à validação e CSV `'0,1,'` ganham uma linha de erro. O bloqueio dos quatro HPDs falsos segue aberto. `app/escala/models.py:609` · `app/escala/models.py:695` · `app/relatorios/pendencias.py:151` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:200` |
| RED e sábado/domingo | **Fechado no recorte fornecido.** O teste exige os dois dias. O recorte c28 registra 176 verdes e M1–M4 mortos. A execução dessa prova na c30 está [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:94` · `x_red_c28.txt:1` |
| Dois testes do laço c29 | **Fechado na fixture.** O padrão 09–18 ganhou 13–14. Permanecem o sábado de 4 h sem pausa, o HPD `None` e os quatro testes de forma. A suíte c30 e o novo Opus final pedido no aval estão [nao verificado]. `app/escala/tests/test_horarios_por_dia.py:69` · `app/escala/tests/test_horarios_por_dia.py:72` · `app/escala/tests/test_horarios_por_dia.py:89` · `x_aval_desenho_1225.txt:1` |

## 2. GET do Plano de Escalas

- **FILA, queda do GET inteiro.** Um filho semanal com pontas distintas e CSV `'0,7'` pode estourar em `_WD[7]` ao montar `data-nome`. A lista antiga percorre todos os tipos, inclusive os que estão fora da vigência do quadro. O teste de `'0,1,'` cobre outro caminho. `app/escala/views.py:88` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:393` · `app/escala/models.py:416` · `app/escala/models.py:454` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:200`
- **FILA, defeitos de cadastro que o quadro ainda pode ocultar.** Semanal com CSV vazio é tratada como trabalho em todos os dias pelo leitor, embora `clean()` a recuse. CSV só com números fora de `0–6`, como `'7'`, deixa todos os dias de fora. Folga CSV ilegível em 6x1 ou 5x2 cai no padrão do ciclo. A chave HPD `'00'` passa na forma, mas o leitor procura `'0'` ou `0`. Uma personalizada com mapa vazio fica sem dia selecionado. `app/escala/models.py:726` · `app/escala/models.py:844` · `app/escala/models.py:852` · `app/escala/models.py:869` · `app/escala/models.py:876` · `app/escala/models.py:230` · `app/escala/models.py:702`
- **O que o quadro efetivamente mostra.** Uma jornada longa em modo fixo com as duas pontas da pausa ausentes agora pode aparecer com zero. Meio par no HPD dá erro. Meio par escalar ainda perde o diagnóstico de cadastro incompleto e aparece apenas como pausa insuficiente se houver violação de 60. Quando há `ValidationError`, sai uma linha com o motivo e os demais tipos seguem. O quadro omite por desenho as violações de 15. `app/ponto/juiz_batida.py:151` · `app/escala/models.py:305` · `app/escala/models.py:628` · `app/escala/models.py:718` · `app/relatorios/pendencias.py:135` · `app/relatorios/pendencias.py:149`

## 3. Art. 71 e edição do legado

A guarda usa as pontas **brutas** em minutos, com virada e 24 h para pontas iguais. Aplica 0 até 240, 15 acima de 240 até 360 e 60 acima de 360. O cadastro também valida forma, janela e hierarquia. A equivalência integral com o art. 71 e a CCT aplicável está [nao verificado]. A árvore registra a questão bruto/líquido e um campo de mínimo por CCT que essa guarda fixa não consulta. `app/escala/models.py:17` · `app/escala/models.py:347` · `app/escala/models.py:630` · `app/docs/RELATO.md:4318` · `app/core/models.py:63` · `app/docs/BACKLOG.md:1835`

Os avais dão dispensa cadastral por indenização. A L-031 trata do tempo suprimido na apuração, e o comentário do art. 59-A cita 12x36 com acordo escrito ou norma coletiva. A implementação aceita o booleano em qualquer ciclo e dispensa somente o piso de 60, sem conferir a previsão. Autoridade escrita para essa dispensa geral em `LEIS.md` ou `CORTES.md` [nao verificado]. `x_aval_1615.txt:1` · `x_aval_menos_e_mais.txt:1` · `app/docs/LEIS.md:79` · `app/escala/models.py:106` · `app/escala/models.py:585`

Na edição, `save()` deriva o modo e roda `full_clean()` antes de gravar. Uma violação que persiste pode impedir até alteração de outro campo. No wizard, duração vazia preserva o valor e `'0'` grava zero. Sem par fixo, uma duração de 60 atende ao piso e uma duração zero falha em jornada longa sem dispensa. O wizard mostra a mensagem. Os campos efetivos da 157 em produção estão [nao verificado]. `app/escala/models.py:804` · `app/escala/models.py:812` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/views_wizard.py:102` · `app/escala/views_wizard.py:110` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13`

## 4. Campos, unidades e datas

| Dado | Escritor e leitor |
|---|---|
| Pontas do turno, dois pares de pausa e HPD | Wizard e Admin gravam pelo cadastro. Os escalares são horários civis, e o HPD guarda chaves de weekday e horas convertidas em `time`. `marcos_do_dia` e `pausas_do_dia` leem e o juiz converte a diferença em minutos. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/admin.py:11` · `app/escala/models.py:214` · `app/escala/models.py:304` · `app/escala/models.py:335` · `app/ponto/juiz_batida.py:151` |
| Ciclo, dias trabalhados e folgas | Cadastro grava ciclo e CSVs de weekdays. `eh_dia_trabalho` e `_override_do_dia` selecionam os dias. Em 12x36 e 24x48 a fase pertence ao vínculo, então a guarda considera todos os weekdays possíveis. `app/escala/services/cadastro_tipo.py:177` · `app/escala/services/cadastro_tipo.py:262` · `app/escala/models.py:224` · `app/escala/models.py:617` · `app/escala/models.py:830` |
| Modo, duração e indenizável | `save()` deriva `fixo`/`duracao`, o wizard grava minutos inteiros e o Admin pode gravar o booleano. O juiz lê modo e minutos. A guarda lê a flag para o piso e `periodos_do_dia` a devolve na resposta. `app/escala/models.py:103` · `app/escala/models.py:804` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/admin.py:11` · `app/ponto/juiz_batida.py:147` · `app/ponto/juiz_batida.py:442` · `app/escala/models.py:585` |
| FK, início, fim, ativa | A porta de vínculo cria, reativa e encerra. O filtro lê a FK, datas civis inclusivas e a flag. Inativo com fim cobrindo o dia entra. Inativo sem fim fica fora. O `IN` gera uma linha por tipo, mesmo com vínculos sobrepostos. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/colaboradores/services/vinculo.py:639` · `app/escala/alimentacao.py:207` · `app/escala/alimentacao.py:227` · `app/escala/views.py:124` |
| Identidade, acesso, data e DNA da célula | Cadastro e ORM gravam código, descrição, PK e editabilidade. Setores e RBAC alimentam o perfil e a permissão de edição. A view e o template leem esses campos e montam o quadro em memória. A porta da célula grava `data` e DNA, e o ramo O62 lê o modo congelado e a data de início do turno. `app/escala/services/cadastro_tipo.py:177` · `app/escala/models.py:177` · `app/escala/models.py:775` · `app/core/views_usuarios.py:254` · `app/core/views_quadro.py:43` · `app/escala/views.py:121` · `app/templates/escala/tipos_lista.html:41` · `app/ponto/portas/celula.py:341` · `app/ponto/juiz_batida.py:410` |

O GET lê `timezone.localdate()` uma vez no ramo DP. O fuso da configuração base é `America/Sao_Paulo`. O fuso efetivo em produção está [nao verificado]. Na guarda, a segunda de referência é `APOIO`. Os leitores chamados usam o weekday e as horas cadastradas. Qualquer outra segunda produz os mesmos sete julgamentos. O censo de datas registra ano e distância em dias para auditoria. O leitor histórico sem data usa `date.today()`. `app/escala/views.py:122` · `app/config/settings/base.py:94` · `app/core/datas_cravadas.py:39` · `app/core/datas_cravadas.py:125` · `app/escala/models.py:604` · `app/escala/models.py:230` · `app/escala/models.py:844` · `app/ponto/juiz_batida.py:170`

## 5 e 8. Juiz, outros leitores e escopo

Há uma tabela do piso e um gerador de violações. A guarda chama `intervalo_cadastrado(self, data)` na linha 633. Com data explícita, o juiz lê a duração quando o modo é livre e usa `pausas_do_dia(data)` quando é fixo. O quadro só projeta o resultado. `_intervalo_do_template` é a leitura histórica extraída no mesmo módulo e registrada pela c29 em `COMPOSICAO_REGISTRADA`. Ela mantém uma **segunda resposta para os minutos**, com outro contrato. Para um HPD fixo de 15 min e escalar de 60, o caminho datado novo devolve 15 e o histórico devolve 60. Há um só juiz **do piso**. `app/escala/models.py:6` · `app/escala/models.py:577` · `app/escala/models.py:633` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:159` · `app/core/tests/test_medida_turno_do_par.py:145` · `app/relatorios/pendencias.py:135`

Fora do cadastro, chamadas públicas sem `dia` conservam o par histórico. Um chamador que fornecer `dia` recebe a pausa efetiva daquele dia e, em modo fixo, pode receber erro de leitura antes absorvido pelo caminho histórico. Na produção da cópia, a guarda é a chamada pública com data explícita. O DNA livre chama o auxiliar histórico com `celula.data`, preservando O62. `escala.utils.intervalo_declarado_do_dia` ainda mede por conta própria o intervalo já descontado do previsto, a partir do primeiro par de marcos. Esse leitor vem da base. `app/ponto/juiz_batida.py:143` · `app/ponto/juiz_batida.py:151` · `app/ponto/juiz_batida.py:170` · `app/ponto/juiz_batida.py:419` · `app/escala/utils.py:2358` · `x_diff_base_c30.patch:1`

O patch entrega guarda, quadro, testes e registros de censo. Pautas, reacendimento, fecho local, fábrica e motores estão fora do diff. A primeira linha no cadastro do contrato da ABRANGÊNCIA está [nao verificado]. `x_diff_base_c30.patch:1` · `x_aval_1615.txt:1` [nao verificado]

## 6. Folha e competência exportada

Com os mesmos dados, a leitura do diff indica **zero mudança direta**. Motor e calculador seguem pelo leitor sem data. O motor usa os instantes das pausas da ata, e o C2 continua subtraindo os mesmos minutos históricos no DNA livre. O TXT recebe mês e ano do POST, recalcula em leitura, monta as rubricas e registra a exportação pela mesma porta. Uma edição que passe pela guarda e altere o cadastro pode mudar insumos pela regeneração e invalidação mensal já existentes. Delta de rubrica, competência ou TXT em produção está [nao verificado]. `app/ponto/motor_calculo_v2.py:762` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/calculador/alimentacao.py:579` · `app/ponto/juiz_batida.py:419` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/views.py:113` · `app/folha/views.py:182` · `app/folha/views.py:237` · `app/folha/views.py:266` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:325`

## 7. Mutantes e relógio dos testes [nao verificado]

- **Sobrevive por inspeção** restringir a dispensa de 60 ao padrão e a HPDs de segunda a sexta. O HPD indenizável testado é de segunda. Sábado e domingo são exigidos com a flag desligada. Também sobrevive trocar o início inclusivo por `data_inicio < hoje`, pois os vínculos exigidos pelo GET começam antes de `HOJE`. Execução desses dois mutantes no Django [nao verificado]. `app/escala/models.py:585` · `app/escala/tests/test_hpd_art71.py:71` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:94` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:153` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179`
- **O teste do quadro passa pela view real.** Usa cliente Django e fixa `localdate()` com um retorno constante. Isso controla a vigência, mas deixa uma segunda leitura passar. `bulk_create` semeia o legado. Os testes que distinguem o dia da guarda e a consulta histórica congelam o relógio. O teste do leitor sem data usa `wraps` sobre o método real. A reprodução Django local está [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:149` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:161` · `app/escala/tests/test_hpd_art71.py:127` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:181` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:253`

## 12/12 16:00 · sessao 19b742216cdb · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: certificar no Code e revisar com opus | onde: app/ponto/services/cartorio.py:1275

Retirei `Batida` da assinatura, sem valor padrão, e das nove chamadas que ainda o passavam. A comparação por AST confirmou que as asserções ficaram intactas. O censo anterior à edição registrou 14 sítios de chamada, com resolução de apelidos de importação e acessos por chave em dicionários. `app/ponto/services/cartorio.py:1275` [app/r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:3)

A sonda em memória falhou na base e com o mutante que restaura apenas `Batida=None` na assinatura. Com a assinatura corrigida, restaurar `Batida=None` isoladamente em qualquer das nove chamadas produziu `TypeError` por argumento inesperado. A suite ficou sem execução e a certificação segue [nao verificado]. `app/r.md:26`

Chamadores:

- `app/ponto/services/cartorio.py:1116`, `app/ponto/services/cartorio.py:1151`, `app/ponto/services/cartorio.py:1208`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:182`
- `app/chamados/tests/test_o66_classe_c_memoria.py:170`
- `app/ponto/tests/test_ausencia_ata_dispensa.py:157`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:135`
- `app/ponto/tests/test_dia_da_batida_resto35a8.py:217`, `app/ponto/tests/test_dia_da_batida_resto35a8.py:446`, `app/ponto/tests/test_dia_da_batida_resto35a8.py:478`, `app/ponto/tests/test_dia_da_batida_resto35a8.py:512`, `app/ponto/tests/test_dia_da_batida_resto35a8.py:726`, `app/ponto/tests/test_dia_da_batida_resto35a8.py:842`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py:193`

```text
Remove o parâmetro Batida de _julgar_colab_corpo e dos chamadores

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA origem=app/ponto/services/cartorio.py:1275, testemunha=app/r.md:5, RED=app/r.md:30, quem-mais-le=app/ponto/services/cartorio.py:1116, juizes novos=0
```

_2459 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
