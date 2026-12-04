# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 17:31** · publicado em **04/12/2026 17:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 17:31 · sessao e56d1de10f9f · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: vincular a tomada à rodada e à árvore e remover o import sem uso | onde: bin/placar_grade.py:328  
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO, aval da obra e projeção reconstruível (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`, `app/docs/PLANO-PADROES.md:57`).

### Bloqueios

1. **A tomada única aceita dados de outra rodada ou árvore.** Na etapa real de raspagem com I/O em memória, mantive o Placar privado da rodada das 11h com medição `7` e troquei só o JSON. A tomada das 10h da mesma árvore publicou `007` e o recibo antigo com rc 0. A tomada de outra árvore publicou `19` e o commit alheio, junto da Grade atual, também com rc 0. O leitor confere chaves, prefixo e tipo, sem vínculo com a rodada ou com a fonte conferida. Também aceitou `sem_obra` duplicado no JSON e publicou o último valor. O temporário novo reduz a possibilidade de mistura na rota normal. Ocorrência em produção [nao verificado]. (`bin/placar_grade.py:328`, `bin/placar_grade.py:580`, `bin/placar_grade.py:638`, `bin/placar_grade.py:659`, `bin/relato.sh:28`, `bin/relato.sh:128`, `bin/relato.sh:217`, `bin/relato.sh:222`)
2. **F401 visível no Inventário herdado da c9.** `AUSENCIA` é importado nos dois ramos e fica sem uso no módulo. Esse arquivo está no `app/` que `test_ruff_zero` varre. Nos dois `.py` do delta c10, a leitura não encontrou import ou variável sem uso. A configuração seleciona `F`, `E9` e `B`, com `E501` fora da seleção. O diagnóstico efetivamente emitido na `inteira_c9` e o resultado da inteira c10 ficam [nao verificado]. (`app/folha/tests/_inventario_c3_mutantes.py:15`, `app/folha/tests/_inventario_c3_mutantes.py:17`, `app/core/tests/test_contract_esmeril.py:11`, `app/core/tests/test_contract_esmeril.py:19`, `app/ruff.toml:5`, `bin/placar_grade.py:13`, `bin/tests/test_grade_publicada.py:3`, `bin/tests/test_grade_publicada.py:342`)

### Cura na origem e contraexemplos

- **Medição.** A chamada a `sem_obra()` fica no produtor privado. O público lê o JSON e usa o mesmo formatador. Reproduzi `null` saindo como `nao medido`, com a chamada pública ao medidor armada para falhar. O `999` injetado no Markdown privado perdeu efeito. Grade e Placar usam a mesma porta de selagem e a mesma conferência CommonMark. (`bin/placar_grade.py:150`, `bin/placar_grade.py:410`, `bin/placar_grade.py:557`, `bin/placar_grade.py:599`, `bin/placar_grade.py:661`, `bin/tests/test_grade_publicada.py:329`)
- **Quebras.** `A\r\n\u2028B` virou `A  B` na porta comum. Em campo de obra, o validador recusou o CRLF. Na comparação da ESPINHA-E, U+2028 interno à célula passou com delimitadores LF. A injeção de delimitadores CRLF diretamente após a raspagem acusou divergência. (`bin/placar_grade.py:50`, `bin/placar_grade.py:85`, `bin/placar_grade.py:150`, `bin/relato.sh:154`, `bin/raspar_publico.py:28`)
- **CommonMark.** A c10 recusou marcador dentro da âncora HTML, a definição bruta `[nome]: url` e `<!-- [cpf] -->`, tanto em bloco quanto em linha. Com a montagem intacta, a referência e o comentário fornecidos como dados saíram como texto literal na Grade e no Placar, com rc 0. O teste de parser ausente passou e confirmou a saída antes do temporário. (`bin/placar_grade.py:520`, `bin/placar_grade.py:537`, `bin/placar_grade.py:550`, `bin/tests/test_grade_publicada.py:357`, `bin/tests/test_grade_publicada.py:383`, `bin/relato.sh:24`)

### RED-CERTO em memória

Os três testes c10 contra os blobs c9 deram **34 falhas de asserção e zero erros**. Cada mutante principal derrubou só o teste da sua regra. As três variantes abaixo sobreviveram aos 20 testes de publicação. (`bin/tests/test_grade_publicada.py:329`, `bin/tests/test_grade_publicada.py:341`, `bin/tests/test_grade_publicada.py:357`)

| RED | Mutante morto | Variante sobrevivente |
|---|---|---|
| `bin/tests/test_grade_publicada.py:329` | Relê a medição do Markdown com `splitlines()`. **9 falhas**. | Mede de novo só quando a tomada traz `null`. `bin/placar_grade.py:585` |
| `bin/tests/test_grade_publicada.py:341` | Retira a troca das quebras. **19 falhas**. | Colapsa quebras consecutivas e devolve `A B` para `A\r\n\u2028B`. `bin/placar_grade.py:51` |
| `bin/tests/test_grade_publicada.py:357` | Ignora o contexto HTML ao contar nós literais. **6 falhas**. | Ignora o contexto iniciado em bloco HTML. Aceitou o marcador entre `<div>` e `</div>` com linhas em branco. A c10 intacta recusou. `bin/placar_grade.py:530` |

### Padrão e escopo

- **Projeção reconstruível, sim.** A Grade é reconstruída do JSON e conferida byte a byte. O Inventário usa o mesmo `ler`. O Placar público usa a Grade e a tomada estruturada, com a lacuna de vínculo descrita acima. Entre as cópias c9 e c10, o JSON e os registros lidos coincidiram, com **469 obras, 0 recusas, 487 + 67 complementos e 141 obsoletas**. Passaram **37 testes do selo, 20 de publicação, 3 do Inventário e `bash -n`**. O corpo do commit e a ancestralidade ficam [nao verificado]. (`app/docs/PLANO-PADROES.md:57`, `bin/placar_grade.py:231`, `bin/placar_grade.py:469`, `bin/placar_grade.py:478`, `bin/placar_grade.py:585`, `bin/gerar_inventario.py:61`, `bin/gerar_inventario.py:325`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:399`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:1`)
- **Delta c9→c10 fora da lista fechada e da pétrea.** Os três pares de blobs conferiram com o anexo. Executei o `JUIZ-FECHADA` sobre os textos da base e da cópia, com zero incidências, zero correspondências nas tags protegidas e zero `try/except` novos. Na comparação integral com a cópia `0a1b59ab1`, o selo do Placar entra na lista fechada porque a versão-base cita `raspar_publico.py`. (`bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:282`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:332`, `bin/placar_grade.py:313`, `bin/tests/test_placar_grade.sh:8`, `../0a1b59ab11ec2985d9cc5f304ce86474fd818f1f/bin/tests/test_placar_grade.sh:22`)

## 04/12 17:24 · sessao 236534323eb3 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c10 está na cópia de trabalho, sem commit. Entreguei o [relatório](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e a [mensagem de commit com LEI-AKITA](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c10.txt:3). O delta tem cinco arquivos e zero caminhos protegidos. [Escopo conferido](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:24) [nao verificado]

O Placar público usa a medição gravada no JSON da tomada privada. A selagem compartilhada troca os separadores de linha por espaços, e a conferência CommonMark retorna rc 1 para marcadores dentro de HTML ou links. Na Grade pública, `<qual>` e `<obra em voo>` passam a aparecer como texto literal. [Cura na cópia](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:6)

Os três REDs deram **34 falhas de asserção e zero erros** na c9. Todos passaram na c10. Cada mutante isolado derrubou apenas o teste da própria regra. [Evidência dos REDs](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:12) [nao verificado]

- Rebuscar a medição com `splitlines()` no Markdown privado fez **9 casos** publicarem 999 em vez de 7. [Teste do quadro](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:329) [nao verificado]
- Retirar a troca de separadores por espaços causou **19 falhas** na selagem. [Teste dos separadores](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:341) [nao verificado]
- Retirar a condição de estar fora de HTML fez **6 casos** aceitarem o marcador com rc 0 após desfazer o escape da célula. [Teste de HTML inline](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:357) [nao verificado]

Passaram **37 testes do selo do Placar, 20 de publicação e 3 do Inventário**. A fonte devolveu **469 obras e zero recusas**. Grade privada, Placar privado e as cinco saídas do Inventário bateram byte a byte com a c9, com as entradas da rodada fixadas. [Regressão na cópia](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:22) [nao verificado]

Suíte inteira, aceite do Code, verificação do Opus e execução em produção [nao verificado]. [nao verificado]

## 04/12 17:23 · sessao 0706be2fcbd0 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 1 | proximo: selar a ponta final da janela, conferir a mensagem do commit e rodar a suíte antes do Opus final | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:777
leis lidas:
LEI-AKITA 1/2/4/5, L-123, MÃO ÚNICA, DINHEIRO 2, QUATRO-0412-1310 item 2 e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11–23,57–65,155–164` `app/docs/LEIS.md:144` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36` `app/docs/PROMPTS.md:3494` `.claude/skills/cura-e-selos/SKILL.md:38–48`

1. **O RED mata o mutante do ver_c8 pelo motivo certo.** Na c9 original, os 16 testes da porta passaram. Troquei em memória só o corpo de `data_local` pela conversão para UTC, preservando a chamada ao juiz. O módulo teve **1 falha e 0 erros**. A falha foi em `assertIn('-> bang:plantio_toca_competencia_guardada:09/2026', saida)`. Com corte 21, a janela mudou de **20–23/09** para **21–24/09**, perdeu o único dia guardado e o apply saiu como `segue_sem_porta`. `app/chamados/tests/e4_catracas.py:4–9` `app/ponto/turnos.py:45–48` `app/ponto/signals.py:108–117` `app/chamados/tests/test_e4_backfill_porta_c3.py:722–780`

