# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 00:37** · publicado em **05/12/2026 00:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 00:37 · sessao 094500b26e9f · RESOLVER-F1 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a integração e a sessão medir base × obra na SOMBRA | onde: app/r.md:16  
leis lidas: L-099 e L-126 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:147`), LEI-AKITA (`CLAUDE.md:8`), DINHEIRO item 1 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20`) e RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:22`).

O instrumento está na cópia. `--c10 passivo` emite o TSV das carimbadas `hora` e `data_hora`, com e sem célula, ordenado por ID e com o veredito do juiz real. `--c10 dinheiro` mede o delta assinado **hora declarada − marco S139** por empresa e competência e calcula o SHA-256 do conteúdo dos TXT vigentes. `app/chamados/management/commands/medir_passivo_slot_celula.py:62`, `app/chamados/management/commands/medir_passivo_slot_celula.py:75`.

A sonda local com dublês deu `Ran 2 tests` e `OK`. Cada mutante deu `FAILED (failures=1)`. Recolocar `celula_id__isnull=False` no passivo removeu a pergunta sem célula. Trocar o SHA-256 calculado por `registro.hash_sha256` fez falhar a comparação com o conteúdo vigente. `app/r.md:11`, `app/chamados/tests/test_medir_passivo_slot_celula.py:154`, `app/chamados/tests/test_medir_passivo_slot_celula.py:208`.

A integração parou antes da coleta por falta de `django.core`. A captura efetiva de SQL, os totais e a igualdade dos hashes na SOMBRA ficam [nao verificado]. `app/manage.py:11`, `app/chamados/tests/test_medir_passivo_slot_celula.py:107`, `app/r.md:31`.

Entregues [msg_c10.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c10.txt:3) com `padrao=n/a (medida)` e [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:16) com os comandos para a régua e a SOMBRA.

## 05/12 00:32 · sessao b4656545b51c · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: vincular o --check à emissão fixada, conferir a publicação pela cópia privada e matar o mutante de por_frente.md | onde: bin/gerar_inventario.py:506
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do aval GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O `--check` avulso recalcula com as fontes correntes.** Em memória, gerei a emissão A com deploy `.000000` e alterei só o histórico para `.000001`. A publicação retornou `0` e entregou os cinco arquivos de A, byte a byte. O `--check` retornou `1` com `DIVERGE: espinha_v0.json` e `DIVERGE: lista.md`. Instrumentei uma chamada a `ler_deploy` e uma a `dados_da_espinha` no `--check`, e zero de ambas na publicação. (`bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:599`, `bin/gerar_inventario.py:617`, `bin/gerar_inventario.py:663`)
2. **A publicação ainda depende do par local depois de fixar a emissão.** Na mesma sonda, rodei o gerador avulso com `.000001`. Ele gravou B no inventário local e a cópia privada de A ficou intacta. Publicar A passou a devolver `ESPINHA-E divergente da emissão da Grade`. O gerador libera a trava ao sair. A etapa seguinte adquire a trava compartilhada e compara o JSON privado de A com o par local, que já pode ser B. (`bin/gerar_inventario.py:491`, `bin/gerar_inventario.py:503`, `bin/gerar_inventario.py:623`, `bin/gerar_inventario.py:659`, `bin/relato.sh:175`, `bin/relato.sh:185`)
3. **Mutante novo vivo, 97/97.** Fiz só `por_frente.md` voltar a ser lido do inventário local. Após emitir A, acrescentei `Frente de outra rodada` apenas àquele arquivo local. O controle publicou os cinco arquivos de A. O mutante também retornou `0` e publicou a frente alterada junto dos outros quatro arquivos de A. O RED existente altera apenas `lista.md`, e o conferidor testa presença para `por_frente.md`. (`bin/relato.sh:179`, `bin/gerar_inventario.py:487`, `bin/tests/test_grade_publicada.py:1033`, `bin/tests/test_grade_publicada.py:1044`)

### Curas do c16b e provas

- **Delta isolado, curado na origem.** Com deploy e Grade iguais, a rodada do RELATO sai do reaproveitamento antecipado, renderiza o delta `1 → 2`, preserva a `hora` registrada e usa os mesmos bytes para o inventário local e a cópia privada. O teste confirma a lista atualizada e o par ESPINHA-E idêntico entre as rodadas. (`bin/gerar_inventario.py:601`, `bin/gerar_inventario.py:605`, `bin/gerar_inventario.py:610`, `bin/gerar_inventario.py:623`, `bin/tests/test_grade_publicada.py:1011`)
- **Segunda leitura do deploy e segunda derivação da ESPINHA-E, removidas da publicação.** O gerador fixa carimbo, SHA e contagem. A publicação lê o JSON privado, raspa seus valores e projeta os dois formatos. A troca isolada no histórico passou. A troca do par local ainda aciona o bloqueio 2. (`bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:512`, `bin/tests/test_grade_publicada.py:1033`)
- **Os três mutantes do c16b morreram.** Retirar o tipo inteiro de `estados` aceitou `true` e `1.0`. Ignorar só `emissao.deploy` aceitou o carimbo adulterado. Recontar na CLI escreveu **2** sob injeção de **13**. Cada variante falhou por asserção, com zero erros nos alvos. (`bin/gerar_inventario.py:491`, `bin/gerar_inventario.py:497`, `bin/tests/test_grade_publicada.py:656`, `bin/tests/test_grade_publicada.py:924`)

Os quatro blobs da cópia e os quatro reconstruídos em memória conferiram com os prefixos do `delta.diff`. Com o código-base reconstruído e os testes da c17, os dois REDs produziram **2 `AssertionError`, 0 erros**. O primeiro acusou `DIVERGE: lista.md`. O segundo recebeu `ESPINHA-E divergente da emissão da Grade` em vez de `0`. O controle c17 passou **56 de publicação, 37 de Placar e 4 de Inventário**, com Git simulado e datas de prova fixadas em `[nao verificado]`. (`bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_publicada.py:817`, `bin/tests/test_grade_publicada.py:1026`, `bin/tests/test_grade_publicada.py:1046`, `bin/tests/test_grade_fonte_em_dados.py:801`)

**16/16 variantes reproduzidas em memória morreram por `AssertionError`, com zero erros nos alvos.** Além dos três acima, os nove anteriores foram confiar no JSON recebido, aceitar booleano em `obras_lidas`, restaurar `groupby` contíguo, mascarar após serializar, fixar o UUID, substituir `&&` por `;`, publicar a rodada privada, ignorar o SHA e restaurar a lista JSON avulsa. Os quatro da c17 foram reaproveitar pelo par, reler o deploy, rederivar a ESPINHA-E e raspar a lista local posterior. Usei variantes reconstruídas das descrições. Os patches exatos do construtor [nao verificado]. (`bin/tests/test_grade_publicada.py:841`, `bin/tests/test_grade_publicada.py:900`, `bin/tests/test_grade_publicada.py:936`, `bin/tests/test_grade_publicada.py:949`, `bin/tests/test_grade_publicada.py:961`, `bin/tests/test_grade_publicada.py:996`, `bin/tests/test_grade_publicada.py:1011`, `bin/tests/test_grade_publicada.py:1033`, `bin/tests/test_grade_fonte_em_dados.py:826`)

**Asserções anteriores preservadas.** A comparação por AST manteve os 95 métodos anteriores e todas as expressões de asserção. A testemunha do JSON ganhou a guarda de tipo `dict` antes de `['obras']` e manteve as quatro verificações de estado. Os novos mocks retiram a datação real da cobertura dessas sondas. O delta acrescenta zero `try/except`, e `bash -n` passou. (`bin/tests/test_grade_fonte_em_dados.py:799`, `bin/tests/test_grade_fonte_em_dados.py:824`, `bin/tests/test_grade_publicada.py:815`, `bin/gerar_inventario.py:502`, `bin/relato.sh:184`)

### Testemunhas, padrão e escopo

- **A emissão é compartilhada em parte.** O RELATO encaminha a tomada privada da Grade ao Inventário e raspa `lista.md`, `nascentes.md` e `por_frente.md` da cópia emitida. A ESPINHA-E pública usa o JSON dessa cópia, sujeito à comparação com o par local. O Placar usa a Grade privada e vincula rodada, HEAD e SHA, mas sua raspagem relê a Grade e refaz a projeção. O `--check` avulso deriva das fontes correntes. Portanto, a exigência de todos lerem uma emissão fixada sem recalcular fica pendente. (`bin/relato.sh:95`, `bin/relato.sh:171`, `bin/relato.sh:179`, `bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:603`, `bin/placar_grade.py:346`, `bin/placar_grade.py:627`, `bin/placar_grade.py:648`)
- **A linha LEI-AKITA nomeia um padrão realizado.** `projecao reconstruivel` consta no plano e aparece no diff: o Markdown público da ESPINHA-E sai dos mesmos dados raspados que geram o JSON. A Grade da cópia conferiu com **469 obras e zero recusas**. A ESPINHA-E leu **77** e emitiu **56** na sonda. (`app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:483`, `bin/gerar_inventario.py:512`, `bin/placar_grade.py:535`)
- **Mão dupla quanto ao escopo, pouso bloqueado pela evidência.** O delta c17 anexado tem **quatro** caminhos, todos em `bin/` ou `bin/tests/`. O classificador deu mão dupla e o juiz da lista fechada liberou os quatro, considerando também as versões anteriores dos dois selos. O delta tem zero alterações em `ponto/`, `folha/` de produção, célula, export ou holerite. O DIFF DP é lido como agregado para a tabela do Inventário. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/gerar_inventario.py:293`, `bin/gerar_inventario.py:534`, `CLAUDE.md:249`)

HEAD Git, suíte integral, banco, logs e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:32 · sessao 8479bf617325 · TELA-LINK-CALENDARIO · leitura · origem=Code

RESUMO: vermelho | proximo: encurtar e remedir a sombra pela fonte | onde: app/core/tests/marca_cron15.py:63
leis lidas: cura na origem e escritor único (`CLAUDE.md:11`, `CLAUDE.md:26`), prazo, tripwire e item de fila (`.claude/skills/cura-e-selos/SKILL.md:20`).

1. **O gatilho.** O `import config.crons` funciona. `RAW` guarda a lambda da sombra, e `_SchedDerivado.__getitem__` só a chama quando alguém lê `e['sched']`. No traceback, `_pares()` faz essa leitura antes de excluir o estágio `infra`. A lambda chama `inicio_derivado`, que levanta `CronNaoCabe` se o início calculado cair antes do piso. (`app/config/crons.py:94`, `app/config/crons.py:109`, `app/config/crons.py:350`, `app/config/crons.py:271`, `app/chamados/tests/test_contract_crons.py:94`)

2. **As entradas e o vizinho.** `DUR_MAX_S['sombra.sh']` recebe **5.188 s** do `dur_s` no JSON ao lado do módulo. O vizinho é **`pre_fechamento --apply`**, declarado como `25 5 * * *`, diariamente às **05:25**, com `depende=()`. O piso é **04:05** e a tolerância é **120 s**. O cálculo usa esses valores sem consultar relógio, dia da semana, variáveis de ambiente, `logs/`, `placar.jsonl` ou `logs/fim/`. O placar vivo é entrada do gerador do JSON, em outra etapa. (`app/config/crons.py:150`, `app/config/crons.py:154`, `app/config/crons.py:160`, `app/config/crons_duracao.json:78`, `app/config/crons.py:182`, `app/config/crons.py:183`, `app/config/crons.py:219`, `app/config/crons.py:266`, `app/config/crons.py:406`, `bin/crons_duracao.py:61`)