2. **Achado 1 — falso bloqueio na ponta final.** Com corte 21, apply em **08/2026** e batida em **19/08 às 22h30 −03**, a c9 usou **17–20/08** e deixou o apply seguir. Um mutante que acrescenta um dia só ao limite final quando o dia em UTC difere do civil incluiu **21/08**, primeira data de setembro pelo corte, e recusou com `bang:plantio_toca_competencia_guardada:09/2026`. Esse mutante passou nos **16 testes da porta** e nas **quatro verificações da catraca do turno** que rodei. Reproduzi o mesmo falso bloqueio com **corte 15 e batida em 13/08 às 22h30 −03**. `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,181–196` `app/ponto/janelas.py:10–33` `app/core/tests/test_medida_turno_do_par.py:514–527,552–575`

   **Fuso e horário de verão.** Esse caminho usa o fuso do projeto (`America/Sao_Paulo`) para o dia civil e o cadastro da empresa para o corte. O teste usa offset fixo e deixou sobreviver um mutante que fixa `−03` em `data_local`. Na sonda histórica com guarda simulada em **03/2018**, corte 17 e batida em **16/02/2018 às 00h30 −02**, o original incluiu **17/02** e recusou. O mutante leu **15/02 às 23h30 −03**, encerrou a janela em **16/02** e deixou passar. `app/config/settings/base.py:93–96` `app/ponto/turnos.py:45–48` `app/ponto/janelas.py:36–63` `app/chamados/tests/test_e4_backfill_porta_c3.py:745–752`

3. **Asserções e catraca.** A comparação das cópias mostrou que, ao retirar o método novo em memória, a fonte do teste volta byte a byte à c8. O contador real mediu **52 → 56**, com quatro asserções novas. O delta passou a cadastrar esse módulo na catraca de igualdade. Confirmei que **56** passa, **52** e **57** falham, e C4v7 continua em **66**. `app/chamados/tests/test_e4_backfill_porta_c3.py:719–783` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–37,51–52,79–83`

4. **LEI-AKITA.** A linha literal do commit, o valor declarado em `padrao=` e sua correspondência com o delta ficam [nao verificado]. A cópia disponibilizada traz os arquivos, e o anexo traz o diff. O delta realiza **Architecture Conformance Test**: sela por comportamento a leitura do dia civil e da janela já compartilhados, e registra a contagem de asserções. `CLAUDE.md:57–65` `app/docs/GLOSSARIO.md:14–15` `app/chamados/management/commands/backfill_fio_morto_e4b.py:181–196` `app/chamados/tests/test_e4_backfill_porta_c3.py:775–780` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`

No recorte suplementar, a primeira execução do E3 encontrou `ImportError` no dublê de Django. Repeti com o módulo real da trava e uma conexão dublê fora de `atomic`, e os **9 testes do E3 C8c passaram**. Suíte Django integral, integração ORM e estado em produção [nao verificado]. O **Opus final é obrigatório após a suíte verde**. `app/chamados/tests/test_e3_c8c_sem_banco.py:123–162` `app/chamados/services/trava_do_colaborador.py:9,49–55` `CLAUDE.md:155–164` `.claude/skills/cura-e-selos/SKILL.md:44–48`

## 04/12 17:16 · sessao ac6b5ab5ab56 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

**C9 verde no recorte do construtor.** Na c8, o apply de outubro com corte 21 recusou nominalmente a competência guardada `09/2026` e manteve o destino fechado. O teste usa o instante de 22/09 às 22h30 −03, equivalente a 23/09 às 01h30 UTC. [Caso de teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:722) [nao verificado]

**RED-CERTO.** O mutante trocou apenas o fuso dentro de `data_local` para UTC, em memória, preservando a chamada. A janela passou de 20–23/09 para 21–24/09. O destino reabriu e o teste falhou pela ausência da recusa nominal, com **1 falha e 0 erros**. [Evidência e reprodução](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:8) [nao verificado]

**Recorte e catracas.** Passaram **214 testes em memória**, ante 213 na c8. O módulo da porta passou de **15 para 16 testes**, e o registro de asserts passou de **52 para 56**. A catraca rejeitou tanto 52 quanto 57. C4v7 mediu 66 e a catraca do turno conferiu 9 pareadores e 80 derivações de dia. [Resultados](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:33) [nao verificado]

A mensagem de commit está em [msg_c9.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c9.txt:1). Suíte Django integral, integração ORM e produção [nao verificado]. [nao verificado]

## 04/12 17:14 · sessao 1458d7d00bd2 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar a janela de titularidade e as brechas do selo, repetir os REDs e rodar a suíte inteira antes do opus final | onde: app/core/esteira_vigia.py:1078
leis lidas:
LEI-AKITA 1, 5, 8, 9 e 10, SELO DE CONDUTA, PADRAO-NA-CURA, MÃO ÚNICA, L-123, L-126, PARADA 5 e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11,22,29,31,33,57,60,155,162`, `app/docs/LEIS.md:144,147`, `.claude/skills/paradas-e-avais/SKILL.md:29`, `.claude/skills/cura-e-selos/SKILL.md:38,44`.

### 0. Bloqueios da c21

1. **Vigia — a reciclagem do PID foi curada na origem. A titularidade ainda pode mudar antes do sinal.** O envio agora usa o `pidfd` do membro. O teste de reciclagem troca a instância depois da leitura do FD 9, tanto no TERM quanto no KILL, e confirma que o substituto fica sem sinal. Se a recoleta encontra B, novo titular da mesma fatia, B recebe TERM e tem os seus próprios 20 segundos antes de KILL. O envio é individual por `pidfd`, sem difusão ao PGID. O FD 8 também recupera a origem de um herdeiro que o vigia ainda não viu. Nos moldes antigos, um herdeiro sem FD 8, sem líder e jamais sinalizado ainda pode ficar sem prova de origem. `app/core/esteira_vigia.py:1011,1059,1068,1074,1077,1088`, `app/core/tests/test_vigia_encerramento.py:157,209,231`, `bin/molde_fatia/esteira.sh:8`, `bin/molde_autocura/esteira.sh:7`.

2. **Selo — os cinco exemplos da c21 foram fechados na origem, mas o contrato ainda aceita lançamentos fora da porta.** O censo em memória acusou `env node`, shell com `-s` e importação estrela de `Timer`. A porta também rejeitou `preexec_fn` e o `finally` externo vazio. Os contraexemplos abaixo passaram pelo censo ou pela conferência da porta da c22. `app/core/tests/test_selo_smoke_processo.py:476,493,501,1000,1042,1051,1097,1637,1655,1671,1895,1914`.

**Pior caso concreto do vigia.** A recebe TERM. Aos 20 s, o FD 9 de A ainda comprova o `flock`. Após essa leitura, A libera a trava, B a adquire e A, ainda vivo, muda de PGID. Na sonda em memória, o vigia entregou KILL a A pelo mesmo `pidfd`, quando A já estava em outro grupo e B segurava a trava. Repetida na primeira rodada, a troca deixou um TERM indevido em A. O pior alvo é a própria instância de A já fora da fatia. B, como instância distinta, fica fora do alcance daquele `pidfd`. O código não impõe limite à duração entre a prova e a entrega. Ocorrência em produção [nao verificado]. `app/core/esteira_vigia.py:1028,1033,1077,1078`, `app/core/tests/test_vigia_encerramento.py:62,67,79,209`.

### 1. Contraexemplos do selo

O censo retornou **zero acusações** com estas duas linhas em `tests/test_smoke_exemplo.py`. A resolução de chamadas não acompanha `__import__` e, por isso, não identifica as origens de `run` e `Timer`. A sonda analisou o AST. A execução dessas duas linhas [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:220,229,238,1077,1113`.

```python
__import__('subprocess').run(['node', '--version'])
__import__('threading').Timer(1, lambda: None).start()
```

Também obtive zero acusações com `subprocess.run(['/bin/sh', 'smoke.sh'])` e um `smoke.sh` contendo `node --version`. O shell com nome de script é aceito, e o censo exclui o `.sh`. Na própria porta, inserir `Timer.run = lambda self: None` antes de `expirou = Event()` também passou. A origem de `Timer` é conferida e o prefixo admite essa alteração de método. Em execução local com a mesma substituição em memória, um filho de 120 ms retornou com código 0 sob um prazo de 20 ms. `app/core/tests/test_selo_smoke_processo.py:493,497,925,938,1024,1051,1230,1238`, `app/core/tests/smoke_processo.py:17,25,32,37,44`.

### 2. Prazo até a saída do `Popen`