3. **A conta e o resultado no main.** `ceil(5.188 / 60) = 87 min`. `05:25 − 2 min = 05:23`. `05:23 − 87 min = 03:56`, **9 min antes do piso**. Na árvore fornecida para `9b7c10805`, confirmei em memória que o import passa e a leitura do `sched` levanta a mesma exceção do anexo. **O agendamento é vermelho determinístico com esse JSON. O resultado dos 15 testes depende da data local em que a marca foi importada.** (`app/config/crons_duracao.json:78`, `app/config/crons.py:94`, `app/config/crons.py:266`, `app/config/crons.py:271`, `app/core/tests/marca_cron15.py:52`, `app/core/tests/marca_cron15.py:60`)

4. **Por que apareceu neste run.** O relógio está na **marca de teste CRON-15**. Ela captura a data local do processo uma vez, com `datetime.date.fromtimestamp(time.time())`, e aplica `unittest.expectedFailure` aos 15 testes até **04/12/2026 inclusive**. A partir de **05/12**, devolve os testes sem essa marca e a mesma exceção aparece como `ERROR`. Confirmei a transição em memória com as duas datas. O horário exato do import, o fuso efetivo do runner e as datas das outras suítes são [nao verificado]. (`app/core/tests/marca_cron15.py:27`, `app/core/tests/marca_cron15.py:32`, `app/core/tests/marca_cron15.py:52`, `app/core/tests/marca_cron15.py:57`, `app/core/tests/marca_cron15.py:63`)

A correção na origem, com a janela atual, é encurtar o ensaio e obter uma medição real de **até 4.680 s já com a folga de 1,5**, pelo gerador do JSON. Para remedir enquanto o derivado ainda recusa, a referência para validar a amostra é o horário efetivamente instalado. O filtro atual volta a ler `e['sched']` e pode levantar a mesma exceção antes de gravar a nova medida. O horário instalado e uma nova medição são [nao verificado]. (`app/core/tests/marca_cron15.py:29`, `bin/crons_duracao.py:73`, `bin/crons_duracao.py:76`, `bin/crons_duracao.py:97`, `app/config/crons.py:2354`)

A sonda usou a árvore fornecida em modo somente leitura. A identidade dos commits e o delta de 36 arquivos ficam [nao verificado] de forma independente. [nao verificado]

## 05/12 00:23 · sessao 6aedc316aab3 · UI-RESCISAO · construtor · origem=Code

**UI-RESCISÃO c1c bloqueada no item 3.** A porta existente recebe empresa, mês e ano. O H12 classifica o desligamento na janela como `fora / rescisao_modulo_proprio`, e o montador do TXT mensal só inclui itens `entra`. Uma porta existente para emitir o TXT individual até a data da demissão ficou [nao verificado]. [folha/views.py:105](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/views.py:105) · [folha/export.py:819](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/export.py:819) · [folha/export.py:974](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/export.py:974)

O ensaio H12 existente rodou em memória com `Ran 4 tests` e `OK`. O mutante removeu o ramo `if sai_pela_rescisao(...)` e fez três casos retornarem `entra` no lugar de `fora`, com `FAILED (failures=3)`. A implementação parou antes do drawer e do registro O58. REDs novos, CHECK-DE-TELA de 10 × 200 e smoke [nao verificado]. [r.md:16](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:16) [nao verificado]

Entreguei o [relatório da parada e do corte da c2](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) e a [mensagem de commit com a linha LEI-AKITA](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1c.txt:1). [nao verificado]

## 05/12 00:18 · sessao 88d1b9dc544e · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: refazer o RED para IFS, escrita, prova da inteira, métrica e coleta | onde: bin/suite.sh:315
leis lidas: CLAUDE.md:11 (origem), CLAUDE.md:17 (risco), CLAUDE.md:22 (RED primeiro), CLAUDE.md:26 (escritor único), CLAUDE.md:30 (contador igual ao universo), CLAUDE.md:31 (escopo do aval).

1. **A c4 fecha o `read` do relógio. A classe de IFS ainda está aberta.** Os três `read` de campos do escritor fixam seus separadores para tempo, medição e argv. A coleta remota usa `IFS=` para preservar o texto, e o leitor Python separa por tab explícito. No entanto, `_escopo_do_argv` divide `$LABELS` e `$ONLY` pelo IFS ambiente. Em memória, com `LABELS='core demo'` e argv `core demo`, o resultado mudou de `inteira` para `recorte`. Uma seleção de dois módulos também virou `recorte`. No leitor do recibo remoto, o `read` fixa o separador, mas `${campos[*]}` usa o IFS ambiente na checagem seguinte. O mesmo bloco `rc=0 rc=1 sha=abc oom=0` retornou 71 com IFS normal e 0 com IFS vazio. (bin/suite.sh:289–294,315–329,597,649–679; bin/suite_impacto_estado.py:44–53)

2. **Há um formatador canônico. A proteção do arquivo falha no chamador.** `_grava_recibo` é o ponto encontrado que escreve o TSV de nove campos, sob `flock`, no caminho da viva. O `rg` encontrou um leitor direto de produção, `suite_impacto_estado.py`, que aceita nove campos e normaliza o legado de cinco. `gerar_estado.py` delega a leitura. O selo também lê o TSV diretamente e escreve fixtures. As referências a `trava_teste.sh` e `pista_estado.py` no RELATO são históricas. A guarda de alias de `VOLTA_PORQUE` está dentro de `suite.sh`, mas `volta_intermediaria.sh` já truncou `"$OUT.porque"` antes de chamá-lo. Se esse caminho for um alias de `suites.log`, a recusa chega depois do truncamento. (bin/recursos.sh:106; bin/suite.sh:257–265,335–338,572–574,1177; bin/suite_impacto_estado.py:37–53; bin/gerar_estado.py:323–324; bin/tests/test_suite_impacto.py:830–836,1057,1270,1309–1311; app/docs/RELATO.md:7500; bin/volta_intermediaria.sh:39–45)

3. **O aval tem guarda na escolha. Falta prova da inteira no retorno do pre-opus.** O wrapper com motivo final roda os selos e chama a inteira sem `--volta`. Na chamada direta com `--volta` e motivo final válido, a decisão é `INTEIRA` antes de consultar o mapa, e a porta recusa `--only` ou extras junto de `--volta`. No pouso certificável, exige-se a porta da própria cópia e `cert_rc=0`. Já na pista de pre-opus, reproduzi em memória um pedido com `LABELS='core demo'` cujo log devolve `AMBIENTE argv=core --noinput`, `Ran 7` e `OK`. A rota retorna 0 e o recibo classifica `recorte`. A entrada direta também aceita um recorte explícito com motivo pre-opus, como o próprio selo confirma. Uso de um desses verdes como aprovação de pre-opus real [nao verificado]. (app/docs/PROMPTS.md:3515; bin/volta_intermediaria.sh:13–16,39–50; bin/suite.sh:250–255,402–409,985–1019,1024–1042; bin/pista_certifica.sh:86–115; bin/tests/test_suite_impacto.py:1109–1130)

4. **O recibo ganhou um juiz paralelo de escopo.** `_escopo_do_argv` relê opções e labels por conta própria. Na ausência de `AMBIENTE argv=`, `_grava_recibo` usa o argv pedido. Se houver duas linhas `AMBIENTE argv=`, usa a última. Assim, um log com `Ran` e sem prova de argv pode virar `inteira` no TSV pelo pedido original. O certificador exige uma linha única e confere `Found − podados = Ran`. O ESTADO soma pelo escopo e pelo `Ran` gravados, inclusive quando a certificação recusou a rodada. (CLAUDE.md:14–16,29–30; bin/suite.sh:269–297,317–329,865–866,994–1003; bin/pista_certifica.sh:41–45,86–111; bin/suite_impacto_estado.py:25–32,63–70,83–88)

5. **O antes/depois perde inteiras do legado, e o fixture principal encobre a mudança.** A base contava o escopo dos recibos de cinco campos. Na c4, uma linha válida `200000<TAB>vm<TAB>1<TAB>inteira<TAB>0`, com um pouso na janela, rendeu `0 inteiras / 1 pousos` no ensaio em memória. O leitor preenche a medição com `-` e retira a rodada do numerador. O fixture que preserva as asserções antigas acrescenta `16` testes e `2.0` segundos a todas as linhas que chama de legado. O caso de legado de cinco campos passa a afirmar expressamente sua exclusão. O total do TSV conta linhas físicas e a janela deduplica por `(executor, job)`. (delta.diff, hunk de `bin/suite_impacto_estado.py:13`; bin/suite_impacto_estado.py:16–32,48–70,83–88; bin/tests/test_suite_impacto.py:1255–1278,1296–1308)

6. **A coleta nova pode truncar o log com rc 0 ou travar antes do recibo.** `_rp_coleta_texto` usa NUL como delimitador, espera o produtor e só então fecha o descritor. Com `antes<NUL>depois`, o ensaio devolveu `antes` e rc 0. Com uma cauda de 1 MiB, o produtor ficou bloqueado no pipe e o ensaio atingiu o timeout externo. A função está no caminho de `espera` e `log` da pista fora do pouso certificável. Ocorrência em produção [nao verificado]. (bin/suite.sh:590–602,920–926,962–969)

**Relógio, exceções e selo.** O `fim` novo é o `date` local na gravação, após a coleta remota. O código já lê o `fim=` remoto para estimar a fila. Um job terminado antes do marco e coletado depois pode cair na janela posterior. `linha()` conserva o relógio injetável, mas o selo novo do escritor depende da hora real e o golden de IFS confere o ID com um único app, sem conferir escopo ou medição. O delta fornecido não acrescenta `try/except` nem registro em `core/juizes.py`. Falhas de abertura, lock e decodificação podem propagar ao publicador. (bin/suite.sh:315–323,721–724,994,1040; bin/suite_impacto_estado.py:35–46; bin/gerar_estado.py:323–324; bin/tests/test_suite_impacto.py:95,830–840,857–867,1066–1069; CLAUDE.md:70–72)

O placar fornecido registra cura 0, base 1 e sete mutantes com rc 1. A conferência usou o delta anexado, a cópia e ensaios em memória. A identidade Git da cópia, a ordem temporal do RED, o primeiro efeito numa volta real e os recibos de produção ficam [nao verificado]. (red_placar.txt:1–3; app/docs/PROMPTS.md:3515)

## 05/12 00:17 · sessao 22e1532fa42b · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c17 está implementada na cópia. O RELATO e o `--check` usam a mesma renderização para `lista.md` e o par da ESPINHA-E. A publicação lê a emissão privada da rodada, com o carimbo fixado na geração. Com o mesmo deploy, a lista preserva a `hora` registrada. [gerar_inventario.py:502](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:502) · [gerar_inventario.py:610](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:610) [nao verificado]