**Da partida bem-sucedida do alarme até a saída do contexto, sim.** O `finally` externo cancela e junta o Timer depois do `__exit__`. O teste com `UnicodeEncodeError` cobre a espera implícita nessa ordem. Se `start()` falha, o caminho existente sinaliza o grupo, recolhe o filho e relança a exceção, com testemunha para a falha injetada. `app/core/tests/smoke_processo.py:19,26,32,33,37,38`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:38,59,64`.

**Desde a entrada da porta, há uma janela sem prazo.** A construção e a entrada do `Popen` precedem `start()`. Uma sonda com um `__fspath__` que levou 120 ms durante a construção retornou com código 0 sob um prazo de 80 ms. A vedação de `preexec_fn` fecha a via identificada na c21 e preserva essa ordem de partida. `app/core/tests/smoke_processo.py:25,27,32,44`, `app/core/tests/test_selo_smoke_processo.py:1042`.

### 3. Log e cobertura dos mutantes

**O raspado confirma controle verde e 93/93 mortes por asserção.** O controle com Node `v20.19.2` termina com `Ran 86 tests` e `OK`. Cruzei os 93 cabeçalhos com o catálogo, na mesma ordem. Cada bloco traz `AssertionError` e termina em `FAILED (failures=N)`, inclusive `MUT_SEM_ERRORTEXT` e `MUT_LE_FETCH_APOS_FIM`. Nenhum bloco traz `errors=`. Pelo código da CLI, isso equivale a `rc=1`. Os retornos individuais, a imagem e a rede desligada [nao verificado]. `mut_c22/mut.log:1,2`, `app/core/tests/smoke_feriado_chromium_mutantes.py:503,741,742,743,833,847,856`.

| Entradas do catálogo | Regras e efeitos exercitados |
|---|---|
| 69 mutantes do selo e 1 de integração | Origens, reexportações, universo e catraca do censo, resolução de argv e shell, contrato do grupo, vínculos do `Popen` e do alarme, partida, espera e limpeza. A integração injeta um lançamento direto e exige uma acusação do censo. `app/core/tests/smoke_feriado_chromium_mutantes.py:504–741`. |
| 7 mutantes de execução | `errorText`, Fetch tardio, neto com pipe aberto, validação do limite, recolhimento em falha de partida, `join` sem partida e cancelamento antes da saída do contexto. `app/core/tests/smoke_feriado_chromium_mutantes.py:742–756`. |
| 16 mutantes do vigia | Guarda e releitura da trava, recoleta, provas de origem e identidade, `pidfd` e reciclagem, escalonamento, FD 9, dispositivo/inode e tipo/modo do `flock`. `app/core/tests/smoke_feriado_chromium_mutantes.py:757–839`. |

- **Regra sem mutante no selo.** Retirei isoladamente a exigência de `Event.set()` antes do KILL. A porta passou a aceitar o callback sem `set()`, e os 61 testes unitários do selo rodados nessa sonda ficaram verdes. A omissão também deixa `expirou.is_set()` falso na hora de reportar o prazo. `app/core/tests/test_selo_smoke_processo.py:804,818,947`, `app/core/tests/smoke_processo.py:20,44`, `app/core/tests/smoke_feriado_chromium_mutantes.py:590,616,631,634`.
- **Regra sem mutante específico no vigia.** O catálogo não retira isoladamente a guarda contra repetir KILL na mesma identidade. Ao retirá-la em memória, o teste do limite falhou no caso `libera_em=41`. Além disso, `MUT_VIGIA_REINTRODUZ_SIGKILL` introduz `killpg` e, junto, uma atribuição de `SIGKILL`. O RED aponta a atribuição. A troca isolada de `pidfd_send_signal` por `killpg` deixou o censo do arquivo com zero acusações. `app/core/esteira_vigia.py:1074,1075,1078`, `app/core/tests/test_vigia_encerramento.py:133,154`, `app/core/tests/smoke_feriado_chromium_mutantes.py:461,773,776,790`.
- **Redundância confirmada.** `MUT_SELO_TESTE_NAO_ACUSA_NAO_RESOLVIDO` retira `None` antes da agregação. `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` retira `None` na decisão final. Na união das duas seleções, ambos causaram as mesmas cinco falhas de asserção, sem erro. Em produção o censo já separa `None` da acusação. `app/core/tests/test_selo_smoke_processo.py:1057,1173,1188`, `app/core/tests/smoke_feriado_chromium_mutantes.py:125,521,571`.

### 4. Produto e leitores

- **Delta c22.** `app/core/esteira_vigia.py` é a única mudança em `app/` fora de testes. `acoes` emite `relancar_preso`, e `passada` chama `matar_esteira` seguido de `relancar`. Esse ramo ignora ambos os retornos e registra que relançou. `relancar` espera a trava antes de lançar e também serve ao ramo de relance comum, que consome seu retorno. A entrada é o serviço systemd → `bin/vigia_esteira.sh` → `main` → `passada`. Os dois moldes agora fornecem o FD 8 que o vigia lê. `app/core/esteira_vigia.py:437,944,967,1017,1634,1660,1724`, `bin/hasner-esteira.service:15`, `bin/vigia_esteira.sh:9,11`, `bin/molde_fatia/gerar.py:29`, `bin/molde_fatia/esteira.sh:8`, `bin/molde_autocura/esteira.sh:7`, `app/core/esteira_vigia.py:1544`.
- **Diff integral contra `995bbfbbe`.** `matar_esteira` muda de sinalização por grupo para encerramento individual com prova e escalonamento. `processo_grupo.py` entra com o `killpg` usado pela porta dos smokes e lido pelo selo por AST. O vigia da c22 chama `pidfd_send_signal` diretamente. `_rodar_testes` e `_pauta` recompõem os mesmos argumentos. `_rodar_testes` também é chamado pelo integrador para suíte parcial, isolamento e quarentena. `app/core/esteira_vigia.py:749,760,939,1046,1078`, `app/core/processo_grupo.py:7`, `app/core/tests/smoke_processo.py:7,23`, `app/core/tests/test_selo_smoke_processo.py:761`, `app/core/integrador_lote.py:374,405,795`.
- Os outros dois arquivos de produto do diff integral são `integrador_lote.py`, que centraliza as opções das chamadas diretas e torna `/bin/sh -c` explícito nos caminhos de deploy, e `competencia_trancada.py`, que recompõe no `Popen` o mesmo argv com schema, competência, empresa e autor opcional. As entradas do integrador são `rodar` e `commitar_smoke` via `bin/integrador.sh`. O chamador de `disparar_no_ato` é `trancar_periodo`. Efeito operacional em produção [nao verificado]. `app/core/integrador_lote.py:244,273,306,643,712,761,830,847,867`, `bin/integrador.sh:12,52`, `app/chamados/services/competencia_trancada.py:305,319,326`, `app/ponto/services/fechamento.py:1552`.

### 5. LEI-AKITA e fecho

O corpo do commit `7186c9e6b6daeccbd144810d42d5e06b2393498a`, linha 3, declara `padrao=Architecture Conformance Test`. O diff realiza o padrão do glossário pelo censo de AST e pela conferência da estrutura da porta, com REDs para desvios. A validação estrutural ainda aprova formas que violam o prazo e o caminho de lançamento, como demonstrado no item 1. `CLAUDE.md:57,64`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:1015,1306,2159`.

O recorte local passou com **79 testes**, **3.685 fontes**, **zero acusações** e **30 comandos indeterminados de produção**, no teto de 30. `bin/mao_unica.py` classificou o diff integral como **MÃO ÚNICA** pelo caminho `app/ponto/tests/feriado_um_juiz_mutantes.py`. Suíte inteira e opus final [nao verificado]. A suíte inteira cria arquivos temporários e ficou fora da execução somente leitura. O opus final é obrigatório depois da inteira verde. `app/core/tests/test_selo_smoke_processo.py:2159,2168`, `app/core/tests/test_vigia_encerramento.py:26`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:24,38,64,74`, `app/ponto/tests/feriado_um_juiz_mutantes.py:561`, `bin/mao_unica.py:23,205,220`, `bin/suite.sh:803`, `CLAUDE.md:162`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 17:06 · sessao e6481a8cfd79 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 1 | proximo: selar a virada local/UTC antes da suíte inteira | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:718
leis lidas: LEI-AKITA 1/2/5 e MÃO ÚNICA (`CLAUDE.md:11–23`, `CLAUDE.md:155–164`), DINHEIRO 2 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36`) e QUATRO-0412-1310 item 2 (`app/docs/PROMPTS.md:3494`).

1. **Cura na origem.** A prévia usa o instante que o materializador calcula para `hora` ou `data_hora`. Ela chega a `turnos.data_local` por `_dias_batida` e entrega o dia civil à mesma `janela_recompute_batida` que o receiver do núcleo chama. O backfill só enumera os dias entre os limites devolvidos. Medi **80** na c8 e **81** ao repor somente a derivação da c7 em memória. Passaram as cinco verificações da catraca do anexo e o selo E3. O registro continua em 80 e a catraca exige igualdade nos dois sentidos. `app/chamados/management/commands/backfill_fio_morto_e4b.py:181–196` `app/ponto/signals.py:19–28` `app/ponto/signals.py:108–117` `app/core/tests/test_medida_turno_do_par.py:111` `app/core/tests/test_medida_turno_do_par.py:509–575` `app/chamados/tests/test_e3_c8c_sem_banco.py:151–162`

2. **Mesmo valor fora do apply.** Para o `timestamp` com fuso de uma `Batida` persistida, a antiga `timezone.localdate(ts)` equivale a `timezone.localtime(ts).date()`, que é o corpo de `data_local`. Assim, o cartório recebe os mesmos `(D−1, D)` no save e no delete. O núcleo já usava `data_local` e recompõe de `D−2` a `D+1`. O par-relâmpago recebe os mesmos dias na checagem da restauração e na reabertura. `app/ponto/models.py:25–26` `app/ponto/turnos.py:45–48` `app/ponto/signals.py:19–28` `app/ponto/signals.py:108–117` `app/ponto/signals.py:136–145` `app/ponto/services/par_relampago_na_lista.py:334–338` `app/ponto/services/par_relampago_na_lista.py:486–502`

3. **Recusa integral do dia atingido.** Se o alvo é `09/2026` e há empresa guardada no escopo, o comando inteiro é recusado antes do censo. Se o alvo é outra competência, a prévia consulta a guarda para cada dia de recomposição pelo corte da empresa. Com corte 21, a batida de 21/09 pertence a outubro, mas a janela de 19 a 22/09 alcança setembro. A recusa vem antes de reabrir, registrar decisão ou plantar, e o comando desfaz o savepoint do dia. Outros dias elegíveis podem persistir, e o arquivo de reversão pode já ter sido gravado. `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–177` `app/chamados/management/commands/backfill_fio_morto_e4b.py:199–232` `app/chamados/management/commands/backfill_fio_morto_e4b.py:386–396` `app/chamados/management/commands/backfill_fio_morto_e4b.py:464–485` `app/chamados/management/commands/backfill_fio_morto_e4b.py:528–535` `app/ponto/janelas.py:24–33` `app/chamados/tests/test_e4_backfill_porta_c3.py:708–716`