Os dois REDs falharam na base fornecida por `AssertionError`, com zero erros de execução. Um acusou `DIVERGE: lista.md` após a mudança isolada do delta. O outro reteve a publicação após a troca do carimbo. Ambos passaram na c17. [test_grade_publicada.py:1011](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1011) · [test_grade_publicada.py:1033](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1033)

**16 mutantes mortos por `AssertionError` nos testes-alvo.** [nao verificado]

- Os três do laudo retiram o tipo inteiro de `estados`, ignoram apenas `emissao.deploy` ou recontam `obras_lidas` pelo tamanho do balde, produzindo 2 sob injeção de 13. [r.md:23](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:23) [nao verificado]
- Os nove do controle anterior confiam no JSON recebido, retiram o tipo de `obras_lidas`, restauram o `groupby` por balde contíguo, mascaram após serializar, fixam o UUID privado, trocam `&&` por `;` após a raspagem, publicam a rodada privada, ignoram `grade_sha256` ou restauram a lista JSON avulsa. [r.md:14](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:14)
- Os quatro da c17 reaproveitam a lista olhando só o par, releem o deploy, recalculam a ESPINHA-E na publicação ou raspam a lista local posterior à emissão. [r.md:26](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:26) [nao verificado]

**Verificação local** — publicação **56/56**, fonte em dados **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n bin/relato.sh` com **rc 0**. A Grade conferiu com **469 obras e zero recusas**. [r.md:33](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:33)

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:1) e [msg_c17.txt](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/msg_c17.txt:1). Os seis caminhos foram classificados como mão dupla na cópia. Suíte inteira, verificador, HEAD Git e produção [nao verificado]. [r.md:45](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:45) [nao verificado]

## 05/12 00:15 · sessao 66b852d09604 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os dois módulos no ambiente Django | onde: app/ponto/tests/test_ramo2_heranca_vao.py:8
leis lidas: LEI-AKITA `CLAUDE.md:11`, `CLAUDE.md:58`; L-025 `CLAUDE.md:133`, `app/docs/LEIS.md:76`; L-085 `app/docs/LEIS.md:117`; L-126 `app/docs/LEIS.md:147`

A chamada do fechamento está correta pela L-025. A porta única declara `batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None)` e usa `batidas=` para excluir retratadas de um lote já carregado, preservando a ordem. A cura ficou nos dublês, com as asserções originais preservadas. `app/ponto/turnos.py:2881`, `app/ponto/turnos.py:2903`, `app/ponto/services/fechamento.py:251`

- `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera`: a função local deu lugar ao dublê com a assinatura da porta. Os três subcasos seguem afirmando **0, 0 e 5 horas** na tela e no PDF. `app/ponto/tests/test_ramo2_heranca_vao.py:631`, `app/ponto/tests/test_ramo2_heranca_vao.py:649`, `app/ponto/tests/test_ramo2_heranca_vao.py:679`
- `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira`: o lambda deu lugar ao mesmo dublê. O teste segue afirmando os períodos de **660 e 480 minutos** atribuídos à véspera, **0 horas** na competência e igualdade entre tela e PDF. `app/ponto/tests/test_ramo2_heranca_vao.py:697`, `app/ponto/tests/test_ramo2_heranca_vao.py:727`

**RED e mutante.** Reproduzi em memória os quatro `TypeError` do anexo. Com a cura, as quatro chamadas isoladas passaram. Remover `*, batidas=None` da assinatura do dublê fez as quatro voltarem a falhar por argumento inesperado. `app/ponto/tests/test_ramo2_heranca_vao.py:31`, `app/ponto/services/fechamento.py:251`

**Execução.** Não rodei os módulos pelo Django porque o ambiente não tem `django.test`. As sete verificações AST do tripwire passaram em memória com `unittest.TestCase`. O resultado integral dos dois módulos fica [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:8`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:41`

Mensagem de commit em [app/msg_f28a.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-223003/app/msg_f28a.txt:1), com `padrao=Identity Map` e `juizes novos=0`. Esta resposta contém o `r.md`. O caminho externo de gravação fica [nao verificado]. [nao verificado]

## 05/12 00:07 · sessao 9327f8b44720 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: alinhar reaproveitamento e --check, fixar o carimbo da rodada e fechar os REDs | onde: bin/gerar_inventario.py:604
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do aval GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O `--check` avulso ainda diverge após um ciclo aceito pelo RELATO.** Mantive deploy e Grade e mudei só o delta válido da rubrica sintética `0001`, de `1` para `2`. O gerador e a etapa de publicação deram `rc 0`, a lista pública conservou `1` e o `--check` deu `rc 1` com `DIVERGE: lista.md`. O reaproveitamento compara apenas o par da ESPINHA-E e retorna antes de renderizar a lista com o delta já lido. A divergência original de esquema do JSON foi curada. (`bin/gerar_inventario.py:292`, `bin/gerar_inventario.py:600`, `bin/gerar_inventario.py:604`, `bin/gerar_inventario.py:618`, `bin/relato.sh:174`, `bin/relato.sh:208`)
2. **A publicação relê o deploy e reconstrói a ESPINHA-E da rodada.** Instrumentei o trecho do RELATO com duas obras e contagem injetada de **13**. O JSON local e o público trouxeram **13 lidas, 2 emitidas** e a mesma emissão, com duas chamadas a `dados_da_espinha` sobre instâncias distintas da Grade. Ao interpor um segundo carimbo válido entre as etapas, com a mesma Grade, a publicação reteve o par com `ESPINHA-E divergente da emissão da Grade`. Cabeçalho e Placar usam `Grade.contagem_por_balde` e `Grade.total_obras`. O Placar vincula rodada, HEAD e SHA da Grade à tomada privada. O par da ESPINHA-E usa deploy e SHA da Grade, e o RELATO encaminha os argumentos da tomada. O SHA vincula a Grade, enquanto o carimbo vem de duas leituras do histórico. (`bin/placar_grade.py:79`, `bin/placar_grade.py:346`, `bin/placar_grade.py:419`, `bin/placar_grade.py:663`, `bin/gerar_inventario.py:462`, `bin/gerar_inventario.py:501`, `bin/gerar_inventario.py:602`, `bin/gerar_inventario.py:661`, `bin/relato.sh:171`)
3. **Três mutantes novos passaram 95/95.** Retirar o teste de tipo em `estados` aceitou `"REGISTRADA": true` e `1.0` no JSON com o Markdown original. Ignorar só `emissao.deploy` aceitou mudar `.000000` para `.000001` com o SHA e o Markdown intactos. Recalcular `obras_lidas` em `rodar` pela quantidade de registros do balde escreveu **2** sob a injeção de **13** e fez a publicação reter o par. O controle recusou as duas adulterações e, na terceira sonda, publicou **13**. (`bin/gerar_inventario.py:490`, `bin/gerar_inventario.py:496`, `bin/gerar_inventario.py:603`, `bin/tests/test_grade_publicada.py:639`, `bin/tests/test_grade_publicada.py:888`)

### Conferência das cinco curas do c15b

| Bloqueio | Resultado na origem |
|---|---|
| Comparador | Reconstrói o esperado da Grade vinculada e recusa a troca coerente de obra e o booleano em `obras_lidas`. (`bin/gerar_inventario.py:406`, `bin/gerar_inventario.py:486`, `bin/gerar_inventario.py:501`, `bin/tests/test_grade_publicada.py:888`) |
| Balde intercalado | A primeira ocorrência fixa a ordem das seções e cada grupo acumula as obras em ordem de leitura. `ESPINHA-E`, `20/20`, `ESPINHA-E` gerou uma seção `ESPINHA-E (2)`. (`bin/placar_grade.py:459`, `bin/placar_grade.py:478`, `bin/tests/test_grade_publicada.py:913`) |
| Raspagem | A máscara opera nos valores antes de gerar os dois formatos. `col1<TAB>IVO` deu `col1 [nome]` em ambos. (`bin/gerar_inventario.py:506`, `bin/gerar_inventario.py:511`, `bin/tests/test_grade_publicada.py:926`) |
| Idempotência | Com relógio fixo, mesmo deploy e Grade, os cinco arquivos locais e os cinco públicos ficaram iguais entre tomadas privadas distintas. O par público anterior conferiu, e a tomada privada anterior foi recusada com os argumentos da segunda. (`bin/placar_grade.py:362`, `bin/gerar_inventario.py:406`, `bin/gerar_inventario.py:464`, `bin/tests/test_grade_publicada.py:938`) |
| `--check` avulso | O caso original deu `rc 0` após emissão local e `rc 1` ao adulterar só `espinha_v0.json`. O reaproveitamento ainda deixa o caso de `lista.md` acima. (`bin/gerar_inventario.py:603`, `bin/gerar_inventario.py:618`, `bin/tests/test_grade_publicada.py:973`) |

### REDs e testemunhas anteriores

- **Controle 95/95 em memória.** Repeti os nove mutantes declarados. Confiar no JSON recebido, retirar o tipo de `obras_lidas`, restaurar o `groupby`, mascarar após serializar, fixar o UUID privado e trocar `&&` por `;` deram **1 falha de asserção cada**. Publicar a rodada privada e ignorar só `grade_sha256` deram **2 cada**. Esses oito tiveram zero erros. Restaurar a lista JSON avulsa deu **1 falha e zero erros** nos 54 testes de publicação, e também **1 `TypeError`** no recorte de 95, na testemunha antiga que agora acessa `['obras']`. A sonda simulou Git e usou `[nao verificado]` nas datas de prova. (`bin/tests/test_grade_publicada.py:829`, `bin/tests/test_grade_publicada.py:888`, `bin/tests/test_grade_publicada.py:913`, `bin/tests/test_grade_publicada.py:926`, `bin/tests/test_grade_publicada.py:938`, `bin/tests/test_grade_publicada.py:973`, `bin/tests/test_grade_fonte_em_dados.py:824`, `bin/gerar_inventario.py:338`)
- **Os 90 métodos antigos continuam presentes.** Reconstruí em memória os dois blobs-pai do anexo e conferi por AST. Omitir o símbolo novo reproduziu os dois `AttributeError` antes das asserções. A adaptação da barra e dos espaços preserva a prova de aceitação e verifica os dois formatos. A contagem adaptada preserva os três resultados esperados, mas chama `dados_da_espinha` diretamente e deixa escapar o recálculo na CLI. O teste de outra emissão passou a variar o SHA da Grade. O teste avulso preserva as quatro asserções de estado ao ler `['obras']`. (`bin/tests/test_grade_publicada.py:630`, `bin/tests/test_grade_publicada.py:829`, `bin/tests/test_grade_publicada.py:840`, `bin/tests/test_grade_fonte_em_dados.py:811`)

### Padrão e escopo

- A linha LEI-AKITA do anexo nomeia **projeção reconstruível**, realizada pelo cabeçalho derivado da Grade e pelo Markdown da ESPINHA-E renderizado dos mesmos dados do JSON. A Grade da cópia conferiu com **469 obras e zero recusas**, e a ESPINHA-E leu **77** e emitiu **56** na sonda. (`app/docs/PLANO-PADROES.md:57`, `app/docs/GRADE-MESTRA.json:1`, `bin/placar_grade.py:524`, `bin/gerar_inventario.py:462`, `bin/gerar_inventario.py:482`)
- Os seis blobs da cópia coincidem com o delta fornecido. A classificação dos seis caminhos foi **mão dupla**. O juiz do wrapper classificou todos fora da lista fechada, incluindo o conteúdo anterior e atual dos dois selos. O delta fornecido acrescenta **zero `try/except`**. HEAD Git, execução integral do inventário do wrapper, suíte integral e efeito em produção [nao verificado]. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`, `bin/gerar_inventario.py:486`, `bin/placar_grade.py:459`, `bin/nome_no_texto.py:79`, `bin/relato.sh:183`, `bin/tests/test_grade_publicada.py:709`, `bin/tests/test_grade_fonte_em_dados.py:824`)