4. **Asserção substantiva.** O contador original deu **66** na c8 e **65** sem o teste restaurado. O teste exige a recusa nominal da guarda e confirma que o destino não reabre. Ao retirar a guarda de entrada em memória, ele falhou com `RuntimeError not raised`. Isso cobre o contrato descrito para o `main` no anexo, com a condição atualizada pelo aval. A comparação direta com o arquivo do `main` fica [nao verificado]. Em `test_e4_backfill_porta_c3.py`, o delta acrescenta o espião do juiz e preserva as expectativas dos casos existentes. `app/chamados/tests/test_e4b_c4v7_memoria.py:136–139` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–36` `app/docs/PROMPTS.md:3494` `app/chamados/tests/test_e4_backfill_porta_c3.py:517–527` `app/chamados/tests/test_e4_backfill_porta_c3.py:663–720`

5. **Mutantes isolados em memória.**
   - **Janela reduzida a `[D, D]`** foi pega pelos dois REDs de borda. Tanto `hora` quanto `data_hora` chegaram indevidamente a `registrar_batida`. `app/ponto/signals.py:115–117` `app/chamados/tests/test_e4_backfill_porta_c3.py:663–672` `app/chamados/tests/test_e4_backfill_porta_c3.py:708–716`
   - **UTC no lugar da chamada a `data_local`** foi pego pelo RED do espião, que registrou zero chamadas. **UTC dentro de `data_local`, mantendo a chamada**, passou nos 31 testes do recorte. Em ensaio isolado com corte 21 e batida em **22/09 às 22h30 −03**, a c8 recusou pela janela local de **20 a 23/09**. O mutante deslocou a janela para **21 a 24/09** e a guarda devolveu `None`. Essa é a borda que falta selar. `app/chamados/tests/test_e4_backfill_porta_c3.py:517–527` `app/chamados/tests/test_e4_backfill_porta_c3.py:708–720` `app/ponto/turnos.py:45–48` `app/ponto/signals.py:108–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–178`

Suíte Django integral da c8, efeitos ORM e estado em produção [nao verificado]. [nao verificado]

## 04/12 17:05 · sessao 6c283a7190a2 · OS6-BOTAO-DO-DIA · construtor · origem=Code

**c7 entregue na cópia. Bloqueiam 2 verificações no Django.** A gaveta consulta o C19 vigente para o botão diário. Retirei o mapa que fabricava URLs a partir de ações antigas sem endereço causal. O relatório lista cada asserção invertida, com as linhas antes e depois. Apliquei o aval pelo literal do brief. A entrada correspondente em `PROMPTS.md` está [nao verificado]. [Código](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/folha/portas_retencao.py:393) · [Relatório](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:10) [nao verificado]

- **OS6:** 95 testes executados, 93 aprovados e 2 suspensos. Fio único 24/24, matriz C15 12/12, quatro REDs J.A./SP preservados e E3 com 138 asserts. A Central passou separadamente no V8. [Execução](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:27) [nao verificado]
- **Mutantes:** restaurar o mapa antigo, esvaziar a consulta ao C19, inferir botão por tipo, fio ou motivo, restaurar `portas_dos_turnos` e apagar a oferta diária de férias produziram falhas por asserção. Os 17 itens c6 foram reensaiados, com a variante HTML da guarda ainda pendente no Django. [RED-CERTO](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:39)
- **Commit:** a restrição de escrita em `.git` deixou a mensagem pronta em [msg_c7.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c7.txt:1). [nao verificado]

O motor de templates e a gaveta estão [nao verificado em Django]. O ambiente carece de `django.template` e `django.core`. Comando para o Code, com certificação a cargo do Code e do opus. [Verificações pendentes](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:32)

```sh
cd /home/ronald/wt-codex-os6-botao-do-dia-145818
bash bin/suite.sh --dir "$PWD" --only "folha.tests.test_os6_botao_do_dia_c6.PainelAusenciaTest.test_RED_template_so_renderiza_os_dois_formularios_quando_pode_decidir colaboradores.tests.test_retrato_no_drawer"
```

## 04/12 17:05 · sessao f5ffe408d571 · RESOLVER-F1 · construtor · origem=Code

Implementei `medir_passivo_slot_celula`. O comando percorre todas as perguntas materializadas com célula no schema selecionado, em transação PostgreSQL somente leitura. O TSV inclui os IDs, o veredito do juiz real do S6, a passagem pela guarda de lastro do S143 e o dono do chamado. Os imports de domínio foram conferidos em `0412f05caf`. [Comando](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_passivo_slot_celula.py:18) · [Compatibilidade com a base](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:12)

Na fixture em memória, com duas perguntas, só a linha plantada pela troca S139 mudou. As divergências entre juiz e lavra passaram de **0 para 1**, e as passagens pela guarda S143, de **2 para 1**. [Fixture e resultado](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:24)

- **Mutantes do TSV:** substituir o juiz pelo veredito lavrado ou fixar a guarda S143 em `sim` derrubou a asserção das linhas e do total. [Teste TSV](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_medir_passivo_slot_celula.py:59) [nao verificado]
- **Mutantes de leitura pura:** retirar `READ ONLY` fez o dublê devolver `off`. Inserir um `UPDATE ... WHERE FALSE` antes da transação fez a contagem detectar uma query de escrita. [Teste de leitura pura](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_medir_passivo_slot_celula.py:74) [nao verificado]

A execução Django/PostgreSQL e o DIFF do acervo na sombra seguem **[nao verificado]**. O Python local parou no import de `django.core`. A entrega ficou sem commit, com o relato e a mensagem LEI-AKITA na cópia. [Bloqueio e próximo passo](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:17) · [Mensagem de commit](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c5.txt:7) [nao verificado]

Observação preexistente do anexo 1, fora da c5. O despacho de corrigir, devolver e validar hora pelo Resolver segue sem `pode_agir_chamado`. [Observação](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:28)

## 04/12 17:04 · sessao fc5110cbbe0c · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c22 está aplicada na cópia. O recorte local passou com **79 testes**, **3.685 fontes censadas**, **zero acusações** e **30 comandos indeterminados em produção**, no teto de 30. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:43) [nao verificado]

O vigia usa o mesmo `pidfd` do TERM ao KILL e dá 20 segundos próprios a cada titular novo. O kernel impede que a reciclagem de PID redirecione o sinal. Permanece a janela em que o mesmo processo vivo pode soltar o flock entre a leitura e o sinal. Um herdeiro de molde antigo, sem FD 8 e sem prova anterior de origem, ainda pode deixar a trava ocupada. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:6)

**91 de 93 mutantes morreram por asserção**, incluindo os **20 novos**. Os dois restantes pararam por falta de Node. O controle com Node, a suíte inteira e a certificação pelo Code e pelo opus ficam [nao verificado]. O relatório descreve cada mutante, e a mensagem LEI-AKITA está pronta para o commit pelo Code. [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:39) · [msg_c22.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c22.txt:3) [nao verificado]

## 04/12 17:03 · sessao bb2a0b56c622 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a medição do quadro como dado e recusar marcador dentro de HTML inline | onde: bin/placar_grade.py:552
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `:14`, `:22`, `:29`, `:31`, `:57`, `:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `:144`, `:147`), RED-CERTO e avais (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`, `:3495`), projeção reconstruível (`app/docs/PLANO-PADROES.md:57`).

### (a) Placar público

- **A contagem do quadro pode vir de uma célula.** Na rota de publicação em memória, o balde válido `Teste\u2028casos ESTRUTURA sem obra: 999 (NOMEDEPROVA)` substituiu a medição autêntica de **7** por **999**, com rc 0 e sem diagnóstico. A validação aceita U+2028. A releitura do Placar privado usa `splitlines()` e pega o primeiro trecho com o prefixo do quadro, antes de chegar à medição verdadeira. O marcador ficou literal. A mesma sonda, em memória, preservou o 7 quando a leitura passou a dividir só nas quebras físicas. (`bin/placar_grade.py:48`, `:82`, `:309`, `:552`, `:581`, `:592`; `bin/tests/test_grade_publicada.py:48`)
- **A releitura aceita marcador dentro de HTML inline.** Com `Texto <a href=destino>NOMEDEPROVA</a>` na dependência, a montagem atual publicou texto literal. Retirei apenas o escape dessa célula em memória, mantendo a máscara e a releitura. A etapa devolveu rc 0 e o CommonMark renderizou uma âncora com `[nome]` clicável. A releitura compartilhada conta o nó de texto entre as tags porque ele também está no nível 0. O RED atual de HTML cobre o marcador em atributo e deixa passar esse caso. (`bin/placar_grade.py:147`, `:486`, `:491`, `:501`, `:560`, `:587`; `bin/tests/test_grade_publicada.py:29`, `:288`)
- A montagem pública passa título, recibo, baldes, células das listagens e rodapé por `selar`. Nas sondas com a montagem intacta, referências completas e abreviadas, imagens, autolinks, ênfase, crases e HTML permaneceram literais nos campos exercitados. Grade e Placar usam a mesma conferência de nós. A Grade permite também código inline explícito. (`bin/placar_grade.py:365`, `:495`, `:546`, `:558`, `:571`, `:601`)

### (b) Parser ausente

**Curado para ausência na partida.** Com `/usr/bin/python3 -S`, o Bash retornou **rc 1**, emitiu `relato: markdown-it-py indisponível no python3` em stderr e saiu antes do `mktemp`. A unidade chama `relato.sh` diretamente e as duas etapas resolvem `python3` no mesmo Bash. Na cópia, foi `/usr/bin/python3` com `markdown-it-py` 3.0.0. Se o import falhar só na segunda chamada, o script também sai com rc 1 antes de copiar o par ou fazer commit e push. Nesse ponto, outros arquivos já podem ter sido escritos na árvore local do destino. Instalação, PATH e publicação no host **[nao verificado]**. (`bin/hasner-relato.service:14`, `:15`; `bin/relato.sh:24`, `:28`, `:99`, `:112`, `:162`, `:204`, `:211`, `:222`, `:244`, `:260`; `bin/tests/test_grade_publicada.py:305`)

### REDs, leitores e escopo

- **REDs da c9 reproduzidos em memória.** Os quatro testes novos contra a c8 deram **19 falhas de asserção e zero erros**. Os cinco mutantes isolados deram os efeitos esperados: **5** falhas na selagem antes da montagem da contagem, **7** nós literais perdidos nas listagens, **6** aceitações ao pular a releitura, **1** aceitação ao permitir código inline no Placar e **1** chegada indevida à fronteira do temporário com rc 0. Também reproduzi os mutantes legados de máscara, escapes, selagem, entidades, bytes, resíduos, desempates e propagação do rc. (`bin/tests/test_grade_publicada.py:111`, `:157`, `:206`, `:223`, `:232`, `:239`, `:253`, `:260`, `:274`, `:288`, `:305`)
- **469 obras e 0 recusas**, antes e depois, com a mesma ordem de IDs, os mesmos valores por campo lido e os mesmos indicadores de BO e resolve. A fonte atual tem **487 + 67 complementos e 141 obsoletas**. Grade privada, Placar privado e as cinco saídas do Inventário bateram byte a byte entre as cópias c8 e c9, com relógio, carimbo, recibo e quadro fixados. Os três leem a fonte pelo mesmo `ler`. Passaram **37 testes do selo**, **17 de publicação**, **3 do Inventário** e `bash -n`. (`app/docs/GRADE-MESTRA.md:23`, `:25`; `bin/placar_grade.py:227`, `:459`, `:470`, `:605`; `bin/gerar_inventario.py:61`, `:68`, `:325`, `:409`, `:558`; `bin/tests/test_placar_grade.sh:8`; `bin/tests/test_grade_publicada.py:321`; `bin/tests/test_inventario_gerador.sh:4`)
- **Escopo da volta confirmado nas cópias.** Os três pares de blobs c8→c9 batem com os índices do anexo. Só mudaram `bin/placar_grade.py`, `bin/relato.sh` e `bin/tests/test_grade_publicada.py`. O selo do Placar tem o mesmo hash nos dois lados, o juiz da lista fechada deu zero e a comparação sintática confirmou zero `try/except` novos. Na comparação **integral** desde `0a1b59ab1`, o selo aparece alterado e o juiz o classifica como fechado porque a versão-base cita `raspar_publico.py`. A ancestralidade dos commits **[nao verificado]**. (`bin/placar_grade.py:313`, `:564`; `bin/relato.sh:24`; `bin/tests/test_grade_publicada.py:260`; `bin/tests/test_placar_grade.sh:8`; `../0a1b59ab11ec2985d9cc5f304ce86474fd818f1f/bin/tests/test_placar_grade.sh:22`; `bin/codex_pergunta.sh:282`, `:285`, `:332`)

## 04/12 17:03 · sessao 6f6d01fcf8fd · - · - · origem=Ronald (tmux)

Os 17 testes de publicação passaram na c9. Os quatro testes novos, executados em memória contra a c8, deram 19 falhas de asserção e zero erros. Os cinco mutantes isolados deram 5, 6, 1, 7 e 1 falhas nos motivos esperados. Outros 23 mutantes das regras anteriores deram 38 falhas de asserção e zero erros. `bin/tests/test_grade_publicada.py:111`, `:206`, `:223`, `:260`, `:274`, `:288`, `:305`.

Encontrei uma regressão na medição pública. Um balde válido com `\u2028casos ESTRUTURA sem obra: 91\u2028` faz a c9 publicar **91** com rc 0 e log vazio, embora o Placar privado mostre **7**. A seleção usa `splitlines()`, que interpreta U+2028 dentro da célula como quebra de linha. Mudando apenas para `split('\n')` em memória, ambos exibem **7**. Num caso com marcador adjacente a `(destino)`, o nó continuou literal. `bin/placar_grade.py:48`, `:82`, `:256`, `:552`, `:576`, `:592`, `bin/tests/test_grade_fonte_em_dados.py:64`.

A ausência do parser na partida produz rc 1 e a mensagem prevista antes da criação do temporário. As duas chamadas usam `python3` no mesmo script acionado pela unidade. A disponibilidade no host está [nao verificado]. `bin/relato.sh:24`, `:204`, `:222`, `bin/hasner-relato.service:15`, `bin/tests/test_grade_publicada.py:305`.

## 04/12 17:01 · sessao 4edc6530f329 · - · - · origem=Ronald (tmux)

A montagem atual passou nas sondas de referência completa e abreviada, imagem de referência, `mailto`, ênfase, crase, HTML cercando marcador, comentário, entidade e barra adjacente. Injetei esses casos em balde, ID, dependência, fonte da medição e portão pela rota do Bash com I/O em memória. O Placar saiu com rc 0 e somente filhos CommonMark `text` e `softbreak`. (`bin/placar_grade.py:54`, `bin/placar_grade.py:147`, `bin/placar_grade.py:365`, `bin/placar_grade.py:558`, `bin/placar_grade.py:571`, `bin/tests/test_grade_publicada.py:48`)

Encontrei duas falhas.

1. **A contagem do quadro pode ser substituída por um balde.** Com a obra `EM VOO` e o balde `Teste\u2028casos ESTRUTURA sem obra: 999 (NOMEDEPROVA)`, a rota retorna rc 0 e log vazio. Publica `casos ESTRUTURA sem obra: 999 (\[nome\]) | 1 | 0 | 1 | 0 | 0 | 100.0 |` no lugar do `7` da sonda de controle. U+2029, U+0085, tabulação vertical e form feed também reproduzem. A validação aceita esses caracteres. O `splitlines()` do Placar privado passa a tratá-los como limites de linha e o `next()` lê o falso quadro antes da medição. (`bin/placar_grade.py:48`, `bin/placar_grade.py:82`, `bin/placar_grade.py:551`, `bin/placar_grade.py:581`, `bin/placar_grade.py:592`)
2. **A releitura aceita HTML envolvendo o marcador.** Com `depende_de='Texto <a href=destino>NOMEDEPROVA</a>'`, a montagem atual publica texto literal. Ao retirar somente o escape dessa célula e preservar a máscara, a rota ainda retorna rc 0 e o CommonMark renderiza `<a href=destino>[nome]</a>`. O parser produz `html_inline`, `text` e `html_inline` no nível 0. A conferência conta `[nome]` no nó intermediário. `<em>`, `<code>` e `<span>` também passam nesse núcleo. O caso cobra um RED da releitura, além da proteção já exercida pela montagem. (`bin/placar_grade.py:147`, `bin/placar_grade.py:486`, `bin/placar_grade.py:491`, `bin/placar_grade.py:501`, `bin/placar_grade.py:560`, `bin/placar_grade.py:587`, `bin/tests/test_grade_publicada.py:288`)

A pré-checagem e a conferência resolvem `python3` no mesmo Bash chamado pela unidade, com o mesmo PATH. Com ausência no início, a mensagem e a saída 1 antecedem temporário, lock e cópias. Se o módulo desaparecer depois da pré-checagem, a conferência sai 1 antes da cópia do par e do push. O script já pode ter atualizado outros arquivos locais do destino nesse ponto. (`bin/hasner-relato.service:12`, `bin/relato.sh:24`, `bin/relato.sh:31`, `bin/relato.sh:99`, `bin/relato.sh:162`, `bin/relato.sh:204`, `bin/relato.sh:222`, `bin/relato.sh:241`)

A leitura integral em memória confirmou 469 obras, 0 recusas, 554 complementos, dos quais 67 com coluna fecha BO, e 141 obsoletas. A Grade privada gerada coincide byte a byte com o Markdown da cópia. (`bin/placar_grade.py:67`, `bin/placar_grade.py:227`, `bin/placar_grade.py:390`, `bin/placar_grade.py:459`, `app/docs/GRADE-MESTRA.md:23`)

## 04/12 17:00 · sessao 32850fc2579f · - · - · origem=Ronald (tmux)

**Parser ausente.** Com `/usr/bin/python3 -S`, a c9 saiu com rc 1, stdout vazio e a mensagem explícita em stderr antes do `mktemp`. Removendo a pré-checagem em memória, o mesmo teste chegou ao marco do temporário com rc 0. Com o parser disponível, o marco foi alcançado e a cópia reportou `/usr/bin/python3`, `markdown-it-py` 3.0.0. (`bin/relato.sh:24–28`, `bin/tests/test_grade_publicada.py:305–317`)

**Mesmo executável.** A unidade chama o script diretamente. As duas etapas usam `python3` no mesmo Bash e a conferência antepõe `bin` ao `sys.path`. Uma falha tardia ainda sai com rc 1 antes de copiar Grade e Placar ou fazer commit e push. Algumas etapas anteriores já podem ter alterado a árvore de trabalho pública. Unidade instalada, PATH e dependência em produção [nao verificado]. (`bin/hasner-relato.service:14–15`, `bin/relato.sh:24`, `:99–112`, `:161–172`, `:204–222`, `:244–260`)

**Achado de integridade.** Com balde `ESPINHA-E\u2028casos ESTRUTURA sem obra: 999 (NOMEDEPROVA(destino))`, a publicação em memória retornou rc 0 sem log. O Placar privado tinha medição 7, mas o público publicou 999 na linha avulsa. A validação aceita U+2028, e `splitlines()` seguido de busca pelo primeiro prefixo toma parte da célula como medição. O marcador ficou em um nó de texto CommonMark. (`bin/placar_grade.py:48`, `:82–85`, `:309–320`, `:552–560`, `:592`, `:613`, `bin/tests/test_grade_publicada.py:48–99`)

## 04/12 16:57 · sessao 7adc2a0207ab · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e rodar a suíte para o Opus | onde: bin/placar_grade.py:558  
leis lidas: LEI-AKITA, cláusula pétrea, L-106, L-123, L-126 e RED-CERTO. [app/r.md:2](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:2)

O Placar público agora usa a mesma selagem da Grade. Títulos, células e baldes são mascarados antes do escape e da montagem. A releitura CommonMark devolve rc 1 se um marcador ficar fora de um nó de texto do Placar. Se `markdown-it-py` faltar, o RELATO emite mensagem e sai com rc 1 antes de criar o temporário. `bin/placar_grade.py:147`, `:521`, `:558`, `:571`, `bin/relato.sh:24`, `:222`

**RED-CERTO.** Na c8, os quatro testes novos deram 19 falhas de asserção e zero erros. Na c9, passaram. Os mutantes aplicados em memória também falharam pelas asserções esperadas. [app/r.md:11](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:11) [nao verificado]

- **Selagem depois da montagem.** Aplicar a porta à linha inteira, já montada, derrubou cinco asserções, uma por balde de teste. `bin/tests/test_grade_publicada.py:260`
- **Placar sem releitura por nós.** Pular a conferência só no Placar deixou passar link, imagem com CPF, autolink, ênfase, HTML inline e código inline. Caíram seis asserções de rc. `bin/tests/test_grade_publicada.py:288`
- Usar só a máscara nas listagens derrubou sete asserções. Remover a pré-checagem do import ou aceitar marcador em código inline derrubou uma asserção por mutante. `bin/tests/test_grade_publicada.py:274`, `:288`, `:305`

**Regressão.** Passaram 37 testes do Placar, 17 de publicação e 3 do Inventário. Os REDs da c7/c8 continuaram a falhar com seus mutantes. A fonte devolveu **469 obras e 0 recusas**. O Placar privado, a Grade privada e as cinco saídas do Inventário bateram byte a byte com a c8. Na sonda com 895 nomes sintéticos, seis linhas do Placar público ganharam escapes e passaram na releitura. [app/r.md:21](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:21), [app/r.md:25](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:25) [nao verificado]

O delta teve **zero caminhos da lista fechada**. A varredura integral deu rc 3 pelos diretórios protegidos `app/.git/` e `bin/.git/` já presentes. HEAD segue em `dc288c427` e o índice está vazio. A mensagem de commit com a linha LEI-AKITA está em [app/msg_c9.txt:3](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c9.txt:3). `bin/codex_pergunta.sh:272`, `:285`, `:314`, `:351`

Suíte inteira, certificação de Code e Opus, medição direta no host e publicação em produção [nao verificado]. [nao verificado]

## 04/12 16:55 · sessao 9e7017da22e7 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

**Porta c8 verde no recorte local.** As sete falhas do anexo passaram entre 213 testes em memória. O backfill passou a ler o dia civil e a janela de recomposição usados pelo receiver, e a catraca voltou a **80**. O C4v7 recuperou a asserção de recusa para setembro sob `GUARDA_COMPETENCIA` e voltou aos **66 asserts** do `main`. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:6) [nao verificado]

**Mutantes conferidos em memória**

- Restaurar `localtime(instante).date()` no comando devolveu as seis falhas da catraca e do selo E3. Restaurar `timezone.localdate` só em `_dias_batida` também derrubou o teste novo, que acusou zero chamadas a `data_local`. [RED-CERTO do dia](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:14) [nao verificado]
- Retirar o teste restaurado do C4v7 reproduziu `65 != 66`. Retirar a recusa de entrada do apply derrubou o teste restaurado com `RuntimeError not raised`. [RED-CERTO da guarda](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:16) [nao verificado]

O recorte E3 passou com um dublê de conexão fora de `atomic`. Suíte Django integral, ORM e produção [nao verificado]. A conferência cabe a Code, seguida da revisão opus. A mensagem com a linha LEI-AKITA ficou na cópia, sem commit. [Verificação local](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:19) · [msg_porta_c8.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_porta_c8.txt:17) [nao verificado]

## 04/12 16:50 · sessao 709591782376 · OS6-BOTAO-DO-DIA · construtor · origem=Code

**OS6-BOTAO-DO-DIA c6 — bloqueia 2.** A lavra, a retenção individual e a gaveta passaram a ler o destino eleito pelo C19. A eleição considera o formulário da data e as permissões do usuário. A sonda parte das datas da foto e sinaliza empresas sem retrato. [Relato c6](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:1)

Os quatro casos oficiais sintéticos passaram pela lavra e pela gaveta. A bateria local teve **90 aprovados e 2 suspensos**. Falharam por asserção os mutantes que vetam Validar com fila vazia, retiram todos os formulários de Decidir, usam o ID do chamado como ID da pergunta, descartam a ação legada com data explícita ou liberam sempre o filtro de geofence. [Execução e mutantes](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:22)

Os bloqueios são os contratos históricos do fio único, que ainda exigem botões inferidos pelo motivo ou pelo tipo, e a validação integral. Suíte Django completa, placar das três empresas reais e smoke de tela **[nao verificado]**. [Pendências](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:26) [nao verificado]

A mensagem com a linha `LEI-AKITA` ficou em [msg_c6.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c6.txt:7).

## 04/12 16:46 · sessao 8fe2661ece0b · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a identidade do alvo no vigia e fechar as brechas do selo, repetir os REDs e rodar a suíte inteira antes do opus final | onde: app/core/esteira_vigia.py:1054, app/core/tests/test_selo_smoke_processo.py:1024
leis lidas:

LEI-AKITA 1, 5, 8, 9 e 10, SELO DE CONDUTA, PADRAO-NA-CURA, MÃO ÚNICA, L-123, L-126, PARADA 5 e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11,22,29,31,33,57,60,155`, `app/docs/LEIS.md:144,147`, `.claude/skills/paradas-e-avais/SKILL.md:29`, `.claude/skills/cura-e-selos/SKILL.md:38,44`.

### 0. Bloqueios do ver_c20

**1. Vigia — a recoleta e as conferências entraram na origem, mas o alvo ainda pode mudar.** `matar_esteira` recoleta após TERM e a espera. A coleta exige que o FD 255 do líder aponte para o `esteira.sh` da fatia ou que o membro tenha o mesmo PID, PGID e instante de criação já observados. Antes de cada TERM ou KILL, o vigia relê o `fdinfo/9` e procura `FLOCK ADVISORY WRITE` para o dispositivo e inode da trava. Isso barra o grupo externo da coleta simulada, o mero abridor do arquivo e o ex-titular que já perdeu o `flock` quando a releitura ocorre. `app/core/esteira_vigia.py:996,1003,1019,1027,1032,1054,1060`, `app/core/tests/test_vigia_encerramento.py:99,126`, `bin/molde_fatia/esteira.sh:7`, `bin/molde_autocura/esteira.sh:6`.

- **Troca de titular antes da releitura.** Se A recebe TERM, libera a trava e B, uma nova execução da mesma fatia, a toma entre duas consultas de `_viva`, a recoleta pode mandar KILL a B sem que B tenha recebido TERM ou tido os 20 segundos de espera. O teste da própria c21 exige exatamente `TERM 41` e `KILL 73`. Quando `_viva` observa a trava livre no limite, o vigia retorna antes da recoleta. `app/core/esteira_vigia.py:1054,1064`, `app/core/tests/test_vigia_encerramento.py:69,88,97`.
- **Troca após a última leitura.** Na sonda com `killpg` simulado, a trava passou de 41 para 73 depois de `_detem_trava` retornar verdadeiro. O vigia ainda enviou TERM ou KILL a 41 e depois devolveu sucesso. No pior caso, se o grupo 41 desaparecer e o número for reciclado antes de `killpg`, o KILL pode alcançar todos os membros de um grupo alheio à fatia. A janela é um furo para a garantia pedida: a prova de titularidade e a entrega do sinal são operações distintas, e o sinal usa apenas o PGID numérico. Ocorrência real e frequência em produção [nao verificado]. `app/core/esteira_vigia.py:1032,1060,1065`, `app/core/processo_grupo.py:7,9`.
- **Outro efeito da prova de origem.** Se o líder sai após TERM e só um membro ainda não observado conserva o descritor herdado, a recoleta descarta esse membro. Na sonda, houve TERM, nenhum KILL e retorno `False` com a trava ocupada. `app/core/esteira_vigia.py:1017,1023,1057,1068`, `app/core/tests/test_vigia_encerramento.py:73`.

**2. Selo — os exemplos do c20 passaram a ser acusados.** O censo real, chamado em memória, acusou o `['/bin/sh', '-c', 'node --version']` e o `Timer` importado diretamente. A porta rejeitou `env=(alarme.cancel() or env)` e tem testemunha para a mesma expressão no argumento posicional. O selo ainda aceita outros caminhos da mesma classe. `app/core/tests/test_selo_smoke_processo.py:476,491,933,976,1007,1288,1527,1747`.

**Log de mutação.** O raspado registra Node `v20.19.2`, controle com **71 testes e `OK`**, e **73/73 mortes por asserção**. Cruzei os 73 cabeçalhos com o catálogo, na mesma ordem. Cada bloco visível termina em `FAILED (failures=N)` e contém `AssertionError`, inclusive os REDs de `errorText` e Fetch. Pelo retorno da CLI, esses blocos correspondem a `rc=1`; `resultado.errors` daria `rc=2`. Os códigos individuais e a configuração do contêiner não estão impressos no raspado [nao verificado]. `mut_c21/mut.log:1,2,110`, `app/core/tests/smoke_feriado_chromium_mutantes.py:508,687,729,738`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:291,301`.

### 1. Contraexemplos do selo

O censo retornou **zero acusações** para cada trecho abaixo, apresentado separadamente como `tests/test_smoke_exemplo.py`. `env` é classificado apenas pelo executável inicial na lista direta. O shell com `-s` recebe o programa pela entrada padrão, fora da classificação de `-c`. O import `*` vincula o nome `*` na tabela do selo, e `Timer` fica sem origem resolvida. A sonda avaliou as fontes pelo AST. A execução desses trechos fica [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:220,251,272,476,491,671,1007,1024,1220`.

```python
import subprocess
subprocess.run(['/usr/bin/env', 'node', '--version'])
```

```python
import subprocess
subprocess.run(['/bin/sh', '-s'], input='node --version\n', text=True)
```

```python
from threading import *
Timer(1, lambda: None).start()
```

### 2. Prazo e saída do `Popen`

**Depois de `Timer.start()` bem-sucedido, sim.** `communicate()` e a saída implícita do `with` ficam dentro do `try` externo. Se `communicate()` levanta, a saída do contexto ocorre antes de `cancel()` e `join()`. A sonda em memória confirmou a ordem; o teste local com `UnicodeEncodeError` passou. Se `start()` falha, o caminho existente sinaliza o grupo, recolhe o filho e relança a exceção, como verificou o teste de falha injetada. `app/core/tests/smoke_processo.py:19,25,27,31,37,38`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:38,64`.

**Desde a entrada da função, não.** A criação e a entrada no `Popen` antecedem `start()`. A sonda de AST também aprovou a porta com `preexec_fn=pausa`, onde `pausa` é uma função que dorme: a regra aceita `ast.Name` como valor de qualquer argumento. Esse callback pode atrasar a criação do processo enquanto o alarme ainda está desligado. Há ainda uma lacuna de limpeza no selo: trocar o `finally` externo por `pass` também devolveu zero acusações. `app/core/tests/smoke_processo.py:25,27,32,38`, `app/core/tests/test_selo_smoke_processo.py:933,959,976`.

### 3. Cobertura dos mutantes

| Catálogo | Regras ou efeitos exercitados |
|---|---|
| Selo, `508–581` | Origens e vínculos, lançadores e reexportações, escopo e catraca do censo, literalidade e resolução do argv. `app/core/tests/smoke_feriado_chromium_mutantes.py:508,521,537,550,563,576`. |
| Selo, `582–665` | Declaração da porta, origens canônicas, sessão e PID, vínculo e partida do alarme, validação do prazo, recolhimento, argumentos da espera, cancelamento e seleção de grupo/sinal. Os três REDs de destino, `forcar` e origem de TERM que faltavam no c20 entraram. `app/core/tests/smoke_feriado_chromium_mutantes.py:582,599,607,621,633,645,651,654,657,660`. |
| Selo, `666–686` | Parsing de shell, `-c`, Timer direto, efeitos em argumentos do `Popen`, `**kwargs` e integração do censo com lançamento fora da porta. `app/core/tests/smoke_feriado_chromium_mutantes.py:666,670,674,678,682,686`. |
| Driver e porta, `687–701` | Sete REDs de execução: navegação, Fetch tardio, neto com pipe aberto, prazo inválido, falha de partida, `join` sem partida e cancelamento antes da saída. `app/core/tests/smoke_feriado_chromium_mutantes.py:687,688,689,690,693,696,699`. |
| Vigia, `702–720` | Guarda após a espera, recoleta, releitura por sinal, rejeição de grupo externo, sobrevivente conhecido e reintrodução da vinculação direta de `SIGKILL`. `app/core/tests/smoke_feriado_chromium_mutantes.py:702,705,708,712,715,718`. |

- **Regras sem mutante específico no vigia.** Retirei isoladamente a comparação de identidade do membro, a comparação de PGID na coleta, a conferência de dispositivo/inode e a de tipo/modo do lock. Também troquei `fdinfo/9` por `fdinfo/8`. Em todos os casos os quatro testes do vigia passaram: o dublê conserva o instante de criação por PID, ignora o número do descritor e substitui `_id_da_trava`. O mutante que desliga `_detem_trava` inteiro cobre a presença da chamada, sem distinguir essas regras. `app/core/esteira_vigia.py:1014,1027,1032,1038`, `app/core/tests/test_vigia_encerramento.py:30,59`, `app/core/tests/smoke_feriado_chromium_mutantes.py:708`.
- **Regra sem mutante específico no selo.** Remover só a recusa de `**kwargs` na porta fez o selo aceitar `**opcoes`. Os três testes cadastrados para efeitos no `Popen` e `kwargs` continuaram verdes nessa sonda. `MUT_SELO_ACEITA_EFEITO_NO_POPEN` troca a análise do valor e `MUT_SELO_KWARGS_EXECUTABLE` troca o extrator geral. A janela depois de `fdinfo` e as brechas do item 1 também ficam fora dos REDs anexados. `app/core/tests/test_selo_smoke_processo.py:976,1747`, `app/core/tests/smoke_feriado_chromium_mutantes.py:375,678,682,708`.
- **Redundância confirmada.** `MUT_SELO_TESTE_NAO_ACUSA_NAO_RESOLVIDO` elimina `None` antes de agregar os resultados. `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` elimina `None` ao formar a acusação. Em produção `None` já é retirado antes dessa etapa. No censo os dois mutantes suprimem a mesma acusação, e cada um matou os mesmos cinco testes da união de suas seleções, sem erro. A duplicação de cancelamento apontada no c20 saiu do catálogo. `app/core/tests/test_selo_smoke_processo.py:987,1086,1102`, `app/core/tests/smoke_feriado_chromium_mutantes.py:125,526,576,645,651`.

### 4. Produto e leitores

- **Delta c21.** A mudança fora de `tests/` está no vigia. `acoes` emite `relancar_preso`; `passada` chama `matar_esteira` e depois `relancar`, sem consultar os retornos antes de registrar o relance. `relancar` faz sua própria espera pela trava. A entrada é `bin/vigia_esteira.sh`, via serviço systemd. O vigia e `executa_com_prazo` chamam `sinaliza_grupo`; o selo lê a definição por AST. `app/core/esteira_vigia.py:434,941,964,1045,1634,1698`, `bin/hasner-esteira.service:15`, `bin/vigia_esteira.sh:9,11`, `app/core/processo_grupo.py:7`, `app/core/tests/smoke_processo.py:23`, `app/core/tests/test_selo_smoke_processo.py:708`.
- **Diff integral.** A mudança funcional observável no código é o escalonamento TERM → espera → KILL, com o filtro por origem e trava. O vigia também recompõe o mesmo argv de Docker e Pauta. `_rodar_testes` atende isolamento e autocura do vigia, além de suíte parcial, isolamento e quarentena do integrador. `app/core/esteira_vigia.py:740,746,760,936,1054,1361,1411,1498`, `app/core/integrador_lote.py:374,405,795`.
- **Demais arquivos de produto.** `integrador_lote` substitui `_rodar` por opções compartilhadas e chamadas diretas, com `/bin/sh -c` explícito no deploy. Os caminhos passam por `rodar`, `_subir`, `commitar_smoke` e `_fechar`, com entrada de lote em `bin/integrador.sh`. `disparar_no_ato` recompõe no `Popen` o argv que recebe de `trancar_periodo`, incluindo schema, competência, empresa e autor quando presente. Efeito operacional em produção [nao verificado]. `app/core/integrador_lote.py:244,273,306,333,368,468,617,643,712,761,830,851,867`, `bin/integrador.sh:52`, `app/chamados/services/competencia_trancada.py:319,326`, `app/ponto/services/fechamento.py:1552`.

### 5. LEI-AKITA e fecho

A linha 3 da mensagem de `ef5b4c583d134625fb7c7374de9dc307580ba64e` declara `padrao=Architecture Conformance Test`. É o padrão do glossário que o diff realiza ao censar fontes por AST, conferir a porta, a sessão e o PID do processo e exigir REDs para desvios. Os contraexemplos mostram onde o selo ainda aceita uma forma que viola o contrato. `CLAUDE.md:57,60`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:708,933,947,1220,1994`.

Na cópia, o recorte local passou com **64 testes**, **3.685 fontes**, **zero acusações** e **30 comandos indeterminados de produção**, no teto de 30. `bin/mao_unica.py` classificou o diff integral como **MÃO ÚNICA** pelo caminho `app/ponto/tests/feriado_um_juiz_mutantes.py`. Suíte inteira e opus final [nao verificado]. O opus final é obrigatório após a suíte inteira verde. `app/core/tests/test_selo_smoke_processo.py:18,1994`, `app/core/tests/test_vigia_encerramento.py:12`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:24,38,64,74`, `bin/mao_unica.py:23,205,220`, `CLAUDE.md:155,162`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 16:45 · sessao 9a817300b0ef · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: selar a contagem do Placar público na origem e confirmar o parser no host | onde: bin/relato.sh:214  
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e avais (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`, `app/docs/PROMPTS.md:3495`), projeção reconstruível (`app/docs/PLANO-PADROES.md:57`).