## 05/12 00:06 · sessao 059223e22838 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir o RED e o mutante, opus verificar o diff | onde: bin/suite.sh:315  
leis lidas: LEI-AKITA e rito RED-CERTO (`CLAUDE.md:8`, `.claude/skills/codex-e-agentes/SKILL.md:22`), L-001, L-002, L-005, L-007, L-074, L-123 e L-126 (`app/docs/LEIS.md:59`, `:60`, `:63`, `:65`, `:101`, `:144`, `:147`).

**O selo completo na cópia passou com `rc=0`, `Ran 87 tests in 26.219s`, `OK`.** Os casos TERM, INT e HUP passaram com as asserções originais. [app/r.md:8](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:8) [nao verificado]

**Origem e cura.** O sinal e a conclusão normal usam o mesmo escritor. Se o sinal chega durante a leitura da pista com `IFS` vazio, o escritor pode herdar esse valor e gravar segundos e nanossegundos juntos no primeiro campo. `_grava_recibo` agora usa `IFS=' '` na leitura de `date`. O selo verifica o primeiro campo do TSV. `bin/suite.sh:315`, `:369`, `:573`, `:597`, `:1040`, `bin/tests/test_suite_impacto.py:834`

**Por que uma corrida pode passar.** Com a mesma entrada de relógio, a reprodução em Bash separou os números quando o sinal chegou antes ou depois da leitura, e juntou os dois quando chegou durante a leitura. Na base, o caso de sinal passou isolado e HUP falhou no selo completo. O ambiente, o relógio e a ordem exata da corrida anterior são [nao verificado]. [app/r.md:5](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:5) [nao verificado]

**RED e mutante.** O novo teste força `IFS` vazio no caminho da VM. Na base e no mutante que remove apenas `IFS=' '` de `read -r fim ns`, ele falhou em `.isdigit()` porque o primeiro campo continha dois números separados por espaço. `bin/tests/test_suite_impacto.py:837`, `:857`, `app/r.md:6`, `:7`

Entreguei a mensagem com `padrao=n/a (instrumento)` e o resumo. Commit e certificação ficam pendentes. [app/msg_c4.txt:4](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c4.txt:4) · [app/r.md:9](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:9) [nao verificado]

## 05/12 00:04 · sessao ec0a1baa7ae0 · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED, o mutante e as suítes Django | onde: app/manage.py:11  
leis lidas: L-001 app/docs/LEIS.md:59, L-002 app/docs/LEIS.md:60, L-097(b) app/docs/LEIS.md:115, L-085 app/docs/LEIS.md:117, L-110 app/docs/LEIS.md:136, L-126 app/docs/LEIS.md:147

**Origem e cura.** No espelho, `montar_dias` chama `marcar_pontas_fora`, que preenche `fora_da_janela`, `minutos_fora` e `sentido_fora`. O template lê o marco de `hora_marco`. No calendário, `contexto_calendario` usa a mesma função para listar as pontas e preenche os quatro atributos da batida, incluindo `marco_fora`. Os dois escritores agora exigem que os minutos coincidam com o recorte publicado pelo motor para aquela ponta e dia da jornada. [app/ponto/services/espelho.py:697, app/ponto/janela_he.py:305, app/colaboradores/services/calendario.py:453, app/colaboradores/services/calendario.py:709, app/templates/ponto/espelho.html:239]

`MotorBase._saida_efetiva` mantém a batida quando a opção e a flag do RAMO2-B estão ativas e `turno_cruza_meia_noite` confirma a virada. A decisão chega às telas pela `efetivo_saida` publicada em `_carimbar_segmento`. A cauda trabalhada segue como pendência de HE. O aviso do espelho e a observação do PDF informam o estado dessa decisão. O relatório de furos continua dispensando a consulta ao motor e só recebe marcações que o calendário consegue confirmar. [app/ponto/motor_calculo_v2.py:1945, app/ponto/motor_calculo_v2.py:2087, app/ponto/janela_he.py:203, app/ponto/services/espelho.py:746, app/templates/ponto/espelho.html:189, app/relatorios/pdf_espelho.py:636, app/relatorios/furos.py:170, app/colaboradores/services/calendario.py:634]

**RED e mutante.** A sonda local executou os trechos dos dois escritores. Na base `4d9fbd6e1`, ambos exibiram “6 min depois do marco 04:00 · nao conta”, embora a saída efetiva fosse `04:06` e o motor retornasse zero minutos fora na saída. Com a cura, ambos omitiram o riscado nessa saída. No controle diurno, os seis minutos depois das `19:00` continuaram riscados. O mutante `risca_sem_recorte` fez `ponta_recortada` devolver sempre `True` e reproduziu a falha por asserção. O teste destinado a matá-lo é `test_RED_cauda_que_o_motor_conta_nao_fica_riscada_nas_telas`. [app/ponto/motor_calculo_v2.py:1945, app/ponto/janela_he.py:228, app/templates/core/_relogio_riscado.html:15, app/colaboradores/tests/test_relogio_riscado_calendario.py:127]

**Execução.** Dezesseis testes isolados de marcação e markup passaram em `unittest`, com substitutos para os imports do Django. Não rodei as suítes Django de tela nem os 12 módulos `test_ramo2b_*.py`. O comando parou no import de `django.core`, antes de carregar os testes. O RED-CERTO do teste completo e a certificação ficam com o Code e o opus verificador. [app/ponto/tests/test_janela_he_saida.py:295, app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:75, app/manage.py:11, app/docs/LEIS.md:147]

A mensagem de commit está em [app/msg_c5.txt](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/msg_c5.txt:1), com o censo dos leitores. Esta resposta entrega o corpo de `r.md`. O caminho externo de destino ficou [nao verificado]. [nao verificado]

## 05/12 00:02 · sessao 7c561519b68f · CATRACA-SEM-LINHA · verificador · origem=Code

RESUMO: verde | proximo: conferir a inteira da árvore do pouso antes das recomposições | onde: app/core/medida_turno_do_par.py:331
leis lidas: aval CATRACA-SEM-LINHA-0412-2300 (aval.txt:1), LEI-AKITA 1, 2, 5, 8 e 9 (CLAUDE.md:11, :14, :22, :29, :31), rito de mão dupla (CLAUDE.md:153, :245).