**O bloqueio do ver_c7 foi curado na origem de `GRADE-MESTRA.md`.** A mesma função mascara antes de escapar a prosa, as células e os títulos. A perspectiva também sela os IDs e deixa em texto literal o rótulo que recebe marcador. Nas sondas adicionais, referências completas e de atalho, barra invertida adjacente, entidade, crase e CPF sintético ficaram literais nos campos testados. A releitura recusou referências resolvidas, marcador em atributo HTML e marcador em comentário HTML. Não encontrei marcador formando a sintaxe procurada na projeção da Grade. (`bin/placar_grade.py:147`, `bin/placar_grade.py:166`, `bin/placar_grade.py:363`, `bin/placar_grade.py:397`, `bin/placar_grade.py:403`, `bin/placar_grade.py:414`, `bin/placar_grade.py:419`, `bin/placar_grade.py:428`, `bin/placar_grade.py:437`, `bin/placar_grade.py:478`)

**O mesmo balde ainda forma sintaxe na contagem do `PLACAR.md` público.** Com `balde = "NOMEDEPROVA(destino)"`, a etapa real de raspagem, executada em memória, devolveu **rc 0** e gerou o par. O título da Grade renderizou `[nome](destino) (1)` como texto. No Placar, a contagem renderizou `<a href="destino">nome</a>`. Na mesma rota reproduzi imagem com `[cpf]`, autolink, ênfase e HTML inline. O Placar interpola o balde na linha e o raspador compartilhado mascara o documento já montado. A releitura por nós roda sobre a Grade. (`bin/placar_grade.py:414`, `bin/placar_grade.py:534`, `bin/placar_grade.py:560`, `bin/raspar_publico.py:28`, `bin/relato.sh:213`, `bin/relato.sh:214`)