**0 bloqueios no delta c1d.** A correção passou nos 43 testes do módulo pelo roteiro em memória e no selo consumidor de `chamados`. Inteira da árvore do pouso e execução em produção: [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:28` · `app/chamados/tests/test_e3_c8c_sem_banco.py:151` · `CLAUDE.md:159`

1. **Origem.** `_gap` deduplica por nó `Assign` antes de projetar `lineno`. Duas atribuições na mesma linha contam duas. Uma atribuição encadeada ou visitada por duas guardas conta uma. A1/A2/B1/B2 guardam nós, e as portas nomeadas emitem um item por chamada. A deduplicação restante por `lineno` está na mensagem de `LookupError`, depois que o detector já decidiu rejeitar. `app/core/medida_turno_do_par.py:197` · `app/core/medida_turno_do_par.py:227` · `app/core/medida_turno_do_par.py:311` · `app/core/medida_turno_do_par.py:327` · `app/core/medida_turno_do_par.py:403`

   **Achado preexistente por texto.** `_aliases` guarda um destino por apelido. Em memória, plantei uma chamada a `parear_turnos` via `porta` antes de um segundo import que reutiliza `porta`. O último import encobriu o primeiro, o censo ficou idêntico e a catraca passou. É uma falha de resolução anterior à contagem, fora da cura c1d. `app/core/medida_turno_do_par.py:100` · `app/core/medida_turno_do_par.py:363` · `app/core/medida_turno_do_par.py:410` · `app/core/tests/test_medida_turno_do_par.py:580` · `delta.diff:5`

2. **Número na fonte.** O selo chama `m.censo(_app())` e soma `len(item['linhas'])` por `(arquivo::função, padrão)`. Medi **787 arquivos**, **9 e 75 itens** nos dois contadores publicados e **9 e 135 ocorrências** somando os respectivos mapas por par. Os dois mapas bateram com `CONTAGENS_REGISTRADAS`. Uma segunda atribuição de gap aumenta a ocorrência em ambos os mapas e mantém um item de gap em cada contador publicado. `app/core/tests/test_medida_turno_do_par.py:503` · `app/core/tests/test_medida_turno_do_par.py:562` · `app/core/medida_turno_do_par.py:420` · `app/core/medida_turno_do_par.py:447`

3. **Produção.** O delta fornecido altera o instrumento AST e seus testes, com zero `try/except` novos. Na cópia, a busca por referências encontrou imports explícitos nos testes e carregamento por caminho no leitor de host. A âncora que o medidor lê segue em `MotorBase.calcular_mes`. `delta.diff:1` · `delta.diff:15` · `app/core/medida_turno_do_par.py:22` · `app/core/tests/test_medida_turno_do_par.py:112` · `app/chamados/tests/test_e3_c8c_sem_banco.py:152` · `bin/turno_do_par_estado.py:33` · `app/ponto/motor_calculo_v2.py:2614`

4. **Catraca e allowlist.** O delta preserva o universo, a composição, o escopo das portas e os registros. A igualdade do mapa exige revisão para baixa, alta ou troca de par, inclusive quando o total coincide. O registro é a expectativa positiva do selo. `delta.diff:5` · `delta.diff:19` · `app/core/medida_turno_do_par.py:231` · `app/core/medida_turno_do_par.py:380` · `app/core/tests/test_medida_turno_do_par.py:17` · `app/core/tests/test_medida_turno_do_par.py:572` · `app/core/tests/test_medida_turno_do_par.py:628`

5. **Mutantes.** O placar informa saída `1` para `mut_gap_lineno` e `mut_gap_vinculo`. Reproduzi em memória as duas alterações correspondentes. Deduplicar por linha perde a segunda atribuição. Contar por vínculo infla uma atribuição encadeada. Também medi três atribuições iguais após deslocar o trecho e obtive `[51, 51, 51]`. O RED de gap admite um mutante por `(lineno, col_offset)` e um que só preserva `[11, 11]`. Os dois mutantes informados cobrem regressões distintas, com esse limite de cobertura. Código exato dos mutantes do anexo: [nao verificado]. `red_placar.txt:1` · `delta.diff:9` · `app/core/tests/test_medida_turno_do_par.py:611`

6. **Quem mais lê.** `bin/turno_do_par_estado.py` carrega o medidor, `bin/gerar_estado.py` publica a seção no ESTADO, e o selo de `chamados` consome o censo real. Reaplicando em memória a linha da c1c fornecida no delta, obtive o mesmo censo integral e a mesma seção renderizada na cópia. O único gap medido em ambas foi `[2614]`. `delta.diff:9` · `bin/turno_do_par_estado.py:28` · `bin/gerar_estado.py:317` · `bin/gerar_estado.py:412` · `app/chamados/tests/test_e3_c8c_sem_banco.py:151` · `app/ponto/motor_calculo_v2.py:2614`

## 05/12 00:01 · sessao 95a00dc4249a · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/r.md`

```text
RESUMO: achado 1 | proximo: medir o par do 634 nas duas arvores e cruzar as classes por fatia | onde: app/ponto/motor_calculo_v2.py:3068
leis lidas: L-031 app/docs/LEIS.md:79, L-032 app/docs/LEIS.md:80, L-093 app/docs/LEIS.md:111, L-097 app/docs/LEIS.md:115, L-085 app/docs/LEIS.md:117, L-091 app/docs/LEIS.md:124
```

**634, competência 10, jornada de 10/10.** O anexo relata trabalhado de 5,983 → 5,074 h, atraso de 4,963 → 5,926 h e noturnas de 4,935 → 4,989 h. São rubricas do dia. A atribuição da diferença a um par específico, os horários das batidas, o DNA e a classe de motor desse dia ficam [nao verificado]. `laudo_final_c4.md` fornecido, item 1, e `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:101` para o movimento mensal citado no laudo.

**Mudança que pode produzir a perda.** No main, o 12x36 mede até a saída recortada pela janela de HE e desconta a pausa julgada se essa duração passar de **360 min**. Na obra, a janela pode devolver a saída batida para o trabalhado e reservar o marco para a base da HE. O gatilho do desconto passa então a ler a duração **integral**, com a cauda. Se o trecho até o marco ficava em até 360 min e a cauda faz passar de 360, a obra desconta uma pausa que o main deixava no trabalhado. Quando a pausa descontada é maior que a cauda adicionada, o par perde trabalhado. O Comercial tem o mesmo mecanismo com **240 min**. [Main 12x36](/home/ronald/wt-ramo2b-antes-222647/app/ponto/motor_calculo_v2.py:2966) · [Main Comercial](/home/ronald/wt-ramo2b-antes-222647/app/ponto/motor_calculo_v2.py:3407) · [Obra, saída efetiva](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1934) · [Obra 12x36](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3068) · [Obra Comercial](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3530)

**Como o atraso pode subir.** O teto da L-093 usa o previsto menos a soma de `minutos_trabalhados + minutos_fora_janela`. No main, a cauda recortada ia para `minutos_fora_janela`. Na obra, quando a saída batida é aceita, essa cauda entra no trecho integral e sai de `minutos_fora_janela`. Se a pausa recém-descontada reduz a soma que o teto lê, o teto sobe e pode deixar passar mais atraso já apurado. O noturno segue a saída efetiva e os intervalos entregues à função de noturnas, portanto pode subir junto. [Main, cauda recortada](/home/ronald/wt-ramo2b-antes-222647/app/ponto/motor_calculo_v2.py:1894) · [Obra, saída batida](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1943) · [Obra, teto](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1318) · [Obra, noturnas](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1114)

**Resposta da L-097 emendada.** A emenda diz que “nenhum par perde trabalhado”. A cauda após o marco entra no trabalhado e no noturno, e a janela classifica a HE desse trecho. A L-032 continua mandando descontar a pausa cadastrada. Se o mesmo par e a mesma pausa passarem a perder trabalhado só porque a cauda acionou o gatilho, a emenda não sustenta a perda. Para o 634, falta conferir as pontas efetivas, `intra_descontada_min`, `fora_janela_min` e o atraso antes e depois do teto [nao verificado]. [L-097](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/docs/LEIS.md:115) · [L-032](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/docs/LEIS.md:80) · [Teto no fechamento do motor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3010)

**Escopo por motor.** O fechamento monta o motor por fatia via `get_motor_cct`, que delega a escolha da classe a `get_motor`. A sonda registra as classes efetivamente instanciadas, inclusive quando há troca de vínculo, e emite `sem_motor_observado` quando a leitura não passa pela fábrica para aquele ID. A afirmação “move só 12x36 e Comercial” segue [nao verificado]. [Fatia](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/services/fechamento.py:871) · [Fábrica CCT](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/core/regua_cct.py:428) · [Seletor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3928)

Os blocos abaixo são o conteúdo dos três arquivos, entregue em texto pela restrição de só leitura. Validei em memória a sintaxe Python e Bash e exercitei o parser com entrada sintética. O layout integral de `comparacao.txt`, a cobertura real do parser e a execução na sombra ficam [nao verificado]. O lançador usa a árvore da obra indicada no pedido. Em execução futura, o próprio wrapper repõe a lavra na sombra e lê o snapshot de produção. [bin/sombra.sh:136](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/bin/sombra.sh:136) · [bin/sombra.sh:615](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/bin/sombra.sh:615)

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/drill_634.py`

```python
import json
import sys
from datetime import date, timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from core.feriados import feriados_do_colab
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento

from django.utils import timezone

from core import regua_cct
from escala.alimentacao import vinculo_do_dia
from ponto import turnos


CID = 634
ANO, MES = 2026, 10
ALVO = date(ANO, MES, 10)
UM_DIA = timedelta(days=1)
DIAS = (ALVO - UM_DIA, ALVO, ALVO + UM_DIA)


class ErroSonda(RuntimeError):
    pass


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def iso(valor):
    return valor.isoformat() if valor is not None else None


def local(instante):
    return timezone.localtime(instante) if instante is not None else None


def interessa(jornada, *instantes):
    return jornada in DIAS or any(t is not None and local(t).date() in DIAS for t in instantes)


def batida(b):
    return None if b is None else {
        "id": b.pk, "local": iso(local(b.timestamp)),
        "tipo_gravado": b.tipo, "is_intervalo": b.is_intervalo,
    }


def intervalos_json(intervalos):
    return [[iso(local(a)), iso(local(z))] for a, z in intervalos]


def periodo_json(p):
    return dict(
        entrada=iso(local(p.entrada)), saida=iso(local(p.saida)),
        entrada_efetiva=iso(local(p.efetivo_entrada)),
        saida_efetiva=iso(local(p.efetivo_saida)),
        intervalos_do_motor=intervalos_json(p.intervalos_do_motor),
        trabalhado_min=p.minutos_trabalhados, atraso_min=p.minutos_atraso,
        antecipada_min=p.minutos_saida_antecipada,
        noturno_relogio_min=p.minutos_noturnos_relogio,
        noturno_legal_min=p.minutos_noturnos_legais,
        intra_descontada_min=p.intra_descontada, fora_janela_min=p.minutos_fora_janela,
        base_he_min=getattr(p, "minutos_base_da_he", None),
        fim_base_he=iso(local(getattr(p, "saida_da_base_da_he", None))),
    )


def medir():
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    parear_original = turnos.parear_turnos
    fabrica_original = regua_cct.get_motor_cct
    captura = {}

    def colher(objeto, retornar_objeto):
        # app/ponto/services/fechamento.py:778-780, 1280
        chamador = sys._getframe(1)
        dados = chamador.f_locals
        if chamador.f_code is recalcular.__code__ and dados.get("fechamento") is objeto:
            captura.update(
                colab=dados["colab"], batidas=dados["batidas"],
                celulas=dados["_cels_lote"], escalas=dados["escalas_periodo"],
                resultado=dados["resultado"], r_orfa=dados.get("_r_orfa"),
                dias_orfaos=dados["_dias_orfaos"],
            )
        return forma_original(objeto, retornar_objeto)

    def observar_pareamento(*args, **kwargs):
        # app/ponto/motor_calculo_v2.py:551; app/ponto/turnos.py:1192
        chamador = sys._getframe(1)
        resposta = parear_original(*args, **kwargs)
        for t in resposta:
            if interessa(t.data_turno, *(b.timestamp for b in t.batidas)):
                emitir(
                    tipo="parear_turnos", dia_turno=iso(t.data_turno),
                    chamada=f"{chamador.f_code.co_filename}:{chamador.f_lineno}",
                    entrada=batida(t.entrada), saida=batida(t.saida),
                    batidas=[batida(b) for b in t.batidas],
                    intervalos=intervalos_json(turnos.intervalos_do_turno(t)),
                    aberto=t.aberto, cruza_meia_noite=t.cross_meianoite,
                )
        return resposta

    def observar_motor(*args, **kwargs):
        motor = fabrica_original(*args, **kwargs)
        calcular = motor.calcular_periodo

        def observar_periodo(entrada, saida, intervalos=(), *, dia_jornada=None):
            # app/ponto/motor_calculo_v2.py:2742-2745
            p = calcular(entrada, saida, intervalos, dia_jornada=dia_jornada)
            if interessa(dia_jornada, p.entrada, p.saida):
                emitir(
                    tipo="calcular_periodo", motor=type(motor).__name__,
                    fonte=f"{calcular.__code__.co_filename}:{calcular.__code__.co_firstlineno}",
                    dia_jornada=iso(dia_jornada), intervalos_recebidos=intervalos_json(intervalos),
                    **periodo_json(p),
                )
            return p

        motor.calcular_periodo = observar_periodo
        return motor

    with patch.object(fechamento, "_forma_da_leitura", new=colher), \
         patch.object(turnos, "parear_turnos", new=observar_pareamento), \
         patch.object(regua_cct, "get_motor_cct", new=observar_motor):
        leitura = recalcular(
            MES, ANO, colaborador_ids=[CID], somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )

    if not isinstance(leitura.get(CID), FechamentoMensal) or not captura or captura["colab"].pk != CID:
        raise ErroSonda("fechamento sem captura da apuracao corrente")

    # app/escala/alimentacao.py:238; app/escala/models.py:1109, 1708
    celulas = captura["celulas"]
    for dia in DIAS:
        cel = celulas.get((CID, dia))
        ec = vinculo_do_dia(CID, dia, captura["escalas"], celulas=celulas)
        marcos = ec.marcos_do_dia(dia, celulas=celulas) if ec is not None else None
        emitir(
            tipo="dia", dia=iso(dia), vinculo=ec.pk if ec is not None else None,
            celula=cel.pk if cel is not None else None,
            dna=cel.dna if cel is not None else None,
            marcos=dict(zip(("hi", "hf", "hii", "hfi"), map(iso, marcos))) if marcos else None,
            batidas_apuraveis=[
                batida(b) for b in captura["batidas"] if local(b.timestamp).date() == dia
            ],
        )

    # app/ponto/services/fechamento.py:395-422, 975-990
    for origem, r in (("fatia", captura["resultado"]), ("orfao", captura["r_orfa"])):
        if r is None:
            continue
        for grupo, periodos in (("normal", r.periodos), ("folga_trabalhada", r.periodos_ft)):
            for p in periodos:
                dia = r.dia_da_jornada.get(id(p))
                if origem == "orfao" and local(p.entrada).date() not in captura["dias_orfaos"]:
                    continue
                if interessa(dia, p.entrada, p.saida):
                    emitir(tipo="periodo_final", origem=origem, grupo=grupo, dia_jornada=iso(dia),
                           **periodo_json(p))


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise ErroSonda("use uma sessao autocommit configurada para sombra_db")
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo sombra/juliani")
        emitir(tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO, mes=MES, colab=CID)
        medir()
        transaction.set_rollback(True)
    emitir(tipo="resumo", colab=CID, dias=list(map(iso, DIAS)))


main()
```

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/classe_por_motor.py`

```python
import json
import re
import sys
from pathlib import Path
from unittest.mock import patch

from django.db import connection, transaction

from core import regua_cct
from ponto.motor_calculo_v2 import get_motor
from ponto.services import fechamento


ANO = 2026
MESES = (10, 11, 12)
CABECALHO = re.compile(
    r"^\W*(?:(?:comp(?:et[eê]ncia)?\.?|m[eê]s)\s*[:=]?\s*(10|11|12)\b"
    r"|(10|11|12)/2026\b|2026-(10|11|12)\b)", re.I
)
COLAB = re.compile(r"\b(?:col(?:ab(?:orador)?)?|cid)[\s_:#=-]*(\d+)\b", re.I)
COLUNA_ID = re.compile(r"^\s*\|?\s*(\d+)\s*(?=\||:|,|\s)", re.I)
CAMINHO = Path(globals().get("CAMINHO_COMPARACAO", "/sombra/comparacao.txt"))


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def alvos():
    ids = {mes: {} for mes in MESES}
    cabecalhos = set()
    mes = None
    with CAMINHO.open(encoding="utf-8") as arquivo:
        for numero, linha in enumerate(arquivo, 1):
            cabecalho = CABECALHO.match(linha)
            if cabecalho:
                mes = int(next(grupo for grupo in cabecalho.groups() if grupo))
                cabecalhos.add(mes)
            if mes is None:
                continue
            encontrados = COLAB.findall(linha)
            if not encontrados and ("->" in linha or "→" in linha):
                coluna = COLUNA_ID.match(linha)
                encontrados = [coluna[1]] if coluna else []
            for cid in encontrados:
                ids[mes].setdefault(int(cid), []).append(numero)
    if cabecalhos != set(MESES) or 634 not in ids[10]:
        raise RuntimeError("formato de comparacao.txt sem as tres competencias ou sem 634 na 10")
    return ids


def medir(mes, ids):
    fabrica = regua_cct.get_motor_cct
    recalcular = fechamento.recalcular_fechamento_mes
    motores = {cid: [] for cid in ids}

    def colher(colaborador, competencia, **kwargs):
        chamador = sys._getframe(1)
        motor = fabrica(colaborador, competencia, **kwargs)
        if chamador.f_code.co_filename != recalcular.__code__.co_filename:
            return motor
        dados = chamador.f_locals
        if chamador.f_code.co_name == "_montar_motor":
            esc = dados["esc"]
            contexto = dict(vinculo=esc.pk, inicio=competencia.isoformat(),
                            fim=dados["fatia_fim"].isoformat())
        elif chamador.f_code is recalcular.__code__ and "_dias_orfaos" in dados:
            contexto = dict(vinculo=None, dias_orfaos=[d.isoformat() for d in dados["_dias_orfaos"]])
        else:
            return motor
        motores[colaborador.pk].append(dict(
            classe=type(motor).__name__,
            chamada=f"app/ponto/services/fechamento.py:{chamador.f_lineno}",
            fabrica=f"app/core/regua_cct.py:{fabrica.__code__.co_firstlineno}",
            seletor=f"app/ponto/motor_calculo_v2.py:{get_motor.__code__.co_firstlineno}",
            **contexto,
        ))
        return motor

    with patch.object(regua_cct, "get_motor_cct", new=colher):
        leitura = recalcular(
            mes, ANO, colaborador_ids=sorted(ids), somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )
    for cid in sorted(ids):
        emitir(tipo="classe", mes=mes, colab=cid, linhas_comparacao=ids[cid],
               motores=motores[cid], situacao="apurado" if motores[cid] else "sem_motor_observado",
               mensal_retornado=cid in leitura)


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise RuntimeError("use uma sessao autocommit configurada para sombra_db")
    ids = alvos()
    contagens = {mes: len(alvos_mes) for mes, alvos_mes in ids.items()}
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise RuntimeError("banco ou schema fora do alvo sombra/juliani")
        emitir(tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO, por_mes=contagens)
        for mes in MESES:
            if ids[mes]:
                medir(mes, ids[mes])
        transaction.set_rollback(True)
    emitir(tipo="resumo", por_mes=contagens, total=sum(contagens.values()))


main()
```

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/lanca_drill.sh`

```bash
#!/bin/bash
set -uo pipefail
cd /home/ronald/saas-hasner || exit 1
D="$PWD/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5"
antes=/home/ronald/wt-ramo2b-antes-222647
obra=/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542

SOMBRA_ARVORE="$antes/app" SOMBRA_TRAVA_TIMEOUT=7200 \
  bash bin/sombra.sh --com-a-sombra RAMO2-B-EM-TURNO-QUE-CRUZA-drill-c5 -- \
  bash -euo pipefail -c '
    carimbo=$(sha256sum .sombra_stamp)
    dia=$(TZ=America/Sao_Paulo date +%F)
    drill=$(mktemp "$PWD/logs/sombra/ramo2b_c5.XXXXXXXX.py")
    classe=${drill%.py}.classe.py
    comparacao=${drill%.py}.comparacao.txt
    limpar() { rm -f -- "$drill" "$classe" "$comparacao"; }
    trap limpar EXIT

    cp -- "$3/drill_634.py" "$drill"
    cp -- "$3/../diff_frota_c4/comparacao.txt" "$comparacao"
    {
      printf "CAMINHO_COMPARACAO = \"/sombra/%s\"\n" "${comparacao##*/}"
      cat -- "$3/classe_por_motor.py"
    } >"$classe"

    rodar() {
      SOMBRA_ARVORE="$1/app" bash bin/sombra.sh --rodar "$2" "ramo2b_c5_$3" >"$4" 2>&1
      /bin/grep -q "^JSONDUMP .*\"tipo\": \"resumo\"" "$4"
    }
    rodar "$1" "${drill##*/}" main "$3/main.wrapper"
    rodar "$2" "${drill##*/}" obra "$3/obra.wrapper"
    rodar "$2" "${classe##*/}" classe "$3/classe.wrapper"

    test "$carimbo" = "$(sha256sum .sombra_stamp)"
    test "$dia" = "$(TZ=America/Sao_Paulo date +%F)"
    for lado in obra classe; do
      /bin/grep "^lavra_de_prod=OK " "$3/main.wrapper" |
        cmp - <(/bin/grep "^lavra_de_prod=OK " "$3/$lado.wrapper")
    done
  ' bash "$antes" "$obra" "$D" >"$D/par.out" 2>&1 </dev/null
rc=$?
printf "rc=par:%s antes=c9e7cf39c obra=4d9fbd6e1 %s\n" "$rc" "$(date +%H:%M:%S)" >"$D/drill.rc"
exit "$rc"
```

## 05/12 00:00 · sessao 8493a7657bb6 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessao roda os 13 modulos do recorte | onde: app/manage.py:11
leis lidas: LEI-AKITA (CLAUDE.md:8), RED-CERTO (bin/codex_pergunta.sh:897), L-037 (app/docs/LEIS.md:85), L-126 (app/docs/LEIS.md:147), Single Source of Truth (app/docs/GLOSSARIO.md:11)

A c24 substitui `lê` por `le` e `marcação` por `marcacao` na docstring do selo do PDF. A comparação byte a byte com `f5e55aa06` confirmou que só essa linha mudou. A declaração `coding: ascii`, as asserções, os nomes dos testes e a lógica foram preservados. A mensagem de commit está em `app/msg_c24.txt`. [Declaração](/home/ronald/wt-codex-razao-da-sobra-220856/app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py:1) · [Correção](/home/ronald/wt-codex-razao-da-sobra-220856/app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py:75) · [Mensagem](/home/ronald/wt-codex-razao-da-sobra-220856/app/msg_c24.txt:1)

**RED e mutante.** Antes da correção, `PYTHONDONTWRITEBYTECODE=1 python3 -c 'import relatorios.tests.test_pdf_le_o_juiz_do_dia'` saiu com rc 1. Na c24, `SourceFileLoader.source_to_code` compilou o arquivo com rc 0. O mutante reintroduziu apenas o `ê` de `lê` em memória, com `coding: ascii` preservado. O carregador saiu com rc 1 e repetiu o mesmo erro da c23, `SyntaxError: 'ascii' codec can't decode byte 0xc3 in position 4386: ordinal not in range(128)`. Essa prova de carregamento é o teste de regressão desta volta. [Linha do mutante](/home/ronald/wt-codex-razao-da-sobra-220856/app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py:75) [nao verificado]

**Comando executado em `app/`**

```bash
set -euo pipefail
export PYTHONDONTWRITEBYTECODE=1
files=$(git diff --name-only --relative 0473b86e3..HEAD)
while IFS= read -r p; do
  if [[ $p == *.py ]]; then
    python3 -c 'import ast,sys; ast.parse(open(sys.argv[1],"rb").read(), filename=sys.argv[1])' "$p"
    printf 'ast.parse %s rc=0\n' "$p"
  fi
  if head -n 2 "$p" | LC_ALL=C grep -aqEi '^[[:blank:]]*#.*coding[:=][[:blank:]]*ascii\b'; then
    count=$({ LC_ALL=C grep -aoP '[\x80-\xFF]' "$p" || [[ $? -eq 1 ]]; } | wc -l)
    printf 'grep %s: bytes nao-ASCII=%s\n' "$p" "$count"
    [[ $count == 0 ]]
  fi
done <<< "$files"
```

**Saída**

```text
ast.parse core/tests/test_medida_turno_do_par.py rc=0
ast.parse escala/tests/test_escala_nao_descreve_c5_sem_banco.py rc=0
ast.parse ponto/services/espelho.py rc=0
ast.parse ponto/tests/test_e5_evento_mantem_o_gravado.py rc=0
ast.parse ponto/tests/test_os6_lastro_sem_banco.py rc=0
ast.parse ponto/tests/test_ramo2_heranca_vao.py rc=0
ast.parse ponto/tests/test_razao_sobra_c11_sem_banco.py rc=0
ast.parse relatorios/pdf_espelho.py rc=0
ast.parse relatorios/tests/test_pdf_le_o_juiz_do_dia.py rc=0
grep relatorios/tests/test_pdf_le_o_juiz_do_dia.py: bytes nao-ASCII=0
```

**Recorte Django.** A checagem de entrada do runner saiu com rc 1 e `ModuleNotFoundError: No module named 'django.core'`. A execução dos 13 módulos fica com a sessão, com o resultado [nao verificado]. A certificação segue com o Code e o verificador. [Entrada do runner](/home/ronald/wt-codex-razao-da-sobra-220856/app/manage.py:11) · [Rito de certificação](/home/ronald/wt-codex-razao-da-sobra-220856/bin/codex_pergunta.sh:897)

## 04/12 23:55 · sessao 62f9595612cf · SUITE-POR-IMPACTO · construtor · origem=Code

Entreguei a c3 com o [relatório RED-CERTO](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:13) e a [mensagem de commit](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c3.txt:1). [nao verificado]

O selo local rodou 86 testes em cada versão. O HEAD c2 deu **11 FAIL e 0 ERROR**. A c3 deu **0 FAIL e 0 ERROR**. O pouso simulado com `argv=core` e `Ran 7` gravou `recorte` e contribuiu zero ao numerador de inteiras do ESTADO. [Placar](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:15) · [Teste do ESTADO](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1022) [nao verificado]

Os seis mutantes falharam nas asserções esperadas, todos com zero `ERROR`. [Resultados por mutante](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:25) [nao verificado]

- **Sinal:** suprimiu o recibo do tratador precoce. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:355) [nao verificado]
- **Segundo host:** restaurou a condição que omitia o desfecho sem ID. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:1037) [nao verificado]
- **Captura da VM:** trocou o encerramento com recibo por `exit 3`. O c2 já gravava a linha na falha simples de `mktemp`. Nesse caso, o RED no HEAD cobrou a identificação explícita da etapa de captura. [Relatório](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:29) [nao verificado]
- **Escopo:** ignorou `AMBIENTE argv=` e classificou pelos argumentos enviados. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:323) [nao verificado]
- **Label inválida:** trocou o encerramento com recibo por `exit 1`. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:422) [nao verificado]
- **`VOLTA_PORQUE`:** desativou a guarda que preserva o TSV antes da escrita. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:257) [nao verificado]

Suite real, efeito em produção e certificação do Code e do opus [nao verificado]. [nao verificado]

## 04/12 23:51 · sessao 3ce3c01ab3aa · CATRACA-SEM-LINHA · construtor · origem=Code

A c1d conta a herança por nó `Assign`. Duas atribuições reconhecidas na mesma linha publicam `[11, 11]` nos dois contadores, e a catraca rejeita a ocorrência extra. [Medidor](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/medida_turno_do_par.py:331) · [Teste](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:611) [nao verificado]

**Ran 43 tests / OK** pelo roteiro sem banco em memória. A invocação direta encontrou `django.test` ausente. O censo dos 787 arquivos deu as mesmas contagens na c1c e na c1d, sem ajustes em `CONTAGENS_REGISTRADAS`. A conferência dos leitores está no relatório. [r.md](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:6)

- **Deduplicar `_gap` por `lineno`** reproduziu o RED da c1c. Ambos os contadores publicaram `[11]` e a catraca aceitou a ocorrência extra. Três falhas de asserção, zero erros. [RED do gap](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:620)
- **Contar cada vínculo de `_gap`** fez uma atribuição encadeada contar duas vezes. Uma falha de asserção, zero erros. [Controle por nó](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:624)
- **Deduplicar `_scan` por `(linha, coluna)`** fez `entrada.date().date()` publicar `[2]` em vez de `[2, 2]`. Uma falha de asserção, zero erros. [RED de B1](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:597)