**Dependência no host.** A cópia executou com `markdown-it-py` 3.0.0. A instalação no Python que o serviço usa em produção está **[nao verificado]**. Simulei a falta do módulo e medi `ModuleNotFoundError` com traceback e **rc 1** no Python. O Bash sai com **rc 1** antes de copiar Grade e Placar. Com o parser presente, marcador estrutural também dá **rc 1**, com a mensagem `marcador fora de texto literal na Grade pública`. (`bin/hasner-relato.service:14`, `bin/relato.sh:200`, `bin/relato.sh:216`, `bin/placar_grade.py:480`, `bin/placar_grade.py:534`)

### REDs em memória

Os seis testes novos deram **26 falhas de asserção e zero erros de execução** contra a c7 reconstruída. Para isolar o escritor da releitura, neutralizei a releitura nas mutações de origem e conferi diretamente os nós. Nas mutações de releitura, mantive os bytes da projeção iguais aos do temporário. (`bin/tests/test_grade_publicada.py:144`, `bin/tests/test_grade_publicada.py:206`, `bin/placar_grade.py:524`)

| Regra desfeita | Motivo observado |
|---|---|
| Máscara antes do escape no primeiro trecho de prosa ou após código | Perde o nó literal correspondente. Omitir a máscara no código, no corpo com prefixo ou na citação de portões dá rc 1 por resíduo. (`bin/placar_grade.py:166`, `bin/placar_grade.py:179`, `bin/placar_grade.py:184`, `bin/tests/test_grade_publicada.py:111`, `bin/tests/test_grade_publicada.py:121`) |
| Selagem das células de obra e dos títulos de balde | Cinco falhas de nós por mutação. Em ausência, ponteiros, rescaldo, contagem, perspectiva, célula e título de complemento e célula de obsoleta, cada remoção isolada derrubou a asserção do campo. (`bin/tests/test_grade_publicada.py:157`, `bin/tests/test_grade_publicada.py:166`, `bin/tests/test_grade_publicada.py:174`, `bin/tests/test_grade_publicada.py:184`, `bin/tests/test_grade_publicada.py:194`) |
| Releitura por nós e distinção entre escape e entidade | Retirar a releitura deixa os oito temporários estruturais passarem com rc 0. Reativar `text_join` deixa a entidade compensar o marcador consumido e perde a recusa desse caso. (`bin/placar_grade.py:484`, `bin/placar_grade.py:498`, `bin/tests/test_grade_publicada.py:206`) |
| Conferências de bytes e resíduos, desempates e propagação no Bash | Retirar cada conferência aceita a divergência ou o resíduo correspondente. Retirar cada desempate altera o texto reconstruído. Retirar `exit 1` faz o Bash devolver rc 0 diante da recusa simulada. (`bin/placar_grade.py:511`, `bin/placar_grade.py:517`, `bin/placar_grade.py:527`, `bin/placar_grade.py:531`, `bin/tests/test_grade_publicada.py:223`, `bin/tests/test_grade_publicada.py:232`, `bin/tests/test_grade_publicada.py:239`, `bin/tests/test_grade_publicada.py:253`, `bin/relato.sh:202`) |