O commit ficou pendente pela proibição de `git commit` no brief. Mensagem para o Code `CATRACA-SEM-LINHA c1d: contar heranças pelo nó AST`. Certificação, suite inteira, pouso e produção [nao verificado]. [Entrega](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:23) [nao verificado]

## 04/12 23:44 · sessao efe5b4415809 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A cura c7 está na cópia. O evento de folga reescrita pede ao cartório que lavre a cobrança na ata, preservando o veredito humano `trabalhou`. Evento, comando e cartório consultam o mesmo juiz. O cartório retrata pela porta que aplica a retenção do BUG 31 e a cerca de competência. [Cura e censo em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:5)

**Testes sem banco:** `Ran 59 / OK` no recorte principal. Os recortes adicionais deram `Ran 27 / OK`, `Ran 35 / OK` e `Ran 2 / OK`. Os 16 mutantes c7 morreram por asserção, com zero erros. [Resultados em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:37) [nao verificado]

Os mutantes retiram cada guarda do juiz, restauram o atalho da folga, suprimem a relavratura, pulam a consulta ou a porta canônica, desviam a folga para o fecho por marco, movem `marcos_acesos` para fora do `engolir` e devolvem a lavra do admin ao fim do fecho. [Mutantes e comando de execução](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:21)

O commit ficou pendente pela proibição de commit e de escrita em `.git` no brief. A suíte inteira c7, os casos ORM e a certificação pelo Code e pelo opus final estão [nao verificado]. [Limites da entrega](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:42) [nao verificado]

## 04/12 23:43 · sessao 9627b42f9476 · CATRACA-SEM-LINHA · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: contar a herança por gap por nó, provar o RED e certificar a inteira | onde: app/core/medida_turno_do_par.py:331
leis lidas: aval.txt:1, CLAUDE.md:11–32, CLAUDE.md:153–161, CLAUDE.md:239–246, app/docs/LEIS.md:97, .claude/skills/cura-e-selos/SKILL.md:31–51, .claude/skills/raias-e-pouso/SKILL.md:41–49

**1. B1 foi curado na origem.** `_scan` guarda os próprios nós da AST em conjuntos e só depois extrai `lineno`, preservando repetições. Em memória, duas chamadas na mesma linha deram `[2, 2]`, inclusive `entrada.date().date()`, cujos dois nós começam na mesma coluna. Decorador de função, expressão multilinha e compreensão também preservaram cada chamada reconhecida. A compreensão conta sítios sintáticos, independentemente do número de iterações. Corpos de `lambda` continuam fora da visita, assim como chamadas soltas no módulo e decoradores de classe fora de uma unidade de função. `app/core/medida_turno_do_par.py:79–83,118–128,169–180,197–228`, `app/core/tests/test_medida_turno_do_par.py:597–606`

**Bloqueio remanescente.** `_gap` ainda deduplica por `lineno`. Dupliquei em memória a atribuição reconhecida `data_jornada = _prev_dj` na mesma linha do `_mini()`. A saída ficou `[11]` e a catraca passou. Com a segunda atribuição na linha seguinte, a saída virou `[11, 12]` e a catraca rejeitou. A falha é preexistente e atinge os dois contadores, pois ambos recebem o mesmo sítio nomeado. O contrato da catraca inclui ocorrências nomeadas. A correção deve deduplicar pelo nó `Assign` antes de projetar a linha, pois o detector guarda triplas por vínculo de atribuição. `app/core/medida_turno_do_par.py:311–331,412–437`, `app/core/tests/test_medida_turno_do_par.py:25–26,470–489,562–582`

**2. Os 14 acréscimos são reais no censo AST.** Reconstituí o medidor c1b pelo delta em memória e conferi o prefixo de blob `deff5df19` do anexo. Sobre os mesmos 787 arquivos da cópia, a soma de ocorrências da catraca de `derivacoes_de_dia` foi de **121 para 135**. Em cada linha abaixo há dois `ast.Call` B1 distintos. A base creditava uma ocorrência por linha e a cura credita as duas. As colunas começam em 1. `delta.diff:1–36`, `app/core/medida_turno_do_par.py:197–228,446–452`, `app/core/tests/test_medida_turno_do_par.py:316–332,562–574`

| Função | Contagem | Linhas e colunas dos pares de nós |
|---|---:|---|
| `autoridade_do_periodo` | 2 → 4 | `app/ponto/services/espelho.py:1025` (53, 65), `app/ponto/services/espelho.py:1044` (57, 69) |
| `_so_a_data` | 1 → 2 | `app/ponto/services/fechamento.py:1757` (16, 84) |
| `recalcular_fechamento_mes` | 8 → 14 | `app/ponto/services/fechamento.py:802` (47, 71), `:804` (53, 68), `:810` (33, 64), `:830` (42, 57), `:901` (39, 54), `:999` (47, 62) |
| `Command._antes` | 6 → 7 | `app/relatorios/management/commands/diff_extrato_parcial.py:58` (46, 61) |
| `Command.handle` | 3 → 6 | `app/relatorios/management/commands/diff_extrato_parcial.py:102` (26, 61), `:106` (44, 59), `:140` (62, 77) |
| `extrato_parcial` | 2 → 3 | `app/relatorios/views.py:553` (22, 57) |

A atribuição dessas fontes à base segue o delta fornecido. A árvore completa de `5703b3d09` é [nao verificado].

**3. Produção e classificação do pouso.** O delta fornecido altera o instrumento AST e seu teste, com zero `try/except` novos. A busca na cópia encontrou o import direto nos testes e o carregamento dinâmico pelo publicador operacional do ESTADO. Nenhum import pelo código de negócio apareceu na busca. A execução do publicador no host real é [nao verificado]. `delta.diff:1`, `app/core/medida_turno_do_par.py:22–23,197–228`, `app/core/tests/test_medida_turno_do_par.py:112,597–606`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151–160`, `bin/turno_do_par_estado.py:24–36`, `bin/gerar_estado.py:312–320`

Com os dois caminhos do delta, o juiz executável devolveu **MÃO DUPLA**, como pede o aval. A revisão pode aplicar o rigor adotado na c1b. O diff efetivo de pouso, o pouso próprio antes das recomposições e a inteira verde são [nao verificado]. A inteira é exigida também em mão dupla. `aval.txt:1`, `bin/mao_unica.py:199–237`, `bin/disjuntor.py:2159–2166`, `CLAUDE.md:153–161,239–246`

**4. O delta não afrouxou a comparação nem criou allowlist.** As seis chaves já registradas receberam as multiplicidades medidas. O teste exige igualdade por `(função, padrão)` e mantém as checagens de identidade e composição. As exclusões estruturais continuam no próprio medidor. A igualdade cobra a correspondência com o registro da cópia, enquanto a auditoria do delta é que prova a procedência de uma alta no registro. `app/core/medida_turno_do_par.py:231–243,379–411`, `app/core/tests/test_medida_turno_do_par.py:316–335,508–518,546–578`

**5. Os REDs matam a deduplicação por linha.** Reproduzi `mesma_base` com o scanner c1b e `mut_set` com o `set` na projeção final. Em ambos, o RED sintético falhou com `[2, 2]` esperado e `[2]` obtido, antes da asserção da catraca. Rodei também o seletor do registro real, que falhou em ambos. Cada execução de dois seletores teve **2 FAIL e 0 ERROR**. A cura passou os **42 testes do módulo** pelo roteiro em memória. O alcance do RED tem um limite concreto: um mutante que deduplica por `(linha, coluna)` passou os 42 testes, mas perdeu um nó de `entrada.date().date()`. A cura atual preserva esse nó. `red_placar.txt:1`, `app/core/tests/test_medida_turno_do_par.py:28–36,49–52,572–606`, `app/core/medida_turno_do_par.py:197–228`

**6. Leitores e números.**

- **ESTADO e selo de host.** Nas duas versões, o medidor publicou `numero=9/75` para pareadores e derivações, `A1/A2/B1/B2=6/15/72/190` e as mesmas listas de classificação. O `121 → 135` pertence à soma da catraca de ocorrências. O JSON e a tabela do ESTADO recebem as linhas repetidas, com até oito posições por item na tabela. O ESTADO também publica a nota desatualizada de `NAO_VE` sobre as linhas e `LINHAS_REGISTRADAS`. `app/core/medida_turno_do_par.py:51–62,424–442`, `app/core/tests/test_medida_turno_do_par.py:562–574`, `bin/turno_do_par_estado.py:30–74,78–84`, `bin/tests/test_turno_do_par_estado.sh:30–43`
- **Outros testes.** E3 C8C e seu mutante `dia_derivado_do_slot` usam o número de itens e a lista de funções. O seletor global, E3 pós-suite, E3 R3 C12 e E4B C4 também carregam a catraca completa e recebem o registro atualizado. O mutante B2 de E4B atua em `CLASSIFICAR`, cuja lista ficou igual. `app/chamados/tests/test_e3_c8c_sem_banco.py:151–162`, `app/chamados/tests/e3_c8c_mutantes.py:50–51`, `bin/selos_globais_da_volta.txt:1`, `app/chamados/tests/e3_pos_suite_sem_banco.py:20–24,120–125`, `app/chamados/tests/e3_r3_c12_verificar.py:77–84`, `app/chamados/tests/e4b_c4_verificar.py:218–226,242–249`
- **Mutantes externos de registro.** E3 R3 C12 troca `regularizar_retorno` de 1 para 2. Feriado Um Juiz troca `dias_ferias_com_batida` para 2. As duas chaves estão fora das seis alteradas e o seletor que esses mutantes chamam foi preservado. A execução desses roteiros externos nesta volta é [nao verificado]. `app/chamados/tests/e3_r3_c12_mutantes.py:32–34,49–61`, `app/ponto/tests/feriado_um_juiz_mutantes.py:655–666`, `app/core/tests/test_medida_turno_do_par.py:316–332,576–578`

## 04/12 23:43 · sessao 9bcc7c26d696 · - · - · origem=Ronald (tmux)

**A cura de B1 está na origem.** `_scan` preserva nós AST distintos até publicar a lista de linhas. Em memória, cadeia com mesma coluna, decorador, chamada multilinha e compreensão preservaram duas ocorrências. Lambdas seguem fora do percurso. `app/core/medida_turno_do_par.py:79`, `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:228`.

**Colapso restante em `heranca_por_gap`.** Dupliquei em memória a atribuição reconhecida da `_mini`. Na mesma linha, o medidor publicou `[11]` e a catraca passou. Na linha seguinte, publicou `[11, 12]` e a catraca falhou. O retorno de `_gap` deduplica o número de linha. O teste de gap existente combina uma atribuição reconhecida e uma desconhecida, deixando duas reconhecidas sem cobertura. `app/core/medida_turno_do_par.py:323`, `app/core/medida_turno_do_par.py:331`, `app/core/medida_turno_do_par.py:419`, `app/core/tests/test_medida_turno_do_par.py:470`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:580`, `app/core/tests/test_medida_turno_do_par.py:690`.

**Sem allowlist nova ou afrouxamento no delta.** Os seis valores atualizados pertencem a chaves existentes. A catraca compara dicionários de contagens por igualdade. Exclusões estruturais e escopo das portas continuam no instrumento, e a composição continua congelada em teste. `app/core/tests/test_medida_turno_do_par.py:313`, `app/core/tests/test_medida_turno_do_par.py:516`, `app/core/tests/test_medida_turno_do_par.py:562`, `app/core/medida_turno_do_par.py:239`, `app/core/medida_turno_do_par.py:379`, `app/core/medida_turno_do_par.py:403`.

**RED reproduzido.** A c1c passou os 42 testes do módulo pelo roteiro em memória. O scanner c1b reconstruído pelo delta e `mut_set` falharam em `[2, 2] != [2]`, cada um com 1 FAIL e 0 ERROR. Um mutante independente no agregador, usando `len(set(...))`, morreu na segunda asserção. Um colapso apenas de A1 deixou os 42 testes verdes. Deduplicar por linha e coluna deixou o RED novo verde, mas colapsou `entrada.date().date()` em sonda separada. `app/core/tests/test_medida_turno_do_par.py:28`, `app/core/tests/test_medida_turno_do_par.py:51`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:597`, `app/core/medida_turno_do_par.py:228`.

**Mão dupla.** O juiz canônico consultado com os dois caminhos do delta retornou rc 0, `mao dupla`. Inteira do projeto e pouso [não verificado]. `bin/mao_unica.py:220`, `bin/mao_unica.py:281`, `CLAUDE.md:153`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 23:42 · sessao f2417ee0b24e · - · - · origem=Ronald (tmux)

B1 está curado na origem. `_scan` registra a identidade dos nós antes de publicar as linhas, e a catraca conta o comprimento da lista por função e critério. Confirmei duas chamadas na mesma linha e com a mesma coluna inicial, inclusive em expressão multilinha. Decoradores de função e compreensões são percorridos. Lambdas, decoradores de classe e corpo de módulo ficam fora do recorte. `app/core/medida_turno_do_par.py:79–83,118–128,197–228,353–357,397–400`; `app/core/tests/test_medida_turno_do_par.py:562–582`.

A catraca ainda aceita uma segunda atribuição reconhecida de `heranca_por_gap` na mesma linha. Em memória, dupliquei `data_jornada = _prev_dj` no `_mini`. O item publicou `[11]` antes e depois, e `_catraca_fontes` passou. A origem do colapso é o `set` de linhas que `_gap` devolve. `app/core/medida_turno_do_par.py:311–331,412–422`; `app/core/tests/test_medida_turno_do_par.py:470–488,580–582`; `app/ponto/motor_calculo_v2.py:2614`.

Recomputar o censo nos 787 arquivos da cópia com a deduplicação anterior e com a atual deu 121→135 ocorrências de derivação, preservando 75 itens e os 9 itens de pareamento. Os 14 incrementos correspondem a pares físicos de `ast.Call` distintos nos seguintes pontos. `app/core/medida_turno_do_par.py:197–228,424–452`; `app/core/tests/test_medida_turno_do_par.py:115,316–335,562–569`.

- `autoridade_do_periodo` 2→4. `app/ponto/services/espelho.py:1025,1044`.
- `_so_a_data` 1→2 e `recalcular_fechamento_mes` 8→14. `app/ponto/services/fechamento.py:802,804,810,830,901,999,1757`.
- `Command._antes` 6→7 e `Command.handle` 3→6. `app/relatorios/management/commands/diff_extrato_parcial.py:58,102,106,140`.
- `extrato_parcial` 2→3. `app/relatorios/views.py:553`.

O RED rejeita a deduplicação por linha. Um mutante adicional que deduplica pela coordenada inicial passou os 42 testes do módulo e colapsou `entrada.date().date()` em uma ocorrência. A implementação atual contou duas. `app/core/medida_turno_do_par.py:197–228`; `app/core/tests/test_medida_turno_do_par.py:28–36,51–52,597–606`.

O juiz devolveu MAO DUPLA e código 0 para os dois caminhos do delta informado. O diff efetivo do pouso e a suíte inteira seguem [nao verificado]. `CLAUDE.md:152–161,239–246`; `bin/mao_unica.py:220–237,281–285`.

## 04/12 23:42 · sessao 523eebfc12d0 · - · - · origem=Ronald (tmux)

- A cura altera o medidor AST e o teste no delta fornecido. Na cópia, o código de negócio não apresenta import do medidor. O publicador operacional do host importa o medidor por `spec_from_file_location` e renderiza o ESTADO. A execução dessa cadeia no host real é [nao verificado]. `app/core/medida_turno_do_par.py:2`, `app/core/tests/test_medida_turno_do_par.py:112`, `app/chamados/tests/test_e3_c8c_sem_banco.py:152`, `bin/hasner-relato.service:15`, `bin/relato.sh:49`, `bin/gerar_estado.py:317`, `bin/turno_do_par_estado.py:33`.
- O juiz de pouso, executado em memória sobre os dois caminhos apresentados no delta, devolveu `False` para `mao_unica`. O aval pede mão dupla e a regra de pouso exige inteira verde da árvore certificada. Inteira verde e pouso efetivo [nao verificado]. `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `CLAUDE.md:153`, `CLAUDE.md:245`, `.claude/skills/cura-e-selos/SKILL.md:44`, `.claude/skills/raias-e-pouso/SKILL.md:41`.
- O censo comparado em memória mediu 787 arquivos em ambas, `A1/A2/B1/B2=6/15/72/190`, listas `A2−A1/B2−B1=9/118` idênticas e `numero` publicado `9/75`. As somas de ocorrências da catraca foram `9/121` → `9/135`. O ESTADO e seu selo continuam lendo `9/75`. O JSON e a tabela ganham linhas repetidas, com até oito posições por item na tabela. `app/core/medida_turno_do_par.py:397`, `app/core/medida_turno_do_par.py:424`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:562`, `bin/turno_do_par_estado.py:38`, `bin/turno_do_par_estado.py:46`, `bin/tests/test_turno_do_par_estado.sh:30`.
- O selo E3 C8C mede o código e chama só a catraca de `numero`, com seu mutante `dia_derivado_do_slot` inalterado. A catraca completa é consumida pelo seletor global, E3 pós-suite, E3 R3 C12 e E4B C4; o mutante B2 de E4B usa `CLASSIFICAR`, inalterado. Os dois mutantes externos de registro alteram `regularizar_retorno` e `dias_ferias_com_batida`, fora das seis chaves que ganharam multiplicidade. `app/chamados/tests/test_e3_c8c_sem_banco.py:151`, `app/chamados/tests/e3_c8c_mutantes.py:50`, `bin/selos_globais_da_volta.txt:1`, `bin/vizinhos_da_volta.py:136`, `bin/suite_impacto.py:256`, `app/chamados/tests/e3_pos_suite_sem_banco.py:23`, `app/chamados/tests/e3_pos_suite_sem_banco.py:120`, `app/chamados/tests/e3_r3_c12_verificar.py:78`, `app/chamados/tests/e4b_c4_verificar.py:218`, `app/chamados/tests/e4b_c4_verificar.py:245`, `app/chamados/tests/e3_r3_c12_mutantes.py:32`, `app/ponto/tests/feriado_um_juiz_mutantes.py:655`.
- O colapso B1 pela coordenada foi curado. Mesma coluna em chamadas encadeadas, expressão multilinha, decorador de função e compreensão deram duas ocorrências em memória. Lambda continua fora da visita. A catraca ampla ainda passa se o mesmo `data_jornada = _prev_dj` for duplicado com `;` no caso `_mini()`, pois `_gap` reduz dois nós à mesma linha `[11]`. O escopo largo do teste declara ocorrências nomeadas, portanto há reprodução de um colapso remanescente com o seletor da própria catraca. A limitação divulgada em `NAO_VE` sobre as linhas nunca formarem outra catraca também ficou desatualizada. `app/core/medida_turno_do_par.py:51`, `app/core/medida_turno_do_par.py:79`, `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:321`, `app/core/medida_turno_do_par.py:419`, `app/core/tests/test_medida_turno_do_par.py:25`, `app/core/tests/test_medida_turno_do_par.py:487`, `app/core/tests/test_medida_turno_do_par.py:580`.

_10517 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