### Leitores, regressão e escopo

- **Leitores.** Cabeçalho, conferência, Placar e Inventário consomem o mesmo `ler`. O Inventário também lê as linhas de origem e a foto histórica. O RELATO chama a rota dedicada da Grade e o raspador compartilhado para Placar, Inventário e demais documentos. O selo de privacidade lê os arquivos rastreados do repo público pelo juiz de nomes, também usado por CODEX-ESTADO e pela pergunta do Codex. O hook Stop lê o BACKLOG. (`bin/placar_grade.py:227`, `bin/placar_grade.py:448`, `bin/placar_grade.py:468`, `bin/placar_grade.py:548`, `bin/gerar_inventario.py:325`, `bin/gerar_inventario.py:409`, `bin/relato.sh:140`, `bin/relato.sh:213`, `bin/relato.sh:218`, `bin/tests/test_publicacao_sem_nome.sh:56`, `bin/codex_estado.sh:30`, `bin/codex_pergunta.sh:762`, `bin/codex_pergunta.sh:798`, `bin/hook_stop_fila1.py:31`)
- **Regressão na cópia.** Confirmei **469 obras, 0 recusas, 487 + 67 complementos e 141 obsoletas**. Entre a c7 reconstruída e a c8, bateram byte a byte o MD privado, o Placar e as cinco saídas do Inventário, com relógio, recibo, quadro e carimbo fixados. O MD privado também bateu com o arquivo da cópia. Passaram **37 testes do selo do Placar, 13 de publicação e 3 do Inventário**, incluindo retenção por fonte inválida. `bash -n bin/relato.sh` passou. (`bin/placar_grade.py:269`, `bin/placar_grade.py:457`, `bin/placar_grade.py:548`, `app/docs/GRADE-MESTRA.md:23`, `bin/gerar_inventario.py:558`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:261`, `bin/tests/test_inventario_gerador.sh:4`, `bin/tests/test_grade_fonte_em_dados.py:816`)
- **Lista fechada.** O delta fornecido mostra dois caminhos, `bin/placar_grade.py` e `bin/tests/test_grade_publicada.py`. Os blobs reconstruídos bateram com os índices do anexo e o juiz da lista fechada deu zero para esses caminhos, considerando os dois lados do delta. `bin/tests/test_placar_grade.sh` está fora desse recorte. A cópia veio sem `.git`. Os dois caminhos adicionais citados pelo construtor, os diffs completos dos commits, a publicação em produção, a lista real de nomes e a linha de fechamento no RELATO ficam **[nao verificado]**. (`bin/placar_grade.py:147`, `bin/tests/test_grade_publicada.py:23`, `bin/tests/test_placar_grade.sh:8`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`)

## 04/12 16:37 · sessao b41093ff602a · PUSH-0412 · verificador · origem=Code

RESUMO: verde | proximo: citar L-120 no corpo do commit e rodar novamente o selo | onde: bin/tests/test_lei_protege_sitio.sh:200  
leis lidas: L-120  
A L-120 exige 20/20 e 15 invariantes medidos pelas funções reais na frota inteira da competência aberta, com zero violações de ESTRUTURA numa sequência longa de rodadas limpas. O commit `34d815f67` acrescentou a seção «Suite por impacto» dentro de `gerar`. **RESPEITA no diff apresentado.** app/docs/LEIS.md:141, commits.txt:1, bin/gerar_estado.py:323

Lei: o ESTADO deve publicar `PORTAO-DE-FATURAMENTO` com «N/15 em zero e a contagem de rodadas limpas seguidas», sem tolerância nem allowlist. A ficha registra o placar como «a construir». app/docs/LEIS.md:141  
Diff: `+ impacto_txt = _linha_impacto(Path(raiz))` alimenta o novo `+## Suite por impacto` por meio do argumento `+ impacto_txt,`. bin/gerar_estado.py:324, bin/gerar_estado.py:343, bin/gerar_estado.py:402  
A função chamada calcula a razão de suítes inteiras por pouso em duas janelas de 24 h. A inserção publica essa métrica em seção própria e preserva as chamadas dos placares existentes. bin/suite_impacto_estado.py:14, bin/suite_impacto_estado.py:59, bin/gerar_estado.py:343, bin/gerar_estado.py:419  
O selo exige citar a lei quando o diff toca a função protegida. A checagem independente do histórico e o cumprimento do portão em produção ficam [nao verificado]. bin/tests/test_lei_protege_sitio.sh:175, bin/tests/test_lei_protege_sitio.sh:200

## 04/12 16:36 · sessao bab2e49cd4e8 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Implementei a c21 na cópia. O vigia refaz a coleta após o TERM, confirma que o grupo pertence à fatia e relê o titular do `flock` imediatamente antes de cada sinal. A leitura do `flock` e o `killpg` ainda são operações separadas do kernel. [esteira_vigia.py:1045](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/esteira_vigia.py:1045) · [r.md:6](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:6)

O selo passou a classificar o comando de `sh -c`, acusar `Timer` direto fora da porta conferida e rejeitar efeitos nos argumentos do `Popen`. Os mutantes do vigia reutilizam a coleta do TERM, pulam a releitura do `flock`, aceitam um PGID externo ou perdem o membro sobrevivente. Os do selo retiram isoladamente as três guardas novas e as conferências de destino, seletor `forcar` e origem de `SIGTERM`. O mutante sobreposto de cancelamento cedeu lugar ao de destino. [RED-CERTO](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:17) [nao verificado]

**Medição local:** 64 testes passaram. O censo leu 3.685 fontes, com zero acusações e catraca de produção em 30. Dos 73 mutantes, 71 morreram por asserção. Os dois restantes pararam por falta de `node`. O placar no container, a suíte inteira e a certificação ficam [nao verificado]. [r.md:11](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:11) [nao verificado]

Deixei o [comando exato para o Code](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:34) e a [mensagem de commit com LEI-AKITA](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c21.txt:3). [nao verificado]

_10375 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
